# AIOPS-06: AI Integrations and Agentic Workflows

> **Series:** AIOPS — Dynatrace Intelligence | **Notebook:** 6 of 8 | **Created:** May 2026 | **Last Updated:** 12/19/2026

## Overview

Dynatrace Intelligence is not a closed system. The same AI capabilities are available via Workflow tasks (for in-platform automation) and via the Dynatrace MCP server (for external IDEs, CLI agents, and bring-your-own AI orchestration).

This notebook covers three integration surfaces: AI tasks inside Workflows, the Dynatrace MCP server for IDE / agent integration, and the canonical workflow tutorials from the documentation.

**Audience:** Platform engineer building automation; SRE integrating Dynatrace into IDE and CLI workflows; AI / governance lead reviewing the integration surface.

**Outcome:** Working knowledge of where Dynatrace Intelligence connects out — and which patterns are settled vs. still emerging.

![AI Integration Surfaces](images/06-ai-integration-surfaces.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Integration | Direction | Use |
|-------------|-----------|-----|
| Workflow AI tasks | In-platform automation | Schedule analyzers; summarize; notify |
| Dynatrace MCP server | Out to agent / IDE | DQL gen, doc retrieval, analyzer calls from Claude Code, Cursor, GitHub Copilot |
| AutomationEngine | In-platform orchestration | Predictive maintenance; remediation flows |
For environments where SVG doesn't render
-->

---

## Table of Contents

1. [Three Integration Surfaces](#surfaces)
    - [AI Observability: Monitoring Your Own GenAI Applications](#ai-observability)
2. [Workflow Tutorial: Optimize DQL Cost](#wf-dql-cost)
3. [Workflow Tutorial: Summarize Open Problems](#wf-summary)
4. [Workflow Tutorial: Forecast Resource Utilization](#wf-forecast)
5. [The Dynatrace MCP Server](#mcp)
6. [Agentic Patterns: AutomationEngine and Approval-Based Remediation](#agentic)
7. [Cross-Series Pointers](#cross)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS Gen3 |
| **Apps** | Workflows app; Notebooks app |
| **Permissions** | `davis:analyzers:execute`, `storage:events:read`, `storage:buckets:read`, `storage:spans:read` (§1a), `storage:metrics:read` (§4), `storage:system:read` (§2 `dt.system.query_executions` query), `automation:workflows:run`, `automation:workflows:write` (§2–§4 build workflows) |
| **For MCP integrations** | Dynatrace MCP server installed in your IDE / CLI agent (Claude Code, Cursor, GitHub Copilot) |
| **For external LLMs** | Provider credentials (OpenAI / Anthropic / Bedrock / Vertex) configured as Dynatrace credentials |
| **For the generative AI tutorials (§2–§3)** | `davis-copilot:conversations:execute` permission, and a DPS license that includes AI Units capabilities |

> <sub>**Sources:** [IAM policy statements (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies/advanced/iam-policystatements) — *"storage:spans:read Grants permission to read records from the spans-table"* and *"storage:metrics:read Grants permission to read timeseries from the metrics-table"*; [Generative AI in workflows: DQL cost (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/use-cases/dynatrace-generative-ai-in-workflows-dql) and [Generative AI in workflows: examples (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/use-cases/generative-ai-in-workflows-examples) — prerequisites: *"Conversational recommender ( ALLOW davis-copilot:conversations:execute; ) permission."* and *"DPS license that includes AI Units capabilities."*</sub>

<a id="surfaces"></a>
## 1. Three Integration Surfaces

**Workflow AI tasks (in-platform).** Dynatrace Workflows can call AI tasks: run an analyzer, generate a summary, route through an external LLM. Best for *scheduled* and *event-driven* automation that lives entirely inside the platform.

**Dynatrace MCP server (platform → external agent).** Exposes the platform's AI surface as MCP tools — `create-dql`, `execute-dql`, the analyzer family, `ask-dynatrace-docs`, `find-troubleshooting-guides`. Best when your team wants Dynatrace context inside Claude Code, Cursor, or GitHub Copilot.

**AutomationEngine.** The orchestration layer that wraps workflows for higher-level automation patterns — predictive maintenance, approval-based remediation, ChatOps integration.

These three are complementary, not exclusive. A mature observability practice uses all three for different jobs.

> **Adjacent capability — AI Observability (monitoring *your own* GenAI apps).** Distinct from the three Dynatrace-Intelligence integration surfaces above: **AI Observability** ingests GenAI / LLM telemetry from your *own* applications as OpenTelemetry spans. It reads Dynatrace's native `gen_ai.*` attributes — so OpenTelemetry instrumentation that follows the GenAI semantic conventions and OneAgent's Python GenAI auto-instrumentation (Bedrock / OpenAI / Azure OpenAI / LangChain, OneAgent 1.339+) flow straight in. For OpenTelemetry-based ingestion the AI Observability page now recommends **OpenInference** (the Arize AI standard), and **OpenLLMetry reaches end of support on January 31, 2027** (corrected 11/11/2026 — this paragraph previously listed OpenLLMetry as a native path). OpenInference uses its own `llm.*` attributes. Set `OPENINFERENCE_ENABLE_GENAI_SEMCONV=true` (it is off by default) and the instrumentors also write `gen_ai.*` attributes, which AI Observability reads without extra processing. For OpenInference libraries without native support, such as OpenInference for Java or older versions, normalize the attributes with the `gen_ai_normalizer` processor in an OTel Collector. Prerequisites: a DPS license with Traces powered by Grail, OTLP ingestion enabled, and a platform token with the `openpipeline:traces:ingest` scope, or a Classic access token with the Ingest OpenTelemetry traces (`openTelemetryTrace.ingest`) scope.

> <sub>**Sources:** [Get started with OpenInference and AI Observability (DT docs)](https://docs.dynatrace.com/docs/observe/dynatrace-for-ai-observability/get-started/openinference) — *"When you set `OPENINFERENCE_ENABLE_GENAI_SEMCONV=true`, the instrumentors also write `gen_ai.*` attributes, so Dynatrace AI Observability can read the spans without extra processing."*; *"The variable is off by default, so always set it."*; *"For those libraries, normalize the attributes to `gen_ai.*` with the `gen_ai_normalizer` processor in an OTel Collector."* (read 12/19/2026), [AI Observability (DT docs)](https://docs.dynatrace.com/docs/observe/dynatrace-for-ai-observability) — *"For OpenTelemetry-based ingestion, use OpenInference."*, *"OpenLLMetry reaches end of support on January 31, 2027."* (read 11/11/2026), [OneAgent 1.339 (DT docs)](https://docs.dynatrace.com/docs/whats-new/oneagent/sprint-339) — *"OneAgent now provides automatic instrumentation for Python applications that use AWS Bedrock, OpenAI, Azure OpenAI, and LangChain."*</sub>

<a id="ai-observability"></a>
### 1a. AI Observability: monitoring your own GenAI applications

#### Where it surfaces

**SaaS 1.344 (rollout from 07/29/2026)** added two dedicated surfaces: a **Smartscape view** for GenAI topology, and a standalone **Evaluations** screen for prompt evaluations. On a tenant still below 1.344, prompt evaluations surface inside the general app views — the underlying span data is identical either way.

> **`dt-evals` and the Evaluations tab are being retired (AI Observability docs, updated 10/30/2026).** *"dt-evals and the Evaluations tab in the AI Observability app are being retired."* Evaluation results already written to Dynatrace remain available as business events (`event.type == "gen_ai.evaluation.result"`) for as long as your bucket retention keeps them. To run and analyze new evaluations, the page points to **Arize AX**.
>
> <sub>**Sources:** [AI Observability (DT docs)](https://docs.dynatrace.com/docs/observe/dynatrace-for-ai-observability) — *"dt-evals and the Evaluations tab in the AI Observability app are being retired."*; *"To run and analyze evaluations of your LLM applications and agents, use Arize AX"* (read 11/11/2026)</sub>

#### The conversation-reconstruction problem

Each turn of a conversational GenAI application is a **separate HTTP request with its own trace ID**. Traces are therefore per-turn by construction, and nothing in the default span data stitches turn 1 to turn 7. End-to-end session analysis — cost per conversation, where a multi-turn agent went wrong, which sessions got a bad answer — needs a **shared identifier carried across turns**.

#### Key attributes

| Attribute | Role |
|-----------|------|
| `gen_ai.conversation.id` | Groups every LLM span belonging to one browser session — the join key for reconstruction |
| `session.id` | Alias for the same value within AI Observability |
| `dt.rum.session.id` | The RUM session identifier, propagated by the RUM JavaScript in the `tracestate` header — links the conversation to the frontend session |
| `traceparent` | W3C header injected by RUM to link browser and backend spans (see **OTEL-04 § 4**) |

Supporting attributes for cost and model analysis: `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`.

> **Attribute-existence note.** `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` are present in the Dynatrace semantic dictionary (stability: *experimental*), as is `dt.rum.session.id` (stability: *stable*). **`gen_ai.conversation.id` and `session.id` are not** — they are application-set span attributes that you populate, per the implementation below, not platform-declared fields. That is expected for this pattern, but it means a typo in the attribute name fails silently: the query returns zero rows rather than an error. Confirm the attribute is arriving before you build on it.

#### Implementation shape

The identifier has to be created on the frontend and survive all the way to span export:

1. **Frontend** generates a UUID once per conversation and stores it in `sessionStorage`.
2. Every request to the backend **passes that UUID in the request body**.
3. The backend holds it in a **`ContextVar`** (or the equivalent request-scoped store for your runtime) so it is reachable from code that has no access to the request object.
4. A **span processor** stages the value under a private attribute as spans are created.
5. An **exporter wrapper** writes it to **`gen_ai.conversation.id`** immediately before export.

Steps 4 and 5 are the part people skip. Setting the attribute at span *creation* only works where you control the span; the processor-plus-exporter pair is what gets the identifier onto spans created by auto-instrumentation and SDK internals too.

#### Reconstructing a conversation

The queries below are the documented reconstruction pattern. Both queries were executed against a live tenant (07/30/2026, re-run 09/24/2026): they parse and run, but that tenant carries no GenAI spans at all, so field population is unconfirmed — see the note under each cell.

```dql
// Reconstruct one conversation, turn by turn.
// Source: Dynatrace docs: Conversation ID and agent session tracking (sample use case) —
// adapted: sorts on start_time, not timestamp.
// Executed against a live tenant 07/30/2026: the query runs, but that tenant has no
// GenAI telemetry, so it returned 0 rows. Shape confirmed; field population is not.
// Replace the id with one you captured from the frontend's sessionStorage.
fetch spans, from:-24h
| filter gen_ai.conversation.id == "1f0c4d2e-9a3b-4c71-8e55-6d2a0b7f1c34"
| fields start_time,
         span.name,
         gen_ai.request.model,
         gen_ai.usage.input_tokens,
         gen_ai.usage.output_tokens,
         feedback.rating
| sort start_time asc
| limit 200
```

**Reading the result:** one row per LLM span, in conversation order — the turn sequence, which model served each turn, and the token cost of each. `feedback.rating` appears only if your application writes a user-feedback attribute onto the span; it is not a platform field, so expect nulls until you add it.

**Verification status:** syntax-verified **and executed** against a live tenant on 07/30/2026 — the query parses and runs. It returned **0 rows**, because that tenant ingests no GenAI telemetry. So the query *shape* is confirmed; *field population* is not, and cannot be from this environment. Note also that `gen_ai.conversation.id`, `session.id` and `feedback.rating` are **application-set attributes, not platform fields** — they exist only if your instrumentation writes them, they will not appear in the semantic dictionary, and a misspelling fails **silently** with zero rows rather than an error. Confirm the attributes are populated in your own environment before building on it.

Aggregating across conversations turns the same join key into a cost view:

```dql
// Token usage per conversation — which sessions drive spend.
// Uses the same gen_ai.conversation.id join key, aggregated.
// Executed against a live tenant 07/30/2026: the query runs, but that tenant has no
// GenAI telemetry, so it returned 0 rows. Shape confirmed; field population is not.
fetch spans, from:-24h
| filter isNotNull(gen_ai.conversation.id)
| summarize {
    turns = count(),
    input_tokens = sum(gen_ai.usage.input_tokens),
    output_tokens = sum(gen_ai.usage.output_tokens),
    models = collectDistinct(gen_ai.request.model)
  }, by: {gen_ai.conversation.id}
| fieldsAdd total_tokens = input_tokens + output_tokens
| sort total_tokens desc
| limit 50
```

**Reading the result:** the long-tail conversations at the top of this list are where token spend concentrates — usually a small number of sessions with many turns, or one model being called where a cheaper one would do. Cross-reference **FINOPS-01** for how that translates into DPS consumption.

**Verification status:** syntax-verified **and executed** 07/30/2026; returned 0 rows for the same reason as above — no GenAI telemetry on the validation tenant, not a query defect.

> <sub>**Sources:** [Conversation ID and agent session tracking (DT docs)](https://docs.dynatrace.com/docs/observe/dynatrace-for-ai-observability/sample-use-cases/conversation-and-session-tracking) — *"A `SessionIdExporter` wrapper copies the staged value to `gen_ai.conversation.id`"*, [Semantic Dictionary — `gen_ai` fields (DT docs)](https://docs.dynatrace.com/docs/semantic-dictionary). **Dictionary:** `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` (`experimental`), `dt.rum.session.id` (`stable`); no row for `gen_ai.conversation.id` or `session.id` under `filter contains(name, "conversation") or name == "session.id"`, read 09/28/2026 (control: the same filter returned `messaging.message.conversation_id`).</sub>

<a id="wf-dql-cost"></a>
## 2. Workflow Tutorial: Optimize DQL Cost

**Pattern:** schedule a workflow that periodically analyzes DQL execution against ingestion / scan budgets, surfaces high-cost queries, and generates a summary recommending optimization.

**When to use:** any tenant with material DQL spend — typically OpenPipeline-heavy deployments, ad-hoc analytics workloads, dashboard-heavy environments.

**The shape:**
1. **Trigger** — scheduled (e.g., weekly) or threshold-based (e.g., daily DQL spend > X)
2. **Analyze** — DQL query against `dt.system.query_executions` (the starter query below) and the DPS billing usage events in `dt.system.events` to identify highest-cost queries
3. **Summarize** — Generative AI task composes a recommendation
4. **Notify / file** — workflow notification or ticket

Below is a starter query for the analyze step. Tune `from:` and the cost threshold for your tenant.

```dql
// Top DQL users by scanned bytes — last 7 days
// (Use as the analyze step in a cost-optimization workflow.)
fetch dt.system.query_executions, from:-7d
| filter status == "SUCCEEDED"
| summarize {
    total_scanned_bytes = sum(scanned_bytes),
    execution_count     = count(),
    avg_duration_ms     = avg(execution_duration_ms)
  },
  by:{user.email}
| sort total_scanned_bytes desc
| limit 25
```

Drop `user.email` from the `by:` clause and add `query_string` (truncated) to surface the biggest individual queries. Then pass the top queries to a Dynatrace Intelligence generative AI task in the same workflow for a plain-English explanation and optimization suggestion — the pattern in the *Optimize DQL cost with Workflows* tutorial. (The MCP `explain-dql` tool does the same job for an external agent. Inside a workflow, the agentic Run agent action works *"by using Dynatrace agentic tools"* and needs `mcp-gateway:servers:invoke`.)

> <sub>**Sources:** [Optimize DQL cost with Workflows (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/use-cases/dynatrace-generative-ai-in-workflows-dql). [Run agents in Workflows (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/dynatrace-intelligence-integrations/dynatrace-intelligence-run-agent-workflows) — *"ensure that you have the following permissions: ai:operator:execute app-engine:apps:run mcp-gateway:servers:invoke mcp-gateway:servers:read document:documents:read. Depending on the tools you use, you might need additional permissions."*</sub>

<a id="wf-summary"></a>
## 3. Workflow Tutorial: Summarize Open Problems

**Pattern:** scheduled workflow runs every shift / every morning, gathers active problems, sends to a Generative AI task for narrative summary, and posts to Slack / Teams / email.

**When to use:** ops teams running shift handoffs; leadership wanting a daily problem digest without staring at the Problems app.

**The shape:**
1. **Trigger** — cron (e.g., 8 AM weekdays)
2. **Fetch** — query active problems
3. **Summarize** — Generative AI task composes the digest
4. **Post** — Slack / Teams / email notification

> <sub>**Sources:** [Summarize open problems with Workflows (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/use-cases/generative-ai-in-workflows-examples). The tutorial shows the per-problem form, not a schedule: *"From Event triggers, select a Problem trigger."*; *"When a new problem is opened, the workflow will automatically run and the Dynatrace Intelligence generative AI response will be sent to your email."* The scheduled digest above is this notebook's own variant, built on the same generative AI workflow action.</sub>

```dql
// Active and recently-closed problems for a daily digest
fetch dt.davis.problems, from:-24h
| fieldsAdd root_cause = coalesce(root_cause.smartscape_entity[name], root_cause_entity_name)
| fields display_id, event.name, event.category, event.status,
         event.start, event.end, root_cause
| sort event.start desc
| limit 100
```

<a id="wf-forecast"></a>
## 4. Workflow Tutorial: Forecast Resource Utilization

**Pattern:** scheduled workflow forecasts capacity-relevant series (host disk, namespace CPU, ingestion volume) using the workflow **Analyze data** action with the *Generic Forecast Analysis* analyzer, and notifies when projected exhaustion hits the threshold.

**When to use:** capacity planning. Catching disk-full / quota-exhaust scenarios before they fire is the canonical forecast use case.

**The shape:**
1. **Trigger** — scheduled (e.g., daily)
2. **Query** — capacity series for the relevant resource
3. **Forecast** — analyzer task with confidence interval
4. **Branch** — if projected exhaustion within N days → escalate
5. **Notify** — workflow notification

The tutorial is explicit that this is a workflow action, not an MCP call: *"To trigger the forecast from a workflow, you need the Analyze data action."* External agents reach the same forecasting capability through the MCP `timeseries-forecast` tool (§5).

> <sub>**Sources:** [Forecast disk and resource utilization (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/use-cases/dynatrace-intelligence-for-workflows).</sub>

```dql
// Disk usage timeseries — input to the forecast analyzer
// Per host, hourly, last 30 days
timeseries disk_used = avg(dt.host.disk.used.percent),
  by:{dt.entity.host, dt.entity.disk},
  from:-30d,
  interval:1h
| limit 100
```

<a id="mcp"></a>
## 5. The Dynatrace MCP Server

The MCP server is how your agent (Claude Code, Cursor, GitHub Copilot, etc.) calls Dynatrace as a tool. From a single chat prompt, your agent can generate DQL, execute it, and call analyzers.

**Tool families exposed:**

| Family | Tools |
|--------|-------|
| **DQL** | `create-dql`, `execute-dql`, `explain-dql` |
| **Davis analyzers** | `static-threshold-analyzer`, `seasonal-baseline-anomaly-detector`, `adaptive-anomaly-detector`, `timeseries-novelty-detection`, `timeseries-forecast`, `log-pattern-extractor` |
| **Discovery** | `find-documents`, `find-troubleshooting-guides`, `ask-dynatrace-docs` |
| **Topology** | `get-entity-id`, `get-entity-name` |
| **Davis problems & security** | `query-problems`, `get-problem-by-id`, `get-events-for-kubernetes-cluster`, `get-dynatrace-vulnerabilities`, `get-dynatrace-compliance-findings`, `get-security-events-summary`, `get-security-event-details` |

Tool names as registered by the Dynatrace MCP gateway, 09/24/2026 — the catalog changes; list your server's tools before scripting against a name.

**Setup outline:**
1. Create a Platform Token with `mcp-gateway:servers:invoke` and `mcp-gateway:servers:read`, plus the data scopes the tools need (`davis:analyzers:execute`, `storage:events:read`, …)
2. Add the Dynatrace MCP server config to your agent (Claude Code: `.mcp.json` at the project root, or `claude mcp add` (stored in `~/.claude.json`); VS Code with GitHub Copilot: `.vscode/mcp.json` in the project; Cursor and other clients: the MCP configuration file named in that client's own documentation)
3. Test with a tool call from the agent

**Use cases:**
- *In-IDE notebook authoring* — generate DQL while writing the markdown around it
- *Incident response* — Claude Code investigates a deployed service, calls `query-problems` and `execute-dql`, summarizes findings
- *Custom agents* — your own LangChain / LangGraph agent uses Dynatrace MCP as one of many tools

Auth and IAM bind the MCP integration to your IAM policy — same `davis:analyzers:execute` scope as the Anomaly Detection app, same `storage:events:read` for problem queries.

> **Custom alerts move from the app to Settings (SaaS 1.344).** *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings. Because Anomaly Detection is deprecated, we highly recommend that you use Settings to access your existing configurations and create new ones."* SaaS 1.344 rolls out to tenants in stages — check your tenant's version before following either path. On earlier versions the **Anomaly Detection** app is where custom alerts are created, and it is the app the scope comparison above refers to.

> <sub>**Sources:**</sub>
> - <sub>[Anomaly Detection (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection/anomaly-detection-app) — *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings."*</sub>
> - <sub>[Dynatrace MCP server (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/dynatrace-mcp) — *"both the user and the token must have the following permissions to access and invoke server tools"* (`mcp-gateway:servers:invoke`, `mcp-gateway:servers:read`); *"In the .vscode folder, create or open mcp.json file in your project."*</sub>
> - <sub>[IAM policy statements (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies/advanced/iam-policystatements)</sub>
> - <sub>[Connect Claude Code to tools via MCP (Anthropic docs)](https://code.claude.com/docs/en/mcp) — *"Project-scoped servers enable team collaboration by storing configurations in a `.mcp.json` file at your project's root directory."*</sub>

<a id="agentic"></a>
## 6. Agentic Patterns: AutomationEngine and Approval-Based Remediation

Agentic workflows are an emerging area in 2026. The intent: detect a problem (Causal AI), propose a remediation (Generative AI), execute under policy guardrails (workflow + AutomationEngine), surface the human approval / post-action audit.

> **Two platform moves in this space (SaaS 1.344 and 1.346).** An **SRE Agent workflow template** ships with 1.344 (rollout from 07/29/2026): production problems trigger automated root-cause analysis and impact annotations. It is a worked instance of exactly the pattern below — detect, analyse, annotate — and lands on the *suggest* side of the line, annotating rather than acting, which is why it is a reasonable first agentic workflow to adopt. Separately, **Dynatrace Assist gains an agentic mode** in 1.346 (rollout from 08/25/2026), where embedded conversation starters perform live environment analysis rather than answering from documentation; 1.344 added role, expertise-level, language, and tone personalisation. Assist moving from answering to analysing puts it inside the guardrail model below — the Scope, Policy and Audit questions now apply to it, not just to workflows you author. The suggest-mode posture below is unchanged by either.
>
> <sub>Sources: [What's new in Dynatrace SaaS 1.344 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-344), [What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-346)</sub>

> **SaaS 1.349 (rollout from 10/27/2026): the SRE Agent as a ready-made agent.** The 1.349 release notes list it under the **Run agent** workflow action: *"Run agent: run a ready-made agent as a workflow step, with no prompt to write. The first is the SRE Agent, pre-configured by Dynatrace with its instructions and tool selection."* Verify the release has reached your tenant; until it has, the 1.344 template above remains the working path.
>
> <sub>**Sources:** [What's new in Dynatrace SaaS 1.349 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-349), [Set up SRE Agent (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/dynatrace-intelligence-integrations/sre-agent) — *"The Site Reliability Engineering (SRE) Agent is a Dynatrace agentic workflow that uses agentic AI to analyze triggered problems"*</sub>

> **Run agent workflow action — licensing, permission and limits (Dynatrace 1.347+).** *"Starting with Dynatrace version 1.347+, using Dynatrace Intelligence AI outside the Assist UI, Dashboards, and Notebooks is subject to license consumption according to your existing licensing agreement and requires a DPS license that includes AI Units capabilities."* On a non-DPS licensing model, or without that capability, you are *"no longer able to use agentic AI workflow actions."* The action needs `ai:operator:execute` and `app-engine:apps:run` alongside `mcp-gateway:servers:invoke`, `mcp-gateway:servers:read` and `document:documents:read`, and the standard agentic and generative AI limits apply: 50 requests per 15 minutes per user, 150 per 15 minutes across the environment, and 120 seconds per request. A frequently scheduled agent workflow can throttle every other agentic and generative AI use in the environment.
>
> <sub>**Sources:** [Run agents in Workflows (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/dynatrace-intelligence-integrations/dynatrace-intelligence-run-agent-workflows) — *"Starting with Dynatrace version 1.347+, using Dynatrace Intelligence AI outside the Assist UI, Dashboards, and Notebooks is subject to license consumption"*; *"no longer able to use agentic AI workflow actions"*; *"all other Dynatrace Intelligence agentic and generative AI functionality might be throttled due to reaching the request limit"*; *"Individual user requests 50 requests per 15 minutes All user requests across the environment 150 requests per 15 minutes"* (read 11/11/2026; limits re-read 11/21/2026)</sub>

**Three guardrails to enforce:**

1. **Scope** — which environments / namespaces / clusters can the agent act on?
2. **Policy** — what action types are allowed without human approval (read-only / limited write / restart) vs. require approval (config change, scaling)?
3. **Audit** — where is the agent's reasoning logged? Audit must capture the prompt, the data the agent saw, and the action taken.

**Practical 2026 posture:** keep agentic remediation in **suggest mode** for the first 60–90 days. The agent posts the proposed remediation as a Slack / Teams / ticket comment — a human approves, a workflow executes. Move to fully automated only once the suggested-action quality is consistently high in your environment.

<a id="cross"></a>
## 7. Cross-Series Pointers

- **WFLOW** — workflows fundamentals (this notebook adds the AI-task lens)
- **AUTOM** — config-as-code, deployment automation
- **AIOPS-04** — Dynatrace Assist as the chat surface that calls many of these same APIs
- **AIOPS-07** — end-to-end Detect → Investigate → Remediate use cases that compose all of the above

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
