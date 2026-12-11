---
id: aws-ssm-command-cloudtrail
title: Detect SSM command execution (CloudTrail SendCommand / StartSession)
detection: splunk-cloudtrail
event_ids: []
attack:
  tactic: TA0002
  techniques: [T1651]
source: MITRE ATT&CK T1651; AWS SSM CloudTrail telemetry
pair: aws-ssm-command-exec
---

SSM execution is fully logged on the management plane — `SendCommand`, `StartSession`, and
`StartAutomationExecution` all land in CloudTrail with the actor, the target instance IDs, and
(for `SendCommand`) the document name. The invariant is not that SSM ran — fleets run patch and
inventory commands through it constantly — but **who** ran it against **what**, with which
document. `AWS-RunShellScript` / `AWS-RunPowerShellScript` against production instances, issued
by a human principal or from a source IP outside your automation's range, is the shape to alert
on; `StartSession` is an interactive shell and should be rarer still. Baseline the
principal→document→instance triples your automation produces, then alert on the pairs that fall
outside it.

```spl
index=aws sourcetype=aws:cloudtrail eventSource="ssm.amazonaws.com"
  eventName IN (SendCommand, StartSession, StartAutomationExecution)
| eval actor=coalesce('userIdentity.userName','userIdentity.arn','userIdentity.principalId')
| eval doc='requestParameters.documentName'
| eval targets=coalesce('requestParameters.instanceIds{}','requestParameters.target')
| search doc IN ("AWS-RunShellScript","AWS-RunPowerShellScript","*") OR eventName=StartSession
| stats count values(doc) AS documents values(targets) AS instances min(_time) AS first by actor, sourceIPAddress, eventName
| sort count
```

Two honest limits. The **command text does not appear** in CloudTrail — `SendCommand` records
the document name and target, not the shell line it ran, so you cannot alert on *what* was
executed, only that an arbitrary-exec document was invoked; the payload lives in SSM's own
command history/output (`GetCommandInvocation`), a separate pull. And `StartSession` logs the
session's *start* but not its keystrokes unless SSM **session logging to S3/CloudWatch** is
configured — off by default — so an interactive foothold is a single start event with an opaque
body. Treat the arbitrary-exec document name plus an off-baseline actor as the high-signal net,
and wire session logging where the instances justify it.
