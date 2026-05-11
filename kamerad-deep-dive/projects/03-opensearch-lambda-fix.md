# Project: EUSC OpenSearch Lambda Fix

## Overview
| | |
|---|---|
| **Timeline** | January 2026 |
| **Role** | Sole debugger and fixer |
| **Scope** | Fix 502 errors in the DDB-to-OpenSearch sync Lambda in the EUSC partition |
| **Ticket** | OpRes-EMEA-57 |
| **Packages** | AWSSECKameradLambda, AWSSECKameradCDK |

---

## Goal

Resolve a production issue where the `ddb_to_opensearch` Lambda function was returning 502 errors in the newly deployed EUSC partition. This Lambda is critical — it syncs DynamoDB state changes (stack creation, permission updates, role changes) to OpenSearch, which powers the search functionality in the Kamerad UI.

Without this sync working, EUSC users could create stacks but couldn't search for them — a broken core experience.

---

## What Was Done

1. **Root cause analysis**: Investigated CloudWatch logs and identified that the Lambda was failing to connect to the OpenSearch domain in EUSC due to endpoint configuration differences
2. **Diagnosis**: The OpenSearch client was constructing the endpoint URL using a pattern that worked in commercial/GovCloud/China but not in EUSC (different domain suffix for the `eusc-de-east-1` region)
3. **Fix implementation**: Updated the OpenSearch endpoint resolution logic to handle the EUSC partition's domain format
4. **OpenSearch instance sizing**: Also changed the OpenSearch instance from the initial configuration to `t3.small` (appropriate for EUSC's low initial traffic volume), saving cost while maintaining functionality
5. **Verification**: Confirmed DDB stream events were flowing through to OpenSearch correctly post-fix

---

## Technical Challenges

1. **Partition-specific endpoint formats**: AWS service endpoints follow different patterns across partitions. EUSC uses a unique domain suffix that wasn't covered by the existing endpoint construction logic.
2. **Silent failure mode**: The Lambda was invoked by DDB Streams but failing silently (no user-visible error) — data just wasn't appearing in search. Required proactive monitoring to detect.
3. **Limited debugging tools in EUSC**: Fewer operational tools available in the new partition, making diagnosis harder.

---

## Impact & Results

- **Restored search functionality** in EUSC — users can now find their Kamerad stacks via the UI search
- **Prevented data loss** — DDB Streams has a 24-hour retention window; fixing within that window meant no events were permanently lost
- **Improved resilience** — the fix handles all current and future partition endpoint formats generically

---

## Interview Talking Points

1. **Operational debugging**: Identified and fixed a production issue in a newly deployed partition with limited tooling
2. **Understanding distributed systems**: DDB Streams → Lambda → OpenSearch pipeline — failure in one component silently breaks downstream functionality
3. **Partition awareness**: Deep understanding of how AWS service endpoints differ across partitions
