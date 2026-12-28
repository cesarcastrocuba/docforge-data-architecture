---
title: Keys for the lakehouse and a Monday of ransomware
summary: Customer-managed keys for a lakehouse in two regions, a restore test that could not unwrap a regional key, and ransomware on the acquired chain's file servers that a throughput plan promised to restore in six hours and that took thirty-one.
source:
  title: Data Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch18-backup-restore-disaster-recovery.qmd
  section: "17.6, 18.6"
---
# Keys for the lakehouse and a Monday of ransomware

This is the brief the data architects work from. Facts marked *(handbook 17.6)* or similar come from the
section of the *Data Architecture Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group has run one lakehouse since January 2028, and all three divisions have reported from it since August 2028: about 2,400 tables, four
domains and two cloud regions, growing toward about 0.9 petabytes as its event streams are loaded
*(handbook 17.6)*. On 31 January 2028 the data
governance office approved an encryption standard: customer-managed keys for confidential data, keys
in hardware modules for restricted classes, and deleted data unreadable in daily backups within their
35 days *(handbook 17.6; date assumed)*. In April it set recovery tiers for the critical data sets
*(assumed)*. The cyber recovery vault already held escrowed keys for the critical stores of the
minimum viable company *(handbook 17.6)*.

The acquired Vantmoor chain still ran file servers at its former head office, in tier 3 and outside
the vault *(handbook 18.6)*. This case follows the lakehouse's keys from their design in February 2028
and the file servers from a Monday in September 2028 to the plan that took both into the vault.

## 2. Business context and drivers

- **A standard with a deadline.** The key design had to be in place within four months
  *(handbook 17.6)*.
- **Deletion that reaches the backups.** Deleted data must be unreadable in daily backups within their
  35-day retention *(handbook 17.6)*.
- **Ransomware at peers.** The risk committee asked for the readiness of recovery after a competitor's
  attack *(assumed)*.
- **Accounts that outlived their domain.** The acquired chain's directory was switched off in 2026, as
  the security architecture cases record; here the case departs from the handbook, whose domain is retired
  after the attack. Its file servers kept a local administrator account from that
  domain, used by the acquired chain's IT for their upkeep *(handbook 18.6; the account is assumed)*.

## 3. Current state

| Area | February 2028 |
| --- | --- |
| Lakehouse | About 2,400 tables, four domains, two regions; about 0.9 PB once the event streams are loaded *(handbook 17.6)* |
| Encryption | Storage encryption with provider-managed keys, on by default *(handbook 17.6)* |
| Escrow | Keys of the minimum viable company's stores in the vault; some lakehouse keys *(handbook 17.6)* |
| Backups of the lakehouse | Daily, kept 35 days; monthly copies in the vault, kept a year *(handbook 17.6)* |
| Acquired chain's file servers | About 9 TB, about 4.2 million files; tier 3: RPO 24 h, RTO three days *(handbook 18.6)* |
| Their backups | Nightly immutable snapshots in a separate backup account; outside the vault *(handbook 18.6)* |

## 4. The problem

*How is data protected by keys that the retailer controls without making those keys the reason a
restore fails, and how long does a restore really take?* Both questions have the same trap. A design
that looks complete on paper, a key inventory or a throughput plan, is only proved by a restore that
looks like the real one.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Control of keys | Confidential data under customer-managed keys with owners | All, by June 2028 *(assumed)* |
| Restricted classes | Keys in hardware modules | All *(handbook 17.6)* |
| Deletion reaches backups | Deleted data unreadable in daily backups | Within 35 days *(handbook 17.6)* |
| Recoverable keys | Lakehouse keys escrowed in the vault | All, both regions *(handbook 17.6)* |
| File data recovered in time | Restore of a tier-3 file data set | Within three days *(handbook 18.6)* |

## 6. Scope

**In scope:** the key hierarchy of the lakehouse and its escrow; the recovery of the acquired chain's
file servers after ransomware; the recovery plan for file and lakehouse data after both.

**Out of scope:** the vault's design and the minimum viable company, covered by the security
architecture cases; the encryption standard and recovery tiers themselves, which governance owns;
the forensic investigation.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief data officer | Standard met on time | Sponsor (A) |
| Data architect, platform | One key design for all domains | Authors the decision record (R) |
| Domain data owners | Own their keys | Approve key policies (A per domain) |
| Lead of the data platform team | Administers keys without reading restricted data | Runs keys and restores (R) |
| Chief information security officer | Escrow, incident command | Approves the recovery plan (A) |
| Acquired chain IT | Its file servers and old domain | Consulted, then informed (C) |
| Head of store operations | Store planning documents back first | Consulted on restore order (C) |

## 8. Requirements

1. Decide the key hierarchy of the lakehouse: keys, owners, rotation, escrow and destruction.
2. Learn from the ransomware recovery of the acquired chain's file servers.
3. A recovery plan for file and lakehouse data that states what a restore needs and how fast it goes.

## 9. Constraints

- The design within four months; about three months of migration *(handbook 17.6)*.
- The platform team administers keys without rights to read restricted data *(handbook 17.6)*.
- Paying a ransom is excluded by policy *(handbook 18.6)*.

## 10. Assumptions and open questions

The calendar, the number of streams in the plan, the services of the plan and their test results
are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **decision record** for the key hierarchy.
2. A **postmortem** of the file server recovery.
3. A **recovery plan** for file and lakehouse data.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Decision record | Requirement 1 |
| Postmortem | Requirement 2 |
| Recovery plan | Requirement 3 |

## Trade-offs accepted

- About 30 keys per domain and class, not 7.2 million per customer: individual erasure in copies relies
  on destroying a backup generation's key at the end of its retention, not on a key per person
  *(handbook 17.6)*.
- Restore into new managed file services in a clean network, not in place on the cleaned servers,
  costs slightly more a year and removes their administration *(handbook 18.6)*.
- Old shares unread for seven years were reviewed for deletion before the next test, to reduce the files
  to restore *(handbook 18.6)*.

## What happened

- **A regional key not in the vault.** Six weeks after go-live, the quarterly restore test could not
  unwrap a Finance table restored from the second region: its regional key had never been escrowed
  *(handbook 17.6)*.
- **Six hours that took thirty-one.** On Monday, 18 September 2028, ransomware encrypted the acquired
  chain's file servers. The restore took about 31 hours instead of six, because the new file service
  restored about 38 files a second, not bytes at the planned rate *(handbook 18.6; date assumed)*.
- **Later.** All shares were back in about two days, within the three-day objective by margin, not by
  design. The file data moved into the vault's scope in November 2028 *(handbook 18.6; month assumed)*.

## Provenance

The facts come from Sections 17.6 and 18.6 of the *Data Architecture Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Security architecture cases*: [Day-1 security for the acquired chain](https://cesarcastrocuba.github.io/docforge-security-architecture/site/acquired-chain-day-one/index.html)
- *Data governance cases*: [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html)
- *Data engineering cases*: [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html)
