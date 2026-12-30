# OTEL-08: Troubleshooting OTel Pipelines

> **Series:** OTEL — OpenTelemetry Integration | **Notebook:** 8 of 8 | **Created:** January 2026 | **Last Updated:** 12/30/2026

## Debugging OpenTelemetry Data Flows
When telemetry data doesn't arrive as expected, systematic troubleshooting is essential. This notebook covers common issues, diagnostic techniques, and resolution steps for OpenTelemetry pipelines.

---

## Table of Contents

1. [Troubleshooting Methodology](#troubleshooting-methodology)
2. [Collector Issues](#collector-issues)
3. [SDK Issues](#sdk-issues)
4. [Connectivity Issues](#connectivity-issues)
5. [Data Quality Issues](#data-quality-issues)
6. [Performance Issues](#performance-issues)
7. [Diagnostic Tools](#diagnostic-tools)
8. [Common Fixes](#common-fixes)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Knowledge** | OTEL-01 through OTEL-07 |
| **Access** | Collector logs, application logs |
| **Grail read permissions** | To run the DQL cells: `storage:spans:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="troubleshooting-methodology"></a>
## 1. Troubleshooting Methodology
### Systematic Approach

1. Identify the symptom.
2. Check component by component: the SDK, then the Collector, then the backend.
3. Verify configuration.
4. Test connectivity.
5. Apply the fix.
6. Verify resolution.

### Symptom Categories

| Symptom | Likely Issue | Start Here |
|---------|--------------|------------|
| No data at all | Connectivity, auth | Section 4 |
| Partial data | Filtering, sampling | Section 5 |
| Delayed data | Performance | Section 6 |
| Wrong data | Configuration | Section 5 |
| Collector crashes | Resources | Section 6 |

<a id="collector-issues"></a>
## 2. Collector Issues
### Collector Won't Start

**Check configuration syntax:**
```bash
# Validate config
otelcol-contrib validate --config=config.yaml
```

**Common configuration errors:**

| Error | Cause | Fix |
|-------|-------|-----|
| `unknown type` | Invalid component name | Check spelling, verify contrib has component |
| `duplicate key` | YAML syntax error | Check indentation |
| `service must have at least one pipeline` | No `service.pipelines` defined | Add service.pipelines |

> <sub>**Sources:** [service/pipelines/config.go (opentelemetry-collector GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/service/pipelines/config.go) — *"service must have at least one pipeline"*.</sub>

### Enable Debug Logging

```yaml
service:
  telemetry:
    logs:
      level: debug
```

### Collector Dropping Data

**Check queue status:** read the Collector's own metrics `otelcol_exporter_queue_size` and `otelcol_exporter_queue_capacity` (the exporter's sending queue, in batches). Its internal metrics endpoint defaults to port 8888:
```bash
curl -s http://127.0.0.1:8888/metrics | grep otelcol_exporter_queue
```

zPages TraceZ (`/debug/tracez`) buckets spans by latency; it does not show queue depth.

**Common causes:**

| Cause | Indicator | Fix |
|-------|-----------|-----|
| Memory pressure | OOM, restarts | Raise the container memory limit, then keep `memory_limiter` below it (see §6) |
| Export failure | Retry logs | Check backend connectivity |
| Queue full | Queue overflow logs | Increase queue size or consumers |

> <sub>**Sources:** [Internal telemetry (opentelemetry.io)](https://opentelemetry.io/docs/collector/internal-telemetry/) — *"Current size of the sending queue, in batches."*, *"Fixed capacity of the sending queue, in batches."*, *"Internal metrics are exposed using a Prometheus interface which defaults to port 8888"*; [zPages extension README (OpenTelemetry GitHub)](https://github.com/open-telemetry/opentelemetry-collector/blob/main/extension/zpagesextension/README.md) — *"The TraceZ route is available to examine and bucketize spans by latency buckets"*.</sub>

<a id="sdk-issues"></a>
## 3. SDK Issues
### No Spans Generated

**Python:**
```python
# Enable SDK debug logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Verify tracer provider is set
from opentelemetry import trace
print(trace.get_tracer_provider())
# Should be the SDK TracerProvider (opentelemetry.sdk.trace.TracerProvider).
# ProxyTracerProvider means no provider was set.
```

**Java:**
```bash
# Enable agent debug
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.javaagent.debug=true \
  -jar app.jar
```

### Common SDK Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| ProxyTracerProvider (no SDK provider) | Provider not set | Call set_tracer_provider() |
| No export | Processor not added | Add BatchSpanProcessor |
| Missing spans | Not in context | Use start_as_current_span |
| Lost context | Async not handled | Use context propagation |

### Async Context in Python

OpenTelemetry Python keeps the current span in a `ContextVar`, and `asyncio` copies the current context into every task it creates. A span started with `start_as_current_span` is therefore already current inside coroutines run with `await`, `asyncio.gather` or `asyncio.create_task` — wrapping `gather` in `context.attach(context.get_current())` changes nothing. If spans are missing parents in async code, look for work that does not run as a task created under the span.

> <sub>**Sources:** [asyncio — Coroutines and Tasks (Python docs)](https://docs.python.org/3/library/asyncio-task.html) — `create_task`: *"The current context copy is created when no context is provided."*; `gather`: *"If any awaitable in aws is a coroutine, it is automatically scheduled as a Task."*; [contextvars_context.py (OpenTelemetry GitHub)](https://github.com/open-telemetry/opentelemetry-python/blob/main/opentelemetry-api/src/opentelemetry/context/contextvars_context.py) — *"An implementation of the RuntimeContext interface which wraps ContextVar under the hood."*</sub>

<a id="connectivity-issues"></a>
## 4. Connectivity Issues
### Test Collector Connectivity

```bash
# Test OTLP endpoint
curl -v http://collector:4318/v1/traces \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{}'

# Test gRPC (with grpcurl)
grpcurl -plaintext collector:4317 list
```

### Test Dynatrace Connectivity

```bash
# Test OTLP endpoint (set DT_API_TOKEN env var first).
# Dynatrace accepts binary protobuf only ("JSON is not supported for Protocol Buffers"),
# so send an empty protobuf body — a valid, empty export request.
curl -v https://${DT_ENV_ID}.live.dynatrace.com/api/v2/otlp/v1/traces \
  -X POST \
  -H "Authorization: Api-Token ${DT_API_TOKEN}" \
  -H "Content-Type: application/x-protobuf" \
  --data-binary ''

# Expected: a 2xx status. 401 = token or auth scheme (Api-Token vs Bearer); 403 = missing scope.
```

### Common Connectivity Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `connection refused` | Wrong port/host | Verify endpoint |
| `401 Unauthorized` | Invalid token, or wrong scheme (`Api-Token` for classic tokens, `Bearer` for platform tokens) | Check token and scheme |
| `403 Forbidden` | Missing scope | Add required scope to token |
| `certificate error` | TLS issue | Check certs, disable verify for test |
| `timeout` | Network/firewall | Check firewall rules |

### Proxy Issues

```yaml
# Collector proxy configuration
exporters:
  otlphttp:
    endpoint: https://tenant.live.dynatrace.com/api/v2/otlp
    proxy_url: http://proxy.example.com:8080
```

```bash
# Or via environment
export HTTPS_PROXY=http://proxy.example.com:8080
```

<a id="data-quality-issues"></a>
## 5. Data Quality Issues
### Missing Attributes

**Debug exporter to see data:**
```yaml
exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    traces:
      exporters: [debug, otlphttp]
```

### service.name Missing

When no `service.name` is configured, OpenTelemetry SDKs send `unknown_service:<executable>` (for example `unknown_service:java`), or plain `unknown_service` if the executable name is not available. Its spans land under a meaningless service. Set the name in the SDK (`OTEL_SERVICE_NAME`).

A Collector fallback needs two processors. `insert` adds the attribute only when it is absent, so it covers sources that send no `service.name` at all; it never fires for SDK data, because the placeholder is already there. A `transform` rewrites the placeholder:

```yaml
processors:
  # Only for sources that send no service.name
  resource:
    attributes:
      - key: service.name
        value: "unknown-service"
        action: insert

  # Replace the placeholder SDKs send when no name is set
  transform/service_name:
    error_mode: ignore
    trace_statements: &service_name
      - context: resource
        statements:
          - set(attributes["service.name"], "unknown-service") where IsMatch(attributes["service.name"], "^unknown_service")
    metric_statements: *service_name
    log_statements: *service_name
```

List both in every pipeline, `resource` first. The rewrite drops the executable name, so leave the `transform` out if that name helps you find the unconfigured service.

> <sub>**Sources:** [service attribute registry (OpenTelemetry semantic-conventions GitHub)](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/service/registry.yaml) — *"SDKs MUST fallback to `unknown_service:` concatenated with the process executable name, e.g. `unknown_service:bash`."*; [attributes processor README (OpenTelemetry Collector Contrib GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/processor/attributesprocessor/README.md) — *"Inserts a new attribute in input data where the key does not already exist."*</sub>

### Wrong Timestamps in File Logs

OTLP timestamps are Unix-epoch nanoseconds and carry no time zone, so the Collector's own `TZ` does not affect OTLP data. Time-zone errors appear when a receiver **parses** a timestamp written without a zone, for example a `file_log` time parser reading local times. Set the parser's location there, rather than changing the container's `TZ`.

### Data Being Filtered

Check filter processor configuration:
```yaml
processors:
  filter:
    trace_conditions:  # collector-contrib v0.146.0+ (older: traces: span:)
      # This filters OUT matching spans
      - 'span.attributes["url.path"] == "/health"'
```

<a id="performance-issues"></a>
## 6. Performance Issues
### Collector Memory Issues

**Symptoms:**
- OOMKilled restarts
- Slow processing
- Data drops

**Fixes:** `memory_limiter` is a guard, *"not a replacement for properly sizing and configuring the collector."* Raising its limit without raising the container's memory limit lets the Collector grow closer to the OOM kill. Raise the container memory limit first, keep the limiter's hard limit below it (for containers, the processor's README recommends `limit_percentage`), and set `GOMEMLIMIT` to *"80% of the hard memory limit of your collector."*

```yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1500      # Below the container memory limit (or use limit_percentage)
    spike_limit_mib: 500 # Allow spikes

  batch:
    timeout: 5s           # Faster flush
    send_batch_size: 500  # Smaller batches
```

### High Latency

**Causes and fixes:**

| Cause | Indicator | Fix |
|-------|-----------|-----|
| Large batches | Delayed export | Reduce batch size |
| Slow export | Backend latency | Increase parallelism |
| Too many processors | Processing time | Remove unnecessary processors |

```yaml
exporters:
  otlphttp:
    sending_queue:
      num_consumers: 10  # More parallel exports
```

### SDK Overhead

```python
# Use sampling to reduce volume
from opentelemetry.sdk.trace.sampling import ParentBasedTraceIdRatio

provider = TracerProvider(
    sampler=ParentBasedTraceIdRatio(0.1),  # 10% of new traces; follows the parent's decision
    resource=resource
)
```

> <sub>**Sources:** [memory_limiter processor README (OpenTelemetry GitHub)](https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/memorylimiterprocessor/README.md) — *"it is not a replacement for properly sizing and configuring the collector."*; *"`GOMEMLIMIT` should be set to 80% of the hard memory limit of your collector."*; *"For containerized environments or other similar environments that support setting memory restrictions on the Collector, `limit_percentage` should generally be used"*. **Derived:** raising `limit_mib` without the container limit moves the limiter's ceiling toward the kill threshold.</sub>

<a id="diagnostic-tools"></a>
## 7. Diagnostic Tools
### Collector zpages

```yaml
extensions:
  zpages:
    endpoint: 0.0.0.0:55679

service:
  extensions: [zpages]
```

Access:
- `http://collector:55679/debug/servicez` - Service info
- `http://collector:55679/debug/pipelinez` - Pipeline status
- `http://collector:55679/debug/extensionz` - Extensions
- `http://collector:55679/debug/tracez` - Trace samples

### Health Check

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133
```

```bash
curl http://collector:13133/
# {"status":"Server available"}
```

### pprof Profiling

> **Dynatrace OTel Collector:** The `pprof` extension is not in the Dynatrace distribution ([manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/v0.61.0/manifest.yaml), v0.48.0 and v0.61.0). Use it only in a Contrib or custom build; Dynatrace support *"covers only the components and their versions that are included in the Dynatrace OTel Collector."* ([OTel Collector (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector))

```yaml
extensions:
  pprof:
    endpoint: 0.0.0.0:1777
```

```bash
go tool pprof http://collector:1777/debug/pprof/heap
```

```dql
// Check OTel data arrival (OTLP-ingested spans, 5-minute buckets)
fetch spans, from:-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/traces"
| summarize count = count(), by:{time_bucket = bin(start_time, 5m)}
| sort time_bucket asc
```

```dql
// Find OTLP-ingested spans with no usable service.name.
// Restrict to OTLP: OneAgent spans rarely carry service.name (1,739 of 303,492 in an hour on
// 10/02/2026 — they use dt.service.name), so an unrestricted isNull(service.name) lists
// nearly every OneAgent span as a false positive.
fetch spans, from:-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/traces"
| filter isNull(service.name) or service.name == "" or startsWith(service.name, "unknown_service")
    or service.name == "unknown-service" // the Collector fallback value from section 5
| summarize count = count(), by:{otel.scope.name}
| sort count desc
```

<a id="common-fixes"></a>
## 8. Common Fixes
### Quick Reference

| Problem | Fix |
|---------|-----|
| No data at all | Check endpoint, auth token, network |
| No service entity, or `unknown_service:<executable>` | Set `service.name` in the SDK; Collector fallback in § 5 |
| Collector OOM | Raise the container memory limit, keep memory_limiter below it, reduce batch size |
| High cardinality | Remove dynamic attributes |
| Context lost | Use context propagation in async |
| Wrong time (file logs) | Set the location on the file_log time parser, not the container TZ (§ 5) |
| SSL errors | Check certs, add CA |

### Collector Config Template

A production-ready template:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1500
    spike_limit_mib: 500
  batch:
    timeout: 10s
    send_batch_size: 1000
  resource:
    attributes:
      - key: service.name
        value: "unknown-service"
        action: insert   # sources that send no service.name
  # Replace the placeholder SDKs send when no name is set
  transform/service_name:
    error_mode: ignore
    trace_statements: &service_name
      - context: resource
        statements:
          - set(attributes["service.name"], "unknown-service") where IsMatch(attributes["service.name"], "^unknown_service")
    metric_statements: *service_name
    log_statements: *service_name

exporters:
  otlphttp:
    endpoint: https://${DT_ENV}.live.dynatrace.com/api/v2/otlp
    headers:
      Authorization: Api-Token ${DT_TOKEN}
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s

extensions:
  health_check:
    endpoint: 0.0.0.0:13133   # the default, localhost:13133, is unreachable from probes and other pods
  zpages:
    endpoint: 0.0.0.0:55679   # the default is localhost:55679

service:
  extensions: [health_check, zpages]
  telemetry:
    logs:
      level: info
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, transform/service_name, batch]
      exporters: [otlphttp]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resource, transform/service_name, batch]
      exporters: [otlphttp]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, transform/service_name, batch]
      exporters: [otlphttp]
```

---

## Summary

In this notebook, you learned:

- Systematic troubleshooting methodology
- Collector debugging and configuration validation
- SDK issue diagnosis and async context handling
- Connectivity testing and common errors
- Data quality issue resolution
- Performance tuning for memory and latency
- Diagnostic tools: zpages, health check, pprof
- Quick fixes for common problems

---

## References

- [Collector Troubleshooting](https://opentelemetry.io/docs/collector/troubleshooting/)
- [Python instrumentation (opentelemetry.io)](https://opentelemetry.io/docs/languages/python/)
- [Dynatrace OTel Troubleshooting](https://docs.dynatrace.com/latest/ingest/opentelemetry/troubleshooting)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
