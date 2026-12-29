---
title: "Incident Postmortem: The VAT Reconciliation Nobody Used"
subtitle: "A report that ran once a year, and a usage window of six months"
doc_type: "postmortem"
incident_id: "DATA-2028-31"
service: "Lakehouse reporting, tax"
severity: "sev3"
status: "final"
authors:
  - "Lead data architect"
  - "Head of tax"
  - "Lead of the data platform team"
date: "2028-12-14"
started: "2028-10-31T18:00:00+01:00"
detected: "2028-12-05T10:15:00+01:00"
mitigated: "2028-12-09T17:30:00+01:00"
resolved: "2028-12-13T16:00:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Lead data architect"
  reviewers:
    - "Head of tax"
    - "Chief financial officer"
    - "Heads of analytics of the three divisions"
  approvers:
    - "Chief data officer"
---

# Summary {#sec-summary}

On 5 December 2028, five weeks after the on-premises warehouse was switched off, the tax department asked for its annual VAT reconciliation for one country. The report was not in the lakehouse. It had been retired with about 1,260 others, because the usage analysis had not seen it. Its logic lived in a stored procedure of the warehouse, and the warehouse was gone [@olh-handbook-11-6].

The data team restored the warehouse's last backup to a temporary server, extracted the procedure and rebuilt the report in four days. The reconciliation was submitted on 10 December, one day before the authority's deadline [@olh-handbook-11-6] [@olh-assumptions].

**Nothing failed in the usual sense.** The usage analysis, the notices and the switch-off each did what the migration plan said.

<!-- postmortem-metrics -->

The recorded start is the switch-off. The gap opened on 8 November 2027, when the analysis was run, and it could have been closed until the last day of October 2028.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Statutory deadline | Met, with one day to spare |
| Work to rebuild | Four days of two engineers and one tax analyst |
| Temporary server | About 3,000 euros until the next year-end close [@olh-assumptions] |
| Other retired logic found used by no migrated report | 37 stored procedures, under review |
| Fines or late filings | None |

: Impact [@olh-handbook-11-6] [@olh-assumptions] {#tbl-impact}

The cost was small because the deadline was not. Had the request come on the last day, the reconciliation would have been late.

# Contributing Factors {#sec-contributing_factors}

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Usage window | Six months shows what is used; the warehouse's query log keeps six months | The report runs once a year, in early January, for the previous year; its last run was eleven months before the request [@olh-handbook-11-6] [@olh-assumptions] |
| Notices | The owner reads them | The owner had left the company; the notices went to a mailbox nobody read [@olh-handbook-11-6] |
| Objections | Silence means consent | Silence meant nobody was there |
| Second chance | The analysis of November 2027 holds until switch-off | The report ran again on the warehouse on 10 January 2028, almost ten months before switch-off; nobody looked again |
| Archive | Data is archived | Logic was not; the procedure existed only in the warehouse and its backups [@olh-handbook-11-6] |

: Factors and the information available [@olh-handbook-11-6] [@olh-assumptions] {#tbl-factors}

@fig-window shows the usage window against the report's two runs and the switch-off.

```diagram
type: timeline
id: fig-window
title: "A six-month window and a yearly report"
alt: "Four moments from November 2027 to December 2028. On 8 November 2027 an analysis of May to October 2027 does not see the yearly report. On 10 January 2028 the report runs for 2027, and a repeat analysis in May 2028 would have seen that run. On 31 October 2028 the warehouse is switched off. On 5 December 2028 the tax department asks for the report."
items:
  - {label: "8 Nov 2027", text: "Six months of logs miss the yearly report"}
  - {label: "10 Jan 2028", text: "Runs for 2027; a repeat in May would see it"}
  - {label: "31 Oct 2028", text: "Warehouse switched off"}
  - {label: "5 Dec 2028", text: "Tax asks for the report; day 35"}
```

# Root Causes {#sec-root_causes}

**The method measured activity in a window and called its absence disuse.** A six-month window sees a monthly report six times and a quarterly report twice. It cannot see a report that a department runs once a year. Financial and regulatory reports follow the calendar of the law, not the calendar of the logs [@olh-handbook-11-6].

**Retirement had two meanings, and the plan used one.** "Retired" meant "not migrated". Retired reports stayed usable on the warehouse until switch-off, and this one was used. The analysis was run once, at the start of a fourteen-month wave, and never compared with what happened afterwards.

**Logic was treated as part of the platform, not as content.** Data moved or went to the archive. Procedures, views and report definitions that were not migrated went nowhere [@olh-handbook-11-6].

# Trigger {#sec-trigger}

The tax authority asked in December, in a routine check, for the 2027 reconciliation at transaction level, with its working papers. The January output did not contain them, so the report had to run again, outside the department's usual early-January run [@olh-assumptions].

# Resolution {#sec-resolution}

The last backup of the warehouse was restored to a temporary server on 6 December. The procedure was extracted, its logic rewritten as a model on the lakehouse's tables, and its output compared with the procedure's output for 2026 and 2027: equal to the cent. The tax department accepted the report on 9 December. On 13 December all stored procedures of the warehouse were exported to readable text and archived; 37 of them had been used by no migrated report, and their departments are reviewing them [@olh-assumptions]. The temporary server will be deleted only after the next year-end close [@olh-handbook-11-6].

# Detection {#sec-detection}

A person asked. No monitor could have caught the gap, because nothing ran. The repeated usage analysis in action VAT-05 is the detection we lacked: a repeat in May 2028, six months after the first, would have seen the run of 10 January 2028 while the query log still held it.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The backup existed, and the migration plan kept it for 90 days. It was used on day 36.
- The source data was already in the lakehouse; only the logic had to be rebuilt.
- The tax department and the data team worked as one team for four days.

## What went wrong {#sec-went_wrong}

- One usage window for all content, set by how long a log was kept.
- Notices to people, not to departments.
- One analysis for a wave of fourteen months.
- Logic left on a server that was about to be switched off.

## Where we got lucky {#sec-got_lucky}

- The request came five weeks after switch-off. Version 1.0 of the plan kept backups for 90 days; at day 91 the procedure would have been gone.
- The deadline left six days, and the work took four.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Migration plan, versions 1.0 to 1.3, of this case.
- The handbook's guidance on retiring a warehouse: usage over at least a year for financial and regulatory content, notices to departments, logic archived in readable form [@olh-handbook-11-6].
