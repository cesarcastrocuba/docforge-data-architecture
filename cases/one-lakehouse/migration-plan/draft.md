---
title: "Migration Plan: Three Analytical Platforms into One Lakehouse"
subtitle: "Retire by usage, move what is used, and keep a way back until usage is proved"
doc_type: "migration-plan"
program: "One lakehouse 2027-2028"
version: "1.3.0"
status: "Approved"
owner: "Lead data architect"
start: "2027-09-01"
end: "2028-10-31"
language: "en"
date: "2028-12-15"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.3.0"
  status: "Approved"
  owner: "Lead data architect"
  reviewers:
    - "Lead of the data platform team"
    - "Heads of analytics of the three divisions"
    - "Data protection officer"
    - "Head of tax"
  approvers:
    - "Chief data officer"
  history:
    - version: "1.0.0"
      date: "2027-09-03"
      author: "Lead data architect"
      changes: "Inventory, waves, cutover gates, rollback and decommissioning for the three platforms"
    - version: "1.1.0"
      date: "2028-05-26"
      author: "Lead data architect"
      changes: "Maintenance at creation for every streaming table after the stock table reached 1.8 million files; snapshot expiry within the erasure deadline"
    - version: "1.2.0"
      date: "2028-09-12"
      author: "Lead data architect"
      changes: "Every access path of a platform listed and logged before usage is judged, after the pricing team's reads through the cluster's gateway"
    - version: "1.3.0"
      date: "2028-12-15"
      author: "Lead data architect"
      changes: "After the VAT reconciliation report: 13-month usage window for financial and regulatory content, notices to departments, retired logic archived in readable exports, last backups kept until the next year-end close. Waves 1 to 4 closed"
---

# Context and Scope {#sec-context_and_scope}

Three divisions report from three analytical platforms: the own stores from a nineteen-year-old on-premises warehouse, the online division from a Hadoop cluster of 2016, the marketplace division from its own cloud warehouse [@olh-handbook-13-6] [@olh-assumptions]. The executive committee approved one lakehouse on open tables on 21 June 2027 [@olh-assumptions]. This plan moves the used content of the three platforms into it and switches the platforms off: the cluster by 30 September 2028, the warehouse by 31 October 2028 [@olh-assumptions].

**What is not moved is the larger part.** Of about 1,900 warehouse reports, about 640 were used in six months [@olh-handbook-11-6]. Of about 370 terabytes on the cluster, about 150 are used and have an owner [@olh-handbook-12-6]. Of about 4,600 tables on the three platforms, about 2,400 are kept, merged or rebuilt [@olh-handbook-13-6]. Retiring by usage is the plan's main saving and its main risk: it retires whatever usage cannot see. Versions 1.1 to 1.3 each record something it did not see.

<!-- standards -->

# Baseline {#sec-baseline}

| Platform | Content | Users and jobs | Constraint |
| :--- | :--- | :--- | :--- |
| On-premises warehouse | About 48 TB; about 600 core tables | About 1,900 reports in two tools; finance's monthly close | Hardware support ends 28 February 2029; query log keeps six months [@olh-handbook-11-6] [@olh-assumptions] |
| Hadoop cluster, 46 nodes | About 370 TB of data, 1.1 PB raw; about 40% unread in 18 months; customer data in 340 folders | 412 scheduled jobs | Distribution support ends 30 June 2029 [@olh-handbook-12-6] [@olh-assumptions] |
| Marketplace division's cloud warehouse | About 70 TB; its own sales, products and customers | Its own reports | Contract ends 30 September 2028 [@olh-assumptions] |

: The three platforms at the start [@olh-handbook-11-6] [@olh-handbook-12-6] [@olh-assumptions] {#tbl-baseline}

People held direct access to buckets and folders through about 90 roles [@olh-handbook-13-6].

# Target {#sec-target}

One lakehouse on object storage, with one open table format and one catalog that speaks an open REST protocol. Three engine kinds share the tables: interactive SQL, Spark for transformations and data science, and a streaming writer for available stock. The catalog vends short-lived credentials; nobody keeps direct access to the buckets. Each table has one reference writer [@olh-handbook-13-6]. One reporting tool, with a semantic layer that holds one definition per metric [@olh-handbook-11-6].

```diagram
type: dataflow
id: fig-target
title: "Three platforms into one lakehouse"
orientation: portrait
alt: "The on-premises warehouse, the Hadoop cluster and the marketplace division's cloud warehouse each feed a migration process. The migrations write open tables registered in one catalog. SQL, Spark and the streaming writer read and write the tables through the catalog, which vends credentials. The reporting tool reads through the semantic layer."
elements:
  - {id: wh, kind: external, label: "On-premises warehouse", at: [0, 0]}
  - {id: hd, kind: external, label: "Hadoop cluster", at: [0, 1]}
  - {id: aq, kind: external, label: "Marketplace warehouse", at: [0, 2]}
  - {id: mig, kind: process, label: "1. Migration by usage", at: [1, 1]}
  - {id: tbl, kind: store, label: "D1 Open tables and catalog", at: [2, 1]}
  - {id: eng, kind: process, label: "2. Query engines", at: [2, 2]}
  - {id: sem, kind: process, label: "3. Semantic layer", at: [2, 0]}
  - {id: rep, kind: external, label: "Reporting tool", at: [3, 0]}
relations:
  - {from: wh, to: mig, label: "used reports, core models"}
  - {from: hd, to: mig, label: "used data, jobs"}
  - {from: aq, to: mig, label: "tables, reports"}
  - {from: mig, to: tbl, label: "open tables"}
  - {from: tbl, to: eng, label: "read"}
  - {from: eng, to: tbl, label: "write"}
  - {from: tbl, to: sem, label: "governed tables"}
  - {from: sem, to: rep, label: "metrics"}
```

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

**Usage decides, and an owner confirms.** A report, table or job moves if it was used in the usage window and an owner confirms it. Content without reads and without an owner receives notice, twice for warehouse reports, with 60 days to object [@olh-handbook-11-6] [@olh-handbook-12-6]. Personal data found in raw folders and sandboxes is deleted unless a legal retention applies [@olh-handbook-12-6].

| Platform | Usage window | Why |
| :--- | :--- | :--- |
| Warehouse | Six months of query logs and reporting tool logs | The warehouse's query log keeps six months [@olh-handbook-11-6] [@olh-assumptions] |
| Cluster | Thirteen months of access logs | Access logs kept for two years; a full year plus one month sees yearly jobs [@olh-handbook-12-6] |
| Marketplace warehouse | Twelve months of query history | The provider keeps a year [@olh-assumptions] |
| **All, since version 1.3** | **At least 13 months for anything financial or regulatory** | **A report run once a year was invisible to six months (@sec-v13)** |

: Usage windows [@olh-handbook-11-6] [@olh-handbook-12-6] [@olh-assumptions] {#tbl-windows}

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

| Wave | Dates | Content | Done when |
| :--- | :--- | :--- | :--- |
| 1 Foundation | September 2027 to 17 January 2028 | Storage, table format, catalog, credential vending; own stores' core models; available stock table | Own stores' top dashboards within five seconds from the lakehouse |
| 2 Marketplace warehouse | February to July 2028 | Its tables and reports | Reports reconciled; contract ends 30 September 2028 |
| 3 Hadoop cluster | March to September 2028 | Used data, archive, deletions, jobs; transfer of five weeks; read-only 18 August to 29 September | Cluster off 30 September 2028; disks sanitized and certified |
| 4 Warehouse reports | September 2027 to October 2028 | Usage analysis in November 2027 over May to October 2027; notices; migration by priority; two monthly closes in parallel, August and September 2028 | Warehouse off 31 October 2028 |

: Waves [@olh-handbook-11-6] [@olh-handbook-12-6] [@olh-handbook-13-6] [@olh-assumptions] {#tbl-waves}

All three divisions reported from the lakehouse from the end of July 2028, eleven months after the migration began in September 2027 [@olh-handbook-13-6] [@olh-assumptions]. The warehouse stayed on for three more months, for the parallel closes of August and September [@olh-handbook-13-6].

# Dependencies {#sec-dependencies}

- **People.** The migration takes about 60% of the platform team's time for eleven months [@olh-handbook-13-6]. The warehouse wave has a team of nine at its peak, four of them from a partner [@olh-handbook-11-6] [@olh-assumptions]. The cluster wave has a team of six for seven months [@olh-handbook-12-6].
- **Network.** A dedicated link from the colocated secondary site for the cluster's 150 TB, for five weeks [@olh-handbook-12-6].
- **Owners.** Every used data set needs an owner before it moves; the three heads of analytics name them.
- **Finance.** No cutover in the first five working days of a month, when finance closes.

# Data Migration {#sec-data_migration}

Used cluster data is converted to open tables and compacted on the way; uncertain or retained data is compressed and catalogued in the archive tier [@olh-handbook-12-6]. Warehouse core models are rebuilt from sources, not copied, because the old core held about 600 tables for what 180 now hold [@olh-handbook-11-6]. Every moved table is reconciled with its source: row counts and sums of amount columns per day, for the whole history, before its readers switch.

**Streaming tables need maintenance from their first commit.** In May 2028 the available stock dashboards slowed from three seconds to more than a minute. The stock table had about **1.8 million files**: the streaming writer committed every 30 seconds, and compaction had been configured for batch tables only. Snapshot expiry had never run on it [@olh-handbook-13-6]. Compaction now runs hourly for streaming tables and snapshot expiry daily with seven days' retention; the table fell to about 9,000 files and its dashboards answer in under three seconds. Every new table gets maintenance at creation, and a monitor alerts on files and snapshots per table. On the tables with customer data, rows deleted for erasure requests had stayed in old snapshots for up to four months, beyond the one month the retailer has to act on a request; with seven days' retention, erasure now completes inside that month [@olh-handbook-13-6] [@olh-gdpr-12]. Maintenance costs about 4% of the lakehouse compute bill.

# Cutover {#sec-cutover}

| Step | Who decides | Condition |
| :--- | :--- | :--- |
| Readers of a table switch | Table owner | Reconciliation passed for the whole history |
| A division reports from the lakehouse | Head of analytics of the division | Its top dashboards within five seconds; its used reports signed off |
| Cluster to read-only | Lead data architect | All used data and jobs moved; every access path logged (since version 1.2; first applied to the warehouse) |
| Cluster off | Chief data officer | Six weeks read-only without an unresolved request |
| Warehouse off | Chief financial officer | Two monthly closes in parallel with equal results; retired logic archived (since version 1.3) |

: Cutover gates [@olh-handbook-11-6] [@olh-handbook-12-6] [@olh-assumptions] {#tbl-cutover}

# Rollback {#sec-rollback}

Until a platform is switched off, its readers can return to it within a day: the old platform keeps receiving its feeds until the read-only period. After switch-off, data comes back from the archive tier, and the cluster's and the warehouse's last full backups are kept. Version 1.0 kept them for 90 days. Version 1.3 keeps them **until the next year-end close**, because a backup was the only place where retired logic still existed (@sec-v13).

# Validation and Acceptance {#sec-validation_and_acceptance}

| Measure | Before | After |
| :--- | :--- | :--- |
| Analytical platforms | 3 | 1 [@olh-handbook-13-6] |
| Copies of sales history | 3 | 1 [@olh-handbook-13-6] |
| Tables | About 4,600 | About 2,400 [@olh-handbook-13-6] |
| Metrics with one definition | Few | 140 in the semantic layer [@olh-handbook-11-6] |
| Reporting tools | 2 | 1 [@olh-handbook-11-6] |
| Monthly close reports | 70 minutes on average | Under 2 minutes [@olh-handbook-11-6] |
| Direct bucket access for people | About 90 roles | Break-glass only [@olh-handbook-13-6] |
| Top 30 dashboards | Not measured | Within five seconds [@olh-handbook-13-6] |

: Acceptance measures, all met by 31 October 2028 {#tbl-acceptance}

# Decommissioning {#sec-decommissioning}

The cluster was frozen read-only for six weeks and switched off on 30 September 2028; its disks were sanitized and certified, following NIST's media sanitization guidelines [@olh-handbook-12-6] [@olh-nist-800-88] [@olh-assumptions]. Of its 412 jobs, 160 were migrated and 252, whose outputs had no readers, were retired. Annual cost for the moved workloads fell from about 610,000 to about 240,000 euros [@olh-handbook-12-6]. The warehouse was switched off on 31 October 2028, and its licence and hardware support of about 780,000 euros a year ended [@olh-handbook-11-6] [@olh-assumptions]. Owners of retired reports were notified twice; objections saved 23 reports [@olh-handbook-11-6].

## A door without a log {#sec-v12}

One week into the cluster's read-only period, on Friday 25 August 2028, the pricing team's weekly competitor price analysis failed: the freeze had blocked a partner's weekly file push, and no new files arrived. It read a data set classified as unused, with no reads in 13 months. A partner pushed competitor price files into a cluster folder every week, and a spreadsheet macro read them over a network share mounted from the gateway node. The reads were logged under the gateway's service account, which the usage analysis had filtered out as system traffic, and the partner's weekly writes were not counted as activity either [@olh-handbook-12-6]. The data set was still on the read-only cluster. It was copied to object storage within a day, and the partner's delivery was redirected there. The team searched for other reads through the gateway and found two more, both in finance.

Since version 1.2, **all access paths to a platform are listed first,** including gateways, file services and exports, and each path must provide logs attributed to the person or system behind it before usage is judged; a service account counts as activity until someone shows what it serves. The six weeks of read-only cluster, set in the business case, became the most useful part of the wave: the failure surfaced while the data could still be read, so nothing was lost [@olh-handbook-12-6].

## A report that ran once a year {#sec-v13}

Five weeks after the warehouse was switched off, the tax department asked for its annual VAT reconciliation for one country. It was not in the new platform. It had last run eleven months earlier, the six-month usage window had not seen it, and the notices had gone to its owner, who had left [@olh-handbook-11-6]. The postmortem of 14 December 2028 tells what followed. Version 1.3 changes the method for the content that remains anywhere: at least 13 months of usage for anything financial or regulatory, notices to the owning department rather than to people, retired logic archived in exports readable without the old platform, and the last backups kept until the next year-end close [@olh-handbook-11-6].

# Risks {#sec-risks}

| Risk | Effect | Response | Owner |
| :--- | :--- | :--- | :--- |
| Usage misses a reader | A retired report or data set is needed | Notices; read-only period; archive; since 1.2 all access paths logged; since 1.3 13 months for financial content | Lead data architect |
| Streaming tables degrade | Slow dashboards, high cost | Maintenance at creation; file and snapshot monitor | Data platform team |
| Compute above the business case | Running cost above 900,000 euros | Monthly compute report to the chief financial officer | Lead of the data platform team |
| Monthly close disturbed | Late or wrong close | No cutover in the close window; two parallel closes | Chief financial officer |
| Personal data carried over | Erasure impossible | Raw folders and sandboxes deleted unless retained | Data protection officer |

: Risks [@olh-handbook-11-6] [@olh-handbook-12-6] [@olh-handbook-13-6] {#tbl-risks}

The monthly compute report has stood above the business case's 700,000 euros a year, about 58,000 a month, since April 2028. The business case's trigger, two months above 70,000 euros, fired in June 2028: about 72,000 in May and 76,000 in June. The sponsor reported to the committee on 12 July 2028; the committee accepted the overrun until the migration ended and asked for a cost plan with the benefits review in January 2029. Waiting was the committee's choice, and its price: by November the bill stood at about 85,000 euros a month [@olh-assumptions].

# Communication {#sec-communication}

Owners of retired content receive two notices, 60 days apart, with a link to object. Since version 1.3 notices go to the owning department's mailbox and to the department head. The three heads of analytics receive a weekly status. The executive committee receives the benefits review in January 2029.
