# Metrics Monitoring with Prometheus, Grafana, and Alertmanager

Metrics-based monitoring tracks numeric time-series data (CPU, memory, request rate, error rate, and latency) to answer whether a system is healthy, whether SLOs are holding, and when to alert an engineer.

> [!NOTE]
> Prometheus stores numeric time-series only. It does **not** store raw application log lines or full distributed traces; pair it with a logging backend (Loki, Elastic/OpenSearch, or CloudWatch Logs) and a tracing backend (Tempo or Jaeger via OpenTelemetry).

---

## 1. Pipeline Architecture

The metrics pipeline has three distinct stages:

1. **Collect and store:** Prometheus scrapes `/metrics` HTTP endpoints on a fixed interval and writes time-series samples to its local TSDB.
2. **Visualize:** Grafana queries Prometheus using PromQL to render dashboards and SLO views.
3. **Alert and route:** Prometheus evaluates alerting rules and forwards firing alerts to Alertmanager, which deduplicates, groups, silences, and routes notifications (Slack, PagerDuty, webhooks).

| Concern | Component | Primary Responsibility |
|---|---|---|
| Metrics engine | **Prometheus** | Scrape `/metrics` endpoints, store time-series, evaluate PromQL and alert rules |
| Visualization | **Grafana** | Query data sources (Prometheus, Loki, CloudWatch, Elastic) and render dashboards |
| Alert routing | **Alertmanager** | Deduplicate, group, inhibit, silence, and route firing alerts to receivers |

---

## 2. Core Components

### Prometheus (Pull-Based Metrics Engine)

- **Pull model:** Scrapes `/metrics` endpoints exposed by application code (Prometheus client libraries or OpenTelemetry Prometheus exporters) and cluster exporters (`kube-state-metrics`, `node-exporter`, `cAdvisor`).
- **Data model:** Every time-series is uniquely identified by a metric name plus key-value labels, for example:
  ```text
  http_requests_total{service="orders-api", status="500"}
  ```
- **Kubernetes discovery (`kube-prometheus-stack`):** On Kubernetes, the Prometheus Operator manages Prometheus via CRDs (`ServiceMonitor` and `PodMonitor`), so new services register for scraping declaratively without editing static `prometheus.yml` files.

> [!WARNING]
> **Watch label cardinality.** Adding unbounded values (such as `user_id`, `request_id`, or full URLs with dynamic IDs) as Prometheus labels creates millions of time-series and exhausts Prometheus memory rapidly.

### Essential PromQL Patterns

```promql
# 5-minute HTTP 5xx error rate per service
sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))
  /
sum by (service) (rate(http_requests_total[5m]))

# 95th percentile (p95) request latency from a histogram
histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))

# Pods currently in CrashLoopBackOff
kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} > 0
```

### Grafana (Visualization Layer)

- Stateless query and dashboard UI that connects to Prometheus as a data source (it does not store metrics itself).
- Unifies multiple telemetry backends (Prometheus metrics, Loki/Elastic/CloudWatch logs, Tempo traces) in one interface for incident triage.

### Alertmanager (Alert Routing and Noise Control)

- **Grouping:** Combines related alerts (for example, 20 pods failing on one node) into a single notification instead of 20 separate pages.
- **Inhibition:** Suppresses downstream alerts when a higher-level root cause is already firing (for example, suppress pod alerts while `NodeNotReady` is firing).
- **Routing and silences:** Routes `severity="critical"` to on-call PagerDuty/Slack and `severity="warning"` to non-paging channels; supports time-bounded silences during planned maintenance.

> [!IMPORTANT]
> Deploy observability **independently** of application workloads and GitOps delivery pipelines so monitoring and alerting remain operational even if Argo CD or CI fails.

---

## 3. Ecosystem Alternatives in the Same Model

| Role | Open-Source / Cloud-Native Options | Managed / SaaS Options |
|---|---|---|
| Metrics engine & long-term storage | Prometheus, Grafana Mimir, Thanos, Cortex, VictoriaMetrics | Amazon Managed Prometheus (AMP), CloudWatch Metrics, Datadog |
| Visualization | Grafana | Grafana Cloud, Datadog, New Relic |
| Alert routing | Alertmanager | PagerDuty, Opsgenie, CloudWatch Alarms |

---

## 4. Separation of Concerns: Metrics vs. Logs vs. Traces

- **Metrics (Prometheus):** Tell you *that* something is broken and *how severe* it is (low cost, fast aggregation, ideal for alerting).
- **Logs (Fluent Bit -> CloudWatch, Filebeat -> Elastic, Grafana Alloy -> Loki):** Tell you *what* happened inside a specific pod or request.
- **Traces (OpenTelemetry -> Tempo/Jaeger):** Show *where* time or failures occurred across distributed microservices.
