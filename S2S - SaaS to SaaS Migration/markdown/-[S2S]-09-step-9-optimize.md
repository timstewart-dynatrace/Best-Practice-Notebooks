# S2S-09: Step 9 — Optimize: Cutover Validation and Decommission

> **Series:** S2S — SaaS to SaaS Migration | **Notebook:** 9 of 9 | **Phase:** Run | **Step:** Optimize | **Created:** March 2026 | **Last Updated:** 12/17/2026

## Overview

This is the final step of the SaaS-to-SaaS migration. With parallel operation validated (Step 8), Dynatrace Intelligence baselines established, and stakeholders trained, you are ready to execute the cutover. This notebook covers the go/no-go decision, cutover execution steps, post-cutover validation, rollback procedures, source tenant decommission, and a lessons learned framework.

> **S2S Migration Journey — 3 Phases / 9 Steps**
>
> **Plan:** 1. Discover | 2. Strategize | 3. Design
>
> **Upgrade:** 4. Prepare | 5. Execute | 6. Integrate
>
> **Run:** 7. Expand | 8. Enable | **9. Optimize**

### Order of Operations (Steps 9–11)

Within the 9-step framework, Step 9 maps to three operational actions:

| Operation | Action | Description |
|-----------|--------|-------------|
| **9** | Validate | Final data flow and performance validation |
| **10** | Cutover | Full switch to target tenant |
| **11** | Decommission | Source tenant deactivation and deprovisioning |

---

## Table of Contents

1. [Go/No-Go Checklist](#go-no-go-checklist)
2. [Cutover Execution Steps](#cutover-execution-steps)
3. [Post-Cutover Validation Queries](#post-cutover-validation-queries)
4. [Rollback Procedures](#rollback-procedures)
5. [Source Tenant Decommission](#source-tenant-decommission)
6. [Documentation and Handover](#documentation-and-handover)
7. [Lessons Learned Framework](#lessons-learned-framework)
8. [Series Conclusion](#series-conclusion)
9. [Step Completion Checklist](#step-completion-checklist)

---

## Prerequisites

| Requirement | Details |
|-------------|----------|
| **Step 8 Complete** | Parallel operation validated, stakeholders trained, baselines established |
| **Go/No-Go Authority** | Decision-maker identified and available for cutover approval |
| **Maintenance Window** | Scheduled and communicated to all stakeholders |
| **Rollback Plan** | Documented and tested — source tenant still active and receiving data |
| **Communication Ready** | Cutover announcement drafted for all stakeholder audiences |
| **Permissions** | To run the DQL cells: `storage:entities:read`, `storage:smartscape:read`, `storage:events:read`, `storage:logs:read`, `storage:spans:read` and `storage:buckets:read` ([IAM policy statements (DT docs)](https://docs.dynatrace.com/docs/manage/identity-access-management/permission-management/manage-user-permissions-policies/advanced/iam-policystatements)) |

<a id="go-no-go-checklist"></a>

## 1. Go/No-Go Checklist

The go/no-go decision should be made in a structured meeting with all stakeholders present. Every item below must be **Go** for cutover to proceed. Any **No-Go** item requires documented remediation and a reschedule.

### Infrastructure Readiness

| Checkpoint | Status | Verified By |
|-----------|--------|-------------|
| All hosts reporting to target tenant | [ ] | Platform team |
| All K8s clusters monitored via DynaKube in target | [ ] | Platform team |
| Cloud integrations (AWS/Azure/GCP) active in target | [ ] | Cloud team |
| ActiveGates routing to target tenant | [ ] | Platform team |

### Configuration Readiness

| Checkpoint | Status | Verified By |
|-----------|--------|-------------|
| All Settings 2.0 configuration deployed | [ ] | Platform team |
| OpenPipeline rules validated (enrichment, routing, masking) | [ ] | Platform team |
| SLO definitions deployed and evaluating | [ ] | SRE team |
| Alerting profiles and notification rules active | [ ] | SRE team |
| Dashboards and notebooks accessible | [ ] | All teams |
| Workflows and automations tested | [ ] | Platform team |

### Security Readiness

| Checkpoint | Status | Verified By |
|-----------|--------|-------------|
| IAM policies deployed (groups, bindings) | [ ] | Security team |
| SSO/SAML configured and tested | [ ] | Identity team |
| API tokens generated and distributed | [ ] | Platform team |
| Credential vault populated | [ ] | Security team |

### Data Readiness

| Checkpoint | Status | Verified By |
|-----------|--------|-------------|
| Log volumes match between source and target (±10%) | [ ] | Platform team |
| Span volumes match between source and target (±10%) | [ ] | Platform team |
| Dynatrace Intelligence baselines stable (2+ weeks of data) | [ ] | SRE team |
| SLOs evaluating within expected range | [ ] | SRE team |

<a id="cutover-execution-steps"></a>

## 2. Cutover Execution Steps

Execute these steps in order during the scheduled maintenance window. Each step includes estimated duration and rollback instructions.

| Step | Action | Duration | Rollback |
|------|--------|----------|----------|
| 1 | **Announce** — Send cutover start notification to all stakeholders | 5 min | N/A |
| 2 | **Suppress** — Enable maintenance window in source tenant | 5 min | Disable maintenance window |
| 3 | **Redirect** — Update DNS/proxy for API endpoints to target tenant | 15 min | Revert DNS/proxy |
| 4 | **Verify** — Confirm agents are reporting to target tenant only | 15 min | Redirect the affected wave back to source |
| 5 | **Enable** — Activate alerting in target tenant (remove staging routing) | 10 min | Re-route to staging |
| 6 | **Validate** — Run post-cutover validation queries (Section 3) | 30 min | If validation fails, rollback |
| 7 | **Disable** — Stop ingest into the source tenant (disable its integrations, revoke its ingest tokens); its data stays queryable for its bucket retention | 10 min | Re-enable integrations |
| 8 | **Communicate** — Send cutover complete notification | 5 min | N/A |
| 9 | **Monitor** — Active monitoring for 4–24 hours post-cutover | Ongoing | Full rollback if critical issues |

> **Total estimated cutover window: 2–4 hours** (including monitoring buffer)

### Cutover Timing Recommendations

| Timing | Pros | Cons |
|--------|------|------|
| **Weekend morning (low traffic)** | Minimal user impact, low alert volume | Less staff available |
| **Mid-week morning** | Full team available | Higher traffic, more visible |
| **End of business Friday** | Weekend to stabilize | Fatigue risk, limited weekend support |

<a id="post-cutover-validation-queries"></a>

## 3. Post-Cutover Validation Queries

Run these queries in the **target tenant** immediately after cutover to confirm that all data sources are flowing correctly.

### Host Count Validation

```dql
// Post-cutover: total host count by cloud provider (Smartscape)
smartscapeNodes "HOST", from:-24h
| fieldsAdd provider = coalesce(cloud.provider, "none (on-premises or undetected)")
| summarize hosts = count(), by:{provider}
| sort hosts desc

// Compare with the Step 4 baseline taken with the same Smartscape query and the same window
// (the Step 4 baseline reads 7 days; this reads 24 hours). Classic fallback:
// fetch dt.entity.host | summarize hosts = count() — its cloud-tag fields (awsNameTag /
// azureResourceGroupName) are not on the Smartscape node, so the old tag-presence if-chain
// does not port.
```

### Service Count Validation

```dql
// Post-cutover: service count (Smartscape)
smartscapeNodes "SERVICE", from:-24h
| summarize services = count()

// The Step 4 baseline reads 7 days; a 24-hour window omits services idle for a day. Compare
// against a source count taken over the same window.

// Technology breakdown: the SERVICE node carries no populated service-type field (on the
// validation tenant dt.service.sdv1_type was null for all 38 services, 09/28/2026). Classic
// fallback for a by-technology view: fetch dt.entity.service | summarize count = count(), by:{serviceType}
```

### Log Flow Validation

```dql
// Post-cutover: Log volume by loglevel (last 1 hour)
// Compare with pre-cutover baseline from source tenant
fetch logs, from:-1h
| summarize record_count = count(), by:{loglevel}
| sort record_count desc
```

### Span Flow Validation

```dql
// Post-cutover: Span volume by span.kind (last 1 hour)
fetch spans, from:-1h
| summarize span_count = count(), by:{span.kind}
| sort span_count desc
```

### Enrichment Validation

```dql
// Post-cutover: Verify OpenPipeline enrichment is active
// Test the field your migrated enrichment rule sets; dt.cost.costcenter is a stand-in, replace it.
// Not dt.security_context alone: host tags or at-source enrichment may already set it,
// so it reports "active" before any migrated rule runs.
// enrichment_pct is the share of logs carrying the field; what share to expect depends on your rule's scope.
fetch logs, from:-1h
| fieldsAdd has_rule_field = isNotNull(dt.cost.costcenter)
| summarize
    total = count(),
    enriched = countIf(has_rule_field == true)
| fieldsAdd enrichment_pct = round(toDouble(enriched) / toDouble(total) * 100.0, decimals: 1)
| fieldsAdd status = if(enriched > 0, then: "Rule output present — compare the share with your rule's scope", else: "No rule output — check OpenPipeline config")
```

### Detected Problem Validation

```dql
// Post-cutover: Active detected problems (should be normal operational level)
fetch dt.davis.problems, from:-24h
| filter event.status == "ACTIVE"
| summarize active_problems = count()
| fieldsAdd assessment = if(active_problems < 10, then: "Normal range",
    else: if(active_problems < 50, then: "Elevated — review problems", else: "High — investigate immediately"))
```

### Problem Duration (MTTR) Baseline

A problem closes when its events close, so this measures how long anomalies lasted in the target, not time to human resolution (ADOPT-03 § 3).

```dql
// Post-cutover: Mean time to resolve (MTTR) for closed problems
// This establishes the MTTR baseline in the target tenant
fetch dt.davis.problems, from:-7d
| filter event.status == "CLOSED"
| filter dt.davis.is_duplicate == false
| fieldsAdd duration_hours = resolved_problem_duration / 1h
| summarize
    avg_mttr_hours = avg(duration_hours),
    median_mttr_hours = median(duration_hours),
    problems_resolved = count()
| fieldsAdd avg_mttr_hours = round(avg_mttr_hours, decimals: 2),
    median_mttr_hours = round(median_mttr_hours, decimals: 2)
```

<a id="rollback-procedures"></a>

## 4. Rollback Procedures

If critical issues are discovered during or after cutover, follow these rollback procedures by component.

### Rollback Decision Criteria

| Severity | Criteria | Action |
|----------|----------|--------|
| **Critical** | >25% of hosts not reporting, or no log/span flow | Full rollback immediately |
| **High** | Key SLOs evaluating at 0%, or critical alerts not firing | Partial rollback — redirect the affected wave back to source |
| **Medium** | Minor data gaps, non-critical dashboards missing data | Continue with remediation plan |
| **Low** | Cosmetic issues, minor configuration differences | Fix forward |

### Rollback by Component

| Component | Rollback Action | Time to Rollback |
|-----------|----------------|------------------|
| **OneAgent** | Re-run `oneagentctl --set-server=<source-url>/communication --set-tenant=<source-env-id> --set-tenant-token=<source-token> --restart-service` (a host group change does not move an agent between tenants) | 5–15 min per host (automated via deployment tool) |
| **DynaKube** | Delete the target DynaKube and re-apply the source CR saved in S2S-04 (`apiUrl` is immutable — see S2S-05 §6) | 5 min + pod restart |
| **Cloud integrations** | Re-enable in source tenant, disable in target | 15 min |
| **Alerting** | Disable target alerting, re-enable source | 10 min |
| **SLOs** | No rollback needed — source SLOs still evaluating during parallel | N/A |
| **DNS/proxy** | Revert API endpoint routing to source tenant | 15 min |

<a id="source-tenant-decommission"></a>

## 5. Source Tenant Decommission

After a successful cutover and monitoring buffer period, the source tenant can be decommissioned. This is a gradual process — do not rush it.

### Decommission Timeline

| Week | Action | Notes |
|------|--------|-------|
| **Week 0** | Cutover complete — ingest into source stopped (agents and integrations redirected, ingest tokens revoked) | No new data ingested; existing data stays queryable for its bucket retention |
| **Week 1–2** | Active monitoring buffer — source available for historical queries | Keep source accessible |
| **Week 3–4** | Export any remaining artifacts (problem reports, session replay screenshots) | Document what was exported |
| **Week 5–6** | Confirm no OneAgent, ActiveGate or integration still reports to the source; remove only leftover source-tenant components (unused source DynaKube CRs, source-only ActiveGates). Do not uninstall OneAgents or delete DynaKube CRs that were redirected at cutover: they now report to the target | Confirm no data flowing to source |
| **Week 7** | Revoke all API tokens and OAuth clients in source tenant | Security cleanup |
| **Week 8** | Request tenant deprovisioning from Dynatrace account team | Final step |

### Pre-Decommission Checklist

| Item | Action | Status |
|------|--------|--------|
| Historical problem reports exported | Export as PDF or CSV for compliance records | [ ] |
| Key dashboards screenshotted | Capture for reference | [ ] |
| Audit log exported | Required for compliance in some industries | [ ] |
| All users notified | Source tenant access will be revoked | [ ] |
| API tokens revoked | Remove all active tokens | [ ] |
| OAuth clients deleted | Remove all client credentials | [ ] |
| SSO/SAML disconnected | Remove identity provider integration | [ ] |
| Account team notified | Request formal deprovisioning | [ ] |

<a id="documentation-and-handover"></a>

## 6. Documentation and Handover

After migration, update all documentation to reflect the new environment.

### Documents to Update

| Document | Updates Required |
|----------|------------------|
| **Architecture diagrams** | New tenant URLs, updated network flows |
| **Runbooks** | API endpoints, token references, escalation paths |
| **Disaster recovery plan** | New tenant in DR procedures |
| **Change management records** | Migration completion, lessons learned |
| **Vendor management** | Updated contract references, licensing terms |
| **Security documentation** | New IAM architecture, token inventory |
| **Onboarding guides** | New tenant URLs, access request procedures |

<a id="lessons-learned-framework"></a>

## 7. Lessons Learned Framework

Capture lessons learned while the migration is still fresh. Organize by category for maximum reusability.

### Capture Template

| Category | What Went Well | What Could Improve | Action Items |
|----------|---------------|-------------------|---------------|
| **Planning** | ___ | ___ | ___ |
| **Configuration** | ___ | ___ | ___ |
| **Agent Migration** | ___ | ___ | ___ |
| **Data Validation** | ___ | ___ | ___ |
| **Stakeholder Communication** | ___ | ___ | ___ |
| **Cutover Execution** | ___ | ___ | ___ |
| **Tooling (Monaco/Terraform)** | ___ | ___ | ___ |
| **Dynatrace Intelligence / Baselines** | ___ | ___ | ___ |

### Common Lessons from S2S Migrations

| Lesson | Detail |
|--------|--------|
| Entity ID remapping takes longer than expected | Audit dashboards and SLOs **before** migration, not during |
| Baselines need history, not a calendar | Measure per-host history depth in the target after each wave (**FAQ-25** §5) instead of planning to a fixed number of weeks |
| Credential recreation is a bottleneck | Involve cloud and security teams early |
| Stakeholder fatigue is real | Keep communication concise and predictable |
| Extensions 2.0 need their own migration path | Monaco does not export extension installations; Terraform can install/activate (`dynatrace_hub_extension_active_version`) and configure (`dynatrace_hub_extension_v2_config`) them — otherwise reinstall from Hub |
| Webhook URLs are easily missed | Audit all notification integrations systematically |

<a id="series-conclusion"></a>

## 8. Series Conclusion

This completes the 9-step SaaS-to-SaaS migration framework.

### Journey Summary

| Phase | Step | Notebook | Focus |
|-------|------|----------|-------|
| **Plan** | 1 | S2S-01 | Discover — Inventory source tenant, identify migration scenario |
| **Plan** | 2 | S2S-02 | Strategize — Select approach, timeline, risk assessment |
| **Plan** | 3 | S2S-03 | Design — Target tenant architecture (IAM, buckets, pipelines) |
| **Upgrade** | 4 | S2S-04 | Prepare — Build target tenant, deploy configuration |
| **Upgrade** | 5 | S2S-05 | Execute — Redirect agents, migrate OneAgent and DynaKube |
| **Upgrade** | 6 | S2S-06 | Integrate — Reconnect cloud integrations and extensions |
| **Run** | 7 | S2S-07 | Expand — OpenPipeline, SLOs, alerting migration |
| **Run** | 8 | S2S-08 | Enable — Parallel operation, stakeholder handover |
| **Run** | 9 | S2S-09 | Optimize — Cutover, validation, decommission |

### Key Principles Reinforced Throughout

| Principle | Why It Matters |
|-----------|----------------|
| **The 90/10 shape** | Most configuration moves with tooling; the small remainder takes most of the effort (community heuristic) |
| **Tags over entity IDs** | Tag-based selectors survive migration; hardcoded entity IDs do not |
| **Monaco for config, Terraform for IAM** | A common split — Monaco can also manage IAM with `monaco account`; Terraform adds state and drift detection |
| **Parallel operation is mandatory** | Historical data does not migrate — plan for dual-tenant operation |
| **Dynatrace Intelligence needs time** | Baselines rebuild from the target's own data; measure progress per host and communicate it to stakeholders |
| **Communicate early and often** | Migration success is as much about people as technology |

<a id="step-completion-checklist"></a>

## 9. Step Completion Checklist

| Checkpoint | Status |
|-----------|--------|
| Go/no-go meeting completed — all four categories green | [ ] |
| Cutover executed during scheduled maintenance window | [ ] |
| Post-cutover validation queries all pass (hosts, services, logs, spans, enrichment) | [ ] |
| detected problem volume within normal range | [ ] |
| MTTR baseline established in target tenant | [ ] |
| Rollback plan confirmed not needed (or rollback executed and re-cutover scheduled) | [ ] |
| Source tenant ingest stopped (agents and integrations redirected, ingest tokens revoked) | [ ] |
| Source tenant decommission timeline agreed | [ ] |
| All documentation updated (runbooks, architecture, DR, security) | [ ] |
| Lessons learned captured and shared | [ ] |
| Migration formally closed with stakeholder sign-off | [ ] |

---

## Summary

In Step 9 — the final step — you:

- Conducted a structured go/no-go assessment across infrastructure, configuration, security, and data readiness
- Executed the cutover following a 9-step sequence with defined rollback procedures for each step
- Validated the target tenant with DQL queries confirming host counts, service counts, log flow, span flow, and enrichment
- Established MTTR and detected problem baselines in the target tenant
- Planned source tenant decommission on an 8-week timeline
- Captured lessons learned for future migrations

**The SaaS-to-SaaS migration is complete.** The target tenant is now the production monitoring environment.

### Additional Resources

- [Dynatrace Grail Data Lakehouse](https://docs.dynatrace.com/docs/platform/grail)
- [Dynatrace Intelligence Anomaly Detection](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection)
- [Monaco Configuration as Code](https://docs.dynatrace.com/docs/deliver/configuration-as-code/monaco)
- [Dynatrace Terraform Provider](https://registry.terraform.io/providers/dynatrace-oss/dynatrace/latest)
- [DQL Reference](https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language)

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
