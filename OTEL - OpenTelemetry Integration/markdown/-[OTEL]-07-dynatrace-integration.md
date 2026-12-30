# OTEL-07: Dynatrace OTLP Integration

> **Series:** OTEL — OpenTelemetry Integration | **Notebook:** 7 of 8 | **Created:** January 2026 | **Last Updated:** 12/30/2026

## Complete Setup for OpenTelemetry with Dynatrace
This notebook provides end-to-end configuration for sending OpenTelemetry data to Dynatrace, including authentication, endpoints, and verification.

---

## Table of Contents

1. [Dynatrace OTLP Endpoints](#dynatrace-otlp-endpoints)
2. [Authentication Setup](#authentication-setup)
3. [Collector Configuration](#collector-configuration)
4. [Direct SDK Export](#direct-sdk-export)
5. [Entity Mapping](#entity-mapping)
6. [Span Attributes for Dynatrace](#span-attributes-for-dynatrace)
7. [OTLP Metric Dimensions](#otlp-metric-dimensions)
8. [Verification](#verification)
9. [Coexistence with OneAgent and DynaKube](#hybrid-with-oneagent)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS or Managed with OTLP enabled |
| **Permissions** | Token creation access |
| **Knowledge** | OTEL-01 through OTEL-06 |
| **Grail read permissions** | To run the DQL cells: `storage:spans:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)) |

### SaaS 1.337: OpenTelemetry-relevant changes

1. **OTel `service.name` in SDv1 service names.** Per the release notes, *"You can now use the OTel service.name attribute to customize the name of SDv1 services."* Smartscape shows `service.name (detected name)`, and the change *"affects the service name in all Smartscape use cases, and the dt.service.name attribute on spans and metrics."* `dt.service.name` is on every span — OneAgent and OTLP alike — so it is the field to group by:
   ```dql
   fetch spans, from:-1h
   | filter isNotNull(dt.service.name)
   | summarize span_count = count(), by:{dt.service.name, dt.smartscape.service}
   ```
2. **OneAgent + OpenTelemetry-injector coexistence matrix** — documented in **K8S-11 § 2a**. Covers double-instrumentation symptoms, init-container ordering, `LD_PRELOAD`/`JAVA_TOOL_OPTIONS` clobber, trace-context conflicts, and a per-namespace decision flow. Read it before planning OTel auto-instrumentation where OneAgent is also deployed.
3. **SDv2 for AWS Lambda (Early Access).** *"It provides a single unified ruleset for both OpenTelemetry and OneAgent instrumentation."* See **CLOUD-04 § Sprint 1.337**.

> <sub>**Sources:** [SaaS 1.337 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337).</sub>

---

<a id="dynatrace-otlp-endpoints"></a>
## 1. Dynatrace OTLP Endpoints
### SaaS Endpoints

Dynatrace supports **OTLP/HTTP only** for native ingest, with binary Protocol Buffers — *"gRPC is not supported. API calls need to use HTTP."* and *"JSON is not supported for Protocol Buffers. Binary format must be used."* Use a Collector to convert gRPC to HTTP.

| Signal | HTTP Endpoint |
|--------|---------------|
| All (base) | `https://{env-id}.live.dynatrace.com/api/v2/otlp` |
| Traces | `https://{env-id}.live.dynatrace.com/api/v2/otlp/v1/traces` |
| Metrics | `https://{env-id}.live.dynatrace.com/api/v2/otlp/v1/metrics` |
| Logs | `https://{env-id}.live.dynatrace.com/api/v2/otlp/v1/logs` |

> **Important:** gRPC is **not supported** for direct Dynatrace ingest. If your SDKs use gRPC, route through a Collector with an `otlp` gRPC receiver and `otlphttp` exporter. See [Transform OTLP gRPC](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector-use-cases/grpc).

### ActiveGate Endpoints

For on-premises or network-restricted environments:

| Signal | Endpoint |
|--------|----------|
| All | `https://{activegate-host}:9999/e/{env-id}/api/v2/otlp` |
| All (containerized Environment ActiveGate) | `https://{activegate-host}/e/{env-id}/api/v2/otlp` |

Port 9999 is the Environment ActiveGate default (adjust it if you changed it). A containerized Environment ActiveGate takes no port; the docs note *"A PVC is required for this setup."*

### Dynatrace Collector Distribution

Dynatrace provides its own **Collector distribution** with verified, production-ready components:

| Aspect | Detail |
|--------|--------|
| Image | `ghcr.io/dynatrace/dynatrace-otel-collector/dynatrace-otel-collector` |
| Features | Pre-configured for Dynatrace, upstream-compatible components |
| Docs | [Dynatrace Collector](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector) |

> **Tip:** Use the Dynatrace Collector distribution for production. Its x86-64 and ARM64 builds *"are supported by the Dynatrace Support team"*. For Core, Contrib and Builder setups Dynatrace gives limited support, and *"This support covers only the components and their versions that are included in the Dynatrace OTel Collector."* Contrib is for test setups: *"Dynatrace recommends using the Contrib distribution only for testing purposes."*
>
> If you need a component the Dynatrace distribution does not ship, the same page lists the OpenTelemetry Collector Builder for building your own Collector — *"When you need to fully customize the Collector instance and only run the components required for your use case."* A Builder setup gets the same limited support, so components outside the Dynatrace distribution are not covered.

> <sub>**Sources:** [Dynatrace OTel Collector (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector) — *"Dynatrace provides limited support for Core, Contrib, and Builder setups."*, [OTLP API (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api) — *"gRPC is not supported. API calls need to use HTTP."*, *"Binary format must be used."*, *"Environment ActiveGates listen by default on port 9999"*, *"A PVC is required for this setup."*</sub>

### Environment ID

Find your environment ID:
1. Log into Dynatrace
2. Look at the URL: `https://abc12345.live.dynatrace.com`
3. `abc12345` is your environment ID

<a id="authentication-setup"></a>
## 2. Authentication Setup
### Create API Token

1. Navigate to **Settings > Access tokens**
2. Click **Generate new token**
3. Name: `otel-ingest-token`
4. Select scopes:

| Scope | Signal | Required |
|-------|--------|----------|
| `openTelemetryTrace.ingest` | Traces | Yes (for traces) |
| `metrics.ingest` | Metrics | Yes (for metrics) |
| `logs.ingest` | Logs | Yes (for logs) |

> **Latest Dynatrace:** these steps create a Classic access token, and Latest Dynatrace no longer creates new ones: *"Platform tokens replace Classic access tokens. You can still use your existing Classic access tokens in Latest Dynatrace, but you can't create new ones there."* On Latest Dynatrace, create a platform token with the `openpipeline:*:ingest` scopes and the `Bearer` scheme (see *Token Type and Auth Scheme* below).
>
> <sub>**Sources:** [Platform tokens (DT docs)](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/platform-tokens) — *"Platform tokens replace Classic access tokens."*</sub>

### Token Format

![Dynatrace API Token Structure](images/dynatrace-token-format.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Part | Description | Length |
|------|-------------|--------|
| Prefix | Token type identifier — `dt0s16` platform token, `dt0c01` classic access token | 6 chars |
| Public portion | Public identifier | 24 chars |
| Secret portion | Treat it like a password | 64 chars |
Parts are separated by dots (.)

| Token type | Authorization header | Scopes |
|------------|----------------------|--------|
| Platform token | `Authorization: Bearer dt0s16.…` | `openpipeline:traces:ingest`, `openpipeline:metrics:ingest`, `openpipeline:logs:ingest` |
| Classic access token | `Authorization: Api-Token dt0c01.…` | `openTelemetryTrace.ingest`, `metrics.ingest`, `logs.ingest` |
For environments where SVG doesn't render
-->

### Header Format

Use the `Api-Token` prefix in the Authorization header:

```
Authorization: Api-Token <your-full-token>
```

### Token Type and Auth Scheme

The `Api-Token` scheme above is for **classic API Tokens** (prefix `dt0c01.*`). **Platform Tokens** (prefix `dt0s16.*`) use `Bearer ${TOKEN}` instead:

```
# Classic API Token
Authorization: Api-Token dt0c01.XXXXXXXX...

# Platform Token (Latest Dynatrace)
Authorization: Bearer dt0s16.XXXXXXXX...
```

A request with the wrong scheme may be rejected with **401 Unauthorized**, even when the token has the correct scopes — a frequent first-deployment failure mode. On Latest Dynatrace, *"Platform tokens replace Classic access tokens"*; a platform token works *"within the bounds of the assigned user permissions"*. For OTLP ingest both token types work, with different scopes: a Platform Token needs `openpipeline:traces:ingest`, `openpipeline:metrics:ingest` and `openpipeline:logs:ingest`; a classic token needs the scopes in the table above.

> <sub>**Sources:** [OTLP API (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api) — *"To authenticate, use a platform token with `Bearer` in the `Authorization` HTTP header."* *"The required scopes are `openpipeline:logs:ingest`, `openpipeline:metrics:ingest`, and `openpipeline:traces:ingest`."*; [API authentication (DT docs)](https://docs.dynatrace.com/latest/reference/api-basics/api-authentication) — `openTelemetryTrace.ingest`: *"Grants permission to ingest OpenTelemetry traces."* *"dt0s16 Platform Token enabling programmatic access to Dynatrace platform services."*; [Platform tokens (DT docs)](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/platform-tokens) — *"Platform tokens replace Classic access tokens"*, *"work within the bounds of the assigned user permissions"*</sub>

<a id="collector-configuration"></a>
## 3. Collector Configuration
### Image Versioning Best Practice

> **Important:** Always pin your OTel Collector image to a specific version. Using `latest` can cause unexpected behavior during upgrades.

```yaml
# Avoid - Non-deterministic deployments
image: otel/opentelemetry-collector-contrib:latest

# Production - the Dynatrace distribution, pinned (see §1 for what Dynatrace Support covers)
# 0.48.0 is the series' validated baseline. Each minor version is supported for
# three months, so pin a currently supported one in production.
image: ghcr.io/dynatrace/dynatrace-otel-collector/dynatrace-otel-collector:0.48.0

# Test setups - Contrib, pinned (Dynatrace recommends Contrib for testing only)
image: otel/opentelemetry-collector-contrib:0.151.0
```

Check the [OpenTelemetry Collector releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) or [Dynatrace Collector releases](https://github.com/Dynatrace/dynatrace-otel-collector/releases) for the current stable version.

### Complete Collector Config for Dynatrace

```yaml
# otel-collector-config.yaml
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
    send_batch_size: 1000
  
  memory_limiter:
    check_interval: 1s
    limit_mib: 800       # Sized for a 1Gi container (Production row below); lower it, or use limit_percentage, for smaller limits
    spike_limit_mib: 200

  # Add service.name when a source sends none. OTel SDKs always send one:
  # unknown_service:<executable> when it is not configured, which insert leaves alone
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

exporters:
  otlphttp/dynatrace:
    endpoint: https://${DT_ENV_ID}.live.dynatrace.com/api/v2/otlp
    headers:
      Authorization: Api-Token ${DT_API_TOKEN}
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

  debug:
    verbosity: detailed

extensions:
  health_check:
    endpoint: 0.0.0.0:13133

service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, transform/service_name, batch]
      exporters: [otlphttp/dynatrace]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resource, transform/service_name, batch]
      exporters: [otlphttp/dynatrace]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, transform/service_name, batch]
      exporters: [otlphttp/dynatrace]
```

Setting `service.name` in each SDK is the real fix; the two processors only gather unnamed telemetry under one name. Leave out `transform/service_name` if you would rather keep the executable name in `unknown_service:<executable>`.

> <sub>**Sources:** [service attribute registry (OpenTelemetry semantic-conventions GitHub)](https://raw.githubusercontent.com/open-telemetry/semantic-conventions/main/model/service/registry.yaml) — *"SDKs MUST fallback to `unknown_service:` concatenated with the process executable name, e.g. `unknown_service:bash`."*</sub>

### Resource Sizing Guide

| Environment | CPU Limit | Memory Limit | Batch Size |
|-------------|-----------|--------------|------------|
| Dev/Test | 200m | 256Mi | 500 |
| Staging | 500m | 512Mi | 1000 |
| Production | 1000m | 1Gi | 2000 |

### Running with Environment Variables

```bash
export DT_ENV_ID="abc12345"
export DT_API_TOKEN="<your-api-token>"

otelcol-contrib --config otel-collector-config.yaml
```

<a id="direct-sdk-export"></a>
## 4. Direct SDK Export
### Python Direct to Dynatrace

```python
import os
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource

# Configuration
DT_ENV_ID = os.environ["DT_ENV_ID"]
DT_API_TOKEN = os.environ["DT_API_TOKEN"]

# Resource with service name
resource = Resource.create({
    "service.name": "my-python-app",
    "service.version": "1.0.0",
    "deployment.environment.name": "production"
})

# Setup tracer
provider = TracerProvider(resource=resource)
exporter = OTLPSpanExporter(
    endpoint=f"https://{DT_ENV_ID}.live.dynatrace.com/api/v2/otlp/v1/traces",
    headers={"Authorization": f"Api-Token {DT_API_TOKEN}"}
)
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)
```

### Java with System Properties

```bash
# Set environment variables first
export DT_ENV_ID="abc12345"
export DT_API_TOKEN="<your-api-token>"

# URL-encode the token for the header (space becomes %20)
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.service.name=my-java-app \
  -Dotel.exporter.otlp.endpoint=https://${DT_ENV_ID}.live.dynatrace.com/api/v2/otlp \
  -Dotel.exporter.otlp.headers="Authorization=Api-Token%20${DT_API_TOKEN}" \
  -jar app.jar
```

### Node.js

```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');
const { resourceFromAttributes } = require('@opentelemetry/resources');  // JS SDK 2.x+: the Resource class is no longer exported

const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    'service.name': 'my-node-app',
  }),
  traceExporter: new OTLPTraceExporter({
    url: `https://${process.env.DT_ENV_ID}.live.dynatrace.com/api/v2/otlp/v1/traces`,
    headers: {
      'Authorization': `Api-Token ${process.env.DT_API_TOKEN}`,
    },
  }),
});

sdk.start();
```

> <sub>**Sources:** [Upgrade to OpenTelemetry JS SDK 2.x (OpenTelemetry GitHub)](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/upgrade-to-2.x.md) — *"The `Resource` class is no longer exported; instead use new utility functions."*</sub>

<a id="entity-mapping"></a>
## 5. Entity Mapping
### How Dynatrace Maps OTel Data

| OTel Resource Attribute | Dynatrace Entity | Notes |
|-------------------------|------------------|-------|
| `service.name` | Service | Names the service; without it OTel SDKs report `unknown_service:<executable>` |
| `service.namespace` | — | Scopes `service.name`; two services may share a name in different namespaces |
| `host.name` | Host | Links to host entity |
| `k8s.namespace.name` | K8s namespace | Links to K8s entities |
| `k8s.pod.name` | K8s pod | Links to the pod |

For the exact attributes Dynatrace uses to map OTLP data to entities, see the enrichment and resource-attribute guidance on the [OTLP API (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api) page — *"make sure your traces have the correct mapping resource attributes set."*

### Essential Resource Attributes

Always set these for proper entity mapping:

```python
resource = Resource.create({
    # Required
    "service.name": "checkout-api",
    
    # Recommended
    "service.version": "1.2.3",
    "service.namespace": "ecommerce",
    "deployment.environment.name": "production",
    
    # For K8s
    "k8s.namespace.name": "checkout",
    "k8s.pod.name": "checkout-api-abc123",
    "k8s.deployment.name": "checkout-api",
})
```

### Organizational Context: `primary_tags.*` Resource Attributes

Resource attributes can also carry **ownership, environment and cost context** as primary Grail tags. Name the attribute `primary_tags.<key>`, and Dynatrace reads it as a primary Grail tag on spans, metrics and logs directly — no entity tag or auto-tagging rule in between. The same convention covers the special fields `dt.security_context` (permissions), `dt.cost.costcenter` and `dt.cost.product` (Cost Allocation).

```bash
OTEL_RESOURCE_ATTRIBUTES="primary_tags.team=bravo,primary_tags.application=payment-processing"
```

- **Only the exact convention counts.** An attribute that does not follow `primary_tags.<key>=<value>` stays a regular attribute on the signal that emitted it and is not propagated across signal types or to Davis events and problems.
- **Set it once, upstream.** With a Collector in front of your services, add or rename the attributes there with a processor instead of changing every service. Where the same key is set in several places, the last writer wins: an OpenPipeline-derived value beats a Collector attribute, which beats an SDK attribute.
- **Classic OTel tagging does not carry over.** Auto-tagging rules and management zones built from resource-attribute entity tags are not evaluated for Grail data. There is no central primary-tag configuration for standalone OpenTelemetry resource attributes yet; Kubernetes workloads can use the Kubernetes-side configuration.
- **Infrastructure context may already be there.** Telemetry that arrives through OneAgent injection or the Dynatrace Operator is enriched with primary Grail fields such as `dt.host_group.id`, `k8s.cluster.name` and `k8s.namespace.name` automatically.

> <sub>**Sources:**</sub>
> - <sub>[Upgrade classic OpenTelemetry tagging to primary Grail tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/migrate/upgrade-from-opentelemetry-tagging-classic) — *"Resource attributes that follow the primary_tags.\* convention are recognized as primary Grail tags directly on spans, metrics, and logs, without needing an entity to carry the context first."*; *"Auto-tagging rules and management zones built from resource-attribute-derived entity tags are not evaluated for Grail data and are not used in any app."*; *"A central primary Grail tag configuration for standalone OpenTelemetry resource attributes isn't available yet."*; *"an OpenPipeline-derived value takes precedence over a Collector-level resource attribute, which takes precedence over an SDK-level resource attribute."*</sub>
> - <sub>[Enrich OpenTelemetry with primary Grail fields and tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-otel) — *"Resource attributes that don't follow this convention remain regular attributes and are available on the emitting signal but aren't automatically propagated across signal types or to Davis events and problems."*</sub>

<a id="span-attributes-for-dynatrace"></a>
## 6. Span Attributes for Dynatrace
### Dynatrace fields you should not set yourself

Fields in the `dt.*` namespace are populated by Dynatrace. `dt.span.type` and `dt.source`, which older material lists as attributes to set, have no row in the semantic dictionary, and `dt.entity.*` fields are `deprecated`. Send standard semantic-convention attributes and let Dynatrace derive its own fields.

> <sub>**Dictionary:** no row for `dt.span.type` or `dt.source`, read 10/02/2026 (control: `dt.openpipeline.source` returned a row).</sub>

### Semantic Conventions Dynatrace Uses

| Convention | Dynatrace Feature |
|------------|-------------------|
| `http.*` | HTTP service detection |
| `db.*` | Database call analysis |
| `messaging.*` | Message queue tracking |
| `rpc.*` | RPC call tracking |

### Example with Rich Attributes

```python
with tracer.start_as_current_span("checkout") as span:
    # Standard semantic conventions
    span.set_attribute("http.request.method", "POST")
    span.set_attribute("url.full", "https://api.example.com/checkout")
    span.set_attribute("http.response.status_code", 200)
    span.set_attribute("http.route", "/checkout")
    
    # Business context
    span.set_attribute("order.id", order_id)
    span.set_attribute("order.total", order_total)
```

### Complex attribute types (SaaS 1.344)

**SaaS 1.344+** (staged tenant rollout from 07/29/2026). Per the release notes, *"Dynatrace now preserves complex attribute values on ingested OTLP spans. Nested key-value list attributes (maps) are now supported, keeping their structure intact."* ([SaaS 1.344 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344))

**Verify the release has reached your tenant before you start exporting nested attributes.** How a pre-1.344 tenant treats a nested attribute is not something to discover from production trace data; send one span from a test service and confirm the structure arrives intact.

**Flat scalar attributes are not superseded.** They remain the right default for anything you filter, group, or alert on — they are cheaper to query and they keep cardinality legible (see **OTEL-04 § 8 — Attribute Guidelines**). A nested structure is opaque to a `by:{...}` clause in the way a flat key is not.

| Attribute shape | Use when | Example |
|-----------------|----------|---------|
| **Flat scalar** | The value is a query dimension — you filter, group, sort, or alert on it | `order.tier = "gold"`, `payment.provider = "stripe"` |
| **Nested array / map** | The structure *is* the payload — you carry it for context and read it on a single span | A validation-error list, a resolved routing table, a request body echo |

Reach for nesting only in the second case. If you find yourself planning to aggregate on something inside a nested attribute, promote that value to its own flat scalar attribute alongside the structure.

<a id="otlp-metric-dimensions"></a>
## 7. OTLP Metric Dimensions

### Advanced OTLP Metric Dimensions

An opt-in setting changes which attributes become metric dimensions. With **Advanced OTLP metric dimensions** on, *"Dynatrace ingests all resource, scope, and data-point attributes as metric dimensions by default, except for attributes on the Deny list: all attributes."* The same page notes that *"dimension keys that were previously normalized are now ingested as-is"*, and that *"Relaxed ingestion limits apply when this feature is enabled."*

It also changes how explicit-bucket histograms are stored: with the setting on they map to a Dynatrace **Histogram**; with it off, to a **Counter**.

Before enabling it, list the dimensions your SLOs, alerts and dashboards filter on (including any `dt.entity.service` filters on OTLP metrics). Afterwards, check that each still exists with the same key and case.

### Scope Attributes as Dimensions

With Advanced OTLP metric dimensions on, *"Meter name and version are always added as dimensions (otel.scope.name and otel.scope.version) for Grail-ingested metrics, regardless of the Add Meter name and version as metric dimensions setting."* With it off, the **Add Meter name and version as metric dimensions** setting applies only to Metrics Classic: the settings schema marks it *(Metrics Classic)*, and *"Settings marked with `(Metrics Classic)` have no effect in Metrics powered by Grail."*

> <sub>**Sources:** [Configure OTLP metrics ingestion (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/configure-otlp-metrics), [About OTLP metrics ingest (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/about-metrics-ingest) — instrument mapping table, [builtin:opentelemetry-metrics schema (DT docs)](https://docs.dynatrace.com/latest/reference/settings-api/schemas/builtin-opentelemetry-metrics).</sub>

### OTLP Auto-Configuration for Kubernetes

Dynatrace Operator (v1.8+) supports **automatic OTLP exporter configuration** for K8s workloads:

| Feature | Details |
|---------|---------|
| **Auto-injection** | Environment variables injected into application pods at startup |
| **Routing** | Traffic routes through in-cluster ActiveGate if available |
| **Control** | Per-pod opt-in/out via `otlp-exporter-configuration.dynatrace.com/inject` annotation |
| **Docs** | [OTLP Auto-Config](https://docs.dynatrace.com/latest/ingest/extend-observability-k8s/otlp-auto-config) |

For more details, see [Configure OTLP Metrics Ingestion](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/configure-otlp-metrics).

> **SaaS 1.348 and ActiveGate 1.349 — breaking change:** the [SaaS 1.348 release notes (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) list it as a platform breaking change, *"OTLP metric dimensions now retain their original types"* (SaaS 1.348 rollout start 10/12/2026, staged tenant rollout), and the [ActiveGate 1.349 release notes (DT docs)](https://docs.dynatrace.com/latest/news/activegate/sprint-349) (rollout from 11/09/2026) carry the same text: *"We have updated OTLP metric ingestion so that dimension values represented as String for Long and Boolean retain their original type. Exact comparisons that rely on the previous behavior might break and need adjustment."* Both give the same remediation: *"Use DQL's toString on Boolean or Integer comparison values used in OTLP metric queries, or set up OpenPipeline rules to convert selected dimensions back to Long or Boolean on ingest."* Check your tenant version as well as the version of the ActiveGates that receive your OTLP metrics before changing comparisons; until the change reaches them, current behavior applies.

```dql
// Verify OTel traces are arriving over OTLP
// dt.openpipeline.source identifies the ingest path; otel.scope.name also appears on OneAgent spans.
fetch spans, from:-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/traces"
| summarize count = count(), by:{service.name, otel.scope.name}
| sort count desc
| limit 20
```

```dql
// Check recent OTel spans (OTLP-ingested)
fetch spans, from:-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/traces"
| fields start_time, service.name, span.name, duration
| sort start_time desc
| limit 30
```

```dql
// View OTel data by instrumentation scope (OTLP-ingested spans)
fetch spans, from:-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/traces"
| summarize count = count(), by:{otel.scope.name}
| sort count desc
| limit 10
```

<a id="verification"></a>
## 8. Verification
### Verify Data in Dynatrace

1. **Services**: open the **Services** app - it lists *"Services instrumented with OneAgent or OpenTelemetry"*
2. **Traces**: open the **Distributed Tracing** app - Filter by service
3. **Metrics**: in a **Notebook** or **Dashboard**, open the **Add** menu and select **Metrics** - Search for custom metric names
4. **Logs**: open the **Logs** app - Filter by trace_id

### Troubleshooting Checklist

| Check | How |
|-------|-----|
| Token scopes | Classic access token: Settings > Access tokens. Platform token: Account Management > My platform tokens |
| Collector logs | The Collector writes its own logs to stderr: `kubectl logs <collector-pod>` on Kubernetes, `journalctl -u <collector-service>` for a Linux service |
| Network connectivity | `curl -v https://{env}.live.dynatrace.com/api/v2/otlp` |
| service.name set | Check resource attributes |

### Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| 401 Unauthorized | Invalid token | Check token, regenerate |
| 403 Forbidden | Missing scope | Add required scopes |
| Service shows as `unknown_service:<executable>` | `service.name` not set in the SDK | Set `OTEL_SERVICE_NAME` or the resource attribute |
| Request rejected over payload format | JSON payload — *"Binary format must be used"* | Send binary protobuf (`OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`) |
| Partial data | Network timeout | Check batch size, retry config |

> <sub>**Sources:**</sub>
> - <sub>[OTLP API (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api) — *"Binary format must be used."*</sub>
> - <sub>[Platform tokens (DT docs)](https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/platform-tokens) — *"The platform token management operations listed below are all performed using the Account Management pages."*</sub>
> - <sub>[Services app (DT docs)](https://docs.dynatrace.com/latest/observe/services/services-app) — *"Services instrumented with OneAgent or OpenTelemetry"*</sub>
> - <sub>[Distributed Tracing app (DT docs)](https://docs.dynatrace.com/latest/observe/distributed-tracing/distributed-tracing-app)</sub>
> - <sub>[Explore data (DT docs)](https://docs.dynatrace.com/latest/observe/dashboards-and-notebooks/explore-data) — *"open the Add menu and select Metrics"*</sub>
> - <sub>[Logs (DT docs)](https://docs.dynatrace.com/latest/observe/logs)</sub>
> - <sub>[Internal telemetry (opentelemetry.io)](https://opentelemetry.io/docs/collector/internal-telemetry/) — *"Logs are emitted to stderr by default"*</sub>
> - <sub>[Install on Linux (opentelemetry.io)](https://opentelemetry.io/docs/collector/install/binary/linux/) — *"To check the log output from the otelcol service, run"* `sudo journalctl -u otelcol`</sub>

<a id="hybrid-with-oneagent"></a>
## 9. Coexistence with OneAgent and DynaKube

In Kubernetes you may have three Dynatrace-adjacent data paths active at once:

- **OneAgent** — host-process auto-instrumentation, deployed by the DynaKube operator.
- **OTel Collector** — your own deployment, scraping Prometheus targets or accepting OTLP from apps.
- **OTLP auto-config** — DynaKube Operator (v1.8+) can inject OTLP exporter env vars into application pods.

These do not conflict on the wire, but they overlap on what telemetry they produce. The decision is **which agent handles which signal**.

![Collector, DynaKube, and OneAgent coexistence](images/07-collector-dynakube-oneagent-coexistence_930x500.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Component | Pod placement | Signals it owns |
|-----------|---------------|-----------------|
| OneAgent (DaemonSet) | One per node | Host metrics where it is installed, process group detection, auto-instrumented traces |
| DynaKube operator | Deployment in dynatrace namespace | Reconciles OneAgent + ActiveGate; injects OTLP env vars (v1.8+) |
| OTel Collector | Deployment in o11y namespace | Prometheus scrape; OTLP receiver from app SDKs; logs (OTLP); host metrics on nodes without OneAgent (`hostmetrics` receiver, run per node); OTLP export to DT |
For environments where SVG does not render
-->

### 9.1. Signal-Routing Decision Table

In community practice, placement tends to follow the table below — confirm it against your own OneAgent coverage before committing to it:

| Signal type | Preferred path | Why |
|-------------|----------------|-----|
| Host CPU / memory / disk / network | OneAgent where installed; OTel-only hosts: Collector `hostmetrics` + the OpenTelemetry Host Monitoring extension | OneAgent collects them automatically. The extension *"automatically generates entities for hosts and their running processes"* from Collector data, so OTel-only hosts get host entities too |
| Process-level metrics, process group detection | OneAgent where installed; otherwise Collector `hostmetrics` + the OpenTelemetry Host Monitoring extension + its OpenPipeline dynamic route | OneAgent detects process groups automatically; the extension generates host and process entities from Collector data |
| Application traces, team already on OpenTelemetry | OTel SDK → Collector → OTLP | A complete path; add OneAgent on workloads that need its runtime-access capabilities (Application Security, Live Debugger, RUM injection) |
| Application traces, no preference, runtime OneAgent supports | OneAgent | Fully managed, automatic instrumentation, no code change |
| Application traces, runtime OneAgent doesn't cover, or custom business spans | OTel SDK → Collector → OTLP | Instrument with OTel; runs alongside OneAgent on the same host |
| Prometheus-exposed metrics from third-party / business apps | OTel Collector `prometheus` receiver → OTLP | Scales horizontally with a Target Allocator; a Dynatrace Prometheus extension (run on a OneAgent host or remotely on an ActiveGate) is the alternative when you want host-context enrichment |
| Custom application metrics | OTel SDK → Collector → OTLP | Same as Prometheus path |
| Logs from OneAgent-instrumented hosts | OneAgent | Auto-detection from log paths |
| Logs from OTel-only apps | OTel SDK → Collector → OTLP | OneAgent does not pick them up without the agent installed |

### 9.2. Entity Model Joining via `metadata.dynatrace.com/*`

Kubernetes context on Collector data is what lets Dynatrace place it. Dynatrace's Collector enrichment configuration adds pod, deployment and cluster details and *"allows Dynatrace to correctly map the provided telemetry data to the appropriate entities within Dynatrace."* Part of that context is the metadata the Dynatrace Operator writes to pods: *"Dynatrace Operator enriches OpenTelemetry data from Kubernetes pods with metadata.dynatrace.com annotations. When these annotations are present, the k8sattributes processor extracts them."*

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    metadata:
      annotations:
        # Standard Prometheus scrape contract (see OTEL-05 §6.2)
        prometheus.io/scrape: "true"
        prometheus.io/port: "8000"

        # metadata.dynatrace.com annotations are written by the Dynatrace Operator's
        # metadata enrichment. Manually added ones "do not provide full enrichment".
```

The Collector extracts them only with explicit `annotations:` rules. The Dynatrace Collector configuration uses these two, plus a `transform` statement that flattens the JSON `metadata.dynatrace.com` annotation:

```yaml
processors:
  k8sattributes:
    extract:
      annotations:
        - from: pod
          key_regex: metadata.dynatrace.com/(.*)
          tag_name: $$1
        - from: pod
          key: metadata.dynatrace.com
          tag_name: metadata.dynatrace.com
  transform:
    metric_statements:
      - context: resource
        statements:
          - merge_maps(attributes, ParseJSON(attributes["metadata.dynatrace.com"]), "upsert") where IsMatch(attributes["metadata.dynatrace.com"], "^\\{")
          - delete_key(attributes, "metadata.dynatrace.com")
```

The result is resource attributes such as `k8s.namespace.label.<key>` and `dt.security_context`, which you can filter on and use for access control. The annotations do not set `service.name`: a `metadata.dynatrace.com/<key>` annotation becomes the attribute `<key>`. Manual pod annotations *"will not enrich Kubernetes metrics, Kubernetes events, or entities"*, so rely on the Operator's metadata enrichment rather than hand-written annotations. The Dynatrace configuration also applies the same statements to traces and logs, and extracts further pod metadata. Use the full example on the k8s-enrich page.

### 9.3. Counter Temporality — `cumulativetodelta`

Prometheus emits **cumulative** counters that only ever increase. Dynatrace requires **delta** temporality — the per-interval change: *"The Dynatrace backend exclusively works with delta values and requires the respective aggregation temporality."* Its instrument mapping gives a cumulative Counter no Dynatrace metric type, so Prometheus counters must be converted before export. The collector's `cumulativetodelta` processor performs the conversion in-pipeline:

```yaml
processors:
  cumulativetodelta:
    max_staleness: 3m
```

For full pipeline shape including this processor see **OTEL-05 §6.5 Full Pipeline**.

> **Gotcha — processors that create sums.** Prometheus is not the only source of sums Dynatrace will not ingest. A processor that builds new sum metrics sets their temporality itself. Two examples from the full Dynatrace Bindplane OTel Collector build (`dynatrace-bindplane-otel-contrib` v1.2.0): `metricstatsprocessor` emits its statistics as **cumulative** sums when the input is a sum, and `metricextractprocessor` with `metric_type: counter_double` or `counter_int` creates sums with **no temporality set**. Cumulative sums are not ingested — *"Cumulative histograms aren't ingested (similarly to cumulative counters)."* What Dynatrace does with an unspecified temporality is not documented, so do not send it.
>
> - After `metricstatsprocessor`, add `cumulativetodelta` (it ships in the Dynatrace OTel Collector as well). It converts only monotonic sums — *"Non-monotonic sums are excluded."* — so check the output for non-monotonic inputs.
> - For `metricextractprocessor`, keep a gauge type (`gauge_double`, the default, or `gauge_int`). `cumulativetodelta` skips any sum whose temporality is not cumulative, so it cannot fix a `counter_*` metric.

### 9.4. Auth Scheme Reminder

OTLP from a Collector uses `Authorization: Api-Token ${TOKEN}` (classic) or `Authorization: Bearer ${TOKEN}` (Platform Token). DynaKube's data-ingest token follows the same rule — match the scheme to the token prefix. See **§2 Authentication Setup → Token Type and Auth Scheme** for the matrix.

### 9.5. Trace Context Propagation

OneAgent and OTel both support W3C Trace Context, so a request that crosses agent boundaries produces a single trace in Dynatrace:

For example, a request that passes from Service A (OneAgent) to Service B (OTel) to Service C (OneAgent) shows its complete path in one Dynatrace trace.

Configure OTel to use W3C propagation explicitly — some SDKs default to other formats:

```python
from opentelemetry.propagate import set_global_textmap
from opentelemetry.propagators.composite import CompositePropagator
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator
from opentelemetry.baggage.propagation import W3CBaggagePropagator

# Same as the Python SDK default (OTEL_PROPAGATORS=tracecontext,baggage)
set_global_textmap(CompositePropagator([
    TraceContextTextMapPropagator(),
    W3CBaggagePropagator()
]))
```

### 9.6. Managing Collector Fleets with Bindplane

Once a team runs more than a handful of OTel Collectors, the work shifts from writing one configuration to keeping many of them consistent. Dynatrace documents **Bindplane** for that job: *"a telemetry pipeline management solution for centralizing collection, transformation, and routing of metrics, logs, and traces into Dynatrace and other destinations"*. It manages collectors remotely over OpAMP, the open protocol for collector management, and it fits the open-foundation model this series follows. The same fleet can *"send data to multiple backends simultaneously, including Dynatrace and Splunk."* Dynatrace announced an agreement to acquire Bindplane on 04/08/2026.

| Question | Where Bindplane fits |
|----------|----------------------|
| Many Collectors drifting apart in configuration | Central fleet management from one control plane |
| Telemetry that must reach Dynatrace **and** another backend | Multi-destination routing from the same Collectors |
| Deployment model | Cloud or self-hosted |

Practical notes:

- **Bindplane does not change the coexistence decisions above.** It manages *Collectors*; the signal-routing table in §9.1 and the Span Sensor vs OTLP rule still decide which component emits which signal.
- **Do not write into `dt.bindplane.*`.** From SaaS 1.346 that namespace is *"reserved exclusively for Bindplane"*. A processing rule that sets those fields should move to a namespace you own.
- **Bindplane is optional.** It helps operate many Collectors; it is not a prerequisite for sending OTel data to Dynatrace. As with any SaaS sprint, rollout to tenants is staged — check the tenant version.
- **Know which Collector Bindplane runs, and what its support covers.** *"Bindplane uses the Dynatrace Bindplane OTel Collector by default, or you can bring your own OpAMP-compatible OTel Collector."* The Dynatrace OTel Collector support statement in §1 covers *"only the components and their versions that are included in the Dynatrace OTel Collector."* The full Dynatrace Bindplane OTel Collector ships components the Dynatrace OTel Collector does not — `metricstatsprocessor` and `metricextractprocessor` from `dynatrace-bindplane-otel-contrib`, for example — and those fall outside that statement.

> <sub>**Sources:**</sub>
> - <sub>[OpenTelemetry Host Monitoring extension (DT docs)](https://docs.dynatrace.com/latest/observe/extensions/opentelemetry-host-monitoring) — *"This extension automatically generates entities for hosts and their running processes"*; Smartscape nodes also need the manual OpenPipeline dynamic route</sub>
> - <sub>[propagate/__init__.py (OpenTelemetry Python GitHub)](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/main/opentelemetry-api/src/opentelemetry/propagate/__init__.py) — *"setting OTEL_PROPAGATORS to tracecontext,baggage (which is the default value)"*; `TraceContextTextMapPropagator` is in `opentelemetry/trace/propagation/tracecontext.py`, `W3CBaggagePropagator` in `opentelemetry/baggage/propagation`</sub>
> - <sub>[k8sattributes processor (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/k8sattributesprocessor)</sub>
> - <sub>[Cumulative to Delta processor (OpenTelemetry Collector Contrib GitHub)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/cumulativetodeltaprocessor) — *"Non-monotonic sums are excluded."*</sub>
> - <sub>[Configure OTLP Metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/configure-otlp-metrics)</sub>
> - <sub>[Dynatrace Operator (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-operator)</sub>
> - <sub>[k8s-enrich (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector-use-cases/k8s-enrich) — *"Dynatrace Operator enriches OpenTelemetry data from Kubernetes pods with metadata.dynatrace.com annotations"*, *"allows Dynatrace to correctly map the provided telemetry data to the appropriate entities within Dynatrace"*; the `annotations:` rules and `merge_maps` statement in §9.2 are from its demo configuration</sub>
> - <sub>[Kubernetes metadata telemetry enrichment (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/metadata-automation/k8s-metadata-telemetry-enrichment) — *"manually added pod annotations do not provide full enrichment"*, *"They will not enrich Kubernetes metrics, Kubernetes events, or entities"*</sub>
> - <sub>[Metadata enrichment overview (DT docs)](https://docs.dynatrace.com/latest/ingest/k8s-guides/metadata-automation/enrichment-overview) — the `dt.security_context` annotation</sub>
> - <sub>[About OTLP metrics ingest (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/about-metrics-ingest) — *"The Dynatrace backend exclusively works with delta values and requires the respective aggregation temporality."*; *"Cumulative histograms aren't ingested (similarly to cumulative counters)."*</sub>
> - <sub>[Bindplane (DT docs)](https://docs.dynatrace.com/latest/ingest/bindplane) — *"Bindplane is a telemetry pipeline management solution for centralizing collection, transformation, and routing of metrics, logs, and traces into Dynatrace and other destinations."*; *"Collectors can send data to multiple backends simultaneously, including Dynatrace and Splunk."*; *"Bindplane uses the Dynatrace Bindplane OTel Collector by default, or you can bring your own OpAMP-compatible OTel Collector."*</sub>
> - <sub>[Dynatrace OTel Collector (DT docs)](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector) — *"This support covers only the components and their versions that are included in the Dynatrace OTel Collector."*</sub>
> - <sub>[Dynatrace OTel Collector manifest (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-otel-collector/blob/main/manifest.yaml)</sub>
> - <sub>[Dynatrace Bindplane OTel Collector manifest v1.2.0 (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-bindplane-otel-collector/blob/v1.2.0/manifests/dynatrace-bindplane-otel-collector/manifest.yaml)</sub>
> - <sub>[metricstatsprocessor v1.2.0 (Dynatrace GitHub)](https://github.com/dynatrace/dynatrace-bindplane-otel-contrib/blob/v1.2.0/processor/metricstatsprocessor/processor.go#L282-L284)</sub>
> - <sub>[metricextractprocessor v1.2.0 (Dynatrace GitHub)](https://github.com/dynatrace/dynatrace-bindplane-otel-contrib/blob/v1.2.0/processor/metricextractprocessor/processor_ottl.go#L110-L111)</sub>
> - <sub>**Code read (10/29/2026):** `metricstatsprocessor/processor.go` L282–284 sets `AggregationTemporalityCumulative` on every sum it emits; `metricextractprocessor/processor_ottl.go` L110–111 creates a sum for `counter_*` types with no temporality call; `cumulativetodeltaprocessor/processor.go` (contrib v0.163.0) skips any sum whose temporality is not cumulative. The Dynatrace Bindplane OTel Collector manifest (v1.2.0) lists both processors; the Dynatrace OTel Collector manifest (v0.59.0) lists neither and does list `cumulativetodeltaprocessor`.</sub>
> - <sub>**Derived:** §9.6 support boundary combines the Dynatrace OTel Collector support statement with the two manifests.</sub>
> - <sub>[Dynatrace to acquire Bindplane (Dynatrace press release, 04/08/2026)](https://www.dynatrace.com/news/press-release/dynatrace-to-acquire-bindplane/) — *"today announced it has signed a definitive agreement to acquire Bindplane"*</sub>
> - <sub>[What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346) — *"The `dt.bindplane.*` namespace is now reserved exclusively for Bindplane."*</sub>
> - <sub>[OpenTelemetry Host Monitoring extension (DT docs)](https://docs.dynatrace.com/latest/observe/extensions/opentelemetry-host-monitoring) — *"This extension automatically generates entities for hosts and their running processes."* and *"To generate Smartscape nodes, set up an OpenPipeline dynamic route."*</sub>
> - <sub>[Prometheus data source (DT docs)](https://docs.dynatrace.com/latest/ingest/extension-data-sources/prometheus) — *"For high-volume Prometheus scraping in Kubernetes, and for new deployments, consider the OpenTelemetry Collector"*</sub>

---

## Summary

In this notebook, you learned:

- Dynatrace OTLP endpoints (HTTP only — gRPC requires Collector)
- Dynatrace OTel Collector distribution for production deployments, what Dynatrace Support covers, and Contrib for test setups
- API token creation with required scopes; classic `Api-Token` vs Platform `Bearer` auth schemes
- Complete Collector configuration
- Direct SDK export configuration
- Entity mapping and resource attributes
- Span attributes that enhance Dynatrace analysis
- OTLP metric dimensions changes and auto-configuration
- Verification and troubleshooting
- Coexistence patterns across OneAgent, DynaKube, and the OTel Collector — signal routing, Kubernetes metadata via `metadata.dynatrace.com` annotations, counter temporality, and processors that create sums Dynatrace will not ingest
- Managing OTel Collector fleets centrally with Bindplane, and the reserved `dt.bindplane.*` namespace

---

## References

- [Dynatrace OpenTelemetry](https://docs.dynatrace.com/latest/ingest/opentelemetry)
- [OTLP API Endpoints](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api)
- [Dynatrace Collector](https://docs.dynatrace.com/latest/ingest/opentelemetry/collector)
- [Configure OTLP Metrics](https://docs.dynatrace.com/latest/ingest/opentelemetry/otlp-api/configure-otlp-metrics)
- [OTLP Auto-Config for K8s](https://docs.dynatrace.com/latest/ingest/extend-observability-k8s/otlp-auto-config)
- [Ensure Success with OTel](https://docs.dynatrace.com/latest/ingest/opentelemetry/troubleshooting)
- [Bindplane](https://docs.dynatrace.com/latest/ingest/bindplane)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
