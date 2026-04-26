---
description: Assess compliance with NIST 800-53 controls
---

# NIST 800-53 Assessment

Evaluates compliance against NIST 800-53 control families.

## Output file

Write the complete assessment as a markdown report to the active workspace:

```
grc-reports/nist-800-53-assessment-{family-or-baseline}[-{revision}].md
```

For example, `/nist-800-53:assess moderate r5` → `grc-reports/nist-800-53-assessment-moderate-r5.md`.

Include today's date and control family or baseline in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - Control family or baseline (required: AC, AT, AU, etc. or low, moderate, high)
- `$2` - Revision (optional: r4, r5, defaults to r5)

## Control Families

| ID | Family |
|----|--------|
| AC | Access Control |
| AT | Awareness and Training |
| AU | Audit and Accountability |
| CA | Assessment, Authorization, and Monitoring |
| CM | Configuration Management |
| CP | Contingency Planning |
| IA | Identification and Authentication |
| IR | Incident Response |
| MA | Maintenance |
| MP | Media Protection |
| PE | Physical and Environmental Protection |
| PL | Planning |
| PM | Program Management |
| PS | Personnel Security |
| PT | PII Processing and Transparency |
| RA | Risk Assessment |
| SA | System and Services Acquisition |
| SC | System and Communications Protection |
| SI | System and Information Integrity |
| SR | Supply Chain Risk Management |

## Example

```bash
/nist:assess moderate
/nist:assess AC r5
```
