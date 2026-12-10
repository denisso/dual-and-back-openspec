# Tasks

## 1. Data model and storage layer

- [ ] 1.1 Add `SessionRecord`, `SessionHistory`, and `AggregateStats` types to `src/types/game.ts` and verify the file compiles with `tsc --noEmit`
- [ ] 1.2 Implement `loadSessionHistory`, `appendSessionRecord`, `clearSessionHistory`, and `computeAggregateStats` in `src/utils/nback.ts` and verify unit tests cover empty history, append, prune-at-500, and clear
- [ ] 1.3 Wire `appendSessionRecord` into the block-completion path in `src/App.tsx` and verify a completed block writes a record to localStorage (manual check in dev server)

## 2. UI components

- [ ] 2.1 Create `HistoryPanel.tsx` that renders the session list in reverse-chronological order and verify it renders correctly with sample data
- [ ] 2.2 Create `StatsPanel.tsx` that renders best-accuracy-per-N-level and a recent-session trend and verify it shows a "no data" placeholder when history is empty
- [ ] 2.3 Add a History/Stats toggle button to `Header.tsx` and wire panel switching in `App.tsx` and verify the three panels (Progress / History / Stats) cycle correctly
- [ ] 2.4 Add a "Clear history" action to `SettingsDrawer.tsx` with a confirm prompt and verify the history store is emptied after confirming

## 3. Integration and verification

- [ ] 3.1 Run `npm run lint` and verify no TypeScript errors
- [ ] 3.2 Run the dev server, complete a block, and verify the record appears in the History panel after reload
