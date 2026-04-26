---
description: Verify Japanese data residency requirements for ISMAP compliance
---

# ISMAP Data Residency

Verifies that data storage and processing meets ISMAP's Japanese residency requirements for cloud services used by Japanese government agencies.

## Output file

Write the complete residency analysis as a markdown report to the active workspace:

```
grc-reports/ismap-data-residency.md
```

Include today's date and assessed scope in the report header. Create the `grc-reports/` directory if it does not exist.

## Japanese Regions

ISMAP requires that government data reside and be processed exclusively within Japan:

| Region | Location | Provider examples |
|--------|----------|-------------------|
| `ap-northeast-1` | Tokyo | AWS, GCP (`asia-northeast1`) |
| `ap-northeast-3` | Osaka | AWS (DR region) |

Azure: `japaneast` (Tokyo), `japanwest` (Osaka)  
OCI: `ap-tokyo-1`, `ap-osaka-1`

## Verification checklist

Assess each item and record status (✓ / ✗ / N/A):

### Storage residency
- [ ] Primary database instances are in a Japanese region
- [ ] Backup snapshots are retained within Japan (cross-region replication disabled or Japan-only)
- [ ] Object storage buckets are in a Japanese region
- [ ] Data replication destinations are Japanese regions only
- [ ] Encryption key management (KMS/HSM) is Japan-region-local

### Compute and processing
- [ ] Application servers run in Japanese regions only
- [ ] Batch processing jobs execute in Japanese regions
- [ ] Log aggregation destinations are Japanese regions
- [ ] CDN/edge caches for government content restrict to Japanese PoPs

### Third-party and SaaS
- [ ] SaaS providers used by the service are ISMAP-registered
- [ ] Any sub-processors store data in Japan
- [ ] Contracts with sub-processors include residency obligations

### Cross-border transfer controls
- [ ] No personal or classified data flows to regions outside Japan without documented exception
- [ ] Network egress rules deny routes to non-Japanese endpoints for government data

## Common findings

- Automated backup replication silently targets a non-Japanese DR region
- Logging pipelines route through a global aggregator (e.g., us-east-1) before local storage
- SaaS tools used in the development pipeline not included in residency scope
- KMS keys shared across regions allow decryption outside Japan

## Examples

```bash
# Run residency check (no arguments required)
/ismap:data-residency

# Scoped to a specific account or project
/ismap:data-residency --scope=aws-account:123456789
```
