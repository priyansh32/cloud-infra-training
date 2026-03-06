# Cloud Infrastructure Training Repository

> Designed for software engineers transitioning into Cloud Infrastructure / Platform Engineering roles at cybersecurity-focused companies (Palo Alto Networks, CrowdStrike, Cloudflare, etc.)

---

## Purpose

This repository is a structured self-study curriculum for:

- **Rapid conceptual mastery** of cloud infrastructure topics
- **Interview preparation** for Senior/Staff Cloud/Platform Engineer roles
- **Architecture fluency** — the ability to reason about and discuss distributed systems, networking, and cloud design confidently

This is NOT a beginner's guide. It assumes familiarity with software engineering, some Linux exposure, and basic networking vocabulary. Every document targets depth over breadth.

---

## Learning Roadmap

### Phase 1 — Foundations (Week 1–2)

These topics underpin everything else. Do not skip them even if you think you know them.

| Order | Topic | File |
|-------|-------|------|
| 1 | TCP/IP Stack | [01-networking-fundamentals/tcp-ip.md](01-networking-fundamentals/tcp-ip.md) |
| 2 | DNS Resolution | [01-networking-fundamentals/dns.md](01-networking-fundamentals/dns.md) |
| 3 | TLS Handshake | [01-networking-fundamentals/tls-handshake.md](01-networking-fundamentals/tls-handshake.md) |
| 4 | Routing | [01-networking-fundamentals/routing.md](01-networking-fundamentals/routing.md) |
| 5 | Load Balancing | [01-networking-fundamentals/load-balancing.md](01-networking-fundamentals/load-balancing.md) |
| 6 | Linux Processes | [02-linux-internals/processes-and-scheduling.md](02-linux-internals/processes-and-scheduling.md) |
| 7 | Linux Memory | [02-linux-internals/memory-management.md](02-linux-internals/memory-management.md) |
| 8 | Linux Networking Stack | [02-linux-internals/linux-networking-stack.md](02-linux-internals/linux-networking-stack.md) |
| 9 | Linux Debugging | [02-linux-internals/debugging-linux.md](02-linux-internals/debugging-linux.md) |

### Phase 2 — Cloud & Containers (Week 3–4)

| Order | Topic | File |
|-------|-------|------|
| 10 | Cloud Architecture Patterns | [03-cloud-computing/cloud-architecture.md](03-cloud-computing/cloud-architecture.md) |
| 11 | AWS Core Services | [03-cloud-computing/aws-core-services.md](03-cloud-computing/aws-core-services.md) |
| 12 | VPC Architecture | [03-cloud-computing/vpc-architecture.md](03-cloud-computing/vpc-architecture.md) |
| 13 | High Availability | [03-cloud-computing/high-availability.md](03-cloud-computing/high-availability.md) |
| 14 | Docker Internals | [04-containers/docker-internals.md](04-containers/docker-internals.md) |
| 15 | Container Networking | [04-containers/container-networking.md](04-containers/container-networking.md) |
| 16 | Container Security | [04-containers/container-security.md](04-containers/container-security.md) |

### Phase 3 — Kubernetes (Week 5–6)

| Order | Topic | File |
|-------|-------|------|
| 17 | K8s Architecture | [05-kubernetes/kubernetes-architecture.md](05-kubernetes/kubernetes-architecture.md) |
| 18 | Pods & Services | [05-kubernetes/pods-services.md](05-kubernetes/pods-services.md) |
| 19 | K8s Networking | [05-kubernetes/networking.md](05-kubernetes/networking.md) |
| 20 | Ingress | [05-kubernetes/ingress.md](05-kubernetes/ingress.md) |
| 21 | K8s Debugging | [05-kubernetes/kubernetes-debugging.md](05-kubernetes/kubernetes-debugging.md) |

### Phase 4 — IaC, Distributed Systems, Observability (Week 7–8)

| Order | Topic | File |
|-------|-------|------|
| 22 | Terraform Basics | [06-infrastructure-as-code/terraform-basics.md](06-infrastructure-as-code/terraform-basics.md) |
| 23 | Terraform Modules | [06-infrastructure-as-code/terraform-modules.md](06-infrastructure-as-code/terraform-modules.md) |
| 24 | Terraform AWS Example | [06-infrastructure-as-code/terraform-aws-example.md](06-infrastructure-as-code/terraform-aws-example.md) |
| 25 | CAP Theorem | [07-distributed-systems/cap-theorem.md](07-distributed-systems/cap-theorem.md) |
| 26 | Consensus | [07-distributed-systems/consensus.md](07-distributed-systems/consensus.md) |
| 27 | Scaling Systems | [07-distributed-systems/scaling-systems.md](07-distributed-systems/scaling-systems.md) |
| 28 | Service Discovery | [07-distributed-systems/service-discovery.md](07-distributed-systems/service-discovery.md) |
| 29 | Metrics/Logs/Traces | [08-observability/metrics-logs-traces.md](08-observability/metrics-logs-traces.md) |
| 30 | Prometheus | [08-observability/prometheus.md](08-observability/prometheus.md) |
| 31 | Grafana | [08-observability/grafana.md](08-observability/grafana.md) |
| 32 | Incident Response | [08-observability/incident-response.md](08-observability/incident-response.md) |

### Phase 5 — Security, CI/CD, Real World (Week 9–10)

| Order | Topic | File |
|-------|-------|------|
| 33 | CI/CD Basics | [09-ci-cd-infrastructure/ci-cd-basics.md](09-ci-cd-infrastructure/ci-cd-basics.md) |
| 34 | Infrastructure Pipelines | [09-ci-cd-infrastructure/infrastructure-pipelines.md](09-ci-cd-infrastructure/infrastructure-pipelines.md) |
| 35 | GitOps | [09-ci-cd-infrastructure/gitops.md](09-ci-cd-infrastructure/gitops.md) |
| 36 | Cloud Security Models | [10-security-in-cloud/cloud-security-models.md](10-security-in-cloud/cloud-security-models.md) |
| 37 | IAM | [10-security-in-cloud/iam.md](10-security-in-cloud/iam.md) |
| 38 | Network Security | [10-security-in-cloud/network-security.md](10-security-in-cloud/network-security.md) |
| 39 | Runtime Security | [10-security-in-cloud/runtime-security.md](10-security-in-cloud/runtime-security.md) |
| 40 | Microservices Architecture | [11-real-world-architectures/microservices-architecture.md](11-real-world-architectures/microservices-architecture.md) |
| 41 | Large-Scale Cloud Architecture | [11-real-world-architectures/large-scale-cloud-architecture.md](11-real-world-architectures/large-scale-cloud-architecture.md) |
| 42 | Kubernetes Production Architecture | [11-real-world-architectures/kubernetes-production-architecture.md](11-real-world-architectures/kubernetes-production-architecture.md) |
| 43 | Cloud Firewall Architecture | [11-real-world-architectures/cloud-firewall-architecture.md](11-real-world-architectures/cloud-firewall-architecture.md) |

---

## Core Cloud Infrastructure Principles

These are the mental models that senior engineers use constantly. Internalize them.

### 1. Everything Fails — Design for It
No component is reliable. Networks partition. Disks fail. Pods crash. The question is never "will this fail?" but "what happens when it fails, and how quickly do we recover?"

### 2. Observability is Not Optional
You cannot operate what you cannot observe. Every system needs metrics (what is happening), logs (why it happened), and traces (where it happened across service boundaries).

### 3. Immutability Over Mutation
Prefer replacing infrastructure over modifying it. Immutable infrastructure (AMIs, container images, Terraform-managed resources) eliminates configuration drift and makes rollbacks trivial.

### 4. Least Privilege Everywhere
IAM roles, network policies, security groups, pod security contexts — every layer should grant the minimum access required. Security is defense in depth.

### 5. Automation is the Only Scale
Manual processes do not scale past a certain team size. CI/CD, GitOps, Terraform, and runbooks are how platform teams operate hundreds of services safely.

### 6. Latency and Throughput are Not the Same
Optimizing for one often harms the other. Understand which your system needs, and measure it.

### 7. Stateless Services, Stateful Storage
Compute should be stateless. State belongs in managed, durable storage. This enables horizontal scaling and simplifies recovery.

---

## Common Cloud Architecture Patterns

### Pattern 1: Hub-and-Spoke VPC
A central "hub" VPC (usually containing shared services like DNS, NAT, and security tooling) connected via Transit Gateway or VPC Peering to "spoke" VPCs for each workload or team.

```
[Spoke VPC: App A] ──┐
[Spoke VPC: App B] ──┤── [Transit Gateway] ── [Hub VPC: Shared Services]
[Spoke VPC: App C] ──┘
```

### Pattern 2: Multi-AZ Active/Active
Workloads distributed across 2–3 Availability Zones. Load balancers route traffic to healthy instances. No single AZ failure causes downtime.

```
                     [ALB]
                    /     \
           [AZ-1]          [AZ-2]
           [EC2s]          [EC2s]
           [RDS Primary]   [RDS Standby]
```

### Pattern 3: Blue/Green Deployments
Two identical environments (blue = current, green = new). Traffic shifts from blue to green after validation. Rollback = shift traffic back.

### Pattern 4: Sidecar Pattern (Service Mesh)
Each service pod gets a sidecar proxy (Envoy). All traffic flows through the sidecar, enabling mTLS, retries, observability, and traffic splitting without application code changes.

### Pattern 5: Event-Driven Architecture
Services communicate through events (Kafka, SQS, SNS) rather than direct HTTP calls. Decouples producers from consumers. Improves resilience but adds operational complexity.

---

## Interview Strategy

### How to Discuss Architecture Confidently

1. **Start with requirements** — "Before choosing between X and Y, I'd want to know: what are the availability requirements? What's the expected traffic? What's the team's operational maturity?" Interviewers reward structured thinking.

2. **Use the OSI model as a scaffold** — When debugging a network problem, work from L1 upward. When designing a secure architecture, explain controls at each layer.

3. **Acknowledge tradeoffs explicitly** — "We could use a service mesh, but that adds latency and operational overhead. For this use case, I'd prefer lightweight HTTP headers for tracing and handle mTLS at the load balancer."

4. **Name specific tooling** — Don't say "a monitoring tool." Say "Prometheus with a 15s scrape interval, recording rules to pre-aggregate high-cardinality metrics, and Alertmanager for routing alerts to PagerDuty."

5. **Demonstrate failure mode reasoning** — "If the control plane goes down in this design, the data plane continues to function. Here's why..." Cybersecurity companies especially care about resilience.

### Topics Interviewers at Cybersecurity Cloud Companies Love

- How would you detect a compromised pod in a Kubernetes cluster?
- Walk me through what happens when a packet hits your firewall.
- How do you design a VPC that isolates tenant workloads?
- Explain your Terraform state management strategy.
- What happens during a Kubernetes rolling update, and how do you prevent traffic loss?
- How do you ensure no privilege escalation in a multi-tenant cluster?

---

## Recommended External Resources

- **Kubernetes Docs**: https://kubernetes.io/docs/
- **AWS Well-Architected Framework**: https://aws.amazon.com/architecture/well-architected/
- **Terraform Registry**: https://registry.terraform.io/
- **Linux Kernel Networking**: *Understanding Linux Network Internals* by Christian Benvenuti
- **Distributed Systems**: *Designing Data-Intensive Applications* by Martin Kleppmann
- **SRE Book**: https://sre.google/sre-book/table-of-contents/

---

## Quick Reference: Essential Commands

```bash
# Network debugging
ss -tulnp                          # Show listening sockets
tcpdump -i eth0 port 443 -nn       # Capture TLS traffic
ip route show                      # Show routing table
ip link show                       # Show interfaces
curl -v --resolve host:443:IP ...  # Test TLS with custom DNS

# Kubernetes debugging
kubectl get pods -A -o wide
kubectl describe pod <name> -n <ns>
kubectl logs <pod> -c <container> --previous
kubectl exec -it <pod> -- /bin/sh
kubectl get events --sort-by='.lastTimestamp'

# Linux process debugging
strace -p <pid>                    # Trace syscalls
lsof -p <pid>                      # Open files/sockets
cat /proc/<pid>/net/tcp            # TCP connections for process
perf top                           # CPU profiling

# Terraform
terraform plan -out=tfplan
terraform apply tfplan
terraform state list
terraform state show <resource>
```
