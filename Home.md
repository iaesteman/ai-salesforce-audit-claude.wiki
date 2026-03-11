<div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code class="language-markdown" style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 0px; border-radius: 3px; font-size: 0.9em; word-break: break-word;"># AI Salesforce Audit — Claude Code

![AI Salesforce Audit](https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/images/readme-banner.svg)

AI-powered Salesforce org health auditing tool for [Claude Code](https://claude.ai/code). Runs **9 parallel AI agents** to audit your org across security, data quality, automation health, architecture, test coverage, naming conventions, orphaned metadata, description completeness, and custom field sprawl — producing a scored health report in seconds.

---

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/install.sh | bash
</code></pre></div><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Then start a new Claude Code session and run:</p><div class="codeBlockWrapper_-a7MRw" style="position: relative; margin: 8px 0px; color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="copyButton_CEmTFw copyButton_-a7MRw" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); border-color: rgb(69, 69, 69); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; cursor: pointer; opacity: 0; display: flex; border-radius: 4px; justify-content: center; align-items: center; padding: 4px; transition: opacity 0.15s, background 0.15s; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="copyIcon_CEmTFw"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; white-space: pre; box-sizing: border-box; border-radius: 4px; max-width: 100%; margin: 0px; padding: 8px;"><code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 0px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">/sf-audit [org-alias]
</code></pre></div><hr style="font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Wiki Pages</h2>
Page | Description
-- | --
Installation | Prerequisites, install, update, verify
Usage | All commands with examples and output
Audit Domains | All 9 domains — what they check and how they score
Customising Naming Conventions | Override default naming rules for your org
PDF Report | 14-page PDF generation — structure and troubleshooting
Security and Privacy | What data leaves your machine and how to minimise it

<hr style="font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Data Access</h2><p style="white-space: pre-wrap; margin-top: 0.1em; margin-bottom: 0.2em; color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(24, 24, 24); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">All queries are <strong>read-only SOQL and Tooling API calls</strong>. No Salesforce data or configuration is ever modified. Reports are saved locally and never committed to git.</p># AI Salesforce Audit — Claude Code

![AI Salesforce Audit](https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/images/readme-banner.svg)

AI-powered Salesforce org health auditing tool for [Claude Code](https://claude.ai/code). Runs **9 parallel AI agents** to audit your org across security, data quality, automation health, architecture, test coverage, naming conventions, orphaned metadata, description completeness, and custom field sprawl — producing a scored health report in seconds.

---

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/iaesteman/ai-salesforce-audit-claude/main/install.sh | bash
Then start a new Claude Code session and run:


/sf-audit [org-alias]
Wiki Pages
Page	Description
[Installation](vscode-webview://0994rf4n1b7itudk758toiqldq5ipms9in17q3numbljckkviaa9/Installation)	Prerequisites, install, update, verify
[Usage](vscode-webview://0994rf4n1b7itudk758toiqldq5ipms9in17q3numbljckkviaa9/Usage)	All commands with examples and output
[Audit Domains](vscode-webview://0994rf4n1b7itudk758toiqldq5ipms9in17q3numbljckkviaa9/Audit-Domains)	All 9 domains — what they check and how they score
[Customising Naming Conventions](vscode-webview://0994rf4n1b7itudk758toiqldq5ipms9in17q3numbljckkviaa9/Customising-Naming-Conventions)	Override default naming rules for your org
[PDF Report](vscode-webview://0994rf4n1b7itudk758toiqldq5ipms9in17q3numbljckkviaa9/PDF-Report)	14-page PDF generation — structure and troubleshooting
[Security and Privacy](vscode-webview://0994rf4n1b7itudk758toiqldq5ipms9in17q3numbljckkviaa9/Security-and-Privacy)	What data leaves your machine and how to minimise it
The 9 Audit Domains
Domain	Weight	What It Audits
Security & Access	20%	Profiles, perm sets, sharing model, MFA, login activity
Data Quality	15%	Contact/Account/Lead completeness, duplicates, stale records
Automation Health	15%	Flows, Process Builder, Workflow Rules, Apex triggers
Org Architecture	12%	Limits, custom objects, Apex API versions, packages
Test Coverage	8%	Apex coverage %, classes below 75%, test failures
Naming Conventions	8%	Apex class/trigger/field/flow/validation rule naming
Orphaned Metadata	8%	Inactive flows, dead validation/workflow rules, stale fields
Description Completeness	7%	Missing help text on fields, flows, objects, classes
Custom Field Sprawl	7%	Objects with 100+ fields, stale fields, duplicate-purpose fields
Data Access
All queries are read-only SOQL and Tooling API calls. No Salesforce data or configuration is ever modified. Reports are saved locally and never committed to git.