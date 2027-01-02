# AIOPS-06: AI Integrations and Agentic Workflows

> **Series:** AIOPS — Dynatrace Intelligence | **Notebook:** 6 of 8 | **Created:** May 2026 | **Last Updated:** 01/02/2027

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
5. [Connecting AI Agents: MCP Server, Plugins, dtctl and dtwiz](#mcp)
6. [Agentic Patterns: AutomationEngine and Approval-Based Remediation](#agentic)
7. [Cross-Series Pointers](#cross)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS Gen3 |
| **Apps** | Workflows app; Notebooks app |
| **Permissions** | `davis:analyzers:execute`, `storage:events:read`, `storage:buckets:read`, `storage:spans:read` (§1a), `storage:metrics:read` (§4), `storage:system:read` (§2 `dt.system.query_executions` query), `automation:workflows:run`, `automation:workflows:write` (§2–§4 build workflows) |
| **For MCP integrations (§5)** | A Dynatrace plugin or MCP server connection in your agent (Claude Code, Cursor, GitHub Copilot), and a platform token or OAuth client with `mcp-gateway:servers:invoke` and `mcp-gateway:servers:read`; the MCP analyzer tools also need `storage:buckets:read`, `davis:analyzers:read` and `davis:analyzers:execute` |
| **For external LLMs** | Provider credentials (OpenAI / Anthropic / Bedrock / Vertex) configured as Dynatrace credentials |
| **For the generative AI tutorials (§2–§3)** | `davis-copilot:conversations:execute` permission, and a DPS license that includes AI Units capabilities |

> <sub>**Sources:** [IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements) — *"storage:spans:read Grants permission to read records from the spans-table"* and *"storage:metrics:read Grants permission to read timeseries from the metrics-table"*; [Generative AI in workflows: DQL cost (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-generative-ai-in-workflows-dql) and [Generative AI in workflows: examples (DT docs)](https://docs.dynatrace.com/latest/intelligence/generative-ai-in-workflows-examples) — prerequisites: *"Conversational recommender ( ALLOW davis-copilot:conversations:execute; ) permission."* and *"DPS license that includes AI Units capabilities."*; [Dynatrace MCP server (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-mcp) — *"Both the user and the token require `storage:buckets:read`, `davis:analyzers:read`, and `davis:analyzers:execute` permissions."*</sub>

<a id="surfaces"></a>
## 1. Three Integration Surfaces

**Workflow AI tasks (in-platform).** Dynatrace Workflows can call AI tasks: run an analyzer, generate a summary, route through an external LLM. Best for *scheduled* and *event-driven* automation that lives entirely inside the platform.

**Dynatrace MCP server (platform → external agent).** Exposes the platform's AI surface as MCP tools — Generate query, Run query, the analyzer family, Search support resources, Search troubleshooting guides (§5c lists them all). Best when your team wants Dynatrace context inside Claude Code, Cursor, or GitHub Copilot.

**AutomationEngine.** The orchestration layer that wraps workflows for higher-level automation patterns — predictive maintenance, approval-based remediation, ChatOps integration.

These three are complementary, not exclusive. A mature observability practice uses all three for different jobs.

> **Adjacent capability — AI Observability (monitoring *your own* GenAI apps).** Distinct from the three Dynatrace-Intelligence integration surfaces above: **AI Observability** ingests GenAI / LLM telemetry from your *own* applications as OpenTelemetry spans. It reads Dynatrace's native `gen_ai.*` attributes — so OpenTelemetry instrumentation that follows the GenAI semantic conventions and OneAgent's Python GenAI auto-instrumentation (Bedrock / OpenAI / Azure OpenAI / LangChain, OneAgent 1.339+) flow straight in. [OneAgent 1.351 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-351) (rollout from 12/01/2026; check the version your hosts run) adds two items: *"OneAgent now supports OpenAI Node.js SDK for OpenTelemetry and Azure OpenAI."* and *"We added experimental tracing for GenAI LiteLLM Python applications."* For OpenTelemetry-based ingestion the AI Observability page now recommends **OpenInference** (the Arize AI standard), and **OpenLLMetry reaches end of support on January 31, 2027** (corrected 11/11/2026 — this paragraph previously listed OpenLLMetry as a native path). OpenInference uses its own `llm.*` attributes. Set `OPENINFERENCE_ENABLE_GENAI_SEMCONV=true` (it is off by default) and the instrumentors also write `gen_ai.*` attributes, which AI Observability reads without extra processing. For OpenInference libraries without native support, such as OpenInference for Java or older versions, normalize the attributes with the `gen_ai_normalizer` processor in an OTel Collector. Prerequisites: a DPS license with Traces powered by Grail, OTLP ingestion enabled, and a platform token with the `openpipeline:traces:ingest` scope, or a Classic access token with the Ingest OpenTelemetry traces (`openTelemetryTrace.ingest`) scope.

> <sub>**Sources:** [Get started with OpenInference and AI Observability (DT docs)](https://docs.dynatrace.com/latest/observe/get-started/openinference) — *"When you set `OPENINFERENCE_ENABLE_GENAI_SEMCONV=true`, the instrumentors also write `gen_ai.*` attributes, so Dynatrace AI Observability can read the spans without extra processing."*; *"The variable is off by default, so always set it."*; *"For those libraries, normalize the attributes to `gen_ai.*` with the `gen_ai_normalizer` processor in an OTel Collector."* (read 12/19/2026), [AI Observability (DT docs)](https://docs.dynatrace.com/latest/observe/ai-observability-for-generative-ai) — *"For OpenTelemetry-based ingestion, use OpenInference."*, *"OpenLLMetry reaches end of support on January 31, 2027."* (read 11/11/2026), [OneAgent 1.339 (DT docs)](https://docs.dynatrace.com/latest/news/oneagent/sprint-339) — *"OneAgent now provides automatic instrumentation for Python applications that use AWS Bedrock, OpenAI, Azure OpenAI, and LangChain."*</sub>

<a id="ai-observability"></a>
### 1a. AI Observability: monitoring your own GenAI applications

#### Where it surfaces

**SaaS 1.344 (rollout from 07/29/2026)** added two dedicated surfaces: a **Smartscape view** for GenAI topology, and a standalone **Evaluations** screen for prompt evaluations. On a tenant still below 1.344, prompt evaluations surface inside the general app views — the underlying span data is identical either way.

> **`dt-evals` has received security fixes only since January 1, 2027, and the Evaluations tab reaches end of life on January 31, 2027. Send your traces to Arize AX now if you have not started, and finish the move before January 31, 2027.** *"dt-evals receives security fixes only from January 1, 2027, and the Evaluations tab reaches end of life on January 31, 2027."* Evaluation results already written to Dynatrace remain available as business events (`event.type == "gen_ai.evaluation.result"`) for as long as your bucket retention keeps them. To move your evaluations, follow [Evaluate AI applications with Arize AX (DT docs)](https://docs.dynatrace.com/latest/observe/get-started/evaluate-with-arize-ax). If OneAgent instruments the app, that page says of sending OneAgent traces to Arize AX: *"Not available yet. To evaluate these requests now, also instrument them with OpenInference or OpenTelemetry and add an Arize AX exporter in your code or in the Collector."*
>
> <sub>**Sources:** [AI Observability (DT docs)](https://docs.dynatrace.com/latest/observe/ai-observability-for-generative-ai) — *"dt-evals receives security fixes only from January 1, 2027, and the Evaluations tab reaches end of life on January 31, 2027."*; *"Arize AX, from Arize, a Dynatrace company, is where you evaluate the quality of your LLM applications and agents."* (page updated 12/14/2026, read 12/25/2026), [Evaluate AI applications with Arize AX (DT docs)](https://docs.dynatrace.com/latest/observe/get-started/evaluate-with-arize-ax) — *"Before January 1, 2027, send your traces to Arize AX as well."*; *"Before January 31, 2027, stop dt-evals and move dashboards and alerts on evaluation scores to Arize AX."* (read 12/25/2026)</sub>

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

> **Attribute-existence note.** `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` are present in the Dynatrace semantic dictionary (stability: *experimental*), as is `dt.rum.session.id` (stability: *stable*). **`gen_ai.conversation.id` and `session.id` are not**. `gen_ai.conversation.id` is an application-set span attribute that you populate, per the implementation below; `session.id` is set by AI Observability as an alias for it. Neither is a platform-declared field. That is expected for this pattern, but it means a typo in the attribute name fails silently: the query returns zero rows rather than an error. Confirm the attribute is arriving before you build on it.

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

**Verification status:** syntax-verified **and executed** against a live tenant on 07/30/2026 — the query parses and runs. It returned **0 rows**, because that tenant ingests no GenAI telemetry. So the query *shape* is confirmed; *field population* is not, and cannot be from this environment. Note also that `gen_ai.conversation.id` and `feedback.rating` are **application-set attributes, not platform fields** — they exist only if your instrumentation writes them, they will not appear in the semantic dictionary, and a misspelling fails **silently** with zero rows rather than an error. Confirm the attributes are populated in your own environment before building on it.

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

> <sub>**Sources:** [Conversation ID and agent session tracking (DT docs)](https://docs.dynatrace.com/latest/observe/sample-use-cases/conversation-and-session-tracking) — *"A `SessionIdExporter` wrapper copies the staged value to `gen_ai.conversation.id`"*, [Semantic Dictionary — `gen_ai` fields (DT docs)](https://docs.dynatrace.com/latest/reference/semantic-dictionary). **Dictionary:** `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` (`experimental`), `dt.rum.session.id` (`stable`); no row for `gen_ai.conversation.id` or `session.id` under `filter contains(name, "conversation") or name == "session.id"`, read 09/28/2026 (control: the same filter returned `messaging.message.conversation_id`).</sub>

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

Drop `user.email` from the `by:` clause and add `query_string` (truncated) to surface the biggest individual queries. Then pass the top queries to a Dynatrace Intelligence generative AI task in the same workflow for a plain-English explanation and optimization suggestion — the pattern in the *Optimize DQL cost with Workflows* tutorial. (The MCP Explain query tool does the same job for an external agent. Inside a workflow, the agentic Run agent action works *"by using Dynatrace agentic tools"* and needs `mcp-gateway:servers:invoke`.)

> <sub>**Sources:** [Optimize DQL cost with Workflows (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-generative-ai-in-workflows-dql). [Run agents in Workflows (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-intelligence-run-agent-workflows) — *"ensure that you have the following permissions: ai:operator:execute app-engine:apps:run mcp-gateway:servers:invoke mcp-gateway:servers:read document:documents:read. … Depending on the tools you use, you might need additional permissions."*</sub>

<a id="wf-summary"></a>
## 3. Workflow Tutorial: Summarize Open Problems

**Pattern:** scheduled workflow runs every shift / every morning, gathers active problems, sends to a Generative AI task for narrative summary, and posts to Slack / Teams / email.

**When to use:** ops teams running shift handoffs; leadership wanting a daily problem digest without staring at the Problems app.

**The shape:**
1. **Trigger** — cron (e.g., 8 AM weekdays)
2. **Fetch** — query active problems
3. **Summarize** — Generative AI task composes the digest
4. **Post** — Slack / Teams / email notification

> <sub>**Sources:** [Summarize open problems with Workflows (DT docs)](https://docs.dynatrace.com/latest/intelligence/generative-ai-in-workflows-examples). The tutorial shows the per-problem form, not a schedule: *"From Event triggers, select a Problem trigger."*; *"When a new problem is opened, the workflow will automatically run and the Dynatrace Intelligence generative AI response will be sent to your email."* The scheduled digest above is this notebook's own variant, built on the same generative AI workflow action.</sub>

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

The tutorial is explicit that this is a workflow action, not an MCP call: *"To trigger the forecast from a workflow, you need the Analyze data action."* External agents reach the same forecasting capability through the MCP Predict timeseries tool (§5c).

> <sub>**Sources:** [Forecast disk and resource utilization (DT docs)](https://docs.dynatrace.com/latest/intelligence/use-cases-dynatrace-intelligence-for-workflows).</sub>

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
## 5. Connecting AI Agents: MCP Server, Plugins, dtctl and dtwiz

The Dynatrace MCP server is how an external agent (Claude Code, Cursor, GitHub Copilot, …) calls Dynatrace as a tool. From a single chat prompt, the agent can generate DQL, run it, and call Davis analyzers. The **Dynatrace for AI agents** page (first published 11/26/2026) puts the MCP server alongside the other ways to connect an agent and gives a guide for choosing one.

### 5a. Choose how to connect

| Your setup | Use | What the agent gets |
|------------|-----|---------------------|
| Claude Code, Cursor, Google Antigravity or Devin | The **Dynatrace plugin** | MCP server connection and agent skills in one install |
| Another MCP client, such as GitHub Copilot in VS Code | The **Dynatrace MCP server**, configured directly | Tool access; add the skills separately |
| An agent that works in a terminal, or your own scripts and pipelines | **`dtctl`** | Workflows, dashboards, DQL queries, SLOs and more from the command line; ships its own agent skill |
| No data in the environment yet | **`dtwiz`** (Preview) | Detects what runs on the machine and sets up monitoring for the host, its applications, Kubernetes clusters and cloud accounts |
| No external agent | **Dynatrace Assist** | The assistant built into the web UI, with no agent or token to set up (**AIOPS-04**) |

Every option combines two building blocks. **Skills** give the agent knowledge of Dynatrace: DQL syntax and how services, logs, traces, Kubernetes, cloud and security data are modelled. The **MCP server or `dtctl`** gives it access to your environment. Skills hold knowledge only, so an agent with skills but no MCP server or `dtctl` can write a query but cannot run it. The plugins bundle both; for any other agent, install the skills with `npx skills add dynatrace/dynatrace-for-ai`.

`dtctl` is built to be driven by agents: its `--agent` (`-A`) flag wraps every response in a JSON envelope with an `ok` flag, a `result`, stable error codes and follow-up `suggestions`, and it switches to agent mode by itself when it detects a known agent environment such as Claude Code, GitHub Copilot, Cursor or OpenCode. `dtwiz` keeps the platform token out of the conversation: the agent sets up only what you choose, and a terminal reads the token from the clipboard.

### 5b. Quick start: Claude Code

You need a SaaS environment on Latest Dynatrace and a platform token (or OAuth client) with `mcp-gateway:servers:invoke` and `mcp-gateway:servers:read`, plus the permissions of each tool the agent calls (§5c).

```bash
claude plugin install dynatrace@claude-plugins-official
export DT_ENVIRONMENT=https://<ENVIRONMENT_ID>.apps.dynatrace.com
export DT_PLATFORM_TOKEN=<PLATFORM_TOKEN>
claude
```

Set both variables before you start the session, then ask a first question, for example *"What are the active problems in my Dynatrace environment and their root causes?"* To confirm the plugin is installed, open the **Installed** tab in `/plugin`, or run `claude plugin list` in your shell. Cursor, Antigravity and Devin take the plugin from the [Dynatrace for AI](https://github.com/Dynatrace/dynatrace-for-ai) repository; any other MCP client is pointed at the MCP server endpoint shown on the MCP server page. For VS Code with GitHub Copilot, that configuration goes in `.vscode/mcp.json` in the project.

### 5c. Server tools and permissions

| Family | Tools | Permissions (user and token) |
|--------|-------|------------------------------|
| **DQL** | Generate query, Explain query | `davis-copilot:nl2dql:execute`, `davis-copilot:dql2nl:execute` |
| | Run query (returns up to 1,000 records) | `storage:buckets:read`, plus the table permission for the data, for example `storage:logs:read` |
| **Davis analyzers** | Predict timeseries, Detect timeseries novelty, Detect static threshold violations, Detect seasonal anomalies, Detect adaptive threshold violations | `storage:buckets:read`, `davis:analyzers:read`, `davis:analyzers:execute`, plus table permissions for the query |
| | Extract log patterns | The analyzer permissions, plus `storage:logs:read` |
| **Problems and Kubernetes** | List problems (the 200 most recent), Get problem details, List Kubernetes events | `storage:buckets:read`, `storage:events:read` |
| **Security** | List vulnerabilities, List compliance findings, List security events, Get security event details | `storage:buckets:read`, `storage:security.events:read` |
| **Topology** | Get entity by name, Get entity by ID | `storage:entities:read` |
| **Discovery** | Search documents | `document:documents:read` |
| | Search troubleshooting guides (Preview; needs **Enable document suggestion** in Settings) | `davis-copilot:document-search:execute` |
| | Search support resources (Dynatrace Documentation and Community) | `davis-copilot:conversations:execute` |
| **Agentic** | Operator (starts an agentic AI conversation; follow-up requests continue it; agentic AI must be enabled in the environment) | `ai:operator:execute`, `mcp-gateway:servers:read`, `mcp-gateway:servers:invoke`, `davis-copilot:conversations:execute` |

Tool names as the MCP server page lists them, read 12/22/2026. The page records a rename of every tool on 11/09/2026 and the addition of the Operator tool on 12/17/2026, and the identifier your MCP client shows can differ from these display names, so list your server's tools before scripting or prompting against a name.

**Scope and data.** A token works only within the scope of its user's permissions, so the agent cannot reach data the user cannot. What a tool returns is passed to the agent and the language model behind it, so grant the token only the permissions the use case needs. LLM-based tools such as Generate query use Dynatrace's agentic and generative AI, where your data is used only to enrich prompts and is not used to train or fine-tune models.

**Cost.** LLM-based tools (Generate query, Explain query) consume AI Units; other tools (Run query, Get entity by name, Predict timeseries) consume Standard Function Calls; and any DQL a tool runs is billed under the matching query capability, flagged `ai_generated`. An agent loop that re-runs broad queries shows up in query consumption, not only in AI Units.

### 5d. Ground the agent in current documentation

Dynatrace Documentation is published in forms an agent reads directly. Pointing the agent at them grounds its answers in current documentation rather than in its training data:

- **Markdown pages:** append `.md` to any page URL, for example `/latest/adopt/ai-agents.md`.
- **Indexes:** `llms.txt` lists the key pages of the whole site, each documentation space has its own more detailed `llms.txt`, and `llms-full.txt` lists every page in one file.
- **Reference data:** the OpenAPI specifications, technology support list, supported AWS services and the Classic-to-Latest cloud connection mapping are published as downloadable files, for when the agent needs exact schemas or complete lists.

### 5e. Use cases

- *In-IDE notebook authoring*: generate DQL while writing the markdown around it.
- *Incident response*: the agent investigates a deployed service, calls List problems and Run query, and summarizes the findings.
- *Custom agents*: your own LangChain or LangGraph agent uses the Dynatrace MCP server as one of many tools.

The MCP integration is bound to your IAM policy: the analyzer tools need the same `davis:analyzers:execute` scope as the Anomaly Detection app, plus `davis:analyzers:read` and `storage:buckets:read` (§5c), and the problem tools the same `storage:events:read`.

> **Custom alerts move from the app to Settings (SaaS 1.344).** *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings. Because Anomaly Detection is deprecated, we highly recommend that you use Settings to access your existing configurations and create new ones."* SaaS 1.344 rolls out to tenants in stages — check your tenant's version before following either path. On earlier versions the **Anomaly Detection** app is where custom alerts are created, and it is the app the scope comparison above refers to.

> <sub>**Sources:**</sub>
> - <sub>[Dynatrace for AI agents (DT docs)](https://docs.dynatrace.com/latest/adopt/ai-agents) — *"Skills hold knowledge only, so pair them with the MCP server or dtctl to reach your data."*</sub>
> - <sub>[Dynatrace MCP server (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-mcp) — *"both the user and the token must have the following permissions to access and invoke server tools"* (`mcp-gateway:servers:invoke`, `mcp-gateway:servers:read`); *"Starts an agentic AI conversation."*; *"In the .vscode folder, create or open mcp.json file in your project."* (read 12/22/2026)</sub>
> - <sub>[dtctl CLI (DT docs)](https://docs.dynatrace.com/latest/adopt/dtctl) — *"enables agent mode automatically when it detects a known agent environment"*</sub>
> - <sub>[dtwiz CLI (DT docs)](https://docs.dynatrace.com/latest/ingest/dtwiz) — *"Your platform token never goes into the chat."*</sub>
> - <sub>[Dynatrace for AI (Dynatrace GitHub)](https://github.com/Dynatrace/dynatrace-for-ai)</sub>
> - <sub>[Discover and install plugins (Claude Code docs)](https://code.claude.com/docs/en/discover-plugins) — *"Open the **Installed** tab in `/plugin`, which lists the plugin with its scope."*; *"In your shell, run `claude plugin list`, which prints the same list"*</sub>
> - <sub>[Anomaly Detection (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-app) — *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings."*</sub>
> - <sub>[IAM policy statements (DT docs)](https://docs.dynatrace.com/latest/reference/iam-policy-reference/iam-policystatements)</sub>

<a id="agentic"></a>
## 6. Agentic Patterns: AutomationEngine and Approval-Based Remediation

Agentic workflows are an emerging area. The intent: detect a problem (Causal AI), propose a remediation (Generative AI), execute under policy guardrails (workflow + AutomationEngine), surface the human approval / post-action audit.

> **Two platform moves in this space (SaaS 1.344 and 1.346).** An **SRE Agent workflow template** ships with 1.344 (rollout from 07/29/2026): production problems trigger automated root-cause analysis and impact annotations. It is a worked instance of exactly the pattern below — detect, analyse, annotate — and lands on the *suggest* side of the line, annotating rather than acting, which is why it is a reasonable first agentic workflow to adopt. Separately, **Dynatrace Assist gains an agentic mode** in 1.346 (rollout from 08/25/2026), where embedded conversation starters perform live environment analysis rather than answering from documentation; 1.344 added role, expertise-level, language, and tone personalisation. Assist moving from answering to analysing puts it inside the guardrail model below — the Scope, Policy and Audit questions now apply to it, not just to workflows you author. The suggest-mode posture below is unchanged by either.
>
> <sub>Sources: [What's new in Dynatrace SaaS 1.344 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-344), [What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-346)</sub>

> **SaaS 1.349 (rollout from 10/27/2026): the SRE Agent as a ready-made agent.** The 1.349 release notes list it under the **Run agent** workflow action: *"Run agent: run a ready-made agent as a workflow step, with no prompt to write. The first is the SRE Agent, pre-configured by Dynatrace with its instructions and tool selection."* Verify the release has reached your tenant; until it has, the 1.344 template above remains the working path.
>
> <sub>**Sources:** [What's new in Dynatrace SaaS 1.349 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-349), [Set up SRE Agent (DT docs)](https://docs.dynatrace.com/latest/intelligence/sre-agent) — *"The Site Reliability Engineering (SRE) Agent is a Dynatrace agentic workflow that uses agentic AI to analyze triggered problems"*</sub>

> **SaaS 1.353 (rollout from 12/14/2026): skill selection for the Prompt agentic AI action.** The 1.353 release notes say *"Users can now select which skills are available to agents running in the Prompt agentic AI action in Workflows."* Verify the release has reached your tenant before relying on it.
>
> <sub>**Sources:** [What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — *"Users can now select which skills are available to agents running in the Prompt agentic AI action in Workflows."*</sub>

> **Run agent workflow action — licensing, permission and limits (Dynatrace 1.347+).** *"Starting with Dynatrace version 1.347+, using Dynatrace Intelligence AI outside the Assist UI, Dashboards, and Notebooks is subject to license consumption according to your existing licensing agreement and requires a DPS license that includes AI Units capabilities."* On a non-DPS licensing model, or without that capability, you are *"no longer able to use agentic AI workflow actions."* The action needs `ai:operator:execute` and `app-engine:apps:run` alongside `mcp-gateway:servers:invoke`, `mcp-gateway:servers:read` and `document:documents:read`, and the standard agentic and generative AI limits apply: 50 requests per 15 minutes per user, 150 per 15 minutes across the environment, and 120 seconds per request. A frequently scheduled agent workflow can throttle every other agentic and generative AI use in the environment.
>
> <sub>**Sources:** [Run agents in Workflows (DT docs)](https://docs.dynatrace.com/latest/intelligence/dynatrace-intelligence-run-agent-workflows) — *"Starting with Dynatrace version 1.347+, using Dynatrace Intelligence AI outside the Assist UI, Dashboards, and Notebooks is subject to license consumption"*; *"no longer able to use agentic AI workflow actions"*; *"all other Dynatrace Intelligence agentic and generative AI functionality might be throttled due to reaching the request limit"*; *"Individual user requests 50 requests per 15 minutes All user requests across the environment 150 requests per 15 minutes"* (read 11/11/2026; limits re-read 11/21/2026)</sub>

**Three guardrails to enforce:**

1. **Scope** — which environments / namespaces / clusters can the agent act on?
2. **Policy** — what action types are allowed without human approval (read-only / limited write / restart) vs. require approval (config change, scaling)?
3. **Audit** — where is the agent's reasoning logged? Audit must capture the prompt, the data the agent saw, and the action taken.

**Practical posture:** keep agentic remediation in **suggest mode** for the first 60–90 days. The agent posts the proposed remediation as a Slack / Teams / ticket comment — a human approves, a workflow executes. Move to fully automated only once the suggested-action quality is consistently high in your environment.

<a id="cross"></a>
## 7. Cross-Series Pointers

- **WFLOW** — workflows fundamentals (this notebook adds the AI-task lens)
- **AUTOM** — config-as-code, deployment automation
- **AIOPS-04** — Dynatrace Assist as the chat surface that calls many of these same APIs
- **AIOPS-07** — end-to-end Detect → Investigate → Remediate use cases that compose all of the above

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
