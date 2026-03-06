# CI/CD Basics

## Overview

Continuous Integration (CI) automatically builds and tests every code change. Continuous Delivery (CD) extends this by automatically releasing validated changes — to staging immediately, to production via a gate (human or automated). Together they create a fast, reliable feedback loop from commit to production.

---

## Pipeline Architecture

```
Developer pushes commit / opens PR
        │
        ▼
[GitHub / GitLab / Bitbucket]
        │ Webhook triggers CI
        ▼
[CI Runner] ── runs on every commit ──────────────────────────────────────────
        │
        ├── Lint + static analysis     (golangci-lint, ruff, tflint)
        ├── Unit tests                 (fast, isolated, no external deps)
        ├── Build Docker image         (multi-stage, BuildKit caching)
        ├── Security scan              (Trivy, Checkov, Semgrep)
        ├── Integration tests          (against real DB, in containers)
        ├── Push to ECR               (tagged with git SHA)
        └── ── on main branch only ──────────────────────────────────────────
                │
                ▼
[CD: Deploy to Staging]
        │
        ├── Update Kustomize overlay   (image tag → new SHA)
        ├── ArgoCD syncs staging       (GitOps — no pipeline kubectl)
        ├── Smoke tests                (health checks, critical paths)
        └── ── after smoke pass ─────────────────────────────────────────────
                │ (manual approval gate or automated)
                ▼
[CD: Deploy to Production]
        ├── Canary (5% traffic)
        ├── Monitor 10 min (error rate, latency)
        └── Full rollout or automatic rollback
```

---

## GitHub Actions — Complete CI Pipeline

```yaml
# .github/workflows/ci.yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

env:
  REGISTRY: 123456789.dkr.ecr.us-east-1.amazonaws.com
  IMAGE_NAME: api-server

permissions:
  id-token: write   # Required for OIDC → AWS (no static credentials)
  contents: read
  pull-requests: write

jobs:
  # ── Lint and Test ────────────────────────────────────────────────────────────
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - uses: actions/setup-go@v5
      with:
        go-version: '1.22'
        cache: true

    - name: Lint
      uses: golangci/golangci-lint-action@v4
      with:
        version: latest

    - name: Test
      run: |
        go test -race -coverprofile=coverage.out ./...
        go tool cover -func=coverage.out | grep total

    - name: Upload coverage
      uses: codecov/codecov-action@v4
      with:
        files: coverage.out

  # ── Security Scanning ────────────────────────────────────────────────────────
  security:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Run Trivy filesystem scan
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: fs
        security-checks: vuln,secret,config
        severity: HIGH,CRITICAL
        exit-code: '1'
        ignore-unfixed: true

    - name: Run Semgrep SAST
      uses: returntocorp/semgrep-action@v1
      with:
        config: >-
          p/golang
          p/secrets
          p/owasp-top-ten

  # ── Build and Push ───────────────────────────────────────────────────────────
  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.meta.outputs.version }}
    steps:
    - uses: actions/checkout@v4

    - name: Configure AWS credentials (OIDC — no static keys)
      uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789:role/github-actions-ecr-push
        aws-region: us-east-1

    - name: Login to ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v2

    - name: Docker metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=sha,prefix=,format=short
          type=ref,event=branch
          type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: ${{ github.event_name != 'pull_request' }}
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
        provenance: true   # SBOM attestation
        sbom: true

    - name: Scan pushed image
      if: github.event_name != 'pull_request'
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ steps.meta.outputs.version }}
        severity: CRITICAL
        exit-code: '1'

  # ── Deploy to Staging ────────────────────────────────────────────────────────
  deploy-staging:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: staging
    steps:
    - name: Checkout k8s-config repo
      uses: actions/checkout@v4
      with:
        repository: acme/k8s-config
        token: ${{ secrets.K8S_CONFIG_TOKEN }}
        path: k8s-config

    - name: Update staging image tag
      working-directory: k8s-config
      run: |
        cd apps/api-server/overlays/staging
        kustomize edit set image ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ needs.build.outputs.image-tag }}
        git config user.email "ci@acme.com"
        git config user.name "CI Bot"
        git add .
        git commit -m "chore: promote api-server to staging [${{ github.sha }}]"
        git push

    - name: Wait for ArgoCD sync
      run: |
        # Poll ArgoCD API until app synced and healthy
        for i in $(seq 1 30); do
          STATUS=$(curl -s -H "Authorization: Bearer ${{ secrets.ARGOCD_TOKEN }}" \
            https://argocd.internal/api/v1/applications/api-server-staging \
            | jq -r '.status.sync.status + ":" + .status.health.status')
          echo "ArgoCD status: $STATUS"
          if [ "$STATUS" = "Synced:Healthy" ]; then exit 0; fi
          sleep 20
        done
        echo "Timeout waiting for ArgoCD sync" && exit 1
```

---

## Deployment Strategies

```yaml
# Rolling Update (Kubernetes default)
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 2          # Create 2 new pods before removing old
    maxUnavailable: 0    # Never remove until replacement is ready
minReadySeconds: 30      # Wait 30s after Ready before counting as available

# Blue/Green (Argo Rollouts)
apiVersion: argoproj.io/v1alpha1
kind: Rollout
spec:
  strategy:
    blueGreen:
      activeService: api-server-active      # receives all prod traffic
      previewService: api-server-preview    # receives test traffic
      autoPromotionEnabled: false           # manual promotion
      scaleDownDelaySeconds: 60

# Canary (Argo Rollouts)
spec:
  strategy:
    canary:
      steps:
      - setWeight: 5       # 5% to canary
      - pause: {duration: 10m}
      - setWeight: 20
      - pause: {duration: 5m}
      - setWeight: 50
      - pause: {duration: 5m}
      - setWeight: 100
      analysis:
        templates:
        - templateName: success-rate
        startingStep: 2
        args:
        - name: service-name
          value: api-server-canary
```

---

## Interview Questions

1. **What is the difference between Continuous Delivery and Continuous Deployment?** Continuous Delivery: every commit is potentially releasable, deploys to staging automatically, requires a manual approval gate for production. Continuous Deployment: every commit that passes all tests deploys to production automatically — no human gate. Most companies use Continuous Delivery with automated staging and a manual production gate.

2. **How do you prevent a bad deployment from reaching production?** Multiple gates: lint, unit tests, security scan, image scan, integration tests, staging deploy, smoke tests, canary deployment with automated rollback on elevated error rate. Each gate must fail hard and block the pipeline. The canary + automated rollback is the last safety net.

3. **Explain OIDC federation for GitHub Actions → AWS authentication.** GitHub Actions generates a signed JWT token per job run from GitHub's OIDC provider. The AWS IAM role has a trust policy allowing `sts:AssumeRoleWithWebIdentity` from GitHub's OIDC provider with conditions on the repo and branch. No static AWS credentials are stored — the token is short-lived and job-scoped. This is significantly more secure than storing `AWS_ACCESS_KEY_ID` in GitHub Secrets.

4. **What is a feature flag and how does it complement CI/CD?** Feature flags decouple deployment from release. Code is deployed to production but the feature is disabled (flag=off). When ready to release, flip the flag — no deployment needed. Instant rollback: flip flag off without any deploy or rollback. This enables deploying frequently without exposing unfinished features, and decouples the engineering release from the business release decision.

---

## Key Takeaways

- CI runs on every commit: lint, test, build, scan — fast feedback catches bugs before review
- CD to staging is automatic; CD to production uses a gate (manual or automated canary + metrics)
- Use OIDC for GitHub Actions → AWS — no static credentials in secrets
- Canary deployments + automated rollback are the production safety net — not a rollback plan
- BuildKit layer caching (`type=gha`) keeps build times fast even as dependencies change
- GitOps pattern: CI updates image tag in config repo, ArgoCD reconciles cluster — pipeline never touches kubectl
