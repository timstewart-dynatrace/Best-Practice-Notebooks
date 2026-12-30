# OTEL-04: Trace Instrumentation

> **Series:** OTEL — OpenTelemetry Integration | **Notebook:** 4 of 8 | **Created:** January 2026 | **Last Updated:** 12/30/2026

## Instrumenting Applications for Distributed Tracing
Traces provide visibility into request flows across services. This notebook covers automatic and manual instrumentation techniques for popular languages with OpenTelemetry.

---

## Table of Contents

1. [Instrumentation Types](#instrumentation-types)
2. [Auto-Instrumentation](#auto-instrumentation)
3. [Manual Instrumentation](#manual-instrumentation)
4. [Context Propagation](#context-propagation)
5. [Span Attributes and Events](#span-attributes-and-events)
6. [Language-Specific Examples](#language-specific-examples)
7. [Sampling: Head vs. Tail](#sampling-head-vs-tail)
8. [Best Practices](#best-practices)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Knowledge** | OTEL-01 and OTEL-03 |
| **Environment** | Collector deployed and accessible |
| **Language** | Examples in Python, Java, Go, Node.js |
| **Grail read permissions** | To run the DQL cells: `storage:spans:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

<a id="instrumentation-types"></a>
## 1. Instrumentation Types
### Comparison

| Type | Effort | Customization | Coverage |
|------|--------|---------------|----------|
| **Zero-code (auto)** | Minimal | Limited | Framework-level |
| **Manual** | More | Full | Custom business logic |
| **Hybrid** | Medium | Balanced | Best of both |

### When to Use Each

| Scenario | Recommendation |
|----------|----------------|
| Quick start, standard frameworks | Auto-instrumentation |
| Custom business spans | Manual |
| Production with specific needs | Hybrid |
| Serverless / Lambda | SDK with auto-instrumentation |

### Service Mesh: Istio & Envoy

A service mesh emits telemetry without touching application code — the sidecar proxy (Envoy) generates spans for the traffic it routes. This is zero-code instrumentation at the infrastructure layer, complementary to the SDK patterns above.

- **Envoy** can be configured to emit OpenTelemetry traces directly (an OpenTelemetry tracing provider) and ship them via OTLP — point the exporter at your collector or the Dynatrace OTLP endpoint.
- **Istio** wires this mesh-wide: set the mesh's tracing provider to OpenTelemetry and Istio applies the proxy tracing configuration across the mesh.

Mesh spans cover proxy-to-proxy hops; combine them with app-level SDK spans (via W3C trace-context propagation, §4) for an end-to-end trace. See the Dynatrace Istio/Envoy integration docs for the provider configuration.

> <sub>**Sources:** [Istio (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/istio), [Envoy (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/envoy).</sub>

<a id="auto-instrumentation"></a>
## 2. Auto-Instrumentation
### Python Auto-Instrumentation

```bash
# Install
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install

# Run with auto-instrumentation
opentelemetry-instrument \
  --service_name my-python-app \
  --exporter_otlp_endpoint http://collector:4317 \
  python app.py
```

### Java Auto-Instrumentation

```bash
# Download agent
curl -L -o opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar

# Run with agent
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.service.name=my-java-app \
  -Dotel.exporter.otlp.endpoint=http://collector:4318 \
  -jar app.jar
```

> **Port 4318, not 4317.** *"versions 2.0+ of the Java agent and OpenTelemetry Spring Boot starter use http/protobuf as the default protocol, not grpc"*, and OTLP/HTTP listens on 4318. Pointing a 2.x agent at the gRPC port 4317 fails to export. To use gRPC, also set `-Dotel.exporter.otlp.protocol=grpc`.
>
> <sub>**Sources:** [Java agent configuration (opentelemetry.io)](https://opentelemetry.io/docs/zero-code/java/agent/configuration/).</sub>

### Node.js Auto-Instrumentation

```bash
# Install
npm install @opentelemetry/auto-instrumentations-node \
  @opentelemetry/sdk-node \
  @opentelemetry/exporter-trace-otlp-http

# Run with auto-instrumentation
node --require @opentelemetry/auto-instrumentations-node/register app.js
```

```javascript
// Or programmatically (tracing.js)
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');

const sdk = new NodeSDK({
  serviceName: 'my-node-app',
  traceExporter: new OTLPTraceExporter({
    url: 'http://collector:4318/v1/traces',
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

<a id="manual-instrumentation"></a>
## 3. Manual Instrumentation
### Python Manual Tracing

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource

# Setup
resource = Resource.create({"service.name": "my-python-app"})
provider = TracerProvider(resource=resource)
processor = BatchSpanProcessor(OTLPSpanExporter(endpoint="http://collector:4317"))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

# Get tracer
tracer = trace.get_tracer(__name__)

# Create spans
@tracer.start_as_current_span("process_order")
def process_order(order_id):
    span = trace.get_current_span()
    span.set_attribute("order.id", order_id)
    
    with tracer.start_as_current_span("validate_order"):
        # Validation logic
        pass
    
    with tracer.start_as_current_span("charge_payment"):
        # Payment logic
        pass
```

### Java Manual Tracing

```java
import io.opentelemetry.api.GlobalOpenTelemetry;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;

public class OrderService {
    private static final Tracer tracer = GlobalOpenTelemetry.getTracer("order-service");
    
    public void processOrder(String orderId) {
        Span span = tracer.spanBuilder("process_order").startSpan();
        try (Scope scope = span.makeCurrent()) {
            span.setAttribute("order.id", orderId);
            
            validateOrder(orderId);
            chargePayment(orderId);
        } finally {
            span.end();
        }
    }
}
```

### Go Manual Tracing

```go
import (
    "context"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
)

var tracer = otel.Tracer("order-service")

func ProcessOrder(ctx context.Context, orderID string) error {
    ctx, span := tracer.Start(ctx, "process_order")
    defer span.End()
    
    span.SetAttributes(attribute.String("order.id", orderID))
    
    if err := validateOrder(ctx, orderID); err != nil {
        span.RecordError(err)
        return err
    }
    
    return chargePayment(ctx, orderID)
}
```

<a id="context-propagation"></a>
## 4. Context Propagation
### W3C Trace Context

The standard propagation format:

| Header | Example | Description |
|--------|---------|-------------|
| `traceparent` | `00-abc123-def456-01` | Trace ID, span ID, flags |
| `tracestate` | `dt=s:1` | Vendor-specific state |

**`tracestate` is also how the browser session reaches the backend.** Dynatrace's RUM JavaScript injects `traceparent` and `tracestate` on outbound requests, and Dynatrace *"always propagates `dt.rum.session.id` from the RUM JavaScript `tracestate` header to every backend span"*. Same propagation mechanism described above, used for a different join: it is what lets a backend span be attributed to the browser session that caused it, rather than only to its parent span.

On the span side that linkage surfaces as the `frontend.link` record (see **SPANS-04 § SaaS 1.344**). RUM-side configuration of it belongs to the **WEBRUM** series; the GenAI application — reconstructing a multi-turn LLM conversation from spans — is covered in **AIOPS-06 § 1**.

### HTTP Propagation

**Python (requests):**

```python
from opentelemetry.propagate import inject
import requests

def call_downstream():
    headers = {}
    inject(headers)  # Adds traceparent, tracestate
    response = requests.get("http://downstream/api", headers=headers)
```

**Extracting Context:**

```python
from opentelemetry.propagate import extract

@app.route('/api/endpoint')
def endpoint():
    context = extract(request.headers)
    with tracer.start_as_current_span("endpoint", context=context):
        # Request handling
        pass
```

### Messaging Propagation

**Kafka:**

```python
# Producer
from opentelemetry.propagate import inject

headers = []
inject(headers, setter=kafka_header_setter)
producer.send('topic', value=message, headers=headers)

# Consumer
context = extract(record.headers, getter=kafka_header_getter)
with tracer.start_as_current_span("process_message", context=context):
    process(record)
```

> <sub>**Sources:** [Conversation and session tracking (DT docs)](https://docs.dynatrace.com/latest/observe/sample-use-cases/conversation-and-session-tracking) — *"Independently of getSessionId(), Dynatrace always propagates dt.rum.session.id from the RUM JavaScript tracestate header to every backend span."*</sub>

<a id="span-attributes-and-events"></a>
## 5. Span Attributes and Events
### Adding Attributes

```python
with tracer.start_as_current_span("checkout") as span:
    # Business attributes
    span.set_attribute("user.id", user_id)
    span.set_attribute("order.total", order_total)
    span.set_attribute("order.items", len(items))
    
    # Semantic convention attributes (stable HTTP names; http.method / http.status_code are legacy)
    span.set_attribute("http.request.method", "POST")
    span.set_attribute("http.response.status_code", 200)
```

### Adding Events

```python
with tracer.start_as_current_span("payment") as span:
    span.add_event("payment_initiated", {"provider": "stripe"})
    
    result = process_payment()
    
    if result.success:
        span.add_event("payment_completed", {
            "transaction_id": result.transaction_id
        })
    else:
        span.add_event("payment_failed", {
            "error": result.error_message
        })
```

### Recording Errors

```python
from opentelemetry.trace import StatusCode

with tracer.start_as_current_span("operation") as span:
    try:
        result = risky_operation()
    except Exception as e:
        span.record_exception(e)
        span.set_status(StatusCode.ERROR, str(e))
        raise
```

### Querying that status back out of Grail

**The SDK constant and the Grail value are not the same string**, and the mismatch is the single most common reason an error-rate query returns zero on a healthy pipeline:

| Layer | Field | Value |
|---|---|---|
| OTel SDK (Python/Java/Go/JS) | `StatusCode.ERROR` | `ERROR` — uppercase, this is the spec |
| OTel Collector config (`tail_sampling` `status_code` policy) | `status_codes: [ERROR]` | `ERROR` — uppercase, also correct |
| **Grail / DQL** | **`span.status_code`** | **`error`** — **lowercase** |

Two further Grail facts to carry into any DQL you write against span status:

- **`otel.status_code` and `otel.status_message` do not exist.** Neither has a row in `dt.semantic_dictionary.fields`. The real fields are `span.status_code` (`stable`) and `span.status_message` (`experimental` — and null on many failing spans, so do not depend on it for the failure reason).
- **`span.status_code` is null on successful spans.** The dictionary says the field *"is absent if the reported span status is `unset`"*, and `"ok"` is rare — 9,989 spans out of roughly 1,180,000 (under 1%) in a two-hour window on a live tenant, 12/07/2026. So `countIf(span.status_code != "error")` counts almost nothing (a `!=` against null is null, not true). **Derive successes as `total - errors`.** An availability SLO built the other way reads 0% on a perfectly healthy service and reports no error while doing it.

> <sub>**Dictionary:** `span.status_code` (`stable`), read 12/07/2026 — *"This field is absent if the reported span status is `unset`."*</sub>

Settle any such question against the dictionary rather than against a span sample — an empty span result is ambiguous, an empty dictionary result is not:

```dql
fetch dt.semantic_dictionary.fields
| filter startsWith(name, "span.status") or startsWith(name, "otel.status")
| fields name, stability, type
```

<a id="language-specific-examples"></a>
## 6. Language-Specific Examples
### Complete Python Example

```python
# app.py
from flask import Flask, request
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor
from opentelemetry.sdk.resources import Resource

# Setup
resource = Resource.create({"service.name": "checkout-api"})
provider = TracerProvider(resource=resource)
processor = BatchSpanProcessor(
    OTLPSpanExporter(endpoint="http://collector:4318/v1/traces")
)
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

# Auto-instrument
app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)
RequestsInstrumentor().instrument()

tracer = trace.get_tracer(__name__)

@app.route('/checkout', methods=['POST'])
def checkout():
    with tracer.start_as_current_span("process_checkout") as span:
        order = request.json
        span.set_attribute("order.id", order['id'])
        
        # Custom business span
        with tracer.start_as_current_span("validate_inventory"):
            validate_inventory(order['items'])
        
        return {"status": "success"}
```

```dql
// View spans with custom attributes — order.id is an example; use an attribute your code sets
fetch spans, from:-1h
| filter isNotNull(order.id)
| fields start_time, trace.id, span.name, order.id, duration
| sort start_time desc
| limit 20
```

```dql
// Find spans with errors
// The Grail field is span.status_code — NOT otel.status_code, which does not exist
// (no row in dt.semantic_dictionary.fields). Likewise span.status_message, not
// otel.status_message. Values are LOWERCASE in Grail: "error", never "ERROR".
fetch spans, from:-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/traces"   // OTLP-ingested spans only
| filter span.status_code == "error"
| fields start_time, trace.id, span.id, span.name, span.kind, span.status_message
| sort start_time desc
| limit 20
```

<a id="sampling-head-vs-tail"></a>
## 7. Sampling: Head vs. Tail

Sampling discards a portion of traces to control trace volume and cost. *Where* the decision is made changes what you can decide on.

| Approach | Where | Decision basis | Trade-off |
|----------|-------|----------------|-----------|
| **Head sampling** | SDK, at span start | Random / rate-based only — the request outcome isn't known yet | Cheap and simple; keeps/drops blindly, so it can drop the errors and slow traces you most want |
| **Tail sampling** | Collector, after the trace completes | The full trace — status, latency, attributes | Keeps the interesting traces; costs memory/CPU (the collector buffers each trace until it finishes) |

### Head sampling (SDK)

```python
from opentelemetry.sdk.trace.sampling import ParentBasedTraceIdRatio

# Keep 10% of new traces at the root; follow the caller's decision everywhere else
provider = TracerProvider(sampler=ParentBasedTraceIdRatio(0.1))
# or: OTEL_TRACES_SAMPLER=parentbased_traceidratio, OTEL_TRACES_SAMPLER_ARG=0.1
```

Head sampling is consistent across a trace only when every service follows the parent's decision (a `ParentBased` sampler; a bare `TraceIdRatioBased` ignores it), but it cannot prefer errors or slow requests — it does not yet know how the request ends.

### Tail sampling (Collector)

The `tail_sampling` processor buffers each trace until it completes, then applies policies — so you can keep every error and slow trace and probabilistically sample only the healthy remainder:

```yaml
processors:
  tail_sampling:
    decision_wait: 30s          # how long to buffer a trace before deciding
    policies:
      - name: keep-errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: keep-slow
        type: latency
        latency: {threshold_ms: 500}
      - name: sample-the-rest
        type: probabilistic
        probabilistic: {sampling_percentage: 20}
```

Don't add `UNSET` to the error policy: it is the default span status (the OTel spec: *"this will override the default `Span` status, which is `Unset`"*), so a policy matching it keeps almost every trace and the 20% sample rarely applies. The Dynatrace sampling page's example lists `UNSET`; drop it if you want sampling to reduce volume.

Tail sampling is **stateful** — *"All spans for a given trace MUST be received by the same collector instance for effective sampling decisions."* At scale that means two layers of collectors: a `loadbalancing` exporter in front — its default routing key for traces is `traceID` — and the tail-sampling tier behind it (the same two-tier shape OTEL-03 §5 uses for metrics, keyed by trace instead of resource). Never shard one trace across gateways.

### The trap: sampling biases trace-derived metrics

If OpenTelemetry traces are sampled, trace-derived metrics (request counts, error rates) are computed only from the sampled subset — a 20% sampler makes throughput look 5× lower than reality.

Compute service metrics **before** sampling. The `span_metrics` connector (formerly `spanmetrics` — old name kept as a deprecated alias) reads the full, unsampled trace stream and emits RED metrics; `tail_sampling` then thins only the trace stream that gets stored:

```yaml
connectors:
  span_metrics: {aggregation_temporality: "AGGREGATION_TEMPORALITY_DELTA"}  # default is cumulative, which Dynatrace does not ingest
  forward/sampling: {}
service:
  pipelines:
    traces/in:                       # full stream
      receivers: [otlp]
      exporters: [span_metrics, forward/sampling]
    metrics/span_metrics:            # metrics from ALL traces (unbiased)
      receivers: [span_metrics]
      exporters: [otlphttp]
    traces/sampled:                  # only sampled traces are stored
      receivers: [forward/sampling]
      processors: [tail_sampling]
      exporters: [otlphttp]
```

(Representative wiring — see the Dynatrace sampling docs demo for the full pipeline.)

#### Or let Dynatrace extrapolate

If you cannot compute metrics before sampling, Dynatrace has an environment setting for it: `builtin:sampling-aware-metrics-for-otel` (*Metrics are sampling-aware*). *"If enabled, Dynatrace reads the sampling rate from incoming OpenTelemetry traces and uses it to estimate full traffic."* It covers service metrics, metrics extracted through OpenPipeline and the extrapolated views in Distributed Traces.

- **Check that your tenant has it.** The docs page was first published on 12/18/2026 and names no release. On the validation tenant the schema is marked early adopter and is off by default (read 12/28/2026).
- **Expect a step in your charts.** *"Values for affected services may rise noticeably after you turn this on"*, and the change *"applies to newly ingested data only"*. Review alert thresholds and SLOs before you enable it.
- **The sampling rate must be in the trace.** Check whether your spans carry `sampling.threshold` first (**OPIPE-03**); without a rate there is nothing to extrapolate from.
- **It is an estimate.** Metrics computed before sampling count every request, so keep the `span_metrics` pipeline where exact counts matter, and wherever the setting is not available yet.

### Guidance

- **Do not mix sampling modes on one trace.** Combining OTel sampling and OneAgent sampling on the same distributed trace yields inconsistent, partial traces — pick one owner per trace (see OTEL-07 §9 signal routing).
- Sampling is a **cost lever, not a default** — in community practice, teams start by keeping everything, measure ingest, and sample only if trace volume turns out to be the cost driver. OTel trace volume is billed as Traces – Ingest & Process under DPS; only traces from a Full-Stack monitored host, the OneAgent Trace API or containers opted in to Container Application Monitoring draw on an included volume (see OTEL-01 §6 and the FINOPS series).

> <sub>**Sources:**</sub>
> - <sub>[Sampling with the OTel Collector (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector-use-cases/sampling) — `tail_sampling` policies (`status_code`/`latency`/`probabilistic`, `decision_wait`), `span_metrics`-before-sampling to avoid metric bias, and the no-mixed-mode warning; its connector sets `aggregation_temporality: "AGGREGATION_TEMPORALITY_DELTA"`</sub>
> - <sub>[builtin:sampling-aware-metrics-for-otel (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-sampling-aware-metrics-for-otel) — the three quotes under *Or let Dynatrace extrapolate*. **Derived:** no rate in the trace means no extrapolation, from *"reads the sampling rate from incoming OpenTelemetry traces"*</sub>
> - <sub>[Trace API spec (opentelemetry.io)](https://opentelemetry.io/docs/specs/otel/trace/api/) — *"this will override the default `Span` status, which is `Unset`"*</sub>
> - <sub>[spanmetrics connector README (OpenTelemetry Collector Contrib GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/connector/spanmetricsconnector/README.md) — *"`aggregation_temporality` (default: `AGGREGATION_TEMPORALITY_CUMULATIVE`)"*</sub>
> - <sub>[About OTLP metrics ingest (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/about-metrics-ingest) — *"Cumulative histograms aren't ingested (similarly to cumulative counters)."*</sub>
> - <sub>[Tail Sampling Processor (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor) — *"All spans for a given trace MUST be received by the same collector instance for effective sampling decisions."*</sub>
> - <sub>[Load Balancing Exporter (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/loadbalancingexporter) — *"If no `routing_key` is configured, the default routing mechanism is `traceID` for traces"*</sub>
> - <sub>[OpenTelemetry licensing (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/opentelemetry-licensing) — *"OpenTelemetry trace data is charged by ingested volume as Traces – Ingest & Process."*</sub>
> - <sub>[Tracing SDK specification (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-specification/main/specification/trace/sdk.md) — *"The `TraceIdRatioBased` MUST ignore the parent `SampledFlag`. To respect the parent `SampledFlag`, the `TraceIdRatioBased` should be used as a delegate of the `ParentBased` sampler specified below."*</sub>
> - <sub>[opentelemetry-python sampling module (OpenTelemetry GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/main/opentelemetry-sdk/src/opentelemetry/sdk/trace/sampling.py) — *"parentbased_traceidratio - Sampler that respects its parent span's sampling decision, but otherwise samples probabilistically based on rate."*</sub>
> - <sub>[OpenTelemetry troubleshooting (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/troubleshooting) — *"To retain as many end-to-end transactions as possible, use ParentBasedSampler (or equivalent) so the backend follows the frontend agent's sampling decision."*</sub>

<a id="best-practices"></a>
## 8. Best Practices
### Span Naming

| Good | Bad | Why |
|------|-----|-----|
| `HTTP GET /users/{id}` | `HTTP GET /users/123` | Low cardinality |
| `process_order` | `order_abc123` | Descriptive, stable |
| `db.query` | `SELECT * FROM...` | Operation, not data |

### Attribute Guidelines

| Practice | Reason |
|----------|--------|
| Use semantic conventions | Standardization |
| Keep cardinality low | Query performance |
| Don't include PII | Security |
| Add business context | Debugging value |
| Prefer platform-native feature-flag enrichment where available | OneAgent adds OpenFeature SDK support for Java (1.343) and Python (1.347, OpenFeature SDK 0.8.0+) — verify the agent version on the hosts concerned; hand-set flag-variant attributes remain the portable fallback (SPANS-02 § 7a) |

### Performance Tips

| Tip | Impact |
|-----|--------|
| Use batch processor | Reduces network calls |
| Sample appropriately | Reduces volume |
| Limit attribute size | Reduces payload |
| Don't over-instrument | Reduces noise |

---

## Summary

In this notebook, you learned:

- Instrumentation types: auto, manual, hybrid
- Auto-instrumentation for Python, Java, Node.js
- Manual span creation and management
- Context propagation across services
- Adding attributes and events to spans
- Language-specific implementation patterns
- Best practices for effective tracing

---

## References

- [OTel Python](https://opentelemetry.io/docs/languages/python/)
- [OTel Java](https://opentelemetry.io/docs/languages/java/)
- [OTel Go](https://opentelemetry.io/docs/languages/go/)
- [OTel Node.js](https://opentelemetry.io/docs/languages/js/)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
