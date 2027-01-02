# Reference Architecture: Data Products on the Lakehouse

*What every data product of the four domains is made of, what the platform enforces and what a product must prove before others depend on it*

2029-05-25
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture describes what a data product of Quillmere Retail Group is made of: its ports, its contract, its catalog entry, the policies it inherits and the health it shows. It is the common design for the twelve products that the data office chose from the 50 most frequent questions, three per domain [1], and for those that follow. A product owner who follows it can build without asking the platform team; a consumer who finds a conforming product can use it without asking its owner.

It covers products that publish to the lakehouse, from their inputs to their output ports and the consumers that act on them. It does not cover:

- the definitions of measures and the classes of data, which the data governance office owns and this architecture only enforces;
- the pipelines' code and tests, which each domain writes on a golden path [2];
- sharing with suppliers and other outside parties, which uses its own patterns and contracts [3];
- available stock, a product since 2025, which conforms already and keeps its stream output port [1].

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

Contracts follow the Open Data Contract Standard [4]. Product health follows the service levels for data of Section 22.4 of the handbook [5].

<a id="sec-problem_and_context"></a>

# Problem and Context

After the lakehouse went live in January 2028, the retailer was moving its three divisions onto one platform of about 2,400 tables. Analysts still asked the central team of 14 for new data and waited about eleven weeks for a first data set [1]. About 30 data engineers worked in the domains, close to the data and outside the queue [1]. Tables without owners were used and then distrusted: consumers copied them, fixed them and made new versions of the truth [6].

The architecture has to let four domains build products at the same time without four platforms, four sets of rules or four meanings of the same measure. Each of those has happened before: the old reports held four definitions of net sales that differed by up to 2.7 % [7].

**When to use it.** For every data set that a team outside the producing domain reads, and for every data set that drives an automated decision. A domain's working tables, read only by its own team, need none of this.

<a id="sec-principles_applied"></a>

# Principles Applied

- **Products from questions, not from tables.** A product exists because a frequent question needs it; the most used tables were not converted as they were, because that copies their faults [1].
- **Ports, not tables.** Consumers read output ports only; everything else inside a product may change without notice [6].
- **Global rules in the platform.** Identifiers, classes, masking and retention come from governance and are enforced as policies, not repeated in each product [8].
- **Health per source, not only per table.** A product with several sources shows the age of each; a total that looks normal can hide one source that stopped (version 1.1) [9].
- **One meaning per name, proved by numbers.** A measure the glossary names comes from the semantic layer's metric or is reconciled against it; a different computation gets a different name (version 1.2). A shared name proves nothing [1].

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-overview) shows a data product and what surrounds it. The product owns its pipeline, its contract and its output ports; the platform owns the catalog, the policies, the checks and the monitors.

<a id="fig-overview"></a>

![Source systems feed the product pipeline through input ports: change feeds and hourly files. The pipeline, built from a golden path, writes the product's output tables in the lakehouse. The contract file is checked at publication against the glossary and policies. The catalog shows the product's owner, contract, consumers and health, which the monitors measure per output port and per source. Consumers such as reports and replenishment read the output port, and replenishment reads freshness before it orders.](draft_files/diagram-1.svg)

Figure 1. Container diagram: A data product on the lakehouse and the platform around it

<a id="sec-contract"></a>

## The contract

Every output port has a contract, versioned with the product. Consumers register against a version, so the owner knows who a change affects [6]. [Table 1](#tbl-contract) shows the contract of the online orders product as it stood in version 1.2.

<a id="tbl-contract"></a>**Table 1.** The contract of one product, in its five sections

| Section | Online orders, version 3 | Checked by |
| :--- | :--- | :--- |
| Schema | Order, line, store or web, product, quantity, amount, event time | Pipeline schema test |
| Semantics | *Net sales* read from the semantic layer's metric; *web returns* as its own measure for the Commerce view | Metric reference checked at publication |
| Quality | Completeness of at least 99.5 % of orders per day against the order platform | Quality rule each run |
| Service level | Updated within one hour; available 99.5 % | Product observability |
| Terms | Internal use; class "internal", no personal fields; kept for the retention class of accounting records set by governance | Policies as code |

The first contract of this product, in October 2028, held one measure called *net sales*, computed after web returns only. Finance's gross margin product held another *net sales*, after all returns booked in the ledger. Each was correct by its own definition, each passed its checks, and both used the glossary's name [1]. A check on the name would have passed both. Version 1.2 checks the numbers: the measure comes from the semantic layer's metric, or a reconciliation test against that metric must pass before publication [1].

<a id="sec-health"></a>

## Health per source

Version 1.0 showed the freshness and completeness of each output port. A product with one source needs nothing more. The store sales data behind net sales has two: the tills' feed for the 220 stores and hourly files for the 62 franchise shops [9]. On 5 March 2029 the files stopped; the jobs succeeded with nothing to load, and the row count on the whole table looked normal for about 26 hours [9] [10].

Version 1.1 measures freshness and volume per input source and per store group, on about 60 data sets critical for monitoring, with baselines from the store service's confirmed calendar of opening days [9]. A consumer that acts, such as replenishment, reads that freshness before it acts and stops for the affected group.

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 2.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-08 | Business | Measure from the semantic layer | Each measure that the business glossary names is taken from the semantic layer's metric or proved equal to it before publication; a variant gets its own name and its own glossary entry | Data governance office |
| ABB-01 | Data | Product contract | A machine-readable agreement per output port: schema; semantics; quality rules; freshness and availability; terms of use; owner and support channel; versioned with the product | Product owner for data |
| ABB-02 | Data | Table output port | A stable name in the lakehouse catalog through which consumers read the product; internal tables are not ports and change without notice | Product owner for data |
| ABB-03 | Data | Input port | The defined way a product receives data: a change feed; hourly or daily files; or another product's output port; each input names its source and its expected arrival | Product owner for data |
| ABB-04 | Data | Catalog entry | The product's page in the catalog: owner; contract versions; ports; classes; consumers registered by version; health | Data platform team |
| ABB-06 | Data | Product observability | Freshness; completeness and consumers of each output port shown in the catalog; from version 1.1 also freshness and volume per input source and per store group | Data platform team |
| ABB-10 | Data | Product lifecycle | Versions; deprecation dates announced to registered consumers; retirement that removes storage and access and records the decision | Product owner for data |
| ABB-07 | Application | Stop on stale input | A consumer that acts on the product (an order; a price; a payment) stops for the affected scope when the product or one of its sources is stale instead of acting on old data | Consuming team |
| ABB-05 | Technology | Global policies as code | Access by class; masking of personal fields; retention; shared identifiers and reference data; enforced by the platform and not by each product | Data governance office |
| ABB-09 | Technology | Golden path | A template for the common kinds of product (ingest from a change feed; aggregate; publish a measure) with tests; contract; port and observability already wired | Data platform team |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

Each building block is realised on what the retailer already runs: the one lakehouse, its catalog and its policy engine. No product gets its own platform [1].

<a id="tbl-reference-sbbs"></a>**Table 3.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Lakehouse tables in the shared catalog | ABB-02, ABB-04 | — | Current | Data platform team |
| SBB-02 | Contract file in the product repository | ABB-01, ABB-10 | Open Data Contract Standard | Current | Product owner for data |
| SBB-03 | Platform policy engine | ABB-05 | — | Current | Data platform team |
| SBB-04 | Platform observability with source checks | ABB-06 | — | Current | Data platform team |
| SBB-05 | Freshness gate in the replenishment run | ABB-07 | — | Current | Supply Chain replenishment |
| SBB-06 | Metric reference or reconciliation at publication | ABB-08 | — | Current | Data platform team |
| SBB-07 | Product templates | ABB-09, ABB-03 | — | Current | Data platform team |
| SBB-08 | Hourly file landing for the franchise shops | ABB-03 | — | Containment | Data platform team |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 4.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-08 | Measure from the semantic layer | Business | SBB-06 | Current |
| ABB-01 | Product contract | Data | SBB-02 | Current |
| ABB-02 | Table output port | Data | SBB-01 | Current |
| ABB-03 | Input port | Data | SBB-07, SBB-08 | Current |
| ABB-04 | Catalog entry | Data | SBB-01 | Current |
| ABB-06 | Product observability | Data | SBB-04 | Current |
| ABB-10 | Product lifecycle | Data | SBB-02 | Current |
| ABB-07 | Stop on stale input | Application | SBB-05 | Current |
| ABB-05 | Global policies as code | Technology | SBB-03 | Current |
| ABB-09 | Golden path | Technology | SBB-07 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-decisions"></a>**Table 5.** Four decisions behind the reference

| Decision | Chosen | Rejected | Why |
| :--- | :--- | :--- | :--- |
| How the first products were chosen | From the 50 most frequent questions, three per domain | The most used tables; each domain proposing freely | Tables copy old designs and their faults; free proposals overlap and leave gaps in shared data [1] |
| Where measures are computed | In each product's pipeline, but glossary measures read or reconciled against the semantic layer's metric | Only in the semantic layer; or a reference to the glossary term only | Products feed other products and models, not only reports; the semantic layer's definition never reaches them [1] |
| How data health is watched | Freshness and volume per source and per store group on about 60 critical data sets | More job monitoring; observability on all tables at once | The jobs did not fail; all tables at once was deferred to the second year [9] |
| What a consumer does with stale data | Stops for the affected scope | Acts and corrects later | Two replenishment runs on frozen data over-ordered fresh goods [9] |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 6.** What a product promises and how it is measured

| Attribute | Target for a conforming product | Measured by |
| :--- | :--- | :--- |
| Time to a first product | About three weeks for a new question on a golden path | Platform request records [1] |
| Freshness | As stated per port in the contract; each source within its own limit | Monitors per port and per source |
| Detection of a stale source | Within one hour | Monitors with calendar baselines [9] |
| Consistency | No two products publish values of one glossary measure that differ by more than 0.1 % over a month | Reconciliation test at publication |
| Changeability | An incompatible change runs beside the old version for at least three months | Lifecycle records [10] |

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Stream output port.** For consumers that need seconds, as available stock does. The stream has its own contract and service level and stays consistent with the table [6].
- **Product built on products.** Gross margin reads net sales through its output port and costs from the ledger. Its freshness is the oldest of its inputs, and its catalog page shows each of them.
- **Pilot.** A product may run as a pilot with an owner and a contract but without the service level, for at most six months; consumers outside the domain may not depend on it [10].

<a id="sec-constraints"></a>

# Constraints

- Products run on the lakehouse and its catalog only [1].
- About 40 % of the domain engineers' time went to products in the first year; a domain without that time does not start a product [1].
- The franchise shops' till system exports hourly files until it offers a sales stream; the file landing is in containment and gets no new consumers [10].

<a id="sec-conformance"></a>

# Conformance

A product conforms when the platform's publication gate passes and its owner can answer yes to each criterion below. The lead data architect reviews each product before its first release; the readiness review of September 2028 applied version 1.0 to the first three.

<a id="tbl-conformance"></a>**Table 7.** Conformance criteria by version

| Criterion | Checked by | Since |
| :--- | :--- | :--- |
| A named owner, a support channel and a contract for every output port | Publication gate | 1.0 |
| Consumers read output ports only; no grant on internal tables | Policy engine | 1.0 |
| Classes and retention from the catalog tags | Policy engine | 1.0 |
| Freshness, completeness and consumers shown in the catalog | Catalog | 1.0 |
| Freshness and volume per input source and per store group where sources differ | Monitors | 1.1 |
| Each consumer that acts on the product has a stop on stale input | Readiness review | 1.1 |
| Every glossary measure is read from the semantic layer's metric or passes a reconciliation test against it | Publication gate | 1.2 |

<a id="sec-governance"></a>

# Governance

The data office reviews this architecture every six months and after every incident of severity two or higher that involves a product. Exceptions are recorded in the catalog with an owner and an end date. The data governance office owns the glossary and the classes; the platform team owns the gate and the monitors; each product owner owns a product's contract and its consumers' notices. A product without consumers for six months is reviewed for retirement [6].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 15.6: Worked Example — The First Twelve Data Products*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 15.4: The Self-Serve Data Platform*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 15.5: Sharing and Data Spaces*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
4. Bitol project, LF AI & Data Foundation (2025). *Open Data Contract Standard (ODCS)*. https://bitol-io.github.io/open-data-contract-standard/
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 22.4: Service Levels for Data*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch22-data-operations-observability.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 15.3: Data Product Architecture*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 15.6: Worked Example — Metrics that Agree*. https://github.com/cesarcastrocuba/handbook-data-engineering
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 15.1: Data Mesh Architecture*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 22.6: Worked Example — A Silent Late Feed*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch22-data-operations-observability.qmd
10. DocForge data architecture examples (2026). *Twelve data products and a feed that went quiet: illustrative assumptions (cases/data-products/assumptions.yaml)*.
