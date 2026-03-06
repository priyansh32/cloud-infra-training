# DNS — Domain Name System

## Overview

DNS is the distributed directory service that maps human-readable names to IP addresses (and much more). In cloud infrastructure, DNS is not just a lookup service — it is a critical component of service discovery, traffic routing, failover, multi-region architectures, and zero-trust networking. Misunderstanding DNS caching behavior is responsible for an outsized proportion of production incidents.

---

## Why It Matters in Cloud Infrastructure

- **Service discovery**: Kubernetes CoreDNS, AWS Route 53 private hosted zones, and Consul all use DNS as the service registry interface
- **Traffic routing**: Route 53 routing policies (weighted, latency-based, geolocation, failover) control global traffic distribution
- **Failover**: DNS TTL and health checks determine how quickly traffic shifts away from a failed endpoint
- **Security**: DNS is a common exfiltration and C2 channel — cloud firewall teams (like Palo Alto Networks) do deep DNS inspection
- **Split-horizon DNS**: Different responses for internal vs external queries — foundational to VPC-private service exposure

---

## Architecture Diagram

### DNS Resolution Flow

```
Browser/Application
        |
        | "What is api.example.com?"
        v
[OS Resolver Cache]
        |  (cache miss)
        v
[Local DNS Resolver / systemd-resolved]
        |  (cache miss)
        v
[Recursive Resolver] (e.g., 8.8.8.8, VPC DNS at x.x.x.2)
        |
        |-- query --> [Root Nameserver] (.) → "ask .com TLD"
        |
        |-- query --> [TLD Nameserver] (.com) → "ask ns1.example.com"
        |
        |-- query --> [Authoritative NS] (ns1.example.com)
        |                         → returns A record: 203.0.113.42
        |
        v
[Recursive Resolver] caches result per TTL
        |
        v
[OS Resolver] caches result
        |
        v
Application connects to 203.0.113.42
```

### AWS VPC DNS Architecture

```
VPC CIDR: 10.0.0.0/16

EC2 Instance (10.0.1.5)
        |
        | DNS query (UDP/53)
        v
VPC DNS Server (10.0.0.2)  ← always at VPC_CIDR_BASE + 2
        |
        |── Private hosted zone? → Returns internal record
        |
        |── Public name? → Forwards to Route 53 Resolver
                                        |
                                        v
                              Route 53 Public DNS / Authoritative NS
```

### Kubernetes DNS Architecture (CoreDNS)

```
Pod (10.244.1.15)
        |
        | DNS query for "my-service.my-namespace.svc.cluster.local"
        v
CoreDNS (ClusterIP: 10.96.0.10)
        |
        |── Service in cluster? → Returns ClusterIP
        |
        |── External name? → Forwards to upstream resolver
        |
        v
Service: my-service → ClusterIP: 10.96.50.100 → Pods
```

---

## Deep Technical Explanation

### DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| A | IPv4 address | `api.example.com → 203.0.113.42` |
| AAAA | IPv6 address | `api.example.com → 2001:db8::1` |
| CNAME | Canonical name alias | `www.example.com → api.example.com` |
| MX | Mail exchange | `example.com → mail.example.com (priority 10)` |
| TXT | Arbitrary text (SPF, DKIM, verification) | `"v=spf1 include:..."` |
| NS | Authoritative nameserver | `example.com → ns1.example.com` |
| SOA | Start of authority (zone metadata) | Serial, refresh, retry, expire, minimum TTL |
| PTR | Reverse lookup (IP → name) | `42.113.0.203.in-addr.arpa → api.example.com` |
| SRV | Service location (host + port) | `_grpc._tcp.service → host:port, priority, weight` |

### Kubernetes DNS Naming Convention

```
<service-name>.<namespace>.svc.<cluster-domain>
<pod-ip-dashes>.<namespace>.pod.<cluster-domain>

Examples:
my-api.production.svc.cluster.local         → ClusterIP of my-api service
10-244-1-15.production.pod.cluster.local    → specific pod IP
```

A pod's `/etc/resolv.conf`:
```
nameserver 10.96.0.10
search production.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

The `ndots:5` setting means any name with fewer than 5 dots is first tried with the search domains appended. This means `curl api` becomes `api.production.svc.cluster.local` before `api.` (root). This causes extra DNS lookups and latency — a common performance issue.

### TTL and Caching Behavior

TTL is set by the zone owner and represents the number of seconds resolvers should cache the record.

**Implications for operations**:
- Low TTL (60s): Allows fast failover, but increases DNS load
- High TTL (3600s): Efficient, but changes propagate slowly
- Zero TTL: Don't do this — many resolvers ignore it, and it DoSes your authoritative nameservers

**Route 53 minimum TTL is 0, but effective minimum is ~60s** due to resolver behavior.

**Pre-change checklist**: Before changing a DNS record, lower the TTL 24–48 hours in advance. Revert is much faster if you've already flushed caches.

### DNSSEC

DNSSEC adds cryptographic signatures to DNS responses, allowing resolvers to verify authenticity. The chain of trust:
1. Root zone signed by ICANN
2. TLD zone signed by registry
3. Your zone signed by your key
4. Resolver validates chain

In cloud environments, DNSSEC validation is typically done at the recursive resolver level. Route 53 supports DNSSEC signing for public hosted zones.

### DNS as an Exfiltration Channel

DNS is often allowed through firewalls unconditionally. Attackers exploit this to:
- Encode data in subdomain labels: `c2data.attacker.com`
- Use long TXT record responses to deliver payloads
- Tunnel TCP over DNS using tools like `iodine` or `dnscat2`

Palo Alto Networks PAN-OS and similar NGFWs perform **DNS Security** — ML-based classification of DNS queries to detect DGA (Domain Generation Algorithm) domains, DNS tunneling, and known C2 infrastructure. This is why DNS visibility is a first-class feature in cloud security platforms.

---

## Example Commands

### Query DNS Records

```bash
# A record lookup
dig api.example.com A

# Specific nameserver
dig @8.8.8.8 api.example.com A

# Short output
dig +short api.example.com

# Trace full resolution path
dig +trace api.example.com

# Reverse lookup
dig -x 203.0.113.42

# SRV record (Kubernetes-style)
dig _http._tcp.my-service.production.svc.cluster.local SRV

# Query CoreDNS directly from a pod
kubectl exec -it debug-pod -- nslookup my-service.production.svc.cluster.local 10.96.0.10

# Check DNSSEC
dig +dnssec example.com

# MX records
dig example.com MX

# Zone transfer (if allowed by NS)
dig @ns1.example.com example.com AXFR
```

### Inspect DNS in Kubernetes

```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# View CoreDNS config
kubectl get configmap coredns -n kube-system -o yaml

# Check pod's resolv.conf
kubectl exec -it my-pod -- cat /etc/resolv.conf

# Debug DNS from within a pod
kubectl run dnsutils --image=gcr.io/kubernetes-e2e-test-images/dnsutils:1.3 \
  --restart=Never -- sleep 3600

kubectl exec -it dnsutils -- nslookup kubernetes.default
kubectl exec -it dnsutils -- dig my-service.my-namespace.svc.cluster.local
```

### CoreDNS Configuration (Corefile)

```hcl
# /etc/coredns/Corefile
.:53 {
    errors
    health {
        lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf {
        max_concurrent 1000
    }
    cache 30
    loop
    reload
    loadbalance
}
```

### Route 53 Private Hosted Zone (AWS CLI)

```bash
# Create private hosted zone for VPC
aws route53 create-hosted-zone \
  --name internal.example.com \
  --caller-reference $(date +%s) \
  --hosted-zone-config PrivateZone=true \
  --vpc VPCRegion=us-east-1,VPCId=vpc-12345678

# Add A record
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890 \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.internal.example.com",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "10.0.1.50"}]
      }
    }]
  }'
```

---

## Debugging Scenario

### Problem: Service intermittently fails to resolve in Kubernetes pods

**Symptoms**:
- `curl http://my-service` returns `Could not resolve host`
- Happens to ~5% of requests
- Works fine with full FQDN `my-service.production.svc.cluster.local`

**Investigation**:

```bash
# Step 1: Check CoreDNS health
kubectl get pods -n kube-system -l k8s-app=kube-dns
# Are all CoreDNS pods Running?

# Step 2: Look at CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50

# Step 3: Check CoreDNS metrics (if Prometheus scraped)
# Look for: coredns_dns_requests_total, coredns_dns_responses_total

# Step 4: Run DNS query from affected pod namespace
kubectl exec -it affected-pod -- dig my-service
# Check: is it sending to 10.96.0.10? Is response authoritative?

# Step 5: Check ndots setting
kubectl exec -it affected-pod -- cat /etc/resolv.conf
# ndots:5 means "my-service" will be tried as:
#   my-service.production.svc.cluster.local
#   my-service.svc.cluster.local
#   my-service.cluster.local
# Each failed attempt = extra DNS RTT

# Step 6: Check CoreDNS CPU/memory
kubectl top pods -n kube-system
# CoreDNS under CPU pressure = dropped queries
```

**Root cause**: CoreDNS pods were running on nodes with resource contention, causing ~5% of UDP DNS queries to be dropped (UDP has no retry at transport layer). CoreDNS was not configured with enough replicas for the cluster size.

**Fix**:
```bash
# Scale CoreDNS
kubectl scale deployment coredns -n kube-system --replicas=4

# Add PodDisruptionBudget
kubectl apply -f - <<EOF
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: coredns-pdb
  namespace: kube-system
spec:
  minAvailable: 2
  selector:
    matchLabels:
      k8s-app: kube-dns
EOF

# Consider using TCP for DNS (no drops)
# In application: set resolver to use TCP
```

---

## Interview Questions

1. **What happens when you change a DNS record? When do clients see the change?**

   After changing a record, existing caches hold the old value until TTL expires. Clients that have already cached the record continue using the old IP. Pre-lowering TTL ahead of changes is essential. Some resolvers may ignore TTL or cap it — Route 53 recommends a minimum of 60 seconds in practice.

2. **Explain split-horizon DNS and when you'd use it.**

   Split-horizon (or split-brain) DNS returns different responses based on the source of the query. Internal clients get private IPs; external clients get public IPs. Common in hybrid cloud: VPC DNS returns internal ALB endpoint, public DNS returns CloudFront distribution.

3. **How does Kubernetes service discovery work via DNS?**

   CoreDNS watches the Kubernetes API for Service and Endpoint objects. When a Service is created, CoreDNS adds a record for `<service>.<namespace>.svc.cluster.local` pointing to the Service's ClusterIP. Pods' `resolv.conf` is configured to search the cluster domain, so short names resolve correctly.

4. **What is negative caching in DNS, and how can it cause problems?**

   Resolvers cache NXDOMAIN (non-existent domain) responses per the SOA minimum TTL. If a service isn't deployed yet but DNS is queried, the NXDOMAIN gets cached and persists even after the service appears. Impact: new services appear unreachable for minutes to hours after deployment.

5. **Explain DNS over HTTPS (DoH) and why it matters for security teams.**

   DoH encrypts DNS queries in HTTPS traffic, making them indistinguishable from normal web traffic. This defeats DNS-based security controls (DGA detection, C2 domain blocking) because the enterprise DNS resolver is bypassed entirely. Security teams using NGFW must either block DoH (port 443 to known DoH resolvers) or deploy DNS security at the endpoint.

6. **What is a CNAME chain and why is it problematic at the zone apex?**

   A CNAME chain is multiple CNAME redirections (`a → b → c → IP`). Zone apex (root domain: `example.com`) cannot have CNAME records per RFC 1034 because the apex must have SOA and NS records. Route 53 solves this with "ALIAS" records which resolve the target at query time and return an A record.

---

## Key Takeaways

- DNS is a distributed, hierarchical, cached system — understanding the cache behavior is critical for operations
- TTL controls propagation speed — pre-lower TTL before changes, restore after
- Kubernetes uses CoreDNS with `ndots:5` — understand the search domain resolution order to avoid performance issues
- AWS VPC DNS resolver is always at `VPC_CIDR + 2`; private hosted zones allow internal service discovery
- DNS is a major attack vector (tunneling, DGA, C2) — DNS inspection is a core feature of cloud security platforms
- `dig +trace` is your best friend for debugging resolution chains
- Split-horizon DNS enables public/private service exposure from a single domain
