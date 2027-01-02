# Business Case: One Lakehouse for Three Divisions

*Five Case Model, full business case for retiring the warehouse, the Hadoop cluster and the marketplace warehouse into one platform*

2027-06-21
<a id="sec-executive_summary"></a>

# Executive Summary

Quillmere Retail Group asks the executive committee to fund one cloud lakehouse on open tables, with one catalog and one reporting tool, and to retire the three analytical platforms its divisions use today [1]. The on-premises warehouse loses hardware support on 28 February 2029; the Hadoop cluster's distribution loses support on 30 June 2029 [2]. Three copies of sales history give three answers to the same question [1].

The lakehouse is the only option that meets every critical success factor, and it has the highest net present value of the short list: about **2.0 million euros** over six years against keeping the three platforms, at the group's discount rate of 8% and after a 20% optimism bias on its costs [2]. The 20% is the group's figure for technology projects, applied by the method of the Green Book's supplementary guidance [3]. It costs about **2.3 million euros** to build over about fourteen months and about **900,000 euros a year** to run [2]. The value depends on one estimate more than any other, the compute bill of the new platform; the sensitivity table shows by how much.

This document follows [HM Treasury, Guidance on developing business cases: the Five Case Model (2026)](https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes) and [HM Treasury, The Green Book: appraisal and evaluation in central government (2026)](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-strategic_case"></a>

# Strategic Case

The chief data officer has set the platform direction: one cloud lakehouse and one reporting tool [4] [1]. Today each division reports from its own platform.

<a id="tbl-platforms"></a>**Table 1.** The three platforms [4] [5] [1] [2]

| Platform | Division | What it holds | Why it must change |
| :--- | :--- | :--- | :--- |
| On-premises warehouse, nineteen years old | Own stores | About 48 TB; about 1,900 reports in two tools | Hardware support ends 28 February 2029; licence renewal due [4] |
| Hadoop cluster from 2016, 46 nodes | Online division | About 370 TB of data, 1.1 PB raw; about 40% unread in 18 months | Distribution support ends 30 June 2029; hardware nine years old [5] |
| Cloud warehouse | Marketplace division | About 70 TB; its own copies of sales, products and customers | A third copy of history [1] |

The warehouse and the cluster run at the colocated secondary site, not in the owned primary data centre that the retailer empties by June 2028 [2]. Two more facts shape the need. The data office found customer data in **340 folders** of the cluster, some of it data that should already have been erased [5]. And the platform team has fourteen people, who must keep reporting running while they move it [1].

<a id="tbl-spending-objectives"></a>**Table 2.** SMART spending objectives

| ID | Spending objective | Measure | Target | By |
| :--- | :--- | :--- | :--- | :--- |
| SO-1 | Report all three divisions from one analytical platform | Analytical platforms in use | 1 | 2028-10-31 |
| SO-2 | Retire the on-premises warehouse before its hardware support ends | Warehouse switched off and its logic archived | Done | 2028-10-31 |
| SO-3 | Retire the Hadoop cluster before its distribution loses support | Cluster switched off and its disks sanitized | Done | 2028-09-30 |
| SO-4 | Keep one copy of each analytical data set | Copies of sales history | 1 | 2028-10-31 |
| SO-5 | Keep reporting fast | Top 30 dashboards answering within five seconds | 30 of 30 | 2028-10-31 |

<a id="sec-economic_case"></a>

# Economic Case

<a id="tbl-critical-success-factors"></a>**Table 3.** Critical success factors

| ID | Critical success factor | Description |
| :--- | :--- | :--- |
| CSF-1 | **Strategic fit and business needs** | One platform and one copy for the three divisions, serving SQL, Spark and streaming, off both old platforms before their support ends |
| CSF-2 | **Potential value for money** | Highest net present value over six years against keeping the three platforms |
| CSF-3 | **Supplier capacity and capability** | The platform team of fourteen with partner help can deliver it in about fourteen months |
| CSF-4 | **Potential affordability** | Running cost within the data platform budget from the second year; one-off cost within the envelope the executive committee set |
| CSF-5 | **Potential achievability and control** | Monthly close never stops; personal data in old folders can be found and erased; low cost of leaving the platform later |

<a id="tbl-options-longlist"></a>**Table 4.** Long list of options

| Option | Kind | CSFs met | Outcome |
| :--- | :--- | :--- | :--- |
| **O-1** Keep the three platforms | Business as usual | — | Shortlisted |
| **O-2** Extend the marketplace division's cloud warehouse | Do minimum | CSF-3, CSF-4, CSF-5 | Shortlisted |
| **O-3** Federate queries over the three platforms | Other | CSF-3 | Discarded: Fails strategic fit: three copies and both support dates remain; slow joins across platforms |
| **O-4** One lakehouse on open tables | Preferred way forward | All | Shortlisted |
| **O-5** Lift and shift all three platforms to the cloud | Other | CSF-3 | Discarded: Fails strategic fit and value: three copies move with their unused data and personal data in raw folders |

**How benefits are counted.** Keeping the three platforms is the baseline, with no cost or benefit of its own. For the other options, the benefits are the costs of the baseline that end: the warehouse's licence and hardware support of about 780,000 euros a year [4], about 610,000 euros a year for the cluster's workloads [5], about 420,000 euros for the marketplace division's warehouse and 260,000 euros for the warehouse's own report server, the second reporting tool [2], 2.07 million euros a year in all. The hardware refreshes the baseline would need, about 1.4 million euros for the warehouse in year 1 and 900,000 euros for the cluster in year 2, are counted once, in the year they would fall [2]. The group's financial year runs from July to June; year 0 is July 2027 to June 2028 [2]. Year 1 counts the running costs that end during that year, about 1.35 million euros.

<a id="tbl-economic-appraisal"></a>**Table 5.** Economic appraisal of the short list (discounted at 8%, costs include optimism bias)

| Shortlisted option | PV costs (EUR thousand) | PV benefits (EUR thousand) | NPSV (EUR thousand) | BCR |
| :--- | ---: | ---: | ---: | ---: |
| **O-4 One lakehouse on open tables** | 7,637 | 9,666 | 2,030 | 1.27 |
| O-2 Extend the marketplace division's cloud warehouse | 7,884 | 9,666 | 1,782 | 1.23 |
| O-1 Keep the three platforms | 0 | 0 | 0 | — |

The lakehouse costs 1.9 million euros to build in year 0 and 400,000 euros in year 1, and its running cost of about 900,000 euros a year is about 700,000 euros of analytics compute and 200,000 euros of storage and maintenance [2]. Extending the marketplace division's warehouse costs less to build, 1.6 and 0.3 million euros, and more to run, about 1.05 million euros a year, because Spark and the stock stream need a copy of their own beside it [1] [2]. Year 0 of both options also carries about 500,000 euros of running cost for the new platform while it runs beside the old ones, from go-live in January 2028 to the end of the financial year [2].

<a id="sec-sensitivity"></a>

## What would change the answer

<a id="tbl-sensitivity"></a>**Table 6.** Net present value in EUR thousand under changed assumptions, costs with optimism bias [2]

| Case | Lakehouse | Cloud warehouse | What it means |
| :--- | ---: | ---: | :--- |
| As appraised | 2,030 | 1,782 | Lakehouse first |
| Compute 350,000 euros a year above the estimate (+50% for the lakehouse) | 353 | 105 | Both barely above keeping the platforms |
| Build 30% above the estimate | 1,212 | 1,106 | Both still positive; lakehouse first |
| Benefits one year late | 9 | -238 | Lakehouse breaks even; the support dates still force the move |

The compute case adds 350,000 euros a year to years 1 to 5; it leaves year 0's parallel running unchanged. The late case shifts all benefits by one year, refreshes avoided included [2].

**The compute estimate decides more than anything else.** The 700,000 euros come from replaying three months of queries from the three platforms on a test lakehouse [2]. Usage-based compute grows with every new user and dashboard. If it runs 50% higher, the value of the move almost disappears, though the support dates would still force it. The management case therefore sets a monthly compute report from the first month, with a limit that sends the bill back to this committee.

<a id="sec-benefits_map"></a>

## How the benefits arise

<a id="tbl-benefits"></a>**Table 7.** Benefits map [4] [1]

| Enabler | Change | Benefit | Measure |
| :--- | :--- | :--- | :--- |
| Usage analysis of reports, tables and jobs | Only used content moves, each item with an owner | Smaller platform; less to run and to secure | Reports and tables carried over |
| One copy on open tables | Three engine kinds read the same tables | Copies and licences end | Copies of sales history; platforms in use |
| One catalog that vends credentials | Nobody keeps direct access to buckets | Erasure and access control in one place | Erasure requests fulfilled for lake data |
| Semantic layer | One definition per metric | One answer to one question | Metrics with one definition |

<a id="sec-commercial_case"></a>

# Commercial Case

The lakehouse uses object storage and services of the primary cloud provider under the existing agreement; the open table format and the catalog's REST protocol keep the cost of leaving low [1]. A partner supplies four engineers for the warehouse migration for fourteen months, on a fixed price per wave. The warehouse's licence is not renewed beyond 28 February 2029; the vendor has confirmed a three-month extension at list price if needed [2]. The marketplace division's warehouse contract ends on 30 September 2028.

<a id="sec-financial_case"></a>

# Financial Case

The build, 2.3 million euros, is funded from the technology investment envelope in the budgets of 2027 and 2028. The running cost of the lakehouse enters the data platform budget of about 4.2 million euros a year, and the three old platforms' costs leave it as each is switched off [6] [2]. A contingency of 15% of the build, 345,000 euros, is held by the sponsor outside the appraisal. Analytics compute is billed by use, so its monthly figure is reported to the chief financial officer from the first month of operation.

<a id="sec-management_case"></a>

# Management Case

The chief data officer is the senior responsible owner; the lead data architect designs the platform and the migration; the lead of the data platform team runs it. A migration plan sets waves, cutovers, rollback and decommissioning for each platform.

<a id="tbl-delivery"></a>**Table 8.** Delivery plan [2]

| Milestone | Date | Evidence |
| :--- | :--- | :--- |
| Lakehouse, catalog and first division's core models live | January 2028 | Top dashboards of the own stores within five seconds |
| Marketplace division's warehouse retired | September 2028 | Reports reconciled; contract ended |
| Hadoop cluster switched off | September 2028 | Six weeks read-only, disks sanitized and certified |
| On-premises warehouse switched off | October 2028 | Two monthly closes in parallel; logic archived |
| Benefits review | January 2029 | Running costs against this case; compute against the 700,000 euros |

Retirement follows usage, not inventory: reports, tables and jobs move only if somebody used them in the usage window, and their owners are notified before anything is deleted [4] [5]. If the monthly compute report exceeds 70,000 euros for two months in a row, the sponsor returns to this committee with a plan [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 13.6: Worked Example — One Lakehouse for Three Divisions*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch13-lakehouse-open-table-formats.qmd
2. DocForge data architecture examples (2026). *One lakehouse instead of three platforms: illustrative assumptions (cases/one-lakehouse/assumptions.yaml)*.
3. HM Treasury (2013). *Green Book supplementary guidance: optimism bias*. https://www.gov.uk/government/publications/green-book-supplementary-guidance-optimism-bias
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 11.6: Worked Example — Retiring the On-Premises Warehouse*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch11-data-warehouses.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 12.6: Worked Example — Draining a Swamp*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 19.6: Worked Example — Halving the Query Bill*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch19-performance-scale-cost.qmd
