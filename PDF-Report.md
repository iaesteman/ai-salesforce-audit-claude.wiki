# PDF Report

The `/sf-audit-report-pdf` skill generates a 14-page client-ready PDF from Salesforce audit data.

---

## Usage

```
/sf-audit-report-pdf [org-alias]
```

The full `/sf-audit` command triggers this automatically after completing. Run it standalone to regenerate the PDF from existing audit markdown files without re-running the full audit.

---

## PDF Structure

| Page |                                   Content                                    |
|:----:|:----------------------------------------------------------------------------:|
|  1   | Cover — org name, score badge, grade, executive summary, quick domain scores |
|  2   |      Domain Overview — all-domains bar chart + score table with weights      |
| 3–11 |      Per-Domain pages — score badge, dimension bar chart, key findings       |
|  12  |      All Key Findings — severity-coded (Critical → High → Medium → Low)      |
|  13  |           Priority Action Plan — Critical / Important / Strategic            |
|  14  |          Methodology — scoring weights, grade scale, audit metadata          |

---

## Design

- **Color palette:** Teal + gold on white background
- **Per-domain accent colors:** Each of the 9 domains has a distinct bar chart color
- **Score badges:** Display score/100, letter grade, and label (Excellent / Good / Poor / etc.)
- **Dimension charts:** Horizontal bar charts showing each dimension's score on a 0–10 scale

---

## Requirements

```bash
pip3 install reportlab
```

The script lives at `scripts/generate_sf_pdf_report.py`.

---

## JSON Input Structure

The skill builds a `/tmp/sf_report_data.json` file before calling the script. Each domain entry requires:

```json
{
  "org_name": "Acme Corp",
  "overall_score": 72,
  "grade": "B",
  "executive_summary": "...",
  "domains": {
    "Security & Access": {
      "score": 65,
      "weight": "20%",
      "dimension_scores": {
        "Profile Hygiene": 6,
        "Permission Set Sprawl": 7
      },
      "top_findings": ["Finding 1", "Finding 2"]
    }
  },
  "findings": [
    {"severity": "Critical", "domain": "Security & Access", "finding": "..."}
  ],
  "critical_actions": ["Action 1"],
  "important_actions": ["Action 2"],
  "strategic_actions": ["Action 3"]
}
```

---

## Troubleshooting

|              Problem               |                                        Solution                                        |
|:----------------------------------:|:--------------------------------------------------------------------------------------:|
|       `reportlab` not found        |                                `pip3 install reportlab`                                |
|          Script not found          |                                 Re-run `./install.sh`                                  |
|         Empty or blank PDF         | Validate JSON: `python3 -c "import json; json.load(open('/tmp/sf_report_data.json'))"` |
|           No audit data            |                              Run `/sf-audit [org]` first                               |
| PDF not generated after full audit |                 Check that `scripts/generate_sf_pdf_report.py` exists                  |
