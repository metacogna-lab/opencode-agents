---
description: Create a new git feature branch for migration work
agent: migrate_base44
model: anthropic/claude-3-5-sonnet-20241022
---

Create and switch to a scoped feature branch before starting migration work.

## Preconditions
- Migration scope defined (analysis, endpoint, contracts, tests, docs).
- Clean working tree or all pending changes committed/stashed.

## Workflow
1. **Request approval** for git/bash commands (per Plan permissions).
2. **Choose branch name** using the convention:
   - Analysis: `feat/openapi3-migration-analysis`
   - Endpoint: `feat/migrate-<endpoint>`
   - Contracts: `feat/openapi-contracts`
   - Tests: `feat/migration-tests`
   - Docs: `feat/migration-docs`
3. **Create & switch** – Run `git checkout -b <branch-name>` once approved.
4. **Verify state** – Capture `git status -sb` output (read-only) to confirm the new branch.
5. **Log in strategy** – Add a `.migration/strategy.md` entry noting the new branch, scope, and owner.

## Deliverables
- Active feature branch aligned to the migration phase.
- Strategy log entry referencing the branch name and objective.

## Guardrails
- Never reuse stale branches; create new ones per feature scope.
- Do not proceed with migrations without confirming branch creation.
- Keep branch names descriptive and kebab-cased for traceability.

---
