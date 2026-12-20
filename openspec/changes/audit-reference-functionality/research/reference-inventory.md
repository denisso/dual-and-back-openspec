# Reference Inventory

Audit of the `dual-and-back-stitch` reference application source code.

## Audit Summary

The reference application lives at `../app/` (relative to the OpenSpec workspace).
It is a fully implemented Dual N-Back game in React 19 + TypeScript 7 + Vite 8 +
Tailwind CSS 4. The game logic, state machine, trial scheduler, persistence,
and all UI components are present and working.

The OpenSpec workspace root (`../openspec/`) contains only the OpenSpec data
(`specs/`, `changes/`, `config.yaml`) and a minimal Vite scaffold in its own
`src/` — that scaffold is the *target* project, not the reference. All
findings below are from the reference `../app/` source.

Unresolved questions: none. All reference source modules were inspected.

## 1. Project Structure

### 1.1 Entry Points

| File | Role | Verified |
|---|---|---|
| `../app/index.html` | Root HTML; sets Google Fonts (IBM Plex Mono, Inter, Plus Jakarta Sans), `#root` div, root-relative script `/src/main.tsx` | Yes |
| `../app/src/main.tsx` | React mount: `createRoot(document.getElementById('root')).render(<App />)` — no StrictMode | Yes |
| `../app/vite.config.ts` | Vite + `@tailwindcss/vite` + `@vitejs/plugin-react`; custom `copy-unbundled-src-assets` build plugin; `@` alias → project root; HMR gated by `DISABLE_HMR` env | Yes |
| `../app/tsconfig.json` | TypeScript config | Yes (file exists) |

### 1.2 Source Modules (all files inspected)

| File | Lines | Role | Key Exports / Contents |
|---|---|---|---|
| `../app/src/App.tsx` | 369 | Core game logic, state machine, trial scheduler, keyboard handler, timer management | `App` component; `startBlock`, `stopBlock`, `runTrial`, `evaluateTrial`, `finishBlock`; refs: `runningRef`, `timersRef`, `sequenceRef`, `statsRef`, `posPressedRef`, `sndPressedRef`, `nLevelRef`, `intervalMsRef`, `settingsRef`, `bestClearedNRef` |
| `../app/src/types/game.ts` | 51 | All TypeScript types and constants | `NLevel`, `IntervalMs`, `SessionLength`, `LetterSetSize`, `VoiceType`, `GamePhase`, `TrialItem`, `ChannelStats`, `BlockStats`, `CellFeedback`, `GameSettings`; `N_LEVELS`, `SPEED_OPTIONS`, `SESSION_LENGTH_OPTIONS`, `LETTERS_5`, `LETTERS_9`, `DEFAULT_SETTINGS` |
| `../app/src/utils/nback.ts` | 125 | Sequence generation, accuracy, speech, storage | `generateSequence`, `calculateChannelAccuracy`, `speakLetter`, `cancelSpeech`, `loadBestClearedN`, `saveBestClearedN`, `loadSettings`, `saveSettings`; constants: `BEST_N_STORAGE_KEY`, `SETTINGS_STORAGE_KEY` |
| `../app/src/components/Header.tsx` | 117 | Level selector, speed selector, trial counter, settings gear | `Header` component; uses `N_LEVELS`, `SPEED_OPTIONS`; `aria-pressed`, `role="group"`, `disabled={running}` |
| `../app/src/components/StimulusGrid.tsx` | 76 | 3×3 grid, cell lighting, feedback flash, phase hint text | `StimulusGrid`; `CELL_INDICES = [0,1,2,3,4,5,6,7,8]`; `role="grid"` / `role="gridcell"`; `aria-selected`; `visualHints` ring |
| `../app/src/components/ActionBar.tsx` | 119 | Position/Sound response buttons, Start/Stop/Next primary action | `ActionBar`; `aria-pressed` on toggles; Sound button `disabled={!audioEnabled}`; Start→Stop→Next label switching |
| `../app/src/components/ProgressPanel.tsx` | 161 | Post-block accuracy summary, level meter, totals | `ProgressPanel`; `calculateChannelAccuracy` import; `N_LEVELS` for level meter; "Muted" display when audio off |
| `../app/src/components/SettingsDrawer.tsx` | 221 | Audio cues, visual hints, letter set, voice, session length | `SettingsDrawer`; `role="dialog"` `aria-modal`; switch toggles; 5/9 consonants; female/male voice; 20/40/60 trials |
| `../app/src/index.css` | — | Tailwind base / global styles | Not individually read; referenced by `main.tsx` |

### 1.3 Configuration Files

| File | Contents |
|---|---|
| `../app/package.json` | Dependencies: react 19.0.1, react-dom 19.0.1, vite 8.3.0, @vitejs/plugin-react 6.1.1, @tailwindcss/vite 4.3.3, tailwindcss 4.3.3, lucide-react 0.546.0, motion 12.23.24, express 4.21.2, @google/genai 2.4.0, dotenv 17.2.3. DevDeps: typescript ~7.0.2, @types/react 19.3.0, @types/react-dom 19.3.0, @types/node 22.14.0, autoprefixer, esbuild, tsx, @types/express |
| `../app/.env.example` | `GEMINI_API_KEY` and `APP_URL` |
| `../app/metadata.json` | App metadata (name, description, capabilities) |
| `../app/.gitignore` | Standard ignores |

### 1.4 Design Directory

The README (line 55) documents a `design/` directory containing an HTML mockup
and prompt. **This directory does not exist** in the reference repository.
This is a README-vs-repo discrepancy.

### 1.5 Files NOT Found (confirmed absent)

- `../app/src/App.css` — no per-component CSS file; all styling is Tailwind.
- `../app/src/assets/` — no assets directory in the reference (the root
  scaffold has one, the reference does not).
- `../app/design/` — documented in README but absent.

## 2. Architectural Responsibilities

| Module | Responsibility | Dependencies |
|---|---|---|
| `App.tsx` | Owns all game state (phase, trial index, active cell, feedback, button-press state, final stats). Owns the timer chain via `scheduleTimer` / `clearTimers`. Owns keyboard listener. Orchestrates `startBlock` → `runTrial` → `evaluateTrial` → `finishBlock`. | `types/game`, `utils/nback`, all 5 components |
| `types/game.ts` | Pure type/constant definitions. No logic. | None |
| `utils/nback.ts` | Pure functions: sequence generation, accuracy math, speech synthesis, localStorage read/write. All side-effecting functions wrapped in try/catch. | `types/game` |
| `Header.tsx` | Presentational. Renders level buttons, speed buttons, trial counter, settings gear. Disabled state when running. | `types/game`, `lucide-react` |
| `StimulusGrid.tsx` | Presentational. Renders 9 cells, lights active cell, shows hit/miss feedback, shows phase hint text. | `types/game` |
| `ActionBar.tsx` | Presentational. Position toggle, Sound toggle (disabled when audio off), Start/Stop/Next button. | `types/game`, `lucide-react` |
| `ProgressPanel.tsx` | Presentational. Shows per-channel accuracy, totals, level meter, "Next block" button. Conditionally rendered (`open` prop). | `types/game`, `utils/nback`, `lucide-react` |
| `SettingsDrawer.tsx` | Presentational. Toggle switches for audio/visual hints, letter set, voice, session length. Conditionally rendered (`open` prop). | `types/game`, `lucide-react` |

**Key architectural decision**: All game logic lives in `App.tsx`. Components
are strictly presentational (no game state mutations). This matches the
OpenSpec context description.

## 3. OpenSpec Artifacts (target workspace)

| Path | Content |
|---|---|
| `openspec/specs/domain-model/spec.md` | 10 requirements: GameSettings defaults, NLevel default, IntervalMs default, bestClearedN default, letter pools, partial JSON merge, CellFeedback type, 220ms feedback duration, 80% block-clear threshold, localStorage keys |
| `openspec/changes/archive/2026-12-16-domain-model/` | Archived change that created the domain-model spec |
| `openspec/changes/audit-reference-functionality/` | This change |

## 4. Verified Dependency Inventory

| Dependency | Used In | Confirmed |
|---|---|---|
| `react` / `react-dom` | `main.tsx`, `App.tsx` | Yes |
| `@vitejs/plugin-react` | `vite.config.ts` | Yes |
| `@tailwindcss/vite` + `tailwindcss` | `vite.config.ts`, component `className` usage | Yes |
| `lucide-react` | `Header.tsx` (LayoutGrid, Settings), `ActionBar.tsx` (ArrowRight, AudioLines, Grip, Play, Square), `ProgressPanel.tsx` (ArrowRight, X), `SettingsDrawer.tsx` (X) | Yes |
| `motion` | Listed in package.json; **not imported** in any source file | Yes (package only) |
| `express` | Listed in package.json; **not imported** in any source file | Yes (package only) |
| `@google/genai` | Listed in package.json; **not imported** in any source file | Yes (package only) |
| `dotenv` | Listed in package.json; **not imported** in any source file | Yes (package only) |

Note: `motion`, `express`, `@google/genai`, and `dotenv` are declared as
dependencies but have zero imports in the source tree. They are available for
future use but not active.
