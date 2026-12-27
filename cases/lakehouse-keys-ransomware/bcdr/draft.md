---
title: "Recovery Plan: Lakehouse and File Data"
doc_type: bcdr
subtitle: "What a restore of lakehouse tables and file shares needs, in which order, and how fast it really goes"
organisation: "Quillmere Retail Group"
version: "2.0.0"
status: Approved
owner: "Data architect, platform"
review_date: "2029-05-31"
language: en
date: "2028-11-24"
data:
  services: "data/services.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Data architect, platform"
  reviewers:
    - "Lead of the data platform team"
    - "Head of infrastructure, owner of the recovery vault"
    - "Domain data owners"
    - "Acquired chain IT"
  approvers:
    - "Chief information security officer"
    - "Chief data officer"
  history:
    - version: "1.0.0"
      date: "2028-04-28"
      author: "Data architect, platform"
      changes: "Lakehouse data sets mapped to the recovery tiers approved by governance on 28 April 2028; restore order; key dependencies"
    - version: "2.0.0"
      date: "2028-11-24"
      author: "Data architect, platform"
      changes: "After the regional key gap of July and the file server restore of September: keys from both regions as a recovery dependency; the acquired chain's file data in the vault's scope; restore plans in files per second as well as bytes; tests with realistic samples; store planning and supplier contracts moved to tier 2"
---

# Scope and Context {#sec-scope_and_context}

This plan recovers the lakehouse's data and the acquired chain's file data after the loss of a region or a destructive attack. The lakehouse holds about 2,400 tables across four domains and two regions, on its way to about 0.9 petabytes as its event streams are loaded [@kr-handbook-17-6]. The acquired chain's file data holds about 9 terabytes in about 4.2 million files [@kr-handbook-18-6].

Version 2.0 follows two findings of 2028. In July a restore test could not unwrap a Finance table from the second region, because its regional key was not in escrow [@kr-handbook-17-6]. In September the file servers were restored after ransomware in about 31 hours against a plan of six, because the plan counted bytes and the restore was limited by files [@kr-handbook-18-6]. Both designs had looked complete on paper.

The minimum viable company's central systems recover by the cyber recovery plan of the security architecture cases; this plan covers the data that the lakehouse and the file shares hold, and uses the same vault. The recovery tiers and objectives are governance's; this plan states how each is met [@kr-handbook-18-1].

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

Objectives come from the recovery tiers approved by the data governance office on 28 April 2028: tier 1 recovers in an hour with at most five minutes lost, tier 2 in 24 hours with at most four hours, tier 3 in 72 hours with at most 24 [@kr-assumptions]. The tier is the owner's choice; this plan only states how each is met. Rows are listed in recovery order: nothing can be restored before its keys and its backup catalog [@kr-handbook-18-1]. Cyber recovery from the vault has longer times, set in the cyber recovery plan.

<!-- bcdr-bia -->

Two rows changed tier in version 2.0. Store planning documents and supplier contracts were tier 3 inside the file servers' single entry; their owners moved them to tier 2, because the stores need planning documents within a day and the restore order of September already put them first. Tier 2 allows four hours of loss, so their snapshots now run every four hours instead of nightly [@kr-handbook-18-6] [@kr-assumptions].

# Risk Assessment {#sec-risk_assessment}

| Threat | What it would hit | What this plan does |
| :--- | :--- | :--- |
| Ransomware through an administrative account | Production data and any backup the account reaches | Backups in separate accounts with separate administrators; immutable copies; pulled copies in the vault [@kr-handbook-18-3] |
| Loss of a region | Half of the lakehouse's replicas and that region's key service | Every regional key escrowed; restore from either region tested [@kr-handbook-17-6] |
| Lost or unescrowed key | Every copy encrypted under it | Escrow job reads both key services; daily check against the vault |
| A restore slower than its objective | File data sets of millions of files | Plans in files per second; tests with the real distribution of file sizes [@kr-handbook-18-6] |
| A copy taken after the attacker's first activity | The newest copies | Entropy signal and scan before restore; recovery point chosen backwards [@kr-handbook-18-3] |

: Threats and what the plan does about them {#tbl-risks}

# Continuity Strategies {#sec-continuity_strategies}

- **Keys and backup catalog, multi-site.** Every lakehouse key is generated in the retailer's hardware module, imported into both regions' key services and escrowed in the vault's hardware partition; the backup catalog is replicated to the vault [@kr-handbook-17-6].
- **Available stock, warm standby.** Governance put the available stock data product in tier 1 because product pages and reservations read it. Its second region takes over within an hour; it is not restored from backup.
- **Lakehouse tables, backup and restore.** Daily backups kept 35 days, each generation under its own key; monthly copies pulled into the vault and kept a year [@kr-handbook-17-6]. Tier-2 tables, the Finance domain's, also get table snapshots every four hours, kept seven days in the separate backup account: a daily backup alone cannot meet a four-hour RPO [@kr-assumptions].
- **File data, backup and restore.** Nightly immutable snapshots in a separate backup account and, since November 2028, pulled copies in the vault [@kr-handbook-18-6].

## Restore rate in files, not only bytes {#sec-files}

A restore plan states both rates and takes the slower. For file data the slower is almost always files: each file needs several metadata operations, and a file service has a limit on them per service [@kr-handbook-18-6].

| Data set | Files | Size | At 38 files/s (September) | At 50 files/s (planning rate) | At 140 files/s (November test) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Store planning documents | About 0.4 million | 1.1 TB | About 3 h | About 2 h 15 min | About 50 min |
| Supplier contracts | About 0.25 million | 0.6 TB | About 2 h | About 1 h 25 min | About 30 min |
| Scanned delivery notes | About 1.6 million | 3.2 TB | About 12 h | About 8 h 50 min | About 3 h 10 min |
| Department shares | About 1.95 million | 4.1 TB | About 14 h | About 10 h 50 min | About 3 h 50 min |

: Restore time per data set, in files per second [@kr-handbook-18-6] [@kr-assumptions] {#tbl-files}

The vault's file service runs on a tier with a higher limit on metadata operations; the test of 16 November reached about 140 files a second with 24 streams on a sample of 420,000 files with the real distribution of sizes [@kr-assumptions]. That rate is measured on a tenth of the data. Until a full-scale test confirms it, the plan uses 50 files a second for any decision about an objective.

# Recovery Procedures {#sec-recovery_procedures}

1. **Declare** and choose the scenario: regional loss, or attack. An attack moves recovery to the vault's clean environment.
2. **Keys first.** Confirm that every key of the data sets to restore is available, from the surviving region's key service or from escrow. Stop and escalate on any missing key [@kr-handbook-17-6].
3. **Choose the recovery point** backwards: the newest copy that the entropy signal and a scan show clean [@kr-handbook-18-3].
4. **Restore in tier order**, file data by department in the order of @tbl-files, with as many streams as the target service's limit rewards.
5. **Scan and open** each data set before users reach it; record files restored against files in the copy.
6. **Return to normal:** new keys for data restored after an attack; old keys kept only to read old copies.

# Roles and Communication {#sec-roles_and_communication}

| Role | Decides | Executes |
| :--- | :--- | :--- |
| Incident commander, security operations | Declaration, scenario, ransom position | Command and statements |
| Lead of the data platform team | Recovery point, restore order within a tier | Restores and scans |
| Domain data owners | Acceptance of data loss per data set | Confirm data sets usable |
| Head of infrastructure | Use of the vault | Clean environment, escrowed keys |
| Acquired chain IT | — | Access to old systems and their users |

: Roles {#tbl-roles}

Departments learn the order of restore before it starts; in September one meeting agreed it [@kr-handbook-18-6].

# Exercising and Testing {#sec-exercising_and_testing}

Restore tests follow governance's tiers: quarterly for tier 1, half-yearly for tier 2 and yearly for tier 3; file data of the acquired chain is tested half-yearly until a full-scale restore has passed. A lakehouse test restores a table from each region, chosen at random, into the vault's clean environment with escrowed keys only. A file test uses a sample with the real distribution of file sizes and counts [@kr-handbook-17-6] [@kr-handbook-18-6].

<!-- bcdr-tests -->

Department shares are **partial**: the sample restored at the measured rate, and about 0.7 million files unread for seven years are under review for deletion by 15 December 2028. A full-scale restore of all file data from the vault is planned for February 2029 [@kr-assumptions].

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed every six months, after every restore that misses its objective, and whenever a region, a key or a data set is added. Version 2.0 was approved on 24 November 2028; the next review, on 31 May 2029, follows the full-scale file restore and the first annual key rotation.
