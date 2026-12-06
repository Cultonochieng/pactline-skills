---
name: deal-desk-clearance
description: Drafts cited security questionnaire responses from Confluence Trust Vault policy pages and routes low-confidence topics to subject-matter experts.
allowed-tools: draft-questionnaire-answers find-compliance-sme get-deal-commitments
---

# Deal Desk Clearance Workflow

Use this skill when a user asks to answer a customer security questionnaire, check existing baseline commitments on a deal ticket, or find the right subject-matter expert (SME) for a flagged control topic.

## Steps

1. If the user references an existing deal ticket or delivery project, call `get-deal-commitments` to inspect any locked Statement of Work (SOW) deliverables, exclusions, and security promises.
2. Call `draft-questionnaire-answers` with `dealIssueKey` (for attached `.xlsx`, `.docx`, or `.csv` questionnaires) or `questionsText` (for inline questions).
3. Present high-confidence and medium-confidence drafts with their exact Confluence Trust Vault page citations, reminding the reviewer that drafts remain unapproved until a human signs off.
4. For any row flagged `needsSmeReview`, call `find-compliance-sme` with the row's topic so the user knows which Confluence policy contributor or security reviewer should verify the response.
