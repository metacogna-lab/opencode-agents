---
description: Generate OpenAPI 3 contracts and TypeScript types from analysis documentation
agent: base44_analysis
model: anthropic/claude-3-5-sonnet-20241022
---

Translate analysis findings into enforceable contracts. Stay documentation-focused; implementation will be handled by `migrate_base44`.

## Preconditions
- Latest analysis docs and `.migration/strategy.md` reviewed.
- Agreement on endpoint scope and auth requirements.
- Locations confirmed for OpenAPI spec (`docs/openapi.yaml|json`) and TS types (`src/types/contracts.ts` or similar).

## Contracting Workflow
1. **Inventory requirements** – List every endpoint/entity requiring a contract, referencing the source analysis note.
2. **Draft OpenAPI entries** – For each endpoint document:
   - Path, verb, summary/description
   - Request parameters/body schema with validation rules
   - Response objects, error payloads, rate limits, versioning info
   - Auth/permission requirements
   - Use `web_search` when researching OpenAPI schema patterns, authentication strategies, or REST API best practices
3. **Define TypeScript types** – Generate strict types or Zod schemas for request/response/error shapes. Reject `any`; prefer discriminated unions for errors.
4. **Sync docs** – Update `docs/api-contracts.md` with:
   - Endpoint tables
   - Example requests/responses
   - Auth guidance and edge cases
5. **Traceability** – Cross-reference each contract back to the feature or story it satisfies inside `.migration/strategy.md`.
6. **Validation** – Run schema linters/tests if available (read-only). Capture issues for follow-up.

## Deliverables
- Updated OpenAPI spec stored in `docs/`.
- Companion TypeScript definitions committed to the agreed location.
- `docs/api-contracts.md` additions summarizing endpoints, schemas, and examples.
- Strategy log entry listing newly documented endpoints and any open questions.

## Guardrails
- Do not modify application logic; output only documentation and type definitions.
- Keep contracts source-of-truth; implementation agents must not need to reinterpret behavior.
- Surface ambiguities with TODOs plus owner assignments in `.migration/strategy.md`.

---
