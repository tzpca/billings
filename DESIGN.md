# Project Billings — Design

**Code and permanent tests are the sole source of truth for what the project does.** This document records the lasting principles, boundaries and constraints of Project Billings. Update it in place only when architecture, module boundaries, constraints or hard-to-reverse decisions change.

## Design principles

- Keep the app lightweight and simple for a single owner to run.
- Keep core billing logic independent of vendors and infrastructure; prefer serverless hosting.
- Treat money-changing operations as sensitive: make them correct, repeatable and auditable.
- Keep UI wording in locale files where applicable, routed through `@curator`.

## Goals & Non-goals

**Goals**

- Provide a single-owner billing and invoicing web app for customers, basic products, one-time emailed invoices and recurring billing.
- Allow payment processors, storage and email delivery to be replaced without rewriting core billing logic.

**Non-goals**

- Multi-tenant or multi-user accounts.
- Live payments for now; use the payment sandbox only until the Owner approves otherwise.

## Architecture & Module Boundaries

The web UI calls the core billing services. Those services depend only on provider-neutral interfaces:

- **`PaymentProvider`**: invoicing, payments, recurring billing and verified payment events. Provider-specific adapters implement it.
- **Persistence/repository**: stores the app's own customer and product data, billing records and mappings between app records and external provider IDs.
- **`EmailProvider`**: delivers billing-related email.

App data flows between the core and its repositories; core services use the payment and email adapters for external interactions, and verified payment events flow back through the core to update stored state.

## Hard Constraints & Invariants

- **Accessibility:** Core actions must be keyboard accessible, with labelled form controls and readable error messages.
- **Performance:** No numeric targets yet; avoid unnecessary external calls and keep idle hosting requirements low.
- **Privacy and security:** No personal information or secrets in the repository, logs or test fixtures; use synthetic fixtures only. Never store card or bank details. Restrict app administration to the authenticated Owner.
- **Payment integrity:** Enforce idempotency keys on invoice and payment mutations, maintain an immutable audit trail for billing state transitions, and verify webhook signatures before processing.
- **Stack and dependencies:** Application stack and hosting are not yet chosen. Any choice must preserve the boundaries above. Minimize third-party dependencies.

## Testing & CI

- Unit tests: `tests/unit/` — command to be defined with the stack
- E2E tests: `tests/e2e/` — command to be defined with the stack
- Test catalog: `tests/README.md`
- CI: `.github/workflows/ci.yml`

## Active Decisions

Only hard-to-reverse architectural choices. When a decision is reversed, mark it `Superseded by D-00N` and move it to the archive below so the active list stays short.

| ID | Date | Decision | Alternatives rejected | Status |
| --- | --- | --- | --- | --- |
| D-001 | 2026-12-27 | Start with PayPal Sandbox behind a provider-neutral `PaymentProvider` interface, so Stripe or other providers can be swapped in later. | Direct integration with PayPal APIs: rejected because it would couple core billing logic to one processor. | Active |

<details>
<summary>Archived decisions</summary>

No archived decisions.

</details>
