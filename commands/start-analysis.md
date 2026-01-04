---
description: Initialize Base44 analysis phase - analyze codebase and create migration strategy
agent: base44_analysis
model: anthropic/claude-3-5-sonnet-20241022
---

Initialize the Base44-to-OpenAPI 3 migration analysis phase.

## Steps

1. **Create feature branch**: Request approval to create and switch to `feat/openapi3-migration-analysis` branch
2. **Analyze codebase**: Review all source code, focusing on:
   - Base44 SDK usage and API calls
   - Frontend-backend integration points
   - Authentication and authorization patterns
   - Data models and entity relationships
   - LLM/AI integration points
3. **Document findings**: Create structured documentation in `docs/` and `.migration/`:
   - API endpoint inventory and mappings
   - Draft OpenAPI 3.0 specifications
   - Frontend-backend contract requirements
   - Security and performance considerations
4. **Create strategy file**: Initialize `.migration/strategy.md` with ordered migration steps
5. **Output**: Technical Markdown documentation only - no code modifications

Follow the `base44_analysis.md` agent protocol strictly. Do not alter application code.

