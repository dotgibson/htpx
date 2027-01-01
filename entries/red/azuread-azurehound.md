---
id: azuread-azurehound
title: AzureHound collection (Entra ID + Azure RM attack-path graph)
section: Microsoft 365 / Entra ID
phase: Discovery
attack:
  tactic: TA0007
  techniques: [T1087.004, T1069.003, T1526]
platform: [cloud]
certs: [cartp]
source: SpecterOps AzureHound / BloodHound Azure graph collection
pair: azuread-azurehound-signin
---

The cloud twin of SharpHound. **AzureHound** authenticates to Microsoft Graph and the Azure
Resource Manager API as any user or service principal and walks the whole tenant — every user,
group, app registration, service principal, device, directory role, and every Azure RM role
assignment over subscriptions, resource groups, VMs, Key Vaults, and automation accounts — then
BloodHound graphs the shortest path from what you control to Global Admin or Owner on a
subscription. It needs only a *member* token (read access to the directory is the default for
any authenticated principal), which is why it is the first thing to run after any foothold:
device-code phish, a leaked app secret, a stolen refresh token. A collection subcommand after
`list` scopes the pull (`list az-ad` for the directory, `list az-rm` for the resource plane,
`list apps` for app registrations); a bare `list` takes everything. The full run is a large,
bursty volume of Graph calls from one principal in a short window —
the shape, not any single call, is the signal. The paths it surfaces (a service principal with
`RoleManagement.ReadWrite.Directory`, an owned app that can add its own credentials, an eligible
PIM role) are the Azure attacks in this corpus. (Cloud — no on-host target, so no slots.)

```sh
# with a refresh token, app secret, or device-code-phished session
azurehound -r <refresh-token> list --tenant <tenant-id> -o output.json
azurehound -u <user> -p <password> list --tenant <tenant-id> -o output.json
# ingest output.json into BloodHound CE, then run the Azure path queries
```
