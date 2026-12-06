---
name: scope-drift-audit
description: Audits Jira delivery tickets and proposed implementation plans against locked SOW exclusions and security commitments, and drafts rate-card Change Orders.
allowed-tools: get-deal-commitments check-commitment-drift create-change-order-draft
---

# Scope Drift Audit Workflow

Use this skill when an engineer, delivery lead, or project manager asks whether a Jira ticket or technical plan aligns with signed customer commitments, or asks to price out-of-scope work.

## Steps

1. Call `get-deal-commitments` with `projectKey`, `dealIssueKey`, or `sowPageId` to load the active Statement of Work (SOW) baseline, currency, rate card, exclusions, and security promises.
2. Call `check-commitment-drift` with `issueKey` (to inspect an existing Jira ticket without mutating database state) or with `projectKey`, `summary`, and `description` (to evaluate a proposed ticket).
3. Report security commitment conflicts separately from out-of-scope exclusions:
   - Security conflicts block release (`0` billable hours) and require architecture remediation or a documented customer waiver.
   - Out-of-scope exclusions show estimated hours, locked SOW role rate, and commercial exposure in the baseline's currency.
4. When requested by the user for an out-of-scope ticket, call `create-change-order-draft` to publish an itemized Change Order page in Confluence using the locked SOW rate card.
