---
name: Feature spec
about: Five-section v2 feature spec for Project Billings (owned by @Code Planner)
title: "[Spec] "
labels: ["spec"]
---

## 1. Goal & Non-Goals

**Goal:**

**Non-Goals (explicitly out of scope):**

## 2. Behavior, Copy & Assets

- Behavior:
- Copy (`@curator` output, if any):
- Assets (`@graphic designer` output, if any):

## 3. Technical Contract

- Files/modules to touch:
- Interfaces:
- Storage / schemas:
- Idempotency:
- Fallbacks:

## 4. Testable Acceptance Criteria

- **AC-1:** Given … When … Then …
- **AC-2:** Given … When … Then …

## 5. Guardrails & Release Gate

- Risk tier: Low / High (High = payment flows, billing logic, schema migrations)
- Required CI checks: `secret-and-pii-scan`, `build-lint-test`
- Retry cap: 3 `@Code ↔ @Test` fix cycles; cycle 4 escalates to @Code Planner
- Merge: auto-merge allowed only for Low risk after green CI + @Test QA PASS; High risk requires PM/Tommy sign-off
