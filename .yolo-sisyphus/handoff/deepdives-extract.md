# Deep Dives Structured Extraction

> Generated: 2026-05-15 | Source: gruinard-deep-dive, kamerad-deep-dive, transduction-deepdive, baseball-cards

---

## 1. Person & Role

| Field | Value |
|-------|-------|
| Name | Serge Deugoue (sdeugoue) |
| Role | Software Dev Engineer I, L4 |
| Manager | pid@ |
| Team | AWS IT Security - OpRes (aws-opres-cdg) |
| Tenure | Over 1 year at Amazon |
| On-call rotation | ASSETS |

---

## 2. Services Owned/Contributed To

### 2.1 Gruinard
- **Purpose**: Malware sample storage, automated analysis, and sandbox platform for AWS Security engineers
- **Domain**: gruinard.security.aws.dev (UI), api.gruinard.security.aws.dev (API)
- **Account (Prod)**: 729044788820
- **Region**: us-west-2
- **Pipeline**: AWS-Gruinard (ID 4872758)
- **Version Set**: AWS-Gruinard/development
- **Languages**: Python, TypeScript, YARA
- **Packages**: AWS_Gruinard, AWS_GruinardCDK, AWS_Gruinard_Frontend, AWS_Gruinard_Client, AWS_GruinardTests, AWS_Gruinard_SandboxCDK, CorpSec-Yara, SdeugoueGruinardKnowledge
- **CDK Stacks (9)**: AuthStack, ServiceStack, AnalysisStack, SandboxStack, DataSourceStack, FrontendStack, CrossAccountStack, GlobalDNSStack, PipelineStack
- **Sandbox Account**: 654654490371
- **Dashboard**: AWSGruinard-Summary
- **CTI**: AWS/IT Security - OpRes/Gruinard

### 2.2 Kamerad
- **Purpose**: AWS Security Incident Response platform providing on-demand managed Splunk instances for security investigations
- **Domain**: kameradv2-*.cse.security.aws.dev
- **Account (Prod)**: 800766368269
- **Pipeline Account**: 344599881584
- **Accounts Pipeline Account**: 677899312053
- **Region (Prod)**: us-west-2
- **Pipeline**: AWSSECKamerad
- **Accounts Pipeline**: AWSSECKameradAccounts (ID 4457276)
- **Version Set**: AWSSECKamerad/live (AL2_X86_64)
- **Languages**: Python (FastAPI), TypeScript (CDK), React
- **Packages**: AWSSECKameradCDK, AWSSECKameradLambda, AWSSECKameradFrontend, AWSSEC_Kamerad, AWSSEC_IR_Verdun_Vaux, AWSSEC_IR_Verdun_Props, AWSSEC_Gericht, AWSSECKameradTests, AWSSECKameradAccountsCDK
- **CDK Stacks (7-9 per stage)**: InfrastructureStack, ServiceStack, FrontendStack, EmailTemplateStack, HydraStack, MonitoringStack, UpdaterStack, PcapStack, GovCloudStack
- **Ownership**: Primary: jamclell | Financial: aureliew | Group: aws-opres
- **CTI**: AWS / IT Security - OpRes / Kamerad

### 2.3 Transduction
- **Purpose**: Security automation platform for AWS Corporate Security (CorpSec) — automates triage, enrichment, classification, and response to security incidents in Sauron
- **Account (Prod)**: 140023396519
- **Region**: us-east-1
- **Pipeline**: TransductionWorkflows (ID 7445655)
- **Languages**: Python 3.10/3.11 (business logic), TypeScript (CDK), Java 17 + Node.js 20/22 (Brass)
- **Packages**: TransductionLambda, TransductionWorkflowsCDK, TransductionTests, SauronLlmAttributesConfiguration
- **API**: prod-transduction-api (REST API Gateway)


---

## 3. Architecture Descriptions

### 3.1 Gruinard Architecture
- **Pattern**: Event-driven serverless with S3 upload → SNS → SQS → Lambda ingest pipeline
- **Analysis**: Multi-engine fan-out (VirusTotal, VMRay, AssemblyLine4, Unpacker, ByteBox) via per-analyzer SQS queues
- **Search**: DynamoDB Streams → 4 indexing Lambdas → OpenSearch
- **Sandbox**: Cross-account CloudFormation stacks with EventBridge lifecycle management
- **Frontend**: CloudFront → S3 React (Vite + CloudScape/Polaris)
- **Auth**: IAM SigV4 + Cognito JWT + Midway + BRASS/Bindle (4-layer)
- **Deployment**: Self-mutating CDK Pipeline: Source → Synth → SelfMutate → GlobalDNS → Beta → Gamma → Prod
- **Strategy**: Canary 10%/5min (CodeDeploy Lambda), auto-rollback if <95% success

### 3.2 Kamerad Architecture
- **Pattern**: Event-driven serverless monorepo managing containerized Splunk instances via CloudFormation
- **Data Flow**: React Frontend → CloudFront → API Gateway → Lambda (FastAPI/Midway) → DynamoDB/OpenSearch/CloudFormation
- **Per-Instance**: AutoScalingGroup (desired=1) with Docker (Splunk 9.2.1), Nginx reverse proxy, CloudWatch Agent, Chronicle Agent, S3 sync cron (1min)
- **Networking**: Private subnets, ALB path-based routing (/{StackId}*), no public IP
- **Auth**: Midway (SSO) + BRASS/Bindle (3-tier: user < power < admin)
- **Deployment**: beta-all (parallel) → prod → prod-china → prod-govcloud → beta-eusc → prod-eusc
- **Bake Time**: 10 min CloudWatch alarm check per stage

### 3.3 Transduction Architecture
- **Pattern**: Multi-tenant event-driven platform with Celery workers on ECS Fargate
- **Ingestion**: SNS Topics (148) → EventBridge IngestionBus (156 rules) → Per-Tenant Lambda Pipeline → SQS Broker Queues (530+)
- **Processing**: ECS Fargate Cluster (73 services), Celery workers consuming from SQS fair queues
- **State**: DynamoDB (103 tables), Redis/ElastiCache (4× r5.4xlarge + 1 serverless)
- **Per-Tenant Lambda Pipeline**: event-router → workflow-launcher → execution-stream-dispatcher → result-handler → scan-queue-docker → replay-docker (6 per tenant)
- **API**: API Gateway REST → FastAPI + Mangum containerized Lambda → ElastiCache/DynamoDB
- **V1→V2 Evolution**: Step Functions + Lambda → Celery workers on ECS Fargate

---

## 4. Production Scale

### 4.1 Gruinard
| Resource | Count/Size |
|----------|-----------|
| Lambda Functions | 40 handlers |
| DynamoDB Tables | 5 (~400 GB total) |
| S3 Buckets | 26 |
| SQS Queues | 20 |
| API Endpoints | 18 |
| Weekly Invocations | ~62,000+ |

### 4.2 Kamerad
| Resource | Count/Size |
|----------|-----------|
| Total S3 Storage | ~1.6 Petabytes |
| Total S3 Objects | 617 million |
| S3 Buckets | 85 |
| Managed Instances | 2,790 |
| Lambda Functions | 39 |
| EventBridge Rules | 20 |
| DynamoDB Tables | 7 (168,130 items) |
| CloudWatch Alarms | 33 |
| Log Groups | 150+ (~110 GB) |
| Service Age | 4 years (since June 2022) |

### 4.3 Transduction
| Resource | Count/Size |
|----------|-----------|
| Lambda Functions | ~230 |
| ECS Services | 73 (1 cluster, all Fargate) |
| DynamoDB Tables | 103 |
| SQS Queues | ~530+ |
| SNS Topics | 148 |
| S3 Buckets | ~110+ |
| VPCs | 29 |
| Secrets | ~325 |
| KMS Aliases | ~328 |
| EventBridge Rules | 156 |
| Tenants | 25 |
| Workflows | 95+ (120 total) |


---

## 5. Partitions, Accounts & Regions

### 5.1 Gruinard
| Partition | Account | Region |
|-----------|---------|--------|
| Commercial (Prod) | 729044788820 | us-west-2 |
| Sandbox Account | 654654490371 | us-west-2 |
| OAM Gamma | 071635261348 | — |

### 5.2 Kamerad
| Stage | Account | Region | Auth Backend | Partition |
|-------|---------|--------|--------------|-----------|
| beta | 606632672945 | us-east-1 | BINDLES | Commercial |
| prod | 800766368269 | us-west-2 | BINDLES | Commercial |
| beta-china | 490902625347 | cn-north-1 | BINDLES | China |
| prod-china | 212320267879 | cn-north-1 | BRASS_ONLY | China |
| beta-govcloud | 134872950414 | us-gov-west-1 | DYNAMODB | GovCloud |
| prod-govcloud | 225390308932 | us-gov-west-1 | DYNAMODB | GovCloud |
| beta-eusc | 288045296244 | eusc-de-east-1 | BINDLES | EUSC |
| prod-eusc | 304035489516 | eusc-de-east-1 | BINDLES | EUSC |
| Pipeline | 344599881584 | — | — | Commercial |
| Accounts Pipeline | 677899312053 | — | — | Commercial |

**Future (scaffolded):** ISO (us-iso-east-1), ISO-B (us-isob-east-1)

**Onboarded Instance Regions:** us-east-1, us-west-1, us-west-2, us-gov-west-1, cn-north-1, us-iso-east-1, us-isob-east-1, eusc-de-east-1

### 5.3 Transduction
| Partition | Account | Region |
|-----------|---------|--------|
| Commercial (Prod) | 140023396519 | us-east-1 |
| AWS_CN (China) | — | cn-north-1 |
| AWS_EUSC (EU Sovereign) | — | eusc-de-east-1 |

---

## 6. Team Names & Ownership

| Team/Group | Context |
|-----------|---------|
| AWS IT Security - OpRes (aws-opres-cdg) | Primary team |
| aws-opres | Bindle/ownership group |
| aws-security-kamerad | POSIX group for Kamerad access |
| aws-secops-cloudsec | LDAP group for CloudSec |
| OpRes EMEA | Sub-team within OpRes |
| CloudSec | Largest Transduction tenant (38 ECS tasks) |
| CorpSec | Transduction tenant (73 tasks — highest) |
| CloudOps Response Engineering | Transduction tenant (29 tasks) |
| SMGS Escalations | Transduction tenant |
| CIRT | Transduction tenant |
| AWS InfraSec | Transduction tenant |

### Transduction Active Tenants (25)
appsec-vof, assets-opres, aws-infrasec, aws-security-embargo, cirt, cloudops-resp-eng, cloudops-sec-sup, cloudsec, cloudsec-china, cloudsec-genai-abuse, corpsec, corpsec-detection-ops, epoxy, err, leip, ord, outreach, sdo-ops, secops-risk-aws, secops-risk-corp, secops-risk-private, security-messaging, smgs-escalations, us-adc-incident, vapt


---

## 7. Tools, Services & Acronyms

### 7.1 Internal Amazon Services/Tools
| Name | Purpose |
|------|---------|
| Sauron (V3) | Security ticketing system (central incident record) |
| BRASS | Authorization service (Bindle Lock unlock permission) |
| Bindle | Ownership and permissions management |
| Midway | Amazon corporate SSO authentication |
| Polymer | Group membership checks + Dogfish IP data |
| Epoxy/Tickety | External ticketing system integration |
| CloudHound | Cloud resource discovery and log analysis |
| Quarry/Basin | SecOps data lake / Splunk data pipeline |
| MAPS | Prioritization system |
| Mirador | Monitoring service |
| ADMS/SDMS | Account data management services |
| Apollo | Configuration management |
| Hydra | Integration/canary testing platform |
| SIM | Ticketing and alarming |
| ByteBox | Secure file storage |
| BRASS | Authorization (Coral RPC, SigV4) |
| Cognito | User pool + identity federation |
| OAM/ORDMetrics | Cross-account observability / metrics platform |
| ATM | Automated Threat Metrics sync |
| CleanSweep | External malware feed |
| Agamotto | Authorized Gruinard API consumer |
| Phantom | Authorized Gruinard API consumer |
| Polaris/CloudScape | UI component library |
| SAAM | Service Account Authentication Manager |
| Redfort | Certificate management (non-commercial partitions) |
| Isengard | AWS account vending |
| BATS | Build and test system |
| Brazil | Build system (monorepo) |
| Dogfish | IP intelligence data |
| Chronicle | Security telemetry agent |
| SecureTrace | Vulnerability source analysis |
| XMOG | Automated code modification engine (produces CRs) |
| PushPin | IOC upload system |
| Strands | AI agent framework (used by Mitra, IR Agent, Reprobot) |
| Bedrock | Amazon LLM inference service (Claude models) |
| Maxis | Alternative LLM API (fallback for Bedrock) |
| CORGI | Configuration framework |
| Gordian Knot | Security scan for deployments |
| CertZero | TLS certificate monitoring |
| MWS | Metrics Web Service |

### 7.2 External Services
| Name | Purpose |
|------|---------|
| VirusTotal | Malware hash lookup + analysis |
| VMRay | Dynamic malware analysis (sandboxing) |
| CrowdStrike Falcon | EDR (Endpoint Detection & Response) |
| DomainTools | Domain intelligence |
| Splunk 9.2.1 | Log analysis platform (containerized in Kamerad) |

### 7.3 Acronyms
| Acronym | Meaning |
|---------|---------|
| ESC/EUSC | European Sovereign Cloud |
| IR | Incident Response |
| DQE | Dynamic Question Engine |
| LLM | Large Language Model |
| IOC | Indicator of Compromise |
| CVE | Common Vulnerabilities and Exposures |
| VAPT | Vulnerability Assessment and Penetration Testing |
| STAR | Severity/Threat Assessment Rating |
| ARIMA | Risk scoring model (Autoregressive Integrated Moving Average-inspired) |
| LOE | Level of Effort |
| OHS | Operational Health Score |
| NIS2 | Network and Information Security Directive 2 (EU) |
| FedRAMP | Federal Risk and Authorization Management Program |
| CTA | Call to Action (Sauron field) |
| TPM | Tokens Per Minute |
| RPM | Requests Per Minute |
| TPS | Transactions Per Second |
| EMF | Embedded Metric Format (CloudWatch) |
| OAM | Observability Access Manager |
| ALB | Application Load Balancer |
| DLQ | Dead Letter Queue |
| CFN | CloudFormation |
| AL4 | Assembly Line 4 (malware analysis) |
| WBR | Weekly Business Review |
| MITRE ATT&CK | Threat framework |
| C2 | Command and Control |
| ARF | Abuse Reporting Format |
| OIDC | OpenID Connect |
| MRO | Method Resolution Order (Python) |
| ASEM | Application Security Engagement Management |


---

## 8. Service Dependencies

### 8.1 Gruinard Dependencies
```
Gruinard → VirusTotal (malware lookup)
Gruinard → VMRay (dynamic analysis)
Gruinard → AssemblyLine4/ByteBox (static analysis + secure storage)
Gruinard → BRASS/Bindle (authorization)
Gruinard → Midway/Cognito (authentication)
Gruinard → OpenSearch 1.3 (search)
Gruinard → OAM/ORDMetrics (cross-account observability)
Gruinard → CleanSweep (malware feed ingestion)
Gruinard → Hydra (testing)
Gruinard → SIM (ticketing)
Agamotto → Gruinard (API consumer)
Phantom → Gruinard (API consumer)
CleanSweep → Gruinard (SNS → ingest)
```

### 8.2 Kamerad Dependencies
```
Kamerad → Sauron V3 (link stacks to investigations)
Kamerad → Polymer (group membership + Dogfish IP data)
Kamerad → BRASS (authorization, Coral RPC)
Kamerad → CloudFormation (instance lifecycle)
Kamerad → ECR (container images)
Kamerad → OpenSearch 1.3 (search index)
Kamerad → SES (email notifications)
Kamerad → SSM (instance commands)
Kamerad → Secrets Manager (passwords, OIDC)
Kamerad → Quarry/Basin (data pipeline for log sources)
Kamerad → Chronicle (security telemetry)
Kamerad → Dogfish (IP intelligence via Polymer)
Kamerad → Redfort (certificates, non-commercial)
Kamerad → Midway (SSO authentication)
Kamerad → CloudWatch RUM (real user monitoring)
```

### 8.3 Transduction Dependencies
```
Transduction → Sauron (security tickets — primary data source)
Transduction → Bedrock/Claude (LLM inference)
Transduction → Maxis (LLM fallback)
Transduction → Polymer (service metadata)
Transduction → Epoxy/Tickety (ticketing)
Transduction → CloudHound (cloud resources)
Transduction → Quarry/Basin (data lake)
Transduction → MAPS (prioritization)
Transduction → Mirador (monitoring)
Transduction → ADMS/SDMS (account data)
Transduction → BRASS (onboarding)
Transduction → Apollo (configuration)
Transduction → SecureTrace (vulnerability analysis)
Transduction → XMOG (code modification)
Transduction → CrowdStrike Falcon (EDR)
Transduction → VirusTotal (threat intel)
Transduction → DomainTools (domain intel)
Transduction → Slack (notifications)
Transduction → SageMaker (ML models)
Transduction → Bedrock Knowledge Base (RAG for runbooks)
```

---

## 9. Workflow Families (Transduction — 120 workflows)

| # | Family | Workflows | Key Purpose |
|---|--------|-----------|-------------|
| 1 | Clew (+ Mitra + LLM Summary + Q&A) | 13 | Automated investigation: questions → answers → judge → triage |
| 2 | Reprobot | 4 | Automated vulnerability reproduction in sandbox |
| 3 | Akatsuki | 1 | Multi-agent sequential risk analysis |
| 4 | IR Agent | 1 | Autonomous investigation task execution |
| 5 | Taskification | 8 | AI task creation, prioritization, closure |
| 6 | Tournesol & Fix Validation | 7 | Automated code fix generation and tracking |
| 7 | Sortify | 4 | Priority scoring (LOE + OHS + ARIMA) |
| 8 | Security Threat Response | 8 | Phishing, hostile accounts, IOCs, fraud |
| 9 | Vulnerability Management | 7 | CVE enrichment, STAR classification, VAPT |
| 10 | Compliance & Governance | 6 | FedRAMP, NIS2, AppSec, bug bounty |
| 11 | Triage & Routing | 10 | Auto-routing to correct team |
| 12 | Ticket Lifecycle & Sync | 8 | Bidirectional ticket synchronization |
| 13 | Enrichment & Context | 10 | Auto-enrich from 10+ services |
| 14 | Notifications & Reporting | 8 | Slack, daily digests, reports |
| — | Embargo Management | 5 | Deadline alerts and compliance |
| — | MAPS & Prioritization | 7 | MAPS linking and scoring |
| — | Specialized/Team-Specific | 15+ | Team-specific automations |


---

## 10. Key Technical Decisions & Patterns

### 10.1 Gruinard
| Decision | Pattern |
|----------|---------|
| Content-addressable storage | SHA256-keyed S3 + DynamoDB (deduplication built-in) |
| Custom fan-out/fan-in | DynamoDB-based orchestration with atomic counter updates (no Step Functions) |
| EMF metrics | Zero-cost metric emission via structured CloudWatch logs |
| OAM cross-account observability | Native CloudWatch metric sharing without custom pipelines |
| Squid proxy for sandbox internet | Per-sandbox proxy with full DNS + HTTP audit logging (10yr retention) |
| Three-tier sample source cascade | Local → VirusTotal → AssemblyLine4 (lazy pull, on-demand) |
| Per-sandbox proxy isolation | Perfect attribution, no cross-contamination |

### 10.2 Kamerad
| Decision | Pattern |
|----------|---------|
| Serverless control plane | Lambda + DDB + Step Functions (zero EC2 for service itself) |
| Per-instance S3 bucket | Isolated storage with cross-account write access |
| S3 sync cron (1min) | Simple data delivery to Splunk containers |
| Multi-partition auth backends | BINDLES / BRASS_ONLY / DYNAMODB / STATIC_LIST per partition |
| GovCloud cross-partition DNS | Commercial account creates Public HostedZone + IAM User for GovCloud |
| Redfort certificates | Odin certificate management for non-commercial partitions |
| S3 Batch Operations cleanup | Step Function orchestrates per-object archival/deletion |
| Sequential pipeline deployment | Catches issues in less-critical environments first |

### 10.3 Transduction
| Decision | Pattern |
|----------|---------|
| Celery over Step Functions | Flexibility, cost (no per-state-transition charges), single Python file per workflow |
| Redis for all coordination | Locks, dedup, caching, rate limiting (sub-ms latency, Lua atomicity) |
| SQS Fair Queues | MessageGroupId = workflow_name prevents noisy neighbor |
| Round-robin quota accounts | Distributes Bedrock load across multiple AWS accounts |
| @lock_task decorator | Distributed Redis locks with blocking/non-blocking modes |
| @workflow decorator | Deduplication, metrics, error handling in one decorator |
| Mixin architecture for boto3 | Composable, testable, per-client monitoring hooks |
| Task rescheduling over sleep | Frees Celery worker capacity instead of blocking |
| Per-tenant nested CDK stacks | Isolates blast radius, avoids 500-resource CFN limit |
| Configuration-driven onboarding | New tenant = config entry + deploy (not new code) |
| events.yaml declarative routing | Maps Sauron events → workflow task names |
| Manual andon cord | DynamoDB-based emergency stop mechanism |
| Progressive tenant rollout | Shadow mode → beta → individual prod tenants |

---

## 11. Dashboards, Pipelines & Links

### 11.1 Dashboards
| Dashboard | Service |
|-----------|---------|
| AWSGruinard-Summary | Gruinard |
| Kamerad-prod | Kamerad |
| Kamerad Summary | Kamerad |
| Kamerad Alarms | Kamerad |
| CODETEST | Kamerad |

### 11.2 Pipelines
| Pipeline | ID | Service |
|----------|-----|---------|
| AWS-Gruinard | 4872758 | Gruinard |
| AWSSECKamerad | — | Kamerad |
| AWSSECKameradAccounts | 4457276 | Kamerad Accounts |
| TransductionWorkflows | 7445655 | Transduction |

### 11.3 Key Links/Resources
| Resource | Location |
|----------|----------|
| Gruinard Wiki | w.amazon.com/bin/view/AWS_IT_Security/Operational_Research/services/Gruinard |
| Kamerad Wiki | w.amazon.com/bin/view/AWS_IT_Security/Operational_Research/services/Kamerad/Dev |
| Kamerad Bindle | bindles.amazon.com/software_app/AWSSEC_Kamerad |
| Gruinard Design Doc (Sandbox) | D386471105 |
| Kamerad ELB V2 Investigation | D212077194 |
| Kamerad Quarry/Basin Investigation | D208534600 |

### 11.4 Key Tickets Referenced
| Ticket | Project |
|--------|---------|
| OpRes-EMEA-175 | Gruinard ORDMetrics Automation |
| OpRes-EMEA-186 | Gruinard AL4 Integration |
| OpRes-EMEA-137, OpRes-EMEA-282 | Gruinard Sandbox Internet |
| OpRes-EMEA-245 | Gruinard Monitoring Baseline |
| OpRes-EMEA-57 | Kamerad EUSC OpenSearch Fix |
| OpRes-EMEA-119 | Kamerad UX Improvements |
| OpRes-EMEA-154 | Kamerad Pipeline Unblock |
| Kamerad-118, 130, 131 | Kamerad ESC/EUSC Expansion |


---

## 12. Key Projects (sdeugoue contributions)

### 12.1 Gruinard Projects
| Project | Timeline | Status | Impact |
|---------|----------|--------|--------|
| ORDMetrics Automation | Mar 2026 | ✅ Shipped | Eliminated 1hr/month manual metrics, daily automated reporting |
| Assembly Line (AL4) Integration | Apr 2026 | ✅ Shipped | 20+ engineers, ~5hr/month saved, full-stack delivery |
| Sandbox Internet Connectivity (Squid) | Jan–Apr 2026 | In Progress | Enables C2 observation, full audit trail, AppSec approved |
| Monitoring & Alarming Baseline | Mar 2026 | ✅ Shipped | Fixed broken dashboard, upgraded DLQ alarms to SEV2.5 |

### 12.2 Kamerad Projects
| Project | Timeline | Status | Impact |
|---------|----------|--------|--------|
| ESC/EUSC Partition Expansion | Jun 2025–Feb 2026 | ✅ Shipped | 5th partition, 22 commits across 5 packages |
| Pydantic 2.x Migration | Feb 2026 | ✅ Shipped | 5-17x validation performance, unblocked FastAPI upgrades |
| EUSC OpenSearch Lambda Fix | Jan 2026 | ✅ Shipped | Restored search in EUSC, zero data loss |
| Pipeline Unblock | Feb 2026 | ✅ Shipped | Restored deployment capability |
| UX Improvements | Nov 2025–Mar 2026 | ✅ Shipped | Partition-aware UI, prevented invalid configs |
| CDK DnsValidatedCertificate Fix | Feb 2025 | ✅ Shipped | Eliminated deprecated construct, improved reliability |

### 12.3 Transduction Projects
| Project | Timeline | Scope | Impact |
|---------|----------|-------|--------|
| LLM Summary System | May 2025–May 2026 | ~75 commits | Seconds vs 15min per incident, 25 tenants, thousands daily |
| Rate Limiting & Quota Management | May 2025–Mar 2026 | ~45 commits | Eliminated throttling, 10x Bedrock throughput |
| CloudSec Tenant V2 Migration | Aug–Dec 2025 | ~20 commits | Zero-downtime migration of largest tenant |
| Epoxy Engage API Migration | Feb–Apr 2025 | ~8 commits | Zero disruption, met API sunset deadline |
| Autoclose Sev3 Workflow | May–Nov 2025 | ~12 commits | Hours/week saved per team, consistent closure |
| SQS Fair Queues | Mar 2026 | ~8 commits | Eliminated noisy-neighbor, fair processing across 95+ workflows |
| Distributed Systems Infrastructure | Aug 2025–Mar 2026 | ~28 commits | Locks, caching, dedup — foundation for all workflows |
| CDK Infrastructure & Pipeline Hardening | Jan–Mar 2026 | ~15 commits | Zero unsafe deployments, 50% ECS cost reduction |
| Embargo & Notification Workflows | Jul 2025 | ~7 commits | Timely embargo alerts, consistent V2 pattern |
| Operational Excellence & SEV-2 Response | Throughout | 7 SEV-2s | Each incident → systemic platform improvement |
| LLM Q&A & Attribute Extraction | Jun 2025–Mar 2026 | ~20 commits | Automated FedRAMP/NIS2/ontology classification |
| Involved Services Enrichment | Feb 2026 | ~5 commits | Faster triage via automated service identification |
| Multi-Tenant Platform Scaling | Throughout | Cross-cutting | 11→25 tenants, 127% growth |

---

## 13. Key Metrics & Impact Numbers

| Metric | Value |
|--------|-------|
| Sev2 incidents resolved | 182 (annual), 50 per 3 on-call shifts |
| Median Sev2 TTR | 18 hours |
| Bedrock throttles eliminated | From ~300/min to near-zero |
| Bedrock throughput increase | 1M → 10M tokens/min (10x) |
| Sev2 tickets from throttling | Eliminated (was ~5/week) |
| Average delivery time improvement | 20min → 5min |
| Sauron Summary tenants | 7 (then expanded to 25) |
| Transduction workflows | 95+ (120 total) |
| Transduction tenants | 25 (from ~11) |
| Kamerad managed instances | 2,790 |
| Kamerad storage | 1.6 PB |
| Gruinard DDB storage | ~400 GB |
| Gruinard weekly API requests | 62,000+ |
| Taskification prioritize_tasks | 1.9M executions/30d (highest volume workflow) |
| Clew family | 3.6M executions/month |
| Reprobot test plans | 189K/30d |

---

## 14. Technology Stack Summary

| Layer | Gruinard | Kamerad | Transduction |
|-------|----------|---------|--------------|
| IaC | CDK (TypeScript) | CDK (TypeScript) | CDK (TypeScript) |
| Backend | Python (Lambda) | Python (FastAPI + Mangum) | Python (Celery + FastAPI) |
| Frontend | React + Vite + CloudScape | React + Vite + Cloudscape | — |
| Compute | Lambda (40) | Lambda (39) + EC2 (Docker) | ECS Fargate (73) + Lambda (230) |
| Database | DynamoDB + OpenSearch | DynamoDB + OpenSearch | DynamoDB (103) + Redis |
| Messaging | SQS (20) + SNS (2) | SQS (4) + SNS (1) | SQS (530+) + SNS (148) + EventBridge (156) |
| Auth | Cognito + Midway + BRASS | Midway + BRASS/Bindle | Midway + BRASS |
| AI/ML | — | — | Bedrock (Claude) + SageMaker |
| Build | Brazil | Brazil | Brazil |
| Testing | pytest + Hydra | pytest + Hydra + SAAM | pytest + Hydra + moto |
| Monitoring | CloudWatch + OAM | CloudWatch + RUM | CloudWatch + SIM |

---

## 15. Splunk IR Dashboards (Kamerad — AWSSEC_Gericht)

23 dashboards: CloudTrail (General, AKID, Anomaly, EC2, IAM, Identity Compromise, KMS, Meta, RDS, S3, SNS, SQS), VPC Flow (Analysis, Anomaly, Sanitization), S3 Access (Log Analysis), Forensics (Log2Timeline Linux/Windows/Review), Specialized (ECSI Process, Eithne, Yarn, Size & Time)

9 lookup tables: amazon-ip-ranges, tor-exit-nodes, asn-ip-ranges, aws-dogfish, private-ip-ranges, top-domains, windows-event-ids, cloudtrail-attack (MITRE ATT&CK), amazon-internal-aliases

3 data models: cloudtrail, s3_access_logs, vpc_flow_logs

28 Quarry datasource categories including Chronicle (8 variants), CloudTrail (3), S3 Access (3), and others.

---

## 16. Transduction Workflow Families — Production Metrics (30-day)

| Family | Top Workflow | Volume/30d |
|--------|-------------|-----------|
| Clew | (aggregate) | 3.6M |
| Sortify | update_prioritization_score | 1,515,507 |
| Taskification | prioritize_tasks | 1,879,000 |
| Security Threat | watchwood_filtering | 1,327,161 |
| Vulnerability Mgmt | enrich_sauron_cve | 9,433 |
| Reprobot | reprobot_test_plan | 189,481 |
| Akatsuki | (15 tenants aggregate) | 352,104 |
| IR Agent | (15 tenants aggregate) | 598,281 |
| Compliance | appsec_one_click | 1,587 |

---

*End of extraction.*
