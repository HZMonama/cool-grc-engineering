---
description: Review Minimum Assessment Scope requirements
---

# MAS Review

Reviews compliance with FedRAMP 20X Minimum Assessment Scope.

## Output file

Write the complete MAS review as a markdown report to the active workspace:

```
grc-reports/fedramp-20x-mas-review[-{service-model}].md
```

For example, `/fedramp-20x:mas-review "boundary-desc" saas` → `grc-reports/fedramp-20x-mas-review-saas.md`.

Include today's date and service model in the report header. Create the `grc-reports/` directory if it does not exist.

## Arguments

- `$1` - System boundary description or file (required)
- `$2` - Service model (optional: saas, paas, iaas)

## MAS Components

### Boundary Definition

- All components within authorization boundary
- Data flows in and out of boundary
- Interconnections with external systems
- Shared responsibility delineation

### Required Coverage

- All production environments
- Development/staging if data flows exist
- Management plane and control plane
- Third-party integrations

### Continuous Scope

- New components added automatically
- Decommissioned components tracked
- Scope changes reported promptly
- Dynamic inventory maintained

## Assessment Output

- Boundary completeness check
- Coverage gap analysis
- Scope change recommendations
- Automation requirements

## Example

```bash
/fedramp-20x:mas-review ./system-boundary.md saas
```
