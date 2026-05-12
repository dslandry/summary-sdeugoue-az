# Compliance Workflow Metrics (30-day, us-east-1)

**Period:** 2026-04-11 to 2026-05-11  
**Namespace:** CeleryMetrics | **Profile:** transduction-workflows-service-prod-readonly

## Task Executions (task-succeeded / task-received / task-failed)

| Task | cloudsec | ord | corpsec | cirt | secops-risk-aws |
|------|----------|-----|---------|------|-----------------|
| appsec_one_click | 1587/1587/0 | 0/301/0 | 0/1/0 | 0/298/0 | — |
| automated_quality_review | 0/37/0 | 0/2101/0 | 3/3/10 | 0/1315/0 | 0/19/0 |
| bug_bounty_automation | 0/3209/0 | 0/471/0 | 0/1/0 | 0/517/0 | — |
| bug_bounty_tag_source_updater | 0/37/0 | 0/9839/0 | 0/3/0 | 0/6827/0 | 0/63/0 |
| fedramp_compliance_workflow | 8/23/29 | 0/4/0 | 0/4/0 | 0/1/0 | 0/40/0 |
| nis2_one_click | 37/57/0 | 0/9838/0 | 0/3/0 | 0/6827/0 | 0/63/0 |

## Key Observations

- **appsec_one_click** (cloudsec): Highest success count (1,587) with 100% success rate on cloudsec.
- **fedramp_compliance_workflow**: Concerning — 29 failures vs 8 successes on cloudsec (78% failure rate). Needs investigation.
- **bug_bounty_tag_source_updater** & **nis2_one_click**: High received counts on ord/cirt but 0 recorded successes — possible metric dimension mismatch or tasks still in-progress.
- **automated_quality_review** (corpsec): 10 failures vs 3 successes — elevated failure rate.
- Most task-succeeded metrics only emit on `cloudsec` tenant; other tenants show received but not succeeded — likely a metrics instrumentation gap.

## Recommendations

1. Investigate `fedramp_compliance_workflow` failures on cloudsec (29 failures in 30d).
2. Verify why task-succeeded is not emitting for ord/cirt tenants on most workflows.
3. Review `automated_quality_review` corpsec failures (10 in 30d).
