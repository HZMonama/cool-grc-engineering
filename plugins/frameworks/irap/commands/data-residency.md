---
description: Verify Australian data residency requirements
---

# Australian Data Residency

Verifies data residency in Australian regions for IRAP compliance.

## Australian Regions

- **ap-southeast-2**: Sydney (required for PROTECTED and above)

## Sovereignty Requirements

PROTECTED data must remain in Australia only.

## Output file

Write the complete data residency analysis as a markdown report to the active workspace:

```
grc-reports/irap-data-residency.md
```

Include today's date and assessed scope in the report header. Create the `grc-reports/` directory if it does not exist.

## Examples

```bash
/irap:data-residency
```
