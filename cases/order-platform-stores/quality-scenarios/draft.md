---
title: "Quality Scenarios: The Order Platform at Peak"
subtitle: "Twelve scenarios, two Black Fridays and four versions"
doc_type: "quality-scenarios"
system: "Order platform"
version: "2.0.0"
status: "Approved"
owner: "Data architect, order platform"
language: "en"
date: "2027-12-15"
diagram_style: classic
data:
  scenarios: "data/scenarios.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Data architect, order platform"
  reviewers:
    - "Lead of the data platform team"
    - "Head of customer service"
    - "Supply Chain, owner of available stock"
  approvers:
    - "Head of digital commerce"
  history:
    - version: "1.0.0"
      date: "2026-07-02"
      author: "Data architect, order platform"
      changes: "Eight scenarios before go-live: QS-01 to QS-04, QS-08, QS-09 for the active-passive stock service, QS-11, QS-12"
    - version: "1.1.0"
      date: "2026-12-08"
      author: "Data architect, order platform"
      changes: "After Black Friday 2026: QS-05 for bulk updates; QS-04 alert from 15 to 2 minutes; QS-01 and QS-11 replayed on the production instance size"
    - version: "1.2.0"
      date: "2027-05-12"
      author: "Data architect, order platform"
      changes: "QS-07 for concurrent basket writers; QS-09 rewritten for home regions (decision record 0001)"
    - version: "2.0.0"
      date: "2027-12-15"
      author: "Data architect, order platform"
      changes: "After Black Friday 2027: QS-06 read your own order and QS-10 return of a region with offline stores; results of the day"
---

# Business Drivers {#sec-business_drivers}

The head of digital commerce signed one goal: the platform takes Black Friday without stopping sales and without telling a customer something false about an order or a stock level [@ops-assumptions]. Online orders average about **38,000 a day** and reach about **190,000 on Black Friday** [@ops-handbook-3-6].

Every scenario here has a store in it. The two that cost the most on the day had two.

<!-- standards -->

## What an error costs {#sec-error_costs}

| Error | Typical consequence | Who notices |
| :--- | :--- | :--- |
| Checkout slow or failing | Lost sales at the busiest hour | Customers, at once |
| Order not found by an agent | Call repeated; agent time | Customer and agent |
| Order not shown to its customer | Duplicate order, refund, complaint | Customer, later; finance at reconciliation |
| Removed basket item restored | Unwanted item ordered; return | Customer, after delivery |
| Item sold twice | Cancelled order, voucher, complaint | Customer, days later |

: What an error costs [@ops-handbook-3-6] [@ops-handbook-5-6] [@ops-handbook-10-6] {#tbl-costs}

The last two rows have one thing in common: no monitor sees them on the day. They surface in complaints or reconciliation.

# Utility Tree {#sec-utility_tree}

Twelve scenarios sit under four characteristics. Three are rated high in both importance and difficulty: order placement at peak, the loss of a region and the return of a region with offline stores. QS-05 rates medium in difficulty only because its fix, the slow lane, is now known.

<!-- utility-tree -->

# Quality Attribute Scenarios {#sec-scenarios}

QS-01 to QS-04, QS-08, QS-11 and QS-12 date from July 2026; QS-09 too, in a form for the old stock service. QS-05 came after the first Black Friday, QS-07 after the basket complaints of April 2027, and QS-06 and QS-10 after the second Black Friday.

<!-- scenario-catalog -->

# Results of Black Friday 2027 {#sec-results}

The day was 26 November 2027. Each scenario is read against what happened, not only against the rehearsal [@ops-handbook-5-6] [@ops-handbook-10-6].

| Scenario | Target | Result | Met |
| :--- | :--- | :--- | :--- |
| QS-01 Order placement | 4,800 a second under 80 ms | Peak 4,650 a second; checkout under 80 ms | Yes |
| QS-04 Search freshness | 30 s | Within 30 s all day | Yes |
| QS-06 Read your own order | Not written | Replicas up to 40 s behind; about 1,650 duplicate orders before 13:00 | **No scenario** |
| QS-09 Loss of a region | Majority takes over in under 5 minutes; no committed reservation lost | Network partition cut region B off for 11 minutes; leadership moved in about 10 s; online sales continued | Yes |
| QS-10 Return of a region | Not written | 187 orders confirmed for items already sold by offline tills | **No scenario** |
| QS-11 Headroom | Under 60 % processor | 58 % at peak | Yes |

: Results of 26 November 2027 [@ops-handbook-5-6] [@ops-handbook-10-6] {#tbl-results}

Every scenario that existed was met. The two failures of the day had no scenario, because each lay between two stores: the primary and its replicas, the stock tables and the tills' buffer. QS-06 and QS-10 are now written, with fitness functions that create the situation instead of waiting for it.

## Why the proof did not catch QS-01's risk {#sec-proof}

In version 1.0, QS-01 asked for 3,100 transactions a second, the first year's estimate, and the proof of March 2026 met it in 61 ms [@ops-handbook-3-6]. On the first Black Friday the database peaked at **3,100 a second with 70 % processor use** [@ops-handbook-5-6]. The scenario was met and said nothing about the next year. Since version 1.1, QS-01 asks for the forecast of the next peak, 4,800, and a replay of the previous peak at 160 % volume on the production instance size gates every change [@ops-handbook-5-6].

The measures before the second peak, each tested separately under that replay, were these [@ops-handbook-5-6]:

| Change | Measured effect at 4,800 transactions a second |
| :--- | :--- |
| Instance with twice the memory | Working set in memory; hit ratio from 91 to 99.6 % |
| Monthly partitions on orders and order lines | Recent-order queries read 1 of 48 partitions |
| Index on status and date | Follow-up query from 9 s to 4 ms |
| Three read replicas for service and history | 45 % of reads moved off the primary |
| Connection pooler | Connections on the primary from 2,400 to 300 |

: Changes before Black Friday 2027 [@ops-handbook-5-6] {#tbl-changes}

The fourth row moved 45 % of reads to replicas. That is where QS-06 came from: nobody had asked which of those reads could tolerate being behind.

# Fitness Functions {#sec-fitness_functions}

Eight of the twelve checks run without a person. Failovers, regional tests and the isolation drill with offline tills need a decision to start and people in stores.

<!-- fitness-functions -->

# Trade-offs and Sensitivity Points {#sec-tradeoffs}

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Read scale against freshness | A read goes to a replica only if it states the staleness it tolerates; reads after a customer's own write go to the primary for 60 s |
| Selling against overselling | Uncertain locations keep two units back per product; some possible sales are refused |
| Search freshness against bulk work | Bulk updates take the slow lane; marketing waits, customers do not |
| Capacity against cost | 60 % processor at forecast peak; the larger instance and replicas cost about 60 % more [@ops-handbook-5-6] |

: Conflicts decided before they arose [@ops-handbook-5-6] [@ops-handbook-10-6] {#tbl-tradeoffs}

The replica rule is a **sensitivity point**. Every read routed back to the primary undoes part of the 45 %. Routing "My orders" to the primary for 60 seconds after an order sends back under 1 % of reads at peak [@ops-assumptions]; a rule of five minutes would have sent back about a fifth of the gain.

# Review and Ownership {#sec-review}

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-08, QS-11, QS-12 | Lead of the data platform team | Every quarter and before each peak |
| QS-02, QS-07 | Basket service team | Every quarter |
| QS-03, QS-04, QS-05 | Data architect, order platform, with the head of customer service | Every quarter |
| QS-06 | Data architect, order platform | Before each peak |
| QS-09, QS-10 | Supply Chain, owner of available stock, with the stock service team | Before each peak and after any isolation |

: Owners of the scenarios {#tbl-review}

After each peak the list of incidents is read against the list of scenarios. An incident without a scenario produces one within a month.
