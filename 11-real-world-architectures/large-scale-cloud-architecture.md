# Large-Scale Cloud Architecture

## Overview

Large-scale cloud architectures — handling millions of requests per day across multiple regions — require careful design across every layer: global routing, multi-region active-active data replication, event-driven async processing, and cost optimization at scale. This document presents the architecture patterns used by high-traffic SaaS products and cybersecurity platforms.

---

## Reference Architecture: Global SaaS Platform

```
                         Global DNS (Route 53 Latency Routing)
                          │              │              │
                    US-EAST-1       EU-WEST-1       AP-NORTHEAST-1
                          │              │              │
                    [CloudFront + WAF + Shield]   ← CDN edge in 400+ PoPs
                          │
                    ┌─────────────────────────────────────┐
                    │  VPC: us-east-1 (Primary)            │
                    │                                       │
                    │  [ALB] → [EKS API Pods]             │
                    │              │                        │
                    │         [EventBridge]                 │
                    │         [SQS Queues]                  │
                    │         [MSK Kafka]                   │
                    │              │                        │
                    │  [RDS Aurora Global] ←──────────────►│
                    │  [DynamoDB Global Tables]             │
                    │  [ElastiCache Global Datastore]       │
                    │  [S3 Cross-Region Replication]        │
                    └─────────────────────────────────────┘
                          │
                    [AWS Transit Gateway] ← Hub-and-spoke VPC peering
                          │
                    ┌──────────────────┐
                    │  Security VPC    │  ← Network inspection (VM-Series NGFW)
                    │  [Gateway LB]    │
                    │  [NGFW cluster]  │
                    └──────────────────┘
```

---

## Multi-Region Active-Active Data Strategy

```
DynamoDB Global Tables:
  Single API (same endpoint) — automatically routes writes to nearest region
  Replication lag: typically < 1 second
  Conflict resolution: Last-Write-Wins (LWW) by default
  Use for: user sessions, feature flags, real-time operational data

Aurora Global Database:
  One primary region (writes), 1-5 secondary regions (reads)
  Replication lag: < 1 second via dedicated replication layer
  Failover to secondary: ~1 minute (promote secondary to primary)
  Use for: transactional data, relational models, complex queries

S3 Cross-Region Replication:
  Asynchronous replication of S3 objects to target region
  Replication time: typically < 15 minutes (S3 RTC: < 15 min guaranteed)
  Use for: static assets, backups, compliance archival

ElastiCache Global Datastore (Redis):
  Primary cluster in one region, read replicas in others
  Use for: distributed session store, rate limiting counters, pub/sub
```

---

## Event-Driven Architecture at Scale

```python
# High-volume event processing pattern (threat detection platform)
# Palo Alto Networks-style: billions of log events/day

# Producer: Security sensors publish events to Kafka
from confluent_kafka import Producer

producer = Producer({
    'bootstrap.servers': os.environ['KAFKA_BROKERS'],
    'security.protocol': 'SASL_SSL',
    'sasl.mechanism': 'SCRAM-SHA-512',
    'acks': 'all',           # Wait for all ISR replicas
    'compression.type': 'lz4',
    'batch.size': 65536,     # 64KB batches
    'linger.ms': 5,          # Wait up to 5ms to fill batch
})

def publish_threat_event(event: dict):
    producer.produce(
        topic='threat-events',
        key=event['device_id'].encode(),  # Partition by device
        value=json.dumps(event).encode(),
        on_delivery=delivery_callback
    )
    producer.poll(0)  # Trigger delivery callbacks

# Consumer: Threat analysis workers
from confluent_kafka import Consumer, KafkaError

consumer = Consumer({
    'bootstrap.servers': os.environ['KAFKA_BROKERS'],
    'group.id': 'threat-analyzer',
    'auto.offset.reset': 'latest',
    'enable.auto.commit': False,  # Manual commit for at-least-once
    'max.poll.interval.ms': 300000,  # 5 min processing budget
})
consumer.subscribe(['threat-events'])

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        if msg.error().code() == KafkaError._PARTITION_EOF:
            continue
        raise KafkaException(msg.error())

    event = json.loads(msg.value())
    analyze_threat(event)           # ML inference, rule matching
    consumer.commit(asynchronous=False)  # Commit after processing
```

---

## Cost Optimization at Scale

```
EC2 Strategy:
  Baseline (always-on): Reserved Instances or Savings Plans (3yr, 60% discount)
  Burst capacity: Spot Instances (up to 90% discount)
  Pattern: 30% reserved + 40% savings plan + 30% spot

EKS Node Strategy:
  System nodes: On-demand (critical — never interrupted)
  Application nodes: Mix of Savings Plan + Spot
  Karpenter: automatically provisions cheapest instance type that fits pod requirements
  Spot interruption handling: preStop hooks, graceful drain, AWS Node Termination Handler

Data Transfer:
  Single biggest surprise cost in AWS
  Inter-AZ: $0.01/GB (same region, different AZ)
  Internet egress: $0.09/GB (first 10TB/month)
  CloudFront: $0.0085/GB (cheaper than direct + caches content)
  PrivateLink / VPC endpoints: eliminate NAT Gateway costs for AWS API calls

Database Cost:
  Aurora Serverless v2: pay only for ACUs used (good for variable load)
  DynamoDB On-Demand: pay per request (good for unpredictable traffic)
  ElastiCache Reserved: 1yr or 3yr commitment saves 30-55%
  S3 Intelligent-Tiering: auto-moves objects to cheaper tiers (saves 40-60% on cold data)

Right-Sizing (largest lever):
  Average AWS workload is overprovisioned by 40-60%
  Use Cost Explorer + CloudWatch metrics to find underutilized instances
  Graviton (ARM): 20-40% better price/performance for most workloads
  Schedule non-production shutdowns: dev/staging off outside business hours = 65% savings
```

---

## Kubernetes at Scale (1000+ Nodes)

```yaml
# Control plane scaling considerations for large clusters
# etcd: 5-node cluster on dedicated NVMe SSD instances (m6i.2xlarge or r6i.2xlarge)
# API server: 3-5 replicas, behind NLB
# Scheduler + controller-manager: leader election, one active at a time

# Node optimization
# Fewer larger nodes → better bin packing
# m6i.4xlarge (16 vCPU, 64GB) >> 4x m6i.xlarge (same cost, less overhead)

# Networking at scale: replace kube-proxy with eBPF (Cilium)
# 1000 nodes × 100 pods/node = 100,000 iptables rules = O(n) lookup
# Cilium eBPF maps: O(1) lookup regardless of scale

# Pod density
# Default: 110 pods/node
# Increase: edit max-pods in kubelet config + adjust VPC CNI prefix delegation
# EKS with prefix delegation: /28 per ENI → up to 250 pods/node on larger instances

# Cluster federation / multi-cluster
# Single large cluster: simpler, but failure domain is the whole cluster
# Multiple clusters: better blast radius, but cross-cluster networking is complex
# Use: separate clusters per major tenant/environment; same-region multi-AZ within cluster
```

---

## Interview Questions

1. **How do you design a globally distributed system with low latency?** Route users to the nearest region via Route 53 latency-based routing or Anycast (Global Accelerator). Use CloudFront to cache static and semi-static content at edge. Put read replicas (Aurora Global, DynamoDB Global Tables) in each region for local reads. Accept eventual consistency for most reads. Writes go to the home region and replicate asynchronously. This minimizes cross-region round trips for the common case.

2. **Explain event-driven architecture and when it's appropriate.** Event-driven: producers publish events to a message broker (Kafka, SQS); consumers process events asynchronously. Appropriate when: processing can be delayed (notifications, analytics, audit logs), producers and consumers need to scale independently, fan-out is needed (one event → many handlers), or back-pressure is needed (consumers can lag and catch up). Not appropriate when: immediate response is required (use synchronous API call instead).

3. **How do you reduce AWS costs at scale without impacting reliability?** Right-size first (biggest lever — overprovisioning is common). Use Graviton instances (20-40% cheaper, same performance). Spot instances for stateless workloads (HPA + Karpenter + graceful drain). Savings Plans for baseline load. Eliminate cross-AZ data transfer (deploy replicas in same AZ where possible, use gateway VPC endpoints for S3/DynamoDB). Schedule dev/staging shutdowns. Use S3 Intelligent-Tiering and lifecycle policies for cold data.

4. **What happens at 1000 nodes with kube-proxy iptables?** Each Service creates iptables DNAT rules on every node. At 1000 nodes × 500 services × 10 endpoints = 5M iptables rules. iptables uses linear search — O(n) packet processing. Performance degrades severely: latency increases, node CPU spikes on rule updates. Solution: replace kube-proxy with Cilium (eBPF hash maps provide O(1) lookup regardless of scale) or use IPVS mode.

---

## Key Takeaways

- Multi-region active-active requires careful data strategy: DynamoDB Global Tables for operational data, Aurora Global for relational, S3 CRR for objects
- Event-driven architecture (Kafka/SQS) decouples producers from consumers and enables massive fan-out
- Cost optimization hierarchy: right-size → Graviton → Spot/Savings Plans → eliminate data transfer → schedule shutdowns
- At scale, replace iptables-based kube-proxy with Cilium eBPF — O(1) vs O(n) is the difference between 1ms and 100ms
- Large clusters need dedicated etcd nodes on NVMe SSD — etcd is the single most sensitive component
- Blast radius isolation: separate clusters per major tenant; multi-AZ within each cluster
