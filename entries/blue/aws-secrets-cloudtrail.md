---
id: aws-secrets-cloudtrail
title: Detect Secrets Manager / Parameter Store dumping (CloudTrail GetSecretValue burst)
detection: splunk-cloudtrail
event_ids: []
attack:
  tactic: TA0006
  techniques: [T1555.006]
source: MITRE ATT&CK T1555.006; AWS Secrets Manager / SSM CloudTrail telemetry
pair: aws-secrets-manager-dump
---

A single `GetSecretValue` is normal — a workload reads its own secret every deploy — so the
invariant is **breadth**: one principal reading *many distinct* secrets in a short window, which
is the enumerate-then-read loop and not how an application behaves. `GetSecretValue`,
`BatchGetSecretValue`, and the Parameter Store twins `GetParameters` /
`GetParameter --with-decryption` all record the resource name and actor in CloudTrail. Bin by a
short window, count distinct secret names per principal, and alert above that principal's
baseline; a developer or role suddenly pulling dozens of production secrets is the tell. The
SSM Parameter Store half is the one most often forgotten — the same breadth test applies, keyed
on `withDecryption=true`.

```spl
index=aws sourcetype=aws:cloudtrail
  (eventSource="secretsmanager.amazonaws.com" eventName IN (GetSecretValue, BatchGetSecretValue))
  OR (eventSource="ssm.amazonaws.com" eventName IN (GetParameter, GetParameters, GetParametersByPath)
      'requestParameters.withDecryption'=true)
| eval actor=coalesce('userIdentity.userName','userIdentity.arn','userIdentity.principalId')
| eval secret=coalesce('requestParameters.secretId','requestParameters.name','requestParameters.names{}','requestParameters.path')
| bin _time span=10m
| stats dc(secret) AS distinct_secrets count AS reads values(sourceIPAddress) AS src by _time, actor
| where distinct_secrets > 5 | sort -distinct_secrets
```

Two caveats. `BatchGetSecretValue` reads **many secrets in one API call**, so a smart dumper
can pull a dozen in a single event and never trip a per-event count — fold its
`secretIdList` / returned `SecretValues` into the `distinct_secrets` tally rather than counting
events. And the read returns the plaintext to the caller but CloudTrail records only that it
happened, never the value, so this catches the *access pattern*, not the exfil — pair it with
where those credentials are next used.
