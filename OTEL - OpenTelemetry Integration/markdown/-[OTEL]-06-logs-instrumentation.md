# OTEL-06: Logs Instrumentation

> **Series:** OTEL — OpenTelemetry Integration | **Notebook:** 6 of 8 | **Created:** January 2026 | **Last Updated:** 01/01/2027

## Integrating Logs with OpenTelemetry
OpenTelemetry logs bridge traditional logging with distributed tracing, enabling correlation between log events and traces. This notebook covers log instrumentation, correlation, and best practices.

---

## Table of Contents

1. [OTel Logs Overview](#otel-logs-overview)
2. [Log Bridge Pattern](#log-bridge-pattern)
3. [Log-Trace Correlation](#log-trace-correlation)
4. [Collector Log Processing](#collector-log-processing)
5. [File-Based Log Collection](#file-based-log-collection)
6. [Structured Logging](#structured-logging)
7. [Best Practices](#best-practices)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Knowledge** | OTEL-01 and OTEL-04 |
| **Environment** | Collector with logs pipeline |
| **Grail read permissions** | To run the DQL cells: `storage:logs:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="otel-logs-overview"></a>
## 1. OTel Logs Overview

### Log Data Model

| Field | Description | Example |
|-------|-------------|----------|
| `timestamp` | When event occurred | `2026-01-26T10:00:00Z` |
| `observed_timestamp` | When log was collected | `2026-01-26T10:00:01Z` |
| `severity_number` | Numeric severity (1-24) | `17` (ERROR) |
| `severity_text` | Severity string | `ERROR` |
| `body` | Log message | `Failed to connect` |
| `attributes` | Structured fields | `{"user.id": "123"}` |
| `resource` | Resource attributes | `{"service.name": "api"}` |
| `trace_id` | Associated trace | `abc123...` |
| `span_id` | Associated span | `def456...` |

### Severity Levels

| Number | Level | Use Case |
|--------|-------|----------|
| 1-4 | TRACE | Detailed debugging |
| 5-8 | DEBUG | Development info |
| 9-12 | INFO | Normal operations |
| 13-16 | WARN | Potential issues |
| 17-20 | ERROR | Errors occurred |
| 21-24 | FATAL | Critical failures |

<a id="log-bridge-pattern"></a>
## 2. Log Bridge Pattern
OTel doesn't replace your logging library—it bridges logs to OTel format.

### Python Logging Bridge

```python
import logging
from opentelemetry import _logs
from opentelemetry.sdk._logs import LoggerProvider
from opentelemetry.sdk._logs.export import BatchLogRecordProcessor
from opentelemetry.exporter.otlp.proto.grpc._log_exporter import OTLPLogExporter
from opentelemetry.instrumentation.logging import LoggingInstrumentor

# Setup OTel logs
logger_provider = LoggerProvider()
exporter = OTLPLogExporter(endpoint="http://collector:4317")
logger_provider.add_log_record_processor(BatchLogRecordProcessor(exporter))
_logs.set_logger_provider(logger_provider)

# Bridge to Python logging: attaches a LoggingHandler for the global
# logger provider to the root logger (opentelemetry-instrumentation-logging)
LoggingInstrumentor().instrument()
logging.getLogger().setLevel(logging.INFO)

# Use standard logging - logs go to OTel
logger = logging.getLogger(__name__)
logger.info("Application started")
logger.error("Connection failed", extra={"host": "db.example.com"})
```

> **SDK 1.40.0+:** `LoggingHandler` in `opentelemetry-sdk` is deprecated in favor of the `opentelemetry-instrumentation-logging` package (0.61b0+), whose `LoggingInstrumentor` installs the handler, as above; **SDK 1.46.0 removes `LoggingHandler`**. SDK 1.46.0+ also deprecates the private `_logs` and `_log_exporter` modules imported above in favor of `opentelemetry.logs`, `opentelemetry.sdk.logs` and `log_exporter`; the imports above still work there but are deprecated. On an SDK older than 1.40.0, attach `opentelemetry.sdk._logs.LoggingHandler(logger_provider=logger_provider)` to the root logger instead.

### Java Log4j Bridge

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-log4j-appender-2.17</artifactId>
    <version><!-- current release from Maven Central --></version>
</dependency>
```

```xml
<!-- log4j2.xml -->
<Appenders>
    <OpenTelemetry name="OpenTelemetry" />
</Appenders>
<Loggers>
    <Root level="info">
        <AppenderRef ref="OpenTelemetry" />
    </Root>
</Loggers>
```

The appender *"needs access to an `OpenTelemetry` instance. This must be set programmatically during application startup"*:

```java
OpenTelemetryAppender.install(openTelemetrySdk);
```

> <sub>**Sources:** [log4j-appender-2.17 library README (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-java-instrumentation/main/instrumentation/log4j/log4j-appender-2.17/library/README.md) — *"In order to function, `OpenTelemetryAppender` needs access to an `OpenTelemetry` instance. This must be set programmatically during application startup as follows:"*; [opentelemetry-python CHANGELOG (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/main/CHANGELOG.md) — *"`opentelemetry-sdk`: deprecate `LoggingHandler` in favor of `opentelemetry-instrumentation-logging`"* (Version 1.40.0/0.61b0), *"`opentelemetry-sdk`: remove deprecated `LoggingHandler`"*, *"`opentelemetry-sdk`: deprecate `opentelemetry.sdk._logs` in favor of `opentelemetry.sdk.logs`"*, *"`opentelemetry-api`: deprecate `opentelemetry._logs` in favor of `opentelemetry.logs`"*, *"deprecate the `_log_exporter` module in favor of `log_exporter`"* (Version 1.46.0/0.67b0); [opentelemetry-instrumentation-logging (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python-contrib/main/instrumentation/opentelemetry-instrumentation-logging/src/opentelemetry/instrumentation/logging/__init__.py) — *"automatically instruments Python logging system with an handler to convert log messages into OpenTelemetry logs"*</sub>

<a id="log-trace-correlation"></a>
## 3. Log-Trace Correlation
### Automatic Correlation

When using OTel tracing with the log bridge, trace context is automatically added:

```python
from opentelemetry import trace
import logging

logger = logging.getLogger(__name__)
tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("process_order"):
    # Log automatically gets trace_id and span_id
    logger.info("Processing order", extra={"order_id": "12345"})
```

### Manual Correlation

If not using OTel log bridge:

```python
from opentelemetry import trace

def get_trace_context():
    span = trace.get_current_span()
    ctx = span.get_span_context()
    return {
        "trace_id": format(ctx.trace_id, '032x'),
        "span_id": format(ctx.span_id, '016x')
    }

# Add to log format
ctx = get_trace_context()
logger.info(f"[trace_id={ctx['trace_id']}] Processing order")
```

### Correlation in Dynatrace

When logs include trace_id:
- View logs from trace details
- Jump to trace from log entry
- Filter logs by trace context

```dql
// Find logs with trace correlation
// Some sources write the placeholder "unknown"; exclude it.
fetch logs, from:-1h
| filter isNotNull(trace_id) and trace_id != "unknown"
| fields timestamp, trace_id, span_id, content, loglevel
| sort timestamp desc
| limit 20
```

```dql
// Find logs for a specific trace
// On logs, trace_id is a STRING (on spans, trace.id is a uid). Compare it to a string here;
// to join logs to spans, compare against toString(trace.id).
fetch logs, from:-1h
| filter trace_id == "REPLACE_WITH_TRACE_ID"
| fields timestamp, span_id, content, loglevel
| sort timestamp asc
```

<a id="collector-log-processing"></a>
## 4. Collector Log Processing
### OTLP Log Receiver

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
```

### Log Processing

```yaml
processors:
  # Add resource attributes
  resource:
    attributes:
      - key: environment
        value: production
        action: upsert

  # Parse JSON logs
  transform:
    log_statements:
      - context: log
        statements:
          - merge_maps(attributes, ParseJSON(body), "insert")

  # Filter debug logs
  filter:
    log_conditions:  # collector-contrib v0.146.0+; older: logs: log_record: without the log. prefix
      - 'log.severity_number > 0 and log.severity_number < 9'  # Drop TRACE and DEBUG; keep logs with no severity (0 = UNSPECIFIED)

service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [resource, transform, filter, batch]
      exporters: [otlphttp]
```

`severity_number` 0 means *unspecified*: it is the value on any record whose severity was never parsed, such as a `file_log` line the `severity_parser` in § 5 did not match. `severity_number < 9` alone would drop those records along with TRACE and DEBUG.

> <sub>**Sources:** [logs.proto (OpenTelemetry GitHub)](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/logs/v1/logs.proto) — *"enum SeverityNumber { SEVERITY_NUMBER_UNSPECIFIED = 0;"* (TRACE 1–4, DEBUG 5–8, INFO 9).</sub>

<a id="file-based-log-collection"></a>
## 5. File-Based Log Collection
### File Log Receiver (`file_log`; `filelog` before collector-contrib v0.149.0 — see OTEL-02 §3)

```yaml
receivers:
  file_log:
    include:
      - /var/log/app/*.log
    exclude:
      - /var/log/app/debug.log
    start_at: beginning
    include_file_path: true
    include_file_name: true
    operators:
      # Parse JSON logs
      - type: json_parser
        if: 'body matches "^\\{"'
      
      # Parse timestamp
      - type: time_parser
        parse_from: attributes.timestamp
        layout: '%Y-%m-%dT%H:%M:%S.%LZ'
      
      # Set severity
      - type: severity_parser
        parse_from: attributes.level
        mapping:
          error: error
          warn: warn
          info: info
          debug: debug
```

### Container Logs

```yaml
receivers:
  file_log:
    include:
      - /var/log/containers/*.log
    operators:
      # Parse container log format
      - type: regex_parser
        regex: '^(?P<time>[^ ]+) (?P<stream>stdout|stderr) (?P<logtag>[^ ]*) ?(?P<log>.*)$'
      
      # Extract k8s metadata from filename
      - type: regex_parser
        parse_from: attributes["log.file.name"]
        regex: '^(?P<pod_name>[^_]+)_(?P<namespace>[^_]+)_(?P<container>.+)-(?P<container_id>[^-]+)\.log$'
```

The kubelet names each `/var/log/containers` link `<pod>_<namespace>_<container>-<containerID>.log`, so the last group captures the container ID and `container` holds only the container name.

> <sub>**Sources:** [legacy.go (Kubernetes GitHub)](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/kuberuntime/legacy.go) — `logPath := fmt.Sprintf("%s_%s-%s", podFullName, containerName, containerID)`, [runtime.go (Kubernetes GitHub)](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/container/runtime.go) — `return name + "_" + namespace`.</sub>

<a id="structured-logging"></a>
## 6. Structured Logging
### JSON Logging

```python
import json
import logging

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_obj = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "logger": record.name,
        }
        if hasattr(record, 'extra_fields'):
            log_obj.update(record.extra_fields)
        return json.dumps(log_obj)

# Use JSON formatter
handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)

# Log with extra fields
logger.info("Order processed", extra={"extra_fields": {
    "order_id": "12345",
    "customer_id": "c-789",
    "total": 99.99
}})
```

### structlog

```python
import structlog

structlog.configure(
    processors=[
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ]
)

logger = structlog.get_logger()
logger.info("order_processed", order_id="12345", total=99.99)
```

<a id="best-practices"></a>
## 7. Best Practices
### Log Content

| Do | Don't |
|----|-------|
| Use structured fields | Log PII or secrets |
| Include relevant context | Log at DEBUG in prod |
| Add trace correlation | Use inconsistent levels |
| Log actionable events | Log every detail |

### Performance

| Tip | Why |
|-----|-----|
| Batch log exports | Reduce network calls |
| Filter at source | Reduce volume |
| Use async logging | Don't block requests |
| Set appropriate levels | Control verbosity |

### Log Levels Guide

| Level | When to Use | Example |
|-------|-------------|----------|
| ERROR | Unexpected failures | DB connection failed |
| WARN | Recoverable issues | Retry succeeded |
| INFO | Business events | Order completed |
| DEBUG | Development details | Query parameters |

---

## Summary

In this notebook, you learned:

- OTel logs data model and severity levels
- Log bridge pattern for existing loggers
- Automatic and manual log-trace correlation
- Collector log processing and transformation
- File-based log collection
- Structured logging best practices

---

## References

- [OTel Logs Specification](https://opentelemetry.io/docs/specs/otel/logs/)
- [Filelog Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/filelogreceiver)
- [Dynatrace OTel Log Ingest](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/ingest-logs)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
