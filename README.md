# PactLine Companion Skills & Sample Test Kit

Open-source `SKILL.md` agent workflows and synthetic sample deal files for testing **PactLine** on Atlassian Forge.

## Rovo & Atlassian MCP Skills

These skills pair with the `pactline-mcp` server (`rovo:mcp`) and `pactline-advisor` tools inside Rovo or external MCP-compatible agents:

- [Deal Desk Clearance](./skills/deal-desk-clearance/SKILL.md) - Inspects locked SOW baselines, drafts cited questionnaire answers, and routes low-confidence items to SMEs.
- [Scope Drift Audit](./skills/scope-drift-audit/SKILL.md) - Audits delivery tickets against locked SOW commitments and drafts rate-card Change Orders in Confluence.

Exposed `pactline-mcp` tool names:
- `get-deal-commitments`
- `check-commitment-drift`
- `draft-questionnaire-answers`
- `find-compliance-sme`
- `create-change-order-draft`

## Sample Test Files

You can also click **Load sample deal (NordicGrid)** inside the **PactLine** Jira Project page for one-click setup, or download these files to test manual upload workflows:

- [NordicGrid-Security-Questionnaire.xlsx](./sample-deal/NordicGrid-Security-Questionnaire.xlsx) - 7-question sample security workbook for `jira:issuePanel` Deal Desk testing.
- [NordicGrid-SOW.md](./sample-deal/NordicGrid-SOW.md) - Sample Statement of Work with deliverables, exclusions (`SOW §4.2` NetSuite sync, `$230/hr`), security rules (`Q#14` EU-only residency), and rate card.

## Policy & Support Docs

- [Privacy Policy](./PRIVACY.md)
- [Terms of Use](./TERMS.md)
- [Security Architecture](./SECURITY.md)
- [Support](./SUPPORT.md)

## License

The `SKILL.md` files and sample test fixtures in this repository are licensed under the MIT License ([LICENSE](./LICENSE)). The PactLine Forge application is proprietary software, Copyright (c) 2026 Culton Ochieng Okoth.
