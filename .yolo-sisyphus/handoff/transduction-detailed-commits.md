# Detailed Commit History (since 2024-01-01)

Author: sdeugoue | Non-merge commits only

## TransductionLambda (208 commits)

---COMMIT---
Hash: 7c6db0d5
Date: 2026-05-06
Subject: fix(maps): Add PRE_DRAFT to MapsState enum for Sauron integration
Body: cr: https://code.amazon.com/reviews/CR-272531561

---COMMIT---
Hash: d4ed8259
Date: 2026-04-09
Subject: Emit SummarySectionCount CloudWatch metric after LLM summary parsing
Body: Emit the number of sections parsed from the LLM response as a CloudWatch
metric (SummarySectionCount) in the Transduction/LLMSummary namespace.
This enables alarming on summaries with 0 sections.

Issue: https://taskei.amazon.dev/tasks/OpRes-EMEA-268

cr: https://code.amazon.com/reviews/CR-266129285

---COMMIT---
Hash: 3b59ae04
Date: 2026-03-24
Subject: Specify metapackage in RIPHelperLocal constructor
Body: cr: https://code.amazon.com/reviews/CR-262472179

---COMMIT---
Hash: 4f47da66
Date: 2026-03-20
Subject: address CR comments: use defaultdict and | None syntax
Body: - Replace Optional[int] with int | None per qbs feedback
- Replace _custom_limits dict with defaultdict for clarity per qbs feedback

cr: https://code.amazon.com/reviews/CR-260897920

---COMMIT---
Hash: a6faba81
Date: 2026-03-18
Subject: improve variable naming and type ignore
Body: cr: https://code.amazon.com/reviews/CR-260897920

---COMMIT---
Hash: b096a5b2
Date: 2026-03-17
Subject: fix mypy
Body: cr: https://code.amazon.com/reviews/CR-260897920

---COMMIT---
Hash: 5afa1fdd
Date: 2026-03-17
Subject: fix(retry_registry): Add MAPS throttling retry support
Body: Add special retry handling for maps_client.exceptions.ApiException
with HTTP 429 status code. The MAPS client is an OpenAPI-generated
client (not boto3), so it cannot use the existing boto3 event hook
mechanism to raise typed exceptions like polymer._429.

Instead, introduce a new _special_limits registry that maps exception
types to callable handlers, allowing fine-grained retry logic based
on exception instance attributes (e.g. HTTP status code).

MapsApiException with status 429 now gets 10 retries (same as other
throttling exceptions), while other MAPS errors (404, 403, 500) fall
through to DEFAULT_MAX_RETRIES = 3.

The _special_limits dict is designed to be easily extensible for
future OpenAPI client exceptions that need status-code-based retry
logic.

sim: https://t.corp.amazon.com/V2143159337

cr: https://code.amazon.com/reviews/CR-260897920

---COMMIT---
Hash: 9b5238c0
Date: 2026-03-18
Subject: remove caching on sts client
Body: cr: https://code.amazon.com/reviews/CR-261132274

---COMMIT---
Hash: 26908fe0
Date: 2026-03-17
Subject: fix(utils): use RIPHelperLocal in region_to_partition to handle unknown partitions
Body: botocore's EndpointResolver does not know about new/isolated partitions
such as aws-iso-g (ap-isog-east-1), causing UnknownRegionError when the
pipeline CR tracker processes pipelines that deploy to that region.

Replace the botocore-based implementation with RIPHelperLocal backed by
RIPDataAllSQLite, which is the authoritative source for all AWS regions
and already a declared dependency (RIPPythonHelperLocal + RIPDataAllSQLite
in Config). Add a docstring warning that this function cannot be called
from Lambda handlers since RIPDataAllSQLite is stripped from the package.

Add unit tests covering aws, aws-cn, aws-us-gov, aws-iso-g partitions
and an error case for unknown regions.

sim: https://t.corp.amazon.com/V2143630178

cr: https://code.amazon.com/reviews/CR-260878889

---COMMIT---
Hash: 1500cc6f
Date: 2026-03-16
Subject: fix(llm_summary): fix ExpiredToken error in Slack client by moving get_slack_channels_client back inside persona loop
Body: The Slack client was pre-fetched before the persona loop in d857f429,
storing self.sts_client (permanently cached via functools.cache) across
the full worker lifetime. When the assumed-role credentials used to
build that STS client expired after ~1 hour, subsequent calls to
assume_role for the Slack session failed with ExpiredToken.

Fix: move get_slack_channels_client() back inside the persona loop,
deriving slack_client from default strategy's include_slack flag.
This ensures a fresh STS client is used on each task execution,
avoiding the credential expiry issue.

sim: https://t.corp.amazon.com/V2139440103

cr: https://code.amazon.com/reviews/CR-260646117

---COMMIT---
Hash: d929a160
Date: 2026-03-16
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-260600480

---COMMIT---
Hash: ce6263ee
Date: 2026-03-16
Subject: remove unecessary comments
Body: 
---COMMIT---
Hash: df618188
Date: 2026-03-16
Subject: fix(retry_registry): Add botocore.ReadTimeoutError and ConnectTimeoutError to retry limits
Body: RetryRegistry only mapped urllib3.exceptions.ReadTimeoutError to 10
retries. However, botocore wraps urllib3 timeouts into its own distinct
exception types (botocore.exceptions.ReadTimeoutError and
botocore.exceptions.ConnectTimeoutError) which were not present in the
registry.

When BaseTask.retry() calls RetryRegistry.get_retry_limit(exc) with a
botocore.ReadTimeoutError, the exact-type dict lookup returned None,
causing the fallback to DEFAULT_MAX_RETRIES=3 instead of 10. This was
observed in production when the Bedrock streaming endpoint
(invoke-with-response-stream) raised a 60s read timeout ??? the task was
only retried 3 times before cutting a ticket.

Fix: explicitly register botocore.exceptions.ReadTimeoutError and
botocore.exceptions.ConnectTimeoutError with a retry limit of 10.
Add test coverage for both new exception types.

sim: https://t.corp.amazon.com/V2139453187

cr: https://code.amazon.com/reviews/CR-260600480

---COMMIT---
Hash: 93f9e475
Date: 2026-03-10
Subject: monkey patch sqs put sqs method
Body: cr: https://code.amazon.com/reviews/CR-259075773

---COMMIT---
Hash: 859d4398
Date: 2026-03-06
Subject: CR comment
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: e1a35da0
Date: 2026-03-06
Subject: handle comments
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 1c97818b
Date: 2026-03-06
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 3f804a4b
Date: 2026-03-06
Subject: Isolate caches across multiple clients
Body: 
---COMMIT---
Hash: f4e45693
Date: 2026-03-06
Subject: fix cache mechanism
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 8760de1b
Date: 2026-03-05
Subject: add docstring
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 64cdf406
Date: 2026-03-05
Subject: generalize boto3 client method
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 18807797
Date: 2026-03-05
Subject: remove test
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 9609369e
Date: 2026-03-04
Subject: fix base task tests
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: aa84fc4c
Date: 2026-03-03
Subject: remove test
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: af1d59d2
Date: 2026-03-03
Subject: fix dict key value fetch
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 6ba3ec88
Date: 2026-03-03
Subject: add tests
Body: 
---COMMIT---
Hash: 89ba2b6f
Date: 2026-03-03
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-257708051

---COMMIT---
Hash: 2e53c609
Date: 2026-03-03
Subject: cache get_sauron_team_configuration
Body: 
---COMMIT---
Hash: d4de3a81
Date: 2026-03-05
Subject: Revert CTA deletion mechanism when value doesn't match allowed options
Body: Previously, when a CTA value didn't match allowed options, the code would
add it to custom_fields_remove to delete it from Sauron. This behavior is
no longer needed.

Changed to simply log and ignore invalid CTA values instead of actively
removing them, reverting to the behavior before commit 6e5fe35.

Related: https://t.corp.amazon.com/V2125684626/

cr: https://code.amazon.com/reviews/CR-258215421

---COMMIT---
Hash: b29215b7
Date: 2026-03-03
Subject: message group id truncation
Body: cr: https://code.amazon.com/reviews/CR-257529480

---COMMIT---
Hash: 6b09714d
Date: 2026-03-03
Subject: fix test
Body: cr: https://code.amazon.com/reviews/CR-257529480

---COMMIT---
Hash: da0506c0
Date: 2026-03-03
Subject: Simplify: use self.workflow_name directly for MessageGroupId
Body: cr: https://code.amazon.com/reviews/CR-257529480

---COMMIT---
Hash: ec4a7b80
Date: 2026-03-03
Subject: Use workflow_name for MessageGroupId instead of forced_workflow_name
Body: Address CR feedback to use self.workflow_name which is set at runtime
and provides the actual workflow name for the task execution context.

cr: https://code.amazon.com/reviews/CR-257529480

---COMMIT---
Hash: 68922a08
Date: 2026-03-02
Subject: Enable SQS Fair Queues for workflow task distribution
Body: Implement SQS Fair Queues to prevent noisy neighbor issues where one workflow floods the celery queue and starves others.

Changes:
- Add SqsFairQueueMixin that injects MessageGroupId into SQS messages
- Update BaseTask to include SqsFairQueueMixin in the mixin chain
- Add comprehensive unit tests for the new mixin

The mixin automatically activates on SQS brokers and uses forced_workflow_name or task name as the MessageGroupId. This enables SQS to distribute messages fairly across different workflows without any consumer changes or throughput limitations.

cr: https://code.amazon.com/reviews/CR-257529480

---COMMIT---
Hash: 4df30497
Date: 2026-03-02
Subject: Add tests for polymer client rate limiting disabled
Body: cr: https://code.amazon.com/reviews/CR-257504614

---COMMIT---
Hash: 950714e3
Date: 2026-03-02
Subject: Disable rate limiting for polymer_client
Body: cr: https://code.amazon.com/reviews/CR-257504614

---COMMIT---
Hash: 5878c4c7
Date: 2026-02-25
Subject: Fix N/A value Q&A response override
Body: cr: https://code.amazon.com/reviews/CR-256425357

---COMMIT---
Hash: 0105191d
Date: 2026-02-24
Subject: Reapply "q_anda : complete migration"
Body: This reverts commit d6a01ecad002e04fb03689187ad9b8a9e3d005d8.

cr: https://code.amazon.com/reviews/CR-256155631

---COMMIT---
Hash: d6a01eca
Date: 2026-02-20
Subject: Revert "q_anda : complete migration"
Body: This reverts commits from CR-254673752:
- 1bd172d3 fix tests
- 6fa9b62b filetr only custom thread messages created on new infra
- 42eeeb49 fix migration gap on q&a workflow

cr: https://code.amazon.com/reviews/CR-255358074

---COMMIT---
Hash: 1bd172d3
Date: 2026-02-18
Subject: fix tests
Body: cr: https://code.amazon.com/reviews/CR-254673752

---COMMIT---
Hash: 6fa9b62b
Date: 2026-02-18
Subject: filetr only custom thread messages created on new infra
Body: 
---COMMIT---
Hash: 42eeeb49
Date: 2026-02-18
Subject: fix migration gap on q&a workflow
Body: cr: https://code.amazon.com/reviews/CR-254673752

---COMMIT---
Hash: a8b904e0
Date: 2026-02-12
Subject: improvements on enriched sauron services workflows
Body: cr: https://code.amazon.com/reviews/CR-253535822

---COMMIT---
Hash: e4bfc7bf
Date: 2026-02-12
Subject: Implement Transduction V2 involved-services enrichment workflows
Body: cr: https://code.amazon.com/reviews/CR-252242545

---COMMIT---
Hash: 07afb2b7
Date: 2026-02-11
Subject: Load AWS credentials on personal stage
Body: cr: https://code.amazon.com/reviews/CR-253308207

---COMMIT---
Hash: 3fe8ccb2
Date: 2026-02-06
Subject: log thread_name and user_type values in skip message
Body: cr: https://code.amazon.com/reviews/CR-252250906

---COMMIT---
Hash: e00b806c
Date: 2026-02-06
Subject: refactor: inline filtering logic into main workflow function
Body: cr: https://code.amazon.com/reviews/CR-252250906

---COMMIT---
Hash: 905905b9
Date: 2026-02-06
Subject: [TransductionLambda] Re-enable start_sauron_comments_llm_workflow with employee filter
Body: cr: https://code.amazon.com/reviews/CR-252250906

---COMMIT---
Hash: b396dcd6
Date: 2026-02-05
Subject: remove workflow
Body: cr: https://code.amazon.com/reviews/CR-252059646

---COMMIT---
Hash: d8bf7d54
Date: 2026-02-05
Subject: disable start_sauron_comments_llm_workflow
Body: cr: https://code.amazon.com/reviews/CR-252059646

---COMMIT---
Hash: a8de390f
Date: 2026-02-04
Subject: Trigger LLM workflows on comments and action item updates
Body: cr: https://code.amazon.com/reviews/CR-249872559

---COMMIT---
Hash: 8768ae28
Date: 2026-01-16
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-247794934

---COMMIT---
Hash: 2758353a
Date: 2026-01-16
Subject: add bedrock counter function
Body: 
---COMMIT---
Hash: 9e103eeb
Date: 2026-01-16
Subject: fix(bedrock): include usecase_prompt in model selection
Body: Model selection in get_model_and_flags_for_content was only considering
prompt_items for token counting, causing incorrect model selection when
usecase_prompt was used instead.

Changes:
- Add usecase_prompt parameter to get_model_and_flags_for_content
- Pass usecase_prompt to count_tokens for accurate token estimation
- Update fallback logic to consider usecase_prompt in character estimation
- Update all callers to use named parameters for clarity
- Add test coverage for usecase_prompt scenarios

This fixes the issue where workflows using usecase_prompt would not
benefit from automatic model selection based on input size.

Fixes: https://t.corp.amazon.com/V2059498983
Related: https://code.amazon.com/reviews/CR-247308905

---COMMIT---
Hash: fa0b98c2
Date: 2026-01-16
Subject: fix lambda suffix on replay script
Body: cr: https://code.amazon.com/reviews/CR-247785452

---COMMIT---
Hash: 92b268a7
Date: 2026-01-15
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-247580974

---COMMIT---
Hash: e6653460
Date: 2026-01-15
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-247580974

---COMMIT---
Hash: c21c6e7d
Date: 2026-01-15
Subject: remove unecessary condition
Body: 
---COMMIT---
Hash: c517c6b4
Date: 2026-01-15
Subject: fix: update tickety model and autoclose workflow for Pydantic v2 Identity type
Body: Pydantic v2 automatically converts dicts matching the Identity model structure
to Identity objects when parsing TicketEventMessage. Updated the model to
explicitly type last_resolved_by as Optional[Identity] instead of Optional[Any],
and updated autoclose_sev3 workflow to access Identity attributes directly
instead of using dict .get() methods.

Changes:
- tickety.py: Changed last_resolved_by type from Optional[Any] to Optional[Identity]
- autoclose_sev3.py: Access Identity.value and Identity.namespace directly

https://issues.amazon.com/issues/TRANSDUCTION-XXXX

cr: https://code.amazon.com/reviews/CR-247580974

---COMMIT---
Hash: 74c42026
Date: 2026-01-13
Subject: use primary_item["type"] instead of  primary_item.get("type", "")
Body: cr: https://code.amazon.com/reviews/CR-247139303

---COMMIT---
Hash: 34a44444
Date: 2026-01-13
Subject: early return on  akid enrichment workflow
Body: cr: https://code.amazon.com/reviews/CR-247139303

---COMMIT---
Hash: 6ff9c819
Date: 2026-01-13
Subject: fix(sev2_downgrade): improve LLM prompt to ensure JSON-only output
Body: - Add explicit JSON-only instructions to EVALUATION_PROMPT_TEMPLATE
- Prevent LLM from including explanatory text before JSON response
- Fixes parsing errors in sev2_downgrade_automation workflow

SIM: https://t.corp.amazon.com/V2070524564

cr: https://code.amazon.com/reviews/CR-247073340

---COMMIT---
Hash: 3565f9bc
Date: 2026-01-13
Subject: fix(taskification): Use dynamic model selection for large content
Body: Apply same fix as CR-246101164 to handle 'Input is too long for requested model' error in taskification workflow.

- Import get_model_and_flags_for_content function
- Use dynamic model selection based on content size
- Add model, additional_flags, and estimated_input_tokens to BedrockInput

Fixes: https://t.corp.amazon.com/V2070564108

cr: https://code.amazon.com/reviews/CR-247112664

---COMMIT---
Hash: 4d325c9a
Date: 2026-01-12
Subject: fix: update ARIMA models and tests
Body: - Fix type annotations in ARIMA models
- Update corresponding test cases

cr: https://code.amazon.com/reviews/CR-246913129

---COMMIT---
Hash: 2292af17
Date: 2026-01-09
Subject: Move deduplication mechanism to workflow decorator
Body: cr: https://code.amazon.com/reviews/CR-245825893

---COMMIT---
Hash: bb641b85
Date: 2025-12-24
Subject: remove TooManyRequestsException form DONT_AUTO_RETRY_SAURON_EXCEPTIONS
Body: cr: https://code.amazon.com/reviews/CR-242730844

---COMMIT---
Hash: a65e8b9d
Date: 2025-12-22
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-242730844

---COMMIT---
Hash: 80f8e1f0
Date: 2025-12-22
Subject: put too many requests exception in the list of client exceptions
Body: 
---COMMIT---
Hash: 5990be78
Date: 2025-12-22
Subject: move too many requests exception
Body: cr: https://code.amazon.com/reviews/CR-242730844

---COMMIT---
Hash: 6fe3bbd0
Date: 2025-12-22
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-242730844

---COMMIT---
Hash: 0c016a1d
Date: 2025-12-22
Subject: move too many reqeusts exception to common.py
Body: 
---COMMIT---
Hash: 2d6ac3bb
Date: 2025-12-22
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-242730844

---COMMIT---
Hash: 29bee00c
Date: 2025-12-22
Subject: set tps to 1 on polymer get cr details
Body: 
---COMMIT---
Hash: 86488070
Date: 2025-12-22
Subject: fix test
Body: cr: https://code.amazon.com/reviews/CR-242769065

---COMMIT---
Hash: ca615798
Date: 2025-12-22
Subject: reduce max retries on throttling exceptions
Body: cr: https://code.amazon.com/reviews/CR-242769065

---COMMIT---
Hash: bec7d0a2
Date: 2025-12-22
Subject: disable stick key on maps prioritization workflow
Body: cr: https://code.amazon.com/reviews/CR-242769065

---COMMIT---
Hash: f24f55fd
Date: 2025-12-19
Subject: CR suggestions
Body: cr: https://code.amazon.com/reviews/CR-241942290

---COMMIT---
Hash: 418cab1a
Date: 2025-12-19
Subject: remove type ignore
Body: cr: https://code.amazon.com/reviews/CR-241942290

---COMMIT---
Hash: 0ca6db16
Date: 2025-12-18
Subject: rate limiter tests with mocks
Body: cr: https://code.amazon.com/reviews/CR-241942290

---COMMIT---
Hash: 2cf6927d
Date: 2025-12-17
Subject: udpate lock manager tests
Body: cr: https://code.amazon.com/reviews/CR-241743914

---COMMIT---
Hash: a61fcc1b
Date: 2025-12-17
Subject: remove unit tests on lock manager
Body: cr: https://code.amazon.com/reviews/CR-241743914

---COMMIT---
Hash: 027871b8
Date: 2025-12-17
Subject: remove python-lupa dependency
Body: SIM: https://taskei.amazon.dev/tasks/OpRes-EMEA-87
cr: https://code.amazon.com/reviews/CR-241743914

---COMMIT---
Hash: 4e181657
Date: 2025-12-04
Subject: use better mechanism to extract ticket id form url
Body: cr: https://code.amazon.com/reviews/CR-239033406

---COMMIT---
Hash: 231a81d6
Date: 2025-12-04
Subject: use url parser
Body: cr: https://code.amazon.com/reviews/CR-239033406

---COMMIT---
Hash: 3580b0db
Date: 2025-12-04
Subject: extract ticket id from link
Body: SIM: https://t.corp.amazon.com/V2022814501
cr: https://code.amazon.com/reviews/CR-239033406

---COMMIT---
Hash: 1c8cf07f
Date: 2025-12-02
Subject: enable round robin on Q&A
Body: SIM: https://t.corp.amazon.com/V2021692846
cr: https://code.amazon.com/reviews/CR-238623984

---COMMIT---
Hash: 5e21daa3
Date: 2025-12-01
Subject: disable fedramp workflow on  transduction v2
Body: cr: https://code.amazon.com/reviews/CR-238394940

---COMMIT---
Hash: 46f31f29
Date: 2025-12-01
Subject: increase soft time limit on tak executions
Body: cr: https://code.amazon.com/reviews/CR-238358397

---COMMIT---
Hash: 7d10790c
Date: 2025-11-27
Subject: add max tokens in estimated tokens heuristic
Body: cr: https://code.amazon.com/reviews/CR-237662337

---COMMIT---
Hash: c56e8483
Date: 2025-11-27
Subject: fallback to claude 4 model when input is too long
Body: SIM: https://t.corp.amazon.com/V2015876388
cr: https://code.amazon.com/reviews/CR-237662337

---COMMIT---
Hash: b2a50aa1
Date: 2025-11-25
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-237194923

---COMMIT---
Hash: ef781436
Date: 2025-11-25
Subject: fix metrics on autoclose workflow
Body: 
---COMMIT---
Hash: 1a02956f
Date: 2025-11-24
Subject: add metrics to autoclose sev3 workflow
Body: SIM: https://taskei.amazon.dev/tasks/TransductionWorkflows-173
cr: https://code.amazon.com/reviews/CR-236989089

---COMMIT---
Hash: b9868be8
Date: 2025-11-20
Subject: Revert "introduce 5 min delay on llm workflow trigger delivery"
Body: This reverts commit e30fd69f4777f2706645a288ed9975d43a19f191.

cr: https://code.amazon.com/reviews/CR-236136853

---COMMIT---
Hash: e30fd69f
Date: 2025-11-19
Subject: introduce 5 min delay on llm workflow trigger delivery
Body: cr: https://code.amazon.com/reviews/CR-235914774

---COMMIT---
Hash: fcf506df
Date: 2025-11-10
Subject: disable on bedrock calls with prompt items
Body: cr: https://code.amazon.com/reviews/CR-233836323

---COMMIT---
Hash: 43c6011e
Date: 2025-11-10
Subject: Enable round robin by default
Body: cr: https://code.amazon.com/reviews/CR-233836323

---COMMIT---
Hash: 7a96ac29
Date: 2025-11-04
Subject: format and typing
Body: cr: https://code.amazon.com/reviews/CR-231604946

---COMMIT---
Hash: 629f04d2
Date: 2025-11-03
Subject: move clients hook setup to separate file
Body: cr: https://code.amazon.com/reviews/CR-231604946

---COMMIT---
Hash: dbc8421c
Date: 2025-11-03
Subject: refactor bedrock mixin to have single method for registering hooks
Body: cr: https://code.amazon.com/reviews/CR-231604946

---COMMIT---
Hash: 14c1366d
Date: 2025-11-03
Subject: move bedrock client to separate mixin
Body: cr: https://code.amazon.com/reviews/CR-231604946

---COMMIT---
Hash: 95bf125b
Date: 2025-10-31
Subject: move boto3 clients to base task and add monitoring hook to boto3 clients
Body: cr: https://code.amazon.com/reviews/CR-231604946

---COMMIT---
Hash: abf78fa9
Date: 2025-10-31
Subject: add aftercall error hook for extended quota boto3 clients
Body: cr: https://code.amazon.com/reviews/CR-231604946

---COMMIT---
Hash: 56fb2fa4
Date: 2025-11-03
Subject: log sauron alias on llm summary start
Body: cr: https://code.amazon.com/reviews/CR-232184816

---COMMIT---
Hash: 348d4921
Date: 2025-10-28
Subject: fix tests
Body: cr: https://code.amazon.com/reviews/CR-230936548

---COMMIT---
Hash: df8b3585
Date: 2025-10-28
Subject: put default account tag dimension on bedrock token usage metric
Body: cr: https://code.amazon.com/reviews/CR-230936548

---COMMIT---
Hash: d41fd414
Date: 2025-10-28
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-230936548

---COMMIT---
Hash: 2dc67f18
Date: 2025-10-28
Subject: enable bedrock round robin on multiple workflows
Body: 
---COMMIT---
Hash: 12b716a8
Date: 2025-10-24
Subject: round robin scheduling on service quota accounts
Body: cr: https://code.amazon.com/reviews/CR-229659049

---COMMIT---
Hash: f0c7f8a7
Date: 2025-10-17
Subject: format
Body: SIM: https://t.corp.amazon.com/V1963740571
cr: https://code.amazon.com/reviews/CR-228587429

---COMMIT---
Hash: 6e774b21
Date: 2025-10-17
Subject: fetch opreation playbooks on sauron ingestion event
Body: 
---COMMIT---
Hash: 31eab56e
Date: 2025-10-08
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-226647759

---COMMIT---
Hash: 6586aa1d
Date: 2025-10-08
Subject: Change sauron priority to  medium
Body: 
---COMMIT---
Hash: 101c0704
Date: 2025-10-08
Subject: avoid writing summary only on cloudsec tenant in prod
Body: cr: https://code.amazon.com/reviews/CR-226569018

---COMMIT---
Hash: f2502e84
Date: 2025-10-07
Subject: use custom metrics logger
Body: cr: https://code.amazon.com/reviews/CR-226374232

---COMMIT---
Hash: c1a475b1
Date: 2025-10-03
Subject: use optional sauron action items fetcher on question section compute content.
Body: cr: https://code.amazon.com/reviews/CR-225561781

---COMMIT---
Hash: 9f9933a8
Date: 2025-10-02
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-225332632

---COMMIT---
Hash: a1ae89d1
Date: 2025-10-02
Subject: create summary parser only when persona is structured
Body: 
---COMMIT---
Hash: 8169834b
Date: 2025-10-02
Subject: use custom parser on transduction v2 llm summary
Body: cr: https://code.amazon.com/reviews/CR-225304911

---COMMIT---
Hash: ec10a609
Date: 2025-10-01
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-225119337

---COMMIT---
Hash: 89413e26
Date: 2025-10-01
Subject: fix lint
Body: 
---COMMIT---
Hash: e69dba4d
Date: 2025-10-01
Subject: replace metrics logger
Body: cr: https://code.amazon.com/reviews/CR-225119337

---COMMIT---
Hash: c2d35f76
Date: 2025-10-01
Subject: push  LLM summary SLA metrics and disable sauron update in prod
Body: cr: https://code.amazon.com/reviews/CR-225119337

---COMMIT---
Hash: 1a621252
Date: 2025-09-19
Subject: use sauron typed dict on tests
Body: cr: https://code.amazon.com/reviews/CR-222553742

---COMMIT---
Hash: 8edc3228
Date: 2025-09-19
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-222553742

---COMMIT---
Hash: b69d3eb4
Date: 2025-09-19
Subject: filter saurons without primary items
Body: 
---COMMIT---
Hash: bbab3e77
Date: 2025-09-11
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-220893533

---COMMIT---
Hash: b972182b
Date: 2025-09-11
Subject: emit usage metric after boto3 call
Body: 
---COMMIT---
Hash: 027759ea
Date: 2025-09-16
Subject: disable bedrock rate limit
Body: cr: https://code.amazon.com/reviews/CR-221835120

---COMMIT---
Hash: 182e0e58
Date: 2025-09-15
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-221659255

---COMMIT---
Hash: 07795783
Date: 2025-09-15
Subject: fix LLM summary workflow
Body: cr: https://code.amazon.com/reviews/CR-221659255

---COMMIT---
Hash: b4cbf2bd
Date: 2025-09-11
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-220887336

---COMMIT---
Hash: 9dfb53f4
Date: 2025-09-11
Subject: disable metrics event handler
Body: 
---COMMIT---
Hash: 1a25d17b
Date: 2025-09-11
Subject: emit usage metric only after boto3 call
Body: cr: https://code.amazon.com/reviews/CR-220863039

---COMMIT---
Hash: 5990605c
Date: 2025-09-10
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-220581033

---COMMIT---
Hash: 5ae5dfbf
Date: 2025-09-10
Subject: fix src imports
Body: 
---COMMIT---
Hash: ee37083a
Date: 2025-09-09
Subject: Onboard Maxis API and add fallback mechanism on llm summary workflow
Body: SIM: https://sim.amazon.com/issues/transduction-1978
cr: https://code.amazon.com/reviews/CR-219164389

---COMMIT---
Hash: c63b1c68
Date: 2025-09-03
Subject: add test
Body: cr: https://code.amazon.com/reviews/CR-219117774

---COMMIT---
Hash: 76d4e5ee
Date: 2025-09-03
Subject: Handle resource not found exception on embargo notification
Body: SIM: https://t.corp.amazon.com/V1920812185
cr: https://code.amazon.com/reviews/CR-219117774

---COMMIT---
Hash: 3a24b814
Date: 2025-09-01
Subject: fix env vars
Body: cr: https://code.amazon.com/reviews/CR-218739570

---COMMIT---
Hash: b93d10ed
Date: 2025-09-01
Subject: Use  SortifySettingsRepository in  sortify_process_single_sauron
Body: SIM: https://t.corp.amazon.com/V1918634390
cr: https://code.amazon.com/reviews/CR-218728390

---COMMIT---
Hash: ec6cf79c
Date: 2025-09-01
Subject: keep secret names consistent across all stages and partitions
Body: cr: https://code.amazon.com/reviews/CR-218693412

---COMMIT---
Hash: 149da7e5
Date: 2025-09-01
Subject: fix secret names
Body: cr: https://code.amazon.com/reviews/CR-218664887

---COMMIT---
Hash: 801a4d20
Date: 2025-08-20
Subject: update tenant config
Body: cr: https://code.amazon.com/reviews/CR-216221347

---COMMIT---
Hash: 276b6263
Date: 2025-08-20
Subject: Fix autoclose workfllow
Body: SIM: https://sim.amazon.com/issues/transduction-1927
cr: https://code.amazon.com/reviews/CR-216221347

---COMMIT---
Hash: 00e98eb2
Date: 2025-08-20
Subject: push cloudwatch metrics from LLM summary workflow
Body: cr: https://code.amazon.com/reviews/CR-215999401

---COMMIT---
Hash: f5d7d756
Date: 2025-08-19
Subject: fix import
Body: cr: https://code.amazon.com/reviews/CR-215946550

---COMMIT---
Hash: edc33b74
Date: 2025-08-18
Subject: remove use of slack channels client when not necessary
Body: cr: https://code.amazon.com/reviews/CR-215070423

---COMMIT---
Hash: ffa04cef
Date: 2025-08-14
Subject: enable slack channels on transduction v2
Body: SIM: https://sim.amazon.com/issues/transduction-1984
cr: https://code.amazon.com/reviews/CR-214735400

---COMMIT---
Hash: 0124a7a7
Date: 2025-08-13
Subject: fix hard coded account on legacy overwrite
Body: cr: https://code.amazon.com/reviews/CR-214691519

---COMMIT---
Hash: 8d0ed895
Date: 2025-08-13
Subject: move context builder configuration to prompt configuration
Body: SIM: https://sim.amazon.com/issues/transduction-1985
cr: https://code.amazon.com/reviews/CR-214476898

---COMMIT---
Hash: 0d512c0a
Date: 2025-08-12
Subject: cr: https://code.amazon.com/reviews/CR-213751439
Body: SIM: https://sim.amazon.com/issues/transduction-1976

overwrite legacy summary on cloudsec tenant

---COMMIT---
Hash: da7a5739
Date: 2025-08-08
Subject: remove dependency on DDB on logdive condition in llm summary
Body: SIM: https://sim.amazon.com/issues/transduction-1972
cr: https://code.amazon.com/reviews/CR-213679166

---COMMIT---
Hash: f9603986
Date: 2025-08-07
Subject: Parse boolean attributes from Q&A before updating sauron
Body: cr: https://code.amazon.com/reviews/CR-213476863

---COMMIT---
Hash: 6642b3a9
Date: 2025-08-06
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-212984067

---COMMIT---
Hash: f54ebcac
Date: 2025-08-06
Subject: fix cloudwatch metrics
Body: 
---COMMIT---
Hash: 283ce0c1
Date: 2025-08-06
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-212984067

---COMMIT---
Hash: 1f0370a7
Date: 2025-08-06
Subject: unit test  lock managers and revert unecessary changes
Body: 
---COMMIT---
Hash: 15939197
Date: 2025-08-05
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-212984067

---COMMIT---
Hash: a38ca6da
Date: 2025-08-05
Subject: Implement blocking and non blocking mode for concurrency decorator
Body: cr: https://code.amazon.com/reviews/CR-212984067

---COMMIT---
Hash: a2137a69
Date: 2025-08-04
Subject: lint
Body: SIM: https://sim.amazon.com/issues/transduction-1971
cr: https://code.amazon.com/reviews/CR-212984067

---COMMIT---
Hash: b2c9a22a
Date: 2025-08-04
Subject: limit concurrency on llm summary task
Body: 
---COMMIT---
Hash: 2d553b8f
Date: 2025-07-31
Subject: fix rate limiter
Body: cr: https://code.amazon.com/reviews/CR-212024987

---COMMIT---
Hash: 8f6460fd
Date: 2025-07-31
Subject: remove unused variable
Body: cr: https://code.amazon.com/reviews/CR-211998368

---COMMIT---
Hash: ad853a4c
Date: 2025-07-31
Subject: improve rate limiter
Body: 
---COMMIT---
Hash: fbdadd9e
Date: 2025-07-30
Subject: SIM: https://sim.amazon.com/issues/transduction-1948 cr: https://code.amazon.com/reviews/CR-211553386
Body: commit: 966c2ce1a89742c360430d9c919867043053c488
Author: Serge Deugoue <sdeugoue@amazon.fr>
Date: 2025-07-29T14:49:06.000Z

update bedrock token usage calculation

---COMMIT---
Hash: 4ff32fdf
Date: 2025-07-29
Subject: remove worklog update from llm summary
Body: SIM: https://t.corp.amazon.com/V1877538579
cr: https://code.amazon.com/reviews/CR-211573387

---COMMIT---
Hash: 7aea970c
Date: 2025-07-29
Subject: commit: 62535ca753846af3b24da30910739e2b5886385e Author: Serge Deugoue <sdeugoue@amazon.fr> Date: 2025-07-28T12:52:04.000Z
Body: handle unauthorized tickets on llm summary workflow

cr: https://code.amazon.com/reviews/CR-211299988

---COMMIT---
Hash: fd5ac617
Date: 2025-07-25
Subject: remove direct sauron client calls from ingestion tasks
Body: cr: https://code.amazon.com/reviews/CR-210535850

---COMMIT---
Hash: ca302315
Date: 2025-07-25
Subject: use celery task to update sauron on embargo early alert workflow
Body: cr: https://code.amazon.com/reviews/CR-210697972

---COMMIT---
Hash: 918d3bdf
Date: 2025-07-24
Subject: add missing enum values to TicketEventActionAttribute
Body: cr: https://code.amazon.com/reviews/CR-210537199

---COMMIT---
Hash: 0eaf67fc
Date: 2025-07-24
Subject: cr: https://code.amazon.com/reviews/CR-210470140
Body: fix embargo_notification_lifts workflow

---COMMIT---
Hash: 5c75f489
Date: 2025-07-24
Subject: fix sauron call in embargo_early_alert workflow
Body: cr: https://code.amazon.com/reviews/CR-210456060

---COMMIT---
Hash: 331bf247
Date: 2025-07-24
Subject: cr: https://code.amazon.com/reviews/CR-210451328
Body: add missing enum value on tickety event definition

---COMMIT---
Hash: a02eaeaf
Date: 2025-07-23
Subject: update seachembargo to use sauron search task
Body: cr: https://code.amazon.com/reviews/CR-210237786

---COMMIT---
Hash: 367cbc80
Date: 2025-07-17
Subject: update limit quota for bedrock claude 3.7
Body: cr: https://code.amazon.com/reviews/CR-209025334

---COMMIT---
Hash: 9af4adb7
Date: 2025-07-04
Subject: make workflow names lowercase
Body: cr: https://code.amazon.com/reviews/CR-206353054

---COMMIT---
Hash: 64550d55
Date: 2025-07-04
Subject: enable LLM summary on  transduction test tenant
Body: cr: https://code.amazon.com/reviews/CR-206353054

---COMMIT---
Hash: d1262b09
Date: 2025-07-04
Subject: Fix autoclose sev3 workflow
Body: cr: https://code.amazon.com/reviews/CR-206359803

---COMMIT---
Hash: cec18946
Date: 2025-07-03
Subject: Implement LLM summary  on transduction workflows
Body: cr: https://code.amazon.com/reviews/CR-204270944

---COMMIT---
Hash: 4d8ab7e0
Date: 2025-07-03
Subject: raise error when mapping is added but prompt config module does not exist
Body: cr: https://code.amazon.com/reviews/CR-205921277

---COMMIT---
Hash: e677bf04
Date: 2025-07-02
Subject: LLM summary helper configurability
Body: cr: https://code.amazon.com/reviews/CR-205757981

---COMMIT---
Hash: d08649bd
Date: 2025-06-18
Subject: attribute extraction timestamp
Body: cr: https://code.amazon.com/reviews/CR-203038925

---COMMIT---
Hash: 4266bd68
Date: 2025-06-18
Subject: Use transduction workflows service account in outbound topic ARN
Body: cr: https://code.amazon.com/reviews/CR-203004756

---COMMIT---
Hash: e539f24c
Date: 2025-06-18
Subject: handle timestamps on attribute extraction
Body: cr: https://code.amazon.com/reviews/CR-202974350

---COMMIT---
Hash: a6125354
Date: 2025-06-16
Subject: handle attributes without actions
Body: cr: https://code.amazon.com/reviews/CR-202579005

---COMMIT---
Hash: f045f4fe
Date: 2025-06-16
Subject: include custom attributes from LLM only if format is valid
Body: cr: https://code.amazon.com/reviews/CR-201540503

---COMMIT---
Hash: f40a6e38
Date: 2025-06-13
Subject: reschedule task when rate limit hits and remove maximum retries by default on rate limit decorators
Body: cr: https://code.amazon.com/reviews/CR-200595023

---COMMIT---
Hash: 56e2fc0a
Date: 2025-06-13
Subject: increase token budget on LLM workflows
Body: cr: https://code.amazon.com/reviews/CR-201969304

---COMMIT---
Hash: 7ed4afa9
Date: 2025-06-13
Subject: Avoid updating next on call state when current state is dropped or empty
Body: cr: https://code.amazon.com/reviews/CR-201769802

---COMMIT---
Hash: 138cade6
Date: 2025-06-06
Subject: Prevent rate limit ttl from being reset  if the key exists
Body: cr: https://code.amazon.com/reviews/CR-200491001

---COMMIT---
Hash: 3f2e5c26
Date: 2025-06-05
Subject: rate limiter improvements and bedrock cloudwatch metrics
Body: cr: https://code.amazon.com/reviews/CR-200319764

---COMMIT---
Hash: b8939d87
Date: 2025-06-05
Subject: Fix rate limiter
Body: cr: https://code.amazon.com/reviews/CR-200271658

---COMMIT---
Hash: 9d12eef5
Date: 2025-06-03
Subject: separate bedrock token usage and rpm usage
Body: cr: https://code.amazon.com/reviews/CR-199856893

---COMMIT---
Hash: c4690163
Date: 2025-06-02
Subject: Add bedrock task and ratelimiting with usage
Body: cr: https://code.amazon.com/reviews/CR-198219148

---COMMIT---
Hash: 85319948
Date: 2025-05-19
Subject: global rate limit for celery tasks
Body: cr: https://code.amazon.com/reviews/CR-196274423

---COMMIT---
Hash: 76b6c5d7
Date: 2025-05-12
Subject: fix send slack messages from celery workers
Body: cr: https://code.amazon.com/reviews/CR-194877955

---COMMIT---
Hash: bf11bf64
Date: 2025-05-06
Subject: implement autoclose sev3 workflow on transduction
Body: CR: https://code.amazon.com/reviews/CR-191869287

---COMMIT---
Hash: 0dbaf008
Date: 2025-05-02
Subject: exclude problematic sauron from sortify sauron search query
Body: cr: https://code.amazon.com/reviews/CR-193491360

---COMMIT---
Hash: 8ad6bea3
Date: 2025-04-29
Subject: handle case when action item has no tags
Body: cr: https://code.amazon.com/reviews/CR-192819307

---COMMIT---
Hash: 6e220b56
Date: 2025-04-10
Subject: use epoxy engage to create tickets in cloudops pred automation and log dive automation
Body: cr: https://code.amazon.com/reviews/CR-187664742

---COMMIT---
Hash: d1390bda
Date: 2025-04-08
Subject: remove  get cti in resolver group handler
Body: cr: https://code.amazon.com/reviews/CR-188427992

---COMMIT---
Hash: 2a507a3f
Date: 2025-04-04
Subject: Cleanup try catch on create t corp ticket lambda
Body: cr: https://code.amazon.com/reviews/CR-187850929

---COMMIT---
Hash: d3a36d21
Date: 2025-04-03
Subject: use epoxy engage client on wrong team automation workflow
Body: cr: https://code.amazon.com/reviews/CR-184458845

---COMMIT---
Hash: 82c5f474
Date: 2025-03-05
Subject: add epoxy engage client
Body: cr: https://code.amazon.com/reviews/CR-180668414

---COMMIT---
Hash: 2b4246a3
Date: 2025-02-26
Subject: Revert "Add Epoxy engage client with replacement for glass API routes on epoxy ticketing"
Body: This reverts commit 772867a44355fb4dfc5f22eb812ea350308e9de7.

---COMMIT---
Hash: 772867a4
Date: 2025-02-26
Subject: Add Epoxy engage client with replacement for glass API routes on epoxy ticketing
Body: cr: https://code.amazon.com/reviews/CR-180469572

---COMMIT---
Hash: 5bd5256a
Date: 2025-02-03
Subject: move update sauron to handler method and add custom exception for CR access denied cr: https://code.amazon.com/reviews/CR-173942186
Body: 


## TransductionWorkflowsCDK (76 commits)

---COMMIT---
Hash: b7a3e79
Date: 2026-04-10
Subject: Upgrade empty sections composite alarm severity to SEV2.5
Body: cr: https://code.amazon.com/reviews/CR-266410613

---COMMIT---
Hash: a69ff75
Date: 2026-04-09
Subject: Set empty sections composite alarm severity to SEV3 for initial deployment
Body: cr: https://code.amazon.com/reviews/CR-266129285

---COMMIT---
Hash: 8f55066
Date: 2026-04-09
Subject: Add CloudWatch alarm and composite alarm for LLM summary 0 sections
Body: Add per-tenant SummarySectionCount alarm (Minimum < 1 over 3x5min) and
a composite alarm aggregating all tenants. Add dashboard widget showing
section count over time.

Issue: https://taskei.amazon.dev/tasks/OpRes-EMEA-268

cr: https://code.amazon.com/reviews/CR-266129285

---COMMIT---
Hash: c6024d1
Date: 2026-03-20
Subject: Remove aws-it-security tenant to unblock deployments
Body: Tenant is no longer needed. Orphaned resources from a failed first deployment
cause CREATE_FAILED on every retry, rolling back the entire stack.

cr: https://code.amazon.com/reviews/CR-261592592

---COMMIT---
Hash: 5a424d5
Date: 2026-03-20
Subject: Rename aws-it-security tenant to aws-it-security-2
Body: The previous deployment created orphaned resources (log groups, DynamoDB table)
under the aws-it-security name. CloudFormation cannot re-create resources that
already exist, causing CREATE_FAILED on every subsequent deployment attempt and
rolling back the entire stack.

Renaming to aws-it-security-2 so the new tenant gets fresh resource names that
don't collide with the orphans.

---COMMIT---
Hash: 3491ad2
Date: 2026-03-20
Subject: Reduce ECS max capacity from 65 to 30 to prevent deployment failures due to unavailable IPs on tenant subnets
Body: Reduced PROD ECS_TASK_MAX_CAPACITY from 65 to 30 to mitigate deployment
failures caused by IP exhaustion on tenant subnets during high traffic.
Will be reverted to 65 once action item
https://sauron.security.aws.dev/r/action-item/69bd350ef52ddf605ba8bb67
is resolved.

Issue: https://t.corp.amazon.com/V2146072509

cr: https://code.amazon.com/reviews/CR-261597289

---COMMIT---
Hash: b1ace72
Date: 2026-03-16
Subject: update account name
Body: cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: ebdfaf7
Date: 2026-03-13
Subject: update comments
Body: cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: ef34c9d
Date: 2026-03-13
Subject: update account
Body: cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: 88c6f89
Date: 2026-03-13
Subject: update role name
Body: cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: 1856248
Date: 2026-03-13
Subject: update role name
Body: cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: fd7e0d0
Date: 2026-03-13
Subject: Trust entire account 831926624570 in QAndADDBReadOnlyRole
Body: Simplify trust policy from AccountPrincipal+ArnEquals condition
to plain AccountPrincipal. This trusts the whole 831926624570
account rather than a specific role ARN, giving more flexibility.

cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: 0f7aa95
Date: 2026-03-13
Subject: Fix test tenant-stack name for non-AWS partition test case
Body: cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: cb431bc
Date: 2026-03-13
Subject: Restrict QAndADDBReadOnlyRole to AWS partition and fix trust policy
Body: - Guard condition now requires cloudsec + prod + AwsPartition.AWS
- Trust policy uses AccountPrincipal + aws:PrincipalArn condition
- Fix test assertion: CDK synthesizes AccountPrincipal as Fn::Join
  so verify Condition directly instead of matching Principal.AWS string
- Add test for non-AWS partition (AWS_CN) case

cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: a3734ff
Date: 2026-03-13
Subject: Fix QAndADDBReadOnlyRole trust policy to survive role recreation
Body: Replace ArnPrincipal with AccountPrincipal + aws:PrincipalArn condition.
ArnPrincipal resolves to role unique ID at creation time and breaks if
the principal role is deleted and recreated. The condition-based approach
evaluates the ARN string at request time and survives role recreation.

cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: d80ab42
Date: 2026-03-12
Subject: Add QAndADDBReadOnlyRole for cloudsec prod Q&A DDB read access
Body: Create a plain IAM role with a trust policy allowing
arn:aws:iam::831926624570:role/cloudsec-scheduled-runbooks-role
to assume it. The role grants read access to the attributes-datastore
DynamoDB table. Role is only created for the cloudsec tenant on prod.

Related task: https://taskei.amazon.dev/tasks/OpRes-EMEA-252

cr: https://code.amazon.com/reviews/CR-259334482

---COMMIT---
Hash: 5ab5c99
Date: 2026-03-10
Subject: use proper aggregation
Body: cr: https://code.amazon.com/reviews/CR-259308735

---COMMIT---
Hash: 1b804d5
Date: 2026-03-10
Subject: Add latency widgets to dashboard
Body: cr: https://code.amazon.com/reviews/CR-259308735

---COMMIT---
Hash: 690d503
Date: 2026-03-09
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-259061217

---COMMIT---
Hash: 41971bf
Date: 2026-03-09
Subject: Fix personal stack
Body: 
---COMMIT---
Hash: 753c95b
Date: 2026-02-25
Subject: onboard assets tenant
Body: cr: https://code.amazon.com/reviews/CR-256410447

---COMMIT---
Hash: c6d1a5b
Date: 2026-02-27
Subject: Remove temporary value on ESC
Body: cr: https://code.amazon.com/reviews/CR-256877686

---COMMIT---
Hash: 8b24358
Date: 2026-02-26
Subject: Fix CFN cross stack reference removal for ESC partition only
Body: Reintroduce the export of tenants config bucket encryption key ARN
with a condition to only enable it for AWS_EUSC partition. This
prevents the fix from being overridden in other partitions while
ensuring ESC deployments work correctly.

cr: https://code.amazon.com/reviews/CR-256665078

---COMMIT---
Hash: 8e5ac90
Date: 2026-02-25
Subject: Add partition condition for Ingestion Lambda DLQ check approval step
Body: Only add the Ingestion Lambda DLQ check approval step for AWS and CN regions where alarms are available. Skip for other partitions like EUSC.

cr: https://code.amazon.com/reviews/CR-256397973

---COMMIT---
Hash: 48b2c6e
Date: 2026-02-23
Subject: Replace alam blockers with aproval steps
Body: cr: https://code.amazon.com/reviews/CR-255097863

---COMMIT---
Hash: 9b50770
Date: 2026-02-18
Subject: Add pipeline alarm blockers to gate prod promotion
Body: cr: https://code.amazon.com/reviews/CR-254586093

---COMMIT---
Hash: 4c0987b
Date: 2026-02-12
Subject: format
Body: cr: https://code.amazon.com/reviews/CR-253535822

---COMMIT---
Hash: c68bbc3
Date: 2026-02-12
Subject: enable enriched sauron services on cloudsec tenant
Body: cr: https://code.amazon.com/reviews/CR-253535822

---COMMIT---
Hash: e6b4157
Date: 2026-02-12
Subject: enable enriched sauron services workflow on pipeline test
Body: cr: https://code.amazon.com/reviews/CR-252242545

---COMMIT---
Hash: 152977a
Date: 2026-01-15
Subject: fix: add suffix to EventBridge rule names to resolve stack migration conflicts
Body: CR-247127036 moved EventBridge rules to a different stack, causing
deployment failures on beta due to AlreadyExists errors. Adding a
suffix allows CloudFormation to create new rules in the target stack
while old rules are cleaned up.

cr: https://code.amazon.com/reviews/CR-247542707

---COMMIT---
Hash: 46f3f19
Date: 2026-01-15
Subject: fix: add suffix to EventBridge rule names to avoid conflict during stack migration
Body: The rules were moved to a different stack in CR-247127036, causing
name conflicts during deployment. Adding a suffix allows CloudFormation
to create new rules in the target stack while the old ones are cleaned up.

cr: https://code.amazon.com/reviews/CR-247540757

---COMMIT---
Hash: b5b2231
Date: 2026-01-14
Subject: Revert "refactor(lambda): convert all Lambda functions to Docker container images"
Body: This reverts commit 5bdefaaa860710c58f2d928359492e48e16c4de0.

cr: https://code.amazon.com/reviews/CR-247400783

---COMMIT---
Hash: cb066e2
Date: 2026-01-14
Subject: Revert "build: add TransductionWorkflowsLambdaImageBuild to pipeline autobuild"
Body: This reverts commit 7d3987c5bb727647564a5239a4a1a38f6e5bab1c.

---COMMIT---
Hash: b8b6117
Date: 2026-01-14
Subject: Split OnCall role inline policy into managed policies
Body: - Split large inline policy into 4 managed policies to avoid 10240 char limit
- Organized by purpose: Compute, Messaging, Data, Infrastructure
- Each policy stays under 6144 char managed policy limit

cr: https://code.amazon.com/reviews/CR-247335410

---COMMIT---
Hash: c8d1cc7
Date: 2025-12-23
Subject: re enable link pace to sauron workflow
Body: cr: https://code.amazon.com/reviews/CR-242989449

---COMMIT---
Hash: e055947
Date: 2025-11-17
Subject: enable LLM summary on cloudsec
Body: cr: https://code.amazon.com/reviews/CR-235446675

---COMMIT---
Hash: 9616d20
Date: 2025-10-28
Subject: service quota accounts enabled on cloudsec
Body: cr: https://code.amazon.com/reviews/CR-230941719

---COMMIT---
Hash: 0b95ce7
Date: 2025-10-16
Subject: remove circuit breaker on flower and metrics
Body: cr: https://code.amazon.com/reviews/CR-228411333

---COMMIT---
Hash: b491b16
Date: 2025-10-15
Subject: disable appsec one click workflow on transduction test tenant
Body: cr: https://code.amazon.com/reviews/CR-228130606

---COMMIT---
Hash: 5cc8793
Date: 2025-09-24
Subject: reduce name and email length
Body: cr: https://code.amazon.com/reviews/CR-223370699

---COMMIT---
Hash: 0d4c35b
Date: 2025-09-24
Subject: add service quota accounts on transduction test
Body: cr: https://code.amazon.com/reviews/CR-223370699

---COMMIT---
Hash: 197da87
Date: 2025-09-24
Subject: fix tenant account stack
Body: cr: https://code.amazon.com/reviews/CR-223370699

---COMMIT---
Hash: 83b8b17
Date: 2025-09-24
Subject: fix sortify management role
Body: 
---COMMIT---
Hash: f397b33
Date: 2025-09-23
Subject: separate tenant quota stack and add quota accounts to service principal
Body: cr: https://code.amazon.com/reviews/CR-223370699

---COMMIT---
Hash: 29b391a
Date: 2025-09-23
Subject: create tenant service quota accounts
Body: cr: https://code.amazon.com/reviews/CR-223370699

---COMMIT---
Hash: ae59894
Date: 2025-09-03
Subject: re enable llm summary workflow  on cloudsec beta
Body: cr: https://code.amazon.com/reviews/CR-219164389

---COMMIT---
Hash: ab66b03
Date: 2025-09-01
Subject: fix env vars on ECS workers
Body: cr: https://code.amazon.com/reviews/CR-218739570

---COMMIT---
Hash: bd7f8fd
Date: 2025-09-01
Subject: add default value and remove v2 on metric name
Body: cr: https://code.amazon.com/reviews/CR-218685975

---COMMIT---
Hash: c3ff0ba
Date: 2025-08-29
Subject: enableautoclose workflow on smgs prod
Body: cr: https://code.amazon.com/reviews/CR-218106870

---COMMIT---
Hash: f3a6a6d
Date: 2025-08-28
Subject: re-enable autoclose on smgs
Body: cr: https://code.amazon.com/reviews/CR-217953660

---COMMIT---
Hash: 1a395ea
Date: 2025-08-28
Subject: disable llm summary on cloudsec beta
Body: cr: https://code.amazon.com/reviews/CR-217948760

---COMMIT---
Hash: 7707eac
Date: 2025-08-28
Subject: remove dimension and change metric name on task killed
Body: cr: https://code.amazon.com/reviews/CR-217928701

---COMMIT---
Hash: 5da78c7
Date: 2025-08-28
Subject: fix SMGS teannt team id on sauron
Body: cr: https://code.amazon.com/reviews/CR-217921744

---COMMIT---
Hash: 001e4d5
Date: 2025-08-28
Subject: disable autoclose on smgs
Body: cr: https://code.amazon.com/reviews/CR-217906647

---COMMIT---
Hash: 953760d
Date: 2025-08-28
Subject: provide a new name to new task killed alarm
Body: cr: https://code.amazon.com/reviews/CR-217905313

---COMMIT---
Hash: 885a58b
Date: 2025-08-28
Subject: fix smgs team id
Body: cr: https://code.amazon.com/reviews/CR-217877935

---COMMIT---
Hash: 7bfbe3b
Date: 2025-08-27
Subject: enable autoclose on SMGS beta
Body: cr: https://code.amazon.com/reviews/CR-217675188

---COMMIT---
Hash: 5ebb3b5
Date: 2025-08-19
Subject: Fix access to sauron channels role
Body: cr: https://code.amazon.com/reviews/CR-215963011

---COMMIT---
Hash: 63aaa63
Date: 2025-08-18
Subject: fix permissions on worker and oncall roles
Body: cr: https://code.amazon.com/reviews/CR-215070423

---COMMIT---
Hash: f12a839
Date: 2025-08-14
Subject: Revert "Grant read/write access to secrets to oncall role"
Body: This reverts commit 86db82bc36ab743fd27e7778c03067a35dc1ab01.

cr: https://code.amazon.com/reviews/CR-214984788

---COMMIT---
Hash: 86db82b
Date: 2025-08-14
Subject: Grant read/write access to secrets to oncall role
Body: cr: https://code.amazon.com/reviews/CR-214963872

---COMMIT---
Hash: 52b785c
Date: 2025-08-14
Subject: enable llm  workflows on cloudsec beta
Body: SIM: https://t.corp.amazon.com/V1897319123
cr: https://code.amazon.com/reviews/CR-214961628

---COMMIT---
Hash: bb446e5
Date: 2025-08-14
Subject: Slack managed channels and enable LLM summary on cloudsec beta
Body: SIM: https://sim.amazon.com/issues/transduction-1984
cr: https://code.amazon.com/reviews/CR-214735400

---COMMIT---
Hash: 69ad1fa
Date: 2025-08-08
Subject: add trust policy to cloudsec tenant to assume transduction v1 lambda role
Body: cr: https://code.amazon.com/reviews/CR-213751439

---COMMIT---
Hash: 610f2f8
Date: 2025-08-08
Subject: Grant read access to ddb tables to oncall role
Body: SIM: https://sim.amazon.com/issues/transduction-1965
cr: https://code.amazon.com/reviews/CR-213523819

---COMMIT---
Hash: ce1ee34
Date: 2025-07-30
Subject: fix app config policy on oncall role
Body: SIM: https://t.corp.amazon.com/V1879137848
cr: https://code.amazon.com/reviews/CR-211761492

---COMMIT---
Hash: d8f5d46
Date: 2025-07-29
Subject: fix on call role permissions
Body: cr: https://code.amazon.com/reviews/CR-211528792

---COMMIT---
Hash: aa9ff44
Date: 2025-07-25
Subject: remove default secret value
Body: cr: https://code.amazon.com/reviews/CR-210737990

---COMMIT---
Hash: acd0dde
Date: 2025-07-25
Subject: create sevice account secrets  from CDK
Body: cr: https://code.amazon.com/reviews/CR-210716739

---COMMIT---
Hash: 7e3a727
Date: 2025-07-24
Subject: enable  embargo_notify_lifts on cloudsec tenant
Body: cr: https://code.amazon.com/reviews/CR-210470140

---COMMIT---
Hash: c81b5f1
Date: 2025-07-24
Subject: add  embargo_early_alert  workflow config  and enable on cloudsec tenant
Body: cr: https://code.amazon.com/reviews/CR-210456060

---COMMIT---
Hash: 549a90a
Date: 2025-07-23
Subject: provide appconfig permission to oncall role
Body: cr: https://code.amazon.com/reviews/CR-210066680

---COMMIT---
Hash: 05c7937
Date: 2025-07-21
Subject: increase evaluation period for ECS max capacity alarm
Body: cr: https://code.amazon.com/reviews/CR-209836263

---COMMIT---
Hash: 6c5df16
Date: 2025-06-27
Subject: rename llm summary workflow
Body: cr: https://code.amazon.com/reviews/CR-204270944

---COMMIT---
Hash: f6cc914
Date: 2025-06-25
Subject: enable llm summary on transduction test tenant
Body: cr: https://code.amazon.com/reviews/CR-204270944

---COMMIT---
Hash: b5f44bb
Date: 2025-05-06
Subject: provide read access to secrets manager to the worker
Body: cr: https://code.amazon.com/reviews/CR-191869287

