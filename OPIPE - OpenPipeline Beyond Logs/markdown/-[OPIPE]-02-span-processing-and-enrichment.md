# OPIPE-02: Span Processing & Enrichment

> **Series:** OPIPE — OpenPipeline Beyond Logs | **Notebook:** 2 of 7 | **Created:** March 2026 | **Last Updated:** 12/23/2026

## Filtering, Enriching, and Routing Distributed Traces at Ingestion

Span data from distributed tracing can be high-volume and noisy. Health check probes, readiness endpoints, and internal synthetic calls generate spans that consume storage but rarely provide troubleshooting value. OpenPipeline's **Spans scope** lets you filter, enrich, and route trace data before it reaches Grail — reducing cost and improving signal-to-noise ratio.

This notebook covers the span-specific capabilities of OpenPipeline. For general pipeline architecture, see **OPIPE-01: OpenPipeline as a Multi-Scope Platform**. For querying spans after processing, see **SPANS-01: Fundamentals**.

---

## Table of Contents

1. [Understanding Span Data in OpenPipeline](#understanding-span-data)
2. [Span Filtering: Dropping Noise at Ingestion](#span-filtering)
3. [Span Attribute Enrichment](#span-attribute-enrichment)
4. [Span-to-Event Extraction](#span-generation)
5. [Routing Spans to Dedicated Buckets](#routing-spans)
6. [Monitoring Your Span Pipeline](#monitoring-span-pipeline)
7. [Summary](#summary)
8. [Next Steps](#next-steps)
9. [References](#references)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Dynatrace Environment** | SaaS with Grail and distributed tracing enabled |
| **Permissions** | `storage:buckets:read` (required in addition to a table permission), `storage:spans:read`, `storage:metrics:read` (self-monitoring metrics, §6); `settings:objects:write` on `builtin:openpipeline.spans.pipelines` (OpenPipeline configuration is stored as Settings objects). Routing changes need write on `builtin:openpipeline.spans.routing`, which covers every route in the scope (routing has no owner-based sharing). |
| **Data** | At least 1 hour of span data from instrumented services |
| **Recommended** | **OPIPE-01** (multi-scope architecture) and **SPANS-01** (span fundamentals) |

<a id="understanding-span-data"></a>
## 1. Understanding Span Data in OpenPipeline

Before configuring span processing, you need to understand what fields are available for routing and filtering decisions.

### Key Span Fields for Pipeline Configuration

| Field | Description | Pipeline Use |
|-------|-------------|-------------|
| `span.kind` | `server`, `client`, `internal`, `producer`, `consumer`, `link` | Route by span type |
| `service.name` | Logical service name set by the OpenTelemetry SDK — present on OTel spans, rare on OneAgent spans | Route OTel spans by service |
| `dt.service.name` | Dynatrace service name from service detection, *"equal to the Smartscape service node name"* — present on every span | Group and filter by service in DQL |
| `span.name` | The operation name (e.g., `GET /health`) | Filter noise |
| `http.route` | The HTTP route pattern | Filter health checks |
| `http.request.method` | HTTP method (GET, POST, etc.) | Filter by method |
| `http.response.status_code` | HTTP response code | Filter or extract metrics |
| `db.system` | Database type (mysql, postgresql, redis) | Route DB spans |
| `k8s.namespace.name` | Kubernetes namespace | Route by environment |
| `dt.smartscape.service` | Dynatrace service ID (`stable`; `dt.entity.service` is `deprecated` in the semantic dictionary) | Route by service entity |

> **Which service field?** On the validation tenant (12/07/2026, one hour), `dt.service.name` was set on all 614,397 spans, while `service.name` was set on every OpenTelemetry span but on only about 1% of OneAgent spans (3,574 of 331,180). A query grouped by `service.name` puts almost every OneAgent span in one null row, so the DQL cells in this series use `dt.service.name`. For a pipeline matcher, check in the pipeline's sample-data preview that the field you match on is present on the records at that point.

> <sub>**Dictionary:** `service.name` (`stable`), `dt.service.name` (`stable`), `dt.smartscape.service` (`stable`), `dt.entity.service` (`deprecated`), read 10/02/2026; `span.kind` (`stable`, supported values `client`, `consumer`, `internal`, `link`, `producer`, `server`), read 12/23/2026.</sub>

### Discovering Your Span Landscape

```dql
// Span volume by kind and service (top 20)
fetch spans, from:-1h
| summarize span_count = count(), by:{span.kind, dt.service.name}
| sort span_count desc
| limit 20
```

```dql
// Top span operations by volume (candidates for filtering)
fetch spans, from:-1h
| summarize span_count = count(), by:{span.name, dt.service.name}
| sort span_count desc
| limit 20
```

<a id="span-filtering"></a>
## 2. Span Filtering: Dropping Noise at Ingestion

Span filtering is usually the highest-impact optimization in the spans scope. In community practice, health checks, probes, scrapes and preflight requests are a large share of span volume in many environments — measure your own share with the query below before writing drop rules.

### Common Noise Patterns to Drop

| Pattern | Filter Condition | Rationale |
|---------|-----------------|----------|
| Health check probes | `url.path` matches `"*health*"`, `"/ready*"` or `"/livez*"`; `span.name` matches `"grpc.health.v1.Health/*"` | Kubernetes liveness/readiness probes and gRPC health checks |
| Synthetic monitoring | `span.name` matches `"*synthetic*"` | Internal synthetic test traffic |
| Internal heartbeats | `span.kind == "internal"` AND `span.name` matches `"*heartbeat*"` | Framework-generated heartbeats |
| Metrics scraping | `http.route` matches `"/metrics"` or `"/actuator/prometheus"` | Prometheus scrape endpoints |
| OPTIONS preflight | `http.request.method == "OPTIONS"` | CORS preflight requests |

> **Match on the path, not the span name.** HTTP span names often carry only the method (`GET`), with the path in `url.path` / `http.route`, so a `span.name` pattern such as `"GET /health*"` can match nothing. On the validation tenant (10/15/2026, 1 h), 30% of HTTP server spans were named by method alone, and `GET /health*` / `GET /ready*` on `span.name` matched 0 spans while 2,505 health-check spans existed (`/_healthz` paths and `grpc.health.v1.Health/Check`).
>
> <sub>**Dictionary:** `url.path` (`stable`), read 10/15/2026.</sub>

### Measuring the Impact

Before configuring drop rules, quantify how much volume each noise pattern represents:

```dql
// Quantify noise: health checks, synthetic, and OPTIONS requests
fetch spans, from:-1h
| summarize total = count(),
    health_checks = countIf(matchesValue(url.path, {"*health*", "/ready*", "/livez*"}) or matchesValue(span.name, "grpc.health.v1.Health/*")),
    metrics_scrapes = countIf(matchesValue(url.path, {"/metrics*", "/actuator/*"})),
    options_preflight = countIf(http.request.method == "OPTIONS")
| fieldsAdd noise_total = health_checks + metrics_scrapes + options_preflight
| fieldsAdd noise_pct = round(toDouble(noise_total) / toDouble(total) * 100, decimals: 1)
```

```dql
// Detail: Top 10 span names that look like noise (short-lived, high-frequency)
fetch spans, from:-1h
| summarize {span_count = count(), avg_duration = avg(duration)}, by:{span.name}
| sort span_count desc
| limit 10
| fieldsAdd avg_duration_ms = round(avg_duration / 1ms, decimals: 2)
```

<a id="span-attribute-enrichment"></a>
## 3. Span Attribute Enrichment

Enrichment adds fields to spans at ingestion that would be expensive or impossible to add at query time. Common enrichment patterns:

### Business Context Enrichment

Add business-meaningful attributes based on technical fields:

| Condition | Enrichment Field | Value | Purpose |
|-----------|-----------------|-------|--------|
| `dt.service.name` starts with `"checkout"` | `business.domain` | `"commerce"` | Business domain tagging |
| `matchesValue(k8s.namespace.name, {"prod", "prod-*"})` — list your exact production namespaces; `"*prod*"` and `"*-prod"` also match `non-prod` and `pre-prod` | `environment` | `"production"` | Environment classification |
| `http.response.status_code` >= 500 | `incident.severity` | `"high"` | Severity pre-classification |
| `db.system` is not null | `span.category` | `"database"` | Span categorization |

### Security Context Enrichment

Add `dt.security_context` based on service ownership (see **OPIPE-01** and **ORGNZ-06** for details):

| Condition | `dt.security_context` Value |
|-----------|----------------------------|
| `k8s.namespace.name` matches `"team-alpha-*"` | `"team-alpha"` |
| `dt.service.name` matches `"payment-*"` | `"payment-team"` |
| `db.system` is not null | `"database-team"` |

### Verifying Enrichment

```dql
// Check which spans have security context enrichment
fetch spans, from:-1h
| summarize {total = count(), with_security_context = countIf(isNotNull(dt.security_context))},
    by:{dt.service.name}
| fieldsAdd coverage_pct = round(toDouble(with_security_context) / toDouble(total) * 100, decimals: 1)
| sort total desc
| limit 15
```

<a id="span-generation"></a>
## 4. Span-to-Event Extraction

OpenPipeline can extract **business events** and **SDLC events** (Data extraction stage) or **Davis events** (Alerts stage, called the Davis stage before SaaS 1.351) from span data at ingestion. It does not generate log records from spans. This is useful for:

- **Error alerting**: Extract a Davis event when a span has `http.response.status_code >= 500`, sending it to root cause analysis without querying spans directly
- **Audit trail**: Extract a business event for every span that touches a sensitive service
- **SLO tracking**: Extract business events from spans that represent key user transactions

> <sub>**Sources:** [Data extraction stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/data-extraction) — *"In the Data extraction stage, you can extract new records from incoming records that match a condition and re-ingest them as a different data type into another pipeline."*; [Davis stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/davis-stage) — *"In the Davis stage, you can extract Davis events from incoming records that match a condition and send them to root cause analysis."*; [What's new in SaaS 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-351) — *"The Davis stage is now called Alerts stage"*.</sub>

### Generation vs. Metric Extraction

| Feature | Span-to-Event Extraction | Metric Extraction from Spans |
|---------|-------------------------|-----------------------------|
| Output | Individual event records | Aggregated metric data points |
| Use case | Alerting, audit trails | Dashboards, SLOs, trend analysis |
| Volume | 1 event per matching span | 1 data point per aggregation interval |
| Cost | Higher (more records) | Lower (aggregated) |

Metric extraction from spans is covered in detail in **OPIPE-03: Sampling-Aware Metrics**.

```dql
// Identify error spans that could trigger event generation
fetch spans, from:-1h
| filter http.response.status_code >= 500
| summarize error_count = count(), by:{dt.service.name, http.response.status_code}
| sort error_count desc
| limit 15
```

<a id="routing-spans"></a>
## 5. Routing Spans to Dedicated Buckets

Just as logs benefit from bucket separation (see **OPLOGS-04: Buckets & Data Governance**), spans benefit from targeted routing.

### Span Routing Strategy

| Pipeline | Routing Condition | Target Bucket | Retention | Rationale |
|----------|-------------------|---------------|-----------|----------|
| `frontend-traces` | `span.kind == "server"` AND `service.name` matches frontend | `frontend_spans` | 14 days | High volume, short-term debugging |
| `api-traces` | `span.kind == "server"` AND `http.route` starts with `"/api"` | `api_spans` | 35 days | API SLO tracking |
| `database-traces` | `span.kind == "client"` AND `db.system` is not null | `db_spans` | 14 days | Query performance analysis |
| `messaging-traces` | `span.kind == "producer" or span.kind == "consumer"` (`in()` is not enabled in OpenPipeline matchers) | `messaging_spans` | 14 days | Async flow debugging |
| Default route | Everything else | `default_spans` | Built-in (10 days on the validation tenant — read yours with `fetch dt.system.buckets`) | Catch-all |

Routes are evaluated in order and the first match wins, so a frontend service's `/api` server span goes to `frontend-traces` here; put the more specific route first if that is not what you want. The route chooses the pipeline; the pipeline's **Bucket assignment** stage chooses the bucket.

### Verifying Bucket Distribution

```dql
// Current span bucket distribution
fetch spans, from:-1h
| summarize span_count = count(), by:{dt.system.bucket}
| sort span_count desc
```

```dql
// Span volume by kind and bucket (is routing working correctly?)
fetch spans, from:-1h
| summarize span_count = count(), by:{span.kind, dt.system.bucket}
| sort span_count desc
```

<a id="monitoring-span-pipeline"></a>
## 6. Monitoring Your Span Pipeline

After configuring span processing rules, monitor their effectiveness over time.

```dql
// Span volume trend by pipeline (are drop rules reducing volume?)
// A row is one pipeline path: dt.openpipeline.pipelines is an array of every pipeline the record passed through.
// For per-pipeline counts, add | expand dt.openpipeline.pipelines before makeTimeseries (a record then counts once per pipeline).
fetch spans, from:-24h
| makeTimeseries span_count = count(default: 0), by:{dt.openpipeline.pipelines}, interval:1h
```

```dql
// Span volume by service over 24h (spot unexpected spikes)
fetch spans, from:-24h
| makeTimeseries span_count = count(default: 0), by:{dt.service.name}, interval:1h
```

### Seeing What Was Dropped: Self-Monitoring Metrics

Counting stored spans by `dt.openpipeline.pipelines` cannot, by construction, see records that a drop rule removed or that were never stored — which is exactly what a drop rule produces. OpenPipeline publishes **self-monitoring metrics** for that: `dt.sfm.openpipeline.pipelines_out.records` counts records leaving each pipeline, split by `pipeline_id` and `bucket_name`, and `dt.sfm.openpipeline.not_stored.records` counts records that were not stored, split by `configuration` (scope), `pipeline_id`, and `reason`.

> <sub>**Sources:** [OpenPipeline self-monitoring metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/self-monitoring-metrics).</sub>

```dql
// Records leaving each span pipeline, by destination bucket (self-monitoring)
timeseries records = sum(dt.sfm.openpipeline.pipelines_out.records), from:-24h,
  filter:{configuration == "spans"}, by:{pipeline_id, bucket_name}
| fieldsAdd total = arraySum(records)
| fields pipeline_id, bucket_name, total
| sort total desc
```

```dql
// Records not stored, by scope and reason (drops, no-storage assignments, invalid records)
timeseries records = sum(dt.sfm.openpipeline.not_stored.records), from:-24h,
  by:{configuration, reason}
| fieldsAdd total = arraySum(records)
| fields configuration, reason, total
| sort total desc
```

---

<a id="summary"></a>
## Summary

In this notebook you learned:

- **Span landscape discovery** — Key fields for routing and filtering decisions
- **Noise filtering** — Dropping health checks, synthetic traffic, and preflight requests at ingestion
- **Attribute enrichment** — Adding business context and security context to spans
- **Event extraction** — Extracting business, SDLC, and Davis events from span data for alerting and audit
- **Bucket routing** — Separating spans by purpose with differentiated retention
- **Pipeline monitoring** — Tracking volume trends, and using OpenPipeline self-monitoring metrics to see records that were dropped or not stored

---

<a id="next-steps"></a>
## Next Steps

Continue to **OPIPE-03: Sampling-Aware Metrics** to learn how to extract accurate metrics from sampled span data — including the RED metrics (Rate, Errors, Duration) that drive SLOs and dashboards.

---

<a id="references"></a>
## References

- [Extraction stages in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/data-flow/extraction)
- [Processing in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors)
- [Data extraction stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/data-extraction)
- [Davis stage (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/davis-stage)
- [OpenPipeline self-monitoring metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/reference/self-monitoring-metrics)
- [Organize your data stored in Grail (DT docs)](https://docs.dynatrace.com/latest/operate/setup)
- [Owner-based access control in OpenPipeline (DT docs)](https://docs.dynatrace.com/latest/ingest/openpipeline/stages-and-processors/access-control) — *"Owner-based control is available for pipelines and ingest sources, and not routing."*

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
