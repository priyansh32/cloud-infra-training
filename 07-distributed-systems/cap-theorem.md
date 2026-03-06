# CAP Theorem

## Overview

The CAP Theorem, formulated by Eric Brewer in 2000 and proven by Gilbert and Lynch in 2002, states that in the presence of a network partition, a distributed data system must choose between consistency and availability:

- **C**onsistency: Every read receives the most recent write or an error
- **A**vailability: Every request receives a non-error response (not necessarily the most recent write)
- **P**artition Tolerance: The system continues to operate despite arbitrary network partitions

In practice, **network partitions are inevitable** in any distributed system. Therefore, the real choice is: during a partition, do you prioritize Consistency (CP) or Availability (AP)?

This is not merely academic — every database, cache, and distributed service you operate has CAP tradeoffs baked in, and understanding them is essential for designing reliable cloud systems.

---

## Why It Matters in Cloud Infrastructure

- **Database selection**: etcd (CP), Cassandra (AP), DynamoDB (tunable), Redis (primary-replica with asynchronous replication, consistency depends on topology and failover policy)
- **Kubernetes itself**: etcd is CP — during a partition, the API server prefers consistency over availability
- **Multi-region replication**: Understanding which guarantees are maintained across regions vs within a region
- **Incident response**: Network partition symptoms differ based on whether the system chose CP or AP behavior
- **Service mesh and service discovery**: Consul can operate in CP or AP mode; wrong choice for your workload causes outages

---

## Architecture Diagram

### The Three Properties

```
Distributed systems must tolerate partitions.
When a partition happens, you cannot provide both:
  - strict consistency for every request
  - availability for every request

CP Systems: PostgreSQL (synchronous replication), etcd, HBase, Zookeeper
  -> Sacrifice availability during partitions

AP Systems: Cassandra, CouchDB, DynamoDB (eventual consistency mode)
  -> Sacrifice consistency during partitions

CA Systems: Traditional single-node RDBMS
  -> Only works without network partitions (not truly distributed)
```

### Network Partition Scenario

```
NORMAL OPERATION:
[Node A] ──────────────── [Node B]
  Data: x=5                Data: x=5
  (synchronized)

DURING PARTITION:
[Node A] ~~~~ NETWORK CUT ~~~~ [Node B]
  Data: x=5                      Data: x=5
     |                               |
  Client writes x=7               Client reads x?

  CP choice: Node B refuses read  → Consistency preserved, Availability lost
  AP choice: Node B returns x=5   → Availability preserved, Consistency lost

AFTER PARTITION HEALS:
  CP: Both nodes immediately consistent
  AP: Nodes reconcile via merge/conflict resolution
```

---

## Deep Technical Explanation

### Consistency Models (Not All Consistency is Equal)

CAP's "Consistency" is specifically **linearizability** (also called strong consistency or external consistency). But there's a spectrum:

**Linearizability (Strongest)**
Operations appear instantaneous and in real-time order. If write W completes at time T, any read at time T+ε sees W. Used by: Google Spanner, etcd, CockroachDB.

**Sequential Consistency**
All operations appear to execute in some sequential order, and the order is consistent with the order seen by each individual process. Less strict than linearizability — no real-time guarantee.

**Causal Consistency**
Causally related operations are seen in order. If A causes B, all nodes see A before B. Independent operations may be seen in different orders.

**Eventual Consistency (Weakest)**
Given no new updates, all replicas eventually converge to the same value. DNS, Cassandra, DynamoDB default. Suitable when staleness is acceptable.

**Read-your-writes Consistency**
After a user writes, that user always reads their own writes. Other users may see stale data. Used by: some DynamoDB configurations, session-scoped consistency.

### PACELC Model (Extension of CAP)

CAP only discusses partition scenarios. PACELC (Daniel Abadi, 2012) extends this:

```
During Partition:
  Choose: Availability (AP) or Consistency (CP)

Else (no partition):
  Choose: Latency or Consistency

PACELC notation: PA/EL, PC/EC, PA/EC, PC/EL

Examples:
  DynamoDB: PA/EL  (Available+Low latency, risk stale reads)
  etcd:     PC/EC  (Consistent, higher latency)
  Spanner:  PC/EL  (Consistent globally, low latency via GPS/atomic clocks)
```

### Consistency in Practice: Real Systems

**etcd (Used in Kubernetes)**
- CP system. Uses Raft consensus.
- Writes require quorum (majority of nodes must acknowledge)
- Reads from leader are linearizable; reads from follower may be stale (use `--consistency=l` flag)
- During partition: minority partition refuses writes → API server becomes read-only

**Cassandra**
- AP system. Tunable consistency per operation.
- Consistency levels: ANY, ONE, QUORUM, ALL
- Write to QUORUM + Read from QUORUM = consistent (overlapping reads/writes)
- Write to ONE + Read from ONE = potentially stale

```
Cassandra tunable consistency:
Write to N nodes, Read from R nodes, Replication factor = RF

For consistency: W + R > RF
For performance: W = 1, R = 1 (AP, may see stale)
For strong consistency: W = QUORUM, R = QUORUM (W + R > RF)
```

**DynamoDB**
- Eventually consistent reads by default (lower cost, lower latency)
- Strongly consistent reads available (higher cost, same region)
- Global Tables: multi-region active-active with eventual consistency across regions

**Redis**
- Single primary, async replication to replicas
- Writes acknowledged when primary applies them (not when replicas sync)
- After failover: data written since last replication checkpoint is lost
- Redis Cluster: distributes data across nodes; partitioned requests fail fast (CP-leaning)

### Conflict Resolution in AP Systems

When an AP system allows divergent writes (during partition or concurrent), conflicts must be resolved during reconciliation:

1. **Last Write Wins (LWW)**: Latest timestamp wins. Simple but loses data if clocks are skewed.
2. **Vector Clocks**: Track causality — if write B was causally derived from A, B wins. If concurrent, surface conflict to application.
3. **CRDTs (Conflict-free Replicated Data Types)**: Data structures designed to merge deterministically (counters, sets). Used by Redis Enterprise, Riak.
4. **Application-level merge**: Application defines merge logic (Cassandra LWT, DynamoDB conditional writes).

---

## Example: System Design Decisions

### Choosing a Database Based on CAP Requirements

```
Requirement: Financial ledger — must never show incorrect balance
→ Need: Linearizability
→ Choose: CP system
→ Options: PostgreSQL (synchronous replication), CockroachDB, Google Spanner
→ Accept: Writes fail if DB loses quorum

Requirement: User session store — ok if session appears stale briefly
→ Need: High availability, low latency
→ Choose: AP system
→ Options: Redis (with sentinel/cluster), DynamoDB eventually consistent
→ Accept: Brief staleness after partition heals

Requirement: Shopping cart — merge concurrent adds, don't lose items
→ Need: AP + CRDT-style merge
→ Choose: Cassandra with CRDT-like data model or DynamoDB with conditional writes
→ Accept: Items may be briefly duplicated (tolerable) but never lost

Requirement: Kubernetes cluster state — must always be consistent
→ Need: CP
→ Choose: etcd (Raft consensus)
→ Accept: Cluster becomes read-only if etcd loses quorum
```

### Kubernetes etcd Partition Scenario

```bash
# Simulate: 3-node etcd, node-3 loses network connectivity

# Node 1 and 2 (quorum):
# - Continue accepting writes
# - API server reads/writes succeed

# Node 3 (partitioned minority):
# - Refuses writes (no quorum)
# - Reads return stale data (if not using --linearizable)

# Test:
etcdctl endpoint status --cluster
# node-3: error: context deadline exceeded (unreachable)
# node-1, node-2: healthy, committed index advancing

# After partition heals:
# node-3 syncs with node-1/2 via Raft log replication
# Eventually consistent (within Raft's linearizable guarantee)
```

### Distributed Cache Consistency

```python
# Cache-aside pattern with AP cache (Redis)
# Handles stale reads gracefully

def get_user(user_id: str) -> User:
    # Try cache (AP, may return stale)
    cached = redis.get(f"user:{user_id}")
    if cached:
        return deserialize(cached)
    
    # Cache miss: read from CP database (PostgreSQL)
    user = db.query("SELECT * FROM users WHERE id = %s", user_id)
    
    # Populate cache with TTL (eventual consistency via TTL expiry)
    redis.setex(f"user:{user_id}", 300, serialize(user))
    
    return user

def update_user(user_id: str, data: dict) -> None:
    # Write to CP database first
    db.execute("UPDATE users SET ... WHERE id = %s", user_id)
    
    # Invalidate cache (not update — prevents stale write-back)
    redis.delete(f"user:{user_id}")
    # Next read will populate cache from DB
```

---

## Debugging Scenario

### Problem: After a network partition recovery, some users see old data

**Symptoms**:
- Between 09:15 and 09:23, one AZ had network issues
- After 09:23, some users report seeing "old" account data
- Database team says DB is healthy

**Investigation**:

```bash
# Step 1: Determine what consistency mode the affected service uses
# Check application config for database client settings
grep -r "consistency" service-config/

# Step 2: For DynamoDB, was eventual consistency used?
# If so, replicas in the affected AZ may return stale reads post-partition

# Step 3: Check if there's a caching layer
# Redis: was Redis replica in the partitioned AZ serving reads?
redis-cli -h redis-replica-az2 INFO replication
# master_link_status: down  → was disconnected during partition
# master_last_io_seconds_ago: 480  → was behind for 8 minutes

# Step 4: Determine staleness window
# How old is the data users are seeing?
# If 8 minutes old → matches Redis replica lag during partition

# Step 5: Was read-from-replica enabled?
# Check load balancer or connection pool config
# Many Redis clients have "read_from_replicas" option
```

**Root cause**: The service was configured to read from Redis replicas for load distribution. During the partition, the replica in AZ-2 was disconnected from the primary in AZ-1. After partition healed, the replica caught up, but requests that landed on it during catch-up period returned stale data.

**Fix**: For this use case (account data, must be accurate), disable replica reads. Accept higher primary load. Alternatively, use Redis 6+ with `WAIT` command to confirm replica sync before reading, or move to a CP database for this data.

---

## Interview Questions

1. **Explain the CAP Theorem and why network partition tolerance is essentially mandatory.**

   CAP states a distributed system can have at most two of: Consistency, Availability, Partition Tolerance. Network partitions are inevitable in any real distributed system (hardware failures, network congestion, AWS AZ outages). Therefore, you must tolerate partitions. The real choice is CP (sacrifice availability when partitioned) vs AP (sacrifice consistency when partitioned).

2. **What does etcd use for consensus, and what happens during an etcd partition?**

   etcd uses Raft. A Raft cluster requires a majority quorum for writes. During a partition, the majority partition continues operating normally. The minority partition goes into a read-only or error state. This makes etcd CP: it sacrifices availability (minority partition) to preserve consistency.

3. **Explain eventual consistency and give an example of when it's acceptable.**

   Eventual consistency guarantees that, in the absence of new updates, all replicas will eventually converge. DNS is the classic example — a TTL update propagates slowly, but all resolvers eventually have the correct record. Acceptable for: user profile display, product catalog, recommendation systems, social media timelines. Not acceptable for: financial transactions, inventory counts, authentication tokens.

4. **What are CRDTs and when would you use them?**

   Conflict-free Replicated Data Types are data structures with merge operations that are commutative, associative, and idempotent — so concurrent writes always merge correctly without conflicts. Examples: G-counter (only increments), OR-Set (add/remove with unique tags). Use them in active-active distributed systems where merge logic must be automatic and deterministic (shopping carts, collaborative editing, metrics aggregation).

5. **How does Cassandra achieve tunable consistency?**

   Cassandra uses a replication factor (RF) and per-operation consistency levels. For a write with CL=QUORUM, the coordinator waits for acknowledgment from `(RF/2)+1` replicas before returning success. For read with CL=QUORUM, it reads from `(RF/2)+1` replicas and returns the most recent. If Write CL + Read CL > RF, you're guaranteed to read your own writes (no staleness).

---

## Key Takeaways

- Partitions are inevitable — you're always choosing between CP and AP behavior during a partition
- "Consistency" in CAP means linearizability — much stronger than eventual consistency
- PACELC extends CAP to also consider latency vs consistency tradeoffs in the non-partition case
- Real systems are on a spectrum: etcd (strict CP), Cassandra (tunable), DynamoDB (tunable per operation)
- AP systems require conflict resolution: LWW, vector clocks, CRDTs, or application logic
- Design your consistency requirements first, then choose the data store that satisfies them
- Cache layers (Redis) introduce consistency tradeoffs that must be understood and designed around
