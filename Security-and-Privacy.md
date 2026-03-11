# Security and Privacy

sf-audit is designed to keep your Salesforce org data under your control. This page explains exactly what data is accessed, what leaves your machine, and how to minimise exposure.

---

## What the Tool Does

- Connects to your Salesforce org via the Salesforce CLI (`sf`)
- Runs **read-only SOQL and Tooling API queries** — no data is created, updated, or deleted
- Passes query results to Claude AI for analysis and scoring
- Writes the final report to your local machine

---

## What Leaves Your Machine

When you run an audit, SOQL query results — including **metadata names** (class names, field names, flow names, org structure) and **aggregate counts** (e.g. "14 users inactive 90+ days") — are sent to Anthropic's servers as part of the Claude Code conversation.

**What is NOT sent:**
- Salesforce record data (no customer names, emails, addresses, phone numbers)
- Actual field values or record content
- Salesforce access tokens or credentials

**What IS sent to Claude:**
- Names of Apex classes, triggers, custom fields, flows, validation rules
- Aggregate counts and percentages
- Governor limit usage percentages
- Org edition and instance URL

---

## Recommendations

| Priority |                                     Recommendation                                      |
|:--------:|:---------------------------------------------------------------------------------------:|
|   High   |      **Audit sandboxes first** — run against a sandbox before auditing production       |
|   High   |            **Use Teams or Enterprise Claude** with data retention opted out             |
|   High   | **Create a minimum-permission audit user** — API Enabled + View Setup, not System Admin |
|  Medium  |      **Keep reports out of cloud-synced folders** — iCloud, Dropbox, Google Drive       |
|  Medium  |          **Delete reports after review** — they are already excluded from git           |
|   Low    |                 **Restrict SF CLI token directory** — `chmod 700 ~/.sf`                 |

---

## Creating a Minimum-Permission Audit User

1. Create a custom profile with:
   - **API Enabled** — required for all queries
   - **View Setup and Configuration** — required for Tooling API and Setup queries
   - No access to business objects (Contacts, Accounts, Opportunities, etc.)
2. Create a user with this profile
3. Authenticate with `sf org login web --alias audit-user`

This ensures that even if query results are processed by Claude, no business-sensitive record data is in scope.

---

## Report File Security

All generated report files (`SF-*.md`, `SF-AUDIT-REPORT.pdf`) are:
- Saved to your **local working directory only**
- **Excluded from git** via `.gitignore` — they will never be accidentally committed
- Never uploaded anywhere automatically

Delete them after review:
```bash
rm SF-*.md SF-AUDIT-REPORT.pdf
```

---

## Salesforce CLI Credentials

CLI tokens live in `~/.sf/`. Secure the directory:
```bash
chmod 700 ~/.sf
```

Tokens expire periodically. Refresh with:
```bash
sf org login web --alias my-org
```
