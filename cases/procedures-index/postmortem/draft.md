---
title: "Incident Postmortem: The Drafts Everybody Could Read"
subtitle: "A forgotten group, about 230 HR drafts, and an index that made them findable in seconds"
doc_type: "postmortem"
incident_id: "DATA-2028-09"
service: "Procedures index of the store assistant, pilot"
severity: "sev3"
status: "final"
authors:
  - "Data architect, search and AI"
  - "Owner of the HR procedures drive"
  - "Store assistant team lead"
date: "2028-04-07"
started: "2028-02-07T07:00:00+01:00"
detected: "2028-03-22T10:40:00+01:00"
mitigated: "2028-03-22T11:30:00+01:00"
resolved: "2028-03-24T15:00:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Data architect, search and AI"
  reviewers:
    - "Data protection officer"
    - "Data governance office"
    - "Head of human resources"
  approvers:
    - "Head of store operations"
---

# Summary {#sec-summary}

On Wednesday, 22 March 2028, six weeks into the pilot, a store employee asked the assistant about holiday rules. The answer cited a draft from the HR department proposing changes to shift allowances that had not been announced. The citation linked to a drive the employee had never opened [@pix-handbook-21-6].

Permissions were working as designed. The drive "HR procedures" had a group with read access named "all staff, temporary". An HR coordinator had added it months earlier to share one approved document during a migration and had never removed it. The group gave every employee read access to the whole drive, including about **230 draft documents** [@pix-handbook-21-6].

The documents had been readable by everyone in the collaboration suite all along. Nobody had found them, because nobody browsed that drive. The assistant made them findable in seconds. **Retrieval does not create permission problems; it reveals them** [@pix-handbook-21-6].

<!-- postmortem-metrics -->

The recorded start is the first morning of the pilot, when the drafts became findable through the assistant; they had been readable in the drive since September 2027.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Draft documents exposed through the assistant | About 230 [@pix-handbook-21-6] |
| Answers that cited a draft during the pilot | 17, in 9 of the 24 pilot stores [@pix-assumptions] |
| Personal data in the drafts | None; the pre-index scan had redacted two documents in the drive [@pix-assumptions] |
| Time from the report to the drafts no longer in answers | 50 minutes [@pix-assumptions] |
| Employee relations | HR announced the allowance proposal early, on 27 March, with the works council [@pix-assumptions] |

: Impact {#tbl-impact}

# Contributing Factors {#sec-contributing_factors}

| Factor | What we assumed | What was true |
| :--- | :--- | :--- |
| Permissions | The drives' permissions are what their owners intend | One group gave all staff read access to a whole drive for six months [@pix-handbook-21-6] |
| Requirement | "Permissions as in the drives" protects people | It copies mistakes as faithfully as intentions |
| Drafts | Drafts are not read by people outside their team | Nobody read them because nobody looked; the index looks everywhere |
| Document state | Every document without a draft status is approved | One drive had no status metadata at all; its drafts looked approved [@pix-handbook-21-6] |
| Detection | An odd answer would be reported at once | The first answer citing a draft came on 16 February and nobody reported it [@pix-assumptions] |

: Factors and the information available {#tbl-factors}

# Root Causes {#sec-root_causes}

**The index inherited every permission without asking whether it was meant.** The design's rule, add no permission and remove none, was right. Nothing checked the permissions it copied before the pilot made them reachable.

**A missing status counted as approved.** The pipeline read only approved documents, and treated a document without a status as approved. The HR drive carried no status metadata, so its drafts passed the filter by default [@pix-handbook-21-6].

**A temporary grant had no end.** The group was created to share one approved document during a migration. Nothing reminded anyone to remove it [@pix-handbook-21-6].

# Trigger {#sec-trigger}

A store employee asked about holiday rules. The drafts on shift allowances were the most relevant passages the employee was permitted to read.

# Resolution {#sec-resolution}

The drive owner removed the group within the hour of the report, and the index followed within five minutes, at the next permission sync. The HR drafts moved to a separate drive that is not indexed. Two days later, the pipeline stopped indexing documents without a status, whatever their permissions, and the index team checked all 14 drives for groups granting all staff [@pix-handbook-21-6] [@pix-assumptions].

# Detection {#sec-detection}

A store manager reported it, on an employee's question. HRD-04 and HRD-05 would have found the group before the pilot; HRD-06 looks for the signal that was there from 16 February: answers citing drives the employee never opens.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- Permission sync worked: the drafts left the answers five minutes after the group left the drive.
- The pre-index scan had already kept personal data out of the drive's passages.
- HR and the index team agreed on the move of the drafts the same afternoon.

## What went wrong {#sec-went_wrong}

- No review of what the broadest groups could read before the index made it findable.
- A document without a status passed the approved-only filter.
- A temporary group without an end date.
- Seventeen answers before a report.

## Where we got lucky {#sec-got_lucky}

- The drafts held no personal data.
- It happened in a pilot of 24 stores, not in 220.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Data architecture of the procedures index, version 1.1 of 7 April 2028, which takes up HRD-02 to HRD-04.
- The handbook's guidance on permission-aware retrieval: permissions synced and applied at query time, sources curated with owners [@pix-handbook-21-3] [@pix-handbook-21-6].
