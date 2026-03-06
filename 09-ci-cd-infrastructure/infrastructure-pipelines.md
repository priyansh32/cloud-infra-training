# Infrastructure Pipelines

## Overview

Infrastructure pipelines apply CI/CD discipline to Terraform, Helm, and Kubernetes manifests: every change is linted, validated, security-scanned, planned, peer-reviewed, and applied automatically via pipeline — never by hand. This creates an auditable, reversible, safe path for infrastructure changes.

---

## Architecture

```
Developer opens PR with Terraform change
        │
        ▼
[GitHub PR + CI pipeline]
        │
        ├── terraform fmt -check       (style)
        ├── terraform validate         (syntax + provider schema)
        ├── tflint                     (AWS-specific linting rules)
        ├── checkov / tfsec            (security misconfiguration scan)
        ├── terraform plan             (preview — posts diff as PR comment)
        └── OPA/Conftest policy check  (governance: e.g., no public S3 buckets)
        │
        │ PR approved + merged to main
        ▼
[CD pipeline — applies to appropriate environment]
        │
        ├── terraform plan  (confirm no drift since PR was opened)
        ├── terraform apply
        ├── terraform output (capture and store outputs)
        └── Notify Slack + create audit record
```

---

## Atlantis (Terraform PR Automation)

```yaml
# atlantis.yaml — repo root
version: 3
automerge: false
delete_source_branch_on_merge: false

projects:
- name: prod-networking
  dir: live/prod/networking
  workspace: default
  terraform_version: v1.6.5
  autoplan:
    when_modified: ["**/*.tf", "**/*.tfvars", "../../../modules/**/*.tf"]
    enabled: true
  apply_requirements: [approved, mergeable, undiverged]

- name: prod-eks
  dir: live/prod/eks
  workspace: default
  autoplan:
    enabled: true
    when_modified: ["**/*.tf", "../../../modules/eks/**/*.tf"]
  apply_requirements: [approved, mergeable]

- name: staging-eks
  dir: live/staging/eks
  workspace: default
  autoplan:
    enabled: true
  apply_requirements: [mergeable]  # No approval required for staging
```

```
# Workflow: developer comments in PR:
atlantis plan     → runs terraform plan, posts output as PR comment
atlantis apply    → runs terraform apply (only after apply_requirements met)
atlantis unlock   → clears plan lock if stuck
atlantis version  → shows terraform version

# Example PR comment output:
# Ran Plan for dir: live/prod/eks workspace: default
#
# Plan: 2 to add, 1 to change, 0 to destroy.
#
# Show Output:
# + aws_eks_node_group.this["spot"]
#   + node_group_name = "spot"
#   + instance_types  = ["m6i.xlarge"]
# ~ aws_eks_cluster.this
#   ~ version: "1.28" -> "1.29"
```

---

## GitHub Actions Terraform Pipeline

```yaml
# .github/workflows/terraform.yaml
name: Terraform

on:
  push:
    branches: [main]
    paths: ['live/**', 'modules/**']
  pull_request:
    paths: ['live/**', 'modules/**']

permissions:
  id-token: write
  contents: read
  pull-requests: write

env:
  TF_VERSION: 1.6.5
  TF_WORKING_DIR: live/prod/eks

jobs:
  plan:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ env.TF_WORKING_DIR }}
    steps:
    - uses: actions/checkout@v4

    - uses: hashicorp/setup-terraform@v3
      with:
        terraform_version: ${{ env.TF_VERSION }}

    - name: Configure AWS (OIDC)
      uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789:role/github-actions-terraform-plan
        aws-region: us-east-1

    - name: Terraform Init
      run: terraform init -input=false

    - name: Terraform Format Check
      run: terraform fmt -check -recursive -diff
      working-directory: .

    - name: Terraform Validate
      run: terraform validate

    - name: tflint
      uses: terraform-linters/setup-tflint@v4
    - run: |
        tflint --init
        tflint --recursive

    - name: Checkov Security Scan
      uses: bridgecrewio/checkov-action@master
      with:
        directory: ${{ env.TF_WORKING_DIR }}
        framework: terraform
        soft_fail: false
        skip_check: CKV_AWS_144  # S3 cross-region replication (not required for all buckets)

    - name: Terraform Plan
      id: plan
      run: |
        terraform plan \
          -input=false \
          -no-color \
          -out=tfplan \
          2>&1 | tee plan.txt
        echo "exitcode=${PIPESTATUS[0]}" >> $GITHUB_OUTPUT

    - name: Post Plan to PR
      uses: actions/github-script@v7
      if: github.event_name == 'pull_request'
      with:
        script: |
          const fs = require('fs');
          const plan = fs.readFileSync('${{ env.TF_WORKING_DIR }}/plan.txt', 'utf8');
          const maxLength = 65000;
          const truncated = plan.length > maxLength
            ? plan.slice(0, maxLength) + '\n... truncated ...'
            : plan;

          await github.rest.issues.createComment({
            owner: context.repo.owner,
            repo: context.repo.repo,
            issue_number: context.issue.number,
            body: [
              '## Terraform Plan — `${{ env.TF_WORKING_DIR }}`',
              '```hcl',
              truncated,
              '```',
            ].join('\n')
          });

  apply:
    needs: plan
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production          # Requires environment protection rules
    defaults:
      run:
        working-directory: ${{ env.TF_WORKING_DIR }}
    steps:
    - uses: actions/checkout@v4
    - uses: hashicorp/setup-terraform@v3
      with:
        terraform_version: ${{ env.TF_VERSION }}

    - name: Configure AWS (apply role — broader permissions)
      uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789:role/github-actions-terraform-apply
        aws-region: us-east-1

    - name: Terraform Init
      run: terraform init -input=false

    - name: Terraform Apply
      run: terraform apply -auto-approve -input=false

    - name: Capture Outputs
      id: outputs
      run: terraform output -json > outputs.json

    - name: Notify Slack
      uses: slackapi/slack-github-action@v1
      with:
        channel-id: '#platform-deployments'
        payload: |
          {
            "text": "✅ Terraform applied: ${{ env.TF_WORKING_DIR }} by ${{ github.actor }}"
          }
      env:
        SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

---

## OPA/Conftest Policy Enforcement

```rego
# policies/terraform/no_public_s3.rego
package main

import future.keywords.in

deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_s3_bucket_public_access_block"
  resource.change.after.block_public_acls == false
  msg := sprintf("S3 bucket '%s' must have block_public_acls=true", [resource.address])
}

deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_security_group_rule"
  resource.change.after.cidr_blocks[_] == "0.0.0.0/0"
  resource.change.after.from_port == 22
  msg := sprintf("Security group rule '%s' must not allow SSH (22) from 0.0.0.0/0", [resource.address])
}

deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_db_instance"
  resource.change.after.publicly_accessible == true
  msg := sprintf("RDS instance '%s' must not be publicly accessible", [resource.address])
}
```

```bash
# Run in CI:
terraform plan -out=tfplan.binary
terraform show -json tfplan.binary > tfplan.json
conftest test --policy policies/terraform tfplan.json
```

---

## Interview Questions

1. **Why should infrastructure code go through a PR pipeline?** Same reasons as application code: peer review catches mistakes (a misconfigured security group can expose data), automated checks catch security issues (Checkov finds open S3 buckets), plan output shows exact changes before apply (no surprises), and the merge creates an audit trail. Infrastructure changes have larger blast radius than most application changes.

2. **What is terraform plan in a CI context and why is it critical?** `terraform plan` computes the diff between HCL configuration and current state (remote state + live AWS APIs), showing exactly what apply would do. In CI: run plan on every PR, post the output as a PR comment — reviewers see "1 to destroy: aws_rds_cluster.production" and can catch catastrophic changes before they happen. Never apply without reviewing the plan.

3. **How do you separate plan and apply permissions in a pipeline?** Plan role: read-only AWS permissions (describe/list/get) to generate the plan. Apply role: write permissions to create/modify/delete resources. The plan job uses the plan role; the apply job uses the apply role. The apply role is accessed only after PR merge to main and optionally after a manual approval in GitHub Environments. This prevents a compromised PR from being able to make changes.

4. **What is Atlantis and how does it compare to GitHub Actions for Terraform?** Atlantis is a self-hosted server that automates Terraform via PR comments (`atlantis plan`, `atlantis apply`). It handles locking, concurrent execution, and posting plan output — purpose-built for Terraform. GitHub Actions is more flexible but requires more setup for Terraform-specific features. Atlantis is simpler for pure Terraform workflows; GitHub Actions is better when you need to integrate Terraform with other CI steps.

---

## Key Takeaways

- Infrastructure changes must go through PR pipelines: format → validate → lint → security scan → plan → review → apply
- `terraform plan` output on PRs is the most important safety gate — require it to be reviewed
- Separate plan IAM role (read-only) from apply IAM role (write) — defense in depth
- OPA/Conftest enforces governance policies at plan time — blocks non-compliant resources before they're created
- Never `terraform apply` manually to production — all applies via CI/CD pipeline with audit trail
- Atlantis is purpose-built Terraform PR automation; GitHub Actions works but needs more configuration
