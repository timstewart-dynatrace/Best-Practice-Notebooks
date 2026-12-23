# AGENTS.md — OPIPE: OpenPipeline Beyond Logs

Per-series routing for AI agents. Repo-wide rules: [../AGENTS.md](../AGENTS.md).
Humans: see [README.md](README.md).

8 notebooks on OpenPipeline's non-log scopes: the six-scope architecture,
span filtering/enrichment/routing at ingestion, sampling-aware metric
extraction, cardinality control, business and security event pipelines,
cross-scope correlation patterns, pipeline group governance, and a
best-practice summary.

## Routing table

Read only the file(s) matching the question. All paths are under `markdown/`.

| When the question is about… | Read |
|---|---|
| The OpenPipeline configuration scopes and fixed pipeline stage sequence, default-pipeline anti-pattern, per-processor matching conditions vs separate pipelines vs pipeline groups, security context, ingestion-time vs query-time processing, primary fields/tags as routing keys, and `dt.temp.*` temporary fields that live only for the duration of processing and are discarded before write (SaaS 1.345, staged tenant rollout) | `-[OPIPE]-01-multi-scope-platform.md` |
| Dropping health-check/noise spans at ingestion, span attribute enrichment, span-to-event extraction (business, SDLC, Davis events), routing spans to buckets, span pipeline monitoring with self-monitoring metrics | `-[OPIPE]-02-span-processing-and-enrichment.md` |
| Extracting accurate RED metrics from sampled traces, why naive `count()` undercounts, detecting trace sampling (ATM/ALR fields, not `dt.system.sampling_ratio`) and extrapolating counts with the documented multiplicity formula, standard vs sampling-aware metric comparison | `-[OPIPE]-03-sampling-aware-metrics.md` |
| Dimension explosion, detecting high-cardinality fields, reduction strategies (attribute removal, value normalization, bucketing, hashing), metric dimension guardrails | `-[OPIPE]-04-cardinality-management.md` |
| Business event enrichment/metric extraction (`event.type`, `event.provider`), security event routing, compliance buckets, event-to-metric KPIs | `-[OPIPE]-05-business-and-security-event-pipelines.md` |
| Correlating logs/spans/metrics/events via shared dimensions, cascade processing, unified bucket families, when NOT to use OpenPipeline, production readiness checklist | `-[OPIPE]-06-cross-scope-design-patterns.md` |
| Running OpenPipeline pipeline groups: base vs member pipelines and the one-group rule, ownership and who may assign members or edit routes, which stages to mandate or give to teams, `memberStages` include/exclude, composition order (applied within each stage), routing to members only, limits (100 processors per base pipeline, 10 slots, 5 extraction pipelines), CI gating, verification DQL, Settings API and Terraform (`dynatrace_openpipeline_v2_<scope>_pipelinegroups`) examples | `-[OPIPE]-07-pipeline-group-governance.md` |
| Consolidated settings checklist: pipeline-per-scope rules, matching-condition and first-match stage rules, span drop filters, cardinality/security-context settings | `-[OPIPE]-99-best-practice-summary.md` |

If more than three rows match, start with `-[OPIPE]-99-best-practice-summary.md`
and follow its pointers.

## Related series

- OpenPipeline for logs — parsing, log buckets, log masking (this series covers the other five scopes): `../OPLOGS - OpenPipeline Logs/`
- Migrating from classic log processing to OpenPipeline (go there for the classic → OpenPipeline conversion path, not new pipeline design): `../OPMIG - OpenPipeline Migration/`
- Querying and analyzing spans *after* ingestion processing: `../SPANS - Distributed Tracing and Spans/`
- Business event analytics — funnels, revenue, KPIs (this series covers only their ingestion pipelines): `../BIZEV - Business Events & Funnel Analysis/`

## Rules

- Read-only; markdown only (see repo-root AGENTS.md for the full format table).
- Filenames contain literal brackets and a leading dash — quote paths in shell.
- Prefer `smartscapeNodes` query forms when quoting; `fetch dt.entity.*`
  variants shown in these notebooks are deprecated alternatives.
- Cite by notebook ID (e.g. "OPIPE-03") and mention that the matching JSON in
  `notebooks/` can be imported into a Dynatrace tenant for interactive use.
