# High Availability

## Overview

High availability (HA) is the property of a system to remain operational for a high percentage of time, typically measured in "nines" (99.9% = 8.7 hours downtime/year; 99.99% = 52 minutes/year; 99.999% = 5 minutes/year). Achieving each additional nine requires an order of magnitude more engineering investment. Understanding what HA actually requires — failure mode analysis, redundancy, automated failover, health checking, and chaos testing — is core to platform engineering.

---

## Why It Matters

- Every layer of your stack has a failure mode. HA design means mapping all of them and adding redundancy at each layer.
- SLAs with customers are legally binding — missing 99.9% uptime can result in credits or contract penalties
- Cybersecurity product availability is especially critical — a security sensor that's down doesn't protect anything

---

## Architecture Diagram

### Failure Mode Analysis

```
Single Points of Failure to Eliminate:
┌──────────────────────────────────────────────────────────────────────┐
│  Layer                 SPOF                 HA Solution               │
│  ─────────────         ────────────         ───────────────────────── │
│  DNS                   Single nameserver    Route 53 (multiple NS)    │
│  CDN/Edge              None (global)        CloudFront multi-PoP      │
│  Load Balancer         Single ALB           ALB is multi-AZ by default│
│  Compute               Single EC2           ASG in 3 AZs             │
│  Database              Single RDS           RDS Multi-AZ or Aurora    │
│  Cache                 Single Redis         Redis Cluster/Sentinel    │
│  Message Queue         Single broker        MSK multi-AZ or SQS       │
│  Secrets               Single secret store  Secrets Manager (managed) │
│  DNS (internal)        CoreDNS single       CoreDNS with >=2 replicas │
│  EKS Control Plane     N/A (managed)        AWS manages this          │
│  EKS Data Plane        Single node          Node groups multi-AZ      │
└──────────────────────────────────────────────────────────────────────┘
```

### Multi-AZ HA Pattern

```
Route 53 Health Check
         │
         ▼
  Application Load Balancer (spans 3 AZs)
         │
    ┌────┼────┐
    │    │    │
   AZ1  AZ2  AZ3
    │    │    │
  EC2  EC2  EC2  ← ASG maintains desired count across AZs
    │    │    │
    └────┼────┘
         │
  Aurora Writer (AZ1) + Replica (AZ2) + Replica (AZ3)
  Failover < 30 seconds (DNS update)
```

---

## Deep Technical Explanation

### The Availability Math

```
Component availability and composition:

Series (all must work):
  A = availability of component A
  B = availability of component B
  Combined: A × B
  Example: 0.999 × 0.999 = 0.998 (two 3-nine services in series = 2-nine composite)

Parallel (at least one must work):
  Combined: 1 - (1 - A) × (1 - B)
  Example: 1 - (1 - 0.999) × (1 - 0.999) = 1 - 0.000001 = 0.999999 (6 nines!)

Practical lesson:
  Two instances of a 99.9% available service in parallel = 99.9999%
  But only if: health checking and failover are fast and reliable
  Slow health check → long fail-open period → MTTR dominates over MTTF
```

### Health Checks — The HA Heartbeat

Health checks must be:
1. **Fast**: Detect failures within seconds, not minutes
2. **Meaningful**: Check actual dependencies, not just "is the process running"
3. **Non-cascading**: Don't mark a service unhealthy because a downstream non-critical dependency is slow

```python
# Good health check endpoint
from fastapi import FastAPI
import asyncio
import time

app = FastAPI()

@app.get("/health")
async def health():
    checks = {}
    
    # Check database connectivity (critical)
    try:
        start = time.monotonic()
        await db.execute("SELECT 1")
        checks["database"] = {"status": "ok", "latency_ms": (time.monotonic() - start) * 1000}
    except Exception as e:
        checks["database"] = {"status": "error", "message": str(e)}
        # Return 503 — this service can't function without DB
        return JSONResponse(status_code=503, content={"status": "unhealthy", "checks": checks})
    
    # Check Redis (non-critical — service degrades gracefully)
    try:
        await redis.ping()
        checks["cache"] = {"status": "ok"}
    except Exception:
        checks["cache"] = {"status": "degraded"}  # Don't fail healthcheck for cache
    
    return {"status": "healthy", "checks": checks}

@app.get("/ready")
async def ready():
    # Readiness: is the service ready to accept traffic?
    # Fails during startup (connection pool warm-up, cache pre-loading)
    if not app_state.initialized:
        return JSONResponse(status_code=503, content={"status": "not ready"})
    return {"status": "ready"}
```

### Circuit Breakers

Circuit breakers prevent cascading failures when a dependency becomes slow or unavailable:

```
States:
  CLOSED: Normal operation. Requests pass through.
  OPEN:   Dependency failed. Requests fail fast (no waiting).
  HALF-OPEN: Testing if dependency recovered. Allow limited requests.

Transition rules:
  CLOSED → OPEN:     N consecutive failures OR error rate > threshold
  OPEN → HALF-OPEN:  After timeout period (e.g., 30 seconds)
  HALF-OPEN → CLOSED: M consecutive successes
  HALF-OPEN → OPEN:  Any failure
```

```python
# Using resilience4j (Java) or tenacity (Python)
from tenacity import retry, stop_after_attempt, wait_exponential, CircuitBreaker

circuit_breaker = CircuitBreaker(failure_threshold=5, recovery_timeout=30)

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10)
)
@circuit_breaker
async def call_payment_service(payment_data):
    async with httpx.AsyncClient(timeout=5.0) as client:
        response = await client.post("http://payment-svc/charge", json=payment_data)
        response.raise_for_status()
        return response.json()
```

### Pod Disruption Budgets (Kubernetes HA)

```yaml
# Ensure at least 80% of pods are available during disruptions
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
  namespace: production
spec:
  minAvailable: "80%"    # OR: maxUnavailable: 1
  selector:
    matchLabels:
      app: api-server

# Combined with anti-affinity to spread across AZs:
spec:
  template:
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: api-server
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelPodSelector:
              matchLabels:
                app: api-server
            topologyKey: kubernetes.io/hostname  # One pod per node
```

### Chaos Engineering

The only way to validate HA is to test failure scenarios in production (or production-like environments):

```bash
# AWS Fault Injection Simulator
aws fis create-experiment-template \
  --description "Terminate EC2 instances in AZ-1" \
  --targets '{"Instances": {"resourceType": "aws:ec2:instance", "resourceTags": {"AZ": "us-east-1a"}, "selectionMode": "PERCENT(50)"}}' \
  --actions '{"TerminateInstances": {"actionId": "aws:ec2:terminate-instances", "targets": {"Instances": "Instances"}}}'

# Kubernetes chaos (with Chaos Mesh or Litmus)
# Kill a random pod every 30 seconds
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-kill-example
  namespace: production
spec:
  action: pod-kill
  mode: one
  selector:
    namespaces: [production]
    labelSelectors:
      app: api-server
  scheduler:
    cron: "@every 30s"
```

---

## Debugging Scenario

### Problem: 5% error rate during deployment

```bash
# Step 1: Check rollout status
kubectl rollout status deployment/api -n production
# Is it progressing? Stuck?

# Step 2: Check pod readiness during rollout
kubectl get pods -n production -w
# Look for: pods cycling through Init → Running → Ready

# Step 3: Check events
kubectl get events -n production --sort-by='.lastTimestamp' | tail -30

# Step 4: Check PDB
kubectl get pdb -n production
# Is PDB preventing rollout? (maxUnavailable constraints)

# Step 5: Check readinessProbe timing
kubectl get deployment api -n production -o yaml | grep -A20 readinessProbe
# initialDelaySeconds too low = pod marked ready before app initialized

# Step 6: Check if old pods are draining properly
kubectl describe pod <old-pod> | grep -A5 "Termination"
# preStop hook running? terminationGracePeriodSeconds sufficient?
```

**Fix**: Set `minReadySeconds: 30` on the deployment + proper readinessProbe with `initialDelaySeconds` matching app startup time.

---

## Interview Questions

1. **How do you achieve 99.99% availability?** Multi-AZ deployment, automated health checks with fast failover (<60s), no single points of failure, circuit breakers on all external dependencies, chaos engineering to validate failure handling, automated rollback on deploy failures, pre-scaled capacity to handle AZ loss without scaling delay.

2. **What is the difference between availability and reliability?** Availability: % of time the system is operational and responsive. Reliability: probability that the system will perform correctly over a time period. A system can be highly available but unreliable (always up but gives wrong answers). They're related but not identical.

3. **Explain circuit breakers and why they prevent cascading failures.** Without circuit breakers, when service B is slow, callers (service A) accumulate pending requests, exhaust thread pools, and fail. With a circuit breaker, after N failures, service A immediately returns an error (fast fail) without waiting for B. This prevents A from becoming slow/unavailable due to B's problems. The OPEN state breaks the cascade.

4. **What is a Pod Disruption Budget and when is it required?** PDB limits how many pods of a deployment can be unavailable simultaneously during voluntary disruptions (node drain, rolling update). Without PDB, a `kubectl drain` could evict all pods of a service simultaneously, causing downtime. Required whenever: you have rolling upgrades, node maintenance windows, or cluster autoscaler scale-down.

5. **Explain the difference between liveness and readiness probes for HA.** Readiness: determines if the pod should receive traffic. Failing readiness removes the pod from Service endpoints — use for transient unavailability (startup, dependency outage). Liveness: determines if the container should be restarted. Failing liveness kills and restarts the container — use for deadlocks. Using liveness incorrectly (checking a flapping dependency) causes restart loops.

---

## Key Takeaways

- Two components in parallel achieve exponentially better availability than in series — redundancy is the foundation of HA
- Health checks must be meaningful and fast — they're the detection mechanism for the entire HA system
- Circuit breakers prevent cascading failures — required for any service with external dependencies
- PodDisruptionBudgets + topology spread constraints + anti-affinity are the Kubernetes HA toolkit
- Chaos engineering is the only way to validate HA — test failures before they happen in production
- RTO and RPO drive architecture choices — quantify them before designing recovery mechanisms