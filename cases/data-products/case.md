---
title: Twelve data products and a feed that went quiet
summary: After the lakehouse, analysts still wait weeks for data. The architecture of the first twelve data products in four domains, a readiness review that checked each product alone, and the two failures that sat between products and between sources.
source:
  title: Data Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch15-data-mesh-fabric-data-products.qmd
  section: "15.6, 22.6"
---
# Twelve data products and a feed that went quiet

This is the brief the lead data architect works from. Facts marked *(handbook 15.6)* or similar come
from the section of the *Data Architecture Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group has run one lakehouse since January 2028, and all three divisions have reported from it since August 2028, with about 2,400 tables
*(handbook 15.6; date assumed)*. Analysts still ask the central platform team for new data and wait
weeks. Available stock, owned by Supply Chain, has been a data product since 2025; nothing else is
*(handbook 15.6)*. The chief data officer wants products with owners in the four domains: Commerce,
Merchandising, Supply Chain and Finance. This case follows the first twelve products from the review of
questions in February 2028 to the rule for shared measures added in May 2029.

## 2. Business context and drivers

- **Weeks of waiting.** A first data set for a new question takes about eleven weeks *(handbook 15.6)*.
- **A central team that cannot scale.** Fourteen people in the platform team; about 30 data engineers
  work in the domains *(handbook 15.6)*.
- **Four definitions of net sales** in the old reports, which differed by up to 2.7 % *(Data
  Engineering Handbook, 15.6)*.
- **Forty stores on a separate feed.** Point-of-sale data from the 40 acquired stores comes through
  a separate integration, in hourly files: their newer till model still exports files *(handbook 22.6;
  till model assumed)*.

## 3. Current state

| Area | February 2028 |
| --- | --- |
| Platform | One lakehouse, live since January 2028, with one catalog; the three divisions move onto it until August 2028, about 2,400 tables in all *(handbook 15.6)* |
| Data products | One: available stock *(handbook 15.6)* |
| Ownership | Domains own their systems; nobody owns a data set for others *(assumed)* |
| Quality monitoring | Pipeline failures, and row counts on whole tables *(handbook 22.6)* |
| Metrics | One definition per metric in the semantic layer, for reports that use it *(assumed)* |

## 4. The problem

*Which data products should the domains build first, on which common architecture, and what must a
product prove before others depend on it?* The question is not how to publish a table. It is how a
consumer can trust a product that a team they never meet owns, and what the platform must check so that
nobody has to.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Faster data | Time to a first product for a new question | About three weeks *(handbook 15.6)* |
| Cover real needs | Top 50 questions answered by products | All, by the end of the second year *(assumed)* |
| Owned | Products with a named owner and a contract | All *(handbook 15.6)* |
| Visible health | Freshness, completeness and consumers shown in the catalog | All live products *(handbook 15.6)* |
| One meaning | Measures named in the glossary taken from the semantic layer's metric or reconciled against it | All *(handbook 15.6)* |

## 6. Scope

**In scope:** the choice of the first products, their reference architecture, the readiness review of
the first three to go live, and the failures that followed.

**Out of scope:** the definitions themselves, which the data governance office owns; the pipelines'
code, which the domains write; available stock, which already existed.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief data officer | Products with owners | Sponsor (A) |
| Lead data architect | One architecture for all products | Authors the documents (R) |
| Product owners for data in the domains | A product their consumers trust | Own their products (A for each) |
| Lead of the data platform team | A self-serve path, not a queue | Owns the platform (A) |
| Data governance office | Global rules and the glossary | Owns definitions (A) |
| Head of store operations | Calendar of store opening days | Consulted on monitors (C) |
| Supply Chain, replenishment | Orders based on fresh data | Consumer of sales products (C) |

## 8. Requirements

1. Describe the common architecture of a data product: ports, contract, policies, observability.
2. Review the first products before they go live, and state what was not ready.
3. Learn from the first failure in production.

## 9. Constraints

- Products run on the lakehouse and its catalog; no product gets its own platform *(handbook 15.6)*.
- Global rules, such as identifiers and classes, come from governance *(handbook 15.6)*.
- About 40 % of the domain engineers' time in the first year *(handbook 15.6)*.

## 10. Assumptions and open questions

The calendar, the readiness items, the monitors' thresholds and the cost of the incident are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architect

1. A **reference architecture** for data products.
2. A **readiness review** for the first three products.
3. A **postmortem** of the first incident.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Reference architecture | Requirement 1 |
| Readiness review | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Products chosen from the top 50 questions, not from the most used tables, took a review of questions
  first and left some heavily used tables without a product *(handbook 15.6)*.
- Each product computes inside its own pipeline, so the semantic layer's single definition does not
  apply to it unless the product reads the metric or reconciles against it *(handbook 15.6)*.
- Monitors per source and per store group need the store service's confirmed calendar of opening
  days, which store operations must keep current *(handbook 22.6)*.

## What happened

- **Two correct products disagreed.** In April 2029 the finance reconciliation found that gross margin
  and online orders differed on net sales by about 2 % for online channels. Each passed its checks; each
  used a different definition *(handbook 15.6)*.
- **A feed went quiet and every job succeeded.** In March 2029 the 40 acquired stores' sales stopped
  arriving for about 26 hours after a certificate change. Load and merge jobs ran and merged nothing;
  dashboards showed a 9 % drop and replenishment over-ordered fresh goods for two days *(handbook 22.6)*.
- **Later.** Nine of the twelve products were live by January 2030, three in pilot; time to a first
  product fell to about three weeks *(handbook 15.6; month assumed)*.

## Provenance

The facts come from Sections 15.6 and 22.6 of the *Data Architecture Handbook*. The four definitions of
net sales are told in the *Data Engineering Handbook*, Section 15.6.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [One view of stock, from strategy to code](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/stock-visibility/index.html)
- *AI systems architecture cases*: [Our best figures were our worst weeks](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/fresh-food-forecast/index.html)
- *Data governance cases*: [Sixty owners and one policy set](https://cesarcastrocuba.github.io/docforge-data-governance/site/governance-office/index.html)
- *Data governance cases*: [Patterns, not people](https://cesarcastrocuba.github.io/docforge-data-governance/site/partner-sharing/index.html)
- *Data engineering cases*: [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html)
