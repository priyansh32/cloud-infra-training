# Terraform Basics

## Overview

Terraform is an Infrastructure as Code (IaC) tool by HashiCorp that enables declarative provisioning of infrastructure across cloud providers and services. In platform engineering, Terraform is the primary mechanism for creating, modifying, and destroying cloud infrastructure in a repeatable, auditable, version-controlled manner.

This document covers Terraform's core concepts (state, plan, apply, providers, resources, data sources), the internals of how Terraform works, and patterns for operating Terraform safely in production environments.

---

## Why It Matters in Cloud Infrastructure

- **Reproducibility**: Infrastructure defined as code can be recreated exactly — critical for DR, blue/green, multi-region
- **Auditability**: Every infrastructure change is a reviewed, committed, and applied code change
- **Drift detection**: `terraform plan` shows what changed outside of Terraform (console changes, manual edits)
- **Collaboration**: State locking and remote state enable teams to share infrastructure safely
- **Compliance**: Infrastructure policies as code (with Sentinel or OPA) enforced in CI/CD pipelines

---

## Architecture Diagram

### Terraform Execution Model

```
terraform plan / apply
       │
       ▼
[Terraform Core]
  - Reads .tf files (HCL)
  - Reads state file
  - Calls provider plugins
       │
       ├──> [AWS Provider Plugin]  ──> AWS APIs
       ├──> [K8s Provider Plugin]  ──> Kubernetes API
       └──> [Random/TLS/etc]
       │
[State File] (terraform.tfstate)
  - Tracks what Terraform created
  - Maps config to real cloud resources
  - Stored locally or in remote backend

Remote Backend (S3 + DynamoDB):
  S3 bucket  ← state file storage
  DynamoDB   ← state locking (prevent concurrent applies)
```

### Plan/Apply Flow

```
terraform apply
       │
       ▼
  Read .tf files
       │
       ▼
  Load current state (remote S3)
       │
       ▼
  Refresh: call provider APIs to get actual state
       │
       ▼
  Diff: desired state vs actual state
       │
       ▼
  Build dependency graph (DAG)
       │
       ▼
  Show plan (create/update/destroy)
       │
       ▼
  Lock state (DynamoDB)
       │
       ▼
  Apply changes (call provider APIs)
       │
       ▼
  Update state file
       │
       ▼
  Unlock state
```

---

## Deep Technical Explanation

### HCL Syntax Fundamentals

Terraform uses HCL (HashiCorp Configuration Language) — a declarative, JSON-compatible configuration language.

```hcl
# Terraform block: version constraints and backend
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"  # >= 5.0, < 6.0
    }
  }

  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/us-east-1/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}

# Provider configuration
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Terraform   = "true"
      Environment = var.environment
    }
  }
}

# Variable declarations
variable "aws_region" {
  type        = string
  description = "AWS region to deploy resources"
  default     = "us-east-1"
}

variable "instance_count" {
  type        = number
  description = "Number of instances"
  validation {
    condition     = var.instance_count > 0 && var.instance_count <= 20
    error_message = "Instance count must be between 1 and 20."
  }
}

# Resource
resource "aws_instance" "web" {
  count         = var.instance_count
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.medium"

  tags = {
    Name = "web-${count.index}"
  }
}

# Data source (read existing resources)
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Output
output "instance_ips" {
  value       = aws_instance.web[*].private_ip
  description = "Private IPs of web instances"
}

# Local values (computed expressions)
locals {
  name_prefix = "${var.environment}-${var.project}"
  common_tags = {
    Environment = var.environment
    Project     = var.project
    Owner       = var.team_email
  }
}
```

### Terraform State

State is the most critical and most misunderstood concept in Terraform.

**What state contains**:
- The last-known configuration of every managed resource
- Mapping from Terraform resource addresses to real resource IDs
- Dependency metadata
- Provider metadata

**Why state is required**:
Terraform cannot infer what it previously created. If you create an EC2 instance, Terraform records its ID in state. On the next `plan`, it compares desired config with state (and optionally refreshes from AWS API). Without state, Terraform would try to create a duplicate.

**Remote state backend (required for teams)**:
```hcl
terraform {
  backend "s3" {
    bucket         = "acme-terraform-state"
    key            = "services/api/prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "acme-terraform-locks"
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-east-1:123456789:key/xxx"
  }
}
```

**State file security**: State files contain sensitive data (private keys, passwords, database connection strings). Always encrypt at rest (S3 SSE-KMS), encrypt in transit (HTTPS), and restrict access via bucket policy.

### Dependency Graph

Terraform builds a Directed Acyclic Graph (DAG) of resources. Dependencies are determined by:
1. **Implicit**: One resource references another (`aws_subnet.private.id` → subnet must exist first)
2. **Explicit**: `depends_on` meta-argument

```hcl
resource "aws_db_instance" "main" {
  # ...
  db_subnet_group_name = aws_db_subnet_group.main.name  # implicit dependency
  depends_on = [aws_iam_role_policy_attachment.rds_monitoring]  # explicit
}
```

Terraform parallelizes operations on independent resources. Resources with dependencies are applied in topological order.

### Lifecycle Meta-Arguments

```hcl
resource "aws_security_group" "app" {
  # ...
  lifecycle {
    create_before_destroy = true  # Create new SG before destroying old
    prevent_destroy       = true  # Block terraform destroy
    ignore_changes        = [tags]  # Don't update if only tags changed
    replace_triggered_by  = [aws_launch_template.app.latest_version]
  }
}
```

**`create_before_destroy`**: Critical for resources that must have zero downtime (security groups, load balancers). Creates the replacement first, updates references, then destroys the old one.

**`prevent_destroy`**: Safeguard for databases, state buckets — adds a human speed bump.

### for_each vs count

`count`: Creates N identical resources. Referenced by index. If you remove element in the middle, Terraform destroys and recreates all subsequent resources.

`for_each`: Creates resources keyed by map/set. Removing an element only destroys that one. Preferred for most use cases.

```hcl
# count (fragile with lists)
resource "aws_subnet" "private" {
  count      = length(var.private_cidrs)
  cidr_block = var.private_cidrs[count.index]
}

# for_each (stable keys)
resource "aws_subnet" "private" {
  for_each   = { for idx, cidr in var.private_cidrs : "subnet-${idx}" => cidr }
  cidr_block = each.value

  tags = {
    Name = each.key
  }
}
```

---

## Example Code

### S3 Remote Backend Setup (Bootstrap)

```hcl
# bootstrap/main.tf — run this once, manually
resource "aws_s3_bucket" "state" {
  bucket = "acme-terraform-state-prod"
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.terraform.arn
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "lock" {
  name         = "acme-terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### Workspace-Based Environment Management

```hcl
# Use Terraform workspaces for environment separation
# workspace = dev, staging, prod

locals {
  env = terraform.workspace

  instance_types = {
    dev     = "t3.small"
    staging = "t3.medium"
    prod    = "c5.xlarge"
  }

  instance_counts = {
    dev     = 1
    staging = 2
    prod    = 6
  }
}

resource "aws_instance" "app" {
  count         = local.instance_counts[local.env]
  instance_type = local.instance_types[local.env]
  # ...
}
```

```bash
# Create and switch workspaces
terraform workspace new prod
terraform workspace select prod
terraform plan
```

### Complete EC2 + Security Group Example

```hcl
variable "vpc_id"          { type = string }
variable "private_subnets" { type = list(string) }
variable "environment"     { type = string }

data "aws_ami" "amazon_linux_2023" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

resource "aws_security_group" "app" {
  name_prefix = "${var.environment}-app-"
  description = "Application tier security group"
  vpc_id      = var.vpc_id

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_security_group_rule" "app_https_out" {
  type              = "egress"
  from_port         = 443
  to_port           = 443
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.app.id
  description       = "HTTPS outbound"
}

resource "aws_launch_template" "app" {
  name_prefix   = "${var.environment}-app-"
  image_id      = data.aws_ami.amazon_linux_2023.id
  instance_type = "t3.medium"

  network_interfaces {
    associate_public_ip_address = false
    security_groups             = [aws_security_group.app.id]
  }

  iam_instance_profile {
    name = aws_iam_instance_profile.app.name
  }

  metadata_options {
    http_tokens = "required"  # Enforce IMDSv2
  }

  user_data = base64encode(templatefile("${path.module}/user_data.sh.tpl", {
    environment = var.environment
    region      = data.aws_region.current.name
  }))

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_autoscaling_group" "app" {
  name_prefix = "${var.environment}-app-"
  vpc_zone_identifier = var.private_subnets
  min_size            = 2
  max_size            = 10
  desired_capacity    = 2

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  health_check_type         = "ELB"
  health_check_grace_period = 60

  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
      instance_warmup        = 120
    }
  }

  tag {
    key                 = "Name"
    value               = "${var.environment}-app"
    propagate_at_launch = true
  }
}
```

---

## Debugging Scenario

### Problem: `terraform apply` fails midway, state is partially applied

**Symptoms**:
- `terraform apply` errors on resource X
- Some resources were already created
- Re-running `apply` shows duplicate resource errors or further failures

**Investigation and Recovery**:

```bash
# Step 1: Check what's in state
terraform state list
# See: which resources were successfully created

# Step 2: Check what the error was
# The error message is usually the key — look for:
# - API rate limiting (throttling) → retry
# - Dependency on resource that doesn't exist → fix order
# - Permission denied → fix IAM role
# - Resource already exists → import it

# Step 3: If resource exists in AWS but not in state (was created manually or by partial apply)
terraform import aws_instance.web i-1234567890abcdef0

# Step 4: If resource in state doesn't match reality
terraform refresh  # updates state to match actual AWS resources
# Note: refresh is merged into plan in Terraform >= 0.15

# Step 5: If you need to remove a resource from state without destroying it
terraform state rm aws_instance.web  # Untrack but don't destroy

# Step 6: Inspect and manually edit state (dangerous!)
terraform state pull > state.json
# Edit state.json...
terraform state push state.json

# Step 7: Check if state is locked (previous apply crashed)
terraform force-unlock <lock-id>
# Or via DynamoDB:
aws dynamodb delete-item \
  --table-name terraform-state-lock \
  --key '{"LockID": {"S": "prod/us-east-1/terraform.tfstate"}}'
```

**Best practice**: Always run `terraform plan` before `apply`. Use `-target` for surgical applies during incident recovery.

---

## Interview Questions

1. **Explain Terraform state and why it's necessary.**

   State maps Terraform resource addresses to real cloud resource IDs and attributes. It's required because Terraform cannot query all cloud APIs on every run to discover what it previously created — state makes operations efficient and allows tracking of resources not discoverable via a single API call.

2. **What is the difference between `terraform refresh` and `terraform plan`?**

   `terraform refresh` queries actual cloud APIs and updates state to match reality (without changing any infrastructure). `terraform plan` does a refresh internally and then computes the diff between desired config and current state, showing what `apply` would do. In Terraform >=0.15, `plan` includes the refresh; explicit `refresh` is less common.

3. **How do you handle secrets in Terraform? What are the risks?**

   Terraform state contains resource attributes in plaintext, including passwords, private keys, and connection strings. Best practices: use SSM Parameter Store or Secrets Manager and reference via data sources (not hardcoded), enable S3 SSE-KMS on state bucket, use Vault provider for dynamic secrets, restrict state bucket access via IAM, avoid `output` of sensitive values (use `sensitive = true`).

4. **What is `create_before_destroy` and when is it critical?**

   Normally Terraform destroys then creates for replacements (which causes downtime). `create_before_destroy` reverses this: creates the new resource, updates all references, then destroys the old one. Critical for: security groups attached to resources, load balancer target groups, any resource that can't have a gap in availability.

5. **What is the difference between `count` and `for_each`?**

   `count` creates N instances indexed by integer. Removing an element from the middle of a list shifts indices, causing Terraform to destroy and recreate subsequent resources. `for_each` creates instances keyed by stable string identifiers. Adding/removing an element only affects that specific key. Always prefer `for_each` for sets of named resources.

6. **How would you structure Terraform for a large organization with 50+ microservices?**

   Separate state files per service/environment. Module library for reusable components (VPC, EKS cluster, RDS, etc.). Root modules compose library modules. Remote state data sources for cross-stack references. Terragrunt or Terraform stacks for DRY configuration. GitOps workflow: PR → plan in CI → approval → apply in CD. Workspaces or directory-per-environment for environment isolation.

---

## Key Takeaways

- Terraform state is the source of truth — protect it (remote backend, encryption, locking, versioning)
- `plan` before every `apply` — never apply without reviewing the diff
- Use `for_each` over `count` for stable, named resources
- `create_before_destroy` is essential for zero-downtime replacements
- Secrets in state are a major security risk — use external secret stores and `sensitive = true`
- Modularize aggressively — reusable modules enforce standards across teams
- State locking (DynamoDB) is mandatory for teams — prevents concurrent applies from corrupting state
