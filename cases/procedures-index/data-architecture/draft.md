# Data Architecture: The Procedures Index

*From 38,000 documents in 14 drives and two file shares to a permission-aware index of 410,000 passages*

2028-09-15
<a id="sec-scope"></a>

# Scope

This document describes the data of the index behind the store assistant: the documents it reads, the passages it holds, the fields that decide who may see a passage, and the flows that keep it current. It covers about **38,000 documents** in the collaboration suite's **14 shared drives** and **two older file shares** [1]. The assistant's prompts, models and answer quality are outside it, as are the product vectors of visual search.

The requirements: a freshness of 15 minutes for changes, permissions as in the drives, personal data excluded, and deletions applied within 24 hours [1].

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

The index owns nothing it can't rebuild. Documents, their status and their permissions belong to the drive owners; the index holds derived passages and copied access fields [2].

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Data protection | 1 | Data protection officer | Data architect, search and AI |
| Store operations | 6 | Data architect, search and AI, Head of store operations, Owner of each drive, Store assistant team | Data architect, search and AI, Data governance office, Lead of the data platform team, Store assistant team |
| **Total** | **7** |  |  |

<a id="sec-conceptual_model"></a>

# Conceptual Model

<a id="fig-index-model"></a>

![A drive holds zero or more source documents and grants access to groups. Each source document has one status and is split into zero or more passages. Each passage carries one or more access fields copied from its drive's groups. A source document may have one exclusion record if the personal data scan excluded it. Evaluation questions, in the catalog below, are not drawn.](draft_files/diagram-1.svg)

Figure 1. Entity-relationship diagram: Documents, passages and the fields that filter them

Version 1.0 read only approved documents, but treated a document without a status as approved. The HR drive carried no status metadata, so its drafts passed by default. Version 1.1, after the HR drafts, rejects every document without a status; it still stored no state on the passage. A superseded version keeps its status, approved, and carries a superseded mark and validity dates that no rule read. Only version 1.2 reads them and stores the status and validity dates on every passage. The March fix was too narrow: it answered the gap that had caused the incident and left superseded versions in the index until September [3] [1].

<a id="sec-volumes"></a>

## Volumes

<a id="tbl-volumes"></a>**Table 2.** Volumes; indexed, excluded, failed and not indexed add up to documents read [1] [4]

| Measure | First full run, January 2028 | September 2028 |
| :--- | :--- | :--- |
| Documents read | About 38,000 | About 38,600 |
| Failed | About 760, fixed by owners within a month | About 40 |
| Excluded for personal data | About 440 | About 450 |
| Not indexed: no status, or superseded | None: drafts were not read, and documents without a status passed | About 1,210 |
| Documents indexed | About 36,800 | About 36,900 |
| Of which redacted | About 800 | About 810 |
| Passages | About 410,000 | About 411,000 |

<a id="tbl-data-catalog"></a>**Table 3.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Access field | Store operations | Owner of each drive | Lead of the data platform team |
| Document status | Store operations | Owner of each drive | Data governance office |
| Drive | Store operations | Head of store operations | Lead of the data platform team |
| Evaluation question | Store operations | Store assistant team | Data architect, search and AI |
| Exclusion record | Data protection | Data protection officer | Data architect, search and AI |
| Passage | Store operations | Data architect, search and AI | Store assistant team |
| Source document | Store operations | Owner of each drive | Data architect, search and AI |

<a id="tbl-data-classification"></a>**Table 4.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Access field | Confidential | Collaboration suite groups (copied every five minutes) | As the passage | Timeliness, Accuracy |
| Document status | Internal | Collaboration suite document status | As the source | Validity, Timeliness |
| Drive | Internal | Collaboration suite | As the source | Completeness |
| Evaluation question | Internal | Evaluation set repository | While the procedure is valid | Accuracy |
| Exclusion record | Confidential | Indexing pipeline log | Two years | Completeness |
| Passage | Internal | Search index (derived) | Until its document is deleted or superseded; rebuilt from sources | Accuracy, Timeliness, Consistency |
| Source document | Internal | Collaboration suite drives and two file shares | As the source; the index keeps nothing the source has deleted | Validity, Timeliness |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

<a id="fig-index-flows"></a>

![The 14 shared drives send change feeds every ten minutes and the two file shares are scanned nightly. Both go to extraction, which keeps tables with their headings and scans for personal data, writing exclusions to a log. Extraction writes passages with metadata to the index. A permission sync copies the drives' groups every five minutes into the index's access fields. The store assistant queries the index with the employee's groups.](draft_files/diagram-2.svg)

Figure 2. Data flow diagram: Procedures flow from drives into a permission-aware index

The managed search index serves hybrid search with filters; a custom extraction step keeps tables with their headings, because the ready-made product tested in November 2027 extracted them poorly [1]. At query time the assistant sends the signed-in employee's groups, country and store format; the index returns only passages whose access fields match one of the groups and, since version 1.2, whose document is approved and valid today [5].

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

Countries, store formats and roles come from the store master data; groups come from the collaboration suite's directory. The index copies neither as a source: a group renamed in the directory reaches the access fields within five minutes [5].

<a id="sec-data_quality"></a>

# Data Quality

<a id="tbl-quality"></a>**Table 5.** Quality checks by version [1] [3]

| Check | Rule | Since |
| :--- | :--- | :--- |
| Extraction | Tables keep their headings; checked per document type on a sample each month | 1.0 |
| Failed documents | Reported to the drive owner monthly | 1.0 |
| Count | Documents indexed plus excluded plus failed plus not indexed by status equals documents read, every run | 1.0; status added in 1.1 |
| Recall | At least 0.95 at 10 against exact search, monthly | 1.0 |
| Status | No passage of a draft or of a document without a status (1.1); none of a document that is not approved and valid today (1.2) | 1.1 for missing status, 1.2 for superseded |
| Changed procedures | One evaluation question per procedure changed in the last 90 days | 1.2 |

<a id="sec-metadata"></a>

# Metadata

Each passage carries its document identifier and version, country, store format, language, class, access fields and, since version 1.2, status and validity dates [2]. Each index records its embedding model, distance measure and dimensions, so a change of model is a rebuild, not a mix [6].

<a id="sec-security_and_classification"></a>

# Security and Classification

**The index adds no permission and removes none.** It copies the drives' read groups every five minutes and filters on them at query time [5]. That is the requirement, and it is also the risk: whatever a drive grants by mistake, the index serves. In the pilot an old group, "all staff, temporary", gave every employee read access to the whole HR procedures drive, and the assistant made about 230 drafts findable in seconds [1].

Since version 1.1, with the date each control went live:

- a document without a status is never indexed, whatever its permissions, and drafts are never read, since 24 March 2028 [1];
- the HR drafts live in a separate drive outside the index, since 23 March 2028 [1];
- the owners of the 14 drives review their permissions every month, with the list of groups the index holds for their drive, since the first review on 30 April 2028 [1];
- a new group that grants read access to all staff raises an alert, and the index syncs it only after the drive owner confirms it, since 28 April 2028 [4].

Personal data is scanned before indexing: about 440 documents excluded and about 800 redacted on the first run [1].

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

<a id="tbl-lifecycle"></a>**Table 6.** What each change in a source does to the index

| Event in the source | In the index | Target |
| :--- | :--- | :--- |
| Edit in a drive | Passages of the document replaced | 15 minutes, 95th percentile; about 12 measured [1] |
| Edit in a file share | Passages replaced | One day [1] |
| Deletion | Passages deleted | 24 hours; under one hour in practice [1] |
| Permission change | Access fields replaced | Five minutes [1] |
| Document superseded | Passages deleted; filtered at query time until then | 15 minutes (since 1.2) [3] |
| Document returned to draft, or its status removed | Passages deleted | 15 minutes (since 1.1) |

The first full run took about nine hours; a rebuild from sources is the recovery for a lost or corrupted index [1].

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

The index reads the collaboration suite through its change feeds and directory interface, the file shares through a nightly scan, and serves the assistant through the search service's query interface. The collaboration suite's document status is read with each change; a missing status rejects the document since version 1.1, and the superseded mark and validity dates are read since version 1.2. The data governance office's policy for knowledge sources defines which states may be retrieved, and this document implements it [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 21.6: Worked Example — Indexing the Procedures Library for an Assistant*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch21-retrieval-over-enterprise-storage.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 21.1: Indexers over Object and File Storage*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch21-retrieval-over-enterprise-storage.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 9.6: Worked Example — Choosing a Vector Store*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch09-vector-databases-and-indexes.qmd
4. DocForge data architecture examples (2026). *Thirty-eight thousand procedures for the store assistant: illustrative assumptions (cases/procedures-index/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 21.3: Permission-Aware Retrieval*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch21-retrieval-over-enterprise-storage.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 9.5: Vector Indexes at Scale*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch09-vector-databases-and-indexes.qmd
