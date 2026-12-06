# PactLine Support & Service Level

## Getting Help

If you encounter a parsing issue with a client SOW or questionnaire, unexpected drift alerts, or installation questions on Jira or Confluence Cloud:

- **Primary Support Email:** `piersonochieng@gmail.com`
- **Support Hours:** Monday - Friday, 08:00 - 18:00 EAT (UTC+3)
- **Target First Response Time:** Within 1 business day (within 4 hours for production-blocking incidents)

## Troubleshooting Quick Checks

1. **Confluence SOW or Policy Page Not Found:**
   Confirm that your Atlassian account has view permission on the Confluence space and page. PactLine reads Confluence pages as the signed-in user (`api.asUser()`) so private pages remain hidden unless shared with you.
2. **Scanned PDF SOW Attachment:**
   If a client SOW was scanned from paper as a flat image without selectable text, export a digital text PDF, attach the original `.docx` file, or paste the SOW text directly in the **Paste text** tab.
3. **Legacy `.doc` or `.xls` Files:**
   Binary Office 97-2003 files (`.doc`, `.xls`) should be re-saved as `.docx`, `.xlsx`, or digital `.pdf` before uploading to Jira.
4. **Noisy SOW Clause:**
   Open **Client SOW** on the Deal Desk ticket or **Manage rules** on the project PactLine page and click **Mute** next to any clause you want excluded from automated delivery checks.

## Including Diagnostic Context

When contacting support, please include:
- Your Atlassian Cloud site URL (e.g., `your-org.atlassian.net`)
- The Jira project key or Forge surface (`Issue Panel`, `Project Page`, `Confluence Byline`, or `Rovo`)
- Any error banner message shown in the UI (please redact confidential client figures before sharing)
