# Incident Postmortem: Six Hours That Took Thirty-One

*Ransomware on the acquired chain's file servers, a clean restore, and a plan that counted bytes and not files*

2028-10-06
<a id="sec-summary"></a>

# Summary

On Monday, 18 September 2028, ransomware encrypted the file servers at the acquired chain's former head office through a compromised administrator account left from its old domain. They held about **9 terabytes** in about **4.2 million files**: store planning documents, supplier contracts, scanned delivery notes and department shares. The retailer's own stores and systems were not affected [1] [2].

The team restored Sunday night's immutable snapshot into new managed file services in a clean network. All files came back, about 14 hours of changes were lost, and no restored file was infected. Users had their main shares on Tuesday and all shares on Wednesday morning, within the three-day RTO [1].

The throughput plan had promised about **six hours** for the data. It took about **31**. The objective was met by margin, not by design [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 25m |
| Time to mitigate | Detected → Mitigated | 1d 55m |
| Time to resolve | Mitigated → Resolved | 21h |
| Total duration | Started → Resolved | 1d 22h 20m |
| Impact duration | Started → Mitigated | 1d 1h 20m |

Mitigation is recorded when the main shares were back, resolution when all shares were open.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Plan against actual [1]

| Measure | Plan | Actual |
| :--- | :--- | :--- |
| Data lost | Up to 24 h | About 14 h of changes |
| Restore time, data only | About 6 h | About 31 h |
| Total time to all shares | 3 days | About 2 days |
| Files restored | About 4.2 million | About 4.2 million |
| Files found infected after scan | — | 0 in restored data |

<a id="sec-exfiltration"></a>

## Exfiltration and notification

The security incident team's forensic review, reported separately, found no sign that data left the network: the head-office firewall and proxy logs showed no outbound transfer above the daily baseline in the 14 days before the attack, and the tool recovered from one server encrypted files but carried no upload component. The review cannot prove a negative, and says so.

The department shares held personal data of about 300 head-office employees: contracts, absence records and payroll queries. Their encryption made that data unavailable for about two days, a personal data breach of availability. On Wednesday 20 September 2028, within the 72 hours, the general counsel decided on the advice of the data protection officer that the breach was unlikely to result in a risk to the employees: no sign of exfiltration, a full restore from clean copies, and about 14 hours of changes to re-enter. The breach was recorded in the breach register with the facts, the effects and the reasons, and the authority was not notified; the employees were informed by the head of the acquired chain's HR. The decision is reopened if forensic evidence of exfiltration appears. The extortion was reported to the police the same day [3] [2].

The incident took about 2,000 hours of work across the incident team, the platform team and the acquired chain's IT staff [1]. No store closed; store planning documents were missing for about a day, because each department's data was opened only after its scan.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Throughput | 9 TB divided by the measured bandwidth of the backup account | Bandwidth was never the limit [1] |
| Files | A file is bytes | Each file needs several metadata operations: permissions, timestamps, directory entries [1] |
| Target service | Parallel streams scale | The new file service caps metadata operations service-wide: about 50 files a second in total [1] |
| Restore test | The May test proves the plan | It restored one folder of large files, not millions of small ones [1] [2] |
| Tier | Tier 3 has three days | It had; a tier-2 data set of the same files would have missed its objective [1] |
| Access | The old domain is gone | A local administrator account from it remained on the servers [2] |

<a id="fig-restore"></a>

![A compromised administrator account encrypts the head-office file servers. Immutable snapshots in a separate backup account are restored into a clean network, where files are restored and scanned at about 38 files a second on average. The clean network writes to new managed file services, which users open department by department.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: The file servers were restored from immutable snapshots into a clean environment

<a id="sec-root_causes"></a>

# Root Causes

**The plan measured the wrong unit.** One stream restored about 15 files a second. Twenty-four streams by department, started on the first afternoon, reached the service's cap of about 50; with the malware scan reading the restored files at the same time, about 39 were sustained. The average over the whole restore was about 38 files a second: 4.2 million files in about 31 hours [1] [2].

**The test did not look like the data.** A folder of large files proved the bandwidth. It could not show a limit that only millions of small files reach [1].

**An account outlived its domain.** The acquired chain's directory had been switched off; a local administrator account it had created stayed on the file servers for their upkeep [2].

<a id="sec-trigger"></a>

# Trigger

An attacker used the local administrator account, whose password the acquired chain's IT had kept unchanged since the directory was switched off, to start encryption on all three file servers at 09:40 [2].

<a id="sec-resolution"></a>

# Resolution

The incident team compared three ways to recover [1]:

<a id="tbl-options"></a>**Table 4.** Three ways to recover [1]

| Option | Data loss | Estimated time | Verdict |
| :--- | :--- | :--- | :--- |
| Pay for a decryption key | None, if it works | Unknown | Rejected by policy and by advice from authorities |
| Restore in place on the cleaned servers | Up to 24 h | About 6 h by throughput plan | Rejected: servers not trusted |
| Restore from immutable snapshots into new file services in the cloud | Up to 24 h | About 6 h by throughput plan | Chosen |

The last clean snapshot, from Sunday night, was confirmed by the backup system's entropy signal. Data was restored into new managed file services in a clean network, scanned and opened department by department: store planning and supplier contracts first, old department shares last [1].

<a id="sec-detection"></a>

# Detection

Users found it 25 minutes after encryption began, when files would not open. Endpoint detection recorded the start but raised no alert for servers outside the retailer's monitoring scope [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 5.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| FS-01 · Remove every local administrator account left from the acquired chain's old domain on all its remaining servers; verified by a scan of local accounts | P0 · Prevent |
| FS-02 · Restore tests for file data use a sample with the real distribution of file sizes and counts; verified by the next quarterly test | P1 · Detect |
| FS-03 · Restore plans state files per second and the target service's metadata limits as well as bytes per second; verified in the recovery plan 2.0 | P1 · Process |
| FS-04 · Move the acquired chain's file data into the recovery vault's scope with pulled immutable copies; verified by a restore from the vault | P1 · Prevent |
| FS-06 · Check every tier-2 data set made of many files against its RTO at measured files per second; verified in the recovery plan 2.0 | P1 · Detect |
| FS-05 · Review shares unread for seven years for deletion with their departments before the next test; verified by the count of files to restore | P2 · Prevent |

<a id="tbl-postmortem-action-owners"></a>**Table 6.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| FS-01 | Acquired chain IT | 2028-09-29 | Done | SEC-512 |
| FS-02 | Lead of the data platform team | 2028-11-15 | Open | DP-401 |
| FS-03 | Data architect; platform | 2028-11-24 | Open | DP-402 |
| FS-04 | Head of infrastructure | 2028-11-30 | Open | DP-403 |
| FS-06 | Data architect; platform | 2028-11-24 | Open | DP-404 |
| FS-05 | Data governance office | 2028-12-15 | Open | DG-77 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The snapshots were immutable and in a separate account; the attacker could not reach them.
- Nobody considered paying.
- Restoring into new services, not in place, meant no trust in servers an attacker had held.
- Departments agreed the order of restore in one meeting.

<a id="sec-went_wrong"></a>

## What went wrong

- A plan in bytes per second for a data set of millions of small files.
- A restore test that did not resemble the data.
- An administrator account left behind by a retired domain.
- File data outside the vault's scope, and outside endpoint alerting.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The data set was tier 3. With a one-day objective, the restore would have failed it by a day.
- The attack stayed on servers that the retailer's own network did not trust.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 7.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -2999:40 2028-05-16 10:00+02:00 | Restore test of the file servers: one folder of 40 GB of large files restored at the planned bandwidth; the throughput plan promises about 6 hours for 9 TB | Restore test report |
| -13:40 2028-09-17 20:00+02:00 | Last nightly immutable snapshot of the file servers in the separate backup account | Backup system |
| +0:00 09:40+02:00 | Ransomware starts encrypting the file servers through the local administrator account kept from the acquired chain's old domain | Endpoint detection |
| +0:25 10:05+02:00 | Users in the former head office report unreadable files; the service desk opens a major incident | Service desk |
| +0:50 10:30+02:00 | The file servers are disconnected from the network; the retailer's own stores and systems show no sign of the attack | Incident record |
| +2:20 12:00+02:00 | Incident team rejects paying and restoring in place; chooses Sunday's snapshot into new managed file services in a clean network; entropy signal of the backup system confirms the snapshot clean | Incident record |
| +5:50 15:30+02:00 | Restore starts with one stream; about 15 files a second | Restore log |
| +7:30 17:10+02:00 | 24 parallel streams by department; the file service's limit on metadata operations caps the total at about 50 files a second; with the scan reading restored files at the same time about 39 a second are sustained | Restore log |
| +25:20 2028-09-19 11:00+02:00 | Store planning and supplier contracts; restored by Monday night and scanned overnight; opened to users with their main department shares | Incident record |
| +37:00 2028-09-19 22:40+02:00 | Restore of all 4.2 million files complete after about 31 hours | Restore log |
| +46:20 2028-09-20 08:00+02:00 | All shares open after the scan found no infected file in the restored data | Incident record |
| +54:20 2028-09-20 16:00+02:00 | General counsel decides on the data protection officer's advice: breach of availability recorded in the register; no notification to the authority; employees informed | Breach register |
| +432:20 2028-10-06 10:00+02:00 | Postmortem review with the incident team; the platform team and the acquired chain's IT | Postmortem |

<a id="sec-supporting_information"></a>

# Supporting Information

- Recovery plan for file and lakehouse data, version 2.0, of this case, which takes up FS-02, FS-03, FS-04 and FS-06.
- The handbook's checklist for recovery: restore throughput measured at full scale, including files per second [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 18.6: Worked Example — Recovering from Encrypted Storage*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch18-backup-restore-disaster-recovery.qmd
2. DocForge data architecture examples (2026). *Keys for the lakehouse and a Monday of ransomware: illustrative assumptions (cases/lakehouse-keys-ransomware/assumptions.yaml)*.
3. European Union (2016). *Regulation (EU) 2016/679 (GDPR), Articles 33 and 34: Notification of a personal data breach*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
