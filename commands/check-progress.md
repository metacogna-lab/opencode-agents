---
description: Review migration progress, status, and identify next steps
agent: base44_analysis
model: anthropic/claude-3-5-sonnet-20241022
---

Produce an up-to-date migration progress report using the documentation-first process defined in `base44_analysis`.

## Preconditions
- Access to `.migration/strategy.md`, `docs/`, and the latest commit/test results.
- Understanding of current milestones (analysis, contracts, implementation, QA).

## Review Workflow
1. **Strategy audit** – Read `.migration/strategy.md`, marking each step as `done`, `in-flight`, or `blocked`. Note missing owners or ambiguous entries.
2. **Docs sweep** – Inspect `docs/` for:
   - Completed API/contract write-ups
   - Undocumented Base44 features
   - Security/performance sections needing updates
3. **Codebase spot-check** – Identify:
   - Endpoints already migrated to OpenAPI 3
   - Remaining Base44 SDK touchpoints
   - Current database/schema status
4. **Test status** – Review last test run (CI logs or local results) and highlight gaps in unit/integration/e2e/contract coverage.
5. **Synthesize findings** – Build a structured report covering:
   - Completed work (endpoints migrated, docs delivered, tests passing)
   - In-progress efforts with owners/status
   - Pending/blocked tasks plus root causes
   - Quantitative metrics (e.g., % endpoints migrated, # tests failing)
6. **Update `.migration/strategy.md`** – Append or edit entries reflecting the latest status and prioritized next steps.

## Deliverables
- Progress report organized by Completed / In Progress / Pending / Blockers / Next Steps / Metrics.
- Updated `.migration/strategy.md` entries that mirror the findings.

## Guardrails
- Documentation-only changes; do not alter production code.
- Cite sources (file paths, commit hashes, test logs) for each finding.
- Flag blockers loudly with recommended owners or decisions needed.

---
