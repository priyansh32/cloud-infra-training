# Grafana

## Overview

Grafana is the leading open-source visualization and alerting platform. It queries multiple data sources (Prometheus, Loki, Tempo, CloudWatch, Elasticsearch) and renders dashboards. In Kubernetes, `kube-prometheus-stack` deploys Prometheus + Grafana + AlertManager as a unified observability stack. Grafana's unified interface — correlating metrics, logs, and traces — is the "single pane of glass" for platform teams.

---

## Architecture

```
Data Sources:                Grafana:
  Prometheus  ──metrics──►  Dashboards (panels, variables, annotations)
  Loki        ──logs──────► Alerting (evaluate PromQL/LogQL on schedule)
  Tempo       ──traces────► Explore (ad-hoc query, correlation jumps)
  CloudWatch  ──metrics──►  Unified search (metric → find logs → open trace)
```

---

## Installation (kube-prometheus-stack)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=changeme \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  -f values.yaml
```

---

## Essential PromQL Queries for Dashboards

```promql
# ── Four Golden Signals ────────────────────────────────────────────────

# Traffic (RPS per service)
sum(rate(http_requests_total{namespace="production"}[5m])) by (service)

# Error rate %
sum(rate(http_requests_total{namespace="production",status_code=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total{namespace="production"}[5m])) by (service) * 100

# Latency p50/p95/p99
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{namespace="production"}[5m])) by (le, service)
)

# Saturation — CPU throttling (%)
sum(rate(container_cpu_cfs_throttled_periods_total{namespace="production"}[5m])) by (pod)
/
sum(rate(container_cpu_cfs_periods_total{namespace="production"}[5m])) by (pod) * 100

# ── Kubernetes Resource Monitoring ────────────────────────────────────

# Memory usage % of limit
container_memory_working_set_bytes{namespace="production", container!=""}
/
container_spec_memory_limit_bytes{namespace="production", container!=""} * 100

# Pod restart rate (last 1h)
sum(increase(kube_pod_container_status_restarts_total{namespace="production"}[1h])) by (pod, container)

# Node CPU usage %
(1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (node)) * 100

# PVC usage %
kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes * 100

# etcd disk fsync duration (alert if >10ms)
histogram_quantile(0.99, rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m]))

# Kubernetes API server latency
histogram_quantile(0.99,
  sum(rate(apiserver_request_duration_seconds_bucket{verb!="WATCH"}[5m])) by (le, verb, resource)
)
```

---

## Dashboard Variables (Templates)

```json
{
  "templating": {
    "list": [
      {
        "name": "namespace",
        "type": "query",
        "datasource": "Prometheus",
        "query": "label_values(kube_pod_info, namespace)",
        "refresh": 2,
        "multi": false,
        "includeAll": false
      },
      {
        "name": "service",
        "type": "query",
        "datasource": "Prometheus",
        "query": "label_values(http_requests_total{namespace=\"$namespace\"}, service)",
        "refresh": 2
      }
    ]
  }
}
```

Use in panel queries: `sum(rate(http_requests_total{namespace="$namespace", service="$service"}[5m]))`

---

## Grafana Alerting

```yaml
# Alert rule provisioning (via ConfigMap)
apiVersion: 1
groups:
- name: Platform Critical
  orgId: 1
  folder: Platform
  interval: 1m
  rules:
  - title: High Error Rate
    uid: high-error-rate-001
    condition: B
    data:
    - refId: A
      relativeTimeRange: { from: 300, to: 0 }
      datasourceUid: prometheus-uid
      model:
        expr: |
          sum(rate(http_requests_total{status_code=~"5..",namespace="production"}[5m]))
          / sum(rate(http_requests_total{namespace="production"}[5m])) * 100
    - refId: B
      datasourceUid: __expr__
      model:
        type: classic_conditions
        conditions:
        - evaluator: { type: gt, params: [1] }  # >1% error rate
          operator: { type: and }
          query: { params: [A] }
          reducer: { type: last }
    for: 5m
    labels: { severity: critical, team: platform }
    annotations:
      summary: "Error rate {{ $values.A.Last | printf \"%.2f\" }}% in production"
      runbook: "https://runbooks.internal/high-error-rate"

  - title: Pod OOMKilled
    uid: pod-oomkill-001
    condition: B
    data:
    - refId: A
      relativeTimeRange: { from: 300, to: 0 }
      datasourceUid: prometheus-uid
      model:
        expr: |
          increase(kube_pod_container_status_last_terminated_reason{reason="OOMKilled",
            namespace="production"}[5m]) > 0
    - refId: B
      datasourceUid: __expr__
      model:
        type: classic_conditions
        conditions:
        - evaluator: { type: gt, params: [0] }
          query: { params: [A] }
          reducer: { type: sum }
    for: 0m   # Alert immediately, no for duration
    labels: { severity: warning, team: platform }
    annotations:
      summary: "Pod {{ $labels.pod }} OOMKilled"
```

---

## Loki Log Queries (LogQL)

```logql
# All errors in production namespace
{namespace="production"} |= "ERROR"

# Structured log parsing
{namespace="production", app="api-server"}
  | json
  | level="ERROR"
  | line_format "{{.timestamp}} {{.message}} trace={{.trace_id}}"

# Rate of error logs per service (metric query)
sum(rate({namespace="production"} |= "ERROR" [5m])) by (app)

# Correlate with a trace ID from Tempo
{namespace="production"} |= "abc123def456"
```

---

## Interview Questions

1. **What is the difference between Grafana dashboards and alerts?** Dashboards: visualizations evaluated on demand when a user opens them — for human review. Alerts: the same queries evaluated continuously on a schedule, firing notifications when thresholds are crossed. Same PromQL, different execution model. Dashboards show trends; alerts detect threshold violations.

2. **Explain Loki vs Elasticsearch for log aggregation.** Loki indexes only metadata labels (pod, namespace, app) and stores compressed log text — very low storage cost, fast label-based search. Elasticsearch indexes the full log text enabling full-text search on any field — much higher storage and CPU cost but more powerful search. Use Loki for operational logs where you know what you're searching for; Elasticsearch for security/audit logs requiring arbitrary text search.

3. **What are Grafana variables and why are they important?** Variables are template parameters in dashboards — e.g., a `$namespace` dropdown that filters all panels. They enable one dashboard to serve all environments and services instead of duplicating panels per service. Queries use `{namespace="$namespace"}`. Without variables, you'd maintain dozens of near-identical dashboards.

4. **What is a recording rule in Prometheus and how does it improve Grafana performance?** Recording rules pre-compute expensive PromQL expressions on a schedule and store results as new time series. A dashboard querying a complex multi-service aggregation at load time would be slow and CPU-intensive. With a recording rule, the result is pre-computed every 30s and stored — the dashboard query is instant. Name convention: `level:metric:operations`, e.g., `job:http_request_rate:5m`.

---

## Key Takeaways

- kube-prometheus-stack deploys Prometheus + Grafana + AlertManager in one Helm chart — the standard K8s observability stack
- The Four Golden Signals dashboard (RPS, error rate, latency, saturation) is the minimum for every service
- Dashboard variables enable one dashboard to serve all namespaces, services, and environments
- Loki + Grafana provides cost-effective log aggregation; Tempo + Grafana for traces — all unified
- Recording rules are essential at scale — pre-compute expensive aggregations to keep dashboards snappy
- Alert on symptoms (error rate, latency) not causes (CPU%) — symptoms are what users experience
