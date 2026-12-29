---
title: "Stock Reservations Are Written in the Home Region of Each Location"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2027-04-28"
decision_makers:
  - "Data architect, order platform"
  - "Supply Chain, owner of available stock"
consulted:
  - "Lead of the data platform team"
  - "Store systems team"
  - "Head of digital commerce"
  - "Finance partner"
informed:
  - "Head of customer service"
  - "Distribution centre managers"
tags:
  - "multi-region"
  - "consistency"
  - "stock"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

Available stock is the retailer's first enterprise data product, owned by Supply Chain. Its freshness is 60 seconds from a store sale [@ops-handbook-10-6]. At checkout, the order platform reserves stock per product and location by calling the stock service. On Black Friday, stock updates reach about **3,000 a second** across stores, warehouses and online orders [@ops-handbook-10-6].

The stock service runs active-passive across the retailer's two cloud regions. In the regional failover test of February 2027, online sales stopped for **50 minutes** while the passive side took over [@ops-handbook-10-6] [@ops-assumptions]. The next Black Friday is on 26 November 2027.

Both regions serve stores and online traffic. How should stock reservations be written, so that a region can be lost on the busiest day without stopping online sales and without selling the same last item twice?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Reservations correct per product and location: no item reserved twice [@ops-handbook-10-6].
- Online sales continue during a regional failure; any switch takes under five minutes.
- Product pages show stock at most 60 seconds stale.
- Reservation latency under 50 ms for a nearby location and under 120 ms for a distant one, at the 99th percentile [@ops-handbook-10-6].
- About 3,000 stock updates a second at peak, with room to spare.

# Considered Options {#sec-options}

- Active-passive with faster failover
- Active-active with home regions per location
- Multi-writer with conflict merge

# Decision Outcome {#sec-outcome}

Chosen option: "Active-active with home regions per location", because it is the only option that keeps reservations correct per location and keeps online sales running when a region is lost.

Each store and warehouse has a **home region** close to it. Reservations for a location are led from its home region, in a distributed SQL table. The table's replicas span both regions and a small **witness in a third region**, which holds votes and serves no traffic. **Each write needs a majority across regions**, so losing one region loses no committed reservation. An isolated region loses its majority and cannot accept writes: it is fenced by the protocol, not by a runbook [@ops-handbook-10-6].

The table is the record of reservable quantity per location: on-hand stock, fed by the available stock stream job, minus open reservations. A confirmed order converts its reservation and is never subtracted again. Online reservations go to the home region of the fulfilling location, so only distant locations add cross-region latency. Product pages read available stock from the data product, with a staleness bound of 60 seconds [@ops-handbook-10-6]. When a region fails, leadership for its locations moves to the surviving majority automatically.

| Data set | Replication | Data loss on loss of a region | Takeover |
| :--- | :--- | :--- | :--- |
| Reservations per location | Majority across two regions and a witness | None: RPO zero | Automatic, seconds |
| Available stock for product pages | Data product's stream, both regions | Recomputed from on-hand stock | Automatic |

: Replication and loss per data set [@ops-handbook-10-6] {#tbl-replication}

The guarantee is stated per data set and per read path [@ops-handbook-10-3]:

| Data and read path | Guarantee | Bound |
| :--- | :--- | :--- |
| Reservation of a location's stock | Linearizable per location, led from its home region | None: one leader, majority writes |
| Stock on product pages | Read from the available stock data product | At most 60 s stale |
| Stock for replenishment | Read from the data product's events | At most 60 s after the change |

: The guarantee per read path [@ops-handbook-10-3] [@ops-handbook-10-6] {#tbl-guarantee}

The decision was tested in a proof in April 2027 [@ops-assumptions].

| Measure | Target | Result in the proof |
| :--- | :--- | :--- |
| Stock updates at peak | 3,000 a second | 3,400 a second |
| Reservation latency, local home | Under 50 ms | 21 ms at the 99th percentile |
| Reservation latency, remote home | Under 120 ms | 74 ms at the 99th percentile |
| Staleness of product page stock | Under 60 s | 41 s at the 95th percentile, end to end |
| Regional failover | Under 5 minutes | About 10 seconds in test; no committed reservation lost |

: Proof results [@ops-handbook-10-6] {#tbl-proof}

```diagram
type: dataflow
id: fig-home-regions
title: "Stock with a home region per location"
orientation: landscape
alt: "Stores and warehouses of region A send stock changes to the leader in region A; those of region B to the leader in region B. Each leader writes its locations' reservations to the replicated table, which needs a majority of region A, region B and a witness in a third region. Product pages read available stock, at most 60 seconds stale. Online checkout reserves in the home region of the fulfilling location."
elements:
  - {id: la, kind: external, label: "Locations, home region A", at: [0, 0]}
  - {id: wa, kind: process, label: "1. Leader, region A", at: [0, 1]}
  - {id: ta, kind: store, label: "D1 Reservations, majority", at: [0, 2]}
  - {id: lb, kind: external, label: "Locations, home region B", at: [2, 0]}
  - {id: wb, kind: process, label: "2. Leader, region B", at: [2, 1]}
  - {id: co, kind: external, label: "Online checkout", at: [1, 0]}
  - {id: pp, kind: process, label: "3. Product page read", at: [1, 3]}
relations:
  - {from: la, to: wa, label: "sales, receipts"}
  - {from: wa, to: ta, label: "changes"}
  - {from: lb, to: wb, label: "sales, receipts"}
  - {from: wb, to: ta, label: "changes"}
  - {from: co, to: wa, label: "reserve, A's location"}
  - {from: co, to: wb, label: "reserve, B's location"}
  - {from: ta, to: pp, label: "via available stock"}
  - {from: pp, to: co, label: "stock, at most 60 s old"}
```

## Consequences {#sec-consequences}

- Good, because a lost region stops nothing and loses no committed reservation: leadership for its locations moves to the majority in seconds.
- Good, because each location has one leader, so no conflict needs merging.
- Neutral, because the witness in a third region adds a small cost and a third region to operate, for votes only.
- Neutral, because online orders fulfilled from a distant location pay about 50 ms more at checkout.
- Bad, because the distributed SQL service costs about **twice** the single-region database it replaces [@ops-handbook-10-6].
- Bad, because the work takes five months for a team of five, April to August 2027 [@ops-handbook-10-6] [@ops-assumptions].
- Bad, because distributed SQL is a fifth engine. The platform team accepted it for stock only; orders stay on the relational engine [@ops-handbook-3-3].

## Confirmation {#sec-confirmation}

- A regional failover test each quarter, with online traffic, and one before Black Friday.
- Product page staleness is a monitored service level with an alert at 30 seconds.
- A nightly reconciliation compares reservations with store sales and warehouse movements per location [@ops-handbook-10-4].

# Pros and Cons of the Options {#sec-pros-cons}

## Active-passive with faster failover {#sec-option-ap}

- Good, because nothing changes in the data model, and the team knows it.
- Bad, because faster still means minutes without writes, on any day the region fails [@ops-handbook-10-6].
- Bad, because the passive side has never carried a peak; its first real peak would be a failover.

## Active-active with home regions per location {#sec-option-home}

- Good, because writes stay correct with one writer per location, in either region.
- Bad, because an isolated region stops accepting reservations for its own locations' online orders until the majority takes over, which costs seconds of failed checkouts.

## Multi-writer with conflict merge {#sec-option-merge}

- Good, because there is no failover at all.
- Bad, because when both regions reserve the last item, the merge can only choose a loser after both customers were told yes [@ops-handbook-10-6].
- Bad, because a merge rule for stock is a business rule nobody wanted to own.

# More Information {#sec-more}

*Note added on 9 December 2027. The decision above stays accepted.*

On Black Friday, 26 November 2027, a network partition cut region B off from region A and the witness for **11 minutes**. Region B kept running, so it was not a regional outage. The isolated side stopped accepting reservations; leadership for its locations moved to the surviving majority in about **ten seconds**, and online sales continued with a short rise in latency [@ops-handbook-10-6]. After the network returned, locations were moved back for latency. Over the next hour, **187 online orders** were confirmed for items that were already out of stock in stores of region B [@ops-handbook-10-6].

During the isolation the tills in those stores had kept selling offline, as designed. When the connection returned, their buffered sales arrived after the online reservations made in region A. Each system had followed its rules. Together they oversold. The guarantee table above described reservations and replicas. It did not mention tills that sell without asking.

The takeover procedure now marks locations whose stores sell offline as **uncertain** while they are isolated. Online reservations for them keep a **safety stock of two units** per product until store sales are reconciled. The tills send a reconciliation marker when they reconnect, and the safety stock is lifted after it [@ops-handbook-10-6]. The guarantee reads: reservations are linearizable per location within its home region, and offline sales are reconciled with a stated buffer. Supply Chain approved the buffer as part of the data product's terms on 7 December 2027 [@ops-assumptions].
