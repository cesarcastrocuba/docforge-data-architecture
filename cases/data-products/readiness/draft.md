---
title: "Production Readiness Review: The First Three Data Products"
subtitle: "Online orders, net sales and gross margin, each reviewed against the reference architecture before others depend on them"
doc_type: "readiness"
service: "Data products online orders (Commerce), net sales and gross margin (Finance) on the lakehouse"
review_date: "2028-09-21"
launch_date: "2028-10-02"
decision: "go-with-conditions"
reviewers:
  - "Lead data architect"
  - "Lead of the data platform team"
  - "Data governance office"
  - "Product owner for data, Commerce"
  - "Product owner for data, Finance"
  - "Finance controlling, as first consumer"
language: "en"
date: "2028-09-21"
diagram_style: classic
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Lead data architect"
  reviewers:
    - "Lead of the data platform team"
  approvers:
    - "Chief data officer"
  history:
    - version: "1.0.0"
      date: "2028-09-21"
      author: "Lead data architect"
      changes: "Review of the first three products for go-live on 2 October 2028"
    - version: "1.1.0"
      date: "2029-05-25"
      author: "Lead data architect"
      changes: "Note on what the review did not see: RE-02 in March 2029 and OE-03 in April 2029"
---

# Summary and Decision {#sec-summary_and_decision}

**Go, with conditions, for the three products on Monday, 2 October 2028.** Online orders, owned by Commerce, and net sales and gross margin, owned by Finance, are the first of the twelve products approved on 4 April 2028 to go live [@dp-handbook-15-6] [@dp-assumptions]. Each has an owner, a contract that its pipeline checks, an output port and its health in the catalog, as version 1.0 of the reference architecture asks.

Four items are partial. The finance month-end reports still read the old tables; gross margin's month-end run is ten minutes over its window; three finance extracts stay until those reports move; and the freshness of the store sales data is watched for the table as a whole, not for each of its two sources. None blocks a product that only reports. Each has an owner and a date.

<!-- standards -->

# Scope and Service Description {#sec-scope_and_service}

| | |
| :--- | :--- |
| **Products** | Online orders (Commerce); net sales and gross margin (Finance) [@dp-handbook-15-6] |
| **Output ports** | One lakehouse table each; online orders updated within one hour, the two finance products by 06:00 daily |
| **Inputs** | The order platform's change feed; the store sales tables, fed by the tills' sales feed for 180 stores and by hourly files for the 40 acquired stores [@dp-handbook-22-6]; the ledger |
| **First consumers** | Eleven: finance controlling, the Commerce dashboards, the online trading team and eight analysts' reports [@dp-assumptions] |
| **Not part of this review** | Available stock, live since 2025; the other nine products; replenishment, which reads the store sales tables directly |

: The three products {#tbl-service}

@fig-inputs shows what the products read. Net sales reads web orders, store sales and the returns booked in the ledger; gross margin reads net sales through its port.

```diagram
type: dataflow
id: fig-inputs
orientation: portrait
title: "What the first three products read"
alt: "The order platform's change feed goes to the online orders product. Tills of 180 stores and hourly files from the 40 acquired stores go into the store sales tables. The net sales product reads online orders, the store sales tables and returns from the ledger. The gross margin product reads net sales and the ledger. Consumers read the three output ports."
elements:
  - {id: orders, kind: external, label: "Order platform", at: [0, 0]}
  - {id: tills, kind: external, label: "Tills, 180 stores", at: [0, 1]}
  - {id: files, kind: external, label: "40 acquired stores", at: [0, 2]}
  - {id: online, kind: process, label: "Online orders", at: [1, 0]}
  - {id: sales, kind: store, label: "Store sales tables", at: [1, 2]}
  - {id: net, kind: process, label: "Net sales", at: [2, 1]}
  - {id: ledger, kind: external, label: "Ledger", at: [2, 2]}
  - {id: margin, kind: process, label: "Gross margin", at: [3, 1]}
  - {id: users, kind: external, label: "Consumers", at: [3, 0]}
relations:
  - {from: orders, to: online, label: "Change feed"}
  - {from: files, to: sales, label: "Hourly files"}
  - {from: tills, to: sales, label: "Sales feed"}
  - {from: online, to: net, label: "Web orders"}
  - {from: sales, to: net, label: "Store sales"}
  - {from: net, to: margin, label: "Output port"}
  - {from: ledger, to: net, label: "Returns"}
  - {from: ledger, to: margin, label: "Costs"}
  - {from: online, to: users, label: "Output port"}
  - {from: margin, to: users, label: "Output port"}
```

# Review Method {#sec-review_method}

The panel met on 19 and 21 September. It read the three contracts, the catalog pages and three weeks of load history, and asked for a past month of net sales to be recomputed. The six pillars of the Well-Architected Framework give the order of the checklist. Each question maps to a conformance criterion of the reference architecture 1.0 or to a need of the first consumers.

The panel reviewed each product against its own contract. It did not compare two products' computations of the same measure, and it did not trace each product's freshness back to every source. The note at the end says what this cost.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

**Operational excellence** rests on contracts that fail a build. On 12 September a test change that removed a field from online orders failed its pipeline before it reached the port. The panel checked that the measure *net sales*, which appears in two products, had one name in both and a term in the glossary (OE-03). It recorded the item as met.

**Reliability** passes on the evidence of one recomputation: August 2028 of net sales in 40 minutes, with equal results. The catalog shows the freshness of each output port. RE-02 is partial: the store sales tables, which net sales reads, are watched for freshness and row count as a whole. The 40 acquired stores' hourly files come through the acquired chain's own transfer, and a gap in them would not change the total much. The panel accepted the item for a product that reports, with observability on more tables in the second year [@dp-handbook-22-6].

**Security** needs no condition. All three products are internal and hold no personal fields; consumers can read the output ports only.

**Performance** is close. Gross margin's month-end run took 2 hours 10 minutes in August against a window of two hours; partitioning by month is due before the October close.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

The panel attaches three conditions and accepts one item:

1. **PE-02, month-end.** Gross margin partitioned by month before the October month-end close, which starts on 1 November 2028. Until then, finance controlling runs month-end from the old tables, as today.
2. **OE-04 and CO-02, old reports and extracts.** The finance month-end reports move to the products by 31 December 2028; the last three extracts retire by 31 January 2029.
3. **RE-04, consumers that act.** Before any consumer places orders, sets prices or pays on these products, its owner shows the panel what it does when a product is late.
4. **RE-02, accepted.** Freshness per source is not required for go-live. It is reviewed at the second-year plan, by 30 June 2029.

# Go/No-Go Rule and Rollback {#sec-rule}

**What blocks.** An item with high risk and the status "not met" is a no-go for the product it concerns. A partial item needs an owner, a date and a condition that says what consumers do until it is closed. An item marked "n/a" needs a reason the panel accepts.

**Rollback.** Each product can be withdrawn by revoking the grants on its output port; the platform team does it in minutes. The old tables and the finance extracts stay in place until 31 January 2029, so every consumer of the three products can go back to what it read before. Withdrawing one product does not withdraw the others, except gross margin, which goes with net sales.

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| Chief data officer | Go for all three on 2 October |
| Lead of the data platform team | Go; owns RE-02 and the gate |
| Product owner for data, Commerce | Go |
| Product owner for data, Finance | Go; owns PE-02, OE-04 and CO-02 |
| Data governance office | Go; the glossary term for net sales exists |
| Finance controlling | Go; month-end from the old tables until PE-02 is closed |

: Decisions on 21 September 2028 {#tbl-signoff}

# Note of 25 May 2029: What the Review Did Not See {#sec-note}

Two items the panel closed or accepted turned into the two failures of the programme's second year.

**RE-02.** On Monday, 5 March 2029, the acquired stores' hourly files stopped after a certificate change. Every job succeeded, the row count of the store sales tables looked normal, and the 40 stores' sales were frozen for about 26 hours. Net sales was recomputed. Replenishment, which reads the same tables directly and so was outside this review, ran twice on the frozen data and over-ordered fresh goods [@dp-handbook-22-6] [@dp-assumptions]. The item was accepted for products that report. Its risk lay with a consumer that acts, which the review had placed out of scope. The postmortem DATA-2029-07 has the actions; version 1.1 of the reference architecture adds freshness per source.

**OE-03.** On 19 April 2029 a finance reconciliation found that gross margin and online orders differed on net sales by about 2 % for online channels. Both passed their checks. Commerce computed net sales after returns registered in the web shop; Finance after all returns booked in the ledger, including web orders returned to stores [@dp-handbook-15-6]. The panel had compared the names, which were equal, and not the computations. The glossary now holds one definition of net sales and a separate measure, *web returns*; version 1.2 of the reference architecture requires a glossary measure to be read from the semantic layer's metric or to pass a reconciliation test against it before publication [@dp-handbook-15-6].

The checklist of the next reviews has two new questions: whether two products that publish one measure compute it the same way, on a month of data; and whether every consumer that acts on a product has a stop on stale input, even when the consumer reads the product's sources and not the product.
