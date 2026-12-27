# Project Billings

Project Billings sends and tracks invoices and processes payments.

## Source of truth

- [DESIGN.md](DESIGN.md) — lasting system truth: stack, structure, schemas, conventions, and standing constraints.
- [specs/TEMPLATE.md](specs/TEMPLATE.md) — the five-section per-feature spec template (specs may also live in GitHub Issues via the [feature spec issue template](.github/ISSUE_TEMPLATE/feature-spec.md)).
- [.github/workflows/ci.yml](.github/workflows/ci.yml) — GitHub Actions CI: secret/PII scan plus build, lint, and tests on every pull request and every push to `main`.

## v2 multi-agent workflow

Work is scoped by the Project Billings project manager, designed and specified by @Code Planner, implemented by @Code (with unit tests), and independently verified by @Test (functional, integration, and E2E tests written from the spec's acceptance criteria). GitHub Actions CI replaces @Build. See [DESIGN.md](DESIGN.md#v2-multi-agent-development-workflow) for roles, the fast path, the 3-retry cap, and risk-based release gates.

**Handoff convention:** pass only the spec/issue link, the PR URL, the branch/commit SHA, and a pass/fail summary. The details live in the repo, not in chat. Use the [pull request template](.github/PULL_REQUEST_TEMPLATE.md) for PR handoffs.
