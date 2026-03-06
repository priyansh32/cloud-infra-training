# Service Discovery

## Overview

Service discovery is the mechanism by which services find and communicate with each other in a dynamic environment where IPs change constantly (pods restart, nodes come and go). Hard-coded addresses are unworkable at scale. Service discovery provides dynamic, health-aware registration and lookup of service endpoints.

---

## Architecture Diagram

```
Two Models:

Client-Side Discovery:              Server-Side Discovery:
  ServiceA → Registry query           ServiceA → fixed address (LB/DNS)
  Gets [10.1.1.1, 10.1.1.2]          LB queries registry internally
  Client picks one + load balances    LB forwards to healthy backend
  Used by: Eureka + Ribbon, Consul    Used by: K8s Service, AWS ALB, nginx

DNS-Based (Kubernetes):
  ServiceA → nslookup "api-svc.prod.svc.cluster.local"
  CoreDNS returns 10.96.50.100 (ClusterIP)
  Packet → iptables DNAT → one of {10.244.1.5, 10.244.2.7}
```

---

## Kubernetes Service Discovery (CoreDNS)

```bash
# Every Service gets a DNS name automatically:
#   <service>.<namespace>.svc.cluster.local → ClusterIP

# From same namespace — short name works:
curl http://api-service:8080/health

# From different namespace — must qualify:
curl http://api-service.production.svc.cluster.local:8080/health

# Headless Service (clusterIP: None) — returns pod IPs directly:
#   pod-0.my-statefulset.production.svc.cluster.local → 10.244.1.15
#   pod-1.my-statefulset.production.svc.cluster.local → 10.244.2.20

# Debug DNS from a pod
kubectl exec -it debug-pod -- nslookup api-service.production.svc.cluster.local
kubectl exec -it debug-pod -- nslookup api-service.production.svc.cluster.local 10.96.0.10
# 10.96.0.10 is CoreDNS ClusterIP (check: kubectl get svc -n kube-system kube-dns)

# Check /etc/resolv.conf inside a pod (explains ndots:5 behavior)
kubectl exec -it debug-pod -- cat /etc/resolv.conf
# nameserver 10.96.0.10
# search production.svc.cluster.local svc.cluster.local cluster.local
# options ndots:5
# ndots:5 means: if name has < 5 dots, try search domains first
# "api-service" → tries api-service.production.svc.cluster.local first (correct)
# "api.internal.example.com" has 3 dots < 5 → tries search domains first (4 useless queries!)
# Fix: append . to fully-qualified names: "api.internal.example.com."
```

### CoreDNS Configuration
```yaml
# CoreDNS ConfigMap — customize DNS behavior
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health { lameduck 5s }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
          pods insecure
          fallthrough in-addr.arpa ip6.arpa
          ttl 30
        }
        # Forward unknown names to upstream DNS
        forward . /etc/resolv.conf {
          max_concurrent 1000
        }
        # Custom stub zone for on-prem
        # forward corp.internal 10.0.0.53
        cache 30
        loop
        reload
        loadbalance
    }
```

---

## Consul Service Discovery

```hcl
# Consul agent service registration
service {
  name = "api-server"
  id   = "api-server-pod-abc123"
  port = 8080
  tags = ["production", "v1.5", "http"]

  meta = {
    version    = "1.5.0"
    region     = "us-east-1"
  }

  check {
    id       = "api-server-http"
    name     = "HTTP health check"
    http     = "http://localhost:8080/health"
    interval = "10s"
    timeout  = "3s"
    deregister_critical_service_after = "30s"
  }
}
```

```bash
# Consul DNS discovery
dig @127.0.0.1 -p 8600 api-server.service.consul
# Returns: all healthy api-server instance IPs, round-robin

# Consul HTTP API
curl http://127.0.0.1:8500/v1/health/service/api-server?passing=true | jq '.[].Service.Address'

# Filter by tag
curl "http://127.0.0.1:8500/v1/health/service/api-server?passing=true&tag=production"

# KV store (used for config, leader election)
consul kv put config/api-server/log-level DEBUG
consul kv get config/api-server/log-level
consul watch -type=key -key=config/api-server/log-level cat  # Watch for changes
```

---

## AWS Cloud Map

```bash
# Create a namespace
aws servicediscovery create-private-dns-namespace \
  --name production.internal \
  --vpc vpc-12345678 \
  --region us-east-1

# Create a service
aws servicediscovery create-service \
  --name api-server \
  --namespace-id ns-abc123 \
  --dns-config 'NamespaceId=ns-abc123,DnsRecords=[{Type=A,TTL=10}]' \
  --health-check-custom-config FailureThreshold=1

# Register an instance
aws servicediscovery register-instance \
  --service-id srv-abc123 \
  --instance-id i-1234567890abcdef0 \
  --attributes AWS_INSTANCE_IPV4=10.0.1.5,AWS_INSTANCE_PORT=8080,version=v1.5

# Discover instances (API)
aws servicediscovery discover-instances \
  --namespace-name production.internal \
  --service-name api-server \
  --max-results 10 \
  --query-parameters healthStatus=HEALTHY

# DNS-based discovery automatically works:
nslookup api-server.production.internal
# Returns all healthy instance IPs
```

---

## Interview Questions

1. **Explain client-side vs server-side service discovery.** Client-side: the calling service queries a registry (Consul, Eureka) directly, gets a list of healthy instances, and load-balances itself. Server-side: the calling service sends to a fixed address (LB/DNS); the infrastructure queries the registry and routes to a healthy instance. Client-side: more flexible, client controls load balancing logic. Server-side: simpler client, centralizes routing decisions.

2. **How does Kubernetes DNS service discovery work end-to-end?** CoreDNS runs as a Deployment in `kube-system`, watching Service objects and creating DNS records. A pod's `/etc/resolv.conf` points to CoreDNS's ClusterIP with search domains. When a pod queries `api-service`, the OS resolver tries `api-service.production.svc.cluster.local` first (due to search domains), CoreDNS resolves it to the Service's ClusterIP, and kube-proxy's iptables rules DNAT the packet to a healthy pod IP.

3. **What is a headless Service and when do you use it?** A headless Service (`clusterIP: None`) returns individual pod IPs via DNS instead of a virtual IP. Used for: StatefulSets (direct pod addressing: `pod-0.svc.ns.svc.cluster.local`), Cassandra/Kafka peer discovery, and any application that needs to know peer IPs directly for cluster formation. The application performs its own load balancing or peer selection.

4. **Why does the `ndots:5` setting in Kubernetes cause DNS performance issues and how do you fix it?** With `ndots:5`, any name with fewer than 5 dots triggers up to 4 search domain lookups before trying the name as-is. A query for `api.example.com` (3 dots) tries `api.example.com.production.svc.cluster.local`, `api.example.com.svc.cluster.local`, `api.example.com.cluster.local`, then finally `api.example.com`. This adds 3 failed DNS queries on the critical path. Fix: use FQDNs with a trailing dot (`api.example.com.`) to bypass search domain resolution.

5. **When would you use Consul over Kubernetes native service discovery?** Consul shines in hybrid/multi-cloud environments where services run on VMs, bare metal, and Kubernetes simultaneously. Kubernetes DNS only works within the cluster. Consul federates service discovery across data centers, provides a KV store for distributed configuration, and supports health-check-aware DNS for non-Kubernetes workloads. For pure Kubernetes environments, native Services + CoreDNS are sufficient.

---

## Key Takeaways

- Kubernetes Services provide automatic DNS-based service discovery via CoreDNS — no external registry needed
- `ndots:5` causes DNS query amplification — use FQDNs with trailing dots for external names
- Headless Services (`clusterIP: None`) give direct pod IPs — required for stateful peer-to-peer communication
- Consul and AWS Cloud Map extend service discovery beyond Kubernetes to VMs and multi-cloud
- Health checking is integral to service discovery — deregistering failed instances is what makes it valuable
