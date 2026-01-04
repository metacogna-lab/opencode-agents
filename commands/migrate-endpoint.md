---
description: Migrate a specific endpoint from Base44 to OpenAPI 3 REST implementation
agent: migrate_base44
model: anthropic/claude-3-5-sonnet-20241022
---

Migrate a single endpoint from Base44 SDK to OpenAPI 3 REST following TDD principles.

## Migration Workflow

1. **Identify Endpoint**: Review Base44 SDK usage and identify the endpoint to migrate
2. **Write Tests First**: Create `*.test.ts` or Playwright specs for:
   - Expected request/response behaviors
   - Error cases and edge conditions
   - Authentication requirements
   - Data validation rules
3. **Define Contracts**: Ensure TypeScript types and OpenAPI schemas exist in `docs/api-contracts.md`
4. **Implement Backend**: Create OpenAPI 3 REST endpoint:
   - Use explicit input/output models
   - Implement authentication/authorization
   - Add proper error handling
   - Document with TsDoc comments
5. **Run Tests**: Execute test suite and ensure all tests pass
6. **Update Documentation**: Update `.migration/strategy.md` with completion status

## Requirements

- Backend-first approach - frontend integration comes after backend is tested
- All tests must pass before considering endpoint complete
- Follow strict TypeScript typing (no `any`)
- Document security, performance, and edge cases

Specify the endpoint name or path when invoking this command.

