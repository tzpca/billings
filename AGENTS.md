# AGENTS.md — Project Billings

Project rules for `tzpca/billings`. Org-wide rules live in `tzpca/agent-config` (`AGENTS.md`, `roster.yaml`, `workflows/build-workflow.md`). If this file conflicts with a direct instruction from the Owner, the Owner's instruction wins.

## Project

- **Purpose:** A single-owner billing and invoicing web app for customers, basic products, one-time emailed invoices and recurring billing.
- **Owner bot:** `project-billings`
- **Live site / preview:** none (not yet deployed)
- **Design:** `DESIGN.md`
- **Specs:** `specs/` (active work only; merged specs go to `specs/archive/`)

## Setup and commands

The application stack is not yet chosen, and there is no application code. Add install, build, test and local preview commands here when the app is created. Current checks run through `.github/workflows/ci.yml`.

## Layout

| Path | Purpose |
| --- | --- |
| `README.md` | Project overview and documentation links |
| `AGENTS.md` | Project rules for agents |
| `DESIGN.md` | Architecture guardrails and active decisions |
| `specs/TEMPLATE.md` | Template for feature specs |
| `.github/workflows/ci.yml` | GitHub Actions CI |
| `.github/ISSUE_TEMPLATE/feature-spec.md` | GitHub issue template for feature specs |
| `.github/PULL_REQUEST_TEMPLATE.md` | Pull request template |
| `.gitignore` | Files excluded from version control |

## Rules for this project

- Follow the v2 build workflow in `tzpca/agent-config/workflows/build-workflow.md`. The
  full path uses a frozen spec and independent QA by `@Test`. The fast path (copy/doc
  tweaks, CI/config tweaks, test-only fixes, small single-concern bugfixes) goes Project
  Manager → Code → Code Planner, with no spec and no `@Test`.
- Code and permanent tests are the source of truth for what this project does. Keep `DESIGN.md` a compact guardrail document; update it in place only when architecture, constraints or hard-to-reverse decisions change.
- `specs/` holds only active full-path work; archive merged specs to `specs/archive/` or delete
  them. Fast-path changes use the intake Issue and have no spec file.
- Track tasks, bugs and blockers in GitHub Issues; use the pointer handoffs in `tzpca/agent-config/standards/handoffs.md`.
- Commit as `tzpca <370948749+tzpca@users.noreply.github.com>`.
- No personal information or secrets in code, docs, data files or commits.
- Reconstruct current project state from open GitHub Issues, open PRs and repository files.
- Keep core billing logic behind the `PaymentProvider`, persistence/repository and `EmailProvider` boundaries. Use PayPal Sandbox only until the Owner approves live payments, and use synthetic data in tests.

## Release

- Merge requires green CI and `@Code Planner` review. The full path also requires independent QA
  PASS from `@Test`; the fast path does not.
- On the full path, `@Test` must not re-run suites that CI already passed on the exact PR head SHA;
  its independent QA covers checks that CI does not cover.
- Owner approval via the Project Manager is required for payment, billing, live-credential and schema changes, and for all production deploys.
