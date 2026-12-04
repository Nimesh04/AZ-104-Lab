# Lab 2: Governance (OLY-003)

**Domain:** 1. Manage Azure identities and governance

## Scenario
Olympus Corp needs every resource tagged for cost tracking, no untagged network security groups, protection from accidental deletion, and a spending limit.

## What I built
- Management groups: `MG-Olympus` → `MG-Lab` → subscription
- A $25 budget with alerts
- A **Modify** policy that adds `costcenter=study` to new resources, using a system-assigned managed identity with Contributor
- A **Deny** policy for network security groups (NSGs) without the tag
- Remediation tasks for existing resources
- Delete and ReadOnly locks

## What I learned
- The policy did nothing at first because the assignment's enforcement mode was set to **Enroll**. Switching it to Default fixed it.
- Deny marks existing resources non-compliant. It only blocks new or updated requests.
- Remediation runs as the assignment's managed identity, not as the person who clicks the button.
- Locks override RBAC, even for an Owner (error `ScopeLocked`).
- Tags don't inherit. Policy is how you enforce them.
