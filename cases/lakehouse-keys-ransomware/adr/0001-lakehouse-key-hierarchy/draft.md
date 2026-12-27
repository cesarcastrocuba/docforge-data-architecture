---
title: "Lakehouse Data Is Encrypted under Keys per Domain and Class, with Data Keys per Table and Backup Generation"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2028-02-25"
decision_makers:
  - "Data architect, platform"
  - "Chief data officer"
consulted:
  - "Lead of the data platform team"
  - "Security architect"
  - "Domain data owners of Commerce, Merchandising, Supply Chain and Finance"
  - "Data governance office"
informed:
  - "Chief information security officer"
  - "Head of infrastructure, owner of the recovery vault"
tags:
  - "encryption"
  - "keys"
  - "backup"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

The lakehouse holds about **2,400 tables** across four domains and two cloud regions, and will hold about **0.9 petabytes** once its event streams are loaded. Storage encryption with provider-managed keys is on by default [@kr-handbook-17-6]. The encryption standard approved on 31 January 2028 requires customer-managed keys for confidential data and keys in hardware modules for restricted classes. It also requires that deleted data be unreadable in daily backups within their retention of 35 days [@kr-handbook-17-6] [@kr-assumptions].

The recovery vault already holds escrowed keys for the critical stores of the minimum viable company [@kr-handbook-17-6]. The design must be in place within four months. Which keys should protect the lakehouse, who owns them, and how does deletion reach the backups?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- No single key whose loss or exposure affects the whole lakehouse [@kr-handbook-17-3].
- Keys follow ownership and classes, so a domain owner can see and approve what protects their data.
- Deleted data unreadable in every copy within the backups' retention [@kr-handbook-17-5].
- Every key recoverable from the vault, in both regions [@kr-handbook-17-6].
- A number of keys the platform team can run, rotate and escrow.

# Considered Options {#sec-options}

- One customer-managed key for the whole lakehouse
- Keys per domain and class, data keys per table and backup generation
- Keys per customer for crypto-shredding

# Decision Outcome {#sec-outcome}

Chosen option: "Keys per domain and class, data keys per table and backup generation", because it matches ownership and classes with about 30 keys to manage, and it makes deleted data unreadable in backups by destroying one key per generation.

- **Key-encryption keys.** Each domain and class gets a customer-managed key-encryption key. Each is **generated in the retailer's hardware module and imported into the key services of both regions** under one identifier; keys created inside a cloud key service usually cannot be exported, and an unexportable key cannot be escrowed [@kr-handbook-17-6] [@kr-handbook-17-3]. Restricted classes use a key ring backed by hardware modules in the cloud as well.
- **Data keys.** Each table has its own data keys, wrapped by its domain key [@kr-handbook-17-6].
- **Backup generations.** Each daily backup generation has its own key, destroyed at the end of its 35-day retention; monthly vault copies have keys destroyed after one year [@kr-handbook-17-6].
- **Separation of duties.** Domain data owners own their keys; the platform team administers them without rights to read restricted data [@kr-handbook-17-6].
- **Individual erasure.** Rows are removed from tables with snapshot expiry; copies in backups become unreadable when their generation's key is destroyed, within 35 days for daily backups and within a year for monthly vault copies, which is what the erasure procedure tells the person [@kr-handbook-17-6] [@kr-gdpr-17].
- **Escrow.** The original of every key-encryption key goes from the retailer's hardware module to the vault's hardware partition, as the vault's rule requires for keys that protect data in its scope. An escrow job compares the escrowed originals with the keys in use [@kr-handbook-17-6].

```diagram
type: dataflow
id: fig-keys
title: "Domain keys wrap table and backup keys"
orientation: portrait
alt: "The retailer's hardware module generates the root, restricted and domain keys. The domain keys are imported into the key services of both regions, about 30 domain and class keys. The domain keys wrap about 2,400 table data keys and the keys of each backup generation, destroyed after 35 days. The escrow job copies the originals from the hardware module to the recovery vault."
elements:
  - {id: hsm, kind: store, label: "D1 Retailer's hardware module", at: [0, 1]}
  - {id: ks, kind: process, label: "1. Import, both regions", at: [1, 1]}
  - {id: dk, kind: store, label: "D2 About 30 domain keys", at: [2, 1]}
  - {id: wrap, kind: process, label: "2. Wrap and unwrap", at: [3, 1]}
  - {id: tk, kind: store, label: "D3 Table data keys", at: [4, 0]}
  - {id: bk, kind: store, label: "D4 Backup generation keys", at: [4, 2]}
  - {id: esc, kind: process, label: "3. Escrow job", at: [0, 2]}
  - {id: vault, kind: external, label: "Recovery vault", at: [1, 2]}
relations:
  - {from: hsm, to: ks, label: "Originals"}
  - {from: ks, to: dk, label: "Imported keys"}
  - {from: dk, to: wrap, label: "Wraps"}
  - {from: wrap, to: tk, label: "About 2,400"}
  - {from: wrap, to: bk, label: "Destroyed after 35 days"}
  - {from: hsm, to: esc, label: "Originals"}
  - {from: esc, to: vault, label: "Escrow"}
```

## Consequences {#sec-consequences}

- Good, because one exposed or lost key affects one domain and class, not the lakehouse.
- Good, because annual rotation rewraps table keys without rewriting data [@kr-handbook-17-5].
- Good, because deletion reaches every daily backup within 35 days and every monthly vault copy within a year, by key destruction [@kr-handbook-17-6].
- Neutral, because the design and migration take about three months for two platform engineers and one security architect, March to May 2028 [@kr-handbook-17-6] [@kr-assumptions].
- Bad, because about a fifth of the data is cold and needs a one-off rewrite; compaction re-encrypts the active files [@kr-handbook-17-6].
- Bad, because an individual's data in a backup stays readable until its generation expires; a key per customer would remove it at once, at 7.2 million keys [@kr-handbook-17-6].

## Confirmation {#sec-confirmation}

- A key inventory lists every key with its stores, regions, owner, rotation, escrow location and destruction rule, following the key states and inventory practice of NIST SP 800-57 [@kr-handbook-17-6] [@kr-nist-800-57].
- The quarterly restore test restores a table into the vault's clean environment with escrowed keys only.
- Annual rotation is timed and reported; the first is due in May 2029.

# Pros and Cons of the Options {#sec-pros-cons}

## One customer-managed key for the whole lakehouse {#sec-option-one}

- Good, because there is one key to manage.
- Bad, because one key exposes or loses everything [@kr-handbook-17-6].

## Keys per domain and class, data keys per table and backup generation {#sec-option-domain}

- Good, because keys match ownership and classes, with about 30 to manage [@kr-handbook-17-6].
- Bad, because individual erasure in copies waits for the generation's retention.

## Keys per customer for crypto-shredding {#sec-option-customer}

- Good, because one customer's data becomes unreadable in all copies at once [@kr-handbook-17-5].
- Bad, because about 7.2 million keys put a key management load on every read and write [@kr-handbook-17-6].

# More Information {#sec-more}

Live on 31 May 2028 with about 30 key-encryption keys in two regions. The migration rewrapped about 2,400 table keys; a rehearsal of annual rotation took about three hours [@kr-handbook-17-6] [@kr-assumptions].

**Note of 21 July 2028.** On 13 July, six weeks after go-live, the quarterly restore test restored a Finance table from the second region into the vault's clean environment. Its data keys could not be unwrapped. The second region's replica used a regional Finance key, created inside the regional key service by the platform team when replication was set up, against the design. It had a different identifier and no imported, escrowed original. The escrow job read its keys from a list of the primary region's keys, so the gap went unseen [@kr-handbook-17-6].

Nothing was lost; the primary region was healthy. In a regional disaster the Finance tables of the second region would have been readable only while that region's key service lived, and locked once the vault was needed. On 20 July the regional key was replaced with one generated in the retailer's hardware module, imported into both regions and escrowed, and the Finance table keys were re-wrapped. The escrow job now reconciles the key inventories of both regions against the escrowed originals, not against a list, and fails on any key it cannot match; the restore test picks a table from each region at random [@kr-handbook-17-6]. The vault's first exercise in August 2026 stopped on a key that was never escrowed. That lesson was learned for one database and not for the platform.
