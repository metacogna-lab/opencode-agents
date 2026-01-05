---
description: Migrate a specific endpoint from Base44 to OpenAPI 3 REST implementation
agent: migrate_base44
model: anthropic/claude-3-5-sonnet-20241022
---

Execute a single Base44 → OpenAPI 3 endpoint migration using the TDD playbook.

## Preconditions
- Contracts available in `docs/openapi.*` and `docs/api-contracts.md`.
- Corresponding TypeScript types in place.
- Tests planned (unit/integration/e2e) with acceptance criteria documented.
- Feature branch created via `create-branch`.

## Migration Workflow
1. **Identify scope** – Confirm the exact Base44 SDK call(s), affected UI flows, and DB tables for the endpoint. Use `web_search` when researching migration patterns, REST best practices, or endpoint design strategies.
2. **Write/extend tests first** – Author or update Jest/Playwright specs covering:
   - Happy paths and edge cases
   - Auth/permission checks
   - Validation and error payloads
3. **Implement backend** – Build the REST handler adhering to the OpenAPI contract:
   - Explicit request validation (Zod/class-validator/etc.)
   - Authentication/authorization middleware
   - Consistent error handling (`problem+json` or documented schema)
4. **Update data layer** – Adjust services, repositories, and migrations if the new endpoint requires schema tweaks.
5. **Synchronize docs** – Reflect any refinements in TypeScript types and `docs/api-contracts.md`.
6. **Run and capture tests** – Execute relevant suites; collect logs for the migration report.
7. **Strategy update** – Append results, follow-ups, and TODOs to `.migration/strategy.md`.

## Deliverables
- Passing tests demonstrating the new REST endpoint.
- Implementation matching the documented contract (code + types + OpenAPI snippet).
- Updated strategy log with status, test evidence, and pending work.

## Guardrails
- No deviation from contracts without updating docs/tests first.
- Remove superseded Base44 code paths instead of leaving dead code.
- Escalate blockers (e.g., missing schema, unclear auth) before proceeding.

---
