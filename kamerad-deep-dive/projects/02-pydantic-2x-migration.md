# Project: Pydantic 2.x Migration

## Overview
| | |
|---|---|
| **Timeline** | February 2026 |
| **Role** | Sole implementer |
| **Scope** | Upgrade Python-pydantic from 1.x to 2.x across the Kamerad Lambda backend |
| **CR** | CR-253788310 |
| **Commits** | 1 (16bb5a4) |

---

## Goal

Upgrade the Kamerad backend (FastAPI + Mangum on Lambda) from Pydantic 1.x to Pydantic 2.x to maintain compatibility with newer FastAPI versions and resolve dependency conflicts in the Brazil build system.

Pydantic 2.x is a breaking change with a completely rewritten core (Rust-based `pydantic-core`), new validation semantics, and deprecated APIs. The migration was necessary because upstream FastAPI versions dropped Pydantic 1.x support.

---

## What Was Done

1. **Dependency analysis**: Identified all Pydantic model usage across the Lambda codebase — request/response models in controllers, configuration models, and validation schemas
2. **API migration**: Updated deprecated Pydantic 1.x patterns:
   - `validator` → `field_validator`
   - `root_validator` → `model_validator`
   - `.dict()` → `.model_dump()`
   - `.parse_obj()` → `.model_validate()`
   - `Config` inner class → `model_config` dict
   - `Optional[X] = None` field defaults
3. **Brazil dependency resolution**: Updated `Python-pydantic` version target in the Brazil package config to resolve to 2.x
4. **Testing**: Verified all API endpoints still function correctly with the new validation behavior (Pydantic 2.x is stricter by default)

---

## Technical Challenges

1. **Breaking validation changes**: Pydantic 2.x is stricter about type coercion — fields that previously accepted strings for int fields now reject them. Required auditing all API inputs.
2. **Brazil dependency graph**: Pydantic 2.x pulls in `pydantic-core` (Rust extension) which needed to be available in the Brazil version set. Required coordination with the version set.
3. **Backward compatibility**: Had to ensure the migration didn't break any existing API contracts — same request/response shapes for all 20+ endpoints.
4. **FastAPI integration**: FastAPI uses Pydantic internally for request parsing, response serialization, and OpenAPI schema generation — all had to work correctly post-migration.

---

## Impact & Results

- **Unblocked future FastAPI upgrades** — Kamerad can now track latest FastAPI releases
- **Performance improvement** — Pydantic 2.x is 5-17x faster than 1.x for validation (Rust core)
- **Reduced technical debt** — eliminated deprecated API usage before it became a blocker
- **Zero API contract changes** — all existing clients (frontend, SigV4 callers) continued working without modification

---

## Tradeoffs & Alternatives Considered

**Decision**: Big-bang migration (all models in one CR) vs. Pydantic's compatibility shim (`from pydantic.v1 import...`)  
**Alternative**: Use the v1 compatibility layer and migrate models incrementally over weeks  
**Reasoning**: The compatibility shim creates a split codebase where some models use v1 patterns and others use v2 — confusing for contributors and blocks linting/tooling upgrades. One atomic migration ensures consistency  
**Accepted downside**: Larger blast radius — if any model breaks, the entire CR must be reverted. Required thorough testing of all 20+ endpoints in one pass

---

**Decision**: Accepted Pydantic 2.x's stricter validation defaults vs. setting `model_config = {"strict": False}` globally  
**Alternative**: Disable strict mode globally to preserve backward-compatible coercion behavior  
**Reasoning**: Strict validation catches real bugs (e.g., string "123" passed where int expected). Looser validation masks API contract violations that could cause subtle downstream issues  
**Accepted downside**: Required auditing all API inputs to ensure callers send correct types. Some existing tests needed updating where they relied on implicit coercion

---

**Decision**: Took dependency on `pydantic-core` (Rust binary extension)  
**Alternative**: Stay on Pydantic 1.x (pure Python, no binary deps)  
**Reasoning**: 5-17x validation performance improvement matters for Lambda cold starts and high-frequency handlers (PermissionSync at 8,640 invocations/month). The Brazil build system supports Rust extensions  
**Accepted downside**: More complex build chain; binary must be compiled for Lambda's runtime architecture (x86_64 AL2)

---

## Interview Talking Points

1. **Dependency management at scale**: Migrating a major dependency in a production system serving 2,790 instances with zero downtime
2. **Breaking change handling**: Systematic approach — audit all usage, migrate patterns, verify contracts preserved
3. **Proactive maintenance**: Addressed the migration before it became a blocker, not after
