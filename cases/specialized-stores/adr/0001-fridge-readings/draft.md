---
title: "Fridge Readings Go to the Time-Series Extension of the Relational Engine"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2028-01-12"
decision_makers:
  - "Data architect, store systems"
  - "Head of store operations"
consulted:
  - "Lead of the data platform team"
  - "Food safety manager"
  - "Maintenance lead"
  - "Store systems team"
informed:
  - "Store managers"
  - "Finance partner"
tags:
  - "time-series"
  - "retention"
  - "food-safety"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

The retailer's stores have about **4,000 refrigerated cabinets and cold rooms**. Each sends a temperature reading every 30 seconds, about **11.5 million readings a day**, plus door openings and defrost cycles [@sps-handbook-8-6]. Today the readings sit in files on each store's server and are kept for 30 days.

Three groups need them. Food safety rules require evidence of temperatures. Store staff need an alarm within two minutes when a cabinet warms. Maintenance wants trends that predict compressor failures [@sps-handbook-8-6]. Where should the readings be stored, for how long and at what resolution, and where should alarms be computed?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Ingestion of 11.5 million readings a day, with peaks of three times that when defrost cycles coincide [@sps-handbook-8-6].
- Two years of history for trends and inspectors, under 1 TB [@sps-handbook-8-6].
- An alarm within two minutes of a cabinet crossing its threshold [@sps-handbook-8-6].
- Evidence that an inspector can verify without administrator rights; the food business operator's own checks under its hazard analysis rely on these records [@sps-handbook-8-3] [@sps-eu-852-2004].
- No new engine unless the engines the platform team runs cannot meet the targets [@sps-assumptions].

# Considered Options {#sec-options}

- Relational table with partitions
- Time-series extension in the relational engine
- Dedicated time-series service

# Decision Outcome {#sec-outcome}

Chosen option: "Time-series extension in the relational engine", because it met every target of the load test but one, and came within 2 % of that one: 34 million readings a day against a peak of 34.5 million, where the test client, not the engine, reached its limit. It runs in the engine the platform team already runs and backs up.

| Data | Resolution | Kept | Purpose |
| :--- | :--- | :--- | :--- |
| Raw readings, door openings, defrost cycles | 30 seconds | 30 days | Investigation of a single event |
| Aggregates per cabinet: minimum, maximum, average | 5 minutes | Two years | Trends, maintenance, inspectors |
| Daily digest of each store's readings | One per store and day | Two years, in a ledger table; each digest also sent to an external timestamping service | Evidence for inspectors |

: What is stored, at what resolution and for how long [@sps-handbook-8-6] {#tbl-retention}

Tags are limited to what queries filter by: store, cabinet and cabinet type. About 4,000 series, not one per reading attribute [@sps-handbook-8-1]. **Alarms are computed by stream processing from the same events, not by queries on the tables** [@sps-handbook-8-6].

```diagram
type: dataflow
id: fig-readings
title: "Readings from 4,000 cabinets, stored, aggregated and proved"
orientation: portrait
alt: "Cabinets send a reading every 30 seconds to the store gateway, which forwards them to the event stream. The stream feeds the time-series tables, raw for 30 days and five-minute aggregates for two years, and the alarm processor, which sends alarms to store staff. The tables write a daily digest to a ledger table that inspectors verify."
elements:
  - {id: cab, kind: external, label: "4,000 cabinets", at: [0, 1]}
  - {id: gw, kind: process, label: "1. Store gateways", at: [1, 1]}
  - {id: st, kind: process, label: "2. Event stream", at: [2, 1]}
  - {id: alarm, kind: process, label: "3. Alarm processor", at: [3, 0]}
  - {id: ts, kind: store, label: "D1 Time-series tables", at: [3, 2]}
  - {id: staff, kind: external, label: "Store staff", at: [4, 0]}
  - {id: dig, kind: process, label: "4. Daily digest", at: [4, 2]}
  - {id: led, kind: store, label: "D2 Ledger table", at: [5, 2]}
  - {id: insp, kind: external, label: "Inspectors", at: [5, 1]}
relations:
  - {from: cab, to: gw, label: "Every 30 s"}
  - {from: gw, to: st, label: "Readings"}
  - {from: st, to: alarm, label: "Events"}
  - {from: st, to: ts, label: "Events"}
  - {from: alarm, to: staff, label: "Alarms"}
  - {from: ts, to: dig, label: "Day's readings"}
  - {from: dig, to: led, label: "Digest"}
  - {from: led, to: insp, label: "Verify"}
```

The load test ran from 4 to 8 December 2027 on a copy of the production engine [@sps-assumptions].

| Measure | Target | Result |
| :--- | :--- | :--- |
| Ingestion | 11.5 M readings a day, peaks three times (34.5 M) | 34 M a day sustained, just under three times; the limit of the test client, not of the engine |
| Storage for two years | Under 1 TB | About 420 GB projected, with compression and aggregates |
| Alarm delay after threshold | Under 2 minutes | 40 seconds at the 95th percentile |
| Cabinet history for a day | Under 1 s | 120 ms |
| Inspector verification of a day | Without administrator rights, against a digest the operator cannot change | Digest check in minutes, against the timestamped copy |

: Load test results, 4 to 8 December 2027 [@sps-handbook-8-6] [@sps-assumptions] {#tbl-load}

## Consequences {#sec-consequences}

- Good, because the extension adds no licence cost; storage and compute are about 2,500 euros a month [@sps-handbook-8-6].
- Good, because the platform team backs up, patches and monitors the engine already.
- Good, because each day's digest leaves the operator's control: the ledger table chains the readings, and the digest is timestamped by an external service and kept in a write-once bucket that the platform team cannot alter. An inspector checks a day against that copy without trusting the operator. A digest kept only in the operator's own engine would prove nothing [@sps-handbook-8-3] [@sps-assumptions].
- Neutral, because the project takes three months for two engineers and one data architect, January to March 2028 [@sps-handbook-8-6] [@sps-assumptions].
- Bad, because the load test did not find the engine's limit, and the handbook's experience is that peak defrost cycles come near the extension's limits [@sps-handbook-8-6]. A dedicated service would have more headroom.
- Bad, because a single reading older than 30 days can no longer be shown, only its five-minute aggregate.

## Confirmation {#sec-confirmation}

- Ingestion lag and rejected readings are monitored with an alert at 80 % of the tested rate.
- An alarm test per store each quarter, by warming a test sensor.
- The digest check is run by the food safety team once a month on a random store and day, against the timestamped copy.
- A second load test with two test clients, before the rollout to all stores in March 2028, to find the engine's limit; rollout waits for at least 40 million readings a day.

# Pros and Cons of the Options {#sec-pros-cons}

## Relational table with partitions {#sec-option-table}

- Good, because it uses one engine and the team's SQL skills.
- Bad, because ingestion and storage reach their limits before two years of history [@sps-handbook-8-6].

## Time-series extension in the relational engine {#sec-option-extension}

- Good, because compression and continuous aggregates come in the engine the team runs.
- Bad, because ingestion comes near its limits on peak defrost cycles [@sps-handbook-8-6].

## Dedicated time-series service {#sec-option-service}

- Good, because ingestion has headroom and retention is built in.
- Bad, because it is one more engine that the team must learn and run [@sps-handbook-8-6].

# More Information {#sec-more}

The second load test, on 6 March 2028 with two clients, reached 52 million readings a day before the engine's ingestion lag passed one minute; the rollout went ahead. Live from 3 April 2028 in all 220 stores [@sps-assumptions]. Five months of production confirm the load test: ingestion, storage growth, alarm delay and query times all within their targets [@sps-handbook-8-6].

**Note of 1 September 2028.** On Saturday, 12 August 2028, a store lost a cabinet of seafood worth about 4,000 euros. The store and its tables recorded the rise from 2 to 9 degrees; the alarm did not fire. The gateway had lost its connection, buffered an hour of readings and sent them late; the stream processor treated them as history [@sps-handbook-8-6]. The storage decision held. The alarm design did not: it watched values and not their absence. The postmortem DATA-2028-19 has the actions. From today, alarms are computed in two places, on the gateway for its own store and in the cloud, and a cabinet that sends nothing for five minutes raises an alarm that reaches the store's duty phone over the mobile network, not the store's panel, which depends on the same connection.
