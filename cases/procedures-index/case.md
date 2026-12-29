---
title: Thirty-eight thousand procedures for the store assistant
summary: The store assistant moves from twelve topics to the whole procedures library. Where its vectors live, how 38,000 documents become a permission-aware index, and the two failures in which the index did exactly what it was told, once with a forgotten group and once with a superseded procedure.
source:
  title: Data Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch21-retrieval-over-enterprise-storage.qmd
  section: "9.6, 21.6"
---
# Thirty-eight thousand procedures for the store assistant

This is the brief the data architects work from. Facts marked *(handbook 21.6)* or similar come from the
section of the *Data Architecture Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's store assistant has answered employees since 2026 from twelve topics, as the AI
systems architecture cases tell. In 2027 the group decided to open it to the whole procedures library:
about 38,000 documents in the collaboration suite's 14 shared drives and in two older file shares, on
food safety, returns, cash handling, safety at work and equipment *(handbook 21.6)*. At the same time
the app team wanted visual product search over about 240,000 product variants *(handbook 9.6)*. This
case follows the storage and indexing layer, from the choice of a vector store in November 2027 to the
library's first months in all stores. The assistant's retrieval and answer quality belong to the AI
systems architecture cases; the policy on which documents may be retrieved belongs to the data
governance cases.

## 2. Business context and drivers

- **A library nobody reads.** Employees phone regional offices for rules that the library already
  holds *(assumed)*.
- **Two vector workloads at once.** Both had to start within three months *(handbook 9.6)*.
- **Permissions as in the drives.** An employee may see in an answer only what they could open in the
  drive *(handbook 21.6)*.
- **Personal data.** Excluded from the index, and deletions applied within 24 hours *(handbook 21.6)*.
- **Fresh rules.** A changed procedure reaches answers within 15 minutes *(handbook 21.6)*.

## 3. Current state

| Area | November 2027 |
| --- | --- |
| Library | About 38,000 documents: 14 shared drives and two older file shares *(handbook 21.6)* |
| Assistant | Twelve topics on curated pages; employees sign in on shared devices with their own staff account since the store access rollout *(assumed)* |
| Engines | A relational engine with a vector extension; a search engine with vector fields *(handbook 9.6)* |
| Permissions | Groups per drive in the collaboration suite; never reviewed as a whole *(assumed)* |
| Personal data in the library | Unknown before the scan *(assumed)* |

## 4. The problem

*Where should the vectors live, and how does a library built for people browsing become an index that
answers in seconds without showing anyone more than they may see?* An index makes findable what was
only reachable. Every forgotten permission and every old version becomes an answer.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Good retrieval | Recall at 10 against exact search | At least 0.95 *(assumed)* |
| Fast answers | Retrieval latency, 99th percentile, with filters | Under 150 ms *(assumed)* |
| Fresh | Edits in the drives reach the index, 95th percentile | 15 minutes *(handbook 21.6)* |
| Permissions | Access fields synced from the drives | Every five minutes *(handbook 21.6)* |
| Deletion | Source deletion reaches the index | Within 24 hours *(handbook 21.6)* |
| No more engines | New engines | None, unless a limit is reached *(assumed)* |

## 6. Scope

**In scope:** the choice of stores for both vector workloads; the index of the procedures library: its
sources, extraction, metadata, permissions and freshness; the first incidents.

**Out of scope:** the assistant's prompts, models and answer evaluation; the rule on retrievable document
states, which governance owns; visual search beyond its store.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of store operations | Answers employees can act on | Sponsor (A) |
| Data architect, search and AI | One design for both vector workloads | Authors the documents (R) |
| Store assistant team | Retrieval that its evaluation trusts | Consumer (C) |
| Owners of the 14 drives | Their documents found, and only by the right people | Own sources and permissions (A per drive) |
| Data governance office | Which documents may be retrieved | Owns the policy for knowledge sources (A) |
| Data protection officer | No personal data in answers | Approves the scan (A) |
| Lead of the data platform team | No new engine without a reason | Consulted (C) |

## 8. Requirements

1. Choose where the vectors of both workloads live.
2. Describe the data of the procedures index: sources, passages, metadata, permissions, flows and
   lifecycle.
3. Learn from the first incident in the pilot.

## 9. Constraints

- Both workloads start within three months *(handbook 9.6)*.
- Permissions follow the drives; the index adds none and removes none *(handbook 21.6)*.
- The pilot runs from 7 February to 30 April 2028; the whole library opens on 1 June 2028
  *(assumed, as in the data governance cases)*.

## 10. Assumptions and open questions

The calendar, the targets, the scores and some incident details are illustrative; `assumptions.yaml`
lists them.

## 11. What is asked of the architects

1. A **technology evaluation** of the vector stores.
2. A **data architecture** of the procedures index.
3. A **postmortem** of the pilot's incident.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology evaluation | Requirement 1 |
| Data architecture | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Vectors placed where their data already lived, in two engines, rather than in one dedicated vector
  database; a dedicated store becomes an option above 50 million vectors or 500 queries a second
  *(handbook 9.6)*.
- A managed search index with custom extraction and permission sync, rather than a ready-made enterprise
  search product that extracted tables poorly *(handbook 21.6)*.
- The two older file shares are scanned nightly, with a freshness of a day *(handbook 21.6)*.

## What happened

- **A group nobody removed.** Six weeks into the pilot, an answer cited an unannounced HR draft on shift
  allowances. A group "all staff, temporary" had given every employee read access to the drive for
  months; the assistant made about 230 drafts findable in seconds *(handbook 21.6)*.
- **An old procedure that scored higher.** Three months after the whole library opened, the assistant
  quoted a procedure for returning electrical goods that had been replaced two weeks earlier. Both
  versions were in the index *(handbook 9.6)*.
- **Later.** Neither workload came near the limits for a dedicated store in its first year; visual
  search was used in about 6 % of app sessions in its first quarter *(handbook 9.6)*.

## Provenance

The facts come from Sections 9.6 and 21.6 of the *Data Architecture Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html)
- *Solutions architecture cases*: [Enterprise knowledge assistant](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/knowledge-assistant/index.html)
- *Data governance cases*: [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html)
- *Data engineering cases*: [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html)
