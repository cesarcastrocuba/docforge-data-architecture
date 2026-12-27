---
title: "Incident Postmortem: The Cabinet That Warmed in Silence"
subtitle: "An hour of readings sent late, an alarm that watched crossings, and a cabinet of seafood"
doc_type: "postmortem"
incident_id: "DATA-2028-19"
service: "Cabinet temperature alarms"
severity: "sev3"
status: "final"
authors:
  - "Data architect, store systems"
  - "Head of store operations"
  - "Food safety manager"
date: "2028-09-01"
started: "2028-08-12T14:05:00+02:00"
detected: "2028-08-12T15:40:00+02:00"
mitigated: "2028-08-12T16:05:00+02:00"
resolved: "2028-08-14T11:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Data architect, store systems"
  reviewers:
    - "Store systems team"
    - "Maintenance lead"
    - "Lead of the data platform team"
  approvers:
    - "Head of store operations"
---

# Summary {#sec-summary}

On Saturday, 12 August 2028, a store lost a cabinet of seafood worth about **4,000 euros**. Its compressor had stopped, and the cabinet warmed from 2 to 9 degrees over 50 minutes. The alarm did not fire [@sps-handbook-8-6].

The store gateway had lost its connection to the cloud a quarter of an hour before. It buffered the readings and sent them all when the connection returned, about an hour later. The stream processor treated the late readings as history and did not alarm. The time-series tables recorded the whole rise; the alarm rule received no events for that cabinet while it mattered [@sps-handbook-8-6]. A staff member found the warm seafood at 15:40.

<!-- postmortem-metrics -->

The recorded start is the loss of connection, not the compressor's failure, because the alarm path was blind from then on.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Goods discarded | One cabinet of seafood, about 4,000 euros [@sps-handbook-8-6] |
| Customers affected | None known; the goods were removed before sale [@sps-assumptions] |
| Food safety record | Complete: the rise is in the tables and in the day's digest |
| Other stores affected that day | None |
| Gateway disconnections longer than five minutes since April | 37 in all stores, none with a warming cabinet until this one [@sps-assumptions] |

: Impact {#tbl-impact}

# Contributing Factors {#sec-contributing_factors}

| Factor | What the design assumed | What was true |
| :--- | :--- | :--- |
| Connection | Readings arrive within seconds | A router restart cut the store off for 62 minutes [@sps-assumptions] |
| Late data | Readings behind the watermark are history for the tables, not for alarms | The crossing of the threshold was among them [@sps-handbook-8-6] |
| Alarm rule | A cabinet that warms crosses its threshold in the live stream | When the connection returned, the cabinet was already above the threshold; the rule fired on crossings and saw none [@sps-assumptions] |
| Silence | A cabinet in trouble sends bad values | It sent nothing the alarm could see; silence raised no alarm [@sps-handbook-8-6] |
| Store panel | The cloud alarm reaches the store's panel | The panel showed only what the cloud sent |

: Factors and the information available {#tbl-factors}

```diagram
type: dataflow
id: fig-silence
orientation: portrait
title: "Readings that reached the tables and not the alarm"
alt: "The cabinet sends readings to the store gateway, which lost its connection and buffered them. When it returned, the gateway sent the readings to the event stream. The stream wrote them to the time-series tables, which recorded the rise. The alarm processor received them behind its watermark and treated them as history, so store staff received no alarm."
elements:
  - {id: cab, kind: external, label: "Cabinet 14", at: [0, 1]}
  - {id: gw, kind: process, label: "Gateway: buffered 62 min", at: [1, 1]}
  - {id: st, kind: process, label: "Event stream", at: [2, 1]}
  - {id: ts, kind: store, label: "Time-series tables", at: [3, 2]}
  - {id: alarm, kind: process, label: "Alarm processor", at: [3, 0]}
  - {id: staff, kind: external, label: "Store staff", at: [4, 0]}
relations:
  - {from: cab, to: gw, label: "2 to 9 degrees"}
  - {from: gw, to: st, label: "Sent late"}
  - {from: st, to: ts, label: "Recorded"}
  - {from: st, to: alarm, label: "Behind watermark"}
  - {from: alarm, to: staff, label: "No alarm"}
```

# Root Causes {#sec-root_causes}

**The alarm design watched values and not their absence.** Every rule asked whether a reading was too warm. None asked whether a reading had arrived. A cabinet whose readings stop is, for an alarm, the same as a cabinet that is fine [@sps-handbook-8-6].

**One path for alarms, and it ran through the cloud.** The decision record put alarms in stream processing from the same events as storage. That was right for storage and for consistency. It made the store's own alarm depend on its internet connection.

**Late data was correct for history and wrong for alarms.** The watermark protected aggregates from late readings. The same setting dropped the only reading that mattered to the alarm: the crossing.

# Trigger {#sec-trigger}

The store's network provider restarted the store's router at 14:05 during planned work announced to the store but not to store systems [@sps-assumptions]. Fifteen minutes later, the compressor of cabinet 14 failed.

# Resolution {#sec-resolution}

The store manager removed the seafood from sale at 16:05. Maintenance confirmed a failed compressor at 17:30, and the cabinet was emptied and closed. The compressor was replaced on Monday, 14 August; the cabinet reached 2 degrees and was restocked the same day [@sps-assumptions].

# Detection {#sec-detection}

A person found it: a staff member restocking the cabinet. CAB-01 would have alarmed on the store's panel within a minute of the crossing at 14:48, without the cloud. CAB-02 would have alerted earlier and less precisely: at about 14:10, five minutes after the gateway fell silent, for all 22 cabinets, on the store's duty phone. That says the store has no cloud alarms, not that a cabinet is warm; it would have sent someone to look at the panel.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The gateway buffered and lost nothing; the food safety record of the day is complete and verifiable.
- The time-series tables showed the rise to the minute, so the cause took one morning to find.
- The staff member and the store manager removed the goods within 25 minutes.

## What went wrong {#sec-went_wrong}

- An alarm design with no rule for missing data.
- The store's panel depended on the cloud.
- A watermark set for aggregates applied to alarms as well.
- 37 earlier disconnections, each a warning, seen by nobody.

## Where we got lucky {#sec-got_lucky}

- It was one cabinet, in daytime, with staff nearby. At night the seafood might have been sold the next morning.
- The connection returned. A longer cut would have hidden every cabinet of the store.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Decision record 0001 of this case, with its note of 1 September 2028.
- The handbook's rule for all alarm designs: the absence of data must be detected, not only bad values [@sps-handbook-8-6].
