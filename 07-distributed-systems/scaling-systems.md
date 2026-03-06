# Scaling Systems

## Overview

Scaling is the process of increasing system capacity to handle more load. The two fundamental axes are **vertical** (bigger machines) and **horizontal** (more machines). Designing systems that scale horizontally — stateless compute, shared storage, connection pooling, caching — is the foundation of cloud-native architecture.

---

## Architecture Diagram

```
Vertical Scaling (Scale Up):
  t3.medium → r6i.4xlarge
  ✓ No app changes  ✗ Single point of failure  ✗ Limited ceiling

Horizontal Scaling (Scale Out):
  1 × EC2 → 10 × EC2 behind ALB
  ✓ Near-linear capacity  ✓ No SPOF  ✓ Zero-downtime
  ✗ Requires stateless app  ✗ Distributed systems complexity

Database Scaling Ladder (in order of complexity):
  1. Connection pooling (PgBouncer)     ← try this first
  2. Query optimization + indexes       ← often the real problem
  3. Read replicas                      ← offload reads
  4. Caching layer (Redis)             ← serve hot data from memory
  5. Sharding / partitioning           ← last resort
```

---

## Stateless App Design (Required for Horizontal Scale)

```python
# BAD: State in memory — only works with 1 instance
user_sessions = {}

@app.post("/login")
def login(user_id: str):
    user_sessions[user_id] = {"logged_in": True}  # Only in this pod's memory
    return {"ok": True}

# GOOD: State in Redis — works with any number of instances
import redis
r = redis.Redis(host=os.environ["REDIS_HOST"])

@app.post("/login")
def login(user_id: str):
    r.setex(f"session:{user_id}", 3600, json.dumps({"logged_in": True}))
    return {"ok": True}
```

---

## Connection Pooling (PgBouncer)

```
Without PgBouncer:
  100 app pods × 20 connections each = 2000 DB connections
  PostgreSQL default max_connections = 100 → exhausted, errors

With PgBouncer (transaction mode):
  100 app pods × 20 "connections" → PgBouncer holds pool of 20–50 real DB connections
  Connections are borrowed per transaction, returned immediately after
  App thinks it has 2000 connections; DB sees 50

pgbouncer.ini:
  [databases]
  mydb = host=rds.endpoint.us-east-1.rds.amazonaws.com port=5432

  [pgbouncer]
  pool_mode = transaction
  max_client_conn = 10000
  default_pool_size = 50
  server_idle_timeout = 600
```

---

## Kubernetes Autoscaling

```yaml
# Horizontal Pod Autoscaler (HPA) — scale pods
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 3
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: External
    external:
      metric:
        name: sqs_approximate_number_of_messages_visible
        selector:
          matchLabels:
            queue: order-processing
      target:
        type: AverageValue
        averageValue: "50"    # Scale up when >50 msgs per pod
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # 5 min cooldown before scale-down
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60              # Remove max 10% per minute
    scaleUp:
      policies:
      - type: Pods
        value: 4
        periodSeconds: 15              # Add max 4 pods per 15s (fast)
```

```yaml
# Karpenter NodePool — scale nodes faster than Cluster Autoscaler
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
      - key: karpenter.sh/capacity-type
        operator: In
        values: ["on-demand", "spot"]
      - key: node.kubernetes.io/instance-type
        operator: In
        values: ["m6i.xlarge", "m6a.xlarge", "m6i.2xlarge", "m6a.2xlarge"]
      nodeClassRef:
        apiVersion: karpenter.k8s.aws/v1beta1
        kind: EC2NodeClass
        name: default
  limits:
    cpu: "1000"
    memory: 4000Gi
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s    # Repack underutilized nodes quickly
```

---

## Database Scaling Patterns

```python
# Read replica routing (SQLAlchemy example)
from sqlalchemy import create_engine

write_engine = create_engine(os.environ["DB_PRIMARY_URL"])
read_engine  = create_engine(os.environ["DB_REPLICA_URL"])

# All writes go to primary
def create_order(data):
    with write_engine.connect() as conn:
        conn.execute(insert(orders).values(**data))

# Reads from replica (may lag 0.1–2s behind primary)
def get_order_history(user_id):
    with read_engine.connect() as conn:
        return conn.execute(
            select(orders).where(orders.c.user_id == user_id)
        ).all()
```

```python
# Caching pattern (Redis)
import hashlib, json
import redis

cache = redis.Redis(host=os.environ["REDIS_HOST"])

def get_product(product_id: str):
    cache_key = f"product:{product_id}"

    # Try cache first
    cached = cache.get(cache_key)
    if cached:
        return json.loads(cached)

    # Cache miss — query DB
    product = db.query("SELECT * FROM products WHERE id = %s", product_id)

    # Store in cache with TTL
    cache.setex(cache_key, 300, json.dumps(product))  # 5 min TTL
    return product

def update_product(product_id: str, data: dict):
    db.execute("UPDATE products SET ... WHERE id = %s", product_id)
    # Invalidate cache — don't update it (avoids stale write race condition)
    cache.delete(f"product:{product_id}")
```

---

## Interview Questions

1. **What makes an application horizontally scalable?** Stateless processes (no in-memory session or file state), external shared storage for any persistent data (Redis, S3, RDS), idempotent operations (safe to retry), and a load balancer distributing requests. The app must not assume it runs as a single instance — any request can land on any pod.

2. **Explain the N+1 query problem.** N+1: fetch a list of N parent records, then execute N separate queries to fetch related data (one per parent). Example: fetch 100 orders, then 100 separate queries for each order's user. Fix: JOINs, ORM eager loading (`include`/`joinedload`), or DataLoader (batch queries into one). At scale, N+1 is often the root cause of database overload.

3. **When would you use caching and what are the consistency trade-offs?** Cache when: data is read far more than written, queries are expensive, and stale data for seconds-to-minutes is acceptable. Trade-offs: stale reads between write and TTL expiry, thundering herd on cache miss (many simultaneous misses flood the DB), cold cache on restart. Never cache: financial transaction data, auth tokens in flight, real-time inventory where overselling matters.

4. **Explain Karpenter vs Cluster Autoscaler.** Cluster Autoscaler scales pre-defined node groups — must pre-configure instance types. Karpenter watches for pending pods and directly provisions the right instance type from EC2 (no predefined groups), typically 2–3× faster (30–60s vs 3–5min). Karpenter also consolidates underutilized nodes ("bin packing") automatically, reducing cost.

5. **What is CQRS and when does it help scaling?** Command Query Responsibility Segregation: separate write model (normalized, consistent, transactional) from read model (denormalized, optimized per query pattern, eventually consistent). When: read and write loads are very different, complex reporting queries degrade the transactional database, or multiple distinct read patterns exist. The read model is updated asynchronously from write events.

---

## Key Takeaways

- Horizontal scaling requires stateless services — all state must live in external systems (Redis, S3, RDS)
- Database connection pooling (PgBouncer) is the first step before horizontal scaling — prevents connection exhaustion
- Read replicas offload reads; caching offloads hot reads entirely; sharding is the last resort
- HPA scales pods based on metrics; Karpenter scales nodes faster and smarter than Cluster Autoscaler
- Measure before scaling: profile queries, find hot paths, optimize before adding hardware
