# Customising Naming Conventions

The `/sf-audit-naming` skill supports a local config file that overrides the built-in defaults — no need to edit any installed skill files.

---

## Setup

```bash
cp sf-audit-naming-config.md.example sf-audit-naming-config.md
```

Open `sf-audit-naming-config.md` and edit the sections below to match your org's standards.

The skill detects this file at runtime. It is excluded from git so it stays local to your project.

---

## Config Sections

### Apex Class Suffixes

Define which suffixes are considered valid. Classes missing all of these are flagged.

Default:
```
- `_CTRL` — Visualforce / Aura controllers
- `_SERVICE` — Business logic
- `_HANDLER` — Trigger handlers
- `_BATCH` — Batch Apex
- `_TEST` — Test classes
- `_SCHEDULER` — Scheduled Apex
- `_SELECTOR` — Data access classes
```

### Generic Class Names to Flag

Standalone single-word names that should always be flagged:
```
Utility, Utils, Manager, Common, Misc, Helper
```

### Apex Trigger Naming

```
Required pattern: [ObjectName]Trigger
Multiple triggers per object: not allowed
```

### Custom Field Violations

```
Single characters: A, X, Z (etc.)
Numeric descriptors: Field1, F1, Col2
Generic standalone: Test, Temp, Flag, Data, Misc, Value
```

### Flow Naming

```
Recommended pattern: [Object]_[Action]_[Trigger]
Flag if: single word, no underscores, or generic label (Flow, Untitled, New Flow)
```

### Validation Rule Naming

```
Flag if fewer than 3 segments (Rule1, VR_1)
Flag if generic word: Check, Validate, Error
```

---

## Runtime Indicator

The skill always prints which mode is active:

```
  Config: sf-audit-naming-config.md (org-specific conventions loaded)
```
or
```
  Config: built-in defaults (create sf-audit-naming-config.md to customise)
```

---

## Notes

- The config file is plain markdown — edit in any text editor
- Changes take effect immediately in the next Claude Code session
- The example file with full defaults is at `sf-audit-naming-config.md.example` in the repository
