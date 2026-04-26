---
description: Map controls to ISO 27001/27017/27018 standards
---

# ISO Standard Mapping

Maps ISMAP requirements to ISO 27001 Annex A, ISO 27017 cloud controls, and ISO 27018 PII protection.

## ISO 27001:2013 Annex A

114 controls across 14 domains covering information security management.

## ISO 27017:2015

Cloud-specific controls with CLD prefix for cloud service providers and customers.

## ISO 27018:2019

Privacy controls for protection of Personally Identifiable Information (PII) in public clouds.

## Output file

Write the complete ISO standard mapping as a markdown report to the active workspace:

```
grc-reports/ismap-iso-mapping.md
```

Include today's date and ISO standards covered in the report header. Create the `grc-reports/` directory if it does not exist.

## Examples

```bash
/ismap:iso-mapping
```
