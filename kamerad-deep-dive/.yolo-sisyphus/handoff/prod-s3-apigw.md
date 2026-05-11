# Kamerad Production Account Inventory

**Account:** 800766368269 | **Region:** us-west-2 | **Date:** 2026-05-11

---

## 1. S3 Buckets (Total: 85)

| Category | Count | Pattern / Examples |
|----------|------:|-------------------|
| Per-instance (kamerad-\<hash\>) | 56 | `kamerad-0428f6149a8b`, `kamerad-f71df2d340f3`, etc. |
| Per-instance output | 2 | `kamerad-118710a6ec89-output`, `kamerad-342a1d4910a9-output` |
| Infrastructure (LB logs, archive, lookups) | 10 | `kameradinfrastructure-pr-apparchivebucket*` (4), `kameradinfrastructure-prod-applblogs*` (2), `kameradservice-prod-*` (3), `kamerad-auto-update-reboot-prod` |
| Frontend (CloudFront + hosting) | 4 | `kameradfrontend-prod-frontendbucket*`, `kameradfrontend-prod-cloudfrontlogging*` |
| Telemetry / Search Logging | 2 | `kamerad-user-search-query-logger`, `kamerad-user-search-query-logger-backfill` |
| Operational / Temp | 1 | `kamerad-oncall-temp` |
| AWS Platform (CDK, CloudTrail, Config, Athena) | 8 | `cdk-hnb659fds-assets-*`, `aws-cloudtrail-logs-*`, `cloudtrail-awslogs-*`, `config-bucket-trustedservice-*`, `aws-athena-query-results-*`, `cf-templates-*` |
| Deployment | 2 | `deploymentbucket-*`, `deploymentloggingbucke-*` |
| Security / Compliance | 1 | `do-not-delete-gatedgarden-audit-*` |
| Code Test | 1 | `codetest-us-west-2-*-do-not-delete` |

---

## 2. CloudFront Distributions (Total: 1)

| Field | Value |
|-------|-------|
| **ID** | E491IMSD695ZW |
| **Domain** | d9tq0uswpad92.cloudfront.net |
| **Origin** | kameradfrontend-prod-frontendbucketefe2e19c-j5yc1coh46vs.s3.us-west-2.amazonaws.com |
| **Status** | Deployed |
| **Purpose** | Serves the Kamerad frontend SPA from S3 |

---

## 3. API Gateway REST APIs (Total: 1)

### MidwayAPI (`ykgam4nte3`)

| Field | Value |
|-------|-------|
| **Description** | Kamerad's API. Midway + IAM. |
| **Endpoint Type** | EDGE |
| **Stage** | `prod` |
| **Auth** | Midway (custom) + IAM (SigV4 path) |
| **Created** | 2022-06-25 |
| **Access Logging** | Enabled → `KameradService-prod-MidwayAPIGWLogs5BD97BA6-CDg7MKZfJvoX` |

**Resources (4 paths, 3 with methods):**

| Path | Method | Auth Inference |
|------|--------|----------------|
| `/` | ANY | Midway |
| `/{proxy+}` | ANY | Midway |
| `/sigv4/{proxy+}` | ANY | IAM SigV4 |
| `/sigv4` | — (parent) | — |

---

## Key Observations

- **56 per-instance buckets** follow the `kamerad-<12-char-hex>` pattern — likely one per managed workspace/instance.
- Single CloudFront distribution serves the frontend; logging bucket exists alongside it.
- API Gateway uses a dual-auth model: Midway for browser users, SigV4 for service-to-service calls.
- All infrastructure is deployed via CloudFormation (`KameradService-prod`, `KameradFrontend-prod`, `KameradInfrastructure-prod` stacks).
