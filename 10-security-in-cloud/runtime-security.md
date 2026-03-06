# Runtime Security

## Overview

Runtime security monitors and protects workloads as they execute. Unlike static analysis (image scanning) which checks before deployment, runtime security detects threats during execution: unexpected shell spawning in a container, privilege escalation attempts, unexpected network connections, and sensitive file access. Tools like Falco, Sysdig Secure, and Aqua Security implement this via Linux kernel instrumentation (eBPF or kernel modules).

---

## Why Runtime Security Matters

- Image scanning finds known CVEs at build time — it cannot detect zero-days, misconfigurations, or compromised credentials used at runtime
- A compromised dependency (supply chain attack) may only exhibit malicious behavior at runtime
- Container escape attempts, crypto mining, and C2 callbacks are runtime behaviors
- Defense-in-depth requires detection at multiple layers — build, deploy, and run

---

## Architecture Diagram

```
Container executes syscall (e.g., execve /bin/bash)
        │
        ▼
[eBPF probe in kernel]  ← Falco installs this
        │ syscall event stream
        ▼
[Falco rules engine (userspace)]
        │ evaluate rules
        ├── Rule match (e.g., "shell spawned in container") → ALERT
        └── No match → pass
        │
        ▼
[Response]
  Alert → Slack/PagerDuty/SIEM
  Kill container (via webhook)
  Network quarantine via NetworkPolicy
  Forensic capture (memory dump, process list)
```

---

## Falco Rules

```yaml
# /etc/falco/rules.d/custom-rules.yaml

# Detect shell execution in any container (major red flag for interactive compromise)
- rule: Shell Spawned in Container
  desc: A shell was spawned inside a container. This is often an attacker or debug session.
  condition: >
    spawned_process
    and container
    and shell_procs
    and not proc.pname in (bash, sh, dash)  # Already in a shell
    and not container.image.repository in (allowed_shell_images)
  output: >
    Shell spawned in container (user=%user.name container=%container.name
    image=%container.image.repository cmd=%proc.cmdline parent=%proc.pname)
  priority: WARNING
  tags: [container, shell, mitre_execution]

# Detect reverse shell (attacker establishing C2 channel)
- rule: Reverse Shell
  desc: Potential reverse shell — outbound connection from shell process
  condition: >
    outbound
    and container
    and proc.name in (bash, sh, zsh, python, python3, perl, ruby, nc, ncat, netcat)
    and fd.rip != "127.0.0.1"
    and not fd.sip in (known_outbound_ips)
  output: >
    Possible reverse shell (container=%container.name cmd=%proc.cmdline
    connection=%fd.name user=%user.name)
  priority: CRITICAL

# Detect crypto mining
- rule: Crypto Mining Activity
  desc: Known crypto mining tool executed
  condition: >
    spawned_process
    and proc.name in (xmrig, minerd, cpuminer, cgminer, bfgminer, ccminer, ethminer)
  output: >
    Crypto mining tool executed (container=%container.name cmd=%proc.cmdline
    image=%container.image.repository)
  priority: CRITICAL
  tags: [host, container, cryptomining]

# Detect access to EC2 IMDS (credential theft risk)
- rule: EC2 Metadata Service Access from Container
  desc: Container accessing EC2 IMDS — may indicate credential theft attempt
  condition: >
    outbound
    and container
    and fd.sip = "169.254.169.254"
    and not proc.name in (aws, curl, wget)   # Expected — adjust per environment
    and not container.image.repository in (allowed_imds_images)
  output: >
    Unexpected IMDS access from container (container=%container.name
    cmd=%proc.cmdline image=%container.image.repository)
  priority: HIGH

# Detect write to sensitive host paths (container escape attempt)
- rule: Write to Sensitive Host Path
  desc: Container writing to host filesystem path (container escape indicator)
  condition: >
    open_write
    and container
    and (
      fd.name startswith /host/etc
      or fd.name startswith /host/bin
      or fd.name startswith /host/usr
      or fd.name = /proc/sys/kernel/core_pattern
    )
  output: >
    Write to sensitive host path (container=%container.name
    file=%fd.name cmd=%proc.cmdline)
  priority: CRITICAL

# Detect privilege escalation (setuid binary execution)
- rule: SetUID Binary Executed
  desc: A setuid binary was executed — privilege escalation risk
  condition: >
    spawned_process
    and container
    and proc.is_suid_binary
    and not proc.name in (sudo, su, passwd, ping)
    and not proc.name in (allowed_suid_binaries)
  output: >
    SetUID binary executed in container (container=%container.name
    proc=%proc.name user=%user.name)
  priority: WARNING
```

---

## Deploying Falco on Kubernetes

```yaml
# Install via Helm
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm install falco falcosecurity/falco \
  --namespace falco --create-namespace \
  --set driver.kind=ebpf \          # eBPF driver (no kernel module needed)
  --set falcosidekick.enabled=true \
  --set falcosidekick.config.slack.webhookurl="https://hooks.slack.com/..." \
  --set falcosidekick.config.pagerduty.routingKey="..." \
  --set falco.rules_file[0]=/etc/falco/falco_rules.yaml \
  --set falco.rules_file[1]=/etc/falco/k8s_audit_rules.yaml \
  --set falco.rules_file[2]=/etc/falco/rules.d

# Falco runs as a DaemonSet — one pod per node
kubectl get pods -n falco
# NAME               READY   STATUS    RESTARTS   AGE
# falco-node-a1b2c   2/2     Running   0          5d
# falco-node-d3e4f   2/2     Running   0          5d

# View alerts in real time
kubectl logs -n falco daemonset/falco -c falco | grep -E "CRITICAL|WARNING"
```

---

## Kubernetes Audit Policy (API Server Auditing)

```yaml
# /etc/kubernetes/audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Log all pod exec/attach (possible interactive access)
- level: RequestResponse
  resources:
  - group: ""
    resources: ["pods/exec", "pods/attach", "pods/portforward"]

# Log secret access
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets"]

# Log RBAC changes
- level: RequestResponse
  resources:
  - group: "rbac.authorization.k8s.io"
    resources: ["roles", "rolebindings", "clusterroles", "clusterrolebindings"]

# Log namespace and service account changes
- level: RequestResponse
  resources:
  - group: ""
    resources: ["namespaces", "serviceaccounts"]

# Log everything in kube-system
- level: RequestResponse
  namespaces: ["kube-system"]

# Ignore noisy read-only requests from controllers
- level: None
  users: ["system:kube-controller-manager", "system:kube-scheduler"]
  verbs: ["get", "list", "watch"]

# Default: log metadata for all other requests
- level: Metadata
  omitStages: ["RequestReceived"]
```

---

## Seccomp Profile Management

```bash
# Check seccomp status of a running container
docker inspect <container> | jq '.[0].HostConfig.SecurityOpt'
# ["seccomp=..."] or [] (unconfined)

# Apply RuntimeDefault in Kubernetes
# Pod security context:
securityContext:
  seccompProfile:
    type: RuntimeDefault

# Custom profile — restrict to only needed syscalls
securityContext:
  seccompProfile:
    type: Localhost
    localhostProfile: profiles/custom-api.json

# Test what syscalls your app uses (development)
strace -c -f your-binary 2>&1 | grep -v "^%" | awk '{print $NF}'
```

---

## Interview Questions

1. **How does Falco detect threats at runtime?** Falco installs an eBPF probe (or kernel module) that intercepts Linux syscalls. The syscall events are streamed to Falco's userspace rules engine. Rules are written in a domain-specific language that matches on fields like `proc.name`, `container.name`, `fd.name`, and `syscall`. When a rule matches, Falco generates an alert via its output plugins (Slack, PagerDuty, Elasticsearch, Falcosidekick).

2. **What is seccomp and how does it reduce attack surface?** Seccomp (secure computing mode) uses a BPF filter to restrict which Linux syscalls a container can make. The `RuntimeDefault` profile (provided by containerd/runc) blocks ~50 dangerous syscalls (ptrace, personality, keyctl, add_key) while allowing all syscalls needed for normal operation. A compromised container cannot use dangerous syscalls even if the attacker can execute code.

3. **What is the difference between image scanning and runtime security?** Image scanning: static analysis of the container image before deployment — finds known CVEs in packages, hardcoded secrets, misconfigurations. Runtime security: dynamic analysis of the running container — detects behavioral anomalies like shell spawning, unexpected network connections, privilege escalation. Both are needed: scanning prevents deploying vulnerable images; runtime security catches attacks that bypass static analysis.

4. **How do you respond to a Falco CRITICAL alert for a shell spawned in a container?** Immediate: isolate the pod using a restrictive NetworkPolicy (block all egress) to prevent data exfiltration and C2 communication. Capture forensics: `kubectl exec` to gather process list, network connections, recent file changes. Collect logs. Terminate the pod after forensics. Investigate: was this an attacker, a developer debugging, or a legitimate process (adjust rules if so)? Escalate to security team if attacker.

5. **What is Kubernetes API server auditing and what should you log?** The API server audit log records every API call: who, what, when, from where, and with what result. Log at `RequestResponse` level for sensitive operations: pod exec/attach, secret access, RBAC changes, service account changes. Log at `Metadata` level for other operations. Ship to centralized SIEM. Falco's k8s_audit_rules.yaml adds rules that trigger on suspicious API patterns detected in the audit stream.

---

## Key Takeaways

- Runtime security fills the gap that image scanning leaves — it detects threats that only manifest at execution time
- Falco uses eBPF to intercept syscalls with near-zero overhead — no application changes required
- Key Falco rules: shell in container, crypto mining, IMDS access, write to host paths, setUID execution
- Seccomp `RuntimeDefault` is the minimum — restrict syscalls for all production containers
- Kubernetes audit logging captures API-level behavior — who created that pod, who accessed that secret
- Response to runtime alert: isolate first (NetworkPolicy), collect forensics, then terminate
