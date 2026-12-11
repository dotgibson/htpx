---
id: azure-automation-activity
title: Detect Automation runbook abuse (runbook write + job start in Activity Log)
detection: kql-azure-activity
event_ids: []
attack:
  tactic: TA0002
  techniques: [T1648]
source: MITRE ATT&CK T1648; Azure Automation runbook / job telemetry
pair: azure-automation-runbook
---

Runbook execution is a control-plane sequence, and the Activity Log records every step: the
`runbooks/write` (or `runbooks/draft/write` + `publish`) that plants the code, and the
`jobs/write` that runs it. The invariant is the **author-then-run burst** — a runbook created
or replaced and then started within a short window — especially by a `Caller` that does not
normally manage automation, or a service principal rather than a human. A standing runbook on a
schedule or behind a webhook is the persistence variant; sweep for jobs whose triggering
runbook was last written by an off-baseline principal.

```kql
AzureActivity
| where OperationNameValue has "MICROSOFT.AUTOMATION/AUTOMATIONACCOUNTS"
      and OperationNameValue has_any ("RUNBOOKS/WRITE","RUNBOOKS/DRAFT","RUNBOOKS/PUBLISH","JOBS/WRITE","WEBHOOKS/WRITE")
| where ActivityStatusValue in ("Start","Started","Succeeded","Success")
| summarize ops = make_set(OperationNameValue), acct = make_set(_ResourceId, 10), n = count()
          by bin(TimeGenerated, 30m), Caller, CallerIpAddress
| where ops has_any ("WRITE") and ops has_any ("JOBS/WRITE","PUBLISH")
| order by n desc
```

The honest limit is that **the Activity Log sees the orchestration, never the code**. A
`jobs/write` tells you a runbook ran and as which account, but not what the script did — the
runbook body and its output live in the Automation account's own job logs / `JobStreams`, which
need the account's diagnostic logging turned on to reach your workspace. So this catches the
suspicious *shape* (write-then-run by the wrong principal) reliably, but confirming malice means
pulling the runbook content separately. Two upstream controls shrink the problem: scope the
Automation account's managed identity to least privilege so an injected runbook inherits little,
and alert on any new **webhook** on an automation account, since that is the un-authenticated
trigger that turns a one-off job into durable, callable execution.

Azure Activity Log telemetry (KQL / Sentinel), companion-only — `PURPLE-TEAM.md` is on-prem
Windows.
