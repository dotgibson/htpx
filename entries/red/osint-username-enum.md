---
id: osint-username-enum
title: OSINT username enumeration (employee names → logon names)
section: Reconnaissance / web OSINT
phase: Reconnaissance
attack:
  tactic: TA0043
  techniques: [T1589.003]
platform: [network]
certs: [oscp, pnpt, cpts]
source: MITRE ATT&CK T1589.003; HTB Sauna "Meet the team"; username-anarchy
pair: null
pair_note: >-
  External OSINT of the target's own public website: the collection happens off the
  defender's estate and leaves no telemetry they control. The first event the blue side
  can see is the downstream authentication the list feeds — AS-REP roast, password spray —
  covered by asrep-roast-4768 and password-spray-4625. Unpaired by decision, not oversight.
---

No anonymous SMB or LDAP user list? Build one from the target's public face. A corporate
"About Us / Meet the team" page hands you employee full names; run them through the usual
logon-name conventions (`fsmith`, `f.smith`, `smithf`, `fergus.smith`, …) and you have a
spray/roast list with no authenticated touch of the domain. `username-anarchy` generates
the permutations; the only thing that makes the list *right* is matching the org's actual
convention, which one confirmed account — or a `4768` that returns a principal-unknown
error versus a pre-auth prompt — tells you. Pure recon, no exploit; see pair_note for why
it ships unpaired.

```sh
curl -s http://{{rhost}}/ | grep -oE '[A-Z][a-z]+ [A-Z][a-z]+' | sort -u > names.txt
username-anarchy --input-file names.txt > users.txt   # → fsmith, f.smith, smithf, …
```
