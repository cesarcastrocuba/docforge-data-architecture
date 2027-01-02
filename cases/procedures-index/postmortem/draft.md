# Incident Postmortem: The Drafts Everybody Could Read

*A forgotten group, about 230 HR drafts, and an index that made them findable in seconds*

2028-04-07
<a id="sec-summary"></a>

# Summary

On Wednesday, 22 March 2028, six weeks into the pilot, a store employee asked the assistant about holiday rules. The answer cited a draft from the HR department proposing changes to shift allowances that had not been announced. The citation linked to a drive the employee had never opened [1].

Permissions were working as designed. The drive "HR procedures" had a group with read access named "all staff, temporary". An HR coordinator had added it months earlier to share one approved document during a migration and had never removed it. The group gave every employee read access to the whole drive, including about **230 draft documents** [1].

The documents had been readable by everyone in the collaboration suite all along. Nobody had found them, because nobody browsed that drive. The assistant made them findable in seconds. **Retrieval does not create permission problems; it reveals them** [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 44d 3h 40m |
| Time to mitigate | Detected → Mitigated | 50m |
| Time to resolve | Mitigated → Resolved | 2d 3h 30m |
| Total duration | Started → Resolved | 46d 8h |
| Impact duration | Started → Mitigated | 44d 4h 30m |

The recorded start is the first morning of the pilot, when the drafts became findable through the assistant; they had been readable in the drive since September 2027.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Draft documents exposed through the assistant | About 230 [1] |
| Answers that cited a draft during the pilot | 17, in 9 of the 24 pilot stores [2] |
| Personal data in the drafts | None; the pre-index scan had redacted two documents in the drive [2] |
| Time from the report to the drafts no longer in answers | 50 minutes [2] |
| Employee relations | HR announced the allowance proposal early, on 27 March, with the works council [2] |

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What we assumed | What was true |
| :--- | :--- | :--- |
| Permissions | The drives' permissions are what their owners intend | One group gave all staff read access to a whole drive for six months [1] |
| Requirement | "Permissions as in the drives" protects people | It copies mistakes as faithfully as intentions |
| Drafts | Drafts are not read by people outside their team | Nobody read them because nobody looked; the index looks everywhere |
| Document state | Every document without a draft status is approved | One drive had no status metadata at all; its drafts looked approved [1] |
| Detection | An odd answer would be reported at once | The first answer citing a draft came on 16 February and nobody reported it [2] |

<a id="sec-root_causes"></a>

# Root Causes

**The index inherited every permission without asking whether it was meant.** The design's rule, add no permission and remove none, was right. Nothing checked the permissions it copied before the pilot made them reachable.

**A missing status counted as approved.** The pipeline read only approved documents, and treated a document without a status as approved. The HR drive carried no status metadata, so its drafts passed the filter by default [1].

**A temporary grant had no end.** The group was created to share one approved document during a migration. Nothing reminded anyone to remove it [1].

<a id="sec-trigger"></a>

# Trigger

A store employee asked about holiday rules. The drafts on shift allowances were the most relevant passages the employee was permitted to read.

<a id="sec-resolution"></a>

# Resolution

The drive owner removed the group within the hour of the report, and the index followed within five minutes, at the next permission sync. The HR drafts moved to a separate drive that is not indexed. Two days later, the pipeline stopped indexing documents without a status, whatever their permissions, and the index team checked all 14 drives for groups granting all staff [1] [2].

<a id="sec-detection"></a>

# Detection

A store manager reported it, on an employee's question. HRD-04 and HRD-05 would have found the group before the pilot; HRD-06 looks for the signal that was there from 16 February: answers citing drives the employee never opens.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| HRD-01 · Remove the temporary group and move the HR drafts to a drive outside the index; verified by a query for each draft as a store employee | P0 · Mitigate |
| HRD-02 · Never index a document without a status, whatever its permissions; verified by indexing a test document without a status in an open drive | P0 · Prevent |
| HRD-03 · Monthly review of the permissions of all 14 drives by their owners, with the list of groups the index holds for each drive | P1 · Prevent |
| HRD-04 · Alert on any new group that grants read access to all staff; the index syncs it only after the drive owner confirms | P1 · Detect |
| HRD-05 · Before the whole library opens, a report per drive of the documents that the broadest group can read, reviewed by the owner | P1 · Prevent |
| HRD-06 · Answers that cite a drive the employee has never opened are sampled weekly for review during the first three months of the whole library | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| HRD-01 | HR procedures drive owner | 2028-03-23 | Done | AS-201 |
| HRD-02 | Data architect, search and AI | 2028-03-24 | Done | AS-202 |
| HRD-03 | Head of store operations | 2028-04-30 | Open | AS-203 |
| HRD-04 | Lead of the data platform team | 2028-04-28 | Open | AS-204 |
| HRD-05 | Data architect, search and AI | 2028-05-19 | Open | AS-205 |
| HRD-06 | Store assistant team | 2028-06-01 | Open | AS-206 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- Permission sync worked: the drafts left the answers five minutes after the group left the drive.
- The pre-index scan had already kept personal data out of the drive's passages.
- HR and the index team agreed on the move of the drafts the same afternoon.

<a id="sec-went_wrong"></a>

## What went wrong

- No review of what the broadest groups could read before the index made it findable.
- A document without a status passed the approved-only filter.
- A temporary group without an end date.
- Seventeen answers before a report.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The drafts held no personal data.
- It happened in a pilot of 24 stores, not in 220.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -3501:00 2027-09-14 10:00+01:00 | During a drive migration an HR coordinator adds the group "all staff; temporary" with read access to the drive "HR procedures" to share one approved document | Collaboration suite audit log |
| -368:00 2028-01-22 23:00+01:00 | First full run of the index; the HR procedures drive is indexed with about 230 draft documents readable by the temporary group | Indexing pipeline log |
| +0:00 07:00+01:00 | Pilot of the whole library starts in 24 stores | Pilot plan |
| +223:20 2028-02-16 14:20+01:00 | First answer in the pilot that cites an HR draft; nobody reports it | Assistant query log |
| +1059:12 2028-03-22 10:12+01:00 | A store employee asks about holiday rules; the answer cites a draft on shift allowances that has not been announced and links to a drive the employee never opened | Assistant query log |
| +1059:40 2028-03-22 10:40+01:00 | The store manager calls the service desk; incident opened | Service desk |
| +1060:25 2028-03-22 11:25+01:00 | The index team finds the temporary group on the drive; the drive owner removes it | Incident record |
| +1060:30 2028-03-22 11:30+01:00 | The permission sync removes the group from the access fields; the drafts no longer appear in answers | Index log |
| +1089:00 2028-03-23 16:00+01:00 | The HR drafts move to a separate drive outside the index; HR informed of the 17 answers that cited drafts during the pilot | Incident record |
| +1112:00 2028-03-24 15:00+01:00 | Rule in the pipeline: documents without a status are never indexed; all 14 drives checked for groups granting all staff | Change record |
| +1442:00 2028-04-07 09:00+01:00 | Postmortem review with HR; the drive owners; the data protection officer and the governance office | Postmortem |

<a id="sec-supporting_information"></a>

# Supporting Information

- Data architecture of the procedures index, version 1.1 of 7 April 2028, which takes up HRD-02 to HRD-04.
- The handbook's guidance on permission-aware retrieval: permissions synced and applied at query time, sources curated with owners [3] [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 21.6: Worked Example — Indexing the Procedures Library for an Assistant*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch21-retrieval-over-enterprise-storage.qmd
2. DocForge data architecture examples (2026). *Thirty-eight thousand procedures for the store assistant: illustrative assumptions (cases/procedures-index/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 21.3: Permission-Aware Retrieval*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch21-retrieval-over-enterprise-storage.qmd
