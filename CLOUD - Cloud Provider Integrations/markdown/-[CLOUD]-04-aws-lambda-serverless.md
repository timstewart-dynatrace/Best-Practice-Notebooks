# CLOUD-04: AWS Lambda & Serverless Monitoring

> **Series:** CLOUD — Cloud Provider Integrations | **Notebook:** 4 of 8 | **Created:** March 2026 | **Last Updated:** 12/29/2026

## Overview

This notebook covers serverless monitoring with Dynatrace, focusing on AWS Lambda. You will learn how to monitor Lambda function performance (cold starts, duration, errors, throttles), integrate API Gateway tracing, analyze Step Functions workflows, assess DynamoDB performance, and build end-to-end serverless application tracing.

### Service Detection v2 for Lambda (Early Access in SaaS 1.337; GA per current docs)

Sprint 1.337 SaaS introduced **Service Detection v2 (SDv2) for AWS Lambda** in Early Access; the SDv2 configuration docs now describe it as generally available. It is a major upgrade for serverless monitoring:

1. **One ruleset for OTel and OneAgent.** SaaS 1.337: *"a single unified ruleset for both OpenTelemetry and OneAgent instrumentation"*. Lambda functions are detected as services named after the function, whichever path emits the traces. Sprint 1.337: *"Lambda functions are automatically detected as services and named according to the originating function's name."*
2. **FaaS-specific metrics.** Sprint 1.337 names them by function only:
   - **Invocation count and failure count**
   - **Invocation duration**
   - **Trigger type breakdown**

   They surface in Grail as `dt.service.faas_invoke.count`, split by `faas.trigger` and a boolean `failed` dimension (see the DQL below).
3. **OTel `service.name` naming is a separate SDv1 feature.** The same sprint lets you *"use the OTel service.name attribute to customize the name of SDv1 services"*, shown as `service.name (detected name)`. Neither the sprint note nor the SDv2 configuration page says SDv2 uses `service.name` for Lambda services.

**Sample DQL — Lambda failure rate by trigger type:**

```dql
// dt.faas.failures / dt.faas.invocations / dt.faas.trigger.type do not exist (corrected
// 08/12/2026). The OneAgent FaaS series is dt.service.faas_invoke.count, split by faas.trigger
// with a boolean `failed` dimension — so the failure/total split is a dimension filter, not two
// separate metrics.
timeseries invocations = sum(dt.service.faas_invoke.count), from:-1h, by:{faas.trigger, failed}
| fieldsAdd total = arraySum(invocations)
| summarize {
    failures = sum(if(failed == true, total, else: 0)),
    invocations = sum(total)
  }, by:{faas.trigger}
| fieldsAdd failure_rate_pct = round(failures * 100.0 / invocations, decimals: 2)
| sort failure_rate_pct desc
```

**Status:** *"SDv2 is generally available for AWS Lambda services monitored by OneAgent. This feature is deactivated by default."* It has a prerequisite: *"SDv2 for AWS Lambda services only works when the [Built-in] FaaS name service detection rule is enabled."* Existing Lambda monitoring via OneAgent layer or OTel extension keeps working.

SDv2 changes service identity: *"Because SDv2 assigns new service IDs, update any alerts and dashboards that reference your existing SDv1 services."*

> <sub>**Sources:** [SaaS 1.337 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-337) — the Early Access introduction and the three metric functions, [Configure SDv2 for OneAgent (DT docs)](https://docs.dynatrace.com/latest/observe/services/service-detection-v2/configure-sdv2-for-oneagent) — the GA status, the FaaS-name-rule prerequisite and the new-service-ID warning.</sub>

---

---

## Table of Contents

1. [Lambda Monitoring Fundamentals](#lambda-fundamentals)
2. [Cold Start Detection](#cold-starts)
3. [Lambda Error Analysis](#lambda-errors)
4. [Throttle Analysis](#throttle-analysis)
5. [API Gateway Integration](#api-gateway)
6. [Step Functions Tracing](#step-functions)
7. [DynamoDB Performance](#dynamodb)
8. [End-to-End Serverless Tracing](#e2e-tracing)
9. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **Permissions** | `storage:metrics:read`, `storage:entities:read` + `storage:smartscape:read`, `storage:spans:read`, `storage:logs:read`, `storage:buckets:read` (Grail IAM permissions) |
| **AWS Integration** | AWS cloud integration configured (CLOUD-02) |
| **Lambda Functions** | At least one Lambda function with Dynatrace layer or OneAgent extension |
| **Prior Knowledge** | CLOUD-01 fundamentals, CLOUD-02 AWS integration |

<a id="lambda-fundamentals"></a>

## 1. Lambda Monitoring Fundamentals

Dynatrace monitors Lambda functions through two complementary approaches:

| Approach | Data Source | What It Provides |
|---|---|---|
| **Cloud Integration** | CloudWatch metrics via the Clouds app connection (or a classic ActiveGate on Managed) | Invocations, duration, errors, throttles, concurrent executions |
| **Dynatrace Lambda Layer** | OneAgent in Lambda runtime | Distributed traces, code-level visibility, custom metrics |

### Key Lambda Metrics — the key name depends on how the metrics arrive

**Check which AWS connection your environment uses before copying any key from this section.** A classic
AWS connection and a new AWS connection (Clouds app) write *different key schemes*. A key from the wrong scheme
returns an empty result, not an error, so it reads as "this function has no traffic".

| Connection | Key scheme | Example |
|---|---|---|
| **Classic AWS connection (built-in service)** | lowercase, `dt.`-prefixed on Grail (`builtin:cloud.aws.*` in Metrics Classic) | `dt.cloud.aws.lambda.invocations` |
| **New AWS connection (Clouds app)** | `cloud.aws.<Service>.<Metric>.By.<Dimension>`, with dimension `dt.da.source == "aws-metric-poller"` | `cloud.aws.lambda.Invocations.By.FunctionName` |

Classic CloudWatch Metric Streams is a third, classic path with its own `cloud.aws.<service>` prefix. Filter on
`dt.da.source == "aws-metric-poller"` when you need only the new connection's series.

| Measure | Classic connection key | New AWS connection key | Healthy range |
|---|---|---|---|
| Invocations | `dt.cloud.aws.lambda.invocations` | `cloud.aws.lambda.Invocations.By.FunctionName` | Application-dependent |
| Duration (ms) | `dt.cloud.aws.lambda.duration` | `cloud.aws.lambda.Duration.By.FunctionName` | < function timeout |
| Errors | `dt.cloud.aws.lambda.errors` | `cloud.aws.lambda.Errors.By.FunctionName` | 0 (ideally) |
| Throttles | `dt.cloud.aws.lambda.throttlers` | `cloud.aws.lambda.Throttles.By.FunctionName` | 0 |
| Concurrent executions | `dt.cloud.aws.lambda.conc_executions` | `cloud.aws.lambda.ConcurrentExecutions.By.FunctionName` | < reserved concurrency |

**The DQL cells in this notebook use the new AWS connection scheme**, which is what the validation tenant ingests
(09/24/2026: 5 distinct `cloud.aws.lambda.*` keys, **0** `dt.cloud.aws.lambda.*`; 11/11/2026: every
`cloud.aws.lambda.Invocations.By.FunctionName` series carries `dt.da.source == "aws-metric-poller"`). If your
environment still uses a classic AWS connection, substitute the left-hand column throughout. Settle it in one query rather than guessing:

```dql
metrics from:now()-9d
| filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda")
| summarize n = count(), by:{metric.key}
| sort metric.key asc
```

Group by `metric.key` rather than listing it: bare `metrics` output repeats a key once per series, so a row count is not a key count.

An empty result from *both* prefixes means no Lambda metrics are arriving at all — a different problem from
picking the wrong scheme, and worth separating before you debug either.

### List Monitored Lambda Functions

> <sub>**Sources:** [Built-in metrics on Grail (DT docs)](https://docs.dynatrace.com/latest/observe/metrics/built-in-metrics-on-grail) — the `builtin:` → `dt.` transformation behind the classic key scheme, [Upgrade from classic to new cloud connections (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-infra-observability-and-security/cloud-connections) — *"Metric keys are unified to cloud.aws.<Service>.<Metric>.By.<Dimension> with a metric dimension dt.da.source == "aws-metric-poller" when using the new AWS connection."*, [AWS metric and entity mapping file (DT docs)](https://docs.dynatrace.com/latest/public/metric-and-entity-mapping/aws.json) — classic `builtin:cloud.aws.lambda.invocations` → new `cloud.aws.lambda.Invocations.By.FunctionName`, [CloudWatch Metric Streams (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-metrics-ingest/cloudwatch-metric-streams) — the classic streaming path's `cloud.aws.<service>` prefix. Key presence measured on the validation tenant 09/24/2026: 5 distinct new-connection keys, 0 classic keys; `dt.da.source` re-checked 11/11/2026.</sub>

```dql
// List all monitored Lambda functions with runtime and code size
//
// Corrected 08/12/2026: the runtime attribute is awsRuntime, not awsLambdaFunctionRuntime — the
// latter does not exist and failed the whole cell with FIELD_DOES_NOT_EXIST. Time range added
// because dt.entity.* returns only entities seen in the query window, not the standing inventory.
fetch dt.entity.aws_lambda_function, from:-7d
| fields id, entity.name, awsRuntime, awsCodeSize, awsMemorySize, awsTimeout, tags
| sort entity.name asc
| limit 25

// Smartscape note (dt.entity.* is deprecated but still functional): AWS Lambda functions ARE
// modeled on Smartscape as smartscapeNodes "AWS_LAMBDA_FUNCTION", but the classic aws* attribute
// fields differ there — inspect smartscapeNodes "AWS_LAMBDA_FUNCTION" | limit 1 for the node
// field names. Keep the classic query above until the fields are mapped.
```

### Lambda Execution Time Over Time

```dql
// Lambda average execution duration over the last 6 hours
//
// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see §1's table); a key from
// the other scheme returns an empty result, not an error. The split dimension is FunctionName — dt.entity.aws_lambda_function is
// null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries avgDuration = avg(cloud.aws.lambda.Duration.By.FunctionName), from:-6h, by:{FunctionName}
| fieldsAdd avgDurationValue = arrayAvg(avgDuration)
| sort avgDurationValue desc
| limit 10
```

### Tagging this producer — primary Grail tags on Lambda

*"A Lambda function doesn't load the ingest enrichment configuration, so its tags come from the DT_TAGS environment variable that you set in the function configuration"*. Set the keys, space-separated, with their `primary_tags.` prefix:

```text
DT_TAGS = "primary_tags.team=checkout primary_tags.app=shop primary_tags.stage=prod"
```

The variable tags the spans, metrics and logs OneAgent emits from the function. Two more things:

- **Account and region are not detected.** *"On serverless platforms, OneAgent can't auto-detect certain primary fields."* Pass `aws.account.id` and `aws.region` in `DT_TAGS` too.
- **The function's Smartscape node is tagged elsewhere.** It comes from the AWS connection, so the CLOUD-02 AWS-tag rule and OpenPipeline promotion tag it — and the `isNull(primary_tags.<key>)` condition there is what keeps that rule from overwriting the `DT_TAGS` value on the function's own telemetry.

> <sub>**Sources:** [Apply primary Grail tags across an example AWS estate (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-example-end-to-end-aws) — *"A Lambda function doesn't load the ingest enrichment configuration, so its tags come from the DT_TAGS environment variable that you set in the function configuration"*, [Enrich OneAgent telemetry with primary Grail fields and tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-oneagent) — *"On serverless platforms, OneAgent can't auto-detect certain primary fields."*</sub>

<a id="cold-starts"></a>

## 2. Cold Start Detection

Cold starts occur when Lambda creates a new execution environment. They add latency (100ms to several seconds depending on runtime and package size).

### Understanding Cold Starts

| Factor | Impact on Cold Start |
|---|---|
| **Runtime** | Java/C# > Python/Node.js |
| **Package size** | Larger = slower initialization |
| **VPC attachment** | ENI work happens at attach time, not per invocation: Lambda creates the Hyperplane ENI when you attach the function to the VPC, and a new function stays *Pending* until it is ready |
| **Provisioned concurrency** | Eliminates cold starts (at cost) |
| **SnapStart** | Can cut startup from several seconds to *"as low as sub-second"* (AWS) |

### Detecting Cold Starts via Init Duration

Init duration is not a CloudWatch metric: AWS's Lambda metric list has none. Lambda writes `Init Duration` into the function's log output instead — the `REPORT` line, and the `INIT_REPORT` line that Lambda emits when the init phase fails (and always with SnapStart or provisioned concurrency). With Dynatrace Lambda Layer, you can detect cold starts from spans.

> <sub>**Sources:** [Types of metrics for Lambda functions (AWS docs)](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html), [Lambda execution environment lifecycle (AWS docs)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) — *"If the Init phase is successful, Lambda doesn't emit the INIT_REPORT log unless SnapStart or provisioned concurrency is enabled."*, [Configure VPC access (AWS docs)](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — *"The Lambda service creates and manages these ENIs automatically when you attach your function to a VPC."* and *"For new functions, while Lambda is creating a Hyperplane ENI, your function remains in the Pending state and you can't invoke it."*, [Lambda SnapStart (AWS docs)](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html) — *"Use SnapStart to reduce this latency from several seconds to as low as sub-second, in optimal scenarios."* **Derived:** the VPC row's "at attach time, not per invocation" follows from the two VPC quotes.</sub>

> **Services app view for functions (SaaS 1.352).** *"**Services** now adapts to serverless functions, such as AWS Lambda functions, instead of showing them in an HTTP-only view."* For functions, *"Cold start rate, duration, and failures appear alongside them."* SaaS 1.352 rolls out in stages from December 1, 2026. Verify it has reached your tenant; until then, the DQL in this notebook remains the working path.
>
> <sub>**Sources:** [SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Rollout start: December 1, 2026"*, *"now adapts to serverless functions, such as AWS Lambda functions, instead of showing them in an HTTP-only view"* and *"Cold start rate, duration, and failures appear alongside them."*</sub>

```dql
// Detect Lambda cold starts from spans (init phase)
//
// Corrected 08/12/2026. The old cell filtered `contains(span.name, "lambda")`, but a Lambda span
// is named for the FUNCTION, not the word "lambda" — so the filter discarded every matching span
// and the cell reported cold_start_count = 0 while 14 real cold starts (avg 2.45 s) sat in the
// window. A zero inside a summarize row is the easiest kind of wrong answer to miss: the cell
// returns a row, it just returns a false one. faas.coldstart alone is the correct discriminator.
// Also dropped faas.invocation_id, which is not a field (faas.* has no invocation_id).
fetch spans, from:-6h
| filter faas.coldstart == true
| summarize {cold_start_count = count(), avg_duration_ms = avg(duration) / 1ms}, by:{faas.name}
| sort cold_start_count desc
| limit 20
```

### Lambda Invocations with Duration Percentiles

```dql
// Lambda duration percentiles over the last 6 hours — computed from spans, not the metric.
//
// Corrected 08/12/2026 (two defects). The old cell called
// percentile(dt.cloud.aws.lambda.duration, 50): the key does not exist, AND percentile() does not
// work on the real CloudWatch Duration metric either — cloud.aws.lambda.Duration.By.FunctionName
// is a pre-aggregated gauge, so percentile() over it returns an empty result even when the key is
// spelled correctly. Only avg/min/max/sum are meaningful there. Real percentiles need the
// underlying distribution, which lives on the spans.
//
// Corrected 10/02/2026: filter to the invocation span (span.kind == "server"). faas.name is also
// carried by the function's outbound and internal child spans, so counting every span with
// faas.name over-counted invocations ~8x on the validation tenant (2,872 spans vs 359 server
// spans in 6 h, against 351 CloudWatch invocations) and mixed child-span durations into the
// percentiles.
fetch spans, from:-6h
| filter isNotNull(faas.name) and span.kind == "server"
| summarize {
    p50 = percentile(duration, 50) / 1ms,
    p90 = percentile(duration, 90) / 1ms,
    p99 = percentile(duration, 99) / 1ms,
    invocations = count()
  }, by:{faas.name}
| sort p99 desc
| limit 10
```

<a id="lambda-errors"></a>

## 3. Lambda Error Analysis

Lambda errors fall into two categories:

| Error Type | Description | Metric |
|---|---|---|
| **Function errors** | Unhandled exceptions, timeout, OOM | `cloud.aws.lambda.Errors.By.FunctionName` (classic: `dt.cloud.aws.lambda.errors`) |
| **Throttles** | Requests rejected because no concurrency is available | `cloud.aws.lambda.Throttles.By.FunctionName` (classic: `dt.cloud.aws.lambda.throttlers`) |

Other invocation errors, such as permission or invalid-payload errors, appear in neither metric: AWS states *"Throttled requests and other invocation errors don't count as either Invocations or Errors."*

> <sub>**Sources:** [Types of metrics for Lambda functions (AWS docs)](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) — *"The number of invocation requests that are throttled."*</sub>

> **Breaking (SaaS 1.346 — staged rollout from 08/25/2026): expect your Lambda failure rate to rise.** Verbatim: *"HTTP failure detection now applies to FaaS services (AWS Lambda, Azure Functions, and GCP Cloud Functions) with HTTP data. After this update, you may see a higher failure rate in your environment. This is expected—issues with these services are now detected and reported for the first time."*
>
> The rise is **new detection, not new breakage** — HTTP-level failures your functions were already returning are now reported as failures. Three practical consequences:
>
> - **Re-baseline before you alert.** Any static failure-rate threshold, SLO, or anomaly baseline covering FaaS services was tuned against the pre-1.346 numbers. Let the new rate settle before treating a step change as an incident — and expect Davis baselines to re-learn.
> - **Do not chase the step change as a regression.** The first post-rollout spike is the most likely moment for a false escalation. Confirm the tenant version before opening an investigation into a failure-rate jump.
> - **The step is a one-time level shift, not a trend.** Compare like-for-like windows on the same side of the rollout.
>
> This applies to the metric-based error analysis below and to trace-based failure analysis alike, and it is a cross-cloud change — Azure Functions and GCP Cloud Functions are named alongside Lambda, so the same re-baselining applies in CLOUD-05 and CLOUD-06.

> <sub>**Sources:** [SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346), [SaaS 1.346 on Classic docs (DT docs)](https://docs.dynatrace.com/classic/news/saas/sprint-346).</sub>

### Error Rate by Function

```dql
// Lambda error count by function over the last 24 hours
//
// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see §1's table); a key from
// the other scheme returns an empty result, not an error. The split dimension is FunctionName — dt.entity.aws_lambda_function is
// null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries errors = sum(cloud.aws.lambda.Errors.By.FunctionName), from:-24h, by:{FunctionName}
| fieldsAdd totalErrors = arraySum(errors)
| filter totalErrors > 0
| sort totalErrors desc
| limit 10
```

### Error-to-Invocation Ratio

```dql
// Error rate percentage by function over the last 24 hours
//
// Corrected 08/12/2026 (two defects). Besides the non-existent metric keys, the old cell used
// `append [ ... ]` to bring invocations alongside errors. append STACKS ROWS — it does not join
// columns — so totalErrors and totalInvocations never landed on the same row and error_pct was
// null for every row even with valid keys. Request both series inside ONE timeseries block, which
// is what actually aligns them on a shared timeline and grouping.
//
// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see §1's table); a key from
// the other scheme returns an empty result, not an error. The split dimension is FunctionName — dt.entity.aws_lambda_function is
// null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries {
  invocations = sum(cloud.aws.lambda.Invocations.By.FunctionName),
  errors = sum(cloud.aws.lambda.Errors.By.FunctionName)
}, from:-24h, by:{FunctionName}
| fieldsAdd totalInvocations = arraySum(invocations), totalErrors = arraySum(errors)
| filter totalInvocations > 0
| fieldsAdd error_pct = round((totalErrors / totalInvocations) * 100, decimals: 2)
| sort error_pct desc
| limit 10
```

<a id="throttle-analysis"></a>

## 4. Throttle Analysis

Throttling occurs when Lambda cannot allocate an execution environment, typically due to:
- **Account-level concurrency limit** (default 1,000 per region)
- **Reserved concurrency** on the function being exhausted
- **Scaling-rate limit** exceeded (each function can add at most 1,000 execution environments every 10 seconds, in every Region)

> <sub>**Sources:** [Lambda scaling behavior (AWS docs)](https://docs.aws.amazon.com/lambda/latest/dg/scaling-behavior.html) — *"In each AWS Region, and for each Event Function, your concurrency scaling rate is 1,000 execution environment instances every 10 seconds"*</sub>

### Throttled Invocations Over Time

```dql
// Lambda throttles over the last 24 hours by function
//
// The `filter totalThrottles > 0` guard was dropped (08/12/2026) — on a healthy estate every function
// throttles zero times, so the guard emptied the table and made a correct result look like a
// broken query. Seeing the zeros is the point.
//
// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see §1's table); a key from
// the other scheme returns an empty result, not an error. The split dimension is FunctionName — dt.entity.aws_lambda_function is
// null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries throttles = sum(cloud.aws.lambda.Throttles.By.FunctionName), from:-24h, by:{FunctionName}
| fieldsAdd totalThrottles = arraySum(throttles)
| fields FunctionName, totalThrottles
| sort totalThrottles desc
| limit 20
```

### Concurrent Executions Trend

```dql
// Concurrent Lambda executions over the last 6 hours
//
// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see §1's table); a key from
// the other scheme returns an empty result, not an error. The split dimension is FunctionName — dt.entity.aws_lambda_function is
// null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries concurrency = max(cloud.aws.lambda.ConcurrentExecutions.By.FunctionName), from:-6h, by:{FunctionName}
| fieldsAdd peakConcurrency = arrayMax(concurrency)
| sort peakConcurrency desc
| limit 10
```

<a id="api-gateway"></a>

## 5. API Gateway Integration

AWS API Gateway is a common front-end for Lambda functions. Dynatrace monitors the API Gateway-to-Lambda path for end-to-end latency.

### API Gateway Monitoring Points

| Metric | What It Measures |
|---|---|
| **Count** | Total API requests |
| **Latency** | End-to-end latency (API GW → Lambda → response) |
| **IntegrationLatency** | Lambda execution time only |
| **4XXError** | Client-side errors |
| **5XXError** | Server-side errors (Lambda failures) |

### Tracing API Gateway Requests

With the Dynatrace Lambda Layer, traces propagate through API Gateway into Lambda:

![Tracing a request through API Gateway into Lambda](images/04-api-gateway-trace-path.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Hop | Role in the trace |
|-----|-------------------|
| Client (calling service or browser) | Linked as the parent when it is monitored |
| API Gateway | Forwards `x-dynatrace`, `traceparent`, `tracestate` to Lambda (Lambda proxy integration) |
| Lambda function | The Dynatrace Lambda Layer creates the function span and links the parent |
| DynamoDB / SQS / … | Outgoing calls traced where the runtime's sensor supports them |
| Non-proxy integration | Prevents tracing calls from other monitored applications and RUM detection unless a custom mapping template forwards `x-dynatrace`, `traceparent`, `tracestate`, `x-dtc`, `referer`, `host`, `x-forwarded-proto`, `x-forwarded-for` and `x-forwarded-port` |
For environments where SVG doesn't render
-->

> <sub>**Sources:** [Trace Lambda functions (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/aws-lambda-integration/trace-lambda-functions).</sub>

```dql
// Trace spans from API Gateway and Lambda in the last hour
//
// Corrected 08/12/2026: the old `contains(span.name, "lambda") or contains(span.name,
// "api-gateway")` name-guessing filter matched nothing, because spans are named for the function
// or route. Select on the semantic field instead — faas.name is present on every FaaS span.
fetch spans, from:-1h
| filter span.kind == "server" and isNotNull(faas.name)
| fieldsKeep start_time, trace.id, span.name, duration, span.status_code, faas.name
| sort start_time desc
| limit 20
```

<a id="step-functions"></a>

## 6. Step Functions Tracing

AWS Step Functions orchestrate Lambda functions into workflows. Step Functions is not among the invocation types whose Lambda invocations Dynatrace connects to a parent trace (SDK Invoke from an instrumented client, API Gateway, function URL, SQS, SNS, ALB, EventBridge), so expect each task's Lambda invocation as its own trace. Use Step Functions execution logs or metrics for the workflow-level view.

> <sub>**Sources:** [Trace Lambda functions (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/aws-lambda-integration/trace-lambda-functions) — *"For other invocation types, OneAgent can't capture any specific information or connect the trace to any parent."*, [Serverless compute support — Trigger support (DT docs)](https://docs.dynatrace.com/latest/reference/technology-support/serverless-compute-services#aws-lambda-trigger-support) — the trigger list.</sub>

### Step Functions Monitoring

| What to Monitor | Why |
|---|---|
| **Execution duration** | Detect slow workflows |
| **Failed executions** | Identify error patterns |
| **State transitions** | Find bottleneck states |
| **Lambda cold starts within workflows** | Impact on workflow latency |

### Step Function Execution Tracking via Logs

```dql
// Step Function execution logs (if forwarded to Dynatrace)
fetch logs, from:-24h
| filter contains(content, "StepFunction") or contains(content, "StateMachine")
| fieldsKeep timestamp, content, log.source
| sort timestamp desc
| limit 20
```

<a id="dynamodb"></a>

## 7. DynamoDB Performance

DynamoDB is frequently used with Lambda for serverless data storage. Key monitoring areas:

| Metric | Concern |
|---|---|
| **Read/Write capacity** | Throttling if exceeded |
| **Latency** | Slow queries impacting Lambda duration |
| **Consumed vs provisioned** | Over/under-provisioning |
| **Error count** | Conditional check failures, throttles |

### DynamoDB Span Analysis

```dql
// Database call duration from Lambda spans in the last 6 hours
//
// Corrected 08/12/2026: `db.operation` is not a field — the stable name is `db.operation.name`.
// It went unnoticed because the preceding `db.system == "dynamodb"` filter already emptied the
// stream, so the bad field in the summarize was never evaluated. The hard-coded dynamodb filter
// is also removed: it returns nothing unless that engine is present. Group by db.system and read
// what your estate actually calls.
//
// Corrected 11/20/2026: the filter now keeps only client spans that carry faas.name (spans emitted
// from inside a Lambda function), so estate-wide database calls no longer appear. Connection opens,
// commits and driver phases are excluded so call_count and the average measure statements only.
// Run on a tenant with Lambda traffic (client spans carry faas.name there) but no Lambda database
// calls: the query executes cleanly, but it has not been seen to return rows. Verify on your data.
fetch spans, from:-6h
| filter span.kind == "client" and isNotNull(db.system) and isNotNull(faas.name)
| filter not(in(coalesce(db.operation.name, ""), {"CONNECT", "COMMIT", "PREPARE", "RESULTSET"}))
| summarize {avg_duration_ms = avg(duration) / 1ms, call_count = count()}, by:{faas.name, db.system, db.namespace, db.operation.name}
| sort avg_duration_ms desc
| limit 15
```

<a id="e2e-tracing"></a>

## 8. End-to-End Serverless Tracing

A complete serverless application might follow this pattern:

![End-to-end serverless trace](images/04-serverless-trace-flow.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| From | To | Hop |
|------|----|-----|
| API Gateway | Lambda (auth) | Synchronous |
| Lambda (auth) | Lambda (business logic) | Synchronous |
| Lambda (business logic) | DynamoDB | Synchronous |
| Lambda (business logic) | SQS → Lambda (async processor) | Asynchronous |
| Lambda (business logic) | SNS → Email notification | Asynchronous |
For environments where SVG doesn't render
-->

Dynatrace traces the entire flow as a single distributed trace when the Lambda Layer propagates context headers.

### Trace Analysis Across Services

```dql
// Slowest traces that include a Lambda invocation, last hour.
//
// Corrected 09/24/2026: the old cell filtered only span.kind == "server" and never selected on
// Lambda, so it ranked every single-span server trace in the estate. faas.name marks the Lambda
// spans; the join then measures each of those traces end to end.
fetch spans, from:-1h
| filter isNotNull(faas.name)
| fields trace.id
| join [
    fetch spans, from:-1h
    | summarize {trace_duration = max(duration), span_count = count()}, by:{trace.id}
  ], on:{trace.id}, fields:{trace_duration, span_count}
| dedup trace.id
| sort trace_duration desc
| limit 10
```

### Serverless Monitoring Best Practices

| Practice | Description |
|---|---|
| **Always install Dynatrace Lambda Layer** | Enables distributed tracing and code-level visibility |
| **Set meaningful function names** | Avoid auto-generated names for better identification |
| **Monitor concurrency headroom** | Alert before hitting account limits |
| **Track cold start ratio** | High ratio indicates scaling or provisioned concurrency needs |
| **Correlate API Gateway with Lambda** | End-to-end latency matters more than Lambda duration alone |

<a id="summary"></a>

## 9. Summary and Next Steps

### Key Takeaways

- Lambda monitoring combines **CloudWatch metrics** (invocations, errors, throttles) with **Dynatrace Lambda Layer** (traces, code-level visibility)
- **Cold starts** can be detected via spans and mitigated with provisioned concurrency or SnapStart
- **Error-to-invocation ratio** is a more meaningful health metric than raw error count
- **End-to-end tracing** through API Gateway, Lambda, and downstream services requires context propagation

### Next Steps

- **CLOUD-05: Azure Integration** — Azure-specific monitoring patterns
- **CLOUD-07: CloudWatch Log Ingestion** — Forward Lambda logs to Dynatrace
- **CLOUD-08: Multi-Cloud Patterns** — Unified serverless monitoring across providers

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
