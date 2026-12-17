# SYNTH-99: Best Practice Summary

> **Series:** SYNTH — Synthetic Monitoring | **Notebook:** 99 | **Created:** March 2026 | **Last Updated:** 12/17/2026

## Overview

This notebook consolidates every actionable best practice from the SYNTH series (notebooks 01-06) into a single reference of recommended starting settings. Each practice gives a concrete setting or value to start from, its priority level, and category; adjust it to your environment. Use this as a checklist when deploying or auditing Dynatrace synthetic monitoring.

---

## Table of Contents

1. [Monitor Selection](#monitor-selection)
2. [HTTP Monitor Configuration](#http-monitor-configuration)
3. [Browser Monitor Configuration](#browser-monitor-configuration)
4. [Network Monitor Configuration](#network-monitor-configuration)
5. [Scheduling and Frequency](#scheduling-and-frequency)
6. [Location Strategy](#location-strategy)
7. [Private Locations and ActiveGate](#private-locations-and-activegate)
8. [Validation and Assertions](#validation-and-assertions)
9. [Authentication and Security](#authentication-and-security)
10. [Performance Thresholds](#performance-thresholds)
11. [Alerting Configuration](#alerting-configuration)
12. [SLOs and Error Budgets](#slos-and-error-budgets)
13. [Dashboard and Reporting](#dashboard-and-reporting)
14. [Operational Hygiene](#operational-hygiene)

---

## Prerequisites

- ✅ Access to a Dynatrace environment with Synthetic Monitoring enabled
- ✅ Completed SYNTH-01 through SYNTH-06 (or using as a standalone reference)
- ✅ DQL query permissions (viewer role minimum)

<a id="monitor-selection"></a>
## 1. Monitor Selection

Choose the right monitor type for each use case.

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Use **HTTP monitors** for API health checks and REST endpoints | Monitor type: HTTP single request | Critical |
| Use **HTTP multi-step** for auth-token-then-API workflows | Monitor type: HTTP multi-step with variable extraction | Critical |
| Use **Single-URL browser monitors** for homepage/landing page availability | Monitor type: Browser single-URL | Critical |
| Use **Browser clickpath monitors** for multi-page user journeys (login, checkout) | Monitor type: Browser clickpath | Critical |
| Use **ICMP monitors** for host reachability and latency baseline | Monitor type: Network availability - ICMP | Recommended |
| Use **DNS monitors** for name resolution validation | Monitor type: Network availability - DNS | Recommended |
| Use **TCP port monitors** for service port connectivity (databases, caches) | Monitor type: Network availability - TCP | Recommended |
| Layer monitors: DNS + ICMP + TCP + HTTP for full-stack coverage of critical services | Deploy one monitor per OSI layer for each critical path | Recommended |
| Prefer HTTP monitors over browser monitors when JavaScript rendering is not needed | Saves cost and runs faster (< 1s vs 3-30s) | Recommended |

### Selecting Monitors in Bulk (SaaS 1.344)

Monitor *selection* is a separate concern from monitor *type*, so it sits outside the table above rather than as a row in it. **SaaS 1.344** (**staged tenant rollout from 07/29/2026**) lets a single monitor selection combine **AND and OR** operators, instead of requiring one selection per tag:

| Selector form | Meaning |
|---------------|---------|
| `tag(tag1),tag(tag2)` | logical **AND** — the monitor must carry both tags |
| `tag(tag1,tag2)` | logical **OR** — the monitor carries either tag |

So `tag(env:prod),tag(team:payments)` selects the production payments monitors in one expression. Before 1.344 this needed separate selections per tag, then a union downstream — which is why bulk operations and tag-scoped automation tended to fragment.

Verify 1.344 has reached your tenant before relying on the combined form; until it does, the per-tag selection approach remains the working path, and it keeps working afterwards.

> <sub>**Sources:** [Dynatrace SaaS release notes 1.344 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-344) — "`tag(tag1),tag(tag2)` is the logical AND", "`tag(tag1,tag2)` is the logical OR".</sub>

<a id="http-monitor-configuration"></a>
## 2. HTTP Monitor Configuration

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Set a per-request performance threshold where response time matters | *Generate a problem and send an alert on performance threshold violations* on the request | Recommended |
| Set `Content-Type` and `Accept` headers on every request | `Content-Type: application/json`, `Accept: application/json` | Critical |
| Leave identification to Dynatrace: it appends `DynatraceSynthetic/{version}` to every user agent, custom or not | Set a custom `User-Agent` only when the target needs one, and never put `DynatraceSynthetic/` in it (reserved for Dynatrace) | Recommended |
| Keep certificate validation on, and alert before expiry | Invalid certificates fail the monitor by default (leave *Accept any SSL certificate* off); turn on the expiry problem (n ≤ 100 days) | Critical |
| Validate API responses with a text/regex rule, or with `api.fail()` in a post-execution script for structured checks (JSON-path assertions are not a rule type) | Regex rule: `"status":\s*"success"` (evaluated over the first 50 KB of the body) | Critical |
| Pass values between requests with a post-execution script | `api.setValue("token", JSON.parse(response.getResponseBody()).access_token)` | Critical |
| Reference stored values in later requests as `{variable_name}` — single braces, no `$` | URL: `https://api.example.com/users/{userId}` | Critical |
| Validate HTTP status codes | Response status code validation is a rule type, evaluated first | Critical |
| Add content-present assertion for positive match | Validation: contains `"status": "ok"` | Recommended |
| Add content-absent assertion to catch error states | Validation: does not contain `"error"` | Recommended |

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"Even if you define a custom user agent, Dynatrace automatically appends DynatraceSynthetic/{version} to the user agent to make sure that synthetic monitoring traffic can be identified."*, *"Do not use DynatraceSynthetic/ in your custom user agent; this is reserved for Dynatrace use."*; [Pre- and post-execution scripting for HTTP monitors (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/synthetic-monitoring-classic/http-monitors-classic/pre-and-post-scripting-for-http-monitors-classic) — *"You can also apply the value of a variable previously set using api.setValue() in subsequent HTTP monitor configuration fields using the {variable_name} convention."*</sub>

<a id="browser-monitor-configuration"></a>
## 3. Browser Monitor Configuration

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Set viewport to match target audience device | Desktop: **1920x1080**, Laptop: **1366x768**, Tablet: **768x1024**, Mobile: **375x667** | Critical |
| Use CSS selectors as the primary element selector type | Selector: `#login-btn` or `[data-testid='login']` | Critical |
| Use `data-testid` attributes for automation-stable selectors | Selector: `[data-testid='submit']` | Recommended |
| Avoid XPath selectors unless DOM structure requires it | Use CSS first; XPath only for complex structures | Recommended |
| Add content validation on every clickpath step | Validate expected text/element exists after each action | Critical |
| Record clickpaths with the Dynatrace Synthetic Recorder Chrome extension | Recorder captures reliable events and selectors | Recommended |
| Enable automatic screenshots on success and failure | Screenshots: enable on success and failure (check each monitor's setting; no Dynatrace page found states the default) | Critical |
| Keep clickpath steps minimal (only critical path) | Fewer steps = faster execution and fewer false positives | Recommended |
| Do NOT rely on session persistence between executions | Cookies are maintained within a single execution only | Critical |

<a id="network-monitor-configuration"></a>
## 4. Network Monitor Configuration

NAM monitors run only on private locations. The values below are starting points from community practice unless quoted.

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Send several ICMP packets per request | Number of packets: 3–5 (range 1–10, default 1) | Recommended |
| Name the DNS server and record types explicitly | DNS server + `A` (and `AAAA` where you serve IPv6) | Critical |
| Monitor TCP ports for every critical service: 443 (HTTPS), 5432 (PostgreSQL), 6379 (Redis), 3306 (MySQL), 27017 (MongoDB) | Port ranges per request | Critical |
| Layer DNS, ICMP and TCP checks on critical infrastructure | One monitor per type per target, so each raises its own problem | Recommended |
| Set the step success-rate constraint deliberately | Default ≥ 80%; 100 for single-target requests (the docs suggest it) | Recommended |

<a id="scheduling-and-frequency"></a>
## 5. Scheduling and Frequency

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Run HTTP monitors at **1-5 minute** intervals for critical APIs | Frequency: **1 min** (critical), **5 min** (standard) | Critical |
| Run browser monitors at **5-15 minute** intervals | Frequency: **5 min** (critical), **15 min** (standard) | Critical |
| Run network monitors at **1-5 minute** intervals | Frequency: **1 min** (infrastructure), **5 min** (standard) | Recommended |
| Use **5-minute** frequency as the default for all non-critical monitors | Frequency: **5 minutes** | Recommended |
| Never run browser monitors more frequently than every 5 minutes | Minimum interval: **5 min** (browser) | Critical |
| Match frequency to SLA detection requirements: 1 min frequency detects outages within 2-3 min | Frequency = desired detection time / consecutive-failure count | Recommended |

<a id="location-strategy"></a>
## 6. Location Strategy

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Assign a minimum of **3 public locations** per external-facing monitor | Locations: 3+ geographically distributed | Critical |
| Select locations that match your user base geography | Choose regions where real users access the app | Critical |
| Use public locations for external-facing applications only | Location type: Public (Dynatrace-hosted) | Critical |
| Use private locations for internal applications, VPN-only apps, and pre-production | Location type: Private (ActiveGate) | Critical |
| Require failures from **2+ locations** before raising an outage alert | Outage detection: multi-location confirmation | Critical |
| Include at least one location per major region (Americas, EMEA, APAC) for global apps | 1+ location per continent where users exist | Recommended |

<a id="private-locations-and-activegate"></a>
## 7. Private Locations and ActiveGate

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Deploy ActiveGate with `--enable-synthetic` capability | Capability: **synthetic** | Critical |
| Size each synthetic ActiveGate from the sizing guide (XS/S/M/L by executions per hour), with at least **8 GB RAM and 25 GB free disk** | XS minimum is 2 vCPU / 4 GB / 20 GB; docs recommend 8 GB RAM / 25 GB disk; resizing means reinstalling (SYNTH-04) | Critical |
| Deploy **2+ ActiveGates** per private location for high availability | Nodes per location: **2+** | Critical |
| Distribute ActiveGates across availability zones | AZ distribution: one AG per AZ minimum | Recommended |
| Let the ActiveGate installer provide the browser, and keep it current with the per-location **Enable Chrome(-ium) auto-update** switch (Linux; on by default) — not by changing ActiveGate auto-update | Browser updates during ActiveGate and Synthetic engine updates; Windows always updates it; supported window is two versions behind the latest (SYNTH-04) | Critical |
| Keep every ActiveGate in a private location on the same version | One ActiveGate version per location | Recommended |
| Keep ActiveGate CPU below 50% and memory below 80% | Alert on **50%** sustained CPU and **80%** memory, per the ActiveGate hardware requirements; disk above 80% is a community-practice alert (Dynatrace sets minimum free disk, not a percentage) (SYNTH-04) | Critical |
| Monitor private location capacity usage per monitor type, split by location | Keep capacity usage below **80%** per monitor type; above **90%** the location status flags it as overloaded, and some monitor executions may be dropped during capacity spikes (Manage private Synthetic locations) | Recommended |
| Deploy containerized private locations from the UI-generated `synthetic.yaml` template, not from DynaKube | Template: Synthetic → Private locations → Download synthetic.yaml (plus the metric-adapter template) | Recommended |
| Ensure outbound-only connectivity (no inbound firewall rules required) | Network: HTTPS outbound to Dynatrace cluster only | Critical |

> <sub>**Sources:** [ActiveGate hardware and system requirements (DT docs)](https://docs.dynatrace.com/docs/ingest-from/dynatrace-activegate/installation/linux/linux-activegate-hardware-and-system-requirements) — *"It is recommended that the machine on which ActiveGate is running should not exceed 50% CPU and 80% memory."*; [Requirements for private Synthetic locations (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/private-locations/requirements-for-private-synthetic) — *"On Windows, the ActiveGate installer package includes the Chrome for Testing browser used to run browser monitors."*; [Containerized private Synthetic locations on Kubernetes (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/private-locations/containerized-locations-synth-app) — *"Select Download synthetic.yaml. This is the location template file."*; [Manage private Synthetic locations (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience-classic/synthetic-monitoring-classic/private-synthetic-locations/manage-private-synthetic-locations) — *"the browser autoupdate is turned on by default for locations with Linux-based ActiveGates"*, *"We strongly recommend updating all ActiveGates per location to the same version."*, *"Metrics for capacity usage per monitor type provide an accurate view of synthetic location health and can be used for charting and alerting"*, *"The capacity usage of each type of synthetic monitor is below 80%, which is desirable"*, *"Capacity usage of at least one type of synthetic monitor at this location is greater than 90%"* and *"some monitor executions may be dropped when there are spikes in capacity usage for a monitor type"*</sub>

<a id="validation-and-assertions"></a>
## 8. Validation and Assertions

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Add at least one content validation rule to every monitor | Validation: text-present or regex rule (HTTP), or a post-execution `api.fail()` check | Critical |
| Validate positive content ("Welcome", "status: ok") rather than only checking for absence of errors | Validation type: **Text Present** | Critical |
| Use regex validation for dynamic content (e.g., order numbers) | Regex: `Order #\d{6}` | Recommended |
| Validate JSON responses with a text/regex rule or a post-execution script — JSON-path assertions are not a rule type | `var d = JSON.parse(response.getResponseBody()); if (d.status !== "success") api.fail("status=" + d.status);` | Critical |
| Verify element presence in browser monitors for SPA pages | Selector: `#success-message` must exist | Recommended |
| Enable HTTP status code validation (fail on 4xx/5xx) on all monitors | Default: fail on status 400-599 | Critical |
| Add content-absent checks for known error strings | Validation: does not contain `"error"`, `"exception"` | Recommended |

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"HTTP status code validation is the most important, followed by text and regular expression validation, and finally by SSL certificate expiry validation."*</sub>

<a id="authentication-and-security"></a>
## 9. Authentication and Security

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Store all credentials in the Dynatrace Credential Vault | Path: Credential Vault | Critical |
| Reference credentials as `{CREDENTIALS_VAULT-<id>\|username}`, `\|password}` or `\|token}` | Never hardcode tokens or passwords in monitor config | Critical |
| Use OAuth2 client_credentials flow for API authentication | Step 1: POST to token endpoint, Step 2: Bearer token in header | Recommended |
| Use Bearer token auth (not Basic auth) for modern APIs | Header: `Authorization: Bearer {token}` | Recommended |
| Use client certificates (mTLS) for high-security API endpoints | Credential type: certificate in vault | Optional |
| Turn on the SSL certificate expiry problem on every HTTPS monitor, with n set to leave time to renew | One setting: *Generate a problem if the SSL certificate expires within the next n days* (n ≤ 100); 30 days is common in community practice | Critical |
| Validate SSL certificate chain, hostname match, and trusted CA on every HTTPS monitor | SSL checks: validity + chain + hostname + trust (all enabled) | Critical |

> <sub>**Sources:** [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"Use the format {<credential ID>|token} , {<credential ID>|username} , or {<credential ID>|password}"* and *"will expire within the specified number of days (must be 100 or less)"*.</sub>

<a id="performance-thresholds"></a>
## 10. Performance Thresholds

Set starting thresholds for synthetic response time, then tune them to your own baseline.

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| HTTP monitor response time target | Good: **< 2s**, Warning: **2-5s**, Critical: **> 5s** | Critical |
| DNS resolution time target | Good: **< 50ms**, Warning: **50-200ms**, Critical: **> 200ms** | Recommended |
| TCP connect time target | Good: **< 100ms**, Warning: **100-300ms**, Critical: **> 300ms** | Recommended |
| Time to First Byte (TTFB) target | Good: **< 500ms**, Warning: **500ms-1s**, Critical: **> 1s** | Critical |
| Take Web Vitals targets (LCP, INP, CLS) from RUM, not synthetic | Synthetic browser monitors expose availability and step/total duration, not Web Vitals keys — until SaaS 1.352 (staged tenant rollout from 12/01/2026; verify it has reached your tenant) adds Core Web Vitals keys for browser monitors on the new JS agent. See SYNTH-02 and the WEBRUM series | Recommended |
| Flag performance anomalies when max response time > **2x** the average | Deviation factor threshold: **2.0** | Recommended |

> <sub>**Sources:** [SaaS 1.352 (DT docs)](https://docs.dynatrace.com/docs/whats-new/saas/sprint-352) — *"For browser monitors that use the new JS agent, Dynatrace now writes Core Web Vitals metrics to Grail"*; [Web Vitals (web.dev)](https://web.dev/articles/vitals) — *"The current set focuses on three aspects of the user experience"* (LCP, INP, CLS).</sub>

<a id="alerting-configuration"></a>
## 11. Alerting Configuration

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Require **2-3 consecutive failures** before triggering an availability alert | Consecutive failures: **3** (recommended) | Critical |
| Require failures from **2+ locations** before raising a local outage problem (a global outage problem needs every configured location to fail) | Local outage: minimum affected locations **2** | Critical |
| Enable **Automatic retry on error** on browser monitors to absorb single transient failures | Retry: enabled (one extra execution after a failure) | Critical |
| Expect performance problems to close only after **five clean executions** | No separate auto-resolve or alert-delay setting exists | Recommended |
| Configure availability alerts for outage detection | Alert type: availability, trigger on consecutive failures | Critical |
| Configure performance alerts for degradation detection | Alert type: P95 response time > threshold | Recommended |
| Configure SLO-based alerts for error budget consumption | Alert type: error budget burn rate | Recommended |
| Configure the SSL certificate expiration problem on HTTPS monitors | One n-day threshold (n ≤ 100); the problem does not fail the monitor | Critical |
| Use multi-location failure detection to classify local vs global outages | Severity: WARNING at 2 locations, CRITICAL at 3+ locations | Recommended |

> <sub>**Sources:** [Synthetic alerting overview (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-alerting-overview-on-grail) — *"it configures the monitor to avoid false positives by making one more execution after the first one failed"* and *"no performance threshold is violated in the five most recent executions"*; [Create and configure an HTTP monitor (DT docs)](https://docs.dynatrace.com/docs/observe/digital-experience/synthetic/synthetic-app/create-and-configure-an-http-monitor) — *"this problem is generated without failing the monitor or affecting monitor availability"*.</sub>

<a id="slos-and-error-budgets"></a>
## 12. SLOs and Error Budgets

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Define an availability SLO for every critical synthetic monitor | SLO target: **99.9%** (8.76 hours downtime/year) | Critical |
| Define a performance SLO for P95 response time | SLO: **95%** of executions < **3000ms** | Recommended |
| Calculate error budget as `total_executions * (1 - SLO_target)` | Budget: 0.1% of executions for 99.9% SLO | Critical |
| Exclude maintenance-window executions from availability and SLOs (a window does not pause monitors) | `filter not(coalesce(maintenance.is_under_maintenance, false))` after the retry filter; not yet observed on a flagged synthetic execution, so test it against one of your windows (SYNTH-06 § 2) | Critical |
| Track error budget burn rate daily | Daily query: failures / daily budget allocation | Recommended |
| Use a **30-day rolling window** for SLO evaluation | SLO timeframe: **30 days** | Critical |
| Alert when error budget is **50% consumed** in less than half the window | Burn rate alert: above 1x the sustainable rate (50% of the budget in half the window is exactly 1x; 2x would be 50% in a quarter of the window) | Recommended |
| Map SLA tiers to availability targets: 99.9% = 8.76h/yr, 99.5% = 43.8h/yr, 99.0% = 87.6h/yr | Set SLO target to match contractual SLA | Critical |

> <sub>**Sources:** [Upgrade maintenance windows (DT docs)](https://docs.dynatrace.com/docs/platform/upgrade/upgrade-digital-experience-monitoring/upgrade-synthetic-monitoring/upgrade-maintenance-windows) — *"A maintenance window doesn't yet pause monitor execution."* and *"You can also filter on maintenance.is_under_maintenance in your DQL queries."*</sub>

<a id="dashboard-and-reporting"></a>
## 13. Dashboard and Reporting

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Build a synthetic dashboard with these 6 tiles: Overall Availability (single value), Availability Trend (line chart), P95 Response Time by Monitor (categorical chart), Location Map, Failures Table, SLO Status (gauge) | Dashboard layout: KPI row + trend row + recent-failures table | Recommended |
| Show overall availability as a single-value tile | Tile: `countIf(result.state == "SUCCESS") * 100 / count()` over 24h, one result per scheduled run (retried failures filtered out, as in **SYNTH-06** § 7) | Recommended |
| Show hourly availability trend as a line chart over 24 hours | Tile: availability_pct by 1h buckets | Recommended |
| Show P95 response time by monitor as a categorical chart, sorted descending | Tile: `percentile(result.statistics.duration / 1ms, 95)` by monitor, top 10 | Recommended |
| Show recent failures table with timestamp, monitor, location, error | Tile: last 20 failures, sorted by timestamp desc | Recommended |
| Include a week-over-week performance comparison | Query: this week avg/P95 vs last week avg/P95 | Optional |
| Generate a daily availability report for the last 30 days | Query: daily availability_pct, sorted by day | Recommended |

> <sub>**Sources:** [Categorical chart (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks/edit-visualizations/visualization-chart-bar-categorical) — *"compare their aggregated values rather than see them over time"*, [Bar chart (DT docs)](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks/edit-visualizations/visualization-chart-bar) — *"When you want to show the frequency of a single or a few (2-3) different categories over time."*</sub>

<a id="operational-hygiene"></a>
## 14. Operational Hygiene

| Practice | Recommended Setting/Value | Priority |
|----------|---------|----------|
| Name monitors descriptively: `[Type] Target - Purpose` | Example: `[HTTP] api.example.com/health - API Health` | Recommended |
| Name private locations with a consistent convention that distinguishes them from public locations | Example: `PRIVATE-DC1-US-EAST` | Recommended |
| Pair every synthetic monitor with a corresponding RUM configuration for the same application | Synthetic = baseline/SLA; RUM = actual user experience | Recommended |
| Review and disable stale monitors that no longer have valid targets | Audit: quarterly review of all enabled monitors | Recommended |
| Use the HTTP timing breakdown (DNS, TCP connect, TLS, TTFB) to isolate root cause of slowness | Query: avg per phase by monitor from `http_step_execution` records | Critical |
| Check the private-location logs when tests fail | `/var/log/dynatrace/synthetic` (synthetic) and `/var/log/dynatrace/gateway` (ActiveGate) | Critical |
| Test network connectivity from ActiveGate to targets with `curl -v` and `nslookup` before configuring monitors | Pre-check: verify DNS resolution and HTTPS connectivity | Critical |
| Use `fetch dt.synthetic.events` (event.type `*_monitor_execution`, success via `result.state`) as the primary data source for DQL analysis; use `timeseries dt.synthetic.*` metrics for trends | Data source: `dt.synthetic.events` + synthetic metrics, not `bizevents` | Recommended |
| Set primary Grail tags on every monitor | Edit > Primary Grail tags (or `primaryGrailTags` in the API); max 10 per monitor; private locations need ActiveGate 1.331+ — nothing is inherited from locations | Recommended |

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
