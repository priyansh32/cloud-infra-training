# Cloud Firewall Architecture

## Overview

Cloud firewall architecture at enterprise scale — the kind deployed by companies like Palo Alto Networks, Fortinet, and Check Point — is fundamentally different from traditional perimeter firewalls. The threat surface has expanded: workloads are ephemeral, traffic is east-west (between services) as much as north-south (to internet), and cloud-native controls (security groups, NACLs, WAF) must be layered with deep inspection appliances.

This document covers the architecture of cloud-native and third-party firewall solutions, including centralized inspection patterns, NGFW (Next-Generation Firewall) deployment in AWS, Kubernetes network policy enforcement, and runtime security for containers.

---

## Why It Matters

If you're interviewing at Palo Alto Networks, CrowdStrike, or a similar company, you need to deeply understand:
- How their products (VM-Series, Prisma Cloud, Cortex XDR) integrate into cloud architectures
- What traffic flows they inspect and what techniques they use
- How cloud-native controls (VPC, NACLs, K8s NetworkPolicy) compare to NGFW capabilities
- The architecture patterns for centralized inspection vs. distributed enforcement

---

## Architecture Diagram

### Centralized Inspection Architecture (AWS Gateway Load Balancer)

```
Internet
    │
    ▼
[Internet Gateway]
    │
    │ (route table sends all traffic to GWLB endpoint)
    ▼
[Gateway Load Balancer]  ← distributes traffic to NGFW fleet
    │
    ▼
[VM-Series NGFW Fleet]  ← Palo Alto VM-Series Auto Scaling Group
    │  - Layer 7 DPI (App-ID, User-ID)
    │  - Threat Prevention (IPS/IDS)
    │  - URL Filtering
    │  - DNS Security
    │  - Wildfire (sandbox)
    │  - SSL/TLS Decryption
    │
    ▼
[Gateway Load Balancer]  ← returns inspected traffic
    │
    ▼
[Application (ALB → ECS/EKS)]
```

### East-West Traffic Inspection

```
┌──────────────────── VPC ─────────────────────────────────────────┐
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                    Application Tier                          │  │
│  │                                                             │  │
│  │  [Service A] ──(TLS)──> [GWLB Endpoint] ──> [NGFW] ──>    │  │
│  │                                             [NGFW] ──>     │  │
│  │                          (return path)  <── [GWLB]  <──── │  │
│  │                                                    [Service B] │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  Alternative: Service Mesh (Istio + eBPF-based enforcement)       │
│  [Pod A] ──[Envoy Sidecar]──> [Envoy Sidecar]──> [Pod B]        │
│              (mTLS, policy, observability)                        │
└────────────────────────────────────────────────────────────────────┘
```

### Kubernetes Security Layers

```
External Traffic
      │
      ▼
[WAF + DDoS Protection]              ← L7 filtering (AWS WAF, Cloudflare)
      │
      ▼
[Ingress Controller]                 ← L7 routing, TLS termination
      │
      ▼
[Kubernetes NetworkPolicy]           ← L3/L4 pod-to-pod restrictions
      │
      ▼
[Service Mesh Policy (AuthorizationPolicy)]  ← L7 service-to-service
      │
      ▼
[Runtime Security (Falco/Prisma/Aqua)]       ← syscall-level detection
      │
      ▼
[Container / Application]
```

---

## Deep Technical Explanation

### AWS Gateway Load Balancer (GWLB) — The Inline Inspection Pattern

GWLB operates at Layer 3 (IP) using GENEVE encapsulation to transparently pass traffic through third-party appliances without changing IP headers. It's the foundational AWS primitive for deploying inline NGFWs.

**How it works**:
1. Route table entry diverts traffic to a GWLB endpoint (VPC endpoint)
2. GWLB distributes packets via GENEVE tunnel (UDP 6081) to registered firewall targets
3. NGFW inspects, drops, or allows the packet
4. Allowed traffic is returned to GWLB, which forwards to the original destination
5. GWLB maintains 5-tuple flow affinity — all packets in a flow go to the same NGFW instance

**GENEVE encapsulation** allows the NGFW to see the original IP headers (source, destination) while receiving the packet via a separate tunnel. The NGFW appears transparent to the traffic flow.

```
GWLB GENEVE packet structure:
[Outer UDP src/dst] [GENEVE header] [Original IP packet]
                                          ↑
                          NGFW sees this and applies policy
```

### Palo Alto VM-Series Core Features

**App-ID**: Identifies applications regardless of port, protocol, or evasion. Uses signatures, protocol decoders, and behavior analysis. HTTP on port 8080 vs legitimate web traffic vs C2 traffic are classified differently.

**User-ID**: Maps IP addresses to user identities via integration with Active Directory, LDAP, or Captive Portal. Policies can reference "Finance users" instead of IP ranges.

**Threat Prevention**: IPS/IDS engine using signatures and behavioral analysis. Detects vulnerability exploits, command injection, SQL injection, known malware patterns. WildFire sandbox for unknown files.

**SSL/TLS Decryption**: NGFW acts as a man-in-the-middle for TLS traffic. Presents its own certificate to clients (requires trust store changes) and terminates/re-encrypts to the server. Allows inspection of encrypted traffic. Controversial from a privacy standpoint; common in enterprise environments.

**DNS Security**: ML-based classification of DNS queries. Detects:
- DGA (Domain Generation Algorithm) domains — malware-generated C2 domains
- DNS tunneling — data exfiltration encoded in DNS queries
- Known malicious domains — threat intelligence feeds
- Lookalike domains — typosquatting phishing domains

### Kubernetes Network Policy

NetworkPolicy is the Kubernetes-native L3/L4 firewall API. It is enforced by the CNI plugin (not kube-proxy, not iptables natively — the CNI must support it: Calico, Cilium, Weave).

```yaml
# Default deny all in a namespace (recommended starting point)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # Applies to all pods in namespace
  policyTypes:
  - Ingress
  - Egress

---
# Allow only specific ingress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-ingress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api-server
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: production
      podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080

---
# Allow egress to database and external API
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api-server
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
  - to:   # Allow DNS
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
  - to:   # Allow HTTPS to external APIs
    ports:
    - protocol: TCP
      port: 443
```

**Limitations of NetworkPolicy**:
- L3/L4 only — cannot filter by HTTP path, hostname, or gRPC method
- No logging — you can't see what was dropped
- No FQDN-based egress — can't allow `api.stripe.com` without knowing its IPs
- CNI-dependent — if CNI doesn't support it, policies are silently ignored

### Cilium Network Policy (L7)

Cilium extends NetworkPolicy to L7 using eBPF:

```yaml
# Cilium L7 policy — only allow GET /api/v1/users
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: api-l7-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: api-server
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: frontend
    toPorts:
    - ports:
      - port: "8080"
        protocol: TCP
      rules:
        http:
        - method: GET
          path: "^/api/v1/users"

---
# Cilium FQDN-based egress (no IP tracking needed)
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: allow-external-apis
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: api-server
  egress:
  - toFQDNs:
    - matchName: "api.stripe.com"
    - matchName: "api.sendgrid.com"
    toPorts:
    - ports:
      - port: "443"
        protocol: TCP
```

### Runtime Security — Falco

Falco (CNCF project, acquired by Sysdig) detects anomalous behavior in running containers by monitoring Linux syscalls via eBPF or kernel module:

```yaml
# Falco rule examples

# Detect shell execution in container
- rule: Terminal shell in container
  desc: A shell was used as the entrypoint/exec point into a container
  condition: >
    spawned_process
    and container
    and shell_procs
    and proc.tty != 0
  output: >
    A shell was spawned in a container with an attached terminal
    (user=%user.name %container.info shell=%proc.name parent=%proc.pname
     cmdline=%proc.cmdline terminal=%proc.tty container_id=%container.id)
  priority: NOTICE

# Detect write to /etc in container
- rule: Write below etc
  desc: An attempt to write to /etc in a container
  condition: >
    open_write
    and container
    and fd.name startswith /etc
  output: >
    File below /etc opened for writing
    (user=%user.name command=%proc.cmdline file=%fd.name)
  priority: ERROR

# Detect outbound connection to unexpected IP
- rule: Unexpected outbound connection
  desc: Container made unexpected outbound connection
  condition: >
    outbound
    and container
    and not fd.sip in (allowed_ips)
  output: Container made unexpected network connection (connection=%fd.name)
  priority: WARNING
```

### Istio Authorization Policy (Service Mesh L7 Firewall)

```yaml
# Allow only specific services and paths
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: api-authz
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-server
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/production/sa/frontend-sa"
        - "cluster.local/ns/production/sa/mobile-backend-sa"
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/v1/*"]
    when:
    - key: request.headers[x-user-role]
      values: ["admin", "user"]

---
# Deny all by default (requires explicit ALLOW)
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: production
spec:
  selector:
    matchLabels: {}
```

---

## Example: Full Defense-in-Depth Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│  LAYER 1: Edge (Global)                                              │
│  ─ AWS WAF + Shield Advanced                                         │
│  ─ Cloudflare / Global Accelerator DDoS protection                   │
│  ─ Bot detection, rate limiting, geo-blocking                        │
└───────────────────────────────────────┬──────────────────────────────┘
                                        │
┌───────────────────────────────────────▼──────────────────────────────┐
│  LAYER 2: VPC Perimeter (North-South Inspection)                     │
│  ─ AWS Gateway Load Balancer + VM-Series NGFW                        │
│  ─ App-ID, Threat Prevention, URL Filtering, DNS Security            │
│  ─ TLS Inspection (forward proxy cert)                               │
└───────────────────────────────────────┬──────────────────────────────┘
                                        │
┌───────────────────────────────────────▼──────────────────────────────┐
│  LAYER 3: Network Segmentation                                       │
│  ─ VPC per workload, Transit Gateway segmentation                    │
│  ─ Security Groups (stateful, per ENI)                               │
│  ─ NACLs (subnet-level deny rules)                                   │
└───────────────────────────────────────┬──────────────────────────────┘
                                        │
┌───────────────────────────────────────▼──────────────────────────────┐
│  LAYER 4: Kubernetes (East-West + Workload)                          │
│  ─ NetworkPolicy (L3/L4 pod-to-pod)                                  │
│  ─ Cilium FQDN-based egress control                                  │
│  ─ Istio mTLS + AuthorizationPolicy (L7 service-to-service)          │
│  ─ OPA/Gatekeeper admission (prevent privileged pods, hostPath mounts)│
└───────────────────────────────────────┬──────────────────────────────┘
                                        │
┌───────────────────────────────────────▼──────────────────────────────┐
│  LAYER 5: Runtime (Container/Process)                                │
│  ─ Falco / Prisma Cloud Compute / Aqua Security                      │
│  ─ Syscall monitoring (eBPF)                                         │
│  ─ Detect: shell exec, unexpected writes, network connections        │
│  ─ Seccomp profiles, AppArmor/SELinux policies                       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Debugging Scenario

### Problem: Container is making unexpected external network connections

**Symptoms**:
- Falco alert: "Container making outbound connection to 185.220.101.x"
- IP is a known Tor exit node
- Container should only contact internal services

**Investigation**:

```bash
# Step 1: Identify the container
kubectl get pods -A -o wide | grep <pod-ip>

# Step 2: Check if NetworkPolicy allows this egress
kubectl get networkpolicy -n <namespace> -o yaml
# Is there a policy that allows unrestricted egress on port 9001?

# Step 3: Capture the traffic
# Use Cilium's Hubble for observability
hubble observe --namespace production --pod suspicious-pod-xxx \
  --type drop,forward --follow

# Step 4: Inspect the process making the connection
kubectl exec -it suspicious-pod-xxx -- ss -tnp
# Shows: process name and PID

kubectl exec -it suspicious-pod-xxx -- cat /proc/<pid>/cmdline
kubectl exec -it suspicious-pod-xxx -- ls -la /proc/<pid>/exe

# Step 5: Check container image
kubectl get pod suspicious-pod-xxx -o jsonpath='{.spec.containers[*].image}'
# Was image recently updated? Was it pulled from a known registry?

# Step 6: Check for IAM exfiltration
# Is the pod accessing IMDS (169.254.169.254)?
kubectl exec -it suspicious-pod-xxx -- curl http://169.254.169.254/latest/meta-data/iam/security-credentials/

# Step 7: Isolate the pod immediately
kubectl label pod suspicious-pod-xxx quarantine=true
# Apply NetworkPolicy that blocks all traffic to/from quarantine=true pods
```

**Response**:
```yaml
# Emergency quarantine NetworkPolicy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: quarantine
  namespace: production
spec:
  podSelector:
    matchLabels:
      quarantine: "true"
  policyTypes:
  - Ingress
  - Egress
  # No ingress/egress rules = block all
```

---

## Interview Questions

1. **How does AWS Gateway Load Balancer enable transparent NGFW inspection?**

   GWLB uses GENEVE encapsulation (UDP 6081) to send traffic to firewall instances while preserving original IP headers. Route tables in the VPC redirect traffic to GWLB endpoints. GWLB maintains flow affinity (5-tuple hash) so all packets in a session go to the same firewall. Firewalls inspect and return traffic to GWLB, which forwards it to the original destination. The source/destination IPs are unchanged from the application's perspective.

2. **What can Kubernetes NetworkPolicy NOT do, and how do you address those gaps?**

   NetworkPolicy limitations: no L7 inspection (HTTP method/path), no FQDN-based egress (only IP-based), no logging/observability, CNI-dependent enforcement, no explicit deny (absence of allow = deny). Address with: Cilium CiliumNetworkPolicy for L7 + FQDN egress, service mesh (Istio AuthorizationPolicy) for L7 service-to-service, Falco for runtime visibility, eBPF-based CNIs for richer observability.

3. **Explain how Falco detects container threats.**

   Falco installs a kernel module or eBPF probe that intercepts Linux syscalls (open, execve, connect, write, etc.). It evaluates these syscalls against rules using a Sysdig filter language. When a rule matches (e.g., execve of /bin/bash inside a container), it generates an alert. Alerts can be sent to Slack, SIEM, Kafka, or used to trigger automated response (kill pod, isolate via NetworkPolicy).

4. **What is the difference between mTLS in a service mesh and application-level TLS?**

   Application-level TLS: application code manages certificates, verifies the server cert, optionally presents a client cert. Service mesh mTLS: the sidecar proxy intercepts all traffic, manages certificates via SPIFFE/SVID automatically, enforces mTLS transparently. No application code changes needed. The service mesh also provides authorization policies (which services can talk to which) that application TLS doesn't.

5. **How would you design a security architecture for a multi-tenant Kubernetes cluster?**

   Namespace isolation per tenant. NetworkPolicy default-deny per namespace. Separate node pools per tenant (using taints/tolerations) for workload isolation. Resource quotas and LimitRanges per namespace. OPA/Gatekeeper policies preventing privileged containers, hostPath mounts, hostNetwork usage. Separate RBAC roles per tenant service account. Runtime security (Falco) for cross-tenant threat detection. Consider separate clusters for strict isolation requirements.

---

## Key Takeaways

- Cloud firewall architecture is defense-in-depth: edge (WAF), VPC perimeter (NGFW), network (SGs/NACLs), Kubernetes (NetworkPolicy/Service Mesh), runtime (Falco)
- AWS GWLB + VM-Series is the standard pattern for centralized NGFW inspection in AWS
- Kubernetes NetworkPolicy is L3/L4 only — Cilium + Istio are required for L7 enforcement
- Runtime security (Falco, Prisma, Aqua) monitors syscalls via eBPF to detect post-compromise activity
- Service mesh mTLS + AuthorizationPolicy provides cryptographic workload identity and L7 service-level firewall
- Incident response: isolate the pod via NetworkPolicy quarantine first, investigate second
