# Incident Postmortem: The VAT Reconciliation Nobody Used

*A report that ran once a year, and a usage window of six months*

2028-12-14
<a id="sec-summary"></a>

# Summary

On 5 December 2028, five weeks after the on-premises warehouse was switched off, the tax department asked for its annual VAT reconciliation for one country. The report was not in the lakehouse. It had been retired with about 1,260 others, because the usage analysis had not seen it. Its logic lived in a stored procedure of the warehouse, and the warehouse was gone [1].

The data team restored the warehouse's last backup to a temporary server, extracted the procedure and rebuilt the report in four days. The reconciliation was submitted on 10 December, one day before the authority's deadline [1] [2].

**Nothing failed in the usual sense.** The usage analysis, the notices and the switch-off each did what the migration plan said.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 34d 16h 15m |
| Time to mitigate | Detected → Mitigated | 4d 7h 15m |
| Time to resolve | Mitigated → Resolved | 3d 22h 30m |
| Total duration | Started → Resolved | 42d 22h |
| Impact duration | Started → Mitigated | 38d 23h 30m |

The recorded start is the switch-off. The gap opened on 8 November 2027, when the analysis was run, and it could have been closed until the last day of October 2028.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact [1] [2]

| Measure | Value |
| :--- | :--- |
| Statutory deadline | Met, with one day to spare |
| Work to rebuild | Four days of two engineers and one tax analyst |
| Temporary server | About 3,000 euros until the next year-end close [2] |
| Other retired logic found used by no migrated report | 37 stored procedures, under review |
| Fines or late filings | None |

The cost was small because the deadline was not. Had the request come on the last day, the reconciliation would have been late.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available [1] [2]

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Usage window | Six months shows what is used; the warehouse's query log keeps six months | The report runs once a year, in early January, for the previous year; its last run was eleven months before the request [1] [2] |
| Notices | The owner reads them | The owner had left the company; the notices went to a mailbox nobody read [1] |
| Objections | Silence means consent | Silence meant nobody was there |
| Second chance | The analysis of November 2027 holds until switch-off | The report ran again on the warehouse on 10 January 2028, almost ten months before switch-off; nobody looked again |
| Archive | Data is archived | Logic was not; the procedure existed only in the warehouse and its backups [1] |

[Figure 1](#fig-window) shows the usage window against the report's two runs and the switch-off.

<a id="fig-window"></a>

![Four moments from November 2027 to December 2028. On 8 November 2027 an analysis of May to October 2027 does not see the yearly report. On 10 January 2028 the report runs for 2027, and a repeat analysis in May 2028 would have seen that run. On 31 October 2028 the warehouse is switched off. On 5 December 2028 the tax department asks for the report.](draft_files/diagram-1.svg)

Figure 1. Timeline diagram: A six-month window and a yearly report

<a id="sec-root_causes"></a>

# Root Causes

**The method measured activity in a window and called its absence disuse.** A six-month window sees a monthly report six times and a quarterly report twice. It cannot see a report that a department runs once a year. Financial and regulatory reports follow the calendar of the law, not the calendar of the logs [1].

**Retirement had two meanings, and the plan used one.** "Retired" meant "not migrated". Retired reports stayed usable on the warehouse until switch-off, and this one was used. The analysis was run once, at the start of a fourteen-month wave, and never compared with what happened afterwards.

**Logic was treated as part of the platform, not as content.** Data moved or went to the archive. Procedures, views and report definitions that were not migrated went nowhere [1].

<a id="sec-trigger"></a>

# Trigger

The tax authority asked in December, in a routine check, for the 2027 reconciliation at transaction level, with its working papers. The January output did not contain them, so the report had to run again, outside the department's usual early-January run [2].

<a id="sec-resolution"></a>

# Resolution

The last backup of the warehouse was restored to a temporary server on 6 December. The procedure was extracted, its logic rewritten as a model on the lakehouse's tables, and its output compared with the procedure's output for 2026 and 2027: equal to the cent. The tax department accepted the report on 9 December. On 13 December all stored procedures of the warehouse were exported to readable text and archived; 37 of them had been used by no migrated report, and their departments are reviewing them [2]. The temporary server will be deleted only after the next year-end close [1].

<a id="sec-detection"></a>

# Detection

A person asked. No monitor could have caught the gap, because nothing ran. The repeated usage analysis in action VAT-05 is the detection we lacked: a repeat in May 2028, six months after the first, would have seen the run of 10 January 2028 while the query log still held it.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| VAT-01 · Use at least 13 months of usage for anything financial or regulatory; verified by re-running the analysis on the marketplace warehouse's archived history | P0 · Prevent |
| VAT-02 · Send notices to the owning department's mailbox and its head, not to a person; verified by a test notice to each department | P0 · Prevent |
| VAT-03 · Export all retired logic (procedures, views, report definitions) to text readable without the old platform; verified by rebuilding two retired reports from the export alone | P0 · Mitigate |
| VAT-04 · Keep the last backups of a switched-off platform until the next year-end close is complete | P1 · Mitigate |
| VAT-05 · For any future platform retirement, starting with the warehouse's old ETL tool, repeat the usage analysis every six months until switch-off, and once more in the month before it; export the query log continuously so that it covers 13 months | P1 · Detect |
| VAT-06 · Ask finance, tax and legal for their calendar of yearly and event-driven reports before a retirement wave | P1 · Prevent |
| VAT-07 · Review the 37 procedures that no migrated report used, with their departments | P1 · Mitigate |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| VAT-01 | Lead data architect | 2028-12-15 | Done | LH-201 |
| VAT-02 | Lead data architect | 2028-12-15 | Done | LH-202 |
| VAT-03 | Data platform team | 2028-12-13 | Done | LH-203 |
| VAT-04 | Lead of the data platform team | 2028-12-15 | Done | LH-204 |
| VAT-05 | Lead data architect | 2029-01-31 | Open | LH-205 |
| VAT-06 | Head of tax | 2029-01-31 | Open | LH-206 |
| VAT-07 | Heads of analytics of the three divisions | 2029-02-28 | Open | LH-207 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The backup existed, and the migration plan kept it for 90 days. It was used on day 36.
- The source data was already in the lakehouse; only the logic had to be rebuilt.
- The tax department and the data team worked as one team for four days.

<a id="sec-went_wrong"></a>

## What went wrong

- One usage window for all content, set by how long a log was kept.
- Notices to people, not to departments.
- One analysis for a wave of fourteen months.
- Logic left on a server that was about to be switched off.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The request came five weeks after switch-off. Version 1.0 of the plan kept backups for 90 days; at day 91 the procedure would have been gone.
- The deadline left six days, and the work took four.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -15825:00 2027-01-11 09:00+01:00 | The tax department runs the annual VAT reconciliation for one country for 2026 | Warehouse job history |
| -8600:00 2027-11-08 10:00+01:00 | Usage analysis of the warehouse over 1 May to 31 October 2027: about 640 of 1900 reports used; the VAT reconciliation is not among them | Migration plan 1.0 |
| -8433:00 2027-11-15 09:00+01:00 | First notice to the owners of about 1260 unused reports; the VAT reconciliation's notice goes to its owner's mailbox | Notice log |
| -7089:00 2028-01-10 09:00+01:00 | The tax department runs the annual VAT reconciliation for 2027 on the warehouse; nobody repeats the usage analysis | Warehouse job history |
| -6921:00 2028-01-17 09:00+01:00 | Second notice; 23 reports are saved by objections; nobody objects for the VAT reconciliation | Notice log |
| +0:00 18:00+01:00 | The warehouse is switched off after two parallel monthly closes | Cutover record |
| +832:15 2028-12-05 10:15+01:00 | The tax department asks for the annual VAT reconciliation of 2027 for the authority's check; the report is not in the lakehouse | Service desk ticket |
| +837:00 2028-12-05 15:00+01:00 | The data team finds the report's logic in a stored procedure of the switched-off warehouse | Incident channel |
| +854:00 2028-12-06 08:00+01:00 | The warehouse's last backup is restored to a temporary server; the procedure is extracted | Incident channel |
| +935:30 2028-12-09 17:30+01:00 | The report is rebuilt on the lakehouse and reconciled with the procedure's output for 2026 and 2027; the tax department accepts it | Acceptance record |
| +954:00 2028-12-10 12:00+01:00 | The reconciliation is submitted one day before the authority's deadline | Tax department |
| +1030:00 2028-12-13 16:00+01:00 | All stored procedures of the warehouse are exported to readable text and archived; 37 more are found to have been used by no migrated report | Archive record |

<a id="sec-supporting_information"></a>

# Supporting Information

- Migration plan, versions 1.0 to 1.3, of this case.
- The handbook's guidance on retiring a warehouse: usage over at least a year for financial and regulatory content, notices to departments, logic archived in readable form [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 11.6: Worked Example — Retiring the On-Premises Warehouse*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch11-data-warehouses.qmd
2. DocForge data architecture examples (2026). *One lakehouse instead of three platforms: illustrative assumptions (cases/one-lakehouse/assumptions.yaml)*.
