# Monthly Commit Report — sdeugoue — April 2025

**Author:** Serge Deugoue (sdeugoue@amazon.fr)
**Period:** 2025-04-01 to 2025-04-30
**Team:** Transduction (AWS SecOps)
**Total Commits:** 15
**Total CRs Shipped:** 9

---

## Summary

April 2025 was focused on the **Epoxy Ticketing → Epoxy Engage migration** across multiple Transduction workflows, along with bug fixes for production alarms and infrastructure cleanup.

### Repositories Touched
| Repository | Commits |
|---|---|
| TransductionLambda | 5 |
| TransductionCDK | 4 |
| TransductionAccountsCDK | 2 |
| TransductionGeneratedWorkflows | 2 |
| Python-mypy-boto3-epoxy-engage | 1 |
| SdeugoueObsidianVault | 1 |

---

## CR #1: CR-184458845

**Title:** [TransductionLambda] Update wrong team automation workflow to use epoxy engage
**URL:** https://code.amazon.com/reviews/CR-184458845
**Status:** SHIPPED
**Category:** refactor
**Created:** 2025-04-02T13:37:35Z
**Shipped:** 2025-04-03T09:27:13Z
**Revisions:** 13
**Approved by:** qbs
**Reviewers:** ayoubom, dpradier, gjm, qbs, yboufata, Team:transduction

### Description
Part of the Epoxy ticketing → Epoxy engage migration. Changes the epoxy ticketing calls in the wrong team redirection workflow to use the Epoxy Engage API.

### Linked Tickets
- **SIM:** https://sim.amazon.com/issues/transduction-1360 (Epoxy Ticketing → Epoxy Engage migration tracking)

### Packages Changed
- **TransductionGeneratedWorkflows** — Added params to cut ticket step payload (resolver_group, source_ticket_id, full_access)
- **TransductionLambda** — New `_cut_t_corp_ticket_with_epoxy_engage` handler with alias validation, source ticket requester override, try/catch fallback to old epoxy ticketing

### Files Changed (TransductionGeneratedWorkflows)
- `lib/cloudsec/wrong_team.ts`

### Files Changed (TransductionLambda)
- `src/transduction_lambda/handlers/epoxy.py`
- `src/transduction_lambda/lib/epoxy_engage.py`
- `test/handlers/test_epoxy_handler.py`
- `test/lib/test_lib_epoxy_engage.py`

### Commits
| Hash | Date | Message |
|---|---|---|
| `d3a36d218b91` | 2025-04-03T09:27:05Z | use epoxy engage client on wrong team automation workflow |
| `99de56097e97` | 2025-04-03T09:27:08Z | add params to cut ticket step payload in wrong team automation workflow |

### Testing
Integration tests run successfully on alpha stage (2 tests passed in ~100s).

---

## CR #2: CR-187850929

**Title:** [TransductionGeneratedWorkflows + 1 more] Cleanup wrong team automation workflow
**URL:** https://code.amazon.com/reviews/CR-187850929
**Status:** SHIPPED
**Category:** refactor
**Created:** 2025-04-04T09:28:57Z
**Shipped:** 2025-04-04T10:07:33Z
**Revisions:** 1
**Approved by:** yboufata
**Reviewers:** ayoubom, dpradier, yboufata, Team:transduction

### Description
Changes from CR-184458845 were successful in production, hence the need to remove try/catch fallback logic. Removes unused params from the cut ticket payload in the wrong team automation workflow.

### Packages Changed
- **TransductionGeneratedWorkflows** — Removed `users` and `resolver_groups` params from cut ticket payload
- **TransductionLambda** — Removed `_cut_t_corp_ticket_with_epoxy_ticketing` fallback function, cleaned up `epoxy_tcorp_ticketing_handler`

### Files Changed (TransductionGeneratedWorkflows)
- `lib/cloudsec/wrong_team.ts`

### Files Changed (TransductionLambda)
- `src/transduction_lambda/handlers/epoxy.py`
- `test/handlers/test_epoxy_handler.py`

### Commits
| Hash | Date | Message |
|---|---|---|
| `2d30ae48b615` | 2025-04-04T10:07:29Z | remove unused params in cut t corp ticket payload |
| `2a507a3fe3a8` | 2025-04-04T10:07:25Z | Cleanup try catch on create t corp ticket lambda |

### Testing
Integration tests on alpha (2 tests passed in ~100s).

---

## CR #3: CR-188427992

**Title:** [TransductionCDK + 1 more] Cleanup unused lambdas and workflows
**URL:** https://code.amazon.com/reviews/CR-188427992
**Status:** SHIPPED
**Category:** refactor
**Created:** 2025-04-07T13:31:22Z
**Shipped:** 2025-04-08T08:31:31Z
**Revisions:** 1
**Approved by:** dpradier
**Reviewers:** dpradier, gjm, qbs, yboufata, Team:transduction

### Description
The `epoxy-get-cti-in-rg` lambda and `outreach-known-researcher-create-outreach-specific-ticket` workflows have not been used in the past 15 months. This CR removes them.

### Packages Changed
- **TransductionCDK** — Removed `GetCTIFromRG` lambda config, removed `OutreachKnownResearcherCreateOutreachSpecificTicket` workflow, removed commented-out eventbridge rule
- **TransductionLambda** — Removed `get_cti_in_resolver_group_handler` function and its tests

### Files Changed (TransductionCDK)
- `lib/config/epoxy-ticketing.ts`
- `lib/config/eventbridge-rules.ts`
- `lib/stacks/managed-workflows.ts`

### Files Changed (TransductionLambda)
- `src/transduction_lambda/handlers/epoxy.py`
- `test/handlers/test_epoxy_handler.py`

### Commits
| Hash | Date | Message |
|---|---|---|
| `df7602512bfe` | 2025-04-08T08:31:22Z | delete unused lambdas and workflows |
| `d1390bda0b3c` | 2025-04-08T08:31:26Z | remove get cti in resolver group handler |

---

## CR #4: CR-187664742

**Title:** [TransductionCDK + 1 more] Cloudops pred automation & Log dive automation => replace epoxy ticketing with epoxy engage
**URL:** https://code.amazon.com/reviews/CR-187664742
**Status:** SHIPPED
**Category:** refactor
**Created:** 2025-04-08T17:43:00Z
**Shipped:** 2025-04-10T12:12:25Z
**Revisions:** 4
**Approved by:** dpradier
**Reviewers:** ayoubom, dpradier, gjm, qbs, shafsuif, yboufata, Team:transduction

### Description
Part of the epoxy ticketing → epoxy engage migration. Replaces `epoxy_ticketing.create_t_corp_ticket` with `epoxy_engage.create_t_corp_ticket` in both the Cloudops PRED automation and Log dive automation workflows.

### Linked Tickets
- **SIM:** https://sim.amazon.com/issues/transduction-1360 (Epoxy Ticketing → Epoxy Engage migration)
- **SIM:** https://sim.amazon.com/issues/nacunda-6658 (Original workflow origin)

### Packages Changed
- **TransductionCDK** — Added `epoxy-engage:*` permissions to multiple roles (outbound-ticket-monitoring, hydra integration tests, managed-lambdas full access roles, pred automation role)
- **TransductionLambda** — Replaced `EpoxyTicketing` with `EpoxyEngage` in cloudops_pred_automation_lib.py and log_dive_utils.py; added typed client with mypy-boto3-epoxy-engage; added `update_ticket_by_id`, `add_correspondence_by_id`, `add_worklog_message_by_id` methods to EpoxyEngage class

### Files Changed (TransductionCDK)
- `lib/constructs/ontology-knowledge-base.ts`
- `lib/constructs/outbound-ticket-monitoring.ts`
- `lib/stacks/hydra/integration-tests-stack.ts`
- `lib/stacks/managed-lambdas.ts`

### Files Changed (TransductionLambda)
- `Config`
- `src/transduction_lambda/lib/epoxy_engage.py`
- `src/transduction_lambda/lib/workflows/cloudops_pred_automation/cloudops_pred_automation_constants.py`
- `src/transduction_lambda/lib/workflows/cloudops_pred_automation/cloudops_pred_automation_lib.py`
- `src/transduction_lambda/lib/workflows/log_dive_helper/log_dive_constants.py`
- `src/transduction_lambda/lib/workflows/log_dive_helper/log_dive_utils.py`
- `test/lib/test_lib_epoxy_engage.py`
- `test/lib/workflow/cloudops_pred_automation/test_cloudops_pred_automation_lib.py`
- `test/lib/workflow/log_dive_helper/test_log_dive_utils.py`

### Commits (TransductionCDK)
| Hash | Date | Message |
|---|---|---|
| `65514e717d48` | 2025-04-10T12:12:20Z | epoxy engage permissions |

### Commits (TransductionLambda)
| Hash | Date | Message |
|---|---|---|
| `6e220b56a379` | 2025-04-10T12:12:16Z | use epoxy engage to create tickets in cloudops pred automation and log dive automation |

### CR Comments (Notable)
- **dpradier:** "Why do we need this prefix?" (on RESOLVER_GROUP prefix in constants)
- **sdeugoue:** "This is required by the epoxy engage API."
- **dpradier:** "No more 'id', expected?" (on tag format change)
- **sdeugoue:** "The tags returned by the epoxy engage API are now strings and not objects anymore"

### Testing
- Cloudops pred automation: AR copy run successful, logs pulled from quarry, tracking ticket D231191127 created
- Log dive automation: Workflow run successful, tracking ticket D231199339 cut

---

## CR #5: CR-189074139

**Title:** [TransductionCDK] use managed policy to access epoxy engage
**URL:** https://code.amazon.com/reviews/CR-189074139
**Status:** SHIPPED
**Category:** infra
**Created:** 2025-04-10T13:52:16Z
**Shipped:** 2025-04-10T14:16:51Z
**Revisions:** 1
**Approved by:** qbs
**Reviewers:** dpradier, qbs, Team:transduction

### Description
The previous CR (CR-187664742) exceeded the maximum size for inline policies on the `beta-cloudsec-workflows-full-access-role`. AWS documentation recommends the use of managed policies to resolve this.

### Files Changed
- `lib/stacks/managed-lambdas.ts`

### Key Changes
- Removed inline `epoxy_engage` policy from `fullAccessPolicies`
- Created new `EpoxyEngageManagedPolicy` managed policy
- Attached managed policy to `ordFullAccessRole`, `cloudsecFullAccessRole`, and `predAutomationRole`

### Commits
| Hash | Date | Message |
|---|---|---|
| `5ccad73ea98f` | 2025-04-10T13:52:16Z | use managed policy to access epoxy engage |

---

## CR #6: CR-192613058

**Title:** [TransductionAccountsCDK] add policy to dlq redrive role
**URL:** https://code.amazon.com/reviews/CR-192613058
**Status:** SHIPPED
**Category:** infra
**Created:** 2025-04-28T11:38:29Z
**Shipped:** 2025-04-28T11:49:12Z
**Revisions:** 1
**Approved by:** dpradier, qbs
**Reviewers:** ayoubom, dpradier, jnt, qbs, Team:transduction

### Description
Need to replay DLQ. Added `enrich-sauron-reporter-director` lambda to the DLQ redrive role policy.

### Linked Tickets
- **Ticket:** https://t.corp.amazon.com/V1754669233

### Files Changed
- `lib/policies/policies.ts`

### Commits
| Hash | Date | Message |
|---|---|---|
| `f78f36011d01` | 2025-04-28T11:38:29Z | add policy to dlq redrive role |

---

## CR #7: CR-192617146

**Title:** [TransductionAccountsCDK] add policy to dlq redrive role
**URL:** https://code.amazon.com/reviews/CR-192617146
**Status:** SHIPPED
**Category:** infra
**Created:** 2025-04-28T12:09:26Z
**Shipped:** 2025-04-28T13:39:00Z
**Revisions:** 1
**Approved by:** qbs
**Reviewers:** dpradier, qbs, Team:transduction

### Description
Need to replay DLQ. Added `cloudsec-taskification-ingestion-lambda` to the DLQ redrive role policy.

### Files Changed
- `lib/policies/policies.ts`

### Commits
| Hash | Date | Message |
|---|---|---|
| `c74fd5c4c848` | 2025-04-28T12:09:26Z | add policy to dlq redrive role |

---

## CR #8: CR-192819307

**Title:** [TransductionLambda] handle case when action item has no tags
**URL:** https://code.amazon.com/reviews/CR-192819307
**Status:** SHIPPED
**Category:** bugfix
**Created:** 2025-04-29T10:33:49Z
**Shipped:** 2025-04-29T11:06:36Z
**Revisions:** 1
**Approved by:** axp
**Reviewers:** axp, gjm, yboufata, Team:transduction

### Description
Alarm was raised due to a bug where action items with `None` tags caused an error in the dynamic question engine.

### Linked Tickets
- **Alarm Ticket:** https://t.corp.amazon.com/V1758209384

### Files Changed
- `src/transduction_lambda/lib/dynamic_question_engine/tasks.py`
- `test/lib/workflow/dynamic_question_engine/test_tasks.py`

### Key Change
```python
# Before
has_workflow_tag = "tags" in item and SAURON_TAG_ADDED_BY_WORKFLOW in item["tags"]
# After
has_workflow_tag = bool(item.get("tags")) and SAURON_TAG_ADDED_BY_WORKFLOW in item["tags"]
```

### Commits
| Hash | Date | Message |
|---|---|---|
| `8ad6bea36d86` | 2025-04-29T10:34:54Z | handle case when action item has no tags |

### CR Comments (Notable)
- **yboufata:** "can 'tags' be non iterable? if yes, we need a safer way for this"
- **sdeugoue:** "tags can only be an array of strings or None. in this case, the error was raised because we did not handle the situation where tags is none"

### Testing
Unit tests added for the None tags case.

---

## CR #9: CR-192836805

**Title:** [TransductionUtils] add retry/backoff on transduction metrics extraction
**URL:** https://code.amazon.com/reviews/CR-192836805
**Status:** SHIPPED
**Category:** bugfix
**Created:** 2025-04-29T12:45:43Z
**Shipped:** 2025-04-29T13:06:38Z
**Revisions:** 1
**Approved by:** qbs
**Reviewers:** qbs, Team:transduction

### Description
Sev2 alarm raised due to boto3 CloudWatch request throttling during metrics extraction. Added adaptive retry mode with max 3 attempts.

### Linked Tickets
- **Sev2 Alarm:** https://t.corp.amazon.com/V1758420237

### Files Changed
- `src/transduction_utils/lib/metric.py`

### Key Change
```python
cloudwatch_client = boto3.client(
    "cloudwatch",
    region_name=region_name,
    config=Config(
        retries={
            "max_attempts": 3,
            "mode": "adaptive",
        },
    ),
)
```

### Commits
| Hash | Date | Message |
|---|---|---|
| `1b5cb8306cde` | 2025-04-29T12:45:43Z | add retry/backoff on transduction metrics extraction |

---

## Additional Commits (No Separate CR)

### Python-mypy-boto3-epoxy-engage
| Hash | Date | Message |
|---|---|---|
| `3ebdd01ef3eb` | 2025-04-07T18:04:58Z | setup epoxy engage boto3 mypy client |

This commit set up the typed boto3 client stubs for the Epoxy Engage service, consumed by TransductionLambda in CR-187664742.

### SdeugoueObsidianVault
| Hash | Date | Message |
|---|---|---|
| `ddfc907933f0` | 2025-04-29T13:25:54Z | vault backup |

Personal Obsidian vault backup (676 file changes).

---

## Linked Tickets Summary

| Ticket ID | Type | Context |
|---|---|---|
| transduction-1360 | SIM | Epoxy Ticketing → Epoxy Engage migration (main project) |
| nacunda-6658 | SIM | Original Cloudops PRED automation workflow origin |
| V1758420237 | t.corp | Sev2 alarm - CloudWatch throttling (CR-192836805) |
| V1758209384 | t.corp | Alarm - action item tags None (CR-192819307) |
| V1754669233 | t.corp | DLQ replay needed (CR-192613058) |
| D231191127 | t.corp | Cloudops pred automation test tracking ticket |
| D231199339 | t.corp | Log dive automation test tracking ticket |

---

## Key Themes

1. **Epoxy Engage Migration (Primary Project):** CRs 184458845, 187850929, 187664742, 189074139 — Migrated wrong team automation, cloudops pred automation, and log dive automation workflows from Epoxy Ticketing to Epoxy Engage API. Added typed client, alias validation, managed IAM policies.

2. **Infrastructure Cleanup:** CR-188427992 — Removed unused lambdas and workflows that hadn't been invoked in 15+ months.

3. **Production Bug Fixes:** CRs 192819307, 192836805 — Fixed None tags handling in dynamic question engine and added adaptive retry for CloudWatch throttling.

4. **DLQ Operations:** CRs 192613058, 192617146 — Added lambda ARNs to DLQ redrive role policies to enable message replay.
