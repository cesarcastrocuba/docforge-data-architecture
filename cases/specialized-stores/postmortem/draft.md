# Incident Postmortem: The Cabinet That Warmed in Silence

*An hour of readings sent late, an alarm that watched crossings, and a cabinet of seafood*

2028-09-01
<a id="sec-summary"></a>

# Summary

On Saturday, 12 August 2028, a store lost a cabinet of seafood worth about **4,000 euros**. Its compressor had stopped, and the cabinet warmed from 2 to 9 degrees over 50 minutes. The alarm did not fire [1].

The store gateway had lost its connection to the cloud a quarter of an hour before. It buffered the readings and sent them all when the connection returned, about an hour later. The stream processor treated the late readings as history and did not alarm. The time-series tables recorded the whole rise; the alarm rule received no events for that cabinet while it mattered [1]. A staff member found the warm seafood at 15:40.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 1h 35m |
| Time to mitigate | Detected → Mitigated | 25m |
| Time to resolve | Mitigated → Resolved | 1d 18h 55m |
| Total duration | Started → Resolved | 1d 20h 55m |
| Impact duration | Started → Mitigated | 2h |

The recorded start is the loss of connection, not the compressor's failure, because the alarm path was blind from then on.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Goods discarded | One cabinet of seafood, about 4,000 euros [1] |
| Customers affected | None known; the goods were removed before sale [2] |
| Food safety record | Complete: the rise is in the tables and in the day's digest |
| Other stores affected that day | None |
| Gateway disconnections longer than five minutes since April | 37 in all stores, none with a warming cabinet until this one [2] |

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the design assumed | What was true |
| :--- | :--- | :--- |
| Connection | Readings arrive within seconds | A router restart cut the store off for 62 minutes [2] |
| Late data | Readings behind the watermark are history for the tables, not for alarms | The crossing of the threshold was among them [1] |
| Alarm rule | A cabinet that warms crosses its threshold in the live stream | When the connection returned, the cabinet was already above the threshold; the rule fired on crossings and saw none [2] |
| Silence | A cabinet in trouble sends bad values | It sent nothing the alarm could see; silence raised no alarm [1] |
| Store panel | The cloud alarm reaches the store's panel | The panel showed only what the cloud sent |

<a id="fig-silence"></a>

![The cabinet sends readings to the store gateway, which lost its connection and buffered them. When it returned, the gateway sent the readings to the event stream. The stream wrote them to the time-series tables, which recorded the rise. The alarm processor received them behind its watermark and treated them as history, so store staff received no alarm.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Readings that reached the tables and not the alarm

<a id="sec-root_causes"></a>

# Root Causes

**The alarm design watched values and not their absence.** Every rule asked whether a reading was too warm. None asked whether a reading had arrived. A cabinet whose readings stop is, for an alarm, the same as a cabinet that is fine [1].

**One path for alarms, and it ran through the cloud.** The decision record put alarms in stream processing from the same events as storage. That was right for storage and for consistency. It made the store's own alarm depend on its internet connection.

**Late data was correct for history and wrong for alarms.** The watermark protected aggregates from late readings. The same setting dropped the only reading that mattered to the alarm: the crossing.

<a id="sec-trigger"></a>

# Trigger

The store's network provider restarted the store's router at 14:05 during planned work announced to the store but not to store systems [2]. Fifteen minutes later, the compressor of cabinet 14 failed.

<a id="sec-resolution"></a>

# Resolution

The store manager removed the seafood from sale at 16:05. Maintenance confirmed a failed compressor at 17:30, and the cabinet was emptied and closed. The compressor was replaced on Monday, 14 August; the cabinet reached 2 degrees and was restocked the same day [2].

<a id="sec-detection"></a>

# Detection

A person found it: a staff member restocking the cabinet. CAB-01 would have alarmed on the store's panel within a minute of the crossing at 14:48, without the cloud. CAB-02 would have alerted earlier and less precisely: at about 14:10, five minutes after the gateway fell silent, for all 22 cabinets, on the store's duty phone. That says the store has no cloud alarms, not that a cabinet is warm; it would have sent someone to look at the panel.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| CAB-01 · The gateway raises a local alarm on the store's own panel when a cabinet crosses its threshold, independent of the cloud; verified by warming a test sensor with the connection cut | P0 · Mitigate |
| CAB-02 · A heartbeat per cabinet: no reading for five minutes raises an alarm in the cloud, sent to the store's duty phone and the regional on-call over the mobile network, never only to the store's panel; verified by cutting a test store's connection | P0 · Detect |
| CAB-03 · The stream processor alarms on late readings that cross thresholds, marked as late; verified by replaying the gateway buffer of 12 August | P1 · Detect |
| CAB-04 · Rule for all alarm designs: the absence of data is detected, not only bad values; added to the design review checklist | P1 · Process |
| CAB-05 · Gateway disconnections longer than five minutes reported to store operations each week with the stores' network provider | P2 · Detect |
| CAB-06 · The quarterly alarm test includes a test with the connection cut | P2 · Process |
| CAB-07 · Gateways in stores with fish and meat cabinets get a second connection over the mobile network, and planned router work is announced to store systems; verified by a router restart in a pilot store | P2 · Prevent |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| CAB-01 | Store systems team | 2028-08-25 | Done | ST-141 |
| CAB-02 | Data architect; store systems | 2028-08-25 | Done | ST-142 |
| CAB-03 | Data architect; store systems | 2028-09-15 | Open | ST-143 |
| CAB-04 | Lead data architect | 2028-09-08 | Open | ST-144 |
| CAB-05 | Head of store operations | 2028-09-30 | Open | ST-145 |
| CAB-06 | Store systems team | 2028-10-31 | Open | ST-146 |
| CAB-07 | Store systems team | 2028-11-30 | Open | ST-147 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The gateway buffered and lost nothing; the food safety record of the day is complete and verifiable.
- The time-series tables showed the rise to the minute, so the cause took one morning to find.
- The staff member and the store manager removed the goods within 25 minutes.

<a id="sec-went_wrong"></a>

## What went wrong

- An alarm design with no rule for missing data.
- The store's panel depended on the cloud.
- A watermark set for aggregates applied to alarms as well.
- 37 earlier disconnections, each a warning, seen by nobody.

<a id="sec-got_lucky"></a>

## Where we got lucky

- It was one cabinet, in daytime, with staff nearby. At night the seafood might have been sold the next morning.
- The connection returned. A longer cut would have hidden every cabinet of the store.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| +0:00 14:05+02:00 | The store gateway loses its connection to the cloud after a router restart by the store's network provider and begins to buffer readings locally | Gateway log |
| +0:15 14:20+02:00 | The compressor of seafood cabinet 14 stops; the cabinet reads 2.1 degrees | Gateway buffer |
| +0:43 14:48+02:00 | The cabinet crosses its threshold of 5 degrees; no event reaches the alarm processor | Gateway buffer |
| +1:02 15:07+02:00 | The connection returns; the gateway sends 62 minutes of buffered readings from all 22 cabinets of the store | Gateway log |
| +1:03 15:08+02:00 | The alarm processor receives the readings behind its watermark and treats them as history; no alarm | Stream processor log |
| +1:05 15:10+02:00 | The cabinet reads 9 degrees; live readings above the threshold reach the alarm processor; the rule fires on a crossing of the threshold and sees none | Time-series tables |
| +1:35 15:40+02:00 | A staff member restocking the cabinet finds the seafood warm and calls the store manager | Store incident form |
| +2:00 16:05+02:00 | The store manager removes the seafood from sale; about 4000 euros of goods discarded | Store incident form |
| +3:25 17:30+02:00 | Maintenance on call confirms a failed compressor; the cabinet is emptied and closed | Maintenance ticket |
| +44:55 2028-08-14 11:00+02:00 | Compressor replaced; the cabinet reaches 2 degrees and is restocked | Maintenance ticket |
| +91:55 2028-08-16 10:00+02:00 | Data team finds 37 gateway disconnections longer than five minutes in all stores since April; none had coincided with a warming cabinet until this one | Gateway logs |
| +475:55 2028-09-01 10:00+02:00 | Postmortem review with store operations; food safety; maintenance and the data team | Postmortem |

<a id="sec-supporting_information"></a>

# Supporting Information

- Decision record 0001 of this case, with its note of 1 September 2028.
- The handbook's rule for all alarm designs: the absence of data must be detected, not only bad values [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Architecture Handbook, Section 8.6: Worked Example — Sensor Data from Four Thousand Fridges*. https://github.com/cesarcastrocuba/handbook-data-architecture/blob/main/manuscript/chapters/ch08-time-series-search-ledger-and-in-memory-stores.qmd
2. DocForge data architecture examples (2026). *A product graph and four thousand fridges: illustrative assumptions (cases/specialized-stores/assumptions.yaml)*.
