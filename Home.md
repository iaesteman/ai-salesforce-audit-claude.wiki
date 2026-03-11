# AI Salesforce Audit — Claude Code

![AI Salesforce Audit](https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/images/readme-banner.svg)

AI-powered Salesforce org health auditing tool for [Claude Code](https://claude.ai/code). Runs **9 parallel AI agents** to audit your org across security, data quality, automation health, architecture, test coverage, naming conventions, orphaned metadata, description completeness, and custom field sprawl — producing a scored health report in seconds.

---

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/install.sh | bash
```

Then start a new Claude Code session and run:

```
/sf-audit [org-alias]
```

---

## Wiki Pages

|                               Page                               |                      Description                       |
|:----------------------------------------------------------------:|:------------------------------------------------------:|
|                   [Installation](Installation)                   |         Prerequisites, install, update, verify         |
|                          [Usage](Usage)                          |         All commands with examples and output          |
|                  [Audit Domains](Audit-Domains)                  |   All 9 domains — what they check and how they score   |
| [Customising Naming Conventions](Customising-Naming-Conventions) |       Override default naming rules for your org       |
|                     [PDF Report](PDF-Report)                     | 14-page PDF generation — structure and troubleshooting |
|           [Security and Privacy](Security-and-Privacy)           |  What data leaves your machine and how to minimise it  |

---

## The 9 Audit Domains

|          Domain          | Weight |                          What It Audits                          |
|:------------------------:|:------:|:----------------------------------------------------------------:|
|    Security & Access     |  20%   |     Profiles, perm sets, sharing model, MFA, login activity      |
|       Data Quality       |  15%   |   Contact/Account/Lead completeness, duplicates, stale records   |
|    Automation Health     |  15%   |      Flows, Process Builder, Workflow Rules, Apex triggers       |
|     Org Architecture     |  12%   |       Limits, custom objects, Apex API versions, packages        |
|      Test Coverage       |   8%   |        Apex coverage %, classes below 75%, test failures         |
|    Naming Conventions    |   8%   |       Apex class/trigger/field/flow/validation rule naming       |
|    Orphaned Metadata     |   8%   |   Inactive flows, dead validation/workflow rules, stale fields   |
| Description Completeness |   7%   |       Missing help text on fields, flows, objects, classes       |
|   Custom Field Sprawl    |   7%   | Objects with 100+ fields, stale fields, duplicate-purpose fields |

---

## Score Scale

| Score  | Grade |                 Meaning                 |
|:------:|:-----:|:---------------------------------------:|
| 90–100 |  A+   |    Excellent — Production-grade org     |
| 80–89  |   A   | Strong — Minor improvements recommended |
| 70–79  |   B   |    Good — Some areas need attention     |
| 60–69  |   C   |  Fair — Multiple risk areas identified  |
| 50–59  |   D   | Poor — Significant remediation required |
|  < 50  |   F   |  Critical — Immediate action required   |

---

## Data Access

All queries are **read-only SOQL and Tooling API calls**. No Salesforce data or configuration is ever modified. Reports are saved locally and never committed to git.
