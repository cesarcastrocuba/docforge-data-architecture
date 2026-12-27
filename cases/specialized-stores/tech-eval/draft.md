---
title: "Technology Evaluation: A Store for Product Compatibility"
subtitle: "Four questions that follow relationships, three designs and a two-week trial before the engine"
doc_type: tech-eval
question: "Which store should answer which accessories, spare parts and consumables fit what a customer owns, across up to four hops, on product pages and in the app?"
options:
  - "Extend the relational fits table"
  - "Graph extension in the relational engine"
  - "Dedicated graph database as derived store"
scale: "1-5"
recommendation: "Dedicated graph database as derived store"
language: en
date: "2028-11-10"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data architect, catalogue"
  reviewers:
    - "Catalogue team lead"
    - "Lead of the data platform team"
    - "Finance partner"
  approvers:
    - "Head of merchandising"
  history:
    - version: "1.0.0"
      date: "2027-09-17"
      author: "Data architect, catalogue"
      changes: "Questions, criteria, trial of 23 August to 3 September 2027, recommendation"
    - version: "1.1.0"
      date: "2028-11-10"
      author: "Data architect, catalogue"
      changes: "Section 'What an Edge Means' added after the charger recommendation of October 2028. Sections 1 to 9 stay as approved in September 2027"
---

# Context and Question {#sec-context_and_question}

The retailer sells about **85,000 active products** and **240,000 variants**. For tools, electronics and appliances, customers ask which accessories, spare parts and consumables fit what they own. The answer lives in supplier spreadsheets, a table of **400,000 "fits" rows** and the heads of experienced staff. Product pages show at most one level of compatibility, and returns of items that did not fit cost about **2.3 million euros a year** [@sps-handbook-7-6].

This evaluation chooses where compatibility is stored and queried. The catalogue remains the system of record for product attributes, whatever the choice [@sps-handbook-7-6]. A new engine needs a decision record and an owner on the platform team [@sps-assumptions].

<!-- standards -->

# The Questions {#sec-questions}

A graph is worth it when the questions follow relationships across several hops, not when the data merely has relationships [@sps-handbook-7-5]. The catalogue team listed the questions from search logs, service calls and returns before anyone named an engine.

| Question | Hops | Where asked | Needed |
| :--- | :--- | :--- | :--- |
| Accessories that fit this product | 1–2 | Product page | Under 50 ms at the 99th percentile |
| Spare parts for a product the customer bought, including replacements | 2–4 | App, customer service | Under 100 ms |
| Everything compatible with a battery platform | Variable | Product page, search | Under 200 ms |
| Products whose spare parts are no longer sold | Whole graph | Merchandising | Weekly |

: Four questions, written before the options {#tbl-questions}

Two of the four cross more than two hops, and the fourth needs an algorithm over the whole graph [@sps-handbook-7-2].

# Evaluated Options {#sec-options}

| Option | Strength | Weakness |
| :--- | :--- | :--- |
| Extend the relational fits table | No new store | Replacements and multi-hop queries slow and complex [@sps-handbook-7-6] |
| Graph extension in the relational engine | Graph queries in the same engine | Depth and algorithm support limited at the expected size [@sps-handbook-7-6] |
| Dedicated graph database as derived store | Fast deep traversals, algorithms | A new engine; flows from the catalogue and orders [@sps-handbook-7-6] |

: The three designs {#tbl-options}

In all three the model is the same property graph: nodes are products, variants, product families and standards such as battery platforms; edges are "fits", "requires", "replaces" and "is part of" [@sps-handbook-7-6] [@sps-handbook-7-1]. The options differ in where that model lives.

# Criteria and Weights {#sec-criteria_and_weights}

The weights were agreed with the reviewers on 18 August 2027, before the trial. One constraint is not scored: **the accessory question must answer under 50 ms at the 99th percentile on the trial data**. An option that fails it is out, whatever its score.

| Criterion | Weight | What a 5 means |
| :--- | :--- | :--- |
| Fit to the multi-hop questions | 25 | All four questions in the store's own language, no application code walking edges |
| Latency of the product page queries | 15 | All three page questions well inside their limits |
| Operational effort and skills | 20 | An engine the platform team runs today |
| Data flows and ownership | 15 | No new flow; one owner for every edge |
| Cost over three years | 10 | No licence or service cost |
| Standard query language and exit | 15 | GQL (ISO/IEC 39075:2024) or SQL/PGQ (ISO/IEC 9075-16:2023) [@sps-gql] [@sps-sqlpgq]; data exportable without loss |

: Criteria and weights, agreed on 18 August 2027 {#tbl-criteria}

# The Trial {#sec-trial}

From 23 August to 3 September 2027, two engineers loaded the power tools category, about **300,000 edges**, into each design and ran the four questions [@sps-assumptions]. A cheap trial proves the value of the graph questions before a store is chosen [@sps-handbook-7-5].

| Question | Relational table | Graph extension | Graph database |
| :--- | :--- | :--- | :--- |
| Accessories, 1–2 hops | 40 ms | 15 ms | 9 ms |
| Spare parts with replacements, 2–4 hops | 1.8 s | 260 ms | 28 ms |
| Battery platform, variable | 4.5 s | 900 ms | 60 ms |
| Spare parts no longer sold, whole graph | 3 h, by script | Not supported | 6 min |

: Trial results, 99th percentile, power tools only [@sps-assumptions] {#tbl-trial}

The relational table passes the constraint for one hop and fails the questions that matter; the extension passes it and fails the deeper ones. The trial category was a fifth of the expected graph. The vendor's figures for the extension at five times the size were not tested.

# Scoring Matrix {#sec-scoring_matrix}

Latency is scored in proportion to the trial results: 5 for every limit met with room, 2 for the extension, which meets the gate and misses the two deeper limits, and 1 for the relational table, about seven times slower than the extension on spare parts and five times slower on battery platforms [@sps-assumptions].

<!-- tech-eval-matrix -->

# Sensitivity Analysis {#sec-sensitivity_analysis}

| Weight set | Relational table | Graph extension | Graph database |
| :--- | :--- | :--- | :--- |
| Agreed | 3.10 | 3.45 | **3.75** |
| Questions first (35/20/15/10/10/10) | 2.60 | 3.25 | **4.05** |
| Equal weights | 3.33 | 3.50 | **3.67** |
| Exit first (20/10/20/15/10/25) | 3.40 | 3.60 | **3.65** |
| Cost first (20/10/20/15/25/10) | 3.55 | **3.60** | 3.50 |
| Operations first (15/10/35/15/10/15) | **3.70** | 3.65 | 3.30 |

: Weighted scores under six weight sets {#tbl-sensitivity}

The graph database wins four of six weight sets. It loses when cost weighs most, to the extension by 0.10, and when operations weigh most, to the relational table by 0.40. That table fails the deeper questions by a factor of twenty, so a recommendation for it would answer a cheaper question than the one asked. The extension passes the gate but misses both deeper limits, by about two and a half times on spare parts and four and a half times on battery platforms, and cannot run the whole-graph question at all. The choice turns on whether the deeper questions matter; the returns they cause say they do.

# Recommendation {#sec-recommendation}

**A dedicated property graph database, as a store derived from the catalogue, the curated compatibility table and orders** [@sps-handbook-7-6].

```diagram
type: dataflow
id: fig-graph
orientation: landscape
title: "Product compatibility as a derived graph"
alt: "The catalogue sends products and variants by change capture to the graph loader. A curated compatibility table owned by Merchandising sends edges, and orders send what customers own. The loader writes the graph store, which product pages and the app read. A weekly batch runs algorithms on a snapshot of the graph."
elements:
  - {id: cat, kind: external, label: "Catalogue", at: [0, 0]}
  - {id: cur, kind: external, label: "Curated edges", at: [1, 0]}
  - {id: ord, kind: external, label: "Orders", at: [2, 0]}
  - {id: load, kind: process, label: "Graph loader", at: [1, 1]}
  - {id: graph, kind: store, label: "Graph store", at: [1, 2]}
  - {id: pages, kind: external, label: "Pages and app", at: [0, 3]}
  - {id: batch, kind: process, label: "Weekly algorithms", at: [2, 2]}
  - {id: merch, kind: external, label: "Merchandising", at: [2, 3]}
relations:
  - {from: cat, to: load, label: "Change capture"}
  - {from: cur, to: load, label: "Edges"}
  - {from: ord, to: load, label: "Purchases"}
  - {from: load, to: graph, label: "Nodes, edges"}
  - {from: graph, to: pages, label: "Queries"}
  - {from: graph, to: batch, label: "Snapshot"}
  - {from: batch, to: merch, label: "Orphaned parts"}
```

- **Derived, not a source.** The catalogue keeps product attributes; the graph holds identifiers and edges and can be rebuilt from its sources [@sps-handbook-7-5].
- **Edges have an owner.** Compatibility edges get an owner in Merchandising and a source in a curated table that merges supplier data and staff knowledge [@sps-handbook-7-6].
- **Two workloads.** Product page queries run on the operational graph; algorithms run weekly on a snapshot, so a long job never slows a page [@sps-handbook-7-2].
- **Left alone.** The warehouse management system's object database stays as it is; its bins are not part of the graph [@sps-handbook-7-6].

The service is estimated at about 90,000 euros a year, and the flows and modelling at four months for three people [@sps-handbook-7-6]. Launch is planned for 1 February 2028 [@sps-assumptions].

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| A new engine the platform team has never run | Managed service; runbooks before launch; platform team owner named |
| Edges from suppliers that contradict staff knowledge | Curated table with an owner; conflicts reviewed by category managers |
| The graph drifts from the catalogue | Change capture; nightly count of nodes against the catalogue |
| The graph grows beyond the trial's fifth | Load test at full size before launch |

: Risks {#tbl-risks}

# What an Edge Means {#sec-edge-meaning}

*Added on 10 November 2028. Sections 1 to 9 stay as approved in September 2027.*

The graph went live on 1 February 2028 with about **1.4 million edges**. In production, the accessory query answers in 12 ms, spare parts with replacements in 35 ms and battery platforms in 80 ms at the 99th percentile [@sps-handbook-7-6].

In early October 2028, eight months after launch, the app recommended a charger as compatible with a drill. It did not fit the batteries of the newer drill, whose battery format had changed. The graph held "drill model B replaces drill model A" and "charger fits drill model A". The accessory query followed "replaces" edges in both directions, so everything that fitted model A was offered for model B [@sps-handbook-7-6].

Replacement meant that B could be bought instead of A, not that B accepted A's accessories. Section 3 of this evaluation listed "replaces" as an edge type and never defined it. The trial tested how fast the store followed edges, not what following them meant.

| Change | Since |
| :--- | :--- |
| "Replaces" split into "succeeds in the range" (catalogue replacement) and "is backward compatible with" (accessory compatibility) | 16 October 2028 |
| Only "is backward compatible with" followed in accessory queries | 16 October 2028 |
| A shape check rejects edges without a defined type | 20 October 2028 |
| The 1,700 edges of type "replaces" reviewed by the category managers | 3 November 2028 |
| Definitions, directions and owners of all edge types in the catalogue's glossary | 10 November 2028 |

: What changed after the charger [@sps-handbook-7-6] [@sps-assumptions] {#tbl-edge-changes}

The next evaluation of a graph store writes each edge type's definition, direction and owner beside the questions, before the trial [@sps-handbook-7-1].
