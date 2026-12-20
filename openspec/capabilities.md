# Capability Map

Complete functional capability map derived from the corrected audit of the
reference application at `E:\LLM\workflow-driven\openspec\playground\dual-and-back-stitch-main\app\`.

Every capability includes stable ID, name, description, reference source
locations, functional scope, dependencies, related OpenSpec specifications,
specification coverage status, and implementation status.

---

## CAP-001: Application Bootstrap

- **ID**: CAP-001
- **Name**: Application Bootstrap
- **Description**: Vite build configuration, Tailwind CSS 4 integration,
  React plugin, custom asset-copy plugin, `@` path alias, HMR gating via
  `DISABLE_HMR` env, HTML entry point with Google Fonts and `#root` mount.
- **Reference source locations**:
  - `app/vite.config.ts:1-44` (Vite + Tailwind + React + copy-unbundled-src-assets)
  - `app/index.html:1-21` (fonts, meta, root div, root-relative script)
  - `app/src/main.tsx:1-5` (React mount, no StrictMode)
  - `app/package.json:1-36` (dependencies)
  - `app/tsconfig.json` (TypeScript config)
- **Functional scope**: Build tooling, dev server, CSS framework, path
  resolution, HTML scaffolding. No game logic.
- **Dependencies**: None.
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** — no spec covers bootstrap.
- **Implementation status**: **Implemented** (reference app only; target
  OpenSpec workspace `src/` has its own minimal Vite scaffold).

---

## CAP-002: Domain Model

- **ID**: CAP-002
- **Name**: Domain Model
- **Description**: All TypeScript types, constants, and default values for the
  Dual N-Back game: NLevel, IntervalMs, SessionLength, LetterSetSize,
  VoiceType, GamePhase, TrialItem, ChannelStats, BlockStats, CellFeedback,
  GameSettings; plus N_LEVELS, SPEED_OPTIONS, SESSION_LENGTH_OPTIONS,
  LETTERS_5, LETTERS_9, DEFAULT_SETTINGS.
- **Reference source locations**:
  - `app/src/types/game.ts:1-51` (all types and constants)
- **Functional scope**: Type safety, value constraints, default settings.
  Pure definitions; no runtime logic.
- **Dependencies**: None (foundation for all other capabilities).
- **Related OpenSpec specifications**: `domain-model` (10 requirements).
- **Specification coverage**: **Verified** — all 10 domain-model requirements
  confirmed against source. 13 additional source entities (GamePhase,
  TrialItem, ChannelStats, BlockStats, N_LEVELS, SPEED_OPTIONS, etc.) are
  **not covered** by the spec.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-003: Sequence Generation

- **ID**: CAP-003
- **Name**: Sequence Generation
- **Description**: Generates a pseudo-random N-Back trial sequence. For each
  trial beyond the first N, there is a 28% independent chance that the
  position (and independently the letter) is copied from N steps back.
  Positions are 0-8 (9 cells); letters drawn from LETTERS_5 or LETTERS_9.
- **Reference source locations**:
  - `app/src/utils/nback.ts:17-38` (`generateSequence`)
  - `app/src/types/game.ts:42-43` (LETTERS_5, LETTERS_9)
- **Functional scope**: Pure function. Input: sessionLength, nLevel,
  letterSetSize. Output: TrialItem[] of length sessionLength.
- **Dependencies**: CAP-002 (types/constants).
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** — no spec requirement for sequence
  generation or the 28% match rate.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-004: Game State Machine

- **ID**: CAP-004
- **Name**: Game State Machine
- **Description**: Four-phase lifecycle (idle → running → stopped/complete).
  Start block: generates sequence, resets stats, begins trial loop.
  Stop block: halts timers, cancels speech, resets to stopped. Finish block:
  calculates accuracy, checks 80% threshold, updates bestN, opens progress
  panel. All timer callbacks read from refs for closure safety.
- **Reference source locations**:
  - `app/src/App.tsx:35-369` (entire component)
  - `app/src/App.tsx:41` (phase state), `:208` (startBlock), `:235` (stopBlock),
    `:94` (finishBlock), `:274` (keyboard), `:293` (unmount cleanup)
  - `app/src/types/game.ts:7` (GamePhase)
- **Functional scope**: Owns all game state. Orchestrates trial scheduling,
  response evaluation, block completion, and cleanup.
- **Dependencies**: CAP-002 (types), CAP-003 (sequence generation).
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** — GamePhase type, transitions,
  timer lifecycle, closure-safe ref pattern all unspecified.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-005: Trial Scheduling

- **ID**: CAP-005
- **Name**: Trial Scheduling
- **Description**: Recursive `setTimeout` chain. Each trial: lights cell for
  45% of interval, evaluates at interval-240ms, schedules next trial after
  240ms gap. Timer IDs tracked in array for bulk cleanup. Cancelled on
  stop/finish/unmount.
- **Reference source locations**:
  - `app/src/App.tsx:81-92` (scheduleTimer, clearTimers)
  - `app/src/App.tsx:170-206` (runTrial)
  - `app/src/App.tsx:192` (45% active duration)
  - `app/src/App.tsx:197` (eval at interval-240)
  - `app/src/App.tsx:200` (240ms gap to next)
- **Functional scope**: Timing precision, leak-free timer management,
  closure-safe callback values.
- **Dependencies**: CAP-004 (state machine controls start/stop).
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** — no timing or scheduling spec.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-006: Stimulus Presentation

- **ID**: CAP-006
- **Name**: Stimulus Presentation
- **Description**: 3×3 grid (cells 0-8) that lights the active position cell.
  Hit feedback flashes green; miss feedback flashes red. Visual-hints mode
  adds a ring to the lit cell. Phase-dependent hint text below the grid.
  Grid uses `role="grid"` / `role="gridcell"` and `aria-selected`.
- **Reference source locations**:
  - `app/src/components/StimulusGrid.tsx:1-76` (grid component)
  - `app/src/App.tsx:186-187` (setActiveCell, speakLetter call)
  - `app/src/types/game.ts:25-28` (CellFeedback)
- **Functional scope**: Visual rendering only. Receives `activeCell`,
  `feedback`, `visualHints`, `phase`, `nLevel` as props.
- **Dependencies**: CAP-004 (state), CAP-005 (scheduling sets activeCell).
- **Related OpenSpec specifications**: `domain-model` req 7 (CellFeedback
  type), req 8 (220ms duration).
- **Specification coverage**: **Incomplete** — type and duration specified,
  but grid rendering, visual-hints ring, phase hint text, aria attributes
  are all **missing** from specs.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-007: Response Evaluation

- **ID**: CAP-007
- **Name**: Response Evaluation
- **Description**: Classifies position and sound responses as hit, miss, or
  false alarm. Position: pressed+match=hit, pressed+no-match=fa,
  not-pressed+match=miss. Sound: same logic but only when audioEnabled.
  Double-press prevented by ref guards. Evaluation skipped when not running.
- **Reference source locations**:
  - `app/src/App.tsx:125-168` (evaluateTrial)
  - `app/src/App.tsx:250-260` (handlePositionPress, handleSoundPress)
  - `app/src/types/game.ts:14-18` (ChannelStats)
- **Functional scope**: Per-trial classification. Updates statsRef
  (hits/misses/fa) for both channels.
- **Dependencies**: CAP-004 (running state), CAP-003 (sequence data).
- **Related OpenSpec specifications**: `domain-model` req 9 (accuracy formula
  text only).
- **Specification coverage**: **Incomplete** — formula present in spec text
  but evaluation logic, hit/miss/fa definitions, double-press prevention,
  and audio-enabled gating are all **missing**.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-008: Accuracy Calculation

- **ID**: CAP-008
- **Name**: Accuracy Calculation
- **Description**: `Math.round((hits / (hits + misses + fa)) * 100)`.
  Returns 100 when total is 0 (div-by-zero edge case). Used in finishBlock
  and ProgressPanel.
- **Reference source locations**:
  - `app/src/utils/nback.ts:40-43` (`calculateChannelAccuracy`)
  - `app/src/App.tsx:111-113` (finishBlock usage)
  - `app/src/components/ProgressPanel.tsx:30-31` (display usage)
- **Functional scope**: Pure function. Input: ChannelStats. Output: integer
  percentage.
- **Dependencies**: CAP-007 (produces ChannelStats).
- **Related OpenSpec specifications**: `domain-model` req 9 (formula stated
  in text).
- **Specification coverage**: **Incomplete** — formula text present but no
  requirement defines the function, its name, or the div-by-zero behavior.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-009: Block Clear and Best N

- **ID**: CAP-009
- **Name**: Block Clear and Best N
- **Description**: After a block completes, checks if position accuracy ≥ 80%
  and (if audio enabled) sound accuracy ≥ 80%. On clear, if current N >
  bestClearedN, updates state and persists to localStorage. Level meter in
  ProgressPanel shows bestClearedN.
- **Reference source locations**:
  - `app/src/App.tsx:115-120` (threshold check + save)
  - `app/src/utils/nback.ts:81-99` (loadBestClearedN, saveBestClearedN)
  - `app/src/components/ProgressPanel.tsx:119-145` (level meter)
- **Functional scope**: Block completion logic, threshold evaluation,
  persistence of best N.
- **Dependencies**: CAP-008 (accuracy values), CAP-004 (finishBlock).
- **Related OpenSpec specifications**: `domain-model` req 4 (default 1),
  req 9 (80% threshold), req 10 (localStorage key).
- **Specification coverage**: **Verified** for the three requirements.
  **Missing**: the audio-enabled conditional for sound threshold, the
  bestN update logic (only persists when nLevel > bestClearedN), and the
  level meter UI.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-010: Settings Persistence

- **ID**: CAP-010
- **Name**: Settings Persistence
- **Description**: Loads settings from localStorage on init (per-field merge
  with defaults). Auto-saves on every settings change via useEffect.
  Validation: letterSetSize only 9 passes (else 5), voiceType only 'male'
  passes (else 'female'), sessionLength only 40/60 passes (else 20).
  All storage operations wrapped in try/catch.
- **Reference source locations**:
  - `app/src/utils/nback.ts:101-125` (loadSettings, saveSettings)
  - `app/src/App.tsx:39` (initial load), `:72-75` (auto-save effect)
  - `app/src/types/game.ts:30-36,45-51` (GameSettings, DEFAULT_SETTINGS)
- **Functional scope**: localStorage read/write, partial JSON merge,
  per-field validation, error silencing.
- **Dependencies**: CAP-002 (GameSettings type, DEFAULT_SETTINGS).
- **Related OpenSpec specifications**: `domain-model` req 1 (defaults),
  req 6 (partial merge), req 10 (storage key).
- **Specification coverage**: **Verified** for defaults and merge concept.
  **Incomplete**: exact per-field validation rules (9-or-5, male-or-female,
  40/60-or-20) not in spec; auto-save trigger not specified; try/catch
  error handling not specified.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-011: Audio Engine

- **ID**: CAP-011
- **Name**: Audio Engine
- **Description**: Web Speech API integration for spoken letter cues.
  Configurable pitch (0.78 male, 1.18 female), rate 1.05. Voice selection
  by regex matching against English voices. Cancel on stop/start/unmount.
  No-op when speechSynthesis unavailable. Entirely try/catch wrapped.
  Sound channel evaluation skipped when audioEnabled is false.
- **Reference source locations**:
  - `app/src/utils/nback.ts:45-79` (speakLetter, cancelSpeech)
  - `app/src/App.tsx:188-189` (speakLetter call in runTrial)
  - `app/src/App.tsx:158` (sound eval gated by audioEnabled)
  - `app/src/App.tsx:238,296` (cancelSpeech calls)
- **Functional scope**: Speech synthesis, voice selection, audio-enabled
  gating for both playback and evaluation.
- **Dependencies**: CAP-002 (VoiceType), CAP-004 (game lifecycle).
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** — no spec covers audio.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-012: Keyboard Input

- **ID**: CAP-012
- **Name**: Keyboard Input
- **Description**: Global keydown listener on window. 'a'/'A' → position
  press. 'l'/'L' → sound press. 'Escape' → close settings or progress panel.
  Modifier keys (meta/ctrl/alt) are ignored to prevent browser shortcut
  conflicts. Listener removed on unmount.
- **Reference source locations**:
  - `app/src/App.tsx:274-291` (useEffect with keydown handler)
- **Functional scope**: Keyboard interaction, accessibility.
- **Dependencies**: CAP-004 (running state), CAP-006 (stimulus for context).
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing**.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-013: UI Components

- **ID**: CAP-013
- **Name**: UI Components
- **Description**: Five presentational components: Header (level/speed
  selectors, trial counter, settings gear), ActionBar (Position/Sound/Start
  buttons), ProgressPanel (accuracy summary, level meter, totals),
  SettingsDrawer (audio, hints, letter set, voice, session length),
  StimulusGrid (3×3 grid). All receive data via props; no game logic.
  Material 3-informed Tailwind tokens. Responsive (sm:/md: prefixes,
  1024px breakpoint). Accessibility: aria-pressed, role=grid, aria-modal,
  focus-visible outlines.
- **Reference source locations**:
  - `app/src/components/Header.tsx:1-117`
  - `app/src/components/ActionBar.tsx:1-119`
  - `app/src/components/ProgressPanel.tsx:1-161`
  - `app/src/components/SettingsDrawer.tsx:1-221`
  - `app/src/components/StimulusGrid.tsx:1-76`
  - `app/src/index.css` (Tailwind base, custom properties)
  - `app/index.html:16` (body classes: bg-surface, font-body)
- **Functional scope**: All user-visible rendering. No state mutations.
- **Dependencies**: CAP-004 (state passed as props), CAP-006 (grid),
  CAP-009 (level meter), CAP-010 (settings toggles).
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** — no UI spec exists.
- **Implementation status**: **Implemented** in reference app.

---

## CAP-014: Unused Dependencies

- **ID**: CAP-014
- **Name**: Unused Dependencies
- **Description**: Four packages declared in `package.json` but never
  imported in any source file: `motion` (^12.23.24), `express` (^4.21.2),
  `@google/genai` (^2.4.0), `dotenv` (^17.2.3). Available for future use
  but currently inert.
- **Reference source locations**:
  - `app/package.json:13-24` (dependencies list)
  - Zero imports across all `app/src/` files (verified by grep).
- **Functional scope**: None currently. Reserved for: animations (motion),
  optional server (express), Gemini AI features (@google/genai), env loading
  (dotenv).
- **Dependencies**: None.
- **Related OpenSpec specifications**: None.
- **Specification coverage**: **Missing** (not specified, not expected to
  be — these are future-use deps).
- **Implementation status**: **Declared but not implemented** — packages
  present, no code uses them.

---

## Coverage Summary

| Capability | Spec Coverage | Implementation |
|---|---|---|
| CAP-001 App Bootstrap | Missing | Implemented (reference) |
| CAP-002 Domain Model | Verified (10/10 reqs) | Implemented (reference) |
| CAP-003 Sequence Generation | Missing | Implemented (reference) |
| CAP-004 Game State Machine | Missing | Implemented (reference) |
| CAP-005 Trial Scheduling | Missing | Implemented (reference) |
| CAP-006 Stimulus Presentation | Incomplete (2 of ~6 behaviors) | Implemented (reference) |
| CAP-007 Response Evaluation | Incomplete (formula only) | Implemented (reference) |
| CAP-008 Accuracy Calculation | Incomplete (formula text only) | Implemented (reference) |
| CAP-009 Block Clear and Best N | Verified (3 reqs) + Missing (UI/logic) | Implemented (reference) |
| CAP-010 Settings Persistence | Verified (3 reqs) + Incomplete (validation rules) | Implemented (reference) |
| CAP-011 Audio Engine | Missing | Implemented (reference) |
| CAP-012 Keyboard Input | Missing | Implemented (reference) |
| CAP-013 UI Components | Missing | Implemented (reference) |
| CAP-014 Unused Dependencies | Missing (future-use) | Declared, not implemented |

**Total capabilities**: 14.
**Fully spec-covered**: 1 (CAP-002 domain-model, 10/10 requirements).
**Partially covered**: 3 (CAP-006, CAP-007, CAP-008, CAP-009, CAP-010 — 5
have some requirements but miss implementation details).
**No spec coverage**: 9 (CAP-001, CAP-003, CAP-004, CAP-005, CAP-011,
CAP-012, CAP-013, CAP-014, plus the UI/logic portions of CAP-009).

All 14 capabilities have source evidence in `../app/src/`. The target
OpenSpec workspace `src/` (Vite template) does not implement any of these.
