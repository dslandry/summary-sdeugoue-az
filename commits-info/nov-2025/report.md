# Monthly Commit Report - November 2025
## Author: sdeugoue (Serge Deugoue)
## Period: 2025-11-01 to 2025-11-30

---

## Summary

- **Total Commits**: 23
- **Total Code Reviews (Shipped)**: 12
- **Repositories**: TransductionLambda, TransductionWorkflowsCDK, AWSSECKameradCDK, AWSSECKameradFrontend, AWSSEC_Kamerad
- **Linked Tickets**: V1991787602, P312553127, V2015876388, TransductionWorkflows-173

---

## Code Reviews & Commits (Chronological)

---

### CR-232184816 — [TransductionLambda] log sauron alias on llm summary start
- **URL**: https://code.amazon.com/reviews/CR-232184816
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-03
- **Category**: N/A
- **Approved By**: axp
- **Reviewers**: axp

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `56fb2fa4fc28acaa53978bc3451bfd1ecb27a49b` | 2025-11-03T11:05:15Z | log sauron alias on llm summary start |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 4

---

### CR-231604946 — [TransductionLambda] Boto3 client hooks refactor
- **URL**: https://code.amazon.com/reviews/CR-231604946
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-04
- **Category**: N/A
- **Approved By**: jnt
- **Revisions**: 5

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `7a96ac29ce4a298a400da943170dff65203847af` | 2025-11-04T18:36:35Z | format and typing |
| `629f04d220350000b47ffdd0e22151f96c16bdbd` | 2025-11-04T18:36:35Z | move clients hook setup to separate file |
| `dbc8421ce325d85abf307dd689465e5205f90767` | 2025-11-04T18:36:35Z | refactor bedrock mixin to have single method for registering hooks |
| `14c1366d3886952a8ffa738f45102430f64ea545` | 2025-11-04T18:36:35Z | move bedrock client to separate mixin |
| `95bf125b3d06d470673896148563cc1a7cd76a40` | 2025-11-04T18:36:35Z | move boto3 clients to base task and add monitoring hook to boto3 clients |
| `abf78fa9e2ba9d739d5f413998fe68a68914f054` | 2025-11-04T18:36:35Z | add aftercall error hook for extended quota boto3 clients |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 14 + 156 + 30 + 162 + 163 + 138 = 663

---

### CR-232679145 — [AWSSEC_Kamerad] FIx kamerad instance start on eusc
- **URL**: https://code.amazon.com/reviews/CR-232679145
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-05
- **Category**: bugfix
- **Approved By**: jnt, yboufata
- **Reviewers**: donahup, jamclell, jnt, yboufata

#### Description
- Workaround to fetch chronicle file from deployment assets on EUSC while awaiting for patch to be deployed. (cfn-init script does not create the S3 client with the correct endpoint on eusc)
- `RegionInfo.get(this.region)` returns none for region `eusc-de-east-1` (aws-cdk-lib v2.191.0) and added a workaround to manually set the domain suffix rather than updating the library
- `DOCKER_LOGIN_URL` was not configured properly on `kamerad.sh`

#### Linked Ticket: P312553127
- **Title**: [THF] cfn-init does not download the artifacts from pipelinesrepository s3 buckets
- **Status**: Pending (awaiting delivery)
- **Severity**: SEV-3
- **Assigned Group**: CFN Developer Compass
- **Category**: AWS > CloudFormation Bootstrap Scripts > Issues
- **Description**: cfn-init fails to download artifacts from S3 in THF (eusc-de-east-1) region due to missing endpoint configuration. The S3 client does not properly resolve the `.amazonaws.eu` domain suffix for the EUSC partition.

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `b8eab2aecd4ced12d892b327fac89e9f2eac0888` | 2025-11-05T08:46:17Z | copy chronicle file with aws cli on EUSC |
| `3db2098be2e5abb6efb59132d785b1f7480f4753` | 2025-11-05T09:11:26Z | remove unecesssary import |
| `4164e13472191ae5dcee182d2486f3dd3dcd406d` | 2025-11-05T09:45:56Z | configure kamerad docker registry url for eusc partition |
| `72ec93b13038fa6bcc96781a00790227709c9634` | 2025-11-05T11:31:04Z | fix ecr urls on EUSC |

- **Package**: AWSSEC_Kamerad
- **Branch**: mainline-v2
- **Total Changes**: 6 + 1 + 4 + 6 = 17

#### Files Changed
- `lib/stacks/instance.ts` — Added EUSC domain suffix workaround and chronicle file download via AWS CLI
- `resources/kamerad.sh` — Fixed DOCKER_LOGIN_URL for EUSC partition (.amazonaws.eu)

---

### CR-233810482 — [AWSSECKameradFrontend] prevent role creation without association list
- **URL**: https://code.amazon.com/reviews/CR-233810482
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-10
- **Category**: bugfix
- **Approved By**: qbs
- **Reviewers**: jamclell, qbs

#### Description
Roles are always expected to have associated posix groups. CR enforces validation on frontend.

#### Linked Ticket: V1991787602
- **Title**: [THF] 0: Generic high to low paging message
- **Status**: Closed
- **Severity**: SEV-2
- **Assigned Group**: aws-opres-iad
- **Category**: AWS > IT Security - OpRes > Kamerad
- **Description**: THF issue H6030598 triggered this ticket. Issue related to Kamerad service in THF partition: Kamerad-[prod-eusc] DDB -> OpenSearch Lambda-Fault-Count-Critical. No customer impact as the service is in BUILD status and not used yet in THF.

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `af6b590d0f6250913e315757ddc58fc81055b4f9` | 2025-11-10T10:10:12Z | prevent role creation without association list |

- **Package**: AWSSECKameradFrontend
- **Branch**: mainline
- **Total Changes**: 9

#### Files Changed
- `src/components/forms/role.tsx` — Added validation for empty association list with error state and UI error display

---

### CR-233836323 — [TransductionWorkflowsCDK] Enable round robin by default
- **URL**: https://code.amazon.com/reviews/CR-233836323
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-10
- **Category**: N/A
- **Approved By**: dpradier
- **Revisions**: 3

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `43c6011e8ac5b6c6398c55bbcc1c0d184a8c664e` | 2025-11-10T15:51:54Z | Enable round robin by default |
| `fcf506df4beb29ff458b00ed8c71a0caec7c56c4` | 2025-11-10T17:07:22Z | disable on bedrock calls with prompt items |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 32 + 24 = 56

---

### CR-234534486 — [AWSSECKameradCDK] Change opensearch instance on eusc
- **URL**: https://code.amazon.com/reviews/CR-234534486
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-13
- **Category**: N/A
- **Approved By**: jamclell

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `d3f1c06baf4bfa39a72d57fa5d28147baa19ae8c` | 2025-11-13T09:52:46Z | Change opensearch instance on eusc |

- **Package**: AWSSECKameradCDK
- **Branch**: mainline
- **Total Changes**: 2

---

### CR-235446675 — [TransductionWorkflowsCDK] enable LLM summary on cloudsec
- **URL**: https://code.amazon.com/reviews/CR-235446675
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-17
- **Category**: infra
- **Approved By**: jnt, qbs
- **Reviewers**: ayoubom, jeanschn, jnt, qbs, yboufata

#### Description
Added WorkflowTask.LLM_SUMMARY to the enabled workflow tasks for the CloudSec tenant, allowing the LLM summary feature to be available in this environment.

NB: No mutative action will be made on cloudsec saurons. Only SLA metrics shall be collected due to a mechanism in the LLM summary workflow.

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `e055947a138d74ae2a112072d9e484d42b7e7b3b` | 2025-11-17T15:46:35Z | enable LLM summary on cloudsec |

- **Package**: TransductionWorkflowsCDK
- **Branch**: mainline
- **Total Changes**: 3

#### Files Changed
- `lib/config/tenants.ts` — Added `WorkflowTask.LLM_SUMMARY` to cloudsec tenant's enabled workflow tasks

---

### CR-235914774 — [TransductionLambda] introduce 5 min delay on llm workflow trigger delivery
- **URL**: https://code.amazon.com/reviews/CR-235914774
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-19
- **Category**: feature
- **Approved By**: jnt
- **Reviewers**: ayoubom, dpradier, jeanschn, jnt, xan

#### Description
LLM fifo queue on the current infra has a 5 min delivery. A similar mechanism is needed on the llm_trigger to ensure no sauron update event is missed when executing these workflows.

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `e30fd69f4777f2706645a288ed9975d43a19f191` | 2025-11-19T15:26:02Z | introduce 5 min delay on llm workflow trigger delivery |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 64

#### Files Changed
- `src/transduction_lambda/workers/events/event_emitter.py` — Added `delay` parameter to `emit()` method, updated `apply_async()` to support `countdown`
- `src/transduction_lambda/workers/workflows/llm/trigger_llm_workflow.py` — Introduced `LLM_TRIGGER_DEFAULT_DELAY` constant (300 seconds), modified trigger to use default 5-minute delay
- `test/workers/events/test_event_emitter.py` — Updated tests for delay parameter
- `test/workers/workflows/test_llm/test_trigger_llm_workflow.py` — Updated tests for delay=300

#### Human Comments
- **xan**: "this should be in sync with the dedupe window"

---

### CR-236136853 — [TransductionLambda] Revert "introduce 5 min delay on llm workflow trigger delivery"
- **URL**: https://code.amazon.com/reviews/CR-236136853
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-20
- **Category**: N/A
- **Approved By**: jnt, qri

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `b9868be826077f594ea26f133985b661847f23d1` | 2025-11-20T13:04:58Z | Revert "introduce 5 min delay on llm workflow trigger delivery" |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 64

---

### CR-236989089 — [TransductionLambda] add metrics to autoclose sev3 workflow
- **URL**: https://code.amazon.com/reviews/CR-236989089
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-25
- **Category**: telemetry
- **Approved By**: ayoubom, qbs
- **Reviewers**: ayoubom, jeanschn, qbs, qri

#### Description
Added CloudWatch metrics to track successful executions of the autoclose_sev3 workflow by emitting a count metric after workflow completion. This enables monitoring of workflow activity as requested in TransductionWorkflows-173 ticket.

#### Linked Ticket: TransductionWorkflows-173
- **Title**: [Transduction][Workflows missing usage metrics] autoclose_sev3
- **Status**: Closed
- **Assignee**: sdeugoue (Serge Deugoue)
- **Creator**: hbevans (Hannah Evans)
- **Type**: Subtask
- **Room**: TransductionWorkflows (Operational Research and Development)
- **Kanban Board**: OpRes-EMEA Team Kanban
- **Completed**: 2025-11-25
- **Time Spent**: 2 points
- **Description**: Check parent task for expected outcome and implementation examples
- **Parent Task**: TransductionWorkflows-179 — "[Transduction] Workflows missing usage metrics" — While reviewing TransductionLambda's code, Cline identified 20 workflows missing metrics emissions. These are crucial to make sure we're actually saving time for our customers. We need to fix the missing metrics emissions so that we accurately display the FTE time saved by all recent workflows added to the new infrastructure.

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `1a02956fc04272f2c0940bd7f64c9fae39eccb5d` | 2025-11-25T12:41:07Z | add metrics to autoclose sev3 workflow |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 10

#### Files Changed
- `src/transduction_lambda/workers/workflows/autoclose/autoclose_sev3.py` — Added emit_metric call for autoclose_sev3 workflow execution tracking

---

### CR-237194923 — [TransductionLambda] Fix metrics on autoclose workflow
- **URL**: https://code.amazon.com/reviews/CR-237194923
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-25
- **Category**: refactor
- **Approved By**: qbs, yboufata
- **Reviewers**: qbs, yboufata

#### Description
Refactored the autoclose_sev3 workflow to use a standardized metric emission approach by:
- Replacing direct emit_metric calls with the new emit_workflow_action_metric helper
- Adding a constant AUTOCLOSE_WORKFLOW_NAME for consistency
- Adding a new metric for tracking closed Saurons
- Updating import paths to use the new metrics module

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `ef7814369b290a4b109cac6130ba9549c8f97427` | 2025-11-25T14:17:55Z | fix metrics on autoclose workflow |
| `b2a50aa12780c5764798dad63bd36ca43791cd1c` | 2025-11-25T14:19:36Z | format |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 20 + 2 = 22

#### Files Changed
- `src/transduction_lambda/workers/workflows/autoclose/autoclose_sev3.py` — Replaced legacy emit_metric with emit_workflow_action_metric, added AUTOCLOSE_WORKFLOW_NAME constant, added SauronClosed metric

---

### CR-237662337 — [TransductionLambda] fallback to claude 4 model when input is too long
- **URL**: https://code.amazon.com/reviews/CR-237662337
- **Status**: SHIPPED
- **Shipped Date**: 2025-11-27
- **Category**: bugfix
- **Approved By**: axp
- **Reviewers**: axp, dpradier

#### Description
- Fallback to Claude 4 model by default when token count returns input too long error
- Logging of estimated token count length when token count API is not available
- Addition of max tokens in token count

#### Linked Ticket: V2015876388
- **Title**: [Transduction][PROD][us-east-1][cloudops-sec-sup][Failure] Task llm_summary failed
- **Status**: Closed
- **Severity**: SEV-2
- **Assigned Group**: aws-opres-emea-sde
- **Category**: AWS > IT Security - OpRes > Transduction
- **Description**: Task llm_summary failed with exception: `An error occurred (ValidationException) when calling the InvokeModelWithResponseStream operation: input length and max_tokens exceed context limit: 197962 + 28192 > 204658`. Error due to model selection not working properly. Token count using the bedrock API failed as the input was too long for the requested model. The token counting heuristic mechanism was unable to properly estimate the correct model.
- **Resolution**: Fix deployed — fallback to Claude 4 model with 1M context window when the input is considered too large by the token count API from bedrock.

#### Commits
| Hash | Date | Message |
|------|------|---------|
| `c56e84835abb3fbec3176060ecebe793c352ff67` | 2025-11-27T16:48:12Z | fallback to claude 4 model when input is too long |
| `7d10790c18b3cb223a5fc05af553abb35da19bf7` | 2025-11-27T16:59:02Z | add max tokens in estimated tokens heuristic |

- **Package**: TransductionLambda
- **Branch**: mainline
- **Total Changes**: 73 + 12 = 85

#### Files Changed
- `src/transduction_lambda/lib/context_builder/bedrock.py` — Added `_select_model_by_threshold()` function, added `max_tokens` parameter, added fallback to Claude Sonnet 4 when "Input is too long" error occurs, added logging of estimated prompt length
- `src/transduction_lambda/lib/context_builder/utils/token_counter.py` — Added `max_tokens` parameter to token counting functions
- `src/transduction_lambda/lib/workflows/summary/generation/generation.py` — Passed max_tokens to get_model_and_flags_for_content
- `test/lib/context_builder/test_bedrock.py` — Added tests for max_tokens parameter, fallback scenarios, and token estimation

---

## All Commits Summary Table

| # | Date | Hash | Package | Message | CR |
|---|------|------|---------|---------|-----|
| 1 | 2025-11-03 | `56fb2fa4` | TransductionLambda | log sauron alias on llm summary start | CR-232184816 |
| 2 | 2025-11-04 | `7a96ac29` | TransductionLambda | format and typing | CR-231604946 |
| 3 | 2025-11-04 | `629f04d2` | TransductionLambda | move clients hook setup to separate file | CR-231604946 |
| 4 | 2025-11-04 | `dbc8421c` | TransductionLambda | refactor bedrock mixin to have single method for registering hooks | CR-231604946 |
| 5 | 2025-11-04 | `14c1366d` | TransductionLambda | move bedrock client to separate mixin | CR-231604946 |
| 6 | 2025-11-04 | `95bf125b` | TransductionLambda | move boto3 clients to base task and add monitoring hook to boto3 clients | CR-231604946 |
| 7 | 2025-11-04 | `abf78fa9` | TransductionLambda | add aftercall error hook for extended quota boto3 clients | CR-231604946 |
| 8 | 2025-11-05 | `b8eab2ae` | AWSSEC_Kamerad | copy chronicle file with aws cli on EUSC | CR-232679145 |
| 9 | 2025-11-05 | `3db2098b` | AWSSEC_Kamerad | remove unecesssary import | CR-232679145 |
| 10 | 2025-11-05 | `4164e134` | AWSSEC_Kamerad | configure kamerad docker registry url for eusc partition | CR-232679145 |
| 11 | 2025-11-05 | `72ec93b1` | AWSSEC_Kamerad | fix ecr urls on EUSC | CR-232679145 |
| 12 | 2025-11-10 | `af6b590d` | AWSSECKameradFrontend | prevent role creation without association list | CR-233810482 |
| 13 | 2025-11-10 | `43c6011e` | TransductionLambda | Enable round robin by default | CR-233836323 |
| 14 | 2025-11-10 | `fcf506df` | TransductionLambda | disable on bedrock calls with prompt items | CR-233836323 |
| 15 | 2025-11-13 | `d3f1c06b` | AWSSECKameradCDK | Change opensearch instance on eusc | CR-234534486 |
| 16 | 2025-11-17 | `e055947a` | TransductionWorkflowsCDK | enable LLM summary on cloudsec | CR-235446675 |
| 17 | 2025-11-19 | `e30fd69f` | TransductionLambda | introduce 5 min delay on llm workflow trigger delivery | CR-235914774 |
| 18 | 2025-11-20 | `b9868be8` | TransductionLambda | Revert "introduce 5 min delay on llm workflow trigger delivery" | CR-236136853 |
| 19 | 2025-11-25 | `1a02956f` | TransductionLambda | add metrics to autoclose sev3 workflow | CR-236989089 |
| 20 | 2025-11-25 | `ef781436` | TransductionLambda | fix metrics on autoclose workflow | CR-237194923 |
| 21 | 2025-11-25 | `b2a50aa1` | TransductionLambda | format | CR-237194923 |
| 22 | 2025-11-27 | `c56e8483` | TransductionLambda | fallback to claude 4 model when input is too long | CR-237662337 |
| 23 | 2025-11-27 | `7d10790c` | TransductionLambda | add max tokens in estimated tokens heuristic | CR-237662337 |

---

## Linked Tickets Summary

| Ticket ID | Title | Status | Severity | Related CR |
|-----------|-------|--------|----------|------------|
| V1991787602 | [THF] 0: Generic high to low paging message | Closed | SEV-2 | CR-233810482 |
| P312553127 | [THF] cfn-init does not download artifacts from S3 | Pending | SEV-3 | CR-232679145 |
| V2015876388 | [Transduction][PROD] Task llm_summary failed | Closed | SEV-2 | CR-237662337 |
| TransductionWorkflows-173 | [Transduction] Workflows missing usage metrics - autoclose_sev3 | Closed | N/A | CR-236989089 |

---

## Work Themes

1. **EUSC/THF Region Support (Kamerad)** — Multiple commits fixing ECR URLs, S3 endpoint configuration, chronicle file download, and OpenSearch instance configuration for the EUSC (eusc-de-east-1) partition.

2. **LLM Workflow Improvements (Transduction)** — Enabling LLM summary on CloudSec tenant, introducing delay mechanisms for workflow triggers, fixing model selection fallback logic for large inputs, and adding token estimation improvements.

3. **Observability & Metrics** — Adding CloudWatch metrics to the autoclose_sev3 workflow, refactoring to use standardized metric emission helpers.

4. **Boto3 Client Refactoring** — Major refactor of boto3 client management in TransductionLambda, moving clients to base task, adding monitoring hooks, and separating bedrock client into its own mixin.

5. **Frontend Validation (Kamerad)** — Adding validation to prevent role creation without an association list in the Kamerad frontend.

---

*Report generated on 2026-05-06*
