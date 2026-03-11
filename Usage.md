## Full Org Audit

```
/sf-audit [org-alias]
```

Runs all 9 audit agents **simultaneously** and produces:
- `SF-AUDIT.md` — full scored markdown report
- `SF-AUDIT-REPORT.pdf` — 14-page client-ready PDF (auto-generated)

The `[org-alias]` is optional — omit to use your default authenticated org.

---

## Standalone Domain Audits

Run any single domain for a faster, focused report:

|            Command             |      Output File      |                     Domain                     |
|:------------------------------:|:---------------------:|:----------------------------------------------:|
|   `/sf-audit-security [org]`   |   `SF-SECURITY.md`    |    Profiles, perm sets, sharing, MFA, login    |
|     `/sf-audit-data [org]`     | `SF-DATA-QUALITY.md`  | Contact/Account/Lead completeness, duplicates  |
|  `/sf-audit-automation [org]`  |  `SF-AUTOMATION.md`   |     Flows, Process Builder, Workflow Rules     |
| `/sf-audit-architecture [org]` | `SF-ARCHITECTURE.md`  |      Limits, custom objects, API versions      |
|   `/sf-audit-coverage [org]`   | `SF-TEST-COVERAGE.md` |       Apex coverage %, classes below 75%       |
|    `/sf-audit-naming [org]`    |    `SF-NAMING.md`     |  Class/trigger/field/flow naming conventions   |
|   `/sf-audit-orphaned [org]`   |   `SF-ORPHANED.md`    | Inactive flows, dead validation/workflow rules |
| `/sf-audit-descriptions [org]` | `SF-DESCRIPTIONS.md`  |  Missing help text on fields, flows, objects   |
| `/sf-audit-field-sprawl [org]` | `SF-FIELD-SPRAWL.md`  |        100+ field objects, stale fields        |
|  `/sf-audit-report-pdf [org]`  | `SF-AUDIT-REPORT.pdf` |     Generate PDF from any prior audit data     |

---

## Example Terminal Output

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SALESFORCE ORG HEALTH AUDIT COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Org:    Acme Corp (Enterprise Edition)

  OVERALL HEALTH SCORE: 72/100 — Grade B

  ┌──────────────────────────┬────────┬────────┐
  │ Domain                   │ Weight │ Score  │
  ├──────────────────────────┼────────┼────────┤
  │ Security & Access        │  20%   │  63    │
  │ Data Quality             │  15%   │  78    │
  │ Automation Health        │  15%   │  69    │
  │ Org Architecture         │  12%   │  84    │
  │ Test Coverage            │   8%   │  73    │
  │ Naming Conventions       │   8%   │  61    │
  │ Orphaned Metadata        │   8%   │  72    │
  │ Description Completeness │   7%   │  54    │
  │ Custom Field Sprawl      │   7%   │  80    │
  └──────────────────────────┴────────┴────────┘

  TOP PRIORITIES:
  1. 2 non-admin profiles have Modify All Data enabled
  2. 6 active Workflow Rules — retire immediately
  3. 62% of custom fields missing InlineHelpText
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Full report saved: SF-AUDIT.md
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Priority Action Matrix

The full audit report organises all findings into three tiers:

|     Tier      |       Timeline        |                         Triggered by                         |
|:-------------:|:---------------------:|:------------------------------------------------------------:|
| **Critical**  |   Act within 1 week   |  Score < 40, security exposure, limit ≥ 95%, coverage < 60%  |
| **Important** |  Act within 1 month   | Score 40–65, legacy automation, stale data, old API versions |
| **Strategic** | Plan for this quarter |  Score 65–79, migration roadmaps, architecture improvements  |
