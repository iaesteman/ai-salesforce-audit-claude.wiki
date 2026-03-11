# Audit Domains

sf-audit assesses 9 domains of org health. Each domain is scored 0–100 and weighted into the composite Org Health Score.

---

## Security & Access — 20%

**Output:** `SF-SECURITY.md`

|        Dimension        | Weight |
|:-----------------------:|:------:|
|     Profile Hygiene     |  20%   |
|  Permission Set Sprawl  |  20%   |
|      Sharing Model      |  20%   |
|     MFA Enforcement     |  15%   |
| IP/Session Restrictions |  15%   |
|  Field-Level Security   |  10%   |

**Checks:** Profiles with Modify/View All Data, users with >5 permission sets, Object-Wide Default settings, stale active users (90+ days no login), active guest users, failed login patterns.

---

## Data Quality — 15%

**Output:** `SF-DATA-QUALITY.md`

|        Dimension        | Weight |
|:-----------------------:|:------:|
|  Contact Completeness   |  25%   |
|  Account Completeness   |  20%   |
|      Lead Hygiene       |  20%   |
| Duplicate Rule Coverage |  20%   |
|   Opportunity Hygiene   |  15%   |

**Checks:** Null rates for Email, Phone, Account linkage; stale open leads (>90 days); overdue opportunity close dates; active duplicate rules covering Account, Contact, and Lead.

---

## Automation Health — 15%

**Output:** `SF-AUTOMATION.md`

|      Dimension       | Weight |
|:--------------------:|:------:|
|     Flow Health      |  25%   |
| Process Builder Debt |  20%   |
|    Workflow Rules    |  20%   |
|   Trigger Hygiene    |  20%   |
|  Validation Quality  |  15%   |

**Checks:** Active flows by type and API version, flow errors (last 30 days), active Process Builder processes, active Workflow Rules, Apex triggers without handler classes, objects with multiple triggers.

---

## Org Architecture — 12%

**Output:** `SF-ARCHITECTURE.md`

|        Dimension        | Weight |
|:-----------------------:|:------:|
|   Object/Field Sprawl   |  25%   |
|     Governor Limits     |  25%   |
|  Apex API Version Debt  |  20%   |
|     Package Health      |  15%   |
| Custom Settings vs CMDT |  15%   |

**Checks:** REST API limits (Daily API Calls, Data Storage, File Storage, Active Flows), custom object count vs. edition limit, Apex class API version distribution, classes unmodified >2 years, managed package license utilization, Custom Settings vs. Custom Metadata Types ratio.

---

## Test Coverage — 8%

**Output:** `SF-TEST-COVERAGE.md`

|      Dimension      | Weight |
|:-------------------:|:------:|
| Org-Wide Coverage % |  35%   |
|  Classes Below 75%  |  25%   |
| Test Class Quality  |  20%   |
|  Trigger Coverage   |  20%   |

**Checks:** ApexCodeCoverageAggregate, recent test run results, test failures, classes and triggers below 75% deployment threshold.

---

## Naming Conventions — 8%

**Output:** `SF-NAMING.md`

|       Dimension        | Weight |
|:----------------------:|:------:|
|   Apex Class Naming    |  30%   |
|  Apex Trigger Naming   |  20%   |
|  Custom Field Naming   |  20%   |
|      Flow Naming       |  15%   |
| Validation Rule Naming |  15%   |

**Checks:** Required type suffixes on classes (`_CTRL`, `_SERVICE`, `_HANDLER`, `_BATCH`, `_TEST`), `[ObjectName]Trigger` trigger pattern, multiple triggers per object, generic field names (`Test__c`, `Temp__c`), descriptive flow labels, descriptive validation rule names.

> **Customisable:** See [Customising Naming Conventions](Customising-Naming-Conventions).

---

## Orphaned Metadata — 8%

**Output:** `SF-ORPHANED.md`

|         Dimension          | Weight |
|:--------------------------:|:------:|
|       Inactive Flows       |  30%   |
|   Dead Validation Rules    |  25%   |
| Deactivated Workflow Rules |  25%   |
|    Stale Custom Fields     |  20%   |

**Checks:** Flows with no active version, deactivated validation rules, deactivated workflow rules, custom fields unmodified >365 days.

---

## Description Completeness — 7%

**Output:** `SF-DESCRIPTIONS.md`

|          Dimension           | Weight |
|:----------------------------:|:------:|
|    Custom Field Help Text    |  30%   |
|      Flow Descriptions       |  25%   |
| Validation Rule Descriptions |  20%   |
|     Object Descriptions      |  15%   |
|   Apex Class Doc Comments    |  10%   |

**Checks:** Fields missing InlineHelpText, active flows missing Description, active validation rules missing Description, custom objects missing Description, Apex classes without a `/**` doc comment block.

---

## Custom Field Sprawl — 7%

**Output:** `SF-FIELD-SPRAWL.md`

|          Dimension          | Weight |
|:---------------------------:|:------:|
| Objects ≥100 Custom Fields  |  30%   |
|  Stale Fields (>730 days)   |  30%   |
| Objects 50–99 Custom Fields |  20%   |
|  Duplicate-Purpose Fields   |  20%   |

**Checks:** Field count per object, fields unmodified >730 days, semantic duplicate detection (fields sharing root words on the same object, e.g. `Email__c` and `Email_Address__c`).
