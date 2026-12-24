# K8S-13: Kafka Monitoring with Kpow

> **Series:** K8S — Kubernetes Monitoring | **Notebook:** 13 of 14 | **Created:** February 2026 | **Last Updated:** 12/23/2026

## Overview

Kpow (by Factor House) is an all-in-one toolkit for managing, monitoring, and learning about Apache Kafka clusters. When deployed on Kubernetes alongside Dynatrace, you get deep Kafka observability by combining Kpow's calculated telemetry with Dynatrace's infrastructure monitoring and alerting capabilities.

This notebook covers deploying Kpow on Kubernetes, scraping its Prometheus metrics into Dynatrace, writing DQL queries against Kafka health data, and building alerts for consumer lag and broker issues.

---

## Table of Contents

1. [Kpow Architecture and Metrics](#kpow-architecture-and-metrics)
2. [Deploying Kpow on Kubernetes](#deploying-kpow-on-kubernetes)
3. [Configuring Dynatrace Prometheus Scraping](#configuring-dynatrace-prometheus-scraping)
4. [Querying Kpow Metrics with DQL](#querying-kpow-metrics-with-dql)
5. [Monitoring Kpow as a Kubernetes Workload](#monitoring-kpow-as-a-kubernetes-workload)
6. [Alerting on Kafka Health](#alerting-on-kafka-health)
7. [Combining with Native Kafka Monitoring](#combining-with-native-kafka-monitoring)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Kubernetes monitoring enabled |
| **Kubernetes Cluster** | A supported Dynatrace Operator release with ActiveGate — each version is supported for 1 year after release ([Dynatrace Operator end of support (DT docs)](https://docs.dynatrace.com/latest/news/end-of-support-news/dynatrace-operator) — *"Each Dynatrace Operator version is supported for 1 year after its release."*) |
| **Apache Kafka** | Running Kafka cluster accessible from K8s |
| **Kpow License** | Community or Enterprise license from Factor House. Community and Enterprise use different Helm charts (§2), and Factor House badges its Prometheus integration pages *Enterprise*: confirm your edition includes Prometheus egress before relying on §3 |
| **Helm** | v3+ for Kpow deployment |
| **Knowledge** | Completed K8S-01, K8S-05 (Workload Monitoring) |
| **Grail read permissions** | To run the DQL cells: `storage:metrics:read` (`timeseries`), `storage:events:read`, `storage:logs:read`, `storage:spans:read`, `storage:entities:read` (`dt.entity.process_group_instance`) and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="kpow-architecture-and-metrics"></a>
## 1. Kpow Architecture and Metrics

### What Kpow Provides

Kpow calculates its own telemetry about your Kafka cluster independently of Kafka's built-in JMX metrics. This means:

- **No JMX dependency** — frictionless installation, no broker-side configuration
- **Calculated metrics** — consumer group lag, topic throughput, offset deltas
- **Multi-resource support** — brokers, topics, consumer groups, Kafka Connect, Schema Registry, ksqlDB

### Prometheus Metric Endpoints

Kpow exposes OpenMetrics-compatible endpoints when `PROMETHEUS_EGRESS=true`:

| Endpoint | Description |
|----------|-------------|
| `GET /metrics/v1` | All metrics across the system |
| `GET /metrics/v1/cluster/:cluster-id` | Cluster-specific metrics |
| `GET /metrics/v1/connect/:connect-id` | Kafka Connect metrics |
| `GET /metrics/v1/schema/:schema-id` | Schema Registry metrics |
| `GET /metrics/v1/ksqldb/:ksqldb-id` | ksqlDB metrics |
| `GET /offsets/v1` | Topic offset data |
| `GET /group-offsets/v1` | Consumer group offset data |
| `GET /streams/v1` | Kafka Streams metrics |

### Key Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `broker_count` | Gauge | Number of brokers in the Kafka cluster |
| `topic_count` | Gauge | Number of topics in the cluster |
| `group_count` | Gauge | Number of consumer groups |
| `group_offset_lag` | Histogram | Consumer group lag across assignments |
| `group_state` | Gauge | Consumer group state — the ordinal of Kafka's `ConsumerGroupState` (0=UNKNOWN, 1=PREPARING_REBALANCE, 2=COMPLETING_REBALANCE, 3=STABLE, 4=DEAD, 5=EMPTY) |
| `broker_end_delta` | Histogram | Delta of end offsets per broker (produced msgs/s) |
| `topic_urp_total` | Meter | Under-replicated partitions across all topics in the cluster |
| `acl_count` | Gauge | Number of ACLs in the cluster |
| `connect_connector_task_state` | Gauge | Connector task state |
| `connect_connector_running_total` | Gauge | Number of active connectors |
| `partition_end` | Gauge | Topic partition end offset (from `/offsets/v1`) |
| `group_assignment_offset` | Gauge | Current consumer position (from `/group-offsets/v1`) |

### Metric Label Structure

All Kpow metrics use consistent labels:

| Label | Description | Example |
|-------|-------------|----------|
| `domain` | Category of metric | `cluster`, `connect`, `streams` |
| `id` | Unique identifier | Kafka Cluster ID |
| `target` | Resource identifier | Consumer group name, topic name |
| `env` | Environment name | `Production`, `Staging` |

> **Note:** Non-compliant characters in Kafka resource names (topics, groups) are converted to underscores to meet Prometheus naming standards.

> **`group_state` ordinals come from Kafka, not Kpow.** Kpow's glossary defines the value as *"the ordinal of org.apache.kafka.common.ConsumerGroupState"*, and that enum is declared in the order UNKNOWN, PREPARING_REBALANCE, COMPLETING_REBALANCE, STABLE, DEAD, EMPTY (then ASSIGNING, RECONCILING). A dead group is **4**; 0 means unknown.

> <sub>**Sources:** [Kpow metrics glossary (Factor House)](https://docs.factorhouse.io/kpow/integration/prometheus/metrics-glossary) — *"The state of the consumer group, where the value is the ordinal of org.apache.kafka.common.ConsumerGroupState"*, [ConsumerGroupState.java (Apache Kafka GitHub)](https://github.com/apache/kafka/blob/3.9/clients/src/main/java/org/apache/kafka/common/ConsumerGroupState.java).</sub>

<a id="deploying-kpow-on-kubernetes"></a>
## 2. Deploying Kpow on Kubernetes

### Helm Chart Installation

Factor House provides an official Helm chart for Kubernetes deployment.

**Step 1: Add the Helm repository**

```bash
helm repo add factorhouse https://charts.factorhouse.io
helm repo update
```

**Step 2: Create the namespace and license secret**

```bash
kubectl create namespace kpow

# Create a secret for your Kpow license (all values come from your Factor House license details)
kubectl create secret generic kpow-license \
  --namespace kpow \
  --from-literal=LICENSE_ID=your-license-id \
  --from-literal=LICENSE_CODE=your-license-code \
  --from-literal=LICENSEE=your-licensee \
  --from-literal=LICENSE_EXPIRY=your-license-expiry \
  --from-literal=LICENSE_SIGNATURE=your-license-signature
```

Factor House lists license details in *"the minimum information required by Kpow to operate"*, and its Helm examples set `LICENSE_ID`, `LICENSE_CODE`, `LICENSEE`, `LICENSE_EXPIRY` and `LICENSE_SIGNATURE` (the credit-licensed Enterprise example also sets `LICENSE_CREDITS`). Copy every license field from your Factor House license details ([Kpow Helm installation (docs.factorhouse.io)](https://docs.factorhouse.io/kpow/installation/helm)).

**Step 3: Create a `values.yaml` with Prometheus enabled and Dynatrace annotations**

```yaml
# kpow-values.yaml
replicaCount: 1

# Load the five license fields from the Step 2 secret as environment variables
envFromSecret: kpow-license

env:
  # Kafka cluster connection
  BOOTSTRAP: "kafka-broker-0.kafka:9092,kafka-broker-1.kafka:9092"
  
  # Enable Prometheus metrics export
  PROMETHEUS_EGRESS: "true"
  
  # Optional: Basic auth for metrics endpoints
  # PROMETHEUS_USERNAME: "metrics"
  # PROMETHEUS_PASSWORD: "<from-secret>"

# Kpow serves on port 3000 by default
service:
  port: 3000

# Factor House's suggested minimum for a single Kafka cluster (requests = limits);
# the chart default is 2 CPU / 8Gi, suited to multiple Kafka clusters
resources:
  requests:
    cpu: 1
    memory: 2Gi
  limits:
    cpu: 1
    memory: 2Gi

# Dynatrace Prometheus scrape annotations
podAnnotations:
  metrics.dynatrace.com/scrape: "true"
  metrics.dynatrace.com/port: "3000"
  metrics.dynatrace.com/path: "/metrics/v1"
```

**Step 4: Install Kpow**

```bash
helm install kpow factorhouse/kpow \
  --namespace kpow \
  --values kpow-values.yaml
```

With a Community license, install the Community Edition chart instead. Factor House's Community example is *"helm install kpow factorhouse/kpow-ce"* ([Kpow Helm installation (docs.factorhouse.io)](https://docs.factorhouse.io/kpow/installation/helm)):

```bash
helm install kpow factorhouse/kpow-ce \
  --namespace kpow \
  --values kpow-values.yaml
```

**Step 5: Verify deployment**

```bash
# Check pods are running
kubectl get pods -n kpow

# Verify Prometheus endpoints are accessible
kubectl port-forward svc/kpow 3000:3000 -n kpow
curl http://localhost:3000/metrics/v1
```

> <sub>**Sources:** [Kpow Helm chart README (Factor House GitHub)](https://github.com/factorhouse/helm-charts/blob/main/charts/kpow/README.md) — *"This Helm Chart accepts the name of a secret containing sensitive parameters"* (`--set envFromSecret=kpow-secrets`), [Kpow chart helpers (Factor House GitHub)](https://github.com/factorhouse/helm-charts/blob/main/charts/kpow/templates/_helpers.tpl).</sub>

### Resource Sizing Guidelines

| Kafka Cluster Size | Kpow CPU | Kpow Memory | Notes |
|--------------------|----------|-------------|-------|
| Small (< 10 topics) | 1 | 2Gi | Factor House's suggested minimum for a single Kafka cluster |
| Medium (10-100 topics) | 1000m | 2Gi | Standard production |
| Large (100+ topics) | 2000m | 4Gi | High-throughput clusters |
| Multi-cluster | 2 | 8Gi | Chart default, for multiple Kafka clusters |

Factor House sets requests and limits equal: *"The chart runs Kpow with Guaranteed QoS, having resource request and limit set to these values by default"* (2 CPU / 8Gi). *"These default resource settings are conservative, suited to a deployment of Kpow that manages multiple Kafka clusters"*; *"When running Kpow with a single Kafka cluster you can experiment with reducing those resources as far as our suggested minimum"* (1 CPU / 2Gi), and *"We recommend always having limits and requests set to the same value"*. The medium and large rows are this notebook's own starting points between those two; verify against your own load.

> <sub>**Sources:** [Kpow Helm installation (docs.factorhouse.io)](https://docs.factorhouse.io/kpow/installation/helm).</sub>

<a id="configuring-dynatrace-prometheus-scraping"></a>
## 3. Configuring Dynatrace Prometheus Scraping

### How Dynatrace Scrapes Prometheus Metrics

Dynatrace collects metrics from any Kubernetes pod annotated with `metrics.dynatrace.com/scrape: "true"`. The Dynatrace Operator's ActiveGate connects directly to annotated pods and scrapes their Prometheus endpoints, enriching the metrics with Kubernetes topology information.

> **Important:** Dynatrace recommends an ActiveGate running **inside** the monitored cluster. One running outside *"won't be able to scrape any Prometheus endpoints on pods which require authentication (such as RBAC or client authentication)"*.

> **ActiveGate scraping has hard limits — consider the OpenTelemetry Collector for new setups.** The docs: *"This page describes the ActiveGate Kubernetes module's Prometheus integration, which has hard limits of 1,000 exporter pods, 1,000 metrics per pod, and 500,000 metric data points per pod. For new deployments, and for any setup approaching these limits, we recommend scraping Prometheus with the OpenTelemetry Collector instead."* A single Kpow pod is far below these limits, so the annotation route below works, but on a cluster that already scrapes many exporters, add Kpow to an OpenTelemetry Collector scrape instead — it can reuse the same `metrics.dynatrace.com/scrape` annotations.

### Required Pod Annotations

| Annotation | Required | Default | Description |
|------------|----------|---------|-------------|
| `metrics.dynatrace.com/scrape` | Yes | - | Set to `"true"` to enable scraping |
| `metrics.dynatrace.com/port` | Yes | First exposed TCP port of the pod | Port where metrics are exposed. The docs mark it *Required*: *"By default, Prometheus metrics are available at the first exposed TCP port of the pod. Set metrics.dynatrace.com/port to the respective port."* |
| `metrics.dynatrace.com/path` | No | `/metrics` | Path to the metrics endpoint |
| `metrics.dynatrace.com/secure` | No | `"false"` | Use HTTPS for scraping |
| `metrics.dynatrace.com/insecure_skip_verify` | No | `"false"` | Skip TLS certificate verification (self-signed certs); honoured only by an in-cluster ActiveGate |
| `metrics.dynatrace.com/filter` | No | - | JSON filter, for example `{"mode": "include", "names": ["broker_*", "group_*"]}`; `*` wildcards allowed |

### Applying Annotations to Kpow

If you deployed Kpow via Helm with `podAnnotations` (as shown above), the annotations are already applied. To verify:

```bash
kubectl get pods -n kpow -o jsonpath='{.items[0].metadata.annotations}' | python3 -m json.tool
```

To test scraping on running Kpow pods, you can annotate them directly. This is a quick test only: the docs note for `kubectl annotate` that *"Annotations aren't persistent, so changes will overwrite the annotations."* For a lasting change, set `podAnnotations` in the Helm values (Step 3 above) and upgrade the release.

```bash
kubectl annotate pods -n kpow -l app.kubernetes.io/name=kpow \
  metrics.dynatrace.com/scrape="true" \
  metrics.dynatrace.com/port="3000" \
  metrics.dynatrace.com/path="/metrics/v1"
```

### Scraping Multiple Endpoints

Kpow exposes several metric endpoints. The primary `/metrics/v1` endpoint includes all cluster metrics. For offset-specific data, you can deploy a sidecar or use additional scrape targets.

Topic offsets (`partition_start`, `partition_end`, `topic_end_sum`) come from `/offsets/v1`, and group-assignment offsets (`group_assignment_offset` and related) from `/group-offsets/v1`. Each annotation set names one path. To scrape the offsets endpoint separately, add a second annotated service, and a third for `/group-offsets/v1` if you need it:

```yaml
# Additional Service for offset metrics
apiVersion: v1
kind: Service
metadata:
  name: kpow-offsets
  namespace: kpow
  annotations:
    metrics.dynatrace.com/scrape: "true"
    metrics.dynatrace.com/port: "3000"
    metrics.dynatrace.com/path: "/offsets/v1"
spec:
  selector:
    app.kubernetes.io/name: kpow   # the label the Factor House chart puts on Kpow pods
  ports:
    - port: 3000
      targetPort: 3000
```

### Enabling Prometheus Monitoring in Dynatrace

Ensure Prometheus scraping is enabled in the cluster's Kubernetes monitoring settings:

1. Open the cluster's monitoring settings
2. Enable **Monitor Kubernetes namespaces, services, workloads, and pods**
3. Enable **Monitor annotated Prometheus exporters** — the scraped metrics count toward consumption: under DPS as custom metrics, and *"If you have Dynatrace classic licensing, Prometheus metrics in Kubernetes environments are subject to DDU consumption."*

> **Note:** Dynatrace ingests Prometheus Counter, Gauge, Histogram and Summary types. Kpow's glossary also lists *meter* types (for example `topic_urp_total`); Factor House states that these are exposed as gauges: *"All metrics in the glossary marked as a meter are also represented as a gauge in the metrics endpoints."*

> <sub>**Sources:** [Monitor Prometheus metrics on Kubernetes (DT docs)](https://docs.dynatrace.com/classic/observe/kubernetes-monitoring/monitor-prometheus-metrics) — *"For new deployments, and for any setup approaching these limits, we recommend scraping Prometheus with the OpenTelemetry Collector instead."*, *"If you have Dynatrace classic licensing, Prometheus metrics in Kubernetes environments are subject to DDU consumption."*, *"If you have DPS licensing, you can get more information about your environment's custom metric consumption from our licensing documentation."*; [Kubernetes monitoring settings schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-cloud-kubernetes-monitoring); [Prometheus overview (Factor House)](https://docs.factorhouse.io/kpow/integration/prometheus/overview)</sub>

```dql
// Verify Kpow metrics are being ingested
timeseries brokerCount = avg(broker_count), from:-1h
| fieldsAdd avgBrokers = arrayAvg(brokerCount)
```

<a id="querying-kpow-metrics-with-dql"></a>
## 4. Querying Kpow Metrics with DQL

Once Dynatrace scrapes Kpow's Prometheus endpoints, the metrics are available in Grail for DQL queries. Prometheus metrics are queryable using the `timeseries` command.

### Cluster Health Overview

```dql
// Kafka cluster overview: brokers, topics, consumer groups
timeseries brokers = avg(broker_count), from:-1h
| append [
    timeseries topics = avg(topic_count), from:-1h
  ]
| append [
    timeseries groups = avg(group_count), from:-1h
  ]
```

### Consumer Group Lag

```dql
// Consumer group lag over time
// Dynatrace stores a Prometheus _sum series as COUNT (the change between scrapes, not the level):
// compare the result with Kpow's own lag view before you read it as lag (see section 6)
timeseries lag = avg(group_offset_lag_sum), from:-1h, by:{target}
| fieldsAdd avgLag = arrayAvg(lag)
| sort avgLag desc
| limit 10
```

### Consumer Group State

```dql
// Consumer group state — the value is the ordinal of Kafka's ConsumerGroupState:
// 0=UNKNOWN, 1=PREPARING_REBALANCE, 2=COMPLETING_REBALANCE, 3=STABLE, 4=DEAD, 5=EMPTY
timeseries state = max(group_state), from:-1h, by:{target}
| fieldsAdd currentState = arrayLast(arrayRemoveNulls(state))
| fieldsAdd stateLabel = if(currentState == 3, then: "STABLE",
    else: if(currentState == 4, then: "DEAD",
    else: if(currentState == 5, then: "EMPTY",
    else: if(currentState == 1 or currentState == 2, then: "REBALANCING",
    else: if(currentState == 0, then: "UNKNOWN", else: "OTHER")))))
| fields target, currentState, stateLabel
| sort stateLabel asc
```

### Under-Replicated Partitions

```dql
// Under-replicated partitions trend (critical health indicator)
timeseries urp = avg(topic_urp_total), from:-6h
| fieldsAdd avgUrp = arrayAvg(urp)
| filter avgUrp > 0
```

### Broker Production Rate

```dql
// Broker production rate (messages produced per broker)
timeseries delta = avg(broker_end_delta), from:-1h, by:{target}
| fieldsAdd avgDelta = arrayAvg(delta)
| sort avgDelta desc
| limit 10
```

### Kafka Connect Health

```dql
// Kafka Connect: tasks per connector that are not running
// Kpow's glossary does not publish the value mapping for connect_connector_task_state, so use
// the explicit counters instead.
timeseries {
    running = max(connect_connector_task_running_total),
    total = max(connect_connector_task_total)
  }, from:-1h, by:{target}
| fieldsAdd runningNow = arrayLast(arrayRemoveNulls(running)), totalNow = arrayLast(arrayRemoveNulls(total))
| fieldsAdd notRunning = totalNow - runningNow
| fields target, totalNow, runningNow, notRunning
| sort notRunning desc
```

<a id="monitoring-kpow-as-a-kubernetes-workload"></a>
## 5. Monitoring Kpow as a Kubernetes Workload

Beyond the Kafka metrics Kpow exposes, you should also monitor Kpow itself as a Kubernetes workload. Kpow runs as a JVM process, so Dynatrace OneAgent provides:

| Signal | What It Shows |
|--------|---------------|
| **Pod health** | Restarts, OOMKilled events, scheduling issues |
| **CPU/Memory** | Resource consumption of the Kpow process |
| **JVM metrics** | Heap usage, garbage collection, threads |
| **Logs** | Kpow application logs for troubleshooting |

### Kpow Pod Resource Usage

```dql
// Kpow pod CPU usage — the pod is the sum of its containers
timeseries cpuUsage = sum(dt.kubernetes.container.cpu_usage, rollup: avg), from:-1h,
  by:{k8s.namespace.name, k8s.pod.name},
  filter:{k8s.namespace.name == "kpow"}
| fieldsAdd avgCpuMillicores = round(arrayAvg(cpuUsage), decimals: 0)
| fields k8s.namespace.name, k8s.pod.name, avgCpuMillicores
| sort avgCpuMillicores desc
```

```dql
// Kpow pod memory working set — the pod is the sum of its containers
timeseries memUsage = sum(dt.kubernetes.container.memory_working_set, rollup: avg), from:-1h,
  by:{k8s.namespace.name, k8s.pod.name},
  filter:{k8s.namespace.name == "kpow"}
| fieldsAdd avgMemMiB = round(arrayAvg(memUsage) / 1048576, decimals: 0)
| fields k8s.namespace.name, k8s.pod.name, avgMemMiB
| sort avgMemMiB desc
```

### Kpow Application Logs

```dql
// Kpow error logs
fetch logs, from:-1h
| filter k8s.namespace.name == "kpow"
| filter status == "ERROR" or status == "WARN"
| fields timestamp, loglevel, content, k8s.pod.name
| sort timestamp desc
| limit 50
```

### Kpow Pod Restart History

```dql
// Kpow pod restarts and events
fetch events, from:-24h
| filter event.provider == "KUBERNETES_EVENT"
| filter k8s.namespace.name == "kpow"
| dedup event.id, sort:{timestamp desc}
| fields timestamp, dt.kubernetes.event.reason, dt.kubernetes.event.involved_object.name, dt.kubernetes.event.message
| sort timestamp desc
| limit 20
```

<a id="alerting-on-kafka-health"></a>
## 6. Alerting on Kafka Health

Kpow does not provide its own alerting — it delegates to external tools. With Dynatrace ingesting Kpow metrics, you can alert with custom alerts on DQL queries and route the resulting problems with Workflows.

### Recommended Alert Thresholds

| Alert | Metric | Condition | Severity |
|-------|--------|-----------|----------|
| **Consumer lag spike** | `group_offset_lag_sum` | Lag > 10,000 for 5 min | Warning |
| **Consumer lag critical** | `group_offset_lag_sum` | Lag > 100,000 for 5 min | Critical |
| **Consumer group dead** | `group_state` | State == 4 (DEAD) | Critical |
| **Under-replicated partitions** | `topic_urp_total` | URP > 0 for 5 min | Critical |
| **Broker count drop** | `broker_count` | Count < expected | Critical |
| **Connector task failure** | `connect_connector_task_failed_total` | > 0 | Warning |
| **Kpow pod unhealthy** | `dt.kubernetes.container.restarts` | > 3 in an hour | Warning |

The lag thresholds are community starting points; set them from your consumers' normal lag.

> **Check what the metric stores before you rely on the lag thresholds.** Kpow's `group_offset_lag_sum` is a level: *"the actual aggregate lag of the consumer group"*. Dynatrace's Prometheus mapping stores a `_sum` series as a COUNT metric, and for COUNT *"the ingested value does not reflect the actual value, but the difference between measurements"*. On such data the thresholds above measure how much the lag changed between scrapes, not the lag itself, so a high but steady lag may never raise an alert. Compare the chart with Kpow's own lag view first. This was not tested on a live Kpow scrape.

> <sub>**Sources:** [Monitor Prometheus metrics on Kubernetes (DT docs)](https://docs.dynatrace.com/classic/observe/kubernetes-monitoring/monitor-prometheus-metrics) — *"the ingested value does not reflect the actual value, but the difference between measurements"*; [Prometheus overview (Factor House)](https://docs.factorhouse.io/kpow/integration/prometheus/overview) — *"the actual aggregate lag of the consumer group"*</sub>

### Setting Up Custom Alerts

Build each alert as a custom alert on a DQL `timeseries` query over the Kpow metric — for example `timeseries lag = max(group_offset_lag_sum), by:{target}` with a static threshold of 100,000 for the critical lag alert. From SaaS 1.344 custom alerts are created in **Settings**; on earlier versions, in the Anomaly Detection app (K8S-07 § 7 has the detail and source).

### Workflow Integration

Connect these custom alerts to Dynatrace Workflows for automated response:

| Trigger | Action |
|---------|--------|
| Consumer lag > threshold | Notify Slack channel, create Jira ticket |
| Broker count drops | Page on-call, trigger runbook |
| URP > 0 sustained | Alert Kafka admin team |
| Connector task fails | Auto-restart connector via API |

### Agentic triage

For AI-assisted triage on top of these problems, see the AIOPS series.

> **Tip:** See **WFLOW-01** through **WFLOW-09** for comprehensive Dynatrace Workflow configuration patterns.

<a id="combining-with-native-kafka-monitoring"></a>
## 7. Combining with Native Kafka Monitoring

### Dynatrace's Built-in Kafka Support

Dynatrace provides native Kafka monitoring through OneAgent, which automatically detects Kafka broker processes and collects JMX-based metrics.

> **The JMX Kafka metrics come from an Extension Framework 1.0 extension that is reaching end of support.** The JMX monitoring toggle for Kafka under **Settings Classic > Monitored technologies > Supported technologies** is the EF1 extension `dynatrace.jmx.kafka`. Dynatrace: *"As of July 1, 2027, all Extension Framework 1.0 JMX and PMI extensions will be out of support for SaaS Environments."* Its EF2 replacement is **Apache Kafka** (`com.dynatrace.extension.jmx-kafka`) — the Hub extension below. The migration guide: deploy the EF2 extension, then *"disable JMX monitoring for the technology with Monitor the environment toggle."*
>
> <sub>**Sources:** [EF1 JMX and PMI extensions end of support (DT docs)](https://docs.dynatrace.com/latest/ingest/extensions/end-of-support/jmx-pmi-ef1-deprecation) — *"As of July 1, 2027, all Extension Framework 1.0 JMX and PMI extensions will be out of support for SaaS Environments."*; mapping row `dynatrace.jmx.kafka` → *"Apache Kafka ( com.dynatrace.extension.jmx-kafka )"*</sub>

The split below is community practice, not a Dynatrace comparison — check the Kafka extension's Hub page and your OneAgent version for what each covers today.

| Capability | OneAgent (Native) | Kpow |
|------------|-------------------|------|
| Broker process metrics | Yes | No |
| JMX metrics | Yes | No |
| Consumer group lag | Limited | Yes (detailed) |
| Topic offset tracking | No | Yes |
| Kafka Connect monitoring | No | Yes |
| Schema Registry monitoring | No | Yes |
| ksqlDB monitoring | No | Yes |
| Distributed traces | Yes | No |
| Code-level visibility | Yes | No |

### Recommended Combination Strategy

Use both together for comprehensive Kafka observability:

| Layer | Tool | What It Provides |
|-------|------|------------------|
| **Infrastructure** | Dynatrace OneAgent | Broker process health, JVM metrics, host metrics |
| **Application** | Dynatrace OneAgent | Distributed traces through Kafka producers/consumers |
| **Kafka Platform** | Kpow → Dynatrace | Consumer lag, topic throughput, Connect/Schema/ksqlDB |
| **Kubernetes** | Dynatrace Operator | Pod health, resource usage, events for all components |

### Dynatrace Apache Kafka Extension

For environments where Kpow is not available, Dynatrace also offers the **Apache Kafka extension** (`com.dynatrace.extension.jmx-kafka`, Extension Framework 2.0) on Dynatrace Hub. This extension provides:

- Broker-level metrics via JMX
- Topic and partition statistics
- Consumer group metrics
- Pre-built dashboards

Install from: **Dynatrace Hub > Apache Kafka**. Check the Hub listing for its current feature set and requirements.

```dql
// Combine: Kpow consumer lag with OneAgent service traces
// Step 1: Check service-level error rates for Kafka consumers
//
// Field notes — all three fail silently if you get them wrong:
//   span.status_code is the real field (otel.status_code does not exist),
//   its values are lowercase ("error", never "ERROR"),
//   and it is null on successful spans, so derive successes as total - errors.
// Group by dt.service.name: service.name is rare on OneAgent spans.
//
// If this returns nothing, check span.kind before assuming a healthy fleet:
//   fetch spans, from:-1h | summarize c = count(), by:{span.kind}
// A cluster whose Kafka clients are not instrumented emits no "consumer" spans at
// all — which is a coverage gap, not a clean bill of health.
fetch spans, from:-1h
| filter span.kind == "consumer"
| summarize {
    total = count(),
    errors = countIf(span.status_code == "error")
  }, by:{dt.service.name}
| fieldsAdd successes = total - errors
| fieldsAdd errorRate = round(100.0 * errors / total, decimals: 2)
| sort errorRate desc
| limit 10
```

```dql
// Check Kafka broker processes detected by OneAgent
fetch dt.entity.process_group_instance
| filter contains(entity.name, "kafka") or contains(entity.name, "Kafka")
| fields entity.name, tags
| sort entity.name asc
| limit 20

// Smartscape equivalent (dt.entity.* is deprecated but still functional):
//   smartscapeNodes "PROCESS"
//   | filter contains(name, "kafka") or contains(name, "Kafka")
//   | fields name, tags
//   | sort name asc
//   | limit 20
// Caveat: like dt.entity.*, Smartscape returns only entities seen in the query timeframe (use
// the same from: on both) and can report fewer entities than
// the classic entity store; for a pre-migration inventory keep the classic query above.
// Note: on Smartscape, `tags` is a record of tag key -> value (dictionary: "Note that rule-based
// tags do not exist in the new model."). Classic rule-based tags such as dt.owner:... do not appear
// there, so the legacy query and the Smartscape query above do not return the same tags.
```

## Summary

In this notebook, you learned:

- **Kpow architecture** and the Prometheus metrics it exposes for Kafka clusters
- **Kubernetes deployment** of Kpow using the official Helm chart
- **Dynatrace Prometheus scraping** via pod annotations for automatic metric ingestion
- **DQL queries** for consumer lag, group state, under-replicated partitions, and broker production rates
- **Workload monitoring** of the Kpow pod itself (CPU, memory, logs, restarts)
- **Alerting patterns** using custom alerts on DQL queries and Workflows
- **Combining Kpow with native Kafka monitoring** for comprehensive observability

---

## Next Steps

| Next Notebook | Topic |
|---------------|-------|
| **K8S-11: Multi-Tool Coexistence** | Running Dynatrace alongside other monitoring tools |
| **K8S-05: Workload Monitoring** | Deep dive into Kubernetes workload observability |
| **WFLOW-01: Workflow Fundamentals** | Setting up automated alerting workflows |

---

## References

- [Kpow documentation (Factor House)](https://docs.factorhouse.io)
- [Kpow Prometheus integration (Factor House)](https://docs.factorhouse.io/kpow/integration/prometheus/overview)
- [Kpow metrics glossary (Factor House)](https://docs.factorhouse.io/kpow/integration/prometheus/metrics-glossary)
- [Kpow Helm charts (Factor House)](https://charts.factorhouse.io)
- [Monitor Prometheus metrics on K8s (DT docs)](https://docs.dynatrace.com/classic/observe/kubernetes-monitoring/monitor-prometheus-metrics)
- [Confluent Cloud (Kafka) extension (DT docs)](https://docs.dynatrace.com/latest/observe/extensions/confluent-cloud-kafka)
- [ConsumerGroupState.java (Apache Kafka GitHub)](https://github.com/apache/kafka/blob/3.9/clients/src/main/java/org/apache/kafka/common/ConsumerGroupState.java)
- [Apache Kafka extension (Dynatrace Hub)](https://www.dynatrace.com/hub/detail/apache-kafka/)
- [Set up Dynatrace on Kubernetes (DT docs)](https://docs.dynatrace.com/latest/ingest/setup-on-k8s)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
