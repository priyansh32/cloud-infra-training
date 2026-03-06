# VPC Architecture

## Overview

A Virtual Private Cloud (VPC) is a logically isolated network within a public cloud provider. VPC design is foundational to cloud security, connectivity, and cost optimization. Poor VPC architecture creates security gaps that cannot be patched at the application layer, routing nightmares that are expensive to refactor, and CIDR conflicts that prevent future expansion.

This document covers VPC design principles, subnet strategy, routing patterns, connectivity options, and multi-account architectures as used in large-scale cloud deployments at companies like Palo Alto Networks.

---

## Why It Matters in Cloud Infrastructure

- VPC is the **security boundary** — network-level isolation begins here
- CIDR planning mistakes are **extremely expensive to fix** (requires re-IP of workloads)
- Multi-VPC architectures require **Transit Gateway or peering** — wrong choices lead to routing complexity
- **Regulatory compliance** (PCI-DSS, HIPAA, SOC2) mandates specific network segmentation patterns
- **Kubernetes networking** (pod CIDRs, service CIDRs) must be planned within VPC CIDR context

---

## Architecture Diagram

### Standard 3-Tier VPC (Single Region)

```
Region: us-east-1
VPC: 10.10.0.0/16
│
├── AZ: us-east-1a
│   ├── Public Subnet:   10.10.1.0/24  (ALB, NAT GW, Bastion)
│   ├── Private Subnet:  10.10.11.0/24 (App Tier: EC2, EKS nodes)
│   └── Database Subnet: 10.10.21.0/24 (RDS, ElastiCache)
│
├── AZ: us-east-1b
│   ├── Public Subnet:   10.10.2.0/24
│   ├── Private Subnet:  10.10.12.0/24
│   └── Database Subnet: 10.10.22.0/24
│
└── AZ: us-east-1c
    ├── Public Subnet:   10.10.3.0/24
    ├── Private Subnet:  10.10.13.0/24
    └── Database Subnet: 10.10.23.0/24

Internet Gateway: igw-xxxxxxxx (attached to VPC)
NAT Gateways: One per AZ (nat-xxx in each public subnet)
```

### Route Tables

```
PUBLIC SUBNET ROUTE TABLE:
Destination         Target
10.10.0.0/16       local
0.0.0.0/0          igw-xxxxxxxx

PRIVATE SUBNET ROUTE TABLE (AZ-1a):
Destination         Target
10.10.0.0/16       local
10.20.0.0/16       tgw-xxxxxxxx   ← Transit Gateway to other VPCs
0.0.0.0/0          nat-xxxxxxxx   ← NAT Gateway (same AZ)

DATABASE SUBNET ROUTE TABLE:
Destination         Target
10.10.0.0/16       local
(no default route = completely isolated from internet)
```

### Hub-and-Spoke Multi-VPC Architecture

```
                    ┌─────────────────────────────────┐
                    │  Hub VPC (10.0.0.0/16)          │
                    │  - Shared Services               │
                    │  - Route 53 Resolver             │
                    │  - Network Firewall              │
                    │  - Active Directory              │
                    │  - Bastion / Session Manager     │
                    └──────────┬──────────────────────┘
                               │
                    ┌──────────▼──────────────────────┐
                    │  Transit Gateway                 │
                    │  (centralized routing)           │
                    └──────┬─────────────┬────────────┘
                           │             │
              ┌────────────▼──┐    ┌─────▼─────────────┐
              │ Spoke VPC A   │    │ Spoke VPC B        │
              │ 10.1.0.0/16   │    │ 10.2.0.0/16        │
              │ (Team Alpha)  │    │ (Team Beta)        │
              └───────────────┘    └────────────────────┘
                    │
              ┌─────▼─────────────┐
              │ On-Premises       │
              │ via Direct Connect │
              │ / VPN Attachment  │
              └───────────────────┘
```

---

## Deep Technical Explanation

### CIDR Planning

CIDR planning is the most consequential VPC decision. Mistakes require re-IPing workloads (painful) or adding secondary CIDRs (messy).

**Planning principles**:

1. **Non-overlapping**: CIDRs cannot overlap between VPCs that need to communicate, on-premises networks, or partner networks
2. **Room for growth**: A `/16` gives 65,536 IPs. A `/24` gives 256 IPs (minus 5 AWS-reserved addresses per subnet).
3. **Align with organizational structure**: Each team/environment/product gets a distinct CIDR block

**Recommended allocation**:
```
10.0.0.0/8 total space, allocated:
├── 10.0.0.0/12   (10.0.0.0 – 10.15.255.255)  → Production
├── 10.16.0.0/12  (10.16.0.0 – 10.31.255.255) → Staging
├── 10.32.0.0/12  (10.32.0.0 – 10.47.255.255) → Development
└── 10.48.0.0/12  (10.48.0.0 – 10.63.255.255) → Shared Services

Within Production (10.0.0.0/12):
├── 10.0.0.0/16  → VPC: API Service
├── 10.1.0.0/16  → VPC: Data Platform
├── 10.2.0.0/16  → VPC: ML Workloads
└── 10.3.0.0/16  → VPC: Security (Hub)
```

**EKS-specific CIDR considerations**:
- EKS pods use the VPC CIDR by default (AWS VPC CNI)
- Each node can have N pods, each using a VPC IP
- A cluster with 100 nodes, 30 pods/node = 3000 pod IPs from VPC CIDR
- Consider secondary CIDR blocks for pod IPs or use custom networking mode

### Subnet Design

**Public subnets**: 
- Have a route to Internet Gateway
- Resources: ALB, NAT Gateway, bastion hosts, public-facing NLB
- Avoid running application logic here
- Always tag with `Name` and `Tier=public` for Kubernetes subnet discovery

**Private subnets**:
- No direct internet route (use NAT Gateway for outbound)
- Resources: EC2, EKS nodes, ECS tasks, Lambda in VPC
- Tag for EKS: `kubernetes.io/role/internal-elb: 1`

**Database/isolated subnets**:
- No NAT Gateway route (or explicitly blocked)
- Resources: RDS, ElastiCache, MSK, Redshift
- Can still have a route to other subnets via `local`

**AWS-reserved IPs per subnet** (5 addresses):
```
10.0.1.0   → Network address
10.0.1.1   → VPC router
10.0.1.2   → DNS resolver
10.0.1.3   → Reserved for future use
10.0.1.255 → Broadcast address
```

A `/24` subnet has 256 - 5 = 251 usable IPs.

### Security Groups vs. NACLs

Both are packet filters, but they operate differently:

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance/ENI | Subnet |
| Statefulness | Stateful | Stateless |
| Rules | Allow only | Allow + Deny |
| Evaluation | All rules | Rules evaluated in order (lowest # wins) |
| Default | Deny all inbound, allow all outbound | Allow all |

**Stateful (SG)**: If inbound TCP 443 is allowed, the return traffic (ephemeral port) is automatically allowed without an explicit outbound rule.

**Stateless (NACL)**: You must explicitly allow both inbound (port 443) and outbound (ephemeral ports 1024-65535) for a connection to work.

Use NACLs for: subnet-level deny rules, defense-in-depth, broad IP range blocking.
Use Security Groups for: fine-grained, instance-level control.

### VPC Endpoints

VPC Endpoints allow private connectivity to AWS services without traversing the internet or requiring a NAT Gateway:

**Gateway Endpoints** (S3, DynamoDB):
- Free — no ENI, no IP
- Route table entry: `pl-xxxxxxxx → vpce-xxxxxxxx`

**Interface Endpoints** (most other services):
- Creates an ENI in your subnet with a private IP
- Charged hourly per AZ plus data processing (pricing varies by service, region, and date)
- Supports VPC Endpoint Policies for fine-grained access control

```bash
# Create S3 Gateway Endpoint
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.us-east-1.s3 \
  --vpc-endpoint-type Gateway \
  --route-table-ids rtb-12345678

# Create ECR Interface Endpoint (for private EKS pulling images)
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.us-east-1.ecr.dkr \
  --vpc-endpoint-type Interface \
  --subnet-ids subnet-12345678 \
  --security-group-ids sg-12345678
```

### Transit Gateway

Transit Gateway is a network transit hub that connects multiple VPCs, VPNs, and Direct Connect attachments. It eliminates the need for complex VPC peering meshes.

**TGW Route Tables**: Each attachment (VPC, VPN) can be associated with a route table. Route tables control which attachments can communicate.

```
TGW Route Table: "Production"
  10.0.0.0/16 → VPC-A attachment
  10.1.0.0/16 → VPC-B attachment
  0.0.0.0/0   → VPN attachment (on-premises)

TGW Route Table: "Isolated"
  10.2.0.0/16 → VPC-C attachment
  (No route to Production → VPC-C is isolated)
```

This enables **micro-segmentation**: production VPCs cannot communicate with sandbox VPCs even though they share the same Transit Gateway.

### AWS Network Firewall

For environments requiring deep packet inspection at the VPC boundary:

```
Internet
    │
    ▼
Internet Gateway
    │
    ▼ (route table points to Firewall Endpoint)
[AWS Network Firewall]  ← Stateful DPI, IDS/IPS, domain filtering
    │
    ▼
NAT Gateway / Application
```

Network Firewall supports:
- Stateful rules (Suricata-compatible rule strings)
- Domain filtering (allowlist/blocklist HTTP/HTTPS by hostname)
- IPS mode (detect and block threats)
- Centralized inspection via Gateway Load Balancer (GWLB)

---

## Example Code (Terraform)

### Complete 3-Tier VPC

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "prod-vpc"
  cidr = "10.10.0.0/16"

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.10.11.0/24", "10.10.12.0/24", "10.10.13.0/24"]
  public_subnets  = ["10.10.1.0/24",  "10.10.2.0/24",  "10.10.3.0/24"]
  database_subnets= ["10.10.21.0/24", "10.10.22.0/24", "10.10.23.0/24"]

  enable_nat_gateway     = true
  single_nat_gateway     = false  # One per AZ for HA
  one_nat_gateway_per_az = true

  enable_dns_hostnames = true
  enable_dns_support   = true

  # VPC Flow Logs
  enable_flow_log                      = true
  create_flow_log_cloudwatch_iam_role  = true
  create_flow_log_cloudwatch_log_group = true

  # Tags for EKS subnet discovery
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
    "kubernetes.io/cluster/prod-eks"  = "shared"
  }
  public_subnet_tags = {
    "kubernetes.io/role/elb"         = "1"
    "kubernetes.io/cluster/prod-eks" = "shared"
  }

  tags = {
    Environment = "production"
    Terraform   = "true"
  }
}
```

### Security Group with Least Privilege

```hcl
# ALB Security Group
resource "aws_security_group" "alb" {
  name_prefix = "prod-alb-"
  vpc_id      = module.vpc.vpc_id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS from internet"
  }

  egress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
    description     = "HTTP to app tier"
  }
}

# App Security Group
resource "aws_security_group" "app" {
  name_prefix = "prod-app-"
  vpc_id      = module.vpc.vpc_id

  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
    description     = "From ALB only"
  }

  egress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.db.id]
    description     = "PostgreSQL to DB tier"
  }

  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS outbound (via NAT GW)"
  }
}
```

---

## Debugging Scenario

### Problem: EKS pods can't pull images from ECR

**Symptoms**:
- Pods stuck in `ImagePullBackOff`
- Error: `no route to host` or `connection refused` for `<account>.dkr.ecr.us-east-1.amazonaws.com`
- Nodes are in private subnets

**Investigation**:

```bash
# Step 1: Verify node can reach ECR
ssh node
curl -v https://<account>.dkr.ecr.us-east-1.amazonaws.com
# "No route to host" → routing issue
# "Connection timeout" → SG or NACL blocking

# Step 2: Check if NAT Gateway exists for the private subnet
aws ec2 describe-route-tables \
  --filters "Name=association.subnet-id,Values=subnet-<private>"
# Does 0.0.0.0/0 route to nat-xxxxxxxx?

# Step 3: Check NAT Gateway status
aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=vpc-xxxx
# Must be "available" state

# Step 4: Check if ECR VPC Endpoint exists (alternative to NAT)
aws ec2 describe-vpc-endpoints \
  --filters "Name=vpc-id,Values=vpc-xxxx" \
            "Name=service-name,Values=com.amazonaws.us-east-1.ecr.dkr"

# Step 5: Security group on the ECR endpoint
# If endpoint exists, does its SG allow TCP 443 from node SG?

# Step 6: If using VPC endpoint, check ECR endpoint policy
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-xxxx \
  --query 'VpcEndpoints[0].PolicyDocument'
```

**Root cause**: Private subnets had no NAT Gateway route, and no VPC Endpoints for ECR. Nodes had no path to reach ECR (or any AWS API endpoint).

**Fix (Option A: NAT Gateway)**:
```bash
aws ec2 create-route \
  --route-table-id rtb-private \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-xxxxxxxx
```

**Fix (Option B: VPC Endpoints — more secure, lower cost)**:
```hcl
# Required endpoints for private EKS cluster:
# ecr.api, ecr.dkr, s3 (gateway), ec2, sts, logs
```

---

## Interview Questions

1. **What is the difference between a VPC security group and a NACL?**

   Security groups are stateful, instance-level, allow-only filters evaluated as a whole (all matching allow rules). NACLs are stateless, subnet-level, allow+deny filters evaluated in rule order. Because NACLs are stateless, you must explicitly allow ephemeral return traffic (1024-65535). Security groups are easier to manage; NACLs provide an additional subnet-level defense layer.

2. **How would you design a multi-account AWS architecture for a large organization?**

   AWS Organizations with dedicated accounts per environment (prod/staging/dev) and function (security, logging, networking, shared services). Hub-and-spoke VPC via Transit Gateway. Centralized logging to a log-archive account. GuardDuty and Security Hub aggregated to a security account. VPC sharing or Transit Gateway for shared services. SCPs (Service Control Policies) enforce organizational guardrails.

3. **What is a VPC Endpoint and when would you use one?**

   VPC Endpoints provide private connectivity to AWS services without internet routing. Gateway endpoints (S3, DynamoDB) are free and add a route table entry. Interface endpoints create ENIs in your subnet. Use them to: remove NAT Gateway as an internet bottleneck, enforce private-only access to services, reduce data transfer costs, and improve security posture for sensitive workloads.

4. **Explain Transit Gateway vs VPC Peering.**

   VPC Peering: 1:1, non-transitive (A↔B, B↔C doesn't mean A↔C), no additional routing. TGW: Hub, transitive routing via route tables, supports thousands of VPCs + VPNs + Direct Connect. Peering often has lower cost and latency for small meshes; TGW adds per-attachment and per-GB processing charges (region-dependent) but dramatically simplifies management at scale.

5. **What CIDR considerations are required for an EKS cluster?**

   AWS VPC CNI assigns VPC IPs to pods — each pod consumes a VPC IP from the node's subnet. Plan for: number of nodes × max pods/node IPs in the private subnet CIDR. Also plan the Kubernetes service CIDR (typically 172.20.0.0/16) to not overlap with VPC or on-premises. Consider custom networking mode (separate pod subnet) for large clusters.

---

## Key Takeaways

- Plan CIDRs carefully — overlaps are nearly impossible to fix without re-IPing workloads
- Use 3-tier subnet design (public/private/database) as the baseline — adjust per workload requirements
- Security groups are your primary instance-level control; NACLs add defense-in-depth at subnet level
- One NAT Gateway per AZ — cross-AZ NAT creates availability dependency and incurs data transfer costs
- VPC Endpoints eliminate internet dependencies for AWS service access — required for secure private EKS clusters
- Transit Gateway is the scalable multi-VPC solution; VPC Peering is viable only for small topologies
- VPC Flow Logs are essential for security investigation and network troubleshooting — enable them by default
