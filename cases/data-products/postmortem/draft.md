---
title: "Incident Postmortem: The Feed That Went Quiet"
subtitle: "Forty stores' sales frozen for 26 hours while every job succeeded"
doc_type: "postmortem"
incident_id: "DATA-2029-07"
service: "Store sales tables and the net sales data product; automated replenishment"
severity: "sev2"
status: "final"
authors:
  - "Lead of the data platform team"
  - "Lead data architect"
  - "Supply Chain replenishment lead"
date: "2029-03-23"
started: "2029-03-05T12:40:00+01:00"
detected: "2029-03-06T15:10:00+01:00"
mitigated: "2029-03-06T17:05:00+01:00"
resolved: "2029-03-08T16:00:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Lead of the data platform team"
  reviewers:
    - "Head of store operations"
    - "Product owner for data, Finance"
    - "Franchise systems team"
  approvers:
    - "Chief data officer"
    - "Head of supply chain"
---

# Summary {#sec-summary}

On Tuesday, 6 March 2029, at 15:10, a regional manager asked why total sales on the dashboard had dropped by about 9 % since Monday, while the stores reported normal trade. The sales of the 62 franchise shops had stopped arriving on Monday at about 13:00. A certificate change on the franchise file transfer server had stopped the franchise till export; no file meant no load, and every job that ran found nothing to do and succeeded [@dp-handbook-22-6] [@dp-assumptions].

For about 26 hours the data of 62 franchise shops was frozen. Replenishment ran twice on it and over-ordered fresh goods for Wednesday and Thursday deliveries. The net sales product and the dashboards published on time, with the gap. The transfer was repaired within an hour of discovery, the backlog loaded, and the products recomputed [@dp-handbook-22-6].

<!-- postmortem-metrics -->

Mitigation is recorded when the backlog was loaded, not when the transfer was repaired; resolution when replenishment had ordered correctly again.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Shops with frozen sales | All 62 franchise shops, for about 26 hours [@dp-handbook-22-6] |
| Replenishment runs on frozen data | Two, at 02:00 and 14:00 on Tuesday [@dp-assumptions] |
| Excess deliveries | Two days of fresh goods to 62 franchise shops; about 38,000 euros written off [@dp-assumptions] |
| Products published with the gap | Net sales on Tuesday; gross margin, which reads it, the same morning |
| Consumers notified | Eleven registered consumers on Wednesday; two more found later by lineage [@dp-assumptions] |
| Customer impact | None reported; shelves of some ambient goods thin on Thursday in six stores [@dp-assumptions] |

: Impact {#tbl-impact}

# Contributing Factors {#sec-contributing_factors}

| Factor | What we assumed | What was true |
| :--- | :--- | :--- |
| Job monitoring | A problem with the data makes a job fail | The jobs ran on schedule and succeeded with nothing to load [@dp-handbook-22-6] |
| Row counts | The row count of the sales table shows missing data | The 220 stores kept loading; the franchise shops produce about 9 % of rows, inside the 15 % band [@dp-handbook-22-6] |
| Product freshness | A green freshness on the net sales port means fresh data | The port was published on time; its freshness measured the publication, not the age of each source |
| Readiness review | RE-02 accepted for products that report | Replenishment reads the same tables directly and acts on them; it was outside the review |
| Change notice | The franchise systems team tells us about changes that affect the feed | The certificate change was routine for them and announced to no one outside |

: Factors and the information available {#tbl-factors}

@fig-path shows the path. Each component did what it was built to do.

```diagram
type: dataflow
id: fig-path
orientation: portrait
title: "A late feed passed job monitoring and reached dashboards and replenishment"
alt: "The franchise shops' tills write hourly files through the franchise transfer server, which stopped after a certificate change. The load and merge jobs ran and succeeded with no new files. The store sales tables kept the 62 franchise shops frozen while the 220 stores loaded. The net sales product and the dashboards showed a 9 percent drop. Replenishment ran twice and over-ordered fresh goods. The regional manager saw the drop and asked on Tuesday."
elements:
  - {id: tills, kind: external, label: "Franchise tills", at: [0, 0]}
  - {id: sftp, kind: process, label: "Transfer server", at: [0, 1]}
  - {id: load, kind: process, label: "Load and merge", at: [1, 1]}
  - {id: other, kind: external, label: "Tills, 220 stores", at: [1, 0]}
  - {id: sales, kind: store, label: "Store sales tables", at: [2, 1]}
  - {id: net, kind: process, label: "Net sales, dashboards", at: [3, 0]}
  - {id: repl, kind: process, label: "Replenishment", at: [3, 2]}
  - {id: suppliers, kind: external, label: "Suppliers", at: [4, 2]}
  - {id: mgr, kind: external, label: "Regional manager", at: [4, 0]}
relations:
  - {from: tills, to: sftp, label: "Hourly files: stopped"}
  - {from: sftp, to: load, label: "No new files"}
  - {from: other, to: sales, label: "Kept loading"}
  - {from: load, to: sales, label: "Merged nothing"}
  - {from: sales, to: net, label: "9 % drop"}
  - {from: sales, to: repl, label: "Frozen sales"}
  - {from: repl, to: suppliers, label: "Over-orders"}
  - {from: net, to: mgr, label: "Asks on Tuesday"}
```

# Root Causes {#sec-root_causes}

**We watched the jobs, not the data.** Every monitor we had answered the question "did the pipeline run?". None answered "how old is the newest record from each source?" The failure was silent because the only thing that changed was the age of the data [@dp-handbook-22-6].

**A total hid a part.** The store sales tables have two sources with different paths. A check on the whole table cannot see one source stop when the other carries 82 % of the stores [@dp-handbook-22-6].

**A consumer acted on data it could not judge.** Replenishment had no rule for stale input. It read low sales and high stock as a fact, ordered less of some goods, and its correction rules over-ordered fresh goods [@dp-handbook-22-6].

# Trigger {#sec-trigger}

The franchise systems team replaced the certificate of the franchise file transfer server on Monday at 12:40. The franchise till export did not trust the new certificate and stopped writing files without an alert on either side [@dp-handbook-22-6] [@dp-assumptions].

# Resolution {#sec-resolution}

The franchise systems team restored a trusted certificate at 16:20 on Tuesday, and the franchise till export resent the 27 missing hourly files. The backlog was loaded and merged by 17:05. Net sales and the dashboards were recomputed overnight and a notice went to their consumers on Wednesday morning. Wednesday's orders for the 62 shops had already left; replenishment recomputed Friday's orders from correct data on Thursday, and the excess was counted on Thursday [@dp-handbook-22-6] [@dp-assumptions].

# Detection {#sec-detection}

A person found it, after about 26 hours: a regional manager who knew the stores and did not believe the dashboard [@dp-handbook-22-6]. FEED-02 would have alerted within two hours on Monday, before the first replenishment run; FEED-03 replaces it with monitors per source and per store group within an hour.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

The team compared three ways to prevent a repeat: more job monitoring on the integration, rejected because the jobs did not fail; freshness and volume per source and store group on the critical data sets, chosen; and a full observability platform on all tables at once, deferred to the second year [@dp-handbook-22-6].

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The regional manager asked within an hour of seeing the drop.
- Once found, the cause took 25 minutes to locate and the transfer under an hour to repair.
- The till export kept its files and resent them; nothing was lost, only late.
- The net sales product could be recomputed for two days in minutes, as the readiness review had tested.

## What went wrong {#sec-went_wrong}

- No measure of the data's age per source anywhere in the path.
- A readiness item accepted for consumers that report, while a consumer that acts read the same tables.
- Freshness on a product port that measured its publication, not its inputs.
- A change on a partner's server with no notice to the team that depends on it.

## Where we got lucky {#sec-got_lucky}

- The failure began on a Monday. Over a weekend, with no manager looking at the dashboard, replenishment would have run four times.
- The files were resent, not lost; the till export keeps a week.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Readiness review of the first three products, 21 September 2028, item RE-02.
- Reference architecture for data products, version 1.1, due on 30 March 2029, which adds freshness per source and the stop on stale input.
- The handbook's checklist for data observability: freshness, volume, schema and distribution per source; baselines that know weekdays and holidays; critical pipelines that stop downstream actions [@dp-handbook-22-6].
