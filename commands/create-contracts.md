---
description: Generate OpenAPI 3 contracts and TypeScript types from analysis documentation
agent: base44_analysis
model: anthropic/claude-3-5-sonnet-20241022
---

Generate OpenAPI 3.0 compliant contracts and TypeScript type definitions from analysis documentation.

## Process

1. **Review Analysis**: Read `.migration/strategy.md` and `docs/` for endpoint requirements
2. **Create OpenAPI Spec**: Generate complete OpenAPI 3.0 YAML/JSON specification including:
   - All endpoint definitions (GET, POST, PUT, PATCH, DELETE)
   - Request/response schemas with validation rules
   - Authentication and authorization requirements
   - Error response formats
   - Rate limiting and versioning strategies
3. **Generate TypeScript Types**: Create strict TypeScript interfaces/types:
   - Input/output models for each endpoint
   - Error types and response shapes
   - Authentication token types
   - No use of `any` - prefer `zod` or explicit interfaces
4. **Document Contracts**: Update `docs/api-contracts.md` with:
   - Endpoint reference tables
   - Schema definitions
   - Example requests/responses
   - Authentication guide

## Output Location

- OpenAPI spec: `docs/openapi.yaml` or `docs/openapi.json`
- TypeScript types: `src/types/contracts.ts` or as specified
- Contract documentation: `docs/api-contracts.md`

Ensure all contracts are derived from actual use cases, not guesswork.

