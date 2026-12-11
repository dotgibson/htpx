---
id: aws-cloudtrail-disable-audit
title: Detect CloudTrail tampering (StopLogging / DeleteTrail / event-selector change)
detection: splunk-cloudtrail
event_ids: []
attack:
  tactic: TA0112
  techniques: [T1685.002]
source: MITRE ATT&CK T1685.002 (Disable or Modify Cloud Logs); GuardDuty Stealth:IAMUser/CloudTrailLoggingDisabled
pair: aws-cloudtrail-disable
---

The thing being attacked is the log pipeline itself, so the detection has to assume it is racing
its own blinding. `StopLogging` and `DeleteTrail` *are* management events, so they record one
last entry about the trail before it goes dark — catch those and you catch the blunt attack, but
only if the alert fires on ingest, not on a scheduled search that may never see the next batch.
The mutation shapes are sneakier and matter more: `UpdateTrail` (bucket, multi-region, or
logging target changed) and `PutEventSelectors` (data/management events dropped) leave the trail
*looking* enabled while it records less or nothing. Alert on **any** config change to a trail as
a rare, human-worthy event, and specifically on an event selector that turns management or
read/write events off.

```spl
index=aws sourcetype=aws:cloudtrail eventSource="cloudtrail.amazonaws.com"
  eventName IN (StopLogging, DeleteTrail, UpdateTrail, PutEventSelectors, RemoveTags)
| eval actor=coalesce('userIdentity.userName','userIdentity.arn','userIdentity.principalId')
| eval trail=coalesce('requestParameters.name','requestParameters.trailName')
| table _time, eventName, actor, trail, requestParameters.eventSelectors{}.includeManagementEvents, sourceIPAddress, userAgent
| sort -_time
```

The structural catch: **the event that proves tampering may be the last one logged.** A
real-time alert on the ingest path (or GuardDuty's managed
`Stealth:IAMUser/CloudTrailLoggingDisabled`, which fires on exactly this) is the only reliable
arm — a nightly search over the index assumes the index is still being written, which is the
one thing the attack breaks. Defend the pipeline out of band too: an **organization trail** in a
separate logging account, with the member accounts denied `cloudtrail:StopLogging`/`UpdateTrail`
by SCP, means a compromised workload account cannot blind its own record in the first place.
That control is the durable answer; this query is the alarm for when it is missing.
