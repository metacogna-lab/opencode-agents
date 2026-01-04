---
description: Validate API implementation against OpenAPI contracts and TypeScript types
agent: test_agent
model: anthropic/claude-3-5-sonnet-20241022
---

Validate that the implemented API endpoints match the documented OpenAPI contracts and TypeScript type definitions.

## Validation Steps

1. **Contract Comparison**: Compare implemented endpoints with OpenAPI specification:
   - Verify all documented endpoints exist
   - Check request/response schemas match
   - Validate authentication requirements are enforced
   - Confirm error responses follow documented format
2. **Type Checking**: Ensure TypeScript types align with implementation:
   - Input types match request handlers
   - Output types match response shapes
   - No type mismatches or `any` usage
3. **Test Coverage**: Verify test coverage for all contract requirements:
   - All endpoints have corresponding tests
   - Error cases are covered
   - Authentication flows are tested
4. **Documentation Sync**: Check that `docs/api-contracts.md` matches actual implementation

## Output

- Validation report with any discrepancies found
- List of missing tests or incomplete implementations
- Recommendations for fixing contract drift
- Update `.migration/strategy.md` with validation status

Focus on observable behaviors and contract compliance, not implementation details.

