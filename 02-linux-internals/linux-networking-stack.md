# Linux Networking Stack

## Overview

The Linux networking stack is the foundation upon which all cloud networking is built. VPC networking, Kubernetes CNI plugins, iptables-based Service routing, and eBPF packet processing all run in the Linux kernel on the compute nodes you operate. Understanding how packets flow through the kernel is essential for debugging complex networking issues that span multiple abstraction layers.

---

## Why It Matters

- Kubernetes `kube-proxy` uses iptables/IPVS — understanding these is required to debug Service connectivity
- CNI plugins (Calico, Cilium, Flannel) manipulate network namespaces, veth pairs, bridges, and routes
- Container networking IS Linux networking: network namespaces + veth pairs + bridges + routes + iptables
- Performance tuning requires understanding kernel buffers, NAPI polling, and receive side scaling

---

## Architecture Diagram

### Packet Receive Path

```
NIC Hardware
    │ (DMA → ring buffer)
    ▼
[NIC Interrupt → NAPI poll]
    │
    ▼
[XDP hook]  ← eBPF programs: earliest hook, line rate
    │
    ▼
[tc ingress hook]  ← Traffic Control eBPF/filters
    │
    ▼
[iptables PREROUTING]
    │  ← DNAT rules (kube-proxy Service rules live here)
    ▼
[Route lookup: local or forward?]
    │
    ├── LOCAL → iptables INPUT → socket buffer → app recv()
    │
    └── FORWARD → iptables FORWARD → POSTROUTING → outbound NIC
```

### Container Network Namespace Architecture

```
HOST NAMESPACE                         CONTAINER NAMESPACE
───────────────────────────            ─────────────────────────
eth0 (real NIC, 10.0.1.5)             eth0 (10.244.1.15)
  │                                      │
cni0 bridge (10.244.1.1)               app process
  │
vethXXXXXX ─────────────── veth0 (in container)

Pod-to-pod (same node):
  pod-a → veth → cni0 bridge → veth → pod-b

Pod-to-pod (different node):
  pod-a → veth → cni0 → eth0 → [CNI overlay/BGP] → eth0 on node-2 → pod-b
```

---

## Deep Technical Explanation

### Network Namespaces

Linux network namespaces provide isolated network stacks. Each has its own interfaces, routing table, iptables rules, and socket table.

```bash
# Create and inspect namespaces
ip netns add myns
ip netns list
ip netns exec myns ip addr show

# Create veth pair
ip link add veth0 type veth peer name veth1

# Move one end into namespace
ip link set veth1 netns myns

# Configure each end
ip addr add 192.168.100.1/24 dev veth0
ip link set veth0 up
ip netns exec myns ip addr add 192.168.100.2/24 dev veth1
ip netns exec myns ip link set lo up
ip netns exec myns ip link set veth1 up

# Test
ip netns exec myns ping 192.168.100.1
```

### iptables Tables and Chains

```
Tables (processing order): raw → mangle → nat → filter

Packet flow:
PREROUTING → [routing] → INPUT (local) or FORWARD
                              OUTPUT → POSTROUTING

kube-proxy NAT rules:
  PREROUTING: -d <ClusterIP>:Port -j KUBE-SVC-XXXX
  KUBE-SVC-XXXX: 33% chance → KUBE-SEP-ENDPOINT1
                 50% chance → KUBE-SEP-ENDPOINT2
                 100%       → KUBE-SEP-ENDPOINT3
  KUBE-SEP-ENDPOINT1: -j DNAT --to-destination <PodIP>:Port
```

```bash
# View kube-proxy Service rules
iptables -t nat -L KUBE-SERVICES -n --line-numbers
iptables -t nat -L KUBE-SVC-XXXXXXXX -n -v

# View POSTROUTING (SNAT/MASQUERADE)
iptables -t nat -L POSTROUTING -n -v

# Trace packet through iptables (kernel must have LOG target)
iptables -t raw -A PREROUTING -s 10.244.0.0/16 -j TRACE
xtables-monitor --trace
```

### eBPF — Modern Kernel Extension

eBPF programs run safely in the kernel without modifying kernel source. Cilium uses eBPF to replace iptables entirely:

```
iptables kube-proxy:
  O(n) chain traversal per packet
  Grows linearly with Services/Endpoints
  No visibility into what's being dropped

Cilium eBPF:
  O(1) hash map lookup per packet
  XDP hook: packet processed before sk_buff allocation
  Full visibility: Hubble observability layer
  L7 awareness: HTTP method, path, gRPC service
```

---

## Example Commands

```bash
# Network interface diagnostics
ip -s link show               # with packet/byte/error statistics
ethtool eth0                  # speed, duplex, link status
ethtool -S eth0               # NIC-level statistics (rx_dropped, tx_errors)
ethtool -g eth0               # ring buffer sizes

# TCP socket inspection
ss -tulnp                     # listening sockets
ss -tnp state established     # established with process
ss -tni 'dst 10.0.0.1'       # extended info (cwnd, rtt, etc.)
ss -s                         # summary

# Routing
ip route show
ip route get 8.8.8.8          # routing decision for specific dest
ip rule show                  # policy routing rules

# ARP
ip neigh show
arp -n

# Bridge
bridge link show
bridge fdb show               # MAC table

# Capture
tcpdump -i any -nn -w /tmp/cap.pcap
tcpdump -i eth0 'tcp port 8080' -nn
# Read: tcpdump -r /tmp/cap.pcap -nn
```

---

## Debugging Scenario

### Problem: Kubernetes Service unreachable from pod

**Symptoms**: `curl http://my-svc.ns.svc.cluster.local` times out. DNS resolves fine.

```bash
# Step 1: Verify iptables rule exists
iptables -t nat -L KUBE-SERVICES -n | grep <ClusterIP>
# If missing → kube-proxy not running or crashed

# Step 2: Check kube-proxy
kubectl get pods -n kube-system -l k8s-app=kube-proxy
kubectl logs -n kube-system kube-proxy-xxxxx

# Step 3: Verify endpoints exist
kubectl get endpoints my-svc -n ns
# If empty → no ready pods matching selector

# Step 4: Manually trace iptables
iptables -t nat -L KUBE-SVC-XXXXXX -n
# Look for DNAT rules to pod IPs

# Step 5: Check NetworkPolicy
kubectl get networkpolicy -n ns

# Step 6: Test at pod IP level (bypass Service)
kubectl exec -it debug-pod -- curl http://<pod-ip>:8080
```

---

## Interview Questions

1. **How does a container get its network interface and IP?** kubelet calls the CNI plugin → CNI creates a network namespace, creates a veth pair, moves one end into the container namespace, assigns an IP, sets up routes on the host so the pod IP is reachable.

2. **How does kube-proxy implement Services using iptables?** Creates probability-based DNAT rules in the nat table PREROUTING chain. ClusterIP:Port is matched and DNATted to a randomly-selected endpoint Pod IP:Port. Return traffic is un-NATted via conntrack.

3. **What is the advantage of Cilium over kube-proxy?** Cilium uses eBPF hash maps for O(1) Service lookup (vs O(n) iptables). Attaches at XDP for early packet processing. Provides L7 visibility and policy without user-space proxies. Hubble provides per-flow observability with drop reasons.

4. **What is VXLAN and why is it used in Kubernetes?** VXLAN encapsulates L2 frames in UDP packets. Flannel and Calico (in VXLAN mode) use it to create an overlay network where pods on different nodes can communicate without requiring the physical network to know about pod CIDRs. The VTEP (VXLAN Tunnel Endpoint) on each node encapsulates/decapsulates traffic.

---

## Key Takeaways

- Container networking uses Linux network namespaces, veth pairs, bridges, routes, and iptables
- kube-proxy programs iptables DNAT rules for Service routing — large clusters hit iptables scaling limits
- eBPF (Cilium) provides O(1) Service lookup, L7 policy, and rich observability — preferred for production
- `ss`, `ip`, `tcpdump`, `iptables -t nat -L` are essential debugging tools
- NetworkPolicy enforcement is CNI-dependent — not all CNIs enforce it
