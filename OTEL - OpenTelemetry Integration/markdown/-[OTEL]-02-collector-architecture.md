# OTEL-02: OpenTelemetry Collector Architecture

> **Series:** OTEL — OpenTelemetry Integration | **Notebook:** 2 of 8 | **Created:** January 2026 | **Last Updated:** 12/14/2026

## Understanding the OTel Collector Pipeline
The OpenTelemetry Collector is the backbone of OTel deployments—a vendor-agnostic service for receiving, processing, and exporting telemetry data. This notebook covers its architecture, components, and configuration.

---

## Table of Contents

1. [Collector Overview](#collector-overview)
2. [Pipeline Architecture](#pipeline-architecture)
3. [Receivers](#receivers)
4. [Processors](#processors)
5. [Exporters](#exporters)
6. [Extensions](#extensions)
7. [Connectors](#connectors)
8. [Configuration Basics](#configuration-basics)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Knowledge** | OTEL-01: OpenTelemetry Fundamentals |
| **Tools** | YAML familiarity for configuration |

<a id="collector-overview"></a>
## 1. Collector Overview

### What is the Collector?

The OpenTelemetry Collector is a standalone service that:

| Function | Description |
|----------|-------------|
| **Receives** | Ingests telemetry from multiple sources |
| **Processes** | Transforms, filters, enriches data |
| **Exports** | Sends to one or more backends |

### Collector Distributions

| Distribution | Use Case | Components |
|--------------|----------|------------|
| **Core** | Minimal, essential only | Basic receivers/exporters |
| **Contrib** | Extended functionality | Many community components |
| **Custom** | Your specific needs | Build with ocb (OTel Collector Builder) |
| **Vendor** | Pre-configured for vendor | Dynatrace, AWS, etc. |

### Why Use a Collector?

| Benefit | Description |
|---------|-------------|
| **Decoupling** | Apps don't need backend-specific SDKs |
| **Processing** | Centralized filtering, sampling, enrichment |
| **Fan-out** | Send to multiple backends |
| **Buffering** | Retry and batching for reliability |
| **Security** | Centralize credentials and auth |

<a id="pipeline-architecture"></a>
## 2. Pipeline Architecture
### Data Flow

![OpenTelemetry Collector Pipeline](images/collector-pipeline.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Stage | Components | Function |
|-------|------------|----------|
| Receivers | OTLP, Jaeger, Prometheus, Zipkin, Filelog | Ingest telemetry |
| Processors | batch, memory_limiter, filter, attributes, k8sattributes | Transform data |
| Exporters | otlphttp, otlp, debug, prometheus | Send to backends |
| Extensions | health_check, pprof, zpages | Operational support |

Data flows: Receivers → Processors → Exporters
Supports traces / metrics / logs pipelines
For environments where SVG doesn't render
-->

### Pipeline Types

| Pipeline | Data Type | Example |
|----------|-----------|----------|
| `traces` | Distributed traces | Request spans |
| `metrics` | Quantitative measurements | CPU usage |
| `logs` | Log records | Application logs |

Each signal type has its own pipeline(s) with separate receivers, processors, and exporters.

<a id="receivers"></a>
## 3. Receivers
Receivers ingest telemetry data from external sources.

### Common Receivers

| Receiver | Protocol | Signals | Use Case |
|----------|----------|---------|----------|
| `otlp` | OTLP (gRPC/HTTP) | Traces, Metrics, Logs | OTel SDKs |
| `jaeger` | Jaeger (gRPC/HTTP) | Traces | Jaeger clients |
| `zipkin` | Zipkin HTTP | Traces | Zipkin clients |
| `prometheus` | Prometheus scrape | Metrics | Prometheus targets |
| `file_log` (`filelog` before contrib v0.149.0) | File tailing | Logs | Log files |
| `host_metrics` (`hostmetrics` before contrib v0.151.0) | Host stats | Metrics | CPU, memory, disk |

> **Component renames are version-dependent.** Several Collector components have been renamed. For the components this series uses, core renamed `otlp` → `otlp_grpc` and `otlphttp` → `otlp_http` in **v0.144.0**; contrib renamed `k8sattributes` → `k8s_attributes` in **v0.146.0**, `filelog` → `file_log` in **v0.149.0**, `hostmetrics` → `host_metrics`, `spanmetrics` → `span_metrics` and `servicegraph` → `service_graph` in **v0.151.0**, `resourcedetection` → `resource_detection` and `loadbalancing` → `load_balancing` in **v0.153.0**, and `cumulativetodelta` → `cumulative_to_delta` in **v0.157.0**. Each component keeps the old name as a deprecated alias (`deprecated_type` in its `metadata.yaml`), so both spellings load on those versions and later. Older Collectors — including Dynatrace Collector builds based on an earlier upstream — know **only** the old names. If one config must run on a mixed fleet, use the old names until every Collector is on the version that renamed each component the config uses (v0.157.0+ covers every rename listed here). For any other component, check its `metadata.yaml`.
>
> <sub>**Sources:** [filelogreceiver metadata.yaml (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/receiver/filelogreceiver/metadata.yaml) — `type: file_log`, `deprecated_type: filelog`; same pattern in `hostmetricsreceiver`, `spanmetricsconnector`, `servicegraphconnector`, `k8sattributesprocessor`, `resourcedetectionprocessor` and `cumulativetodeltaprocessor`. [otlphttpexporter metadata.yaml (OpenTelemetry Collector GitHub)](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/otlphttpexporter/metadata.yaml) — `type: otlp_http`, `deprecated_type: otlphttp`. [otlpexporter metadata.yaml (OpenTelemetry Collector GitHub)](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/otlpexporter/metadata.yaml) — `type: otlp_grpc`, `deprecated_type: otlp`. [loadbalancingexporter metadata.yaml (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/metadata.yaml) — `type: load_balancing`, `deprecated_type: loadbalancing`. Release versions read from the tagged files, 12/02/2026 (`otlp` and `loadbalancing`: 12/07/2026).</sub>

### OTLP Receiver Configuration

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
```

### Prometheus Receiver

```yaml
receivers:
  prometheus:
    config:
      scrape_configs:
        - job_name: 'my-app'
          scrape_interval: 15s
          static_configs:
            - targets: ['app:8080']
```

<a id="processors"></a>
## 4. Processors
Processors transform, filter, or enrich telemetry data.

### Essential Processors

| Processor | Purpose | When to Use |
|-----------|---------|-------------|
| `batch` | Batch data for efficiency | Always |
| `memory_limiter` | Prevent OOM | Always |
| `resourcedetection` | Add resource attributes | K8s, cloud |
| `attributes` | Add/modify attributes | Enrichment |
| `filter` | Drop unwanted data | Cost reduction |
| `transform` | OTTL-based transformations | Complex processing |

### Batch Processor (Critical)

```yaml
processors:
  batch:
    timeout: 10s
    send_batch_size: 1000
    send_batch_max_size: 1500
```

> **Collector core v0.167.0+ (Dynatrace Collector 0.63.0+):** the `batch` processor is deprecated: *"Existing pipelines continue to work and log a migration warning at startup."* Upstream points to exporter-level batching (`sending_queue.batch`) instead, and the Dynatrace batching page configures batching under each `otlp_http` exporter's `sending_queue`. On the versions this series pins, the `batch` processor above remains the working path.
>
> <sub>**Sources:** [batchprocessor README (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/processor/batchprocessor/README.md) — *"The `batch` processor is deprecated for traces, metrics, and logs."*; [Dynatrace OTel Collector CHANGELOG (Dynatrace GitHub)](https://raw.githubusercontent.com/Dynatrace/dynatrace-otel-collector/main/CHANGELOG.md) — 0.63.0: *"This release includes version v0.167.0 of the upstream Collector components."*, *"Deprecate the batch processor for traces, metrics, and logs. Existing pipelines continue to work and log a migration warning at startup."*; [Batch OTLP requests with the OTel Collector (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector-use-cases/batch) — *"we recommend you adjust the batching configuration in all setups similar to what is below"*.</sub>

### Memory Limiter (Critical)

```yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 400
    spike_limit_mib: 100
```

### Attributes Processor

```yaml
processors:
  attributes:
    actions:
      - key: environment
        value: production
        action: upsert
      - key: api.key
        action: delete
```

### Filter Processor

```yaml
processors:
  filter:
    trace_conditions:
      - 'span.attributes["url.path"] == "/health"'   # url.path, not the full URL
```

> **Collector-contrib v0.146.0+:** `trace_conditions`, `metric_conditions` and `log_conditions` replace the older `traces.span` / `logs.log_record` blocks, which upstream marks deprecated: *"They are still supported, but the processor logs a warning at startup when any of them is used."* On an older Collector, use `traces:` → `span:` with the condition `attributes["url.path"] == "/health"`.
>
> <sub>**Sources:** [filterprocessor README (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/processor/filterprocessor/README.md) — *"The following per-signal configuration options are deprecated. They are still supported, but the processor logs a warning at startup when any of them is used. Please migrate to the `*_conditions` options shown below."*; [collector-contrib CHANGELOG (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/CHANGELOG.md) — v0.146.0: *"Introduces three new top-level config fields [metric_conditions, log_conditions, trace_conditions]."*</sub>

### Masking Sensitive Data (redaction / transform)

Telemetry can carry PII — tokens in headers, emails in attributes, user IDs in log bodies. Strip it **in the collector, before egress**, so it never reaches the backend. Two processors do this:

| Processor | Use |
|-----------|-----|
| `redaction` | Straightforward allow/block of attribute values; redacts matching values completely |
| `transform` | OTTL-based; full or **partial** redaction via pattern replacement, per signal |

`redaction` — block values matching a pattern (e.g. a leaked Dynatrace token) and keep a summary of what was scrubbed:

```yaml
processors:
  redaction:
    allow_all_keys: true
    blocked_values:
      - 'dt0[a-z][0-9]{2}\.[A-Za-z0-9]{24}\.[A-Za-z0-9]{64}'   # classic (dt0c01) and platform (dt0s16) token shapes (single quotes: a backslash is literal)
    summary: info
```

`transform` — partial masking of specific attributes across traces, metrics, and logs (separate `trace_statements` / `metric_statements` / `log_statements` blocks):

```yaml
processors:
  transform:
    trace_statements:
      - context: span
        statements:
          - replace_all_patterns(attributes, "value", "[\\w.]+@[\\w.]+", "***@***")   # mask emails (OTTL string: double the backslash)
```

Two rules that bite:

- **Order matters** — place redaction/transform **before** any routing or exporting so downstream steps only ever see sanitized data.
- **Span names are not attributes** in OTLP — masking attribute values does not touch the span name; handle it separately (e.g. a name-rewriting statement / `set_semconv_span_name`).

This is the collector-side complement to OpenPipeline ingest-time masking (OPLOGS / OPIPE): use collector redaction when data must be scrubbed **before it leaves your network**, OpenPipeline masking when it is scrubbed at ingest.

> <sub>**Sources:** [Mask sensitive data with the OTel Collector (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector-use-cases/redact) — `redaction` (`blocked_values`/`allow_all_keys`/`summary`) and `transform` (`replace_all_patterns`, per-signal statements); processor-order and span-name caveats. [API authentication (DT docs)](https://docs.dynatrace.com/docs/dynatrace-api/basics/dynatrace-api-authentication) — *"dt0s16 Platform Token enabling programmatic access to Dynatrace platform services."* **Derived:** the redact page's pattern (`dt0[a-z]0[1-9]…`) does not match the `dt0s16` prefix, so this example widens the prefix to `dt0[a-z][0-9]{2}`; the 24- and 64-character portions follow the token-format table on the authentication page.</sub>

<a id="exporters"></a>
## 5. Exporters
Exporters send processed telemetry to backends.

### Common Exporters

| Exporter | Target | Signals | Notes |
|----------|--------|---------|-------|
| `otlphttp` | OTLP over HTTP | All | Dynatrace, many backends |
| `otlp` | OTLP over gRPC | All | Lower overhead |
| `debug` | Console/logs | All | Development |
| `prometheus` | Prometheus endpoint | Metrics | Pull model |
| `file` | Local files | All | Debugging |

> **Dynatrace OTel Collector:** The `prometheus` and `file` exporters are not in the Dynatrace distribution ([manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/v0.61.0/manifest.yaml), v0.48.0 and v0.61.0). Use them only in a Contrib or custom build; Dynatrace support *"covers only the components and their versions that are included in the Dynatrace OTel Collector."* ([OTel Collector (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector))

### OTLP HTTP Exporter (Dynatrace)

```yaml
exporters:
  otlphttp:
    endpoint: https://{your-env}.live.dynatrace.com/api/v2/otlp
    headers:
      Authorization: Api-Token ${DT_API_TOKEN}
```

### Debug Exporter

```yaml
exporters:
  debug:
    verbosity: detailed
    sampling_initial: 5
    sampling_thereafter: 200
```

### Multiple Exporters (Fan-Out)

```yaml
exporters:
  otlphttp/dynatrace:
    endpoint: https://${DT_ENV_ID}.live.dynatrace.com/api/v2/otlp
    headers:
      Authorization: Api-Token ${DT_API_TOKEN}
  otlphttp/backup:
    endpoint: https://backup-backend.example.com

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/dynatrace, otlphttp/backup]  # Both!
```

<a id="extensions"></a>
## 6. Extensions
Extensions provide operational capabilities for the Collector itself.

### Common Extensions

| Extension | Purpose |
|-----------|----------|
| `health_check` | Liveness/readiness endpoints |
| `pprof` | Go profiling data |
| `zpages` | Debug pages for pipelines |

> **Dynatrace OTel Collector:** The `pprof` extension is not in the Dynatrace distribution ([manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/v0.61.0/manifest.yaml), v0.48.0 and v0.61.0). Use it only in a Contrib or custom build; Dynatrace support *"covers only the components and their versions that are included in the Dynatrace OTel Collector."* ([OTel Collector (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector))

> **Note:** The `memory_ballast` extension was deprecated, then **removed** from the Collector in v0.109.0 ([Collector changelog](https://github.com/open-telemetry/opentelemetry-collector/blob/main/CHANGELOG.md): *"`ballastextension`: Removes the deprecated ballastextension (#10671)"*). Use the `GOMEMLIMIT` environment variable instead (set to ~80% of the container memory limit). See [Collector discussion #9264](https://github.com/open-telemetry/opentelemetry-collector/discussions/9264).

### Configuration

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133
  pprof:
    endpoint: 0.0.0.0:1777
  zpages:
    endpoint: 0.0.0.0:55679

service:
  extensions: [health_check, pprof, zpages]
```

<a id="connectors"></a>
## 7. Connectors
Connectors link pipelines, acting as both exporter and receiver.

### Use Cases

| Connector | Function |
|-----------|----------|
| `span_metrics` (`spanmetrics` before contrib v0.151.0) | Generate metrics from spans |
| `servicegraph` | Build service dependency graph |
| `count` | Count data points |

> **Dynatrace OTel Collector:** The `servicegraph` and `count` connectors are not in the Dynatrace distribution ([manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/v0.61.0/manifest.yaml), v0.48.0 and v0.61.0). Use them only in a Contrib or custom build; Dynatrace support *"covers only the components and their versions that are included in the Dynatrace OTel Collector."* ([OTel Collector (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector))

### Span Metrics Connector

```yaml
connectors:
  span_metrics:
    aggregation_temporality: "AGGREGATION_TEMPORALITY_DELTA"  # default is cumulative, which Dynatrace does not ingest
    dimensions:
      - name: http.request.method
      - name: http.response.status_code
    histogram:
      explicit:
        buckets: [100ms, 500ms, 1s, 5s]

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [span_metrics, otlphttp]
    metrics:
      receivers: [span_metrics]  # Receives from connector
      exporters: [otlphttp]
```

> <sub>**Sources:** [spanmetrics connector README (OpenTelemetry Collector Contrib GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/connector/spanmetricsconnector/README.md) — *"`aggregation_temporality` (default: `AGGREGATION_TEMPORALITY_CUMULATIVE`)"*; [About OTLP metrics ingest (DT docs)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api/about-metrics-ingest) — *"Cumulative histograms aren't ingested (similarly to cumulative counters)."*</sub>

<a id="configuration-basics"></a>
## 8. Configuration Basics
### Minimal Configuration

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 10s

exporters:
  otlphttp:
    endpoint: https://${DT_ENV_ID}.live.dynatrace.com/api/v2/otlp
    headers:
      Authorization: Api-Token ${DT_API_TOKEN}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp]
```

### Configuration Best Practices

| Practice | Reason |
|----------|--------|
| Always use `batch` processor | Efficiency |
| Always use `memory_limiter` | Stability |
| Put `memory_limiter` first | Fail fast |
| Use environment variables for secrets | Security |
| Validate config before deploy | Catch errors early |

## Summary

In this notebook, you learned:

- Collector overview and distributions
- Pipeline architecture: receivers → processors → exporters
- Common receivers (OTLP, Prometheus, Jaeger)
- Essential processors (batch, memory_limiter, filter)
- Exporters for Dynatrace and other backends
- Extensions for operational capabilities
- Connectors for pipeline linking
- Configuration fundamentals

---

## Next Steps

| Next Notebook | Topic |
|---------------|-------|
| **OTEL-03: Collector Deployment** | Deployment patterns |
| **OTEL-04: Trace Instrumentation** | Instrumenting code |

---

## References

- [OTel Collector Documentation](https://opentelemetry.io/docs/collector/)
- [Collector Configuration](https://opentelemetry.io/docs/collector/configuration/)
- [Collector Releases](https://github.com/open-telemetry/opentelemetry-collector-releases)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
