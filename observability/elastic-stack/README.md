# Centralized Logging with Elastic Stack on Kubernetes (ECK)

Centralized logging collects container and node logs across a Kubernetes cluster, indexes them in a searchable store, and exposes a UI for investigation and dashboards.

## 1. Pipeline Architecture

Every Kubernetes logging stack follows the same pipeline:

```text
Node / Pod Logs -> Collector Agent (DaemonSet) -> [Optional Processor] -> Log Store -> Query UI
```

In the Elastic Cloud on Kubernetes (ECK) stack, each role maps to a specific component:

| Role | Component | Responsibility |
|---|---|---|
| Operator | **ECK (Elastic Cloud on Kubernetes)** | Reconciles `Elasticsearch`, `Kibana`, and `Beat` CRDs into StatefulSets, Deployments, Services, TLS certs, and upgrades |
| Log store & index | **Elasticsearch** | Stores and indexes structured JSON log documents on PersistentVolumes (for example, AWS EBS) |
| Query UI | **Kibana** | Web UI for log search, data views, saved queries, and visualizations |
| Collector agent | **Filebeat (Beats)** | Runs as a `DaemonSet`, tails `/var/log/containers/*`, enriches logs with Kubernetes metadata, and ships them to Elasticsearch |
| Optional pipeline | **Logstash** | Heavyweight log parsing, enrichment, and routing (often omitted in simpler Kubernetes deployments) |

> [!NOTE]
> **Licensing distinction:** Elasticsearch and Kibana are dual-licensed under Elastic License v2, SSPL, and AGPLv3 (not permissive Apache 2.0). If a strict Apache 2.0 license is required, **OpenSearch** is the community-governed fork, or consider **Grafana Loki** for lower-cost label-indexed logging.

---

## 2. Manual Deployment vs. ECK Operator

- **Manual deployment:** Managing Elasticsearch StatefulSets, headless Services, TLS certificates, rolling upgrades, and credentials manually in raw YAML or Helm charts creates significant Day-2 operational overhead.
- **ECK Operator (recommended for Kubernetes & GitOps):** ECK installs CRDs (`elasticsearch.elasticsearch.k8s.elastic.co`, `kibana.kibana.k8s.elastic.co`, `beat.beat.k8s.elastic.co`) and automates TLS provisioning, cluster bootstrapping, safe rolling upgrades, and secret management directly from declarative GitOps manifests.

---

## 3. ECK Deployment Flow on Kubernetes

### Step 1: Prerequisites
- A Kubernetes cluster with a working `StorageClass` (for example, `gp3` via AWS EBS CSI Driver) for Elasticsearch data volumes.
- Dedicated namespace separation (commonly `elastic-system` for the ECK operator and `logging` for the cluster resources).

### Step 2: Install the ECK Operator
Deploy ECK via its official Helm chart (`elastic/eck-operator`) or upstream CRDs + operator manifest so Kubernetes recognizes `Elasticsearch`, `Kibana`, and `Beat` custom resources.

### Step 3: Deploy the `Elasticsearch` Custom Resource
Define cluster version, node count (1 node for labs, 3+ nodes for production HA), CPU/memory limits, and `volumeClaimTemplates` backed by your `StorageClass`. ECK reconciles the StatefulSet, internal Services, TLS certificates, and default `elastic` user Secret.

### Step 4: Deploy the `Kibana` Custom Resource
Point the `Kibana` CR at the `Elasticsearch` CR via `elasticsearchRef`. ECK wires TLS trust and service credentials automatically.

### Step 5: Deploy Filebeat (`Beat` CR or DaemonSet)
Run Filebeat on every node as a `DaemonSet` with Kubernetes autodiscover enabled so it:
1. Reads container logs in CRI format from `/var/log/containers/*.log`.
2. Attaches pod metadata (`namespace`, `pod.name`, `container.name`, labels).
3. Ships structured events to the internal Elasticsearch Service.

### Step 6: Expose Kibana Securely
- **Local debugging:** `kubectl -n logging port-forward svc/<kibana-svc> 5601:5601`
- **Production:** Expose via **Kubernetes Gateway API** (`HTTPRoute` + TLS + authentication/SSO), never as an unauthenticated public LoadBalancer.

---

## 4. Comparing Logging Stacks in the Same Model

| Layer | Elastic / ECK | Grafana Loki Stack | AWS-Native |
|---|---|---|---|
| Log store | Elasticsearch (full-text inverted index) | Loki (indexes labels only; stores compressed chunks in S3/object storage) | CloudWatch Logs |
| Collector agent | Filebeat / Elastic Agent | Grafana Alloy (replaces deprecated Promtail) or Fluent Bit | Fluent Bit / CloudWatch Agent |
| Query UI | Kibana | Grafana | CloudWatch Logs Insights |
| Cost & footprint | Higher RAM/disk due to full-text indexing; strongest ad-hoc search | Lower cost and footprint; integrates natively with Prometheus & Grafana | Zero cluster ops; AWS bill scales with ingestion and retention |

> [!TIP]
> On AWS EKS, always configure explicit log retention policies (for example, 7 days in dev, 30 to 90 days in prod) whether using Elasticsearch ILM (Index Lifecycle Management) or CloudWatch Log Groups, so old logs do not compound storage costs indefinitely.
