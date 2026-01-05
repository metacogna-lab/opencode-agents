---
description: Initialize Base44 analysis phase - analyze codebase and create migration strategy
agent: base44_analysis
model: anthropic/claude-3-5-sonnet-20241022
---

Initialize the Base44-to-OpenAPI 3 analysis phase. Operate under the Plan-style restrictions baked into `base44_analysis` (documentation only, edits/bash require approval).

## Preconditions
- Latest repository state available (read-only unless approval granted).
- Access to `docs/`, `.migration/`, and any prior Base44 notes.
- Stakeholder alignment on the initial feature scope (if unclear, log assumptions).

## Execution Steps
1. **Branch & log** – With approval, create `feat/openapi3-migration-analysis` (or equivalent) and record branch details, scope, and success criteria in `.migration/strategy.md`.
2. **Collect context** – Read existing docs, inspect Base44 SDK usage, and inventory critical flows (auth, billing, LLM, exports, etc.). Use `web_search` when researching Base44 patterns, OpenAPI best practices, or migration strategies.
3. **Perform structured analysis** – For each feature:
   - Capture Base44 APIs, request/response bodies, and error modes.
   - Map frontend dependencies (components, states, UX flows).
   - Note security/performance constraints and LLM touchpoints.
4. **Document immediately** – Update or create Markdown in `docs/` describing findings, draft OpenAPI 3 endpoints, and identified risks.
5. **Update `.migration/strategy.md`** – Append numbered entries summarizing what was analyzed, pending actions, blockers, and the next responsible agent.
6. **Review outputs** – Ensure documentation is self-contained, cite source files, and explicitly list unanswered questions.

## Deliverables
- Structured `docs/` updates (API inventories, contract drafts, security/perf notes).
- `.migration/strategy.md` entries capturing analysis progress, next actions, and blockers.

## Guardrails
- Do not edit application code or configurations outside documentation directories.
- Request approval for every edit or bash action.
- Surface ambiguities or missing requirements immediately in the strategy log before proceeding.

---
