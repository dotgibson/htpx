---
id: azure-managed-identity-token
title: Azure Managed Identity token theft (IMDS → ARM / Graph as the resource)
section: Azure / resource plane (ARM)
phase: Credential Access
attack:
  tactic: TA0006
  techniques: [T1552.005]
platform: [cloud]
certs: [cartp]
source: MITRE ATT&CK T1552.005; dirkjanm / Azure managed-identity abuse
pair: azure-managed-identity-activity
---

A Managed Identity gives an Azure resource — a VM, Function, Automation account, Logic App — an
identity with no secret to store, by handing it tokens from the local metadata endpoint. Anyone
who can run code on that resource (a command-exec foothold, an SSRF, an injected runbook) can
ask IMDS for a token and *become the resource*. On a VM the call is a `GET` to
`http://169.254.169.254/metadata/identity/oauth2/token` with the `Metadata: true` header and a
`resource=` for the audience you want — `https://management.azure.com/` to drive ARM,
`https://graph.microsoft.com/` to drive the directory, `https://vault.azure.net/` to read Key
Vault. The token is a fully-privileged bearer token for whatever roles the identity holds, and
system-assigned identities are frequently over-granted (Contributor on the resource group is
common), so this routinely escalates from "code on one box" to "control of the resource group."
It is the Azure analogue of EC2 IMDS credential theft, and the detection problem is identical:
the mint is local, so the signal is the *use* from an unexpected caller. (Cloud — no on-host
target, so no slots.)

```sh
# from a foothold on the MI-enabled resource:
curl -s -H "Metadata: true" \
 "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/"
# -> access_token; use it against ARM / Graph as the resource's identity
az rest --url "https://management.azure.com/subscriptions?api-version=2020-01-01" --headers "Authorization=Bearer <token>"
```
