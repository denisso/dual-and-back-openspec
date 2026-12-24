# Capability Map

Complete functional capability map derived from the corrected audit of the
reference application at `../dual-and-back-stitch/src/` (relative to the
OpenSpec workspace root).

Every capability includes a stable ID, name, purpose, responsibility
boundaries, scope, out-of-scope items, primary scenarios, reference source
locations, related research documents, related OpenSpec specifications, and
specification coverage status.

Capabilities are divided into **Product Capabilities** (observable user-facing
or game-behaviour responsibilities) and **Technical Capabilities**
(infrastructure, build, and dependency inventory — not user-facing
functionality).

---

## Product Capabilities

### CAP-002: Domain Model

- **ID**: CAP-002
- **Name**: Domain Model
- **Purpose**: Provide the complete type system, value constants, and default
  settings that all other capabilities rely on.
- **Responsibility boundaries**: Pure type and constant definitions. No runtime
  logic, no side effects.
- **In scope**: `NLevel`, `IntervalMs`, `SessionLength`, `LetterSetSize`,
  `VoiceType`, `GamePhase`, `TrialItem`, `ChannelStats`, `BlockStats`,
  `CellFeedback`, `GameSettings`; `N_LEVELS`, `SPEED_OPTIONS`,
  `SESSION_LENGTH_OPTIONS`, `LETTERS_5`, `LETTERS_9`, `DEFAULT_SETTINGS`;
  storage key constants.
- **Out of scope**: Any runtime behaviour (generation, evaluation, persistence,
  rendering).
- **Primary scenarios**: Type constraints enforced at compile time; default
  settings applied on first launch; storage key strings used by persistence
  layer.
- **Reference sources**: `src/types/game.ts:1-51` (all types and constants).
- **Related research**: `research/reference-domain-model.md`,
  `research/specification-coverage.md` §2.2.
- **Related OpenSpec specifications**: `domain-model` (10 requirements, all
  verified).
- **Specification coverage**: **Covered** — existing `domain-model` spec
  verified against source. 13 additional source entities (`GamePhase`,
  `TrialItem`, `ChannelStats`, `BlockStats`, `N_LEVELS`, `SPEED_OPTIONS`,
  `SESSION_LENGTH_OPTIONS`, storage keys, `calculateChannelAccuracy`,
  `speakLetter`, `cancelSpeech`, `generateSequence`, `loadBestClearedN` /
  `saveBestClearedN`, `loadSettings` / `saveSettings`) are **not yet covered**
  by the existing spec and belong to their respective capability specs.

---

### CAP-003: Sequence Generation

- **ID**: CAP-003
- **Name**: Sequence Generation
- **Purpose**: Generate a pseudo-random N-Back trial sequence with a
  statistically defined match rate.
- **Responsibility boundaries**: Pure function. Input: `sessionLength`,
  `nLevel`, `letterSetSize`. Output: `TrialItem[]` of length `sessionLength`.
  No game state, no side effects.
- **In scope**: `generateSequence` algorithm; 28% independent match rate per
  channel (position and letter are independent); positions 0-8 (9 cells);
  letter pools `LETTERS_5` / `LETTERS_9`; first-N trials can never match
  (no previous N-back trial exists).
- **Out of scope**: When the sequence is generated (lifecycle), how it is
  consumed (trial scheduling), how matches are evaluated (response
  evaluation).
- **Primary scenarios**: Generate 20/40/60-length sequence for N=1..4 with
  5-or-9 letter set; each trial beyond N has independent 28% chance to copy
  position and 28% chance to copy letter from N steps back.
- **Reference sources**: `src/utils/nback.ts:17-38` (`generateSequence`);
  `src/types/game.ts:42-43` (`LETTERS_5`, `LETTERS_9`).
- **Related research**: `research/behavior-catalog.md` §3,
  `research/specification-coverage.md` §2.3.
- **Related OpenSpec specifications**: `sequence-generation` (planned).
- **Specification coverage**: **Missing** — no spec requirement for sequence
  generation or the 28% match rate.

---

### CAP-004: Game Lifecycle

- **ID**: CAP-004
- **Name**: Game Lifecycle
- **Purpose**: Own and transition the four-phase game state; orchestrate
  block start, stop, and finish.
- **Responsibility boundaries**: Owns `phase` state (`idle` | `running` |
  `stopped` | `complete`). Defines legal transitions. Owns `startBlock`,
  `stopBlock`, `finishBlock` orchestration (sequence generation trigger,
  stats reset, timer cleanup, speech cancel, panel state).
- **In scope**: Phase values; transition table (idle→running via startBlock,
  running→stopped via stopBlock, running→complete via finishBlock,
  stopped→running via startBlock, complete→running via startBlock/Next,
  complete→idle via level change); `runningRef` guard; unmount cleanup.
- **Out of scope**: Trial timing details (belongs to CAP-005); response
  classification (CAP-007); accuracy math (CAP-008); block-clear threshold
  (CAP-009); UI rendering (CAP-006, CAP-015/016/017).
- **Primary scenarios**: User clicks Start → phase becomes `running`, sequence
  generated, trial 0 scheduled; user clicks Stop → phase `stopped`, timers
  cleared, speech cancelled; sequence ends → `finishBlock` → phase
  `complete`, stats snapshot, progress panel opens; level change while
  `running` → ignored (early return); component unmount → cleanup.
- **Reference sources**: `src/App.tsx:35-369` (component); `:41` (phase state);
  `:208-233` (`startBlock`); `:235-248` (`stopBlock`); `:94-123` (`finishBlock`);
  `:262-272` (level/speed change guards); `:293-299` (unmount cleanup);
  `src/types/game.ts:7` (`GamePhase`).
- **Related research**: `research/user-flows.md` §1, `research/behavior-catalog.md`
  §1, `research/specification-coverage.md` §2.4.
- **Related OpenSpec specifications**: `game-lifecycle` (planned).
- **Specification coverage**: **Missing** — `GamePhase` type, transitions,
  timer lifecycle, closure-safe ref pattern all unspecified.

---

### CAP-005: Trial Scheduling

- **ID**: CAP-005
- **Name**: Trial Scheduling
- **Purpose**: Drive the timed sequence of stimulus presentation, evaluation,
  and trial advancement within a running block.
- **Responsibility boundaries**: Owns the recursive `setTimeout` chain. Each
  trial: lights cell for 45% of interval, evaluates at `intervalMs - 240`,
  schedules next trial after 240ms gap. Timer IDs tracked in array for bulk
  cleanup. Cancelled on stop/finish/unmount.
- **In scope**: `scheduleTimer` / `clearTimers`; active cell duration =
  `Math.round(intervalMs * 0.45)`; evaluation at `intervalMs - 240`; 240ms
  gap to next trial; timer ID array; closure-safe ref reads inside timer
  callbacks; `runTrial` recursion until `idx >= seq.length`.
- **Out of scope**: Phase transitions (CAP-004); what evaluation does
  (CAP-007); what finishBlock does (CAP-004/CAP-009); visual rendering
  (CAP-006).
- **Primary scenarios**: Trial N lights cell for 45% of interval; evaluation
  fires 240ms before next trial; next trial scheduled 240ms after evaluation;
  stop/finish/unmount clears all pending timers; timer callbacks read from
  refs (not closures) to avoid stale state.
- **Reference sources**: `src/App.tsx:81-92` (`clearTimers`, `scheduleTimer`);
  `:170-206` (`runTrial`); `:192` (45% active duration); `:197` (eval at
  interval-240); `:200` (240ms gap); `:293-299` (unmount cleanup).
- **Related research**: `research/behavior-catalog.md` §2,
  `research/specification-coverage.md` §2.4.
- **Related OpenSpec specifications**: `trial-scheduling` (planned).
- **Specification coverage**: **Missing** — no timing or scheduling spec.

---

### CAP-006: Stimulus Presentation

- **ID**: CAP-006
- **Name**: Stimulus Presentation
- **Purpose**: Render the 3×3 stimulus grid, light the active cell, show
  hit/miss feedback, display phase hint text, and apply visual-hints ring.
- **Responsibility boundaries**: Presentational. Receives `activeCell`,
  `feedback`, `visualHints`, `phase`, `nLevel` as props. No game state
  mutations.
- **In scope**: 3×3 grid (cells 0-8); `role="grid"` / `role="gridcell"`;
  `aria-selected` on lit cell; cell lighting (bg-primary); hit feedback
  (green: bg-success); miss feedback (red: bg-error); feedback cleared after
  220ms; visual-hints ring (`ring-4 ring-primary-container/35`); phase-dependent
  hint text below grid; `CELL_INDICES = [0,1,2,3,4,5,6,7,8]`.
- **Out of scope**: When the cell is lit (CAP-005); when feedback is set
  (CAP-007); feedback duration timing (CAP-005 schedules the 220ms clear);
  game state (CAP-004).
- **Primary scenarios**: Cell lights when `activeCell` matches index; hit
  feedback shows green flash; miss feedback shows red flash; feedback clears
  after 220ms; visual-hints mode adds ring to lit cell; hint text changes
  per phase (idle/running/stopped/complete).
- **Reference sources**: `src/components/StimulusGrid.tsx:1-76`; `src/App.tsx:186-187`
  (setActiveCell); `src/types/game.ts:25-28` (`CellFeedback`).
- **Related research**: `research/specification-coverage.md` §2.5,
  `research/behavior-catalog.md` §8.
- **Related OpenSpec specifications**: `stimulus-presentation` (planned);
  `domain-model` req 7 (CellFeedback type), req 8 (220ms duration).
- **Specification coverage**: **Incomplete** — type and duration specified in
  domain-model, but grid rendering, visual-hints ring, phase hint text, and
  aria attributes are all missing from specs.

---

### CAP-007: Response Evaluation

- **ID**: CAP-007
- **Name**: Response Evaluation
- **Purpose**: Classify position and sound responses as hit, miss, or false
  alarm per trial.
- **Responsibility boundaries**: Per-trial classification logic. Updates
  `statsRef` (hits/misses/fa) for both channels. Gated by `runningRef` and
  double-press ref guards. Sound channel gated by `audioEnabled`.
- **In scope**: `evaluateTrial` logic; position: pressed+match=hit,
  pressed+no-match=fa, not-pressed+match=miss; sound: same logic but only
  when `audioEnabled`; double-press prevention (`posPressedRef` /
  `sndPressedRef` guards); first-N trials (idx < n) can never match (prev is
  null); `runningRef` guard skips evaluation when not running.
- **Out of scope**: Accuracy calculation (CAP-008); block-clear threshold
  (CAP-009); UI feedback rendering (CAP-006); keyboard/button handling
  (CAP-012, CAP-015).
- **Primary scenarios**: User presses A when position matches → hit, green
  feedback; user presses A when position does not match → false alarm, red
  feedback; user does not press A and position matches → miss, red feedback;
  sound channel evaluated only when `audioEnabled`; double-press ignored;
  press outside running state ignored; first N trials never produce a match.
- **Reference sources**: `src/App.tsx:125-168` (`evaluateTrial`); `:250-260`
  (`handlePositionPress`, `handleSoundPress`); `src/types/game.ts:14-18`
  (`ChannelStats`).
- **Related research**: `research/behavior-catalog.md` §4-5,
  `research/specification-coverage.md` §2.3.
- **Related OpenSpec specifications**: `response-evaluation` (planned);
  `domain-model` req 9 (formula text only).
- **Specification coverage**: **Incomplete** — formula present in spec text
  but evaluation logic, hit/miss/fa definitions, double-press prevention,
  and audio-enabled gating are all missing.

---

### CAP-008: Accuracy Calculation

- **ID**: CAP-008
- **Name**: Accuracy Calculation
- **Purpose**: Compute integer percentage accuracy from channel statistics.
- **Responsibility boundaries**: Pure function. Input: `ChannelStats`. Output:
  integer percentage. No game state.
- **In scope**: `calculateChannelAccuracy` formula:
  `Math.round((hits / (hits + misses + fa)) * 100)`; returns 100 when total
  is 0 (div-by-zero edge case); used in `finishBlock` and `ProgressPanel`.
- **Out of scope**: How ChannelStats are populated (CAP-007); how accuracy is
  used for block-clear (CAP-009); how accuracy is displayed (CAP-017).
- **Primary scenarios**: Normal case: hits=8, misses=1, fa=1 → 80%; zero-total
  case: hits=0, misses=0, fa=0 → 100 (sound channel when audio disabled).
- **Reference sources**: `src/utils/nback.ts:40-43` (`calculateChannelAccuracy`);
  `src/App.tsx:111-113` (finishBlock usage); `src/components/ProgressPanel.tsx:30-31`
  (display usage).
- **Related research**: `research/behavior-catalog.md` §6,
  `research/specification-coverage.md` §2.3.
- **Related OpenSpec specifications**: `accuracy-calculation` (planned);
  `domain-model` req 9 (formula stated in text).
- **Specification coverage**: **Incomplete** — formula text present but no
  requirement defines the function, its name, or the div-by-zero behaviour.

---

### CAP-009: Block Clear and Best N

- **ID**: CAP-009
- **Name**: Block Clear and Best N
- **Purpose**: Determine whether a block is cleared, and update/persist the
  best cleared N level.
- **Responsibility boundaries**: Threshold evaluation and persistence trigger.
  Owns the 80% rule and the bestN update condition.
- **In scope**: `finishBlock` threshold check: `posPct >= 80 && (!audioOn ||
  sndPct >= 80)`; position channel always checked; sound channel checked
  only when `audioEnabled` (vacuously true when audio off); on clear: if
  `nLevel > bestClearedN`, update state and persist via `saveBestClearedN`;
  `loadBestClearedN` validates 1-4 range, returns 1 on missing/invalid.
- **Out of scope**: Accuracy calculation itself (CAP-008); how stats are
  collected (CAP-007); UI display of bestN (CAP-017); storage mechanics
  (CAP-010 covers settings, but bestN key is in CAP-009 scope).
- **Primary scenarios**: Both channels ≥ 80% → block cleared, bestN updated
  if current N higher; position < 80% → not cleared; audio off → sound
  condition vacuously true; audio on and sound < 80% → not cleared; bestN
  persists to `dualNBackBestN` localStorage key; corrupted bestN → 1.
- **Reference sources**: `src/App.tsx:115-120` (threshold check + save);
  `src/utils/nback.ts:81-99` (`loadBestClearedN`, `saveBestClearedN`);
  `src/components/ProgressPanel.tsx:119-145` (level meter display).
- **Related research**: `research/behavior-catalog.md` §7,
  `research/specification-coverage.md` §2.6.
- **Related OpenSpec specifications**: `block-clear` (planned); `domain-model`
  req 4 (default 1), req 9 (80% threshold), req 10 (localStorage key).
- **Specification coverage**: **Incomplete** — three domain-model requirements
  verified, but the audio-enabled conditional for sound threshold, the bestN
  update logic (only persists when nLevel > bestClearedN), and the level
  meter UI are not specified.

---

### CAP-010: Settings Persistence

- **ID**: CAP-010
- **Name**: Settings Persistence
- **Purpose**: Load, validate, merge, and auto-save game settings to
  localStorage.
- **Responsibility boundaries**: localStorage read/write for settings.
  Per-field validation on load. Auto-save on every settings change.
- **In scope**: `loadSettings` (reads `dualNBackSettings`, per-field merge with
  defaults, try/catch); `saveSettings` (writes JSON, try/catch); validation
  rules: `audioEnabled` boolean, `visualHints` boolean, `letterSetSize` only
  9 passes (else 5), `voiceType` only 'male' passes (else 'female'),
  `sessionLength` only 40/60 passes (else 20); auto-save `useEffect` on every
  settings change; corrupted JSON → `DEFAULT_SETTINGS`.
- **Out of scope**: Best N persistence (CAP-009); UI for toggling settings
  (CAP-016); when settings take effect (next block, per CAP-004).
- **Primary scenarios**: First launch with no stored settings → defaults;
  stored valid settings → loaded; stored partial settings → valid fields kept,
  invalid fields replaced with defaults; corrupted JSON → defaults; every
  settings change → auto-saved; settings applied on next `startBlock`.
- **Reference sources**: `src/utils/nback.ts:101-125` (`loadSettings`,
  `saveSettings`); `src/App.tsx:39` (initial load), `:72-75` (auto-save
  effect); `src/types/game.ts:30-36,45-51` (`GameSettings`, `DEFAULT_SETTINGS`).
- **Related research**: `research/behavior-catalog.md` §9,
  `research/specification-coverage.md` §2.6.
- **Related OpenSpec specifications**: `settings-persistence` (planned);
  `domain-model` req 1 (defaults), req 6 (partial merge), req 10 (storage key).
- **Specification coverage**: **Incomplete** — defaults and merge concept
  verified; exact per-field validation rules (9-or-5, male-or-female,
  40/60-or-20) not in spec; auto-save trigger not specified; try/catch error
  handling not specified.

---

### CAP-011: Audio Engine

- **ID**: CAP-011
- **Name**: Audio Engine
- **Purpose**: Speak letter cues via Web Speech API with configurable voice.
- **Responsibility boundaries**: Speech synthesis, voice selection, audio
  cancel. No game state ownership.
- **In scope**: `speakLetter` (Web Speech API, `rate: 1.05`, pitch 0.78 male /
  1.18 female, English voice regex matching, try/catch, no-op when
  `speechSynthesis` unavailable); `cancelSpeech` (cancels on stop/start/
  unmount); sound channel evaluation skipped when `audioEnabled` is false
  (gating in CAP-007, but the audio toggle itself is here).
- **Out of scope**: When `speakLetter` is called (CAP-005 trial scheduling);
  sound response evaluation (CAP-007); settings UI toggle (CAP-016).
- **Primary scenarios**: Letter spoken on each trial when `audioEnabled`;
  voice pitch differs for male/female; speech cancelled on stop/finish/
  unmount; no `speechSynthesis` API → silent no-op; errors caught and
  ignored.
- **Reference sources**: `src/utils/nback.ts:45-79` (`speakLetter`,
  `cancelSpeech`); `src/App.tsx:188-189` (speakLetter call in runTrial);
  `:158` (sound eval gated by audioEnabled); `:238,296` (cancelSpeech calls).
- **Related research**: `research/behavior-catalog.md` §10,
  `research/specification-coverage.md` §2.7.
- **Related OpenSpec specifications**: `audio-engine` (planned).
- **Specification coverage**: **Missing** — no spec covers audio.

---

### CAP-012: Keyboard Input

- **ID**: CAP-012
- **Name**: Keyboard Input
- **Purpose**: Handle global keyboard shortcuts for game interaction.
- **Responsibility boundaries**: Keydown listener on `window`. No rendering.
- **In scope**: `'a'`/`'A'` → position press; `'l'`/`'L'` → sound press;
  `'Escape'` → close settings (if open) else progress panel (if open);
  modifier keys (meta/ctrl/alt) ignored; listener removed on unmount.
- **Out of scope**: What position/sound press do (CAP-007); what closing
  panels does (CAP-004 for state, CAP-015/016/017 for UI); button rendering
  (CAP-015).
- **Primary scenarios**: User presses A → position toggle activates; user
  presses L → sound toggle activates (if audio enabled); user presses Escape
  → settings closes (if open) or progress panel closes (if open); Ctrl+A
  ignored (browser shortcut not hijacked).
- **Reference sources**: `src/App.tsx:274-291` (keydown useEffect).
- **Related research**: `research/user-flows.md` §3.3,
  `research/behavior-catalog.md` §11, `research/specification-coverage.md`
  §2.5.
- **Related OpenSpec specifications**: `keyboard-input` (planned).
- **Specification coverage**: **Missing** — no keyboard spec exists.

---

### CAP-015: Game Controls

- **ID**: CAP-015
- **Name**: Game Controls
- **Purpose**: Provide the user-facing controls for starting, stopping,
  responding, and configuring a block.
- **Responsibility boundaries**: Presentational and interaction layer for
  game control. Receives state via props. No game logic.
- **In scope**: Header: level selector (1-4 buttons, disabled when running),
  speed selector (2.5s/2.0s/1.5s, disabled when running), trial counter
  (`{trialIndex} / {sessionLength}`), settings gear icon; ActionBar: Position
  toggle button (aria-pressed), Sound toggle button (disabled when
  `!audioEnabled`), Start/Stop/Next label switching; `aria-pressed` on toggle
  buttons; `role="group"` on selector groups; `focus-visible` outlines.
- **Out of scope**: What level/speed change does (CAP-004); what response
  buttons do (CAP-007); what Start/Stop does (CAP-004); settings panel
  (CAP-016); progress panel (CAP-017); grid rendering (CAP-006).
- **Primary scenarios**: User clicks level button → level changes (only when
  not running); user clicks speed button → interval changes (only when not
  running); trial counter updates each trial; Position button shows pressed
  state; Sound button disabled when audio off; Start button label switches
  to Stop when running, to Next when complete.
- **Reference sources**: `src/components/Header.tsx:1-117`; `src/components/ActionBar.tsx:1-119`;
  `src/App.tsx:262-272` (level/speed handlers).
- **Related research**: `research/specification-coverage.md` §2.5,
  `research/user-flows.md` §1.1, §3.
- **Related OpenSpec specifications**: `game-controls` (planned).
- **Specification coverage**: **Missing** — no UI spec exists.

---

### CAP-016: Settings Panel

- **ID**: CAP-016
- **Name**: Settings Panel
- **Purpose**: Provide the settings drawer UI for toggling audio cues, visual
  hints, letter set, voice, and session length.
- **Responsibility boundaries**: Presentational. Receives `settings` and
  callback props. No persistence logic.
- **In scope**: SettingsDrawer: `role="dialog"` `aria-modal`; backdrop click
  closes; X button closes; Audio cues switch (`role="switch"`,
  `aria-checked`); Visual hints switch; Letter set buttons (5 or 9
  consonants); Voice buttons (Female / Male); Session length buttons
  (20/40/60); "Changes apply immediately to the next block" text.
- **Out of scope**: Persistence mechanics (CAP-010); what each setting does
  at runtime (CAP-004, CAP-005, CAP-006, CAP-011); keyboard Escape handling
  (CAP-012).
- **Primary scenarios**: User opens settings via gear icon; user toggles
  Audio cues → settings.audioEnabled changes, auto-saved; user toggles
  Visual hints → settings.visualHints changes; user selects 9 consonants →
  settings.letterSetSize=9; user selects Male voice → settings.voiceType=
  'male'; user selects 40 trials → settings.sessionLength=40; user closes
  via X or backdrop.
- **Reference sources**: `src/components/SettingsDrawer.tsx:1-221`;
  `src/App.tsx:347-366` (render), `:313` (open), `:351-365` (change handlers).
- **Related research**: `research/user-flows.md` §2,
  `research/specification-coverage.md` §2.5.
- **Related OpenSpec specifications**: `settings-panel` (planned).
- **Specification coverage**: **Missing** — no settings UI spec exists.

---

### CAP-017: Progress Display

- **ID**: CAP-017
- **Name**: Progress Display
- **Purpose**: Show post-block accuracy summary, level meter, and totals.
- **Responsibility boundaries**: Presentational. Receives stats and settings
  via props. No calculation logic.
- **In scope**: ProgressPanel: per-channel accuracy display (uses
  `calculateChannelAccuracy`); "Muted" display when audio off; totals
  (hits/misses/fa across channels); level meter showing `bestClearedN`
  across N_LEVELS; "Next block" button; close (X) button; `aria-label`
  "Block progress summary".
- **Out of scope**: How accuracy is calculated (CAP-008); how bestN is
  determined (CAP-009); how panel open/close is triggered (CAP-004);
  keyboard Escape (CAP-012).
- **Primary scenarios**: Block finishes → panel opens showing pos/snd
  accuracy; audio off → sound channel shows "Muted"; level meter highlights
  bestClearedN; user clicks "Next block" → startBlock; user clicks X → panel
  closes.
- **Reference sources**: `src/components/ProgressPanel.tsx:1-161`;
  `src/App.tsx:335-345` (render), `:122` (setProgressPanelOpen).
- **Related research**: `research/user-flows.md` §1.3-1.5,
  `research/specification-coverage.md` §2.5.
- **Related OpenSpec specifications**: `progress-display` (planned).
- **Specification coverage**: **Missing** — no progress panel spec exists.

---

## Technical Capabilities

### TC-001: Application Bootstrap

- **ID**: TC-001
- **Name**: Application Bootstrap
- **Purpose**: Build tooling, dev server, and HTML scaffolding. Not a
  user-facing functional capability.
- **Responsibility boundaries**: Infrastructure only. No game logic.
- **In scope**: Vite build configuration; Tailwind CSS 4 integration; React
  plugin; custom `copy-unbundled-src-assets` build plugin; `@` path alias;
  HMR gating via `DISABLE_HMR` env; `index.html` (Google Fonts, `#root`
  mount, root-relative script); `main.tsx` React mount (no StrictMode);
  `tsconfig.json`.
- **Out of scope**: All game behaviour, UI rendering, persistence, audio.
- **Primary scenarios**: Dev server starts; production build copies assets;
  HMR disabled when `DISABLE_HMR` set; app mounts to `#root`.
- **Reference sources**: `vite.config.ts:1-44`; `index.html:1-21`;
  `src/main.tsx:1-5`; `package.json:1-36`; `tsconfig.json`.
- **Related research**: `research/reference-inventory.md` §1.1,
  `research/specification-coverage.md` §2.1.
- **Related OpenSpec specifications**: `app-bootstrap` (created by the
  `add-app-bootstrap` change; 8 requirements covering the 8 catalog areas).
- **Specification coverage**: **Covered** — technical spec exists with all
  8 catalog areas (build toolchain, asset copy, path alias, HMR, HTML
  entry point, React mounting, TypeScript configuration, development
  server); each requirement cites verified reference source file:line
  ranges. `domain-model` is a peer; no overlap.

---

### TC-002: Dependency Inventory

- **ID**: TC-002
- **Name**: Dependency Inventory
- **Purpose**: Record declared dependencies and their actual usage status.
  Not a functional capability — this is a technical inventory for build
  correctness and future-use tracking.
- **Responsibility boundaries**: Inventory only. No runtime behaviour.
- **In scope**: `react` / `react-dom` (used); `@vitejs/plugin-react` (used);
  `@tailwindcss/vite` + `tailwindcss` (used); `lucide-react` (used in 5
  components); `motion` (declared, zero imports — reserved for animations);
  `express` (declared, zero imports — optional server); `@google/genai`
  (declared, zero imports — Gemini AI features, needs `GEMINI_API_KEY`);
  `dotenv` (declared, zero imports — env loading).
- **Out of scope**: Any game or UI behaviour.
- **Primary scenarios**: Build succeeds with declared dependencies; unused
  dependencies do not affect runtime.
- **Reference sources**: `package.json:13-24`; zero-import verification across
  `src/`.
- **Related research**: `research/reference-inventory.md` §4.
- **Related OpenSpec specifications**: None (not a spec-tracked capability;
  recorded here for traceability).
- **Specification coverage**: **Not applicable** — dependency inventory is
  not a specification target. Recorded in technical inventory only.

---

## Coverage Summary

| Capability | Type | Spec Coverage | Implementation |
|---|---|---|---|
| CAP-002 Domain Model | Product | Covered (domain-model, 10/10 reqs verified; 13 source entities not yet in spec) | Implemented (reference) |
| CAP-003 Sequence Generation | Product | Missing | Implemented (reference) |
| CAP-004 Game Lifecycle | Product | Missing | Implemented (reference) |
| CAP-005 Trial Scheduling | Product | Missing | Implemented (reference) |
| CAP-006 Stimulus Presentation | Product | Incomplete (2 of ~6 behaviours) | Implemented (reference) |
| CAP-007 Response Evaluation | Product | Incomplete (formula only) | Implemented (reference) |
| CAP-008 Accuracy Calculation | Product | Incomplete (formula text only) | Implemented (reference) |
| CAP-009 Block Clear and Best N | Product | Incomplete (3 reqs verified; audio-conditional, bestN update, level meter missing) | Implemented (reference) |
| CAP-010 Settings Persistence | Product | Incomplete (defaults/merge verified; validation rules, auto-save, error handling missing) | Implemented (reference) |
| CAP-011 Audio Engine | Product | Missing | Implemented (reference) |
| CAP-012 Keyboard Input | Product | Missing | Implemented (reference) |
| CAP-015 Game Controls | Product | Missing | Implemented (reference) |
| CAP-016 Settings Panel | Product | Missing | Implemented (reference) |
| CAP-017 Progress Display | Product | Missing | Implemented (reference) |
| TC-001 Application Bootstrap | Technical | Covered (app-bootstrap spec, 8 reqs) | Implemented (reference) |
| TC-002 Dependency Inventory | Technical | Not applicable | Declared, not implemented (4 unused deps) |

**Total Product Capabilities**: 14.
**Total Technical Capabilities**: 2.
**Fully spec-covered**: 1 product (CAP-002 domain-model, 10/10 requirements verified) + 1 technical (TC-001 app-bootstrap, 8/8 catalog areas drafted; sources verified in the audit-closure and add-app-bootstrap passes).
**Partially covered**: 5 (CAP-006, CAP-007, CAP-008, CAP-009, CAP-010 — each
has some domain-model requirements but misses implementation details).
**No spec coverage**: 8 product capabilities (CAP-003, CAP-004, CAP-005,
CAP-011, CAP-012, CAP-015, CAP-016, CAP-017). TC-001 is no longer in this list (its `app-bootstrap` spec now exists).

All 14 product capabilities have source evidence in `../dual-and-back-stitch/src/`.
The target OpenSpec workspace `src/` (Vite template) does not implement any of
these.

### Changes from previous revision

- CAP-001 Application Bootstrap reclassified as **TC-001** (Technical
  Capability, not a product capability).
- CAP-014 Unused Dependencies reclassified as **TC-002** (Dependency
  Inventory — not a capability; recorded for traceability only).
- CAP-013 UI Components **removed** as a single capability. Its behaviour is
  distributed across:
  - CAP-006 Stimulus Presentation (StimulusGrid)
  - CAP-015 Game Controls (Header level/speed selectors, trial counter,
    settings gear; ActionBar Position/Sound/Start buttons)
  - CAP-016 Settings Panel (SettingsDrawer)
  - CAP-017 Progress Display (ProgressPanel)
- Coverage summary counts corrected: 14 product + 2 technical = 16 total
  entries (previously stated 14 total with inconsistent partial-coverage
  counts).
- Boundary between CAP-004 (lifecycle) and CAP-005 (scheduling) clarified:
  lifecycle owns phase transitions and orchestration; scheduling owns the
  timer chain and timing constants.
- Boundary between CAP-007 (evaluation) and CAP-008 (accuracy) clarified:
  evaluation produces ChannelStats; accuracy consumes them.
- Boundary between CAP-009 (block clear) and CAP-017 (progress display)
  clarified: CAP-009 owns the threshold logic and bestN persistence;
  CAP-017 owns the visual level meter only.