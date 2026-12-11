---
id: azuread-azurehound-signin
title: Detect AzureHound collection (Graph activity burst; non-interactive SP sign-in)
detection: kql-entra-signin
event_ids: []
attack:
  tactic: TA0007
  techniques: [T1087.004, T1069.003, T1526]
source: SpecterOps AzureHound; Microsoft Graph activity telemetry
pair: azuread-azurehound
---

Like SharpHound on-prem, AzureHound has no single-call signature — every read it issues is a
legitimate directory query — so the invariant is **volume and breadth of Graph reads from one
principal in a short window**. The clean signal is `MicrosoftGraphActivityLogs`: the full
collection fans out across `/users`, `/groups`, `/servicePrincipals`, `/applications`,
`/devices`, `/directoryRoles`, and the ARM role-assignment endpoints in a rapid burst far above
any human's baseline. Count distinct request URIs per principal per window and alert on the
fan-out; triage by whether the caller is a service principal or a user who never enumerates the
directory.

```kql
MicrosoftGraphActivityLogs
| where RequestUri has_any ("/users","/groups","/servicePrincipals","/applications","/devices","/directoryRoles","/roleManagement")
| summarize endpoints = dcount(RequestUri), reads = count(), uris = make_set(RequestUri, 30)
          by bin(TimeGenerated, 10m), UserId, AppId, IPAddress
| where reads > 200
| order by reads desc
```

Two honest limits. `MicrosoftGraphActivityLogs` is **off by default** — it needs a diagnostic
setting exporting it to the workspace, and without it there is no per-request telemetry to count,
only the coarser sign-in record. The fallback arm is the sign-in itself: AzureHound run with an
app secret or refresh token lands in `AADServicePrincipalSignInLogs` / the non-interactive
`AADNonInteractiveUserSignInLogs` for the Graph and ARM resource audiences, so a service
principal (or a token-only session) that suddenly authenticates to **both** `Microsoft Graph`
and `Azure Resource Manager` and then reads broadly is the shape:

```kql
AADServicePrincipalSignInLogs
| where ResourceDisplayName in ("Microsoft Graph","Windows Azure Service Management API","Azure Resource Manager")
| summarize resources = make_set(ResourceDisplayName), n = count() by bin(TimeGenerated, 10m), ServicePrincipalName, IPAddress
| where array_length(resources) >= 2
```

And because collection only needs *member* read access, there is no privilege anomaly to key on
— the account is allowed to read everything it reads. This detects the pattern, not a policy
breach, which is why the threshold and the baseline do the real work.

Entra / Graph telemetry (KQL / Sentinel), companion-only — `PURPLE-TEAM.md` is on-prem Windows.
