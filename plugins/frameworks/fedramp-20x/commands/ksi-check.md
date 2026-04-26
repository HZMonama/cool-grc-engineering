---
description: Check FedRAMP 20X Key Security Indicators compliance
---

# KSI Check

Evaluates compliance with FedRAMP 20X Key Security Indicators.

## Output file

Write the complete KSI compliance check as a markdown report to the active workspace:

```
grc-reports/fedramp-20x-ksi-check[-{category}].md
```

For example, `/fedramp-20x:ksi-check AFR` → `grc-reports/fedramp-20x-ksi-check-AFR.md`.

Include today's date and KSI category in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - KSI category (optional, defaults to all)
- `$2` - Evidence path (optional)

## KSI Categories

| Code | Category | Focus |
|------|----------|-------|
| AFR | Access and Flow Restriction | Network segmentation, access controls |
| CED | Configuration and Event Data | Logging, monitoring, SIEM |
| CMT | Configuration Management and Tracking | Asset inventory, baselines |
| CNA | Cloud Native Architecture | Container security, orchestration |
| IAM | Identity and Access Management | Authentication, authorization |
| INR | Incident Notification and Reporting | Incident response, communication |
| MLA | Malware Analysis | Endpoint protection, threat detection |
| PIY | Physical and Infrastructure Security | Data center, physical controls |

## 20X Approach

FedRAMP 20X emphasizes:

- **Automated validation** over manual assessment
- **Continuous monitoring** over point-in-time audits
- **Machine-readable policies** over PDF documents
- **Evidence automation** over manual collection

## Output

- KSI compliance status by category
- Automation readiness assessment
- Gap analysis against 20X requirements
- Integration recommendations

## Example

```bash
/fedramp-20x:ksi-check IAM
/fedramp-20x:ksi-check all ./evidence/
```
