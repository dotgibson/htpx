---
id: aws-imds-cloudtrail
title: Detect instance-credential exfil (role session used off-instance)
detection: splunk-cloudtrail
event_ids: []
attack:
  tactic: TA0006
  techniques: [T1552.005]
source: MITRE ATT&CK T1552.005; GuardDuty UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration
pair: aws-imds-creds
---

The theft happens on the instance, against the link-local metadata endpoint, and produces **no
CloudTrail event** — so there is nothing to detect at the moment of compromise. The detectable
event is the *use*: EC2 role credentials carry an `arn:aws:sts::...:assumed-role/<role>/<i-...>`
principal whose session name is the instance ID, and when that session appears from a source IP
that is **not** the instance's — a public attacker IP, another account, outside the VPC — the
credentials have left the box. That IP-vs-instance mismatch is precisely what GuardDuty's
`UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration` finding computes, and it is the
single highest-value cloud credential-theft signal there is. The Splunk approximation is to key
on assumed-role sessions whose session name looks like an instance ID and group by source IP:

```spl
index=aws sourcetype=aws:cloudtrail
  'userIdentity.type'="AssumedRole"
  'userIdentity.arn'="*:assumed-role/*/i-*"
| rex field='userIdentity.arn' "assumed-role/(?<role>[^/]+)/(?<instance>i-[0-9a-f]+)$"
| stats dc(sourceIPAddress) AS src_ips values(sourceIPAddress) AS ips values(eventName) AS actions by role, instance
| where src_ips > 1
```

Why this is an approximation and not the finding: GuardDuty knows each instance's *actual*
private/public IP and alerts on the first call from anywhere else, immediately; the query above
only sees that a session appeared from **more than one** IP, which flags after the fact and
misclassifies legitimately mobile sessions (NAT changes, IPv6) while missing a theft that reuses
the instance's own egress IP. Where it matters, enable GuardDuty and treat this as the
backstop — and close the door upstream by **enforcing IMDSv2** (`HttpTokens=required`,
`HttpPutResponseHopLimit=1`), which denies the SSRF the token it cannot mint and removes the
precondition the whole attack rests on.
