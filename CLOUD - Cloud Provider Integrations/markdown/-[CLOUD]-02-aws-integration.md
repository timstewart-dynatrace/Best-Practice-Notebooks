# CLOUD-02: AWS Integration

> **Series:** CLOUD — Cloud Provider Integrations | **Notebook:** 2 of 8 | **Created:** March 2026 | **Last Updated:** 12/29/2026

## Overview

This notebook covers how to set up and optimize Dynatrace's AWS integration. You will learn about IAM role-based and key-based authentication, which AWS services are supported, how to query AWS entities and metrics, and strategies for managing API costs.

---

## Table of Contents

1. [Authentication Methods](#authentication-methods)
2. [Supported AWS Services](#supported-services)
3. [Enabling Service Monitoring](#enabling-monitoring)
4. [Querying AWS Entities](#querying-aws-entities)
5. [AWS Metrics with DQL](#aws-metrics)
6. [Metric Availability and Delays](#metric-delays)
7. [CloudWatch Metric Streams via Firehose](#metric-streams-firehose)
8. [Cost Optimization](#cost-optimization)
9. [Related Resources](#related-resources)
10. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Dynatrace Environment** | SaaS with Grail (the DQL cells do not run on Dynatrace Managed) |
| **Permissions** | `storage:metrics:read`, `storage:entities:read` + `storage:smartscape:read`, `settings:objects:read`, `settings:objects:write`, `storage:buckets:read` (Grail IAM permissions) |
| **AWS Account** | With IAM permissions for Dynatrace integration |
| **Connection** | Clouds app direct connection (recommended) or Environment ActiveGate (classic) |
| **Prior Knowledge** | CLOUD-01 fundamentals |

<a id="authentication-methods"></a>

## 1. Authentication Methods

Dynatrace AWS integration is **role-based** today. Key-based (access key + secret) authentication is **no longer available for new credentials**; existing key-based credentials keep working, and Dynatrace recommends switching them to role-based authentication. New AWS connections must use IAM role assumption.

### Current — IAM Role via CloudFormation (Clouds App)

This is the default and recommended path. The Clouds App onboarding wizard generates a CloudFormation template that creates the Dynatrace monitoring IAM role inside the customer's AWS account, configures the trust policy so Dynatrace SaaS can `sts:AssumeRole` into it, and registers the connection.

- **No long-lived AWS credentials are stored in Dynatrace** — the stack creates the IAM monitoring role, and it stores the Dynatrace platform tokens in AWS Secrets Manager in your account: *"store Dynatrace platform tokens in Secret Manager"*
- **Trust is bound to the Dynatrace account** — the stack creates a *"Dynatrace monitoring role with trust relationship to Dynatrace account"*. (The classic role-based connection also asks for an external ID — AWS's guard against the [confused-deputy](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html) problem; the new-connection page does not mention one.)
- **Cross-account monitoring** works via additional trust policies on each monitored account's role
- **Connection health** in the Clouds App reflects whether the SaaS platform was able to successfully assume the role

### Legacy — Key-Based Authentication (Deprecated)

Existing connections that use an IAM-user access key + secret continue to function but should be migrated:

- New tenants cannot create key-based connections
- IAM-user access keys are long-lived, manually rotated, and are a known credential-exposure risk
- **Exception:** key-based authentication remains allowed only for AWS GovCloud and China partitions, which the Clouds app does not support

> **Migration:** if you still have key-based connections, plan their conversion to role-based via the Clouds App onboarding. Old connections will remain monitored but new services or regions should be added to a fresh role-based connection.

### Separate Surface — AWS Connector for Workflows

The **AWS Connector** used by Workflow actions (the `aws_*` action set) is a different integration with its own credential model — it authenticates via OpenID Connect (OIDC) or cross-account role assumption. Its **legacy connection schema is deprecated effective March 31, 2026** — Workflow customers must migrate to the enhanced connection schema. This deprecation is scoped to the Workflows connector and does **not** affect Clouds App AWS connections used for telemetry ingestion.

### IAM Permissions

The Dynatrace monitoring role uses a **scoped read-only policy** authored as part of the CloudFormation stack — not the AWS-managed `ReadOnlyAccess` policy. The exact policy is defined inside the nested template `da-aws-nested-integration.yaml` that the Clouds App wizard generates. In community practice, teams review this nested template as part of the security-review workflow described in §7.3.1 Path A — and re-review it, because its permission scope evolves per Dynatrace release.

> **Practical note:** the role does not need write permissions for monitoring. If your security team requires a custom least-privilege policy in place of the Dynatrace-generated one, derive it from the nested template and pin it via your IaC pipeline. Re-verify after each Dynatrace release that adds new monitored services — additional services usually need new `Describe*` / `List*` permissions.

> <sub>**Sources:**</sub>
> - <sub>[Monitor AWS with CloudWatch metrics (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/cloudwatch-metrics) — *"Under Token, select Copy to copy the token (External ID)"*, *"Only role-based access can be used. Key-based authorization is no longer available for new credentials. For existing key-based credentials, you can keep using keys indefinitely."* and *"Key-based authentication is allowed only for AWS GovCloud and China partitions."*</sub>
> - <sub>[Create AWS connection via Settings (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/create-your-first-connection/via-settings-app) — *"GovCloud and China partitions are not supported"*, *"store Dynatrace platform tokens in Secret Manager"* and *"Dynatrace monitoring role with trust relationship to Dynatrace account"*</sub>
> - <sub>[Manage your AWS connections (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/manage-connections/via-settings-app)</sub>
> - <sub>[Set up AWS Connector for Workflows (DT docs)](https://docs.dynatrace.com/latest/operate/aws/aws-workflows-setup) — March 31 2026 legacy-schema deprecation</sub>

<a id="supported-services"></a>

## 2. Supported AWS Services

Dynatrace monitors 80+ AWS services. Key services include:

| Category | Services |
|---|---|
| **Compute** | EC2, Lambda, ECS, EKS, Elastic Beanstalk |
| **Storage** | S3, EBS, EFS |
| **Database** | RDS, DynamoDB, ElastiCache, Redshift, Aurora |
| **Networking** | ELB/ALB/NLB, CloudFront, Route 53, API Gateway, VPC |
| **Application** | SQS, SNS, Step Functions, Kinesis, EventBridge |
| **Container** | ECS, EKS |
| **AI/ML** | SageMaker, Bedrock |

### Service Monitoring Granularity

| Service | Entity Type | Metric Interval | Key Metrics |
|---|---|---|---|
| EC2 | `dt.entity.ec2_instance` | 5 min | CPU, network, disk, status checks |
| Lambda | `dt.entity.aws_lambda_function` | 1 min | Invocations, duration, errors, throttles |
| RDS | `dt.entity.relational_database_service` | 5 min | CPU, connections, read/write latency |
| S3 | Custom device | 1 day | Bucket size, object count, requests |
| Classic Load Balancer (ELB) | `dt.entity.elastic_load_balancer` | 1 min | Request count, latency, HTTP errors |

### Entity Type Notation

Two notation systems for AWS entities coexist in Dynatrace today:

| Surface | Notation | Example |
|---|---|---|
| **Classic entities API** (`fetch dt.entity.*`) | Lowercase, underscored | `dt.entity.ec2_instance`, `dt.entity.aws_lambda_function` |
| **Smartscape 2.0 / Grail** (`smartscapeNodes`) | Uppercase, from CloudFormation resource types with `::` → `_` | `AWS_EC2_INSTANCE`, `AWS_LAMBDA_FUNCTION` |

Both work today. The §4 queries use the classic form, except the RDS query, which is Smartscape-first because the classic type can return nothing on Clouds-app connections. Each classic cell names its Smartscape node type.

> <sub>**Sources:** [All AWS cloud services (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-all-services), [AWS topology (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/ingest-telemetry/aws-topology) — verbatim: *"Smartscape node types for AWS follow the CloudFormation resource type notation, making all letters uppercase and substituting :: with _"*, [AWS supported services API (DT docs)](https://docs.dynatrace.com/latest/reference/api-config-v1/aws-credentials-configuration/aws-supported-services-get).</sub>

<a id="enabling-monitoring"></a>

## 3. Enabling Service Monitoring

### Connection Methods

**Recommended: Clouds App (single AWS account)**

The Clouds App is the modern onboarding path for SaaS tenants. It is **polling-based** (CloudWatch API per region) — for push-based metric ingestion, see §7.

1. Open the **Clouds app** → **Create Connection** → **AWS (New)**
2. Enter connection name, AWS Account ID, and the **monitored regions** (`us-east-1` is required for global AWS resources)
3. Pick a path:
   - **Recommended** — opinionated, immutable defaults; fastest onboarding
   - **Advanced (Fine-Grained)** — full control over metrics, logs, tags, and enrichment (in community practice, the usual choice for production tenants)
4. Generate **Platform Tokens** (the wizard auto-creates the Service Users and mints two tokens — one for settings management, one for telemetry ingestion). **No classic API token is needed for the Clouds App.**
5. Deploy the CloudFormation stack:
   - If you have AWS access — open the CFN template via the direct link
   - If you don't — use **Copy Link** to hand the deployment URL to the AWS admin

**AWS Organizations (multi-account)**

For org-wide onboarding, use the **Settings app** (not the Clouds App) to create an organization-monitoring configuration. Requires an AWS Organizations delegated admin with permission to run StackSets in the management region. See the [Onboard AWS Organizations](https://docs.dynatrace.com/latest/ingest/amazon-web-services/aws-organizations) docs.

**Classic: Settings UI / ActiveGate polling**

For Managed deployments or environments with strict network requirements, the classic Settings-based AWS connection is still supported (Settings → Cloud and virtualization → AWS → **Connect new instance**). Settings is not only the classic path: new connections are also created there — *"Go to Collect and capture > Cloud and virtualization > AWS and select New connection"*.

### Advanced-Path Configuration Surface

The Advanced path exposes fine-grained controls. The table below combines the documented settings with community observation of the Clouds app UI; exact UI labels evolve — verify against your tenant.

| Control | What it does |
|---|---|
| **CloudWatch Metrics scope** | Choose ingestion mode per service: **Recommended** (DT-curated essentials), **Recommended + Custom** (essentials plus tenant-specified metric keys / dimensions), or **Auto-Discovery** (poll all available metrics, then narrow down) |
| **CloudWatch Logs** | Enable log ingestion per region; toggleable post-onboard by updating the CFN stack. Delivered via Kinesis Data Firehose subscriptions — see CLOUD-07. Note the scope: this control covers logs flowing *through CloudWatch*. Logs **already resident in S3** take a separate **direct-ingestion** path (a Dynatrace-maintained Lambda forwarder, available from SaaS 1.344) that bypasses CloudWatch and Firehose entirely — see CLOUD-07 §3 |
| **Tag Enrichment** | All AWS tags are collected by default. This control selects which tags propagate to logs / metrics / spans / events as dimensions |
| **Tag-Based Filtering** | Include / exclude resources from monitoring based on AWS tag predicates — scope to specific workloads or teams |
| **Dynatrace Attribute Enrichment** | Map AWS tag values onto Dynatrace native attributes such as `dt.security_context`, `dt.cost.product`, `dt.cost.costcenter` — enables IAM segments and cost-allocation dashboards driven by AWS-side metadata. **Enrichment configured inside a connection is moving to a central ingest-time configuration** — see the note below |
| **EventBridge events** | Capture AWS events via EventBridge API destinations (region-availability dependent) |

> **In community practice:** start with Recommended; promote to Recommended + Custom when you know the specific metric keys you need; reserve Auto-Discovery for discovery / scoping exercises, then trim back. Auto-Discovery left on indefinitely inflates DDU and CloudWatch API cost.

> **Where enrichment lives is changing.** Tag and attribute enrichment rules configured *inside* a cloud connection are being replaced by a **central ingest-time enrichment configuration**, so the same rules are defined once and apply across connections rather than being embedded in each. Before you switch a connection over, check whether it still carries embedded enrichment rules.
>
> This does not change what to enable — the Advanced path remains the right posture for production tenants, and `dt.security_context` / `dt.cost.*` mapping is still what makes IAM segments and cost allocation work. What changes is *where you define it*. You don't recreate the rules by hand: the first time you turn on *Use new unified enrichment settings* for a connection, its existing enrichment rules are migrated to central configuration automatically, with no separate migration step (the toggle for existing connections is available from SaaS 1.349). Classic AWS connections themselves are recreated rather than converted when moving to the latest Dynatrace — see CLOUD-01 §2.

### Service Selection Strategy

Rather than enabling every supported service (80+ at the time of writing — the catalog grows with each Dynatrace release, so check the supported-services list for the current count), start with the services your applications depend on:

| Tier | Services to Enable | Rationale |
|---|---|---|
| **Tier 1 (Always)** | EC2, ELB, RDS, Lambda | Core infrastructure |
| **Tier 2 (Common)** | S3, SQS, SNS, DynamoDB, ECS/EKS | Application dependencies |
| **Tier 3 (As Needed)** | CloudFront, Route 53, Kinesis, Step Functions | Edge/workflow services |
| **Tier 4 (Selective)** | SageMaker, Bedrock, IoT | Specialized workloads |

### Discovery Questions (Before Onboarding)

- In which AWS regions are the customer's resources and signals located?
- Do they have an existing tagging strategy? Which tags should propagate as Dynatrace dimensions? Which tags map to `dt.security_context` / `dt.cost.*`?
- Single AWS account, or multiple accounts via AWS Organizations?
- Does the Dynatrace administrator have AWS console access, or will deployment be handed off?

### Multi-Account Patterns at Scale

Beyond the single-account / AWS Organizations choice at onboarding, **in community practice** three layered patterns emerge for tenants running many accounts — none is ranked by Dynatrace-published guidance:

| Pattern | When to use | Key mechanic |
|---|---|---|
| **One organization-level monitoring configuration** | Single org, &lt;50 accounts, shared monitoring posture | Delegated admin role + Org-wide StackSets push the monitoring role into all member accounts; each onboarded member account gets its own connection from the template |
| **One monitoring configuration per Organizational Unit (OU)** | Mixed regulated/non-regulated workloads, distinct DT tenants per business unit | StackSet target = OU rather than the whole org; each member account in the OU gets its own connection from the OU-level template |
| **Hybrid: organization-level configuration for telemetry + per-account connection for sensitive workloads** | A small subset of accounts need stricter scope (different IAM policy, different log destination, different region set) | The organization-level configuration covers the long tail; targeted single-account connections override for the exception cases |

> **What the organization object is.** With AWS Organizations onboarding, the organization or OU is a monitoring-configuration template, not one connection: *"Each onboarded member account maintains its own dedicated AWS connection with a dedicated monitoring configuration"*, and *"Updates made to the AWS organization or organization OU level monitoring configuration template don't automatically propagate to member accounts' monitoring configurations that have already been onboarded."*

**Connection cap.** *"A single Dynatrace environment allows up to 500 connections. If you need to exceed this, please contact Dynatrace support for more information."* Each onboarded member account has its own connection, so the cap counts accounts.

> **In community practice**, the organization-level configuration with OU-targeted StackSets reaches an acceptable rollout cadence for tenants in the 50–500 account range — each new account joining an OU gets the monitoring role within a single Org reconcile cycle. Above ~500 accounts, expect StackSet drift to become a regular operational concern; tenants that scale further typically split into per-OU monitoring configurations.

**AWS Cost Categories ↔ `dt.cost.product` mapping.** If your AWS organization uses [AWS Cost Categories](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-cost-categories.html) for chargeback, mirror the Cost Category dimension into `dt.cost.product` via Dynatrace Attribute Enrichment in §3's Advanced path. Result: a single dimension joins AWS billing data to Dynatrace cost and capacity dashboards without per-team mapping logic on either side. This mirroring is community practice rather than a documented Dynatrace pattern; verify the dimension naming with your FinOps team before rolling out.

### EventBridge — Ingesting AWS Events into Davis

The Clouds App's **EventBridge** option (Advanced path) registers an [EventBridge API destination](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-api-destinations.html) pointing at the Dynatrace event-ingest endpoint. Once configured, AWS service events (EC2 state changes, EBS volume modifications, RDS failovers, GuardDuty findings, etc.) flow into Dynatrace as events in the `events` table and can drive Davis problems, trigger Workflows, or feed dashboards.

| Step | What happens |
|---|---|
| **1. Enable in Clouds App** | Advanced path → EventBridge option (region-availability dependent) |
| **2. EventBridge rule** | The wizard creates rule(s) matching the AWS event patterns you select |
| **3. API destination** | Routes matched events to the Dynatrace event-ingest endpoint with the connection's Platform Token |
| **4. Ingest into Grail** | Events land in the `events` table with `dt.da.source == "aws-event-ingest"`, queryable via `fetch events \| filter dt.da.source == "aws-event-ingest"` |
| **5. Davis / Workflows** | Use the events as Davis problem triggers or in Workflow actions |

> **In community practice**, EventBridge ingestion is most valuable for **security and operational signals AWS already produces** (GuardDuty, Inspector, Health Dashboard, AutoScaling) rather than for application telemetry — application events are better generated directly by your code and pushed to OneAgent or the Business Events API.


> <sub>**Sources:** [Create AWS connection via Settings (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/create-your-first-connection/via-settings-app) — *"Go to Collect and capture > Cloud and virtualization > AWS and select New connection"*, [Monitor AWS with CloudWatch metrics (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/cloudwatch-metrics) — *"Go to Settings > Cloud and virtualization > AWS"*, [Onboard AWS Organizations (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/aws-organizations), [AWS Cost Categories (AWS docs)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-cost-categories.html), [EventBridge API destinations (AWS docs)](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-api-destinations.html), [Events in Amazon EventBridge (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/ingest-telemetry/aws-events) — *"fetch events | filter dt.da.source == "aws-event-ingest""*, [SaaS 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344) — *"Rollout start: July 29, 2026"*, [SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349) — *"Rollout start: October 27, 2026"*.</sub>

### Tagging this producer — primary Grail tags

The connection already writes `aws.account.id` and `aws.region` on everything it ingests. Dynatrace: *"If filtering, routing, and access control at the account or region level cover your use case, there's nothing else to do."* For team, stage or cost tags, AWS data needs up to three rules, because each rule type reaches only its own producer:

| Data | Rule | Scope |
|---|---|---|
| Cloud metrics, cloud logs and AWS Smartscape nodes from the connection | **AWS tag** rule. Target **Cloud tag** forwards the tag as `aws.tags.<key>`; target *Security context*, *Cost center* or *Cost product* writes that primary field directly | AWS account |
| The same data, as `primary_tags.<key>` | OpenPipeline **primary Grail tag** rule with two source fields, `aws.tags.<key>` (telemetry) and `` `tags:aws`[<key>] `` (Smartscape nodes), and the matching condition `isNull(primary_tags.<key>)` | OpenPipeline > Primary Grail tags |
| OneAgent data from an EC2 instance | **Host/Process property** rule with the AWS tag as source (OneAgent 1.343+ for host data, 1.353+ for injected processes). Turn on instance tags in instance metadata first | Host group |

> **OneAgent 1.349 (rollout from 11/09/2026) — breaking change for the Host/Process property route.** The [OneAgent 1.349 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-349) say: *"In the Host/process property rules dropdown, the aws.tags and azure.tags based rules will temporarily no longer work as sources or in conditions for injected processes. Full cloud tags support, which brings that functionality back, is planned for a future release."* OneAgent updates roll out over weeks, so check the version your hosts run before relying on this route for data from injected processes; for data from the host itself (OS agent), the route works from OneAgent 1.343, and the 1.349 change does not apply to it. For injected processes, plan on OneAgent 1.353 or later: the [OneAgent enrichment page (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-oneagent), updated 12/16/2026, lists `aws.tags.<key>` and `azure.tags.<key>` from OneAgent 1.343 for the OS agent, but from 1.353 for code modules. The [OneAgent 1.353 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-353) plan its rollout from January 12, 2027. For injected processes on OneAgent 1.349 and later, until your hosts run 1.353, the [OneAgent 1.351 release notes (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-351) give the action plan: *"Use a custom value or a different supported source in Host/process property rules."*

Three details decide whether it works:

- **The second step exists because the first can't target a primary tag yet.** *"Primary tag isn't yet available as a Target for AWS tag rules, which is why this step needs the OpenPipeline rule."*
- **Keep the `isNull` condition.** *"The default condition is true, which overwrites values other sources already set"* — a Lambda function's `DT_TAGS` (CLOUD-04) or the Operator's pod tags (CLOUD-03).
- **Connection rules never reach OneAgent.** *"Cloud rules apply only to data that arrives through the cloud connection, so OneAgent on a cloud VM doesn't evaluate them."* Without the host-group rule, an EC2 instance's cloud metrics carry the team while its spans and logs do not.

**Version and connection type.** Central configuration for cloud tags is available from SaaS 1.348. It *"applies to new cloud connections only"*; on an existing connection, *"The toggle for existing connections is available starting with Dynatrace version 1.349."* Until then, tag enrichment configured on the AWS connection itself remains the working path: *"For now, you can configure tag enrichment either on the AWS connection or through central enrichment configuration."*

**Rule limits and ready-made alerts (SaaS 1.352).** Starting with Dynatrace version 1.352, *"Cloud type rules (AWS tag, Azure tag, GCP label/tag) are limited to 20 rules in total."* *"The change does not affect existing rules. The new restrictions apply only when you create or edit rules."* The same release adds: *"Dynatrace now activates ready-made alerts when you onboard a new cloud connection."* SaaS 1.352 rolls out in stages from December 1, 2026. Verify it has reached your tenant before relying on either change. SaaS 1.353, rolling out from December 14, 2026, changes the cloud-rule limit again: *"Up to 30 cloud rules may be created per scope and cloud type (previous limit: 20 rules across all cloud types)."* *"Up to 20 rules per scope and cloud type may have a Cloud Tag target."* Until 1.353 reaches your tenant, the 1.352 limit applies; check your tenant's version before sizing against either.

FAQ-26 § 5 has the producer-by-producer model, and MZ2POL-10 the enrichment ladder these rules sit on.

> <sub>**Sources:**</sub>
> - <sub>[Enrich AWS telemetry with primary Grail fields and tags (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-domain-aws) — *"This page applies to new cloud connections only."*, *"If filtering, routing, and access control at the account or region level cover your use case, there's nothing else to do."* *"The toggle for existing connections is available starting with Dynatrace version 1.349."*, *"The first time you turn on the toggle, your existing connection-based tag enrichment is migrated to central configuration in the background."*, *"This one-time migration happens automatically, with no separate migration step."* and *"For now, you can configure tag enrichment either on the AWS connection or through central enrichment configuration."*</sub>
> - <sub>[SaaS 1.348 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-348) — *"Rollout start: October 12, 2026"*; [SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349) — *"Rollout start: October 27, 2026"*</sub>
> - <sub>[Apply primary Grail tags across an example AWS estate (DT docs)](https://docs.dynatrace.com/latest/administer/tags/tags-example-end-to-end-aws) — *"Primary tag isn't yet available as a Target for AWS tag rules, which is why this step needs the OpenPipeline rule."*, *"Cloud rules apply only to data that arrives through the cloud connection, so OneAgent on a cloud VM doesn't evaluate them."*, *"The default condition is true, which overwrites values other sources already set"* and *"Access to instance tags in instance metadata is off by default in AWS, so enable it on the instance first."*</sub>
> - <sub>[SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Rollout start: December 1, 2026"*, *"Cloud type rules (AWS tag, Azure tag, GCP label/tag) are limited to 20 rules in total."*, *"The change does not affect existing rules. The new restrictions apply only when you create or edit rules."* and *"Dynatrace now activates ready-made alerts when you onboard a new cloud connection."*</sub>
> - <sub>[SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — *"Rollout start: December 14, 2026"*, *"Up to 30 cloud rules may be created per scope and cloud type (previous limit: 20 rules across all cloud types)."* and *"Up to 20 rules per scope and cloud type may have a Cloud Tag target."*</sub>

<a id="querying-aws-entities"></a>

## 4. Querying AWS Entities

### List All EC2 Instances

> <sub>**Sources:** [DQL fetch reference (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/data-source-commands#fetch), [Entity model (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary/dt-entities). Entity types verified at [All AWS cloud services (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-all-services).</sub>

```dql
// List all EC2 instances with their names and instance types
//
// Corrected 08/12/2026: awsAvailabilityZone DOES NOT EXIST on dt.entity.ec2_instance and made the
// whole cell fail with FIELD_DOES_NOT_EXIST. The model carries awsVpcName / awsInstanceId / amiId /
// awsSecurityGroup / publicIp / localIp — there is no availability-zone attribute. Confirm with:
//   fetch dt.semantic_dictionary.models | filter name == "dt.entity.ec2_instance" | fields fields
fetch dt.entity.ec2_instance, from:-7d
| fields id, entity.name, tags, awsInstanceType, awsVpcName, awsInstanceId
| sort entity.name asc
| limit 20

// Time range required (corrected 08/12/2026): dt.entity.* is an event-LOOKBACK view — it returns
// only entities SEEN in the query window, not the standing inventory. Without an explicit from:
// this counted 5 of 13 EC2 instances against the notebook default window and looked correct.
// Smartscape note (dt.entity.* is deprecated but still functional): this resource IS a Smartscape
// node — AWS_EC2_INSTANCE, AWS_RDS_DBINSTANCE, AZURE_MICROSOFT_COMPUTE_VIRTUALMACHINES,
// AZURE_MICROSOFT_WEB_SITES (CloudFormation / ARM type, uppercased). On Clouds-app connections the
// classic dt.entity.* type can under-count or return nothing for the same estate (validation
// tenant 09/24/2026: RDS 0 classic vs 3 Smartscape; EC2 6 vs 25 running). Prefer the Smartscape
// query.
```

### Count EC2 Instances by Instance Type

```dql
// Count EC2 instances grouped by instance type
fetch dt.entity.ec2_instance, from:-7d
| summarize instance_count = count(), by:{awsInstanceType}
| sort instance_count desc

// Time range required (corrected 08/12/2026): dt.entity.* is an event-LOOKBACK view — it returns
// only entities SEEN in the query window, not the standing inventory. Without an explicit from:
// this counted 5 of 13 EC2 instances against the notebook default window and looked correct.
// Smartscape note (dt.entity.* is deprecated but still functional): this resource IS a Smartscape
// node — AWS_EC2_INSTANCE, AWS_RDS_DBINSTANCE, AZURE_MICROSOFT_COMPUTE_VIRTUALMACHINES,
// AZURE_MICROSOFT_WEB_SITES (CloudFormation / ARM type, uppercased). On Clouds-app connections the
// classic dt.entity.* type can under-count or return nothing for the same estate (validation
// tenant 09/24/2026: RDS 0 classic vs 3 Smartscape; EC2 6 vs 25 running). Prefer the Smartscape
// query.
```

### List Lambda Functions

```dql
// List all monitored Lambda functions
//
// Corrected 08/12/2026: the runtime attribute is awsRuntime, not awsLambdaFunctionRuntime — the
// latter does not exist and failed the cell with FIELD_DOES_NOT_EXIST.
fetch dt.entity.aws_lambda_function, from:-7d
| fields id, entity.name, tags, awsRuntime, awsMemorySize, awsTimeout
| sort entity.name asc
| limit 20

// Time range required (corrected 08/12/2026): dt.entity.* is an event-LOOKBACK view — it returns
// only entities SEEN in the query window, not the standing inventory. Without an explicit from:
// this counted 5 of 13 EC2 instances against the notebook default window and looked correct.

// Smartscape note (dt.entity.* is deprecated but still functional): AWS Lambda functions ARE
// modeled on Smartscape as smartscapeNodes "AWS_LAMBDA_FUNCTION", but the classic aws* attribute
// fields differ there — inspect smartscapeNodes "AWS_LAMBDA_FUNCTION" | limit 1 for the node
// field names. Keep the classic query above until the fields are mapped.
```

### List RDS Instances

```dql
// List all monitored RDS instances (Smartscape)
// On Clouds-app connections the classic dt.entity.relational_database_service type can return
// nothing for the same estate (validation tenant: 0 classic vs 3 Smartscape nodes, 09/24 and
// 10/02/2026), so the Smartscape node is the primary query. A misspelled node type returns zero
// rows with no warning — check the type against an existing node before trusting an empty result.
smartscapeNodes "AWS_RDS_DBINSTANCE", from:-30d
| fields id, name, tags
| sort name asc
| limit 20

// Classic alternative (dt.entity.* is deprecated but still functional; may under-count):
// fetch dt.entity.relational_database_service, from:-30d
// | fields id, entity.name, tags
// | sort entity.name asc
// | limit 20
```

### Governance Pattern — Find Resources Missing a Required Tag

A common operational pattern: identify AWS resources that haven't been onboarded into your tagging governance scheme. This becomes a recurring dashboard tile or a Davis-triggered Workflow.

```dql
// Find EC2 instances missing the required cost-allocation tag
//
// Corrected 08/12/2026. Two defects: (1) tags is an ARRAY of "key:value" strings, not a map, so
// tags[`dt.cost.product`] failed with INNER_FIELD_OF_FIELD_DOES_NOT_EXIST; (2) the null-safe half
// matters — an entity with NO tags at all has tags == null, and iAny(...) over null yields null,
// which `not` leaves null and the filter silently drops. Without the isNull() arm this reported
// 0 untagged instances while all 13 were in fact untagged.
fetch dt.entity.ec2_instance, from:-7d
| filter isNull(tags) or not iAny(startsWith(tags[], "dt.cost.product:"))
| fields id, entity.name, awsVpcName, tags
| sort entity.name asc
| limit 50

// Time range required (corrected 08/12/2026): dt.entity.* is an event-LOOKBACK view — it returns
// only entities SEEN in the query window, not the standing inventory. Without an explicit from:
// this counted 5 of 13 EC2 instances against the notebook default window and looked correct.
// Smartscape note (dt.entity.* is deprecated but still functional): this resource IS a Smartscape
// node — AWS_EC2_INSTANCE, AWS_RDS_DBINSTANCE, AZURE_MICROSOFT_COMPUTE_VIRTUALMACHINES,
// AZURE_MICROSOFT_WEB_SITES (CloudFormation / ARM type, uppercased). On Clouds-app connections the
// classic dt.entity.* type can under-count or return nothing for the same estate (validation
// tenant 09/24/2026: RDS 0 classic vs 3 Smartscape; EC2 6 vs 25 running). Prefer the Smartscape
// query.
```

<a id="aws-metrics"></a>

## 5. AWS Metrics with DQL

### EC2 CPU Usage

The first query reads OneAgent host CPU: every host that runs OneAgent, on EC2 or not, and no EC2 instance without OneAgent. The second reads the CloudWatch `CPUUtilization` metric that the AWS connection polls, per EC2 instance (`cloud.aws.ec2.CPUUtilization.By.InstanceId`).

> <sub>**Sources:** [timeseries command (DT docs)](https://docs.dynatrace.com/latest/reference/dynatrace-query-language/commands/metric-commands#timeseries), [Built-in metrics on Grail (DT docs)](https://docs.dynatrace.com/latest/observe/metrics/built-in-metrics-on-grail) — `dt.host.cpu.usage`, [AWS Lambda (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/references/aws-services/lambda) — *"cloud.aws.lambda.Invocations.By.FunctionName"*, [Amazon EC2 metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/references/aws-services/ec2) — *"cloud.aws.ec2.CPUUtilization.By.InstanceId"*, [AWS topology (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/ingest-telemetry/aws-topology). **Derived:** the `arrayAvg` / `arraySum` post-aggregation step follows from `timeseries` returning each series as an array, which cannot be sorted on directly.</sub>

```dql
// OneAgent host CPU over the last 6 hours, top 10 busiest hosts (every OneAgent host, EC2 or not)
timeseries avgCpu = avg(dt.host.cpu.usage), from:-6h, by:{dt.entity.host}
| fieldsAdd avgCpuValue = arrayAvg(avgCpu)
| sort avgCpuValue desc
| limit 10
```

```dql
// EC2 CPU usage from CloudWatch over the last 6 hours, top 10 busiest instances
timeseries cpu = avg(cloud.aws.ec2.CPUUtilization.By.InstanceId), from:-6h, by:{InstanceId}
| fieldsAdd avgCpu = arrayAvg(cpu)
| sort avgCpu desc
| limit 10
```

### Lambda Invocation Metrics

```dql
// Lambda invocations over the last 6 hours by function

// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — e.g. Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see CLOUD-04 §1's table); a key
// from the other scheme returns an empty result, not an error. The split dimension is FunctionName; dt.entity.aws_lambda_function
// is null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries invocations = sum(cloud.aws.lambda.Invocations.By.FunctionName), from:-6h, by:{FunctionName}
| fieldsAdd totalInvocations = arraySum(invocations)
| sort totalInvocations desc
| limit 10
```

### Lambda Error Rate

```dql
// Lambda error count over the last 6 hours by function

// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — e.g. Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see CLOUD-04 §1's table); a key
// from the other scheme returns an empty result, not an error. The split dimension is FunctionName; dt.entity.aws_lambda_function
// is null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries errors = sum(cloud.aws.lambda.Errors.By.FunctionName), from:-6h, by:{FunctionName}
| fieldsAdd totalErrors = arraySum(errors)
| filter totalErrors > 0
| sort totalErrors desc
| limit 10
```

### Community Pattern — Lambda Health Score (Errors per Invocation)

Inspired by the [Cost Allocation Dashboard (Dynatrace community-examples)](https://github.com/Dynatrace/community-examples/tree/main/dashboards/cost-allocation) pattern of joining two metrics by a shared dimension. Useful as a single-tile signal for SRE dashboards. Community-derived — adapt to your tenant's metric availability.

```dql
// Lambda error rate (errors/invocations) over 24h by function

// Metric keys: these are the new AWS connection (Clouds app) keys, named
// cloud.aws.lambda.<CloudWatchName>.By.FunctionName — e.g. Invocations / Errors / Duration /
// Throttles / ConcurrentExecutions / IteratorAge — carrying dt.da.source == "aws-metric-poller".
// A classic AWS connection produces dt.cloud.aws.lambda.* instead (see CLOUD-04 §1's table); a key
// from the other scheme returns an empty result, not an error. The split dimension is FunctionName; dt.entity.aws_lambda_function
// is null on these metrics. Enumerate what your tenant has, one row per key, with:
//   metrics from:now()-9d | filter startsWith(metric.key, "cloud.aws.lambda") or startsWith(metric.key, "dt.cloud.aws.lambda") | summarize n = count(), by:{metric.key} | sort metric.key asc
timeseries {
  invocations = sum(cloud.aws.lambda.Invocations.By.FunctionName),
  errors = sum(cloud.aws.lambda.Errors.By.FunctionName)
}, from:-24h, by:{FunctionName}
| fieldsAdd totalInv = arraySum(invocations), totalErr = arraySum(errors)
| filter totalInv > 0
| fieldsAdd errorRatePct = round((totalErr / totalInv) * 100, decimals: 2)
| sort errorRatePct desc
| limit 10
```

<a id="metric-delays"></a>

## 6. Metric Availability and Delays

Cloud metrics are not instantly available in Dynatrace. Understanding delays helps set appropriate alerting thresholds.

| Source | Typical Delay | Notes |
|---|---|---|
| CloudWatch (standard) | 5-10 minutes | Free tier, 5-min granularity |
| CloudWatch (detailed) | 1-3 minutes | Additional cost, 1-min granularity |
| CloudWatch Metric Streams | <1 minute (buffer 60s) | Push-based via Firehose — see §7 |
| ActiveGate polling | 5-15 minutes | Depends on number of services/metrics |
| Clouds app AWS connection (metric poller) | 7-minute delay + 5-minute window | Documented poller schedule, not an estimate: *"Metric polling is scheduled every 5 minutes, evaluating a 5-minute window with a 7-minute delay."* |

In community practice, treat these minute ranges as planning estimates, not commitments — they depend on the number of monitored services, regions, and metrics per polling cycle.

### Implications for Alerting

- **Don't set alert evaluation windows shorter than the metric delay** — a 1-minute evaluation window on a 5-minute metric will produce false negatives
- **Use sliding windows** — evaluate over 15-30 minutes for cloud metrics
- **Combine with OneAgent** — for sub-minute alerting, rely on OneAgent metrics rather than cloud metrics

> <sub>**Sources:** [Monitor AWS with CloudWatch metrics (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/cloudwatch-metrics) — polling latency framing, [Amazon CloudWatch Metric Streams (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-metrics-ingest/cloudwatch-metric-streams) — push latency and 60s buffer, [Amazon CloudWatch concepts (AWS docs)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) — standard vs detailed monitoring intervals, [AWS CloudWatch metrics (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/ingest-telemetry/aws-cloudwatch-metrics) — *"Metric polling is scheduled every 5 minutes, evaluating a 5-minute window with a 7-minute delay."*</sub>

<a id="metric-streams-firehose"></a>

## 7. CloudWatch Metric Streams via Firehose

The Clouds App integration described in §3 is **polling-based** — Dynatrace calls CloudWatch `GetMetricData` on an interval. **CloudWatch Metric Streams** is a **separate, parallel** ingestion path that pushes metrics through Amazon Data Firehose to a Dynatrace HTTP endpoint in near real-time. It is **not** a replacement for the Clouds App — the two coexist.

> **Metric Streams is a classic ingestion path.** The cloud-connection upgrade guide lists AWS CloudWatch Metric Streams as *"Not yet supported by new AWS connections. If you rely on Metric Streams today, keep that classic ingestion path until support ships."* Metric keys also differ: the new AWS connection writes `cloud.aws.<Service>.<Metric>.By.<Dimension>` keys with `dt.da.source == "aws-metric-poller"` (see CLOUD-04 §1).

> **What Metric Streams does NOT replace from the Clouds App:**
> - Entity discovery and topology — a new AWS connection creates Smartscape nodes (for example `AWS_EC2_INSTANCE`, `AWS_LAMBDA_FUNCTION`), not the classic `dt.entity.ec2_instance` / `dt.entity.aws_lambda_function` types: *"Classic entity IDs and classic entity types do not carry over to new Smartscape nodes."* Classic entity attributes for streamed metrics come from the **AWS Entities for Metric Streaming** extension (§7.5)
> - AWS tag enrichment, tag-based filtering, and Dynatrace attribute enrichment (`dt.security_context`, `dt.cost.*`)
> - CloudWatch Logs ingestion (Firehose subscriptions configured via the Clouds App — see CLOUD-07)
> - EventBridge event ingestion
>
> Metric Streams handles **metrics only**. For full AWS observability, run Metric Streams *alongside* an existing Clouds App connection.

### 7.1 When to Add Metric Streams Alongside Clouds App Polling

| Driver | Polling alone | Polling + Metric Streams |
|---|---|---|
| **Latency requirement** | 5–15 minute alerting acceptable | Need sub-minute metric freshness (e.g., autoscaling reaction, SRE oncall dashboards) |
| **CloudWatch API cost** | Manageable at current metric count | `GetMetricData` cost dominates AWS bill; flat Firehose ingest is cheaper |
| **Metric selection granularity** | Per-metric / per-statistic control needed | Namespace-level selection, with per-metric exclusion, acceptable for the streamed subset |
| **AWS tag-driven workflows** | Required (filtering, alerts keyed on tags) | Not needed for the streamed metrics (classic entity mapping for streamed metrics comes from the Hub extension — §7.5) |
| **ActiveGate footprint** | Already deployed | Want to avoid AG capacity scaling for metric polling |

**Typical pattern:** keep the Clouds App polling enabled for entity discovery, tags, logs, and per-metric controls; add Metric Streams for the **high-volume, low-latency-sensitive namespaces** where polling cost or latency is the constraint. In community practice that shortlist often starts with `AWS/Lambda`, `AWS/ApplicationELB` and `AWS/RDS` — pick yours from your own polling cost and latency requirements.

### 7.2 Prerequisites

- **API token** in your Dynatrace environment with the **Ingest metrics** permission (note: Metric Streams uses a classic API token, not the Clouds App's Platform Tokens — the two ingest paths authenticate independently)
- **API URL:**
  - SaaS — `https://<your_environment_ID>.live.dynatrace.com`
  - ActiveGate — `https://<your_active_gate_IP_or_hostname>:9999/e/<your_environment_ID>`
- **Dynatrace HTTP endpoint** (pick by tenant region): Global `https://aws.cloud.dynatrace.com/`, US `https://us.aws.cloud.dynatrace.com/`, EU `https://eu.aws.cloud.dynatrace.com/`

### 7.3 Option 1 — CloudFormation (Recommended)

A single CloudFormation stack provisions the IAM role, Firehose delivery stream, CloudWatch Metric Stream, and S3 backup bucket:

```bash
DYNATRACE_ENV_URL=<your_API_URL>
DYNATRACE_API_KEY=<your_API_token>
STACK_NAME=dynatrace-aws-metric-streams-client
DELIVERY_ENDPOINT=https://aws.cloud.dynatrace.com/
REQUIRE_VALID_CERTIFICATE=true

wget -O dynatrace-aws-metric-streams-client.yaml \
  https://assets.cloud.dynatrace.com/awsmetricstreaming/dynatrace-aws-metric-streams-client.yaml && \
aws cloudformation deploy \
  --capabilities CAPABILITY_NAMED_IAM \
  --template-file ./dynatrace-aws-metric-streams-client.yaml \
  --stack-name $STACK_NAME \
  --parameter-overrides \
    DynatraceEnvironmentUrl=$DYNATRACE_ENV_URL \
    DynatraceApiKey=$DYNATRACE_API_KEY \
    RequireValidCertificate=$REQUIRE_VALID_CERTIFICATE \
    FirehoseHttpDeliveryEndpoint=$DELIVERY_ENDPOINT
```

| Parameter | Required | Default |
|---|---|---|
| `DynatraceEnvironmentUrl` | Yes | — |
| `DynatraceApiKey` | Yes | — |
| `STACK_NAME` | Yes | `dynatrace-aws-metric-streams-client` |
| `RequireValidCertificate` | Optional | `true` |
| `FirehoseHttpDeliveryEndpoint` | Optional | `https://aws.cloud.dynatrace.com/` |

> **Per-region:** Metric Streams are regional. Deploy one stack per AWS region — `export AWS_DEFAULT_REGION=<region>` and re-run.

#### 7.3.1 Alternatives for Restricted-Egress / Security-Conscious Deployments

The `wget` above pulls from `https://assets.cloud.dynatrace.com/awsmetricstreaming/dynatrace-aws-metric-streams-client.yaml`. Many enterprises cannot — or will not — fetch live vendor templates at deploy time:

- Egress proxies, corporate firewalls, or air-gapped AWS accounts block the public asset URL
- Security policy requires every IaC artifact to pass review before it enters the change pipeline
- The pipeline must be fully reproducible — no late-binding fetches from third-party hosts

In community practice, five paths handle these constraints — the set and the scenario mapping below are field guidance, not a Dynatrace-published matrix. Pick by combining your security posture with your existing tooling.

**Path A — Self-host the Dynatrace template (after security review)**

In community practice, the most common enterprise pattern. Fetch the YAML once from any permitted location, **review it**, version it, then deploy from internal copies.

1. **Download** on an approved workstation or jump host:
   ```bash
   wget https://assets.cloud.dynatrace.com/awsmetricstreaming/dynatrace-aws-metric-streams-client.yaml
   ```
2. **Security review** the template before it enters the artifact store. At minimum, verify:
   - IAM roles and policies the template creates (look for any `*` action or `Resource: *`)
   - Resources provisioned (Firehose stream, CloudWatch Metric Stream, S3 backup bucket, IAM roles)
   - Outbound endpoints written into the Firehose `HttpEndpointDestinationConfiguration` (should be the Dynatrace endpoint you expect)
   - No embedded Lambda code, custom resources, or external transformations
3. **Store** the reviewed copy in your internal artifact repo — S3, Artifactory / Nexus, internal Git — tagged with a version (date or SHA256). Treat upstream updates as you would any vendor dependency: review the diff before promoting.
4. **Deploy** from the local copy, with no public-internet dependency at deploy time:
   ```bash
   aws cloudformation deploy \
     --capabilities CAPABILITY_NAMED_IAM \
     --template-file ./dynatrace-aws-metric-streams-client.yaml \
     --stack-name $STACK_NAME \
     --parameter-overrides \
       DynatraceEnvironmentUrl=$DYNATRACE_ENV_URL \
       DynatraceApiKey=$DYNATRACE_API_KEY \
       RequireValidCertificate=$REQUIRE_VALID_CERTIFICATE \
       FirehoseHttpDeliveryEndpoint=$DELIVERY_ENDPOINT
   ```

**Path B — Build from scratch in your own IaC**

If policy forbids vendor templates outright, or you already have a mature Terraform / CDK / Pulumi / in-house CloudFormation pipeline you'd rather extend, build the stack yourself. The Dynatrace template provisions these five resources, plus the IAM policy (`AWS::IAM::Policy`) that lets the Firehose role write to the S3 backup bucket:

| Resource | Purpose |
|---|---|
| **IAM Role (Firehose)** | Allows Firehose to write failed deliveries to the S3 backup bucket |
| **IAM Role (Metric Stream)** | Allows CloudWatch Metric Streams to write to the Firehose delivery stream |
| **S3 Bucket** | Backup destination for failed deliveries (`FailedDataOnly` mode) |
| **Firehose Delivery Stream** | Direct PUT source, HTTP endpoint destination (Dynatrace), GZIP encoding, 3 MiB / 60 s buffer, 900 s retry |
| **CloudWatch Metric Stream** | OpenTelemetry 1.0 output, all-or-selected namespaces, writes to the Firehose ARN |

A minimal Terraform skeleton (illustrative — adapt to your module conventions):

```hcl
resource "aws_kinesis_firehose_delivery_stream" "dynatrace_metrics" {
  name        = "dynatrace-metric-stream"
  destination = "http_endpoint"

  http_endpoint_configuration {
    url                = "https://aws.cloud.dynatrace.com/"
    name               = "Dynatrace"
    access_key         = var.dynatrace_api_token   # token with metrics.ingest
    buffering_size     = 3
    buffering_interval = 60
    retry_duration     = 900
    s3_backup_mode     = "FailedDataOnly"

    s3_configuration {                             # required, inside http_endpoint_configuration
      role_arn   = aws_iam_role.firehose.arn
      bucket_arn = aws_s3_bucket.backup.arn
    }

    request_configuration {
      content_encoding = "GZIP"
      common_attributes {
        name  = "dt-url"
        value = var.dynatrace_api_url              # your API URL (§7.2)
      }
      common_attributes {
        name  = "require-valid-certificate"
        value = "true"
      }
    }
  }
}

resource "aws_cloudwatch_metric_stream" "to_dynatrace" {
  name          = "dynatrace-stream"
  firehose_arn  = aws_kinesis_firehose_delivery_stream.dynatrace_metrics.arn
  role_arn      = aws_iam_role.metric_stream.arn
  output_format = "opentelemetry1.0"
  # include_filter { namespace = "AWS/Lambda" }  # optional namespace scoping
}
```

You also need the two `aws_iam_role` resources (with trust policies for `firehose.amazonaws.com` and `streams.metrics.cloudwatch.amazonaws.com`), the `aws_s3_bucket` backup target, and CloudWatch log group(s) if you enable Firehose error logging. Cross-check the live Dynatrace template (Path A step 2) periodically for IAM-policy drift — Dynatrace may add scope or change endpoints in newer revisions.

> **Heads-up on the AWS Clouds App side:** this Path B applies only to the Metric Streams stack, which is independent and fully scriptable. The Clouds App AWS connection is a separate settings object (`builtin:hyperscaler-authentication.connections.aws`, consumer `SVC:com.dynatrace.da`). The Dynatrace Terraform provider manages that schema with `dynatrace_aws_connection`, which *"must be used in combination with the `dynatrace_aws_connection_role_arn` resource"*. The AWS monitoring configuration is a second object, an extension configuration for `com.dynatrace.extension.da-aws`. No Dynatrace page walks a Clouds App onboarding end to end through Terraform, so check the connection in the Clouds App before relying on it.

**Path C — Run the original recipe inside AWS CloudShell**

[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) sessions have outbound internet enabled by default. If the egress restriction is on your laptop / corporate VPN but not on the AWS account itself, open CloudShell from the AWS Console and run the §7.3 recipe verbatim — no template hosting needed, one-off per region. Some highly regulated AWS accounts disable CloudShell or restrict its outbound network — confirm with your AWS administrator.

**Path D — Manual Console setup (no template at all)**

The §7.4 manual setup (Firehose Delivery Stream → CloudWatch Metric Stream) requires no template fetch. Slower for multi-region rollout, but unblocks fully air-gapped accounts and shops with strict "no third-party IaC" policies. A documented runbook + screenshots makes it repeatable without making it scriptable.

**Path E — Request a signed / checksummed artifact via your Dynatrace account team**

Some procurement teams require vendor templates to arrive through an auditable channel rather than a public asset URL. This path is industry practice, **not a documented Dynatrace offering** — it is worth asking your Dynatrace account team whether they can provide:

- A SHA256 checksum for the published template (so you can verify the copy you fetched matches the published version)
- A signed / versioned release artifact
- Access via a private artifact feed your account is entitled to

This is an account-team conversation, not a self-service option — confirm what your account is entitled to before committing the path to a runbook. In community practice, highly regulated industries (financial services, government, healthcare) often need the conversation anyway.

**Scenario → recommended path**

| Scenario | Best path | Why |
|---|---|---|
| Has IaC pipeline + standard security-review process | **Path A** | Fastest; review-once-then-deploy fits typical change-management |
| Existing Terraform / CDK estate, prefers full control | **Path B** | Native fit; no vendor-template review every release |
| Egress blocked at laptop/VPN but AWS account is fine | **Path C** | Zero setup; quickest path through a corporate-network constraint |
| No IaC allowed from external sources at all | **Path D** | Pure console; pair with a runbook for repeatability |
| Procurement / compliance requires signed artifacts | **Path E** | The auditable supply-chain conversation |

> <sub>**Sources:** [Amazon CloudWatch Metric Streams (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-metrics-ingest/cloudwatch-metric-streams) — *"If you're using Terraform or any other infrastructure setup solution, you need to set the following Firehose instance common attributes"*, [aws_cloudwatch_metric_stream (Terraform AWS provider)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_stream), [aws_kinesis_firehose_delivery_stream (Terraform AWS provider)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kinesis_firehose_delivery_stream), [aws_kinesis_firehose_delivery_stream reference (HashiCorp GitHub)](https://github.com/hashicorp/terraform-provider-aws/blob/main/website/docs/r/kinesis_firehose_delivery_stream.html.markdown) — *"Requires the user to also specify an `s3_configuration` block."*, [AWS CloudShell User Guide](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html), [dynatrace-aws-metric-streams-client.yaml (Dynatrace)](https://assets.cloud.dynatrace.com/awsmetricstreaming/dynatrace-aws-metric-streams-client.yaml), [Create an AWS connection via API (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/create-your-first-connection/via-api), [dynatrace_aws_connection (Dynatrace GitHub)](https://github.com/dynatrace-oss/terraform-provider-dynatrace/blob/main/docs/resources/aws_connection.md).</sub>

### 7.4 Option 2 — Manual Setup in AWS Console

**Step 1 — Firehose Delivery Stream**

1. **Kinesis → Create delivery stream** · Source: **Direct PUT** · Destination: **Dynatrace**
2. Disable **Data Transformation**
3. Destination settings: Ingestion type **Metrics**, HTTP endpoint URL (Global/EU/US), API token + API URL, content encoding **GZIP**, retry duration `900`, buffer hints **3 MiB / 60 s**, backup **Failed data only** → new S3 bucket
4. **Create delivery stream**

**Step 2 — CloudWatch Metric Stream**

1. **CloudWatch → Metrics → Streams → Create metric stream**
2. **Custom setup with Firehose** → enter the Firehose name
3. **Change output format → OpenTelemetry 1.0**
4. Metrics scope: **All metrics**, or **Exclude metrics by metric name** within each selected namespace
5. Name and **Create**

### 7.5 Post-Setup — Enable the AWS Entities Hub Extension

In Dynatrace, open **Hub** and enable **AWS Entities for Metric Streaming**. Without this extension, streamed metrics arrive in Grail but are not attached to entity types — DQL queries using `by:{dt.entity.ec2_instance}` etc. on streamed metrics will return empty. Note that even with the extension enabled, AWS resource **tags** are not propagated onto streamed metrics — for tag dimensions, query the same metric via the Clouds App polling path.

### 7.6 Gotchas

| Caveat | Implication |
|---|---|
| **Parallel to Clouds App, not a replacement** | Disabling Clouds App metric polling on services you also stream loses tag enrichment and per-metric controls. Decide deliberately which path owns each namespace. |
| **No AWS tag propagation on streamed metrics** | Filter by tag is unavailable for the streamed subset. Workflow: stream high-volume namespaces, keep polling on tag-driven services. |
| **Metric selection is per namespace, with optional per-metric exclusion** | You can exclude individual metrics by name within a namespace; there is no per-statistic control. |
| **Silent delivery failures** | Firehose delivery failures do **not** generate Dynatrace alerts. Monitor the S3 backup bucket and configure a CloudWatch alarm on Firehose `DeliveryToHttpEndpoint.Success`. |
| **Metric age limit** | Metrics older than 2 hours are dropped — backfills won't replay. |
| **Long dimension names and values are rejected, not shortened** | For streamed custom metrics, *"Dynatrace converts metric names and dimensions to the required format but doesn't shorten dimension names and values. Make sure they don't exceed the metric ingestion limits; otherwise, the data points are rejected."* |
| **Per-region cost** | Each region adds Firehose ingestion + S3 backup storage. Plan regional scope deliberately. |
| **The Clouds App connection is managed separately** | The connection object (`builtin:hyperscaler-authentication.connections.aws`) has its own Terraform-provider resources, `dynatrace_aws_connection` with `dynatrace_aws_connection_role_arn`, and the monitoring configuration is a separate extension configuration. Metric Streams is a separate stack and remains scriptable via plain CloudFormation. |

> <sub>**Sources:** [Amazon CloudWatch Metric Streams (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-metrics-ingest/cloudwatch-metric-streams) — *"Exclude metrics by metric name, if you want to manually exclude metrics for each namespace."*, [MetricStreamFilter (AWS docs)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_MetricStreamFilter.html) — *"The names of the metrics to either include or exclude from the metric stream."*, [Monitor AWS with CloudWatch metrics (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/cloudwatch-metrics), [Create AWS connection via Settings (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/create-your-first-connection/via-settings-app), [Upgrade from classic to new cloud connections (DT docs)](https://docs.dynatrace.com/latest/best-practices/upgrade-infra-observability-and-security/cloud-connections) — *"Not yet supported by new AWS connections. If you rely on Metric Streams today, keep that classic ingestion path until support ships."* and *"Classic entity IDs and classic entity types do not carry over to new Smartscape nodes."*, [AWS metric and entity mapping file (DT docs)](https://docs.dynatrace.com/latest/public/metric-and-entity-mapping/aws.json) — classic `EC2_INSTANCE` → `AWS_EC2_INSTANCE`, `AWS_LAMBDA_FUNCTION` → `AWS_LAMBDA_FUNCTION`. **Derived:** the §7.1 "polling + selective streaming" coexistence pattern synthesizes both pages — no single page recommends this composition by name.</sub>

<a id="cost-optimization"></a>

## 8. Cost Optimization

AWS CloudWatch API calls are billed per request. Dynatrace cloud integration generates API calls for:
- **GetMetricData** — retrieving metric values
- **DescribeInstances** / **ListFunctions** — entity discovery
- **ListMetrics** — metric enumeration

### Cost Reduction Strategies

In community practice, the levers rank roughly as below — the Impact column is field guidance on which levers move the bill most in a typical enterprise tenant, not a published Dynatrace ranking. Verify against your own CloudWatch bill.

| Strategy | Impact | How |
|---|---|---|
| **Disable unused services** | High | Only enable services you actively monitor |
| **Tag-based filtering** | High | Monitor only `dynatrace-monitored: true` resources |
| **Reduce metric count** | Medium | Disable individual metrics you don't need |
| **Use Metric Streams** | Medium | Push-based; eliminates `GetMetricData` poll cost — see §7 |
| **Regional scoping** | Medium | Only monitor regions where workloads run |

### Estimating CloudWatch API Costs

Approximate formula:

```
Monthly API calls = (services enabled) x (metrics per service) x (resources) x (polls per day) x 30
Monthly cost = API calls / 1000 x $0.01
```

For example, with representative round numbers: 5 services x 10 metrics x 100 resources x 288 polls/day x 30 = ~43M calls/month = ~$430/month. Recompute against your tenant's actual service and resource counts and current AWS pricing before quoting it to stakeholders.

> **Tip:** Review the CloudWatch billing dashboard monthly and correlate spikes with Dynatrace service additions.

> <sub>**Sources:** [Amazon CloudWatch pricing (AWS docs)](https://aws.amazon.com/cloudwatch/pricing/) — `GetMetricData` request pricing tier and `$0.01 per 1,000 metrics requested` (verify current rate per region; the example formula assumes a US region rate), [Monitor AWS with CloudWatch metrics (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/cloudwatch-metrics), [Tags and management zones for AWS (DT docs)](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/cloudwatch-metrics/tags-and-management-zones-aws).</sub>

<a id="related-resources"></a>

## 9. Related Resources

Resources are grouped by source tier — official Dynatrace docs are authoritative; official Dynatrace open-source repos are maintained but version-pinned to specific Dynatrace releases; community examples are reference implementations, not production artifacts.

### Official Dynatrace Documentation

Primary references for everything in this notebook.

- [AWS Cloud Platform Monitoring](https://docs.dynatrace.com/latest/ingest/amazon-web-services) — the canonical onboarding entry point
- [Manage your AWS connections](https://docs.dynatrace.com/latest/ingest/amazon-web-services/manage-connections/via-settings-app) — post-onboarding lifecycle
- [All AWS cloud services](https://docs.dynatrace.com/classic/ingest/amazon-web-services-classic/aws-all-services) — current monitored-service catalog (changes per release)

### Official Dynatrace Open-Source (Secondary)

Maintained by Dynatrace on GitHub. Pin to a release before deploying to production — `main` is a moving target.

- [Dynatrace Operator (dynatrace-operator)](https://github.com/Dynatrace/dynatrace-operator) — DynaKube CRD + Kubernetes Operator (DT-published, last verified 06/05/2026). The route for EKS / AWS-hosted Kubernetes — see CLOUD-03.
- [S3 Log Forwarder (dynatrace-aws-s3-log-forwarder)](https://github.com/dynatrace-oss/dynatrace-aws-s3-log-forwarder) — Serverless application pushing logs from Amazon S3 to Dynatrace (DT-published, last verified 06/05/2026). Its README: *"This project is intended for environments using Dynatrace Classic for cloud monitoring. For environments using the new Dynatrace AWS Cloud Platform Monitoring, please use dynatrace-aws-platform-monitoring-s3-log-forwarder"*. With a Clouds-app AWS connection, use [dynatrace-aws-platform-monitoring-s3-log-forwarder](https://github.com/Dynatrace/dynatrace-aws-platform-monitoring-s3-log-forwarder) — the project the [Amazon S3 log forwarder (DT docs)](https://docs.dynatrace.com/latest/ingest/amazon-web-services/ingest-telemetry/amazon-s3-log-forwarder) feature is based on — for log sources written to S3 by AWS services that don't write to CloudWatch Logs directly.

> **Disclaimer — Lambda extension distribution:** Dynatrace's AWS Lambda monitoring is distributed as [Dynatrace Lambda layers](https://docs.dynatrace.com/latest/ingest/amazon-web-services/aws-lambda-integration/introduction-aws-lambda), not as a single open-source repo. Follow the canonical Lambda docs in CLOUD-04 rather than searching GitHub.

### Community Examples (Tertiary — Adapt, Don't Adopt)

⚠️ **Disclaimer:** These are community-curated examples in the [Dynatrace/community-examples](https://github.com/Dynatrace/community-examples) repository. They are Dynatrace-published but explicitly marked as community contributions — not officially supported, not part of the product, and may lag behind current Dynatrace features. Verify against the latest DQL syntax and your tenant's schema before adopting. The repo is actively maintained (last verified 06/05/2026).

- [Cost Allocation Dashboard (community)](https://github.com/Dynatrace/community-examples/tree/main/dashboards/cost-allocation) — DPS cost allocation patterns; the metric-join pattern in §5's Lambda Health Score is inspired by it
- [DQL Usage Overview (community)](https://github.com/Dynatrace/community-examples/tree/main/dashboards/dql-usage-overview) — DQL execution cost monitoring; useful for understanding which AWS queries are expensive
- [CI-CD Pipeline App (community)](https://github.com/Dynatrace/community-examples/tree/main/dynatrace-apps/ci-cd-pipeline) — pipeline observability via OpenPipeline; integrates with AWS CodePipeline / CodeBuild signals

### AWS-Side References (Primary, External)

- [Amazon CloudWatch concepts (AWS docs)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) — standard vs detailed monitoring, metric resolution
- [Operational excellence (AWS docs)](https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html) — observability and telemetry guidance; pair with this notebook for governance reviews
- [AWS Cost Categories (AWS docs)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-cost-categories.html) — the AWS-side primitive for the `dt.cost.product` mapping pattern in §3

> <sub>**Sources:** all links above are primary or Dynatrace-published. Recency verified 06/05/2026 against each repo's last-pushed date and each docs page's last-published indicator. **Derived:** the three-tier framing (DT docs / DT GitHub / community) is this notebook's editorial convention, not a Dynatrace-published tiering.</sub>

<a id="summary"></a>

## 10. Summary and Next Steps

### Key Takeaways

- Use **IAM role-based authentication** for production AWS integrations
- Consider adding **CloudWatch Metric Streams via Firehose** *alongside* Clouds App polling for high-volume / low-latency-sensitive namespaces (e.g., Lambda, ELB, RDS) — Streams handles metrics only and does not replace the Clouds App
- Enable services in **tiers** based on business criticality, not all at once
- In community practice, **tag-based filtering** is among the most effective cost optimization levers
- Account for **metric delays** (planning estimate: 5-15 minutes) when configuring alerts
- Combine **cloud integration** with **OneAgent** for full-stack visibility

### Next Steps

- **CLOUD-03: AWS EKS Monitoring** — Deep dive into Kubernetes on AWS
- **CLOUD-04: AWS Lambda & Serverless** — Serverless function monitoring
- **CLOUD-07: CloudWatch Log Ingestion** — Log forwarding from AWS

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
