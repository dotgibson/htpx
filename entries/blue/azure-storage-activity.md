---
id: azure-storage-activity
title: Detect Storage key / SAS exfil (listKeys on the control plane; StorageRead on data)
detection: kql-azure-activity
event_ids: []
attack:
  tactic: TA0009
  techniques: [T1530]
source: MITRE ATT&CK T1530; Azure Storage listKeys / diagnostic telemetry
pair: azure-storage-key-exfil
---

This attack splits cleanly across two planes, and so does the detection. The **control-plane**
tell is the key grab: `Microsoft.Storage/storageAccounts/listKeys/action` (and the SAS mints
`listServiceSas` / `listAccountSas`) are Activity Log operations with the caller and the target
account, and a `listKeys` against a production account by a principal that is not its normal
deployer is the earliest signal — it is the moment the attacker takes the master key.

```kql
AzureActivity
| where OperationNameValue has_any ("LISTKEYS","LISTSERVICESAS","LISTACCOUNTSAS")
| summarize ops = make_set(OperationNameValue), accounts = make_set(_ResourceId, 20), n = count()
          by bin(TimeGenerated, 1h), Caller, CallerIpAddress
| order by n desc
```

The **data-plane** tell is the exfil itself — the blob reads — and this is the honest gap: once
the attacker holds the key or a SAS, the downloads bypass ARM entirely and appear only in
`StorageBlobLogs`, which is **off by default** and must be enabled as a diagnostic setting per
account. Where it is on, a spike in read/GET operations from an unfamiliar IP or user-agent is
the signature of a bulk pull:

```kql
StorageBlobLogs
| where OperationName in ("GetBlob","ListBlobs")
| summarize bytes = sum(ResponseBodySize), reads = count(), blobs = dcount(Uri)
          by bin(TimeGenerated, 10m), CallerIpAddress, UserAgentHeader, AuthenticationType
| where reads > 100 or bytes > 100000000
| order by bytes desc
```

Two things make this real rather than aspirational. A **SAS token used from anywhere** carries
`AuthenticationType == "SAS"` in the data-plane log but **no principal** — the token is the
only identity, so you can see the exfil shape but not attribute it to an account; the
attribution has to come from the control-plane `listServiceSas` that minted it. And if blob
diagnostic logging is off, the control-plane `listKeys` is the *only* evidence you will ever
get — treat it as high-signal on its own, because the reads it enables are, by design,
invisible. The durable fix is to disable shared-key access on the account (`allowSharedKeyAccess
= false`) and force Entra-authenticated, RBAC'd, logged access instead.

Azure Activity / Storage telemetry (KQL / Sentinel), companion-only — `PURPLE-TEAM.md` is
on-prem Windows.
