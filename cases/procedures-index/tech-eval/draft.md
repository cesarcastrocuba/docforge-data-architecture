---
title: "Technology Evaluation: Where the Vectors Live"
subtitle: "Visual product search and the procedures library, three designs and a proof on both workloads"
doc_type: tech-eval
question: "Which stores should hold the vectors of visual product search and of the procedures library, so that both start within three months, filter as their users need and add no engine without a reason?"
options:
  - "Dedicated vector database for both"
  - "Extensions of existing stores"
  - "One search engine for both"
scale: "1-5"
recommendation: "Extensions of existing stores"
language: en
date: "2028-09-15"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data architect, search and AI"
  reviewers:
    - "Lead of the data platform team"
    - "Store assistant team"
    - "App team"
  approvers:
    - "Head of store operations"
    - "Head of digital commerce"
  history:
    - version: "1.0.0"
      date: "2027-11-26"
      author: "Data architect, search and AI"
      changes: "Workloads, criteria, proof of 8 to 19 November 2027, recommendation"
    - version: "1.1.0"
      date: "2028-09-15"
      author: "Data architect, search and AI"
      changes: "Section 'What the Index Did Not Know' added after the superseded procedure of September 2028. Sections 1 to 9 stay as approved in November 2027"
---

# Context and Question {#sec-context_and_question}

The retailer has two new vector workloads. Visual product search in the app needs similarity over about **240,000 product variants**, with filters on stock, size and country. The store assistant, opened to the whole procedures library, needs retrieval over about **38,000 documents** split into about **410,000 passages**, with filters on country, store format and the employee's role. Both must start within three months [@pix-handbook-9-6].

The platform team supports a relational engine with a vector extension and a search engine with vector fields [@pix-handbook-9-6]. This evaluation chooses where each workload's vectors live. It does not choose the embedding models, which the assistant and app teams evaluate.

<!-- standards -->

# The Workloads {#sec-workloads}

| | Visual product search | Procedures library |
| :--- | :--- | :--- |
| Vectors | One multimodal vector per variant, about 240,000 | About 410,000 passages |
| Filters | Live stock, size, country | Country, store format, role, permissions per drive |
| Changes | Stock changes by the second; vectors when a product changes | Edits in the drives, within 15 minutes |
| Text search beside vectors | No | Yes: procedure numbers and product names need exact terms |
| Latency, 99th percentile | Under 50 ms | Under 150 ms with rerank |

: Two workloads that need different things [@pix-handbook-9-6] [@pix-assumptions] {#tbl-workloads}

Filters decide this choice more than vectors do. Product filters read live stock; procedure filters read permissions. A vector store that holds copies of either must keep those copies current [@pix-handbook-9-4].

# Evaluated Options {#sec-options}

| Design | Products | Procedures | Main concern |
| :--- | :--- | :--- | :--- |
| Dedicated vector database for both | Vectors with metadata copies | Passages and vectors | New engine, metadata synchronization |
| Extensions of existing stores | Relational engine with vector index | Search engine with hybrid search | Scale limits in future |
| One search engine for both | Search engine | Search engine | Product filters on live stock |

: The three designs [@pix-handbook-9-6] {#tbl-options}

# Criteria and Weights {#sec-criteria_and_weights}

The weights were agreed on 3 November 2027, before the proof. Recall at 10 of at least 0.95 against exact search is a constraint for every option, not a criterion [@pix-handbook-9-2] [@pix-assumptions].

| Criterion | Weight | What a 5 means |
| :--- | :--- | :--- |
| Product search with filters on live stock | 20 | Filters on ordinary columns, no copy of stock |
| Procedure retrieval with hybrid search and permissions | 25 | Terms, vectors and permission filters in one query |
| Operational effort and engines | 20 | No new engine |
| Headroom for growth | 15 | Ten times today's vectors and queries without redesign |
| Cost over three years | 10 | No licence or service cost |
| Start within three months | 10 | Both workloads live by February 2028 |

: Criteria and weights {#tbl-criteria}

# The Proof {#sec-proof}

From 8 to 19 November 2027, two engineers loaded both collections into the designs of option 2, and products into the search engine of option 3. The dedicated database was assessed from its documentation and a one-day test with products only; its scores for procedures and its recall rest on documentation, not on measurement [@pix-assumptions].

| Measure | Products (relational) | Procedures (search engine) |
| :--- | :--- | :--- |
| Vectors | 240,000, one multimodal vector per variant | 410,000 passages |
| Index | HNSW, 8-bit quantization | HNSW, 8-bit quantization, plus BM25 |
| Recall at 10 against exact search | 0.97 | 0.98 |
| Latency, 99th percentile, with filters | 18 ms | 45 ms, plus 60 ms rerank |
| Additional engines | None | None |

: Proof results for option 2; the first months in production confirmed them [@pix-handbook-9-6] {#tbl-proof}

Products in the search engine reached a recall of 0.96, but stock filters needed a copy of stock in the index, refreshed every minute. A product sold out in the last minute could still be shown [@pix-assumptions].

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

# Sensitivity Analysis {#sec-sensitivity_analysis}

| Weight set | Dedicated | Extensions | One search engine |
| :--- | :--- | :--- | :--- |
| Agreed | 3.10 | **4.55** | 3.85 |
| Equal weights | 3.17 | **4.50** | 3.83 |
| Procedures first (10/40/20/10/10/10) | 3.00 | **4.70** | 4.20 |
| Growth first (15/20/15/30/10/10) | 3.45 | **4.10** | 3.90 |
| Growth above all (10/15/10/45/10/10) | 3.80 | 3.65 | **3.95** |

: Weighted scores under five weight sets {#tbl-sensitivity}

The extensions lose only when growth weighs almost half. Growth is the one thing a decision can postpone: if either workload exceeds a limit, its vectors move, and the limits are written into the recommendation.

# Recommendation {#sec-recommendation}

**Extensions of existing stores: product vectors in the relational engine, procedure passages in the search engine** [@pix-handbook-9-6].

```diagram
type: dataflow
id: fig-choice
orientation: landscape
title: "Vectors placed where their data already lived"
alt: "Product variants and stock live in the relational engine, which holds the vector index beside them and serves visual search in the app. The procedures library is indexed into the search engine, which runs hybrid search with permission filters for the store assistant."
elements:
  - {id: cat, kind: external, label: "Catalogue and stock", at: [0, 0]}
  - {id: rel, kind: store, label: "Relational engine with vectors", at: [0, 1]}
  - {id: vs, kind: process, label: "Visual search", at: [0, 2]}
  - {id: app, kind: external, label: "App", at: [0, 3]}
  - {id: lib, kind: external, label: "Procedures library", at: [1, 0]}
  - {id: idx, kind: process, label: "Indexing", at: [1, 1]}
  - {id: se, kind: store, label: "Search engine, hybrid", at: [1, 2]}
  - {id: asst, kind: external, label: "Store assistant", at: [1, 3]}
relations:
  - {from: cat, to: rel, label: "Variants, stock"}
  - {from: rel, to: vs, label: "Similar, in stock"}
  - {from: vs, to: app, label: "Results"}
  - {from: lib, to: idx, label: "Documents"}
  - {from: idx, to: se, label: "Passages"}
  - {from: se, to: asst, label: "Permitted passages"}
```

- Product filters use ordinary columns and joins beside stock; no copy of stock exists [@pix-handbook-9-6].
- Procedure retrieval runs terms, vectors and permission filters in one query [@pix-handbook-9-4].
- **A dedicated store is recorded as an option if either workload exceeds 50 million vectors or 500 queries a second** [@pix-handbook-9-6].
- The embedding model, distance measure and dimensions are recorded with each index; recall is measured against exact search every month [@pix-handbook-9-5].

Embedding and indexing cost under 500 euros for both collections; the vector index adds about 2 gigabytes to the relational engine's memory [@pix-handbook-9-6].

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| A workload outgrows its extension | Limits in the recommendation; monthly report of vectors and queries |
| Recall drifts after a model or data change | Monthly recall against exact search; evaluation set per workload |
| Metadata in the index falls behind its source | Freshness targets per field; deletion within 24 hours |

: Risks {#tbl-risks}

# What the Index Did Not Know {#sec-index-did-not-know}

*Added on 15 September 2028. Sections 1 to 9 stay as approved in November 2027.*

On Tuesday, 5 September 2028, three months after the whole library opened, store staff in one country reported that the assistant quoted an old procedure for returning electrical goods. The procedure had been replaced on 22 August. The new document was in the index; so was the old one. The collaboration suite marked the old version as superseded but did not delete it. The index rule from the pilot, tightened after the incident in March, excluded drafts and documents without a status, not superseded versions. Both versions scored almost equally, and the reranker preferred the older one, which was longer [@pix-handbook-9-6] [@pix-assumptions].

The proof measured recall against exact search. Exact search would have found both versions too: recall measures whether the index finds what is similar, not whether what it finds is still valid. @tbl-workloads listed the filters a user needs and left out the one every procedure needs: its status. In March the HR drafts had shown that a document's state matters; the fix then closed one gap, a missing status, and superseded versions, which still said approved, stayed in the index.

| Change | Since |
| :--- | :--- |
| Document status and validity dates added to the passage metadata; superseded documents filtered out at query time | 7 September 2028 |
| The pipeline deletes passages of documents that become superseded, within the 15-minute freshness target | 12 September 2028 |
| A test question for each recently changed procedure in the evaluation set | 14 September 2028 |
| The governance office asked to define every document state that may be retrieved, not only drafts | 15 September 2028 |

: What changed after the superseded procedure [@pix-handbook-9-6] [@pix-assumptions] {#tbl-status-changes}

The governance office's rule now sits in its policy for knowledge sources, as the data governance cases record.
