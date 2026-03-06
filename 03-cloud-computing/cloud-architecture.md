# Cloud Architecture

## Overview

Cloud architecture is the design of systems that leverage cloud provider primitives — compute, storage, networking, and managed services — to meet requirements for availability, scalability, security, and cost efficiency. Senior cloud engineers must reason about architecture trade-offs at every level: from CIDR planning to multi-region failover strategy to cost optimization.

The AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) is the industry-standard vocabulary for evaluating cloud architecture quality.

---

## Why It Matters

- Early architectural decisions (CIDR ranges, region selection, data residency, multi-account structure) are expensive to reverse
- Poor availability design is invisible until it fails — in production, at 2 AM
- Cloud cost is often the #2 operational concern after security; architecture choices drive costs by orders of magnitude
- Cybersecurity companies require architectures that are secure by design, not bolted on afterward

---

## Architecture Diagram

### Multi-Tier, Multi-AZ Architecture

```
                          Route 53
                             │
                    ┌────────▼────────┐
                    │  CloudFront CDN  │
                    │  + WAF + Shield  │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │  Application LB  │ (cross-AZ)
                    └──────┬──────┬────┘
                           │      │
              ┌────────────▼──┐  ┌▼────────────────┐
              │    AZ-1       │  │    AZ-2           │
              │  ECS/EKS      │  │  ECS/EKS          │
              │  (app tier)   │  │  (app tier)       │
              └───────┬───────┘  └──────┬────────────┘
                      │                  │
              ┌───────▼──────────────────▼────────────┐
              │        RDS Aurora (Multi-AZ)           │
              │   Primary (AZ-1) ←→ Replica (AZ-2)    │
              └────────────────────────────────────────┘
```

### Multi-Region Active-Passive Architecture

```
Region: us-east-1 (PRIMARY)          Region: us-west-2 (DR)
─────────────────────────────         ─────────────────────────
[Route 53 Failover: Primary]          [Route 53 Failover: Secondary]
        │                                       │
[ALB → EKS → RDS Primary]            [ALB → EKS → RDS Read Replica]
                │                                       │
        [S3: us-east-1]  ──CRR──>  [S3: us-west-2]
        [DynamoDB Global Table] ←──────────────────>
        [ECR replication]       ──────────────────>

Failover trigger: Route 53 health check fails on primary
Estimated RTO: 5-10 minutes (DNS TTL + health check interval)
Estimated RPO: 1-60 seconds (Aurora Global DB lag)
```

---

## Deep Technical Explanation

### AWS Well-Architected Pillars

**1. Operational Excellence**
- Everything as code (IaC, runbooks, playbooks)
- Frequent, small, reversible changes
- Anticipate failure: chaos engineering, game days
- Measure everything: SLIs, SLOs, error budgets

**2. Security**
- Apply security at every layer (defense in depth)
- Enable traceability (CloudTrail, VPC Flow Logs, Config)
- Automate security best practices (SCPs, AWS Config rules)
- Protect data in transit and at rest
- Keep people away from data (use roles, not human credentials)

**3. Reliability**
- Design for failure: AZ redundancy, circuit breakers, retries with backoff
- Scale horizontally: stateless compute, managed state
- Test recovery procedures (RTO/RPO validation)
- Manage service quotas proactively

**4. Performance Efficiency**
- Choose the right resource type and size (EC2 family selection)
- Monitor performance and evolve your architecture
- Use serverless where possible to eliminate undifferentiated heavy lifting
- Go global in minutes (CloudFront, Global Accelerator, Global Tables)

**5. Cost Optimization**
- Adopt a consumption model (pay per use vs. reserved)
- Measure overall efficiency (cost per transaction)
- Stop spending money on undifferentiated heavy lifting (use managed services)
- Analyze and attribute expenditure (cost allocation tags, AWS Cost Explorer)

**6. Sustainability**
- Understand your impact
- Maximize utilization (right-size, use Spot, eliminate idle resources)
- Adopt more efficient hardware and software

### Availability Zones and Region Design

AWS Availability Zones are physically separate data centers within a region, connected by low-latency fiber. They have independent power, cooling, and networking.

```
SLA Math:
  Single AZ (no redundancy): 99.5% availability
  Two AZ active-active:      99.9999% × (1 - (0.001)²) ≈ 99.9999%
  Two AZ active-passive:     99.9% (limited by failover time)

Rule: Always deploy in >= 2 AZs for any production service
Rule: NAT Gateway and stateful resources → one per AZ to avoid AZ dependency
```

### RTO and RPO

**RTO (Recovery Time Objective)**: How long can the system be down? Drives architecture complexity.
**RPO (Recovery Point Objective)**: How much data can you lose? Drives replication strategy.

```
RPO ←────────────────────────────────── RTO
|            |           |                |
0            60s         5min            60min
|            |           |                |
Synchronous  Async Repl  Pilot Light      Backup+Restore
Replication  (Aurora)    (scaled-down     (S3 snapshot)
(most        (RDS Multi- standby in DR)
expensive)   AZ/Global)
```

### Serverless vs Container vs VM Trade-offs

```
                 Servers (EC2/VMs)
                 ──────────────────
Control:         Full OS control
Cold start:      Seconds (AMI boot)
Cost model:      Per-hour, even idle
Scale speed:     Minutes
Best for:        Stateful, GPU, legacy apps

                 Containers (ECS/EKS)
                 ──────────────────────
Control:         App + config, not OS
Cold start:      Seconds (image pull)
Cost model:      Per-second (Fargate) or EC2 nodes
Scale speed:     30-60 seconds (new pod)
Best for:        Microservices, 12-factor apps

                 Serverless (Lambda)
                 ────────────────────
Control:         Code only
Cold start:      10-500ms (language dependent)
Cost model:      Per invocation + duration
Scale speed:     Seconds (concurrency limit)
Best for:        Event-driven, bursty, short-lived tasks
```

---

## Example Code

### Multi-AZ ECS Service (Terraform)

```hcl
resource "aws_ecs_cluster" "main" {
  name = "prod-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_service" "api" {
  name            = "api-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 6
  launch_type     = "FARGATE"

  # Spread across AZs
  placement_strategy {
    type  = "spread"
    field = "attribute:ecs.availability-zone"
  }

  network_configuration {
    subnets          = module.vpc.private_subnets  # 3 AZs
    security_groups  = [aws_security_group.api.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 8080
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  deployment_controller {
    type = "ECS"
  }
}
```

### Auto Scaling with Step Scaling

```hcl
resource "aws_appautoscaling_target" "api" {
  max_capacity       = 50
  min_capacity       = 3
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "api_cpu" {
  name               = "api-cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.api.resource_id
  scalable_dimension = aws_appautoscaling_target.api.scalable_dimension
  service_namespace  = aws_appautoscaling_target.api.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value       = 70.0  # Scale to maintain 70% CPU
    scale_in_cooldown  = 300
    scale_out_cooldown = 60

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}
```

---

## Debugging Scenario

### Problem: Service works in one AZ but not in another

**Symptoms**: 50% of requests return 500 errors. ALB access logs show errors only from one target AZ.

```bash
# Step 1: Identify which AZ is failing
# From ALB access logs (S3):
grep " 500 " alb_access.log | awk '{print $3}' | sort | uniq -c
# Target IPs: group by AZ using AWS CLI:
aws ec2 describe-instances \
  --filters "Name=private-ip-address,Values=<ip>" \
  --query 'Reservations[].Instances[].[PrivateIpAddress,Placement.AvailabilityZone]'

# Step 2: Check if it's a database AZ issue
# Is RDS replica in that AZ lagging?
aws rds describe-db-instances \
  --query 'DBInstances[].{Id:DBInstanceIdentifier,AZ:AvailabilityZone,Status:DBInstanceStatus}'

# Step 3: Check if it's a dependency in that AZ
# e.g., ElastiCache endpoint in specific AZ failing
# VPC endpoint in that AZ failing

# Step 4: Check NAT Gateway in that AZ
aws ec2 describe-nat-gateways \
  --filter "Name=state,Values=available" \
  --query 'NatGateways[].{ID:NatGatewayId,AZ:SubnetId,State:State}'

# Step 5: Drain that AZ temporarily
# In ALB: disable AZ routing to affected AZ
```

---

## Interview Questions

1. **What is the difference between RTO and RPO, and how do they drive architecture?** RTO is the acceptable downtime duration; RPO is the acceptable data loss window. A strict RPO (<1s) requires synchronous replication (Aurora Multi-AZ). A strict RTO (<1min) requires active-active multi-AZ with automated failover. Relaxed RPO (1 hour) allows S3 snapshot backup. Always quantify these before architecting disaster recovery.

2. **Explain the trade-offs between multi-AZ and multi-region deployments.** Multi-AZ: protects against AZ failures (most common), synchronous replication possible, millisecond latency between AZs, lower complexity. Multi-region: protects against full region failures (rare), requires asynchronous replication (seconds of RPO), higher complexity, higher cost, necessary for global latency requirements.

3. **When would you choose ECS Fargate over EC2-backed ECS or EKS?** Fargate: no node management, per-second billing, good for variable/bursty workloads. EC2-backed ECS: cheaper at sustained high utilization (spot instances), GPU support, custom AMIs. EKS: ecosystem (Helm, operators, CRDs), advanced networking (service mesh), large team familiarity with Kubernetes. Choose Fargate when minimizing operational overhead is the priority.

4. **How does AWS Global Accelerator differ from CloudFront?** CloudFront is a CDN — it caches content at edge locations. Global Accelerator routes TCP/UDP traffic via AWS's private backbone to the nearest healthy endpoint; it doesn't cache. Use CloudFront for HTTP content delivery; use Global Accelerator for non-HTTP workloads or when you need anycast static IPs with global routing optimization.

5. **What is the Well-Architected Framework and how do you use it in practice?** The WA Framework provides five pillars (six with Sustainability) of quality attributes. In practice: use WA Review before launching new services to identify gaps, run annual reviews for existing services, use AWS WA Tool to document and track improvements. For interviews: cite specific pillar principles when justifying architecture decisions.

---

## Key Takeaways

- Multi-AZ is the minimum for production; multi-region is required for global availability and DR
- RTO and RPO are business requirements that drive architecture — quantify them before designing
- The Well-Architected Framework is the vocabulary for discussing cloud architecture quality
- Serverless reduces operational overhead but introduces cold starts, size limits, and vendor lock-in
- Defense in depth: WAF + ALB + Security Groups + NACLs + application-level auth are all needed
- Cost optimization is architecture — right-sizing, Spot instances, and eliminating idle resources can cut cloud spend by 40-60%