# AWSSECKamerad - Architectural Overview

## 1. Project Summary

**Kamerad** is an AWS Security Incident Response tool that provides **managed Splunk instances** for security investigations. It allows IR teams to launch, manage, and tear down Splunk environments on-demand, with pre-configured dashboards, lookup tables, and log ingestion for AWS security data (CloudTrail, VPC Flow Logs, S3 access logs, etc.).

**Domain**: `kameradv2-*.cse.security.aws.dev`

## 2. Architecture Pattern

**Monorepo (Brazil workspace)** with an **event-driven serverless** architecture:
- CDK-managed infrastructure (pipelines, stacks)
- Lambda backend (Python/FastAPI via Mangum)
- React frontend (TypeScript/Vite)
- Containerized Splunk instances (Docker/ECS)
- DynamoDB + OpenSearch for state/search
- CloudFormation stacks per Kamerad instance

**Version Set**: `AWSSECKamerad/live`  
**Pipeline**: `AWSSECKamerad` (pipelines.amazon.com)  
**Build System**: Brazil (internal Amazon build tool)

## 3. Packages (9 total)

### 3.1 AWSSECKameradCDK
| Field | Value |
|-------|-------|
| Path | `src/AWSSECKameradCDK/` |
| Language | TypeScript |
| Build System | CDKBuild 4.x / NpmPrettyMuch |
| Purpose | **Main pipeline & infrastructure orchestration** |
| Entry Point | `lib/app.ts` |
| Key Stacks | service, frontend, infrastructure, monitoring, hydra, pcap, updater, govcloud, email-template |
| Dependencies | ChronicleInstaller, CloudFrontSignerConstructs, SinglePassEC2CloudFormationScript, aws-cdk-lib, cdk-monitoring-constructs, @amzn/pipelines, @amzn/hydra |

### 3.2 AWSSECKameradLambda
| Field | Value |
|-------|-------|
| Path | `src/AWSSECKameradLambda/` |
| Language | Python 3 (BrazilPython) |
| Build System | brazilpython |
| Purpose | **Backend API & event handlers** |
| Entry Point | FastAPI app via Mangum (Lambda adapter) at `src/kamerad/handlers/midway.py` |
| Key Modules | controllers (stack, role, stackadmin, metrics, rum, sigv4), handlers (emailer, reaper, launcher, cfwatcher, ddb_to_opensearch, splunk_license_check, permission_sync, instance_update, customer_group_mapper, redfort_to_iam, batch_operations, telemetry), workflows (stack, role, reaper, audit, permission, lookups), models (stack, role, audit, permissions, crud), lib (authorization via BRASS, middleware, opensearch, pagination) |
| Dependencies | Boto3, FastAPI, Mangum, PynamoDB, opensearch-py, aws-lambda-powertools, aws-encryption-sdk, SauronPythonClient, PolymerServicePythonClient, BrassServicePythonClient, PythonMidwayInterceptor, cachetools |

### 3.3 AWSSECKameradFrontend
| Field | Value |
|-------|-------|
| Path | `src/AWSSECKameradFrontend/` |
| Language | TypeScript/React |
| Build System | NpmPrettyMuch / Vite |
| Purpose | **Web UI for managing Kamerad stacks** |
| Entry Point | `src/index.tsx` |
| Key Pages | stacks (create, index, detail), stackadmin, roles, metrics |
| Dependencies | @amzn/awsui-components-react (Cloudscape), react-router-dom, react-query, @amzn/sentry-fetch, aws-rum-web, i18next |

### 3.4 AWSSECKameradAccountsCDK
| Field | Value |
|-------|-------|
| Path | `src/AWSSECKameradAccountsCDK/` |
| Language | TypeScript |
| Build System | CDKBuild 4.x |
| Purpose | **AWS account provisioning/management** for Kamerad service accounts |
| Entry Point | `lib/app.ts` |
| Key Stacks | account |
| Dependencies | @amzn/cdk-isengard, @amzn/pipelines, @amzn/rip-helper, aws-cdk-lib |

### 3.5 AWSSEC_Kamerad
| Field | Value |
|-------|-------|
| Path | `src/AWSSEC_Kamerad/` |
| Language | TypeScript |
| Build System | CDKBuild 4.x |
| Purpose | **Per-instance CloudFormation stack definition** (each Kamerad Splunk instance is a CF stack) |
| Entry Point | `lib/app.ts` |
| Key Stacks | instance (26KB - the main EC2/container instance definition) |
| Dependencies | aws-cdk-lib, constructs |

### 3.6 AWSSEC_IR_Verdun_Vaux
| Field | Value |
|-------|-------|
| Path | `src/AWSSEC_IR_Verdun_Vaux/` |
| Language | Dockerfile / Shell |
| Build System | docker-file-build-and-copy-src |
| Purpose | **Splunk container image build** |
| Entry Point | `configuration/Dockerfile.template`, `configuration/entrypoint.sh` |
| Contents | Splunk 9.2.1 RPM, AWS add-on, ML toolkit, CIM, data science app, lookup editor, whois, custom Kamerad apps |
| Dependencies | **AWSSEC_IR_Verdun_Props** (props.conf), **AWSSEC_Gericht** (Splunk app) |

### 3.7 AWSSEC_IR_Verdun_Props
| Field | Value |
|-------|-------|
| Path | `src/AWSSEC_IR_Verdun_Props/` |
| Language | Python |
| Build System | custom-build (QuarryConfig) |
| Purpose | **Generates Splunk props.conf** (log parsing configuration) |
| Entry Point | `src/generate_props.py` |
| Dependencies | BrazilPath, QuarryConfig, Python |

### 3.8 AWSSEC_Gericht
| Field | Value |
|-------|-------|
| Path | `src/AWSSEC_Gericht/` |
| Language | Python / Splunk conf files |
| Build System | gericht-build (custom BrazilPython) |
| Purpose | **Splunk App** - dashboards, macros, lookup tables for IR investigations |
| Contents | Dashboards (CloudTrail, VPC Flow, Yarn, Eithne, ECSI), lookup tables (AWS IP ranges, Dogfish, Tor exit nodes, ASN, top domains, Windows event IDs, ATT&CK mappings), macros (amazon-ip-space, non-routable, tor-exit-node, etc.), data models (cloudtrail, s3_access_logs, vpc_flow_logs) |
| Runtime Deps | Python-Markdown |

### 3.9 AWSSECKameradTests
| Field | Value |
|-------|-------|
| Path | `src/AWSSECKameradTests/` |
| Language | Python 3 (BrazilPython) |
| Build System | brazilpython |
| Purpose | **Hydra acceptance tests & canaries** |
| Tests | API reachability, authentication (auth/unauth), authorization, stack operations, certificate checks (CertZero metrics) |
| Dependencies | HydraTestPlatformPythonPytestLib, Pytest, Boto3, RequestsBetterSSL, BenderLibMWS |

## 4. Package Relationships

```
AWSSECKameradCDK (pipeline orchestrator)
├── deploys → AWSSECKameradLambda (backend)
├── deploys → AWSSECKameradFrontend (UI)
├── deploys → AWSSEC_Kamerad (instance stack)
├── deploys → AWSSEC_IR_Verdun_Vaux (container image)
│   ├── includes → AWSSEC_IR_Verdun_Props (props.conf)
│   └── includes → AWSSEC_Gericht (Splunk app)
├── runs → AWSSECKameradTests (acceptance/canary)
└── separate pipeline → AWSSECKameradAccountsCDK (account mgmt)
```

**Data flow**:
1. User → Frontend (React) → API Gateway → Lambda (FastAPI/Midway auth)
2. Lambda → DynamoDB (state), OpenSearch (search), CloudFormation (stack CRUD)
3. CloudFormation → EC2/ECS with Splunk container (Verdun_Vaux image)
4. Splunk container loads Gericht app + Props config
5. Event handlers: DDB streams → OpenSearch sync, CloudFormation events → cfwatcher, scheduled → reaper (cleanup), launcher, permission_sync

## 5. Infrastructure (CDK Stacks)

From `AWSSECKameradCDK/lib/stacks/`:
- **service.ts** (55KB) - Main service: Lambda functions, API Gateway, DynamoDB, OpenSearch, SQS, event rules
- **infrastructure.ts** (32KB) - VPC, networking, security groups, shared infra
- **frontend.ts** (14KB) - CloudFront, S3, Midway auth for static site
- **monitoring.ts** (17KB) - CloudWatch dashboards, alarms, SIM ticket integration
- **hydra.ts** - Test execution configuration
- **pcap.ts** - Packet capture infrastructure
- **updater.ts** - Auto-update mechanism for Splunk instances
- **govcloud.ts** - GovCloud-specific configuration
- **email-template.ts** - SES email templates

## 6. CI/CD

- **Pipeline**: `AWSSECKamerad` on pipelines.amazon.com
- **Accounts Pipeline**: `AWSSECKameradAccounts` (separate)
- **Build**: Brazil workspace with `brazil-build` / `brazil-recursive-cmd`
- **Testing**: Hydra (acceptance + canary via AWSSECKameradTests)
- **Dev Deploy**: `./bb-dev.sh` wrapper in AWSSECKameradCDK for personal stacks (account 606632672945)
- **Platform**: AL2_x86_64

## 7. Key Technologies

| Layer | Technology |
|-------|-----------|
| IaC | AWS CDK (TypeScript) |
| Backend | Python 3, FastAPI, Mangum (Lambda adapter) |
| Frontend | React 18, TypeScript, Vite, Cloudscape (AWS UI) |
| Auth | Midway (Amazon SSO), BRASS (authorization) |
| Data | DynamoDB (PynamoDB ORM), OpenSearch |
| Container | Docker (Splunk 9.2.1 on AL2) |
| Security APIs | Sauron V3, Polymer |
| Monitoring | CloudWatch, aws-embedded-metrics, RUM |
| Testing | Pytest, Hydra |

## 8. Design Docs & READMEs

| File | Location |
|------|----------|
| Main README | `src/AWSSECKameradCDK/README.md` (comprehensive) |
| Dev Guide | `src/AWSSECKameradLambda/DEVELOPMENT.md` |
| Dev Handbook | `src/AWSSECKameradCDK/DEVELOPER_HANDBOOK.md` |
| Ops Runbook | `src/AWSSECKameradCDK/OPERATIONS_RUNBOOK.md` |
| Gericht README | `src/AWSSEC_Gericht/README.md` (detailed Splunk usage) |
| Wiki | `w.amazon.com/bin/view/AWS_IT_Security/Operational_Research/services/Kamerad/Dev` |
| Bindle | `bindles.amazon.com/software_app/AWSSEC_Kamerad` |
