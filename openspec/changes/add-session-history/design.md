# Design

## Context

See proposal.md — Why. The app currently stores only `dualNBackBestN` and `dualNBackSettings` in localStorage. The game state machine in `App.tsx` already detects block completion (when the trial counter reaches the configured session length) and shows the `ProgressPanel`. We will hook into that same completion point to append a session record.

## Goals / Non-Goals

**Goals:**
- Define the data model and storage layer for session history.
- Define the UI surface (History panel, Stats view, Clear action) and how it integrates with the existing Header / SettingsDrawer.
- Keep the existing settings and best-N keys untouched.

**Non-Goals:**
- Server-side sync or multi-device support (history stays in localStorage only).
- Charts library integration — the stats view uses plain text/numbers in this change; a chart library can be added later.
- Changing the sequence generation or accuracy calculation logic.

## Decisions

1. **Separate localStorage key (`dualNBackHistory`)** — Keeps the existing settings/best-N schema backward-compatible. A single JSON array of `SessionRecord` objects is simple and sufficient for the expected volume (hundreds of records at most). Alternative: IndexedDB — rejected as overkill for this data volume.

2. **Append-only writes** — Records are appended on block completion and never mutated. Clearing history replaces the array with `[]`. This avoids partial-write corruption and makes the "clear" action atomic.

3. **New `SessionRecord` type in `src/types/game.ts`** — Co-located with the existing game types so the type system stays consistent. The record stores: `timestamp` (ISO string), `nLevel`, `sessionLength`, `stimulusSpeed`, `positionAccuracy`, `soundAccuracy`.

4. **New utility functions in `src/utils/nback.ts`** — Reuses the existing storage pattern (`loadSettings`/`saveSettings`). New functions: `loadSessionHistory`, `appendSessionRecord`, `clearSessionHistory`, `computeAggregateStats`.

5. **History and Stats as separate panel components** — `HistoryPanel.tsx` (list view) and `StatsPanel.tsx` (aggregate view). The `Header.tsx` gains a toggle button that cycles between Progress / History / Stats. This mirrors the existing panel pattern and keeps each component focused.

6. **Aggregate stats computed on-the-fly** — `computeAggregateStats` derives best-accuracy-per-N-level and a simple moving trend from the history array at render time. No separate stored summary. Alternative: precompute and store a summary — rejected because history is small and recomputation is cheap.

## Risks / Trade-offs

- [Risk] localStorage is synchronous and could block the UI on very large history arrays. → Mitigation: cap history at 500 records; older records are pruned on append.
- [Risk] The "Clear history" action is irreversible. → Mitigation: use a confirm() prompt before clearing.
- [Risk] ISO timestamps rely on the user's system clock. → Mitigation: display timestamps in local time; accept that clock changes may cause odd ordering.

## Migration Plan

No migration needed. The new `dualNBackHistory` key is created on first block completion after deployment. If the key is absent, `loadSessionHistory` returns `[]`. Rollback: remove the new key from localStorage (or clear site data) — no schema changes to existing keys.

## Open Questions

- Should the history panel support filtering by N-level or date range? (Can be added later without changing the spec.)
- Should we export history as CSV? (Out of scope for this change; would be a separate capability.)
