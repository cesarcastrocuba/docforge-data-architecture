# Data Architecture: The Order Platform

*One system of record, four derived copies and the guarantees between them*

2027-12-15
<a id="sec-scope"></a>

# Scope

This document describes the data of the order platform: orders, order lines and payment records, baskets, the events derived from both, the search index for customer service, and the stock reservations that checkout asks for [1] [2]. It is written for the teams that change these stores and for whoever must explain, after an incident, which copy said what.

The platform takes about **38,000 orders a day** and about **190,000 on Black Friday** [1]. The order database holds about **2.3 terabytes** [3]. Card numbers never reach the platform: the payment provider tokenizes them, and the payment record holds a token and an amount.

Out of scope: the available stock data product's event pipeline, which the stock case of this site describes, and the analytics built on the events in the lakehouse.

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Three business domains and one reference set share the platform's data. **Commerce** owns orders, baskets and what is derived from them. **Finance** owns the payment record. **Supply Chain** owns stock and its reservations. The **location register** says which region is home to each store and warehouse.

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Commerce | 6 | Head of customer service, Head of digital commerce | Basket service team, Data architect, order platform, Data platform team |
| Finance | 1 | Finance partner | Data architect, order platform |
| Reference | 1 | Supply Chain, owner of available stock | Stock service team |
| Supply Chain | 2 | Supply Chain, owner of available stock | Stock service team |
| **Total** | **10** |  |  |

The data platform team runs the engines and never changes a value. Customer service owns the search index's purpose but not its content: when search and orders disagree, the order database is right.

<a id="sec-conceptual_model"></a>

# Conceptual Model

An **order** belongs to one customer account and has one or more **order lines**. Each line holds a copy of the product name and price at the time of the order, because the catalogue changes afterwards. A **payment record** belongs to one order. Each order line refers to one **stock reservation** at one location, which the stock service creates and the order records by its identifier. The **basket** exists before the order and ends with it.

<a id="fig-order-model"></a>

![A customer account has zero or more orders and zero or one current basket. An order has one or more order lines and one or more payment records. Each order line refers to exactly one stock reservation. A stock reservation belongs to one location, and each location has one home region.](draft_files/diagram-1.svg)

Figure 1. Entity-relationship diagram: Orders, baskets and reservations

<a id="sec-volumes"></a>

## Volumes

<a id="tbl-volumes"></a>**Table 2.** Volumes [1] [3]

| Data set | Size or rate | Peak |
| :--- | :--- | :--- |
| Orders | About 38,000 a day | About 190,000 on Black Friday [1] |
| Order database | About 2.3 TB | 4,650 transactions a second, Black Friday 2027 [3] |
| Active baskets | Varies by season | About 1.26 million, Black Friday 2026 [4] |
| Stock updates | Varies by hour | About 3,000 a second [2] |
| Order search | Varies by hour | 200 queries a second [1] |

<a id="tbl-data-catalog"></a>**Table 3.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Basket | Commerce | Head of digital commerce | Basket service team |
| Basket change event | Commerce | Head of digital commerce | Data platform team |
| Location home region | Reference | Supply Chain, owner of available stock | Stock service team |
| Order | Commerce | Head of digital commerce | Data architect, order platform |
| Order event | Commerce | Head of digital commerce | Data platform team |
| Order line | Commerce | Head of digital commerce | Data architect, order platform |
| Order search document | Commerce | Head of customer service | Data platform team |
| Payment record | Finance | Finance partner | Data architect, order platform |
| Stock position | Supply Chain | Supply Chain, owner of available stock | Stock service team |
| Stock reservation | Supply Chain | Supply Chain, owner of available stock | Stock service team |

<a id="tbl-data-classification"></a>**Table 4.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Basket | Confidential | Basket store (key-value) | 30 days after last activity | Completeness, Timeliness |
| Basket change event | Confidential | Event stream (derived) | Seven days on the stream; analytics copy by the lakehouse rules | Completeness, Timeliness |
| Location home region | Internal | Location register | While the location trades | Validity, Consistency |
| Order | Confidential | Order database (relational) | Personal fields two years after account closure; accounting fields for the statutory period | Accuracy, Completeness, Uniqueness |
| Order event | Confidential | Event stream (derived from the order log) | Seven days on the stream | Completeness, Timeliness |
| Order line | Internal | Order database (relational) | As the order | Accuracy, Completeness |
| Order search document | Confidential | Search index (derived) | Rebuilt from the order database at any time | Timeliness, Consistency |
| Payment record | Confidential | Order database (relational) | Statutory period; token and amount only | Accuracy, Consistency |
| Stock position | Internal | Stock tables (distributed SQL) | Current value; history in the lakehouse | Accuracy, Timeliness |
| Stock reservation | Internal | Stock tables (distributed SQL) | Until fulfilled or released; then 90 days | Accuracy, Uniqueness |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

Every copy outside the order database and the stock tables is derived, and each one has a writer, an allowed lag and a way to rebuild it [5] [6].

<a id="tbl-copies"></a>**Table 5.** The register of copies [1] [3] [2] [7]

| Copy | Derived from | Writer | Allowed lag | Rebuild |
| :--- | :--- | :--- | :--- | :--- |
| Order events | Order database log | Change data capture | 60 s | Replay from the log; seven days on the stream |
| Order search | Order events | Indexing job | 30 s, priority lane | Full reindex from the database, about 6 hours [7] |
| Basket change events | Basket service | Basket service | 60 s | None needed: analytics accepts gaps of one second |
| Read replicas of orders | Order database | Database replication | 10 s alert; see the read paths | Recreated from a snapshot |
| Stock on product pages | Available stock data product's stream | Stream job, in both regions | 60 s | Recomputed from on-hand stock and open reservations |
| Tills' offline buffer | Store sales while a store is cut off | Tills | Unbounded while isolated; safety stock of two units | Reconciliation marker when the store reconnects |

<a id="fig-order-flow"></a>

![The customer changes the basket through the basket service, which keeps it in the key-value store and publishes each change. Checkout reads the basket, reserves stock in the home region of the location and writes the order. Change capture reads the order log and writes order events in two lanes. Indexing fills the search index from the priority lane first. Customer service reads search results and, for an order number, the order itself.](draft_files/diagram-2.svg)

Figure 2. Data flow diagram: From basket to search and events

<a id="sec-lanes"></a>

## Two lanes for order events

On Black Friday 2026 a campaign updated 2.1 million old orders, and search fell 14 minutes behind because the updates queued ahead of new orders [1]. Order events now travel in two lanes. New and changed orders use the **priority lane**. Bulk updates use the **slow lane**, with a rate limit of its own. A bulk change to orders needs a ticket that names the lane, and the search lag alert fires at two minutes [1].

<a id="sec-read-paths"></a>

## Read paths and their guarantees

Version 1 stated one guarantee per store. Black Friday 2027 showed that a screen reads a store through a path, and the path decides what the reader sees. At 11:40 that day, customers who had just placed an order did not find it under "My orders", because the history screen read replicas that lagged by up to **40 seconds**. Some placed the order again: about **1,650 duplicates** before 13:00 [3].

<a id="tbl-read-paths"></a>**Table 6.** Guarantees per read path [3] [8] [7]

| Read path | Reads | Guarantee | Since |
| :--- | :--- | :--- | :--- |
| Checkout and payment | Primary | Linearizable | Go-live |
| "My orders" within 60 s after an order | Primary, by a marker in the session | Read-your-writes | 2 December 2027 [7] |
| "My orders" otherwise; order history | Read replica | At most 10 s behind, alert at 10 s | 2 December 2027 |
| Customer service by order number | Primary | Linearizable | Go-live |
| Customer service by name or postcode | Search index | At most 30 s behind, alert at two minutes | December 2026 |
| Stock on product pages | Available stock data product, in the reader's region | At most 60 s stale | August 2027 |

Checkout also asks the customer before accepting an order identical to one placed in the last two minutes [3]. Every query sent to a replica now states how much staleness it tolerates, and a query that tolerates none cannot be routed there.

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

Products and prices come from the product information system; the order line copies name and price, because an order records what the customer saw. Customer accounts come from the customer data product; the platform keeps the account identifier and a pseudonymous key for analytics. The **location register** belongs to Supply Chain and holds each location's home region, whether its stores sell offline, and its state. A location's state is **normal** or **uncertain**; uncertain applies while a location that sells offline is cut off from its home region ([Stock when a region is cut off](#sec-stock)).

<a id="sec-data_quality"></a>

# Data Quality

<a id="tbl-quality"></a>**Table 7.** Quality checks [9] [7]

| Check | Measure | Threshold | Action |
| :--- | :--- | :--- | :--- |
| Orders against search | Count per hour, order database and index | Equal after 30 s | Alert; reindex the hour |
| Orders against events | Last log position against last event | Under 60 s | Alert to the platform team |
| Duplicate orders | Identical orders of one account within two minutes | Customer confirms | Question at checkout |
| Reservations against sales | Per location, nightly | Zero unexplained differences | Supply Chain reviews the list |
| Basket conflicts | Writes rejected by the version check | Under 0.1 % of writes [7] | Alert to the basket team |

<a id="sec-metadata"></a>

# Metadata

Each store is in the data platform's inventory with owner, engine and version, recovery tier and the last restore test. The register of copies above is kept in the catalog, with lineage from the order log to each derived copy. The access pattern catalogue holds 19 patterns, each with its store, peak rate, latency target and, since April 2027, the number of concurrent writers per item and the merge rule [1] [4].

<a id="sec-writers"></a>

## Concurrent writers

In April 2027 customers reported baskets that contained items they had removed. The app read a basket, removed an item and wrote the whole basket back. The web shop, open in another tab, had read the same basket a moment earlier, added a different item and written it back. The second write restored the removed item [4]. Basket writes are now operations on a hash of items: adding and removing are separate atomic commands. A write that still replaces the whole basket carries a version, and the store rejects it if the version has changed. Complaints stopped within a week [4].

<a id="sec-security_and_classification"></a>

# Security and Classification

The platform uses the four classes of the data policy that the data governance office published in June 2027: Public, Internal, Confidential and Restricted. Orders, payments, baskets and their events are **Confidential**, because they name or identify a customer. Stock is **Internal**. Nothing on the platform is Restricted: card data stays with the payment provider. All stores encrypt at rest with keys the platform manages, and all connections use TLS. Search documents hold name, postcode, order number and status, and no address lines beyond the postcode.

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

Baskets expire 30 days after the last activity, with persistence on and no eviction, so memory pressure can never delete a basket [4]. Events stay seven days on the stream, long enough to rebuild search from a stoppage. Order personal data is kept two years after the account closes, and accounting fields for the statutory period with the identity minimized, as agreed with the data protection officer until the governance office's retention schedule replaces the rule.

<a id="tbl-recovery"></a>**Table 8.** Recovery per store; tiers proposed by the platform team [4] [2] [7]

| Store | Recovery tier | RPO | RTO | How |
| :--- | :--- | :--- | :--- | :--- |
| Order database, loss of a zone | 1 | Zero | 2 to 4 minutes, automatic | Synchronous standby in a second zone |
| Order database, loss of the region | 1 | 5 minutes | 4 hours, the tolerance; failover tested at 1 hour 50 minutes in August 2027 | Asynchronous replica in the other region |
| Order database, corruption | 1 | 5 minutes | 1 hour by point-in-time restore | Continuous log archive |
| Stock tables | 1 | Zero, majority writes across two regions and a witness | Seconds, automatic | Consensus replicas with a witness in a third region |
| Baskets | 3 | 1 second | 10 minutes | Append-only persistence, replicas in two zones |
| Order search | 3 | Rebuilt | About 6 hours | Reindex from the order database |

The five-minute objective for online sales in [Stock when a region is cut off](#sec-stock) is the stock service's, and the stock tables meet it. The order database does not: losing its whole region stops new orders for up to four hours, with up to five minutes of orders to recover from the payment provider's records. The head of digital commerce accepted that risk in writing on 2 December 2027, against the cost of synchronous writes across regions on every order; it is reviewed before each Black Friday [10] [7].

<a id="sec-stock"></a>

## Stock when a region is cut off

On Black Friday 2027 a network partition cut region B off for **11 minutes**, short of a regional outage; leadership for its locations moved to the majority in about ten seconds and online sales continued. After the network returned, **187 online orders** were confirmed for items that offline tills in region B had already sold [2]. Version 1 of the register of copies had no row for the tills' buffer, because nobody had seen it as a copy. It is one: a copy of stock changes, held in the store, with an unbounded lag while the store is cut off. [Table 5](#tbl-copies) now lists it.

While a location that sells offline is cut off, it is **uncertain**. Online reservations for it keep a safety stock of two units per product. The tills send a reconciliation marker when they reconnect; the location returns to normal and the safety stock is lifted [2].

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

Order events and basket change events are published with a schema in the registry and versioned; consumers read the stream, never the database. Checkout calls the stock service's reservation interface with a key that makes a retry safe. The order, the reservation and the payment form a saga: if payment fails, the reservation is released and the order cancelled [9]. Analytics reads events into the lakehouse; no consumer outside the platform reads the order database or its replicas.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.6: Worked Example — Choosing Stores for the New Order Platform*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.6: Worked Example — Stock across Two Regions*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 5.6: Worked Example — Scaling the Order Database*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch05-relational-and-distributed-sql-databases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 6.6: Worked Example — A Shopping Basket in Three Stores*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch06-key-value-document-and-wide-column-stores.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 6.5: Tunable Consistency*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch06-key-value-document-and-wide-column-stores.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 3.3: Polyglot Persistence and Its Cost*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch03-choosing-data-stores.qmd
7. DocForge data architecture examples (2026). *Four stores and two regions for the order platform: illustrative assumptions (cases/order-platform-stores/assumptions.yaml)*.
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.3: Consistency Models and Consensus*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 10.4: Distributed Transactions and Sagas*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch10-distributed-data-systems.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 18.6: Worked Example — Recovering from Encrypted Storage*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch18-backup-restore-disaster-recovery.qmd
