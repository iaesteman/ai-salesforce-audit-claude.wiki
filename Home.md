# AI Salesforce Audit — Claude Code

![AI Salesforce Audit](https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/images/readme-banner.svg)

AI-powered Salesforce org health auditing tool for [Claude Code](https://claude.ai/code). Runs **9 parallel AI agents** to audit your org across security, data quality, automation health, architecture, test coverage, naming conventions, orphaned metadata, description completeness, and custom field sprawl — producing a scored health report in seconds.

---

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/install.sh | bash
Then start a new Claude Code session and run:


/sf-audit [org-alias]