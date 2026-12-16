---
id: autologon-creds-sysmon13
title: Detect autologon credentials in the registry (Sysmon 13 on Winlogon DefaultPassword)
detection: splunk-spl
event_ids: [13]
attack:
  tactic: TA0006
  techniques: [T1552.002]
source: Sysmon RegistryValueSet telemetry; Winlogon autologon config + harvest shape
pair: autologon-creds-registry
---

Catch the cause, not the read. A registry *read* of `DefaultPassword` is nearly invisible
— `reg.exe` or PowerShell querying a key raises no value-level event — so the durable
signal is the **write** that put the cleartext there: Sysmon **13** (RegistryValueSet) on
`...\Winlogon\DefaultPassword` fires when autologon is configured, which on a server is
rare and almost always the misconfiguration itself. Alert on that and you flag the hole
before anyone harvests it. The harvest's weaker tell is a process other than `winlogon`/
`userinit` touching the Winlogon key — `reg.exe`, `powershell`, or a `\temp\` binary with
that key on its command line (Sysmon 1 / 4688). Key on the config; triage by the reader.
On-prem Windows.

```spl
index=main sourcetype=Sysmon EventCode=13
    TargetObject="*\\CurrentVersion\\Winlogon\\DefaultPassword"
| stats count values(Image) AS wrote_by min(_time) AS first by host
| sort -first
```

**Pivot:** correlate a hit here with a `reg.exe`/`powershell` process reading the Winlogon
key (Sysmon 1, `CommandLine="*Winlogon*"` carrying `DefaultPassword`/`DefaultUserName`) to
turn "autologon is configured" into "someone is harvesting it." The write is the standing
misconfiguration; the read is the operator.
