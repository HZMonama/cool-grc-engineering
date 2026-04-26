# SOC 2 Assessment

Evaluates organizational readiness for SOC 2 Type I or Type II audit.

## Trust Service Criteria

- **Security (CC)** - Common Criteria (always in scope)
- **Availability (A)** - System availability commitments
- **Confidentiality (C)** - Protection of confidential information
- **Processing Integrity (PI)** - Accurate and complete processing
- **Privacy (P)** - Personal information handling

## Assessment Output

The assessment produces a comprehensive report including:

- Readiness score by Trust Service Category
- Control gaps identified
- Evidence requirements
- Remediation recommendations
- Timeline to audit readiness

## Example Usage

```bash
/soc2:assess security type2
```

This performs a SOC 2 Type II assessment focused on the Security trust service criterion.
