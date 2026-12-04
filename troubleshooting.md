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
