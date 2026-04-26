---
description: Determine Australian government classification level
---

# Classification Level Selection

Determine appropriate Australian government security classification.

## Classification Levels

- **OFFICIAL**: Routine government business
- **OFFICIAL:Sensitive**: Personal information
- **PROTECTED**: Cabinet, national security
- **SECRET**: Intelligence operations
- **TOP SECRET**: Highest sensitivity

## Control Requirements

Classification determines required security controls from ISM.

## Output file

Write the complete classification analysis as a markdown report to the active workspace:

```
grc-reports/irap-classification.md
```

Include today's date and recommended classification level in the report header. Create the `grc-reports/` directory if it does not exist.

## Examples

```bash
/irap:classification
```
