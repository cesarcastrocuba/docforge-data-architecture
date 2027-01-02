# Stock Reservations Are Written in the Home Region of Each Location

2027-04-28
<a id="sec-context"></a>

# Context and Problem Statement

Available stock is the retailer's first enterprise data product, owned by Supply Chain. Its freshness is 60 seconds from a store sale [1]. At checkout, the order platform reserves stock per product and location by calling the stock service. On Black Friday, stock updates reach about **3,000 a second** across stores, warehouses and online orders [1].

The stock service runs active-passive across the retailer's two cloud regions. In the regional failover test of February 2027, online sales stopped for **50 minutes** while the passive side took over [1] [2]. The next Black Friday is on 26 November 2027.

Both regions serve stores and online traffic. How should stock reservations be written, so that a region can be lost on the busiest day without stopping online sales and without selling the same last item twice?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Reservations correct per product and location: no item reserved twice [1].
- Online sales continue during a regional failure; any switch takes under five minutes.
- Product pages show stock at most 60 seconds stale.
- Reservation latency under 50 ms for a nearby location and under 120 ms for a distant one, at the 99th percentile [1].
- About 3,000 stock updates a second at peak, with room to spare.

<a id="sec-options"></a>

# Considered Options

- Active-passive with faster failover
- Active-active with home regions per location
- Multi-writer with conflict merge

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Active-active with home regions per location", because it is the only option that keeps reservations correct per location and keeps online sales running when a region is lost.

Each store and warehouse has a **home region** close to it. Reservations for a location are led from its home region, in a distributed SQL table. The table's replicas span both regions and a small **witness in a third region**, which holds votes and serves no traffic. **Each write needs a majority across regions**, so losing one region loses no committed reservation. An isolated region loses its majority and cannot accept writes: it is fenced by the protocol, not by a runbook [1].

The table is the record of reservable quantity per location: on-hand stock, fed by the available stock stream job, minus open reservations. A confirmed order converts its reservation and is never subtracted again. Online reservations go to the home region of the fulfilling location, so only distant locations add cross-region latency. Product pages read available stock from the data product, with a staleness bound of 60 seconds [1]. When a region fails, leadership for its locations moves to the surviving majority automatically.

<a id="tbl-replication"></a>**Table 1.** Replication and loss per data set [1]

| Data set | Replication | Data loss on loss of a region | Takeover |
| :--- | :--- | :--- | :--- |
| Reservations per location | Majority across two regions and a witness | None: RPO zero | Automatic, seconds |
| Available stock for product pages | Data product's stream, both regions | Recomputed from on-hand stock | Automatic |

The guarantee is stated per data set and per read path [3]:

<a id="tbl-guarantee"></a>**Table 2.** The guarantee per read path [3] [1]

| Data and read path | Guarantee | Bound |
| :--- | :--- | :--- |
| Reservation of a location's stock | Linearizable per location, led from its home region | None: one leader, majority writes |
| Stock on product pages | Read from the available stock data product | At most 60 s stale |
| Stock for replenishment | Read from the data product's events | At most 60 s after the change |

The decision was tested in a proof in April 2027 [2].

<a id="tbl-proof"></a>**Table 3.** Proof results [1]

| Measure | Target | Result in the proof |
| :--- | :--- | :--- |
| Stock updates at peak | 3,000 a second | 3,400 a second |
| Reservation latency, local home | Under 50 ms | 21 ms at the 99th percentile |
| Reservation latency, remote home | Under 120 ms | 74 ms at the 99th percentile |
| Staleness of product page stock | Under 60 s | 41 s at the 95th percentile, end to end |
| Regional failover | Under 5 minutes | About 10 seconds in test; no committed reservation lost |

<a id="fig-home-regions"></a>

![Stores and warehouses of region A send stock changes to the leader in region A; those of region B to the leader in region B. Each leader writes its locations' reservations to the replicated table, which needs a majority of region A, region B and a witness in a third region. Product pages read available stock, at most 60 seconds stale. Online checkout reserves in the home region of the fulfilling location.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Stock with a home region per location

<a id="sec-consequences"></a>

## Consequences

- Good, because a lost region stops nothing and loses no committed reservation: leadership for its locations moves to the majority in seconds.
- Good, because each location has one leader, so no conflict needs merging.
- Neutral, because the witness in a third region adds a small cost and a third region to operate, for votes only.
- Neutral, because online orders fulfilled from a distant location pay about 50 ms more at checkout.
- Bad, because the distributed SQL service costs about **twice** the single-region database it replaces [1].
- Bad, because the work takes five months for a team of five, April to August 2027 [1] [2].
- Bad, because distributed SQL is a fifth engine. The platform team accepted it for stock only; orders stay on the relational engine [4].

<a id="sec-confirmation"></a>

## Confirmation

- A regional failover test each quarter, with online traffic, and one before Black Friday.
- Product page staleness is a monitored service level with an alert at 30 seconds.
- A nightly reconciliation compares reservations with store sales and warehouse movements per location [5].

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-ap"></a>

## Active-passive with faster failover

- Good, because nothing changes in the data model, and the team knows it.
- Bad, because faster still means minutes without writes, on any day the region fails [1].
- Bad, because the passive side has never carried a peak; its first real peak would be a failover.

<a id="sec-option-home"></a>

## Active-active with home regions per location

- Good, because writes stay correct with one writer per location, in either region.
- Bad, because an isolated region stops accepting reservations for its own locations' online orders until the majority takes over, which costs seconds of failed checkouts.

<a id="sec-option-merge"></a>

## Multi-writer with conflict merge

- Good, because there is no failover at all.
- Bad, because when both regions reserve the last item, the merge can only choose a loser after both customers were told yes [1].
- Bad, because a merge rule for stock is a business rule nobody wanted to own.

<a id="sec-more"></a>

# More Information

*Note added on 9 December 2027. The decision above stays accepted.*

On Black Friday, 26 November 2027, a network partition cut region B off from region A and the witness for **11 minutes**. Region B kept running, so it was not a regional outage. The isolated side stopped accepting reservations; leadership for its locations moved to the surviving majority in about **ten seconds**, and online sales continued with a short rise in latency [1]. After the network returned, locations were moved back for latency. Over the next hour, **187 online orders** were confirmed for items that were already out of stock in stores of region B [1].

During the isolation the tills in those stores had kept selling offline, as designed. When the connection returned, their buffered sales arrived after the online reservations made in region A. Each system had followed its rules. Together they oversold. The guarantee table above described reservations and replicas. It did not mention tills that sell without asking.

The takeover procedure now marks locations whose stores sell offline as **uncertain** while they are isolated. Online reservations for them keep a **safety stock of two units** per product until store sales are reconciled. The tills send a reconciliation marker when they reconnect, and the safety stock is lifted after it [1]. The guarantee reads: reservations are linearizable per location within its home region, and offline sales are reconciled with a stated buffer. Supply Chain approved the buffer as part of the data product's terms on 7 December 2027 [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.6: Worked Example — Stock across Two Regions*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
2. DocForge data architecture examples (2026). *Four stores and two regions for the order platform: illustrative assumptions (cases/order-platform-stores/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.3: Consistency Models and Consensus*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.3: Polyglot Persistence and Its Cost*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.4: Distributed Transactions and Sagas*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
