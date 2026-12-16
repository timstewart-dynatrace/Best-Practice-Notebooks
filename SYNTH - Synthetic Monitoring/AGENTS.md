# AGENTS.md — SYNTH: Synthetic Monitoring

Per-series routing for AI agents. Repo-wide rules: [../AGENTS.md](../AGENTS.md).
Humans: see [README.md](README.md).

7 notebooks on Dynatrace Synthetic Monitoring: browser, HTTP, and network
availability (multi-protocol) monitors, private location deployment on
ActiveGates, and synthetic analytics/alerting — queried through
`dt.synthetic.events` and the `dt.synthetic.*` metric families (Synthetic on
Grail).

## Routing table

Read only the file(s) matching the question. All paths are under `markdown/`.

| When the question is about… | Read |
|---|---|
| Synthetic basics: monitor types, key concepts, first query; which query path to use for synthetic data — execution events (`dt.synthetic.events`, `dt.synthetic.detailed_events`) for per-failure diagnostics, `timeseries` metrics for rollups, entity definitions and their Smartscape equivalents — plus the key event fields | `-[SYNTH]-01-fundamentals.md` |
| Browser monitors: single-URL vs clickpaths, classic vs new browser experience (post-2026-01-26 tenants), validation and assertions; monitoring an authenticated **login flow** end to end — using a dedicated synthetic test account rather than a real user's, storing the credential in the credential vault first, validating that the login actually succeeded rather than that the page loaded, and what to do when the simple clickpath is not enough (JavaScript steps for random security questions and A/B-tested variants, Cookie-step session injection and its within-a-run-only boundary, HTTP auth dialogs) — plus the three enumerated authentication mechanisms and the fact that **MFA, one-time passwords and CAPTCHA are not among them**; the `dt.synthetic.browser.*` metric families split **monitor-level vs step-level**, with the classic-RUM `classic.total_duration` key against the new-RUM `user_events.*` / `user_actions.*` keys and the step-level `duration` (span) vs `total_duration` (sum) distinction; why Core Web Vitals (LCP/FCP/CLS) are RUM measurements and are *not* exposed as synthetic browser metric keys (go to WEBRUM instead) — until SaaS 1.352 (staged rollout from 12/01/2026), which writes Core Web Vitals metrics to Grail for browser monitors on the new JS agent | `-[SYNTH]-02-browser-monitors.md` |
| HTTP/API monitors: multi-step workflows passing values with a post-execution script (`api.setValue()` → `{variable_name}`), credential-vault references (`{CREDENTIALS_VAULT-<id>\|token}`), response validation (status code, text/regex, SSL expiry — JSON-path assertions are not a rule type; use `api.fail()` in a script), SSL certificate expiry (`result.statistics.peer_certificate_expiry_date`), DNS/TCP/TLS/TTFB timing breakdown | `-[SYNTH]-03-http-monitors.md` |
| Private locations: synthetic-enabled ActiveGate setup, browser baseline by ActiveGate version, the AG 1.331 floor for security-context-scoped access to results, deployment options (K8s/OpenShift containerized locations from UI-generated templates, not DynaKube; `METRIC_3RD_GEN_ENABLED` on the metric adapter), location health, troubleshooting; defining one declaratively via `POST /api/v2/synthetic/locations`, and the API 1.344 `minActiveGateCount`/`maxActiveGateCount`/`nodeSize` properties that finally make a single source-controlled definition sufficient | `-[SYNTH]-04-private-locations.md` |
| ICMP/ping, DNS, or TCP port checks: network availability (multi-protocol) monitors, `dt.entity.multiprotocol_monitor`, `network_availability_monitor_execution` events, protocol field discovery | `-[SYNTH]-05-network-monitoring.md` |
| Analyzing results: availability/success rates, `result.state`, performance and location comparison, synthetic SLOs, alerting strategies, dashboards | `-[SYNTH]-06-analytics.md` |
| Consolidated checklist: monitor type selection, frequency/location strategy, thresholds, alerting config, operational hygiene; selecting monitors in bulk by combining AND and OR tag operators in one selection (`tag(a),tag(b)` vs `tag(a,b)`), SaaS 1.344 | `-[SYNTH]-99-best-practice-summary.md` |

If more than three rows match, start with `-[SYNTH]-99-best-practice-summary.md`
and follow its pointers.

## Related series

- Real-user data that synthetic checks complement: `../WEBRUM - Web Real User Monitoring/`
- SLOs and error budgets built on synthetic availability: `../SLO - Service Level Objectives/`
- Routing synthetic-failure alerts to people and tools: `../WFLOW - Workflows and Alert Notifications/`

## Rules

- Read-only; markdown only (see repo-root AGENTS.md for the full format table).
- Filenames contain literal brackets and a leading dash — quote paths in shell.
- Prefer `smartscapeNodes` query forms when quoting; `fetch dt.entity.*`
  variants shown in these notebooks are deprecated alternatives.
- Cite by notebook ID (e.g. "SYNTH-03") and mention that the matching JSON in
  `notebooks/` can be imported into a Dynatrace tenant for interactive use.
