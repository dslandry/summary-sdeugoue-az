# Kamerad — Knowledge Base

> **Last updated**: 2026-05-11  
> **Author**: sdeugoue  
> **Source**: ~/workplace/AWSSECKamerad/

---

## Executive Summary

**Kamerad** is an AWS Security Incident Response platform that provides **on-demand managed Splunk instances** for security investigations. It enables IR teams to launch, manage, and decommission Splunk environments with pre-configured dashboards, lookup tables, and log ingestion for AWS security data (CloudTrail, VPC Flow Logs, S3 access logs, etc.).

### Headline Stats

| Metric | Value |
|--------|-------|
| Total S3 Storage | **~1.6 Petabytes** |
| Total S3 Objects | **617 million** |
| S3 Buckets | **85** |
| Managed Instances | **2,790** |
| Lambda Functions | **39** |
| EventBridge Rules | **20** |
| DynamoDB Tables | **7** |
| DynamoDB Items | **168,130** |
| CloudWatch Alarms | **33** |
| Log Groups | **150+** (~110 GB) |
| Service Age | **4 years** (since June 2022) |

---

## Architecture Overview

### Pattern
Event-driven serverless monorepo managing containerized Splunk instances via CloudFormation.

### Data Flow
```
User → React Frontend → CloudFront → API Gateway → Lambda (FastAPI/Midway auth)
                                                        │
                    ┌───────────────────────────────────┼───────────────────────────┐
                    ▼                                   ▼                           ▼
              DynamoDB (state)                   OpenSearch (search)         CloudFormation
                    │                                                              │
                    ▼                                                              ▼
            DDB Streams → OpenSearch sync                              EC2 Instance (Docker)
                                                                      ├── Splunk 9.2.1 container
                                                                      ├── Nginx reverse proxy
                                                                      ├── CloudWatch Agent
                                                                      ├── Chronicle Agent
                                                                      └── S3 sync cron (1min)
```

### Event-Driven Automation
```
Scheduled Events ──→ Reaper (1min - cleanup expired instances)
                 ──→ PermissionSync (5min - reconcile group→user permissions)
                 ──→ SplunkLicenseCheck (15min - license compliance)
                 ──→ ResourceFetcher (6hr - refresh lookup data)
                 ──→ CustomerGroupMapper (6hr - BRASS group sync)

CF Events ──→ CloudFormationWatcher (via SNS topic)
DDB Streams ──→ DDBToOpenSearch (search index sync)
S3 Events ──→ Telemetry/CTA updater (Sauron integration)
S3 Batch ──→ StackCleanup / StackRestore (archival operations)
```

### Multi-Region Deployment
```
Commercial:  beta (us-east-1) → prod (us-west-2)
China:       beta-china (cn-north-1) → prod-china (cn-north-1)
GovCloud:    beta-govcloud (us-gov-west-1) → prod-govcloud (us-gov-west-1)
EUSC:        beta-eusc (eusc-de-east-1) → prod-eusc (eusc-de-east-1)
Future:      ISO (us-iso-east-1), ISO-B (us-isob-east-1) — commented out
```

---

## Pipeline & Deployment (AWSSECKameradCDK)

### Pipeline Configuration
| Setting | Value |
|---------|-------|
| Pipeline Account | 344599881584 |
| Pipeline Name | AWSSECKamerad |
| Version Set | AWSSECKamerad/live (AL2_X86_64) |
| Merge Schedule | Weekly, Tuesdays 06-08 PT |
| Self-mutating | Yes |
| Approval | Code Review Verification at VS stage |
| Bake Time | 10 min CloudWatch alarm check per stage |

### Deployment Order
1. `beta-all` (parallel wave: beta, beta-china, beta-govcloud) + Hydra integration tests
2. `prod` (us-west-2) — time window blockers for AWS Response handoffs
3. `prod-china` (cn-north-1)
4. `prod-govcloud` (us-gov-west-1)
5. `beta-eusc` / `prod-eusc` (eusc-de-east-1)

### CDK Stacks Per Stage (7-9)
| Stack | Purpose |
|-------|---------|
| InfrastructureStack | VPC, DNS, DynamoDB (5 tables), OpenSearch, ALB, KMS, S3 Archive, SQS, SNS, SES |
| ServiceStack | ~14 Lambda functions, LambdaRestApi (Midway), Step Functions cleanup workflow |
| FrontendStack | CloudFront Distribution, Lambda@Edge, LambdaRestApi for frontend |
| EmailTemplateStack | SES templates (stack_created, stack_expiring, stack_expired) |
| HydraStack | Integration/canary test series |
| MonitoringStack | CompositeAlarm (serviceHealthAlarm), AmazonMonitoringFacade |
| UpdaterStack | Lambda + VPC access for instance updates |
| PcapStack | KMS + S3 bucket for packet capture |
| GovCloudStack | Commercial-side DNS for GovCloud (ITAR stages only) |

### Environment Matrix
| Stage | Account | Region | Auth Backend |
|-------|---------|--------|--------------|
| beta | 606632672945 | us-east-1 | BINDLES |
| prod | 800766368269 | us-west-2 | BINDLES |
| beta-china | 490902625347 | cn-north-1 | BINDLES |
| prod-china | 212320267879 | cn-north-1 | BRASS_ONLY |
| beta-govcloud | 134872950414 | us-gov-west-1 | DYNAMODB |
| prod-govcloud | 225390308932 | us-gov-west-1 | DYNAMODB |
| beta-eusc | 288045296244 | eusc-de-east-1 | BINDLES |
| prod-eusc | 304035489516 | eusc-de-east-1 | BINDLES |

### Custom CDK Constructs
- **RedfortCertificate** — Odin certificate management for non-commercial partitions
- **DnsRecord** / **DnsRecordCrossPartitionHandler** — Cross-partition Route53 management
- **ApplyRemovalPolicyAspect** — Sets DESTROY removal policy on dev stacks
- **AwsFeatures** — Feature availability checks per region (ACM, BRASS, SES, MIDWAY_SAAM, etc.)

### GovCloud Pattern
Deploys a `GovCloudStack` in the *commercial* account (us-east-1) that creates a Public HostedZone + IAM User with Route53 permissions + AccessKey in SecretsManager. GovCloud stacks use this secret for cross-partition DNS management.

---

## Backend API (AWSSECKameradLambda)

### Architecture
- **Framework**: FastAPI + Mangum (Lambda adapter)
- **Auth**: MidwayAuthenticationASGIMiddleware (Amazon SSO)
- **Authorization**: BRASS/Bindle (3-tier: user < power < admin)
- **ORM**: PynamoDB (DynamoDB)
- **Metrics**: AWS Embedded Metrics Format

### Middleware Chain (FILO order)
1. CORSMiddleware — configurable origins, credentials allowed
2. SecurityHeadersMiddleware — CSP, HSTS, X-XSS-Protection, X-Frame-Options
3. MidwayAuthenticationASGIMiddleware — cookie-based SSO (skips /app-ping + SigV4 paths)
4. RequestLoggingMiddleware — logs + CloudWatch Embedded Metrics (latency, status codes)
5. ExceptionMiddleware — top-level catch-all

### Complete API Endpoints

**Stack** (`/stack`, requires: user)
| Method | Path | Purpose |
|--------|------|---------|
| GET | / | List all stacks |
| POST | / | Create stack |
| GET | /{stack_id} | Get stack details |
| GET | /{stack_id}/audit | Get audit log |
| POST | /{stack_id}/credentials | Get stack credentials |
| POST | /{stack_id} | Modify stack |
| POST | /{stack_id}/get_file_upload_url | Get S3 presigned URL |
| GET | /{stack_id}/objects | List bucket objects |
| POST | /{stack_id}/update_kamerad_version | Update Splunk version |
| DELETE | /{stack_id} | Delete stack |

**Role** (`/role`, requires: user)
| Method | Path | Purpose |
|--------|------|---------|
| GET | / | List all roles |
| GET | /{role_id} | Get role |
| POST | /{role_id} | Modify role |

**Utils** (`/utils`, requires: user)
| Method | Path | Purpose |
|--------|------|---------|
| GET | /whoami | Get current user identity (supports impersonation) |
| GET | /config | Get app configuration |

**Metrics** (`/metrics`, requires: power) — GET /  
**RoleAdmin** (`/roleadmin`, requires: admin) — GET /, POST /, DELETE /{role_id}  
**StackAdmin** (`/stackadmin`, requires: admin) — GET /, POST /{stack_id}/update_kamerad_version  
**SigV4** (`/sigv4`, requires: aws user) — GET /whoami, POST /stack, GET /stack  
**RUM Proxy** (`/rumproxy`, requires: user, conditional) — POST /appmonitors/{rum_id}  
**Health** — GET /app-ping (no auth)

### Authorization Model
- **Configurable backends** via env var: BINDLES, BRASS_ONLY, DYNAMODB, STATIC_LIST
- **BRASS integration**: Coral RPC with SigV4, checks Bindle Lock unlock permission
- **Caching**: TTLCache (60s TTL, 64 max items) on all authz calls
- **Retry**: 5 retries with exponential backoff on ThrottlingException

---

## Event Handlers & Workflows

### Scheduled Handlers
| Handler | Schedule | Purpose |
|---------|----------|---------|
| Reaper | Every 1 min | Scans UP stacks, deletes expired, sends expiry notifications (3d/1d warnings) |
| PermissionSync | Every 5 min | Reconciles group→user permissions for all UP stacks via BRASS |
| SplunkLicenseCheck | Every 15 min | Checks Splunk license expiration, emits CW metric |
| ResourceFetcher | Every 6 hrs | Refreshes resource lookups (AWS IP ranges, Tor, Dogfish) |
| CustomerGroupMapper | Every 6 hrs | Maps BRASS group memberships to customer mapping table |

### Event-Triggered Handlers
| Handler | Trigger | Purpose |
|---------|---------|---------|
| CloudFormationWatcher | SNS (CF events) | Processes CF status changes, updates DDB, triggers cleanup |
| DDBToOpenSearch | DDB Streams (3 tables) | Syncs tracker/permission/role changes to OpenSearch |
| Emailer | Lambda invoke (async) | Sends SES emails for stack lifecycle events |
| Launcher | Lambda invoke (sync) | Creates CloudFormation stacks with full params |
| Telemetry/CTA | S3 event | Updates Sauron CTAs with stack/log telemetry |
| StackCleanup | S3 Batch Operations | Per-object archival/deletion during stack teardown |
| StackRestore | S3 Batch Operations | Per-object restoration from archive |
| InstanceUpdater | Scheduled | Runs yum update + reboots via SSM on all instances |
| RedfortToIAM | Invoked | Converts Redfort permissions to IAM policies |

### Step Functions Workflows

**StackCleanupWorkflowStateMachine (Active — S3 Batch Operations)**
```
GetBucketObjectCount → Choice(HasObjects?)
  → Yes: CreateS3BatchJob → PollLoop(DescribeJob → WaitAMinute) → Choice(Complete?)
    → Complete+AllSucceeded: DeleteBucket → GetDDBItem → DeleteLogGroup → Success
    → Failed: FailedToDeleteAllResources
  → No: DeleteBucket directly
Timeout: 7 days
```

**StackCleanupStateMachine (Legacy — marked for deletion)**
```
GetBucketObjectCount → ArchiveBucketLambda (WAIT_FOR_TASK_TOKEN) → DeleteResources → Success/Fail
Uses EC2 archiver instance that calls back with task token. Timeout: 7 days.
```

### Handler Dependency Chain
```
User creates stack → stack.launch() → Launcher → CloudFormation
CloudFormation events → SNS → CFWatcher → Updates DDB state
                                        → Emailer (async) for notifications
                                        → Customer SNS topic publish
CFWatcher on DELETE_COMPLETE → Step Functions cleanup workflow
Reaper (scheduled) → finds expired → starts CF delete → triggers above chain
PermissionSync → BRASS group resolution → DDB permission table update → DDB Stream → OpenSearch
```

---

## Data Models (PynamoDB)

### StackTracker
| Attribute | Type | Key |
|-----------|------|-----|
| stack_id | Unicode | Hash Key |
| creation_time | DateTime | — |
| expiration_date | DateTime | — |
| deletion_time | DateTime | — |
| status | StackState enum | GSI hash (by_status) |
| issue_id | Unicode | GSI hash (by_issue_id) |
| requester | Unicode | GSI hash (by_requester) |
| role_id | Unicode | — |
| cloudformation_stack | Unicode | — |
| permissions_users | UnicodeSet | — |
| permissions_groups | GroupType | — |
| flag_container_update_in_progress | Boolean | — |
| sent_notifications | List | — |
| error_time / error_details | DateTime/Unicode | — |
| topic_arn | Unicode | — |

### Role
| Attribute | Type | Key |
|-----------|------|-----|
| role_id | Unicode | Hash Key |
| association_list | GroupType | — |
| splunk_users | UnicodeSet | — |
| splunk_groups | GroupType | — |
| account_permissions | UnicodeSet | — |
| service_permissions | UnicodeSet | — |

### KameradAudit
| Attribute | Type | Key |
|-----------|------|-----|
| identifier | Unicode | Hash Key |
| auditid | Unicode | Range Key |
| time | UTCDateTime | — |
| actor | Unicode | — |
| type | AuditType enum | — |
| message | Unicode | — |
| context | DynamicMap | — |

### StackPermission
| Attribute | Type | Key |
|-----------|------|-----|
| stack_id | Unicode | Hash Key |
| users | UnicodeSet | — |

## External Integrations

### Sauron V3
- **Purpose**: Link Kamerad stacks to security investigations (Sauron issues)
- **Client**: SauronApiClient (SigV4 auth)
- **Operations**: search_saurons (MongoDB-style query), get_sauron, update_sauron
- **CTA Fields Updated**: has_kamerad_stack, kamerad_stack_id, logDive_source, logDive_owner
- **Flow**: S3 event → extract stack_id → StackTracker lookup → match to Sauron → update CTA fields

### Polymer
- **Purpose**: Group membership checks + Dogfish IP data
- **Client**: PolymerServiceClient (SigV4 auth)
- **Operations**: is_member_of (checks aws-secops-cloudsec LDAP group)
- **Dogfish**: Assumes role → DogfishCSE → fetches aws-dogfish.json from S3

### BRASS (Authorization)
- **Purpose**: Permission checks and group membership
- **Client**: BrassServiceClient (Coral RPC, SigV4)
- **Operations**: can_unlock (Bindle Lock), is_member_of, list_actor_group_membership
- **Group Types**: posixGroup, ldapGroup, antGroup, team

### Other AWS Service Integrations
| Service | Usage |
|---------|-------|
| CloudFormation | Create/describe/delete instance stacks |
| SES | Notification emails (lifecycle events) |
| SNS | Publish stack events to customer topics |
| S3 | Per-instance buckets, lookups, telemetry, archival |
| SSM | Send commands to instances (updates, restarts) |
| EC2 | Describe/manage instances and volumes |
| Step Functions | Orchestrate cleanup workflows |
| Secrets Manager | Pagination keys, stack secrets, admin passwords |
| ECR | Container image management |
| OpenSearch | Full-text search index (SigV4 auth) |
| STS | Cross-account role assumption (Dogfish/Polymer) |
| CloudWatch RUM | Real User Monitoring proxy |

### Caching Strategy
| Cache | TTL | Max Items | Location |
|-------|-----|-----------|----------|
| Authorization checks | 60s | 64 | lib/authorization.py |
| Group membership list | 300s | 64 | permission_sync |
| Role lookups | 60s | 64 | constants |
| Role in permission_sync | LRU | 10 | permission_sync |

All caches use `cachetools` (in-memory, per-Lambda-instance).

---

## Frontend (AWSSECKameradFrontend)

### Architecture
- **Framework**: React 18 + TypeScript
- **Build**: Vite
- **UI Library**: Cloudscape (AWS Design System) — `@amzn/awsui-components-react/polaris`
- **State**: React Query v3 (server state) + React Context (breadcrumbs, notifications)
- **Auth**: `@amzn/sentry-fetch` with Midway (followMidwayStepUp)
- **Domain**: `kameradv2-*.cse.security.aws.dev`

### Pages
| Path | Component | Purpose |
|------|-----------|---------|
| `/` | StackIndex | List all stacks (paginated, mode-switchable) |
| `/stack/:stackID` | StackDetail | Stack details, audit, bucket browser, access management |
| `/launch` | StackCreate | Create new Kamerad stack (Wizard-based form) |
| `/role` | RoleIndex | Manage IAM roles for stack access |
| `/metrics` | MetricsIndex | Usage metrics (admin/power only) |
| `/admin_stacks` | StackAdminIndex | Admin stack operations |

### API Client Layer
- `midwayGet(url)` / `midwayPost(url, body)` / `midwayDelete(url)` — all use `@amzn/sentry-fetch`
- Base API URL from `/settings.json` config
- React Query hooks: useGetStacksQuery, useGetStackQuery, useGetRolesQuery, useGetMetricsQuery, useGetUserQuery, useGetStackConfigQuery

### Key Features
- Dark mode + Visual Refresh toggles (persisted via useLocalStorage)
- Multi-region deployment with region switcher in nav
- Non-production stage warning banner
- S3 bucket file browser (stack detail page)
- S3 file upload via presigned URLs
- RUM integration (proxied through /rumproxy endpoint)
- Role-based navigation (admin sees admin routes, power sees metrics)
- No WebSocket/polling — React Query on-demand fetching with refetchOnMount

---

## Per-Instance Stack (AWSSEC_Kamerad)

Each of the 2,787 managed instances is a CloudFormation stack created from this template.

### Stack Parameters
| Parameter | Purpose |
|-----------|---------|
| InstanceType | EC2 instance type (fully configurable) |
| VolumeSize | EBS volume size in GB |
| ApplicationRepo / ApplicationTag | ECR repo + tag for Splunk container |
| StackId | Unique Kamerad instance identifier |
| VpcId / PrivateSubnetIds | Network placement |
| LoadBalancerListener / SecurityGroup / Priority | ALB integration |
| GrantAccount / GrantService / ReadAccount | Cross-account S3 access |
| ResourceBucket | Shared resource bucket |
| ApplicationKey / BARSKey | KMS encryption keys |
| AppDomain | Application domain for Splunk banner |

### Compute
- **AutoScalingGroup** (desired=1) with 15-min cfn-signal timeout
- **LaunchTemplate**: GP3 EBS (16000 IOPS, 1000 MB/s), IMDSv2 required
- **Docker container**: Splunk Enterprise from ECR, memory = (total RAM - 1GB)
- **Dynamic scaling**: Index/search pipelines scale based on vCPU count
- **Packages**: rsyslog, cronie, docker, nginx, amazon-cloudwatch-agent, python3-boto3

### Networking
- Private subnets only, no public IP
- Security Group: TCP/80 ingress from ALB only, all egress
- ALB Listener Rule: path-based routing (`/{StackId}*`) → target group port 80
- Nginx reverse proxy: port 80 → Splunk container port 8000
- Optional: OIDC authentication via ALB authenticateOidc action (Federate)

### IAM Permissions (Instance Role)
- SSM Managed Instance Core
- S3: ListBucket/GetObject on instance bucket + resource bucket
- S3: PutObject on telemetry buckets
- ECR: Pull container images
- KMS: Decrypt (BARS key + Application key)
- DynamoDB: GetItem on permission table (scoped to own StackId)
- Secrets Manager: GetSecretValue (admin password + optional OIDC secret)
- CloudWatch Logs: Create/Put log events

### Instance Lifecycle (CloudFormation::Init — 6 stages)
1. **packagePreinstall**: yum clean/update, remove audit+openssh-server
2. **packageInstall**: Install docker, nginx, cloudwatch-agent, python3
3. **userSetup**: Create splunk user (UID 1111) in docker group
4. **instancePreSetup**: Create /opt/splunk/{data,lock,log}, enable docker
5. **fileSync**: Deploy nginx, chronicle, kamerad.service, crontab, cloudwatch-agent configs
6. **instanceSetup**: Enable all services, run Chronicle installer

### S3 Data Connection
- **Cron job (every minute)**: `aws s3 sync s3://${KAMERAD_BUCKET} /opt/splunk/data`
- **Permission sync (every minute)**: Python script queries DDB, syncs Splunk user accounts via REST API

### Onboarded Regions
us-east-1, us-west-1 (dev), us-west-2, us-gov-west-1, cn-north-1, us-iso-east-1, us-isob-east-1, eusc-de-east-1

---

## Docker Image (AWSSEC_IR_Verdun_Vaux)

### Base
- Single-stage build from Amazon Linux
- **Splunk 9.2.1** (RPM, ~712MB)
- Runs as non-root user `splunk` (UID/GID 1111)
- Ports: 8000 (web), 8089 (management)
- Estimated size: ~1.5-2GB uncompressed

### Bundled Splunk Apps (9)
| App | Purpose |
|-----|---------|
| AWS Add-on | AWS data ingestion |
| Machine Learning Toolkit | ML capabilities |
| Lookup File Editing | Lookup management UI |
| Data Science & Deep Learning | Advanced analytics |
| Common Information Model (CIM) | Data normalization |
| Export Everything | Data export |
| Whois | Domain lookups |
| Kamerad Customer Log Sources v4 | Custom log source configs |
| Kamerad Telemetry | Usage telemetry |
| AWSSEC_Gericht | IR dashboards + lookups (build dependency) |
| AWSSEC_IR_Verdun_Props | Log parsing props.conf (build dependency) |

### Entrypoint Logic (entrypoint.sh)
1. Reads sourcetypes from props.conf
2. Generates: splunk-launch.conf, user-seed.conf, server.conf, web.conf, limits.conf
3. Dynamically generates `inputs.conf` — monitor stanza per sourcetype at `/data/$SOURCETYPE`
4. Dynamically generates `indexes.conf` — one index per sourcetype (unlimited retention)
5. Disables Splunk telemetry
6. Creates /data directories per sourcetype
7. Starts Splunk, restarts, tails splunkd.log

### Key Environment Variables
| Variable | Purpose |
|----------|---------|
| SPLUNK_HOME | /opt/splunk |
| SPLUNK_INDEX_PIPELINES | Parallel ingestion pipelines |
| SPLUNK_SEARCH_PIPELINES | Batch search pipelines |
| KAMERAD_ID | Instance identifier (serverName) |
| SPLUNK_PASSWORD | Admin password (runtime) |
| SPLUNK_ROOT_ENDPOINT | Web root path |

---

## Splunk IR App (AWSSEC_Gericht)

### Dashboards (23)
| Category | Dashboards |
|----------|-----------|
| CloudTrail | General, AKID Analysis, Anomaly, EC2, IAM, Identity Compromise, KMS, Meta, RDS, S3, SNS, SQS |
| VPC Flow | Analysis Overview, Anomaly Overview, Log Sanitization |
| S3 Access | Log Analysis |
| Forensics | Log2Timeline Linux, Log2Timeline Windows, Log2Timeline Review |
| Specialized | ECSI Process, Eithne, Yarn, Size & Time (default) |

### Lookup Tables (9)
| Lookup | Match Type | Purpose |
|--------|-----------|---------|
| amazon-ip-ranges.csv.gz | CIDR | Amazon internal IP ranges |
| tor-exit-nodes.csv.gz | CIDR | Tor exit node IPs |
| asn-ip-ranges.csv.gz | CIDR | ASN to IP mapping |
| aws-dogfish.csv.gz | CIDR | Dogfish IP prefixes |
| private-ip-ranges.csv | CIDR | RFC1918 ranges |
| top-domains.csv.gz | EXACT | Known top domains |
| windows-event-ids.csv | EXACT | Windows event ID descriptions |
| cloudtrail-attack.csv | EXACT | API calls → MITRE ATT&CK tactics |
| amazon-internal-aliases.csv | WILDCARD | Amazon internal aliases |

### Macros (8)
- `tor-exit-node(ip)` / `non-tor-exit-node(ip)` — Tor filtering
- `amazon-ip-space(ip)` / `non-amazon-ip-space(ip)` — Amazon IP filtering
- `non-routable(ip)` / `routable(ip)` — Private vs public IP filtering
- `cloudtrail-attack` — MITRE ATT&CK enrichment
- `null-macro(val)` — no-op placeholder

### Data Models (3)
- **cloudtrail**: _time, eventName, eventSource, recipientAccountId, sourceIPAddress, userAgent, userIdentity.arn/type
- **s3_access_logs**: _time, bucket_name, bytesSent, caller_ip, key_name, operation, status, user_agent
- **vpc_flow_logs**: _time, account_id, in_bytes, instance_id, remote_ip, local_port, out_bytes, protocol, remote_port, vpc_id

---

## Props.conf Generator (AWSSEC_IR_Verdun_Props)

### generate_props.py Logic
1. Reads `dataSourceConfig.json` from QuarryConfig package
2. Creates a stanza per datasource: MAX_DAYS_AGO=4015, INDEXED_EXTRACTIONS=json, KV_MODE=none, TRUNCATE=999999
3. Applies time parsing via QUARRY_DS_MAPPINGS (28 datasource mappings)
4. Adds generic sourcetypes: general_csv, general_tsv, general_json, general_raw, pcap

### Quarry Datasource Categories (28 sources)
- **Chronicle** (8 variants): enriched/native/prod/subs/corp/cdo + legacy + lts
- **CloudTrail** (3 variants): standard, digest, insights
- **S3 Access Logs** (3 variants): standard, inventory, metrics
- **Others**: aardvark_flow/metering, workdocs, opf_nginx_logs, k2_access_logs, s3_edit_logs, isengard, gitfarm_activity_logs, xwiki, midway_v2_service

---

## Account Management (AWSSECKameradAccountsCDK)

### Pipeline
- **Name**: AWSSECKameradAccounts (ID: 4457276)
- **Account**: 677899312053
- **Version Set**: AWSSECKameradAccounts/live
- **Merge Schedule**: Weekly, Tuesdays 06-08 PT

### Account Types
| Type | Purpose | Folder |
|------|---------|--------|
| INFRASTRUCTURE | Pipeline infra account for BATS | Kamerad/Management |
| ACCOUNT_MANAGEMENT | One per partition — manages other accounts | Kamerad/Management |
| STAGE_ACCOUNT | Application deployment accounts (per region) | Kamerad/{stageName} |
| V1_ACCOUNT | Legacy archived IR data — DO NOT suspend without approval | Kamerad/V1 |

### IAM Roles Per Account
| Role | Access Level | Policy |
|------|-------------|--------|
| Admin | HIGH | AdministratorAccess |
| ReadOnly | LOW | ReadOnlyAccess |
| Operator | MODERATE | Broad inline (CFN, KMS, DDB, S3, Lambda, IAM, SSM, etc.) |
| LambdaInvoker | LOW | ReadOnly + AWSLambdaRole (STAGE_ACCOUNT only) |
| BONESBootstrap | LOW | BATS bootstrap (STAGE_ACCOUNT only) |
| Mechanic | Delegated | aws/* and host/* tools (STAGE_ACCOUNT only) |

All roles gated by POSIX group: `aws-security-kamerad`

### Deployment Stages
- **beta**: 4 accounts (us-east-1, us-gov-west-1, cn-north-1, cn-north-1-esc-exp)
- **prod**: 9 accounts (1 INFRASTRUCTURE, 3 ACCOUNT_MANAGEMENT, 3 STAGE_ACCOUNT, 1 V1_ACCOUNT, 1 cn-north-1-esc-exp)
- **Deployment rule**: SafeProgressionRule, LINEAR regression, 1-min bake per stack
- **Production blockers**: Time-window aligned to AWS Response handoff schedule

### Ownership
- Primary: jamclell | Financial: aureliew | Group: aws-opres
- CTI: AWS / IT Security - OpRes / Kamerad

---

## Testing (AWSSECKameradTests)

### Framework
- Python 3, Pytest 6.x with pytest-cov
- Execution via Hydra Test Platform (Lambda-based)
- Auth: SAAM (Service Account Authentication Manager)

### Test Suites
| Test | Category | What It Tests |
|------|----------|---------------|
| test_api_reachable | Canary | /app-ping returns "Pong" |
| test_authentication_unauth | Canary | Unauthenticated access blocked (307/403) |
| test_authentication_auth | Canary | Authenticated access works, no-permission role gets 403 |
| test_authorization_isadmin | Canary | Non-admin gets 403 on admin endpoints |
| test_stack_operations | Integration | Full lifecycle: create → poll UP → modify → delete |
| test_certificate | Canary (CertZero) | TLS cert validity + publishes daysToExpiry metric via MWS |

### Stack Lifecycle Test
1. POST /stack — create with issue_id, instance_type, volume_size
2. Poll until status=UP (10min timeout)
3. POST /stack — verify duplicate fails (500)
4. GET /stack — verify visible in list
5. POST /stack/{id} — modify splunk_permissions
6. DELETE /stack/{id} — cleanup

### Environment Variables Required
APP_DOMAIN, SAAM_ROLE, SAAM_NO_PERMISSION_ROLE, SAAM_REGION, SAAM_ENDPOINT, CERTZERO_METRICS, MWS_ENDPOINT, STAGE, AWS_REGION

---

## Production Infrastructure (Live — Account 800766368269, us-west-2)

| Resource | Count/Details |
|----------|--------------|
| API Gateway | 1 REST API "MidwayAPI" (EDGE, dual auth: Midway + IAM SigV4, access logging enabled) |
| Lambda Functions | **39** (python3.10/3.11/3.12 + nodejs18.x/22.x, no reserved concurrency) |
| DynamoDB Tables | **7** (5 app tables + 2 CODETEST tables, all PAY_PER_REQUEST, KMS encrypted) |
| SQS Queues | **4** (AppRestoreQueue 14d, PcapSQSQueue 4d + DLQ maxReceive=3, CloudFormationWatcherDLQ 14d) |
| SNS Topics | 1 (CloudFormationMonitorTopic, 1 subscription) |
| Step Functions | 2 STANDARD (StackCleanup legacy 2022, StackCleanupWorkflow active 2025) |
| S3 Buckets | **85** (56 per-instance + 10 infra + 4 frontend + 2 telemetry + 8 platform + 5 other) |
| CloudFront | 1 distribution (d9tq0uswpad92.cloudfront.net → S3 frontend bucket) |
| OpenSearch | 1 domain (OpenSearch 1.3, r6g.large.search × 1, 64 GB gp3, update available) |
| EventBridge Rules | **20** (11 scheduled + 9 event-pattern) |
| CloudWatch Alarms | **33** (28 OK, 5 INSUFFICIENT_DATA) |
| CloudWatch Dashboards | 4 (Kamerad-prod, Summary, Alarms, CODETEST) |
| Log Groups | **150+** (~110 GB stored, almost all with NO retention policy) |
| RUM | 1 app monitor (Kamerad-prod, created 2022-08-02) |
| Synthetics Canaries | None |
| VPC | 1 (private subnets, ALB in public) |
| ALB | 1 (path-based routing to instances) |
| KMS Keys | 2+ (Application key, BARS key) |
| SES | Email templates (stack_created, stack_expiring, stack_expired) |
| Lambda Layers | 1 (FrontendDeploymentAwsCliLayer v948) |

### EventBridge Schedules (Prod)
| Rule | Schedule | Target |
|------|----------|--------|
| Reaper | rate(1 minute) | Reaper Lambda |
| PermissionSync | rate(5 minutes) | PermissionSync Lambda |
| SplunkLicenseCheck | rate(15 minutes) | SplunkLicenseCheck Lambda |
| ResourceLookup (×5) | rate(6 hours) | ResourceLookup Lambda (different configs) |
| CustomerGroupMapper | rate(6 hours) | CustomerGroupMapper Lambda |
| InstanceUpdater | cron (daily) | InstanceUpdater Lambda |
| InstanceRebooter | cron (weekly) | InstanceRebooter Lambda |
| + 9 event-pattern rules | Event-driven | AEP/SSM, GatedGarden audit, PCAP→SQS |

### DynamoDB Tables (Prod — Verified)
| Table | Items | Size | Streams | GSIs |
|-------|-------|------|---------|------|
| stack-tracking-prod | 2,790 | 1.2 MB | Yes | 3 (by_issue_id, by_requester, by_status) |
| stack-permissions-prod | 2,790 | 2.5 MB | Yes | — |
| stack-audit-prod | 16,455 | 25.9 MB | No | — |
| stack-roles-prod | 8 | 2.9 KB | Yes | — |
| metrics-customer-mapping-prod | 4 | 1.6 KB | No | — |
| CODETEST_TestRunData | 145,873 | 115.4 MB | No | 3 |
| CODETEST_TestCaseData | 0 | — | No | 1 |

### Operational Risks Identified
1. **No log retention** — 150+ log groups with infinite retention (~110 GB, growing unbounded)
2. **OpenSearch update available** — running 1.3, newer version pending
3. **5 alarms in INSUFFICIENT_DATA** — DLQ/SQS scaling alarms not receiving data
4. **No Synthetics canaries** — no external endpoint monitoring
5. **RUM monitor age** — created 2022, may need validation/refresh

---

## Production Stats Deep Dive

### Storage Scale (~1.6 PB)
- **Per-instance buckets (56 active)**: 108.5M objects, ~967 TB (avg ~17 TB/instance)
- **App archive bucket**: 508M objects, ~700 TB
- Each managed instance gets its own isolated S3 bucket with cross-account write access

### Lambda Activity (210K invocations/month)
| Function | Monthly Invocations | Role |
|----------|-------------------|------|
| PermissionSync | 8,640 | Continuous permission synchronization |
| SplunkLicenseCheck | 2,880 | License compliance monitoring |
| CloudFormationWatcher | 2,796 | Stack event monitoring |
| ResourceLookup | 840 | Resource discovery |
| DDBToOpenSearch | 292 | Search index sync |
| CustomerGroupMapper | 120 | Customer group management |
| Mailer | 113 | Notification emails |
| ReaperWorkflow | 56 | Expired instance cleanup |
| InstanceUpdater | 30 | Rolling updates |
| Launcher | 25 | New instance provisioning |

### DynamoDB (Verified from Prod)
| Table | Items | Size | Purpose |
|-------|-------|------|---------|
| stack-tracking-prod | 2,790 | 1.2 MB | Instance state tracking (3 GSIs, streams enabled) |
| stack-permissions-prod | 2,790 | 2.5 MB | Instance permissions (streams enabled) |
| stack-audit-prod | 16,455 | 25.9 MB | Audit trail |
| stack-roles-prod | 8 | 2.9 KB | Role definitions (streams enabled) |
| metrics-customer-mapping-prod | 4 | 1.6 KB | Customer metrics mapping |
| CODETEST_TestRunData | 145,873 | 115.4 MB | Test run data (3 GSIs) |
| CODETEST_TestCaseData | 0 | — | Test case data (1 GSI) |

---

## Package Dependency Graph

```
AWSSECKameradCDK (pipeline orchestrator)
├── deploys → AWSSECKameradLambda (backend API + event handlers)
├── deploys → AWSSECKameradFrontend (React UI)
├── deploys → AWSSEC_Kamerad (per-instance CF template)
├── deploys → AWSSEC_IR_Verdun_Vaux (Docker image)
│   ├── includes → AWSSEC_IR_Verdun_Props (props.conf generator)
│   └── includes → AWSSEC_Gericht (Splunk dashboards + lookups)
├── runs → AWSSECKameradTests (Hydra acceptance/canary)
└── separate pipeline → AWSSECKameradAccountsCDK (account vending)
```

---

## Key Technologies

| Layer | Technology |
|-------|-----------|
| IaC | AWS CDK (TypeScript) |
| Backend | Python 3, FastAPI, Mangum, PynamoDB |
| Frontend | React 18, TypeScript, Vite, Cloudscape |
| Auth | Midway (Amazon SSO), BRASS/Bindle (authorization) |
| Data | DynamoDB, OpenSearch (SigV4) |
| Container | Docker (Splunk 9.2.1 on Amazon Linux) |
| Security APIs | Sauron V3, Polymer, BRASS |
| Monitoring | CloudWatch (Embedded Metrics, Alarms, RUM), cdk-monitoring-constructs |
| Testing | Pytest, Hydra Test Platform, SAAM, CertZero |
| Build | Brazil monorepo, BATS pipeline |
| Caching | cachetools (TTLCache, LRUCache) |

---

## Why Kamerad is Interesting (Talking Points)

1. **Petabyte-scale data management** — 1.6 PB across 617M objects, fully automated lifecycle
2. **2,787 managed instances** — each with isolated storage, permissions, and CloudFormation stack
3. **Fully serverless control plane** — Lambda + DDB + Step Functions, zero EC2 for the service itself
4. **4 years of continuous operation** — battle-tested since June 2022
5. **Security-critical** — powers AWS Security Incident Response investigations
6. **Full-stack ownership** — React UI → FastAPI backend → Docker image → Splunk dashboards → CDK infrastructure
7. **Event-driven automation** — Reaper, Launcher, Updater, PermissionSync handle lifecycle without human intervention
8. **Rich IR tooling** — 23 Splunk dashboards with MITRE ATT&CK mappings, Tor exit node detection, AWS IP enrichment
9. **Multi-partition deployment** — Commercial, GovCloud, China, EUSC with partition-aware auth backends
10. **Cross-service integration** — Sauron (investigations), Polymer (group membership), BRASS (authorization), Dogfish (IP intel)

---

## Documentation & Resources

| Resource | Location |
|----------|----------|
| Main README | `src/AWSSECKameradCDK/README.md` |
| Developer Handbook | `src/AWSSECKameradCDK/DEVELOPER_HANDBOOK.md` |
| Operations Runbook | `src/AWSSECKameradCDK/OPERATIONS_RUNBOOK.md` |
| Lambda Dev Guide | `src/AWSSECKameradLambda/DEVELOPMENT.md` |
| Gericht (Splunk) README | `src/AWSSEC_Gericht/README.md` |
| Wiki | `w.amazon.com/bin/view/AWS_IT_Security/Operational_Research/services/Kamerad/Dev` |
| Bindle | `bindles.amazon.com/software_app/AWSSEC_Kamerad` |
| Pipeline | `pipelines.amazon.com` → AWSSECKamerad |
| Accounts Pipeline | `pipelines.amazon.com` → AWSSECKameradAccounts (ID: 4457276) |
| Domain | `kameradv2-*.cse.security.aws.dev` |
| Version Set | `AWSSECKamerad/live` |
| Prod Account | 800766368269 (us-west-2) |
| Pipeline Account | 344599881584 |
| Accounts Pipeline Account | 677899312053 |
