# Gruinard Prod Account - API & Networking Analysis

**Account ID:** 729044788820  
**Region:** us-west-2  
**Date:** 2026-05-11

---

## 1. API Gateway v1 (REST APIs)

### Gruinard-apis-prod (`rm3uq2n0mh`)

| Property | Value |
|----------|-------|
| Name | Gruinard-apis-prod |
| ID | rm3uq2n0mh |
| Description | ApiGateway for Gruinard |
| Created | 2023-05-10 |
| Endpoint Type | EDGE |
| API Key Source | HEADER |
| Execute API Endpoint | Enabled |
| CloudFormation Stack | AWS-Gruinard-Service-prod |

#### Custom Domain

| Property | Value |
|----------|-------|
| Domain | `api.gruinard.security.aws.dev` |
| Regional Endpoint | `d-d3fxx3fa19.execute-api.us-west-2.amazonaws.com` |
| Certificate ARN | `arn:aws:acm:us-west-2:729044788820:certificate/2ed7a12b-8fe7-45de-ac80-4b417f5e1136` |
| Security Policy | TLS 1.2 |
| Status | AVAILABLE |

#### Stage: `prod`

| Property | Value |
|----------|-------|
| Deployment ID | 7kobt4 |
| Last Updated | 2026-05-08 |
| Build Date | 5/8/2026, 3:36:11 PM |
| Metrics | Enabled |
| Logging Level | INFO |
| X-Ray Tracing | Disabled |
| Access Logs | `/aws/apigateway/gruinard/access-logs-prod` |

#### Resource Policy

Allows invocation from:
- **AWS Accounts:** `729044788820` (self), `654654490371`
- **Services:** `prod.corpsec.soar.agamotto.aws.internal`, `prod.cleansweep.aws.internal`, `phantom.corpsec.aws.internal.aws.internal`
- **Public:** OPTIONS methods only (CORS preflight)

#### API Resources & Methods

| Path | Methods | Throttle (burst/rate) |
|------|---------|----------------------|
| `/analyze/{content_id}` | POST, OPTIONS | 1000/1000 (default) |
| `/analyze/task/{analysis_id}` | GET, OPTIONS | 1000/1000 (default) |
| `/analyze/job/{job_id}` | GET, OPTIONS | 1000/1000 (default) |
| `/assemblyline/request` | POST, OPTIONS | 1000/1000 (default) |
| `/assemblyline/check/{sha256}` | GET, OPTIONS | 1000/1000 (default) |
| `/audit/{content_id}` | GET, OPTIONS | 1000/1000 (default) |
| `/getDownload/{key}` | GET, OPTIONS | 1000/1000 (default) |
| `/getMetadata/{metadata_id}` | GET, OPTIONS | 1000/1000 (default) |
| `/getUpload` | POST, OPTIONS | 1000/1000 (default) |
| `/getUpload/{filename}` | GET, OPTIONS | 1000/1000 (default) |
| `/sandbox/create` | POST, OPTIONS | **1/1** (heavily throttled) |
| `/sandbox/createAmi` | POST, OPTIONS | **1/1** (heavily throttled) |
| `/sandbox/extend/{sandbox_id}` | POST, OPTIONS | 20/20 |
| `/sandbox/get/{sandbox_id}` | GET, OPTIONS | 20/20 |
| `/sandbox/getAmi` | GET, OPTIONS | 20/20 |
| `/sandbox/list` | GET, OPTIONS | 20/20 |
| `/sandbox/purge` | POST, OPTIONS | **1/1** (heavily throttled) |
| `/updateMetadata/{metadata_id}` | POST, OPTIONS | 1000/1000 (default) |
| `/virustotal/request` | POST, OPTIONS | 1000/1000 (default) |
| `/virustotal/check/{sha256}` | GET, OPTIONS | 1000/1000 (default) |

**Total functional endpoints:** 17 (excluding OPTIONS-only parent paths)

#### Throttling Summary

- **Default:** 1000 burst / 1000 rate (all methods)
- **Sandbox create/createAmi/purge:** 1 burst / 1 rate (resource-intensive operations)
- **Sandbox get/list/extend/getAmi:** 20 burst / 20 rate (moderate operations)

---

## 2. API Gateway v2 (HTTP/WebSocket APIs)

**None found.** No HTTP or WebSocket APIs exist in this account.

---

## 3. CloudFront Distributions

### Distribution: `EB6QHWM5UDZE9`

| Property | Value |
|----------|-------|
| Domain | `d2ahrdfytxjzwf.cloudfront.net` |
| Alias | `gruinard.security.aws.dev` |
| Status | Deployed |
| Last Modified | 2024-08-07 |
| HTTP Version | HTTP/2 |
| IPv6 | Enabled |
| Price Class | PriceClass_All (all edge locations) |
| SSL Certificate | `arn:aws:acm:us-east-1:729044788820:certificate/d25e9fc2-9dfb-4bef-bbfe-32f09c1b0d69` |
| Min TLS | TLSv1.2_2021 |
| Viewer Protocol | allow-all |
| Compression | Enabled |
| Web ACL | None |

#### Origin

| Property | Value |
|----------|-------|
| Type | S3 |
| Bucket | `aws-gruinard-frontend-prod-frontendbucketefe2e19c-iaorrbkg79rx` |
| Path | `/cloudfront-website-resources` |
| Access | OAI (`E2HMZ4NQJJDGPC`) |

#### Cache Behavior

- Allowed Methods: GET, HEAD
- Cache Policy: `658327ea-f89d-4fab-a63d-7e88639e58f6` (Managed-CachingOptimized)
- Response Headers Policy: `4d90eb14-df87-4a4b-8000-e4d500061eff`
- Trusted Signers: Account `076938169600` (signed URLs/cookies required)

#### Custom Error Responses

| Error Code | Response Path | Response Code | Cache TTL |
|------------|--------------|---------------|-----------|
| 403 | `/error/403.html` | 403 | 300s |
| 404 | `/index.html` | 200 | 300s (SPA routing) |

---

## 4. Load Balancers

### ELBv2 (ALB/NLB)
**None found.**

### Classic ELB
**None found.**

---

## 5. Architecture Summary

```
                    ┌─────────────────────────────────────────┐
                    │         gruinard.security.aws.dev        │
                    │         (CloudFront EB6QHWM5UDZE9)      │
                    │         Frontend (S3 SPA)                │
                    └─────────────────────────────────────────┘
                                        │
                                   Signed URLs
                                        │
                    ┌─────────────────────────────────────────┐
                    │      api.gruinard.security.aws.dev       │
                    │      (API Gateway rm3uq2n0mh)            │
                    │      REST API - EDGE endpoint            │
                    └─────────────────────────────────────────┘
                                        │
                    ┌───────────┬────────┼────────┬───────────┐
                    │           │        │        │           │
               /analyze   /sandbox  /virustotal  /assemblyline  /audit
               (malware   (sandbox  (VT scan    (AL4 scan      (audit
                analysis)  mgmt)    requests)    requests)      trail)
```

## 6. Key Observations

1. **Single REST API** serves all backend functionality with well-defined resource paths
2. **Sandbox operations are heavily throttled** (1 req/s for create/purge) — indicates resource-intensive operations (likely EC2/AMI provisioning)
3. **CloudFront uses Trusted Signers** — content requires signed URLs (account `076938169600`), indicating access control at CDN level
4. **No load balancers** — backend is likely fully serverless (Lambda behind API Gateway)
5. **No WAF/Web ACL** on CloudFront — relies on signed URLs and API Gateway resource policy for security
6. **Access logging enabled** with detailed format including latency, auth, and error tracking
7. **API resource policy** restricts access to specific AWS accounts and internal security services (Agamotto, CleanSweep, Phantom)
8. **SPA routing** configured via 404→index.html custom error response on CloudFront
9. **No usage plans or API keys** configured — access control is via IAM/resource policy
