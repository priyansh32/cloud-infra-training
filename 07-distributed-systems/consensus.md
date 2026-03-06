# Distributed Consensus

## Overview

Consensus is the problem of getting multiple nodes to agree on a single value despite failures. It underpins etcd (Kubernetes), CockroachDB, Consul, and any system requiring coordination. The two most deployed algorithms are **Raft** (etcd, CockroachDB, Consul) and **Paxos** (Google Spanner, Chubby). Raft was designed explicitly for understandability.

---

## Raft — How It Works

### Leader Election
```
All nodes start as Followers with a randomized election timeout (150–300ms).

If no heartbeat from a leader before timeout:
  Node → Candidate → increments term → RequestVote RPCs to peers

Peer grants vote if:
  1. Candidate's term > peer's current term
  2. Candidate's log is at least as up-to-date as peer's log

Candidate wins if majority of votes received → becomes Leader
Leader sends periodic heartbeats (AppendEntries with empty payload) to prevent new elections
```

### Log Replication
```
Client write → Leader
  1. Leader appends entry to local log
  2. Sends AppendEntries to all followers in parallel
  3. Entry committed when majority (quorum) acknowledge
  4. Leader applies to state machine, responds to client
  5. Followers notified of commit on next AppendEntries

Quorum = ⌊N/2⌋ + 1
  3 nodes → quorum 2 → tolerate 1 failure
  5 nodes → quorum 3 → tolerate 2 failures
  Even numbers add no fault tolerance benefit (4 nodes → quorum 3, same as 3 nodes)
```

### Log Consistency Guarantee
```
If two log entries have the same index AND term, they contain the same command.
Raft's AppendEntries includes previous entry's index+term;
follower rejects if mismatch → leader sends older entries to reconcile.
This guarantees logs are identical up to the commit point.
```

---

## Architecture Diagram

```
5-Node Raft Cluster (tolerates 2 failures):

         ┌─────────────────────────────────────────────────────────┐
         │                                                         │
    [Node A]         [Node B]         [Node C]        [Node D]   [Node E]
    LEADER           Follower         Follower         Follower   Follower
         │               │                │
         │  AppendEntries │  AppendEntries │
         │──────────────>│ ──────────────>│
         │               │ ✓ ack          │ ✓ ack
         │                                │
         │  3 acks received (quorum = 3) → COMMITTED

If Node A dies:
  B,C,D,E: election timeouts fire (randomized)
  Fastest one becomes Candidate → gets votes from 2 others → new Leader
  Cluster operational after one election timeout (~150–300ms)
```

---

## etcd Operations

```bash
# Health check all etcd members
ETCDCTL_API=3 etcdctl endpoint health \
  --cluster \
  --endpoints=https://10.0.1.10:2379,https://10.0.1.11:2379,https://10.0.1.12:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/peer.crt \
  --key=/etc/kubernetes/pki/etcd/peer.key

# Find current leader
etcdctl endpoint status --cluster --write-out=table
# +--------------------------+------------------+---------+---------+-----------+
# |         ENDPOINT         |        ID        | VERSION | DB SIZE |   IS LEADER  |
# +--------------------------+------------------+---------+---------+-----------+
# | https://10.0.1.10:2379   | 8e9e05c52164694d |  3.5.9  |  25 MB  |    true  |
# | https://10.0.1.11:2379   | 91bc3c398fb3c146 |  3.5.9  |  25 MB  |   false  |
# | https://10.0.1.12:2379   | fd422379fda50e48 |  3.5.9  |  25 MB  |   false  |

# Snapshot backup (run on leader)
etcdctl snapshot save /backup/etcd-snapshot-$(date +%Y%m%d-%H%M%S).db \
  --endpoints=https://10.0.1.10:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/peer.crt \
  --key=/etc/kubernetes/pki/etcd/peer.key

# Verify snapshot
etcdctl snapshot status /backup/etcd-snapshot.db --write-out=table

# Check disk latency (etcd is extremely latency-sensitive)
etcdctl check perf
# Minimum disk speed: fsync < 10ms. etcd on HDD = unstable cluster.
# Use NVMe SSD with dedicated etcd nodes.

# Read a key
etcdctl get /registry/deployments/production/api-server

# Watch for changes
etcdctl watch /registry/ --prefix
```

---

## Interview Questions

1. **Explain Raft consensus in 60 seconds.** Raft elects a single leader per term via randomized timeouts. The leader accepts all writes, appends to its log, replicates to followers, and commits once a majority acknowledge. If the leader dies, a follower's timeout fires, it campaigns for votes, wins if it has the most up-to-date log and gets a majority, then becomes leader. Safety: two leaders can never commit in the same term because a majority is required and each node votes once per term.

2. **What happens to a Kubernetes cluster when etcd loses quorum?** The API server can no longer write to etcd — no new scheduling, no config changes, no new pods. Running pods continue running (kubelet is autonomous and doesn't need the API server moment-to-moment), but nothing can change. The cluster is effectively frozen until quorum is restored. This is why 3-node etcd is the minimum for production.

3. **Why does etcd require fast SSDs?** Raft requires a durable `fsync` to disk before acknowledging a log entry. On HDD, fsync takes 10–50ms. etcd's default heartbeat interval is 100ms and election timeout is 1000ms. If fsync takes longer than a heartbeat interval, followers see missed heartbeats and trigger elections, destabilizing the cluster. NVMe SSD reduces fsync to <1ms.

4. **What is the difference between a committed and applied entry in Raft?** Committed means a majority of nodes have the entry in their log — it will never be lost regardless of future failures. Applied means the leader has executed the entry against its state machine and the result is visible. Followers apply committed entries asynchronously. A client gets a response only after the entry is applied, not just committed.

5. **How many nodes do you need to tolerate f failures?** 2f+1 nodes. For f=1: 3 nodes. For f=2: 5 nodes. Even numbers provide no benefit: 4 nodes need quorum of 3, which also fails if 2 nodes are down — identical fault tolerance to 3 nodes at higher cost.

---

## Key Takeaways

- Consensus requires a quorum (majority) to commit — this is the fundamental trade-off between availability and consistency
- Raft uses a strong leader model: all writes go through the leader, simplifying reasoning
- etcd losing quorum freezes the Kubernetes control plane — running workloads continue, but no changes are possible
- 3-node etcd tolerates 1 failure; 5-node tolerates 2 — choose based on your availability requirements
- etcd demands fast storage: NVMe SSD with fsync latency <10ms; dedicated nodes in production
- Raft and Paxos solve the same problem; Raft is more understandable and is used in etcd, CockroachDB, Consul
