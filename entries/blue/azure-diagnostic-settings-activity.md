---
id: azure-diagnostic-settings-activity
title: Detect diagnostic-settings tamper (Azure Activity Log, Administrative category)
detection: kql-azure-activity
event_ids: []
attack:
  tactic: TA0112
  techniques: [T1685.002]
source: MITRE ATT&CK T1685.002 (Disable or Modify Cloud Logs); Azure Monitor diagnostic-settings abuse
pair: azure-diagnostic-settings-disable
---

Like the CloudTrail detection, this one races its own blinding: the tamper is an Administrative
activity-log event, so it records one last entry before the export it kills stops shipping —
which is only useful if the alert fires on ingest, not on a scheduled search that may never see
the next batch. The invariant is a `delete` **or** `write` on a diagnostic setting:
`Microsoft.Insights/diagnosticSettings/delete` removes an export, and `/write` re-points or guts
one while it still looks configured, so keying on `delete` alone misses the quieter half — the
same too-narrow failure `azure-runcommand-activity` corrected. The operation strings are emitted
uppercased in `OperationNameValue`, and KQL's `has` is term-based and case-insensitive, so
enumerate both operations with `has_any`.

Azure Monitor / Activity Log telemetry (KQL / Sentinel), companion-only — `PURPLE-TEAM.md` is
on-prem Windows. The Entra-tier analogue keys on `microsoft.aadiam/diagnosticSettings` writes in
the directory audit; the shape below covers the subscription and resource tiers.

```kql
AzureActivity
| where OperationNameValue has_any
    ("microsoft.insights/diagnosticsettings/delete", "microsoft.insights/diagnosticsettings/write")
| where ActivityStatusValue in ("Start", "Started", "Succeeded", "Success")
| summarize ops = make_set(OperationNameValue), targets = make_set(_ResourceId, 20), n = count()
          by bin(TimeGenerated, 1h), Caller, CallerIpAddress
| order by n desc
```

Triage on: a `Caller` that has never touched a diagnostic setting before, a service principal
rather than a human, and a `CallerIpAddress` outside the admin egress set. A legitimate IaC or
automation principal does churn these — baseline the known managers and alert on the departure,
not on the operation alone. The durable control is out of band: deny
`Microsoft.Insights/diagnosticSettings/*` to workload principals by Azure Policy / RBAC so a
compromised account cannot blind its own subscription in the first place. This query is the
alarm for when that control is missing.
