# FAQ-29: How Do I Add Nodes to a Dynatrace Managed Cluster Safely?

> **Series:** FAQ — Frequently Asked Questions | **Reference:** 29 — Adding Nodes to a Managed Cluster | **Created:** December 2026 | **Last Updated:** 12/14/2026

> **Applies to: Dynatrace Managed only.** None of this entry applies to Dynatrace SaaS.

## Overview

"We need to grow the cluster from three nodes to six" sounds like one change. It is really six decisions made in order. Are the new hosts eligible to join? Do they have enough disk? What will the cluster survive afterwards? In what order do the nodes join? What do you clean up once they have? And what have you changed for every future restore?

This entry is the expansion runbook. It collects the documented constraints in the order you meet them, works through an example with invented, round numbers, and points to the DTM notebooks that own the detail. Those are **DTM-15** for capacity and headroom, **DTM-12** for Cassandra synchronization and cleanup, **DTM-01** for rack awareness and Premium High Availability, **DTM-16** for backup and restore, and **DTM-04** for ActiveGates.

---

## Table of Contents

1. [Short Answer](#short-answer)
2. [Before You Start: Is Adding Nodes the Right Lever?](#right-lever)
3. [Eligibility: What Every New Node Must Match](#eligibility)
4. [Disk: The Minimum for Each New Node](#disk)
5. [Headroom: What the Bigger Cluster Survives](#headroom)
6. [The Sequence: One Node at a Time](#sequence)
7. [After the Last Node](#after)
8. [What Expansion Changes for Restores](#restore)
9. [Rack Awareness and Premium High Availability](#rack-pha)
10. [Scaling the Environment ActiveGates Alongside](#activegates)
11. [Worked Example: Three Nodes to Six](#worked-example)
12. [Recommended Approach](#recommended-approach)
13. [Summary and Next Steps](#summary)

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Deployment** | A self-hosted **Dynatrace Managed** cluster. Nothing here applies to SaaS |
| **Access** | Cluster Management Console (CMC) administrator access, and shell access to every node (`sudo`) |
| **Query language** | None. Managed has no Grail, so this entry has no DQL cells. Checks are CMC views, cluster events and node commands |
| **Read alongside** | **DTM-15** (capacity), **DTM-12** (Cassandra), **DTM-16** (backup and restore), **DTM-01** (cluster design), **DTM-04** (ActiveGates on Managed) |
| **Version basis** | Managed documentation read 12/08/2026 |

<a id="short-answer"></a>
## 1. Short Answer

- **Check eligibility first.** Every node in a multi-node cluster must *"Have the same hardware configuration"*, synchronize with NTP, share one time zone, communicate over a private network on the required ports, sit within 10 ms of the others, and use matching system user and group IDs.
- **Give each new node at least the calculated minimum disk.** *"Anything below the calculated minimum is a misconfiguration."*
- **Add one node, wait, then add the next.** *"You can't add more Cluster nodes until synchronization completes."* A joining node shows `UJ` and turns `UN` when it's done, which *"can take a couple of hours"*.
- **Run Cassandra `cleanup` once, after the last node.** *"Run the cleanup command on each Cluster node after you add all the nodes you plan to add."* It *"can run for several hours"*.
- **Re-check headroom for the new size.** Plan for *"a processing capacity one-third higher than typical utilization"*. A larger cluster tolerates a higher typical load per node after losing one (§5).
- **Expansion changes your restore target.** A restore should use *"the same number of nodes as the backed-up Managed Cluster whenever possible"*. After growing to six nodes, plan restores for six.
- **More nodes don't give you rack or site resilience by themselves.** Rack awareness needs three racks of three or more nodes. Premium High Availability needs at least six nodes, three per data center, at most 100 ms round trip between them, and it can't be undone.

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/managed-hardware-requirements), [Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/add-cluster-node), [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/single-cluster-high-availability), [Backup and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/operation/back-up-and-restore-a-cluster), [Rack awareness (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/rack-awareness), [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/multi-data-centers). **Derived:** "plan restores for six" applies the restore node-count rule to the expanded cluster.</sub>

<a id="right-lever"></a>
## 2. Before You Start: Is Adding Nodes the Right Lever?

The hardware guide names three ways to grow:

| Constrained resource | Lever | From the docs |
|---|---|---|
| Processing (adaptive load reduction, *"should be scaled-out!"* events) | **Scale out**: add nodes | *"Horizontal scaling: Add more nodes. Dynatrace Managed supports up to 42 Cluster nodes."* |
| CPU or memory per node, with node count fixed | **Scale up** on every node equally | *"Vertical scaling: Add more random access memory (RAM) or central processing unit (CPU) capacity per node."* |
| Disk only, with CPU and memory comfortable | **Grow storage** | *"Storage scaling: Use resizable disk volumes."* |
| Load from outside the cluster that reaches it through ActiveGates | **Add Environment ActiveGates** | See §10 and **DTM-04** |

With Log Monitoring, the docs prefer scaling out: *"Add more Cluster nodes rather than increasing hardware per node for a more resilient configuration."* **DTM-15** §3 to §5 covers the signals that tell you which resource is constrained.

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/managed-hardware-requirements), [Cluster event notifications reference (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/configuration/cluster-event-notifications-reference). **Derived:** the "constrained resource" column maps each documented lever to the capacity signals in **DTM-15** §5.</sub>

<a id="eligibility"></a>
## 3. Eligibility: What Every New Node Must Match

From the hardware guide's multi-node requirements, every node must:

- *"Have the same hardware configuration"*
- *"Synchronize with NTP"*
- *"Be in the same time zone"*
- *"Communicate over a private network on the required ports"*
- *"Have a network latency between nodes of 10 ms or less"*
- *"Have matching Dynatrace Managed system user and group identifiers on all nodes"*

The same page adds two more: *"CPU and RAM must be exclusively available for Dynatrace."* and *"Use the same partition size on all Cluster nodes."* If the new host reuses an address, the add-node page warns: *"After removing a Cluster node, wait 72 hours before installing a new node on a host with the same IP address."*

With Premium High Availability, also check which data center the node joins (§9).

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/managed-hardware-requirements), [Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/add-cluster-node).</sub>

<a id="disk"></a>
## 4. Disk: The Minimum for Each New Node

The hardware guide gives the arithmetic as a worked example: *"In a similar Managed Cluster where disks are 9 TB full, a third node needs a minimum of 6 TB: (9 TB + 9 TB) / 3 = 6 TB."* and *"Anything below the calculated minimum is a misconfiguration."*

Read it as: the data already on the existing nodes, added up, divided by the node count after the new node joins. Size the new node from the **current** fill, not the size of the disks. The same page explains why the share shrinks as the cluster grows: *"In multi-node installations, Dynatrace Managed stores three copies of the metrics store."* and *"For four or more nodes, the per-node storage requirement decreases."* Then add room for growth and for compaction. **DTM-12** §6 explains why the metrics store needs space beyond its own size.

Because every node must use the same partition sizes, in practice the new node gets the same volumes as the others. The formula tells you whether the existing volumes are still large enough.

> <sub>**Sources:** [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/managed-hardware-requirements) — *"For four or more nodes, the per-node storage requirement decreases."* **Derived:** the general reading ("sum ÷ new node count") extends the page's two-to-three-node worked examples. The page states the direction for four or more nodes but not the formula. The general form agrees with the add-node page's `Owns (effective)` formula, *(3/number_of_nodes)\*100%*, covered in **DTM-12** §5.</sub>

<a id="headroom"></a>
## 5. Headroom: What the Bigger Cluster Survives

A single cluster survives the loss of one node: *"Dynatrace Managed continues to operate after the loss of one node"*. Two is a different matter: *"The loss of two or more nodes might affect Managed Cluster performance and availability"*, depending on how the data is distributed. The survivors take the failed node's traffic, so the docs ask for a margin: *"Plan for a processing capacity one-third higher than typical utilization."*

Not everything is replicated the same way, and expansion doesn't change that:

| Data | Copies | What a lost node costs |
|---|---|---|
| Configuration, events, user sessions, metrics | 3 | Nothing, with one node lost |
| Log Monitoring events | 2 (*"replicates Log Monitoring event data across the Elasticsearch store to two copies"*) | Nothing with one node lost. With two lost, some log events are unavailable until the nodes return |
| Transaction storage (traces, code-level data) | 1. *"Dynatrace Managed does not replicate raw transaction data"*. It *"distributes this data evenly across all nodes."* | That node's share is lost, and it isn't in backups either |

**The arithmetic changes with node count.** If load spreads evenly (an assumption, not a documented guarantee), survivors carry about *u × n ÷ (n − k)* after losing *k* of *n* nodes, at typical utilization *u*. **DTM-15** §4.1 has the table. The second column is load arithmetic only: the docs don't promise that a cluster stays available after two losses.

| Nodes | Highest typical load with survivors ≤ 100% after one loss | …after two losses (load only) |
|---|---|---|
| 3 | about 67% | — (a three-node cluster doesn't survive two) |
| 4 | 75% | — |
| 5 | 80% | 60% |
| 6 | about 83% | about 67% |

> <sub>**Sources:** [Single-cluster high availability (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/single-cluster-high-availability). **Derived:** the survivor arithmetic and both table columns follow **DTM-15** §4.1. The even-spread assumption is that notebook's, not the docs'.</sub>

<a id="sequence"></a>
## 6. The Sequence: One Node at a Time

1. **Confirm the cluster is healthy.** Every node `RUNNING` in the CMC, and every node `UN` in Cassandra. The add-node page runs the check as root:

   ```bash
   sudo /opt/dynatrace-managed/utils/cassandra-nodetool.sh status
   ```

2. **Take a fresh backup and confirm it completed.** Record the node count and installer version it was taken at (§8).
3. **Add the first new node** using the CMC's add-node flow.
4. **Wait for synchronization.** The new node shows `UJ` (*"Where `UJ` marks the node as `joining`."*) until *"the new node shows `UN` (Up, Normal), like the other nodes."* That *"can take a couple of hours"*, and *"You can't add more Cluster nodes until synchronization completes."*
5. **Repeat steps 3 and 4** for each further node. Don't run `cleanup` in between.

Plan the windows accordingly. Three new nodes means three synchronization waits, so relief in a capacity emergency arrives node by node.

> <sub>**Sources:** [Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/add-cluster-node). **Derived:** "take a fresh backup first" is this entry's recommendation, not a documented step of the add-node procedure.</sub>

<a id="after"></a>
## 7. After the Last Node

**Run Cassandra cleanup once.** The existing nodes don't shrink by themselves. To avoid rewriting data repeatedly, the docs say to run cleanup only after every planned node has been added: *"Run the cleanup command on each Cluster node after you add all the nodes you plan to add."*

```bash
sudo /opt/dynatrace-managed/utils/cassandra-nodetool.sh cleanup
```

*"The cleanup can run for several hours, because Cassandra needs to rewrite all data on the local disk."* Until it has run, adding nodes relieves no disk pressure on the existing ones.

**Then finish the change:**

- **Load balancer.** Add the new nodes to any external load balancer's target list. The docs say the list *"needs to be updated after node join or removal."*
- **Log Monitoring ingest limit.** *"Update the Managed Cluster ingest limit via Cluster Management Console or REST API whenever hardware changes."*
- **Backups.** Confirm the next scheduled backup completes with the new node count (§8).
- **Headroom.** Re-check typical load against the new size (§5).

> <sub>**Sources:** [Add a cluster node (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/add-cluster-node), [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/managed-hardware-requirements), [Set up load balancer (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/configuration/set-up-load-balancer).</sub>

<a id="restore"></a>
## 8. What Expansion Changes for Restores

A restore targets the backed-up node count: *"Restore the Managed Cluster to the same number of nodes as the backed-up Managed Cluster whenever possible."* There is a narrow exception: *"In exceptional cases, you can restore to up to two nodes fewer"*. The page warns that a larger shortfall risks losing the cluster configuration.

So after expanding from three to six nodes:

- **Backups taken from now on** expect six target nodes, or four in exceptional cases. Your recovery plan, spare-host inventory and restore rehearsal need updating to match.
- **Backups taken before the expansion** were taken at three nodes. Restoring one of them means a three-node target.

A backup never contains transaction storage: *"Transaction storage data is not backed up, so after a restore you might see gaps in deep monitoring data"*. Log Monitoring events are included only if you chose to back them up (*"Include backup of Log Monitoring events."*). **DTM-16** §2 to §4 covers the rest of the restore preconditions, including the exact installer version and matching user IDs.

> <sub>**Sources:** [Backup and restore a cluster (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/operation/back-up-and-restore-a-cluster). **Derived:** both bullets apply the node-count rule to backups taken before and after the expansion. The page doesn't say whether a backup can be restored to *more* nodes than it was taken at, so plan for the node count it was taken at.</sub>

<a id="rack-pha"></a>
## 9. Rack Awareness and Premium High Availability

Adding nodes doesn't give you protection against losing a rack or a data center. Those are separate designs, with their own node counts. **DTM-01** §4 covers both.

| Design | Node requirement | Other conditions |
|---|---|---|
| **Rack awareness** | *"The final number of racks is three"*. *"Each rack holds at least three nodes."* So nine nodes or more | *"Dynatrace doesn't enforce this, but fewer nodes per rack reduce the protection rack awareness provides."* Racks on separate sites need *"network latency between sites ... below 10 ms."* An existing cluster can be converted: *"A deployment becomes rack-aware either at installation time or through a conversion."* |
| **Premium High Availability (PHA)** | *"Deploy at least six nodes, with three nodes per DC."* At most 42 nodes, 21 per data center | *"Keep round-trip network latency at 100 ms or less."* *"PHA is available only for online Managed Clusters."* *"You cannot reverse a migration to PHA."* |

What this means for a three-to-six expansion:

- **Six nodes in one data center is not PHA.** It is a larger single cluster that still survives the loss of one node.
- **Six nodes isn't enough for useful rack awareness.** Three racks of two falls below the three-per-rack recommendation.
- **If the six nodes are meant to become PHA**, decide that before you add them. Placement, network zones and the one-way migration all have to be planned first.
- **Growing one data center of a PHA cluster means growing both.** The hardware guide says to *"Size both data centers symmetrically, with the same number of nodes and the same hardware, including disk storage, in each."*
- **Already rack-aware?** The add-node page itself doesn't describe how a new node is placed in a rack. The rack-aware conversion page does, for a cluster being converted: *"Use the Add a Managed Cluster node procedure and append the --rack-name and --rack-dc parameters to the installation command."* It doesn't say the same command applies unchanged to a cluster that is already rack-aware, so confirm the placement with Dynatrace support before you add one.

> <sub>**Sources:** [Rack awareness (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/rack-awareness), [Multi-data center high availability (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/high-availability/multi-data-centers), [Convert to rack-aware using replication (DT docs)](https://docs.dynatrace.com/managed/cluster/rack-awareness/rack-aware-replication). **Derived:** the "nine nodes or more" figure multiplies three racks by three nodes per rack. [Hardware requirements (DT docs)](https://docs.dynatrace.com/managed/managed-cluster/installation/managed-hardware-requirements) for symmetric sizing.</sub>

<a id="activegates"></a>
## 10. Scaling the Environment ActiveGates Alongside

A cluster expansion often comes with more Environment ActiveGates. The Managed rules are in **DTM-04**. The short version:

- **Size for one being down.** *"It is recommended that the machine on which ActiveGate is running should not exceed 50% CPU and 80% memory."* And *"operating ActiveGates should be able to takeover traffic of the unavailable ActiveGates"*.
- **One purpose per ActiveGate.** *"Modules should not be mixed between purposes—such re-configuration is not supported."* An ActiveGate installed for private synthetic monitoring or mainframe monitoring stays that way: if *"you need to change your ActiveGate purpose, you have to reinstall the ActiveGate."* Don't count synthetic ActiveGates as routing capacity.
- **Load balancer in front?** *"If there is a load balancer between OneAgents and an ActiveGate, you should specify the load balancer's address"* as the `dnsEntryPoint` property in the ActiveGate configuration.
- **Network zones decide routing.** Add the new ActiveGates to the zones whose OneAgents they serve. An ActiveGate added with no zone can pick up unzoned OneAgents (**DTM-04** §5).
- **Updates.** The modes are *Automatic (earliest convenience)*, *Automatic (during update window)* and *No automatic updates*. With updates off, *"ActiveGate does not update on its own."* The CMC flags an ActiveGate *"behind by more than five versions."* When updates are manual, bring the new ActiveGates to the same version as the rest of the pool.

> <sub>**Sources:** [Linux ActiveGate hardware and system requirements (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/installation/linux/linux-activegate-hardware-and-system-requirements), [ActiveGate purposes and functionality (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/capabilities), [Configure ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/configuration/configure-activegate), [Supported connectivity schemes for ActiveGates (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/supported-connectivity-schemes-for-activegates), [Update ActiveGate (DT docs)](https://docs.dynatrace.com/managed/ingest-from/dynatrace-activegate/operation/update-activegate). **Derived:** "bring the new ActiveGates to the same version" is this entry's recommendation. The update page sets no version-alignment rule.</sub>

<a id="worked-example"></a>
## 11. Worked Example: Three Nodes to Six

*All figures are invented, round numbers for illustration.*

**Starting point.** Three identical nodes, each with a 10 TB data volume holding 6 TB. Typical processing load is about 70% of the cluster's capacity.

**Why expand.** At 70% on three nodes, losing one node puts the survivors at about 105% (70 × 3 ÷ 2). That is beyond the two-thirds guidance for three nodes in §5.

**Disk check, node by node.** The new node count is the divisor each time. The total stored doesn't grow with node count: three replicas of the same data.

| Adding | Existing data total | Minimum for the new node |
|---|---|---|
| Node 4 | 18 TB (3 × 6 TB) | 18 ÷ 4 = 4.5 TB |
| Node 5 | 18 TB | 18 ÷ 5 = 3.6 TB |
| Node 6 | 18 TB | 18 ÷ 6 = 3 TB |

The 10 TB volumes clear every step. The first addition is the tightest.

**After the expansion and cleanup.** Six nodes carry the same load, so typical load is about 35% of the larger cluster's capacity if load spreads evenly. One node lost puts the survivors near 42%. Even the two-loss load arithmetic gives about 53%, though the docs don't promise availability after two losses (§5).

**What changed besides capacity.** Restores now target six nodes (§8). The load balancer and the Log Monitoring ingest limit need updating (§7). The cluster is still a single-site cluster, not PHA (§9).

> <sub>**Derived:** every figure applies §4's disk reading and §5's survivor arithmetic to invented inputs. It assumes equal hardware and even load spread. The "18 TB stays constant" step assumes no data growth during the expansion window.</sub>

<a id="recommended-approach"></a>
## 12. Recommended Approach

1. **Confirm that nodes are the right lever** (§2). Check which resource is actually constrained before you buy hardware.
2. **Decide the target design first:** a larger single cluster, rack-aware, or PHA (§9). PHA is one-way.
3. **Check every new host against the eligibility list** (§3) and the disk minimum (§4).
4. **Back up, then add one node at a time.** Wait for `UN` each time (§6).
5. **Run cleanup once, after the last node** (§7). Budget hours for it.
6. **Finish the change:** load balancer, ingest limit, backups, headroom (§7).
7. **Update the recovery plan** for the new restore node count (§8).
8. **Scale ActiveGates by the same rules:** one down, one purpose, zones and versions in line (§10).

<a id="summary"></a>
## 13. Summary and Next Steps

Adding nodes to a Managed cluster is safe when it's sequential and checked: eligible hosts, enough disk, one node at a time until each is `UN`, and a single cleanup at the end. The parts teams miss come after the hardware. Update the load balancer and ingest limit, and update the restore plan for the new node count. Remember that a bigger cluster is still a single-site cluster unless you design it otherwise.

**For the detail:** **DTM-15** (capacity and headroom), **DTM-12** (Cassandra synchronization and cleanup), **DTM-16** (backup and restore), **DTM-01** (rack awareness and PHA), **DTM-04** (ActiveGates on Managed). If you're weighing whether to keep growing Managed at all, the **M2S** series covers the move to SaaS.

---

> <sub>**⚠️ Disclaimer:** This content is AI-generated, community-driven, and **not supported by Dynatrace**. Managed node requirements, limits and procedures change between releases. Always verify against the [Dynatrace Managed documentation](https://docs.dynatrace.com/managed) for your cluster's version before changing it.</sub>
