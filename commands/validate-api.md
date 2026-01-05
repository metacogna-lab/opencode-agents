---
description: Validate API implementation against OpenAPI contracts and TypeScript types
agent: test_agent
model: anthropic/claude-3-5-sonnet-20241022
---

Confirm that the running API matches the documented contracts and type definitions.

## Preconditions
- Latest OpenAPI spec (`docs/openapi.*`) and TypeScript contracts available.
- API accessible locally or in staging.
- Test harnesses or contract validators ready (e.g., Schemathesis, Dredd, supertest suites).

## Validation Workflow
1. **Contract diff** – Compare implementation routes to OpenAPI paths/operations; note missing/extraneous endpoints.
2. **Schema checks** – Use tooling or targeted tests to assert request/response structures (status codes, payloads, error envelopes) align with the spec. Use `web_search` when researching validation tools, contract testing approaches, or API testing best practices.
3. **Auth & permissions** – Verify authentication schemes, scopes, and error responses behave as documented.
4. **Type alignment** – Ensure TypeScript handlers adhere to the declared interfaces/Zod schemas (no `any`, correct discriminated unions).
5. **Regression tests** – Run or extend contract-focused tests that hit every endpoint/edge case.
6. **Report findings** – For each discrepancy, capture:
   - Endpoint + scenario
   - Expected vs actual behavior
   - Severity/blocker status
7. **Update `.migration/strategy.md`** with validation status, pass/fail metrics, and assigned follow-ups.

## Deliverables
- Validation report summarizing checks performed, violations, and remediation recommendations.
- Updated tests or fixtures covering any discovered gaps.
- Strategy log entry documenting validation scope, results, and next steps.

## Guardrails
- Restrict edits to test/validation artifacts.
- When ambiguity exists in the contract, pause and request clarification instead of guessing.
- Prefer automated contract validation tools for repeatability; record commands used for future runs.

---
