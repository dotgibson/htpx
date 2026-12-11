---
id: aws-imds-creds
title: AWS instance-metadata credential theft (IMDSv1 SSRF → STS role creds)
section: AWS / compute plane
phase: Credential Access
attack:
  tactic: TA0006
  techniques: [T1552.005]
platform: [cloud]
source: MITRE ATT&CK T1552.005; Capital One 2019; GuardDuty InstanceCredentialExfiltration
pair: aws-imds-cloudtrail
---

Every EC2 instance with an instance profile hands out temporary role credentials at
`http://169.254.169.254/`, and anything that can make the instance fetch a URL can fetch those.
The classic path is **SSRF in an application** on the box — a request-forging bug, a misused
webhook, a proxy — pointed at the metadata endpoint on **IMDSv1**, which answers a plain `GET`
with no token. One request returns the role name; a second returns `AccessKeyId`,
`SecretAccessKey`, and the `Token`. You now hold the instance's role, usable from anywhere,
until it rotates (hours). The Capital One breach was exactly this. IMDSv2 closes it by
requiring a `PUT` to mint a session token with a short TTL and a hop-limit that an SSRF cannot
satisfy — so the attack's real precondition is an instance still answering v1, which plenty do
because enforcement is per-instance and opt-in. The tell on the blue side is not the fetch (it
is local and unlogged) but the *use*: the same role session suddenly calling the API from an IP
that is not the instance. (Cloud — no on-host target, so no slots.)

```sh
# via SSRF in the target app, or with a foothold on the instance:
TOKEN=$(curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/)
curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/$TOKEN
# -> AccessKeyId / SecretAccessKey / Token; export and use from your own box:
export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... AWS_SESSION_TOKEN=...
aws sts get-caller-identity
```
