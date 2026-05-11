# Monthly Commit Report - August 2025
## Author: sdeugoue (Serge Deugoue)
## Period: 2025-08-01 to 2025-08-31
## Team: Transduction (AWS Security Operational Research)

---

## Summary Statistics
- **Total Commits:** 36
- **Total Code Reviews (Shipped):** 26
- **Repositories:** TransductionLambda, TransductionWorkflowsCDK, TransductionTests, TransductionCDK, SauronLlmAttributesConfiguration
- **Linked Taskei Tickets:** 4 (transduction-1971, transduction-1972, transduction-1965, transduction-1976)

## Key Themes
1. **Concurrency Control** - Created blocking/non-blocking lock decorators for task execution
2. **CloudSec Tenant Onboarding** - Migrating CloudSec from Transduction v1 to v2
3. **LLM Summary Improvements** - CloudWatch metrics, Sauron attribute integration, autoclose workflow
4. **Infrastructure/IAM** - OnCall roles, DDB access, secrets management
5. **SMGS Tenant Configuration** - Autoclose workflow enablement on SMGS

---

## Linked Taskei Tickets

### transduction-1971: Create a lock mechanism on transduction workflows task
- **Status:** Closed (resolved 2025-08-07)
- **Assignee:** sdeugoue
- **Planning Estimate:** 15 points | **Spent:** 11 points
- **Description:** Lock mechanism on transduction workflows task
- **Parent Task:** N/A
- **Room:** AWS Security Operational Research
- **Related CR:** CR-212984067

### transduction-1972: Move is_log_dive llm summary condition to sauron attribute instead of DDB
- **Status:** Closed (resolved 2025-08-11)
- **Assignee:** sdeugoue
- **Planning Estimate:** 8 points | **Spent:** 6 points
- **Description:** The LLM summary currently depends on the is_log_dive_exist attribute from DDB to generate the prompt for the summary. For more consistency, it is required that all data source to generate the summary prompt come from sauron directly. Steps: Add attribute config to move is_log_dive to sauron CTA, run retrofit on open saurons, modify llm summary is_log_dive condition to use sauron_CTA.
- **Parent Task:** TransductionWorkflows-70 (Onboard Cloudsec Tenant to TransductionWorkflows)
- **Room:** AWS Security Operational Research
- **Related CRs:** CR-213223112, CR-213679166

### transduction-1965: Provide read access on tenant DDB tables to read only role on Transduction V2
- **Status:** Closed (resolved 2025-08-14)
- **Assignee:** unassigned
- **Creator:** sdeugoue
- **Planning Estimate:** 2 points | **Spent:** 1 point
- **Description:** We need to be able to view DDB tables contents using the read only role on transductionV2 tenant accounts. This is currently not possible as that specific policy is not present on the readonly role.
- **Room:** AWS Security Operational Research
- **Related CR:** CR-213523819

### transduction-1976: Create mechanism to overwrite Transduction v1 llm summary
- **Status:** Closed (resolved 2025-08-12)
- **Assignee:** sdeugoue
- **Planning Estimate:** 8 points | **Spent:** 5 points
- **Description:** Transduction V1 currently writes/updates the llm summary on the cloudsec tenant. Enabling transduction v2 to write on the same custom threads will lead into permission issues as there will be 2 different roles trying to update the same comment. In order to prevent this, we have to enable transduction v2 to overwrite the previous summary by assuming the role from transduction V1, deleting the comment and then creating a new comment in the custom thread with the new transduction v2 role.
- **Parent Task:** TransductionWorkflows-70 (Onboard Cloudsec Tenant to TransductionWorkflows)
- **Room:** AWS Security Operational Research
- **Related CR:** CR-213751439

---

## Code Reviews (Shipped in August 2025)

### CR-212984067: [TransductionLambda] Create a concurrency decorator to prevent concurrency on some tasks
- **URL:** https://code.amazon.com/reviews/CR-212984067
- **Status:** SHIPPED (2025-08-06)
- **Category:** feature
- **Approved by:** dpradier
- **Reviewers:** agabov, ayoubom, dpradier, qbs, transduction team
- **Linked Ticket:** transduction-1971
- **Description:** Create a concurrency decorator to prevent concurrency on some tasks. Added lock with blocking mode to wait for release before the task can be run.
- **Packages:** TransductionLambda
- **Files Changed:**
  - `src/transduction_lambda/lib/util/decorators.py` - Added ConcurrencyMode enum and lock_task decorator
  - `src/transduction_lambda/workers/base_task.py` - Added blocking/non-blocking lock manager properties
  - `src/transduction_lambda/workers/repositories/common/lock/non_blocking_lock_manager.py` - Added error_message to ExecutionContext
  - `src/transduction_lambda/workers/repositories/common/lock/redis_lock_manager.py` - Renamed to RedisBlockingLockManager, fixed lock creation
  - `src/transduction_lambda/workers/repositories/common/lock/redis_non_blocking_manager.py` - NEW FILE: Non-blocking lock manager
  - `src/transduction_lambda/workers/workflows/llm/summary/llm_summary_workflow.py` - Applied @lock_task decorator
  - `test/lib/util/test_decorators/test_lock_task_decorator.py` - NEW FILE: Unit tests for decorator
  - `test/workers/repositories/common/lock/test_redis_lock_manager.py` - Migrated to fakeredis
  - `test/workers/repositories/common/lock/test_redis_non_blocking_lock_manager.py` - NEW FILE: Tests
  - `test/workers/test_base_task.py` - Updated mock
  - `test/workers/test_tasks.py` - Added mock lock managers
- **Commits (8):**
  - `a1c55b19` (2025-08-06) - format
  - `9f991946` (2025-08-06) - fix cloudwatch metrics
  - `f9fc409f` (2025-08-06) - format
  - `f3d5d758` (2025-08-06) - unit test lock managers and revert unecessary changes
  - `045e605d` (2025-08-05) - format
  - `4b5b5a2a` (2025-08-05) - Implement blocking and non blocking mode for concurrency decorator
  - `26434739` (2025-08-04) - lint
  - `e7bf633f` (2025-08-04) - limit concurrency on llm summary task

---

### CR-213223112: [SauronLlmAttributesConfiguration] use log_dive_exists as a sauron team attribute
- **URL:** https://code.amazon.com/reviews/CR-213223112
- **Status:** SHIPPED (2025-08-07)
- **Category:** telemetry
- **Approved by:** aht, axp, jnt
- **Reviewers:** axp, aht, jnt, transduction team
- **Linked Ticket:** transduction-1972
- **Description:** Added Sauron team attribute configuration for the `log_dive_exists` field to enable tracking and analysis of log dive activities across incidents. This change allows the attribute value to be used as a custom team metric in Sauron reporting.
- **Packages:** SauronLlmAttributesConfiguration
- **Files Changed:**
  - `configuration/tenants/amzn1.abacus.team.gwht7s3l3l4tdpitb44a/questions/ir_attributes.jsonl` - Added sauron action for log_dive_exists
- **Commits (1):**
  - `ede49555` (2025-08-06) - use log_dive_exists as a sauron team attribute

---

### CR-213476863: [TransductionLambda] Parse boolean Q&A attributes
- **URL:** https://code.amazon.com/reviews/CR-213476863
- **Status:** SHIPPED (2025-08-07)
- **Category:** bugfix
- **Approved by:** axp
- **Reviewers:** axp, transduction team, aws-secops-radar
- **Description:** Before merging CR-213223112, this has to be done to ensure the attribute is parsed properly. Added parse_boolean function for Q&A attributes.
- **Packages:** TransductionLambda
- **Files Changed:**
  - `src/transduction_lambda/handlers/llm/sauron_attributes_extraction_actions_worker.py` - Added parse_boolean function and boolean type handling
  - `test/handlers/llm/test_sauron_attributes_extraction_actions_worker.py` - Updated tests for boolean parsing
- **Commits (5):**
  - `b80eed50` (2025-08-07) - format
  - `3290d0ae` (2025-08-07) - format
  - `07854bf9` (2025-08-07) - parse boolean attributes
  - `e8562cf6` (2025-08-07) - format
  - `c2be4c62` (2025-08-07) - parse log_dive_exists Q&A attribute

---

### CR-213523819: [TransductionWorkflowsCDK] Create tenant oncall role and grant ddb access
- **URL:** https://code.amazon.com/reviews/CR-213523819
- **Status:** SHIPPED (2025-08-08)
- **Category:** infra
- **Approved by:** ayoubom
- **Reviewers:** ayoubom, dpradier, transduction team
- **Linked Ticket:** transduction-1965
- **Description:** Added OnCall IAM role with read-only access to DynamoDB tables to support operational incident response. Created new OnCall console role in tenant account stack with 60-minute federation timeout. Granted read permissions to the OnCall role for all DynamoDB tables (related items, attributes, locks, settings, audit). Configured role with minimal permissions (ReadOnlyAccess policy) and LOW risk level for security.
- **Packages:** TransductionWorkflowsCDK
- **Files Changed:**
  - `lib/stacks/tenant-account-stack.ts` - Added getOnCallRole method
  - `lib/stacks/tenant-stack.ts` - Added grantOncallReadAccess method
  - `test/stacks/tenant-account-stack.test.ts` - Updated role count assertion
  - `test/stacks/tenant-stack.test.ts` - Updated policy count assertion
- **Commits (3):**
  - `cd55db8e` (2025-08-07) - format and fix test
  - `c674b0f3` (2025-08-07) - format
  - `fa6180f2` (2025-08-07) - Grant read access to ddb tables to oncall role

---

### CR-213679166: [TransductionLambda] Use sauron attributes to fetch log dive exist condition
- **URL:** https://code.amazon.com/reviews/CR-213679166
- **Status:** SHIPPED (2025-08-11)
- **Category:** refactor
- **Approved by:** axp, gjm, qbs
- **Reviewers:** axp, ayoubom, gjm, qbs, transduction team
- **Linked Ticket:** transduction-1972
- **Description:** Simplified attribute value retrieval by removing dependency on SauronAttribute repository and directly accessing values from customFields in the sauron dictionary. Removes the SauronAttributeRepository parameter and related database calls. Updates get_bool_attribute_value() to read directly from sauron["customFields"]. Reduces complexity and improves performance by eliminating unnecessary database queries.
- **Packages:** TransductionLambda
- **Files Changed:**
  - `src/transduction_lambda/lib/workflows/summary/attribute_helpers.py` - Simplified to read from customFields directly
  - `src/transduction_lambda/lib/workflows/summary/categories/default_summary.py` - Removed repository parameter
  - `src/transduction_lambda/lib/workflows/summary/generation/generation.py` - Removed repository parameter
  - `src/transduction_lambda/lib/workflows/summary/selector.py` - Removed repository import/parameter
  - `test/lib/workflow/summary/test_attribute_helpers.py` - Updated tests
- **Commits (2):**
  - `f4b37ca3` (2025-08-08) - format
  - `c182e097` (2025-08-08) - remove dependency on DDB on logdive condition in llm summary

---

### CR-213751439: [TransductionLambda] Cloudsec Transduction V2 onboarding: Overwrite transduction v1 LLM summary where necessary
- **URL:** https://code.amazon.com/reviews/CR-213751439
- **Status:** SHIPPED (2025-08-12)
- **Category:** feature
- **Approved by:** axp
- **Reviewers:** axp, ayoubom, dpradier, transduction team
- **Linked Ticket:** transduction-1976
- **Description:** Added cross-account role access to enable CloudSec tenant migration from Transduction v1 to v2. Modified IAM roles to allow Transduction v2 CloudSec tenant to assume Transduction v1 lambda roles. Added functionality to overwrite legacy LLM summaries during onboarding. Implemented author-agnostic comment search and legacy client creation for smooth migration.
- **Packages:** TransductionCDK, TransductionLambda, TransductionWorkflowsCDK
- **Files Changed:**
  - `TransductionCDK/lib/stacks/managed-lambdas.ts` - Added ArnPrincipal trust policy for cross-account access
  - `TransductionLambda/src/transduction_lambda/workers/lib/sauron.py` - Added handle_legacy_comment_replacement, author_agnostic search
  - `TransductionLambda/src/transduction_lambda/workers/workflows/llm/summary/llm_summary_workflow.py` - Added _setup_legacy_overwrite_client, _create_legacy_sauron_client
  - `TransductionLambda/test/workers/lib/test_sauron_tasks.py` - Tests for legacy replacement
  - `TransductionLambda/test/workers/workflows/test_llm/test_summary/test_llm_summary_workflow.py` - Tests for setup
  - `TransductionWorkflowsCDK/lib/stacks/tenant-stack.ts` - Added sts:AssumeRole policy for cloudsec
- **Commits (7):**
  - `7253568d` (2025-08-12) - format
  - `b61caebb` (2025-08-12) - use separate functions to handle legacy comment overwrite
  - `ac84a63e` (2025-08-08) - format
  - `3adfda3e` (2025-08-08) - search through all comments when updating custom thread on transduction v2
  - `29923bf6` (2025-08-08) - overwrite legacy summary on cloudsec tenant
  - `cffaf912` (2025-08-08) - provide access to lambda role to transduction v2 cloudsec tenant (TransductionCDK)
  - `69ad1fa6` (2025-08-08) - add trust policy to cloudsec tenant to assume transduction v1 lambda role (TransductionWorkflowsCDK)
- **CR Comments:** ayoubom flagged hardcoded beta account and asked about other tenants/regions. sdeugoue acknowledged and noted this is only for cloudsec/ORD during onboarding period.

---

### CR-214476898: [TransductionLambda] move context builder configuration to prompt configuration
- **URL:** https://code.amazon.com/reviews/CR-214476898
- **Status:** SHIPPED (2025-08-13)
- **Category:** refactor
- **Approved by:** axp
- **Packages:** TransductionLambda
- **Total Changes:** 287
- **Commits (1):**
  - `8d0ed895` (2025-08-13) - move context builder configuration to prompt configuration

---

### CR-214691519: [TransductionLambda] fix hard coded account on legacy overwrite
- **URL:** https://code.amazon.com/reviews/CR-214691519
- **Status:** SHIPPED (2025-08-13)
- **Category:** bugfix
- **Approved by:** ayoubom, qbs
- **Packages:** TransductionLambda
- **Total Changes:** 21
- **Commits (1):**
  - `0124a7a7` (2025-08-13) - fix hard coded account on legacy overwrite

---

### CR-214735400: [TransductionLambda + 1 more] enable slack channels on transduction v2 - LLM Summary
- **URL:** https://code.amazon.com/reviews/CR-214735400
- **Status:** SHIPPED (2025-08-14)
- **Category:** feature
- **Approved by:** axp
- **Packages:** TransductionLambda, TransductionWorkflowsCDK
- **Total Changes:** 290 (TransductionLambda) + 21 (TransductionWorkflowsCDK)
- **Commits (2):**
  - `ffa04cef` (2025-08-14) - enable slack channels on transduction v2 (TransductionLambda)
  - `bb446e55` (2025-08-14) - Slack managed channels and enable LLM summary on cloudsec beta (TransductionWorkflowsCDK)

---

### CR-214961628: [TransductionWorkflowsCDK] enable llm workflows on cloudsec beta
- **URL:** https://code.amazon.com/reviews/CR-214961628
- **Status:** SHIPPED (2025-08-14)
- **Approved by:** agabov, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `52b785c4` (2025-08-14) - enable llm workflows on cloudsec beta

---

### CR-214963872: [TransductionWorkflowsCDK] Grant read/write access to secrets to oncall role
- **URL:** https://code.amazon.com/reviews/CR-214963872
- **Status:** SHIPPED (2025-08-14)
- **Approved by:** dpradier, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 28
- **Commits (1):**
  - `86db82bc` (2025-08-14) - Grant read/write access to secrets to oncall role

---

### CR-214984788: [TransductionWorkflowsCDK] Revert "Grant read/write access to secrets to oncall role"
- **URL:** https://code.amazon.com/reviews/CR-214984788
- **Status:** SHIPPED (2025-08-14)
- **Approved by:** jnt, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 28
- **Commits (1):**
  - `f12a8399` (2025-08-14) - Revert "Grant read/write access to secrets to oncall role"

---

### CR-215070423: [TransductionLambda + 1 more] Fix slack channels use and Secret access
- **URL:** https://code.amazon.com/reviews/CR-215070423
- **Status:** SHIPPED (2025-08-18)
- **Approved by:** qri
- **Packages:** TransductionLambda, TransductionWorkflowsCDK
- **Total Changes:** 214 (TransductionLambda) + 35 (TransductionWorkflowsCDK)
- **Commits (2):**
  - `edc33b74` (2025-08-18) - remove use of slack channels client when not necessary (TransductionLambda)
  - `63aaa630` (2025-08-18) - fix permissions on worker and oncall roles (TransductionWorkflowsCDK)

---

### CR-215946550: [TransductionLambda] Fix import
- **URL:** https://code.amazon.com/reviews/CR-215946550
- **Status:** SHIPPED (2025-08-21)
- **Approved by:** agabov, ayoubom, jnt, qbs
- **Packages:** TransductionLambda
- **Total Changes:** 2
- **Commits (1):**
  - `f5d7d756` (2025-08-19) - fix import

---

### CR-215963011: [TransductionWorkflowsCDK] Fix access to sauron channels role
- **URL:** https://code.amazon.com/reviews/CR-215963011
- **Status:** SHIPPED (2025-08-21)
- **Approved by:** agabov, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 23
- **Commits (1):**
  - `5ebb3b59` (2025-08-19) - Fix access to sauron channels role

---

### CR-215999401: [TransductionLambda] Push cloudwatch metrics on LLM summary
- **URL:** https://code.amazon.com/reviews/CR-215999401
- **Status:** SHIPPED (2025-08-20)
- **Approved by:** agabov
- **Packages:** TransductionLambda
- **Total Changes:** 185
- **Commits (1):**
  - `00e98eb2` (2025-08-20) - push cloudwatch metrics from LLM summary workflow

---

### CR-216221347: [TransductionLambda + 1 more] Fix autoclose workflow
- **URL:** https://code.amazon.com/reviews/CR-216221347
- **Status:** SHIPPED (2025-08-21)
- **Approved by:** agabov, qbs
- **Packages:** TransductionLambda, TransductionTests
- **Total Changes:** 141 (TransductionLambda) + 162+10+4 (TransductionTests)
- **Commits (4):**
  - `276b6263` (2025-08-20) - Fix autoclose workfllow (TransductionLambda)
  - `801a4d20` (2025-08-20) - update tenant config (TransductionLambda)
  - `9fdbb88a` (2025-08-20) - remove assert on worklog comment (TransductionTests)
  - `331ebaaa` (2025-08-20) - autoclose workflow integ test (TransductionTests)
  - `38ce5d35` (2025-08-20) - format (TransductionTests)

---

### CR-217675188: [TransductionWorkflowsCDK] enable autoclose sev 3 on SMGS tenant
- **URL:** https://code.amazon.com/reviews/CR-217675188
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** agabov, ayoubom, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `7bfbe3b8` (2025-08-27) - enable autoclose on SMGS beta

---

### CR-217877935: [TransductionWorkflowsCDK] fix smgs team id on beta
- **URL:** https://code.amazon.com/reviews/CR-217877935
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** ayoubom, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `885a58be` (2025-08-28) - fix smgs team id

---

### CR-217905313: [TransductionWorkflowsCDK] provide a new name to new task killed alarm
- **URL:** https://code.amazon.com/reviews/CR-217905313
- **Status:** SHIPPED (2025-08-28)
- **Approved by:** agabov
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `953760d7` (2025-08-28) - provide a new name to new task killed alarm

---

### CR-217906647: [TransductionWorkflowsCDK] disable autoclose on smgs
- **URL:** https://code.amazon.com/reviews/CR-217906647
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** agabov, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 4
- **Commits (1):**
  - `001e4d5f` (2025-08-28) - disable autoclose on smgs

---

### CR-217921744: [TransductionWorkflowsCDK] fix SMGS tenant team id on sauron
- **URL:** https://code.amazon.com/reviews/CR-217921744
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** agabov, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `5da78c75` (2025-08-28) - fix SMGS teannt team id on sauron

---

### CR-217928701: [TransductionWorkflowsCDK] remove dimension and change metric name on task killed
- **URL:** https://code.amazon.com/reviews/CR-217928701
- **Status:** SHIPPED (2025-08-28)
- **Approved by:** agabov
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 7
- **Commits (1):**
  - `7707eac4` (2025-08-28) - remove dimension and change metric name on task killed

---

### CR-217948760: [TransductionWorkflowsCDK] disable llm summary on cloudsec beta
- **URL:** https://code.amazon.com/reviews/CR-217948760
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** ayoubom, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `1a395ea3` (2025-08-28) - disable llm summary on cloudsec beta

---

### CR-217953660: [TransductionWorkflowsCDK] re-enable autoclose on smgs
- **URL:** https://code.amazon.com/reviews/CR-217953660
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** jnt, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `f3a6a6d3` (2025-08-28) - re-enable autoclose on smgs

---

### CR-218106870: [TransductionWorkflowsCDK] enableautoclose workflow on smgs prod
- **URL:** https://code.amazon.com/reviews/CR-218106870
- **Status:** SHIPPED (2025-09-01)
- **Approved by:** agabov, ayoubom, qbs
- **Packages:** TransductionWorkflowsCDK
- **Total Changes:** 2
- **Commits (1):**
  - `c3ff0ba7` (2025-08-29) - enableautoclose workflow on smgs prod

---

## Complete Commit List (Chronological)

| # | Date | Hash | Repository | Branch | Message | Changes |
|---|------|------|-----------|--------|---------|---------|
| 1 | 2025-08-06 | `ede49555` | SauronLlmAttributesConfiguration | mainline | use log_dive_exists as a sauron team attribute | 2 |
| 2 | 2025-08-06 | `6642b3a9` | TransductionLambda | mainline | format | 18 |
| 3 | 2025-08-06 | `283ce0c1` | TransductionLambda | mainline | format | 3 |
| 4 | 2025-08-06 | `1f0370a7` | TransductionLambda | mainline | unit test lock managers and revert unecessary changes | 774 |
| 5 | 2025-08-06 | `f54ebcac` | TransductionLambda | mainline | fix cloudwatch metrics | 14 |
| 6 | 2025-08-06 | `a38ca6da` | TransductionLambda | mainline | Implement blocking and non blocking mode for concurrency decorator | 343 |
| 7 | 2025-08-06 | `a2137a69` | TransductionLambda | mainline | lint | 4 |
| 8 | 2025-08-06 | `b2c9a22a` | TransductionLambda | mainline | limit concurrency on llm summary task | 163 |
| 9 | 2025-08-06 | `15939197` | TransductionLambda | mainline | format | 11 |
| 10 | 2025-08-07 | `f9603986` | TransductionLambda | mainline | Parse boolean attributes from Q&A before updating sauron | 66 |
| 11 | 2025-08-08 | `da7a5739` | TransductionLambda | mainline | remove dependency on DDB on logdive condition in llm summary | 65 |
| 12 | 2025-08-08 | `610f2f8c` | TransductionWorkflowsCDK | mainline | Grant read access to ddb tables to oncall role | 36 |
| 13 | 2025-08-11 | `cffaf912` | TransductionCDK | mainline | provide access to lambda role to transduction v2 cloudsec tenant | 11 |
| 14 | 2025-08-12 | `0d512c0a` | TransductionLambda | mainline | cr: https://code.amazon.com/reviews/CR-213751439 | 432 |
| 15 | 2025-08-12 | `69ad1fa6` | TransductionWorkflowsCDK | mainline | add trust policy to cloudsec tenant to assume transduction v1 lambda role | 17 |
| 16 | 2025-08-13 | `8d0ed895` | TransductionLambda | mainline | move context builder configuration to prompt configuration | 287 |
| 17 | 2025-08-13 | `0124a7a7` | TransductionLambda | mainline | fix hard coded account on legacy overwrite | 21 |
| 18 | 2025-08-14 | `ffa04cef` | TransductionLambda | mainline | enable slack channels on transduction v2 | 290 |
| 19 | 2025-08-14 | `bb446e55` | TransductionWorkflowsCDK | mainline | Slack managed channels and enable LLM summary on cloudsec beta | 21 |
| 20 | 2025-08-14 | `52b785c4` | TransductionWorkflowsCDK | mainline | enable llm workflows on cloudsec beta | 2 |
| 21 | 2025-08-14 | `86db82bc` | TransductionWorkflowsCDK | mainline | Grant read/write access to secrets to oncall role | 28 |
| 22 | 2025-08-14 | `f12a8399` | TransductionWorkflowsCDK | mainline | Revert "Grant read/write access to secrets to oncall role" | 28 |
| 23 | 2025-08-18 | `63aaa630` | TransductionWorkflowsCDK | mainline | fix permissions on worker and oncall roles | 35 |
| 24 | 2025-08-18 | `edc33b74` | TransductionLambda | mainline | remove use of slack channels client when not necessary | 214 |
| 25 | 2025-08-19 | `5ebb3b59` | TransductionWorkflowsCDK | mainline | Fix access to sauron channels role | 23 |
| 26 | 2025-08-19 | `f5d7d756` | TransductionLambda | mainline | fix import | 2 |
| 27 | 2025-08-20 | `00e98eb2` | TransductionLambda | mainline | push cloudwatch metrics from LLM summary workflow | 185 |
| 28 | 2025-08-20 | `276b6263` | TransductionLambda | mainline | Fix autoclose workfllow | 141 |
| 29 | 2025-08-20 | `801a4d20` | TransductionLambda | mainline | update tenant config | 2 |
| 30 | 2025-08-20 | `9fdbb88a` | TransductionTests | mainline | remove assert on worklog comment | 10 |
| 31 | 2025-08-20 | `331ebaaa` | TransductionTests | mainline | autoclose workflow integ test | 162 |
| 32 | 2025-08-20 | `38ce5d35` | TransductionTests | mainline | format | 4 |
| 33 | 2025-08-27 | `7bfbe3b8` | TransductionWorkflowsCDK | mainline | enable autoclose on SMGS beta | 2 |
| 34 | 2025-08-28 | `885a58be` | TransductionWorkflowsCDK | mainline | fix smgs team id | 2 |
| 35 | 2025-08-28 | `953760d7` | TransductionWorkflowsCDK | mainline | provide a new name to new task killed alarm | 2 |
| 36 | 2025-08-28 | `001e4d5f` | TransductionWorkflowsCDK | mainline | disable autoclose on smgs | 4 |
| 37 | 2025-08-28 | `5da78c75` | TransductionWorkflowsCDK | mainline | fix SMGS teannt team id on sauron | 2 |
| 38 | 2025-08-28 | `1a395ea3` | TransductionWorkflowsCDK | mainline | disable llm summary on cloudsec beta | 2 |
| 39 | 2025-08-28 | `f3a6a6d3` | TransductionWorkflowsCDK | mainline | re-enable autoclose on smgs | 2 |
| 40 | 2025-08-28 | `7707eac4` | TransductionWorkflowsCDK | mainline | remove dimension and change metric name on task killed | 7 |
| 41 | 2025-08-29 | `c3ff0ba7` | TransductionWorkflowsCDK | mainline | enableautoclose workflow on smgs prod | 2 |

---

*Report generated on 2026-05-06. Data sourced from code.amazon.com and taskei.amazon.dev.*
