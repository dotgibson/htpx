---
id: azure-storage-key-exfil
title: Azure Storage key / SAS-token blob exfiltration
section: Azure / resource plane (ARM)
phase: Collection
attack:
  tactic: TA0009
  techniques: [T1530]
platform: [cloud]
certs: [cartp]
source: MITRE ATT&CK T1530; Azure Storage account-key / SAS abuse
pair: azure-storage-activity
---

Azure's object store is the Azure analogue of an S3 bucket, and the way in is the account key.
`Microsoft.Storage/storageAccounts/listKeys/action` returns a storage account's two root keys,
each of which grants full read/write to every blob, file share, queue, and table in the account
— no per-container RBAC applies once you hold the key. A principal with Contributor (or the
narrower *Storage Account Key Operator*) over the account can list the keys and then pull data
through the data-plane SDK or `azcopy`, entirely outside ARM. The quieter variant mints a
**SAS token** (`listServiceSas` / `listAccountSas`, or client-side from a held key) scoped to
read a container, which looks like ordinary application access and can be used from anywhere
until it expires. The blue split matters: `listKeys` is a *management-plane* event in
`AzureActivity`, but the blob reads themselves are *data-plane* and only appear if the storage
account has diagnostic logging (`StorageRead`) turned on — which, like S3 data events, is off by
default. (Cloud — no on-host target, so no slots.)

```sh
az storage account keys list -n <account> -g <rg> --query '[0].value' -o tsv
az storage blob download-batch --account-name <account> --account-key <key> \
  -s <container> -d ./loot
# or mint a time-boxed SAS and pull from anywhere:
az storage container generate-sas --account-name <account> --account-key <key> \
  -n <container> --permissions rl --expiry 2026-12-31 -o tsv
```
