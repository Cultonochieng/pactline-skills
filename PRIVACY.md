# PactLine Privacy Policy

**Last updated:** November 28, 2026

PactLine runs entirely inside Atlassian's Cloud infrastructure on **Atlassian Forge** (`Runs on Atlassian`). PactLine does not operate external application servers, analytics trackers, or third-party data processors.

## 1. Data Accessed and Processed

When installed in an Atlassian Cloud workspace, PactLine processes only the Jira and Confluence content required to review pre-close commitments and verify delivery scope:

- **Confluence Pages:** Security policy pages, compliance standards, and Statements of Work (SOWs) indexed by authorized users, plus Confluence Change Order pages created on user request.
- **Jira & Jira Service Management Issues:** Deal intake tickets, attached security questionnaires or SOW files (`.xlsx`, `.csv`, `.tsv`, `.docx`, `.pdf`, `.md`, `.txt`), and delivery project issue summaries, descriptions, labels, story points, and status/resolution metadata.
- **Atlassian Account Identifiers:** Atlassian `accountId` and display names used to record human review approvals, clearance notes, Change Order authorship, and subject-matter expert (SME) routing suggestions via Atlassian Teamwork Graph and Confluence page history.

## 2. Where Data Is Stored

All structured records created by PactLine (locked SOW baselines, commitment rules, drafted questionnaire responses, drift alerts, and Change Order metadata) are stored exclusively inside **Atlassian Forge SQL** within the customer's Atlassian Cloud tenant boundary.

- **Zero External Egress:** `manifest.yml` declares no external `fetch.backend`, `fetch.client`, or `remotes` endpoints. Customer data never leaves Atlassian's hosted Forge platform.
- **Hosted LLM Isolation:** When Atlassian's Forge-hosted language model (`@forge/llm`) is invoked to refine a policy-grounded questionnaire answer, prompts execute strictly inside Atlassian's Forge LLM boundary and fall back automatically to PactLine's local in-process Okapi BM25 engine if unavailable.

## 3. Access Controls

Interactive UI views (`jira:issuePanel`, `jira:projectPage`, `confluence:contentBylineItem`) and Rovo/MCP actions execute under the signed-in user's Atlassian identity (`api.asUser()`), enforcing existing Jira project browse/edit permissions and Confluence space/page restrictions.

## 4. Data Retention and Deletion

- Customers may delete individual sample records or SOW baselines directly from PactLine's project page at any time.
- Uninstalling PactLine from an Atlassian Cloud site schedules removal of the tenant's Forge SQL storage in accordance with Atlassian Forge's standard data retention lifecycle.

## 5. Contact

For privacy inquiries or data requests, open an issue or contact the maintainer through the support channel listed in [SUPPORT.md](./SUPPORT.md).
