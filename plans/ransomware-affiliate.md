---
id: ransomware-affiliate
title: Ransomware affiliate — intrusion to encryption
actor: Big-game-hunting ransomware affiliate (composite, DFIR-pattern)
references:
  - https://attack.mitre.org/tactics/TA0040/
  - https://www.cisa.gov/stopransomware
scope: [windows, network]
---

A composite of the affiliate playbook that shows up in most big-game-hunting
intrusion reports: buy or spray a foothold, map the domain, climb to Domain
Admin through a Kerberos or AD CS path, pull the hashes, spread, then blow away
recovery and encrypt. It is deliberately **composite** — not one named group —
because the sequence is what the detections answer to, and that sequence is
common across affiliates. Every step is an existing red entry; the plan adds no
new attack content.

It assumes the operator already holds (or has coerced) the replication rights
by the DCSync step. The ACL chain that *earns* those rights is a known corpus
gap (see the repo's emulation-plan notes) — when that pair lands, it slots in
right before step 7.

## Chain

1. **Initial Access** — `password-spray-kerbrute` — spray one common password across the user list for a first valid account
2. **Discovery** — `bloodhound-collect` — collect sessions, ACLs and group membership to find a path to Domain Admin
3. **Credential Access** — `kerberoast-getuserspns` — request TGS tickets for service accounts and crack them offline
4. **Privilege Escalation** — `coerce-petitpotam` — coerce a domain controller to authenticate toward a relay
5. **Privilege Escalation** — `ntlm-relay-ntlmrelayx` — relay the coerced auth to AD CS / LDAP for a privileged context
6. **Privilege Escalation** — `adcs-esc1-certipy` — or take the ESC1 certificate path to a Domain-Admin-equivalent
7. **Credential Access** — `dcsync-secretsdump` — replicate the directory and dump every domain hash
8. **Persistence** — `golden-ticket` — forge a TGT from the krbtgt hash for durable, resettable access
9. **Lateral Movement** — `pth-lateral-nxc` — pass the hash to fan out across the estate
10. **Execution** — `wmiexec-impacket` — stage and run the payload on target hosts over WMI
11. **Defense Impairment** — `inhibit-recovery-vssadmin` — delete volume shadow copies so files can't be rolled back
12. **Impact** — `service-stop-preransom` — stop backup, database and security services before encrypting
13. **Impact** — `ransomware-encrypt-files` — mass-encrypt and drop the ransom note
