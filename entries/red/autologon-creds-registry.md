---
id: autologon-creds-registry
title: Autologon credentials from the registry (Winlogon DefaultPassword)
section: Windows credential access
phase: Credential Access
attack:
  tactic: TA0006
  techniques: [T1552.002]
platform: [windows]
certs: [oscp, pnpt, cpts]
source: MITRE ATT&CK T1552.002; Winlogon autologon DefaultPassword; HTB Sauna
pair: autologon-creds-sysmon13
---

Interactive autologon stores the account's password in the registry in cleartext, where
any user who can read `HKLM` lifts it — no admin, no cracking. Read the Winlogon key and
the credential is `DefaultUserName` + `DefaultDomainName` + `DefaultPassword`; the read is
the whole attack, there is no exploit to fire. Two traps worth knowing: when the plaintext
value is absent the password may instead sit as the LSA secret `DefaultPassword` (reachable
via the LSA/`-security` secretsdump path), and the registry `DefaultUserName` is a label,
not a logon name — verify the real SAM account before you spend attempts on a name that
fails closed. Local — no target slots.

```powershell
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" |
  Select-Object DefaultUserName, DefaultDomainName, DefaultPassword
```
