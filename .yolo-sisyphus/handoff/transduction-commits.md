# Commits by sdeugoue in Transduction Workspace

**Date range:** 2024-01-01 to present (2026-05-11)

## Summary

| Repository | Commit Count |
|---|---|
| TransductionLambda | 208 |
| TransductionWorkflowsCDK | 76 |
| TransductionTests | 16 |
| SauronLlmAttributesConfiguration | 3 |
| **Total** | **303** |

---

## TransductionLambda (208 commits)

7c6db0d5 2026-05-06 fix(maps): Add PRE_DRAFT to MapsState enum for Sauron integration
d4ed8259 2026-04-09 Emit SummarySectionCount CloudWatch metric after LLM summary parsing
3b59ae04 2026-03-24 Specify metapackage in RIPHelperLocal constructor
4f47da66 2026-03-20 address CR comments: use defaultdict and | None syntax
a6faba81 2026-03-18 improve variable naming and type ignore
b096a5b2 2026-03-17 fix mypy
5afa1fdd 2026-03-17 fix(retry_registry): Add MAPS throttling retry support
9b5238c0 2026-03-18 remove caching on sts client
26908fe0 2026-03-17 fix(utils): use RIPHelperLocal in region_to_partition to handle unknown partitions
1500cc6f 2026-03-16 fix(llm_summary): fix ExpiredToken error in Slack client by moving get_slack_channels_client back inside persona loop
d929a160 2026-03-16 format
ce6263ee 2026-03-16 remove unecessary comments
df618188 2026-03-16 fix(retry_registry): Add botocore.ReadTimeoutError and ConnectTimeoutError to retry limits
93f9e475 2026-03-10 monkey patch sqs put sqs method
859d4398 2026-03-06 CR comment
e1a35da0 2026-03-06 handle comments
1c97818b 2026-03-06 format
3f804a4b 2026-03-06 Isolate caches across multiple clients
f4e45693 2026-03-06 fix cache mechanism
8760de1b 2026-03-05 add docstring
64cdf406 2026-03-05 generalize boto3 client method
18807797 2026-03-05 remove test
9609369e 2026-03-04 fix base task tests
aa84fc4c 2026-03-03 remove test
af1d59d2 2026-03-03 fix dict key value fetch
6ba3ec88 2026-03-03 add tests
89ba2b6f 2026-03-03 format
2e53c609 2026-03-03 cache get_sauron_team_configuration
d4de3a81 2026-03-05 Revert CTA deletion mechanism when value doesn't match allowed options
b29215b7 2026-03-03 message group id truncation
6b09714d 2026-03-03 fix test
da0506c0 2026-03-03 Simplify: use self.workflow_name directly for MessageGroupId
ec4a7b80 2026-03-03 Use workflow_name for MessageGroupId instead of forced_workflow_name
68922a08 2026-03-02 Enable SQS Fair Queues for workflow task distribution
4df30497 2026-03-02 Add tests for polymer client rate limiting disabled
950714e3 2026-03-02 Disable rate limiting for polymer_client
5878c4c7 2026-02-25 Fix N/A value Q&A response override
0105191d 2026-02-24 Reapply "q_anda : complete migration"
d6a01eca 2026-02-20 Revert "q_anda : complete migration"
1bd172d3 2026-02-18 fix tests
6fa9b62b 2026-02-18 filetr only custom thread messages created on new infra
42eeeb49 2026-02-18 fix migration gap on q&a workflow
a8b904e0 2026-02-12 improvements on enriched sauron services workflows
e4bfc7bf 2026-02-12 Implement Transduction V2 involved-services enrichment workflows
07afb2b7 2026-02-11 Load AWS credentials on personal stage
3fe8ccb2 2026-02-06 log thread_name and user_type values in skip message
e00b806c 2026-02-06 refactor: inline filtering logic into main workflow function
905905b9 2026-02-06 [TransductionLambda] Re-enable start_sauron_comments_llm_workflow with employee filter
b396dcd6 2026-02-05 remove workflow
d8bf7d54 2026-02-05 disable start_sauron_comments_llm_workflow
a8de390f 2026-02-04 Trigger LLM workflows on comments and action item updates
8768ae28 2026-01-16 format
2758353a 2026-01-16 add bedrock counter function
9e103eeb 2026-01-16 fix(bedrock): include usecase_prompt in model selection
fa0b98c2 2026-01-16 fix lambda suffix on replay script
92b268a7 2026-01-15 format
e6653460 2026-01-15 format
c21c6e7d 2026-01-15 remove unecessary condition
c517c6b4 2026-01-15 fix: update tickety model and autoclose workflow for Pydantic v2 Identity type
74c42026 2026-01-13 use primary_item["type"] instead of  primary_item.get("type", "")
34a44444 2026-01-13 early return on  akid enrichment workflow
6ff9c819 2026-01-13 fix(sev2_downgrade): improve LLM prompt to ensure JSON-only output
3565f9bc 2026-01-13 fix(taskification): Use dynamic model selection for large content
4d325c9a 2026-01-12 fix: update ARIMA models and tests
2292af17 2026-01-09 Move deduplication mechanism to workflow decorator
bb641b85 2025-12-24 remove TooManyRequestsException form DONT_AUTO_RETRY_SAURON_EXCEPTIONS
a65e8b9d 2025-12-22 format
80f8e1f0 2025-12-22 put too many requests exception in the list of client exceptions
5990be78 2025-12-22 move too many requests exception
6fe3bbd0 2025-12-22 format
0c016a1d 2025-12-22 move too many reqeusts exception to common.py
2d6ac3bb 2025-12-22 format
29bee00c 2025-12-22 set tps to 1 on polymer get cr details
86488070 2025-12-22 fix test
ca615798 2025-12-22 reduce max retries on throttling exceptions
bec7d0a2 2025-12-22 disable stick key on maps prioritization workflow
f24f55fd 2025-12-19 CR suggestions
418cab1a 2025-12-19 remove type ignore
0ca6db16 2025-12-18 rate limiter tests with mocks
2cf6927d 2025-12-17 udpate lock manager tests
a61fcc1b 2025-12-17 remove unit tests on lock manager
027871b8 2025-12-17 remove python-lupa dependency
4e181657 2025-12-04 use better mechanism to extract ticket id form url
231a81d6 2025-12-04 use url parser
3580b0db 2025-12-04 extract ticket id from link
1c8cf07f 2025-12-02 enable round robin on Q&A
5e21daa3 2025-12-01 disable fedramp workflow on  transduction v2
46f31f29 2025-12-01 increase soft time limit on tak executions
7d10790c 2025-11-27 add max tokens in estimated tokens heuristic
c56e8483 2025-11-27 fallback to claude 4 model when input is too long
b2a50aa1 2025-11-25 format
ef781436 2025-11-25 fix metrics on autoclose workflow
1a02956f 2025-11-24 add metrics to autoclose sev3 workflow
b9868be8 2025-11-20 Revert "introduce 5 min delay on llm workflow trigger delivery"
e30fd69f 2025-11-19 introduce 5 min delay on llm workflow trigger delivery
fcf506df 2025-11-10 disable on bedrock calls with prompt items
43c6011e 2025-11-10 Enable round robin by default
7a96ac29 2025-11-04 format and typing
629f04d2 2025-11-03 move clients hook setup to separate file
dbc8421c 2025-11-03 refactor bedrock mixin to have single method for registering hooks
14c1366d 2025-11-03 move bedrock client to separate mixin
95bf125b 2025-10-31 move boto3 clients to base task and add monitoring hook to boto3 clients
abf78fa9 2025-10-31 add aftercall error hook for extended quota boto3 clients
56fb2fa4 2025-11-03 log sauron alias on llm summary start
348d4921 2025-10-28 fix tests
df8b3585 2025-10-28 put default account tag dimension on bedrock token usage metric
d41fd414 2025-10-28 format
2dc67f18 2025-10-28 enable bedrock round robin on multiple workflows
12b716a8 2025-10-24 round robin scheduling on service quota accounts
f0c7f8a7 2025-10-17 format
6e774b21 2025-10-17 fetch opreation playbooks on sauron ingestion event
31eab56e 2025-10-08 format
6586aa1d 2025-10-08 Change sauron priority to  medium
101c0704 2025-10-08 avoid writing summary only on cloudsec tenant in prod
f2502e84 2025-10-07 use custom metrics logger
c1a475b1 2025-10-03 use optional sauron action items fetcher on question section compute content.
9f9933a8 2025-10-02 format
a1ae89d1 2025-10-02 create summary parser only when persona is structured
8169834b 2025-10-02 use custom parser on transduction v2 llm summary
ec10a609 2025-10-01 format
89413e26 2025-10-01 fix lint
e69dba4d 2025-10-01 replace metrics logger
c2d35f76 2025-10-01 push  LLM summary SLA metrics and disable sauron update in prod
1a621252 2025-09-19 use sauron typed dict on tests
8edc3228 2025-09-19 format
b69d3eb4 2025-09-19 filter saurons without primary items
bbab3e77 2025-09-11 format
b972182b 2025-09-11 emit usage metric after boto3 call
027759ea 2025-09-16 disable bedrock rate limit
182e0e58 2025-09-15 format
07795783 2025-09-15 fix LLM summary workflow
b4cbf2bd 2025-09-11 format
9dfb53f4 2025-09-11 disable metrics event handler
1a25d17b 2025-09-11 emit usage metric only after boto3 call
5990605c 2025-09-10 format
5ae5dfbf 2025-09-10 fix src imports
ee37083a 2025-09-09 Onboard Maxis API and add fallback mechanism on llm summary workflow
c63b1c68 2025-09-03 add test
76d4e5ee 2025-09-03 Handle resource not found exception on embargo notification
3a24b814 2025-09-01 fix env vars
b93d10ed 2025-09-01 Use  SortifySettingsRepository in  sortify_process_single_sauron
ec6cf79c 2025-09-01 keep secret names consistent across all stages and partitions
149da7e5 2025-09-01 fix secret names
801a4d20 2025-08-20 update tenant config
276b6263 2025-08-20 Fix autoclose workfllow
00e98eb2 2025-08-20 push cloudwatch metrics from LLM summary workflow
f5d7d756 2025-08-19 fix import
edc33b74 2025-08-18 remove use of slack channels client when not necessary
ffa04cef 2025-08-14 enable slack channels on transduction v2
0124a7a7 2025-08-13 fix hard coded account on legacy overwrite
8d0ed895 2025-08-13 move context builder configuration to prompt configuration
0d512c0a 2025-08-12 cr: https://code.amazon.com/reviews/CR-213751439
da7a5739 2025-08-08 remove dependency on DDB on logdive condition in llm summary
f9603986 2025-08-07 Parse boolean attributes from Q&A before updating sauron
6642b3a9 2025-08-06 format
f54ebcac 2025-08-06 fix cloudwatch metrics
283ce0c1 2025-08-06 format
1f0370a7 2025-08-06 unit test  lock managers and revert unecessary changes
15939197 2025-08-05 format
a38ca6da 2025-08-05 Implement blocking and non blocking mode for concurrency decorator
a2137a69 2025-08-04 lint
b2c9a22a 2025-08-04 limit concurrency on llm summary task
2d553b8f 2025-07-31 fix rate limiter
8f6460fd 2025-07-31 remove unused variable
ad853a4c 2025-07-31 improve rate limiter
fbdadd9e 2025-07-30 SIM: https://sim.amazon.com/issues/transduction-1948 cr: https://code.amazon.com/reviews/CR-211553386
4ff32fdf 2025-07-29 remove worklog update from llm summary
7aea970c 2025-07-29 commit: 62535ca753846af3b24da30910739e2b5886385e Author: Serge Deugoue <sdeugoue@amazon.fr> Date: 2025-07-28T12:52:04.000Z
fd5ac617 2025-07-25 remove direct sauron client calls from ingestion tasks
ca302315 2025-07-25 use celery task to update sauron on embargo early alert workflow
918d3bdf 2025-07-24 add missing enum values to TicketEventActionAttribute
0eaf67fc 2025-07-24 cr: https://code.amazon.com/reviews/CR-210470140
5c75f489 2025-07-24 fix sauron call in embargo_early_alert workflow
331bf247 2025-07-24 cr: https://code.amazon.com/reviews/CR-210451328
a02eaeaf 2025-07-23 update seachembargo to use sauron search task
367cbc80 2025-07-17 update limit quota for bedrock claude 3.7
9af4adb7 2025-07-04 make workflow names lowercase
64550d55 2025-07-04 enable LLM summary on  transduction test tenant
d1262b09 2025-07-04 Fix autoclose sev3 workflow
cec18946 2025-07-03 Implement LLM summary  on transduction workflows
4d8ab7e0 2025-07-03 raise error when mapping is added but prompt config module does not exist
e677bf04 2025-07-02 LLM summary helper configurability
d08649bd 2025-06-18 attribute extraction timestamp
4266bd68 2025-06-18 Use transduction workflows service account in outbound topic ARN
e539f24c 2025-06-18 handle timestamps on attribute extraction
a6125354 2025-06-16 handle attributes without actions
f045f4fe 2025-06-16 include custom attributes from LLM only if format is valid
f40a6e38 2025-06-13 reschedule task when rate limit hits and remove maximum retries by default on rate limit decorators
56e2fc0a 2025-06-13 increase token budget on LLM workflows
7ed4afa9 2025-06-13 Avoid updating next on call state when current state is dropped or empty
138cade6 2025-06-06 Prevent rate limit ttl from being reset  if the key exists
3f2e5c26 2025-06-05 rate limiter improvements and bedrock cloudwatch metrics
b8939d87 2025-06-05 Fix rate limiter
9d12eef5 2025-06-03 separate bedrock token usage and rpm usage
c4690163 2025-06-02 Add bedrock task and ratelimiting with usage
85319948 2025-05-19 global rate limit for celery tasks
76b6c5d7 2025-05-12 fix send slack messages from celery workers
bf11bf64 2025-05-06 implement autoclose sev3 workflow on transduction
0dbaf008 2025-05-02 exclude problematic sauron from sortify sauron search query
8ad6bea3 2025-04-29 handle case when action item has no tags
6e220b56 2025-04-10 use epoxy engage to create tickets in cloudops pred automation and log dive automation
d1390bda 2025-04-08 remove  get cti in resolver group handler
2a507a3f 2025-04-04 Cleanup try catch on create t corp ticket lambda
d3a36d21 2025-04-03 use epoxy engage client on wrong team automation workflow
82c5f474 2025-03-05 add epoxy engage client
2b4246a3 2025-02-26 Revert "Add Epoxy engage client with replacement for glass API routes on epoxy ticketing"
772867a4 2025-02-26 Add Epoxy engage client with replacement for glass API routes on epoxy ticketing
5bd5256a 2025-02-03 move update sauron to handler method and add custom exception for CR access denied cr: https://code.amazon.com/reviews/CR-173942186

---

## TransductionWorkflowsCDK (76 commits)

b7a3e79 2026-04-10 Upgrade empty sections composite alarm severity to SEV2.5
a69ff75 2026-04-09 Set empty sections composite alarm severity to SEV3 for initial deployment
8f55066 2026-04-09 Add CloudWatch alarm and composite alarm for LLM summary 0 sections
c6024d1 2026-03-20 Remove aws-it-security tenant to unblock deployments
5a424d5 2026-03-20 Rename aws-it-security tenant to aws-it-security-2
3491ad2 2026-03-20 Reduce ECS max capacity from 65 to 30 to prevent deployment failures due to unavailable IPs on tenant subnets
b1ace72 2026-03-16 update account name
ebdfaf7 2026-03-13 update comments
ef34c9d 2026-03-13 update account
88c6f89 2026-03-13 update role name
1856248 2026-03-13 update role name
fd7e0d0 2026-03-13 Trust entire account 831926624570 in QAndADDBReadOnlyRole
0f7aa95 2026-03-13 Fix test tenant-stack name for non-AWS partition test case
cb431bc 2026-03-13 Restrict QAndADDBReadOnlyRole to AWS partition and fix trust policy
a3734ff 2026-03-13 Fix QAndADDBReadOnlyRole trust policy to survive role recreation
d80ab42 2026-03-12 Add QAndADDBReadOnlyRole for cloudsec prod Q&A DDB read access
5ab5c99 2026-03-10 use proper aggregation
1b804d5 2026-03-10 Add latency widgets to dashboard
690d503 2026-03-09 format
41971bf 2026-03-09 Fix personal stack
753c95b 2026-02-25 onboard assets tenant
c6d1a5b 2026-02-27 Remove temporary value on ESC
8b24358 2026-02-26 Fix CFN cross stack reference removal for ESC partition only
8e5ac90 2026-02-25 Add partition condition for Ingestion Lambda DLQ check approval step
48b2c6e 2026-02-23 Replace alam blockers with aproval steps
9b50770 2026-02-18 Add pipeline alarm blockers to gate prod promotion
4c0987b 2026-02-12 format
c68bbc3 2026-02-12 enable enriched sauron services on cloudsec tenant
e6b4157 2026-02-12 enable enriched sauron services workflow on pipeline test
152977a 2026-01-15 fix: add suffix to EventBridge rule names to resolve stack migration conflicts
46f3f19 2026-01-15 fix: add suffix to EventBridge rule names to avoid conflict during stack migration
b5b2231 2026-01-14 Revert "refactor(lambda): convert all Lambda functions to Docker container images"
cb066e2 2026-01-14 Revert "build: add TransductionWorkflowsLambdaImageBuild to pipeline autobuild"
b8b6117 2026-01-14 Split OnCall role inline policy into managed policies
c8d1cc7 2025-12-23 re enable link pace to sauron workflow
e055947 2025-11-17 enable LLM summary on cloudsec
9616d20 2025-10-28 service quota accounts enabled on cloudsec
0b95ce7 2025-10-16 remove circuit breaker on flower and metrics
b491b16 2025-10-15 disable appsec one click workflow on transduction test tenant
5cc8793 2025-09-24 reduce name and email length
0d4c35b 2025-09-24 add service quota accounts on transduction test
197da87 2025-09-24 fix tenant account stack
83b8b17 2025-09-24 fix sortify management role
f397b33 2025-09-23 separate tenant quota stack and add quota accounts to service principal
29b391a 2025-09-23 create tenant service quota accounts
ae59894 2025-09-03 re enable llm summary workflow  on cloudsec beta
ab66b03 2025-09-01 fix env vars on ECS workers
bd7f8fd 2025-09-01 add default value and remove v2 on metric name
c3ff0ba 2025-08-29 enableautoclose workflow on smgs prod
f3a6a6d 2025-08-28 re-enable autoclose on smgs
1a395ea 2025-08-28 disable llm summary on cloudsec beta
7707eac 2025-08-28 remove dimension and change metric name on task killed
5da78c7 2025-08-28 fix SMGS teannt team id on sauron
001e4d5 2025-08-28 disable autoclose on smgs
953760d 2025-08-28 provide a new name to new task killed alarm
885a58b 2025-08-28 fix smgs team id
7bfbe3b 2025-08-27 enable autoclose on SMGS beta
5ebb3b5 2025-08-19 Fix access to sauron channels role
63aaa63 2025-08-18 fix permissions on worker and oncall roles
f12a839 2025-08-14 Revert "Grant read/write access to secrets to oncall role"
86db82b 2025-08-14 Grant read/write access to secrets to oncall role
52b785c 2025-08-14 enable llm  workflows on cloudsec beta
bb446e5 2025-08-14 Slack managed channels and enable LLM summary on cloudsec beta
69ad1fa 2025-08-08 add trust policy to cloudsec tenant to assume transduction v1 lambda role
610f2f8 2025-08-08 Grant read access to ddb tables to oncall role
ce1ee34 2025-07-30 fix app config policy on oncall role
d8f5d46 2025-07-29 fix on call role permissions
aa9ff44 2025-07-25 remove default secret value
acd0dde 2025-07-25 create sevice account secrets  from CDK
7e3a727 2025-07-24 enable  embargo_notify_lifts on cloudsec tenant
c81b5f1 2025-07-24 add  embargo_early_alert  workflow config  and enable on cloudsec tenant
549a90a 2025-07-23 provide appconfig permission to oncall role
05c7937 2025-07-21 increase evaluation period for ECS max capacity alarm
6c5df16 2025-06-27 rename llm summary workflow
f6cc914 2025-06-25 enable llm summary on transduction test tenant
b5f44bb 2025-05-06 provide read access to secrets manager to the worker

---

## TransductionTests (16 commits)

7b07df7 2026-03-16 add test for llm summary with slack channel
031eaad 2026-02-24 fix(test): Use unique dedup ID per step in llm_q_and_a related items test
c3a86b3 2026-02-12 cr: https://code.amazon.com/reviews/CR-252242545
3c1e26b 2025-09-15 remove skip test on cloudsec
ccacb10 2025-09-10 format
5027405 2025-09-10 skip llm summary test on cloudsec
9fdbb88 2025-08-20 remove assert on worklog comment
38ce5d3 2025-08-20 format
331ebaa 2025-08-20 autoclose workflow integ test
5b5ef73 2025-07-04 convert workflow pytest markers to lowercase
8ccd95a 2025-07-04 add integration test for llm summary
3ea9f4e 2025-06-18 add timestamp attributes to LLM workflow test
608806d 2025-06-17 Provide context on tcket for Q&A question
2a1c6d6 2025-06-17 wait for deployment date to be set before moving forward in llm test
c7959fd 2025-06-16 handle date atrtibutes  on sauron LLM attribute extraction
5a5b44c 2025-06-12 skipping cve tests temporarily

---

## SauronLlmAttributesConfiguration (3 commits)

ede4955 2025-08-06 use log_dive_exists as a sauron team attribute
21db7d4 2025-06-18 fix incorrect type on custom attributes
dbef932 2025-06-16 Revert "fix: remove date questions"
