---
description: Execute test suite for migration validation and regression testing
agent: test_agent
model: anthropic/claude-3-5-sonnet-20241022
---

Run all relevant tests to verify migration progress. Only create/modify test assets; do not touch production code.

## Preconditions
- Contracts/specs up to date.
- Latest implementation changes pulled into the working tree.
- Test environment variables/config ready.

## Execution Steps
1. **Plan coverage** – List which suites must run (unit, integration, e2e, contract, smoke) and the files impacted.
2. **Prepare fixtures** – Ensure required seed data, mock services, and OpenAPI mocks exist; update or add fixtures inside `tests/` as needed.
3. **Run suites** – Execute:
   - `npm/yarn test` (unit + integration)
   - Specialized scripts for contract or schema validation
   - Playwright/Cypress for e2e flows touching migrated endpoints
4. **Capture results** – Save or summarize CLI output, screenshots, traces, or coverage reports for documentation.
5. **Analyze failures** – Triages issues with actionable notes (expected vs. regression, suspected owner, reproduction steps).
6. **Report** – Update `.migration/strategy.md` (and relevant docs) with pass/fail status, coverage gaps, and next actions.

## Deliverables
- Updated/added test files representing new migration scenarios.
- Test run summary including commands executed, pass/fail counts, and logs.
- Strategy log entry describing coverage achieved and outstanding gaps.

## Guardrails
- Never modify production code while in this command; restrict edits to test sources/fixtures.
- Prefer deterministic tests that assert observable behaviors from the contracts.
- When tests expose contract drift, document the discrepancy before rerunning suites.

---
