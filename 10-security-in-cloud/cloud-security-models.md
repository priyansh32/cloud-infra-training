# Cloud Security Models

## Overview

Cloud security requires a fundamentally different approach from on-premises. The perimeter has dissolved — workloads run across multiple clouds, regions, and teams. Three foundational frameworks guide cloud security architecture: the **Shared Responsibility Model** (who is responsible for what), **Zero Trust** (never trust, always verify), and **Defense in Depth** (multiple independent security layers).

---

## Shared Responsibility Model

```
AWS Responsibilities:                   Customer Responsibilities:
─────────────────────────────────       ───────────────────────────────────────
Physical datacenter security            IAM configuration (users, roles, policies)
Hardware and hypervisor                 Network security (SGs, NACLs, VPC design)
Managed service availability            OS patches (on EC2 — not managed services)
Global network infrastructure           Application security
AWS-managed service security            Data classification and encryption choice
                                        Customer data at rest and in transit
                                        Compliance validation (SOC2, PCI, HIPAA)
                                        Account configuration (CloudTrail, Config)

Shared:
  Patch management     → AWS patches hypervisor; you patch EC2 OS
  Encryption           → AWS provides the service; you choose to enable it
  Configuration        → AWS provides secure defaults; you can disable them
```

---

## Zero Trust Architecture

```
Traditional (Perimeter Security):
  Inside firewall → trusted
  Outside firewall → untrusted
  Breach the perimeter → lateral movement is free

Zero Trust (Never Trust, Always Verify):
  Every request authenticated regardless of network location
  Every request authorized against least-privilege policy
  Continuous verification (not one-time at login)
  Micro-segmentation prevents east-west lateral movement
  Assume breach — design to minimize blast radius

Zero Trust in Kubernetes:
  mTLS between all services (Istio/Linkerd SPIFFE/SVID identity)
  NetworkPolicy default-deny + explicit allow
  RBAC: each service account has only required permissions
  OPA/Gatekeeper: admission control enforces policies
  Runtime security: Falco detects anomalous syscalls
```

---

## AWS Security Services Map

```
Identity & Access:
  IAM              ← roles, policies, OIDC federation
  AWS SSO          ← federated access via SAML/OIDC
  Cognito          ← customer identity and access

Threat Detection:
  GuardDuty        ← ML threat detection (VPC Flow Logs, DNS, CloudTrail)
  Macie            ← S3 sensitive data discovery (PII, credentials)
  Inspector        ← EC2 + container vulnerability assessment
  Security Hub     ← aggregated findings, compliance posture score

Prevention:
  WAF              ← L7 web app firewall (OWASP rules, rate limiting)
  Shield           ← DDoS protection (Standard free, Advanced $3k/mo)
  Network Firewall ← stateful NGFW in VPC (for east-west inspection)
  KMS              ← encryption key management

Audit & Compliance:
  CloudTrail       ← API call audit log (who did what, when, from where)
  Config           ← resource configuration history + compliance rules
  Access Analyzer  ← detect unintended external resource access
  Detective        ← investigation and root cause analysis
```

---

## AWS GuardDuty Findings

```bash
# Enable GuardDuty
aws guardduty create-detector --enable --finding-publishing-frequency FIFTEEN_MINUTES

# List high-severity findings
aws guardduty list-findings \
  --detector-id <id> \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}' \
  --query 'FindingIds'

# Get finding details
aws guardduty get-findings \
  --detector-id <id> \
  --finding-ids <finding-id> \
  --query 'Findings[0].{Type:Type,Description:Description,Resource:Resource}'

# Common finding types:
# UnauthorizedAccess:IAMUser/ConsoleLoginSuccess.B (login from unusual location)
# CryptoCurrency:EC2/BitcoinTool.B (crypto mining)
# Trojan:EC2/BlackholeTraffic (C2 communication)
# Recon:EC2/PortProbeUnprotectedPort (port scanning)
# PrivilegeEscalation:IAMUser/AdministrativePermissions
# Exfiltration:S3/ObjectRead.Unusual (unusual S3 data access)
```

---

## AWS Config Compliance Rules

```hcl
# Terraform: enable Config with managed rules
resource "aws_config_configuration_recorder" "main" {
  name     = "default"
  role_arn = aws_iam_role.config.arn
  recording_group {
    all_supported                 = true
    include_global_resource_types = true
  }
}

# Managed rules for security baseline
resource "aws_config_config_rule" "s3_bucket_public_read_prohibited" {
  name = "s3-bucket-public-read-prohibited"
  source {
    owner             = "AWS"
    source_identifier = "S3_BUCKET_PUBLIC_READ_PROHIBITED"
  }
}

resource "aws_config_config_rule" "root_mfa_enabled" {
  name = "root-account-mfa-enabled"
  source {
    owner             = "AWS"
    source_identifier = "ROOT_ACCOUNT_MFA_ENABLED"
  }
}

resource "aws_config_config_rule" "encrypted_volumes" {
  name = "encrypted-volumes"
  source {
    owner             = "AWS"
    source_identifier = "ENCRYPTED_VOLUMES"
  }
}

resource "aws_config_config_rule" "vpc_flow_logs_enabled" {
  name = "vpc-flow-logs-enabled"
  source {
    owner             = "AWS"
    source_identifier = "VPC_FLOW_LOGS_ENABLED"
  }
}
```

---

## CIS AWS Foundations Benchmark

```bash
# Key controls (Level 1):
# 1.1  - Avoid the use of the root user
# 1.4  - Ensure no access keys for root
# 1.5  - Ensure MFA is enabled for root
# 1.14 - Ensure access keys are rotated every 90 days or less
# 2.1  - Ensure CloudTrail is enabled in all regions
# 2.4  - Ensure CloudTrail log file validation is enabled
# 2.6  - Ensure S3 bucket access logging is enabled on CloudTrail bucket
# 3.1  - Ensure unauthorized API calls are monitored (CloudWatch alert)
# 3.3  - Ensure console sign-in without MFA is monitored
# 4.1  - Ensure no SG allows 0.0.0.0/0 to port 22
# 4.2  - Ensure no SG allows 0.0.0.0/0 to port 3389 (RDP)

# Check compliance via Security Hub (CIS standard enabled):
aws securityhub get-compliance-summary-by-config-rule \
  --query 'ComplianceSummaryByConfigRules[?ComplianceType==`NON_COMPLIANT`]'
```

---

## Interview Questions

1. **Explain the AWS shared responsibility model.** AWS secures the infrastructure "of" the cloud: physical data centers, hardware, hypervisor, managed service availability. The customer secures everything "in" the cloud: IAM configuration, network security groups, OS patches on EC2, application code, data encryption choices, and compliance validation. Misunderstanding this model is the source of many cloud breaches — e.g., assuming RDS encryption is enabled by default (it's opt-in).

2. **What is zero trust and how is it different from perimeter security?** Perimeter security creates a trusted zone (inside the firewall) and an untrusted zone. Once an attacker breaches the perimeter (via phishing, VPN compromise), they move freely inside. Zero trust has no implicit trust based on network location — every request is authenticated and authorized regardless of where it originates. This limits blast radius after a breach.

3. **What does AWS GuardDuty analyze and what threats does it detect?** GuardDuty ingests VPC Flow Logs, CloudTrail API logs, and DNS logs. It uses ML models and threat intelligence feeds to detect: unusual login locations (credential theft), port scanning (reconnaissance), EC2 instances communicating with known C2 servers (compromise), cryptocurrency mining, unusual S3 data access (exfiltration), and privilege escalation attempts.

4. **What is the difference between AWS WAF, Shield, and Network Firewall?** WAF: L7 web application firewall — inspects HTTP/HTTPS, blocks OWASP attacks (SQLi, XSS), rate limits, runs on ALB/CloudFront. Shield: DDoS protection — Standard (free, automatic) protects against network-layer attacks; Advanced ($3k/month) adds L7 DDoS protection and 24/7 DDoS response team. Network Firewall: stateful NGFW inside the VPC — inspects east-west traffic between VPCs or subnets, supports IDS/IPS rules.

5. **What is AWS Security Hub?** Security Hub aggregates findings from GuardDuty, Inspector, Macie, Config, and third-party tools into a single pane. It scores your account against security standards (CIS AWS Foundations, AWS Foundational Security Best Practices, PCI DSS). It enables prioritization of security findings across an entire AWS Organization.

---

## Key Takeaways

- Shared responsibility: AWS secures the infrastructure; you secure your configuration, data, and applications
- Zero trust eliminates the perimeter — every request is verified regardless of network origin
- Defense in depth: WAF → SG → NACL → NetworkPolicy → service mesh → runtime security — independent layers
- Enable GuardDuty, Security Hub, CloudTrail, and Config in every account — these are the baseline
- IAM is the #1 attack surface — over-permissive roles, leaked keys, and missing MFA cause most cloud breaches
- CIS Benchmarks and AWS Foundational Security Best Practices provide the checklist for security posture
