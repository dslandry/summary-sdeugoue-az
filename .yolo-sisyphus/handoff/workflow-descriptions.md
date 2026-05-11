# Transduction Workflow Descriptions

## 1. extract_action_items_from_comments
**Path:** `workflows/extract_action_items/workflow.py`  
**Purpose:** Extract action items from t.corp ticket comments and create them in Sauron.  
**Details:** Multi-tenant workflow with two-layer qualification:
- Layer A: Team membership check (only process team member comments)
- Layer B: LLM evaluation (for all team member comments)

**Trigger:** `ticket_comment_created`  
**Owner Team:** SMGS_ESCALATIONS (SEV_3)

---

## 2. improve_action_item_wording
**Path:** `workflows/improve_action_item_wording/workflow.py`  
**Purpose:** Improve the wording of action items using LLM. Two entry points:
- `improve_action_item_wording_from_api_call` — triggered via API, fetches action item then delegates
- `improve_action_item_wording` — main logic, skips internal/task items, rewrites wording for external action items

---

## 3. issue_redirect_suggestion
**Path:** `workflows/issue_redirect_suggestion/workflow.py`  
**Purpose:** Suggest redirecting a Sauron issue to a different team/resolver group.  
**Details:** Only processes issues in "Triage" oncall state that are not closed. Uses deduplication and concurrency locking per sauron_id.  
**Owner Team:** OPRES (SEV_3)

---

## 4. pending_requests_from_service_team
**Path:** `workflows/pending_requests_from_service_team/workflow.py`  
**Purpose:** Process pending requests when a service team sends correspondence on an outbound ticket.  
**Details:** Filters for correspondence updates only, then delegates to async task `_process_pending_requests`.  
**Owner Team:** PLATFORM_SDE (SEV_2_5)

---

## 5. emit_analyzer_output_updated (analyzer_notification)
**Path:** `workflows/analyzer_notification/workflow.py`  
**Purpose:** Emit a notification when an analyzer output comment is updated on a Sauron entity.  
**Details:** Filters for comments with `type == "analyzer_output"` custom field; skips all other comment types.  
**Owner Team:** OPRES (SEV_3)

---

## 6. tasks_from_leadership_note
**Path:** `workflows/tasks_from_leadership_note/workflow.py`  
**Purpose:** Extract actionable tasks from leadership notes/comments on a Sauron issue.  
**Details:** Finds leadership comments, filters for those "asking for something" (deduplicates against existing tasks), then creates Sauron action items from them.

---

## 7. move_checked_in_ticket_to_pending (scheduled)
**Path:** `workflows/move_checked_in_ticket_to_pending/workflow.py`  
**Purpose:** Scheduled workflow that moves tickets in "Checked In" status to "Pending" status.  
**Details:** Iterates over resolver group members' tickets, identifies those eligible for status transition, and updates them with a comment explaining the change.  
**Owner Team:** OPRES (SEV_2_5)

---

## 8. cr_in_ticket_validation (fix_validation)
**Path:** `workflows/fix_validation/cr_in_ticket_validation/workflow.py`  
**Purpose:** Validate if Code Reviews (CRs) mentioned in ticket comments actually fix the security issue.  
**Process:**
1. Extract CR IDs from ticket comments
2. Fetch CR content for each CR
3. Analyze security issue + all CRs in single LLM invocation

**Trigger:** Tag addition (`/tags/CR_VALIDATION_TAG`) or correspondence update with CR in last comment.  
**Owner Team:** OPRES (SEV_3)

---

## DQE (Dynamic Question Engine) Workflows

### 9. dqe_question_generator
**Path:** `workflows/dqe/question_generator/workflow.py`  
**Purpose:** Creates open investigation questions as Sauron action items. No answering — just generates and persists questions, then triggers Context Answerer.  
**Details:** Uses baseline questions and ontology configuration to generate relevant investigation questions.  
**Owner Team:** OPRES (SEV_2_5)

### 10. dqe_context_answerer
**Path:** `workflows/dqe/context_answerer/workflow.py`  
**Purpose:** Strands agent that reads open questions, answers them from Sauron context (tickets, ontology, attachments), writes each Answer to CLEW thread, then emits `dqe_answers_ready` for Judge.  
**Owner Team:** PLATFORM_SDE (SEV_2_5)

### 11. dqe_judge
**Path:** `workflows/dqe/judge/workflow.py`  
**Purpose:** Evaluates answers from Context Answerer, runs advisor pipeline (pattern checks → advisor review → polish), and produces verdicts for each question.  
**Details:** Fetches CLEW thread answers, runs LLM-based judgment with hallucination detection and answer polishing.  
**Owner Team:** PLATFORM_SDE (SEV_2_5)

### 12. clew_triage_decision
**Path:** `workflows/dqe/triage_decision/workflow.py`  
**Purpose:** Makes triage routing decisions by consolidating multiple analyzer outputs (Watchwood, ARIMA base score) and DQE question answers.  
**Details:** Checks if issue is from support escalation, evaluates risk scores, determines redirect recommendations. Skips closed Saurons.  
**Owner Team:** PLATFORM_SDE (SEV_3)
