---
title: "Data Architecture: The Order Platform"
doc_type: data-architecture
subtitle: "One system of record, four derived copies and the guarantees between them"
organisation: "Quillmere Retail Group, order platform"
language: en
date: "2027-12-15"
diagram_style: classic
data:
  entities: "data/entities.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Data architect, order platform"
  reviewers:
    - "Lead of the data platform team"
    - "Head of customer service"
    - "Data protection officer"
  approvers:
    - "Head of digital commerce"
    - "Supply Chain, owner of available stock"
  history:
    - version: "1.0.0"
      date: "2026-07-02"
      author: "Data architect, order platform"
      changes: "Entities, owners, stores, copies and recovery before the cutover of 26 and 27 September 2026"
    - version: "1.1.0"
      date: "2027-05-12"
      author: "Data architect, order platform"
      changes: "Basket writes as item operations with a version check after the April complaints; stock in distributed SQL with home regions (decision record 0001); bulk lane for order events"
    - version: "2.0.0"
      date: "2027-12-15"
      author: "Data architect, order platform"
      changes: "After Black Friday 2027: consistency per read path, with read-your-writes after an order; replica lag as a service level; uncertain locations and safety stock; recovery tiers per store"
---

# Scope {#sec-scope}

This document describes the data of the order platform: orders, order lines and payment records, baskets, the events derived from both, the search index for customer service, and the stock reservations that checkout asks for [@ops-handbook-3-6] [@ops-handbook-10-6]. It is written for the teams that change these stores and for whoever must explain, after an incident, which copy said what.

The platform takes about **38,000 orders a day** and about **190,000 on Black Friday** [@ops-handbook-3-6]. The order database holds about **2.3 terabytes** [@ops-handbook-5-6]. Card numbers never reach the platform: the payment provider tokenizes them, and the payment record holds a token and an amount.

Out of scope: the available stock data product's event pipeline, which the stock case of this site describes, and the analytics built on the events in the lakehouse.

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Three business domains and one reference set share the platform's data. **Commerce** owns orders, baskets and what is derived from them. **Finance** owns the payment record. **Supply Chain** owns stock and its reservations. The **location register** says which region is home to each store and warehouse.

<!-- data-ownership -->

The data platform team runs the engines and never changes a value. Customer service owns the search index's purpose but not its content: when search and orders disagree, the order database is right.

# Conceptual Model {#sec-conceptual_model}

An **order** belongs to one customer account and has one or more **order lines**. Each line holds a copy of the product name and price at the time of the order, because the catalogue changes afterwards. A **payment record** belongs to one order. Each order line refers to one **stock reservation** at one location, which the stock service creates and the order records by its identifier. The **basket** exists before the order and ends with it.

```diagram
type: er-diagram
id: fig-order-model
title: "Orders, baskets and reservations"
alt: "A customer account has zero or more orders and zero or one current basket. An order has one or more order lines and one or more payment records. Each order line refers to exactly one stock reservation. A stock reservation belongs to one location, and each location has one home region."
entities:
  - {id: acct, name: customer_account, attributes: ["PK account_id", "pseudonymous analytics key"], at: [0, 0]}
  - {id: bsk, name: basket, attributes: ["PK account_id", "items (hash of sku to quantity)", "version", "last_activity, expires after 30 days"], at: [0, 1]}
  - {id: ord, name: order, attributes: ["PK order_id", "FK account_id", "placed_at", "status", "channel"], at: [1, 0]}
  - {id: line, name: order_line, attributes: ["PK order_id, line_no", "sku, name and price copied", "quantity", "FK reservation_id"], at: [1, 1]}
  - {id: pay, name: payment_record, attributes: ["PK payment_id", "FK order_id", "provider token", "amount, currency", "state"], at: [2, 0]}
  - {id: res, name: stock_reservation, attributes: ["PK reservation_id", "FK location_id", "sku, quantity", "state", "created_at"], at: [2, 1]}
  - {id: loc, name: location, attributes: ["PK location_id", "home_region", "sells_offline", "state: normal or uncertain"], at: [3, 1]}
relations:
  - {from: acct, to: ord, from_cardinality: one, to_cardinality: zero-or-many, label: places}
  - {from: acct, to: bsk, from_cardinality: one, to_cardinality: zero-or-one, label: holds}
  - {from: ord, to: line, from_cardinality: one, to_cardinality: one-or-many, label: contains}
  - {from: ord, to: pay, from_cardinality: one, to_cardinality: one-or-many, label: is paid by}
  - {from: line, to: res, from_cardinality: one, to_cardinality: one, label: reserves}
  - {from: loc, to: res, from_cardinality: one, to_cardinality: zero-or-many, label: holds}
```

## Volumes {#sec-volumes}

| Data set | Size or rate | Peak |
| :--- | :--- | :--- |
| Orders | About 38,000 a day | About 190,000 on Black Friday [@ops-handbook-3-6] |
| Order database | About 2.3 TB | 4,650 transactions a second, Black Friday 2027 [@ops-handbook-5-6] |
| Active baskets | Varies by season | About 1.26 million, Black Friday 2026 [@ops-handbook-6-6] |
| Stock updates | Varies by hour | About 3,000 a second [@ops-handbook-10-6] |
| Order search | Varies by hour | 200 queries a second [@ops-handbook-3-6] |

: Volumes [@ops-handbook-3-6] [@ops-handbook-5-6] {#tbl-volumes}

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

Every copy outside the order database and the stock tables is derived, and each one has a writer, an allowed lag and a way to rebuild it [@ops-handbook-6-5] [@ops-handbook-3-3].

| Copy | Derived from | Writer | Allowed lag | Rebuild |
| :--- | :--- | :--- | :--- | :--- |
| Order events | Order database log | Change data capture | 60 s | Replay from the log; seven days on the stream |
| Order search | Order events | Indexing job | 30 s, priority lane | Full reindex from the database, about 6 hours [@ops-assumptions] |
| Basket change events | Basket service | Basket service | 60 s | None needed: analytics accepts gaps of one second |
| Read replicas of orders | Order database | Database replication | 10 s alert; see the read paths | Recreated from a snapshot |
| Stock on product pages | Available stock data product's stream | Stream job, in both regions | 60 s | Recomputed from on-hand stock and open reservations |
| Tills' offline buffer | Store sales while a store is cut off | Tills | Unbounded while isolated; safety stock of two units | Reconciliation marker when the store reconnects |

: The register of copies [@ops-handbook-3-6] [@ops-handbook-5-6] [@ops-handbook-10-6] [@ops-assumptions] {#tbl-copies}

```diagram
type: dataflow
id: fig-order-flow
title: "From basket to search and events"
orientation: portrait
alt: "The customer changes the basket through the basket service, which keeps it in the key-value store and publishes each change. Checkout reads the basket, reserves stock in the home region of the location and writes the order. Change capture reads the order log and writes order events in two lanes. Indexing fills the search index from the priority lane first. Customer service reads search results and, for an order number, the order itself."
elements:
  - {id: cust, kind: external, label: "Customer", at: [0, 0]}
  - {id: bsk, kind: process, label: "1. Basket service", at: [0, 1]}
  - {id: kv, kind: store, label: "D1 Baskets", at: [0, 2]}
  - {id: chk, kind: process, label: "2. Checkout", at: [1, 1]}
  - {id: st, kind: store, label: "D2 Stock tables", at: [1, 0]}
  - {id: ord, kind: store, label: "D3 Order database", at: [1, 2]}
  - {id: cdc, kind: process, label: "3. Change capture", at: [2, 2]}
  - {id: ev, kind: store, label: "D4 Order events, two lanes", at: [2, 1]}
  - {id: idx, kind: process, label: "4. Indexing", at: [3, 2]}
  - {id: srch, kind: store, label: "D5 Order search", at: [3, 1]}
  - {id: cs, kind: external, label: "Customer service", at: [3, 0]}
relations:
  - {from: cust, to: bsk, label: "add, remove"}
  - {from: bsk, to: kv, label: "item operations"}
  - {from: kv, to: chk, label: "basket"}
  - {from: chk, to: st, label: "reserve"}
  - {from: chk, to: ord, label: "order"}
  - {from: ord, to: cdc, label: "log"}
  - {from: cdc, to: ev, label: "events"}
  - {from: ev, to: idx, label: "priority first"}
  - {from: idx, to: srch, label: "documents"}
  - {from: srch, to: cs, label: "results"}
```

## Two lanes for order events {#sec-lanes}

On Black Friday 2026 a campaign updated 2.1 million old orders, and search fell 14 minutes behind because the updates queued ahead of new orders [@ops-handbook-3-6]. Order events now travel in two lanes. New and changed orders use the **priority lane**. Bulk updates use the **slow lane**, with a rate limit of its own. A bulk change to orders needs a ticket that names the lane, and the search lag alert fires at two minutes [@ops-handbook-3-6].

## Read paths and their guarantees {#sec-read-paths}

Version 1 stated one guarantee per store. Black Friday 2027 showed that a screen reads a store through a path, and the path decides what the reader sees. At 11:40 that day, customers who had just placed an order did not find it under "My orders", because the history screen read replicas that lagged by up to **40 seconds**. Some placed the order again: about **1,650 duplicates** before 13:00 [@ops-handbook-5-6].

| Read path | Reads | Guarantee | Since |
| :--- | :--- | :--- | :--- |
| Checkout and payment | Primary | Linearizable | Go-live |
| "My orders" within 60 s after an order | Primary, by a marker in the session | Read-your-writes | 2 December 2027 [@ops-assumptions] |
| "My orders" otherwise; order history | Read replica | At most 10 s behind, alert at 10 s | 2 December 2027 |
| Customer service by order number | Primary | Linearizable | Go-live |
| Customer service by name or postcode | Search index | At most 30 s behind, alert at two minutes | December 2026 |
| Stock on product pages | Available stock data product, in the reader's region | At most 60 s stale | August 2027 |

: Guarantees per read path [@ops-handbook-5-6] [@ops-handbook-10-3] [@ops-assumptions] {#tbl-read-paths}

Checkout also asks the customer before accepting an order identical to one placed in the last two minutes [@ops-handbook-5-6]. Every query sent to a replica now states how much staleness it tolerates, and a query that tolerates none cannot be routed there.

# Master and Reference Data {#sec-master_and_reference_data}

Products and prices come from the product information system; the order line copies name and price, because an order records what the customer saw. Customer accounts come from the customer data product; the platform keeps the account identifier and a pseudonymous key for analytics. The **location register** belongs to Supply Chain and holds each location's home region, whether its stores sell offline, and its state. A location's state is **normal** or **uncertain**; uncertain applies while a location that sells offline is cut off from its home region (@sec-stock).

# Data Quality {#sec-data_quality}

| Check | Measure | Threshold | Action |
| :--- | :--- | :--- | :--- |
| Orders against search | Count per hour, order database and index | Equal after 30 s | Alert; reindex the hour |
| Orders against events | Last log position against last event | Under 60 s | Alert to the platform team |
| Duplicate orders | Identical orders of one account within two minutes | Customer confirms | Question at checkout |
| Reservations against sales | Per location, nightly | Zero unexplained differences | Supply Chain reviews the list |
| Basket conflicts | Writes rejected by the version check | Under 0.1 % of writes [@ops-assumptions] | Alert to the basket team |

: Quality checks [@ops-handbook-10-4] [@ops-assumptions] {#tbl-quality}

# Metadata {#sec-metadata}

Each store is in the data platform's inventory with owner, engine and version, recovery tier and the last restore test. The register of copies above is kept in the catalog, with lineage from the order log to each derived copy. The access pattern catalogue holds 19 patterns, each with its store, peak rate, latency target and, since April 2027, the number of concurrent writers per item and the merge rule [@ops-handbook-3-6] [@ops-handbook-6-6].

## Concurrent writers {#sec-writers}

In April 2027 customers reported baskets that contained items they had removed. The app read a basket, removed an item and wrote the whole basket back. The web shop, open in another tab, had read the same basket a moment earlier, added a different item and written it back. The second write restored the removed item [@ops-handbook-6-6]. Basket writes are now operations on a hash of items: adding and removing are separate atomic commands. A write that still replaces the whole basket carries a version, and the store rejects it if the version has changed. Complaints stopped within a week [@ops-handbook-6-6].

# Security and Classification {#sec-security_and_classification}

The platform uses the four classes of the data policy that the data governance office published in June 2027: Public, Internal, Confidential and Restricted. Orders, payments, baskets and their events are **Confidential**, because they name or identify a customer. Stock is **Internal**. Nothing on the platform is Restricted: card data stays with the payment provider. All stores encrypt at rest with keys the platform manages, and all connections use TLS. Search documents hold name, postcode, order number and status, and no address lines beyond the postcode.

# Retention and Lifecycle {#sec-retention_and_lifecycle}

Baskets expire 30 days after the last activity, with persistence on and no eviction, so memory pressure can never delete a basket [@ops-handbook-6-6]. Events stay seven days on the stream, long enough to rebuild search from a stoppage. Order personal data is kept two years after the account closes, and accounting fields for the statutory period with the identity minimized, as agreed with the data protection officer until the governance office's retention schedule replaces the rule.

| Store | Recovery tier | RPO | RTO | How |
| :--- | :--- | :--- | :--- | :--- |
| Order database, loss of a zone | 1 | Zero | 2 to 4 minutes, automatic | Synchronous standby in a second zone |
| Order database, loss of the region | 1 | 5 minutes | 4 hours, the tolerance; failover tested at 1 hour 50 minutes in August 2027 | Asynchronous replica in the other region |
| Order database, corruption | 1 | 5 minutes | 1 hour by point-in-time restore | Continuous log archive |
| Stock tables | 1 | Zero, majority writes across two regions and a witness | Seconds, automatic | Consensus replicas with a witness in a third region |
| Baskets | 3 | 1 second | 10 minutes | Append-only persistence, replicas in two zones |
| Order search | 3 | Rebuilt | About 6 hours | Reindex from the order database |

: Recovery per store; tiers proposed by the platform team [@ops-handbook-6-6] [@ops-handbook-10-6] [@ops-assumptions] {#tbl-recovery}

The five-minute objective for online sales in @sec-stock is the stock service's, and the stock tables meet it. The order database does not: losing its whole region stops new orders for up to four hours, with up to five minutes of orders to recover from the payment provider's records. The head of digital commerce accepted that risk in writing on 2 December 2027, against the cost of synchronous writes across regions on every order; it is reviewed before each Black Friday [@ops-handbook-18-6] [@ops-assumptions].

## Stock when a region is cut off {#sec-stock}

On Black Friday 2027 a network partition cut region B off for **11 minutes**, short of a regional outage; leadership for its locations moved to the majority in about ten seconds and online sales continued. After the network returned, **187 online orders** were confirmed for items that offline tills in region B had already sold [@ops-handbook-10-6]. Version 1 of the register of copies had no row for the tills' buffer, because nobody had seen it as a copy. It is one: a copy of stock changes, held in the store, with an unbounded lag while the store is cut off. @tbl-copies now lists it.

While a location that sells offline is cut off, it is **uncertain**. Online reservations for it keep a safety stock of two units per product. The tills send a reconciliation marker when they reconnect; the location returns to normal and the safety stock is lifted [@ops-handbook-10-6].

# Integration and Interoperability {#sec-integration_and_interoperability}

Order events and basket change events are published with a schema in the registry and versioned; consumers read the stream, never the database. Checkout calls the stock service's reservation interface with a key that makes a retry safe. The order, the reservation and the payment form a saga: if payment fails, the reservation is released and the order cancelled [@ops-handbook-10-4]. Analytics reads events into the lakehouse; no consumer outside the platform reads the order database or its replicas.
