# Quality Scenarios: The Order Platform at Peak

*Twelve scenarios, two Black Fridays and four versions*

2027-12-15
<a id="sec-business_drivers"></a>

# Business Drivers

The head of digital commerce signed one goal: the platform takes Black Friday without stopping sales and without telling a customer something false about an order or a stock level [1]. Online orders average about **38,000 a day** and reach about **190,000 on Black Friday** [2].

Every scenario here has a store in it. The two that cost the most on the day had two.

This document follows [ISO/IEC 25010:2023, Product quality model](https://www.iso.org/standard/78176.html), [SEI ATAM utility tree (CMU/SEI-2000-TR-004) and Quality Attribute Workshop (CMU/SEI-2003-TR-016)](https://www.sei.cmu.edu/library/) and Bass, Clements and Kazman, Software Architecture in Practice, 4th edition (2021). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-error_costs"></a>

## What an error costs

<a id="tbl-costs"></a>**Table 1.** What an error costs [2] [3] [4]

| Error | Typical consequence | Who notices |
| :--- | :--- | :--- |
| Checkout slow or failing | Lost sales at the busiest hour | Customers, at once |
| Order not found by an agent | Call repeated; agent time | Customer and agent |
| Order not shown to its customer | Duplicate order, refund, complaint | Customer, later; finance at reconciliation |
| Removed basket item restored | Unwanted item ordered; return | Customer, after delivery |
| Item sold twice | Cancelled order, voucher, complaint | Customer, days later |

The last two rows have one thing in common: no monitor sees them on the day. They surface in complaints or reconciliation.

<a id="sec-utility_tree"></a>

# Utility Tree

Twelve scenarios sit under four characteristics. Three are rated high in both importance and difficulty: order placement at peak, the loss of a region and the return of a region with offline stores. QS-05 rates medium in difficulty only because its fix, the slow lane, is now known.

<a id="tbl-utility-tree"></a>**Table 2.** Utility tree (importance, difficulty)

| Attribute | Refinement | ID | Scenario | Rating |
| :--- | :--- | :--- | :--- | :--- |
| **Functional suitability** | Concurrent basket writers | QS-07 | Changes one basket from app and web within milliseconds → No change is lost or undone → Zero restored removals in a test of 10000 paired writes | (H,M) |
|   | Return of a region with offline stores | QS-10 | Returns after an isolation while tills sold offline → Reservations do not exceed stock beyond the agreed buffer → 0 orders confirmed beyond stock minus 2 units per product at uncertain locations | (H,H) |
| **Performance efficiency** | Basket at peak | QS-02 | Read and change baskets 12000 times a second → Each operation completes → 99th percentile under 10 ms; memory under 70 % | (M,M) |
|   | Capacity headroom | QS-11 | Peak forecast for the next Black Friday → Processor use stays below the limit → Under 60 % processor use at forecast peak in the replay | (M,M) |
|   | Order placement at peak | QS-01 | Run 4800 order transactions a second, reads included, with stock reservations → Orders are committed with their reservation → 99th percentile under 80 ms for the order transaction and under 120 ms for the reservation at 4800 transactions a second | (H,H) |
|   | Order search | QS-03 | Search orders by name and postcode 200 times a second → Results are returned → 99th percentile under 300 ms | (M,L) |
| **Reliability** | Bulk update during peak | QS-05 | Updates the status of 2 million old orders → New orders keep their search freshness → New orders within 30 s while the bulk lane drains at its own rate | (H,M) |
|   | Loss of a region | QS-09 | Becomes unreachable → Leadership of the isolated region's locations moves to the majority; online sales continue → Under 5 minutes; no committed reservation lost | (H,H) |
|   | Loss of the order database primary | QS-08 | Fails during peak → Standby takes over → Writes resume within 4 minutes with no committed order lost; loss of the whole region: within 4 hours and at most 5 minutes of orders, an accepted risk | (H,M) |
|   | Read your own order | QS-06 | Opens My orders right after placing an order → The new order is shown → Shown in 100 % of cases within 60 s after placing it | (H,M) |
|   | Rebuild of a derived store | QS-12 | Search index is lost or corrupt → Index is rebuilt from the system of record → Complete rebuild within 6 hours; count equal to the order database | (M,L) |
|   | Search freshness | QS-04 | Places an order and calls customer service → The agent finds the order by name or postcode → Found within 30 s of the order; alert at two minutes | (H,M) |

<a id="sec-scenarios"></a>

# Quality Attribute Scenarios

QS-01 to QS-04, QS-08, QS-11 and QS-12 date from July 2026; QS-09 too, in a form for the old stock service. QS-05 came after the first Black Friday, QS-07 after the basket complaints of April 2027, and QS-06 and QS-10 after the second Black Friday.

<a id="tbl-scenario-stimulus"></a>**Table 3.** Scenarios: source, stimulus, artifact and environment

| ID | Source | Stimulus | Artifact | Environment |
| :--- | :--- | :--- | :--- | :--- |
| QS-01 | Customers | Run 4800 order transactions a second, reads included, with stock reservations | Checkout and order database | Black Friday peak |
| QS-09 | Cloud region | Becomes unreachable | Stock service and order platform | Black Friday peak |
| QS-10 | Network | Returns after an isolation while tills sold offline | Stock service and tills | After any isolation |
| QS-04 | Customer | Places an order and calls customer service | Change capture and indexing | Any hour including peak |
| QS-05 | Marketing | Updates the status of 2 million old orders | Event lanes and indexing | Black Friday peak |
| QS-06 | Customer | Opens My orders right after placing an order | History screen and replicas | Peak with replica lag up to 40 s |
| QS-07 | Customer | Changes one basket from app and web within milliseconds | Basket service | Any hour |
| QS-08 | Cloud zone | Fails during peak | Order database | Black Friday peak |
| QS-02 | Customers | Read and change baskets 12000 times a second | Basket service and key-value store | Black Friday peak |
| QS-11 | Forecast | Peak forecast for the next Black Friday | Order database | Production instance size |
| QS-03 | Customer service agents | Search orders by name and postcode 200 times a second | Search index | Black Friday peak |
| QS-12 | Platform team | Search index is lost or corrupt | Indexing and order database | Any day |

<a id="tbl-scenario-response"></a>**Table 4.** Scenarios: response and response measure

| ID | Response | Response measure | Rating |
| :--- | :--- | :--- | :--- |
| QS-01 | Orders are committed with their reservation | 99th percentile under 80 ms for the order transaction and under 120 ms for the reservation at 4800 transactions a second | (H,H) |
| QS-09 | Leadership of the isolated region's locations moves to the majority; online sales continue | Under 5 minutes; no committed reservation lost | (H,H) |
| QS-10 | Reservations do not exceed stock beyond the agreed buffer | 0 orders confirmed beyond stock minus 2 units per product at uncertain locations | (H,H) |
| QS-04 | The agent finds the order by name or postcode | Found within 30 s of the order; alert at two minutes | (H,M) |
| QS-05 | New orders keep their search freshness | New orders within 30 s while the bulk lane drains at its own rate | (H,M) |
| QS-06 | The new order is shown | Shown in 100 % of cases within 60 s after placing it | (H,M) |
| QS-07 | No change is lost or undone | Zero restored removals in a test of 10000 paired writes | (H,M) |
| QS-08 | Standby takes over | Writes resume within 4 minutes with no committed order lost; loss of the whole region: within 4 hours and at most 5 minutes of orders, an accepted risk | (H,M) |
| QS-02 | Each operation completes | 99th percentile under 10 ms; memory under 70 % | (M,M) |
| QS-11 | Processor use stays below the limit | Under 60 % processor use at forecast peak in the replay | (M,M) |
| QS-03 | Results are returned | 99th percentile under 300 ms | (M,L) |
| QS-12 | Index is rebuilt from the system of record | Complete rebuild within 6 hours; count equal to the order database | (M,L) |

<a id="sec-results"></a>

# Results of Black Friday 2027

The day was 26 November 2027. Each scenario is read against what happened, not only against the rehearsal [3] [4].

<a id="tbl-results"></a>**Table 5.** Results of 26 November 2027 [3] [4]

| Scenario | Target | Result | Met |
| :--- | :--- | :--- | :--- |
| QS-01 Order placement | 4,800 a second under 80 ms | Peak 4,650 a second; checkout under 80 ms | Yes |
| QS-04 Search freshness | 30 s | Within 30 s all day | Yes |
| QS-06 Read your own order | Not written | Replicas up to 40 s behind; about 1,650 duplicate orders before 13:00 | **No scenario** |
| QS-09 Loss of a region | Majority takes over in under 5 minutes; no committed reservation lost | Network partition cut region B off for 11 minutes; leadership moved in about 10 s; online sales continued | Yes |
| QS-10 Return of a region | Not written | 187 orders confirmed for items already sold by offline tills | **No scenario** |
| QS-11 Headroom | Under 60 % processor | 58 % at peak | Yes |

Every scenario that existed was met. The two failures of the day had no scenario, because each lay between two stores: the primary and its replicas, the stock tables and the tills' buffer. QS-06 and QS-10 are now written, with fitness functions that create the situation instead of waiting for it.

<a id="sec-proof"></a>

## Why the proof did not catch QS-01's risk

In version 1.0, QS-01 asked for 3,100 transactions a second, the first year's estimate, and the proof of March 2026 met it in 61 ms [2]. On the first Black Friday the database peaked at **3,100 a second with 70 % processor use** [3]. The scenario was met and said nothing about the next year. Since version 1.1, QS-01 asks for the forecast of the next peak, 4,800, and a replay of the previous peak at 160 % volume on the production instance size gates every change [3].

The measures before the second peak, each tested separately under that replay, were these [3]:

<a id="tbl-changes"></a>**Table 6.** Changes before Black Friday 2027 [3]

| Change | Measured effect at 4,800 transactions a second |
| :--- | :--- |
| Instance with twice the memory | Working set in memory; hit ratio from 91 to 99.6 % |
| Monthly partitions on orders and order lines | Recent-order queries read 1 of 48 partitions |
| Index on status and date | Follow-up query from 9 s to 4 ms |
| Three read replicas for service and history | 45 % of reads moved off the primary |
| Connection pooler | Connections on the primary from 2,400 to 300 |

The fourth row moved 45 % of reads to replicas. That is where QS-06 came from: nobody had asked which of those reads could tolerate being behind.

<a id="sec-fitness_functions"></a>

# Fitness Functions

Eight of the twelve checks run without a person. Failovers, regional tests and the isolation drill with offline tills need a decision to start and people in stores.

<a id="tbl-fitness-functions"></a>**Table 7.** Fitness functions

| ID | Fitness function | Automated | Measure it protects |
| :--- | :--- | :--- | :--- |
| QS-01 | Replay of the last peak at 160 % volume on the production instance size before each peak | Yes | 99th percentile under 80 ms for the order transaction and under 120 ms for the reservation at 4800 transactions a second |
| QS-09 | Regional failover test each quarter and before each peak | No | Under 5 minutes; no committed reservation lost |
| QS-10 | Isolation drill with offline tills in two stores before each peak | No | 0 orders confirmed beyond stock minus 2 units per product at uncertain locations |
| QS-04 | Synthetic order every minute; its age in the index is measured | Yes | Found within 30 s of the order; alert at two minutes |
| QS-05 | Bulk update of 2 million test orders in the peak rehearsal | Yes | New orders within 30 s while the bulk lane drains at its own rate |
| QS-06 | Synthetic customer places an order and reads My orders at once during the rehearsal | Yes | Shown in 100 % of cases within 60 s after placing it |
| QS-07 | Paired-writer test in the release pipeline | Yes | Zero restored removals in a test of 10000 paired writes |
| QS-08 | Failover drill each quarter | No | Writes resume within 4 minutes with no committed order lost; loss of the whole region: within 4 hours and at most 5 minutes of orders, an accepted risk |
| QS-02 | Load test with the peak mix each quarter | Yes | 99th percentile under 10 ms; memory under 70 % |
| QS-11 | Replay at forecast volume on the production instance size | Yes | Under 60 % processor use at forecast peak in the replay |
| QS-03 | Load test with the peak mix each quarter | Yes | 99th percentile under 300 ms |
| QS-12 | Rebuild drill twice a year | No | Complete rebuild within 6 hours; count equal to the order database |

<a id="sec-tradeoffs"></a>

# Trade-offs and Sensitivity Points

<a id="tbl-tradeoffs"></a>**Table 8.** Conflicts decided before they arose [3] [4]

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Read scale against freshness | A read goes to a replica only if it states the staleness it tolerates; reads after a customer's own write go to the primary for 60 s |
| Selling against overselling | Uncertain locations keep two units back per product; some possible sales are refused |
| Search freshness against bulk work | Bulk updates take the slow lane; marketing waits, customers do not |
| Capacity against cost | 60 % processor at forecast peak; the larger instance and replicas cost about 60 % more [3] |

The replica rule is a **sensitivity point**. Every read routed back to the primary undoes part of the 45 %. Routing "My orders" to the primary for 60 seconds after an order sends back under 1 % of reads at peak [1]; a rule of five minutes would have sent back about a fifth of the gain.

<a id="sec-review"></a>

# Review and Ownership

<a id="tbl-review"></a>**Table 9.** Owners of the scenarios

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-08, QS-11, QS-12 | Lead of the data platform team | Every quarter and before each peak |
| QS-02, QS-07 | Basket service team | Every quarter |
| QS-03, QS-04, QS-05 | Data architect, order platform, with the head of customer service | Every quarter |
| QS-06 | Data architect, order platform | Before each peak |
| QS-09, QS-10 | Supply Chain, owner of available stock, with the stock service team | Before each peak and after any isolation |

After each peak the list of incidents is read against the list of scenarios. An incident without a scenario produces one within a month.

# References

1. DocForge data architecture examples (2026). *Four stores and two regions for the order platform: illustrative assumptions (cases/order-platform-stores/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.6: Worked Example — Choosing Stores for the New Order Platform*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 5.6: Worked Example — Scaling the Order Database*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch05-relational-and-distributed-sql-databases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.6: Worked Example — Stock across Two Regions*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
