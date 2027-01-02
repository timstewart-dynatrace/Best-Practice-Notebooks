# AIOPS-01: Dynatrace Intelligence Overview

> **Series:** AIOPS — Dynatrace Intelligence | **Notebook:** 1 of 8 | **Created:** May 2026 | **Last Updated:** 01/02/2027

## Overview

**Dynatrace Intelligence** is the umbrella over the platform's AI capabilities. Three categories work together — Causal AI grounds every analysis in topology, Predictive AI projects metrics forward, Generative AI translates between natural language and DQL.

This notebook orients you to the surface area: what the categories are, where they appear in the product, what data each one operates on, and where to dive in next.

**Audience:** Platform admin, SRE, observability lead.

**Outcome:** A mental map of Dynatrace Intelligence — and a starting place for any AIOps initiative.

![Dynatrace Intelligence Architecture](images/01-dynatrace-intelligence-overview.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Layer | Components |
|-------|-----------|
| User Surface | Problems app, Anomaly Detection app, Dynatrace Assist (chat), Workflows, MCP server (IDE / agent integration) |
| AI Categories | Causal AI (RCA), Predictive AI (forecasts), Generative AI (DQL2NL) |
| Foundation | Smartscape topology, Grail data lakehouse |
For environments where SVG doesn't render
-->

---

## Table of Contents

1. [The Three AI Categories](#three-categories)
2. [Where AI Surfaces in the Product](#surfaces)
3. [The Data Foundation: Smartscape + Grail](#foundation)
4. [Quick Reality Check: What Davis Is Doing Right Now](#reality-check)
5. [The Series Map](#series-map)
6. [Next Steps](#next-steps)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS with Grail (Dynatrace Platform / Gen3) |
| **Permissions** | `storage:events:read`, `storage:buckets:read` for problem queries; `davis:analyzers:execute` for analyzer notebooks (introduced later in series) |
| **Apps** | Problems app, Anomaly Detection app (custom alerts are created in **Settings** from SaaS 1.344 — § 2), Notebooks app |
| **Optional** | Dynatrace Assist enabled (most modern tenants); MCP server for AIOPS-06 |

<a id="three-categories"></a>
## 1. The Three AI Categories

Dynatrace Intelligence does not pile every AI buzzword into one model. It separates by **what kind of question you're asking**.

| Category | Question it answers | Examples in product |
|----------|--------------------|---------------------|
| **Causal AI** | *Why did this happen?* | Davis Problems, automatic root cause analysis, dependency-aware event correlation |
| **Predictive AI** | *What will happen, or what's outside normal?* | Auto-adaptive baselines, seasonal baselines, forecasts, novelty detection |
| **Generative AI** | *Translate between English and DQL — explain, summarize, generate* | Dynatrace Assist (chat), DQL2NL skill, Problems app summaries |

**Causal ≠ Correlation.** Causal AI reasons over the Smartscape topology graph: it knows that service A depends on service B which runs on host C, so when an anomaly fires on C it can attribute the symptom on A. Generic ML correlation engines see the symptoms but can't reliably point to the cause.

**Predictive ≠ Generative.** A seasonal baseline is a statistical model — it has nothing in common with an LLM. Both are AI; they sit in different boxes for different jobs.

<a id="surfaces"></a>
## 2. Where AI Surfaces in the Product

| Surface | Powered by | What you see |
|---------|-----------|--------------|
| **Problems app** | Causal AI + Generative summaries | Grouped problems, ranked root cause, narrative summary |
| **Anomaly Detection app** (deprecated; from SaaS 1.344 custom alerts are created in **Settings**) | Predictive AI (analyzers) | Detector configurations, custom alerts, baseline reviews |
| **Smartscape Davis** | Causal AI | Dependency-aware problem grouping happens implicitly |
| **Dynatrace Assist (chat)** | Generative AI | Natural-language DQL, query explanation, conversation starters |
| **Kubernetes app** | Generative AI | Warning-signal explanations |
| **Databases app** | Generative AI | Execution plan clarification |
| **Workflow tasks** | All three categories | Schedule analyzer runs; summarize problems; notify |
| **Notebooks (DQL cells)** | All three categories | Davis CoPilot side panel; DQL2NL on selected query |
| **AI Observability** | *Your* GenAI app, not Dynatrace's AI | GenAI / LLM span analysis, token cost — plus a dedicated Smartscape view (SaaS 1.344). Evaluations now run in Arize AX; the Evaluations screen is being retired |

Most surfaces compose categories. The Problems app is the clearest example — Causal AI groups the events into a problem, and a Generative AI summary explains it in English.

**The last row is the inverse of the other eight.** Rows 1–8 are Dynatrace applying AI to *your* data. AI Observability is *your team observing your own GenAI applications* — Dynatrace is the observability tool, not the intelligence. It earns a place in this table only because readers asking "where does AI show up in the product?" land here first and would otherwise miss it entirely. For ingest mechanics, the `gen_ai.*` attribute namespace, and the conversation-tracking pattern, see **AIOPS-06 § 1**.

> **SaaS 1.344 (rollout from 07/29/2026)** added the dedicated Smartscape view and the standalone Evaluations screen. On a tenant still below 1.344, prompt evaluations surface inside the general app views.

> **`dt-evals` has received security fixes only since January 1, 2027, and the Evaluations tab reaches end of life on January 31, 2027. Send your traces to Arize AX now if you have not started, and finish the move before January 31, 2027.** *"dt-evals receives security fixes only from January 1, 2027, and the Evaluations tab reaches end of life on January 31, 2027."* Evaluation results already written to Dynatrace remain available as business events (`event.type == "gen_ai.evaluation.result"`) for as long as your bucket retention keeps them. To move your evaluations, follow [Evaluate AI applications with Arize AX (DT docs)](https://docs.dynatrace.com/latest/observe/get-started/evaluate-with-arize-ax). If OneAgent instruments the app, that page says of sending OneAgent traces to Arize AX: *"Not available yet. To evaluate these requests now, also instrument them with OpenInference or OpenTelemetry and add an Arize AX exporter in your code or in the Collector."*

> **Custom alerts move to Settings (SaaS 1.344).** *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings. Because Anomaly Detection is deprecated, we highly recommend that you use Settings to access your existing configurations and create new ones."* SaaS 1.344 rolls out to tenants in stages — check your tenant's version before following either path. On earlier versions the **Anomaly Detection** app is where custom alerts are created, and the *Anomaly Detection app* row above describes that path.

> <sub>**Sources:** [Anomaly Detection (DT docs)](https://docs.dynatrace.com/latest/intelligence/anomaly-detection-app) — *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings."*, [AI Observability (DT docs)](https://docs.dynatrace.com/latest/observe/ai-observability-for-generative-ai) — *"dt-evals receives security fixes only from January 1, 2027, and the Evaluations tab reaches end of life on January 31, 2027."*; *"Arize AX, from Arize, a Dynatrace company, is where you evaluate the quality of your LLM applications and agents."* (page updated 12/14/2026, read 12/25/2026), [Evaluate AI applications with Arize AX (DT docs)](https://docs.dynatrace.com/latest/observe/get-started/evaluate-with-arize-ax) — *"Before January 1, 2027, send your traces to Arize AX as well."*; *"Before January 31, 2027, stop dt-evals and move dashboards and alerts on evaluation scores to Arize AX."* (read 12/25/2026)</sub>

<a id="foundation"></a>
## 3. The Data Foundation: Smartscape + Grail

Dynatrace Intelligence sits on two distinct foundations:

**Smartscape** is the real-time dependency graph — every entity (host, process, service, K8s object, AWS resource) and every observed relationship between them. Causal AI walks this graph to localize root cause.

**Grail** is the data lakehouse — logs, events, spans, business events, problems, all in one queryable store. Predictive analyzers run over Grail timeseries; the Problems app reads from `dt.davis.problems`; Dynatrace Assist generates DQL that targets Grail.

Without Smartscape, Dynatrace would have correlation. With Smartscape, it has causation. Without Grail, the AI has no consistent corpus to reason over. Both are prerequisites — neither is replaceable.

<a id="reality-check"></a>
## 4. Quick Reality Check: What Davis Is Doing Right Now

Before we go deeper, let's see Davis at work in your tenant. The next two queries answer:

1. *What problems is Causal AI surfacing right now?*
2. *How busy is the underlying signal stream that gets grouped into those problems?*

If problem counts are low, that's a healthy environment — not a quiet one. If raw signal counts are very high but problem counts are low, Causal AI is doing the right thing: collapsing noise into a small number of actionable problems.

```dql
// Active problems right now, by category
fetch dt.davis.problems, from:-2h
| filter event.status == "ACTIVE"
| summarize active_problems = count(), by:{event.category}
| sort active_problems desc
```

```dql
// Raw Davis signal volume in the last hour
// (all Davis events — including INFO/WARNING observations that never open a problem)
fetch dt.davis.events, from:-1h
| summarize signal_count = count(), by:{event.category}
| sort signal_count desc
```

**Reading the result:** Read the two queries as a snapshot of activity, not as a ratio: the first counts problems that are open now, the second every Davis event in the last hour, so their windows and grain differ. On a tenant with observation-mode detectors, most of that event stream is INFO and WARNING events that never become problems. For the Causal AI compression ratio, compare problem-eligible signals with problems over the same window and interval, as the signal-to-problem pair in **AIOPS-07** § 5 does — the higher that ratio, the more noise the platform is keeping off your alerting plate.

> **Note on data objects:** `dt.davis.problems` carries grouped problems (`event.kind == "DAVIS_PROBLEM"`). `dt.davis.events` carries raw signals (`event.kind == "DAVIS_EVENT"`). They are sibling streams. `fetch dt.davis.events | filter event.kind == "DAVIS_PROBLEM"` returns zero rows — **not because the form was deprecated, but because it filters the wrong table**: `dt.davis.events` has only ever carried `DAVIS_EVENT`. It is a category error, so there is no migration to look for; use `fetch dt.davis.problems` for problem-shaped queries. Verified 08/27/2026: over 7 days `dt.davis.events` returned 206,023 rows, all `DAVIS_EVENT`, and 0 when filtered to `DAVIS_PROBLEM`, while `dt.davis.problems` returned 2,774.

<a id="series-map"></a>
## 5. The Series Map

| Notebook | Topic | When to read |
|----------|-------|--------------|
| AIOPS-01 | Overview *(you are here)* | Orientation |
| AIOPS-02 | Anomaly Detection | When tuning detectors or reasoning about baseline strategy |
| AIOPS-03 | Davis AI — Problems & RCA | When investigating a specific incident or designing problem-driven workflows |
| AIOPS-04 | Davis CoPilot — Dynatrace Assist | When integrating natural-language interaction into your team's workflow |
| AIOPS-05 | AI Models | When you need to understand which model is doing what under the hood |
| AIOPS-06 | AI Integrations & Agentic Workflows | When extending AI into automation, MCP servers, or external IDEs |
| AIOPS-07 | Putting It Together | End-to-end Detect → Investigate → Remediate patterns |
| AIOPS-99 | Series Summary | Cross-reference index, next steps, where AIOPS sits in the broader maturity model |

**Cross-references to other series** (because AIOPS does not stand alone):

- **WFLOW** (Workflows & Alert Notifications) — once you have problems detected here, route them through WFLOW
- **AUTOM** (Configuration Automation) — anomaly detection settings as code via Monaco / Terraform
- **ADOPT** (Adoption & Maturity) — observability maturity model (ADOPT-01); the AIOps stages are in AIOPS-07 §6
- **DASH** (Dashboards) — problem-driven SLO and executive reporting

<a id="next-steps"></a>
## 6. Next Steps

1. **Open the Problems app** and scan the last 24 hours. Are problems grouped by Causal AI in a way that matches your operational mental model?
2. **Open Anomaly Detection app** to see what detectors are active — on SaaS 1.344 and later, custom alerts are in **Settings** instead (§ 2). (We go deep in AIOPS-02.)
3. **Open a notebook and try Dynatrace Assist** — ask in plain English: *"show me the slowest services in the last hour."* (We go deep in AIOPS-04.)
4. **Read AIOPS-02** if you want to start tuning detectors. **Read AIOPS-03** if a problem in production has your attention right now.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
