# Four stores and two regions for the order platform

This is the brief the data architect of the order platform works from. Facts marked *(handbook 3.6)*
or similar come from the section of the *Data Architecture Handbook* named in brackets; figures marked
*(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells through about 180 own stores, the 40 stores of the acquired Vantmoor
chain, 62 franchise stores, a web shop, a mobile app and a marketplace. Online orders average about
38,000 a day and reach about 190,000 on Black Friday *(handbook 3.6)*. The ordering system that takes
them runs on one commercial relational database, shared with three other systems *(handbook 3.6)*,
in the owned data centre that the retailer is leaving. Order and stock move to the cloud with the
first slice of the ERP programme, on 26 and 27 September 2026, as the enterprise architecture cases
tell *(assumed)*. This case follows the
architecture of the new order platform's data, from the choice of stores in March 2026 to the second
Black Friday on 26 November 2027.

## 2. Business context and drivers

- **A fixed date.** The new platform must be live for the cutover of 26 and 27 September 2026, nine
  weeks before Black Friday *(assumed)*.
- **Peaks five times the average.** About 190,000 orders on Black Friday against 38,000 on an average
  day; about 3,100 transactions a second at the order database in the first year, reads included,
  against a database that starts at about 2 terabytes *(handbook 3.6)*.
- **Many demands on one store.** Customer service searches orders by name and postcode, marketing
  wants every basket change, the web shop wants checkout under 80 milliseconds *(handbook 3.6)*.
- **Stock in two regions.** Available stock is the first enterprise data product, with a freshness of
  60 seconds from a store sale. After the move to the cloud, the switch of the active-passive stock
  service stopped online sales for 50 minutes in the regional failover test of February 2027
  *(handbook 10.6; test and date assumed)*.

## 3. Current state

| Area | March 2026 |
| --- | --- |
| Ordering system | One commercial relational database shared with three systems *(handbook 3.6)* |
| Supported engines | One open-source relational engine, one key-value cache, one search engine, one streaming platform *(handbook 3.6)* |
| Stock service | On-premises until the cutover; active-passive across two cloud regions after it *(handbook 10.6; timing assumed)* |
| Inventory of stores | 310 database instances on nine engine families; the 37 found without an owner were given to domains *(handbook 1.6)* |
| Platform team | Fourteen people, who run the supported engines *(assumed)* |

## 4. The problem

*Which stores should hold orders, baskets, order search and stock, so that the platform takes five
times its average load on one day of the year, and what does each copy promise to the screens that
read it?* The question is not which database is fastest. It is how many engines the platform team can
run well, and what each derived copy may get wrong, for how long.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Take the peak | Order transactions a second at the 99th percentile under 80 ms | 3,100 in the first year *(handbook 3.6)* |
| Keep baskets fast | Basket reads and writes at peak, 99th percentile | 12,000 a second, under 10 ms *(handbook 3.6)* |
| Find orders | Order search at peak, 99th percentile; lag behind the order database | 200 a second under 300 ms; at most 30 s *(handbook 3.6)* |
| Keep stock correct | Reservations per product and location; staleness of product page stock | Correct; under 60 s *(handbook 10.6)* |
| Survive a region | Online sales during a regional failure of the stock service | Continue; failover under 5 minutes *(handbook 10.6)*. The order database's regional RTO of 4 hours, the tolerance of online ordering, is an accepted risk *(handbook 18.6)* |
| Stay within the platform | New engine families introduced | None without a decision record *(handbook 3.3)* |

## 6. Scope

**In scope:** the stores of orders, payments, baskets, order search, order events and stock
reservations; their owners, consistency, lag, recovery and peak capacity.

**Out of scope:** the payment provider (card data is tokenized there and never reaches the
platform); the available stock data product's event pipeline, which the stock case of this site
treats; analytics in the lakehouse.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of digital commerce | A platform ready for the September cutover | Sponsor; signs objectives (A) |
| Data architect, order platform | Few engines, stated guarantees | Authors the documents (R) |
| Lead of the data platform team | Engines the team can operate | Approves engines and runbooks (A for engines) |
| Head of customer service | Orders visible to agents at once | Consulted on search and history (C) |
| Supply Chain, owner of available stock | No oversell, freshness 60 s | Approves the stock guarantee (A for stock) |
| Head of marketing | Basket changes and campaigns | Consulted on events and bulk updates (C) |
| Finance partner | Cost of each engine | Checks the costs (C) |

## 8. Requirements

1. Choose the stores from access patterns and qualities, with proof at peak volume.
2. Decide how stock reservations survive the loss of a region.
3. Describe the data, its owners, copies, lag, consistency and recovery.
4. State the peak qualities as scenarios that a test can decide, and keep them current after each peak.

## 9. Constraints

- Prefer the four supported engines; a new family needs a decision record *(handbook 3.3)*.
- No change to application code beyond configuration in the four months before the second peak
  *(handbook 5.6)*.
- Reservations must be correct per product and location *(handbook 10.6)*.

## 10. Assumptions and open questions

The calendar, the scores of the evaluation, the costs per engine, the entity owners and the scenario
targets that the handbook does not give are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architect

1. A **technology evaluation** of the stores.
2. A **decision record** for stock across two regions.
3. A **data architecture** of the order platform.
4. A set of **quality scenarios** for the peak.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology evaluation | Requirement 1 |
| Decision record 0001 | Requirement 2 |
| Data architecture | Requirement 3 |
| Quality scenarios | Requirement 4 |

## Trade-offs accepted

- Four stores mean three propagation paths to watch and rebuild. One relational engine for everything
  would have been simpler to run and would have put basket and search load on the order database
  *(handbook 3.6)*.
- The larger order database and its replicas cost about 60 % more *(handbook 5.6)*. Distributed SQL
  would have scaled further and brought a new engine four months before a peak.
- Stock in distributed SQL with home regions costs about twice the single-region database
  *(handbook 10.6)*. Online orders for a location in the other region pay about 50 ms more.
- A safety stock of two units per product while a region's stores are uncertain refuses some sales
  that would have been possible *(handbook 10.6)*.

## What happened

- **The proof passed and the first peak still surprised.** On Black Friday 2026 the search engine
  fell 14 minutes behind from mid-morning. Nothing was broken. A marketing campaign had updated
  2.1 million old orders, and the updates queued ahead of new ones *(handbook 3.6)*.
- **The first peak left no room for the second.** The order database reached the proof's 3,100
  transactions a second at 70 % processor use on that day; the forecast for the next peak was 4,800
  *(handbook 5.6)*.
- **The store did what it was told.** In April 2027 customers found removed items back in their
  baskets: two tabs overwrote the whole basket within milliseconds *(handbook 6.6; month assumed)*.
- **Replicas served the second peak and confused it.** At 11:40 on Black Friday 2027, orders just
  placed were missing from "My orders" because replicas lagged by up to 40 seconds. About 1,650
  duplicate orders were placed before 13:00 *(handbook 5.6)*.
- **Each system followed its rules; together they oversold.** On the same day a network partition cut
  region B off for 11 minutes; it was not a regional outage, and online sales continued. After it returned, 187 orders were confirmed for items
  that offline tills had already sold *(handbook 10.6)*.

Each time the documents had stated a guarantee for one store. The failures came where two of them met.

## Provenance

The facts come from Sections 1.6, 3.1, 3.3, 3.5, 3.6, 5.6, 6.5, 6.6, 10.3, 10.4 and 10.6
of the *Data Architecture Handbook*. The 37 unowned instances are those of the estate map in Section
1.6. The cutover of order and stock to the cloud on 26 and 27 September 2026 is the first slice of the
ERP programme in the enterprise architecture cases, and available stock is the data product of their
stock visibility case.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [One view of stock, from strategy to code](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/stock-visibility/index.html)
- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Software architecture cases*: [The annual sale](https://cesarcastrocuba.github.io/docforge-software-architecture/site/annual-sale/index.html)
- *Solutions architecture cases*: [Multi-region SaaS resilience](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/multi-region-saas/index.html)
- *Data engineering cases*: [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
- *Cloud and network architecture cases*: [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html)
- *Cloud and network architecture cases*: [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html)

## Documents

- [Stock Reservations Are Written in the Home Region of Each Location](adr/0001-stock-home-regions/draft.md)
- [Data Architecture: The Order Platform](data-architecture/draft.md)
- [Quality Scenarios: The Order Platform at Peak](quality-scenarios/draft.md)
- [Technology Evaluation: Stores for the New Order Platform](tech-eval/draft.md)

Source: [Data Architecture Handbook](https://cesarcastrocuba.github.io/handbook-data-architecture/manuscript/chapters/ch03-choosing-data-stores.html), section 3.6, 5.6, 6.6, 10.6.
