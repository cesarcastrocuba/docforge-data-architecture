---
title: "Technology Evaluation: Stores for the New Order Platform"
subtitle: "Eighteen access patterns, three designs and a proof at Black Friday volume"
doc_type: tech-eval
question: "Which stores should hold orders, baskets, order search and order events, so that the platform takes about 3,100 transactions a second at its first Black Friday with the engines the platform team already runs?"
options:
  - "One relational engine for all"
  - "Supported engines per workload"
  - "Distributed SQL plus search"
scale: "1-5"
recommendation: "Supported engines per workload"
language: en
date: "2026-12-08"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data architect, order platform"
  reviewers:
    - "Lead of the data platform team"
    - "Head of customer service"
    - "Finance partner"
  approvers:
    - "Head of digital commerce"
  history:
    - version: "1.0.0"
      date: "2026-04-09"
      author: "Data architect, order platform"
      changes: "Access patterns, criteria, proof of 15 to 26 March 2026, recommendation"
    - version: "1.1.0"
      date: "2026-12-08"
      author: "Data architect, order platform"
      changes: "Section 'What the First Peak Showed' added after Black Friday 2026: a nineteenth access pattern and the size of the proof's instance. Sections 1 to 8 stay as approved in April"
---

# Context and Question {#sec-context_and_question}

The ordering system takes about **38,000 online orders a day** and about **190,000 on Black Friday**. It runs on one commercial relational database that three other systems share [@ops-handbook-3-6]. It runs in the owned data centre, which the retailer is leaving. Order and stock move to the cloud with the first slice of the ERP programme, on 26 and 27 September 2026 [@ops-assumptions]. The new order platform must be live for that cutover, and its first Black Friday follows nine weeks later.

The order database will start at about **2 terabytes**, with three years of history migrated, and must take about **3,100 transactions a second** at the first year's peak, reads included [@ops-handbook-3-6]. Customer service, marketing and the web shop each want something different from the same orders. This evaluation chooses the stores. It does not choose the engines inside a family: the platform team already runs one open-source relational engine, one key-value cache, one search engine and one streaming platform, and the platform rule asks for a decision record before any other [@ops-handbook-3-3].

<!-- standards -->

# Evaluated Options {#sec-options}

We listed **18 access patterns** with their query shape, frequency, peak and latency target, and grouped them by shape before naming any engine [@ops-handbook-3-1] [@ops-handbook-3-6]. Four groups decide the design.

| Group | Patterns | Shape | Peak | Target, 99th percentile |
| :--- | ---: | :--- | ---: | :--- |
| Place and change orders | 5 | Transaction over order, lines and payment, after a stock reservation call | 3,100 a second, reads included | Under 80 ms for the order transaction |
| Read and update baskets | 4 | Read and write by key; expiry after 30 days | 12,000 a second | Under 10 ms |
| Search orders | 5 | Text and filters: name, postcode, date, status | 200 a second | Under 300 ms |
| Feed analytics, stock and service | 4 | Every change, in order, to several readers | All changes | Under 60 s |

: Access patterns grouped by query shape [@ops-handbook-3-6] [@ops-assumptions] {#tbl-patterns}

The stock reservation is a call to the stock service, which owns stock; the order transaction records the reservation it receives. The design of stock across two regions is outside this evaluation.

Three designs were compared [@ops-handbook-3-6].

- **One relational engine for all.** Orders, baskets as JSON, and order search with the engine's full-text index, all in one database. One store to run.
- **Supported engines per workload.** Orders and payments in the relational engine as system of record; baskets in the key-value store; order search in the search engine, fed by change data capture; order events on the streaming platform.
- **Distributed SQL plus search.** A distributed SQL engine for orders and baskets, which scales writes beyond one primary, and the search engine for search. A new engine and new skills.

# Criteria and Weights {#sec-criteria_and_weights}

**One condition is not scored.** Every design must keep an order, its lines, its payment and its reservation reference consistent in one transaction. All three meet it.

The weights are those for orders in the platform's method, where consistency and recoverability weigh most [@ops-handbook-3-5]. They were agreed on 1 March 2026, before the proof [@ops-assumptions].

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Fit to the access patterns | 25% | Two groups served badly | One group served with effort | Every group served by its natural shape |
| Latency at peak | 15% | A group misses its target in the proof | Targets met with little margin | Every target met with half to spare |
| Recoverability (RPO and RTO) | 20% | No point-in-time restore | Several stores to restore and rebuild | One consistent restore of everything |
| Operational effort and skills | 20% | New engine, no skills | Known engines, more of them | One engine the team knows |
| Cost over three years | 10% | Over twice the cheapest | Up to 1.5 times | Cheapest |
| Exit and licence | 10% | Proprietary, single provider | Open licence with managed offers | Open source, several providers |

: Criteria, weights and anchors [@ops-handbook-3-5] [@ops-assumptions] {#tbl-anchors}

Cost over three years counts licences, cloud resources and the people who run the stores, against about 2.4 million euros for the current platform over the same period: about 2.9 million for one relational engine, about 3.0 million for the supported engines per workload and about 4.6 million for distributed SQL plus search. The first two score 4, the third 2 [@ops-assumptions].

The order target of 80 ms covers the order database's part of checkout: the order, its lines and the payment record in one transaction. The stock reservation is a separate call to the stock service, with its own budget of 120 ms at the 99th percentile; checkout as a whole has 250 ms [@ops-assumptions].

# The Proof {#sec-proof}

The proof ran from 15 to 26 March 2026 with masked copies of a year of orders, replayed at Black Friday volume [@ops-handbook-3-6] [@ops-assumptions]. It tested the second design in full and the hardest pattern of each of the others: basket traffic on the order database for the first, and order placement under consensus for the third.

| Pattern | Store | Target at peak | Measured at peak, 99th percentile |
| :--- | :--- | :--- | :--- |
| All order transactions, reads included | Relational | 3,100 a second, under 80 ms | 61 ms |
| Read and update basket | Key-value | 12,000 a second, under 10 ms | 3 ms |
| Search orders by postcode and name | Search | 200 a second, under 300 ms | 140 ms |
| Order event to analytics | Streaming | Under 60 seconds | 9 seconds |

: Second design, measured in the proof [@ops-handbook-3-6] {#tbl-proof}

With baskets and search on the order database, order placement rose to 190 ms at the same volume. Distributed SQL placed orders in 96 ms, because each commit waits for a quorum across three zones [@ops-assumptions]. The proof cost about **18,000 euros** in cloud resources and three weeks of four engineers [@ops-handbook-3-6].

## Which store for the basket {#sec-basket}

The basket was compared in three supported stores with the same patterns, because a basket must never lose an item a customer added and analytics wants every change [@ops-handbook-6-6].

| Store | Model | Strength | Weakness |
| :--- | :--- | :--- | :--- |
| Key-value with persistence | One item per basket, time to live 30 days | Fastest, simplest | Analytics needs a separate path |
| Document database | One document per basket | Queries inside baskets | Slower writes at peak, more cost |
| Wide-column store | One row per basket change | Full history of changes | Reads must assemble the current basket |

: Three stores for the basket [@ops-handbook-6-6] {#tbl-basket}

The key-value store holds the current basket with persistence on, no eviction and a time to live of 30 days. Every change is also published as an event, where analytics reads it. The wide-column store is not needed, because events give the history. The key-value cluster costs about a third of the document option at the same peak [@ops-handbook-6-6]. Persistence writes an append-only file every second, so a crash can lose at most one second of changes; replicas in two zones take over within ten seconds [@ops-handbook-6-6].

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

The first design scores well on what one store gives: one restore, one engine, an open licence. It loses on what the proof measured. The third design scales writes that we do not yet need and brings an engine nobody on the team has run [@ops-handbook-3-6].

# Sensitivity Analysis {#sec-sensitivity_analysis}

We recalculated the totals with five other weight sets. The second design leads in all six.

| Weight set | One relational engine | Supported engines per workload | Distributed SQL plus search |
| :--- | ---: | ---: | ---: |
| Agreed (25, 15, 20, 20, 10, 10) | 3.35 | **4.20** | 2.55 |
| Recovery first (20, 10, 35, 15, 10, 10) | 3.55 | **3.95** | 2.85 |
| Operations first (20, 10, 15, 35, 10, 10) | 3.75 | **4.15** | 2.25 |
| Cost first (20, 10, 15, 15, 30, 10) | 3.55 | **4.15** | 2.45 |
| Equal weights | 3.50 | **4.17** | 2.33 |
| Latency first (25, 30, 15, 15, 10, 5) | 2.80 | **4.40** | 2.35 |

: Totals under six weight sets; weights in the order of the matrix [@ops-assumptions] {#tbl-sensitivity}

The margin is smallest, 0.40, when recovery or operations weigh most, because four stores are four things to restore, rebuild and run. That is where the design needs care, not more points.

# Recommendation {#sec-recommendation}

**Supported engines per workload.** Orders and payments in the relational engine as system of record. Baskets in the key-value store, because they are read and written by key, at a high rate, and expire. Order search in the search engine, fed by change data capture. Order events on the streaming platform for analytics, stock and service [@ops-handbook-3-6].

```diagram
type: dataflow
id: fig-stores
title: "Four supported engines for the order platform"
orientation: portrait
alt: "The customer's web shop or app sends basket changes to the basket service, which keeps the current basket in the key-value store. At checkout, the checkout service reads the basket and writes the order to the relational store, the system of record. Change data capture reads the order database's log and writes order events to the streaming platform. Indexing reads the events and fills the search store, which customer service queries. Analytics, stock and service read the events."
elements:
  - {id: cust, kind: external, label: "Customer, web shop or app", at: [0, 0]}
  - {id: bsk, kind: process, label: "1. Basket service", at: [0, 1]}
  - {id: kv, kind: store, label: "D1 Baskets (key-value)", at: [0, 2]}
  - {id: chk, kind: process, label: "2. Checkout", at: [1, 1]}
  - {id: rel, kind: store, label: "D2 Orders (relational)", at: [1, 2]}
  - {id: cdc, kind: process, label: "3. Change capture", at: [2, 2]}
  - {id: ev, kind: store, label: "D3 Order events (streaming)", at: [2, 1]}
  - {id: idx, kind: process, label: "4. Indexing", at: [3, 2]}
  - {id: srch, kind: store, label: "D4 Order search", at: [3, 1]}
  - {id: rd, kind: external, label: "Analytics, stock, service", at: [2, 0]}
  - {id: cs, kind: external, label: "Customer service", at: [3, 0]}
relations:
  - {from: cust, to: bsk, label: "basket change"}
  - {from: bsk, to: kv, label: "current basket"}
  - {from: kv, to: chk, label: "basket"}
  - {from: chk, to: rel, label: "order, payment"}
  - {from: rel, to: cdc, label: "log"}
  - {from: cdc, to: ev, label: "order events"}
  - {from: ev, to: idx, label: "events"}
  - {from: idx, to: srch, label: "documents"}
  - {from: ev, to: rd, label: "events"}
  - {from: srch, to: cs, label: "results"}
```

Three conditions come with it [@ops-handbook-3-3] [@ops-handbook-3-6]:

1. **Search lags the order database by at most 30 seconds,** and an alert fires at 15 minutes. Customer service reads the order itself from the relational store when a customer calls with an order number.
2. **Every derived store can be rebuilt** from the system of record: search from a full reindex, events from the change log's retention.
3. **The four stores enter the inventory** with owners, recovery objectives and restore tests before go-live.

No new engine is introduced, so no decision record is needed for an engine. The stock reservation across two regions is a separate decision.

# Risks and Mitigations {#sec-risks}

| Risk | Effect | Mitigation | Owner |
| :--- | :--- | :--- | :--- |
| Change data capture stops | Search and events fall behind | Lag alert; the order database's log retention covers 24 hours of stoppage | Data platform team |
| Search and orders disagree | An agent does not find an order | Order number lookups go to the relational store; nightly count comparison | Data architect |
| Basket lost on a crash | A customer loses at most one second of changes | Append-only persistence every second, replicas in two zones | Data platform team |
| Peak above forecast | Checkout slows | Read replicas and a larger instance prepared as configuration | Data platform team |

: Risks of the recommended design [@ops-assumptions] {#tbl-risks}

# What the First Peak Showed {#sec-first-peak}

*Added in version 1.1.0, 8 December 2026. The sections above stay as approved on 9 April 2026.*

The platform went live with the cutover of 26 and 27 September 2026 [@ops-assumptions]. On Black Friday, 27 November 2026, two things departed from this evaluation.

**A nineteenth access pattern.** From mid-morning the search engine fell **14 minutes** behind. Customer service could not find new orders, and callers were asked to ring back. Change data capture was healthy and the search engine was not overloaded. Marketing had added a campaign that updated the status of **2.1 million old orders** to mark them for a survey. The updates entered the same flow, ahead of new orders, and the search engine indexed them one by one [@ops-handbook-3-6].

The flow now has two lanes: new and changed orders in a priority lane, bulk updates in a slow lane with its own limit. Bulk changes to orders need a ticket that names the lane. The catalogue of access patterns has a nineteenth, "bulk status update of old orders", with its own rate. The alert fires at two minutes, not 15 [@ops-handbook-3-6]. Condition 1 of the recommendation was written for the pattern list we had. A pattern that nobody listed used the same path.

**The proof's peak was the real peak, and only that.** The order database peaked at **3,100 transactions a second** with 70 % processor use, as the proof had predicted [@ops-handbook-5-6]. The forecast for the next Black Friday is **4,800**. The proof measured the first year's peak; nothing in this evaluation said how the design grows. The capacity plan for 2027 starts from the measured 3,100 and its processor use, with four months and no change to application code [@ops-handbook-5-6].
