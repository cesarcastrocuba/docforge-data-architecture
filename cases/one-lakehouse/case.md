---
title: One lakehouse instead of three platforms
summary: Three divisions report from three analytical platforms, two of them losing support. The business case for one lakehouse on open tables, the plan that retired the warehouse and drained the Hadoop cluster by usage, and the three things usage did not show.
source:
  title: Data Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch13-lakehouse-open-table-formats.qmd
  section: "11.6, 12.6, 13.6"
---
# One lakehouse instead of three platforms

This is the brief the lead data architect works from. Facts marked *(handbook 13.6)* or similar come
from the section of the *Data Architecture Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group has three analytical platforms, one per division. The own stores report from
a nineteen-year-old on-premises warehouse. The online division runs a Hadoop cluster from 2016. The
marketplace division runs its own cloud warehouse *(handbook 13.6; division assumed)*. The warehouse and the cluster
run at the colocated secondary site, not in the owned primary data centre that the retailer empties by
June 2028 *(assumed)*. Each platform keeps its own copy of sales, products and customers. The chief data officer has set the direction: one cloud
lakehouse and one reporting tool *(handbook 11.6)*. This case follows the move from the business case
of June 2027 to the last switch-off in October 2028, and the report that went missing five weeks later.

## 2. Business context and drivers

- **Two support dates.** The warehouse's hardware support ends on 28 February 2029 and its licence
  renewal is due; the Hadoop distribution loses support on 30 June 2029 and the hardware is nine years
  old *(handbook 11.6, 12.6; dates assumed)*.
- **Three versions of the truth.** Three copies of sales history give three answers to the same
  question *(handbook 13.6)*.
- **Personal data nobody can erase.** The data office found customer data in 340 folders of the
  Hadoop cluster, some of it data that should already have been erased *(handbook 12.6)*.
- **A platform team of fourteen,** which must move everything while reporting continues
  *(handbook 13.6)*.

## 3. Current state

| Platform | Division | Size | Use |
| --- | --- | --- | --- |
| On-premises warehouse | Own stores | About 48 TB; about 600 core tables | About 1,900 reports in two tools: the group's reporting tool and the warehouse's own report server *(handbook 11.6; tools assumed)* |
| Hadoop cluster | Online division | 46 nodes, about 1.1 PB raw, about 370 TB of data; about 40 % unread in 18 months | 412 scheduled jobs *(handbook 12.6)* |
| Cloud warehouse | Marketplace division | About 70 TB (the two warehouses about 120 TB, handbook 13.6) | Its own reports *(handbook 13.6)* |
| All three | | About 4,600 tables | Three copies of sales history *(handbook 13.6)* |

## 4. The problem

*How can three divisions move to one analytical platform before two support dates, without stopping
finance's monthly close, and without carrying the old platforms' unused data and logic with them?*
The question is not how to copy 0.9 petabytes. It is how to know what is used, by whom, and through
which door.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| One platform | Analytical platforms in use | One, by the end of October 2028 *(assumed)* |
| One copy | Copies of sales history | One *(handbook 13.6)* |
| Smaller and cleaner | Reports and tables carried over | Only what was used, each with an owner *(handbook 11.6)* |
| Fast enough | Top 30 dashboards | Within five seconds *(handbook 13.6)* |
| Erasable | Erasure requests fulfilled for lake data | All *(handbook 12.6)* |
| Cheaper to run | Running cost against the three platforms | Lower from the second year *(assumed)* |

## 6. Scope

**In scope:** the choice of platform, the business case, the migration and retirement plan for the
three platforms, their reports, tables and jobs, and what happened after each switch-off.

**Out of scope:** the available stock data product, which the stock case of this site treats; the
retention schedule, set by the data governance office; the reduction of the lakehouse's compute bill
in 2029.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief data officer | One platform, one tool | Sponsor (A) |
| Lead data architect | A platform that does not repeat the old mess | Authors the documents (R) |
| Lead of the data platform team | Fourteen people, eleven months | Runs the migration (R) |
| Chief financial officer | Monthly close never stops; cost | Approves the business case with the executive committee (A) |
| Heads of the three divisions' analytics | Their reports keep working | Consulted on priorities (C) |
| Data protection officer | Personal data in raw folders deleted | Consulted on deletions (C) |
| Tax department | Statutory reports | Consulted on financial reports (C) |

## 8. Requirements

1. Justify one platform against its alternatives, in money and in fit.
2. Plan the migration and the retirement of the three platforms by usage, with waves, cutover,
   rollback and decommissioning.
3. Learn in public from what the plan missed.

## 9. Constraints

- The warehouse and the cluster must be off before their support ends *(handbook 11.6, 12.6)*.
- Finance's monthly close must not stop *(handbook 11.6)*.
- Personal data in raw folders and sandboxes is deleted unless a legal retention applies
  *(handbook 12.6)*.

## 10. Assumptions and open questions

The calendar, the cash flows, the options' scores and the costs of the marketplace division's warehouse are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architect

1. A **business case** for one lakehouse.
2. A **migration plan** for the three platforms.
3. A **postmortem** of the first thing the plan missed after a switch-off.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Business case | Requirement 1 |
| Migration plan | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Open tables need maintenance that a warehouse does for itself: compaction and snapshot expiry cost
  about 4 % of the lakehouse compute bill *(handbook 13.6)*.
- Retiring by usage retires what usage cannot see. The plan accepted it with notices and a read-only
  period; the postmortem shows the price *(handbook 11.6, 12.6)*.
- The migration took about 60 % of the platform team's time for eleven months; other requests waited
  *(handbook 13.6)*.

## What happened

- **A door without a log.** One week into the cluster's read-only period, the pricing team's weekly
  competitor analysis failed; the data set was still on the cluster. A spreadsheet macro read the files over a network share on the gateway
  node; the reads were logged under the gateway's service account, which the usage analysis had
  filtered out as system traffic *(handbook 12.6)*.
- **A table of 1.8 million files.** Four months after go-live, the stock dashboards slowed from three
  seconds to more than a minute. Compaction had been configured for batch tables only *(handbook 13.6)*.
- **A report that ran once a year.** Five weeks after the warehouse was switched off, the tax
  department asked for its annual VAT reconciliation for one country. It had last run eleven months
  earlier; a six-month usage window had not seen it, and its
  logic had lived in a stored procedure on the switched-off server *(handbook 11.6)*.
- **The bill.** The business case estimated the lakehouse's analytics compute at 700,000 euros a year.
  In January 2029, a year after go-live, it stood at about 1.1 million *(handbook 19.6; estimate
  assumed)*. The platform was cheaper than the three it replaced, and it was not the platform the
  business case had priced.

## Provenance

The facts come from Sections 11.6, 12.6, 13.6 and 19.6 of the *Data Architecture Handbook*. The old
platforms' 0.9 petabytes are part of the 2.1 petabytes of the estate map in Section 1.6. The lakehouse
reaches about 0.9 petabytes two years after go-live (Section 13.6).

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Rationalizing the application and technology estate](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/portfolio-rationalization/index.html)
- *Solutions architecture cases*: [Cloud-to-cloud migration of a claims service](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/cloud-migration/index.html)
- *Data engineering cases*: [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html)
- *Enterprise cloud strategy cases*: [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html)
