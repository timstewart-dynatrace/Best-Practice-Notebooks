# MZ2POL - Management Zone Migration: Segments, Policies, Workflows

Tools and guidance for migrating off Management Zones in Dynatrace.

Management Zones do three different jobs, and they migrate to three different places. **Access control** — who is allowed to read what — becomes IAM policies and boundaries (notebooks 04, 08 and 12). **Filtering** — what a user sees in apps and dashboards — becomes Segments (notebook 05). **Alerting** — who gets paged — becomes problem-triggered workflows (notebook 09), *not* Segments. Most estates use Management Zones more for filtering than for permissions, and notebooks 05 and 09 each read on their own if that is your situation.

There is no automatic conversion in either direction: every policy and every segment is authored by hand. Notebook 00 inventories and classifies the estate so you know how much work each zone represents.

> **Recommended:** For the best experience, import the notebooks into your Dynatrace tenant. Each one is available as a Dynatrace notebook (JSON) file, and its DQL queries run against your own environment's data.


## Reading Paths

You do not need every notebook — take the lane for the job your zones do. Notebooks 10 and 11 are on every working path.

| Path | Use it when | Read in this order |
|---|---|---|
| **Filtering only** | Your zones only scope views and dashboards | 00 → 03 → 15 → 10 → 11 → 05 → 06 → 07 |
| **Access control** | Your zones restrict who may read what | 00 → 03 → 15 → 10 → 11 → 12 → 04 → 08 → 06 → 07 |
| **Alerting** | Your zones scope alerting profiles | 00 → 03 → 15 → 10 → 11 → 09 → 16 → 06 |
| **Full migration** | Your zones do several of these jobs | 01 → 02 → 00 → 03 → 15 → 14 → 10 → 11 → 12 → 04 → 08 → 05 → 09 → 16 → 06 → 07 → 95 → 99 |
| **Decision makers** | You need scope, approach and what is not ready yet | 01 → 02 → 13 → 99 |

## Structure
- notebooks/ — Dynatrace notebook JSON files
- pdfs/ — Printable versions of each notebook
- markdown/ — Markdown exports of the notebooks

## Notebook Lineup
0. [SDK MZ Analysis Tool](markdown/-[MZ2POL]-00-sdk-mz-analysis-tool.md) — Analyze existing management zones
1. [Introduction: Why Migrate](markdown/-[MZ2POL]-01-introduction-why-migrate.md) — Benefits and overview
2. [Access Control Model](markdown/-[MZ2POL]-02-access-control-model.md) — Policies and access control concepts
3. [Assessment & Planning](markdown/-[MZ2POL]-03-assessment-planning.md) — Migration assessment and planning
4. [Policies and Boundaries](markdown/-[MZ2POL]-04-policies-and-boundaries.md) — Defining policies and boundaries
5. [Migrating Management Zone Filtering to Segments](markdown/-[MZ2POL]-05-segments-implementation.md) — Migration scenarios, conversion blockers, and rule mapping
6. [Migration Execution](markdown/-[MZ2POL]-06-migration-execution.md) — Executing the migration
7. [Validation & Troubleshooting](markdown/-[MZ2POL]-07-validation-troubleshooting.md) — Validating and resolving issues
8. [Templated Policies Migration](markdown/-[MZ2POL]-08-templated-policies-migration.md) — Policy templates for bulk MZ migration
9. [Alerting and Notification Migration](markdown/-[MZ2POL]-09-alerting-and-notification-migration.md) — MZ-scoped alerting profiles become problem-triggered workflows; the tag prerequisite, the connector gap and delay mapping, and the deletion test
10. [Tagging at Source — The Foundation](markdown/-[MZ2POL]-10-tagging-at-source-foundation.md) — Tagging at source as the prerequisite for every MZ replacement — entity-first vs data-first, what stops working, primary tags vs `dt.security_context`, the enrichment ladder, propagation, and the readiness-gate audit
11. [Translating MZ Rules into Source Attributes](markdown/-[MZ2POL]-11-translating-mz-rules-to-source-attributes.md) — Translating each MZ rule into a target field — rule types, property families, operator mapping, pushing exclusions into enrichment, and a per-rule worksheet
12. [IAM Reference Architecture](markdown/-[MZ2POL]-12-iam-reference-architecture.md) — IAM reference architecture for a former MZ estate — the access model, how a request is evaluated, the boundary pitfalls that widen access, the scoped-settings change, persona walkthrough and classic-role mapping
13. [Spaces — What Is Coming](markdown/-[MZ2POL]-13-spaces-what-is-coming.md) — Spaces (`dt.space`) — upcoming, not yet documented as available: what is published, what is not, where it would fit, and the no-regret preparation to do now
14. [Zone Disposition Workshop](markdown/-[MZ2POL]-14-[WORKSHOP]-zone-disposition.md) — Zone disposition workshop — six sessions with the zone owners (triage, jobs, dimensions and tags, rule translation, personas and boundaries, alerting and cutover), pre-work queries, stop conditions and facilitator traps
15. [Finding Every Zone Consumer](markdown/-[MZ2POL]-15-finding-every-zone-consumer.md) — find every object, script and permission that still references a zone, in all three identifier formats, and build the dependency matrix that gates deletion
16. [Migrating the Rest of Zone-Scoped Alerting](markdown/-[MZ2POL]-16-migrating-zone-scoped-alerting-artifacts.md) — metric events, maintenance windows, classic SLOs and notification payloads that zones scope, how each migrates, and how to prove parity before cutover
95. [LAB: End-to-End Migration](markdown/-[MZ2POL]-95-[LAB]-end-to-end-migration.md) — End-to-end LAB — a fictional estate of seven zones and one alerting profile migrated from inventory to cutover on simulated records (zero bytes, any tenant), then the same checks on your own data
99. [Best Practice Summary](markdown/-[MZ2POL]-99-best-practice-summary.md) — Consolidated checklist across notebooks 00–13, the workshop and the LAB — every row names its source notebook

## Usage
1. Open a notebook from the lineup below. Each one is also available as a Dynatrace notebook (JSON) to import into your tenant, so its queries run against your own data, and as a PDF for print.
2. Use the SDK analysis tool first, then follow the numbered migration path.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official Dynatrace documentation.*</sub>
