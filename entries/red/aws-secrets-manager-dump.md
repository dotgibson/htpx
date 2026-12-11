---
id: aws-secrets-manager-dump
title: AWS Secrets Manager / SSM Parameter Store bulk secret dump
section: AWS / cloud IAM
phase: Credential Access
attack:
  tactic: TA0006
  techniques: [T1555.006]
platform: [cloud]
source: MITRE ATT&CK T1555.006; Pacu secrets__enum; SSM SecureString abuse
pair: aws-secrets-cloudtrail
---

The database passwords, API keys, and OAuth tokens you want are rarely on disk any more — they
are in the account's managed secret stores, handed to workloads at runtime. Two stores matter:
**Secrets Manager** (`secretsmanager:ListSecrets` → `GetSecretValue`) and **SSM Parameter
Store** `SecureString` parameters (`ssm:DescribeParameters` → `GetParameters
--with-decryption`). Both decrypt the value for you if your principal can reach the backing KMS
key, which most application roles can. The attack is simply *enumerate then read everything* —
list the names, then pull each plaintext — and because `GetSecretValue` is a read, not a write,
it leaves no change behind and is easy to lose in the volume of legitimate reads. The quiet
refinement is `BatchGetSecretValue` (one call, many secrets) and scoping the loop to secrets
tagged for production. This is the AWS analogue of the Azure Key Vault dump — same objective,
different control plane, same honest detection problem: the read *is* the event. (Cloud — no
on-host target, so no slots.)

```sh
aws secretsmanager list-secrets --query 'SecretList[].Name'
for s in $(aws secretsmanager list-secrets --query 'SecretList[].Name' --output text); do
  aws secretsmanager get-secret-value --secret-id "$s" --query SecretString --output text
done
aws ssm describe-parameters --query 'Parameters[?Type==`SecureString`].Name'
aws ssm get-parameters --names <name> --with-decryption --query 'Parameters[].Value'
pacu  # then: run secrets__enum
```
