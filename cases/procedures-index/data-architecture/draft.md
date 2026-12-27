---
title: "Data Architecture: The Procedures Index"
doc_type: data-architecture
subtitle: "From 38,000 documents in 14 drives and two file shares to a permission-aware index of 410,000 passages"
organisation: "Quillmere Retail Group, store assistant"
language: en
date: "2028-09-15"
diagram_style: classic
data:
  entities: "data/entities.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Data architect, search and AI"
  reviewers:
    - "Lead of the data platform team"
    - "Store assistant team"
    - "Data protection officer"
    - "Data governance office"
  approvers:
    - "Head of store operations"
  history:
    - version: "1.0.0"
      date: "2028-01-26"
      author: "Data architect, search and AI"
      changes: "Sources, extraction, passages, access fields, freshness and deletion for the pilot of 7 February 2028"
    - version: "1.1.0"
      date: "2028-04-07"
      author: "Data architect, search and AI"
      changes: "After the HR drafts of 22 March 2028: a document without a status is never indexed; HR drafts in a drive outside the index; monthly review of the 14 drives' permissions and an alert on groups granting all staff, both due by 30 April; indexed group list shown to drive owners"
    - version: "1.2.0"
      date: "2028-09-15"
      author: "Data architect, search and AI"
      changes: "After the superseded procedure of 5 September 2028: document status and validity dates in the passage metadata; superseded documents filtered at query time and their passages deleted within 15 minutes"
---

# Scope {#sec-scope}

This document describes the data of the index behind the store assistant: the documents it reads, the passages it holds, the fields that decide who may see a passage, and the flows that keep it current. It covers about **38,000 documents** in the collaboration suite's **14 shared drives** and **two older file shares** [@pix-handbook-21-6]. The assistant's prompts, models and answer quality are outside it, as are the product vectors of visual search.

The requirements: a freshness of 15 minutes for changes, permissions as in the drives, personal data excluded, and deletions applied within 24 hours [@pix-handbook-21-6].

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

The index owns nothing it can't rebuild. Documents, their status and their permissions belong to the drive owners; the index holds derived passages and copied access fields [@pix-handbook-21-1].

<!-- data-ownership -->

# Conceptual Model {#sec-conceptual_model}

```diagram
type: er-diagram
id: fig-index-model
title: "Documents, passages and the fields that filter them"
alt: "A drive holds zero or more source documents and grants access to groups. Each source document has one status and is split into zero or more passages. Each passage carries one or more access fields copied from its drive's groups. A source document may have one exclusion record if the personal data scan excluded it. Evaluation questions, in the catalog below, are not drawn."
entities:
  - {id: drv, name: drive, attributes: ["PK drive_id", "owner", "groups with read access"], at: [0, 0]}
  - {id: doc, name: source_document, attributes: ["PK document_id, version", "FK drive_id", "country, format, language"], at: [0, 1]}
  - {id: st, name: document_status, attributes: ["PK document_id, version", "status: draft or approved", "superseded_by, valid_from, valid_to"], at: [1, 2]}
  - {id: exc, name: exclusion_record, attributes: ["PK exclusion_id", "FK document_id", "reason: personal data or failed"], at: [0, 2]}
  - {id: psg, name: passage, attributes: ["PK passage_id", "FK document_id", "text with table headings", "vector, model, dimensions"], at: [1, 1]}
  - {id: acc, name: access_field, attributes: ["PK passage_id, group identifier", "synced_at"], at: [1, 0]}
relations:
  - {from: drv, to: doc, from_cardinality: one, to_cardinality: zero-or-many, label: holds}
  - {from: doc, to: st, from_cardinality: one, to_cardinality: one, label: has}
  - {from: doc, to: exc, from_cardinality: one, to_cardinality: zero-or-one, label: excluded by}
  - {from: doc, to: psg, from_cardinality: one, to_cardinality: zero-or-many, label: split into}
  - {from: psg, to: acc, from_cardinality: one, to_cardinality: one-or-many, label: filtered by}
```

Version 1.0 read only approved documents, but treated a document without a status as approved. The HR drive carried no status metadata, so its drafts passed by default. Version 1.1, after the HR drafts, rejects every document without a status; it still stored no state on the passage. A superseded version keeps its status, approved, and carries a superseded mark and validity dates that no rule read. Only version 1.2 reads them and stores the status and validity dates on every passage. The March fix was too narrow: it answered the gap that had caused the incident and left superseded versions in the index until September [@pix-handbook-9-6] [@pix-handbook-21-6].

## Volumes {#sec-volumes}

| Measure | First full run, January 2028 | September 2028 |
| :--- | :--- | :--- |
| Documents read | About 38,000 | About 38,600 |
| Failed | About 760, fixed by owners within a month | About 40 |
| Excluded for personal data | About 440 | About 450 |
| Not indexed: no status, or superseded | None: drafts were not read, and documents without a status passed | About 1,210 |
| Documents indexed | About 36,800 | About 36,900 |
| Of which redacted | About 800 | About 810 |
| Passages | About 410,000 | About 411,000 |

: Volumes; indexed, excluded, failed and not indexed add up to documents read [@pix-handbook-21-6] [@pix-assumptions] {#tbl-volumes}

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

```diagram
type: dataflow
id: fig-index-flows
orientation: portrait
title: "Procedures flow from drives into a permission-aware index"
alt: "The 14 shared drives send change feeds every ten minutes and the two file shares are scanned nightly. Both go to extraction, which keeps tables with their headings and scans for personal data, writing exclusions to a log. Extraction writes passages with metadata to the index. A permission sync copies the drives' groups every five minutes into the index's access fields. The store assistant queries the index with the employee's groups."
elements:
  - {id: drv, kind: external, label: "14 shared drives", at: [0, 0]}
  - {id: shr, kind: external, label: "2 file shares", at: [0, 2]}
  - {id: ext, kind: process, label: "1. Extraction and scan", at: [1, 1]}
  - {id: log, kind: store, label: "D1 Exclusion log", at: [1, 2]}
  - {id: perm, kind: process, label: "2. Permission sync", at: [2, 0]}
  - {id: idx, kind: store, label: "D2 Index: passages", at: [2, 1]}
  - {id: qry, kind: process, label: "3. Query with filters", at: [3, 1]}
  - {id: asst, kind: external, label: "Store assistant", at: [3, 2]}
relations:
  - {from: drv, to: ext, label: "Change feed, 10 min"}
  - {from: shr, to: ext, label: "Nightly scan"}
  - {from: ext, to: log, label: "Exclusions"}
  - {from: ext, to: idx, label: "Passages, metadata"}
  - {from: drv, to: perm, label: "Groups"}
  - {from: perm, to: idx, label: "Access fields, 5 min"}
  - {from: idx, to: qry, label: "Candidates"}
  - {from: qry, to: asst, label: "Permitted, valid passages"}
```

The managed search index serves hybrid search with filters; a custom extraction step keeps tables with their headings, because the ready-made product tested in November 2027 extracted them poorly [@pix-handbook-21-6]. At query time the assistant sends the signed-in employee's groups, country and store format; the index returns only passages whose access fields match one of the groups and, since version 1.2, whose document is approved and valid today [@pix-handbook-21-3].

# Master and Reference Data {#sec-master_and_reference_data}

Countries, store formats and roles come from the store master data; groups come from the collaboration suite's directory. The index copies neither as a source: a group renamed in the directory reaches the access fields within five minutes [@pix-handbook-21-3].

# Data Quality {#sec-data_quality}

| Check | Rule | Since |
| :--- | :--- | :--- |
| Extraction | Tables keep their headings; checked per document type on a sample each month | 1.0 |
| Failed documents | Reported to the drive owner monthly | 1.0 |
| Count | Documents indexed plus excluded plus failed plus not indexed by status equals documents read, every run | 1.0; status added in 1.1 |
| Recall | At least 0.95 at 10 against exact search, monthly | 1.0 |
| Status | No passage of a draft or of a document without a status (1.1); none of a document that is not approved and valid today (1.2) | 1.1 for missing status, 1.2 for superseded |
| Changed procedures | One evaluation question per procedure changed in the last 90 days | 1.2 |

: Quality checks by version [@pix-handbook-21-6] [@pix-handbook-9-6] {#tbl-quality}

# Metadata {#sec-metadata}

Each passage carries its document identifier and version, country, store format, language, class, access fields and, since version 1.2, status and validity dates [@pix-handbook-21-1]. Each index records its embedding model, distance measure and dimensions, so a change of model is a rebuild, not a mix [@pix-handbook-9-5].

# Security and Classification {#sec-security_and_classification}

**The index adds no permission and removes none.** It copies the drives' read groups every five minutes and filters on them at query time [@pix-handbook-21-3]. That is the requirement, and it is also the risk: whatever a drive grants by mistake, the index serves. In the pilot an old group, "all staff, temporary", gave every employee read access to the whole HR procedures drive, and the assistant made about 230 drafts findable in seconds [@pix-handbook-21-6].

Since version 1.1, with the date each control went live:

- a document without a status is never indexed, whatever its permissions, and drafts are never read, since 24 March 2028 [@pix-handbook-21-6];
- the HR drafts live in a separate drive outside the index, since 23 March 2028 [@pix-handbook-21-6];
- the owners of the 14 drives review their permissions every month, with the list of groups the index holds for their drive, since the first review on 30 April 2028 [@pix-handbook-21-6];
- a new group that grants read access to all staff raises an alert, and the index syncs it only after the drive owner confirms it, since 28 April 2028 [@pix-assumptions].

Personal data is scanned before indexing: about 440 documents excluded and about 800 redacted on the first run [@pix-handbook-21-6].

# Retention and Lifecycle {#sec-retention_and_lifecycle}

| Event in the source | In the index | Target |
| :--- | :--- | :--- |
| Edit in a drive | Passages of the document replaced | 15 minutes, 95th percentile; about 12 measured [@pix-handbook-21-6] |
| Edit in a file share | Passages replaced | One day [@pix-handbook-21-6] |
| Deletion | Passages deleted | 24 hours; under one hour in practice [@pix-handbook-21-6] |
| Permission change | Access fields replaced | Five minutes [@pix-handbook-21-6] |
| Document superseded | Passages deleted; filtered at query time until then | 15 minutes (since 1.2) [@pix-handbook-9-6] |
| Document returned to draft, or its status removed | Passages deleted | 15 minutes (since 1.1) |

: What each change in a source does to the index {#tbl-lifecycle}

The first full run took about nine hours; a rebuild from sources is the recovery for a lost or corrupted index [@pix-handbook-21-6].

# Integration and Interoperability {#sec-integration_and_interoperability}

The index reads the collaboration suite through its change feeds and directory interface, the file shares through a nightly scan, and serves the assistant through the search service's query interface. The collaboration suite's document status is read with each change; a missing status rejects the document since version 1.1, and the superseded mark and validity dates are read since version 1.2. The data governance office's policy for knowledge sources defines which states may be retrieved, and this document implements it [@pix-handbook-21-1].
