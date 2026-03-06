# Load Balancing

## Overview

Load balancing is the distribution of incoming network traffic across multiple backend instances to maximize throughput, minimize latency, and ensure availability. In cloud infrastructure, load balancers operate at multiple layers (L4 TCP/UDP, L7 HTTP/gRPC), serve as the entry point for service traffic, and are deeply integrated with health checking, TLS termination, authentication, and observability.

Understanding load balancing at a deep level — algorithms, session persistence, health check mechanics, connection draining, and the tradeoffs between different architectures — is essential for designing resilient, high-performance cloud services.

---

## Why It Matters in Cloud Infrastructure

- **Horizontal scalability**: Load balancers enable scaling compute independently of clients
- **High availability**: Health checks + automatic failover make LBs the traffic safety net
- **TLS termination**: Most cloud LBs terminate TLS, centralizing certificate management
- **Traffic shaping**: Weighted routing, canary deployments, A/B testing at the LB layer
- **DDoS mitigation**: Cloud LBs absorb volumetric attacks before they reach compute
- **Service mesh ingress**: Envoy-based load balancers (Istio, Consul) provide L7 features to microservices

---

## Architecture Diagram

### Load Balancer Types by Layer

```
L4 (Transport Layer) — TCP/UDP LB
────────────────────────────────
Client ──[TCP]──> LB ──[TCP]──> Backend
                  │
                  ├── Routes by: IP, port, protocol
                  ├── No TLS inspection
                  ├── Very low latency
                  └── Examples: AWS NLB, HAProxy TCP mode, kube-proxy

L7 (Application Layer) — HTTP/HTTPS LB
────────────────────────────────────────
Client ──[TLS]──> LB ──[HTTP]──> Backend
                  │
                  ├── Routes by: URL path, hostname, headers, cookies
                  ├── TLS termination
                  ├── HTTP health checks
                  ├── Request/response manipulation
                  └── Examples: AWS ALB, nginx, Envoy, Istio Gateway

Global LB (Anycast + GeoDNS)
──────────────────────────────
Client (US)  ──> [PoP US]  ──> [Origin US]
Client (EU)  ──> [PoP EU]  ──> [Origin EU]
                  Anycast routes to nearest PoP
                  Examples: AWS Global Accelerator, Cloudflare, GCP Load Balancer
```

### AWS Load Balancer Family

```
Internet
    │
    ▼
[ALB: Application Load Balancer]    ← HTTP/HTTPS, L7, path routing
[NLB: Network Load Balancer]        ← TCP/UDP, L4, static IP, ultra-low latency
[GWLB: Gateway Load Balancer]       ← inline virtual appliances (NGFW, IDS)
    │
    ▼
Target Groups
    ├── EC2 instances
    ├── ECS tasks
    ├── Lambda functions (ALB only)
    └── IP addresses
```

### Kubernetes Ingress Architecture

```
Internet
    │
    ▼
[External LoadBalancer]  ← AWS NLB or ALB
    │
    ▼
[Ingress Controller]     ← nginx, Traefik, AWS LBC, Envoy
    │
    ├── /api/*  → service: api-svc:8080
    ├── /web/*  → service: web-svc:3000
    └── /auth/* → service: auth-svc:8443
```

---

## Deep Technical Explanation

### Load Balancing Algorithms

**Round Robin**
Requests distributed sequentially across backends. Simple, but ignores backend load and connection duration. Works well when requests are homogeneous.

**Weighted Round Robin**
Backends assigned weights proportional to their capacity. Backend with weight 3 gets 3x the traffic of a backend with weight 1. Used for canary deployments (weight 1 on new, 99 on old).

**Least Connections**
New requests sent to the backend with the fewest active connections. Better than round-robin for heterogeneous workloads where connection duration varies. Requires LB to track state.

**Least Response Time**
Combines active connections with measured response time. Routes to fastest + least busy backend. Envoy uses this in `LEAST_REQUEST` mode with active health checking.

**IP Hash (Session Persistence)**
Client IP is hashed to select a backend. Same client always routes to same backend. Useful for stateful applications (shopping carts, authentication sessions). Problem: breaks if backend count changes.

**Random Selection**
Surprisingly effective at scale — approaches optimal distribution due to the Birthday Paradox. Used by Envoy and some AWS algorithms. Avoids the thundering herd problem of synchronizing "least connections" state across LB instances.

**Consistent Hashing (Rendezvous/Ketama)**
Maps requests to backends using a hash ring. When backends are added/removed, only 1/N of keys are remapped. Used in distributed caches and service meshes to minimize cache invalidation.

```
Hash Ring (positions 0–2^32):
Backend A at position 100, 500, 800
Backend B at position 250, 600, 900
Backend C at position 350, 700, 950

Request with hash=400 → next backend clockwise = A@500
Add Backend D at 450 → only requests hashing to 350–450 move to D
```

### Health Checking

LBs continuously probe backends to determine liveness. Types:

**TCP health check**: Opens a TCP connection. Binary — pass/fail.
**HTTP health check**: Sends HTTP GET to path (e.g., `/health`). Checks response code (200 = healthy).
**gRPC health check**: Uses gRPC Health Checking Protocol — standard for gRPC services.
**Custom command** (Kubernetes): `livenessProbe.exec` — runs a command inside the container.

Health check parameters:
- `interval`: How often to probe (e.g., 10s)
- `timeout`: Max time to wait for response
- `healthy_threshold`: Consecutive successes before marked healthy (e.g., 2)
- `unhealthy_threshold`: Consecutive failures before marked unhealthy (e.g., 3)

**Multi-tier health checks**: AWS ALB checks the target group; Route 53 health checks check the ALB endpoint; Global Accelerator checks Route 53. Nested health checks enable multi-region failover.

### Connection Draining / Deregistration Delay

When removing a backend from rotation (during deployment, scale-in, or failure), the LB must gracefully handle in-flight requests:

1. Backend marked "draining" — no new connections routed to it
2. Existing connections continue until: completion, timeout, or client disconnect
3. After drain period (AWS default: 300s), backend removed

In Kubernetes, `terminationGracePeriodSeconds` + Kubernetes lifecycle hooks coordinate with the load balancer draining period.

```yaml
# Pod lifecycle hook to delay shutdown until LB drains
spec:
  containers:
  - name: app
    lifecycle:
      preStop:
        exec:
          command: ["/bin/sh", "-c", "sleep 15"]
  terminationGracePeriodSeconds: 30
```

### Session Persistence (Sticky Sessions)

For stateful applications that cannot be easily made stateless:

- **Cookie-based (L7)**: LB inserts a cookie (e.g., `AWSALB`) mapping to a specific backend. Client's browser sends cookie on subsequent requests.
- **IP-based**: Route by client IP. Unreliable — multiple clients behind NAT appear as one IP.

Sticky sessions reduce scalability and complicate deployments. Prefer stateless architectures with external session storage (Redis, DynamoDB) over sticky sessions.

### The C10K Problem and Modern LBs

Traditional thread-per-connection models couldn't handle >10,000 concurrent connections per server. Modern LBs use:
- **Event-driven I/O** (epoll/kqueue): Single thread handles thousands of connections via event callbacks
- **Non-blocking I/O**: Thread never waits for network; processes events as they arrive
- **SO_REUSEPORT**: Multiple worker processes/threads listen on the same port, kernel load balances accept() calls

nginx and Envoy use this model, handling millions of concurrent connections per instance.

---

## Example Code

### AWS ALB with Path-Based Routing (Terraform)

```hcl
resource "aws_lb" "main" {
  name               = "prod-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = var.public_subnet_ids

  enable_deletion_protection = true
  enable_http2               = true

  access_logs {
    bucket  = aws_s3_bucket.alb_logs.bucket
    prefix  = "prod-alb"
    enabled = true
  }
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.acm_certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }
}

resource "aws_lb_listener_rule" "web" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 100

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }

  condition {
    path_pattern {
      values = ["/web/*", "/static/*"]
    }
  }
}

resource "aws_lb_target_group" "api" {
  name        = "prod-api-tg"
  port        = 8080
  protocol    = "HTTP"
  vpc_id      = var.vpc_id
  target_type = "ip"  # For ECS Fargate

  health_check {
    enabled             = true
    path                = "/health"
    interval            = 10
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }

  deregistration_delay = 30  # Drain for 30s before removal
}
```

### Kubernetes Ingress (nginx)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/upstream-hash-by: "$request_uri"  # consistent hash
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls-secret
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /api/v1
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 3000
```

### Envoy Load Balancing Config

```yaml
# Envoy cluster with LEAST_REQUEST load balancing
clusters:
- name: api_cluster
  connect_timeout: 5s
  type: STRICT_DNS
  lb_policy: LEAST_REQUEST
  health_checks:
  - timeout: 3s
    interval: 10s
    unhealthy_threshold: 3
    healthy_threshold: 1
    http_health_check:
      path: /health
  circuit_breakers:
    thresholds:
    - max_connections: 1024
      max_pending_requests: 1024
      max_requests: 1024
      max_retries: 3
  load_assignment:
    cluster_name: api_cluster
    endpoints:
    - lb_endpoints:
      - endpoint:
          address:
            socket_address:
              address: api-service
              port_value: 8080
```

---

## Debugging Scenario

### Problem: After deployment, some users get 502 errors but most are fine

**Symptoms**:
- ~10% of requests return HTTP 502 (Bad Gateway) from the ALB
- Errors began during a new pod rollout
- Application logs show no errors

**Investigation**:

```bash
# Step 1: Check ALB target group health
aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:...
# Look for: targets in "draining" or "unhealthy" state

# Step 2: Check ALB access logs
# ALB logs include: request_processing_time, target_processing_time, error_reason
# Filter for 502s
aws s3 cp s3://alb-logs/prod-alb/... /tmp/alb.log.gz
zcat /tmp/alb.log.gz | grep " 502 " | head -20

# Step 3: What does "502" mean from ALB?
# ALB 502 = ALB could connect to target but got invalid HTTP response
# OR ALB could not connect to target at all
# vs 504 = timeout waiting for target

# Step 4: Check pod readiness
kubectl get pods -n production -o wide
# Are all pods showing Ready 1/1?

# Step 5: Check pod events during rollout
kubectl describe deployment my-api -n production
# Check: rollingUpdate.maxUnavailable, minReadySeconds

# Step 6: Check readinessProbe
kubectl get deployment my-api -n production -o yaml | grep -A15 readinessProbe
# Is the readinessProbe path correct? Timeout appropriate?

# Root cause investigation: timing
# New pod starts → ALB registers it → ALB health check passes → traffic sent
# But app isn't fully initialized yet → 502
```

**Root cause**: `minReadySeconds` was 0 (default). New pods were marked Ready as soon as the readinessProbe passed once, but the application needed 10 more seconds to warm up its connection pool. During those 10 seconds, ALB was sending traffic and getting errors.

**Fix**:
```yaml
spec:
  minReadySeconds: 30  # Wait 30s after Ready before considering pod available
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # Never remove healthy pods before new ones are ready
```

---

## Interview Questions

1. **What is the difference between an L4 and L7 load balancer? When would you choose each?**

   L4 (NLB): Routes TCP/UDP by IP+port. No TLS inspection. Ultra-low latency. Preserves client IP. Choose for: high-throughput non-HTTP workloads, static IPs required, raw TCP proxying. L7 (ALB): Inspects HTTP headers, paths, cookies. TLS termination. Path/host routing. Choose for: HTTP microservices, path-based routing, WebSockets, gRPC.

2. **Explain connection draining and why it's critical for zero-downtime deployments.**

   When a backend is deregistered (deployment, scale-in), connection draining allows in-flight requests to complete before the backend is removed. Without draining, active requests are abruptly terminated — 5xx errors for users. AWS ALB defaults to 300s drain. Kubernetes `preStop` hooks add an extra delay to ensure the LB sees the pod as unhealthy before the process exits.

3. **What is the "thundering herd" problem in load balancing, and how do you prevent it?**

   When a backend recovers after failure, all previously queued traffic floods it simultaneously, causing it to fail again. Prevention: slow start mode (gradually ramp traffic to new/recovered backends), connection queue limits, circuit breakers, random jitter in reconnect timers.

4. **How does consistent hashing work and why is it preferred for caches?**

   Consistent hashing places backends on a ring. Requests map to ring positions and route to the next backend clockwise. When a backend is added/removed, only requests near its position are affected — minimizing remapping. For caches, this means minimal cache invalidation during scaling.

5. **What causes a 502 vs 503 vs 504 at a load balancer?**

   502 Bad Gateway: LB connected to backend but received invalid response (crashed app, connection refused). 503 Service Unavailable: No healthy backends available (all failed health checks). 504 Gateway Timeout: LB connected to backend but backend took too long to respond (slow query, deadlock).

6. **How does Kubernetes kube-proxy implement load balancing?**

   kube-proxy watches Service objects and programs iptables (or IPVS) rules on every node. For a ClusterIP service, iptables DNAT rules randomly forward connections to one of the endpoint pods. IPVS mode supports more sophisticated algorithms (round-robin, least-conn) and scales better than iptables for large clusters.

---

## Key Takeaways

- L4 LBs route by IP/port with minimal inspection; L7 LBs understand HTTP and can route by path, headers, cookies
- Algorithm choice matters: round-robin for homogeneous loads, least-connections for variable load, consistent hash for cache locality
- Health checks must be meaningful — `/health` endpoint should check actual dependencies, not just return 200
- Connection draining prevents in-flight request termination during deployments
- Sticky sessions are a code smell — prefer stateless services with external session storage
- In Kubernetes, `minReadySeconds`, proper readiness probes, and pod disruption budgets are the three keys to zero-downtime deployments
- Modern LBs (Envoy, nginx) are event-driven and handle millions of concurrent connections per instance
