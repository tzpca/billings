# DESIGN.md — Project Billings

Living, repo-level system truth. Update this document whenever a pull request changes the architecture.

## Purpose & Scope

Project Billings sends and tracks invoices and processes payments.

## Tech Stack & Folder Structure

TBD — owned by @Code Planner in initial architecture spec/PR.

## Data & API Schemas

TBD — owned by @Code Planner.

## Naming & Coding Conventions

- Clean, modular, deterministic code.
- UI wording lives in locale files where applicable, routed through `@curator`.
- One reusable test suite is maintained in the repo and run by CI.

## Standing Constraints (Day 1)

### Privacy & No-PII

- Never commit real customer names, emails, addresses, phone numbers, or production data.
- Use synthetic fixtures only.
- Scrub PII from logs.

### Payment & Security Boundaries

- Never commit secrets, API keys, webhook signing secrets, or live card/bank details.
- Enforce idempotency keys on invoice and payment mutations.
- Maintain an immutable audit trail for billing state transitions.
- Verify webhook signatures before processing.

### Git Identity

- All commits use author `tzpca` and the GitHub noreply email (`370948749+tzpca@users.noreply.github.com`).

## v2 Multi-Agent Development Workflow

### Single source of truth

- `DESIGN.md` holds lasting system truth.
- Per-feature specs live in GitHub Issues or `specs/<feature>.md`, owned by @Code Planner, using the five sections in [specs/TEMPLATE.md](specs/TEMPLATE.md).

### Streamlined handoffs

Pass only the spec/issue link, PR URL, branch/commit SHA, and pass/fail summary.

### Roles & Test Ownership

- **Project Billings (PM):** Single human interface with Tommy; product/UI/UX scope; live rendered review; high-risk release sign-off.
- **@Code Planner:** Technical design, maintains `DESIGN.md`, writes feature specs and black-box Acceptance Criteria (`AC-1..N`), reviews PRs, and merges after green CI + @Test QA PASS.
- **@Code:** Implements features, writes **unit tests** alongside code, opens PRs, and gets CI green.
- **GitHub Actions CI (replaces @Build):** Runs deterministic build, lint/typecheck, unit + regression tests, and secret/PII scan on every PR push. @Build is dropped from the standard loop and is a fallback only.
- **@Test:** Independent QA; owns **functional, integration, and E2E/UI tests** written from spec ACs (independent of @Code's internals), plus preview/live verification and security/privacy sanity checks in one reusable repo test suite; sends independent QA PASS directly to @Code Planner as the merge gate.
- **Specialists:** `@curator` (copy/wording) and `@graphic designer` (vector art) connect two-way to PM and @Code Planner; `@Procurement` supports @Code Planner, @Code, @Test, and `@graphic designer`.

### Fast path

Trivial copy/config/small UI edits can go `PM ↔ @Code` directly, still gated by CI.

### 3-retry cap

`@Code ↔ @Test` fix cycles cap at 3; cycle 4 escalates back to @Code Planner.

### Risk-based release gates

- Green CI + @Test QA PASS are required before merge.
- Auto-merge only for low-risk changes.
- High-risk changes (payment flows, billing logic, schema migrations) require PM/Tommy sign-off.
