---
id: azure-managed-identity-activity
title: Detect Managed Identity abuse (ARM actions by an MI off its resource)
detection: kql-azure-activity
event_ids: []
attack:
  tactic: TA0006
  techniques: [T1552.005]
source: MITRE ATT&CK T1552.005; Azure Managed Identity / IMDS telemetry
pair: azure-managed-identity-token
---

The token mint is a local IMDS call on the resource and produces **no Activity Log event**, so
— exactly as with EC2 IMDS theft — the detectable thing is the *use*. A managed identity's ARM
calls carry its object ID as `Caller`, and the invariant is that identity acting **outside the
pattern its resource justifies**: a VM's system-assigned identity suddenly enumerating other
subscriptions, listing storage keys, reading Key Vault, or assigning roles. Baseline what each
MI legitimately does (its resource's own narrow job) and alert on the operations and the
`CallerIpAddress` that fall outside it.

```kql
AzureActivity
| where Caller has "-" and Caller !has "@"          // object-id (MI/SP) callers, not UPNs
| where OperationNameValue has_any
    ("MICROSOFT.KEYVAULT","LISTKEYS","ROLEASSIGNMENTS/WRITE","MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND","SUBSCRIPTIONS/READ")
| summarize ops = make_set(OperationNameValue, 30), n = count(), ips = make_set(CallerIpAddress, 10)
          by bin(TimeGenerated, 1h), Caller
| order by n desc
```

Two caveats. Distinguishing a managed identity from a human by the `Caller` shape is a
heuristic — MIs and service principals both appear as GUIDs while users appear as UPNs, so the
`!has "@"` filter catches the right class but cannot by itself tell a benign automation SP from
a hijacked MI; the discriminator is the **baseline**, not the identity type. And the token's
audience (`resource=`) chosen at mint — ARM vs Graph vs Key Vault — decides which log the abuse
lands in: ARM actions show here in `AzureActivity`, Graph actions show in the Entra/Graph logs
of the AzureHound entry, and Key Vault reads need the vault's own diagnostic logging. Cover all
three planes, and close the door upstream by scoping MI roles to least privilege so an abused
token inherits little.

Azure Activity Log telemetry (KQL / Sentinel), companion-only — `PURPLE-TEAM.md` is on-prem
Windows.
