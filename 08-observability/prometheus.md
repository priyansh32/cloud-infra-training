# Prometheus

## Overview

Prometheus is an open-source monitoring system and time-series database built for reliability at cloud scale. It uses a pull model (scrapes metrics from targets), stores data in a custom TSDB (Time Series Database), and evaluates alerting rules to fire alerts to AlertManager. It's the de facto standard for Kubernetes monitoring.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│  Prometheus Server                                           │
│                                                             │
│  [Service Discovery] → [Scrape Jobs] → [TSDB]              │
│  (k8s SD, file SD)      (pull /metrics)  (15-day retention) │
│            │                                   │            │
│  [Rule Evaluation] ←────────────────────────   │            │
│  (recording + alerting)                        │            │
│            │                                   │            │
│  [AlertManager] → Slack/PagerDuty/email        │            │
│                                                │            │
│  [HTTP API] ← Grafana queries (PromQL)         │            │
└─────────────────────────────────────────────────────────────┘

Service Discovery:
  k8s_sd → discovers Pods, Services, Nodes, Endpoints
  Relabeling rules → filter/transform labels before scraping
```

---

## PromQL Reference

```promql
# Rate of requests per second (5m window)
rate(http_requests_total[5m])

# Error rate percentage
sum(rate(http_requests_total{status_code=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100

# p99 latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# CPU throttling ratio
rate(container_cpu_cfs_throttled_periods_total[5m])
/
rate(container_cpu_cfs_periods_total[5m])

# Memory usage as % of limit
container_memory_usage_bytes / container_spec_memory_limit_bytes * 100

# Recording rule: pre-compute expensive query
- record: job:http_requests:rate5m
  expr: sum(rate(http_requests_total[5m])) by (job)

# Top 10 pods by memory
topk(10, container_memory_usage_bytes{container!="POD", container!=""})

# Increase over last hour
increase(http_requests_total[1h])
```

---

## Kubernetes Scrape Config

```yaml
# prometheus.yaml - kubernetes_sd_config
scrape_configs:
- job_name: 'kubernetes-pods'
  kubernetes_sd_configs:
  - role: pod
  relabel_configs:
  # Only scrape pods with annotation
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: true
  # Use annotation to set scrape path
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
    regex: (.+)
  # Use annotation to set port
  - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
    action: replace
    regex: ([^:]+)(?::\d+)?;(\d+)
    replacement: $1:$2
    target_label: __address__
  # Add pod metadata as labels
  - source_labels: [__meta_kubernetes_namespace]
    target_label: kubernetes_namespace
  - source_labels: [__meta_kubernetes_pod_name]
    target_label: kubernetes_pod_name
```

---

## AlertManager Configuration

```yaml
# alertmanager.yaml
global:
  slack_api_url: 'https://hooks.slack.com/services/...'
  pagerduty_url: 'https://events.pagerduty.com/v2/enqueue'

route:
  receiver: 'default'
  group_by: ['alertname', 'service', 'namespace']
  group_wait: 30s       # Wait before sending first notification
  group_interval: 5m    # Wait before re-sending
  repeat_interval: 4h   # Repeat if still firing
  routes:
  - match:
      severity: critical
    receiver: pagerduty
  - match:
      severity: warning
    receiver: slack-warnings

receivers:
- name: pagerduty
  pagerduty_configs:
  - routing_key: '<pagerduty-key>'
    description: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'

- name: slack-warnings
  slack_configs:
  - channel: '#platform-alerts'
    text: |
      {{ range .Alerts }}
      *{{ .Annotations.summary }}*
      {{ .Annotations.description }}
      Runbook: {{ .Annotations.runbook }}
      {{ end }}

inhibit_rules:
# If cluster is down, suppress individual service alerts
- source_match:
    alertname: ClusterDown
  target_match_re:
    alertname: .+
  equal: ['cluster']
```

---

## Interview Questions

1. **What is the difference between Prometheus pull vs push model?** Prometheus pulls (scrapes) metrics from targets on a schedule. This means Prometheus controls the scrape rate, targets don't need to know about Prometheus, and you can see if a target is down (scrape fails vs. just no data). Push model (StatsD, Graphite) requires targets to know the monitoring endpoint and push on their own schedule — harder to detect outages.

2. **Explain recording rules and when to use them.** Recording rules pre-compute expensive PromQL expressions and store results as new time series. Use when: a query is too expensive to run at dashboard load time, multiple dashboards use the same expression (compute once), or you need aggregated metrics for alerting (faster evaluation). Name convention: `level:metric:operations`.

3. **What is cardinality and why does it matter?** Cardinality is the number of unique label combinations for a metric. `requests_total{service="api", pod="api-xxx-yyy"}` — if you have 100 pods each with 10 endpoints, cardinality = 1000. High cardinality (millions of series) causes Prometheus OOM and slow queries. Never use high-cardinality values as labels: user IDs, request IDs, IP addresses.

---

## Key Takeaways

- Prometheus uses a pull model — targets expose `/metrics`, Prometheus scrapes on schedule
- PromQL is the query language: `rate()` for counters, `histogram_quantile()` for percentiles, `topk()` for top-N
- Recording rules pre-compute expensive queries — essential for dashboards and alerting at scale
- High cardinality kills Prometheus — never use unique values (user IDs, pod names in high-volume metrics) as labels
- AlertManager handles routing, deduplication, silencing, and inhibition of alerts
