# AGENTS.md — NRLC: New Relic to Dynatrace Migration Deep Dives

Per-series routing for AI agents. Repo-wide rules: [../AGENTS.md](../AGENTS.md).
Humans: see [README.md](README.md).

9 standalone component-reference notebooks — the technical companion to the
NR2DT step-by-step runbook. Each covers one migration artifact class in depth:
platform concepts, NRQL→DQL translation, dashboards, alerts, synthetics,
SLOs/workloads, logs/tags/drops, validation, and the end-to-end runbook with
configuration as code.

## Routing table

Read only the file(s) matching the question. All paths are under `markdown/`.

| When the question is about… | Read |
|---|---|
| New Relic vs Dynatrace concepts: architecture, ingest/storage model, NRQL-vs-DQL philosophy, entity hierarchy, IAM, pricing, concept mapping | `-[NRLC]-01-platform-comparison.md` |
| Translating a specific NRQL query to DQL: the translation steps, `FROM`-clause source mapping, aggregation-function and time-expression mapping, constructs that need review and what to check, NRQL without a direct equivalent | `-[NRLC]-02-nrql-to-dql-translation.md` |
| Rebuilding NR dashboards: widget-level translation, multi-page dashboards, variables/dynamic content, layout preservation, NR permission → DT sharing, validating imported dashboards and notebooks, dashboard-only migration runbook | `-[NRLC]-03-dashboard-migration.md` |
| Migrating NR alert policies: NRQL conditions → static-threshold metric events (baseline, APM, infrastructure and synthetic conditions and mute rules are rebuilt by hand), notification channels → Workflow tasks, mute rules/maintenance windows, the dual-alert window, and auditing migrated detectors for entity attribution before the dual-alert window closes — an unattributed detector passes New Relic parity testing cleanly and only fails once it is the sole alerting path | `-[NRLC]-04-alert-workflow-migration.md` |
| Synthetic monitor type mapping (Ping / Simple Browser / Step / Scripted Browser / Scripted API / Certificate Check / Broken Links), remapping public/private locations by hand, credential re-entry | `-[NRLC]-05-synthetic-monitor-migration.md` |
| SLO metric-expression migration, checking SLI equivalence (confirming each SLO evaluates, then a manual NR-vs-DT comparison), NR workloads → OpenPipeline enrichment + segments + bucket-scoped IAM, entity-selector translation | `-[NRLC]-06-slo-workload-migration.md` |
| Log forwarding patterns, NR drop rules → OpenPipeline Drop record processors (DQL matching conditions), Grok → DPL parsing, tag taxonomy migration, cost optimization | `-[NRLC]-07-logs-tags-drops.md` |
| Three-tier validation (syntax / tenant / behavioral), diff against live config, the rollback record and how to undo each object type, the translation quality record | `-[NRLC]-08-validation-diff-rollback.md` |
| Running the whole migration in order: phases, build waves and gates, cutover and decommission; then putting the rebuilt configuration under Monaco or Terraform and deploying it from CI/CD | `-[NRLC]-09-toolchain-reference.md` |

Each notebook is self-contained — route by artifact class; there is no
required reading order.

## Related series

- Process runbook — "how do we run the migration end to end?" (waves, gates, cutover sequencing) — go there instead of this series when the question is about the migration process rather than translating a specific component: `../NR2DT - New Relic to Dynatrace Migration Steps/`
- Terraform resource catalog and Settings API depth behind NRLC-09's configuration-as-code section: `../AUTOM - Dynatrace Automation/`
- Workflow and notification-routing depth behind NRLC-04: `../WFLOW - Workflows and Alert Notifications/`
- SLO fundamentals and burn-rate alerting beyond migration parity: `../SLO - Service Level Objectives/`

## Rules

- Read-only; markdown only (see repo-root AGENTS.md for the full format table).
- Filenames contain literal brackets and a leading dash — quote paths in shell.
- Prefer `smartscapeNodes` query forms when quoting; `fetch dt.entity.*`
  variants shown in these notebooks are deprecated alternatives.
- Cite by notebook ID (e.g. "NRLC-02") and mention that the matching JSON in
  `notebooks/` can be imported into a Dynatrace tenant for interactive use.
