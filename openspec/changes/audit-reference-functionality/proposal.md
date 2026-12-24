# Proposal

## Why

The previous audit inspected the target OpenSpec workspace's Vite scaffold
(`src/`) instead of the actual reference application at `../app/`. The
reference app is a fully implemented Dual N-Back game with 1,100+ lines of
TypeScript across 8 source modules. Without a corrected audit, the
functional baseline is wrong: 10 domain-model requirements appear unverified
(against the wrong source), and 50+ game behaviors have no spec coverage.
This corrected audit establishes the true evidence-based map.

## What Changes

- Rework the research documents in `research/` (the six core documents
  corrected in the original audit pass; the set has since grown to 16 —
  14 produced by the audit/closure passes plus `audit-decision-report.md`
  and `restructure-plan.md`). Source citations use bare `src/...` paths
  relative to the reference repository root (the convention of root
  `openspec/capabilities.md`), not the environment-local `../app/src/`.
- The 15 permanent research documents move to `openspec/research/` after
  approval (see `research/restructure-plan.md`, migration table); only
  decision and planning records (`audit-decision-report.md`,
  `restructure-plan.md`) stay in the change directory (KEEP IN CHANGE).
- Create `openspec/capabilities.md` in the target repository with a 14-capability
  functional map.
- Update proposal, design, and tasks to reflect the corrected scope.
- No code changes. No spec modifications. Pure documentation.

## Capabilities

### New Capabilities

- (none — research/audit change; `skip_specs: true` in `.openspec.yaml`)

### Modified Capabilities

- (none)

## Impact

- Reference source: `E:\LLM\workflow-driven\openspec\playground\dual-and-back-stitch-main\app\`
- Target OpenSpec workspace: `E:\LLM\workflow-driven\openspec\playground\dual-and-back-stitch-main\openspec\`
- All behavioral claims now trace to specific files and line numbers in
  the reference app.
- The `design/` directory documented in the README is confirmed absent.
- Four dependencies (`motion`, `express`, `@google/genai`, `dotenv`) are
  declared in `package.json` but have zero imports in the source tree.
