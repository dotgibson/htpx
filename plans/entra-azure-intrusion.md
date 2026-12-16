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
service principal, and run code on cloud resources. It is the plan where the
emulation story earns its keep — most steps land as **no detection here (by
design)**, because the cloud slice has no replay plane and its detections are
companion-only CloudTrail/KQL analytics. The point of running it is to see,
honestly, which steps your tenant telemetry would and wouldn't catch.

The chain has no Defense Impairment step: there is no Azure diagnostic-settings
/ Entra audit-tampering entry in the corpus yet (a known gap — AWS and GCP both
have their log-disable pair). When that pair lands it slots in after step 6.

## Chain

1. **Initial Access** — `device-code-phish` — run a device-code phish to capture a first access/refresh token
2. **Discovery** — `azuread-azurehound` — enumerate tenant users, roles and app registrations for an attack path
3. **Credential Access** — `azure-managed-identity-token` — mint an ARM token from a VM/app managed identity
4. **Credential Access** — `azure-keyvault-secret-dump` — bulk-read secrets, keys and certificates from Key Vault
5. **Privilege Escalation** — `entra-directory-role` — assign yourself a privileged Entra directory role
6. **Persistence** — `sp-cred-backdoor` — add credentials to a service principal for a durable, MFA-free login
7. **Execution** — `azure-vm-runcommand` — run commands on an Azure VM via the Run Command extension
8. **Collection / Exfiltration** — `azure-storage-key-exfil` — lift a storage account key and pull blob containers
