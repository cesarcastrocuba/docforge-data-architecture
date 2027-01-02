# Fridge Readings Go to the Time-Series Extension of the Relational Engine

2028-01-12
<a id="sec-context"></a>

# Context and Problem Statement

The retailer's stores have about **4,000 refrigerated cabinets and cold rooms**. Each sends a temperature reading every 30 seconds, about **11.5 million readings a day**, plus door openings and defrost cycles [1]. Today the readings sit in files on each store's server and are kept for 30 days.

Three groups need them. Food safety rules require evidence of temperatures. Store staff need an alarm within two minutes when a cabinet warms. Maintenance wants trends that predict compressor failures [1]. Where should the readings be stored, for how long and at what resolution, and where should alarms be computed?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Ingestion of 11.5 million readings a day, with peaks of three times that when defrost cycles coincide [1].
- Two years of history for trends and inspectors, under 1 TB [1].
- An alarm within two minutes of a cabinet crossing its threshold [1].
- Evidence that an inspector can verify without administrator rights; the food business operator's own checks under its hazard analysis rely on these records [2] [3].
- No new engine unless the engines the platform team runs cannot meet the targets [4].

<a id="sec-options"></a>

# Considered Options

- Relational table with partitions
- Time-series extension in the relational engine
- Dedicated time-series service

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Time-series extension in the relational engine", because it met every target of the load test but one, and came within 2 % of that one: 34 million readings a day against a peak of 34.5 million, where the test client, not the engine, reached its limit. It runs in the engine the platform team already runs and backs up.

<a id="tbl-retention"></a>**Table 1.** What is stored, at what resolution and for how long [1]

| Data | Resolution | Kept | Purpose |
| :--- | :--- | :--- | :--- |
| Raw readings, door openings, defrost cycles | 30 seconds | 30 days | Investigation of a single event |
| Aggregates per cabinet: minimum, maximum, average | 5 minutes | Two years | Trends, maintenance, inspectors |
| Daily digest of each store's readings | One per store and day | Two years, in a ledger table; each digest also sent to an external timestamping service | Evidence for inspectors |

Tags are limited to what queries filter by: store, cabinet and cabinet type. About 4,000 series, not one per reading attribute [5]. **Alarms are computed by stream processing from the same events, not by queries on the tables** [1].

<a id="fig-readings"></a>

![Cabinets send a reading every 30 seconds to the store gateway, which forwards them to the event stream. The stream feeds the time-series tables, raw for 30 days and five-minute aggregates for two years, and the alarm processor, which sends alarms to store staff. The tables write a daily digest to a ledger table that inspectors verify.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Readings from 4,000 cabinets, stored, aggregated and proved

The load test ran from 4 to 8 December 2027 on a copy of the production engine [4].

<a id="tbl-load"></a>**Table 2.** Load test results, 4 to 8 December 2027 [1] [4]

| Measure | Target | Result |
| :--- | :--- | :--- |
| Ingestion | 11.5 M readings a day, peaks three times (34.5 M) | 34 M a day sustained, just under three times; the limit of the test client, not of the engine |
| Storage for two years | Under 1 TB | About 420 GB projected, with compression and aggregates |
| Alarm delay after threshold | Under 2 minutes | 40 seconds at the 95th percentile |
| Cabinet history for a day | Under 1 s | 120 ms |
| Inspector verification of a day | Without administrator rights, against a digest the operator cannot change | Digest check in minutes, against the timestamped copy |

<a id="sec-consequences"></a>

## Consequences

- Good, because the extension adds no licence cost; storage and compute are about 2,500 euros a month [1].
- Good, because the platform team backs up, patches and monitors the engine already.
- Good, because each day's digest leaves the operator's control: the ledger table chains the readings, and the digest is timestamped by an external service and kept in a write-once bucket that the platform team cannot alter. An inspector checks a day against that copy without trusting the operator. A digest kept only in the operator's own engine would prove nothing [2] [4].
- Neutral, because the project takes three months for two engineers and one data architect, January to March 2028 [1] [4].
- Bad, because the load test did not find the engine's limit, and the handbook's experience is that peak defrost cycles come near the extension's limits [1]. A dedicated service would have more headroom.
- Bad, because a single reading older than 30 days can no longer be shown, only its five-minute aggregate.

<a id="sec-confirmation"></a>

## Confirmation

- Ingestion lag and rejected readings are monitored with an alert at 80 % of the tested rate.
- An alarm test per store each quarter, by warming a test sensor.
- The digest check is run by the food safety team once a month on a random store and day, against the timestamped copy.
- A second load test with two test clients, before the rollout to all stores in March 2028, to find the engine's limit; rollout waits for at least 40 million readings a day.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-table"></a>

## Relational table with partitions

- Good, because it uses one engine and the team's SQL skills.
- Bad, because ingestion and storage reach their limits before two years of history [1].

<a id="sec-option-extension"></a>

## Time-series extension in the relational engine

- Good, because compression and continuous aggregates come in the engine the team runs.
- Bad, because ingestion comes near its limits on peak defrost cycles [1].

<a id="sec-option-service"></a>

## Dedicated time-series service

- Good, because ingestion has headroom and retention is built in.
- Bad, because it is one more engine that the team must learn and run [1].

<a id="sec-more"></a>

# More Information

The second load test, on 6 March 2028 with two clients, reached 52 million readings a day before the engine's ingestion lag passed one minute; the rollout went ahead. Live from 3 April 2028 in all 220 stores [4]. Five months of production confirm the load test: ingestion, storage growth, alarm delay and query times all within their targets [1].

**Note of 1 September 2028.** On Saturday, 12 August 2028, a store lost a cabinet of seafood worth about 4,000 euros. The store and its tables recorded the rise from 2 to 9 degrees; the alarm did not fire. The gateway had lost its connection, buffered an hour of readings and sent them late; the stream processor treated them as history [1]. The storage decision held. The alarm design did not: it watched values and not their absence. The postmortem DATA-2028-19 has the actions. From today, alarms are computed in two places, on the gateway for its own store and in the cloud, and a cabinet that sends nothing for five minutes raises an alarm that reaches the store's duty phone over the mobile network, not the store's panel, which depends on the same connection.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 8.6: Worked Example — Sensor Data from Four Thousand Fridges*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch08-time-series-search-ledger-and-in-memory-stores.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 8.3: Ledger and Immutable Databases*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch08-time-series-search-ledger-and-in-memory-stores.qmd
3. European Union (2004). *Regulation (EC) No 852/2004 of the European Parliament and of the Council on the hygiene of foodstuffs, Article 5 (HACCP)*. https://eur-lex.europa.eu/eli/reg/2004/852/oj
4. DocForge data architecture examples (2026). *A product graph and four thousand fridges: illustrative assumptions (cases/specialized-stores/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 8.1: Time-Series Databases*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch08-time-series-search-ledger-and-in-memory-stores.qmd
