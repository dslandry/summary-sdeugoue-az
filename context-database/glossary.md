# Glossary

Comprehensive definitions of all internal services, tools, teams, and acronyms referenced in this repository. Designed for use in sandboxed environments without access to internal systems.

## Services & Platforms

- **Transduction** - Security automation platform for AWS Corporate Security (CorpSec). Automates triage, enrichment, classification, and response to security incidents in Sauron. Multi-tenant event-driven platform with Celery workers on ECS Fargate. Account: 140023396519, Region: us-east-1. Has V1 (Step Functions + Lambda) and V2 (Celery workers on ECS Fargate) architectures.
- **Sauron** - AWS Security incident management system. Security teams create and manage incidents here. Transduction workflows are triggered by Sauron events. Has tenants (e.g., cloudsec, smgs-escalation, vapt).
- **Kamerad** - AWS Security Incident Response platform providing on-demand managed Splunk instances for security investigations. Domain: kameradv2-*.cse.security.aws.dev. Account: 800766368269. Pipeline: AWSSECKamerad.
- **Gruinard** - Malware sample storage, automated analysis, and sandbox platform for AWS Security engineers. Domain: gruinard.security.aws.dev. Account: 729044788820. Pipeline: AWS-Gruinard (ID 4872758).
- **Polymer** - Rate limiting/throttling service used by Transduction. Provides token-bucket rate limiting for LLM API calls.
- **Epoxy Ticketing** (deprecated) - Legacy ticketing API (Glass API routes: /tt/ticket, /tt/ctis). Being sunset in 2025.
- **Epoxy Engage** - New ticketing API replacing Epoxy Ticketing. Uses boto3 client class with retry configuration.
- **Maxis API** - API for fetching related items/context for security incidents. Used as fallback data source.
- **CAPI (Case API)** - AWS Support case management API. Endpoints: GetCase, GetCommunication, ListCommunications, RedactCommunication.
- **Quarry** - Security analysis submission platform. URL: web.shared.quarry.security.a2z.eu
- **Carnaval** - Pipeline monitoring system that auto-cuts tickets when pipelines are blocked.
- **Sortify** - Workflow for automated ticket sorting/classification in Transduction.
- **Grima** - Tags workflow system for security incident tagging.
- **Assembly Line 4 (AL4)** - Malware analysis engine integrated with Gruinard.
- **VirusTotal** - External malware scanning service integrated with Gruinard.
- **VMRay** - Malware sandbox analysis engine integrated with Gruinard.
- **ByteBox** - Malware analysis engine integrated with Gruinard.
- **Recorded Future Sandbox** - External threat intelligence sandbox API.
- **ORDMetrics** - Operational Research Delivery metrics automation system for Gruinard.
- **Talos** - Internal security tool.
- **Chronicle** - Google security analytics platform, agent deployed on Kamerad instances.

## Infrastructure & Tools

- **Brazil** - Amazon's internal build system. Packages, version sets, workspaces.
- **Pipelines** - Amazon's CI/CD pipeline system (pipelines.amazon.com / pipelines.amazon.dev).
- **Isengard** - AWS account management console (isengard.bjs.aws-border.cn for China partition).
- **Midway** - Amazon's SSO authentication system.
- **BRASS/Bindle** - Authorization system for fine-grained access control (3-tier: user < power < admin).
- **Celery** - Python distributed task queue used by Transduction V2.
- **SQS Fair Queues** - SQS feature preventing workflow starvation across tenants.
- **EventBridge** - AWS service for event routing. Transduction uses IngestionBus with 156 rules.
- **ElastiCache/Redis** - Used for rate limiting state and caching in Transduction (4× r5.4xlarge + 1 serverless).
- **CDK (Cloud Development Kit)** - Infrastructure-as-code framework used across all services.
- **CloudFormation** - AWS infrastructure provisioning. Kamerad uses it to manage Splunk instances.
- **Taskei** - Amazon's task tracking system (taskei.amazon.dev). Tasks have IDs like OpRes-EMEA-175.
- **SIM** - Amazon's ticket/issue tracking system (sim.amazon.com).
- **Quip** - Amazon's collaborative document platform (quip-amazon.com).
- **Wiki** - Amazon's internal wiki (w.amazon.com).
- **CodeReview/CR** - Amazon's code review system (code.amazon.com/reviews).
- **GitFarm** - Amazon's internal git hosting.
- **Mangum** - Python library for running ASGI apps (FastAPI) in AWS Lambda.
- **AwsThrottling** - AWS internal throttling/rate-limiting client library.
- **DynamoDB Streams** - Change data capture for DynamoDB, used for search indexing.
- **OpenSearch** - Search engine used by Gruinard and Kamerad for log/sample search.

## Teams & People

- **OpRes (Operational Research)** - AWS Security team. Full name: AWS IT Security - Operational Research.
- **OpRes EMEA** - European arm of OpRes team. Resolver group: aws-opres-emea-sde.
- **CloudSec** - Cloud Security team, a Sauron tenant.
- **SMGS** - Small & Medium General Segment team, a Sauron tenant (smgs-escalation).
- **VAPT** - Vulnerability Assessment and Penetration Testing team.
- **FSE** - Field Security Engineering team.
- **ASSETS** - On-call rotation that sdeugoue participates in.
- **pid@** - Team lead / manager.
- **yboufata** - Team member handling onboarding requests.
- **jamclell** - Primary owner of Kamerad.
- **aureliew** - Financial owner of Kamerad.
- **madhuanb@** - CloudSec engineer who validated Kamerad ESC.

## Acronyms

- **ESC** - European Sovereign Cloud (AWS partition: aws-eusc, region: eusc-de-east-1)
- **EUSC** - Same as ESC (European Sovereign Cloud)
- **LLM** - Large Language Model (Amazon Bedrock)
- **SEV-2** - Severity 2 incident (high priority)
- **COE** - Correction of Error (post-incident review)
- **MCM** - Managed Change Management
- **DQE** - Dynamic Question Engine (Transduction workflow)
- **CTI** - Category/Team/Item (AWS service categorization)
- **SLA** - Service Level Agreement
- **IAM** - Identity and Access Management
- **SigV4** - AWS Signature Version 4 (authentication)
- **JWT** - JSON Web Token
- **PRED** - Predictive (as in PRED Root credential use automation)
- **ALB** - Application Load Balancer
- **ASG** - Auto Scaling Group
- **DLQ** - Dead Letter Queue
- **SNS** - Simple Notification Service
- **SQS** - Simple Queue Service
- **ECS** - Elastic Container Service
- **CDK** - Cloud Development Kit
- **YARA** - Pattern matching tool for malware research
- **OAM** - Observability Access Manager
- **BT101/BT102** - Builder Tools training courses (Amazon onboarding)
- **MAPS** - Enum referenced in code

## Partitions

- **Commercial (aws)** - Standard AWS partition (us-east-1, us-west-2, etc.)
- **China (aws-cn)** - China partition (bjs = Beijing region)
- **GovCloud (aws-us-gov)** - US Government partition
- **ESC/EUSC (aws-eusc)** - European Sovereign Cloud (eusc-de-east-1)

## Key Quip Documents

Content captured elsewhere in this repository.

- **ESC-Kamerad** (NtXUAj0w7VOb) - Kamerad ESC deployment planning
- **Transduction-Sauron-Throttling** (Ci2IAtuV8XKJ) - Throttling analysis and dedup proposal
- **Workflow-Migration-Status-Report** (iObxAU2QWYa4) - V1→V2 migration tracking
- **Grima-Tags-workflow-redesign-document** (QbGmADx42opt) - Tags workflow redesign

## Key Wiki Pages

Content captured elsewhere in this repository.

- **AWS_IT_Security/Operational_Research** - Team wiki
- **AWS_IT_Security/Products/Transduction/** - Transduction product wiki
- **AWS_IT_Security/SecDevOps/Sauron/** - Sauron documentation
- **AWS/TrafficEngineering/Products/AwsThrottling/Onboarding/LocalThrottling** - Throttling onboarding
- **AWS_IT_Security/Epoxy/engage/contract** - Epoxy Engage API contract
