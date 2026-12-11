---
id: aws-cloudtrail-disable
title: AWS CloudTrail tampering (StopLogging / DeleteTrail / event-selector gutting)
section: AWS / cloud IAM
phase: Defense Impairment
attack:
  tactic: TA0112
  techniques: [T1685.002]
platform: [cloud]
source: MITRE ATT&CK T1685.002 (Disable or Modify Cloud Logs); GuardDuty Stealth:IAMUser/CloudTrailLoggingDisabled
pair: aws-cloudtrail-disable-audit
---

CloudTrail is the record every other AWS detection reads from, so the mature move before the
loud work is to blind it. The blunt calls are `cloudtrail:StopLogging` (pause a trail) and
`DeleteTrail` (remove it); both are themselves management events, so they are the *last* thing
a trail records about itself — which is exactly what GuardDuty's
`Stealth:IAMUser/CloudTrailLoggingDisabled` finding keys on. The quieter and more dangerous
path is **mutation, not deletion**: `UpdateTrail` to stop logging to a bucket you can't read,
`PutEventSelectors` to drop data-plane events (so S3 object reads and Lambda invokes vanish
while the trail still *looks* on), or `UpdateTrail --no-is-multi-region-trail` to collapse
coverage to one region and work in another. There is also the org-level variant — tampering
with the organization trail from a compromised management account blinds every member account
at once. Treat a trail config change the same way you treat the account root logging in: rare,
and worth a human's attention every time. (Cloud — no on-host target, so no slots.)

```sh
aws cloudtrail stop-logging --name <trail>                      # loud; GuardDuty fires
aws cloudtrail delete-trail --name <trail>                      # louder
aws cloudtrail put-event-selectors --trail-name <trail> \
  --event-selectors '[{"ReadWriteType":"WriteOnly","IncludeManagementEvents":false}]'  # quiet
aws cloudtrail update-trail --name <trail> --no-is-multi-region-trail --s3-bucket-name <dead-bucket>
```
