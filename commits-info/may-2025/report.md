# Monthly Commit Report — sdeugoue — May 2025

## Summary

- **Total Commits (merged to mainline):** 8
- **Total Code Reviews (shipped):** 6
- **Repositories:** TransductionLambda, TransductionCDK, TransductionWorkflowsCDK, SdeugoueObsidianVault
- **Linked SIM Tickets:** 4

---

## CR-1: CR-193491360 — Exclude problematic sauron from sortify sauron search query

### Metadata
| Field | Value |
|-------|-------|
| **CR URL** | https://code.amazon.com/reviews/CR-193491360 |
| **Status** | SHIPPED |
| **Category** | bugfix |
| **Created** | 2025-05-02T15:06:04Z |
| **Shipped** | 2025-05-02T15:24:42Z |
| **Approved by** | yce |
| **Package** | TransductionLambda |
| **Revisions** | 2 |

### Description
Excluding problematic sauron from sauron search query.

### Linked Ticket
| Field | Value |
|-------|-------|
| **Ticket** | V1761473923 |
| **Referenced in** | CR description |

### Commit (merged to mainline)
| Field | Value |
|-------|-------|
| **Hash** | `0dbaf0082b0da79125771b5b97fafd8a73ddf2f7` |
| **Date** | 2025-05-02T15:24:37Z |
| **Repository** | TransductionLambda (GitFarm) |
| **Branch** | mainline |
| **Message** | exclude problematic sauron from sortify sauron search query |
| **Total changes** | 11 |

### Files Changed
- `src/transduction_lambda/lib/workflows/sortify/sortify_utils.py`
- `test/lib/workflow/sortify/test_sortify_utils.py`

### Reviewers
- ayoubom, dpradier, yboufata, yce (approved)

### Human Comments Summary
No human reviewer comments on final revision (only Coverlay automated report).

---

## CR-2: CR-191869287 — Implement autoclose sev3 workflow on Transduction infrastructure

### Metadata
| Field | Value |
|-------|-------|
| **CR URL** | https://code.amazon.com/reviews/CR-191869287 |
| **Status** | SHIPPED |
| **Category** | feature |
| **Created** | 2025-05-05T16:55:33Z |
| **Shipped** | 2025-05-06T09:07:07Z |
| **Approved by** | dpradier |
| **Packages** | TransductionLambda, TransductionWorkflowsCDK |
| **Revisions** | 7 |

### Description
- Workflow addition as celery task
- CDK change: In order to be able to access the slack secret webhook url from the workers, access to secrets manager have to be granted (https://sim.amazon.com/issues/OpRes-14913)

Testing: Unit tests and manual workflow execution

### Linked Ticket: OpRes-14913
| Field | Value |
|-------|-------|
| **ID** | OpRes-14913 (D232402754) |
| **Title** | Handle Workflows using SIM events |
| **Status** | Closed |
| **Assigned Group** | AWS Security OpRes |
| **Description** | Migrate workflows using SIM events to use ticket events. Includes autoclose-sev3-saurons, cloudhound-ticket-ingestion, ord-sauron-summary-generation, and others. |

### Commits (merged to mainline)
| Hash | Date | Package | Message |
|------|------|---------|---------|
| `bf11bf649d95d3c02a328856e3f1d684ef8c4027` | 2025-05-06T09:06:58Z | TransductionLambda | implement autoclose sev3 workflow on transduction |
| `b5f44bb07b64bc3c2dc11b1ef772d67063479933` | 2025-05-06T09:07:02Z | TransductionWorkflowsCDK | provide read access to secrets manager to the worker |

### Files Changed (TransductionLambda)
- `configuration/events.yaml`
- `src/transduction_lambda/lib/util/decorators.py`
- `src/transduction_lambda/workers/base_task.py`
- `src/transduction_lambda/workers/celery_app.py`
- `src/transduction_lambda/workers/lib/polymer.py`
- `src/transduction_lambda/workers/lib/sauron.py`
- `src/transduction_lambda/workers/lib/slack.py`
- `src/transduction_lambda/workers/monitoring/tasks.py`
- `src/transduction_lambda/workers/workflow_task.py`
- `src/transduction_lambda/workers/workflows/autoclose/__init__.py`
- `src/transduction_lambda/workers/workflows/autoclose/autoclose_sev3.py`
- `test/workers/workflows/test_autoclose/test_autoclose.py`
- (and more test/workflow files)

### Files Changed (TransductionWorkflowsCDK)
- `lib/config/tenants.ts`
- `lib/config/workflows.ts`
- `lib/constructs/dns-delegation.ts`
- `lib/stacks/tenant-service-stack.ts`

### Reviewers
- ayoubom, dpradier (approved), qri, yboufata

### Human Comments Summary (key discussions)
- **ayoubom**: Multiple comments about workflow task structure, monitoring impact of subtasks, and whether base_task fields should be in WorkflowTask
- **dpradier**: Suggestions on simplifying code, using pipe syntax for celery chains, naming conventions, and enabling workflow in tenants.ts
- **yboufata**: Asked about restricting secrets access to specific ARNs
- **qri**: Suggested restricting secrets access to only specific secrets needed

---

## CR-3: CR-189273011 — Remove unused workflows

### Metadata
| Field | Value |
|-------|-------|
| **CR URL** | https://code.amazon.com/reviews/CR-189273011 |
| **Status** | SHIPPED |
| **Category** | infra |
| **Created** | 2025-05-07T08:56:06Z |
| **Shipped** | 2025-05-07T11:59:08Z |
| **Approved by** | qbs |
| **Package** | TransductionCDK |
| **Revisions** | 3 |

### Description
The following workflows and their triggers are removed as they are either not used or not relevant anymore:
- enrich_cves_from_tickets (not used)
- rb-SauronAPI-prod-5XX-Error-alarm (not used)
- opres-sev2-helper (no successful run since creation)

### Linked Ticket: OpRes-14912
| Field | Value |
|-------|-------|
| **ID** | OpRes-14912 (D232402135) |
| **Title** | Handle Unused workflows |
| **Status** | Closed |
| **Assigned Group** | AWS Security OpRes |
| **Description** | The following workflows have no significant usage over the past 2 years: enrich_cves_from_tickets, rb-SauronAPI-prod-5XX-Error-alarm, opres-sev2-helper. |

### Commits (merged to mainline)
| Hash | Date | Package | Message |
|------|------|---------|---------|
| `67c0b4b5469c09f5813af1284884df818edb140a` | 2025-05-07T11:59:05Z | TransductionCDK | remove unused workflows |
| `86e3a4e0e085924564216aab817fdd2a706c8a92` | 2025-05-07T11:59:05Z | TransductionCDK | Cancel customer satisfaction deletion |

### Files Changed
- `lib/config/eventbridge-rules.ts` (removed ~100+ lines of unused workflow rules)
- `lib/stacks/managed-workflows.ts` (removed EnrichOcasTicketsWorkflow and OpResSev2Helper instantiations)

### Reviewers
- qbs (approved)

### Human Comments Summary
- **qbs**: Asked about customer impact and deprecation process. Noted that features should be properly deprecated, not just removed.
- **sdeugoue**: Explained no successful executions in 2 years, no customer impact.

---

## CR-4: CR-194877955 — Fix send slack messages from celery workers

### Metadata
| Field | Value |
|-------|-------|
| **CR URL** | https://code.amazon.com/reviews/CR-194877955 |
| **Status** | SHIPPED |
| **Category** | bugfix |
| **Created** | 2025-05-11T11:24:51Z |
| **Shipped** | 2025-05-12T10:01:11Z |
| **Approved by** | dpradier |
| **Package** | TransductionLambda |
| **Revisions** | 3 |

### Description
Slack messages sending fails due to improper retrieval of the webhook stored on secrets manager. This is fixed in this CR.

### Commit (merged to mainline)
| Field | Value |
|-------|-------|
| **Hash** | `76b6c5d7d7fde54422ec22851db997021944f31a` |
| **Date** | 2025-05-12T10:01:07Z |
| **Repository** | TransductionLambda (GitFarm) |
| **Branch** | mainline |
| **Message** | fix send slack messages from celery workers |
| **Total changes** | 38 |

### Files Changed
- `src/transduction_lambda/workers/base_task.py` (added explicit region_name to boto3.Session)
- `src/transduction_lambda/workers/lib/slack.py` (fixed SecretString extraction, added is_prod() check)
- `test/workers/lib/test_slack.py` (updated tests for new behavior)

### Reviewers
- ayoubom, dpradier (approved), yboufata, yce

### Human Comments Summary
- **ayoubom**: Asked about region_name necessity and non-prod environment check
- **dpradier**: Suggested using is_prod() method

---

## CR-5: CR-196274423 — Global rate limit for celery tasks

### Metadata
| Field | Value |
|-------|-------|
| **CR URL** | https://code.amazon.com/reviews/CR-196274423 |
| **Status** | SHIPPED |
| **Category** | feature |
| **Created** | 2025-05-19T13:15:05Z |
| **Shipped** | 2025-05-19T14:08:06Z |
| **Approved by** | dpradier |
| **Package** | TransductionLambda |
| **Revisions** | 3 |

### Description
A Global rate limit that is worker agnostic is needed to guarantee that outgoing requests per tenant don't breach over a set threshold. Rate limiting is applied per task identifier per tenant. Rate limit added on sauron_call and _fetch_sauron (ingestion tasks).

### Linked Ticket: transduction-1722
| Field | Value |
|-------|-------|
| **ID** | transduction-1722 (D242811837) |
| **Title** | Implement global rate limiting with Elasticache on TransductionWorkflows |
| **Status** | Closed |
| **Assigned Group** | AWS Security OpRes |

### Commit (merged to mainline)
| Field | Value |
|-------|-------|
| **Hash** | `853199483a637b4136cbb909ca48e21b74015e71` |
| **Date** | 2025-05-19T14:08:02Z |
| **Repository** | TransductionLambda (GitFarm) |
| **Branch** | mainline |
| **Message** | global rate limit for celery tasks |
| **Total changes** | 1930 |

### Files Changed (key files)
- `Config` (added Python-redis, Python-fakeredis, Python-lupa dependencies)
- `src/transduction_lambda/lib/util/decorators.py` (new rate_limit and sauron_rate_limit decorators)
- `src/transduction_lambda/scripts/get_redis_password.py` (added port parameter)
- `src/transduction_lambda/workers/ingestion/tasks.py` (added @sauron_rate_limit)
- `src/transduction_lambda/workers/lib/sauron.py` (major refactor: removed SauronCallMethod/SauronCallResult, created individual tasks: search_saurons, update_sauron, get_sauron, search_sauron_action_items)
- `src/transduction_lambda/workers/monitoring/rate_limiter.py` (NEW: Redis-based rate limiter with Lua script)
- `src/transduction_lambda/workers/workflows/arima/tasks.py` (updated to use new sauron tasks)
- `src/transduction_lambda/workers/workflows/autoclose/autoclose_sev3.py` (refactored to use synchronous sauron calls)
- `test/lib/util/test_decorators/test_rate_limit_decorator.py` (NEW)
- `test/workers/lib/test_sauron_tasks.py` (NEW, replaced test_sauron_task.py)
- `test/workers/monitoring/test_rate_limiter.py` (NEW)
- `test/workers/test_tasks.py` (added RateLimiter mock fixture)

### Reviewers
- agabov, ayoubom, dpradier (approved), qbs, yboufata

### Human Comments Summary (key discussions)
- **ayoubom**: Asked about native rate limiting vs this strategy, and why sleeping in the worker
- **sdeugoue**: Explained sleeping waits for rate limit window to open, won't affect performance
- **agabov**: Asked about NoScriptError, redis pipe feature, concurrent tests, exposing methods
- **dpradier**: Asked where usage is decremented (time-based, not sliding), suggested 1s timeframe for Sauron TPS, suggested removing mega sauron_call method
- **qbs**: Asked about difference between Union[X, None] and Optional[X]

---

## CR-6: CR-198219148 — Add bedrock task and ratelimiting with usage

### Metadata
| Field | Value |
|-------|-------|
| **CR URL** | https://code.amazon.com/reviews/CR-198219148 |
| **Status** | SHIPPED |
| **Category** | feature |
| **Created** | 2025-05-30T12:05:14Z |
| **Shipped** | 2025-06-02T16:28:47Z |
| **Approved by** | axp |
| **Package** | TransductionLambda |
| **Revisions** | 6 |

### Description
- Extend rate limit decorator to handle functions with dynamic usage
- Create bedrock call task
- Rate limit bedrock calls from celery task

### Linked Ticket: OpRes-15263
| Field | Value |
|-------|-------|
| **ID** | OpRes-15263 (D246456296) |
| **Title** | Add rate limiting on bedrock usage |
| **Status** | Closed |
| **Assigned Group** | AWS Security OpRes |
| **Description** | We use bedrock on transduction for all LLM workflows. In order to avoid being throttled by bedrock, we need to rate limit bedrock calls from celery task depending on the token usage. Steps: create a new call_bedrock task, format bedrock response to collect token usage, extend rate limiter decorator to collect usage from function output and increment usage on redis. |

### Commit (merged to mainline — note: shipped June 2, CR created May 30)
| Field | Value |
|-------|-------|
| **Hash** | N/A (shipped after May 31, not in May commits list) |
| **CR Created** | 2025-05-30T12:05:14Z |
| **Work started** | 2025-05-26 |

### Files Changed
- `src/transduction_lambda/helpers/llm_helpers.py`
- `src/transduction_lambda/lib/llm.py`
- `src/transduction_lambda/lib/util/decorators.py`
- `src/transduction_lambda/workers/base_task.py`
- `src/transduction_lambda/workers/lib/bedrock.py` (NEW)
- `src/transduction_lambda/workers/monitoring/rate_limiter.py`
- `src/transduction_lambda/workers/monitoring/tasks.py`
- `src/transduction_lambda/workers/workflows/arima/tasks.py`
- `test/lib/test_lib_llm.py`
- `test/lib/util/test_decorators/test_rate_limit_decorator.py`
- `test/workers/lib/test_bedrock_task.py` (NEW)
- `test/workers/monitoring/test_rate_limiter.py`
- `test/workers/test_tasks.py`

### Reviewers
- agabov, aht, axp (approved), ayoubom, dpradier, gjm, jnt, qbs, yboufata

### Human Comments Summary (key discussions)
- **ayoubom**: Asked about bedrock rate limiting vs task rate limiting, token estimation, prompt caching
- **agabov**: Asked about limit per minute vs second, decrement behavior, exception handling
- **axp**: Asked about harmonizing with PromptCaching feature in context_builder
- **aht**: Raised concerns about sha1 usage, Lua script security, type hinting
- **jnt**: Suggested using LangChain for token counting, asked about new metrics
- **gjm**: Suggested typing functions and taking func as arg for decorator
- **sdeugoue**: Explained Redis only supports sha1 for EVALSHA, Lua guarantees atomicity, token estimation approach

---

## Additional Commit: SdeugoueObsidianVault backup

| Field | Value |
|-------|-------|
| **Hash** | `64098312673f886d373026d9d59e3340c4d37b4e` |
| **Date** | 2025-05-07T11:26:48Z |
| **Repository** | SdeugoueObsidianVault (GitFarm) |
| **Branch** | mainline |
| **Message** | vault backup: 2025-05-07 13:26:48 |
| **Total changes** | 1270 |
| **Associated CR** | None (personal vault backup) |

---

## Timeline Summary

| Date | Commit/CR | Description |
|------|-----------|-------------|
| 2025-05-02 | CR-193491360 shipped | Exclude problematic sauron from sortify |
| 2025-05-06 | CR-191869287 shipped | Implement autoclose sev3 workflow |
| 2025-05-07 | CR-189273011 shipped | Remove unused workflows |
| 2025-05-07 | Vault backup | Personal Obsidian vault backup |
| 2025-05-12 | CR-194877955 shipped | Fix slack messages from celery workers |
| 2025-05-19 | CR-196274423 shipped | Global rate limit for celery tasks |
| 2025-05-30 | CR-198219148 created | Add bedrock task and ratelimiting (shipped June 2) |

---

## Packages Contributed To
1. **TransductionLambda** — Main application logic (Python, Celery workers)
2. **TransductionCDK** — Infrastructure as Code (TypeScript, CDK)
3. **TransductionWorkflowsCDK** — Workflow infrastructure (TypeScript, CDK)
4. **SdeugoueObsidianVault** — Personal notes backup

## Key Themes
- **Rate Limiting Infrastructure**: Built Redis-based global rate limiting for Celery tasks (Sauron API + Bedrock)
- **Workflow Migration**: Implemented autoclose sev3 workflow on new Transduction infrastructure
- **Infrastructure Cleanup**: Removed unused/deprecated workflows
- **Bug Fixes**: Fixed Slack message sending from workers
