# AIOPS-05: AI Models — Causal, Predictive, and Generative

> **Series:** AIOPS — Dynatrace Intelligence | **Notebook:** 5 of 8 | **Created:** May 2026 | **Last Updated:** 12/19/2026

## Overview

Behind every Dynatrace Intelligence surface there's a specific model doing specific work. This notebook names the models, explains what each one is responsible for, and answers the questions admins ask about them: where do they live, what do they cost, and what is (or is not) bring-your-own.

**Audience:** Platform architect, AI / governance lead, anyone evaluating Dynatrace AI for regulatory or procurement reasons.

**Outcome:** A clear separation between what the platform's AI is, where each piece runs, and what is configurable vs. fixed.

![AI Model Categories](images/05-ai-model-categories.png)

<!-- MARKDOWN_TABLE_ALTERNATIVE
| Category | Examples |
|----------|----------|
| Causal | Dependency-aware root cause analysis |
| Predictive | Seasonal baseline, auto-adaptive baseline, forecast, novelty |
| Generative | Dynatrace Assist, DQL2NL, problem summaries |
For environments where SVG doesn't render
-->

---

## Table of Contents

1. [The Three Model Categories Recap](#categories)
2. [Causal AI Root Cause Analysis](#causal)
3. [Predictive AI — Baselines and Forecasts](#predictive)
4. [Seasonal Baseline](#seasonal)
5. [Generative Models — Where They Live](#generative)
6. [Bring Your Own Model — What's Possible](#byo)
7. [Cross-Series Pointers](#cross)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace Environment** | SaaS Gen3 |
| **Apps** | Notebooks app for the analyzer demos in this notebook |
| **Permissions** | `davis:analyzers:execute` for analyzer queries; `storage:metrics:read` and `storage:buckets:read` to run the DQL cell; standard read permissions otherwise |
| **Background** | AIOPS-01 for the umbrella; AIOPS-02 for anomaly detection mechanisms (this notebook is the *model* perspective on the same material) |

<a id="categories"></a>
## 1. The Three Model Categories Recap

| Category | What it does | Where it runs | Configurable? |
|----------|--------------|---------------|---------------|
| **Causal** | Topology-aware root cause | Davis backend | Root cause: no (Smartscape itself is the configuration). Problem grouping: from SaaS 1.352 (staged rollout from 12/01/2026), correlation rules let you *"decide how Dynatrace groups alert events into problems"*; verify they have reached your tenant |
| **Predictive** | Baselines, forecasts, novelty | Davis analyzer engine | Yes — sensitivity, sliding window, scope |
| **Generative** | LLM-backed Assist & summaries | Enterprise-vendor LLMs (Azure AI, AWS Bedrock) via Dynatrace; DQL generation uses a custom Dynatrace model | Limited — you can't swap the LLM |

Three different model families. Three different architectural approaches. Treat them differently.

> **Rolling out (SaaS 1.353): per-event overrides for the Causal model.** *"You can now set `dt.davis.is_rootcause_relevant`, `dt.davis.is_merging_allowed`, `dt.davis.analysis_time_budget`, and `dt.davis.analysis_trigger_delay` in OpenPipeline processing of Davis events. Davis problem detection uses the modified values, for example to exclude an event from root-cause analysis or from merging into existing problems."* Staged tenant rollout from 12/14/2026 — verify it has reached your tenant before relying on it.

> <sub>**Sources:** [AI models (DT docs)](https://docs.dynatrace.com/docs/shortlink/dynatrace-intelligence-ai-models) — *"Dynatrace Intelligence uses specialized AI models to analyze your environment and provide actionable insights."* It lists causal correlation, predictive AI and seasonal baseline under anomaly detection models, and DQL generation under generative AI models. [Auto-adaptive thresholds (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection/auto-adaptive-threshold) — *"Another important parameter for dynamic thresholds is the sliding window that is used to compare current measurements against the calculated threshold."* [What's new in Dynatrace SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352) — *"Define correlation rules to control how alert events group into problems"* [What's new in Dynatrace SaaS 1.353 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-353) — *"Davis problem detection uses the modified values, for example to exclude an event from root-cause analysis or from merging into existing problems."*; the page shows *"Rollout start: December 14, 2026"*</sub>

<a id="causal"></a>
## 2. Causal AI Root Cause Analysis

**The single biggest differentiator** of Dynatrace AI vs. correlation-based AIOps tools.

Causal AI does not run a statistical model over symptom signals to guess at co-occurrence. It walks the Smartscape topology graph and uses the dependency edges to attribute symptoms to upstream causes. Two events on dependent entities go into one problem; two events on independent entities stay separate.

**Inputs:** the Davis event stream (`dt.davis.events`) plus the live Smartscape graph.

**Output:** records in `dt.davis.problems`, each with a root-cause node in `root_cause.smartscape_entity` and an array of `smartscape.affected_entities`. These replace the deprecated `root_cause_entity_id` / `root_cause_entity_name` and `affected_entity_ids`, which still work and fill problems the Smartscape fields leave empty.

**Operator's job:** make Smartscape complete. Tag entities, instrument every service, declare custom dependencies where auto-discovery doesn't reach.

> <sub>**Sources:** [Upgrade from Classic problem notification to simple workflows (DT docs)](https://docs.dynatrace.com/docs/platform/upgrade/keep-problems-and-alerting-working/upgrade-guide-alert-notification) — *"root_cause_entity_id and root_cause_entity_name are deprecated in favor of root_cause.smartscape_entity, and affected_entity_ids in favor of smartscape.affected_entities"*, [Root cause analysis (DT docs)](https://docs.dynatrace.com/latest/intelligence/root-cause-analysis-concepts) — *"Dynatrace Intelligence root cause analysis uses all related monitoring data to identify interdependencies between the problem and other components"*</sub>

<a id="predictive"></a>
## 3. Predictive AI — Baselines and Forecasts

Predictive AI is a **family of statistical models** wrapped as Davis analyzers. Each model is purpose-built; each is callable directly from MCP, and all but novelty detection also run from the **Davis AI** panel of a Notebooks or Dashboards section (AIOPS-02 § 7).

> **Custom alerts built on these models move to Settings (SaaS 1.344).** *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings. Because Anomaly Detection is deprecated, we highly recommend that you use Settings to access your existing configurations and create new ones."* SaaS 1.344 rolls out to tenants in stages — check your tenant's version before following either path. On earlier versions the **Anomaly Detection** app is where custom alerts are created.

> <sub>**Sources:** [Anomaly Detection (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection/anomaly-detection-app) — *"Starting with Dynatrace version 1.344, custom alerts have moved to Settings."*</sub>

| Model | Purpose | MCP tool |
|-------|---------|----------|
| **Adaptive baseline** | Detect anomalies vs. learned recent baseline | `mcp__dynatrace__adaptive-anomaly-detector` |
| **Seasonal baseline** | Detect anomalies vs. recurring weekly/daily pattern | `mcp__dynatrace__seasonal-baseline-anomaly-detector` |
| **Static threshold** | Test against a fixed limit | `mcp__dynatrace__static-threshold-analyzer` |
| **Novelty detection** | Flag never-seen patterns | `mcp__dynatrace__timeseries-novelty-detection` |
| **Forecast** | Project a series forward | `mcp__dynatrace__timeseries-forecast` |

All five accept a `timeseries` query as input. Their output is a structured analyzer result — anomaly intervals, forecast bands with confidence intervals, novelty flags. Embeddable in workflows for scheduled analysis.

**Configuration knobs:**
- *Sliding window* (how many violating minutes within the window raise an event; up to 60 minutes)
- *Sensitivity* (how aggressive to be about flagging anomalies)
- *Scope* (per-entity, per-dimension, global)

Tuning these is the difference between alert fatigue and silent failure. The reference window (how far back is "learned") is not a knob: the model pages give a fixed span, the last seven days for auto-adaptive thresholds and the last 14 days for seasonal baseline.

> <sub>**Sources:** [Auto-adaptive thresholds (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection/auto-adaptive-threshold) — *"The reference values for threshold calculation are the metric data values over the last seven days."*, *"You can set the sliding window to a maximum of 60 minutes."*, [Seasonal baseline (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/reference/ai-models/seasonal-baseline) — *"The seasonal baseline model uses the metric values for each minute during the last 14 days as the reference for the baseline calculation."*</sub>

<a id="seasonal"></a>
## 4. Seasonal Baseline

Worth a closer look because it's where most teams underuse the platform.

Seasonal baseline learns the metric's recurring patterns — daily and weekly patterns, trained on the last 14 days. Detection considers the *expected value at this time of week*, not just "is the metric high."

**The use case:** any metric that varies with business activity. Login traffic peaks at 8 AM and noon. Order volume dips every weekend. ETL job durations peak on Sunday night. A static threshold or even an auto-adaptive baseline misses these — they see the seasonal peak as either noise or as the new normal.

**Common mistake:** applying seasonal baseline to a metric that doesn't have seasonality. The model still produces output, but validation falls back to a simple model whose calculated interval stays constant over time.

Below is an example that exercises the analyzer engine — pick a metric you know has weekly seasonality (host CPU on a business-hours app, for instance) and feed it in.

```dql
// Hourly host CPU for the last 14 days, per host
// (Feed this query to mcp__dynatrace__seasonal-baseline-anomaly-detector for evaluation.)
timeseries cpu = avg(dt.host.cpu.usage),
  by:{dt.entity.host},
  from:-14d,
  interval:1h
| limit 100
```

<a id="generative"></a>
## 5. Generative Models — Where They Live

Generative AI in Dynatrace is managed by Dynatrace — you do not see or swap the underlying LLM. Four things live in this category:

1. **DQL2NL skill** — translates DQL ↔ natural language
2. **Problem summaries** — narrative explanations in the Problems app
3. **Dynatrace Assist** — chat surface across the product
4. **Agentic AI (SaaS 1.346)** — Assist's embedded conversation starters *"can reason over tools and your live environment data to investigate and analyze"*, and once the agentic AI prerequisites are met the Assist chat runs in agentic mode by default too (AIOPS-04 §1)

**What you don't get:** model selection or fine-tuning on customer data. Dynatrace chooses the vendor models; the data-handling terms are the ones on the privacy page cited below — prompts go to LLMs hosted by enterprise vendors, and the DQL generation model is trained on internally generated data rather than customer data.

**What you do get:** vector-based grounding over Dynatrace docs and (via problem context) your own observability data when the assistant is invoked from a problem. AIOPS-04 §7 walks through what that page says about where prompts go and what is retained.

**What you can shape:** the responses. Personalization (SaaS 1.344) takes your profile and custom instructions — *"the more specific your profile and custom instructions, the more relevant Assist's answers"* — and the Knowledge Base app (SaaS 1.352, rollout from 12/01/2026; verify it has reached your tenant) *"lets you create and manage skills for Dynatrace Assist"*; *"Assist uses your skills as context when it answers questions and investigates issues."*

> <sub>**Sources:**</sub>
> - <sub>[Agentic and generative AI data privacy and security (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/agentic-and-generative-ai/agentic-and-generative-ai-data-privacy)</sub>
> - <sub>[What's new in Dynatrace SaaS 1.346 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-346)</sub>
> - <sub>[What's new in Dynatrace SaaS 1.344 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-344)</sub>
> - <sub>[What's new in Dynatrace SaaS 1.352 (DT docs)](https://docs.dynatrace.com/latest/news/saas/sprint-352)</sub>
> - <sub>[Get started with agentic and generative AI (DT docs)](https://docs.dynatrace.com/docs/dynatrace-intelligence/agentic-and-generative-ai/agentic-and-generative-ai-getting-started) — *"both Dynatrace Assist and embedded conversation starters run in agentic AI mode"*</sub>

<a id="byo"></a>
## 6. Bring Your Own Model — What's Possible

Practical answer in 2026: **the platform LLM is fixed; your AI integrations are not.**

What that means in practice:

| Surface | BYO model? | Notes |
|---------|-----------|-------|
| Dynatrace Assist | No | Hosted; not configurable |
| Problem summaries | No | Hosted; not configurable |
| Workflow AI tasks | Yes | Workflow tasks can call external LLMs (OpenAI, Anthropic, Bedrock, Vertex) — see AIOPS-06 |
| MCP-based agentic flows | Yes | Your agent (Claude Code, Cursor, GitHub Copilot) chooses its own LLM |
| Dynatrace AI app (community) | Varies | Community apps can wrap external models |

**Architectural takeaway:** keep tenant-grounded, in-product AI on the platform's models. Use BYO models for orchestration, automation, and any operation that benefits from a model your team can fine-tune or audit independently.

<a id="cross"></a>
## 7. Cross-Series Pointers

- **AIOPS-02** — the operator's perspective on the predictive models
- **AIOPS-06** — agentic / BYO model integrations via workflows and MCP
- **AUTOM-03 / AUTOM-04** — anomaly detection settings as code (Monaco / Terraform)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
