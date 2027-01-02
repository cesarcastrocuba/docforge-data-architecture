# Incident Postmortem: The Feed That Went Quiet

*Forty stores' sales frozen for 26 hours while every job succeeded*

2029-03-23
<a id="sec-summary"></a>

# Summary

On Tuesday, 6 March 2029, at 15:10, a regional manager asked why total sales on the dashboard had dropped by about 9 % since Monday, while the stores reported normal trade. The sales of the 62 franchise shops had stopped arriving on Monday at about 13:00. A certificate change on the franchise file transfer server had stopped the franchise till export; no file meant no load, and every job that ran found nothing to do and succeeded [1] [2].

For about 26 hours the data of 62 franchise shops was frozen. Replenishment ran twice on it and over-ordered fresh goods for Wednesday and Thursday deliveries. The net sales product and the dashboards published on time, with the gap. The transfer was repaired within an hour of discovery, the backlog loaded, and the products recomputed [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 1d 2h 30m |
| Time to mitigate | Detected → Mitigated | 1h 55m |
| Time to resolve | Mitigated → Resolved | 1d 22h 55m |
| Total duration | Started → Resolved | 3d 3h 20m |
| Impact duration | Started → Mitigated | 1d 4h 25m |

Mitigation is recorded when the backlog was loaded, not when the transfer was repaired; resolution when replenishment had ordered correctly again.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Shops with frozen sales | All 62 franchise shops, for about 26 hours [1] |
| Replenishment runs on frozen data | Two, at 02:00 and 14:00 on Tuesday [2] |
| Excess deliveries | Two days of fresh goods to 62 franchise shops; about 38,000 euros written off [2] |
| Products published with the gap | Net sales on Tuesday; gross margin, which reads it, the same morning |
| Consumers notified | Eleven registered consumers on Wednesday; two more found later by lineage [2] |
| Customer impact | None reported; shelves of some ambient goods thin on Thursday in six stores [2] |

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What we assumed | What was true |
| :--- | :--- | :--- |
| Job monitoring | A problem with the data makes a job fail | The jobs ran on schedule and succeeded with nothing to load [1] |
| Row counts | The row count of the sales table shows missing data | The 220 stores kept loading; the franchise shops produce about 9 % of rows, inside the 15 % band [1] |
| Product freshness | A green freshness on the net sales port means fresh data | The port was published on time; its freshness measured the publication, not the age of each source |
| Readiness review | RE-02 accepted for products that report | Replenishment reads the same tables directly and acts on them; it was outside the review |
| Change notice | The franchise systems team tells us about changes that affect the feed | The certificate change was routine for them and announced to no one outside |

[Figure 1](#fig-path) shows the path. Each component did what it was built to do.

<a id="fig-path"></a>

![The franchise shops' tills write hourly files through the franchise transfer server, which stopped after a certificate change. The load and merge jobs ran and succeeded with no new files. The store sales tables kept the 62 franchise shops frozen while the 220 stores loaded. The net sales product and the dashboards showed a 9 percent drop. Replenishment ran twice and over-ordered fresh goods. The regional manager saw the drop and asked on Tuesday.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: A late feed passed job monitoring and reached dashboards and replenishment

<a id="sec-root_causes"></a>

# Root Causes

**We watched the jobs, not the data.** Every monitor we had answered the question "did the pipeline run?". None answered "how old is the newest record from each source?" The failure was silent because the only thing that changed was the age of the data [1].

**A total hid a part.** The store sales tables have two sources with different paths. A check on the whole table cannot see one source stop when the other carries 82 % of the stores [1].

**A consumer acted on data it could not judge.** Replenishment had no rule for stale input. It read low sales and high stock as a fact, ordered less of some goods, and its correction rules over-ordered fresh goods [1].

<a id="sec-trigger"></a>

# Trigger

The franchise systems team replaced the certificate of the franchise file transfer server on Monday at 12:40. The franchise till export did not trust the new certificate and stopped writing files without an alert on either side [1] [2].

<a id="sec-resolution"></a>

# Resolution

The franchise systems team restored a trusted certificate at 16:20 on Tuesday, and the franchise till export resent the 27 missing hourly files. The backlog was loaded and merged by 17:05. Net sales and the dashboards were recomputed overnight and a notice went to their consumers on Wednesday morning. Wednesday's orders for the 62 shops had already left; replenishment recomputed Friday's orders from correct data on Thursday, and the excess was counted on Thursday [1] [2].

<a id="sec-detection"></a>

# Detection

A person found it, after about 26 hours: a regional manager who knew the stores and did not believe the dashboard [1]. FEED-02 would have alerted within two hours on Monday, before the first replenishment run; FEED-03 replaces it with monitors per source and per store group within an hour.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| FEED-01 · Replenishment checks the freshness of each store group's sales before it orders and skips a group older than three hours; planners are told; verified by withholding one group's files in the test environment | P0 · Mitigate |
| FEED-02 · Alert when a source delivers no file for two hours in its opening hours; verified by stopping the franchise shops' test transfer | P0 · Detect |
| FEED-03 · Freshness and volume monitors per source and per store group on about 60 data sets critical for monitoring, each with an owner; a runbook and a severity; verified by a replay of the incident's files | P1 · Detect |
| FEED-04 · Baselines that know store opening days and regional holidays, fed by the store service's confirmed calendar (open, closed or unknown per store and day since 28 September 2028, confirmed to the end of 2029); verified on the Easter week | P1 · Detect |
| FEED-05 · Certificate changes on the franchise file transfer server announced to the data platform team five working days before; verified by the next renewal | P1 · Prevent |
| FEED-06 · Readiness reviews ask whether every consumer that acts on a product or on its sources stops on stale input; verified at the next product review | P1 · Process |
| FEED-07 · Notices to consumers of a late source found from lineage, not from the registered list only; verified by a test notice on one source | P2 · Mitigate |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| FEED-01 | Supply Chain replenishment | 2029-03-16 | Done | DP-311 |
| FEED-02 | Lead of the data platform team | 2029-03-09 | Done | DP-312 |
| FEED-03 | Lead of the data platform team | 2029-04-27 | Open | DP-313 |
| FEED-04 | Head of store operations | 2029-04-13 | Open | DP-314 |
| FEED-05 | Franchise systems team | 2029-04-30 | Open | DP-315 |
| FEED-06 | Lead data architect | 2029-03-30 | Open | DP-316 |
| FEED-07 | Lead of the data platform team | 2029-05-31 | Open | DP-317 |

The team compared three ways to prevent a repeat: more job monitoring on the integration, rejected because the jobs did not fail; freshness and volume per source and store group on the critical data sets, chosen; and a full observability platform on all tables at once, deferred to the second year [1].

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The regional manager asked within an hour of seeing the drop.
- Once found, the cause took 25 minutes to locate and the transfer under an hour to repair.
- The till export kept its files and resent them; nothing was lost, only late.
- The net sales product could be recomputed for two days in minutes, as the readiness review had tested.

<a id="sec-went_wrong"></a>

## What went wrong

- No measure of the data's age per source anywhere in the path.
- A readiness item accepted for consumers that report, while a consumer that acts read the same tables.
- Freshness on a product port that measured its publication, not its inputs.
- A change on a partner's server with no notice to the team that depends on it.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The failure began on a Monday. Over a weekend, with no manager looking at the dashboard, replenishment would have run four times.
- The files were resent, not lost; the till export keeps a week.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| +0:00 12:40+01:00 | The franchise systems team replaces the certificate of the franchise file transfer server; the franchise till export can no longer connect and stops writing files | Store systems change record |
| +0:20 13:00+01:00 | First hourly file missing; the load job finds no new files and ends successfully; the merge job merges nothing and ends successfully | Pipeline run history |
| +5:20 18:00+01:00 | Row count check on the store sales tables passes; the 220 stores keep loading through the tills' feed | Observability history |
| +13:20 2029-03-06 02:00+01:00 | Replenishment runs for all stores; for the 62 franchise shops it sees no sales since Monday noon | Replenishment log |
| +17:20 2029-03-06 06:00+01:00 | Net sales product published on time with the franchise shops' Monday afternoon missing; freshness of the port shown as green | Catalog history |
| +25:20 2029-03-06 14:00+01:00 | Replenishment runs a second time on the frozen data; orders for Wednesday and Thursday deliveries leave | Replenishment log |
| +26:30 2029-03-06 15:10+01:00 | A regional manager asks why sales on the dashboard fell about 9 % since Monday while stores report normal trade | Service desk ticket |
| +26:55 2029-03-06 15:35+01:00 | On-call data engineer finds that the last file of the franchise shops arrived at 12:02 on Monday; incident opened as sev2 | Incident record |
| +27:40 2029-03-06 16:20+01:00 | The franchise systems team restores the trusted certificate; the franchise till export resends the 27 missing hourly files | Store systems change record |
| +28:25 2029-03-06 17:05+01:00 | Backlog loaded and merged; the 62 shops current again; replenishment's Wednesday orders for the 62 shops cannot be recalled | Pipeline run history |
| +41:20 2029-03-07 06:00+01:00 | Net sales and the dashboards recomputed for Monday and Tuesday; notice to the owners of eleven registered consumers | Catalog history |
| +75:20 2029-03-08 16:00+01:00 | Replenishment recomputed for Friday deliveries; excess fresh goods from Wednesday and Thursday counted in the 62 shops; incident resolved | Incident record |
| +429:20 2029-03-23 10:00+01:00 | Postmortem review with Supply Chain; store operations; the platform team and the franchise systems team | Postmortem |

<a id="sec-supporting_information"></a>

# Supporting Information

- Readiness review of the first three products, 21 September 2028, item RE-02.
- Reference architecture for data products, version 1.1, due on 30 March 2029, which adds freshness per source and the stop on stale input.
- The handbook's checklist for data observability: freshness, volume, schema and distribution per source; baselines that know weekdays and holidays; critical pipelines that stop downstream actions [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 22.6: Worked Example — A Silent Late Feed*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch22-data-operations-observability.qmd
2. DocForge data architecture examples (2026). *Twelve data products and a feed that went quiet: illustrative assumptions (cases/data-products/assumptions.yaml)*.
