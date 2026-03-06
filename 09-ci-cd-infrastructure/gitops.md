# GitOps

## Overview

GitOps is an operational model where Git is the single source of truth for both application code and infrastructure configuration. All changes are made through pull requests, and automated systems continuously reconcile the cluster state with what's declared in Git. This model provides auditability, rollback capability, and eliminates configuration drift.

The two primary GitOps tools for Kubernetes are ArgoCD and Flux. Both watch Git repositories and apply changes to clusters when the repo changes.

---

## Architecture Diagram

### GitOps Flow (ArgoCD)

```
Developer
    │ git push / PR merge
    ▼
Git Repository (GitHub/GitLab)
    │ ArgoCD watches repo
    ▼
ArgoCD (control plane)
    │ compares repo state vs cluster state
    ├── In sync: no action
    └── Out of sync: apply diff to cluster
              │
              ▼
        Kubernetes Cluster
```

### Multi-Cluster GitOps Architecture

```
Git Repo (config/)
├── clusters/
│   ├── prod-us-east-1/    ← ArgoCD App watching this path
│   ├── prod-eu-west-1/    ← ArgoCD App watching this path
│   └── staging/           ← ArgoCD App watching this path
├── apps/
│   ├── api-server/
│   │   ├── base/          ← Shared config (kustomize base)
│   │   └── overlays/
│   │       ├── prod/      ← Production-specific patches
│   │       └── staging/   ← Staging-specific patches
└── infrastructure/
    ├── monitoring/
    └── ingress/
```

---

## Deep Technical Explanation

### ArgoCD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: api-server
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io
spec:
  project: production

  source:
    repoURL: https://github.com/acme/k8s-config
    targetRevision: main
    path: apps/api-server/overlays/prod

  destination:
    server: https://kubernetes.default.svc
    namespace: production

  syncPolicy:
    automated:
      prune: true      # Delete resources removed from Git
      selfHeal: true   # Revert manual changes in cluster
      allowEmpty: false
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
    - RespectIgnoreDifferences=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m

  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas  # HPA manages this, don't revert
```

### Kustomize for Environment Overlays

```yaml
# apps/api-server/base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 1
  template:
    spec:
      containers:
      - name: api
        image: my-registry/api:latest
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
---
# apps/api-server/overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: production

resources:
- ../../base

patches:
- patch: |-
    - op: replace
      path: /spec/replicas
      value: 6
  target:
    kind: Deployment
    name: api-server

images:
- name: my-registry/api
  newTag: v1.5.0  # Image promotions update this tag

configMapGenerator:
- name: api-config
  literals:
  - ENVIRONMENT=production
  - LOG_LEVEL=INFO
```

### Image Promotion Pipeline

```yaml
# .github/workflows/deploy.yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Build and push
      run: |
        IMAGE_TAG=${{ github.sha }}
        docker build -t my-registry/api:$IMAGE_TAG .
        docker push my-registry/api:$IMAGE_TAG

  update-config:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
    - name: Checkout k8s-config repo
      uses: actions/checkout@v4
      with:
        repository: acme/k8s-config
        token: ${{ secrets.GIT_TOKEN }}

    - name: Update image tag in staging
      run: |
        cd apps/api-server/overlays/staging
        kustomize edit set image my-registry/api:${{ github.sha }}
        git config user.email "ci@acme.com"
        git config user.name "CI Bot"
        git commit -am "chore: promote api to staging ${{ github.sha }}"
        git push

    # ArgoCD picks up the change and deploys to staging
    # After staging validation: open PR to update prod overlay
```

---

## Debugging Scenario

### Problem: ArgoCD shows OutOfSync but won't sync

```bash
# Check ArgoCD application status
argocd app get api-server

# View the diff
argocd app diff api-server
# Shows: what's in Git vs what's in cluster

# Common causes:
# 1. Resource exists in cluster but not in Git (created manually)
#    Fix: either add to Git or prune=true will delete it

# 2. HPA has changed replicas (not managed by GitOps)
#    Fix: add ignoreDifferences for /spec/replicas

# 3. Webhook delivery failed (ArgoCD didn't get notified of push)
argocd app sync api-server --force

# 4. Sync is failing due to validation error
argocd app sync api-server
# Shows: error from kubernetes API

# 5. Check ArgoCD logs
kubectl logs -n argocd deployment/argocd-application-controller | grep "api-server"
```

---

## Interview Questions

1. **What is GitOps and how does it differ from traditional CI/CD?** Traditional CI/CD: pipeline pushes changes to the cluster (push model). GitOps: Git is the source of truth; an agent in the cluster pulls and applies changes (pull model). GitOps provides: automatic drift detection and correction, full audit trail in Git history, rollback via `git revert`, no pipeline credentials with cluster access.

2. **Explain the difference between ArgoCD and Flux.** ArgoCD: UI-first, centralized multi-cluster management, rich visualization, application-centric model. Flux: CLI-first, designed as Kubernetes controllers, more composable, native integration with image automation and notification controllers. Both watch Git and reconcile. ArgoCD is more approachable; Flux is more Kubernetes-native.

3. **What is selfHeal in ArgoCD and what are its risks?** `selfHeal: true` means ArgoCD automatically reverts manual changes to the cluster — any `kubectl edit` or `kubectl apply` that differs from Git will be overwritten. Risk: emergencies may require manual intervention that selfHeal undoes. Mitigation: support `kubectl annotate` to pause auto-sync temporarily, use ArgoCD's `app.kubernetes.io/managed-by: argocd` and manual sync for critical rollback scenarios.

4. **How do you handle secrets in a GitOps workflow?** Never store plaintext secrets in Git. Options: Sealed Secrets (encrypt with cluster public key, store ciphertext in Git), External Secrets Operator (store reference in Git, secrets pulled from Vault/AWS Secrets Manager at runtime), SOPS (encrypt with KMS or GPG, decrypt in CI/CD before apply). Sealed Secrets is simplest; ESO is most secure and auditable.

---

## Key Takeaways

- GitOps makes Git the single source of truth — all changes go through PRs, full audit trail
- ArgoCD and Flux continuously reconcile cluster state to match Git — drift is automatically corrected
- Image promotion is a Git commit: CI builds image, updates the tag in the config repo, ArgoCD deploys
- Never store plaintext secrets in Git — use Sealed Secrets, ESO, or SOPS
- `ignoreDifferences` is essential for resources managed by other controllers (HPA-managed replicas, operator-managed fields)
- GitOps enables reliable rollback: `git revert` + ArgoCD sync = rollback in seconds