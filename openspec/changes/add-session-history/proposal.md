# Proposal

## Why

The Dual N-Back game currently only persists the single best cleared N-level in localStorage. Users have no way to review past sessions, track accuracy trends over time, or see their improvement across different N-levels and settings. This makes the app feel ephemeral and reduces long-term motivation — a core part of working-memory training is seeing measurable progress.

## What Changes

- Record every completed block (timestamp, N-level, session length, stimulus speed, per-channel accuracy) to localStorage.
- Add a **History** panel (alongside the existing Progress panel) that lists past sessions in reverse-chronological order.
- Add a **Statistics** view showing aggregate trends: best accuracy per N-level, recent-session trend line, and a cleared-levels heatmap.
- Provide a "Clear history" action in the settings drawer.
- No breaking changes to existing settings keys (`dualNBackSettings`, `dualNBackBestN`). The new history store uses a separate key.

## Capabilities

### New Capabilities

- `session-history`: Records completed training blocks, persists them across sessions, and exposes history + aggregate statistics for display and management.

### Modified Capabilities

- (none — no existing specs)

## Impact

- **`src/utils/nback.ts`**: new functions `loadSessionHistory`, `saveSessionHistory`, `appendSessionRecord`, `clearSessionHistory`, and `computeAggregateStats`.
- **`src/types/game.ts`**: new types `SessionRecord`, `SessionHistory`, `AggregateStats`.
- **`src/components/`**: new `HistoryPanel.tsx` and `StatsPanel.tsx` components; `Header.tsx` gains a history/stats toggle button.
- **`src/App.tsx`**: after a block completes, append a `SessionRecord` to history (in addition to the existing best-N update).
- **localStorage**: new key `dualNBackHistory` (JSON array of `SessionRecord`).
