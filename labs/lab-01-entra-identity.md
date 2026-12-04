# Lab 1: Entra identity (OLY-001/002)

**Domain:** 1. Manage Azure identities and governance

## Scenario
Olympus Corp needs user accounts, groups, and controlled access for outside contractors.

## What I built
- Cloud users and security groups in a tenant that syncs from an on-premises AD
- A B2B guest user, invited with an outside email address
- Guest settings set to the most restrictive level, with the **Guest Inviter** role given to a non-admin user
- Self-service password reset (SSPR) scope and method settings

## What I learned
- A role and a license are separate gates. A Global Administrator still can't create dynamic groups on Entra ID Free, because they need P1.
- Security defaults can block a sign-in (error 530035) even after the password succeeds. The sign-in log shows why.
- Guests sign in with their own identity, so give them a link that names your tenant.
- Group-based licensing applies to direct members only, not nested groups.

## Deferred
Dynamic groups, group licensing and SSPR testing need an Entra ID P1/P2 trial.
