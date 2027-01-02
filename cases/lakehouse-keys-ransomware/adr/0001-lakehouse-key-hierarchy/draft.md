# Lakehouse Data Is Encrypted under Keys per Domain and Class, with Data Keys per Table and Backup Generation

2028-02-25
<a id="sec-context"></a>

# Context and Problem Statement

The lakehouse holds about **2,400 tables** across four domains and two cloud regions, and will hold about **0.9 petabytes** once its event streams are loaded. Storage encryption with provider-managed keys is on by default [1]. The encryption standard approved on 31 January 2028 requires customer-managed keys for confidential data and keys in hardware modules for restricted classes. It also requires that deleted data be unreadable in daily backups within their retention of 35 days [1] [2].

The recovery vault already holds escrowed keys for the critical stores of the minimum viable company [1]. The design must be in place within four months. Which keys should protect the lakehouse, who owns them, and how does deletion reach the backups?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- No single key whose loss or exposure affects the whole lakehouse [3].
- Keys follow ownership and classes, so a domain owner can see and approve what protects their data.
- Deleted data unreadable in every copy within the backups' retention [4].
- Every key recoverable from the vault, in both regions [1].
- A number of keys the platform team can run, rotate and escrow.

<a id="sec-options"></a>

# Considered Options

- One customer-managed key for the whole lakehouse
- Keys per domain and class, data keys per table and backup generation
- Keys per customer for crypto-shredding

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Keys per domain and class, data keys per table and backup generation", because it matches ownership and classes with about 30 keys to manage, and it makes deleted data unreadable in backups by destroying one key per generation.

- **Key-encryption keys.** Each domain and class gets a customer-managed key-encryption key. Each is **generated in the retailer's hardware module and imported into the key services of both regions** under one identifier; keys created inside a cloud key service usually cannot be exported, and an unexportable key cannot be escrowed [1] [3]. Restricted classes use a key ring backed by hardware modules in the cloud as well.
- **Data keys.** Each table has its own data keys, wrapped by its domain key [1].
- **Backup generations.** Each daily backup generation has its own key, destroyed at the end of its 35-day retention; monthly vault copies have keys destroyed after one year [1].
- **Separation of duties.** Domain data owners own their keys; the platform team administers them without rights to read restricted data [1].
- **Individual erasure.** Rows are removed from tables with snapshot expiry; copies in backups become unreadable when their generation's key is destroyed, within 35 days for daily backups and within a year for monthly vault copies, which is what the erasure procedure tells the person [1] [5].
- **Escrow.** The original of every key-encryption key goes from the retailer's hardware module to the vault's hardware partition, as the vault's rule requires for keys that protect data in its scope. An escrow job compares the escrowed originals with the keys in use [1].

<a id="fig-keys"></a>

![The retailer's hardware module generates the root, restricted and domain keys. The domain keys are imported into the key services of both regions, about 30 domain and class keys. The domain keys wrap about 2,400 table data keys and the keys of each backup generation, destroyed after 35 days. The escrow job copies the originals from the hardware module to the recovery vault.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Domain keys wrap table and backup keys

<a id="sec-consequences"></a>

## Consequences

- Good, because one exposed or lost key affects one domain and class, not the lakehouse.
- Good, because annual rotation rewraps table keys without rewriting data [4].
- Good, because deletion reaches every daily backup within 35 days and every monthly vault copy within a year, by key destruction [1].
- Neutral, because the design and migration take about three months for two platform engineers and one security architect, March to May 2028 [1] [2].
- Bad, because about a fifth of the data is cold and needs a one-off rewrite; compaction re-encrypts the active files [1].
- Bad, because an individual's data in a backup stays readable until its generation expires; a key per customer would remove it at once, at 7.2 million keys [1].

<a id="sec-confirmation"></a>

## Confirmation

- A key inventory lists every key with its stores, regions, owner, rotation, escrow location and destruction rule, following the key states and inventory practice of NIST SP 800-57 [1] [6].
- The quarterly restore test restores a table into the vault's clean environment with escrowed keys only.
- Annual rotation is timed and reported; the first is due in May 2029.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-one"></a>

## One customer-managed key for the whole lakehouse

- Good, because there is one key to manage.
- Bad, because one key exposes or loses everything [1].

<a id="sec-option-domain"></a>

## Keys per domain and class, data keys per table and backup generation

- Good, because keys match ownership and classes, with about 30 to manage [1].
- Bad, because individual erasure in copies waits for the generation's retention.

<a id="sec-option-customer"></a>

## Keys per customer for crypto-shredding

- Good, because one customer's data becomes unreadable in all copies at once [4].
- Bad, because about 7.2 million keys put a key management load on every read and write [1].

<a id="sec-more"></a>

# More Information

Live on 31 May 2028 with about 30 key-encryption keys in two regions. The migration rewrapped about 2,400 table keys; a rehearsal of annual rotation took about three hours [1] [2].

**Note of 21 July 2028.** On 13 July, six weeks after go-live, the quarterly restore test restored a Finance table from the second region into the vault's clean environment. Its data keys could not be unwrapped. The second region's replica used a regional Finance key, created inside the regional key service by the platform team when replication was set up, against the design. It had a different identifier and no imported, escrowed original. The escrow job read its keys from a list of the primary region's keys, so the gap went unseen [1].

Nothing was lost; the primary region was healthy. In a regional disaster the Finance tables of the second region would have been readable only while that region's key service lived, and locked once the vault was needed. On 20 July the regional key was replaced with one generated in the retailer's hardware module, imported into both regions and escrowed, and the Finance table keys were re-wrapped. The escrow job now reconciles the key inventories of both regions against the escrowed originals, not against a list, and fails on any key it cannot match; the restore test picks a table from each region at random [1]. The vault's first exercise in August 2026 stopped on a key that was never escrowed. That lesson was learned for one database and not for the platform.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 17.6: Worked Example — Keys for the Lakehouse*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch17-encryption-key-management-data.qmd
2. DocForge data architecture examples (2026). *Keys for the lakehouse and a Monday of ransomware: illustrative assumptions (cases/lakehouse-keys-ransomware/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 17.3: Customer-Managed Keys and Hardware Security Modules*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch17-encryption-key-management-data.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 17.5: Crypto-Shredding and Key Rotation*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch17-encryption-key-management-data.qmd
5. European Union (2016). *Regulation (EU) 2016/679 (GDPR), Article 17: Right to erasure*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
6. National Institute of Standards and Technology (2020). *NIST SP 800-57 Part 1 Rev. 5, Recommendation for Key Management: Part 1 – General*. https://doi.org/10.6028/NIST.SP.800-57pt1r5
