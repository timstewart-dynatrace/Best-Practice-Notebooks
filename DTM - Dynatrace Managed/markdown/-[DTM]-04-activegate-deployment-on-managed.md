# DTM-04: ActiveGate Deployment on Managed

> **Series:** DTM — Dynatrace Managed | **Reference:** 04 — ActiveGate Deployment on Managed | **Created:** October 2026 | **Last Updated:** 12/08/2026

> **Dynatrace Classic only.** This series applies to **Dynatrace Managed**, the self-hosted, on-premises deployment. None of it applies to Dynatrace SaaS.

## Overview

A Managed deployment uses more kinds of ActiveGate than a SaaS one, and each kind has its own job, its own update mechanism and its own limits. This notebook covers which ActiveGate to deploy for which job, where to put them, how many, how network zones and load balancers change their routing, when one ActiveGate can serve several environments, and how each kind is kept up to date. The run-state side — the Cluster ActiveGate traffic path, load-balancer rules, certificates and health — is in DTM-14.

**What you'll learn:**

- What each ActiveGate type does on Managed, and which purposes can't be combined
- Why internal OneAgents should reach an Environment ActiveGate
- How many ActiveGates to run, and how to size them
- How network zones and load balancers change ActiveGate routing
- What a multi-environment ActiveGate can't do
- How Environment and Cluster ActiveGates are updated
- How to add ActiveGates to a pool without breaking routing or versions

---

## Table of Contents

1. [Short Answer](#short-answer)
2. [The Three ActiveGate Types on Managed](#ag-types)
3. [Where to Place Them](#placement)
4. [How Many, and How Big](#redundancy-sizing)
5. [Network Zones and Load Balancers](#zones-lbs)
6. [Multi-Environment ActiveGates and Extensions](#multi-environment)
7. [Keeping ActiveGates Updated](#updates)
8. [Scaling Out: Adding ActiveGates to a Pool](#scale-out)
9. [What the Documentation Does Not Say](#doc-gaps)
10. [Recommended Approach](#recommendation)
11. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Dynatrace deployment** | A Dynatrace Managed cluster |
| **Access** | Cluster Management Console (CMC) cluster administrator for Cluster ActiveGates; environment *Change monitoring settings* for Environment ActiveGate settings |
| **Query language** | None. Managed has no Grail, so this series has **no DQL cells** |
| **Version basis** | Written against the Managed documentation read 10/21/2026 |

<a id="short-answer"></a>
## 1. Short Answer

Use **Cluster ActiveGates** as the public entry point and **Environment ActiveGates** next to your OneAgents. Run **at least two of each kind per data center**, sized so the survivors can take the load. Give synthetic monitoring its **own** ActiveGates. Use **network zones** to keep traffic local, and set `dnsEntryPoint` when a load balancer sits in front of an ActiveGate. A **multi-environment** ActiveGate supports every ActiveGate feature except a documented few, among them extensions, zRemote, private Synthetic locations and Database insights; extensions need a **dedicated Environment ActiveGate per environment** in an ActiveGate group (a group of its own if a single ActiveGate runs the extension). Choose an **update mode and target version** for Environment ActiveGates, and keep Cluster ActiveGates within five versions of current.

<a id="ag-types"></a>
## 2. The Three ActiveGate Types on Managed

The docs arrange ActiveGates in a hierarchy, and *"ActiveGates can only send data to higher hierarchy levels."*

| Level | Type | Job on Managed |
|-------|------|----------------|
| 1 | **Environment ActiveGate** | Belongs to one environment (or several, §6). Routes local OneAgent traffic, runs extensions, monitors clouds and remote technologies, or runs private synthetic monitors |
| 2 | **Cluster ActiveGate** | Belongs to the cluster and is managed in the CMC. The public entry point for external OneAgents, Real User Monitoring beacons and synthetic traffic (DTM-14 §2) |
| 3 | **Embedded ActiveGate** | Runs on every cluster node; *"ActiveGates embedded within cluster nodes"* |

Both installable types matter: *"Dynatrace Managed deployments typically require both ActiveGate types, though the most important type for Dynatrace Managed deployments is the Cluster ActiveGate ."*

**Pick one purpose per ActiveGate.** An ActiveGate is installed for one purpose — route traffic and monitor, run private synthetic monitors, or run the zRemote module — and *"Modules should not be mixed between purposes—such re-configuration is not supported."* The synthetic purpose takes the whole ActiveGate: *"Installing ActiveGate with this purpose disables all other ActiveGate features, including communication with OneAgents."* Plan synthetic locations on their own ActiveGates and don't count them as routing capacity.

> <sub>**Sources:** [Supported connectivity schemes for ActiveGates (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/supported-connectivity-schemes-for-activegates), [Dynatrace ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate), [ActiveGate purposes and functionality (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/capabilities), [Install a Cluster ActiveGate (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/install-cluster-activegate).</sub>

<a id="placement"></a>
## 3. Where to Place Them

**Environment ActiveGates next to the OneAgents they serve.** For a network segment whose hosts can't reach the cluster, the docs' advice is one exit: *"you should install an ActiveGate to serve as a single access point, rather than opening the firewall for multiple hosts running OneAgents."*

**Don't let internal OneAgents fall back to a Cluster ActiveGate.** OneAgents prefer an Environment ActiveGate, then a Cluster ActiveGate, then the cluster itself (DTM-14 §2). For OneAgents with no network zone configured (which includes every OneAgent in the Default network zone), the fallback costs compression: when no Environment ActiveGate can be reached and they use a Cluster ActiveGate, *"In that case, OneAgent traffic goes to the Dynatrace Managed cluster uncompressed."* An Environment ActiveGate *"collects messages from OneAgent instances and builds bulks, which are then sent in compressed form"*.

**Decide how each Environment ActiveGate reaches the cluster.** By default it connects straight to the cluster nodes: *"Environment ActiveGates, by default, connect directly to the Dynatrace Cluster (unless custom network zones are used—see below)."* Route it through a Cluster ActiveGate only where that's needed: *"Connecting through the Cluster ActiveGate needs to be arranged, if the Dynatrace Cluster is not directly reachable. For example, if the Environment ActiveGate is in a different network or different data center."*

**Install the ActiveGate before the OneAgents behind it.** For a segment with no other route, order matters. For a Cluster ActiveGate the docs say: *"If OneAgent can reach Dynatrace only through this Cluster ActiveGate, such as in a network segment without internet access, install the Cluster ActiveGate before you install OneAgent."* Done the other way round, the OneAgents have to be installed again: *"If you installed OneAgent before this Cluster ActiveGate, and OneAgent can reach Dynatrace only through it, reinstall OneAgent."*

**Keep ActiveGates on dedicated hosts.** *"For optimal performance and enhanced security, we recommend installing and running ActiveGate on a dedicated system."*

> <sub>**Sources:**</sub>
> - <sub>[Route OneAgent traffic (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/capabilities/routing-monitoring-purpose)</sub>
> - <sub>[OneAgent connectivity in network zones (DT docs)](https://docs.dynatrace.com/managed/manage/network-zones-classic/oneagent-connectivity)</sub>
> - <sub>[Supported connectivity schemes for ActiveGates (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/supported-connectivity-schemes-for-activegates)</sub>
> - <sub>[Install a Cluster ActiveGate (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/install-cluster-activegate) — *"In some cases, however, the installation order matters, because the OneAgent installer needs to know about your ActiveGate installation before the OneAgent can be installed."*</sub>
> - <sub>[Linux ActiveGate hardware and system requirements (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/installation/linux/linux-activegate-hardware-and-system-requirements)</sub>

<a id="redundancy-sizing"></a>
## 4. How Many, and How Big

**Two per data center, at least.** Dynatrace's plan for upgrading from Managed to SaaS states it for the Environment ActiveGates provisioned for that move: *"Dynatrace best practices dictate at least two ActiveGates per data center, with additional instances added based on capacity requirements."* This notebook applies the same rule to each ActiveGate job on Managed: two Cluster ActiveGates behind the load balancer, and two Environment ActiveGates per network segment they serve.

**Size for one being down.** The requirements page says *"It is recommended that the machine on which ActiveGate is running should not exceed 50% CPU and 80% memory."* It also assumes outages: *"it must be assumed that ActiveGates may be inoperable during updates, restarts or short communication problems. In order to ensure high availability, operating ActiveGates should be able to takeover traffic of the unavailable ActiveGates"*.

**The capacity table is the same as for SaaS.** The Managed requirements page lists the same estimated host counts per machine size (for example about 800 hosts on 2 vCPUs and 3.75 GiB, about 1,800 on 4 vCPUs and 7.5 GiB), with the same caveat: *"The real number of hosts may be different depending on the monitored technologies in your environment."* The tables and the survivor arithmetic are worked through in ONBRD-03 §3 and FAQ-10, which are written for SaaS but use these figures.

> <sub>**Sources:** [Plan the upgrade (DT docs)](https://docs.dynatrace.com/managed/upgrade/up-plan) — *"When sizing the ActiveGates, please ensure that you have sufficient capacity for failure events."*, [Linux ActiveGate hardware and system requirements (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/installation/linux/linux-activegate-hardware-and-system-requirements).</sub>

<a id="zones-lbs"></a>
## 5. Network Zones and Load Balancers

**Zones belong to the cluster.** *"Network zones are organized per Managed cluster."* They are switched on per environment (**Settings > Preferences > Network zones**, *"Turn on Enable network zones in this environment"*). They keep OneAgents and ActiveGates on local routes and fall back elsewhere: *"You can still use ActiveGates in other zones as a backup option in case primary ActiveGates becomes unavailable for some reason."*

**Environment ActiveGates have their own priority order.** Within a zone, an Environment ActiveGate prefers the embedded ActiveGates on the cluster nodes, then Cluster ActiveGates: *"Index 1—Embedded ActiveGates Index 2—Cluster ActiveGates"*. And it spreads the load: *"For load balancing, an Environment ActiveGate rotates through all available endpoints of ActiveGates with the lowest possible index."* How OneAgents choose between ActiveGates is in DTM-05 §2.

**With Premium HA, zones are how traffic stays local.** *"PHA uses network zones to route telemetry to Cluster nodes in different DCs. Network zones let OneAgents and ActiveGates prefer local routes while retaining the ability to fail over to another DC during an outage."* Design the zones together with the data centers (DTM-01 §4). DTM-06 §7 covers zones and ActiveGates across the two sites.

**Tell the ActiveGate about a load balancer in front of it.** Components discover each other's addresses automatically, *"unless there are networking devices (proxies, load balancers) in your environment, which should be taken into account, and of which Dynatrace is not aware."* For a load balancer between OneAgents and an ActiveGate, *"you should specify the load balancer's address as the dnsEntryPoint property in the ActiveGate configuration."* OneAgents need nothing: *"There is no need to configure OneAgent to use a reverse proxy."* For a load balancer between an ActiveGate and its next hop, the docs name `seedServerUrl` and `ignoreClusterRuntimeInfo`.

> <sub>**Sources:**</sub>
> - <sub>[Get started with network zones (DT docs)](https://docs.dynatrace.com/managed/manage/network-zones-classic/network-zones-basic-info)</sub>
> - <sub>[ActiveGate connectivity in network zones (DT docs)](https://docs.dynatrace.com/managed/manage/network-zones-classic/activegate-connectivity) — *"The preferable ActiveGate is the one with lowest possible index."*</sub>
> - <sub>[Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/multi-data-centers)</sub>
> - <sub>[Supported connectivity schemes for ActiveGates (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/supported-connectivity-schemes-for-activegates), [Reverse proxy or load balancer for OneAgent (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/configuration/set-up-reverse-proxy-for-oneagent)</sub>

<a id="multi-environment"></a>
## 6. Multi-Environment ActiveGates and Extensions

One Environment ActiveGate can serve several environments of the same cluster, which *"significantly reduces the maintenance and setup overhead."* Everything except the documented limits is supported: *"All other ActiveGate features are supported."* The limits:

| Can't be used to | |
|------------------|--|
| *"Connect to environments from different clusters"* | |
| *"Install the zRemote module for z/OS monitoring"* | |
| *"Monitor remote technologies with the Extensions framework"* | |
| *"Execute monitors from private Synthetic locations"* | |
| *"Run Database insights"* | |

**Extensions need their own ActiveGates.** *"Extensions are not supported on multi-environment ActiveGates or Cluster ActiveGates. To run Extensions, deploy a dedicated Environment ActiveGate for each environment and enable the Extension Execution Controller (EEC) ."* Assign it to an ActiveGate group, because *"Dynatrace uses a group to instruct the extension where it should run."* *"If you plan to use a single ActiveGate to run a remote extension, assign it to a dedicated group containing only that ActiveGate."* Set the group at installation with `--set-group`, which *"you can't use"* during an update. It can also be assigned later: *"You can assign an ActiveGate to a group during or after installation."*

**Get the main environment right.** The multi-environment configuration names one environment as `mainTenant`, and a mistake there takes the ActiveGate out everywhere: *"Incorrect configuration of the main environment will result in the rejection of the ActiveGate in all configured environments"*. Check the ActiveGate log for the *"Working mode is set to MULTITENANT"* line after every change.

> <sub>**Sources:** [Multi-environment deployment of ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/configuration/configure-an-environment-activegate-for-multi-environment-support), [ActiveGate group (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/activegate-group) — *"An ActiveGate can belong to only one group."*</sub>

<a id="updates"></a>
## 7. Keeping ActiveGates Updated

The two installable types are updated in different places.

**Environment ActiveGates (Managed 1.344+)** — per environment, under **Settings > Deployment > ActiveGate updates**:

| Setting | Options |
|---------|---------|
| Update mode | *Automatic (earliest convenience)*, *Automatic (during update window)*, *No automatic updates* |
| Target version | *Latest stable*, *Previous stable*, *Older stable*, or a specific main version |

Update windows are shared with OneAgent: *"The same update windows govern both OneAgent and ActiveGate"*. Pinning is coarse: *"Unlike OneAgent, ActiveGate does not expose a sub-version selector; the latest sub-version of the chosen main version is always applied."*

**Cluster ActiveGates** — in the CMC under **Deployment Status > ActiveGates**, with an *Automatic updates* toggle per ActiveGate; turned off, *Update* applies a new version immediately. Keep them current: the yellow icon means *"your ActiveGate is behind by more than five versions. You should update these ActiveGates as soon as possible."* Back up the configuration first: settings are kept in `custom.properties` and `launcheruserconfig.conf`, *"but it's good practice to back them up before updating the ActiveGate."* The update modes, target versions and windows above don't apply to them: *"Cluster ActiveGates are updated alongside Dynatrace Managed and don't use these settings."*

**Containerized ActiveGates don't auto-update.** *"Auto-update and the manual Update now action only support host-based deployments installed via the installer."* Their versions come from the deployment tooling.

**Best practice:** put Environment ActiveGates on *Automatic (during update window)*, using the same windows as the OneAgents they serve (DTM-05 §5). Within one pool, Dynatrace already staggers updates: *"Dynatrace throttles concurrent ActiveGate updates within each pool. A pool is defined by the combination of network zone, ActiveGate group, and ActiveGate purpose (for example, default routing or synthetic). By default: When a pool contains two or more ActiveGates, at most one of them updates at a time."* In community practice, two ActiveGates in a pair are kept in different windows, so one is always up — verify against your window layout.

> <sub>**Sources:** [Update ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/operation/update-activegate), [Update Cluster ActiveGate (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/operation/update-dynatrace-managed-activegate) — *"The availability check is performed at 30-minute intervals."*, [Managed 1.344 release notes (DT docs)](https://docs.dynatrace.com/managed/whats-new/managed/sprint-344) — *"Environment ActiveGate auto-updates now offer the same controls as OneAgent."*</sub>

<a id="scale-out"></a>
## 8. Scaling Out: Adding ActiveGates to a Pool

Sections 2 to 7 set the rules. This section puts them in the order you meet them when a pool of Environment ActiveGates has to grow, for example from three to six.

### 8.1 When to add one

The trigger is the requirements page's limit, read with one ActiveGate down: *"It is recommended that the machine on which ActiveGate is running should not exceed 50% CPU and 80% memory."* and *"operating ActiveGates should be able to takeover traffic of the unavailable ActiveGates"*. Watch the self-monitoring metrics for each ActiveGate in the pool. `dsfm:active_gate.system.cpu_usage` is *"Operating system CPU usage."* and `dsfm:active_gate.jvm.heap_memory_used` is *"ActiveGate java process heap memory used."* DTM-14 §9 lists the rest.

If a pool of *k* ActiveGates shares its load evenly at typical CPU *u*, the survivors run at about *u × k ÷ (k − 1)* with one down. To stay at or below 50% CPU with one down, typical CPU must stay at or below *50% × (k − 1) ÷ k*:

| ActiveGates in the pool | Highest typical CPU that stays ≤ 50% with one down |
|---|---|
| 2 | 25% |
| 3 | about 33% |
| 4 | about 38% |
| 6 | about 42% |

*Invented example:* three ActiveGates at 40% typical CPU reach about 60% with one down, so the pool needs more members. Six ActiveGates carrying the same load run at about 20% each, and about 24% with one down.

### 8.2 Decide which pool it joins

Dynatrace groups ActiveGates into pools for updates: *"A pool is defined by the combination of network zone, ActiveGate group, and ActiveGate purpose"*. Capacity follows the same lines. A new ActiveGate adds routing capacity only to the zone it's in, and only if it has the routing purpose. A synthetic-enabled ActiveGate never adds routing capacity (§2). Decide the zone, the group and the purpose before you install.

### 8.3 Install it into that pool

- **Purpose.** The installer page says to *"Decide what your ActiveGate purpose will be and review the respective hardware and system requirements."* A purpose can't be changed later without reinstalling (§2).
- **Network zone.** Set it at install time with `--set-network-zone=<name>`. The parameter *"Defines the network zone to which the ActiveGate belongs."*, and *"An ActiveGate can belong to only one network zone."*
- **Group.** Set it with `--set-group=<name>`. The parameter *"Defines the ActiveGate group to which the ActiveGate belongs."* Extensions use the group to pick where they run (§6).
- **A load balancer in front of the pool.** Give the new ActiveGate the same `dnsEntryPoint` as the others, and add it to the load balancer's targets. The setting goes in `custom.properties`: *"Configure the dnsEntryPoint parameter in the [connectivity] section using the following format:"* `dnsEntryPoint = https://<DOMAIN>:<PORT>`.

An ActiveGate installed without a zone lands in the default zone. *"There is a pre-created default network zone. OneAgents use it when no network zone is specified or the setting is reset."* Under the default fallback mode, *"traffic is routed to any available ActiveGate, including an ActiveGate in the default zone."* So an unzoned ActiveGate can pick up traffic you didn't plan for it.

### 8.4 Keep the pool on one version

With *Automatic* update modes the pool converges by itself. *"By default (new environment installation), ActiveGates update at the earliest convenience to the latest eligible version."* Updates within a pool are staggered: *"To preserve routing capacity for monitored hosts, Dynatrace throttles concurrent ActiveGate updates within each pool."*

With *No automatic updates*, nothing converges, and a newer ActiveGate can't be moved back: *"Downgrade is prohibited: A configured target version is never used to roll an ActiveGate back to a lower version."* The installer page documents no version selector. The Deployment API's `download-activegate-version` endpoint does honor the environment's configured target version. So when the pool is updated manually, set the target version to the pool's version before you download, and confirm the new ActiveGate's version in the CMC afterwards.

### 8.5 Check it worked

- **It's listed.** CMC **Deployment status > ActiveGates** shows every ActiveGate. *"For details on an ActiveGate, expand its row."* Confirm the new one with its version and zone.
- **It's carrying load.** Its `dsfm:` CPU and heap metrics rise, and the existing members' fall.
- **The pool still passes §8.1** with one ActiveGate down.

> <sub>**Sources:**</sub>
> - <sub>[Linux ActiveGate hardware and system requirements (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/installation/linux/linux-activegate-hardware-and-system-requirements), [ActiveGate self-monitoring metrics (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/activegate-sfm-metrics)</sub>
> - <sub>[Update ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/operation/update-activegate) — *"Downgrade is prohibited: A configured target version is never used to roll an ActiveGate back to a lower version."*</sub>
> - <sub>[Install Environment ActiveGate on Linux (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/installation/linux/linux-install-an-environment-activegate), [Customize ActiveGate installation on Linux (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/installation/linux/linux-customize-installation-for-activegate)</sub>
> - <sub>[Reverse proxy or load balancer for OneAgent (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/configuration/set-up-reverse-proxy-for-oneagent), [Get started with network zones (DT docs)](https://docs.dynatrace.com/managed/manage/network-zones-classic/network-zones-basic-info), [Cluster Management Console (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/basics/cluster-management-console)</sub>
> - <sub>**Derived:** §8.1's table applies the 50% CPU limit to a pool with one ActiveGate down, assuming even load spread, with invented example figures. "Capacity follows the pool" applies the update page's pool definition to routing. §8.4's "set the target version before you download" combines the no-downgrade rule with the API's target-version behavior.</sub>

<a id="doc-gaps"></a>
## 9. What the Documentation Does Not Say

**Not found**, in the Managed documentation read 10/21/2026:

| Gap | Working assumption in this notebook |
|-----|-------------------------------------|
| Sizing figures for Cluster ActiveGates specifically | Use the routing table and the 50% CPU / 80% memory rule (§4); DTM-14 §9.4 has more |
| How to install a specific, older ActiveGate version from the installer page | Set the environment's target version first, then download through the Deployment API, which honors it (§8.4) |

**Pages of different ages.** The Cluster ActiveGate update page was updated 10/22/2026 and still describes a single *Automatic updates* toggle. The ActiveGate update page, updated 07/14/2026, describes update modes, target versions and windows for Environment ActiveGates. This notebook follows each page for its own ActiveGate type.

**A port that two pages state differently** — 9999 or 443 for the Cluster ActiveGate's inbound hop — is recorded in DTM-14 §10.

> <sub>**Sources:** [Update Cluster ActiveGate (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/operation/update-dynatrace-managed-activegate), [Update ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/operation/update-activegate).</sub>

<a id="recommendation"></a>
## 10. Recommended Approach

1. **Assign each ActiveGate one purpose**: Cluster ActiveGates for external traffic, Environment ActiveGates for local routing and monitoring, separate ActiveGates for private synthetic monitors (§2).
2. **Put Environment ActiveGates in every segment with OneAgents**, so no internal OneAgent falls back to a Cluster ActiveGate (one with no network zone configured sends uncompressed when it does) (§3).
3. **Install the ActiveGate before the OneAgents behind it** (§3).
4. **Run at least two per data center for each job**, sized at 50% CPU and 80% memory with one down (§4).
5. **Design network zones with the data centers**, and set `dnsEntryPoint` for every load balancer in front of an ActiveGate (§5).
6. **Keep multi-environment ActiveGates away from their documented limits** (other clusters, zRemote, extensions, private Synthetic locations, Database insights); give extensions a dedicated Environment ActiveGate per environment in an ActiveGate group, a group of its own if a single ActiveGate runs the extension (§6).
7. **Scale a pool by zone, group and purpose,** keeping typical CPU low enough to survive one ActiveGate down. Install with `--set-network-zone` and `--set-group`, and keep manually updated pools on one version (§8).
8. **Set an update mode and target version** for Environment ActiveGates, and update Cluster ActiveGates before they fall five versions behind (§7).

<a id="summary"></a>
## 11. Summary and Next Steps

On Managed, ActiveGates come in three levels. Cluster ActiveGates face outward, Environment ActiveGates face the OneAgents, and embedded ActiveGates run on the nodes. Give each kind one purpose, place Environment ActiveGates close to the agents, run them in pairs per data center, and keep both kinds within reach of current.

**Next in the series:**

| Notebook | Covers |
|----------|--------|
| DTM-05: OneAgent Deployment on Managed | How OneAgents choose a route, install-time decisions and update policy |
| DTM-14: Cluster ActiveGates and Mission Control Connectivity | The traffic path, load-balancer rules, certificates and health |

**Series map:** DTM-00: The Dynatrace Managed Journey routes every notebook in this series.

---

<sub>*This notebook was AI-generated from community-submitted and publicly available sources. This notebook series is not officially supported by Dynatrace. Always verify information against official [Dynatrace documentation](https://docs.dynatrace.com/managed).*</sub>
