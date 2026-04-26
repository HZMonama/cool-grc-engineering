---
description: Review and validate evidence artifacts against control requirements
---

# Review Evidence

Reviews evidence artifacts to validate they satisfy control requirements.

## Output file

Write the complete evidence review as a markdown report to the active workspace:

```
grc-reports/grc-auditor-evidence-review[-{control-id}].md
```

For example, `/grc-auditor:review-evidence ./evidence/ CC6.1` → `grc-reports/grc-auditor-evidence-review-CC6.1.md`.

Include today's date and control ID in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - Evidence file or directory path (required)
- `$2` - Control ID or framework (optional)

## Instructions

1. Analyze the provided evidence artifacts for:
   - Completeness (does it cover the control requirement?)
   - Timeliness (is the evidence current?)
   - Relevance (does it actually demonstrate the control?)
   - Authenticity (are there signs of tampering or inconsistency?)

2. Generate an evidence review report including:
   - Evidence summary
   - Control mapping
   - Gaps identified
   - Recommendations

## Examples

```bash
# Review SOC 2 evidence
/grc-auditor:review-evidence ./evidence/access-reviews.pdf CC6.1

# Review PCI-DSS evidence
/grc-auditor:review-evidence ./evidence/mfa-logs.pdf 8.4.2

# Review ISO 27001 evidence
/grc-auditor:review-evidence ./evidence/backup-policy.pdf A.12.3.1
```
