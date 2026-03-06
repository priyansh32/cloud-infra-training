# Routing

## Overview

Routing is the process of determining the path that network packets take from source to destination. In cloud infrastructure, routing operates at multiple layers simultaneously: within a host (policy routing, iptables), within a VPC (route tables, Transit Gateway), between clouds or on-premises (BGP, VPN), and within Kubernetes (CNI plugins, kube-proxy). A senior cloud engineer must reason about packet flow at all these levels.

---

## Why It Matters in Cloud Infrastructure

- **Kubernetes networking** is entirely built on Linux routing — CNI plugins manipulate route tables and iptables/eBPF rules
- **VPC routing** controls what traffic can flow between subnets, AZs, VPCs, and on-premises networks
- **BGP** is the protocol used for cloud interconnects, Transit Gateway, and Kubernetes MetalLB/Calico in bare-metal deployments
- **Asymmetric routing** is a common cause of mysterious connection failures in stateful firewall environments
- **ECMP (Equal-Cost Multi-Path)** affects TCP performance and is used in cloud load balancing

---

## Architecture Diagram

### Packet Routing Decision Process (Linux)

```
Incoming Packet
      |
      v
[iptables PREROUTING chain]
      |
      v
[Routing Decision: local or forward?]
      |                    |
      v                    v
[LOCAL delivery]    [FORWARD to another interface]
      |                    |
      v                    v
[iptables INPUT]    [iptables FORWARD chain]
      |                    |
      v                    v
[Application]       [iptables POSTROUTING]
                           |
                           v
                    [Next hop / outbound]
```

### VPC Routing Architecture (AWS)

```
VPC: 10.0.0.0/16
│
├── Public Subnet 10.0.1.0/24
│     Route Table:
│       10.0.0.0/16 → local
│       0.0.0.0/0   → igw-xxxxxxxx (Internet Gateway)
│
├── Private Subnet 10.0.2.0/24
│     Route Table:
│       10.0.0.0/16 → local
│       0.0.0.0/0   → nat-xxxxxxxx (NAT Gateway)
│
└── Database Subnet 10.0.3.0/24
      Route Table:
        10.0.0.0/16 → local
        (no default route = no internet access)

Multi-VPC (Transit Gateway):
VPC-A (10.1.0.0/16) ──┐
VPC-B (10.2.0.0/16) ──┤── Transit Gateway ── VPN/Direct Connect
VPC-C (10.3.0.0/16) ──┘        │
                           TGW Route Table:
                             10.1.0.0/16 → VPC-A attachment
                             10.2.0.0/16 → VPC-B attachment
                             0.0.0.0/0   → VPN attachment
```

---

## Deep Technical Explanation

### Linux Routing Table

Linux maintains multiple routing tables (default: 0, 253=default, 254=main, 255=local). The main table is what `ip route show` displays.

```bash
ip route show
# 10.244.0.0/16 via 10.0.0.1 dev eth0   ← Kubernetes pod CIDR
# 10.0.0.0/8 dev eth0 proto kernel scope link src 10.0.1.5
# 169.254.169.254 via 10.0.0.1           ← AWS metadata endpoint
# default via 10.0.0.1 dev eth0          ← default gateway
```

Routing decision algorithm:
1. **Longest prefix match**: Most specific route wins. `/32` beats `/24` beats `/0`
2. **Metric**: Lower metric wins when prefix length ties
3. **Default route** (`0.0.0.0/0`): Last resort — if no other route matches

### BGP (Border Gateway Protocol)

BGP is the routing protocol of the internet. It's a path-vector protocol where routers advertise reachability to IP prefixes along with the AS path to reach them.

**Key concepts**:
- **AS (Autonomous System)**: A collection of IP prefixes under a single administrative control, identified by an ASN (16 or 32-bit number)
- **eBGP**: BGP between different ASes (e.g., your network ↔ AWS)
- **iBGP**: BGP within the same AS (e.g., multiple route reflectors in your VPC)
- **BGP attributes**: AS_PATH, LOCAL_PREF, MED, NEXT_HOP, COMMUNITIES — used to influence route selection

**In cloud**:
- AWS Direct Connect uses BGP to exchange routes between your on-premises AS and AWS VPC
- Transit Gateway can act as a BGP speaker
- Calico (Kubernetes CNI) uses BGP to distribute pod CIDR routes to physical ToR switches in bare-metal deployments

### Route Selection Algorithm (BGP)

BGP chooses the best path in this priority order:
1. Highest LOCAL_PREF (prefer routes from local AS)
2. Shortest AS_PATH (prefer fewer hops)
3. Lowest ORIGIN (IGP < EGP < incomplete)
4. Lowest MED (metric from peer AS)
5. eBGP over iBGP
6. Lowest IGP cost to next-hop
7. Oldest route (prefer stable)
8. Lowest Router ID

### Kubernetes Routing (CNI)

Each node in Kubernetes has a pod CIDR (e.g., `10.244.1.0/24`). Pods on that node get IPs from that range. The CNI plugin ensures pods on different nodes can communicate:

**Flannel (VXLAN mode)**:
```
Node1 (10.0.0.1): pod CIDR 10.244.1.0/24
Node2 (10.0.0.2): pod CIDR 10.244.2.0/24

Route on Node1:
10.244.2.0/24 via 10.0.0.2 dev flannel.1  ← VXLAN tunnel to Node2
```

**Calico (BGP mode)**:
```
Node1 advertises 10.244.1.0/24 via BGP
Node2 advertises 10.244.2.0/24 via BGP
Each node installs routes learned via BGP directly:
10.244.2.0/24 via 10.0.0.2 dev eth0       ← no encapsulation
```

**Cilium (eBPF mode)**:
No iptables. eBPF programs attached to network interfaces handle routing, load balancing, and policy enforcement at the kernel level. Dramatically lower latency and CPU overhead.

### Policy-Based Routing (PBR)

Standard routing uses only destination IP. Policy routing can route based on:
- Source IP
- Source port
- DSCP/ToS marks
- Input interface

```bash
# Create a routing table for traffic from 10.0.2.0/24
echo "200 custom_table" >> /etc/iproute2/rt_tables

# Route table: all traffic from 10.0.2.0/24 goes via different gateway
ip route add default via 10.0.2.1 table custom_table

# Policy rule: match source IP
ip rule add from 10.0.2.0/24 table custom_table
```

Used in Kubernetes for: routing pod traffic via specific interfaces, multi-homed nodes, VRF isolation.

---

## Example Commands

### Linux Routing

```bash
# Show routing table
ip route show
ip route show table all  # Including policy routing tables

# Add a static route
ip route add 192.168.100.0/24 via 10.0.0.1 dev eth0

# Add route with metric
ip route add default via 10.0.0.1 metric 100

# Delete route
ip route del 192.168.100.0/24

# Trace routing decision for a destination
ip route get 8.8.8.8

# Show policy routing rules
ip rule show

# Show ARP table (L2 → L3 mapping)
ip neigh show

# Flush route cache (rarely needed in modern kernels)
ip route flush cache
```

### Traceroute Variants

```bash
# Standard traceroute (ICMP on most systems, UDP on Linux by default)
traceroute 8.8.8.8

# TCP traceroute (bypasses ICMP filtering)
tcptraceroute api.example.com 443

# MTR (combines traceroute + ping, shows packet loss per hop)
mtr --report api.example.com

# Paris traceroute (uses consistent 5-tuple for ECMP stability)
paris-traceroute api.example.com

# ICMP explicitly
traceroute -I 8.8.8.8
```

### AWS VPC Route Table (CLI)

```bash
# List route tables in VPC
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=vpc-12345678"

# Add route to Transit Gateway
aws ec2 create-route \
  --route-table-id rtb-12345678 \
  --destination-cidr-block 10.2.0.0/16 \
  --transit-gateway-id tgw-12345678

# Add route to NAT Gateway
aws ec2 create-route \
  --route-table-id rtb-12345678 \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-12345678
```

### Kubernetes Network Debugging

```bash
# See routes on a node
kubectl debug node/node-name -it --image=nicolaka/netshoot
# Inside container:
ip route show

# Check CNI configuration
cat /etc/cni/net.d/10-calico.conflist

# See iptables rules (kube-proxy mode)
iptables -t nat -L KUBE-SERVICES -n --line-numbers

# See eBPF programs (Cilium)
cilium bpf lb list
cilium bpf endpoint list
```

---

## Debugging Scenario

### Problem: Pod cannot reach external internet, but can reach other pods

**Symptoms**:
- `curl https://api.github.com` times out from pod
- `curl http://other-pod-service` works fine
- Node itself has internet access

**Investigation**:

```bash
# Step 1: Check the pod's routing table
kubectl exec -it my-pod -- ip route show
# Expected: default via 10.244.1.1 dev eth0
# If missing default route → CNI misconfiguration

# Step 2: Check default gateway reachability
kubectl exec -it my-pod -- ping -c3 10.244.1.1
# If fails → ARP issue or L2 problem

# Step 3: Check if NAT is working (source IP after SNAT)
# From the node, check iptables MASQUERADE rules
iptables -t nat -L POSTROUTING -n -v | grep MASQUERADE
# Should see MASQUERADE rule for pod CIDR outbound traffic

# Step 4: Check NAT Gateway (AWS) or equivalent
# From the pod, what source IP does internet see?
kubectl exec -it my-pod -- curl -s https://api.ipify.org
# Should return node's public IP (or NAT GW IP)
# If returns pod IP → SNAT not happening

# Step 5: Check if NAT Gateway route exists on node subnet
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<subnet>
# Must have 0.0.0.0/0 → nat-xxxxxxxx in private subnet route table

# Step 6: Security group check
# Does the node's security group allow outbound 443?
aws ec2 describe-security-groups --group-ids sg-xxxxxxxx
```

**Root cause**: The private subnet's route table was missing the default route to the NAT Gateway after a Terraform apply that recreated the subnet. Pod → node was fine, but node → internet had no route.

**Fix**: Re-add the NAT Gateway route to the route table.

---

## Interview Questions

1. **Explain longest prefix match routing.**

   When a packet arrives, the routing table is searched for all matching entries. The entry with the longest (most specific) prefix mask wins. `10.0.0.5/32` beats `10.0.0.0/24` beats `0.0.0.0/0`. This allows granular overrides: you can route all traffic to internet via default route but route a specific IP somewhere else.

2. **How does pod-to-pod routing work across nodes in Kubernetes?**

   Each node has a pod CIDR. The CNI plugin is responsible for ensuring cross-node reachability. Flannel uses VXLAN encapsulation (pod packets wrapped in UDP tunnel). Calico uses BGP to advertise pod CIDRs directly to the physical network. Cilium uses eBPF and may use VXLAN or direct routing depending on config.

3. **What is ECMP and what problems can it cause with TCP?**

   Equal-Cost Multi-Path routes traffic across multiple equal-cost paths. Per-packet ECMP reorders packets, which devastates TCP performance. Per-flow ECMP (based on 5-tuple hash) avoids reordering but can cause unequal distribution with "elephant flows." Use `paris-traceroute` to detect ECMP.

4. **What causes asymmetric routing and why does it break stateful firewalls?**

   Asymmetric routing: traffic from A→B takes a different path than B→A. Stateful firewalls track connection state on the interface where the first packet arrived. If the return packet arrives on a different interface, the firewall has no state record and drops it. Solution: synchronize state across firewall instances or ensure symmetric routing via policy routing/route preferences.

5. **How does BGP in AWS Direct Connect work?**

   You establish a BGP session between your on-premises router and AWS Virtual Private Gateway (or Transit Gateway). You advertise your on-premises prefixes to AWS; AWS advertises VPC CIDRs to you. Route selection uses standard BGP attributes — LOCAL_PREF for outbound preference (which AWS path to use), MED for inbound (which on-premises path AWS uses).

6. **What is a "blackhole route" and when do you use it?**

   A blackhole route drops packets matching a prefix, often logging or silently discarding. Used for: DDoS mitigation (RTBH — Remotely Triggered Black Hole), preventing traffic from accidentally routing to wrong destinations, and in Kubernetes to drop traffic to pod CIDRs that don't have pods yet.

---

## Key Takeaways

- Routing decisions use longest prefix match — specific routes override general ones
- Linux uses `ip route`, iptables PREROUTING/POSTROUTING, and policy routing tables
- Kubernetes pod networking is implemented by CNI plugins using routes, iptables, or eBPF
- BGP is used for cloud interconnects, bare-metal Kubernetes, and Transit Gateway routing
- Asymmetric routing breaks stateful firewalls — always verify symmetric paths in complex topologies
- VPC routing is fully controlled via route tables — understand public/private subnet differences
- ECMP provides multipath routing — per-flow (5-tuple) hashing is required to avoid TCP reordering
