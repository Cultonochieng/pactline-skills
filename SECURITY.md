# PactLine Security Architecture & Vulnerability Disclosure

**Last updated:** November 28, 2026

PactLine is built on **Atlassian Forge** (`nodejs24.x` runtime + Native UI Kit) with zero external servers and zero outbound network egress.

## 1. Platform & Isolation Model

- **Zero External Network Egress:** PactLine declares no external `remotes` or `fetch` domains in `manifest.yml` and qualifies for Atlassian's **Runs on Atlassian** trust badge.
- **Tenant-Scoped Storage:** All persistent tables reside in tenant-isolated **Forge SQL** (`@forge/sql`) using parameterized prepared statements (`sql.prepare(...).bindParams(...)`) across every query and mutation.
- **Native UI Kit Rendering:** All Jira and Confluence surfaces use `@forge/react` Native UI Kit components, eliminating arbitrary third-party iframe scripts and cross-site scripting surfaces.

## 2. Authorization & Request Integrity

- **User-Scoped Reads (`api.asUser()`):** Interactive UI resolvers, Confluence byline status checks, and Rovo/MCP actions run under the caller's Atlassian session so restricted Jira projects and private Confluence spaces remain inaccessible to unauthorized users.
- **Explicit Mutation Checks:** Every write operation (`lockBaseline`, `analyzeQuestionnaire`, `updateQuestionnaireRow`, `approveHighConfidenceRows`, `draftChangeOrder`, `approveChangeOrder`, `toggleCommitmentRule`, `dismissAlert`, `syncTrustVault`) verifies `EDIT_ISSUES` permission on the target Jira project via `/rest/api/3/mypermissions`.
- **Trusted Platform Context:** Issue keys and Confluence page IDs are validated against Forge's signed `context.extension` object to prevent cross-issue or cross-page parameter tampering.
- **Locked Rate-Card Integrity:** Change Order hourly rates are resolved server-side from the locked SOW baseline in Forge SQL and cannot be overridden by client request payloads.
- **Cryptographic Baseline Seal:** Locking an SOW computes a canonical SHA-256 digest (`sow_content_hash`) over the normalized SOW text and commitment rules so post-lock Confluence edits surface an explicit tamper warning.

## 3. Parser & Runtime Hardening

- **Bounded Archive & Stream Decompression:** `.xlsx`, `.docx`, and digital `.pdf` parsers enforce strict byte, stream, entry-count, and row/column ceilings (`10 MB` input limit, `15-20 MB` decompressed ceiling, path-traversal rejection, and XML entity expansion refusal) to prevent zip-bomb and memory-exhaustion faults.
- **Spreadsheet Formula Injection Protection:** Exported `.xlsx` cells and `.csv` fields starting with `=`, `+`, `-`, `@`, tab, or carriage return are neutralized prior to serialization.
- **Prompt Sandboxing & Citation Verification:** Optional `@forge/llm` synthesis isolates untrusted questionnaire text inside explicit `<customer_question>` delimiters, verifies `[Source: <Policy Title>]` grounding against retrieved Confluence pages, and falls back to in-process Okapi BM25 extraction via a circuit breaker.

## 4. Reporting a Vulnerability

Please report suspected security issues privately via the contact details in [SUPPORT.md](./SUPPORT.md) rather than opening a public ticket containing exploit details. Include reproduction steps and affected module names; we acknowledge reports within 48 hours.
