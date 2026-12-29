---
title: "Reference Architecture: Data Products on the Lakehouse"
doc_type: reference-arch
subtitle: "What every data product of the four domains is made of, what the platform enforces and what a product must prove before others depend on it"
name: "Data product"
domain:
  - business
  - data
  - application
  - technology
version: "1.2.0"
status: approved
owner: "Lead data architect"
review_date: "2029-11-30"
language: en
date: "2029-05-25"
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Lead data architect"
  reviewers:
    - "Lead of the data platform team"
    - "Data governance office"
    - "Product owners for data of Commerce, Merchandising, Supply Chain and Finance"
  approvers:
    - "Chief data officer"
  history:
    - version: "1.0.0"
      date: "2028-04-28"
      author: "Lead data architect"
      changes: "Building blocks of a data product for the twelve products approved on 4 April 2028; golden paths; conformance criteria"
    - version: "1.1.0"
      date: "2029-03-30"
      author: "Lead data architect"
      changes: "After the silent late feed of 5 to 6 March 2029: freshness and volume per input source and per store group; consumers that act stop on stale input; baselines from the calendar of store opening days"
    - version: "1.2.0"
      date: "2029-05-25"
      author: "Lead data architect"
      changes: "After the net sales reconciliation of 19 April 2029: a measure named in the glossary is taken from the semantic layer's metric or passes a reconciliation test against it before publication; variants get their own names"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes what a data product of Quillmere Retail Group is made of: its ports, its contract, its catalog entry, the policies it inherits and the health it shows. It is the common design for the twelve products that the data office chose from the 50 most frequent questions, three per domain [@dp-handbook-15-6], and for those that follow. A product owner who follows it can build without asking the platform team; a consumer who finds a conforming product can use it without asking its owner.

It covers products that publish to the lakehouse, from their inputs to their output ports and the consumers that act on them. It does not cover:

- the definitions of measures and the classes of data, which the data governance office owns and this architecture only enforces;
- the pipelines' code and tests, which each domain writes on a golden path [@dp-handbook-15-4];
- sharing with suppliers and other outside parties, which uses its own patterns and contracts [@dp-handbook-15-5];
- available stock, a product since 2025, which conforms already and keeps its stream output port [@dp-handbook-15-6].

<!-- standards -->

Contracts follow the Open Data Contract Standard [@dp-odcs]. Product health follows the service levels for data of Section 22.4 of the handbook [@dp-handbook-22-4].

# Problem and Context {#sec-problem_and_context}

After the lakehouse went live in January 2028, the retailer was moving its three divisions onto one platform of about 2,400 tables. Analysts still asked the central team of 14 for new data and waited about eleven weeks for a first data set [@dp-handbook-15-6]. About 30 data engineers worked in the domains, close to the data and outside the queue [@dp-handbook-15-6]. Tables without owners were used and then distrusted: consumers copied them, fixed them and made new versions of the truth [@dp-handbook-15-3].

The architecture has to let four domains build products at the same time without four platforms, four sets of rules or four meanings of the same measure. Each of those has happened before: the old reports held four definitions of net sales that differed by up to 2.7 % [@dp-de-handbook-15-6].

**When to use it.** For every data set that a team outside the producing domain reads, and for every data set that drives an automated decision. A domain's working tables, read only by its own team, need none of this.

# Principles Applied {#sec-principles_applied}

- **Products from questions, not from tables.** A product exists because a frequent question needs it; the most used tables were not converted as they were, because that copies their faults [@dp-handbook-15-6].
- **Ports, not tables.** Consumers read output ports only; everything else inside a product may change without notice [@dp-handbook-15-3].
- **Global rules in the platform.** Identifiers, classes, masking and retention come from governance and are enforced as policies, not repeated in each product [@dp-handbook-15-1].
- **Health per source, not only per table.** A product with several sources shows the age of each; a total that looks normal can hide one source that stopped (version 1.1) [@dp-handbook-22-6].
- **One meaning per name, proved by numbers.** A measure the glossary names comes from the semantic layer's metric or is reconciled against it; a different computation gets a different name (version 1.2). A shared name proves nothing [@dp-handbook-15-6].

# Architecture Overview {#sec-architecture_overview}

@fig-overview shows a data product and what surrounds it. The product owns its pipeline, its contract and its output ports; the platform owns the catalog, the policies, the checks and the monitors.

```diagram
type: c4-container
id: fig-overview
title: "A data product on the lakehouse and the platform around it"
alt: "Source systems feed the product pipeline through input ports: change feeds and hourly files. The pipeline, built from a golden path, writes the product's output tables in the lakehouse. The contract file is checked at publication against the glossary and policies. The catalog shows the product's owner, contract, consumers and health, which the monitors measure per output port and per source. Consumers such as reports and replenishment read the output port, and replenishment reads freshness before it orders."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: product, label: "Data product (domain team)", contains: [pipe, port, contract]}
  - {id: platform, label: "Self-serve platform", contains: [catalog, gate, monitors, semantic]}
elements:
  - {id: sources, kind: system, external: true, label: "Source systems", description: "Change feeds, hourly files, other products", at: [0, 0]}
  - {id: pipe, kind: container, label: "Product pipeline", technology: "Golden path", description: "Builds and tests the product", at: [0, 1]}
  - {id: port, kind: container, label: "Output port", technology: "Lakehouse table", description: "Stable name, versioned", at: [0, 2]}
  - {id: consumers, kind: system, external: true, label: "Consumers", description: "Reports, replenishment, other products", at: [0, 3]}
  - {id: contract, kind: container, label: "Contract", technology: "ODCS file", description: "Schema, meaning, quality, terms", at: [1, 1]}
  - {id: gate, kind: container, label: "Publication gate", technology: "Platform CI", description: "Metrics, policies, schema", at: [2, 0]}
  - {id: catalog, kind: container, label: "Catalog", technology: "Shared catalog", description: "Owner, consumers, health", at: [2, 1]}
  - {id: monitors, kind: container, label: "Monitors", technology: "Platform observability", description: "Per port and per source", at: [2, 2]}
  - {id: semantic, kind: container, label: "Semantic layer", technology: "Shared metrics", description: "One definition per shared measure", at: [2, 3]}
relations:
  - {from: sources, to: pipe, label: "Input ports", technology: "Feeds, files"}
  - {from: pipe, to: port, label: "Writes", technology: "Tables"}
  - {from: port, to: consumers, label: "Reads", technology: "SQL"}
  - {from: contract, to: gate, label: "Checked", technology: "CI"}
  - {from: contract, to: catalog, label: "Describes", technology: "Metadata"}
  - {from: monitors, to: catalog, label: "Health", technology: "Metrics"}
  - {from: gate, to: catalog, label: "Publishes", technology: "Registration"}
  - {from: monitors, to: port, label: "Freshness, volume", technology: "Checks"}
  - {from: semantic, to: consumers, label: "Shared measures", technology: "SQL"}
  - {from: port, to: semantic, label: "Reconciled", technology: "Tests"}
```

## The contract {#sec-contract}

Every output port has a contract, versioned with the product. Consumers register against a version, so the owner knows who a change affects [@dp-handbook-15-3]. @tbl-contract shows the contract of the online orders product as it stood in version 1.2.

| Section | Online orders, version 3 | Checked by |
| :--- | :--- | :--- |
| Schema | Order, line, store or web, product, quantity, amount, event time | Pipeline schema test |
| Semantics | *Net sales* read from the semantic layer's metric; *web returns* as its own measure for the Commerce view | Metric reference checked at publication |
| Quality | Completeness of at least 99.5 % of orders per day against the order platform | Quality rule each run |
| Service level | Updated within one hour; available 99.5 % | Product observability |
| Terms | Internal use; class "internal", no personal fields; kept for the retention class of accounting records set by governance | Policies as code |

: The contract of one product, in its five sections {#tbl-contract}

The first contract of this product, in October 2028, held one measure called *net sales*, computed after web returns only. Finance's gross margin product held another *net sales*, after all returns booked in the ledger. Each was correct by its own definition, each passed its checks, and both used the glossary's name [@dp-handbook-15-6]. A check on the name would have passed both. Version 1.2 checks the numbers: the measure comes from the semantic layer's metric, or a reconciliation test against that metric must pass before publication [@dp-handbook-15-6].

## Health per source {#sec-health}

Version 1.0 showed the freshness and completeness of each output port. A product with one source needs nothing more. The store sales data behind net sales has two: the order platform's feed for 180 stores and hourly files for the 40 acquired stores [@dp-handbook-22-6]. On 5 March 2029 the files stopped; the jobs succeeded with nothing to load, and the row count on the whole table looked normal for about 26 hours [@dp-handbook-22-6] [@dp-assumptions].

Version 1.1 measures freshness and volume per input source and per store group, on about 60 data sets critical for monitoring, with baselines from the store service's confirmed calendar of opening days [@dp-handbook-22-6]. A consumer that acts, such as replenishment, reads that freshness before it acts and stops for the affected group.

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

Each building block is realised on what the retailer already runs: the one lakehouse, its catalog and its policy engine. No product gets its own platform [@dp-handbook-15-6].

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Chosen | Rejected | Why |
| :--- | :--- | :--- | :--- |
| How the first products were chosen | From the 50 most frequent questions, three per domain | The most used tables; each domain proposing freely | Tables copy old designs and their faults; free proposals overlap and leave gaps in shared data [@dp-handbook-15-6] |
| Where measures are computed | In each product's pipeline, but glossary measures read or reconciled against the semantic layer's metric | Only in the semantic layer; or a reference to the glossary term only | Products feed other products and models, not only reports; the semantic layer's definition never reaches them [@dp-handbook-15-6] |
| How data health is watched | Freshness and volume per source and per store group on about 60 critical data sets | More job monitoring; observability on all tables at once | The jobs did not fail; all tables at once was deferred to the second year [@dp-handbook-22-6] |
| What a consumer does with stale data | Stops for the affected scope | Acts and corrects later | Two replenishment runs on frozen data over-ordered fresh goods [@dp-handbook-22-6] |

: Four decisions behind the reference {#tbl-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target for a conforming product | Measured by |
| :--- | :--- | :--- |
| Time to a first product | About three weeks for a new question on a golden path | Platform request records [@dp-handbook-15-6] |
| Freshness | As stated per port in the contract; each source within its own limit | Monitors per port and per source |
| Detection of a stale source | Within one hour | Monitors with calendar baselines [@dp-handbook-22-6] |
| Consistency | No two products publish values of one glossary measure that differ by more than 0.1 % over a month | Reconciliation test at publication |
| Changeability | An incompatible change runs beside the old version for at least three months | Lifecycle records [@dp-assumptions] |

: What a product promises and how it is measured {#tbl-quality}

# Variations and Options {#sec-variations_and_options}

- **Stream output port.** For consumers that need seconds, as available stock does. The stream has its own contract and service level and stays consistent with the table [@dp-handbook-15-3].
- **Product built on products.** Gross margin reads net sales through its output port and costs from the ledger. Its freshness is the oldest of its inputs, and its catalog page shows each of them.
- **Pilot.** A product may run as a pilot with an owner and a contract but without the service level, for at most six months; consumers outside the domain may not depend on it [@dp-assumptions].

# Constraints {#sec-constraints}

- Products run on the lakehouse and its catalog only [@dp-handbook-15-6].
- About 40 % of the domain engineers' time went to products in the first year; a domain without that time does not start a product [@dp-handbook-15-6].
- The acquired stores' tills export hourly files until their till model's sales stream integration is ready; the file landing is in containment and gets no new consumers [@dp-assumptions].

# Conformance {#sec-conformance}

A product conforms when the platform's publication gate passes and its owner can answer yes to each criterion below. The lead data architect reviews each product before its first release; the readiness review of September 2028 applied version 1.0 to the first three.

| Criterion | Checked by | Since |
| :--- | :--- | :--- |
| A named owner, a support channel and a contract for every output port | Publication gate | 1.0 |
| Consumers read output ports only; no grant on internal tables | Policy engine | 1.0 |
| Classes and retention from the catalog tags | Policy engine | 1.0 |
| Freshness, completeness and consumers shown in the catalog | Catalog | 1.0 |
| Freshness and volume per input source and per store group where sources differ | Monitors | 1.1 |
| Each consumer that acts on the product has a stop on stale input | Readiness review | 1.1 |
| Every glossary measure is read from the semantic layer's metric or passes a reconciliation test against it | Publication gate | 1.2 |

: Conformance criteria by version {#tbl-conformance}

# Governance {#sec-governance}

The data office reviews this architecture every six months and after every incident of severity two or higher that involves a product. Exceptions are recorded in the catalog with an owner and an end date. The data governance office owns the glossary and the classes; the platform team owns the gate and the monitors; each product owner owns a product's contract and its consumers' notices. A product without consumers for six months is reviewed for retirement [@dp-handbook-15-3].
