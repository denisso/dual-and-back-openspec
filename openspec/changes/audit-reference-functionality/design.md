# Design

## Context

The reference application is at `../app/` (sibling to the OpenSpec workspace).
It contains a complete Dual N-Back implementation: `App.tsx` (369 lines, game
logic + state machine + trial scheduler), `types/game.ts` (51 lines, all
types/constants), `utils/nback.ts` (125 lines, sequence generation / accuracy
/ speech / storage), and 5 presentational components in `components/`.

The previous audit incorrectly inspected the OpenSpec workspace's own `src/`
(Vite counter template). All research documents have been reworked against
the actual reference.

See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- Correct all six research documents to reflect the actual reference source.
- Create `openspec/capabilities.md` with 14 capabilities, each with source
  evidence, spec coverage status, and implementation status.
- Verify every behavioral claim against a specific file and line.
- Distinguish implemented (in `../app/src/`) from specified (in
  `openspec/specs/domain-model/spec.md`) from assumed (README claims).

**Non-Goals:**
- Implementing any game functionality.
- Modifying existing specs or code.
- Creating new OpenSpec spec files (this change sets `skip_specs: true`).

## Decisions

1. **Research documents live in `research/` inside the change directory.**
   Audit artifacts, not specs.

   Recorded as the phase-1 (audit research) placement decision. Superseded
   location plan (approval-gated, not executed in this change): the 15
   permanent research documents move to `openspec/research/`; decision and
   planning records (`research/audit-decision-report.md`,
   `research/restructure-plan.md`) stay in the change directory (KEEP IN
   CHANGE, see the migration table in `research/restructure-plan.md`).
   Document migration (operation 2) and change archival (operation 3) are
   separate lifecycle operations; decision 1 describes the historical
   placement, not the permanent one.

2. **`skip_specs: true`** — no behavior changes.

3. **Evidence format**: every finding cites `app/src/...` file path and line
   numbers. When a README claim cannot be verified (e.g., `design/`
   directory), it is marked as a discrepancy.

4. **Capabilities map** (`openspec/capabilities.md`) uses stable IDs
   (CAP-001 through CAP-014), each with: name, description, reference source
   locations, functional scope, dependencies, related specs, coverage status,
   implementation status.

## Risks / Trade-offs

- [Risk] The reference `app/src/` is the source of truth, but the OpenSpec
  workspace's own `src/` is a different (minimal) scaffold. → Mitigation:
  all research documents explicitly cite `../app/src/` paths; the target
  scaffold is only mentioned as target-project context.
- [Risk] Four dependencies are declared but unused. → Mitigation: documented
  as CAP-014 with "declared but not implemented" status; not treated as bugs.

## Open Questions

- Should the `design/` directory (documented in README but absent) be created
  in a future change? Does not affect the audit.
- Should the four unused dependencies be removed from `package.json`? Out of
  scope for this audit.
