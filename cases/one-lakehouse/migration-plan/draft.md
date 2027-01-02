# Migration Plan: Three Analytical Platforms into One Lakehouse

*Retire by usage, move what is used, and keep a way back until usage is proved*

2028-12-15
<a id="sec-context_and_scope"></a>

# Context and Scope

Three divisions report from three analytical platforms: the own stores from a nineteen-year-old on-premises warehouse, the online division from a Hadoop cluster of 2016, the marketplace division from its own cloud warehouse [1] [2]. The executive committee approved one lakehouse on open tables on 21 June 2027 [2]. This plan moves the used content of the three platforms into it and switches the platforms off: the cluster by 30 September 2028, the warehouse by 31 October 2028 [2].

**What is not moved is the larger part.** Of about 1,900 warehouse reports, about 640 were used in six months [3]. Of about 370 terabytes on the cluster, about 150 are used and have an owner [4]. Of about 4,600 tables on the three platforms, about 2,400 are kept, merged or rebuilt [1]. Retiring by usage is the plan's main saving and its main risk: it retires whatever usage cannot see. Versions 1.1 to 1.3 each record something it did not see.

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 1.** The three platforms at the start [3] [4] [2]

| Platform | Content | Users and jobs | Constraint |
| :--- | :--- | :--- | :--- |
| On-premises warehouse | About 48 TB; about 600 core tables | About 1,900 reports in two tools; finance's monthly close | Hardware support ends 28 February 2029; query log keeps six months [3] [2] |
| Hadoop cluster, 46 nodes | About 370 TB of data, 1.1 PB raw; about 40% unread in 18 months; customer data in 340 folders | 412 scheduled jobs | Distribution support ends 30 June 2029 [4] [2] |
| Marketplace division's cloud warehouse | About 70 TB; its own sales, products and customers | Its own reports | Contract ends 30 September 2028 [2] |

People held direct access to buckets and folders through about 90 roles [1].

<a id="sec-target"></a>

# Target

One lakehouse on object storage, with one open table format and one catalog that speaks an open REST protocol. Three engine kinds share the tables: interactive SQL, Spark for transformations and data science, and a streaming writer for available stock. The catalog vends short-lived credentials; nobody keeps direct access to the buckets. Each table has one reference writer [1]. One reporting tool, with a semantic layer that holds one definition per metric [3].

<a id="fig-target"></a>

![The on-premises warehouse, the Hadoop cluster and the marketplace division's cloud warehouse each feed a migration process. The migrations write open tables registered in one catalog. SQL, Spark and the streaming writer read and write the tables through the catalog, which vends credentials. The reporting tool reads through the semantic layer.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Three platforms into one lakehouse

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Own stores' core models | Refactor | 1 | High | Lead data architect | About 600 core tables rebuilt as about 180 | — |
| WL-02 | Available stock table | Refactor | 1 | Medium | Data platform team | One open table written by a stream | — |
| WL-03 | Marketplace warehouse tables and reports | Replatform | 2 | Medium | Analytics | marketplace division | WL-01 |
| WL-04 | Hadoop data in use with an owner | Replatform | 3 | High | Analytics | online division | WL-01 |
| WL-05 | Hadoop data uncertain or retained | Relocate | 3 | Low | Data platform team | About 70 TB in the archive tier | — |
| WL-06 | Hadoop data unused and without owner | Retire | 3 | Low | Data protection officer | About 150 TB deleted after 60 days' notice | — |
| WL-07 | Hadoop jobs with readers | Refactor | 3 | High | Analytics | online division | WL-04 |
| WL-08 | Hadoop jobs without readers | Retire | 3 | Low | Data platform team | 252 jobs switched off | — |
| WL-09 | Warehouse reports in use | Replatform | 4 | High | Analytics | three divisions | WL-01 |
| WL-10 | Warehouse reports unused | Retire | 4 | Low | Lead data architect | About 1260 retired after two notices | — |
| WL-11 | Warehouse report server | Retire | 4 | Low | Analytics | own stores | WL-09 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 4 | 36.4% |
| Retain | 0 | 0.0% |
| Rehost | 0 | 0.0% |
| Relocate | 1 | 9.1% |
| Repurchase | 0 | 0.0% |
| Replatform | 3 | 27.3% |
| Refactor | 3 | 27.3% |
| **Total** | **11** | **100.0%** |

**Usage decides, and an owner confirms.** A report, table or job moves if it was used in the usage window and an owner confirms it. Content without reads and without an owner receives notice, twice for warehouse reports, with 60 days to object [3] [4]. Personal data found in raw folders and sandboxes is deleted unless a legal retention applies [4].

<a id="tbl-windows"></a>**Table 4.** Usage windows [3] [4] [2]

| Platform | Usage window | Why |
| :--- | :--- | :--- |
| Warehouse | Six months of query logs and reporting tool logs | The warehouse's query log keeps six months [3] [2] |
| Cluster | Thirteen months of access logs | Access logs kept for two years; a full year plus one month sees yearly jobs [4] |
| Marketplace warehouse | Twelve months of query history | The provider keeps a year [2] |
| **All, since version 1.3** | **At least 13 months for anything financial or regulatory** | **A report run once a year was invisible to six months ([A report that ran once a year](#sec-v13))** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Own stores' core models; WL-02 — Available stock table | 2 |
| 2 | WL-03 — Marketplace warehouse tables and reports | 1 |
| 3 | WL-04 — Hadoop data in use with an owner; WL-05 — Hadoop data uncertain or retained; WL-06 — Hadoop data unused and without owner; WL-07 — Hadoop jobs with readers; WL-08 — Hadoop jobs without readers | 5 |
| 4 | WL-09 — Warehouse reports in use; WL-10 — Warehouse reports unused; WL-11 — Warehouse report server | 3 |

<a id="tbl-waves"></a>**Table 6.** Waves [3] [4] [1] [2]

| Wave | Dates | Content | Done when |
| :--- | :--- | :--- | :--- |
| 1 Foundation | September 2027 to 17 January 2028 | Storage, table format, catalog, credential vending; own stores' core models; available stock table | Own stores' top dashboards within five seconds from the lakehouse |
| 2 Marketplace warehouse | February to July 2028 | Its tables and reports | Reports reconciled; contract ends 30 September 2028 |
| 3 Hadoop cluster | March to September 2028 | Used data, archive, deletions, jobs; transfer of five weeks; read-only 18 August to 29 September | Cluster off 30 September 2028; disks sanitized and certified |
| 4 Warehouse reports | September 2027 to October 2028 | Usage analysis in November 2027 over May to October 2027; notices; migration by priority; two monthly closes in parallel, August and September 2028 | Warehouse off 31 October 2028 |

All three divisions reported from the lakehouse from the end of July 2028, eleven months after the migration began in September 2027 [1] [2]. The warehouse stayed on for three more months, for the parallel closes of August and September [1].

<a id="sec-dependencies"></a>

# Dependencies

- **People.** The migration takes about 60% of the platform team's time for eleven months [1]. The warehouse wave has a team of nine at its peak, four of them from a partner [3] [2]. The cluster wave has a team of six for seven months [4].
- **Network.** A dedicated link from the colocated secondary site for the cluster's 150 TB, for five weeks [4].
- **Owners.** Every used data set needs an owner before it moves; the three heads of analytics name them.
- **Finance.** No cutover in the first five working days of a month, when finance closes.

<a id="sec-data_migration"></a>

# Data Migration

Used cluster data is converted to open tables and compacted on the way; uncertain or retained data is compressed and catalogued in the archive tier [4]. Warehouse core models are rebuilt from sources, not copied, because the old core held about 600 tables for what 180 now hold [3]. Every moved table is reconciled with its source: row counts and sums of amount columns per day, for the whole history, before its readers switch.

**Streaming tables need maintenance from their first commit.** In May 2028 the available stock dashboards slowed from three seconds to more than a minute. The stock table had about **1.8 million files**: the streaming writer committed every 30 seconds, and compaction had been configured for batch tables only. Snapshot expiry had never run on it [1]. Compaction now runs hourly for streaming tables and snapshot expiry daily with seven days' retention; the table fell to about 9,000 files and its dashboards answer in under three seconds. Every new table gets maintenance at creation, and a monitor alerts on files and snapshots per table. On the tables with customer data, rows deleted for erasure requests had stayed in old snapshots for up to four months, beyond the one month the retailer has to act on a request; with seven days' retention, erasure now completes inside that month [1] [5]. Maintenance costs about 4% of the lakehouse compute bill.

<a id="sec-cutover"></a>

# Cutover

<a id="tbl-cutover"></a>**Table 7.** Cutover gates [3] [4] [2]

| Step | Who decides | Condition |
| :--- | :--- | :--- |
| Readers of a table switch | Table owner | Reconciliation passed for the whole history |
| A division reports from the lakehouse | Head of analytics of the division | Its top dashboards within five seconds; its used reports signed off |
| Cluster to read-only | Lead data architect | All used data and jobs moved; every access path logged (since version 1.2; first applied to the warehouse) |
| Cluster off | Chief data officer | Six weeks read-only without an unresolved request |
| Warehouse off | Chief financial officer | Two monthly closes in parallel with equal results; retired logic archived (since version 1.3) |

<a id="sec-rollback"></a>

# Rollback

Until a platform is switched off, its readers can return to it within a day: the old platform keeps receiving its feeds until the read-only period. After switch-off, data comes back from the archive tier, and the cluster's and the warehouse's last full backups are kept. Version 1.0 kept them for 90 days. Version 1.3 keeps them **until the next year-end close**, because a backup was the only place where retired logic still existed ([A report that ran once a year](#sec-v13)).

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

<a id="tbl-acceptance"></a>**Table 8.** Acceptance measures, all met by 31 October 2028

| Measure | Before | After |
| :--- | :--- | :--- |
| Analytical platforms | 3 | 1 [1] |
| Copies of sales history | 3 | 1 [1] |
| Tables | About 4,600 | About 2,400 [1] |
| Metrics with one definition | Few | 140 in the semantic layer [3] |
| Reporting tools | 2 | 1 [3] |
| Monthly close reports | 70 minutes on average | Under 2 minutes [3] |
| Direct bucket access for people | About 90 roles | Break-glass only [1] |
| Top 30 dashboards | Not measured | Within five seconds [1] |

<a id="sec-decommissioning"></a>

# Decommissioning

The cluster was frozen read-only for six weeks and switched off on 30 September 2028; its disks were sanitized and certified, following NIST's media sanitization guidelines [4] [6] [2]. Of its 412 jobs, 160 were migrated and 252, whose outputs had no readers, were retired. Annual cost for the moved workloads fell from about 610,000 to about 240,000 euros [4]. The warehouse was switched off on 31 October 2028, and its licence and hardware support of about 780,000 euros a year ended [3] [2]. Owners of retired reports were notified twice; objections saved 23 reports [3].

<a id="sec-v12"></a>

## A door without a log

One week into the cluster's read-only period, on Friday 25 August 2028, the pricing team's weekly competitor price analysis failed: the freeze had blocked a partner's weekly file push, and no new files arrived. It read a data set classified as unused, with no reads in 13 months. A partner pushed competitor price files into a cluster folder every week, and a spreadsheet macro read them over a network share mounted from the gateway node. The reads were logged under the gateway's service account, which the usage analysis had filtered out as system traffic, and the partner's weekly writes were not counted as activity either [4]. The data set was still on the read-only cluster. It was copied to object storage within a day, and the partner's delivery was redirected there. The team searched for other reads through the gateway and found two more, both in finance.

Since version 1.2, **all access paths to a platform are listed first,** including gateways, file services and exports, and each path must provide logs attributed to the person or system behind it before usage is judged; a service account counts as activity until someone shows what it serves. The six weeks of read-only cluster, set in the business case, became the most useful part of the wave: the failure surfaced while the data could still be read, so nothing was lost [4].

<a id="sec-v13"></a>

## A report that ran once a year

Five weeks after the warehouse was switched off, the tax department asked for its annual VAT reconciliation for one country. It was not in the new platform. It had last run eleven months earlier, the six-month usage window had not seen it, and the notices had gone to its owner, who had left [3]. The postmortem of 14 December 2028 tells what followed. Version 1.3 changes the method for the content that remains anywhere: at least 13 months of usage for anything financial or regulatory, notices to the owning department rather than to people, retired logic archived in exports readable without the old platform, and the last backups kept until the next year-end close [3].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 9.** Risks [3] [4] [1]

| Risk | Effect | Response | Owner |
| :--- | :--- | :--- | :--- |
| Usage misses a reader | A retired report or data set is needed | Notices; read-only period; archive; since 1.2 all access paths logged; since 1.3 13 months for financial content | Lead data architect |
| Streaming tables degrade | Slow dashboards, high cost | Maintenance at creation; file and snapshot monitor | Data platform team |
| Compute above the business case | Running cost above 900,000 euros | Monthly compute report to the chief financial officer | Lead of the data platform team |
| Monthly close disturbed | Late or wrong close | No cutover in the close window; two parallel closes | Chief financial officer |
| Personal data carried over | Erasure impossible | Raw folders and sandboxes deleted unless retained | Data protection officer |

The monthly compute report has stood above the business case's 700,000 euros a year, about 58,000 a month, since April 2028. The business case's trigger, two months above 70,000 euros, fired in June 2028: about 72,000 in May and 76,000 in June. The sponsor reported to the committee on 12 July 2028; the committee accepted the overrun until the migration ended and asked for a cost plan with the benefits review in January 2029. Waiting was the committee's choice, and its price: by November the bill stood at about 85,000 euros a month [2].

<a id="sec-communication"></a>

# Communication

Owners of retired content receive two notices, 60 days apart, with a link to object. Since version 1.3 notices go to the owning department's mailbox and to the department head. The three heads of analytics receive a weekly status. The executive committee receives the benefits review in January 2029.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 13.6: Worked Example — One Lakehouse for Three Divisions*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch13-lakehouse-open-table-formats.qmd
2. DocForge data architecture examples (2026). *One lakehouse instead of three platforms: illustrative assumptions (cases/one-lakehouse/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 11.6: Worked Example — Retiring the On-Premises Warehouse*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch11-data-warehouses.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 12.6: Worked Example — Draining a Swamp*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.qmd
5. European Union (2016). *Regulation (EU) 2016/679 (GDPR), Article 12(3): one month to act on a data subject's request*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
6. National Institute of Standards and Technology (2025). *NIST SP 800-88 Rev. 2: Guidelines for Media Sanitization*. https://csrc.nist.gov/pubs/sp/800/88/r2/final
