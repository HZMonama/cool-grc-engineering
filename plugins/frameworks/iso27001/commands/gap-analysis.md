---
description: Perform ISO 27001 gap analysis
---

# ISO 27001 Gap Analysis

Identifies gaps between current state and ISO 27001 requirements.

## Output file

Write the complete gap analysis as a markdown report to the active workspace:

```
grc-reports/iso27001-gap-analysis[-{target}].md
```

For example, `/iso27001:gap-analysis controls.md certification` → `grc-reports/iso27001-gap-analysis-certification.md`.

Include today's date and target in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - Current controls document (required)
- `$2` - Target (optional: certification, maintenance)

## Analysis Scope

- ISMS documentation requirements
- Mandatory clauses compliance
- Annex A control implementation
- Risk assessment methodology
- Performance measurement

## Output

- Gap summary by domain
- Prioritized remediation roadmap
- Resource estimates
- Quick wins identification
- Long-term initiatives

## Example

```bash
/iso:gap-analysis ./current-controls.xlsx certification
```
