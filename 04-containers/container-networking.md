# Container Networking

## Overview

Container networking is built entirely on Linux primitives: network namespaces, veth pairs, bridges, iptables, and routing. Understanding how Docker's default bridge network works, how containers communicate across hosts, and how Kubernetes CNI plugins extend these primitives is essential for debugging container connectivity issues and designing secure multi-service architectures.

---

## Architecture Diagram

### Docker Bridge Network

```
Host Network Namespace
─────────────────────────────────────────────────────────
eth0 (host NIC: 192.168.1.10)
  │
  │ (iptables MASQUERADE for container-to-internet)
  │
docker0 (bridge: 172.17.0.1/16)
  │
  ├── veth1234567 (host end of container-1 veth)
  │       └── eth0 in container-1 (172.17.0.2)
  │
  └── veth89abcde (host end of container-2 veth)
          └── eth0 in container-2 (172.17.0.3)

container-1 → container-2: via docker0 bridge (L2)
container-1 → internet: 172.17.0.2 → docker0 → iptables MASQUERADE → 192.168.1.10 → internet
internet → container-1: iptables DNAT (port publishing) on eth0
```

### Kubernetes Multi-Node Pod Networking

```
Node 1 (10.0.1.5)                      Node 2 (10.0.1.6)
────────────────────                    ────────────────────
Pod A (10.244.1.10)                   Pod B (10.244.2.10)
  │ veth                                  │ veth
cni0 bridge (10.244.1.1)              cni0 bridge (10.244.2.1)
  │                                       │
eth0 (10.0.1.5)                       eth0 (10.0.1.6)
  │                                       │
  └──────── VXLAN/BGP/direct ─────────────┘

Route on Node 1:
  10.244.2.0/24 via 10.0.1.6  (BGP or overlay)
```

---

## Deep Technical Explanation

### Docker Network Modes

```bash
# bridge (default): isolated bridge network, NAT to host
docker run --network bridge my-image

# host: share host network namespace (no isolation, max performance)
docker run --network host my-image
# Pod sees all host interfaces; port conflicts possible; used for monitoring agents

# none: no networking
docker run --network none my-image

# custom bridge (preferred for container-to-container):
docker network create --driver bridge --subnet 172.20.0.0/16 mynet
docker run --network mynet --name api my-api
docker run --network mynet --name db postgres
# Container 'api' can reach 'db' by name (built-in DNS)

# overlay (Docker Swarm / multi-host):
docker network create --driver overlay --attachable myoverlay
```

### Container DNS

Docker embeds a DNS server at `127.0.0.11` for user-defined bridge networks:

```bash
# Inside a container on a user-defined network:
cat /etc/resolv.conf
# nameserver 127.0.0.11
# options ndots:0

# Lookup container by name:
nslookup api 127.0.0.11
# Returns: 172.20.0.2 (the API container's IP)

# Docker DNS does NOT work on the default bridge network
# That's a key reason to always use user-defined networks
```

### Port Publishing Internals

```bash
docker run -p 8080:80 nginx

# Creates iptables rules:
# iptables -t nat -A DOCKER -p tcp --dport 8080 -j DNAT --to-destination 172.17.0.2:80
# iptables -t filter -A DOCKER -d 172.17.0.2/32 -p tcp --dport 80 -j ACCEPT

# Check:
iptables -t nat -L DOCKER -n
```

### Kubernetes Service Networking (kube-proxy iptables)

```bash
# For a Service: my-svc (ClusterIP: 10.96.50.100, port 8080)
# Endpoints: 10.244.1.10:8080, 10.244.2.10:8080

# Chain structure:
KUBE-SERVICES → KUBE-SVC-XXXXX (matches ClusterIP:port)
KUBE-SVC-XXXXX → KUBE-SEP-YYYY (50% probability → endpoint 1)
KUBE-SVC-XXXXX → KUBE-SEP-ZZZZ (100% probability → endpoint 2)
KUBE-SEP-YYYY  → DNAT to 10.244.1.10:8080
KUBE-SEP-ZZZZ  → DNAT to 10.244.2.10:8080

# Inspect:
iptables -t nat -L KUBE-SERVICES -n | grep 10.96.50.100
iptables -t nat -L KUBE-SVC-XXXXX -n
```

---

## Example Commands

```bash
# Docker network inspection
docker network ls
docker network inspect bridge
docker network inspect mynet

# Container network debugging
docker exec -it my-container ip addr show
docker exec -it my-container ip route show
docker exec -it my-container ss -tulnp
docker exec -it my-container nslookup other-service

# Capture traffic between containers (from host)
# Find veth pair for container
CONTAINER_PID=$(docker inspect --format '{{.State.Pid}}' my-container)
nsenter -t $CONTAINER_PID -n ip link
# Identify veth index, find on host:
ip link | grep "^<veth_index>:"
tcpdump -i veth1234567 -nn

# Kubernetes network debugging
kubectl exec -it my-pod -- ip addr
kubectl exec -it my-pod -- ip route
kubectl exec -it my-pod -- ss -tulnp
kubectl exec -it my-pod -- nslookup my-service
kubectl exec -it my-pod -- curl -v http://my-service:8080/health

# Run netshoot debug container (has all network tools)
kubectl run netshoot --rm -it --image=nicolaka/netshoot -- bash
```

---

## Debugging Scenario

### Problem: Container A cannot reach Container B on custom port

```bash
# Step 1: Verify containers are on same network
docker inspect container-a | grep Networks
docker inspect container-b | grep Networks
# Must be on same network for DNS resolution

# Step 2: DNS resolution
docker exec -it container-a nslookup container-b
# If fails: wrong network, or using default bridge (no DNS)

# Step 3: Port connectivity
docker exec -it container-a nc -zv container-b 8080
# If times out: check container-b is actually listening

# Step 4: What is container-b listening on?
docker exec -it container-b ss -tulnp
# Is it listening on 0.0.0.0:8080 or 127.0.0.1:8080?
# If 127.0.0.1: only accessible from within the container itself

# Step 5: Check Docker network routing
docker network inspect mynet | grep -A5 Containers
```

---

## Interview Questions

1. **How does Docker container-to-container networking work on a single host?** On a user-defined bridge network, Docker creates a bridge interface (like a virtual switch). Each container gets a veth pair — one end in the container namespace (eth0), one end attached to the bridge. Traffic between containers flows through the bridge at L2. Docker's embedded DNS resolves container names to IPs within the network.

2. **Why can't containers on the default Docker bridge network resolve each other by name?** The embedded DNS resolver is only available on user-defined bridge networks. The default `bridge` network uses a legacy mode without DNS. This is a key reason Docker recommends user-defined networks for multi-container applications.

3. **How does Kubernetes pod-to-pod networking work across different nodes?** The CNI plugin ensures each node knows how to reach every pod CIDR on other nodes. Flannel uses VXLAN encapsulation (overlay). Calico can use BGP to advertise pod CIDRs to the physical network (no encapsulation). Cilium uses eBPF with optional VXLAN or direct routing. All pods on all nodes share a flat IP space — any pod can reach any other directly.

4. **What is a Kubernetes Service and how is it implemented?** A Service is a stable virtual IP (ClusterIP) that load-balances to a set of pods selected by label selector. kube-proxy watches Service and EndpointSlice objects and programs iptables (or IPVS/eBPF) DNAT rules on every node. When a pod sends traffic to the ClusterIP, iptables redirects it to a random healthy endpoint pod IP.

---

## Key Takeaways

- Docker networking uses veth pairs, bridges, iptables, and DNS — all standard Linux primitives
- Always use user-defined bridge networks in Docker — enables DNS resolution between containers
- Kubernetes uses a flat pod IP space across all nodes — CNI plugins implement the routing
- kube-proxy implements Services via iptables DNAT rules on every node
- For debugging: `ip addr`, `ip route`, `ss`, `nslookup`, `nc` inside containers; `iptables -t nat -L`, `tcpdump` on the host