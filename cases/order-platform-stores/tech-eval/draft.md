# Technology Evaluation: Stores for the New Order Platform

*Eighteen access patterns, three designs and a proof at Black Friday volume*

2026-12-08
<a id="sec-context_and_question"></a>

# Context and Question

The ordering system takes about **38,000 online orders a day** and about **190,000 on Black Friday**. It runs on one commercial relational database that three other systems share [1]. It runs in the owned data centre, which the retailer is leaving. Order and stock move to the cloud with the first slice of the ERP programme, on 26 and 27 September 2026 [2]. The new order platform must be live for that cutover, and its first Black Friday follows nine weeks later.

The order database will start at about **2 terabytes**, with three years of history migrated, and must take about **3,100 transactions a second** at the first year's peak, reads included [1]. Customer service, marketing and the web shop each want something different from the same orders. This evaluation chooses the stores. It does not choose the engines inside a family: the platform team already runs one open-source relational engine, one key-value cache, one search engine and one streaming platform, and the platform rule asks for a decision record before any other [3].

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

We listed **18 access patterns** with their query shape, frequency, peak and latency target, and grouped them by shape before naming any engine [4] [1]. Four groups decide the design.

<a id="tbl-patterns"></a>**Table 1.** Access patterns grouped by query shape [1] [2]

| Group | Patterns | Shape | Peak | Target, 99th percentile |
| :--- | ---: | :--- | ---: | :--- |
| Place and change orders | 5 | Transaction over order, lines and payment, after a stock reservation call | 3,100 a second, reads included | Under 80 ms for the order transaction |
| Read and update baskets | 4 | Read and write by key; expiry after 30 days | 12,000 a second | Under 10 ms |
| Search orders | 5 | Text and filters: name, postcode, date, status | 200 a second | Under 300 ms |
| Feed analytics, stock and service | 4 | Every change, in order, to several readers | All changes | Under 60 s |

The stock reservation is a call to the stock service, which owns stock; the order transaction records the reservation it receives. The design of stock across two regions is outside this evaluation.

Three designs were compared [1].

- **One relational engine for all.** Orders, baskets as JSON, and order search with the engine's full-text index, all in one database. One store to run.
- **Supported engines per workload.** Orders and payments in the relational engine as system of record; baskets in the key-value store; order search in the search engine, fed by change data capture; order events on the streaming platform.
- **Distributed SQL plus search.** A distributed SQL engine for orders and baskets, which scales writes beyond one primary, and the search engine for search. A new engine and new skills.

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

**One condition is not scored.** Every design must keep an order, its lines, its payment and its reservation reference consistent in one transaction. All three meet it.

The weights are those for orders in the platform's method, where consistency and recoverability weigh most [5]. They were agreed on 1 March 2026, before the proof [2].

<a id="tbl-anchors"></a>**Table 2.** Criteria, weights and anchors [5] [2]

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Fit to the access patterns | 25% | Two groups served badly | One group served with effort | Every group served by its natural shape |
| Latency at peak | 15% | A group misses its target in the proof | Targets met with little margin | Every target met with half to spare |
| Recoverability (RPO and RTO) | 20% | No point-in-time restore | Several stores to restore and rebuild | One consistent restore of everything |
| Operational effort and skills | 20% | New engine, no skills | Known engines, more of them | One engine the team knows |
| Cost over three years | 10% | Over twice the cheapest | Up to 1.5 times | Cheapest |
| Exit and licence | 10% | Proprietary, single provider | Open licence with managed offers | Open source, several providers |

Cost over three years counts licences, cloud resources and the people who run the stores, against about 2.4 million euros for the current platform over the same period: about 2.9 million for one relational engine, about 3.0 million for the supported engines per workload and about 4.6 million for distributed SQL plus search. The first two score 4, the third 2 [2].

The order target of 80 ms covers the order database's part of checkout: the order, its lines and the payment record in one transaction. The stock reservation is a separate call to the stock service, with its own budget of 120 ms at the 99th percentile; checkout as a whole has 250 ms [2].

<a id="sec-proof"></a>

# The Proof

The proof ran from 15 to 26 March 2026 with masked copies of a year of orders, replayed at Black Friday volume [1] [2]. It tested the second design in full and the hardest pattern of each of the others: basket traffic on the order database for the first, and order placement under consensus for the third.

<a id="tbl-proof"></a>**Table 3.** Second design, measured in the proof [1]

| Pattern | Store | Target at peak | Measured at peak, 99th percentile |
| :--- | :--- | :--- | :--- |
| All order transactions, reads included | Relational | 3,100 a second, under 80 ms | 61 ms |
| Read and update basket | Key-value | 12,000 a second, under 10 ms | 3 ms |
| Search orders by postcode and name | Search | 200 a second, under 300 ms | 140 ms |
| Order event to analytics | Streaming | Under 60 seconds | 9 seconds |

With baskets and search on the order database, order placement rose to 190 ms at the same volume. Distributed SQL placed orders in 96 ms, because each commit waits for a quorum across three zones [2]. The proof cost about **18,000 euros** in cloud resources and three weeks of four engineers [1].

<a id="sec-basket"></a>

## Which store for the basket

The basket was compared in three supported stores with the same patterns, because a basket must never lose an item a customer added and analytics wants every change [6].

<a id="tbl-basket"></a>**Table 4.** Three stores for the basket [6]

| Store | Model | Strength | Weakness |
| :--- | :--- | :--- | :--- |
| Key-value with persistence | One item per basket, time to live 30 days | Fastest, simplest | Analytics needs a separate path |
| Document database | One document per basket | Queries inside baskets | Slower writes at peak, more cost |
| Wide-column store | One row per basket change | Full history of changes | Reads must assemble the current basket |

The key-value store holds the current basket with persistence on, no eviction and a time to live of 30 days. Every change is also published as an event, where analytics reads it. The wide-column store is not needed, because events give the history. The key-value cluster costs about a third of the document option at the same peak [6]. Persistence writes an append-only file every second, so a crash can lose at most one second of changes; replicas in two zones take over within ten seconds [6].

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | One relational engine for all | Supported engines per workload | Distributed SQL plus search |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Fit to the access patterns | Functional Suitability | 25% | 2 | 5 | 4 |
| Latency at peak | Performance Efficiency | 15% | 1 | 5 | 1 |
| Recoverability (RPO and RTO) | Reliability | 20% | 4 | 3 | 4 |
| Operational effort and skills | Maintainability | 20% | 5 | 4 | 1 |
| Cost over three years | Cost | 10% | 4 | 4 | 2 |
| Exit and licence | Portability | 10% | 5 | 4 | 2 |
| **Weighted Total** |  |  | 3.35 | **4.20** | 2.55 |
| **Rank** |  |  | 2 | **1** | 3 |

The first design scores well on what one store gives: one restore, one engine, an open licence. It loses on what the proof measured. The third design scales writes that we do not yet need and brings an engine nobody on the team has run [1].

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

We recalculated the totals with five other weight sets. The second design leads in all six.

<a id="tbl-sensitivity"></a>**Table 6.** Totals under six weight sets; weights in the order of the matrix [2]

| Weight set | One relational engine | Supported engines per workload | Distributed SQL plus search |
| :--- | ---: | ---: | ---: |
| Agreed (25, 15, 20, 20, 10, 10) | 3.35 | **4.20** | 2.55 |
| Recovery first (20, 10, 35, 15, 10, 10) | 3.55 | **3.95** | 2.85 |
| Operations first (20, 10, 15, 35, 10, 10) | 3.75 | **4.15** | 2.25 |
| Cost first (20, 10, 15, 15, 30, 10) | 3.55 | **4.15** | 2.45 |
| Equal weights | 3.50 | **4.17** | 2.33 |
| Latency first (25, 30, 15, 15, 10, 5) | 2.80 | **4.40** | 2.35 |

The margin is smallest, 0.40, when recovery or operations weigh most, because four stores are four things to restore, rebuild and run. That is where the design needs care, not more points.

<a id="sec-recommendation"></a>

# Recommendation

**Supported engines per workload.** Orders and payments in the relational engine as system of record. Baskets in the key-value store, because they are read and written by key, at a high rate, and expire. Order search in the search engine, fed by change data capture. Order events on the streaming platform for analytics, stock and service [1].

<a id="fig-stores"></a>

![The customer's web shop or app sends basket changes to the basket service, which keeps the current basket in the key-value store. At checkout, the checkout service reads the basket and writes the order to the relational store, the system of record. Change data capture reads the order database's log and writes order events to the streaming platform. Indexing reads the events and fills the search store, which customer service queries. Analytics, stock and service read the events.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Four supported engines for the order platform

Three conditions come with it [3] [1]:

1. **Search lags the order database by at most 30 seconds,** and an alert fires at 15 minutes. Customer service reads the order itself from the relational store when a customer calls with an order number.
2. **Every derived store can be rebuilt** from the system of record: search from a full reindex, events from the change log's retention.
3. **The four stores enter the inventory** with owners, recovery objectives and restore tests before go-live.

No new engine is introduced, so no decision record is needed for an engine. The stock reservation across two regions is a separate decision.

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 7.** Risks of the recommended design [2]

| Risk | Effect | Mitigation | Owner |
| :--- | :--- | :--- | :--- |
| Change data capture stops | Search and events fall behind | Lag alert; the order database's log retention covers 24 hours of stoppage | Data platform team |
| Search and orders disagree | An agent does not find an order | Order number lookups go to the relational store; nightly count comparison | Data architect |
| Basket lost on a crash | A customer loses at most one second of changes | Append-only persistence every second, replicas in two zones | Data platform team |
| Peak above forecast | Checkout slows | Read replicas and a larger instance prepared as configuration | Data platform team |

<a id="sec-first-peak"></a>

# What the First Peak Showed

*Added in version 1.1.0, 8 December 2026. The sections above stay as approved on 9 April 2026.*

The platform went live with the cutover of 26 and 27 September 2026 [2]. On Black Friday, 27 November 2026, two things departed from this evaluation.

**A nineteenth access pattern.** From mid-morning the search engine fell **14 minutes** behind. Customer service could not find new orders, and callers were asked to ring back. Change data capture was healthy and the search engine was not overloaded. Marketing had added a campaign that updated the status of **2.1 million old orders** to mark them for a survey. The updates entered the same flow, ahead of new orders, and the search engine indexed them one by one [1].

The flow now has two lanes: new and changed orders in a priority lane, bulk updates in a slow lane with its own limit. Bulk changes to orders need a ticket that names the lane. The catalogue of access patterns has a nineteenth, "bulk status update of old orders", with its own rate. The alert fires at two minutes, not 15 [1]. Condition 1 of the recommendation was written for the pattern list we had. A pattern that nobody listed used the same path.

**The proof's peak was the real peak, and only that.** The order database peaked at **3,100 transactions a second** with 70 % processor use, as the proof had predicted [7]. The forecast for the next Black Friday is **4,800**. The proof measured the first year's peak; nothing in this evaluation said how the design grows. The capacity plan for 2027 starts from the measured 3,100 and its processor use, with four months and no change to application code [7].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.6: Worked Example — Choosing Stores for the New Order Platform*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
2. DocForge data architecture examples (2026). *Four stores and two regions for the order platform: illustrative assumptions (cases/order-platform-stores/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.3: Polyglot Persistence and Its Cost*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.1: Access Patterns First*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.5: A Decision Method*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 6.6: Worked Example — A Shopping Basket in Three Stores*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch06-key-value-document-and-wide-column-stores.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 5.6: Worked Example — Scaling the Order Database*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch05-relational-and-distributed-sql-databases.qmd
