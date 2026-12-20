# User Flows

User scenarios and interaction flows verified against the reference source code
at `../app/src/`.

## 1. Game Session Flow (implemented)

### 1.1 Idle → Running (Start)

1. User selects N-level via Header buttons (`Header.tsx:46-64`).
   - `onSelectLevel` → `App.tsx:262` `handleSelectLevel`. Only works when
     `!runningRef.current`. Sets `phase` to `'idle'`.
2. User selects speed via Header buttons (`Header.tsx:73-91`).
   - `onSelectSpeed` → `App.tsx:269` `handleSelectSpeed`. Only when not running.
3. User clicks Start (`ActionBar.tsx:91-116`).
   - `onStartStop` → `App.tsx:208` `startBlock`.
   - `startBlock`: clears timers, cancels speech, generates sequence via
     `generateSequence(sessionLength, nLevel, letterSetSize)` (`App.tsx:215`),
     resets stats, sets `phase='running'`, calls `runTrial(0)`.
4. `runTrial(0)` (`App.tsx:170`):
   - Sets `activeCell` to `seq[0].pos` → StimulusGrid lights the cell.
   - If `audioEnabled`, calls `speakLetter(item.letter, voiceType)`.
   - Schedules cell-off after `intervalMs * 0.45` (45% of the interval).
   - Schedules `evaluateTrial(0)` after `intervalMs - 240`.
   - `evaluateTrial` checks position match (compare `seq[idx].pos` with
     `seq[idx-nLevel].pos`) and sound match (compare `letter`). Updates
     `statsRef` hits/misses/fa. Sets cell feedback (green/red) cleared after
     220ms.
   - Schedules `runTrial(1)` after 240ms gap.
   - Recursive: continues until `idx >= seq.length`, then calls `finishBlock`.

### 1.2 Running → Stopped (User Interrupts)

1. User clicks Stop (`ActionBar.tsx` label switches to "Stop" when running).
   - `onStartStop` → `App.tsx:235` `stopBlock`.
   - `runningRef.current = false`, `clearTimers()`, `cancelSpeech()`.
   - Resets pressed state, `setPhase('stopped')`, `setTrialIndex(0)`.

### 1.3 Running → Complete (Block Finishes)

1. `runTrial` detects `idx >= seq.length` → calls `finishBlock` (`App.tsx:94`).
2. `finishBlock`:
   - `runningRef.current = false`, `clearTimers()`, clears cell/feedback.
   - `setPhase('complete')`.
   - Snapshots `statsRef` into `finalStats`.
   - Calculates `posPct = calculateChannelAccuracy(snapshot.pos)`.
   - If `audioEnabled`: `sndPct = calculateChannelAccuracy(snapshot.snd)`;
     else `sndPct = 0`.
   - If `posPct >= 80 && (!audioOn || sndPct >= 80)`:
     - If `nLevelRef.current > bestClearedNRef.current`:
       `setBestClearedN(nLevelRef.current)`, `saveBestClearedN(nLevelRef.current)`.
   - `setProgressPanelOpen(true)` → ProgressPanel renders.

### 1.4 Complete → Next Block

1. ProgressPanel shows "Next block" button (`ProgressPanel.tsx:149-156`).
2. User clicks → `onNextBlock` → `App.tsx:344` `startBlock` (same as 1.1).

### 1.5 Complete → Close Panel

1. User clicks X button (`ProgressPanel.tsx:52-59`) → `onClose` →
   `App.tsx:343` `setProgressPanelOpen(false)`.
2. Or presses Escape (`App.tsx:281`): if `progressPanelOpen` → close it.

## 2. Settings Flow (implemented)

### 2.1 Open Settings

1. User clicks gear icon in Header (`Header.tsx:106-113`).
   - `onOpenSettings` → `App.tsx:313` `setSettingsOpen(true)`.
2. SettingsDrawer renders (`App.tsx:347-366`).

### 2.2 Toggle Audio Cues

1. User toggles switch (`SettingsDrawer.tsx:74-94`).
2. `onToggleAudio` → `App.tsx:351` `setSettings(prev => ({...prev, audioEnabled: !prev.audioEnabled}))`.
3. `useEffect` (`App.tsx:72-75`) fires: `settingsRef.current = settings`,
   `saveSettings(settings)` → persists to localStorage.
4. Effect on gameplay: `ActionBar.tsx:62` disables Sound button when
   `!audioEnabled`. `App.tsx:158` skips sound-channel evaluation when
   `!settingsRef.current.audioEnabled`. `ProgressPanel.tsx:31` shows "Muted"
   when audio off.

### 2.3 Toggle Visual Hints

1. `onToggleVisualHints` → `App.tsx:354` updates `visualHints`.
2. Auto-saved via same `useEffect`.
3. `StimulusGrid.tsx:54-56`: when `visualHints` is true, lit cell gets
   `ring-4 ring-primary-container/35 border-2 border-primary-container`.

### 2.4 Change Letter Set

1. `onChangeLetterSet` → `App.tsx:357` updates `letterSetSize` (5 or 9).
2. Auto-saved. Applied on next `startBlock` via `generateSequence` call
   (`App.tsx:215` uses `activeSettings.letterSetSize`).

### 2.5 Change Voice

1. `onChangeVoice` → `App.tsx:360` updates `voiceType` ('female' or 'male').
2. Auto-saved. Applied on next `speakLetter` call (`App.tsx:189`).

### 2.6 Change Session Length

1. `onChangeSessionLength` → `App.tsx:363` updates `sessionLength` (20/40/60).
2. Auto-saved. Applied on next `startBlock` (`App.tsx:216`).

### 2.7 Close Settings

1. Click backdrop (`SettingsDrawer.tsx:35-39`) → `onClose`.
2. Click X button (`SettingsDrawer.tsx:51-58`) → `onClose`.
3. Press Escape (`App.tsx:281-283`): if `settingsOpen` → `setSettingsOpen(false)`.

## 3. Response Interaction Flow (implemented)

### 3.1 Position Match Response

1. User presses **A** key (`App.tsx:277`) or clicks Position button
   (`ActionBar.tsx:31-56`).
2. `handlePositionPress` (`App.tsx:250`): if `!runningRef.current` or
   `posPressedRef.current` → return (prevents double-press).
3. Sets `posPressedRef.current = true`, `setPosPressed(true)` → button shows
   active state.
4. On `evaluateTrial`: if `posPressedRef.current`:
   - `posMatch` true → `statsRef.current.pos.hits += 1`, feedback `kind: 'hit'`.
   - `posMatch` false → `statsRef.current.pos.fa += 1`, feedback `kind: 'miss'`.
5. If `posPressedRef.current` false and `posMatch` true →
   `statsRef.current.pos.misses += 1`, feedback `kind: 'miss'`.

### 3.2 Sound Match Response

1. User presses **L** key (`App.tsx:279`) or clicks Sound button
   (`ActionBar.tsx:59-87`).
2. `handleSoundPress` (`App.tsx:256`): if `!runningRef.current` or
   `sndPressedRef.current` or `!settingsRef.current.audioEnabled` → return.
3. Sets `sndPressedRef.current = true`, `setSndPressed(true)`.
4. On `evaluateTrial` (only when `audioEnabled`):
   - `sndMatch` true → `statsRef.current.snd.hits += 1`.
   - `sndMatch` false → `statsRef.current.snd.fa += 1`.
   - Not pressed and `sndMatch` → `statsRef.current.snd.misses += 1`.

### 3.3 Keyboard Handling

- `useEffect` (`App.tsx:274-291`) adds `keydown` listener on `window`.
- Ignores events with `metaKey`, `ctrlKey`, or `altKey` (`App.tsx:276`).
- `'a'`/`'A'` → `handlePositionPress`.
- `'l'`/`'L'` → `handleSoundPress`.
- `'Escape'` → closes settings (if open) else progress panel (if open).
- Cleanup: `removeEventListener` on unmount.

## 4. Persistence Flow (implemented)

### 4.1 Settings Load (App Init)

- `useState(() => loadSettings())` (`App.tsx:39`).
- `loadSettings` (`nback.ts:101`): reads `localStorage.getItem('dualNBackSettings')`.
  - No item → return `DEFAULT_SETTINGS`.
  - Parse JSON → per-field merge: `audioEnabled` (boolean check), `visualHints`
    (boolean check), `letterSetSize` (only 9 passes, else 5), `voiceType` (only
    'male' passes, else 'female'), `sessionLength` (only 40 or 60 pass, else 20).
  - try/catch → return `DEFAULT_SETTINGS` on error.

### 4.2 Settings Save (on every change)

- `useEffect` (`App.tsx:72-75`): `saveSettings(settings)` on every settings change.
- `saveSettings` (`nback.ts:119`): `localStorage.setItem('dualNBackSettings', JSON.stringify(settings))`. try/catch.

### 4.3 Best N Load (App Init)

- `useState(() => loadBestClearedN())` (`App.tsx:38`).
- `loadBestClearedN` (`nback.ts:81`): reads `localStorage.getItem('dualNBackBestN')`.
  - No item → 1. Parse → validate 1-4 → return as NLevel. try/catch → 1.

### 4.4 Best N Save (on block clear)

- `finishBlock` (`App.tsx:116-118`): `saveBestClearedN(nLevelRef.current)`.
- `saveBestClearedN` (`nback.ts:93`): `localStorage.setItem('dualNBackBestN', String(level))`. try/catch.

## 5. Trial Counter Display

- `Header.tsx:97-103`: shows `{trialIndex} / {sessionLength}`.
- `trialIndex` starts at 0, incremented at each `runTrial` call
  (`App.tsx:179` `setTrialIndex(idx + 1)`).
- During `startBlock`, `setTrialIndex(0)` resets the display.

## 6. Verified vs. Assumed

| Flow | Status | Evidence |
|---|---|---|
| Game start/stop/complete | **Verified** | `App.tsx:208-233`, `:235-248`, `:94-123` |
| Settings persistence | **Verified** | `App.tsx:72-75`, `nback.ts:101-125` |
| Keyboard shortcuts | **Verified** | `App.tsx:274-291` |
| Block-clear threshold (80%) | **Verified** | `App.tsx:115` |
| Feedback 220ms | **Verified** | `App.tsx:153` |
| Audio disabled → sound channel skipped | **Verified** | `App.tsx:158`, `:188`, `ProgressPanel.tsx:31` |
| Sequence 28% match rate | **Verified** | `nback.ts:30-31` `Math.random() < 0.28` |
| Accuracy formula | **Verified** | `nback.ts:40-43` `hits/(hits+misses+fa)*100`, returns 100 when total=0 |
| `design/` directory | **Assumed** (README) | **Not found** in repo |
