# Kubernetes Architecture

## Overview

Kubernetes is a container orchestration platform that automates deployment, scaling, and operations of containerized applications. Understanding its architecture is not optional for platform engineers — you need to reason about what happens when a pod is scheduled, why a node goes NotReady, where certificates are stored, and how the control plane communicates with the data plane.

Kubernetes follows a **declarative model**: you describe desired state; Kubernetes continuously reconciles actual state toward desired state. Every component is a control loop watching the API server.

---

## Why It Matters in Cloud Infrastructure

- **Platform teams own the Kubernetes control plane** — you must understand what breaks and how to fix it
- **Security posture** starts with understanding etcd encryption, RBAC, admission webhooks, and network policy enforcement
- **Debugging** production incidents requires tracing the path from API server → scheduler → kubelet → container runtime
- **Upgrade planning** requires knowing which components are version-skew tolerant
- **Autoscaling** (HPA, VPA, Cluster Autoscaler) requires understanding the metrics pipeline

---

## Architecture Diagram

### Control Plane and Data Plane

```
┌─────────────────────────── CONTROL PLANE ───────────────────────────────┐
│                                                                           │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│   │  API Server  │◄───│  etcd        │    │  Controller Manager      │  │
│   │  (kube-      │    │  (distributed│    │  - ReplicaSet Controller │  │
│   │   apiserver) │    │   KV store)  │    │  - Node Controller       │  │
│   └──────┬───────┘    └──────────────┘    │  - Deployment Controller │  │
│          │                                 └──────────────────────────┘  │
│          │                                                                │
│   ┌──────▼──────────────────────────────────────────────────────────┐    │
│   │  Scheduler (kube-scheduler)                                      │    │
│   │  - Watches for unscheduled pods                                  │    │
│   │  - Ranks nodes: resources, affinity, taints/tolerations          │    │
│   └──────────────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────────────┘
                              │
              API Server watches/notifies via watches
                              │
┌─────────────────────── DATA PLANE (Nodes) ──────────────────────────────┐
│                                                                           │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │  Node (EC2/VM)                                                    │    │
│  │                                                                    │    │
│  │   ┌─────────┐   ┌──────────────┐   ┌──────────────┐             │    │
│  │   │ kubelet │   │  kube-proxy  │   │  Container   │             │    │
│  │   │         │   │  (iptables/  │   │  Runtime     │             │    │
│  │   │ manages │   │   IPVS/eBPF) │   │  (containerd │             │    │
│  │   │  pods   │   │              │   │   or cri-o)  │             │    │
│  │   └─────────┘   └──────────────┘   └──────────────┘             │    │
│  │                                                                    │    │
│  │   ┌────────┐ ┌────────┐ ┌────────┐                              │    │
│  │   │  Pod   │ │  Pod   │ │  Pod   │  ← actual workloads          │    │
│  │   └────────┘ └────────┘ └────────┘                              │    │
│  └──────────────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────────────┘
```

### Pod Scheduling Flow

```
kubectl apply -f pod.yaml
        │
        ▼
[API Server] validates, stores in etcd
        │
        ▼
[Scheduler] watches: new pod with .spec.nodeName == ""
        │
        │  Filter phase: remove nodes that don't satisfy:
        │    - resources (CPU, memory, ephemeral storage)
        │    - node selectors / affinity
        │    - taints/tolerations
        │    - volume topology
        │
        │  Score phase: rank remaining nodes by:
        │    - LeastRequestedPriority (spread load)
        │    - BalancedResourceAllocation
        │    - ImageLocalityPriority
        │    - InterPodAffinity
        │
        ▼
[API Server] pod.spec.nodeName = "node-3" (written to etcd)
        │
        ▼
[kubelet on node-3] watches: pod assigned to me
        │
        ├── Pull image (if not cached)
        ├── Create pod sandbox (pause container → network namespace)
        ├── Call CNI plugin → assign IP, set up routes
        ├── Create init containers (in order)
        ├── Create main containers
        └── Start probes (liveness, readiness, startup)
```

---

## Deep Technical Explanation

### etcd: The Source of Truth

etcd is a distributed key-value store implementing the Raft consensus algorithm. It stores all Kubernetes state: pod definitions, node registrations, secrets, config maps, RBAC rules, etc.

**Key properties**:
- **Linearizable reads/writes**: Every operation sees the most recent committed state
- **Raft quorum**: Write requires majority of etcd members (>N/2). 3-node etcd can tolerate 1 failure; 5-node can tolerate 2.
- **Watch API**: Clients subscribe to changes via long-poll watches. API server uses this to propagate changes efficiently.
- **Compaction**: etcd periodically compacts old revisions to reclaim space. Failure to compact = disk full = API server down.

```bash
# etcdctl commands (requires certs)
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/pods/production/my-pod -w json

# Check etcd health
etcdctl endpoint health --cluster
etcdctl member list

# Backup
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db
```

### API Server

The kube-apiserver is the central hub of Kubernetes. Every component communicates exclusively through it. Key responsibilities:

1. **Authentication**: Who is making this request? (certificates, service account tokens, OIDC)
2. **Authorization**: Are they allowed? (RBAC, ABAC, Webhook)
3. **Admission Control**: Mutating webhooks (modify requests) then Validating webhooks (reject requests)
4. **Persistence**: Write to etcd
5. **Watch distribution**: Notify watchers of changes

**Request flow through API server**:
```
Request
  → AuthN (cert/token/OIDC)
  → AuthZ (RBAC check)
  → Mutating Admission Webhooks (OPA/Gatekeeper, etc.)
  → Object Schema Validation
  → Validating Admission Webhooks
  → Write to etcd
  → Return response
```

### Controller Manager

Runs all built-in controllers as goroutines:
- **ReplicaSet Controller**: Ensures desired replica count
- **Deployment Controller**: Manages rollouts/rollbacks
- **Node Controller**: Marks nodes NotReady after timeout (default 40s), evicts pods after longer timeout (default 5min)
- **Service Account Controller**: Creates default service accounts
- **EndpointSlice Controller**: Populates endpoint information for services

Each controller runs a reconcile loop:
```
for {
    desired = GetDesiredState()
    actual  = GetActualState()
    if desired != actual {
        Reconcile(desired, actual)
    }
    sleep(interval)
}
```

### kubelet

The kubelet runs on every node and is responsible for making the pods on its node match the state declared in the API server.

Key responsibilities:
- Registers the node with the API server
- Watches for pods assigned to its node
- Manages container lifecycle via CRI (Container Runtime Interface)
- Reports node/pod status back to API server
- Runs configured probes (liveness, readiness, startup)
- Manages volumes, secrets, config maps as files/env vars

**kubelet does NOT use the API server for internal decisions** — it caches pod specs locally. This is why Kubernetes data plane continues to function even if the control plane is temporarily unavailable: running pods keep running.

### kube-proxy

Implements Service networking. Watches Service and EndpointSlice objects and programs the local network accordingly.

Modes:
- **iptables** (default): Creates DNAT rules per Service/Endpoint. O(n) rules — degrades at >5000 Services.
- **IPVS**: Uses kernel IPVS (hash tables). O(1) lookup. Scales to tens of thousands of Services.
- **eBPF (Cilium)**: Bypasses kube-proxy entirely. Highest performance, full observability.

### CRI (Container Runtime Interface)

Kubernetes communicates with container runtimes via the CRI gRPC interface. Supported runtimes:
- **containerd**: Default in most distributions. Lightweight, high-performance.
- **CRI-O**: Kubernetes-specific runtime, OCI-compliant.
- **Docker**: Removed in Kubernetes 1.24 (used via dockershim bridge, now external).

```bash
# Interact with containerd directly
crictl ps           # List containers
crictl inspect <id> # Container details
crictl logs <id>    # Container logs
crictl images       # List images

# containerd namespaces (Kubernetes uses k8s.io namespace)
ctr -n k8s.io containers list
```

### Kubernetes PKI

Kubernetes ships with a full PKI. Certificate locations on control plane node:

```
/etc/kubernetes/pki/
├── ca.crt / ca.key              ← Cluster CA
├── apiserver.crt / apiserver.key ← API server cert
├── apiserver-kubelet-client.crt  ← API server → kubelet auth
├── front-proxy-ca.crt           ← API aggregation layer CA
├── sa.pub / sa.key              ← Service Account token signing
└── etcd/
    ├── ca.crt / ca.key          ← etcd CA (separate from cluster CA)
    ├── server.crt / server.key  ← etcd server cert
    └── peer.crt / peer.key      ← etcd peer communication
```

All component communication uses mutual TLS. Certificate rotation is handled by `kubeadm certs renew` or cert-manager for workload certs.

---

## Example Commands

### Control Plane Health

```bash
# Check control plane component status
kubectl get componentstatuses  # deprecated but still works
kubectl get --raw='/healthz?verbose'

# API server audit logs
kubectl logs -n kube-system kube-apiserver-<node> | grep audit

# etcd cluster health
kubectl exec -n kube-system etcd-<node> -- etcdctl \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key \
  endpoint health --cluster

# Check controller manager leader election
kubectl get lease -n kube-system kube-controller-manager

# Check scheduler leader
kubectl get lease -n kube-system kube-scheduler
```

### Node Management

```bash
# Node status
kubectl get nodes -o wide
kubectl describe node node-name

# Cordon (stop scheduling new pods)
kubectl cordon node-name

# Drain (evict all pods, cordon node)
kubectl drain node-name \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --grace-period=60

# Uncordon (re-enable scheduling)
kubectl uncordon node-name

# Debug node via ephemeral container
kubectl debug node/node-name -it \
  --image=nicolaka/netshoot

# View node resource allocation
kubectl describe node node-name | grep -A10 "Allocated resources"
```

### Pod Scheduling Analysis

```bash
# Why isn't this pod scheduling?
kubectl describe pod unscheduled-pod | grep -A20 Events
# Look for: Insufficient cpu/memory, node selector mismatch, taints

# See taint on node
kubectl describe node node-name | grep Taint

# Add toleration to pod
kubectl patch deployment my-app -p '
{
  "spec": {
    "template": {
      "spec": {
        "tolerations": [{
          "key": "dedicated",
          "operator": "Equal",
          "value": "gpu",
          "effect": "NoSchedule"
        }]
      }
    }
  }
}'

# Force pod to specific node
kubectl patch pod my-pod -p '{"spec":{"nodeName":"node-3"}}'
```

---

## Debugging Scenario

### Problem: Node shows NotReady — pods being evicted

**Symptoms**:
- `kubectl get nodes` shows `node-5 NotReady`
- Pods on node-5 being evicted to other nodes
- No obvious resource pressure

**Investigation**:

```bash
# Step 1: Check node conditions
kubectl describe node node-5 | grep -A30 "Conditions:"
# Look for: MemoryPressure, DiskPressure, PIDPressure, NetworkUnavailable

# Step 2: Check kubelet logs on the node
ssh node-5
journalctl -u kubelet --since "10 minutes ago" | tail -100
# Common errors:
# "PLEG is not healthy" → kubelet can't list containers → runtime issue
# "node lease expired" → kubelet couldn't renew lease → API server connectivity
# "disk pressure" → disk full

# Step 3: Check container runtime
systemctl status containerd
crictl info
# If containerd is down, kubelet can't reconcile pods → NotReady

# Step 4: Check disk usage
df -h
du -sh /var/lib/containerd  # image/container storage
du -sh /var/log             # log files

# Step 5: Check node resource usage
kubectl top node node-5
# If not available: SSH and run: free -m, top

# Step 6: Check if it's a network issue (kubelet can't reach API server)
curl -k https://<apiserver>:6443/healthz

# Step 7: Check node lease renewal
kubectl get lease -n kube-node-lease node-5
# lastRenewTime should update every 10s
```

**Root cause**: `/var/lib/containerd` disk was 95% full due to stale images. Kubelet reported DiskPressure, which triggered pod eviction. Node went NotReady when kubelet couldn't write to disk.

**Fix**:
```bash
# Remove unused images
crictl rmi --prune

# Add image GC policy to kubelet config
# /etc/kubernetes/kubelet-config.yaml
imageGCHighThresholdPercent: 85
imageGCLowThresholdPercent: 75
```

---

## Interview Questions

1. **What happens when you run `kubectl apply -f pod.yaml`?**

   kubectl serializes the manifest and sends a POST to the API server → AuthN (your kubeconfig cert) → AuthZ (RBAC) → Admission webhooks → etcd write → API server returns 200 → Scheduler watches unbound pods, selects a node, updates pod.spec.nodeName → kubelet on that node watches pods assigned to it, calls CRI to create containers, sets up CNI networking, starts probes.

2. **What is the Raft quorum requirement for etcd, and why does it matter?**

   Raft requires a majority (quorum) for writes. A 3-node etcd can tolerate 1 failure (2/3 quorum). A 5-node can tolerate 2 failures. If quorum is lost, etcd enters read-only mode — the API server can read but not write, so no new pods can be created or deployments updated. Running etcd with 2 nodes provides no additional fault tolerance over 1 node.

3. **What is the difference between a liveness probe and a readiness probe?**

   Liveness: If it fails, kubelet kills and restarts the container. Detects deadlocks. Readiness: If it fails, the pod is removed from Service endpoints. Detects temporary unavailability (startup, temporary backend failures). Startup probe: Alternative to high `initialDelaySeconds` — disables liveness/readiness until it succeeds, for slow-starting apps.

4. **How does the Kubernetes scheduler make a scheduling decision?**

   Two phases: Filter removes nodes that don't satisfy hard requirements (resources, selectors, taints, topology). Score ranks remaining nodes by plugins (LeastRequested, BalancedResourceAllocation, ImageLocality, InterPodAffinity). Highest-scored node wins. If a tie exists, a random node is selected.

5. **What is a DaemonSet and how is it different from a Deployment?**

   DaemonSet runs exactly one pod per node (matching node selector). Used for node-level agents: log collectors (Fluentd), monitoring agents (Datadog), CNI plugins (Calico node), security agents. Deployment manages a replica count across the cluster with no node affinity guarantees.

6. **Explain leader election in Kubernetes. Why does it matter?**

   The controller manager and scheduler are stateless but must run as singletons (running two schedulers simultaneously could create conflicts). They use Kubernetes Lease objects for leader election: each instance tries to acquire a Lease; only the leader runs reconciliation. If the leader dies, another instance acquires the Lease within seconds.

---

## Key Takeaways

- etcd is the source of truth — all Kubernetes state lives there; protecting and backing up etcd is job #1
- Every component communicates via the API server — it's the central nervous system
- The kubelet is the node agent — it's responsible for running pods and reporting status
- Controllers are reconciliation loops — they continuously drive actual state toward desired state
- Kubernetes PKI is comprehensive — understand the CA hierarchy for troubleshooting cert issues
- The data plane (running pods) is resilient to control plane outages — pods keep running even if API server is down
- Scheduling decisions are multi-phase: Filter (hard constraints) then Score (preferences)
