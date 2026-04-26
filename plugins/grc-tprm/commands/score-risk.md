---
description: Calculate vendor risk score and rating
---

# Score Risk

Calculates comprehensive vendor risk scores based on multiple factors.

## Output file

Write the complete risk score report as a markdown report to the active workspace:

```
grc-reports/grc-tprm-risk-score-{vendor-name}[-{model}].md
```

For example, `/grc-tprm:score-risk "Acme Corp" financial` → `grc-reports/grc-tprm-risk-score-acme-corp-financial.md`.

Include today's date and vendor name in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - Vendor name or assessment data (required)
- `$2` - Scoring model (optional: standard, financial, healthcare)

## Risk Scoring Factors

### Inherent Risk (Business Context)

- Data sensitivity (what data do they access?)
- Integration depth (how connected are they?)
- Business criticality (can we operate without them?)
- Regulatory exposure (what regulations apply?)

### Control Risk (Security Posture)

- Security certifications
- Questionnaire responses
- Audit findings
- Incident history

## Risk Rating Scale

- **Critical** (Score 80-100): Requires immediate attention
- **High** (Score 60-79): Significant risk, enhanced monitoring
- **Medium** (Score 40-59): Moderate risk, standard monitoring
- **Low** (Score 0-39): Acceptable risk, periodic review

## Output

- Risk score breakdown
- Rating justification
- Comparison to peer vendors
- Recommended risk treatment

## Example

```bash
/grc-tprm:score-risk "Acme Cloud Services" standard
```
