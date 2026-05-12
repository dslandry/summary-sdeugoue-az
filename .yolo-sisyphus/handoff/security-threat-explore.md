# Security Threat Response Workflows — Deep Dive

## 1. phishybot_v2

- **Goal:** Classify reported emails as PHISHING, SPAM, or LEGITIMATE using Bedrock LLM.
- **Trigger:** `sauron_created` (events.yaml: `phishybot_v2`)
- **Core Logic:** Fetches email fields from SOAR via SIM ticket ID → builds prompt from email content → invokes Bedrock (Claude) → parses classification → tags Sauron with result (`phishybot_v2_<classification>`). Skips if already processed/tagged.
- **Tenants:** CorpSec (failure routing to BuilderTeam.CORPSEC, SEV-5)

---

## 2. hostile_account

- **Goal:** Gather AWS resource inventory (EC2, RDS, S3) for a hostile/compromised account and post to ticket worklog.
- **Trigger:** `sauron_oncall_categories_updated` — specifically when "hostile account takeover" category is added.
- **Core Logic:** Validates hostile_account category in change → extracts AWS account ID from ticket description → fans out parallel tasks (gather_ec2_instances, gather_rds_instances, gather_s3_buckets) via Celery chord → formats worklog → posts to ticket WORKLOG + CORRESPONDENCE threads → sends Slack notification.
- **Tenants:** Platform SDE team (failure routing SEV-2.5)

---

## 3. cae_ioc_extraction

- **Goal:** Extract and validate Indicators of Compromise (IOCs) from CAE Sauron cases using Claude Sonnet 4.5.
- **Trigger:** `sauron_created`, `sauron_oncall_activity_updated`, `sauron_custom_fields_updated`, `sauron_summary_updated`
- **Core Logic:** Validates `AWS_CloudSec_CAE` tag → extracts 8 PushPin-compatible IOC types (IPv4/IPv6, domains, emails, MD5/SHA1/SHA256/SHA512 hashes) → AI validation with ≥80% confidence threshold → creates ticket on first run, updates on subsequent changes → stores IOC list in custom field `cae_ioc_ticket_id`.
- **Tenants:** CAE/CloudSec (CTI: "Amazon Security / Cyber Threat Intelligence / FYSA" in prod)

---

## 4. cae_tdt_finder

- **Goal:** Identify the Threat Detection Timestamp (TDT) from a CAE ticket's initial message using LLM analysis.
- **Trigger:** `sauron_created` (events.yaml: `cae_tdt_finder` under `watchwood_filtering` group)
- **Core Logic:** Validates ticket creator is a known CAE system (ASEM/Agora) OR title matches known patterns → fetches primary ticket content → invokes Bedrock with extraction prompt → parses ISO 8601 timestamp → writes TDT to Sauron worklog entry. Returns "NOT_FOUND" if no structured timestamp field exists.
- **Tenants:** CAE/CloudSec

---

## 5. cae_attribute_tagger

- **Goal:** Compute and tag CAE timeline attributes (RCET, IAT, TDT, AET, TDTA) and account enrichment data on Sauron custom fields.
- **Trigger:** `sauron_custom_fields_updated`, `sauron_summary_updated`
- **Core Logic:** Validates `AWS_CloudSec_CAE` tag → extracts timestamps from custom fields (cae_rcet, cae_iat, cae_tdt) → derives AET (Analyst Engagement Time) and TDTA (TDT Accuracy) → enriches with account data (affected_env, primary_owner, org, is_smgs) for up to 10 accounts → writes all to Sauron custom fields.
- **Tenants:** CAE/CloudSec

---

## 6. watchwood_filtering

- **Goal:** Assess AWS Support escalations to classify behavior as expected or unexpected using an LLM agent with documentation search.
- **Trigger:** `sauron_created`, `sauron_oncall_state_updated`
- **Core Logic:** Filters to "Support Escalation" / "SupportSec Escalation" sources only → builds assessment prompt with title/summary/severity → invokes WatchWood assessment agent (LLM + http_request tool for AWS docs) → classifies as EXPECTED_BEHAVIOR or UNEXPECTED → writes analyzer output + custom thread → creates action item task for human review if needed. Tags with `watchwood_filtering_assessed`.
- **Tenants:** Support Security / WatchWood

---

## 7. mitigate_fraud_notification

- **Goal:** Escalate failed fraud mitigation requests by redirecting tickets to appropriate resolver groups.
- **Trigger:** `fraud_notification_received` (events.yaml: `mitigate_fraud_notification`)
- **Core Logic:** Skips if status ≠ FAILED → validates audit_ticket_id exists → builds escalation message with error_type/error_message → posts CORRESPONDENCE comment to ticket → updates ticket CTI/severity/resolver_group/status per config → emits success metric. Handles AccessDeniedException separately.
- **Tenants:** Fraud team (per `fraud_notification.tenant_name`)

---

## 8. arf_analysis_bot

- **Goal:** Analyze ARF forensic scan results (ClamAV, YARA, Wolverine) from EBS snapshots using LLM and post structured findings to Sauron worklog.
- **Trigger:** `sauron_attachments_updated` (events.yaml: `arf_analysis_bot`)
- **Core Logic:** Detects new attachments matching ARF tool patterns (wolverine_report, clamav_scan, yara_report) → groups by snapshot+partition → downloads file content (max 50K chars) → fetches primary ticket for context → invokes Bedrock with system prompt enforcing strict formatting (defanged IOCs, ISO timestamps, no subjective language) → posts analysis to Sauron worklog. Tags with `arf_analysis_bot`.
- **Tenants:** CorpSec / CloudSec (failure routing to BuilderTeam)

---

## Events.yaml Trigger Mapping

| Event | Workflows |
|-------|-----------|
| `sauron_created` | phishybot_v2, cae_ioc_extraction, cae_tdt_finder, watchwood_filtering |
| `sauron_oncall_categories_updated` | hostile_account |
| `sauron_oncall_activity_updated` | cae_ioc_extraction |
| `sauron_custom_fields_updated` | cae_attribute_tagger, cae_ioc_extraction |
| `sauron_summary_updated` | cae_attribute_tagger, cae_ioc_extraction |
| `sauron_oncall_state_updated` | watchwood_filtering |
| `sauron_attachments_updated` | arf_analysis_bot |
| `fraud_notification_received` | mitigate_fraud_notification |

---

## Common Patterns

- **Concurrency control:** Most use `@lock_task` with `ConcurrencyMode.SKIP` or `ConcurrencyMode.WAIT`
- **Idempotency:** Tag-based deduplication (check if already-processed tag exists)
- **LLM usage:** phishybot_v2, cae_ioc_extraction, cae_tdt_finder, watchwood_filtering, arf_analysis_bot all use Bedrock
- **Metrics:** All emit workflow action metrics via `emit_workflow_action_metric`
- **Result types:** All return `WorkflowResult` (either `Success` or `Skipped` with reason)
