---
title: "Business Case: One Lakehouse for Three Divisions"
doc_type: "business-case"
subtitle: "Five Case Model, full business case for retiring the warehouse, the Hadoop cluster and the marketplace warehouse into one platform"
proposal: "Build one cloud lakehouse on open tables and one reporting tool, and retire the three analytical platforms of the own stores, the online division and the marketplace division by October 2028"
stage: "fbc"
sponsor: "Chief data officer"
currency: "EUR thousand"
discount_rate: 8
version: "1.0.0"
status: "Approved"
owner: "Lead data architect"
language: "en"
date: "2027-06-21"
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Lead data architect"
  reviewers:
    - "Lead of the data platform team"
    - "Finance business partner, technology"
    - "Heads of analytics of the three divisions"
    - "Data protection officer"
  approvers:
    - "Executive committee"
  history:
    - version: "1.0.0"
      date: "2027-06-21"
      author: "Lead data architect"
      changes: "Options, six-year appraisal with sensitivities and delivery plan, approved by the executive committee"
---

# Executive Summary {#sec-executive_summary}

Quillmere Retail Group asks the executive committee to fund one cloud lakehouse on open tables, with one catalog and one reporting tool, and to retire the three analytical platforms its divisions use today [@olh-handbook-13-6]. The on-premises warehouse loses hardware support on 28 February 2029; the Hadoop cluster's distribution loses support on 30 June 2029 [@olh-assumptions]. Three copies of sales history give three answers to the same question [@olh-handbook-13-6].

The lakehouse is the only option that meets every critical success factor, and it has the highest net present value of the short list: about **2.0 million euros** over six years against keeping the three platforms, at the group's discount rate of 8% and after a 20% optimism bias on its costs [@olh-assumptions]. The 20% is the group's figure for technology projects, applied by the method of the Green Book's supplementary guidance [@olh-green-book-ob]. It costs about **2.3 million euros** to build over about fourteen months and about **900,000 euros a year** to run [@olh-assumptions]. The value depends on one estimate more than any other, the compute bill of the new platform; the sensitivity table shows by how much.

<!-- standards -->

# Strategic Case {#sec-strategic_case}

The chief data officer has set the platform direction: one cloud lakehouse and one reporting tool [@olh-handbook-11-6] [@olh-handbook-13-6]. Today each division reports from its own platform.

| Platform | Division | What it holds | Why it must change |
| :--- | :--- | :--- | :--- |
| On-premises warehouse, nineteen years old | Own stores | About 48 TB; about 1,900 reports in two tools | Hardware support ends 28 February 2029; licence renewal due [@olh-handbook-11-6] |
| Hadoop cluster from 2016, 46 nodes | Online division | About 370 TB of data, 1.1 PB raw; about 40% unread in 18 months | Distribution support ends 30 June 2029; hardware nine years old [@olh-handbook-12-6] |
| Cloud warehouse | Marketplace division | About 70 TB; its own copies of sales, products and customers | A third copy of history [@olh-handbook-13-6] |

: The three platforms [@olh-handbook-11-6] [@olh-handbook-12-6] [@olh-handbook-13-6] [@olh-assumptions] {#tbl-platforms}

The warehouse and the cluster run at the colocated secondary site, not in the owned primary data centre that the retailer empties by June 2028 [@olh-assumptions]. Two more facts shape the need. The data office found customer data in **340 folders** of the cluster, some of it data that should already have been erased [@olh-handbook-12-6]. And the platform team has fourteen people, who must keep reporting running while they move it [@olh-handbook-13-6].

<!-- spending-objectives -->

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

<!-- options-longlist -->

**How benefits are counted.** Keeping the three platforms is the baseline, with no cost or benefit of its own. For the other options, the benefits are the costs of the baseline that end: the warehouse's licence and hardware support of about 780,000 euros a year [@olh-handbook-11-6], about 610,000 euros a year for the cluster's workloads [@olh-handbook-12-6], about 420,000 euros for the marketplace division's warehouse and 260,000 euros for the warehouse's own report server, the second reporting tool [@olh-assumptions], 2.07 million euros a year in all. The hardware refreshes the baseline would need, about 1.4 million euros for the warehouse in year 1 and 900,000 euros for the cluster in year 2, are counted once, in the year they would fall [@olh-assumptions]. The group's financial year runs from July to June; year 0 is July 2027 to June 2028 [@olh-assumptions]. Year 1 counts the running costs that end during that year, about 1.35 million euros.

<!-- economic-appraisal -->

The lakehouse costs 1.9 million euros to build in year 0 and 400,000 euros in year 1, and its running cost of about 900,000 euros a year is about 700,000 euros of analytics compute and 200,000 euros of storage and maintenance [@olh-assumptions]. Extending the marketplace division's warehouse costs less to build, 1.6 and 0.3 million euros, and more to run, about 1.05 million euros a year, because Spark and the stock stream need a copy of their own beside it [@olh-handbook-13-6] [@olh-assumptions]. Year 0 of both options also carries about 500,000 euros of running cost for the new platform while it runs beside the old ones, from go-live in January 2028 to the end of the financial year [@olh-assumptions].

## What would change the answer {#sec-sensitivity}

| Case | Lakehouse | Cloud warehouse | What it means |
| :--- | ---: | ---: | :--- |
| As appraised | 2,030 | 1,782 | Lakehouse first |
| Compute 350,000 euros a year above the estimate (+50% for the lakehouse) | 353 | 105 | Both barely above keeping the platforms |
| Build 30% above the estimate | 1,212 | 1,106 | Both still positive; lakehouse first |
| Benefits one year late | 9 | -238 | Lakehouse breaks even; the support dates still force the move |

: Net present value in EUR thousand under changed assumptions, costs with optimism bias [@olh-assumptions] {#tbl-sensitivity}

The compute case adds 350,000 euros a year to years 1 to 5; it leaves year 0's parallel running unchanged. The late case shifts all benefits by one year, refreshes avoided included [@olh-assumptions].

**The compute estimate decides more than anything else.** The 700,000 euros come from replaying three months of queries from the three platforms on a test lakehouse [@olh-assumptions]. Usage-based compute grows with every new user and dashboard. If it runs 50% higher, the value of the move almost disappears, though the support dates would still force it. The management case therefore sets a monthly compute report from the first month, with a limit that sends the bill back to this committee.

## How the benefits arise {#sec-benefits_map}

| Enabler | Change | Benefit | Measure |
| :--- | :--- | :--- | :--- |
| Usage analysis of reports, tables and jobs | Only used content moves, each item with an owner | Smaller platform; less to run and to secure | Reports and tables carried over |
| One copy on open tables | Three engine kinds read the same tables | Copies and licences end | Copies of sales history; platforms in use |
| One catalog that vends credentials | Nobody keeps direct access to buckets | Erasure and access control in one place | Erasure requests fulfilled for lake data |
| Semantic layer | One definition per metric | One answer to one question | Metrics with one definition |

: Benefits map [@olh-handbook-11-6] [@olh-handbook-13-6] {#tbl-benefits}

# Commercial Case {#sec-commercial_case}

The lakehouse uses object storage and services of the primary cloud provider under the existing agreement; the open table format and the catalog's REST protocol keep the cost of leaving low [@olh-handbook-13-6]. A partner supplies four engineers for the warehouse migration for fourteen months, on a fixed price per wave. The warehouse's licence is not renewed beyond 28 February 2029; the vendor has confirmed a three-month extension at list price if needed [@olh-assumptions]. The marketplace division's warehouse contract ends on 30 September 2028.

# Financial Case {#sec-financial_case}

The build, 2.3 million euros, is funded from the technology investment envelope in the budgets of 2027 and 2028. The running cost of the lakehouse enters the data platform budget of about 4.2 million euros a year, and the three old platforms' costs leave it as each is switched off [@olh-handbook-19-6] [@olh-assumptions]. A contingency of 15% of the build, 345,000 euros, is held by the sponsor outside the appraisal. Analytics compute is billed by use, so its monthly figure is reported to the chief financial officer from the first month of operation.

# Management Case {#sec-management_case}

The chief data officer is the senior responsible owner; the lead data architect designs the platform and the migration; the lead of the data platform team runs it. A migration plan sets waves, cutovers, rollback and decommissioning for each platform.

| Milestone | Date | Evidence |
| :--- | :--- | :--- |
| Lakehouse, catalog and first division's core models live | January 2028 | Top dashboards of the own stores within five seconds |
| Marketplace division's warehouse retired | September 2028 | Reports reconciled; contract ended |
| Hadoop cluster switched off | September 2028 | Six weeks read-only, disks sanitized and certified |
| On-premises warehouse switched off | October 2028 | Two monthly closes in parallel; logic archived |
| Benefits review | January 2029 | Running costs against this case; compute against the 700,000 euros |

: Delivery plan [@olh-assumptions] {#tbl-delivery}

Retirement follows usage, not inventory: reports, tables and jobs move only if somebody used them in the usage window, and their owners are notified before anything is deleted [@olh-handbook-11-6] [@olh-handbook-12-6]. If the monthly compute report exceeds 70,000 euros for two months in a row, the sponsor returns to this committee with a plan [@olh-assumptions].
