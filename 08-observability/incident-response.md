# Incident Response

## Overview

Incident response (IR) is the structured process for detecting, triaging, mitigating, and learning from production incidents. Platform engineering teams own the tooling and processes that enable fast, effective response. The goal is not zero incidents — it's minimizing MTTD (Mean Time to Detect) and MTTR (Mean Time to Resolve), and systematically preventing recurrence.

---

## Severity Classification

```
P1 — Critical
  Customer-facing outage, data loss risk, security breach
  Response SLA: 5 minutes
  Escalation: On-call + manager + stakeholders immediately
  Examples: 100% 5xx on API, database down, payment failures, data exfiltration

P2 — High
  Significant degradation, partial outage
  Response SLA: 15 minutes
  Escalation: On-call + service owners
  Examples: One region down, p99 > 5s, 10% error rate

P3 — Medium
  Minor customer impact, degraded experience
  Response SLA: 1 business hour
  Examples: One feature broken, non-critical service unavailable

P4 — Low
  No customer impact, internal tooling
  Response SLA: Next business day
  Examples: Monitoring gap, runbook out of date
```

---

## Incident Response Flow

```
1. DETECT
   Alert fires → PagerDuty pages on-call engineer
   SLA: P1 alert must fire < 3 minutes after user impact starts

2. TRIAGE (< 5 minutes)
   Open incident Slack channel: #inc-YYYY-MM-DD-service-brief
   Assign roles: Incident Commander (IC), Technical Lead, Comms Lead
   Determine severity
   Post initial status: "We are investigating reports of X affecting Y"

3. INVESTIGATE
   IC coordinates — does NOT do technical investigation
   Technical Lead digs into metrics/logs/traces
   IC takes notes (timeline), manages communication cadence

4. MITIGATE (primary goal — restore service first)
   Options: rollback, disable feature flag, redirect traffic, scale up
   Do NOT wait for root cause — mitigate first, understand later

5. RESOLVE
   Confirm metrics returned to normal (watch for 15+ minutes)
   Post resolution message to stakeholders
   Update status page

6. POST-MORTEM (within 48 hours for P1/P2)
   Blameless — focus on systems and processes
   Timeline reconstruction
   Root cause analysis (5 Whys)
   Action items with owners and due dates
```

---

## Runbook Template

```markdown
# Runbook: High Error Rate — API Service

## Trigger
Alert: `HighErrorRate` (error rate > 1% for 5 minutes)
Dashboard: https://grafana.internal/d/api-health

## Impact
Users experiencing 5xx errors. Orders / API requests failing.

## Immediate Triage (< 2 min)

```bash
# 1. What is the error rate and which endpoints?
# Grafana: filter by endpoint to narrow scope

# 2. When did it start?
# Grafana: zoom out to see the beginning of the spike

# 3. Any recent deployments?
kubectl rollout history deployment/api-server -n production
# Check: did the spike correlate with a deployment?

# 4. Pod status
kubectl get pods -n production -l app=api-server
# Any CrashLoopBackOff or restarts?
```

## Mitigation Playbook

### Scenario A: Bad deployment
```bash
kubectl rollout undo deployment/api-server -n production
kubectl rollout status deployment/api-server -n production
# Monitor for 5 minutes — error rate should drop
```

### Scenario B: Database connectivity issue
```bash
kubectl exec -it $(kubectl get pod -n production -l app=api-server -o name | head -1) \
  -- nc -zv postgres.production.svc.cluster.local 5432
# If timeout: check RDS status, security groups, subnet routes
# Short-term: scale down api-server to 0 (prevent cascading failures), fix DB, scale back
```

### Scenario C: Traffic spike / overload
```bash
# Immediate scale-up
kubectl scale deployment api-server --replicas=30 -n production
# Check HPA isn't conflicting
kubectl get hpa -n production
# Enable rate limiting at ALB/WAF level if DDoS suspected
```

### Scenario D: Dependency failure (downstream service)
```bash
# Identify which downstream call is failing
# Trace in Jaeger/Tempo: find slow/failing spans
# Check circuit breaker status
kubectl exec -it api-pod -- curl http://localhost:8081/actuator/circuitbreakers
# Enable fallback if available, or disable the feature calling the dependency
```

## Escalation
- Not mitigated in 15 min → page Tech Lead
- Not mitigated in 30 min → page VP Engineering + customer comms
- Data loss suspected → page CISO immediately, do not wait for mitigatoin

## Resolution Checklist
- [ ] Error rate < 0.1% for 15 minutes
- [ ] p99 latency back to baseline
- [ ] Stakeholders notified of resolution
- [ ] Incident timeline documented
- [ ] Jira ticket created for permanent fix
```

---

## Post-Mortem Template

```markdown
# Post-Mortem: API Outage — 2024-03-15

**Duration**: 14:23–15:01 UTC (38 minutes)
**Severity**: P1
**Services affected**: API, Order Service
**Customer impact**: ~12,000 failed requests, orders could not be placed

## What Happened
A deployment of api-server v2.1.3 introduced a database migration that
locked the `orders` table exclusively for 42 minutes while adding a
non-nullable column to 80M rows without a default value.

## Timeline
14:00 — api-server v2.1.3 deployed to production (auto-deploy from CI)
14:05 — Migration started: ALTER TABLE orders ADD COLUMN delivery_eta TIMESTAMP NOT NULL
14:23 — Alert: HighErrorRate (100% 5xx on /api/orders endpoints)
14:25 — On-call paged, incident channel opened (#inc-2024-03-15-api)
14:31 — Root cause identified: table lock from running migration
14:35 — Decision: cannot rollback (migration mid-flight), must wait for completion
14:38 — Rolled back API deployment; migration still running in DB
15:01 — Migration completed, lock released, error rate drops to 0

## Root Cause
`ALTER TABLE ... ADD COLUMN ... NOT NULL` on PostgreSQL requires a full table
rewrite with an exclusive lock when no DEFAULT is specified, blocking all reads
and writes for the duration. The migration was not tested on production-scale data.

## Contributing Factors
1. No staging environment with production-scale data (staging: 10K rows, prod: 80M rows)
2. CI pipeline did not estimate migration duration or flag risk
3. No runbook for "long-running migration causing outage"
4. Migration ran inline with deployment with no monitoring

## What Went Well
- Alert fired 23 minutes after migration started (3 min after lock began impacting API)
- Root cause identified in 6 minutes
- Clear communication to stakeholders throughout

## Action Items
| Action | Owner | Due Date |
|--------|-------|----------|
| Use pg_repack or online DDL (zero-lock) for all large table changes | DB Team | 2024-03-22 |
| Add production-scale data to staging (anonymized) | Platform | 2024-04-01 |
| CI: add migration dry-run with duration estimate | Platform | 2024-03-29 |
| Runbook: long-running migration playbook | Platform | 2024-03-20 |
| Alert: monitor migration duration > 60s | Observability | 2024-03-22 |

## Lessons Learned
Always use online schema change tools (pg_repack, gh-ost for MySQL) for
tables > 1M rows. Decouple schema migrations from code deployments.
Test migrations on production-scale data before deploying.
```

---

## Interview Questions

1. **What is blameless post-mortem culture?** Blameless means focusing on systems and processes, not individuals. The assumption: engineers acted with good intentions using the information available at the time. Blame creates psychological safety risk — people hide mistakes to avoid punishment. Blameless culture surfaces problems early, drives systemic fixes, and produces better action items. The key question: "What process or tooling would have prevented this mistake?"

2. **Explain MTTD and MTTR and how you improve each.** MTTD (Mean Time to Detect): time from incident start to alert firing. Improve with: lower alert thresholds, synthetic monitoring, real-user monitoring, anomaly detection. MTTR (Mean Time to Resolve): time from detection to resolution. Improve with: better runbooks (clear mitigation steps), chaos engineering (rehearsed failure scenarios), faster rollback pipelines, feature flags for instant disable.

3. **What is an Incident Commander and why separate that role from technical investigation?** The IC owns communication, coordination, and decision-making. They do NOT do technical investigation — that's the Technical Lead's job. Without this separation, the best engineer gets pulled into coordination while the technical work stalls. The IC tracks the timeline, manages escalation, drives toward mitigation, and communicates status — leaving technical staff free to solve the problem.

4. **Why do you mitigate before finding root cause?** The primary obligation during an incident is restoring service to users — every minute of downtime has business impact. Root cause analysis takes time and may not be actionable immediately. Rollback / redirect traffic / scale up can restore service in minutes. Once service is restored, you have time to investigate properly. Fighting the urge to "understand before acting" is a key incident management discipline.

---

## Key Takeaways

- Mitigation first, root cause second — restore service, then investigate
- Incident Commander separates coordination from technical investigation — both are full-time jobs
- Blameless post-mortems focus on systems and processes — blame prevents learning
- MTTD and MTTR are the key metrics — measure them, track trends, set targets
- Runbooks must be tested regularly — an untested runbook fails during a real incident
- Action items need owners and due dates — post-mortems without follow-through are theater
