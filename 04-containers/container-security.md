# Container Security

## Overview

Container security is a multi-layer discipline covering image security (supply chain), runtime security (isolation), network security (policy), and orchestration security (RBAC, admission control). The attack surface in containerized environments spans the image build pipeline, the container runtime, the orchestration layer, and the cloud infrastructure beneath it.

---

## Architecture Diagram

### Container Security Layers

```
Supply Chain                Runtime                 Orchestration
─────────────────           ─────────────────       ─────────────────
Base image scanning         Seccomp profiles        RBAC
Dependency scanning         AppArmor/SELinux        Admission webhooks
SBOM generation             Capabilities            NetworkPolicy
Image signing (cosign)      User namespaces         PodSecurityStandards
Registry access control     Read-only rootfs        OPA/Gatekeeper
                            Resource limits         Secrets management
```

---

## Deep Technical Explanation

### Kubernetes Pod Security Standards

Three profiles enforced via admission controller:

```yaml
# Privileged: No restrictions (avoid)
# Baseline: Prevents known privilege escalations
# Restricted: Hardened, current best practices

# Apply to namespace:
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

### Secure Pod Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
    sysctls: []
  containers:
  - name: app
    image: my-app:v1.0.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: cache
      mountPath: /app/cache
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
  volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
```

### OPA/Gatekeeper Policies

```yaml
# Constraint Template: Require non-root
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequirenonroot
spec:
  crd:
    spec:
      names:
        kind: K8sRequireNonRoot
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package k8srequirenonroot
      violation[{"msg": msg}] {
        container := input.review.object.spec.containers[_]
        not container.securityContext.runAsNonRoot
        msg := sprintf("Container %v must run as non-root", [container.name])
      }

---
# Apply the constraint
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequireNonRoot
metadata:
  name: require-non-root
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Pod"]
    namespaces: ["production", "staging"]
```

### Image Signing with Cosign

```bash
# Sign an image after push
cosign sign --key cosign.key 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0.0

# Verify signature
cosign verify --key cosign.pub 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0.0

# Use keyless signing (OIDC-based, no key management)
cosign sign --yes my-image:latest
# Stores signature in Rekor transparency log

# Kubernetes: enforce signed images with Policy Controller
# (formerly Connaisseur or Kyverno imagePullPolicy rules)
```

### Secrets Management

```yaml
# BAD: Secret in environment variable from literal value
env:
- name: DB_PASSWORD
  value: "supersecret123"  # visible in pod spec, etcd, etc.

# BETTER: Secret from Kubernetes Secret object
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-credentials
      key: password

# BEST: External Secrets Operator + AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
  - secretKey: password
    remoteRef:
      key: prod/database/credentials
      property: password
```

---

## Example Commands

```bash
# Scan image for CVEs
trivy image --severity HIGH,CRITICAL my-image:latest
grype my-image:latest

# Generate SBOM
syft my-image:latest -o spdx-json > sbom.json
trivy image --format spdx-json my-image:latest > sbom.json

# Check pod security context
kubectl get pod my-pod -o jsonpath='{.spec.securityContext}'
kubectl get pod my-pod -o jsonpath='{.spec.containers[0].securityContext}'

# Audit privileged pods in cluster
kubectl get pods -A -o json | \
  jq '.items[] | select(.spec.containers[].securityContext.privileged == true) | .metadata.name'

# Check OPA/Gatekeeper violations
kubectl get constrainttemplate
kubectl get constraints
kubectl describe k8srequirenonroot require-non-root

# Runtime: check seccomp profile on running container
cat /proc/<pid>/status | grep Seccomp
# 0 = unconfined, 1 = strict, 2 = filter (seccomp-bpf active)
```

---

## Debugging Scenario

### Problem: Container fails with "Permission denied" after enabling readOnlyRootFilesystem

```bash
# Step 1: Identify which path needs to be writable
kubectl logs my-pod
# Error: "open /tmp/cache.tmp: read-only file system"
# OR: "mkdir /app/logs: read-only file system"

# Step 2: Add emptyDir volumes for writable paths
# In deployment spec:
volumes:
- name: tmp-vol
  emptyDir: {}
- name: logs-vol
  emptyDir:
    medium: Memory  # For sensitive temp data, use memory-backed tmpfs
    sizeLimit: 100Mi

volumeMounts:
- name: tmp-vol
  mountPath: /tmp
- name: logs-vol
  mountPath: /app/logs

# Step 3: If the app writes to its own directory (e.g., /app/cache)
# Consider whether this is necessary — ideally log to stdout, cache externally
# If necessary: add another emptyDir mount

# Step 4: Verify it works
kubectl exec -it my-pod -- ls -la /tmp
kubectl exec -it my-pod -- touch /tmp/test && echo "writable"
kubectl exec -it my-pod -- touch /app/main.py && echo "ERROR: should be readonly"
```

---

## Interview Questions

1. **What are the most important container security controls to implement first?** Run as non-root, readOnlyRootFilesystem, drop ALL capabilities, no privilege escalation, seccomp RuntimeDefault profile. Then: image scanning in CI, signed images with Cosign, NetworkPolicy default-deny, OPA/Gatekeeper policies for cluster-wide enforcement.

2. **Explain the difference between Kubernetes Secrets and external secret managers.** Kubernetes Secrets are base64-encoded (not encrypted) in etcd by default, accessible to anyone with RBAC access to the namespace. AWS Secrets Manager / HashiCorp Vault: encrypted at rest, fine-grained access control, automatic rotation, audit logging. Use External Secrets Operator to sync external secrets to Kubernetes Secrets, combining external security with native consumption.

3. **What is a supply chain attack in the context of containers, and how do you prevent it?** A supply chain attack compromises software at the build/distribution phase: malicious base image, compromised dependency, or tampered registry. Prevention: pin base images by digest (`FROM python@sha256:xxxx`), use private registries with admission control, scan images in CI, sign images with Cosign and verify signatures in admission webhooks, generate and attest SBOMs.

4. **What does seccomp do for containers and how does RuntimeDefault differ from Unconfined?** Seccomp (secure computing mode) restricts which Linux syscalls a container can make. `Unconfined` = no restrictions (any syscall). `RuntimeDefault` = the runtime's default profile (containerd/runc), which blocks ~50 dangerous syscalls (e.g., `ptrace`, `personality`, `keyctl`) while allowing all needed for normal operation. Custom profiles can further restrict per application.

---

## Key Takeaways

- Container security is defense-in-depth: supply chain → build → runtime → network → orchestration
- The minimum security context: `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: ALL`
- Kubernetes Secrets are NOT secure by default — etcd encryption + external secret manager is the standard
- OPA/Gatekeeper enforces security policies at admission time — prevents insecure pods from being created
- Image signing (Cosign) and scanning (Trivy) close supply chain attack vectors
- Pod Security Standards (enforce: restricted) provide a namespace-level security baseline