# Troubleshooting log

| # | Symptom | Cause | How I proved it |
|---|---|---|---|
| 1 | Sign-in blocked for a test user | Security defaults (error 530035) while on a VPN | Sign-in log; same user worked off the VPN |
| 2 | Guest kept getting a "work or school account" prompt | The link didn't name the tenant | A tenant-specific URL worked |
| 3 | Tag policy assigned but never applied | Enforcement mode was Enroll | Switched to Default; a new resource got the tag |
| 4 | Owner got a 403 on blob data | Storage firewall set to selected networks with no rules | Error `AuthorizationFailure`; the portal named my IP; an IP rule fixed it |
| 5 | Lifecycle rule never ran | Prefix `invoices/*` is literal, not a wildcard | Changed it to `invoices/` |
| 6 | VM deployment failed | `QuotaExceeded`: VM family limit was 0 on a new subscription | Usage + quotas; deployed with a family that had quota |
| 7 | Whole lab disappeared | I deleted the resource group instead of two public IPs | Activity Log: one correlation ID, delete succeeded |
| 8 | Peered VMs couldn't ping | Peering didn't exist after the rebuild, despite a stale "Connected" view | Removed my NSG rule, no change; no peering entry in the log; recreated it, 4/4 pings |
| 9 | `apt-get update` timed out | Private subnet, no outbound method | DNS resolved, TCP 80 timed out, subnet showed Private |
| 10 | Load balancer stopped serving | Health probe pointed at port 8080 | Backend health 0%; restoring port 80 fixed it |
| 11 | Invoices file landed on the temporary disk | Linux device names changed after a restart, so I formatted the wrong disk | `/data` showed 14.8 GB free on a 4 GiB disk; `lsblk` with SIZE confirmed it |
| 12 | `/data/invoices.txt` "gone" after a resize | The disk was mounted manually, with no fstab entry; the resize rebooted the VM | `df /data` showed the OS disk; the data disk's ext4 partition was intact but unmounted |
| 13 | VM restore failed | Staging account was a FileStorage (Provisioned v2) account | Error `UserErrorBCMRestoreStorageAccountTypeNotSupported`; restore needs a Standard general-purpose v2 account with LRS or GRS |
| 14 | Standard S1 App Service plan "not available" | New subscription had no S1 quota in most regions | Tried other regions; S1 had quota in West US 2 |
| 15 | ACI site wouldn't load, but the container was healthy | The browser silently upgraded `http://` to `https://`, and the app only serves HTTP on port 80 | Another browser loaded the page; container logs showed `GET / 200` |
| 16 | Second ACI site unreachable | Exposed port 8080, but the app listens on 80 | Logs showed the app listening on 80 and no requests arriving |
| 17 | Alert fired but no email | Action group emailed the Owner role, whose account has no mailbox | Monitor showed Fired; a real email address plus Test worked |
| 18 | Alert fired, still no email | Alert processing rule suppressing notifications | Disabled the rule; the next NSG delete emailed me |
| 19 | One NSG delete fired three alerts | Rule matched the Started, Accepted and Succeeded events | Three Fired alerts at the same minute; fix with Status = Succeeded |
| 20 | Bicep deployment rejected before reaching Azure | SKU default set to `Premium_LRS`, outside the `@allowed` list | Compiler error `BCP033` pointing at the line in `main.bicep` |
| 21 | Storage account deployment failed with an "invalid name" | Name had uppercase letters and hyphens and was 27 characters long | Preflight error `AccountNameInvalid`; added `@minLength`/`@maxLength` to catch length at validation |
