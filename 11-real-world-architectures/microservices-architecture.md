# Microservices Architecture

## Overview

Microservices architecture decomposes a monolithic application into small, independently deployable services that communicate over well-defined APIs. Each service owns its data, can be scaled independently, and is deployed by a small team. While microservices solve scale and organizational alignment problems, they introduce distributed systems complexity: network failures, data consistency challenges, distributed tracing requirements, and operational overhead.

---

## Architecture Diagram

### Microservices Traffic Flow

```
                        Client (Browser/Mobile/API Consumer)
                                       │
                                       │ HTTPS
                                       ▼
                           ┌───────────────────────┐
                           │   API Gateway          │
                           │   (Kong / AWS API GW)  │
                           │   - Auth (JWT verify)  │
                           │   - Rate limiting       │
                           │   - Routing             │
                           └──────────┬────────────┘
                                      │
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
              ▼                       ▼                       ▼
      ┌──────────────┐      ┌──────────────────┐    ┌──────────────────┐
      │ User Service │      │ Product Service   │    │  Order Service   │
      │   (Go)       │      │  (Python)         │    │  (Java/Spring)   │
      │              │      │                   │    │                  │
      │ PostgreSQL   │      │  MongoDB          │    │  PostgreSQL      │
      └──────────────┘      └──────────────────┘    └────────┬─────────┘
                                                             │
                                               ┌────────────┼────────────┐
                                               │                         │
                                               ▼                         ▼
                                    ┌────────────────────┐   ┌──────────────────┐
                                    │  Payment Service   │   │ Notification Svc │
                                    │  (PCI-scoped)      │   │ (Email/SMS/Push) │
                                    │  Vault for secrets │   │ SQS consumer     │
                                    └────────────────────┘   └──────────────────┘

Async communication via Kafka/SQS:
  Order Service → OrderPlaced event → Kafka → Notification Service
                                           → Inventory Service
                                           → Analytics Service
```

---

## Deep Technical Explanation

### Service Decomposition Principles

**Single Responsibility**: Each service does one thing well. `UserService` handles registration, authentication, profile — not orders or payments.

**Bounded Context** (Domain-Driven Design): Services align with business domains. The boundary of a domain defines the service boundary. User domain → UserService. Order domain → OrderService. This minimizes cross-service dependencies.

**Database per Service**: Each service owns its database. No shared databases. Data isolation enables independent deployment and technology choices.

**API Contract First**: Define the API (OpenAPI spec, gRPC proto) before implementation. API changes go through a versioning process (v1, v2) to avoid breaking clients.

### Synchronous vs Asynchronous Communication

```
Synchronous (HTTP/gRPC):
  ✓ Simple request-response model
  ✓ Immediate feedback (success/failure)
  ✗ Temporal coupling (caller waits, caller fails if callee fails)
  ✗ Cascading failures if a service is slow
  Use for: queries, commands where immediate response is required

Asynchronous (Kafka/SQS/EventBridge):
  ✓ Decoupled: producer doesn't care if consumer is down
  ✓ Natural fan-out: one event, many consumers
  ✓ Backpressure: consumers process at their own rate
  ✗ No immediate feedback (eventual consistency)
  ✗ Harder to trace, debug, monitor
  Use for: events, notifications, async workflows
```

### The Saga Pattern (Distributed Transactions)

Traditional database transactions don't work across microservices. The Saga pattern implements distributed transactions as a sequence of local transactions, each publishing an event to trigger the next step:

```
Order Saga (Choreography):
1. OrderService: Create order (PENDING)
   → Publish OrderCreated event

2. InventoryService: Reserve items
   → Success → Publish InventoryReserved
   → Failure → Publish InventoryFailed

3. PaymentService: Charge customer
   → Success → Publish PaymentProcessed
   → Failure → Publish PaymentFailed

4. OrderService: Confirm order (CONFIRMED)
   OR
   Compensating transactions if any step fails:
   InventoryFailed → Release reservation
   PaymentFailed → Release inventory → Cancel order
```

### Service Mesh for Microservices

```yaml
# Istio VirtualService: traffic routing, canary deployments
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: api-service
  namespace: production
spec:
  hosts:
  - api-service
  http:
  - match:
    - headers:
        x-canary:
          exact: "true"
    route:
    - destination:
        host: api-service
        subset: v2
  - route:
    - destination:
        host: api-service
        subset: v1
      weight: 95
    - destination:
        host: api-service
        subset: v2
      weight: 5  # 5% canary

---
# DestinationRule: circuit breaking, load balancing
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: api-service
  namespace: production
spec:
  host: api-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    outlierDetection:       # Circuit breaking
      consecutiveGatewayErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

---

## Example: gRPC Service Definition

```protobuf
// user_service.proto
syntax = "proto3";
package user.v1;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (ListUsersResponse);
}

message User {
  string id = 1;
  string email = 2;
  string name = 3;
  google.protobuf.Timestamp created_at = 4;
}

message GetUserRequest {
  string user_id = 1;
}

message CreateUserRequest {
  string email = 1;
  string name = 2;
  string password_hash = 3;
}
```

---

## Debugging Scenario

### Problem: Intermittent 500 errors in Order Service when placing orders

```bash
# Step 1: Identify the error pattern
# Grafana: query error rate for order-service
rate(http_requests_total{service="order-service", status_code="500"}[5m])

# Step 2: Get a failing trace
# Jaeger: filter traces for order-service with status=error, duration>2s
# Find: where in the trace is the failure?

# Step 3: Trace shows PaymentService returning 500
# Look at PaymentService logs for that trace ID:
kubectl logs -n production deployment/payment-service | grep <trace_id>
# Error: "connection to vault timed out"

# Step 4: Check Vault connectivity from payment-service
kubectl exec -it payment-service-pod -- curl -sk https://vault.internal:8200/v1/sys/health
# Times out → network issue to Vault

# Step 5: Check NetworkPolicy
kubectl get networkpolicy -n production | grep payment
kubectl describe networkpolicy payment-egress -n production
# Policy allows egress to port 5432 (postgres) but not port 8200 (vault)

# Fix: Add Vault egress rule
```

---

## Interview Questions

1. **What are the trade-offs between microservices and monoliths?** Monolith: simple deployment, in-process calls (fast), one database, easier transactions. Good for small teams and early product. Microservices: independent scaling, independent deployment, technology diversity, team autonomy. Bad for: small teams (operational overhead), tight coupling (turns into a distributed monolith), complex transactions (sagas required).

2. **How do you handle data consistency across microservices?** Each service owns its database. For queries spanning services, use: API Composition (call multiple services, merge results), CQRS with materialized views, or event sourcing. For writes, use the Saga pattern (choreography or orchestration) with compensating transactions for failures. Accept eventual consistency where possible.

3. **What is the strangler fig pattern?** A migration pattern: don't rewrite the monolith, strangle it gradually. Introduce a proxy in front of the monolith. Migrate one feature at a time to a new microservice, redirect traffic for that feature to the new service. The monolith is "strangled" feature by feature until it can be decommissioned.

4. **Explain circuit breaking in a microservices context.** When a downstream service is failing or slow, calls pile up, threads exhaust, and the calling service fails too (cascading failure). A circuit breaker monitors failure rate and "opens" after a threshold — subsequent calls fail fast without hitting the downstream. After a timeout, it allows test traffic ("half-open"). Istio's `outlierDetection` and resilience libraries (Hystrix, Resilience4j) implement this.

5. **What is service mesh and when do you need it?** A service mesh (Istio, Linkerd) adds a sidecar proxy to every pod. The proxy handles: mTLS (automatic), traffic management (retries, timeouts, circuit breaking), observability (traces, metrics, logs per L7 request), and authorization policies — all without application code changes. Need it when: you have >20 services, need enforced mTLS, or need consistent observability across polyglot services.

---

## Key Takeaways

- Decompose by bounded context (business domain), not by technical function
- Database per service is non-negotiable — shared databases create coupling that defeats the purpose
- Sagas replace distributed transactions — design for eventual consistency and compensating transactions
- Service mesh provides mTLS, observability, and traffic management transparently to all services
- Async communication (Kafka/SQS) decouples services temporally — required for resilient event-driven workflows
- Distributed tracing (OpenTelemetry) is essential in microservices — you cannot debug without it
