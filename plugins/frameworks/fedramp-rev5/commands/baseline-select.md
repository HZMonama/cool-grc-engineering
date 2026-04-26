---
description: Select and tailor FedRAMP Rev 5 baseline
---

# Baseline Selection

Helps select and tailor the appropriate FedRAMP Rev 5 control baseline.

## Output file

Write the complete baseline selection analysis as a markdown report to the active workspace:

```
grc-reports/fedramp-rev5-baseline-select-{impact-level}[-{system-type}].md
```

For example, `/fedramp-rev5:baseline-select moderate saas` → `grc-reports/fedramp-rev5-baseline-select-moderate-saas.md`.

Include today's date and impact level in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - Impact level (required: low, moderate, high)
- `$2` - System type (optional: saas, paas, iaas)

## Baselines Overview

| Baseline | Controls | Typical Use |
|----------|----------|-------------|
| Low | ~125 | Public data, low risk |
| Moderate | ~325 | CUI, PII, most common |
| High | ~425 | Sensitive, law enforcement |

## Tailoring Guidance

### Scoping

- Identify non-applicable controls
- Document justification for exclusions

### Compensating Controls

- When standard control cannot be implemented
- Must provide equivalent protection
- Requires documented justification

### Organization-Defined Parameters

- Fill in [Assignment] and [Selection] values
- Must meet minimum FedRAMP requirements

## Example

```bash
/fedramp-rev5:baseline-select moderate saas
```
