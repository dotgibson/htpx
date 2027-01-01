---
id: entra-azure-intrusion
title: Entra / Azure identity intrusion — token to tenant control
actor: Cloud-identity intrusion operator (composite, Entra/Azure)
references:
  - https://attack.mitre.org/matrices/enterprise/cloud/azuread/
  - https://attack.mitre.org/matrices/enterprise/cloud/iaas/
scope: [azure, saas]
---

The mirror image of the on-prem affiliate: an identity-first operator who never
touches a domain controller. Phish a token, enumerate the tenant, abuse a
managed identity, raid secrets, grant themselves a directory role, backdoor a
service principal, blind the activity-log export, and run code on cloud
resources. It is the plan where the
emulation story earns its keep — most steps land as **no detection here (by
design)**, because the cloud slice has no replay plane and its detections are
companion-only CloudTrail/KQL analytics. The point of running it is to see,
honestly, which steps your tenant telemetry would and wouldn't catch.

The Defense Impairment step sits after persistence is secured (step 7): once there is a
durable way back in, blinding the activity-log export buys quiet for the noisy execution
and collection that follow. It still lands as **no detection here (by design)** on the
replay side — the pair's detection is companion-only KQL — but the tamper is itself an
Administrative activity-log event, so running it shows honestly whether the tenant would
catch its own blinding.

## Chain

1. **Initial Access** — `device-code-phish` — run a device-code phish to capture a first access/refresh token
2. **Discovery** — `azuread-azurehound` — enumerate tenant users, roles and app registrations for an attack path
3. **Credential Access** — `azure-managed-identity-token` — mint an ARM token from a VM/app managed identity
4. **Credential Access** — `azure-keyvault-secret-dump` — bulk-read secrets, keys and certificates from Key Vault
5. **Privilege Escalation** — `entra-directory-role` — assign yourself a privileged Entra directory role
6. **Persistence** — `sp-cred-backdoor` — add credentials to a service principal for a durable, MFA-free login
7. **Defense Impairment** — `azure-diagnostic-settings-disable` — delete or gut the activity-log / Entra audit export to blind the SIEM
8. **Execution** — `azure-vm-runcommand` — run commands on an Azure VM via the Run Command extension
9. **Collection / Exfiltration** — `azure-storage-key-exfil` — lift a storage account key and pull blob containers
