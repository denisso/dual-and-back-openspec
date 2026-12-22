# Behavior Catalog

Detailed behavioral rules, state transitions, constraints, and edge cases
verified against the reference source at `../app/src/`.

## 1. Game States

| State | Value | Set By | Verified |
|---|---|---|---|
| Idle | `'idle'` | Initial `useState` (`App.tsx:41`); `handleSelectLevel` (`:265`) | Yes |
| Running | `'running'` | `startBlock` (`App.tsx:230`) | Yes |
| Stopped | `'stopped'` | `stopBlock` (`App.tsx:247`) | Yes |
| Complete | `'complete'` | `finishBlock` (`App.tsx:103`) | Yes |

Transitions:

| From | To | Trigger | Location |
|---|---|---|---|
| (init) | idle | Component mount | `App.tsx:41` |
| idle | running | `startBlock` (Start button) | `App.tsx:230` |
| running | stopped | `stopBlock` (Stop button) | `App.tsx:247` |
| running | complete | `finishBlock` (end of sequence) | `App.tsx:103` |
| stopped | running | `startBlock` (Start again) | `App.tsx:230` |
| complete | running | `startBlock` (Next block) | `App.tsx:344` |
| complete | idle | (implicit: level change) | `App.tsx:265` |

No transition: idle → stopped (user cannot stop when idle).

## 2. Trial Scheduling

- **Interval**: `intervalMs` (2500/2000/1500). Active cell duration =
  `Math.round(intervalMs * 0.45)` (`App.tsx:192`). Evaluation at
  `intervalMs - 240` (`:197`). Next trial after 240ms gap (`:200`).
- **Timer mechanism**: `window.setTimeout` via `scheduleTimer`
  (`App.tsx:88-92`). IDs stored in `timersRef.current` array.
- **Cleanup**: `clearTimers` (`App.tsx:81-86`) pops all IDs and calls
  `window.clearTimeout`. Called on `startBlock` (before new sequence),
  `stopBlock`, `finishBlock`, and component unmount (`:293-299`).
- **Closure safety**: All values read from refs (`runningRef`,
  `settingsRef`, `nLevelRef`, `intervalMsRef`, `statsRef`) inside timer
  callbacks, not from closure state.

## 3. Sequence Generation

`generateSequence` (`nback.ts:17-38`):

- Parameters: `sessionLength` (20/40/60), `nLevel` (1-4), `letterSetSize` (5/9).
- For each of `sessionLength` trials:
  - `pos = Math.floor(Math.random() * 9)` → 0-8 (9 cells).
  - `letter = pool[Math.floor(Math.random() * pool.length)]`.
  - For `i >= nLevel`: 28% chance `pos = seq[i - nLevel].pos`; independently
    28% chance `letter = seq[i - nLevel].letter`.
- Returns `TrialItem[]` of length `sessionLength`.

**Verified**: 28% independent match rate per channel (position and letter are
decided by two independent `Math.random() < 0.28` checks at `nback.ts:30-31`).
The joint probability that both channels match on the same trial is ~7.8%
(0.28 × 0.28). Earlier shorter phrasings ("28% match rate") are imprecise;
the per-channel independent rate is 28%.

## 4. N-Back Matching Rules

`evaluateTrial` (`App.tsx:125-168`):

- `prev = idx >= n ? seq[idx - n] : null` (`:132`).
- `posMatch = prev ? cur.pos === prev.pos : false` (`:133`).
- `sndMatch = prev ? cur.letter === previous.letter : false` (`:134`).
- First N trials (idx < n) can never be matches (prev is null).

## 5. Response Evaluation

| Metric | Update Rule | Location |
|---|---|---|
| Position hit | `posPressed && posMatch` → `statsRef.current.pos.hits += 1` | `App.tsx:140` |
| Position false alarm | `posPressed && !posMatch` → `statsRef.current.pos.fa += 1` | `App.tsx:143` |
| Position miss | `!posPressed && posMatch` → `statsRef.current.pos.misses += 1` | `App.tsx:147` |
| Sound hit | `sndPressed && sndMatch && audioEnabled` → `statsRef.current.snd.hits += 1` | `App.tsx:160` |
| Sound false alarm | `sndPressed && !sndMatch && audioEnabled` → `statsRef.current.snd.fa += 1` | `App.tsx:161` |
| Sound miss | `!sndPressed && sndMatch && audioEnabled` → `statsRef.current.snd.misses += 1` | `App.tsx:163` |

**Edge case**: When `audioEnabled` is false, the entire sound-channel
evaluation block is skipped (`App.tsx:158`). Sound stats remain 0/0/0,
and `calculateChannelAccuracy` returns 100 (because total=0 → returns
100). Note: `finishBlock` does NOT use that 100 for the sound channel —
it explicitly sets `sndPct = 0` when audio is off (`App.tsx:113`), so the
block-clear path sees 0, not 100. The UI shows "Muted" (not a number)
in `ProgressPanel.tsx:80`.

## 6. Accuracy Calculation

`calculateChannelAccuracy` (`nback.ts:40-43`):

```
total = hits + misses + fa
return total > 0 ? Math.round((hits / total) * 100) : 100
```

- Returns 100 when no trials evaluated for the channel (e.g., sound when
  audio disabled).
- `Math.round` → integer percentage.
- Used in `finishBlock` (`App.tsx:111-113`) and `ProgressPanel` (`:30-31`).

## 7. Block-Clear Threshold

`finishBlock` (`App.tsx:115`):

```
if (posPct >= 80 && (!audioOn || sndPct >= 80)) { ... }
```

- Position channel must always be ≥ 80%.
- Sound channel must be ≥ 80% **only when audio is enabled**. When audio is
  off, the sound condition is vacuously true.
- On clear: if `nLevel > bestClearedN`, update state and persist.

## 8. Cell Feedback

- `CellFeedback` type: `{ index: number, kind: 'hit' | 'miss' }`
  (`types/game.ts:25-28`).
- Set in `evaluateTrial` (`App.tsx:151-156`).
- Cleared after 220ms via `scheduleTimer` (`:153`).
- Only set when there is a position-channel result (hit or miss). Sound-only
  responses do not trigger cell feedback (the grid is position-only).
- `StimulusGrid.tsx:48-58`: hit → `bg-success text-on-success border-2
  border-success`; miss → `bg-error text-on-error border-2 border-error`.

## 9. Settings and Persistence

### 9.1 Settings (all verified in `nback.ts:101-125`)

| Setting | Type | Default | Validation on Load | Auto-Save |
|---|---|---|---|---|
| `audioEnabled` | boolean | `true` | `typeof === 'boolean'` | Yes, on change |
| `visualHints` | boolean | `false` | `typeof === 'boolean'` | Yes |
| `letterSetSize` | 5\|9 | `5` | `=== 9 ? 9 : 5` | Yes |
| `voiceType` | 'female'\|'male' | `'female'` | `=== 'male' ? 'male' : 'female'` | Yes |
| `sessionLength` | 20\|40\|60 | `20` | `=== 40 \|\| === 60 ? value : 20` | Yes |

Storage key: `dualNBackSettings` (`nback.ts:15`).

### 9.2 Best N

- Key: `dualNBackBestN` (`nback.ts:14`).
- Load: returns 1 when missing or invalid; validates 1-4 range.
- Save: stringified number.

### 9.3 Error Handling

- All storage functions wrapped in try/catch; errors silently ignored.
- `loadSettings` catches JSON.parse errors → returns `DEFAULT_SETTINGS`.
- No corrupted-data recovery beyond per-field merge.

## 10. Audio / Speech

`speakLetter` (`nback.ts:45-70`):

- No-op if `typeof window === 'undefined'` or no `speechSynthesis`.
- Cancels any ongoing speech first.
- `SpeechSynthesisUtterance` with `rate: 1.05`.
- Pitch: `0.78` for male, `1.18` for female.
- Voice selection: filters English voices (`lang.startsWith('en')`), falls
  back to all voices. Matches by regex: male pattern
  `/male|david|mark|daniel|alex|george|arthur|fred|james/i`, female pattern
  `/female|samantha|victoria|karen|moira|tessa|fiona|kate|susan|zira/i`.
- `window.speechSynthesis.speak(utter)`.
- Entire function wrapped in try/catch (errors silently ignored).

`cancelSpeech` (`nback.ts:72-79`): cancels speechSynthesis, try/catch.

## 11. Keyboard

`App.tsx:274-291`:

- `keydown` on `window`.
- Modifier keys (meta/ctrl/alt) are ignored — prevents browser shortcut
  conflicts.
- `'a'`/`'A'` → position press. `'l'`/`'L'` → sound press.
- `'Escape'` → closes settings (if open) else progress panel (if open).
- Listener removed on unmount.

## 12. Edge Cases

| Scenario | Behavior | Verified |
|---|---|---|
| First N trials (idx < n) | `prev` is null → `posMatch`/`sndMatch` false → cannot match | `App.tsx:132` |
| Sound button when audio disabled | Button disabled (`ActionBar.tsx:62`); `handleSoundPress` early-returns (`App.tsx:257`) | Yes |
| Double-press position | `posPressedRef.current` guard prevents second press | `App.tsx:251` |
| Double-press sound | `sndPressedRef.current` guard | `App.tsx:257` |
| Press outside running | `runningRef.current` check in both handlers | `App.tsx:251,257` |
| Settings change during running | `useEffect` auto-saves; `settingsRef` updated for next trial | `App.tsx:72-75` |
| Level change during running | `handleSelectLevel` early-returns | `App.tsx:263` |
| Speed change during running | `handleSelectSpeed` early-returns | `App.tsx:270` |
| Component unmount during running | Cleanup: `runningRef=false`, `clearTimers`, `cancelSpeech` | `App.tsx:293-299` |
| localStorage unavailable | try/catch in all 4 storage functions | `nback.ts:82,94,102,120` |
| Corrupted JSON in settings | try/catch → `DEFAULT_SETTINGS` | `nback.ts:114` |
| Invalid letterSetSize (e.g., 7) | Treated as 5 | `nback.ts:109` |
| Invalid sessionLength (e.g., 30) | Treated as 20 | `nback.ts:112` |
| Invalid voiceType | Treated as 'female' | `nback.ts:110` |
| No speechSynthesis API | `speakLetter` and `cancelSpeech` no-op | `nback.ts:46,73` |
| Accuracy with zero total | Returns 100 | `nback.ts:42` |
| Audio off → sound accuracy | `sndPct = 0` in finishBlock; threshold check uses `!audioOn || sndPct >= 80` | `App.tsx:113-115` |

## 13. Facts vs. Assumptions

| Claim | Status |
|---|---|
| Game has 4 phases (idle/running/stopped/complete) | **Fact** — `types/game.ts:7` |
| 28% match rate per channel | **Fact** — `nback.ts:30-31` |
| 80% threshold on both channels | **Fact** — `App.tsx:115` |
| Feedback cleared after 220ms | **Fact** — `App.tsx:153` |
| localStorage keys as specified | **Fact** — `nback.ts:14-15` |
| Settings auto-saved on change | **Fact** — `App.tsx:72-75` |
| Sound channel skipped when audio off | **Fact** — `App.tsx:158` |
| `design/` directory exists | **Fact** — exists at `dual-and-back-stitch/design/` with `Dual_N-Back_Game.html` (functional vanilla-JS prototype, 49,921 bytes) and `prompt.txt`. The prototype's game logic is a strict behavioural subset of the React `src/` (same 28%/45%/240ms/80% constants; omits Escape, modifier-suppression, voice regex, settings persistence). Corroborating artifact only; excluded from the functional baseline. Corrected in the audit-closure pass (was previously recorded as absent). |
| App uses StrictMode | **False** — `main.tsx` renders `<App />` without StrictMode |
| `motion` library is used | **False** — in package.json but no imports |
| `express` is used | **False** — in package.json but no imports |
| `@google/genai` is used | **False** — in package.json but no imports |
