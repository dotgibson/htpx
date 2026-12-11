---
id: azure-automation-runbook
title: Azure Automation runbook execution (serverless code as the RunAs identity)
section: Azure / resource plane (ARM)
phase: Execution
attack:
  tactic: TA0002
  techniques: [T1648]
platform: [cloud]
certs: [cartp]
source: MITRE ATT&CK T1648; Azure Automation runbook / RunAs abuse
pair: azure-automation-activity
---

An Azure Automation account is a hosted PowerShell/Python runner with its own identity, which
makes it a clean way to run code in the tenant without touching a VM. A principal with
Contributor over the account can author or overwrite a **runbook**
(`Microsoft.Automation/automationAccounts/runbooks/write`), publish it, and start a job
(`.../jobs/write`) — the job executes in Azure's sandbox *as the Automation account's identity*,
historically a RunAs service principal and now usually a system-assigned Managed Identity. Those
identities are routinely granted Contributor or more over a subscription so the runbooks can do
real work, so this is both an execution primitive and a privilege jump: your code inherits the
account's roles. It is also durable persistence — a runbook on a schedule, or a webhook that
triggers one, survives credential resets and re-runs on Azure's cadence, not yours. ATT&CK files
this as **Serverless Execution** (T1648), the same class as an AWS Lambda backdoor or a Google
Apps Script. (Cloud — no on-host target, so no slots.)

```sh
az automation runbook create -g <rg> --automation-account-name <acct> \
  -n pwn --type PowerShell
az automation runbook replace-content -g <rg> --automation-account-name <acct> \
  -n pwn --content @payload.ps1        # payload reads the MI token, acts on ARM
az automation runbook publish -g <rg> --automation-account-name <acct> -n pwn
az automation runbook start   -g <rg> --automation-account-name <acct> -n pwn
```
