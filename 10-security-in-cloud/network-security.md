# Network Security in Cloud

## Overview

Network security in cloud environments operates across multiple independent layers. Each layer provides partial protection; together they implement defense in depth. Understanding how AWS security groups, NACLs, VPC design, WAF, and Kubernetes NetworkPolicy interact — and where each controls traffic — is essential for designing and debugging cloud security architectures.

---

## Architecture Diagram

```
Internet
    │
[AWS Shield / DDoS scrubbing]
    │
[CloudFront + WAF]           ← L7 inspection, OWASP rules, rate limiting
    │
[ALB / NLB]
    │
[Security Groups]            ← stateful, ENI-level, allow-only
    │
[NACLs]                      ← stateless, subnet-level, allow+deny
    │
[VPC Subnets]
    │
[Kubernetes Pods]
    │
[NetworkPolicy]              ← L3/L4 pod-to-pod (CNI-enforced)
    │
[Service Mesh mTLS + AuthzPolicy] ← L7, mutual identity verification
```

---

## Security Groups

```hcl
# Tiered security groups: ALB → App → DB (each only trusts the layer above)
resource "aws_security_group" "alb" {
  name_prefix = "${var.env}-alb-"
  vpc_id      = var.vpc_id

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
    description     = "To app tier on port 8080"
  }

  lifecycle { create_before_destroy = true }
}

resource "aws_security_group" "app" {
  name_prefix = "${var.env}-app-"
  vpc_id      = var.vpc_id

  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]  # Reference SG, not CIDR
    description     = "From ALB only"
  }

  egress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.db.id]
    description     = "PostgreSQL to RDS"
  }

  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS outbound for AWS APIs, external services"
  }
}

resource "aws_security_group" "db" {
  name_prefix = "${var.env}-db-"
  vpc_id      = var.vpc_id

  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]  # Only from app tier
    description     = "PostgreSQL from app tier"
  }
  # No egress rules needed for RDS (managed service)
}
```

---

## NACLs (Network ACLs)

```hcl
# NACLs are stateless — must explicitly allow return traffic
# Rules evaluated in order; first match wins
resource "aws_network_acl" "private" {
  vpc_id     = var.vpc_id
  subnet_ids = var.private_subnet_ids

  # Allow inbound HTTPS from public subnets (ALB → app)
  ingress {
    rule_no    = 100
    action     = "allow"
    protocol   = "tcp"
    from_port  = 8080
    to_port    = 8080
    cidr_block = "10.0.48.0/22"  # Public subnet CIDR
  }

  # Allow ephemeral ports (return traffic from outbound connections)
  ingress {
    rule_no    = 110
    action     = "allow"
    protocol   = "tcp"
    from_port  = 1024
    to_port    = 65535
    cidr_block = "0.0.0.0/0"
  }

  # Deny all other inbound (implicit, but explicit for clarity)
  ingress {
    rule_no    = 32766
    action     = "deny"
    protocol   = "-1"
    from_port  = 0
    to_port    = 0
    cidr_block = "0.0.0.0/0"
  }

  # Allow all outbound to internet (for NAT Gateway)
  egress {
    rule_no    = 100
    action     = "allow"
    protocol   = "-1"
    from_port  = 0
    to_port    = 0
    cidr_block = "0.0.0.0/0"
  }
}
```

---

## AWS WAF Configuration

```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "${var.env}-waf"
  scope = "REGIONAL"  # or CLOUDFRONT for global

  default_action { allow {} }

  # AWS Managed Rules — Common (OWASP Top 10 basics)
  rule {
    name     = "CommonRuleSet"
    priority = 10
    override_action { none {} }
    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesCommonRuleSet"
        # Override specific rules if they cause false positives:
        rule_action_override {
          name          = "SizeRestrictions_BODY"
          action_to_use { count {} }  # Count instead of block for tuning
        }
      }
    }
    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "CommonRuleSet"
      sampled_requests_enabled   = true
    }
  }

  # Known Bad Inputs — SQLi, XSS signatures
  rule {
    name     = "KnownBadInputs"
    priority = 20
    override_action { none {} }
    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesKnownBadInputsRuleSet"
      }
    }
    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "KnownBadInputs"
      sampled_requests_enabled   = true
    }
  }

  # Rate limiting per IP (2000 req / 5min)
  rule {
    name     = "RateLimitPerIP"
    priority = 5
    action { block {} }
    statement {
      rate_based_statement {
        limit              = 2000
        aggregate_key_type = "IP"
      }
    }
    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "RateLimit"
      sampled_requests_enabled   = true
    }
  }

  # Geo-block (example: block specific countries)
  rule {
    name     = "GeoBlock"
    priority = 1
    action { block {} }
    statement {
      geo_match_statement {
        country_codes = ["KP", "IR"]  # Adjust to business requirements
      }
    }
    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "GeoBlock"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "${var.env}-waf"
    sampled_requests_enabled   = true
  }
}

# Associate WAF with ALB
resource "aws_wafv2_web_acl_association" "alb" {
  resource_arn = aws_lb.main.arn
  web_acl_arn  = aws_wafv2_web_acl.main.arn
}
```

---

## VPC Flow Logs for Security Monitoring

```bash
# Enable VPC Flow Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-12345678 \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flow-logs \
  --deliver-logs-permission-arn arn:aws:iam::123456789:role/vpc-flow-logs

# Query flow logs with CloudWatch Logs Insights
# Find rejected traffic to port 22 (SSH) from internet
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter dstPort = 22 and action = "REJECT"
| filter srcAddr not like /^10\./
| stats count(*) as attempts by srcAddr
| sort attempts desc
| limit 20

# Find large outbound transfers (potential exfiltration)
fields @timestamp, srcAddr, dstAddr, bytes, packets
| filter srcAddr like /^10\.0\./    # From private subnet
| filter bytes > 1000000            # > 1MB in a single flow
| sort bytes desc
| limit 50

# Analyze with Athena (for large-scale analysis)
CREATE EXTERNAL TABLE vpc_flow_logs (
  version int, account_id string, interface_id string,
  srcaddr string, dstaddr string, srcport int, dstport int,
  protocol bigint, packets bigint, bytes bigint,
  start bigint, end bigint, action string, log_status string
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' '
LOCATION 's3://my-flow-logs-bucket/AWSLogs/123456789/vpcflowlogs/us-east-1/';

SELECT srcaddr, COUNT(*) as flows, SUM(bytes) as total_bytes
FROM vpc_flow_logs
WHERE action = 'REJECT' AND dstport = 22
GROUP BY srcaddr
ORDER BY flows DESC
LIMIT 20;
```

---

## Interview Questions

1. **What is the difference between a security group and a NACL?** Security groups: stateful (return traffic auto-allowed), applied at the ENI level, allow-only rules, all rules evaluated. NACLs: stateless (must explicitly allow both directions), applied at the subnet level, allow+deny rules, evaluated in order (first match wins). Use security groups as the primary control; NACLs for explicit subnet-level deny rules and defense-in-depth.

2. **How does WAF protect against SQL injection?** WAF inspects the HTTP request body, query strings, and headers for patterns matching known SQLi signatures. AWS Managed Rules for SQLi include patterns from OWASP's SQLi test suite. When a pattern matches, WAF blocks the request before it reaches the application server. Application-side parameterized queries are still required — WAF is an additional layer, not a replacement.

3. **What is VPC Flow Logs and how do you use it for security?** VPC Flow Logs records accepted and rejected IP traffic for every ENI in the VPC. Use for: detecting port scanning (many REJECTs from one source IP), data exfiltration (unexpected large outbound flows), identifying over-permissive security groups (traffic being allowed that should be blocked), and forensic investigation after an incident. Query with CloudWatch Logs Insights (small/quick) or Athena (large-scale).

4. **When would you use AWS Network Firewall vs WAF?** WAF: L7 HTTP/HTTPS inspection — SQLi, XSS, rate limiting, bot detection. Runs on ALB/CloudFront. Network Firewall: stateful NGFW inspecting all TCP/UDP traffic between VPCs or subnets — east-west inspection, egress filtering, Suricata IDS rules. Use WAF for public-facing web apps; use Network Firewall for micro-segmentation between VPCs and controlling egress from private subnets.

---

## Key Takeaways

- Security groups are stateful and ENI-level — the primary network control in AWS
- NACLs are stateless and subnet-level — use for explicit deny and defense-in-depth, not as primary control
- Always use SG-to-SG references (not CIDR) for intra-VPC traffic — more maintainable and secure
- WAF protects L7 (HTTP) — OWASP rules, rate limiting, bot detection — deploy on every public-facing ALB
- VPC Flow Logs are the network audit trail — enable on all VPCs, ship to centralized log store, query with Insights/Athena
- Defense in depth: Shield → WAF → SG → NACL → NetworkPolicy → mTLS — each layer independent
