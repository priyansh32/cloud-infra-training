# Metrics, Logs, and Traces

## Overview

Observability is the ability to understand the internal state of a system by examining its external outputs. The three pillars — metrics (what), logs (why), and traces (where across services) — are complementary and together provide the visibility needed to operate distributed systems reliably.

The observability stack is not optional for platform teams. You cannot respond to incidents you can't see, and you cannot prevent incidents you don't understand.

---

## Architecture Diagram

### Observability Pipeline

```
Application / Infrastructure
        │
        ├── Metrics (numerical, time-series)
        │     Prometheus scrape → Prometheus TSDB → Grafana / AlertManager
        │
        ├── Logs (events, structured text)
        │     stdout → Fluentd/Fluentbit → Elasticsearch/CloudWatch/Loki
        │
        └── Traces (distributed request flow)
              OpenTelemetry SDK → Jaeger / Tempo / X-Ray

Cloud Infrastructure Metrics:
  CloudWatch → Grafana CloudWatch datasource
  EKS Container Insights → CloudWatch Metrics

Unified:
  Grafana dashboards pull from Prometheus + Loki + Tempo
  Single pane of glass: metric → drill into log → drill into trace
```

---

## The Three Pillars

### Metrics

Metrics are numeric values measured at regular intervals. They're cheap to store, efficient to query, and ideal for alerting and dashboards.

**Four metric types (Prometheus)**:
- **Counter**: Monotonically increasing. `http_requests_total`, `errors_total`. Use `rate()` to get per-second values.
- **Gauge**: Can go up or down. `memory_usage_bytes`, `active_connections`, `queue_depth`.
- **Histogram**: Distribution of values. `http_request_duration_seconds` with configurable buckets. Enables percentile queries.
- **Summary**: Pre-computed quantiles client-side. Less flexible than histograms. Prefer histograms for Prometheus.

**The Four Golden Signals (Google SRE)**:
```
Latency:    Time to serve a request (p50, p95, p99)
Traffic:    Requests per second (RPS, QPS)
Errors:     Rate of failed requests (5xx, timeouts, explicit errors)
Saturation: How "full" the service is (CPU%, queue depth, connection pool usage)
```

### Logs

Logs are timestamped, structured or unstructured records of events. They answer "what happened and why" but are expensive at high cardinality.

**Best practices**:
```json
// Structured JSON logging — machine-parseable
{
  "timestamp": "2024-01-15T10:23:45.123Z",
  "level": "ERROR",
  "service": "api-server",
  "trace_id": "abc123def456",
  "span_id": "def789",
  "user_id": "user-12345",
  "request_id": "req-99887766",
  "message": "Database connection failed",
  "error": "connection refused",
  "latency_ms": 5001,
  "pod": "api-server-xxx-yyy",
  "namespace": "production"
}
```

**Log levels**: ERROR (needs action), WARN (abnormal but recoverable), INFO (key business events), DEBUG (development only — never in production at high volume).

### Traces

Distributed traces show the journey of a request across multiple services. Each service creates a **span** (start time, duration, tags, logs). Spans are linked by trace ID and parent span ID.

```
Trace: abc123  (total: 450ms)
  │
  ├── Span: API Gateway         [0ms - 10ms]
  │         host=gateway-pod-1
  │
  ├── Span: Auth Service        [10ms - 45ms]
  │         host=auth-pod-2
  │         db_query=true
  │         └── Span: Postgres  [12ms - 40ms]
  │
  └── Span: Backend API         [45ms - 450ms]  ← HIGH LATENCY HERE
            host=api-pod-5
            └── Span: Redis     [46ms - 450ms]  ← Redis timeout!
```

---

## Example Code

### Application Instrumentation (Prometheus)

```python
# Python FastAPI with Prometheus metrics
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Define metrics
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status_code']
)

REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'endpoint'],
    buckets=[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
)

ACTIVE_CONNECTIONS = Gauge(
    'active_connections',
    'Number of active connections'
)

# Middleware to record metrics
@app.middleware("http")
async def metrics_middleware(request, call_next):
    start_time = time.monotonic()
    ACTIVE_CONNECTIONS.inc()
    try:
        response = await call_next(request)
        REQUEST_COUNT.labels(
            method=request.method,
            endpoint=request.url.path,
            status_code=response.status_code
        ).inc()
        REQUEST_LATENCY.labels(
            method=request.method,
            endpoint=request.url.path
        ).observe(time.monotonic() - start_time)
        return response
    finally:
        ACTIVE_CONNECTIONS.dec()
```

### OpenTelemetry Tracing

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Setup
provider = TracerProvider()
exporter = OTLPSpanExporter(endpoint="http://jaeger:4317")
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer(__name__)

# Instrument code
async def process_payment(payment_data: dict):
    with tracer.start_as_current_span("process_payment") as span:
        span.set_attribute("payment.amount", payment_data["amount"])
        span.set_attribute("payment.currency", payment_data["currency"])
        
        with tracer.start_as_current_span("validate_card"):
            result = await validate_card(payment_data["card"])
            span.set_attribute("card.valid", result.valid)
        
        with tracer.start_as_current_span("charge_card") as charge_span:
            try:
                charge = await charge_processor.charge(payment_data)
                charge_span.set_attribute("charge.id", charge.id)
            except ProcessorError as e:
                charge_span.record_exception(e)
                charge_span.set_status(StatusCode.ERROR, str(e))
                raise
```

### Kubernetes ServiceMonitor (Prometheus Operator)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: api-server
  namespace: production
  labels:
    team: platform
spec:
  selector:
    matchLabels:
      app: api-server
  endpoints:
  - port: metrics
    interval: 15s
    path: /metrics
    scheme: http
    relabelings:
    - sourceLabels: [__meta_kubernetes_pod_node_name]
      targetLabel: node
    - sourceLabels: [__meta_kubernetes_namespace]
      targetLabel: namespace
```

### Prometheus Alerting Rules

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: api-alerts
  namespace: production
spec:
  groups:
  - name: api.rules
    interval: 30s
    rules:
    # Error rate > 1% for 5 minutes
    - alert: HighErrorRate
      expr: |
        sum(rate(http_requests_total{status_code=~"5.."}[5m])) by (service)
        /
        sum(rate(http_requests_total[5m])) by (service)
        > 0.01
      for: 5m
      labels:
        severity: critical
        team: platform
      annotations:
        summary: "High error rate for {{ $labels.service }}"
        description: "Error rate is {{ $value | humanizePercentage }}"
        runbook: "https://runbooks.internal/api-error-rate"

    # p99 latency > 1 second
    - alert: HighLatency
      expr: |
        histogram_quantile(0.99,
          sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
        ) > 1
      for: 3m
      labels:
        severity: warning
      annotations:
        summary: "High p99 latency for {{ $labels.service }}"

    # Pod memory usage > 80% of limit
    - alert: PodHighMemory
      expr: |
        container_memory_usage_bytes
        /
        container_spec_memory_limit_bytes
        > 0.8
      for: 10m
      labels:
        severity: warning
```

---

## Debugging Scenario

### Problem: Service latency spiked — trace shows Redis timeout

```bash
# Step 1: See the alert in Grafana
# p99 latency alert: api-server > 1s for 5 minutes

# Step 2: Prometheus query to identify the hotspot
# In Grafana Explore:
histogram_quantile(0.99, 
  sum(rate(http_request_duration_seconds_bucket{service="api-server"}[5m])) by (le, endpoint)
)
# Shows: POST /checkout has p99 = 5.2s, others normal

# Step 3: Look at traces for /checkout
# In Jaeger/Tempo: filter traces with duration > 2s for service=api-server, endpoint=/checkout
# Trace view shows: Redis span "get_cart_session" = 5.0s timeout

# Step 4: Check Redis metrics
# In Grafana:
redis_connected_clients           # Maxed out?
redis_blocked_clients             # BLPOP/BRPOP blocking?
redis_commands_processed_total    # Commands/sec
redis_memory_used_bytes / redis_maxmemory  # Memory pressure?

# Step 5: Check Redis cluster status
redis-cli cluster info
redis-cli info memory | grep used_memory_human

# Step 6: Check for Redis keyspace notifications or evictions
redis-cli info stats | grep evicted_keys
# High evictions = memory pressure = keys being evicted mid-operation

# Root cause: Redis memory limit reached → evictions causing connection timeouts
# Fix: Increase Redis maxmemory, or add TTLs to session keys, or scale Redis
```

---

## Interview Questions

1. **Explain the difference between metrics, logs, and traces.** Metrics: numeric, aggregated, time-series — efficient for alerting and dashboards. Logs: events with context — expensive at high volume but contain the "why." Traces: per-request journey across services — answers latency attribution in distributed systems. All three are necessary; they answer different questions and complement each other.

2. **What is the difference between a Counter and a Gauge in Prometheus?** Counter: monotonically increasing, never decreases, reset to 0 on process restart. Use with `rate()` to get per-second rate. Example: `requests_total`. Gauge: can go up or down, represents a current value. Example: `active_connections`, `memory_used_bytes`. Never use `rate()` on a Gauge.

3. **Explain histogram_quantile in Prometheus and how it differs from summary.** `histogram_quantile(0.99, rate(metric_bucket[5m]))` computes percentiles server-side from bucket data collected by multiple instances. Histograms can be aggregated across instances (sum buckets). Summaries compute quantiles client-side and cannot be aggregated. Always prefer histograms in Prometheus.

4. **What is a trace ID and span ID, and how do they relate?** A trace ID uniquely identifies a request across all services. A span ID uniquely identifies a single operation within the trace. Every span has a trace ID (same throughout) and its own span ID, plus a parent span ID (linking to the calling operation). Together they form a tree showing the complete request flow.

5. **What is an SLI, SLO, and error budget?** SLI (Service Level Indicator): the metric you measure (e.g., % requests < 200ms). SLO (Service Level Objective): the target for that metric (e.g., 99.9% of requests < 200ms). Error budget: 100% - SLO = the allowed failure rate (0.1% = 43.8 min/month). When error budget is exhausted, new features pause and reliability work takes priority.

---

## Key Takeaways

- Metrics, logs, and traces answer different questions — you need all three for full observability
- The Four Golden Signals (latency, traffic, errors, saturation) are the minimum metrics every service should expose
- Structured JSON logging enables efficient querying and correlation with trace IDs
- Histograms (not summaries) are the correct Prometheus metric type for latency — they can be aggregated
- Trace correlation (logging trace_id in every log line) links the three pillars together
- SLOs and error budgets formalize observability into operational decision-making