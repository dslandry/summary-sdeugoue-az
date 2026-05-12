# DynamoDB Executions Tables Discovery

**Date:** 2026-05-11  
**Profile:** transduction-workflows-service-prod-readonly  
**Region:** us-east-1

## Table Accessibility Summary

| Table | Accessible | Key Schema | Item Count | GSIs |
|-------|-----------|------------|------------|------|
| executions-cloudsec | ✅ describe | PK: `id` (HASH) | 0 | None |
| executions-corpsec | ✅ describe | PK: `id` (HASH) | 0 | None |
| debounce-windows-cloudsec | ✅ describe | PK: `pk` (HASH), SK: `sk` (RANGE) | 0 | N/A |

## Key Findings

1. **All 3 tables are accessible** via `describe-table` with the readonly profile.
2. **All tables report 0 items** — either genuinely empty or ItemCount is stale (DDB updates this ~every 6 hours).
3. **Scan permission denied** — the readonly profile cannot perform `scan` operations, so no sample data could be retrieved.
4. **No GSIs** on executions tables — queries are limited to primary key (`id`) lookups only.
5. **debounce-windows-cloudsec** uses composite key (pk/sk) which suggests time-windowed grouping.

## Implications for Workflow Impact Analysis

- **Cannot query by workflow name or date range** without knowing exact `id` values (no GSIs).
- **Tables appear empty** — workflow execution history may be stored elsewhere (e.g., S3, CloudWatch, or a different table naming convention).
- **Scan blocked** — would need elevated permissions or a different access pattern to extract data.

## Recommended Next Steps

- Check if there are other table name patterns (e.g., `workflow-executions-*`, `transduction-executions-*`)
- Look at CloudWatch Logs or S3 for execution history
- Verify if ItemCount=0 is accurate or stale via a `query` on a known ID
