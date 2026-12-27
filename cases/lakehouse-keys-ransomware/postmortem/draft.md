---
title: "Incident Postmortem: Six Hours That Took Thirty-One"
subtitle: "Ransomware on the acquired chain's file servers, a clean restore, and a plan that counted bytes and not files"
doc_type: "postmortem"
incident_id: "DATA-2028-26"
service: "File servers of the acquired chain's former head office"
severity: "sev2"
status: "final"
authors:
  - "Data architect, platform"
  - "Incident commander, security operations"
  - "Lead of the data platform team"
date: "2028-10-06"
started: "2028-09-18T09:40:00+02:00"
detected: "2028-09-18T10:05:00+02:00"
mitigated: "2028-09-19T11:00:00+02:00"
resolved: "2028-09-20T08:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Data architect, platform"
  reviewers:
    - "Chief information security officer"
    - "Acquired chain IT"
    - "Head of store operations"
  approvers:
    - "Chief data officer"
    - "Head of infrastructure"
---

# Summary {#sec-summary}

On Monday, 18 September 2028, ransomware encrypted the file servers at the acquired chain's former head office through a compromised administrator account left from its old domain. They held about **9 terabytes** in about **4.2 million files**: store planning documents, supplier contracts, scanned delivery notes and department shares. The retailer's own stores and systems were not affected [@kr-handbook-18-6] [@kr-assumptions].

The team restored Sunday night's immutable snapshot into new managed file services in a clean network. All files came back, about 14 hours of changes were lost, and no restored file was infected. Users had their main shares on Tuesday and all shares on Wednesday morning, within the three-day RTO [@kr-handbook-18-6].

The throughput plan had promised about **six hours** for the data. It took about **31**. The objective was met by margin, not by design [@kr-handbook-18-6].

<!-- postmortem-metrics -->

Mitigation is recorded when the main shares were back, resolution when all shares were open.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Plan | Actual |
| :--- | :--- | :--- |
| Data lost | Up to 24 h | About 14 h of changes |
| Restore time, data only | About 6 h | About 31 h |
| Total time to all shares | 3 days | About 2 days |
| Files restored | About 4.2 million | About 4.2 million |
| Files found infected after scan | — | 0 in restored data |

: Plan against actual [@kr-handbook-18-6] {#tbl-impact}

## Exfiltration and notification {#sec-exfiltration}

The security incident team's forensic review, reported separately, found no sign that data left the network: the head-office firewall and proxy logs showed no outbound transfer above the daily baseline in the 14 days before the attack, and the tool recovered from one server encrypted files but carried no upload component. The review cannot prove a negative, and says so.

The department shares held personal data of about 300 head-office employees: contracts, absence records and payroll queries. Their encryption made that data unavailable for about two days, a personal data breach of availability. On Wednesday 20 September 2028, within the 72 hours, the general counsel decided on the advice of the data protection officer that the breach was unlikely to result in a risk to the employees: no sign of exfiltration, a full restore from clean copies, and about 14 hours of changes to re-enter. The breach was recorded in the breach register with the facts, the effects and the reasons, and the authority was not notified; the employees were informed by the head of the acquired chain's HR. The decision is reopened if forensic evidence of exfiltration appears. The extortion was reported to the police the same day [@kr-gdpr-33] [@kr-assumptions].

The incident took about 2,000 hours of work across the incident team, the platform team and the acquired chain's IT staff [@kr-handbook-18-6]. No store closed; store planning documents were missing for about a day, because each department's data was opened only after its scan.

# Contributing Factors {#sec-contributing_factors}

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Throughput | 9 TB divided by the measured bandwidth of the backup account | Bandwidth was never the limit [@kr-handbook-18-6] |
| Files | A file is bytes | Each file needs several metadata operations: permissions, timestamps, directory entries [@kr-handbook-18-6] |
| Target service | Parallel streams scale | The new file service caps metadata operations service-wide: about 50 files a second in total [@kr-handbook-18-6] |
| Restore test | The May test proves the plan | It restored one folder of large files, not millions of small ones [@kr-handbook-18-6] [@kr-assumptions] |
| Tier | Tier 3 has three days | It had; a tier-2 data set of the same files would have missed its objective [@kr-handbook-18-6] |
| Access | The old domain is gone | A local administrator account from it remained on the servers [@kr-assumptions] |

: Factors and the information available {#tbl-factors}

```diagram
type: dataflow
id: fig-restore
orientation: landscape
title: "The file servers were restored from immutable snapshots into a clean environment"
alt: "A compromised administrator account encrypts the head-office file servers. Immutable snapshots in a separate backup account are restored into a clean network, where files are restored and scanned at about 38 files a second on average. The clean network writes to new managed file services, which users open department by department."
elements:
  - {id: acct, kind: external, label: "Compromised admin account", at: [0, 0]}
  - {id: fs, kind: store, label: "Head-office file servers", at: [0, 1]}
  - {id: snap, kind: store, label: "Immutable snapshots", at: [1, 1]}
  - {id: clean, kind: process, label: "Clean network: restore, scan", at: [1, 2]}
  - {id: nfs, kind: store, label: "New managed file services", at: [1, 3]}
  - {id: users, kind: external, label: "Departments", at: [0, 3]}
relations:
  - {from: acct, to: fs, label: "Encrypts"}
  - {from: snap, to: clean, label: "Sunday 20:00"}
  - {from: clean, to: nfs, label: "About 38 files/s"}
  - {from: nfs, to: users, label: "By department"}
```

# Root Causes {#sec-root_causes}

**The plan measured the wrong unit.** One stream restored about 15 files a second. Twenty-four streams by department, started on the first afternoon, reached the service's cap of about 50; with the malware scan reading the restored files at the same time, about 39 were sustained. The average over the whole restore was about 38 files a second: 4.2 million files in about 31 hours [@kr-handbook-18-6] [@kr-assumptions].

**The test did not look like the data.** A folder of large files proved the bandwidth. It could not show a limit that only millions of small files reach [@kr-handbook-18-6].

**An account outlived its domain.** The acquired chain's directory had been switched off; a local administrator account it had created stayed on the file servers for their upkeep [@kr-assumptions].

# Trigger {#sec-trigger}

An attacker used the local administrator account, whose password the acquired chain's IT had kept unchanged since the directory was switched off, to start encryption on all three file servers at 09:40 [@kr-assumptions].

# Resolution {#sec-resolution}

The incident team compared three ways to recover [@kr-handbook-18-6]:

| Option | Data loss | Estimated time | Verdict |
| :--- | :--- | :--- | :--- |
| Pay for a decryption key | None, if it works | Unknown | Rejected by policy and by advice from authorities |
| Restore in place on the cleaned servers | Up to 24 h | About 6 h by throughput plan | Rejected: servers not trusted |
| Restore from immutable snapshots into new file services in the cloud | Up to 24 h | About 6 h by throughput plan | Chosen |

: Three ways to recover [@kr-handbook-18-6] {#tbl-options}

The last clean snapshot, from Sunday night, was confirmed by the backup system's entropy signal. Data was restored into new managed file services in a clean network, scanned and opened department by department: store planning and supplier contracts first, old department shares last [@kr-handbook-18-6].

# Detection {#sec-detection}

Users found it 25 minutes after encryption began, when files would not open. Endpoint detection recorded the start but raised no alert for servers outside the retailer's monitoring scope [@kr-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The snapshots were immutable and in a separate account; the attacker could not reach them.
- Nobody considered paying.
- Restoring into new services, not in place, meant no trust in servers an attacker had held.
- Departments agreed the order of restore in one meeting.

## What went wrong {#sec-went_wrong}

- A plan in bytes per second for a data set of millions of small files.
- A restore test that did not resemble the data.
- An administrator account left behind by a retired domain.
- File data outside the vault's scope, and outside endpoint alerting.

## Where we got lucky {#sec-got_lucky}

- The data set was tier 3. With a one-day objective, the restore would have failed it by a day.
- The attack stayed on servers that the retailer's own network did not trust.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Recovery plan for file and lakehouse data, version 2.0, of this case, which takes up FS-02, FS-03, FS-04 and FS-06.
- The handbook's checklist for recovery: restore throughput measured at full scale, including files per second [@kr-handbook-18-6].
