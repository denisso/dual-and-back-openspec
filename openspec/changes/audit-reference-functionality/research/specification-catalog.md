# Specification Catalog

Complete catalogue of OpenSpec specifications required to fully describe the
Dual N-Back reference application behaviour. One existing specification
(`domain-model`) is included for completeness. All others are planned and
must be created in future OpenSpec changes.

Each entry specifies the proposed directory name, purpose, capabilities
covered, concrete requirements, user/system scenarios, reference source
evidence, dependencies, boundary cases, and completeness criteria.

No full specification text is written here — only the creation plan.

---

## 1. domain-model (existing)

- **Directory**: `openspec/specs/domain-model/` (already exists)
- **Purpose**: Document the data model: types, constants, defaults,
  localStorage keys, partial-JSON merge behaviour.
- **Capabilities covered**: CAP-002 (Domain Model).
- **Requirements to contain** (10 existing, all verified):
  1. GameSettings defaults (all 5 fields).
  2. NLevel default 2.
  3. IntervalMs default 2000.
  4. bestClearedN default 1 (incl. 1-4 range validation on load).
  5. LETTERS_5 / LETTERS_9 pools in defined order.
  6. Partial settings merge with exact per-field validation rules:
     audioEnabled boolean, visualHints boolean, letterSetSize only 9 passes
     (else 5), voiceType only 'male' passes (else 'female'), sessionLength
     only 40/60 passes (else 20).
  7. CellFeedback type `{index: number, kind: 'hit'|'miss'}`.
  8. Feedback cleared after 220ms.
  9. 80% block-clear threshold on both channels (sound conditional on
     audioEnabled); accuracy formula `hits/(hits+misses+fa)×100` with
     div-by-zero → 100.
  10. localStorage keys `dualNBackSettings` / `dualNBackBestN`.
- **Scenarios**: First-launch defaults; corrupt JSON → defaults; valid field
  preserved / invalid field replaced; letter pool selection; feedback shape
  and timeout; threshold pass/fail; storage key strings.
- **Reference sources**: `src/types/game.ts:1-51`; `src/utils/nback.ts:14-15`
  (storage keys), `:40-43` (accuracy), `:101-125` (settings validation).
- **Dependencies**: None (foundation).
- **Depended on by**: All other specifications.
- **Boundary cases**: Corrupted JSON; missing localStorage keys; invalid
  per-field values (non-boolean, non-9 letterSetSize, non-male voiceType,
  non-40/60 sessionLength); bestN outside 1-4 range.
- **Completeness criteria**: All 13 source entities not yet in the spec
  (GamePhase, TrialItem, ChannelStats, BlockStats, N_LEVELS, SPEED_OPTIONS,
  SESSION_LENGTH_OPTIONS, storage key constants, calculateChannelAccuracy,
  speakLetter, cancelSpeech, generateSequence, load/save functions) are
  either covered here or explicitly assigned to their owning specification.
  No requirement text contradicts the reference source.

---

## 2. sequence-generation (planned)

- **Directory**: `openspec/specs/sequence-generation/`
- **Purpose**: Define the pseudo-random N-Back trial sequence generation
  algorithm and its statistical properties.
- **Capabilities covered**: CAP-003 (Sequence Generation).
- **Requirements to contain**:
  1. `generateSequence(sessionLength, nLevel, letterSetSize)` returns
     `TrialItem[]` of exactly `sessionLength` items.
  2. Each item has `pos` (integer 0-8) and `letter` (from LETTERS_5 or
     LETTERS_9 pool).
  3. For trials at index ≥ nLevel: independent 28% probability that `pos`
     copies the value from `seq[idx - nLevel].pos`; independent 28%
     probability that `letter` copies from `seq[idx - nLevel].letter`.
  4. For trials at index < nLevel: no match copying (no N-back trial
     exists).
  5. Position and letter match decisions are statistically independent.
  6. sessionLength is one of 20/40/60; nLevel is one of 1/2/3/4;
     letterSetSize is 5 or 9.
- **Scenarios**: Generate sequence for N=1 with 5-letter pool; generate for
  N=4 with 9-letter pool; first N trials never match; match rate averages
  ~28% per channel over many runs.
- **Reference sources**: `src/utils/nback.ts:17-38` (`generateSequence`);
  `src/types/game.ts:42-43` (`LETTERS_5`, `LETTERS_9`); `:1-4` (type
  constraints).
- **Dependencies**: `domain-model` (NLevel, SessionLength, LetterSetSize,
  LETTERS_5/9, TrialItem).
- **Depended on by**: `response-evaluation` (consumes sequence data),
  `game-lifecycle` (calls generateSequence on startBlock).
- **Boundary cases**: nLevel=1 (first 1 trial cannot match); nLevel=4
  (first 4 trials cannot match); sessionLength=20 (minimum); sessionLength=60
  (maximum); letterSetSize=5 vs 9; position range strictly 0-8.
- **Completeness criteria**: Every requirement traces to `nback.ts:17-38`;
  the 28% independent match rate is explicitly stated; first-N-cannot-match
  is specified; independence of position/letter channels is specified;
  input constraints (20/40/60, 1-4, 5/9) are stated; no behaviour is
  invented beyond the source.

---

## 3. game-lifecycle (planned)

- **Directory**: `openspec/specs/game-lifecycle/`
- **Purpose**: Define the four-phase game state machine and the
  start/stop/finish orchestration.
- **Capabilities covered**: CAP-004 (Game Lifecycle).
- **Requirements to contain**:
  1. `GamePhase` values: `idle` | `running` | `stopped` | `complete`.
  2. Initial phase on mount: `idle`.
  3. Transition table:
     - idle → running: `startBlock` (Start button or Next block)
     - running → stopped: `stopBlock` (Stop button)
     - running → complete: `finishBlock` (end of sequence)
     - stopped → running: `startBlock`
     - complete → running: `startBlock` (Next block)
     - complete → idle: level change (implicit)
  4. No idle → stopped transition (user cannot stop when idle).
  5. `startBlock`: clears timers, cancels speech, closes panels, generates
     sequence, resets stats and pressed state, sets phase `running`,
     calls `runTrial(0)`.
  6. `stopBlock`: sets `runningRef=false`, clears timers, cancels speech,
     resets pressed state and trial index, sets phase `stopped`.
  7. `finishBlock`: sets `runningRef=false`, clears timers, clears cell/
     feedback, snapshots stats to `finalStats`, calculates accuracy, checks
     block-clear threshold (delegated to CAP-009), sets phase `complete`,
     opens progress panel.
  8. Level change while running → ignored (early return).
  9. Speed change while running → ignored (early return).
  10. Component unmount while running → cleanup: `runningRef=false`,
      `clearTimers`, `cancelSpeech`.
  11. All timer callbacks read from refs (closure safety), not from
      closure state.
- **Scenarios**: User clicks Start → running, sequence generated, trial 0
  scheduled; user clicks Stop → stopped, timers cleared; sequence ends →
  complete, panel opens; user changes level while running → no effect;
  user unmounts component → cleanup.
- **Reference sources**: `src/App.tsx:41` (phase state); `:208-233`
  (`startBlock`); `:235-248` (`stopBlock`); `:94-123` (`finishBlock`);
  `:262-272` (level/speed guards); `:293-299` (unmount cleanup);
  `src/types/game.ts:7` (`GamePhase`).
- **Dependencies**: `domain-model` (GamePhase, NLevel, IntervalMs,
  GameSettings, BlockStats); `sequence-generation` (generateSequence call
  in startBlock).
- **Depended on by**: `trial-scheduling` (lifecycle controls start/stop of
  timer chain); `stimulus-presentation` (phase drives hint text); `audio-
  engine` (cancel on stop/finish); `game-controls` (button labels depend
  on phase); `keyboard-input` (running state gates response).
- **Boundary cases**: startBlock when already running (no-op or reset);
  stopBlock when not running (no-op); finishBlock when sequence empty;
  rapid start-stop-start; unmount during running.
- **Completeness criteria**: All six phase values and all legal transitions
  are specified; illegal transitions (idle→stopped) are explicitly
  excluded; start/stop/finish orchestration steps are enumerated; closure-
  safe ref pattern is specified as a behavioural requirement (callbacks
  must not read stale state); every requirement traces to `App.tsx` line
  references.

---

## 4. trial-scheduling (planned)

- **Directory**: `openspec/specs/trial-scheduling/`
- **Purpose**: Define the timed trial chain: stimulus duration, evaluation
  timing, inter-trial gap, timer cleanup.
- **Capabilities covered**: CAP-005 (Trial Scheduling).
- **Requirements to contain**:
  1. Each running trial schedules three timer events via `setTimeout`:
     - Cell-off after `Math.round(intervalMs * 0.45)` (45% of interval).
     - `evaluateTrial(idx)` at `intervalMs - 240`.
     - `runTrial(idx + 1)` at `intervalMs - 240 + 240` (= 240ms after
       evaluation).
  2. `intervalMs` is one of 2500 / 2000 / 1500.
  3. Timer IDs are stored in an array (`timersRef`) for bulk cleanup.
  4. `clearTimers` pops all IDs and calls `window.clearTimeout`; called on
     `startBlock` (before new sequence), `stopBlock`, `finishBlock`, and
     component unmount.
  5. Timer callbacks read `runningRef`, `settingsRef`, `nLevelRef`,
     `intervalMsRef`, `statsRef` from refs (closure safety).
  6. `runTrial(idx)` early-returns if `!runningRef.current`; if
     `idx >= seq.length` calls `finishBlock`.
  7. `trialIndex` display is `idx + 1` (1-based display, 0-based internal).
- **Scenarios**: Interval=2000 → cell lit for 900ms, evaluation at 1760ms,
  next trial at 2000ms; interval=1500 → cell lit for 675ms, evaluation at
  1260ms; stop clears all pending timers; unmount during running clears
  timers.
- **Reference sources**: `src/App.tsx:81-92` (`clearTimers`, `scheduleTimer`);
  `:170-206` (`runTrial`); `:192` (45% active); `:197` (eval at interval-240);
  `:200` (240ms gap); `:293-299` (unmount cleanup).
- **Dependencies**: `domain-model` (IntervalMs); `game-lifecycle`
  (startBlock/stopBlock/finishBlock trigger timer lifecycle).
- **Depended on by**: `stimulus-presentation` (activeCell set by runTrial);
  `response-evaluation` (evaluateTrial called by scheduler).
- **Boundary cases**: intervalMs=1500 (shortest — 45% = 675ms, eval at
  1260ms); intervalMs=2500 (longest); rapid stop then start (timers cleared
  before new chain); evaluateTrial fires after stop (runningRef guard
  prevents).
- **Completeness criteria**: All three timing constants (45%, interval-240,
  240ms gap) are specified with exact values; timer cleanup on all four
  exit paths (start/stop/finish/unmount) is specified; closure-safe ref
  reads are specified as a requirement; interval value constraints
  (2500/2000/1500) are stated; no timing behaviour is invented.

---

## 5. stimulus-presentation (planned)

- **Directory**: `openspec/specs/stimulus-presentation/`
- **Purpose**: Define the visual stimulus grid, cell lighting, feedback
  flash, visual-hints ring, and phase hint text.
- **Capabilities covered**: CAP-006 (Stimulus Presentation).
- **Requirements to contain**:
  1. 3×3 grid with cells indexed 0-8 (`CELL_INDICES`).
  2. `role="grid"` on container; `role="gridcell"` on each cell;
     `aria-selected` on lit cell; `aria-label="3 by 3 stimulus grid"`.
  3. Active cell: lit with `bg-primary` styling when `activeCell === index`
     and not in feedback state.
  4. Hit feedback: cell flashes green (`bg-success text-on-success
     border-2 border-success`).
  5. Miss feedback: cell flashes red (`bg-error text-on-error border-2
     border-error`).
  6. Feedback cleared after 220ms (delegated timer, but the visual
     contract is: feedback must not persist beyond 220ms).
  7. Visual hints mode: when `visualHints` is true, lit cell gets
     `ring-4 ring-primary-container/35 border-2 border-primary-container`;
     when false, lit cell gets `border border-primary`.
  8. Phase hint text below grid:
     - `idle`: "Press Start to begin a {nLevel}-back block. Match Position
       (A) or Sound (L)."
     - `running`: "Matching {nLevel} steps back. Stay focused on the grid."
     - `stopped`: "Block stopped. Press Start to begin a {nLevel}-back
       block."
     - `complete`: "Block complete. Review your channel scores below."
  9. Feedback is only set when there is a position-channel result (hit or
     miss). Sound-only responses do not trigger cell feedback.
  10. Grid is responsive (Tailwind `sm:` prefixes; max-width 380px;
      aspect-square).
- **Scenarios**: Cell lights on trial start; hit turns cell green for
  220ms; miss turns cell red for 220ms; visual-hints on → ring appears;
  phase changes → hint text updates; audio-only match → no cell feedback.
- **Reference sources**: `src/components/StimulusGrid.tsx:1-76` (grid
  component); `src/App.tsx:186-187` (setActiveCell); `src/types/game.ts:25-28`
  (CellFeedback).
- **Dependencies**: `domain-model` (CellFeedback type, GamePhase, NLevel);
  `game-lifecycle` (phase drives hint text); `trial-scheduling` (activeCell
  set by runTrial, feedback cleared by scheduler).
- **Depended on by**: `game-controls` (no direct dependency; parallel).
- **Boundary cases**: activeCell=null (no cell lit); feedback=null (no
  feedback styling); visualHints=false (no ring, default border); phase
  transitions mid-trial (hint text updates immediately).
- **Completeness criteria**: All five visual states (idle lit, running lit,
  hit flash, miss flash, hint ring) are specified with their exact
  conditions; aria attributes are enumerated; 220ms feedback duration is
  specified; phase hint text templates are given verbatim; sound-only
  no-feedback rule is stated; every requirement traces to `StimulusGrid.tsx`
  or `App.tsx`.

---

## 6. response-evaluation (planned)

- **Directory**: `openspec/specs/response-evaluation/`
- **Purpose**: Define per-trial classification of position and sound
  responses into hit, miss, or false alarm.
- **Capabilities covered**: CAP-007 (Response Evaluation).
- **Requirements to contain**:
  1. `evaluateTrial(idx)` reads `sequenceRef.current[idx]` and
     `sequenceRef.current[idx - nLevel]` (if idx ≥ nLevel).
  2. `posMatch = prev ? cur.pos === prev.pos : false`.
  3. `sndMatch = prev ? cur.letter === prev.letter : false`.
  4. First N trials (idx < nLevel): `prev` is null → both matches false →
     no hit possible.
  5. Position channel (always evaluated):
     - `posPressed && posMatch` → `statsRef.pos.hits += 1`, feedback
       `{index, kind:'hit'}`.
     - `posPressed && !posMatch` → `statsRef.pos.fa += 1`, feedback
       `{index, kind:'miss'}`.
     - `!posPressed && posMatch` → `statsRef.pos.misses += 1`, feedback
       `{index, kind:'miss'}`.
  6. Sound channel (evaluated only when `settingsRef.audioEnabled`):
     - `sndPressed && sndMatch` → `statsRef.snd.hits += 1`.
     - `sndPressed && !sndMatch` → `statsRef.snd.fa += 1`.
     - `!sndPressed && sndMatch` → `statsRef.snd.misses += 1`.
  7. When `audioEnabled` is false, the entire sound-channel block is
     skipped; sound stats remain 0/0/0.
  8. Double-press prevention: `posPressedRef.current` / `sndPressedRef.current`
     guards prevent second press in same trial.
  9. Press outside running state: `runningRef.current` check early-returns.
  10. `evaluateTrial` early-returns if `idx < 0 || idx >= seq.length`.
  11. Sound button is disabled in UI when `!audioEnabled` (see CAP-015),
      and `handleSoundPress` also early-returns when `!audioEnabled`.
- **Scenarios**: User presses A on match → hit, green feedback; user presses
  A on non-match → false alarm, red feedback; user does not press A and
  position matches → miss, red feedback; audio off → sound stats stay 0/0/0;
  user presses A twice → second press ignored; user presses A when not
  running → ignored; first N trials → no match possible.
- **Reference sources**: `src/App.tsx:125-168` (`evaluateTrial`); `:250-260`
  (`handlePositionPress`, `handleSoundPress`); `src/types/game.ts:14-18`
  (`ChannelStats`).
- **Dependencies**: `domain-model` (ChannelStats, BlockStats, TrialItem,
  NLevel); `sequence-generation` (sequence data structure).
- **Depended on by**: `accuracy-calculation` (consumes ChannelStats);
  `block-clear` (consumes accuracy results).
- **Boundary cases**: idx < 0 (early return); idx ≥ seq.length (early
  return); idx < nLevel (prev is null); audioEnabled=false (sound block
  skipped); double-press (ref guard); press when not running (runningRef
  guard); posPressed=false and posMatch=false (no stat change, no
  feedback).
- **Completeness criteria**: All six stat-update rules (3 position + 3
  sound) are specified with exact conditions; first-N-cannot-match is
  specified; audio-enabled gating of sound channel is specified;
  double-press prevention is specified; out-of-range index guard is
  specified; every requirement traces to `App.tsx:125-168`.

---

## 7. accuracy-calculation (planned)

- **Directory**: `openspec/specs/accuracy-calculation/`
- **Purpose**: Define the integer percentage accuracy formula and its
  div-by-zero edge case.
- **Capabilities covered**: CAP-008 (Accuracy Calculation).
- **Requirements to contain**:
  1. `calculateChannelAccuracy(stats: ChannelStats): number`.
  2. Formula: `Math.round((hits / (hits + misses + fa)) * 100)`.
  3. When `hits + misses + fa === 0`: return 100 (not NaN, not 0, not
     throw).
  4. Return type: integer percentage (0-100).
  5. Used in `finishBlock` (for posPct and sndPct) and in `ProgressPanel`
     (for display).
  6. When `audioEnabled` is false, `finishBlock` sets `sndPct = 0` (not
     100) — the 100-return is only for the pure function; the caller
     overrides to 0 when audio is off.
- **Scenarios**: hits=8, misses=1, fa=1 → 80%; hits=0, misses=0, fa=0 →
  100; audio off → sndPct=0 in finishBlock (not 100).
- **Reference sources**: `src/utils/nback.ts:40-43`; `src/App.tsx:111-113`;
  `src/components/ProgressPanel.tsx:30-31`.
- **Dependencies**: `domain-model` (ChannelStats); `response-evaluation`
  (produces ChannelStats).
- **Depended on by**: `block-clear` (consumes posPct and sndPct).
- **Boundary cases**: total=0 → 100; all misses → 0; all hits → 100;
  rounding (Math.round, not floor or ceil).
- **Completeness criteria**: Formula is specified exactly (including
  Math.round); div-by-zero return value (100) is specified; the
  audio-off caller override (sndPct=0) is specified; return type (integer
  percentage) is stated; every requirement traces to `nback.ts:40-43`.

---

## 8. block-clear (planned)

- **Directory**: `openspec/specs/block-clear/`
- **Purpose**: Define the block-clear threshold, bestN update, and
  persistence trigger.
- **Capabilities covered**: CAP-009 (Block Clear and Best N).
- **Requirements to contain**:
  1. After a block finishes, check: `posPct >= 80 && (!audioOn || sndPct >= 80)`.
  2. Position channel must always be ≥ 80%.
  3. Sound channel must be ≥ 80% only when `audioEnabled` is true. When
     audio is off, the sound condition is vacuously true.
  4. On clear: if `nLevel > bestClearedN`, update state
     (`setBestClearedN`) and persist (`saveBestClearedN`).
  5. If `nLevel <= bestClearedN`, do not update or persist.
  6. `loadBestClearedN`: reads `dualNBackBestN`; returns 1 when missing or
     invalid; validates 1-4 range; try/catch → 1 on error.
  7. `saveBestClearedN`: writes stringified number to `dualNBackBestN`;
     try/catch.
  8. `bestClearedN` default is 1 (covered by domain-model req 4, but the
     1-4 validation rule belongs here).
- **Scenarios**: pos=85, snd=90, audio on → cleared, bestN updated if
  N higher; pos=75, snd=90 → not cleared; audio off, pos=85 → cleared
  (sound vacuously true); audio on, pos=85, snd=75 → not cleared; N=3,
  bestN=2 → bestN becomes 3; N=2, bestN=3 → no update.
- **Reference sources**: `src/App.tsx:115-120` (threshold + save);
  `src/utils/nback.ts:81-99` (`loadBestClearedN`, `saveBestClearedN`);
  `src/components/ProgressPanel.tsx:119-145` (level meter display — see
  CAP-017).
- **Dependencies**: `domain-model` (NLevel, storage key); `accuracy-
  calculation` (posPct, sndPct); `game-lifecycle` (finishBlock context).
- **Depended on by**: `progress-display` (shows bestClearedN in level
  meter).
- **Boundary cases**: audio off (sound condition vacuously true); nLevel
  equals bestClearedN (no update); bestClearedN=4 and nLevel=4 (no update,
  max); corrupted bestN storage → 1; bestN outside 1-4 → 1.
- **Completeness criteria**: Threshold formula is exact; audio-conditional
  sound check is specified; bestN update only when strictly greater;
  1-4 validation on load is specified; storage key and try/catch are
  specified; no behaviour invented.

---

## 9. settings-persistence (planned)

- **Directory**: `openspec/specs/settings-persistence/`
- **Purpose**: Define localStorage load/save, per-field validation, auto-
  save trigger, and error handling for settings.
- **Capabilities covered**: CAP-010 (Settings Persistence).
- **Requirements to contain**:
  1. `loadSettings()`: reads `dualNBackSettings` from localStorage.
  2. No item → return `DEFAULT_SETTINGS`.
  3. Parse JSON → per-field merge with defaults:
     - `audioEnabled`: `typeof === 'boolean'` → keep, else default true.
     - `visualHints`: `typeof === 'boolean'` → keep, else default false.
     - `letterSetSize`: only `9` passes → 9; anything else → 5.
     - `voiceType`: only `'male'` passes → 'male'; anything else →
       'female'.
     - `sessionLength`: only `40` or `60` passes → that value; anything
       else → 20.
  4. Corrupted JSON (parse error) → return `DEFAULT_SETTINGS`.
  5. `saveSettings(settings)`: writes `JSON.stringify(settings)` to
     `dualNBackSettings`; try/catch.
  6. Auto-save: `useEffect` fires `saveSettings(settings)` on every
     settings change (not debounced, not manual).
  7. All storage operations wrapped in try/catch; errors silently ignored.
  8. Settings are applied on next `startBlock` (not mid-block), because
     `startBlock` reads `settingsRef.current` for `sessionLength` and
     `letterSetSize`, and `runTrial` reads `settingsRef.current.audioEnabled`
     and `voiceType`.
- **Scenarios**: First launch → defaults; stored valid settings → loaded;
  stored partial (some fields invalid) → valid kept, invalid replaced;
  corrupted JSON → defaults; user toggles audio → auto-saved immediately;
  user changes level mid-block → not saved (level is not a setting; it is
  separate state); settings changed mid-block → applied on next block.
- **Reference sources**: `src/utils/nback.ts:101-125` (`loadSettings`,
  `saveSettings`); `src/App.tsx:39` (initial load), `:72-75` (auto-save
  effect); `src/types/game.ts:30-36,45-51` (`GameSettings`,
  `DEFAULT_SETTINGS`).
- **Dependencies**: `domain-model` (GameSettings, DEFAULT_SETTINGS, storage
  key string).
- **Depended on by**: `settings-panel` (UI triggers settings changes that
  auto-save); `game-lifecycle` (startBlock reads settingsRef).
- **Boundary cases**: localStorage unavailable (try/catch); corrupted JSON;
  letterSetSize=7 → 5; sessionLength=30 → 20; voiceType='robot' → 'female';
  audioEnabled='yes' (string) → default true; visualHints=0 (number) →
  default false.
- **Completeness criteria**: All five per-field validation rules are
  specified with exact pass/fail values; auto-save trigger (every change)
  is specified; corrupted JSON path is specified; try/catch on all four
  storage functions is specified; settings-applied-on-next-block is
  specified; every requirement traces to `nback.ts:101-125` or `App.tsx`.

---

## 10. audio-engine (planned)

- **Directory**: `openspec/specs/audio-engine/`
- **Purpose**: Define Web Speech API letter cue playback, voice selection,
  and cancel behaviour.
- **Capabilities covered**: CAP-011 (Audio Engine).
- **Requirements to contain**:
  1. `speakLetter(letter, voiceType)`: uses `window.speechSynthesis`.
  2. No-op when `typeof window === 'undefined'` or `!speechSynthesis`.
  3. Cancels any ongoing speech first (`window.speechSynthesis.cancel()`).
  4. `SpeechSynthesisUtterance` with `rate: 1.05`.
  5. Pitch: `0.78` for male, `1.18` for female.
  6. Voice selection: filter voices by `lang.toLowerCase().startsWith('en')`;
     if no English voices, fall back to all voices; match by regex:
     male pattern `/male|david|mark|daniel|alex|george|arthur|fred|james/i`,
     female pattern
     `/female|samantha|victoria|karen|moira|tessa|fiona|kate|susan|zira/i`.
  7. If matched voice found, set `utter.voice`.
  8. `window.speechSynthesis.speak(utter)`.
  9. Entire function wrapped in try/catch (errors silently ignored).
  10. `cancelSpeech()`: cancels speechSynthesis; no-op when unavailable;
      try/catch.
  11. Called on each trial (from `runTrial`) when `audioEnabled` is true.
  12. Cancelled on `stopBlock`, `startBlock` (before new sequence), and
      component unmount.
- **Scenarios**: Trial with audio on → letter spoken; male voice → pitch
  0.78; female voice → pitch 1.18; no speechSynthesis → silent no-op; stop
  block → speech cancelled; unmount → speech cancelled.
- **Reference sources**: `src/utils/nback.ts:45-79` (`speakLetter`,
  `cancelSpeech`); `src/App.tsx:188-189` (call in runTrial); `:238,296`
  (cancelSpeech calls).
- **Dependencies**: `domain-model` (VoiceType); `game-lifecycle` (cancel on
  stop/start/unmount); `trial-scheduling` (called from runTrial).
- **Depended on by**: None (leaf capability in the audio domain).
- **Boundary cases**: No voices available → speak without voice; no English
  voices → fall back to all voices; speechSynthesis unavailable → no-op;
  speakLetter called when already speaking → previous cancelled first;
  browser blocks speech → try/catch ignores.
- **Completeness criteria**: Web Speech API usage is specified; rate and
  pitch values are exact; voice selection regex patterns are specified
  verbatim; English-voice-first filter is specified; cancel-on-stop/start/
  unmount is specified; no-op when API unavailable is specified; try/catch
  wrapping is specified; every requirement traces to `nback.ts:45-79`.

---

## 11. keyboard-input (planned)

- **Directory**: `openspec/specs/keyboard-input/`
- **Purpose**: Define global keyboard shortcuts and modifier-key suppression.
- **Capabilities covered**: CAP-012 (Keyboard Input).
- **Requirements to contain**:
  1. `keydown` listener added on `window` on mount.
  2. Listener removed on unmount (`removeEventListener`).
  3. Modifier keys (metaKey, ctrlKey, altKey) are ignored — prevents
     browser shortcut conflicts.
  4. `'a'` or `'A'` → `handlePositionPress`.
  5. `'l'` or `'L'` → `handleSoundPress`.
  6. `'Escape'` → if `settingsOpen` → close settings; else if
     `progressPanelOpen` → close progress panel.
  7. Key handler respects `runningRef` and `posPressedRef`/`sndPressedRef`
     guards (delegated to CAP-007).
- **Scenarios**: User presses A → position toggle; user presses L → sound
  toggle (if audio on); user presses Escape with settings open → settings
  close; user presses Escape with progress panel open → panel close; user
  presses Ctrl+A → ignored (no position press).
- **Reference sources**: `src/App.tsx:274-291` (keydown useEffect).
- **Dependencies**: `domain-model` (GamePhase); `game-lifecycle` (running
  state); `settings-panel` (settingsOpen state); `progress-display`
  (progressPanelOpen state).
- **Depended on by**: None (leaf interaction capability).
- **Boundary cases**: Modifier keys ignored; key repeat (holding A fires
  multiple keydown events — ref guard prevents double-press); listener
  removed on unmount (no leak); Escape when both panels closed → no-op.
- **Completeness criteria**: All three key mappings (A, L, Escape) are
  specified; modifier suppression is specified; listener lifecycle (add on
  mount, remove on unmount) is specified; Escape priority (settings first,
  then progress) is specified; every requirement traces to `App.tsx:274-291`.

---

## 12. game-controls (planned)

- **Directory**: `openspec/specs/game-controls/`
- **Purpose**: Define the user-facing game control UI: level selector, speed
  selector, trial counter, response buttons, and Start/Stop/Next primary
  action.
- **Capabilities covered**: CAP-015 (Game Controls).
- **Requirements to contain**:
  1. Header level selector: buttons for N=1,2,3,4; `aria-pressed` on
     active; `disabled` when running; `role="group"` with
     `aria-label="N-back level"`.
  2. Header speed selector: buttons for 2.5s, 2.0s, 1.5s; `aria-pressed`
     on active; `disabled` when running; `role="group"` with
     `aria-label="Stimulus interval"`.
  3. Trial counter display: `{trialIndex} / {sessionLength}`; trialIndex
     starts at 0, incremented at each `runTrial` call; reset to 0 on
     `startBlock`.
  4. Settings gear button: opens SettingsDrawer.
  5. ActionBar Position button: `aria-pressed={posPressed}`; shows active
     state when pressed; key hint "A".
  6. ActionBar Sound button: `aria-pressed={sndPressed}`; `disabled` when
     `!audioEnabled`; key hint "L".
  7. ActionBar primary button label switching:
     - running → "Stop" (Square icon, error styling)
     - not running and phase==='complete' → "Next" (ArrowRight icon)
     - not running and phase!=='complete' → "Start" (Play icon)
  8. All buttons have `focus-visible:outline-2` outlines.
  9. Level/speed change handlers early-return when running (delegated to
     CAP-004, but the UI must reflect this by disabling buttons).
  10. Sound button disabled state matches `handleSoundPress` audioEnabled
      guard (CAP-007).
- **Scenarios**: User clicks level 3 → level changes (only when not
  running); user clicks speed 1.5s → interval changes (only when not
  running); trial counter shows "5 / 20" on 5th trial; Position button
  shows pressed state when A pressed; Sound button disabled when audio off;
  Start button shows "Stop" when running, "Next" when complete.
- **Reference sources**: `src/components/Header.tsx:1-117`; `src/components/ActionBar.tsx:1-119`;
  `src/App.tsx:262-272` (handlers).
- **Dependencies**: `domain-model` (NLevel, IntervalMs, N_LEVELS,
  SPEED_OPTIONS); `game-lifecycle` (phase, running state); `stimulus-
  presentation` (no direct dependency; parallel); `settings-panel` (gear
  button opens drawer).
- **Depended on by**: None (leaf UI capability).
- **Boundary cases**: Level change during running → button disabled, handler
  early-returns; speed change during running → same; trial counter at 0
  (initial); trial counter at sessionLength (final); Sound button enabled
  when audio toggled on.
- **Completeness criteria**: All five control groups (level, speed, trial
  counter, response buttons, primary action) are specified; disabled-when-
  running behaviour is specified; aria attributes are enumerated; label
  switching logic is specified; every requirement traces to `Header.tsx`,
  `ActionBar.tsx`, or `App.tsx`.

---

## 13. settings-panel (planned)

- **Directory**: `openspec/specs/settings-panel/`
- **Purpose**: Define the settings drawer UI: toggles, letter set, voice,
  session length, and close interactions.
- **Capabilities covered**: CAP-016 (Settings Panel).
- **Requirements to contain**:
  1. SettingsDrawer renders only when `open` is true.
  2. `role="dialog"` `aria-modal="true"` `aria-label="Settings"`.
  3. Backdrop: `fixed inset-0`, click closes drawer, `aria-hidden="true"`.
  4. X button: `aria-label="Close settings"`, click closes drawer.
  5. Audio cues switch: `role="switch"`, `aria-checked={audioEnabled}`,
     `aria-describedby="audio-desc"`; label "Audio cues"; description
     "Training in silence still scores the position channel."
  6. Visual hints switch: `role="switch"`, `aria-checked={visualHints}`,
     `aria-describedby="hints-desc"`; label "Visual hints"; description
     "Emphasise the lit cell with a crisp border for beginners."
  7. Letter set: two buttons (5 consonants, 9 consonants); `aria-pressed`
     on active.
  8. Voice: two buttons (Female, Male); `aria-pressed` on active.
  9. Session length: three buttons (20, 40, 60); `aria-pressed` on active.
  10. Footer text: "Changes apply immediately to the next block."
  11. Escape key closes drawer (delegated to CAP-012, but the drawer must
      be closable).
- **Scenarios**: User clicks gear → drawer opens; user toggles Audio cues →
  settings.audioEnabled flips; user selects 9 consonants →
  settings.letterSetSize=9; user clicks backdrop → drawer closes; user
  presses Escape → drawer closes.
- **Reference sources**: `src/components/SettingsDrawer.tsx:1-221`;
  `src/App.tsx:347-366` (render), `:313` (open), `:351-365` (change
  handlers).
- **Dependencies**: `domain-model` (GameSettings, LetterSetSize, VoiceType,
  SessionLength, SESSION_LENGTH_OPTIONS); `settings-persistence` (UI
  triggers changes that auto-save).
- **Depended on by**: `keyboard-input` (Escape closes drawer).
- **Boundary cases**: Drawer open + Escape → close; drawer closed + Escape
  → no-op (progress panel check next); backdrop click → close; X button →
  close; settings changed but not saved manually → auto-saved by effect.
- **Completeness criteria**: All five setting controls (audio toggle, hints
  toggle, letter set, voice, session length) are specified with their exact
  options; aria attributes are enumerated; close interactions (backdrop, X,
  Escape) are specified; footer text is specified verbatim; every
  requirement traces to `SettingsDrawer.tsx`.

---

## 14. progress-display (planned)

- **Directory**: `openspec/specs/progress-display/`
- **Purpose**: Define the post-block progress panel: accuracy summary, level
  meter, totals, and next-block action.
- **Capabilities covered**: CAP-017 (Progress Display).
- **Requirements to contain**:
  1. ProgressPanel renders only when `open` is true.
  2. `aria-label="Block progress summary"`.
  3. Shows: `"{nLevel}-back · {sessionLength} trials · {(intervalMs/1000).toFixed(1)} s"`.
  4. Per-channel accuracy: `posPct = calculateChannelAccuracy(stats.pos)`;
     `sndPct = audioEnabled ? calculateChannelAccuracy(stats.snd) : 0`.
  5. When `audioEnabled` is false, sound channel displays "Muted".
  6. Totals: `totalHits = pos.hits + snd.hits`; `totalMisses = pos.misses +
     snd.misses`; `totalFa = pos.fa + snd.fa`.
  7. Level meter: shows `bestClearedN` across N_LEVELS (1-4); highlights
     cleared levels.
  8. "Next block" button: calls `onNextBlock` (which is `startBlock`).
  9. Close (X) button: calls `onClose` (`setProgressPanelOpen(false)`).
  10. Escape key closes panel (delegated to CAP-012).
- **Scenarios**: Block finishes → panel opens with accuracy summary; audio
  off → "Muted" on sound channel; user clicks "Next block" → new block
  starts; user clicks X → panel closes; user presses Escape → panel closes.
- **Reference sources**: `src/components/ProgressPanel.tsx:1-161`;
  `src/App.tsx:335-345` (render), `:122` (open).
- **Dependencies**: `domain-model` (NLevel, BlockStats, N_LEVELS);
  `accuracy-calculation` (formula); `block-clear` (bestClearedN value).
- **Depended on by**: `keyboard-input` (Escape closes panel).
- **Boundary cases**: Panel open + Escape → close; panel closed + Escape →
  no-op; audio off → "Muted" display; bestClearedN=1 (default) → level
  meter shows 1 highlighted.
- **Completeness criteria**: All display fields (title, per-channel accuracy,
  totals, level meter) are specified; "Muted" behaviour when audio off is
  specified; next-block and close actions are specified; aria label is
  specified; every requirement traces to `ProgressPanel.tsx`.

---

## 15. app-bootstrap (planned, technical)

- **Directory**: `openspec/specs/app-bootstrap/`
- **Purpose**: Define the build and mount infrastructure. Technical
  specification, not user-facing behaviour.
- **Capabilities covered**: TC-001 (Application Bootstrap).
- **Requirements to contain**:
  1. Vite + `@tailwindcss/vite` + `@vitejs/plugin-react` build configuration.
  2. Custom `copy-unbundled-src-assets` build plugin: copies `src/assets` →
     `dist/src/assets` on build (required for root-relative `/src/assets/...`
     URLs).
  3. `@` path alias → project root (not `./src`).
  4. HMR and file watching gated by `DISABLE_HMR` env var.
  5. `index.html`: Google Fonts (IBM Plex Mono, Inter, Plus Jakarta Sans),
     `#root` div, root-relative script `/src/main.tsx`.
  6. `main.tsx`: `createRoot(document.getElementById('root')).render(<App />)`
     — no StrictMode.
  7. `tsconfig.json`: TypeScript config with `experimentalDecorators:true`
     and `useDefineForClassFields:false` (repo-confirmed quirks, do not
     "fix").
  8. Dev server: `vite --port=3000 --host=0.0.0.0` (in npm script, not in
     vite.config.ts).
- **Scenarios**: `npm run dev` starts dev server on port 3000; `npm run build`
  produces dist with assets copied; HMR disabled when `DISABLE_HMR` set; app
  mounts to `#root` without StrictMode.
- **Reference sources**: `vite.config.ts:1-44`; `index.html:1-21`;
  `src/main.tsx:1-5`; `package.json:1-36`; `tsconfig.json`.
- **Dependencies**: None (technical foundation).
- **Depended on by**: None (all product specs assume the app mounts; no
  runtime dependency).
- **Boundary cases**: Build without the copy plugin → root-relative asset
  URLs break; HMR enabled without DISABLE_HMR → dev server watches files
  (AI Studio constraint).
- **Completeness criteria**: All build configuration elements are specified;
  the copy plugin requirement is explicit; `@` alias target is explicit;
  HMR gating is specified; no-StrictMode mount is specified; every
  requirement traces to `vite.config.ts`, `index.html`, or `main.tsx`.

---

## Summary

| # | Spec directory | Type | Capabilities | Status |
|---|---|---|---|---|
| 1 | `domain-model/` | Product | CAP-002 | Existing (10 reqs verified) |
| 2 | `app-bootstrap/` | Technical | TC-001 | Created (`add-app-bootstrap` change; 8 reqs, source-verified) |
| 3 | `sequence-generation/` | Product | CAP-003 | Planned |
| 4 | `game-lifecycle/` | Product | CAP-004 | Planned |
| 5 | `trial-scheduling/` | Product | CAP-005 | Planned |
| 6 | `stimulus-presentation/` | Product | CAP-006 | Planned |
| 7 | `response-evaluation/` | Product | CAP-007 | Planned |
| 8 | `accuracy-calculation/` | Product | CAP-008 | Planned |
| 9 | `block-clear/` | Product | CAP-009 | Planned |
| 10 | `settings-persistence/` | Product | CAP-010 | Planned |
| 11 | `audio-engine/` | Product | CAP-011 | Planned |
| 12 | `keyboard-input/` | Product | CAP-012 | Planned |
| 13 | `game-controls/` | Product | CAP-015 | Planned |
| 14 | `settings-panel/` | Product | CAP-016 | Planned |
| 15 | `progress-display/` | Product | CAP-017 | Planned |

**Total**: 15 specifications (2 existing/created + 13 planned). 14 product
capabilities and 1 technical capability (TC-001) have a specification
owner. TC-002 (Dependency Inventory) is not spec-tracked.