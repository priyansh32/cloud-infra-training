# IAM — Identity and Access Management

## Overview

AWS IAM is the foundation of cloud security. It controls who (principals) can do what (actions) on which resources (resources) under what conditions (conditions). Misconfigurations in IAM are responsible for some of the largest cloud security incidents on record. Understanding IAM at a deep level — policy evaluation logic, roles, trust relationships, permission boundaries, and service-linked roles — is non-negotiable for cloud security engineers.

---

## Why It Matters

- IAM misconfigurations are the #1 cause of cloud data breaches (overly permissive roles, public S3 buckets)
- Kubernetes RBAC and AWS IAM interact in EKS clusters — understanding both is required
- IRSA (IAM Roles for Service Accounts) is the secure mechanism for pod-to-AWS authentication
- SCPs (Service Control Policies) in AWS Organizations enforce guardrails that even root cannot bypass

---

## Architecture Diagram

### IAM Policy Evaluation

```
Request arrives at AWS
        │
        ▼
1. Is there an explicit DENY?  → Yes → DENY (end)
        │ No
        ▼
2. Is there an SCP that denies? → Yes → DENY (end)
        │ No
        ▼
3. Is there a resource policy?
        ├── Yes + Allows same account → Continue
        ├── Yes + Allows cross-account → Continue (if identity policy also allows)
        └── No → Continue to identity policies
        │
        ▼
4. Is there an identity policy that allows?
        ├── Yes → ALLOW
        └── No → IMPLICIT DENY
```

### IRSA (IAM Roles for Service Accounts) — EKS

```
Pod (ServiceAccount: my-sa)
        │
        │ (token projected into pod)
        ▼
AWS STS AssumeRoleWithWebIdentity
        │ (OIDC token from EKS cluster)
        ▼
IAM Role: my-role
  Trust policy allows EKS OIDC provider
  Permission policy allows S3:GetObject
        │
        ▼
Temporary credentials returned to pod
Pod uses credentials to access S3
```

---

## Deep Technical Explanation

### IAM Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789:role/api-role"
      },
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {
        "StringEquals": {
          "s3:prefix": ["production/", "shared/"]
        },
        "Bool": {
          "aws:SecureTransport": "true"
        },
        "IpAddress": {
          "aws:SourceIp": ["10.0.0.0/8"]
        }
      }
    }
  ]
}
```

### IAM Role Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    },
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/XXXXX"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-east-1.amazonaws.com/id/XXXXX:sub": "system:serviceaccount:production:my-service-account",
          "oidc.eks.us-east-1.amazonaws.com/id/XXXXX:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

### IRSA Setup (Terraform)

```hcl
# Get EKS OIDC provider URL
data "aws_eks_cluster" "main" {
  name = var.cluster_name
}

data "aws_iam_openid_connect_provider" "eks" {
  url = data.aws_eks_cluster.main.identity[0].oidc[0].issuer
}

# IAM role with OIDC trust
resource "aws_iam_role" "api_service" {
  name = "prod-api-service-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = data.aws_iam_openid_connect_provider.eks.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "${data.aws_iam_openid_connect_provider.eks.url}:sub" = "system:serviceaccount:production:api-service"
          "${data.aws_iam_openid_connect_provider.eks.url}:aud" = "sts.amazonaws.com"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "api_s3" {
  name = "api-s3-access"
  role = aws_iam_role.api_service.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = ["s3:GetObject", "s3:PutObject"]
      Resource = "arn:aws:s3:::${var.bucket_name}/*"
    }]
  })
}

# Kubernetes ServiceAccount with annotation
resource "kubernetes_service_account" "api" {
  metadata {
    name      = "api-service"
    namespace = "production"
    annotations = {
      "eks.amazonaws.com/role-arn" = aws_iam_role.api_service.arn
    }
  }
}
```

### Permission Boundaries

Permission boundaries set the maximum permissions a role or user can have, regardless of what identity policies grant:

```json
// Permission boundary: allows only S3 and DynamoDB actions
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:*", "dynamodb:*"],
    "Resource": "*"
  }]
}

// Even if the identity policy allows EC2, the effective permissions = intersection:
// Identity policy: S3 + DynamoDB + EC2
// Permission boundary: S3 + DynamoDB
// Effective: S3 + DynamoDB only
```

Use case: Allow teams to create IAM roles for their services but limit what those roles can do. Prevents privilege escalation.

### SCPs (Service Control Policies)

SCPs apply to AWS Organizations accounts and even restrict root. They're a governance layer above IAM:

```json
// Prevent creating internet-facing resources outside approved regions
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "organizations:*", "support:*", "sts:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    },
    {
      "Sid": "RequireMFA",
      "Effect": "Deny",
      "Action": ["*"],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        },
        "StringNotEquals": {
          "aws:PrincipalType": "Service"
        }
      }
    }
  ]
}
```

---

## Example Commands

```bash
# Check who I am
aws sts get-caller-identity

# Simulate an IAM policy (does role X have action Y on resource Z?)
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789:role/my-role \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::my-bucket/file.txt

# List what policies a role has
aws iam list-attached-role-policies --role-name my-role
aws iam list-role-policies --role-name my-role  # inline policies

# Get policy document
aws iam get-policy-version \
  --policy-arn arn:aws:iam::123456789:policy/my-policy \
  --version-id v1

# Kubernetes RBAC
kubectl get clusterroles
kubectl get rolebindings -A
kubectl auth can-i create pods --as system:serviceaccount:production:api-service -n production
kubectl auth can-i '*' '*' --as system:serviceaccount:production:api-service
```

---

## Debugging Scenario

### Problem: EKS pod getting AccessDenied when accessing S3

```bash
# Step 1: Verify IRSA annotation on ServiceAccount
kubectl get serviceaccount api-service -n production -o yaml
# Must have: eks.amazonaws.com/role-arn annotation

# Step 2: Verify pod is using the service account
kubectl get pod api-pod-xxx -o yaml | grep serviceAccountName

# Step 3: Check if token is being projected
kubectl exec -it api-pod-xxx -- ls /var/run/secrets/eks.amazonaws.com/serviceaccount/
# Should contain: token

# Step 4: Decode the token to verify audience and subject
kubectl exec -it api-pod-xxx -- cat /var/run/secrets/eks.amazonaws.com/serviceaccount/token | \
  python3 -c "import sys,base64,json; [print(json.dumps(json.loads(base64.b64decode(p + '==').decode()), indent=2)) for p in sys.stdin.read().split('.')[1:2]]"
# Verify: sub = "system:serviceaccount:production:api-service"
# Verify: aud = ["sts.amazonaws.com"]

# Step 5: Check the IAM role trust policy
aws iam get-role --role-name prod-api-service-role --query 'Role.AssumeRolePolicyDocument'
# Verify: StringEquals condition matches the sub and aud

# Step 6: Simulate the policy
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789:role/prod-api-service-role \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::my-bucket/production/file.txt
```

---

## Interview Questions

1. **Explain the IAM policy evaluation order.** Explicit Deny wins always. Then SCPs are checked (if using AWS Organizations). Then resource-based policies. Then identity-based policies. Implicit deny is the default. An "allow" must exist in identity policy (and resource policy if cross-account). No allow = deny.

2. **What is IRSA and why is it better than using instance profiles for EKS?** IRSA binds an IAM role to a specific Kubernetes ServiceAccount via OIDC federation. The pod gets a short-lived credential scoped exactly to that role. Instance profiles grant the IAM role to all pods on a node — any pod can call `GetCredentials` from IMDS and get the node's full permissions. IRSA follows least privilege per workload.

3. **What is a permission boundary and when do you use it?** A permission boundary caps the maximum effective permissions of an IAM role/user, regardless of what their identity policies grant. Use case: allow developer teams to create IAM roles for their microservices but prevent them from creating roles with higher permissions than they themselves have (prevents privilege escalation).

4. **Explain the difference between identity-based and resource-based policies.** Identity-based: attached to a principal (user, role, group), specifies what that principal can do. Resource-based: attached to a resource (S3 bucket, SQS queue, KMS key), specifies who can access it. Cross-account access requires both an identity policy allowing the action AND a resource policy trusting the cross-account principal.

5. **How do SCPs differ from IAM policies?** SCPs are applied at the AWS Organizations level to accounts or OUs. They restrict what's possible in an account — even root is restricted. They're guardrails, not grants. IAM policies grant permissions within the SCP-defined boundary. Even if an IAM admin grants full S3 access, an SCP that denies S3 will override it.

---

## Key Takeaways

- Explicit Deny always wins — any Deny in any policy evaluated during the request results in denial
- IRSA is the correct mechanism for pod-to-AWS authentication — never use node instance profiles for workload access
- Permission boundaries prevent privilege escalation — essential in multi-team environments
- SCPs are organizational guardrails — they restrict even root and override all IAM policies
- `aws iam simulate-principal-policy` is the fastest way to debug "why can't my role do X"
- Always follow least privilege: grant only the specific actions and resources needed, never `*` on production resources