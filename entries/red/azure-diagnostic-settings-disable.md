---
id: azure-diagnostic-settings-disable
title: Azure diagnostic-settings / Entra audit export tamper (blind the activity log)
section: Azure / resource plane (ARM)
phase: Defense Impairment
attack:
  tactic: TA0112
  techniques: [T1685.002]
platform: [cloud]
certs: [cartp]
source: MITRE ATT&CK T1685.002 (Disable or Modify Cloud Logs); Azure Monitor diagnostic-settings abuse
pair: azure-diagnostic-settings-activity
---

The Azure twin of `aws-cloudtrail-disable` / `gcp-audit-log-disable`: blind the telemetry before
the loud work. A subscription's activity log only leaves the 90-day ring and reaches a SIEM
through a **diagnostic setting** that exports it to a workspace, storage account, or event hub.
Delete or gut that setting and every analytic reading `AzureActivity` (and, at the Entra tier,
the `microsoft.aadiam` sign-in/audit export) goes dark — the control-plane events still happen,
but nothing ships them anywhere retained. The ceiling, like CloudTrail's, is that the delete is
*itself* an Administrative activity-log event, so the act of going dark is the last thing the
pipeline records about itself — which is exactly what the paired detection keys on. The quieter
move is `write`, not `delete`: re-point an existing setting at a destination you control or drop
log categories, so the setting still *looks* configured. That "last record" ceiling is
conditional, not guaranteed: Activity Log delivery to a destination is asynchronous, so the
tamper event can be cut off before it ships through the very export it kills. The reliable
vantage is the native 90-day Activity Log ring (or a second, independent export), not the
exported copy. (Cloud — no on-host target, so no slots.)

```sh
# subscription activity-log export — delete, or re-point/gut with a write
az monitor diagnostic-settings subscription delete --name <setting> --subscription <sub-id> --yes
az monitor diagnostic-settings subscription create --name <setting> --subscription <sub-id> \
  --logs '[{"category":"Administrative","enabled":false}]' --workspace <dead-workspace>
# Entra ID tenant audit/sign-in export lives under microsoft.aadiam/diagnosticSettings (portal/Graph)
```
