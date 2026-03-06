# Kubernetes Production Architecture

## Overview

A production-grade Kubernetes cluster is not just a working cluster — it's a cluster that is secure, observable, highly available, cost-efficient, and operationally manageable by a team. This document covers the complete production architecture for EKS: cluster setup, add-on selection, multi-tenancy, GitOps integration, and operational patterns.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  EKS Control Plane (AWS-managed)                                             │
│  API Server (multi-AZ) + etcd (managed) + Scheduler + Controller Manager    │
└─────────────────────────────┬────────────────────────────────────────────────┘
                              │ kubelet + CRI (containerd)
┌─────────────────────────────▼────────────────────────────────────────────────┐
│  Data Plane: Node Groups (EKS Managed) + Karpenter NodePools                │
│                                                                              │
│  Namespaces:                                                                 │
│    kube-system          ← core addons (CoreDNS, kube-proxy, CNI)            │
│    cert-manager         ← TLS certificate lifecycle                          │
│    ingress-nginx        ← Ingress controller                                 │
│    monitoring           ← Prometheus, Grafana, AlertManager                  │
│    falco                ← Runtime security                                   │
│    argocd               ← GitOps                                             │
│    external-secrets     ← AWS Secrets Manager sync                           │
│    karpenter            ← Node autoscaler                                    │
│    production           ← Application workloads                              │
│    staging              ← Application workloads                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Add-Ons Selection

```
Networking:
  CNI: Cilium (eBPF, NetworkPolicy, L7 policy, Hubble observability)
  DNS: CoreDNS (built-in, tune replicas for scale)
  Ingress: nginx Ingress + AWS LBC (nginx for services, LBC for WAF-integrated endpoints)

Security:
  cert-manager: TLS certificate issuance (Let's Encrypt or ACM Private CA)
  external-secrets: sync from AWS Secrets Manager → Kubernetes Secrets
  OPA/Gatekeeper: admission control, policy enforcement
  Falco: runtime threat detection
  Trivy Operator: continuous vulnerability scanning of running images

Autoscaling:
  HPA: pod-level (CPU, memory, custom metrics via KEDA)
  Karpenter: node-level (faster, smarter than Cluster Autoscaler)
  KEDA: event-driven autoscaling (scale to zero based on SQS depth, Kafka lag)

Observability:
  kube-prometheus-stack: Prometheus + Grafana + AlertManager
  Loki: log aggregation
  Tempo: distributed tracing
  Opencost: Kubernetes cost allocation

GitOps:
  ArgoCD: declarative application delivery, multi-cluster
```

---

## Cluster Configuration (EKS + Terraform)

```hcl
# Key cluster settings for production
resource "aws_eks_cluster" "prod" {
  name    = "prod-us-east-1"
  version = "1.29"

  kubernetes_network_config {
    service_ipv4_cidr = "172.20.0.0/16"   # Non-overlapping with VPC
    ip_family         = "ipv4"
  }

  vpc_config {
    subnet_ids              = module.vpc.private_subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = false    # Private cluster — access via bastion or SSM
    security_group_ids      = [aws_security_group.cluster.id]
  }

  encryption_config {
    provider { key_arn = aws_kms_key.eks.arn }
    resources = ["secrets"]    # etcd secrets encrypted at rest
  }

  # All control plane logs to CloudWatch
  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]

  access_config {
    authentication_mode                         = "API_AND_CONFIG_MAP"
    bootstrap_cluster_creator_admin_permissions = false   # Use explicit access entries
  }
}

# Managed node group for system components (CoreDNS, kube-proxy, Cilium, etc.)
resource "aws_eks_node_group" "system" {
  cluster_name    = aws_eks_cluster.prod.name
  node_group_name = "system"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = module.vpc.private_subnet_ids  # All 3 AZs

  instance_types = ["m6i.large"]  # Small but reliable, only for system pods

  scaling_config {
    min_size     = 3    # One per AZ minimum
    max_size     = 6
    desired_size = 3
  }

  labels = { role = "system" }
  taint {
    key    = "CriticalAddonsOnly"
    value  = "true"
    effect = "NO_SCHEDULE"
  }

  update_config { max_unavailable_percentage = 33 }

  lifecycle {
    create_before_destroy = true
    ignore_changes        = [scaling_config[0].desired_size]
  }
}
```

---

## RBAC and Multi-Tenancy

```yaml
# Team RBAC: platform team has cluster-admin, product teams have namespace-admin
# Pattern: one namespace per team or per service

# Platform team ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: platform-team-cluster-admin
subjects:
- kind: Group
  name: platform-engineers           # AWS SSO group, mapped via aws-auth
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io

---
# Backend team: namespace-admin for their namespace only
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: backend-team-admin
  namespace: backend
subjects:
- kind: Group
  name: backend-engineers
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: admin                  # Built-in: full namespace access, no cluster resources
  apiGroup: rbac.authorization.k8s.io

---
# CI/CD service account: deploy only
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-deployer
  namespace: backend
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "update", "patch"]
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
```

---

## Resource Quotas and LimitRanges

```yaml
# Namespace-level resource limits prevent one team from starving another
apiVersion: v1
kind: ResourceQuota
metadata:
  name: backend-quota
  namespace: backend
spec:
  hard:
    requests.cpu: "50"
    requests.memory: 100Gi
    limits.cpu: "100"
    limits.memory: 200Gi
    pods: "200"
    count/deployments.apps: "20"
    count/services: "30"
    persistentvolumeclaims: "10"

---
# Default resource requests/limits for pods that don't specify them
apiVersion: v1
kind: LimitRange
metadata:
  name: backend-defaults
  namespace: backend
spec:
  limits:
  - type: Container
    default:
      cpu: "500m"
      memory: "512Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    max:
      cpu: "4"
      memory: "8Gi"
    min:
      cpu: "10m"
      memory: "32Mi"
```

---

## OPA/Gatekeeper Policies

```yaml
# Require all deployments to have resource requests
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequireresources
spec:
  crd:
    spec:
      names:
        kind: K8sRequireResources
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package k8srequireresources
      violation[{"msg": msg}] {
        container := input.review.object.spec.containers[_]
        not container.resources.requests.cpu
        msg := sprintf("Container %v missing CPU request", [container.name])
      }
      violation[{"msg": msg}] {
        container := input.review.object.spec.containers[_]
        not container.resources.requests.memory
        msg := sprintf("Container %v missing memory request", [container.name])
      }

---
# Enforce the constraint across all non-system namespaces
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequireResources
metadata:
  name: require-resources
spec:
  match:
    kinds:
    - apiGroups: ["apps"]
      kinds: ["Deployment", "StatefulSet", "DaemonSet"]
    excludedNamespaces: ["kube-system", "monitoring", "falco"]
```

---

## Production Upgrade Process

```bash
# EKS control plane upgrade (managed — minimal disruption)
# 1. Review release notes and deprecated APIs
# 2. Test in staging cluster first
# 3. Upgrade control plane
aws eks update-cluster-version \
  --name prod-us-east-1 \
  --kubernetes-version 1.30

# Monitor upgrade status
aws eks describe-cluster --name prod-us-east-1 \
  --query 'cluster.{Version:version, Status:status}'

# 4. Upgrade managed node groups (one at a time)
aws eks update-nodegroup-version \
  --cluster-name prod-us-east-1 \
  --nodegroup-name system

# 5. Update add-on versions
aws eks update-addon \
  --cluster-name prod-us-east-1 \
  --addon-name coredns \
  --addon-version v1.11.1-eksbuild.4

# 6. Update application dependencies
# Update kubectl, helm, AWS CLI versions used in CI/CD
```

---

## Interview Questions

1. **How do you design namespace strategy for a multi-team Kubernetes cluster?** Options: one namespace per team (simple RBAC, shared cluster resources), one namespace per environment per team (`team-a-prod`, `team-a-staging`), or separate clusters per environment. For most organizations: separate clusters for prod vs non-prod, then namespace per team within each cluster. Use ResourceQuotas to prevent resource hogging, LimitRanges to set defaults.

2. **What add-ons do you always install on a production EKS cluster?** Minimum: Cilium (networking + NetworkPolicy), cert-manager (TLS), external-secrets (secrets sync), kube-prometheus-stack (observability), ArgoCD (GitOps), Karpenter (node autoscaling), Falco (runtime security), OPA/Gatekeeper (policy enforcement), AWS LBC (ALB provisioning). Each serves a distinct need — omitting any creates a gap.

3. **How do you upgrade a Kubernetes cluster with zero downtime?** Control plane first (AWS upgrades this with no downtime for managed EKS). Then node groups: use `maxUnavailable=1` or surge upgrades. PodDisruptionBudgets prevent evicting all pods of a service simultaneously. Topology spread constraints ensure pods are spread across nodes — draining one node doesn't take all pods offline. Test in staging first. Rolling upgrades: old and new version coexist briefly.

4. **What is KEDA and when do you use it over standard HPA?** KEDA (Kubernetes Event-Driven Autoscaling) scales deployments to zero and back based on external event sources: SQS queue depth, Kafka consumer lag, Cron schedule, Azure Service Bus, Prometheus metrics. Standard HPA scales based on CPU/memory and doesn't scale to zero. Use KEDA for batch processing workloads, async consumers, and anything that should be completely idle when there's no work.

5. **How do you handle secrets rotation in Kubernetes?** Use External Secrets Operator (ESO) to sync from AWS Secrets Manager. When a secret is rotated in Secrets Manager, ESO's refresh interval (e.g., 1h) causes it to update the Kubernetes Secret. The deployment must be restarted to pick up the new secret (use `reloader` tool for automatic restart on Secret change). For database credentials: use IAM authentication (no static password) or short-lived credentials with automatic refresh.

---

## Key Takeaways

- Private cluster + SSM Session Manager or bastion is the secure access pattern for production EKS
- System node group with `CriticalAddonsOnly` taint isolates platform components from application pods
- RBAC: platform team = cluster-admin, product teams = namespace-scoped, CI/CD = minimal deploy permissions
- ResourceQuotas + LimitRanges prevent resource starvation and enforce baseline pod quality
- OPA/Gatekeeper enforces policy at admission time — rejects non-compliant resources before they're created
- Production upgrade process: staging first, control plane, then node groups one at a time, then add-ons
- Complete add-on stack: Cilium + cert-manager + ESO + kube-prometheus-stack + ArgoCD + Karpenter + Falco + Gatekeeper
