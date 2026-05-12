# CeleryMetrics - Clew Family Workflows (30-day window ending 2026-05-11)

**Source:** CloudWatch namespace `CeleryMetrics`, profile `transduction-workflows-service-prod-readonly`, region `us-east-1`
**Period:** 2026-04-11 to 2026-05-11
**Key finding:** Metrics require 3 dimensions: `Tenant`, `task`, `type`

---

## Summary by Task (All Tenants Combined)

| Task | Succeeded | Failed | Failure Rate |
|------|-----------|--------|--------------|
| clew_investigation_plan | 2,951 | 0 | 0.0% |
| clew_staleness_checker | 1,877 | 0 | 0.0% |
| clew_triage_decision | 1,258,953 | 56 | 0.004% |
| dqe_context_answerer | 186,329 | 1,380 | 0.74% |
| dqe_judge | 1,630,440 | 288 | 0.018% |
| dqe_question_generator | 293,912 | 1,182 | 0.40% |
| llm_q_and_a | 435,971 | 0 | 0.0% |
| llm_summary | 2,203,436 | 621 | 0.028% |
| llm_summary_persona | 2,491,108 | 47,191 | 1.86% |
| mitra_triage | 181,982 | 955 | 0.52% |
| mitra_triage_question | 210,143 | 369 | 0.18% |
| retrofit_llm_q_and_a | 14,534 | 0 | 0.0% |
| fetch_single_ticket | 887,768 | 0 | 0.0% |
| fetch_single_ticket_by_id_and_type | 54,068 | 0 | 0.0% |
| llm_q_and_a_with_fetched_tickets | 425,141 | 4,284 | 1.00% |
| process_attributes_create_custom_threads | 30,955 | 0 | 0.0% |
| process_attributes_llm_workflow | 404,304 | 0 | 0.0% |
| process_attributes_update_sauron | 397,485 | 0 | 0.0% |

**Grand Total: ~11.1M succeeded, ~56.3K failed (0.51% overall failure rate)**

---

## Breakdown by Tenant

### cloudsec (Primary Clew tenant - highest volume)

| Task | Succeeded | Failed |
|------|-----------|--------|
| clew_investigation_plan | 2,617 | 0 |
| clew_staleness_checker | 1,576 | 0 |
| clew_triage_decision | 1,258,953 | 56 |
| dqe_context_answerer | 97,842 | 1,342 |
| dqe_judge | 1,337,989 | 288 |
| dqe_question_generator | 197,838 | 1,122 |
| llm_q_and_a | 109,046 | 0 |
| llm_summary | 1,421,947 | 602 |
| llm_summary_persona | 2,293,222 | 42,174 |
| mitra_triage | 94,298 | 920 |
| mitra_triage_question | 170,966 | 353 |
| retrofit_llm_q_and_a | 14,534 | 0 |
| fetch_single_ticket | 264,183 | 0 |
| fetch_single_ticket_by_id_and_type | 54,068 | 0 |
| llm_q_and_a_with_fetched_tickets | 104,869 | 4,242 |
| process_attributes_create_custom_threads | 30,955 | 0 |
| process_attributes_llm_workflow | 97,111 | 0 |
| process_attributes_update_sauron | 90,282 | 0 |

**cloudsec subtotal: ~7.6M succeeded, ~51.1K failed (0.67% failure rate)**

### ord

| Task | Succeeded | Failed |
|------|-----------|--------|
| clew_investigation_plan | 334 | 0 |
| clew_staleness_checker | 301 | 0 |
| dqe_context_answerer | 88,487 | 38 |
| dqe_judge | 292,451 | 0 |
| dqe_question_generator | 96,074 | 60 |
| llm_q_and_a | 87,707 | 0 |
| llm_summary | 380,030 | 0 |
| llm_summary_persona | 104,759 | 1,592 |
| mitra_triage | 87,684 | 35 |
| mitra_triage_question | 39,177 | 16 |
| fetch_single_ticket | 192,516 | 0 |
| llm_q_and_a_with_fetched_tickets | 87,141 | 42 |
| process_attributes_llm_workflow | 81,238 | 0 |
| process_attributes_update_sauron | 81,243 | 0 |

**ord subtotal: ~1.7M succeeded, ~1.8K failed (0.11% failure rate)**

### aws-infrasec

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_q_and_a | 227,875 | 0 |
| llm_summary | 227,880 | 0 |
| llm_summary_persona | 2,034 | 320 |
| fetch_single_ticket | 417,796 | 0 |
| llm_q_and_a_with_fetched_tickets | 221,798 | 0 |
| process_attributes_llm_workflow | 219,770 | 0 |
| process_attributes_update_sauron | 219,775 | 0 |

**aws-infrasec subtotal: ~1.5M succeeded, 320 failed (0.02% failure rate)**

### cirt

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_q_and_a | 7,105 | 0 |
| llm_summary | 7,105 | 0 |
| llm_summary_persona | 3,815 | 108 |
| fetch_single_ticket | 6,017 | 0 |
| llm_q_and_a_with_fetched_tickets | 7,097 | 0 |
| process_attributes_llm_workflow | 3,848 | 0 |
| process_attributes_update_sauron | 3,848 | 0 |

### cloudops-resp-eng

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_summary | 49,856 | 0 |
| llm_summary_persona | 24,133 | 208 |

### cloudops-sec-sup

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_summary | 54,977 | 19 |
| llm_summary_persona | 23,430 | 0 |

### corpsec

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_summary | 39,757 | 0 |
| llm_summary_persona | 26,530 | 2,755 |

### cloudsec-china

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_q_and_a | 1,471 | 0 |
| llm_summary | 1,471 | 0 |
| llm_summary_persona | 589 | 0 |
| fetch_single_ticket | 3,985 | 0 |
| llm_q_and_a_with_fetched_tickets | 1,470 | 0 |
| process_attributes_llm_workflow | 820 | 0 |
| process_attributes_update_sauron | 820 | 0 |

### smgs-escalations

| Task | Succeeded | Failed |
|------|-----------|--------|
| llm_q_and_a | 2,767 | 0 |
| llm_summary | 2,767 | 0 |
| llm_summary_persona | 1,253 | 33 |
| fetch_single_ticket | 3,271 | 0 |
| llm_q_and_a_with_fetched_tickets | 2,766 | 0 |
| process_attributes_llm_workflow | 1,517 | 0 |
| process_attributes_update_sauron | 1,517 | 0 |

### Other tenants (low volume)

| Tenant | Task | Succeeded | Failed |
|--------|------|-----------|--------|
| sdo-ops | llm_summary | 4,590 | 0 |
| sdo-ops | llm_summary_persona | 2,711 | 0 |
| secops-risk-aws | llm_summary | 40 | 0 |
| secops-risk-aws | llm_summary_persona | 10 | 0 |
| secops-risk-corp | llm_summary | 60 | 0 |
| secops-risk-corp | llm_summary_persona | 10 | 1 |
| us-adc-incident | llm_summary | 12,956 | 0 |
| us-adc-incident | llm_summary_persona | 8,612 | 0 |

---

## Key Observations

1. **Clew-specific tasks** (`clew_investigation_plan`, `clew_staleness_checker`, `clew_triage_decision`) only run on `cloudsec` and `ord` tenants
2. **clew_triage_decision** is the highest-volume Clew task at ~1.26M executions/30d with near-zero failures
3. **llm_summary_persona** has the highest failure rate (1.86%) — mostly on `cloudsec` tenant (42K failures)
4. **DQE tasks** run on `cloudsec` and `ord` only, with `dqe_judge` being highest volume (~1.6M)
5. **Mitra tasks** run on `cloudsec` and `ord` only, ~182K succeeded with 0.52% failure rate
6. **cloudsec** tenant dominates volume (~68% of all executions)
7. **llm_summary** is the most widely-used task across all tenants (12 tenants use it)

---

## Raw Data (pipe-delimited: Tenant|Task|Type|Count)

```
aws-infrasec|llm_q_and_a|task-succeeded|227875
aws-infrasec|llm_summary|task-succeeded|227880
aws-infrasec|llm_summary_persona|task-failed|320
aws-infrasec|llm_summary_persona|task-succeeded|2034
aws-infrasec|fetch_single_ticket|task-succeeded|417796
aws-infrasec|llm_q_and_a_with_fetched_tickets|task-succeeded|221798
aws-infrasec|process_attributes_llm_workflow|task-succeeded|219770
aws-infrasec|process_attributes_update_sauron|task-succeeded|219775
cirt|llm_q_and_a|task-succeeded|7105
cirt|llm_summary|task-succeeded|7105
cirt|llm_summary_persona|task-failed|108
cirt|llm_summary_persona|task-succeeded|3815
cirt|fetch_single_ticket|task-succeeded|6017
cirt|llm_q_and_a_with_fetched_tickets|task-succeeded|7097
cirt|process_attributes_llm_workflow|task-succeeded|3848
cirt|process_attributes_update_sauron|task-succeeded|3848
cloudops-resp-eng|llm_summary|task-succeeded|49856
cloudops-resp-eng|llm_summary_persona|task-failed|208
cloudops-resp-eng|llm_summary_persona|task-succeeded|24133
cloudops-sec-sup|llm_summary|task-failed|19
cloudops-sec-sup|llm_summary|task-succeeded|54977
cloudops-sec-sup|llm_summary_persona|task-succeeded|23430
cloudsec|clew_investigation_plan|task-succeeded|2617
cloudsec|clew_staleness_checker|task-succeeded|1576
cloudsec|clew_triage_decision|task-failed|56
cloudsec|clew_triage_decision|task-succeeded|1258953
cloudsec|dqe_context_answerer|task-failed|1342
cloudsec|dqe_context_answerer|task-succeeded|97842
cloudsec|dqe_judge|task-failed|288
cloudsec|dqe_judge|task-succeeded|1337989
cloudsec|dqe_question_generator|task-failed|1122
cloudsec|dqe_question_generator|task-succeeded|197838
cloudsec|llm_q_and_a|task-succeeded|109046
cloudsec|llm_summary|task-failed|602
cloudsec|llm_summary|task-succeeded|1421947
cloudsec|llm_summary_persona|task-failed|42174
cloudsec|llm_summary_persona|task-succeeded|2293222
cloudsec|mitra_triage|task-failed|920
cloudsec|mitra_triage|task-succeeded|94298
cloudsec|mitra_triage_question|task-failed|353
cloudsec|mitra_triage_question|task-succeeded|170966
cloudsec|retrofit_llm_q_and_a|task-succeeded|14534
cloudsec|fetch_single_ticket|task-succeeded|264183
cloudsec|fetch_single_ticket_by_id_and_type|task-succeeded|54068
cloudsec|llm_q_and_a_with_fetched_tickets|task-failed|4242
cloudsec|llm_q_and_a_with_fetched_tickets|task-succeeded|104869
cloudsec|process_attributes_create_custom_threads|task-succeeded|30955
cloudsec|process_attributes_llm_workflow|task-succeeded|97111
cloudsec|process_attributes_update_sauron|task-succeeded|90282
cloudsec-china|llm_q_and_a|task-succeeded|1471
cloudsec-china|llm_summary|task-succeeded|1471
cloudsec-china|llm_summary_persona|task-succeeded|589
cloudsec-china|fetch_single_ticket|task-succeeded|3985
cloudsec-china|llm_q_and_a_with_fetched_tickets|task-succeeded|1470
cloudsec-china|process_attributes_llm_workflow|task-succeeded|820
cloudsec-china|process_attributes_update_sauron|task-succeeded|820
corpsec|llm_summary|task-succeeded|39757
corpsec|llm_summary_persona|task-failed|2755
corpsec|llm_summary_persona|task-succeeded|26530
ord|clew_investigation_plan|task-succeeded|334
ord|clew_staleness_checker|task-succeeded|301
ord|dqe_context_answerer|task-failed|38
ord|dqe_context_answerer|task-succeeded|88487
ord|dqe_judge|task-succeeded|292451
ord|dqe_question_generator|task-failed|60
ord|dqe_question_generator|task-succeeded|96074
ord|llm_q_and_a|task-succeeded|87707
ord|llm_summary|task-succeeded|380030
ord|llm_summary_persona|task-failed|1592
ord|llm_summary_persona|task-succeeded|104759
ord|mitra_triage|task-failed|35
ord|mitra_triage|task-succeeded|87684
ord|mitra_triage_question|task-failed|16
ord|mitra_triage_question|task-succeeded|39177
ord|fetch_single_ticket|task-succeeded|192516
ord|llm_q_and_a_with_fetched_tickets|task-failed|42
ord|llm_q_and_a_with_fetched_tickets|task-succeeded|87141
ord|process_attributes_llm_workflow|task-succeeded|81238
ord|process_attributes_update_sauron|task-succeeded|81243
sdo-ops|llm_summary|task-succeeded|4590
sdo-ops|llm_summary_persona|task-succeeded|2711
secops-risk-aws|llm_summary|task-succeeded|40
secops-risk-aws|llm_summary_persona|task-succeeded|10
secops-risk-corp|llm_summary|task-succeeded|60
secops-risk-corp|llm_summary_persona|task-failed|1
secops-risk-corp|llm_summary_persona|task-succeeded|10
smgs-escalations|llm_q_and_a|task-succeeded|2767
smgs-escalations|llm_summary|task-succeeded|2767
smgs-escalations|llm_summary_persona|task-failed|33
smgs-escalations|llm_summary_persona|task-succeeded|1253
smgs-escalations|fetch_single_ticket|task-succeeded|3271
smgs-escalations|llm_q_and_a_with_fetched_tickets|task-succeeded|2766
smgs-escalations|process_attributes_llm_workflow|task-succeeded|1517
smgs-escalations|process_attributes_update_sauron|task-succeeded|1517
us-adc-incident|llm_summary|task-succeeded|12956
us-adc-incident|llm_summary_persona|task-succeeded|8612
```
