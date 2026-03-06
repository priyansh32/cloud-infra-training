# Terraform Modules

## Overview

Terraform modules are reusable, encapsulated collections of resources with defined inputs (variables) and outputs. They are the mechanism for enforcing infrastructure standards across teams and eliminating copy-paste of repetitive configuration. A module is simply a directory of `.tf` files — every Terraform config is technically a module.

---

## Architecture

```
Root Module (live/prod/main.tf)
    │
    ├── module "vpc"         ← ./modules/vpc
    ├── module "eks"         ← ./modules/eks  (uses vpc outputs)
    ├── module "rds"         ← ./modules/rds  (uses vpc outputs)
    └── module "monitoring"  ← git::github.com/acme/tf-modules//monitoring?ref=v2.1.0

Module structure:
modules/eks-cluster/
    ├── main.tf        ← resources
    ├── variables.tf   ← inputs (with types, descriptions, validation)
    ├── outputs.tf     ← what callers can reference
    ├── versions.tf    ← required_providers + terraform version constraint
    └── README.md
```

---

## Module Definition

### variables.tf
```hcl
variable "cluster_name" {
  type        = string
  description = "EKS cluster name, 3-40 chars, lowercase alphanumeric/hyphens"
  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,39}$", var.cluster_name))
    error_message = "Must be 3-40 lowercase alphanumeric or hyphens, starting with a letter."
  }
}

variable "kubernetes_version" {
  type    = string
  default = "1.29"
}

variable "node_groups" {
  type = map(object({
    instance_types = list(string)
    min_size       = number
    max_size       = number
    desired_size   = number
    labels         = map(string)
    taints = list(object({
      key    = string
      value  = string
      effect = string
    }))
  }))
  default = {}
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

### main.tf
```hcl
locals {
  common_tags = merge(var.tags, {
    ManagedBy   = "terraform"
    ClusterName = var.cluster_name
  })
}

resource "aws_eks_cluster" "this" {
  name     = var.cluster_name
  version  = var.kubernetes_version
  role_arn = aws_iam_role.cluster.arn

  vpc_config {
    subnet_ids              = var.subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = var.enable_public_endpoint
    public_access_cidrs     = var.public_access_cidrs
  }

  encryption_config {
    provider { key_arn = var.kms_key_arn }
    resources = ["secrets"]
  }

  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]

  tags = local.common_tags

  depends_on = [
    aws_iam_role_policy_attachment.cluster_AmazonEKSClusterPolicy,
    aws_cloudwatch_log_group.eks,
  ]
}

resource "aws_eks_node_group" "this" {
  for_each = var.node_groups

  cluster_name    = aws_eks_cluster.this.name
  node_group_name = each.key
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = var.private_subnet_ids
  instance_types  = each.value.instance_types

  scaling_config {
    min_size     = each.value.min_size
    max_size     = each.value.max_size
    desired_size = each.value.desired_size
  }

  dynamic "taint" {
    for_each = each.value.taints
    content {
      key    = taint.value.key
      value  = taint.value.value
      effect = taint.value.effect
    }
  }

  labels = each.value.labels

  update_config { max_unavailable_percentage = 25 }

  lifecycle {
    create_before_destroy = true
    ignore_changes        = [scaling_config[0].desired_size]  # HPA manages replicas
  }

  tags = local.common_tags
}
```

### outputs.tf
```hcl
output "cluster_name" {
  value       = aws_eks_cluster.this.name
  description = "EKS cluster name"
}

output "cluster_endpoint" {
  value       = aws_eks_cluster.this.endpoint
  description = "EKS API server endpoint"
}

output "cluster_ca_certificate" {
  value     = aws_eks_cluster.this.certificate_authority[0].data
  sensitive = true
}

output "oidc_issuer_url" {
  value       = aws_eks_cluster.this.identity[0].oidc[0].issuer
  description = "OIDC issuer URL — used to configure IRSA"
}

output "node_role_arn" {
  value = aws_iam_role.node.arn
}
```

### Consuming the Module
```hcl
# live/prod/main.tf
module "eks" {
  source = "../../modules/eks-cluster"
  # Pin to a git tag in production — never use floating refs
  # source = "git::https://github.com/acme/tf-modules.git//eks-cluster?ref=v3.2.1"

  cluster_name        = "prod-us-east-1"
  kubernetes_version  = "1.29"
  subnet_ids          = module.vpc.subnet_ids
  private_subnet_ids  = module.vpc.private_subnet_ids
  kms_key_arn         = aws_kms_key.eks.arn
  enable_public_endpoint = false

  node_groups = {
    general = {
      instance_types = ["m6i.xlarge", "m6a.xlarge"]
      min_size       = 3
      max_size       = 30
      desired_size   = 6
      labels         = { role = "general" }
      taints         = []
    }
    spot = {
      instance_types = ["m6i.xlarge", "m6a.xlarge", "m5.xlarge"]
      min_size       = 0
      max_size       = 50
      desired_size   = 0
      labels         = { role = "spot" }
      taints = [{
        key    = "spot"
        value  = "true"
        effect = "NO_SCHEDULE"
      }]
    }
  }

  tags = {
    Environment = "production"
    Team        = "platform"
    CostCenter  = "infra"
  }
}

# Reference module outputs
output "kubeconfig_cmd" {
  value = "aws eks update-kubeconfig --name ${module.eks.cluster_name} --region us-east-1"
}
```

---

## Interview Questions

1. **What is the purpose of Terraform modules?** Modules encapsulate a reusable infrastructure pattern behind a defined interface (variables = inputs, outputs = exports). Benefits: DRY infrastructure (write once, use everywhere), standards enforcement (all EKS clusters share the same security baseline), versioning (pin to a git tag), team autonomy (use a module without understanding its internals).

2. **How do you version Terraform modules?** Git tags on the module repository — e.g., `?ref=v3.2.1`. Follow semantic versioning: patch for bug fixes that don't change the interface, minor for new optional variables, major for breaking changes (renamed outputs, removed variables). Pin to exact versions in production; never use floating refs like `main` in production.

3. **When should you use `for_each` vs `count` in a module?** Use `for_each` when the collection has stable string keys — removing an element doesn't shift indices. Use `count` only for simple enable/disable patterns (`count = var.enabled ? 1 : 0`). With `count`, removing element 0 from a list shifts all subsequent elements, causing unexpected destroy+recreate. `for_each` with a map is almost always the right choice.

---

## Key Takeaways

- Every directory of `.tf` files is a module — the distinction is between root modules (directly applied) and child modules (called by others)
- Always define `variables.tf` with types, descriptions, and validation rules — they are the module's public API
- Output everything a caller might need — they cannot access internal resource attributes directly
- Pin module sources to exact git tags in production — floating refs cause silent drift
- `for_each` over maps gives stable resource addresses; `count` with lists causes plan churn when elements are removed
