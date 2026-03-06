# Terraform AWS Example — Production EKS Cluster

## Overview

A complete, production-grade Terraform configuration for an EKS cluster with VPC, IAM, IRSA, and Karpenter. This reference architecture demonstrates patterns used in real platform engineering work: modular structure, state management, remote backends, workspace separation, and security best practices.

---

## Repository Layout

```
infrastructure/
├── modules/
│   ├── vpc/
│   └── eks/
├── live/
│   ├── prod/
│   │   ├── backend.tf       ← remote state in S3
│   │   ├── providers.tf     ← AWS + Kubernetes providers
│   │   ├── main.tf          ← module calls
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── terraform.tfvars
│   └── staging/
│       └── ...              ← identical structure, different tfvars
└── scripts/
    └── bootstrap-state.sh   ← create S3 bucket + DynamoDB table for state
```

---

## State Bootstrap

```bash
#!/bin/bash
# scripts/bootstrap-state.sh
# Run ONCE manually before any terraform commands

REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="tfstate-${ACCOUNT_ID}-${REGION}"
TABLE="tfstate-locks"

# Create S3 bucket for state
aws s3api create-bucket \
  --bucket $BUCKET \
  --region $REGION

aws s3api put-bucket-versioning \
  --bucket $BUCKET \
  --versioning-configuration Status=Enabled

aws s3api put-bucket-encryption \
  --bucket $BUCKET \
  --server-side-encryption-configuration '{
    "Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "aws:kms"}}]
  }'

aws s3api put-public-access-block \
  --bucket $BUCKET \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# DynamoDB table for state locking
aws dynamodb create-table \
  --table-name $TABLE \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region $REGION

echo "State backend ready: s3://${BUCKET} + DynamoDB ${TABLE}"
```

## backend.tf
```hcl
terraform {
  backend "s3" {
    bucket         = "tfstate-123456789-us-east-1"
    key            = "live/prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-east-1:123456789:key/xxx"
    dynamodb_table = "tfstate-locks"
  }

  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.30"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.24"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.12"
    }
  }
}
```

## providers.tf
```hcl
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      ManagedBy   = "terraform"
      Environment = var.environment
      Repository  = "github.com/acme/infrastructure"
    }
  }
}

# Kubernetes provider — depends on EKS cluster existing
provider "kubernetes" {
  host                   = module.eks.cluster_endpoint
  cluster_ca_certificate = base64decode(module.eks.cluster_ca_certificate)
  exec {
    api_version = "client.authentication.k8s.io/v1beta1"
    command     = "aws"
    args        = ["eks", "get-token", "--cluster-name", module.eks.cluster_name]
  }
}

provider "helm" {
  kubernetes {
    host                   = module.eks.cluster_endpoint
    cluster_ca_certificate = base64decode(module.eks.cluster_ca_certificate)
    exec {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "aws"
      args        = ["eks", "get-token", "--cluster-name", module.eks.cluster_name]
    }
  }
}
```

## main.tf
```hcl
# ── KMS key for EKS secrets encryption ───────────────────────────────────────
resource "aws_kms_key" "eks" {
  description             = "EKS secrets encryption key"
  deletion_window_in_days = 30
  enable_key_rotation     = true
}

resource "aws_kms_alias" "eks" {
  name          = "alias/${var.cluster_name}-eks"
  target_key_id = aws_kms_key.eks.key_id
}

# ── VPC ───────────────────────────────────────────────────────────────────────
module "vpc" {
  source = "../../modules/vpc"

  name             = var.cluster_name
  cidr             = "10.50.0.0/16"
  azs              = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets  = ["10.50.0.0/20", "10.50.16.0/20", "10.50.32.0/20"]
  public_subnets   = ["10.50.48.0/24", "10.50.49.0/24", "10.50.50.0/24"]

  enable_nat_gateway     = true
  single_nat_gateway     = false  # One NAT GW per AZ for HA
  enable_dns_hostnames   = true
  enable_dns_support     = true

  # Required tags for AWS Load Balancer Controller
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb"             = "1"
    "kubernetes.io/cluster/${var.cluster_name}"   = "owned"
  }
  public_subnet_tags = {
    "kubernetes.io/role/elb"                      = "1"
    "kubernetes.io/cluster/${var.cluster_name}"   = "owned"
  }
}

# ── EKS Cluster ───────────────────────────────────────────────────────────────
module "eks" {
  source = "../../modules/eks"

  cluster_name       = var.cluster_name
  kubernetes_version = "1.29"
  kms_key_arn        = aws_kms_key.eks.arn

  subnet_ids         = module.vpc.subnet_ids
  private_subnet_ids = module.vpc.private_subnet_ids

  enable_public_endpoint = false  # Private cluster only
  public_access_cidrs    = []

  node_groups = {
    system = {
      instance_types = ["m6i.large"]
      min_size       = 3
      max_size       = 6
      desired_size   = 3
      labels         = { role = "system" }
      taints         = []
    }
  }
}

# ── IRSA: AWS Load Balancer Controller ────────────────────────────────────────
data "aws_iam_openid_connect_provider" "eks" {
  url = module.eks.oidc_issuer_url
}

module "irsa_aws_lbc" {
  source = "../../modules/irsa"

  role_name        = "${var.cluster_name}-aws-lbc"
  oidc_provider_arn = data.aws_iam_openid_connect_provider.eks.arn
  oidc_issuer_url  = module.eks.oidc_issuer_url
  namespace        = "kube-system"
  service_account  = "aws-load-balancer-controller"

  policy_arns = [aws_iam_policy.aws_lbc.arn]
}

resource "aws_iam_policy" "aws_lbc" {
  name   = "${var.cluster_name}-aws-lbc"
  policy = file("${path.module}/policies/aws-lbc-policy.json")
}

# ── Helm: AWS Load Balancer Controller ────────────────────────────────────────
resource "helm_release" "aws_lbc" {
  name       = "aws-load-balancer-controller"
  repository = "https://aws.github.io/eks-charts"
  chart      = "aws-load-balancer-controller"
  version    = "1.6.2"
  namespace  = "kube-system"

  set {
    name  = "clusterName"
    value = module.eks.cluster_name
  }
  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = module.irsa_aws_lbc.role_arn
  }
  set {
    name  = "vpcId"
    value = module.vpc.vpc_id
  }
  set {
    name  = "replicaCount"
    value = "2"
  }

  depends_on = [module.eks]
}

# ── Helm: Karpenter (node autoscaler) ─────────────────────────────────────────
resource "helm_release" "karpenter" {
  name       = "karpenter"
  repository = "oci://public.ecr.aws/karpenter"
  chart      = "karpenter"
  version    = "0.33.0"
  namespace  = "karpenter"

  create_namespace = true

  set {
    name  = "settings.clusterName"
    value = module.eks.cluster_name
  }
  set {
    name  = "settings.interruptionQueue"
    value = aws_sqs_queue.karpenter.name
  }
  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = module.irsa_karpenter.role_arn
  }

  depends_on = [module.eks]
}
```

---

## Common Terraform Operations

```bash
# Initialize (download providers + modules)
terraform init

# Format all files
terraform fmt -recursive

# Validate syntax
terraform validate

# Plan — preview changes
terraform plan -out=tfplan

# Apply from saved plan (no prompt)
terraform apply tfplan

# Target a specific resource (emergency use only)
terraform apply -target=module.eks.aws_eks_node_group.this

# Show current state
terraform show
terraform state list
terraform state show module.eks.aws_eks_cluster.this

# Import an existing resource into state
terraform import module.eks.aws_eks_cluster.this prod-us-east-1

# Remove a resource from state without destroying it
terraform state rm module.eks.aws_eks_node_group.this["old-group"]

# Force-unlock a stuck lock
terraform force-unlock <lock-id>

# Destroy (be very careful)
terraform destroy -target=helm_release.karpenter
```

---

## Interview Questions

1. **How do you handle secrets in Terraform?** Never store secrets in `.tf` files or state. Use `sensitive = true` on outputs/variables containing secrets (prevents display in plans). Retrieve secrets at runtime via `aws_secretsmanager_secret_version` data source or Vault provider. For state — state is still sensitive even with sensitive marking; use S3 backend with encryption + KMS.

2. **Explain Terraform workspaces and their limitations.** Workspaces maintain separate state files for the same configuration. Good for: short-lived environments (PR previews). Bad for: long-lived env separation (staging vs prod) — the configuration is identical, only variable values differ, which is error-prone. Prefer separate directories per environment (more explicit isolation).

3. **What happens if `terraform apply` fails halfway through?** Terraform applies changes sequentially (respecting dependency order). A partial apply leaves state partially updated. The next `plan`/`apply` will pick up where it left off — Terraform reconciles current state vs desired, not starting from scratch. Use `terraform state list` to see what was applied. Avoid `-target` except for emergency recovery.

---

## Key Takeaways

- Always use remote state (S3 + DynamoDB locking) — local state is not safe for teams
- Use `default_tags` on the AWS provider to tag everything automatically
- IRSA over instance profiles: every workload gets a least-privilege role, not the node's role
- `create_before_destroy` on node groups enables zero-downtime node group replacement
- `ignore_changes = [scaling_config[0].desired_size]` lets HPA/Karpenter manage replica counts without Terraform reverting
- Never use `terraform apply` locally to production — use CI/CD pipelines with PR approvals
