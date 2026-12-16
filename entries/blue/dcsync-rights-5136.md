---
id: dcsync-rights-5136
title: Detect DCSync rights granted via a DACL write (5136 on the domain head)
detection: splunk-spl
event_ids: [5136]
attack:
  tactic: TA0004
  techniques: [T1098]
source: MITRE ATT&CK T1098; Windows directory-service-changes auditing; domain-object ntSecurityDescriptor modification
pair: dcsync-rights-writedacl
---

Catch the *grant*, not the dump. `dcsync-4662` sees the replication read after the fact;
this fires the moment someone writes the ACE. The attack modifies the domain head's DACL
(`nTSecurityDescriptor`), so a `5136` directory-object-modified event on the naming-context
root whose added value carries the replication extended-right GUIDs —
**DS-Replication-Get-Changes-All** `1131f6ad-9c07-11d1-f79f-00c04fc2dcd2` (and its sibling
`1131f6aa-…`) — is the invariant. Almost nothing legitimately rewrites the domain DACL to
hand those rights to a non-DC principal, so alert on it. (Requires the
*directory-service-changes* audit subcategory **and** a SACL on the domain object — AD does
not audit the domain head's DACL out of the box.)

```spl
index=main EventCode=5136 Attribute_LDAP_Display_Name="nTSecurityDescriptor"
    Attribute_Value="*1131f6ad-9c07-11d1-f79f-00c04fc2dcd2*"
| table _time, host, Subject_Account_Name, Object_DN, Operation_Type, Attribute_Value
```

**Pivot:** correlate a hit here with the DCSync it enables — a `4662` replication-access
event (`dcsync-4662`) from the same `Subject_Account_Name` minutes later turns "someone
granted replication rights" into "and then used them." The grant is the standing
backdoor on the domain DACL; the replication is the payoff.
