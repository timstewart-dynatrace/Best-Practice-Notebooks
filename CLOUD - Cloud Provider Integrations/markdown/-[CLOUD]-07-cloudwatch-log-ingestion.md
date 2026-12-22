# CLOUD-07: CloudWatch Log Ingestion

> **Series:** CLOUD — Cloud Provider Integrations | **Notebook:** 7 of 8 | **Created:** March 2026 | **Last Updated:** 12/22/2026

## Overview

This notebook covers strategies for forwarding cloud provider logs into Dynatrace. While the focus is on AWS CloudWatch log forwarding (the most common pattern), the principles apply to Azure (Event Hub) and GCP (Pub/Sub) as well. You will learn about Amazon Data Firehose (the recommended approach), alternative methods, filtering strategies, OpenPipeline processing, and cost optimization.

---

## Table of Contents

1. [Log Ingestion Architecture](#log-architecture)
2. [Amazon Data Firehose (Recommended)](#firehose)
3. [Alternative Ingestion Methods](#alternative-methods)
4. [Filtering at Source vs Dynatrace](#filtering-strategies)
5. [OpenPipeline Processing](#openpipeline)
6. [Querying Cloud Logs](#querying-logs)
7. [Cost Optimization](#cost-optimization)
8. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Dynatrace Environment** | SaaS with Grail enabled |
| **Permissions** | `storage:logs:read` + `storage:buckets:read`, `logs.ingest`; to view or build the §5 pipeline, `settings:objects:read` / `settings:objects:write` (API token: `settings.read` / `settings.write`) — OpenPipeline configuration is Settings 2.0 objects. Changing **routing** needs `settings:objects:write` on `builtin:openpipeline.logs.routing` (routing has no owner-based sharing, so a write grant covers every route in the scope — grant it narrowly) |
| **AWS Integration** | CloudWatch log groups generating data |
| **Prior Knowledge** | CLOUD-01 and CLOUD-02 fundamentals |

> <sub>**Sources:** [Owner-based access control in OpenPipeline (DT docs)](https://docs.dynatrace.com/docs/platform/openpipeline/concepts/access-control) — *"Owner-based control is available for pipelines and ingest sources, and not routing."*, *"This policy gives users write permissions to all routes for a configuration scope and should therefore be used with caution."*</sub>

<a id="log-architecture"></a>

## 1. Log Ingestion Architecture

### AWS CloudWatch Log Forwarding Options

| Method | Mechanism | Latency | Status |
|---|---|---|---|
| **Amazon Data Firehose** | CloudWatch → Firehose → Dynatrace API | 1-5 min (buffered) | **Recommended** |
| **S3 direct ingestion** | S3 event notification → **Dynatrace-maintained Lambda forwarder** → Dynatrace AWS S3 logs ingest API. Deployed by a single **CloudFormation** stack; records are **linked to their Smartscape entity**. Bypasses CloudWatch and Firehose entirely | Minutes | **Available from SaaS 1.344** — see §3 |
| **Lambda Log Collection** | Direct Lambda function log forwarding | Seconds | Supported (Lambda-specific) |
| **CloudWatch-subscription Lambda forwarder (legacy)** | CloudWatch Subscription Filter → `dynatrace-aws-log-forwarder` Lambda → Dynatrace API | Seconds | **Deprecated** — migrate to Firehose |
| **OpenTelemetry Collector** | FluentBit/FluentD → OTLP → Dynatrace | Seconds | Supported (agent-based) |

> **Important — what is deprecated, precisely:** the `dynatrace-aws-log-forwarder` Lambda function, on the **CloudWatch Subscription Filter → Lambda → Dynatrace API** path, is **deprecated** and will not receive further updates. For new **CloudWatch** log forwarding, use **Amazon Data Firehose**; existing deployments of that forwarder should plan migration to Firehose.
>
> **This is not a prohibition on Lambda-based log forwarding.** It retires one named component serving one source. The **S3 direct-ingestion** path is a *different*, Dynatrace-maintained Lambda forwarder reading a *different* source, and it is supported — available from [**SaaS 1.344**](https://docs.dynatrace.com/docs/whats-new/saas/sprint-344) (staged tenant rollout from 07/29/2026). Verify it has reached your tenant before designing around it; see §3 for the pre-1.344 working path.

### Cross-Cloud Log Forwarding

| Cloud Provider | Primary Method | Alternative |
|---|---|---|
| **AWS** | Amazon Data Firehose (CloudWatch logs) | S3 direct ingestion (SaaS 1.344), Lambda Layer log collection |
| **Azure** | Azure Event Hub / Diagnostic Settings | Azure Functions forwarder |
| **GCP** | Log Router sink → Pub/Sub → `dynatrace-gcp-monitor` (CLOUD-06 §6) | GCP connection in the Clouds app (GA — verify it has reached your tenant); the Cloud Function deployment is deprecated and unsupported |

### Architecture Overview

![CloudWatch Log Ingestion Flow](images/07-cloudwatch-log-ingestion-flow.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Component | Description |
|------|-----------|-------------|
| 1 | CloudWatch Log Group | Source: /aws/lambda/*, /ecs/*, /aws/rds/* |
| 2 | Subscription Filter | Pattern-based log selection |
| 3 | Amazon Data Firehose | Primary path: buffered delivery to Dynatrace (recommended) |
| 3b | Lambda forwarder (deprecated) | Legacy path from the Subscription Filter: seconds of latency, against 1-5 min buffered for Firehose; migrate to Firehose |
| 4 | Dynatrace Log Ingest API (Firehose endpoint) | /api/v2/logs/ingest/aws_firehose |
| 5 | OpenPipeline | Parse, route, mask, enrich |
| 6 | Grail Storage | Buckets: lambda_logs, application_logs, database_logs |
For environments where SVG doesn't render
-->

<a id="firehose"></a>

## 2. Amazon Data Firehose (Recommended)

Amazon Data Firehose is the recommended method for forwarding CloudWatch logs to Dynatrace. It provides a fully managed, serverless log pipeline with no infrastructure to maintain.

### How It Works

1. **CloudWatch Subscription Filters** are attached to target log groups
2. Logs matching the filter are delivered to an **Amazon Data Firehose** delivery stream
3. Firehose buffers, compresses, and delivers logs to the **Dynatrace Log Ingest API**
4. Logs are processed through **OpenPipeline** and stored in **Grail**

### Key Benefits

| Feature | Description |
|---|---|
| **Fully managed** | No Lambda functions or custom code to maintain |
| **Auto-scaling** | Handles any log volume automatically |
| **Smart retry** | Built-in retry with exponential backoff on delivery failures |
| **Buffering** | Configurable buffer size (1-64 MiB) and interval (0-900 seconds) for HTTP endpoint destinations |
| **Compression** | Optional GZIP content encoding (enable it on the stream, step 5 below) reduces transfer costs |
| **S3 backup** | Optional backup of all or failed records to S3 |

### Setup via Clouds App

When you onboard an AWS account via the **Clouds app**, CloudWatch log forwarding via Firehose can be configured as part of the guided setup. When you use the recommended flow to create an AWS connection, *"the CloudFormation stack creates a Firehose stream per enabled monitored AWS region"*; log groups then subscribe to that Dynatrace-created stream. To change the regions, or to turn log forwarding on later, update the AWS connection's CloudFormation main stack.

In each region enabled for log ingest, the stack deploys:

- An Amazon Data Firehose delivery stream that forwards logs to Dynatrace
- An IAM role for Firehose delivery
- An S3 bucket for failed deliveries
- A Secrets Manager secret that stores the Dynatrace ingest token

Subscribing log groups to the stream is a follow-up step (*"Configure CloudWatch log group subscriptions"*).

### Manual Setup Steps

1. Create a **Firehose delivery stream** with HTTP endpoint destination
2. Set the endpoint URL to the Dynatrace **Firehose** log ingest endpoint: `https://{env-id}.live.dynatrace.com/api/v2/logs/ingest/aws_firehose` — not the generic `/api/v2/logs/ingest` endpoint
3. Configure an **access key** using a Dynatrace API token with the **Ingest logs** permission
4. Set buffer conditions (recommended: 1 MB or 60 seconds)
5. Enable GZIP compression
6. Create **CloudWatch Subscription Filters** on target log groups pointing to the Firehose stream

> **Without an AWS connection:** manual forwarding works, but Dynatrace notes that forwarding logs from an account with no AWS connection *"will not support log records entity linking or signal/entity enrichment"*, and recommends creating the connection first.

### Subscription Filter Patterns

CloudWatch subscription filters support pattern matching to pre-filter logs before forwarding:

| Pattern | What It Matches |
|---|---|
| `""` (empty) | All log events |
| `"ERROR"` | Lines containing ERROR |
| `?"ERROR" ?"WARN"` | Lines containing ERROR or WARN |
| `{ $.level = "error" }` | JSON logs where level is error |
| `[ip, id, user, timestamp, request, status_code >= 400]` | Space-delimited logs with status >= 400 |

> <sub>**Sources:** [CloudWatch Logs via Amazon Data Firehose (DT docs)](https://docs.dynatrace.com/docs/ingest-from/amazon-web-services/ingest-telemetry/aws-logs/cloudwatch-logs-via-firehose/firehose-overview) — *"the CloudFormation stack creates a Firehose stream per enabled monitored AWS region"*, *"will not support log records entity linking or signal/entity enrichment"*; [Create AWS connection via Settings (DT docs)](https://docs.dynatrace.com/docs/ingest-from/amazon-web-services/create-your-first-connection/via-settings-app) — *"Deployed to each region in pDtLogsIngestRegions list"*, *"Kinesis Data Firehose delivery stream for log forwarding to Dynatrace"*, *"Configure CloudWatch log group subscriptions"*; [Stream logs via Amazon Data Firehose (DT docs)](https://docs.dynatrace.com/docs/ingest-from/amazon-web-services-classic/integrate-with-aws/aws-logs-ingest/lma-stream-logs-with-firehose) — *"use the full URL: `https://<your_environment_ID>.live.dynatrace.com/api/v2/logs/ingest/aws_firehose`"*; the same page gives the **Ingest logs** token permission and the 1 MiB / 60 s buffer hints used in steps 3–4; [HttpEndpointBufferingHints (AWS API reference)](https://docs.aws.amazon.com/firehose/latest/APIReference/API_HttpEndpointBufferingHints.html) — *"Minimum value of 1. Maximum value of 64."*, *"Minimum value of 0. Maximum value of 900."*; [Create a Firehose stream (AWS docs)](https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html) — *"Choose whether you want to enable content encoding"*.</sub>

<a id="alternative-methods"></a>

## 3. Alternative Ingestion Methods

### S3 Log Ingestion

For logs already stored in S3 (e.g., ALB access logs, CloudTrail, VPC Flow Logs). **The table below describes the Dynatrace-maintained forwarder introduced in SaaS 1.344:**

| Feature | Description |
|---|---|
| **Mechanism** | S3 event notification → **Dynatrace-maintained Lambda forwarder**, deployed in your centralized logging account → Dynatrace **AWS S3 logs ingest API**. The forwarder parses, enriches, and forwards each new object's records |
| **Deployment** | A **single CloudFormation stack blueprint** creates and wires every moving part; version upgrades go through standard CFN stack updates |
| **Entity linking** | When the producing AWS account has an active AWS connection, records from supported sources are **linked to their Dynatrace Smartscape entity** — S3-resident logs land in topology context rather than as orphaned records |
| **Best for** | Historical log import, services that write directly to S3, and bypassing the CloudWatch/Firehose layers to cut cost and operational overhead |
| **Parsing** | Out-of-the-box parsing for common AWS log formats |
| **Multi-region** | Supports cross-region and multi-account setups |

> **Available from SaaS 1.344:** the Dynatrace-maintained S3 forwarder, its CloudFormation blueprint, and Smartscape entity linking arrived with [**SaaS 1.344**](https://docs.dynatrace.com/docs/whats-new/saas/sprint-344) — **staged tenant rollout** from 07/29/2026. Verify the capability has reached your tenant before designing around it. The Dynatrace page says *"This feature is based on the Dynatrace AWS platform monitoring S3 log forwarder project"* ([dynatrace-aws-platform-monitoring-s3-log-forwarder (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-aws-platform-monitoring-s3-log-forwarder)). The older **[dynatrace-aws-s3-log-forwarder (Dynatrace GitHub)](https://github.com/dynatrace-oss/dynatrace-aws-s3-log-forwarder)** is for Classic AWS monitoring: *"This project is intended for environments using Dynatrace Classic for cloud monitoring. For environments using the new Dynatrace AWS Cloud Platform Monitoring, please use dynatrace-aws-platform-monitoring-s3-log-forwarder"*. Use it only where AWS is monitored through the classic integration. ⚠️ **Do not confuse it with `dynatrace-aws-log-forwarder`** — one token shorter, and **archived** (last commit 01/2025). The two names differ by `s3-`, and picking the wrong one lands you on a dead project. The parsing, multi-region and multi-account guidance above applies to **both**.
>
> <sub>**Sources:** [Amazon S3 log forwarder (DT docs)](https://docs.dynatrace.com/docs/ingest-from/amazon-web-services/ingest-telemetry/aws-logs/amazon-s3-log-forwarder) — *"This feature is based on the Dynatrace AWS platform monitoring S3 log forwarder project"*; [dynatrace-aws-s3-log-forwarder README (Dynatrace GitHub)](https://github.com/dynatrace-oss/dynatrace-aws-s3-log-forwarder) — *"This project is intended for environments using Dynatrace Classic for cloud monitoring. For environments using the new Dynatrace AWS Cloud Platform Monitoring, please use dynatrace-aws-platform-monitoring-s3-log-forwarder"*</sub>

### Lambda Log Collection

For AWS Lambda function logs specifically, Dynatrace offers direct log collection:

| Feature | Description |
|---|---|
| **Mechanism** | Dynatrace Lambda Layer captures logs directly |
| **Best for** | Lambda-specific monitoring (cost-optimized, lower latency) |
| **Prerequisite** | An ActiveGate with the Log analytics collector module enabled. Python, Node.js, Java and .NET use the combined traces-and-logs layer |
| **Advantage** | No subscription filter or Firehose needed for Lambda logs |

> <sub>**Sources:** [Lambda log collection (DT docs)](https://docs.dynatrace.com/docs/ingest-from/amazon-web-services/aws-lambda-integration/collector) — *"Prerequisites An ActiveGate with the Log analytics collector module enabled."*; *"For Python, Node.js, Java, and .NET Lambda functions, Dynatrace provides a single Lambda layer that enables both trace and log collection."*</sub>

### Legacy: CloudWatch-Subscription Lambda Forwarder (Deprecated)

> **Deprecated:** The `dynatrace-aws-log-forwarder` Lambda function — the **CloudWatch Subscription Filter → Lambda → Dynatrace API** path — is deprecated and will not receive further updates. Migrate existing deployments to Amazon Data Firehose.
>
> **Scope:** this deprecation covers that one component and that one source. It does **not** apply to the **S3 direct-ingestion** forwarder described above, which is a separate, supported, Dynatrace-maintained Lambda function reading S3 rather than CloudWatch.

The legacy Lambda forwarder used CloudWatch Subscription Filters to invoke a custom Lambda function that forwarded logs to Dynatrace. While it provided low-latency delivery, it required maintaining custom Lambda infrastructure.

### Method Comparison

| Method | Latency | Maintenance | Cost | Best For |
|---|---|---|---|---|
| **Firehose** | 1-5 min | None (managed) | Firehose + data transfer | General CloudWatch logs (recommended) |
| **S3 ingestion** | Minutes | Low | S3 storage + transfer | Historical logs, S3-native services |
| **Lambda log collection** | Seconds | None | Included with Lambda Layer | Lambda function logs |
| **CloudWatch-subscription Lambda forwarder** | Seconds | High (deprecated) | Lambda invocations | **Do not use for new CloudWatch forwarding** — this row says nothing about S3 direct ingestion |

<a id="filtering-strategies"></a>

## 4. Filtering at Source vs Dynatrace

A critical design decision is **where** to filter logs: at the cloud provider level or within Dynatrace.

### Comparison

| Aspect | Filter at Source (CloudWatch) | Filter in Dynatrace (OpenPipeline) |
|---|---|---|
| **Cost** | Reduces ingestion volume and DPS/DDU cost | Full volume ingested, higher DPS/DDU cost |
| **Flexibility** | Limited pattern matching | Full DQL-based processing |
| **Data loss risk** | Filtered logs are not recoverable | All logs retained (can filter at query time) |
| **Latency** | Immediate (before forwarding) | At ingestion (OpenPipeline processing) |
| **Maintenance** | Subscription filters per log group | Centralized OpenPipeline rules |

### Recommended Hybrid Approach

1. **Source-level (CloudWatch):** Filter out known noise (health checks, debug logs in production)
2. **OpenPipeline:** Enrich, parse, route, and selectively discard or downsample
3. **Query-time:** Use DQL filters for ad-hoc analysis

### Common Source-Level Filters

| Log Group | Filter Pattern | Rationale |
|---|---|---|
| `/aws/lambda/*` | `?"ERROR" ?"WARN" ?"CRITICAL"` | Skip DEBUG/INFO for Lambda |
| `/ecs/service/*` | `""` (all) | Forward all application logs |
| `/aws/rds/*` | `?"error" ?"slow query"` | Focus on errors and slow queries |
| ALB access logs | `[w1, w2, w3, w4, w5, w6, w7, w8, status_code >= 400, ...]` | Only 4xx/5xx responses (`elb_status_code` is field 9) |

ALB writes access logs to an S3 bucket, not to CloudWatch Logs, so the ALB pattern applies only where those logs reach a CloudWatch log group; logs that stay in S3 take the S3 path in § 3.

> <sub>**Sources:** [Access logs for your Application Load Balancer (AWS docs)](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html) — *"elb_status_code"* is field 9 in the access log entry syntax, and the load balancer *"stores them in the Amazon S3 bucket that you specify"*.</sub>

<a id="openpipeline"></a>

## 5. OpenPipeline Processing

Once cloud logs reach Dynatrace, OpenPipeline processes them before storage in Grail.

### Common OpenPipeline Operations for Cloud Logs

| Operation | Purpose | Example |
|---|---|---|
| **Parse** | Extract structured fields from unstructured logs | Parse JSON, extract IP addresses |
| **Route** | Send logs to specific Grail buckets | Route Lambda logs to `lambda_logs` bucket |
| **Enrich** | Add metadata fields | Add `cloud.provider: aws`, `environment: prod` |
| **Filter/Drop** | Discard noisy log lines | Drop health check entries |
| **Transform** | Modify field values | Normalize severity levels |

### Example Pipeline Logic

![Example OpenPipeline logic for AWS cloud logs](images/07-openpipeline-cloud-log-logic.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Step | Rule |
|------|------|
| Processing | Parse JSON content (if JSON) |
| Processing | Extract `log_group` and `log_stream` from attributes |
| Processing | Add `cloud.provider = "aws"` |
| Processing | Drop if content matches the health-check pattern |
| Bucket assignment | `/aws/lambda/*` → bucket `lambda_logs` |
| Bucket assignment | `/ecs/*` → bucket `application_logs` |
| Bucket assignment | `/aws/rds/*` → bucket `database_logs` |
For environments where SVG doesn't render
-->

<a id="querying-logs"></a>

## 6. Querying Cloud Logs

### All CloudWatch-Sourced Logs

```dql
// Recent logs from AWS (last hour)
//
// Corrected 08/12/2026: `contains(log.source, "aws")` returned nothing while 262,723 AWS log
// records sat in the window — CloudWatch-forwarded logs carry the log GROUP in aws.log_group. On the
// validation tenant log.source was empty for all of them (12/05/2026: 10,278 of 10,278 in 1 h). Select on the
// provider field instead.
fetch logs, from:-1h
| filter cloud.provider == "aws"
| fieldsKeep timestamp, content, aws.log_group, log.source, loglevel
| sort timestamp desc
| limit 20
```

### Log Volume by Log Group

```dql
// CloudWatch log volume by log group over the last 24 hours
// Scoped to AWS logs: an unscoped version read about 52 GB per run on the validation tenant.
// CloudWatch-forwarded logs carry the log group in aws.log_group; on the validation tenant
// log.source was empty for all of them (12/04/2026), so grouping by it returned one row.
fetch logs, from:-24h
| filter cloud.provider == "aws"
| summarize log_count = count(), by:{aws.log_group}
| sort log_count desc
| limit 15
```

### Error Log Trend Over Time

```dql
// AWS error logs per hour over the last 24 hours
fetch logs, from:-24h
| filter cloud.provider == "aws"
// status == "ERROR" also counts SEVERE, CRITICAL and FATAL logs; loglevel == "ERROR" misses them
| filter status == "ERROR"
| makeTimeseries error_count = count(default: 0), interval:1h
```

### Top Error Messages

```dql
// Most frequent AWS error log messages in the last 6 hours
fetch logs, from:-6h
| filter cloud.provider == "aws"
// status == "ERROR" also counts SEVERE, CRITICAL and FATAL logs; loglevel == "ERROR" misses them
| filter status == "ERROR"
| summarize error_count = count(), by:{content}
| sort error_count desc
| limit 10
```

### Log Volume by Kubernetes Namespace

```dql
// Log volume by Kubernetes namespace over the last 6 hours
fetch logs, from:-6h
| filter isNotNull(k8s.namespace.name)
| summarize log_count = count(), by:{k8s.namespace.name, loglevel}
| sort log_count desc
| limit 20
```

<a id="cost-optimization"></a>

## 7. Cost Optimization

Log ingestion is typically the largest cost driver in cloud monitoring. Optimization is critical.

### Cost Impact by Layer

| Layer | Cost Type | Optimization Lever |
|---|---|---|
| **CloudWatch** | Per GB ingested and per GB-month stored (for example $0.50 and $0.03 in us-east-1 for standard logs — check AWS pricing for your region) | Reduce log retention, filter at source |
| **Firehose** | Per GB ingested (check AWS pricing for your region) | Buffer settings, compression |
| **Dynatrace** | DPS/DDU per GB ingested | Source filtering, OpenPipeline drop rules |
| **Grail storage** | DPS/DDU per GB stored x retention | Bucket-level retention policies |

### Optimization Strategies

| Strategy | Where | Complexity |
|---|---|---|
| **Drop debug/trace logs at source** (subscription filter pattern) | AWS | Low |
| **Filter health checks at source** | AWS | Low |
| **Drop remaining noise** with a *Drop record* processor | OpenPipeline | Low |
| **Store low-value logs in a shorter-retention bucket** | OpenPipeline bucket assignment | Medium |
| **Compress Firehose payloads** | AWS | Low |

How much each saves depends entirely on your log mix. In community practice, dropping debug and trace logs at the source is usually the largest single lever — measure your own split first (`fetch logs, from:-24h | filter cloud.provider == "aws" | summarize n = count(), by:{loglevel}`). OpenPipeline has no sampling processor for logs; anything you do not want stored is dropped, not sampled.

The split needs a parsed `loglevel`: *"Your AWS logs are ingested by default with loglevel and status set to NONE."* Until a parsing pipeline runs, every AWS log counts under `NONE`. *"Dynatrace offers built-in technology bundles that you can set up in OpenPipeline to parse your logs as they're ingested and enrich these attributes accordingly."*

> <sub>**Sources:** [Advanced AWS logs use cases (DT docs)](https://docs.dynatrace.com/docs/ingest-from/amazon-web-services/ingest-telemetry/aws-logs/cloudwatch-logs-via-firehose/advanced-aws-logs-use-cases) — *"Your AWS logs are ingested by default with loglevel and status set to NONE."* and *"Dynatrace offers built-in technology bundles that you can set up in OpenPipeline to parse your logs as they're ingested and enrich these attributes accordingly."*</sub>

### Monitoring Your Log Costs

```dql
// CloudWatch log volume trend by hour over the last 7 days
// Scoped to AWS logs, the subject of this notebook. A 7-day scan of the logs table is billed by
// bytes read, and an unfiltered version of this cell read hundreds of GB on the validation tenant.
// For a trend you look at every day, extract a metric in OpenPipeline instead (FAQ-09).
fetch logs, from:-7d
| filter cloud.provider == "aws"
| makeTimeseries log_count = count(default: 0), interval:1h
```

```dql
// Top 10 CloudWatch log groups by volume over the last 24 hours
fetch logs, from:-24h
| filter cloud.provider == "aws"
| summarize log_count = count(), by:{aws.log_group}
| sort log_count desc
| limit 10
```

<a id="summary"></a>

## 8. Summary and Next Steps

### Key Takeaways

- **Amazon Data Firehose** is the recommended approach for AWS CloudWatch log ingestion — fully managed, auto-scaling, no custom code
- The legacy **CloudWatch-subscription** Lambda forwarder (`dynatrace-aws-log-forwarder`) is **deprecated** — migrate existing CloudWatch deployments to Firehose. This is **not** a blanket rule against Lambda-based forwarding: the **S3 direct-ingestion** forwarder (SaaS 1.344) is a separate, supported component — see §3
- **Filter at the source** (CloudWatch subscription filters) to reduce costs before logs reach Dynatrace
- Use **OpenPipeline** for enrichment, routing, and fine-grained filtering within Dynatrace
- **Monitor log volume** regularly to prevent cost surprises
- Apply similar patterns for **Azure (Event Hub)** and **GCP (Pub/Sub)** log forwarding

### Next Steps

- **CLOUD-08: Multi-Cloud Patterns** — Unified log analysis across providers
- See the **OPLOGS notebook series** for deep dive into OpenPipeline log processing
- See the **OPMIG notebook series** for migrating from classic logs to OpenPipeline

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
