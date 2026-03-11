# Installation

![Getting Started](https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/images/getting-started-banner.svg)

---

## Prerequisites

### 1. Claude Code
Download from [claude.ai/code](https://claude.ai/code) and verify:
```bash
claude --version
```

### 2. Salesforce CLI
Download from [developer.salesforce.com/tools/salesforcecli](https://developer.salesforce.com/tools/salesforcecli) and verify:
```bash
sf --version
```

### 3. Python 3 + reportlab _(PDF reports only)_
```bash
pip3 install reportlab
```

---

## Fresh Install

### Option A — One-line (recommended)
```bash
curl -fsSL https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/install.sh | bash
```

### Option B — From a local clone
```bash
git clone https://github.com/iaesteman/ai-salesforce-audit-claude.git
cd ai-salesforce-audit-claude
./install.sh
```

After installation, **start a new Claude Code session** — skills are only available in sessions started after installing.

---

## Authenticate Your Org

```bash
# Production org
sf org login web --alias my-org

# Sandbox
sf org login web --alias my-sandbox --instance-url https://test.salesforce.com
```

Verify the connection:
```bash
sf org display --target-org my-org
```

**Who should run the audit?** The authenticated user needs **API Enabled** and **View Setup and Configuration**. System Administrator profile gives full coverage.

---

## Updating

Re-run the installer to update all skills, agents, and scripts to the latest version:

```bash
# One-line update
curl -fsSL https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/install.sh | bash

# Or from a local clone
cd ai-salesforce-audit-claude && git pull && ./install.sh
```

Start a new Claude Code session after updating.

---

## Uninstalling

```bash
./uninstall.sh
```

This removes all installed skills, agents, and scripts from `~/.claude/`. Org authentication and generated reports are not affected.

---

## What Gets Installed

```
~/.claude/skills/     ← 11 skill files (sf-audit, sf-audit-security, etc.)
~/.claude/agents/     ← 9 agent files (sf-security, sf-data-quality, etc.)
~/.claude/scripts/    ← PDF generation script
```
