# AWS Core Services

## Overview

AWS has 200+ services. As a cloud infrastructure engineer, you need deep knowledge of the core compute, storage, networking, security, and database services — and enough familiarity with adjacent services to reason about when to use them. This document focuses on the services that appear in virtually every production architecture at scale.

---

## Why It Matters

- Every platform engineering decision involves choosing between AWS services — you need to know capabilities, limits, and pricing models
- Services have operational characteristics (SLAs, scaling behavior, failure modes) that determine architecture suitability
- Security configuration is service-specific — IAM roles, resource policies, VPC integration differ per service

---

## Architecture Diagram

### Core Services Map

```
COMPUTE                    STORAGE                     NETWORKING
──────────────────         ──────────────────────       ──────────────────────
EC2 (virtual machines)     S3 (object storage)          VPC (private network)
ECS (container service)    EBS (block storage)          ALB (L7 load balancer)
EKS (managed Kubernetes)   EFS (NFS shared FS)          NLB (L4 load balancer)
Lambda (serverless)        FSx (managed NAS)            Route 53 (DNS)
Fargate (serverless ctrs)  Glacier (archival)           CloudFront (CDN)
Auto Scaling Groups                                     Direct Connect (dedicated)
                                                        Transit Gateway

DATABASE                   SECURITY                     OBSERVABILITY
──────────────────         ──────────────────────       ──────────────────────
RDS (relational)           IAM (identity+access)        CloudWatch (metrics/logs)
Aurora (MySQL/PG)          KMS (key management)         X-Ray (distributed trace)
DynamoDB (NoSQL)           Secrets Manager              CloudTrail (API audit)
ElastiCache (Redis/Memcached) Certificate Manager       Config (compliance)
Redshift (data warehouse)  GuardDuty (threat detect)    Security Hub
MSK (managed Kafka)        WAF (web app firewall)       EventBridge
```

---

## Deep Technical Explanation

### EC2 — Elastic Compute Cloud

**Instance families**:
- `t4g/t3`: Burstable — good for dev, low average load workloads. CPU credits prevent sustained bursts.
- `m7g/m6i/m5`: General purpose — balanced CPU/memory. Workhorses of production.
- `c7g/c6i/c5`: Compute optimized — high CPU:memory ratio. API servers, batch processing.
- `r7g/r6i/r5`: Memory optimized — high memory:CPU ratio. Databases, caches, ML inference.
- `p4/p3/g5`: GPU instances — ML training, inference, graphics.
- `i4i/i3en`: Storage optimized — NVMe SSD, high IOPS. Elasticsearch, Cassandra, transactional DBs.

**Graviton (ARM)**: AWS's custom ARM processors. 20-40% better price/performance for most workloads. Use `g` suffix variants (m7g, c7g, r7g).

**EC2 pricing models**:
```
On-Demand: Full price, no commitment. Use for: unpredictable, spiky workloads.
Reserved Instances (1 or 3 year): 30-60% discount. Use for: steady baseline load.
Spot Instances: Up to 90% discount, can be interrupted with 2min notice.
  Use for: batch jobs, fault-tolerant workloads, CI/CD runners, dev environments.
Savings Plans: Flexible commitment ($/hour) applied to any instance family.
```

**Key EC2 features**:
- **IMDSv2**: Require session-oriented metadata access to prevent SSRF attacks. Always set `http_tokens = "required"`.
- **Instance profiles**: IAM roles attached to EC2. Never use access keys on instances.
- **Placement groups**: Cluster (low latency, same rack), Spread (max AZ separation), Partition (for HDFS/Kafka-style rack awareness).
- **Enhanced Networking (ENA)**: SR-IOV for up to 100 Gbps. Essential for high-throughput workloads.

### S3 — Simple Storage Service

S3 is the most commonly used AWS service. Understanding its consistency model, storage classes, and security model is essential.

**Consistency**: S3 provides strong read-after-write consistency for all operations (as of December 2020). No more "eventual consistency" for PUTs/DELETEs.

**Storage classes**:
```
S3 Standard:          General purpose. 99.99% availability. 3+ AZ replication.
S3 Standard-IA:       Infrequent Access. Lower cost, retrieval fee. Same durability.
S3 One Zone-IA:       Single AZ. 20% cheaper than IA. Risk: AZ loss = data loss.
S3 Glacier Instant:   Archive with ms retrieval. Good for monthly access patterns.
S3 Glacier Flexible:  Archive, 1-12hr retrieval. Very low cost.
S3 Glacier Deep:      Lowest cost (cents/TB). 12-48hr retrieval. Compliance archives.
S3 Intelligent-Tiering: Automatically moves objects between tiers based on access.
```

**S3 Security**:
```hcl
# Enforce encryption at rest
resource "aws_s3_bucket_server_side_encryption_configuration" "example" {
  bucket = aws_s3_bucket.main.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3.arn
    }
    bucket_key_enabled = true  # Reduces KMS API calls by 99%
  }
}

# Block all public access (always)
resource "aws_s3_bucket_public_access_block" "example" {
  bucket                  = aws_s3_bucket.main.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Require TLS
resource "aws_s3_bucket_policy" "require_tls" {
  bucket = aws_s3_bucket.main.id
  policy = jsonencode({
    Statement = [{
      Effect    = "Deny"
      Principal = "*"
      Action    = "s3:*"
      Resource  = ["${aws_s3_bucket.main.arn}/*", aws_s3_bucket.main.arn]
      Condition = { Bool = { "aws:SecureTransport" = "false" } }
    }]
  })
}
```

### RDS and Aurora

**RDS Multi-AZ**: Synchronous replication to standby in another AZ. Failover is automatic in 60-120 seconds. Standby is not readable — use RDS Read Replicas for read scaling.

**Aurora**: AWS-built database engine compatible with MySQL and PostgreSQL.
- Shared storage volume across all nodes (6 copies across 3 AZs, 11 nines durability)
- Storage auto-scales up to 128TB
- Aurora Global: cross-region replication with <1 second RPO
- Aurora Serverless v2: auto-scales from 0.5 to 128 ACUs in seconds

```
RDS Multi-AZ:         RDS Read Replica:       Aurora:
Primary → Sync        Primary → Async         Aurora Cluster:
→ Standby             → Up to 15 replicas     Writer + Readers
Failover: 60-120s     Replicas: readable      All share same
Standby: not          Promote to primary:     storage volume
readable              manual                  Failover: <30s
```

### DynamoDB

DynamoDB is a fully managed NoSQL key-value and document database. It provides single-digit millisecond latency at any scale with no infrastructure to manage.

**Core concepts**:
- **Table**: Collection of items (similar to rows)
- **Primary Key**: Partition key (hash key) + optional Sort key (range key)
- **Capacity modes**: On-demand (pay per request) vs Provisioned (with Auto Scaling)
- **GSI (Global Secondary Index)**: Alternate access patterns. Eventual consistency.
- **LSI (Local Secondary Index)**: Same partition key, different sort key. Strong consistency possible.

```python
# DynamoDB access pattern design — critical concept
# Think in access patterns FIRST, then design keys

# Pattern: Get user by ID, list user's orders by date
Table: Orders
  PK: USER#<user_id>        SK: ORDER#<timestamp>
  GSI1_PK: STATUS#<status>  GSI1_SK: ORDER#<timestamp>

# Get all orders for a user:
table.query(KeyConditionExpression=Key('PK').eq(f'USER#{user_id}'))

# Get pending orders (GSI):
table.query(
    IndexName='GSI1',
    KeyConditionExpression=Key('GSI1_PK').eq('STATUS#PENDING')
)
```

### KMS — Key Management Service

KMS manages encryption keys used by almost every AWS service. Understanding KMS is essential for security architecture.

**Key types**:
- **AWS Managed Keys** (aws/s3, aws/rds): Free, automatically rotated. No control.
- **Customer Managed Keys (CMK)**: $1/month each. Full control over rotation, policy, deletion.
- **Data Key Caching**: KMS generates data keys; services use envelope encryption (encrypt data with data key, encrypt data key with KMS CMK). Reduces KMS API calls.

```bash
# Encrypt data
aws kms encrypt \
  --key-id arn:aws:kms:us-east-1:123456789:key/xxx \
  --plaintext fileb://secret.txt \
  --output text --query CiphertextBlob | base64 --decode > encrypted.bin

# Decrypt
aws kms decrypt \
  --ciphertext-blob fileb://encrypted.bin \
  --output text --query Plaintext | base64 --decode

# Grant cross-account access via key policy
# Add to CMK resource policy:
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::OTHER_ACCOUNT:root"},
  "Action": ["kms:Decrypt", "kms:DescribeKey"],
  "Resource": "*"
}
```

### CloudWatch

CloudWatch is the unified observability platform for AWS. Metrics, logs, alarms, dashboards, and synthetic monitoring.

```bash
# CLI examples
# Put custom metric
aws cloudwatch put-metric-data \
  --namespace "MyApp" \
  --metric-name "ActiveConnections" \
  --value 42 \
  --unit Count \
  --dimensions Environment=prod

# Query metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=api-service Name=ClusterName,Value=prod \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 60 \
  --statistics Average

# Query CloudWatch Logs Insights
aws logs start-query \
  --log-group-name /aws/ecs/api \
  --start-time $(date -d '1 hour ago' +%s) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 100'
```

---

## Debugging Scenario

### Problem: Lambda function timing out calling RDS in VPC

**Symptoms**: Lambda returns `Task timed out after 30.00 seconds`. Works locally. Lambda is VPC-attached.

```bash
# Step 1: Verify Lambda VPC configuration
aws lambda get-function-configuration \
  --function-name my-function \
  --query 'VpcConfig'
# Check: SubnetIds, SecurityGroupIds

# Step 2: Verify subnets are PRIVATE with NAT or VPC endpoints
# Lambda in VPC has no internet by default — needs NAT for internet OR VPC endpoints for AWS services

# Step 3: Check Lambda security group
# Does it allow outbound TCP 5432 (PostgreSQL) to RDS SG?
aws ec2 describe-security-groups --group-ids sg-lambda-id
# Egress rules must include RDS port

# Step 4: Check RDS security group
# Does it allow inbound TCP 5432 from Lambda SG?
aws ec2 describe-security-groups --group-ids sg-rds-id
# Ingress rules must include Lambda SG as source

# Step 5: Test connectivity
# Deploy a test Lambda or EC2 in same subnet/SG:
nc -zv rds-endpoint.us-east-1.rds.amazonaws.com 5432

# Step 6: Check Secrets Manager VPC endpoint (if Lambda fetches credentials)
aws ec2 describe-vpc-endpoints \
  --filters Name=service-name,Values=com.amazonaws.us-east-1.secretsmanager
# If missing → Lambda can't reach Secrets Manager from VPC (no NAT)
```

---

## Interview Questions

1. **When would you use DynamoDB vs RDS?** DynamoDB: single-digit ms latency at any scale, no joins needed, flexible schema, key-value or simple document access patterns, serverless scaling. RDS: complex queries with joins, strong consistency requirements, existing SQL expertise, transactions across multiple tables. Don't use DynamoDB if you don't design your access patterns first.

2. **Explain S3 storage classes and lifecycle policies.** S3 Intelligent-Tiering for unpredictable access. Standard-IA for objects accessed monthly. Glacier for archives accessed rarely. Lifecycle policies automate transitions: e.g., move to IA after 30 days, Glacier after 90 days, delete after 7 years. Saves 60-80% on storage costs for logs, backups, and cold data.

3. **What is the difference between Aurora and RDS?** Aurora is AWS's cloud-native relational engine. Aurora uses a shared distributed storage volume (6 copies across 3 AZs) while RDS runs traditional managed database engines. Aurora failover is typically faster and Aurora provides high read scaling with many replicas (engine/region/version dependent). RDS read-replica limits also vary by engine. Treat exact replica limits and pricing as service-version dependent and verify in current AWS docs for your engine/region.

4. **How does Lambda scale and what are its limits?** Lambda scales by creating concurrent execution environments. Default concurrency limit: 1000 per account per region (can be increased). Each invocation gets its own environment. Cold starts occur when a new environment is created. Provisioned Concurrency eliminates cold starts for latency-sensitive functions. Reserved Concurrency limits a function's max concurrency (use to protect downstream services).

5. **Explain the difference between KMS envelope encryption and direct encryption.** Direct: encrypt data with KMS key directly (limited to 4KB). Envelope: generate a data key (DEK) from KMS, encrypt data locally with DEK, encrypt DEK with KMS key (CMK). Store encrypted DEK alongside encrypted data. To decrypt: call KMS to decrypt DEK, use DEK to decrypt data. This reduces KMS API calls and allows encrypting data of any size.

---

## Key Takeaways

- Know EC2 instance families: T=burstable, M=general, C=compute, R=memory, I=storage, P=GPU
- S3 has strong consistency since 2020 — design decisions based on eventual consistency are outdated
- Aurora is the default choice for relational databases in AWS — better performance and availability than RDS
- DynamoDB requires designing access patterns first — tables support exactly the queries you design for
- KMS CMKs are required for regulatory compliance — AWS-managed keys don't give you audit control or cross-account access
- Always enforce IMDSv2 on EC2 instances — prevents SSRF attacks from reaching the metadata endpoint
