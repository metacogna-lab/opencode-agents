---
description: Execute test suite for migration validation and regression testing
agent: test_agent
model: anthropic/claude-3-5-sonnet-20241022
---

Run the complete test suite to validate migration progress and ensure no regressions.

## Test Execution

1. **Unit Tests**: Run all unit tests in `__tests__/` and `tests/` directories
2. **Integration Tests**: Execute integration test suites
3. **E2E Tests**: Run Playwright end-to-end tests if available
4. **Contract Validation**: Verify tests align with OpenAPI contracts and TypeScript types

## Focus Areas

- Authentication and authorization flows
- API endpoint responses and error handling
- Data validation per contract specifications
- Permission checks and access control
- LLM/AI feature behaviors (black-box testing)

## Output

- Test execution results with pass/fail status
- Detailed failure reports with actionable feedback
- Test coverage summary
- Update `.migration/strategy.md` with test status and next steps

Only generate or modify test files - never alter production code.

