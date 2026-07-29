# Backup & Disaster Recovery Plan

## Recovery objectives

The business owner must approve recovery time and recovery point objectives for each service. This design uses tiers rather than inventing requirements.

| Tier | Example | Required decision |
|---|---|---|
| Tier 1 | Identity, finance-critical data | Shortest approved recovery window |
| Tier 2 | Shared operational data | Same-day or agreed business target |
| Tier 3 | Archived and low-impact data | Longer recovery window acceptable |

## Backup principles

- Follow the 3-2-1 principle where technically and contractually appropriate.
- Keep at least one isolated or immutable recovery copy.
- Encrypt backups in transit and at rest.
- Protect backup administration with separate identities and MFA.
- Monitor failed jobs and storage capacity.
- Test restores, not only backup completion.
- Document retention and deletion obligations.

## Test schedule

| Test | Frequency | Evidence |
|---|---|---|
| File restore | Monthly | Ticket, timing and integrity check |
| SaaS item restore | Quarterly | Restored object and owner validation |
| Device rebuild | Quarterly | Build time and application checklist |
| Identity recovery procedure | Twice yearly | Controlled exercise record |
| Full continuity exercise | Annually | Actions, gaps and improvement owners |
