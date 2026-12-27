---
title: A product graph and four thousand fridges
summary: Two questions that a relational table answered badly. Which accessories fit what a customer owns, across several hops, and what four thousand refrigerated cabinets measure every 30 seconds. Two specialized stores, and the two failures in which the store worked and its meaning did not.
source:
  title: Data Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch07-graph-object-and-multi-model-databases.qmd
  section: "7.6, 8.6"
---
# A product graph and four thousand fridges

This is the brief the data architects work from. Facts marked *(handbook 7.6)* or similar come from the
section of the *Data Architecture Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs 220 stores, 180 of its own and 40 of the acquired Vantmoor chain, and a web
shop and app. In 2027 two teams brought the data architects a question that the retailer's relational
databases answered badly. The catalogue team wanted to tell customers which accessories, spare parts
and consumables fit what they own. Store operations wanted the temperatures of every refrigerated
cabinet in one place, with alarms and evidence for inspectors *(handbook 7.6, 8.6)*. This case follows
both from the choice of a store to the first failure that each one met.

## 2. Business context and drivers

- **Returns that did not fit.** Items returned because they did not fit cost about 2.3 million euros a
  year in tools, electronics and appliances *(handbook 7.6)*.
- **Product pages one level deep.** Pages showed at most one level of compatibility *(handbook 7.6)*.
- **Temperatures in 220 places.** Readings sat in files on each store's server, kept for 30 days
  *(handbook 8.6)*.
- **Food safety.** Rules require evidence of temperatures; store staff need an alarm within two minutes
  when a cabinet warms *(handbook 8.6)*.
- **Compressors that fail without warning.** Maintenance wants trends that predict failures
  *(handbook 8.6)*.

## 3. Current state

| Area | Mid-2027 |
| --- | --- |
| Catalogue | About 85,000 active products and 240,000 variants in the relational catalogue *(handbook 7.6)* |
| Compatibility | Supplier spreadsheets, a table of 400,000 "fits" rows, and experienced staff *(handbook 7.6)* |
| Cabinets | About 4,000 cabinets and cold rooms, a reading every 30 seconds: 11.5 million a day *(handbook 8.6)* |
| Readings | Files on each store's server; 30 days *(handbook 8.6)* |
| Engines | One open-source relational engine with extensions, one key-value cache, one search engine, one streaming platform *(assumed)* |
| Warehouse management | An object database inside the warehouse management system *(handbook 7.6)* |

## 4. The problem

*When is a question worth a specialized store, and what must its model say so that the answers keep
their meaning?* A store that is fast on the wrong question costs an engine. A store that is fast on
the right question still fails when an edge or an event means something nobody wrote down.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Compatibility customers can trust | Returns marked "does not fit" in covered categories | About 25 % fewer in the first year *(assumed)* |
| Fast answers | Accessories that fit, 99th percentile | Under 50 ms *(assumed)* |
| Alarms in time | Delay after a cabinet crosses its threshold | Under two minutes *(handbook 8.6)* |
| Evidence | Inspector verifies a day of readings | Without administrator rights *(handbook 8.6)* |
| History | Two years of readings | Under 1 TB *(handbook 8.6)* |

## 6. Scope

**In scope:** the store for compatibility and its model of edges; the store for readings, its retention
and its alarms; the first failure of each.

**Out of scope:** the catalogue as system of record; the warehouse management system's object database,
left alone *(handbook 7.6)*; the alarm panels' hardware.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of merchandising | Fewer returns, pages that sell accessories | Sponsor of the graph (A) |
| Catalogue team lead | One source for compatibility | Owns the edges (R) |
| Category managers | Correct edges in their categories | Review edges (C) |
| Head of store operations | Alarms that staff act on | Sponsor of the readings (A) |
| Food safety manager | Evidence for inspectors | Approves retention (A) |
| Maintenance lead | Trends of compressors | Consumer (C) |
| Data architects | One engine more only where it pays | Author the documents (R) |
| Lead of the data platform team | Engines it can run | Consulted on every new engine (C) |

## 8. Requirements

1. Choose a store for compatibility, with a trial that proves the questions before the engine.
2. Decide where readings are stored, for how long, at which resolution, and where alarms are computed.
3. Learn from the first failure of the readings store in production.

## 9. Constraints

- A new engine needs a decision record and an owner on the platform team *(assumed)*.
- The catalogue stays the system of record for product attributes *(handbook 7.6)*.
- Food safety evidence must be verifiable by inspectors without the operator's help *(handbook 8.6)*.

## 10. Assumptions and open questions

The calendar, the trial figures, the scores and the incident's details are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **technology evaluation** of the stores for compatibility.
2. A **decision record** for the readings.
3. A **postmortem** of the first lost cabinet.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology evaluation | Requirement 1 |
| Decision record | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- A dedicated graph database is one engine more, with flows from the catalogue and orders, for deep
  traversals and algorithms that the relational engine's graph extension could not offer at the expected
  size *(handbook 7.6)*.
- The time-series extension keeps readings in the engine the team knows, with less ingestion headroom
  on peak defrost cycles than a dedicated service *(handbook 8.6)*.
- Raw readings are kept 30 days and aggregates two years; a question about a single reading older than
  30 days cannot be answered *(handbook 8.6)*.

## What happened

- **A charger that did not fit.** Eight months after the graph went live, the app offered a charger
  for a newer drill whose batteries it did not fit. The query followed "replaces" edges in both
  directions. The edge was split in two, and 1,700 edges were reviewed in three weeks *(handbook 7.6)*.
- **A cabinet that warmed in silence.** In August 2028 a store lost a cabinet of seafood worth about
  4,000 euros. The gateway had lost its connection and sent an hour of readings late; the alarm treated
  them as history *(handbook 8.6)*.
- **Later.** Returns marked "does not fit" fell by about 28 % in the covered categories in the graph's
  first year. Maintenance replaced 31 compressors before failure in the readings' first year
  *(handbook 7.6, 8.6)*.

## Provenance

The facts come from Sections 7.6 and 8.6 of the *Data Architecture Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html)
- *Solutions architecture cases*: [Streaming telemetry platform](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/telemetry/index.html)
