---
description: Perform vendor security assessment
---

# Assess Vendor

Conducts security and risk assessment of third-party vendors.

## Output file

Write the complete vendor assessment as a markdown report to the active workspace:

```
grc-reports/grc-tprm-vendor-assessment-{vendor-name}[-{type}].md
```

For example, `/grc-tprm:assess-vendor "Acme Corp" annual` → `grc-reports/grc-tprm-vendor-assessment-acme-corp-annual.md`.

Include today's date, vendor name, and assessment type in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - Vendor name or assessment file (required)
- `$2` - Assessment type (optional: initial, annual, incident)

## Assessment Types

- **initial** - New vendor onboarding assessment
- **annual** - Periodic reassessment
- **incident** - Post-incident or breach assessment

## Assessment Areas

- Security program maturity
- Data handling practices
- Compliance certifications (SOC 2, ISO 27001)
- Business continuity capabilities
- Incident response readiness
- Subcontractor management

## Output

Generates vendor risk assessment report with:

- Overall risk rating (Critical/High/Medium/Low)
- Risk factors by category
- Required contractual controls
- Monitoring recommendations
- Approval recommendation

## Example

```bash
/grc-tprm:assess-vendor "Acme Cloud Services" initial
```
