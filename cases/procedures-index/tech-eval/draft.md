# Technology Evaluation: Where the Vectors Live

*Visual product search and the procedures library, three designs and a proof on both workloads*

2028-09-15
<a id="sec-context_and_question"></a>

# Context and Question

The retailer has two new vector workloads. Visual product search in the app needs similarity over about **240,000 product variants**, with filters on stock, size and country. The store assistant, opened to the whole procedures library, needs retrieval over about **38,000 documents** split into about **410,000 passages**, with filters on country, store format and the employee's role. Both must start within three months [1].

The platform team supports a relational engine with a vector extension and a search engine with vector fields [1]. This evaluation chooses where each workload's vectors live. It does not choose the embedding models, which the assistant and app teams evaluate.

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-workloads"></a>

# The Workloads

<a id="tbl-workloads"></a>**Table 1.** Two workloads that need different things [1] [2]

| | Visual product search | Procedures library |
| :--- | :--- | :--- |
| Vectors | One multimodal vector per variant, about 240,000 | About 410,000 passages |
| Filters | Live stock, size, country | Country, store format, role, permissions per drive |
| Changes | Stock changes by the second; vectors when a product changes | Edits in the drives, within 15 minutes |
| Text search beside vectors | No | Yes: procedure numbers and product names need exact terms |
| Latency, 99th percentile | Under 50 ms | Under 150 ms with rerank |

Filters decide this choice more than vectors do. Product filters read live stock; procedure filters read permissions. A vector store that holds copies of either must keep those copies current [3].

<a id="sec-options"></a>

# Evaluated Options

<a id="tbl-options"></a>**Table 2.** The three designs [1]

| Design | Products | Procedures | Main concern |
| :--- | :--- | :--- | :--- |
| Dedicated vector database for both | Vectors with metadata copies | Passages and vectors | New engine, metadata synchronization |
| Extensions of existing stores | Relational engine with vector index | Search engine with hybrid search | Scale limits in future |
| One search engine for both | Search engine | Search engine | Product filters on live stock |

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

The weights were agreed on 3 November 2027, before the proof. Recall at 10 of at least 0.95 against exact search is a constraint for every option, not a criterion [4] [2].

<a id="tbl-criteria"></a>**Table 3.** Criteria and weights

| Criterion | Weight | What a 5 means |
| :--- | :--- | :--- |
| Product search with filters on live stock | 20 | Filters on ordinary columns, no copy of stock |
| Procedure retrieval with hybrid search and permissions | 25 | Terms, vectors and permission filters in one query |
| Operational effort and engines | 20 | No new engine |
| Headroom for growth | 15 | Ten times today's vectors and queries without redesign |
| Cost over three years | 10 | No licence or service cost |
| Start within three months | 10 | Both workloads live by February 2028 |

<a id="sec-proof"></a>

# The Proof

From 8 to 19 November 2027, two engineers loaded both collections into the designs of option 2, and products into the search engine of option 3. The dedicated database was assessed from its documentation and a one-day test with products only; its scores for procedures and its recall rest on documentation, not on measurement [2].

<a id="tbl-proof"></a>**Table 4.** Proof results for option 2; the first months in production confirmed them [1]

| Measure | Products (relational) | Procedures (search engine) |
| :--- | :--- | :--- |
| Vectors | 240,000, one multimodal vector per variant | 410,000 passages |
| Index | HNSW, 8-bit quantization | HNSW, 8-bit quantization, plus BM25 |
| Recall at 10 against exact search | 0.97 | 0.98 |
| Latency, 99th percentile, with filters | 18 ms | 45 ms, plus 60 ms rerank |
| Additional engines | None | None |

Products in the search engine reached a recall of 0.96, but stock filters needed a copy of stock in the index, refreshed every minute. A product sold out in the last minute could still be shown [2].

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Dedicated vector database for both | Extensions of existing stores | One search engine for both |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Product search with filters on live stock | Functional Suitability | 20% | 3 | 5 | 2 |
| Procedure retrieval with hybrid search and permissions | Functional Suitability | 25% | 3 | 5 | 5 |
| Operational effort and engines | Maintainability | 20% | 2 | 5 | 4 |
| Headroom for growth | Performance Efficiency | 15% | 5 | 2 | 4 |
| Cost over three years | Cost | 10% | 3 | 5 | 4 |
| Start within three months | Time | 10% | 3 | 5 | 4 |
| **Weighted Total** |  |  | 3.10 | **4.55** | 3.85 |
| **Rank** |  |  | 3 | **1** | 2 |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

<a id="tbl-sensitivity"></a>**Table 6.** Weighted scores under five weight sets

| Weight set | Dedicated | Extensions | One search engine |
| :--- | :--- | :--- | :--- |
| Agreed | 3.10 | **4.55** | 3.85 |
| Equal weights | 3.17 | **4.50** | 3.83 |
| Procedures first (10/40/20/10/10/10) | 3.00 | **4.70** | 4.20 |
| Growth first (15/20/15/30/10/10) | 3.45 | **4.10** | 3.90 |
| Growth above all (10/15/10/45/10/10) | 3.80 | 3.65 | **3.95** |

The extensions lose only when growth weighs almost half. Growth is the one thing a decision can postpone: if either workload exceeds a limit, its vectors move, and the limits are written into the recommendation.

<a id="sec-recommendation"></a>

# Recommendation

**Extensions of existing stores: product vectors in the relational engine, procedure passages in the search engine** [1].

<a id="fig-choice"></a>

![Product variants and stock live in the relational engine, which holds the vector index beside them and serves visual search in the app. The procedures library is indexed into the search engine, which runs hybrid search with permission filters for the store assistant.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Vectors placed where their data already lived

- Product filters use ordinary columns and joins beside stock; no copy of stock exists [1].
- Procedure retrieval runs terms, vectors and permission filters in one query [3].
- **A dedicated store is recorded as an option if either workload exceeds 50 million vectors or 500 queries a second** [1].
- The embedding model, distance measure and dimensions are recorded with each index; recall is measured against exact search every month [5].

Embedding and indexing cost under 500 euros for both collections; the vector index adds about 2 gigabytes to the relational engine's memory [1].

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 7.** Risks

| Risk | Mitigation |
| :--- | :--- |
| A workload outgrows its extension | Limits in the recommendation; monthly report of vectors and queries |
| Recall drifts after a model or data change | Monthly recall against exact search; evaluation set per workload |
| Metadata in the index falls behind its source | Freshness targets per field; deletion within 24 hours |

<a id="sec-index-did-not-know"></a>

# What the Index Did Not Know

*Added on 15 September 2028. Sections 1 to 9 stay as approved in November 2027.*

On Tuesday, 5 September 2028, three months after the whole library opened, store staff in one country reported that the assistant quoted an old procedure for returning electrical goods. The procedure had been replaced on 22 August. The new document was in the index; so was the old one. The collaboration suite marked the old version as superseded but did not delete it. The index rule from the pilot, tightened after the incident in March, excluded drafts and documents without a status, not superseded versions. Both versions scored almost equally, and the reranker preferred the older one, which was longer [1] [2].

The proof measured recall against exact search. Exact search would have found both versions too: recall measures whether the index finds what is similar, not whether what it finds is still valid. [Table 1](#tbl-workloads) listed the filters a user needs and left out the one every procedure needs: its status. In March the HR drafts had shown that a document's state matters; the fix then closed one gap, a missing status, and superseded versions, which still said approved, stayed in the index.

<a id="tbl-status-changes"></a>**Table 8.** What changed after the superseded procedure [1] [2]

| Change | Since |
| :--- | :--- |
| Document status and validity dates added to the passage metadata; superseded documents filtered out at query time | 7 September 2028 |
| The pipeline deletes passages of documents that become superseded, within the 15-minute freshness target | 12 September 2028 |
| A test question for each recently changed procedure in the evaluation set | 14 September 2028 |
| The governance office asked to define every document state that may be retrieved, not only drafts | 15 September 2028 |

The governance office's rule now sits in its policy for knowledge sources, as the data governance cases record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 9.6: Worked Example — Choosing a Vector Store*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch09-vector-databases-and-indexes.qmd
2. DocForge data architecture examples (2026). *Thirty-eight thousand procedures for the store assistant: illustrative assumptions (cases/procedures-index/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 9.4: Hybrid Search and Filters*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch09-vector-databases-and-indexes.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 9.2: Index Algorithms*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch09-vector-databases-and-indexes.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 9.5: Vector Indexes at Scale*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch09-vector-databases-and-indexes.qmd
