---
description: Update migration documentation with latest progress and findings
agent: base44_analysis
model: anthropic/claude-3-5-sonnet-20241022
---

Keep the migration knowledge base synchronized with reality. Operate in documentation-only mode.

## Preconditions
- Most recent implementation/test updates reviewed.
- Access to `docs/`, `.migration/strategy.md`, and any `tasks/` artifacts.

## Documentation Workflow
1. **Audit state** – Compare current code/tests versus documented contracts to identify drift.
2. **Update `.migration/strategy.md`** with:
   - Completed steps (mark done + link to commits/tests)
   - Active work items with owners/ETA
   - Next actions and explicit blockers
3. **Refresh `docs/api-contracts.md`**:
   - Add/modify endpoint tables, request/response schemas, error references, auth guidance.
   - Include sample payloads and validation constraints.
4. **Enhance analysis docs** (`docs/`):
   - Share new findings (frontend flows, Base44 deltas, security/perf implications).
   - Capture diagrams or data flow summaries when helpful.
5. **Summarize progress** – Add a short progress recap (what changed, impact, open risks) so other agents can pick up instantly.

## Deliverables
- Updated `docs/` content reflecting the latest contracts, risks, and decisions.
- `.migration/strategy.md` entries aligned with the new documentation.

## Guardrails
- No production code edits.
- Cite source files/commits when documenting behavior.
- Flag mismatches or questions rather than guessing; assign owners in the strategy log.

---
