# Recovery Plan: Lakehouse and File Data

*What a restore of lakehouse tables and file shares needs, in which order, and how fast it really goes*

2028-11-24
<a id="sec-scope_and_context"></a>

# Scope and Context

This plan recovers the lakehouse's data and the acquired chain's file data after the loss of a region or a destructive attack. The lakehouse holds about 2,400 tables across four domains and two regions, on its way to about 0.9 petabytes as its event streams are loaded [1]. The acquired chain's file data holds about 9 terabytes in about 4.2 million files [2].

Version 2.0 follows two findings of 2028. In July a restore test could not unwrap a Finance table from the second region, because its regional key was not in escrow [1]. In September the file servers were restored after ransomware in about 31 hours against a plan of six, because the plan counted bytes and the restore was limited by files [2]. Both designs had looked complete on paper.

The minimum viable company's central systems recover by the cyber recovery plan of the security architecture cases; this plan covers the data that the lakehouse and the file shares hold, and uses the same vault. The recovery tiers and objectives are governance's; this plan states how each is met [3].

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

Objectives come from the recovery tiers approved by the data governance office on 28 April 2028: tier 1 recovers in an hour with at most five minutes lost, tier 2 in 24 hours with at most four hours, tier 3 in 72 hours with at most 24 [4]. The tier is the owner's choice; this plan only states how each is met. Rows are listed in recovery order: nothing can be restored before its keys and its backup catalog [3]. Cyber recovery from the vault has longer times, set in the cyber recovery plan.

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Available stock data product | Tier 1 | 4h | 1h | 5m | Warm standby |
| Backup catalog and backup accounts | Tier 1 | 4h | 1h | 5m | Multi-site |
| Key services and escrowed lakehouse keys | Tier 1 | 4h | 1h | 0m | Multi-site |
| Lakehouse Finance tables | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Store planning documents (acquired chain) | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Supplier contracts (acquired chain) | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Department shares (acquired chain) | Tier 3 | 7d | 72h | 24h | Backup and restore |
| Lakehouse Commerce and Supply Chain tables | Tier 3 | 7d | 72h | 24h | Backup and restore |
| Scanned delivery notes (acquired chain) | Tier 3 | 7d | 72h | 24h | Backup and restore |

Two rows changed tier in version 2.0. Store planning documents and supplier contracts were tier 3 inside the file servers' single entry; their owners moved them to tier 2, because the stores need planning documents within a day and the restore order of September already put them first. Tier 2 allows four hours of loss, so their snapshots now run every four hours instead of nightly [2] [4].

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-risks"></a>**Table 2.** Threats and what the plan does about them

| Threat | What it would hit | What this plan does |
| :--- | :--- | :--- |
| Ransomware through an administrative account | Production data and any backup the account reaches | Backups in separate accounts with separate administrators; immutable copies; pulled copies in the vault [5] |
| Loss of a region | Half of the lakehouse's replicas and that region's key service | Every regional key escrowed; restore from either region tested [1] |
| Lost or unescrowed key | Every copy encrypted under it | Escrow job reads both key services; daily check against the vault |
| A restore slower than its objective | File data sets of millions of files | Plans in files per second; tests with the real distribution of file sizes [2] |
| A copy taken after the attacker's first activity | The newest copies | Entropy signal and scan before restore; recovery point chosen backwards [5] |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

- **Keys and backup catalog, multi-site.** Every lakehouse key is generated in the retailer's hardware module, imported into both regions' key services and escrowed in the vault's hardware partition; the backup catalog is replicated to the vault [1].
- **Available stock, warm standby.** Governance put the available stock data product in tier 1 because product pages and reservations read it. Its second region takes over within an hour; it is not restored from backup.
- **Lakehouse tables, backup and restore.** Daily backups kept 35 days, each generation under its own key; monthly copies pulled into the vault and kept a year [1]. Tier-2 tables, the Finance domain's, also get table snapshots every four hours, kept seven days in the separate backup account: a daily backup alone cannot meet a four-hour RPO [4].
- **File data, backup and restore.** Nightly immutable snapshots in a separate backup account and, since November 2028, pulled copies in the vault [2].

<a id="sec-files"></a>

## Restore rate in files, not only bytes

A restore plan states both rates and takes the slower. For file data the slower is almost always files: each file needs several metadata operations, and a file service has a limit on them per service [2].

<a id="tbl-files"></a>**Table 3.** Restore time per data set, in files per second [2] [4]

| Data set | Files | Size | At 38 files/s (September) | At 50 files/s (planning rate) | At 140 files/s (November test) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Store planning documents | About 0.4 million | 1.1 TB | About 3 h | About 2 h 15 min | About 50 min |
| Supplier contracts | About 0.25 million | 0.6 TB | About 2 h | About 1 h 25 min | About 30 min |
| Scanned delivery notes | About 1.6 million | 3.2 TB | About 12 h | About 8 h 50 min | About 3 h 10 min |
| Department shares | About 1.95 million | 4.1 TB | About 14 h | About 10 h 50 min | About 3 h 50 min |

The vault's file service runs on a tier with a higher limit on metadata operations; the test of 16 November reached about 140 files a second with 24 streams on a sample of 420,000 files with the real distribution of sizes [4]. That rate is measured on a tenth of the data. Until a full-scale test confirms it, the plan uses 50 files a second for any decision about an objective.

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

1. **Declare** and choose the scenario: regional loss, or attack. An attack moves recovery to the vault's clean environment.
2. **Keys first.** Confirm that every key of the data sets to restore is available, from the surviving region's key service or from escrow. Stop and escalate on any missing key [1].
3. **Choose the recovery point** backwards: the newest copy that the entropy signal and a scan show clean [5].
4. **Restore in tier order**, file data by department in the order of [Table 3](#tbl-files), with as many streams as the target service's limit rewards.
5. **Scan and open** each data set before users reach it; record files restored against files in the copy.
6. **Return to normal:** new keys for data restored after an attack; old keys kept only to read old copies.

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 4.** Roles

| Role | Decides | Executes |
| :--- | :--- | :--- |
| Incident commander, security operations | Declaration, scenario, ransom position | Command and statements |
| Lead of the data platform team | Recovery point, restore order within a tier | Restores and scans |
| Domain data owners | Acceptance of data loss per data set | Confirm data sets usable |
| Head of infrastructure | Use of the vault | Clean environment, escrowed keys |
| Acquired chain IT | — | Access to old systems and their users |

Departments learn the order of restore before it starts; in September one meeting agreed it [2].

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

Restore tests follow governance's tiers: quarterly for tier 1, half-yearly for tier 2 and yearly for tier 3; file data of the acquired chain is tested half-yearly until a full-scale restore has passed. A lakehouse test restores a table from each region, chosen at random, into the vault's clean environment with escrowed keys only. A file test uses a sample with the real distribution of file sizes and counts [1] [2].

<a id="tbl-bcdr-tests"></a>**Table 5.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Available stock data product | 2028-10-19 | Pass |
| Backup catalog and backup accounts | 2028-11-09 | Pass |
| Key services and escrowed lakehouse keys | 2028-11-09 | Pass |
| Lakehouse Finance tables | 2028-11-09 | Pass |
| Store planning documents (acquired chain) | 2028-11-16 | Pass |
| Supplier contracts (acquired chain) | 2028-11-16 | Pass |
| Department shares (acquired chain) | 2028-11-16 | Partial |
| Lakehouse Commerce and Supply Chain tables | 2028-11-09 | Pass |
| Scanned delivery notes (acquired chain) | 2028-11-16 | Pass |

Department shares are **partial**: the sample restored at the measured rate, and about 0.7 million files unread for seven years are under review for deletion by 15 December 2028. A full-scale restore of all file data from the vault is planned for February 2029 [4].

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed every six months, after every restore that misses its objective, and whenever a region, a key or a data set is added. Version 2.0 was approved on 24 November 2028; the next review, on 31 May 2029, follows the full-scale file restore and the first annual key rotation.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 17.6: Worked Example — Keys for the Lakehouse*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch17-encryption-key-management-data.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 18.6: Worked Example — Recovering from Encrypted Storage*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch18-backup-restore-disaster-recovery.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 18.1: Recovery Objectives and Data Classes*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch18-backup-restore-disaster-recovery.qmd
4. DocForge data architecture examples (2026). *Keys for the lakehouse and a Monday of ransomware: illustrative assumptions (cases/lakehouse-keys-ransomware/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 18.3: Immutable Backups and Ransomware*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch18-backup-restore-disaster-recovery.qmd
