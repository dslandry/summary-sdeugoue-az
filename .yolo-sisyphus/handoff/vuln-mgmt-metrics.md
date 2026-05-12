# Vulnerability Management Workflow Metrics (30-day)

**Source:** CloudWatch `CeleryMetrics` namespace  
**Profile:** transduction-workflows-service-prod-readonly (us-east-1)  
**Period:** 2026-04-11 → 2026-05-11  

## Tasks Found

| Task | Full Name |
|------|-----------|
| enrich_sauron_cve | enrich_sauron_cve |
| sev2_downgrade_assessment | sev2_downgrade_assessment |
| star_classification_outbound | star_classification_outbound |
| star_classification_sauron | star_classification_sauron |
| suggest_team_for_cve | suggest_team_for_cve |
| _process_single_sauron | transduction_lambda.workers.workflows.sev2_downgrade.sev2_downgrade_automation._process_single_sauron |
| vapt_engagement_determination | vapt_engagement_determination |

## 30-Day Success Counts by Tenant

Metric: `celery_events_total` (type=task-succeeded)

| Task | cloudsec | ord | corpsec | cirt |
|------|----------|-----|---------|------|
| enrich_sauron_cve | 9,433 | — | — | — |
| sev2_downgrade_assessment | 35 | — | — | — |
| star_classification_outbound | 8 | — | — | — |
| star_classification_sauron | 34 | — | — | — |
| suggest_team_for_cve | 29 | — | — | — |
| _process_single_sauron | 529 | — | — | — |
| vapt_engagement_determination | — | — | — | — |

## Observations

- **cloudsec** is the only active tenant for these workflows in the last 30 days.
- **enrich_sauron_cve** is the highest-volume task (9,433 successes).
- **_process_single_sauron** (sev2 downgrade sub-task) has 529 executions.
- **vapt_engagement_determination** shows no successful executions across any tenant.
- **ord**, **corpsec**, and **cirt** tenants have zero activity for all vuln-mgmt workflows.
