# Kubernetes Networking

## Overview

Kubernetes networking is built on four fundamental rules: every Pod gets a unique IP, all Pods can communicate with all other Pods without NAT, nodes can communicate with all Pods without NAT, and the IP a Pod sees itself as is the same IP others use to reach it. These rules require the CNI plugin to implement a flat IP space across the cluster.

---

## Architecture Diagram

### Traffic Flows

```
External Traffic:
  Internet → LoadBalancer → NodePort → ClusterIP → Pod

Pod-to-Pod (same node):
  Pod-A → veth → bridge/eBPF → veth → Pod-B

Pod-to-Pod (different node):
  Pod-A → veth → eth0 → [CNI overlay/BGP] → eth0 → Pod-B

Pod-to-Service:
  Pod-A → ClusterIP:Port → iptables DNAT → Pod-B:Port

Pod-to-External:
  Pod-A → eth0 → iptables MASQUERADE → NAT Gateway → Internet
```

---

## CNI Comparison

| CNI | Method | NetworkPolicy | L7 Policy | Perf |
|-----|--------|--------------|-----------|------|
| Flannel | VXLAN overlay | No | No | Low |
| Calico | BGP or VXLAN | Yes | No | High |
| Cilium | eBPF | Yes | Yes (HTTP/gRPC) | Highest |
| Weave | Overlay | Yes | No | Medium |

---

## Deep Technical Explanation

### Calico BGP Mode

```bash
# Calico BGP peer configuration
calicoctl get bgppeers
calicoctl get bgpconfiguration

# Check node routing
calicoctl node status
# Calico process is running.
# IPv4 BGP status
# +--------------+-------------------+-------+----------+-------------+
# | PEER ADDRESS |     PEER TYPE     | STATE |  SINCE   |    INFO     |
# +--------------+-------------------+-------+----------+-------------+
# | 10.0.1.6     | node-to-node mesh | up    | 09:02:49 | Established |
# +--------------+-------------------+-------+----------+-------------+

# Node routing table (BGP routes)
ip route show
# 10.244.2.0/26 via 10.0.1.6 dev eth0 proto bird  ← learned from BGP
# 10.244.3.0/26 via 10.0.1.7 dev eth0 proto bird
```

### Cilium eBPF Mode

```bash
# Cilium status
cilium status

# Service backend map (replaces iptables)
cilium bpf lb list
# SERVICE ADDRESS         BACKEND ADDRESS
# 10.96.50.100:8080       10.244.1.15:8080 (active)
#                         10.244.2.20:8080 (active)

# Policy enforcement
cilium policy get
cilium endpoint list

# Hubble flow observability
hubble observe --namespace production --follow
hubble observe --namespace production --verdict DROPPED
hubble observe --pod my-pod --type drop

# Identify what's being dropped and why:
hubble observe --verdict DROPPED --follow --output json | \
  jq '{src: .flow.source.pod_name, dst: .flow.destination.pod_name, reason: .flow.drop_reason}'
```

### IPVS Mode kube-proxy

```bash
# Switch kube-proxy to IPVS mode (more scalable than iptables)
kubectl edit configmap kube-proxy -n kube-system
# mode: "ipvs"
# ipvs:
#   scheduler: rr  # round-robin (or: lc, dh, sh, sed, nq)

# Check IPVS rules
ipvsadm -Ln
# IP Virtual Server version 1.2.1
# Prot LocalAddress:Port Scheduler Flags
#   -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
# TCP  10.96.50.100:8080 rr
#   -> 10.244.1.15:8080             Masq    1      0          0
#   -> 10.244.2.20:8080             Masq    1      0          0
```

---

## Example: Full NetworkPolicy for a 3-Tier App

```yaml
# Tier 1: Frontend — only accepts traffic from ingress controller
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      tier: frontend
  policyTypes: [Ingress, Egress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app.kubernetes.io/name: ingress-nginx
      namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
    ports:
    - port: 3000
  egress:
  - to:
    - podSelector:
        matchLabels:
          tier: api
    ports:
    - port: 8080
  - ports:  # DNS
    - port: 53
      protocol: UDP
---
# Tier 2: API — only from frontend, only to database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      tier: api
  policyTypes: [Ingress, Egress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: frontend
  egress:
  - to:
    - podSelector:
        matchLabels:
          tier: database
    ports:
    - port: 5432
  - ports:
    - port: 53
      protocol: UDP
```

---

## Debugging Scenario

### Problem: Pod cannot reach another pod — NetworkPolicy suspected

```bash
# Step 1: Test connectivity
kubectl exec -it frontend-pod -- nc -zv api-service 8080
# Timeout = blocked somewhere

# Step 2: List NetworkPolicies in both namespaces
kubectl get networkpolicy -n production

# Step 3: Describe the relevant policies
kubectl describe networkpolicy api-policy -n production
# Check: does the ingress rule include frontend pod selector?

# Step 4: Use Cilium Hubble to see drops (if using Cilium)
hubble observe --verdict DROPPED --namespace production

# Step 5: Check if policy is actually enforced by the CNI
# If using Flannel (no NetworkPolicy support), policies are silently ignored!
kubectl get pods -n kube-system | grep flannel
# If Flannel, policies do nothing — need Calico or Cilium

# Step 6: Test with a curl from netshoot
kubectl run --rm -it test --image=nicolaka/netshoot \
  --labels="tier=frontend" -- curl -v http://api-service:8080/health
# Adding the right labels matters if NetworkPolicy selects by label
```

---

## Interview Questions

1. **What are the four Kubernetes networking rules?** Every Pod gets a unique IP. Pods can communicate with all other Pods without NAT. Nodes can communicate with Pods without NAT. A Pod's self-IP equals what others use to reach it. These rules define the contract; CNI plugins implement it.

2. **What is a CNI plugin and how does Kubernetes use it?** CNI (Container Network Interface) is a spec for container network plugins. When kubelet creates a pod, it calls the configured CNI plugin binary with the pod's network namespace path. The CNI plugin configures the network (assigns IP, adds routes, sets up interfaces) and returns the IP. On pod deletion, CNI cleans up.

3. **Why might NetworkPolicy not work even though you've applied it?** The CNI must support NetworkPolicy enforcement. Flannel does not. If using Flannel, policies are silently ignored — they're stored in etcd but no enforcement happens. Calico, Cilium, and Weave enforce NetworkPolicy. Always verify your CNI's capabilities.

4. **How does Cilium differ from traditional kube-proxy + CNI?** Cilium replaces both kube-proxy (using eBPF maps for Service routing) and traditional CNI (using eBPF for pod networking). This provides O(1) Service lookup, L7 policy enforcement (HTTP/gRPC), and full observability via Hubble without any user-space proxies.

---

## Key Takeaways

- Kubernetes networking requires a flat pod IP space — CNI plugins implement this
- NetworkPolicy enforcement is CNI-dependent — Flannel doesn't enforce, Calico and Cilium do
- IPVS mode kube-proxy scales better than iptables for large clusters (O(1) vs O(n) lookup)
- Cilium + Hubble provides the richest observability: per-flow visibility, drop reasons, L7 metrics
- Default-deny NetworkPolicy is the security baseline — then add specific allow rules