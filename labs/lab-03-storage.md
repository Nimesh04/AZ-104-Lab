# Lab 3: Storage (OLY-004)

**Domain:** 2. Implement and manage storage

## Scenario
The finance team needs a private archive for invoices, one-hour read access for an outside auditor, recovery from accidental deletes, cheaper storage for old files, and access only from approved networks.

## What I built
- A StorageV2 account (LRS, Hot tier) and a private `invoices` container
- A temporary switch to GRS to see the secondary region (East US → West US)
- A blob-level SAS (read only, HTTPS only), then a key rotation to revoke it
- Blob and container soft delete (7 days), tested by deleting and restoring a blob
- A lifecycle rule: move to Cool after 30 days, delete after 365
- A storage firewall limited to selected networks, plus an IP rule for my client

## What I learned
- `AuthorizationFailure` = blocked by the firewall. `AuthorizationPermissionMismatch` = you got through, but your identity has no data role.
- A valid SAS still can't get past the firewall. The network check comes first.
- Owner is a management role. It doesn't grant data access.
- A SAS on the container covers every blob in it. To share one file, generate the SAS on the blob.
- Lifecycle prefixes are literal. `invoices/*` matched nothing; `invoices/` worked.
- The portal's default SAS expiry is 8 hours. Set it on purpose.
