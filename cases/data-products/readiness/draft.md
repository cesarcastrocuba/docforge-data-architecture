# Production Readiness Review: The First Three Data Products

*Online orders, net sales and gross margin, each reviewed against the reference architecture before others depend on them*

2028-09-21
<a id="sec-summary_and_decision"></a>

# Summary and Decision

**Go, with conditions, for the three products on Monday, 2 October 2028.** Online orders, owned by Commerce, and net sales and gross margin, owned by Finance, are the first of the twelve products approved on 4 April 2028 to go live [1] [2]. Each has an owner, a contract that its pipeline checks, an output port and its health in the catalog, as version 1.0 of the reference architecture asks.

Four items are partial. The finance month-end reports still read the old tables; gross margin's month-end run is ten minutes over its window; three finance extracts stay until those reports move; and the freshness of the store sales data is watched for the table as a whole, not for each of its two sources. None blocks a product that only reports. Each has an owner and a date.

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

<a id="tbl-service"></a>**Table 1.** The three products

| | |
| :--- | :--- |
| **Products** | Online orders (Commerce); net sales and gross margin (Finance) [1] |
| **Output ports** | One lakehouse table each; online orders updated within one hour, the two finance products by 06:00 daily |
| **Inputs** | The order platform's change feed; the store sales tables, fed by the tills' sales feed for the 220 stores and by hourly files for the 62 franchise shops [3]; the ledger |
| **First consumers** | Eleven: finance controlling, the Commerce dashboards, the online trading team and eight analysts' reports [2] |
| **Not part of this review** | Available stock, live since 2025; the other nine products; replenishment, which reads the store sales tables directly |

[Figure 1](#fig-inputs) shows what the products read. Net sales reads web orders, store sales and the returns booked in the ledger; gross margin reads net sales through its port.

<a id="fig-inputs"></a>

![The order platform's change feed goes to the online orders product. Tills of the 220 stores and hourly files from the 62 franchise shops go into the store sales tables. The net sales product reads online orders, the store sales tables and returns from the ledger. The gross margin product reads net sales and the ledger. Consumers read the three output ports.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: What the first three products read

<a id="sec-review_method"></a>

# Review Method

The panel met on 19 and 21 September. It read the three contracts, the catalog pages and three weeks of load history, and asked for a past month of net sales to be recomputed. The six pillars of the Well-Architected Framework give the order of the checklist. Each question maps to a conformance criterion of the reference architecture 1.0 or to a need of the first consumers.

The panel reviewed each product against its own contract. It did not compare two products' computations of the same measure, and it did not trace each product's freshness back to every source. The note at the end says what this cost.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 2.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 5 | 4 | 1 | 0 | 80.0% |
| Security | 3 | 3 | 0 | 0 | 100.0% |
| Reliability | 4 | 3 | 1 | 0 | 75.0% |
| Performance efficiency | 2 | 1 | 1 | 0 | 50.0% |
| Cost optimization | 2 | 1 | 1 | 0 | 50.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **17** | **13** | **4** | **0** | **76.5%** |

**Operational excellence** rests on contracts that fail a build. On 12 September a test change that removed a field from online orders failed its pipeline before it reached the port. The panel checked that the measure *net sales*, which appears in two products, had one name in both and a term in the glossary (OE-03). It recorded the item as met.

**Reliability** passes on the evidence of one recomputation: August 2028 of net sales in 40 minutes, with equal results. The catalog shows the freshness of each output port. RE-02 is partial: the store sales tables, which net sales reads, are watched for freshness and row count as a whole. The 62 franchise shops' hourly files come through a separate file transfer, and a gap in them would not change the total much. The panel accepted the item for a product that reports, with observability on more tables in the second year [3].

**Security** needs no condition. All three products are internal and hold no personal fields; consumers can read the output ports only.

**Performance** is close. Gross margin's month-end run took 2 hours 10 minutes in August against a window of two hours; partitioning by month is due before the October close.

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 3.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| OE-04 | Operational excellence | Are consumers registered against a contract version? | Partial | Medium | Product owner of net sales | 2028-12-31 |
| RE-02 | Reliability | Is the freshness of each source of the store sales data watched? | Partial | Medium | Lead of the data platform team | 2029-06-30 |
| PE-02 | Performance efficiency | Do the month-end reports run in their window on the products? | Partial | Medium | Product owner of gross margin | 2028-10-31 |
| CO-02 | Cost optimization | Do the products replace copies instead of adding to them? | Partial | Low | Product owner of net sales | 2029-01-31 |

The panel attaches three conditions and accepts one item:

1. **PE-02, month-end.** Gross margin partitioned by month before the October month-end close, which starts on 1 November 2028. Until then, finance controlling runs month-end from the old tables, as today.
2. **OE-04 and CO-02, old reports and extracts.** The finance month-end reports move to the products by 31 December 2028; the last three extracts retire by 31 January 2029.
3. **RE-04, consumers that act.** Before any consumer places orders, sets prices or pays on these products, its owner shows the panel what it does when a product is late.
4. **RE-02, accepted.** Freshness per source is not required for go-live. It is reviewed at the second-year plan, by 30 June 2029.

<a id="sec-rule"></a>

# Go/No-Go Rule and Rollback

**What blocks.** An item with high risk and the status "not met" is a no-go for the product it concerns. A partial item needs an owner, a date and a condition that says what consumers do until it is closed. An item marked "n/a" needs a reason the panel accepts.

**Rollback.** Each product can be withdrawn by revoking the grants on its output port; the platform team does it in minutes. The old tables and the finance extracts stay in place until 31 January 2029, so every consumer of the three products can go back to what it read before. Withdrawing one product does not withdraw the others, except gross margin, which goes with net sales.

<a id="sec-sign_off"></a>

# Sign-off

<a id="tbl-signoff"></a>**Table 4.** Decisions on 21 September 2028

| Role | Decision |
| :--- | :--- |
| Chief data officer | Go for all three on 2 October |
| Lead of the data platform team | Go; owns RE-02 and the gate |
| Product owner for data, Commerce | Go |
| Product owner for data, Finance | Go; owns PE-02, OE-04 and CO-02 |
| Data governance office | Go; the glossary term for net sales exists |
| Finance controlling | Go; month-end from the old tables until PE-02 is closed |

<a id="sec-note"></a>

# Note of 25 May 2029: What the Review Did Not See

Two items the panel closed or accepted turned into the two failures of the programme's second year.

**RE-02.** On Monday, 5 March 2029, the franchise shops' hourly files stopped after a certificate change. Every job succeeded, the row count of the store sales tables looked normal, and the 62 shops' sales were frozen for about 26 hours. Net sales was recomputed. Replenishment, which reads the same tables directly and so was outside this review, ran twice on the frozen data and over-ordered fresh goods [3] [2]. The item was accepted for products that report. Its risk lay with a consumer that acts, which the review had placed out of scope. The postmortem DATA-2029-07 has the actions; version 1.1 of the reference architecture adds freshness per source.

**OE-03.** On 19 April 2029 a finance reconciliation found that gross margin and online orders differed on net sales by about 2 % for online channels. Both passed their checks. Commerce computed net sales after returns registered in the web shop; Finance after all returns booked in the ledger, including web orders returned to stores [1]. The panel had compared the names, which were equal, and not the computations. The glossary now holds one definition of net sales and a separate measure, *web returns*; version 1.2 of the reference architecture requires a glossary measure to be read from the semantic layer's metric or to pass a reconciliation test against it before publication [1].

The checklist of the next reviews has two new questions: whether two products that publish one measure compute it the same way, on a month of data; and whether every consumer that acts on a product has a stop on stale input, even when the consumer reads the product's sources and not the product.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 15.6: Worked Example — The First Twelve Data Products*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
2. DocForge data architecture examples (2026). *Twelve data products and a feed that went quiet: illustrative assumptions (cases/data-products/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 22.6: Worked Example — A Silent Late Feed*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch22-data-operations-observability.qmd
