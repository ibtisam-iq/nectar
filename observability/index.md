---
hide:
  - toc
---

# Observability

Understanding system behavior from external telemetry signals: metrics, logs, distributed traces, and alerting.

## Current Domains

- **[Prometheus, Grafana, and Alertmanager](prometheus-grafana/README.md):** Pull-based metrics collection, PromQL, Kubernetes `ServiceMonitor` discovery, dashboards, and alert routing.
- **[Elastic Stack on Kubernetes (ECK)](elastic-stack/README.md):** Centralized logging with the Elastic Cloud on Kubernetes operator, Elasticsearch, Kibana, and Filebeat/Beats.

## Planned 2027 Domains

- `opentelemetry/`: OpenTelemetry Collector pipelines (receivers, processors, exporters) unifying metrics, logs, and traces.
- `loki-tempo/`: Label-indexed log aggregation (Loki + Grafana Alloy) and distributed tracing (Tempo).
