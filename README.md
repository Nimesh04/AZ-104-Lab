# Olympus Azure Labs

![Olympus Azure Labs: eight hands-on labs across all five AZ-104 domains](screenshots/progress_pic.png)

Hands-on Azure administration labs built while preparing for **AZ-104: Microsoft Azure Administrator**.

Each lab is written as a ticket for a fictional company, Olympus Corp. Each ticket has a business scenario, a required final state, a troubleshooting exercise, and a cleanup step. The goal is to understand why things work and break, not to follow click-paths.

## Labs

| Lab | Ticket | AZ-104 domain | Topic | Status |
|---|---|---|---|---|
| [Lab 1](labs/lab-01-entra-identity.md) | OLY-001/002 | 1. Identity and governance | Entra users, groups, guests, SSPR | Done (P1 features deferred) |
| [Lab 2](labs/lab-02-governance.md) | OLY-003 | 1. Identity and governance | Management groups, Azure Policy, locks, budgets | Done |
| [Lab 3](labs/lab-03-storage.md) | OLY-004 | 2. Storage | Storage accounts, SAS, firewall, lifecycle | Done (Azure Files moves to Lab 5) |
| [Lab 4](labs/lab-04-networking.md) | OLY-005 | 4. Virtual networking | Hub and spoke, NSGs, private DNS, load balancer | Done |
| [Lab 5](labs/lab-05-compute-backup-files.md) | OLY-006 | 3. Compute / 5. Backup / 2. Files | VMs, data disks, resize, backup, Azure Files, NAT gateway | Mostly done (restore not completed) |
| [Lab 6](labs/lab-06-app-service-containers.md) | OLY-007 | 3. Compute | App Service, deployment slots, ACI, Container Apps | Done |
| [Lab 7](labs/lab-07-monitoring.md) | OLY-008 | 5. Monitor | Diagnostic settings, KQL, metric and Activity log alerts, alert processing rules | Done |
| [Lab 8](labs/lab-08-bicep.md) | OLY-009 | 3. Compute (automation) | Bicep, what-if, deployment modes, export and decompile | Done |

## Troubleshooting log

Real problems I hit and how I proved the cause: [troubleshooting.md](troubleshooting.md)

## Environment

- One pay-as-you-go subscription with a $25 budget and alerts
- Hierarchy: Tenant root group → `MG-Olympus` → `MG-Lab` → subscription
- A tagging policy (`costcenter=study`) applied at `MG-Lab`
- Resources are deleted the same day to keep costs to cents

## Method

1. Predict the result before every test.
2. Change one variable at a time.
3. Prove the cause with evidence (error codes, Activity Log, Network Watcher) before fixing.
4. Clean up.

Screenshots for each lab are in [`screenshots/`](screenshots/).
