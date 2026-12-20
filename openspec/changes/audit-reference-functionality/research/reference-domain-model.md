# Reference Domain Model

Comparison between the existing `domain-model` OpenSpec specification and the
actual reference implementation at `../app/src/`.

## 1. Domain Entities Found in Source

### 1.1 Types (`../app/src/types/game.ts`)

| Entity | Definition | Verified |
|---|---|---|
| `NLevel` | `1 \| 2 \| 3 \| 4` | Yes — `game.ts:1` |
| `IntervalMs` | `2500 \| 2000 \| 1500` | Yes — `game.ts:2` |
| `SessionLength` | `20 \| 40 \| 60` | Yes — `game.ts:3` |
| `LetterSetSize` | `5 \| 9` | Yes — `game.ts:4` |
| `VoiceType` | `'female' \| 'male'` | Yes — `game.ts:5` |
| `GamePhase` | `'idle' \| 'running' \| 'stopped' \| 'complete'` | Yes — `game.ts:7` |
| `TrialItem` | `{ pos: number; letter: string }` | Yes — `game.ts:9-12` |
| `ChannelStats` | `{ hits: number; misses: number; fa: number }` | Yes — `game.ts:14-18` |
| `BlockStats` | `{ pos: ChannelStats; snd: ChannelStats }` | Yes — `game.ts:20-23` |
| `CellFeedback` | `{ index: number; kind: 'hit' \| 'miss' }` | Yes — `game.ts:25-28` |
| `GameSettings` | `{ audioEnabled, visualHints, letterSetSize, voiceType, sessionLength }` | Yes — `game.ts:30-36` |

### 1.2 Constants (`../app/src/types/game.ts:38-51`)

| Constant | Value | Verified |
|---|---|---|
| `N_LEVELS` | `[1, 2, 3, 4]` | Yes |
| `SPEED_OPTIONS` | `[2500, 2000, 1500]` | Yes |
| `SESSION_LENGTH_OPTIONS` | `[20, 40, 60]` | Yes |
| `LETTERS_5` | `['A','B','C','G','K']` | Yes |
| `LETTERS_9` | `['A','B','C','G','K','L','M','R','T']` | Yes |
| `DEFAULT_SETTINGS` | `{ audioEnabled: true, visualHints: false, letterSetSize: 5, voiceType: 'female', sessionLength: 20 }` | Yes |

### 1.3 Storage Keys (`../app/src/utils/nback.ts`)

| Key | Value | Verified |
|---|---|---|
| `BEST_N_STORAGE_KEY` | `'dualNBackBestN'` | Yes — `nback.ts:14` |
| `SETTINGS_STORAGE_KEY` | `'dualNBackSettings'` | Yes — `nback.ts:15` |

## 2. Spec vs. Source Comparison

### 2.1 Requirements Fully Verified

| Spec Req | Requirement Text | Source Evidence | Status |
|---|---|---|---|
| 1 | GameSettings defaults | `types/game.ts:45-51` `DEFAULT_SETTINGS` | **Verified** — all 5 fields match |
| 2 | NLevel default 2 | `App.tsx:36` `useState<NLevel>(2)` | **Verified** |
| 3 | IntervalMs default 2000 | `App.tsx:37` `useState<IntervalMs>(2000)` | **Verified** |
| 4 | bestClearedN default 1 | `nback.ts:81-91` returns 1 when no stored value | **Verified** |
| 5 | LETTERS_5 / LETTERS_9 pools | `types/game.ts:42-43` | **Verified** — exact arrays match |
| 6 | Partial settings merge | `nback.ts:101-117` per-field merge | **Verified** — boolean check, letterSetSize 9-or-5, voiceType male-or-female, sessionLength 40/60-or-20 |
| 7 | CellFeedback type | `types/game.ts:25-28` | **Verified** — `{index: number, kind: 'hit'|'miss'}` |
| 8 | Feedback duration 220ms | `App.tsx:153` `scheduleTimer(..., 220)` | **Verified** |
| 9 | 80% threshold both channels | `App.tsx:115` `posPct >= 80 && (!audioOn || sndPct >= 80)` | **Verified** |
| 10 | localStorage keys | `nback.ts:14-15` | **Verified** — exact string match |

All 10 domain-model requirements are **verified** against the reference source.

### 2.2 Entities in Source but NOT in Spec

| Entity | Location | Notes |
|---|---|---|
| `GamePhase` | `types/game.ts:7` | Not in spec. Values: idle/running/stopped/complete. |
| `TrialItem` | `types/game.ts:9-12` | Not in spec. `{pos: number, letter: string}`. |
| `ChannelStats` | `types/game.ts:14-18` | Not in spec. `{hits, misses, fa}`. |
| `BlockStats` | `types/game.ts:20-23` | Not in spec. `{pos: ChannelStats, snd: ChannelStats}`. |
| `N_LEVELS` | `types/game.ts:38` | Not in spec (only NLevel type, not the array). |
| `SPEED_OPTIONS` | `types/game.ts:39` | Not in spec. |
| `SESSION_LENGTH_OPTIONS` | `types/game.ts:40` | Not in spec. |
| `BEST_N_STORAGE_KEY` | `nback.ts:14` | Not in spec (only the key string in req 10). |
| `SETTINGS_STORAGE_KEY` | `nback.ts:15` | Not in spec. |
| `calculateChannelAccuracy` | `nback.ts:40-43` | Not in spec. Formula present in req 9 text but the function is not specified. |
| `speakLetter` | `nback.ts:45-70` | Not in spec. |
| `cancelSpeech` | `nback.ts:72-79` | Not in spec. |
| `generateSequence` | `nback.ts:17-38` | Not in spec. Match rate (28%) not specified. |
| `loadBestClearedN` / `saveBestClearedN` | `nback.ts:81-99` | Not in spec. |
| `loadSettings` / `saveSettings` | `nback.ts:101-125` | Not in spec. |

### 2.3 Spec Requirements with Implementation Nuances

| Req | Spec Text | Implementation Detail | Discrepancy |
|---|---|---|---|
| 4 | "bestClearedN default 1" | `loadBestClearedN` returns 1 when no value stored, and validates 1-4 range | Spec doesn't mention the 1-4 validation |
| 6 | "merge partially valid parsed JSON with defaults on a per-field basis" | Per-field merge implemented; `letterSetSize: parsed === 9 ? 9 : 5` (only 9 passes, everything else → 5) | Spec doesn't define the exact validation rules; implementation is stricter than "keep valid fields" |
| 9 | "80% or higher accuracy on both channels" | Position always checked; sound only when `audioEnabled`. When audio off, sound condition vacuously true | Spec doesn't mention the audio-enabled conditional |
| 9 | Formula: `hits/(hits+misses+fa)` | `Math.round((hits/total)*100)` — returns 100 when total=0 | Spec doesn't address div-by-zero; implementation returns 100 |

### 2.4 No Conflicts Found

No requirement in the domain-model spec contradicts the source. All 10
requirements are satisfied. The spec is a subset of the implementation.

## 3. README vs. Source Discrepancies

| README Claim | Source Reality | Status |
|---|---|---|
| "Configurable N-level 1-back through 4-back" | `NLevel = 1\|2\|3\|4` | **Match** |
| "Adjustable stimulus pacing 2.5s, 2.0s, 1.5s" | `IntervalMs = 2500\|2000\|1500` | **Match** |
| "Spoken audio cues via Web Speech API" | `speakLetter` uses `speechSynthesis` | **Match** |
| "Visual hints — optional on-screen cues" | `visualHints` toggle, `StimulusGrid.tsx:54` | **Match** |
| "Two letter sets 5/9" | `LETTERS_5`, `LETTERS_9` | **Match** |
| "Flexible session length 20/40/60" | `SessionLength = 20\|40\|60` | **Match** |
| "Block cleared when both channels ≥ 80%" | `App.tsx:115` | **Match** |
| "Persistent best level in localStorage" | `dualNBackBestN` key | **Match** |
| "Keyboard: A position, L sound, Escape close" | `App.tsx:277-283` | **Match** |
| "Responsive layout" | `index.css` has `@media (max-width: 1024px)`; components use `sm:` prefixes | **Match** (Tailwind responsive) |
| "28% match rate" | `nback.ts:30-31` `Math.random() < 0.28` | **Match** |
| "Accuracy = hits/(hits+misses+fa) × 100" | `nback.ts:42` | **Match** |
| Design directory exists | `../app/design/` absent | **Mismatch** — README documents it, repo lacks it |
| Tech stack lists Tailwind 4, lucide-react, motion, express | All in `package.json`; only `motion`, `express`, `@google/genai`, `dotenv` have zero imports | **Partial** — deps present but 4 unused |

## 4. Domain Relationships (verified)

- `GameSettings` → persisted via `dualNBackSettings` (save/load in `nback.ts`).
- `bestClearedN` → persisted via `dualNBackBestN`.
- `generateSequence` produces `TrialItem[]` using `NLevel` and `LetterSetSize`.
- `evaluateTrial` reads `TrialItem.pos` and `TrialItem.letter`, compares with
  N-back trial, updates `ChannelStats`.
- `calculateChannelAccuracy` reads `ChannelStats`, returns percentage.
- `finishBlock` uses `calculateChannelAccuracy` on both `BlockStats.pos` and
  `BlockStats.snd`, compares against 80%.
- `CellFeedback.index` references `TrialItem.pos` (0-8, maps to grid cell).
- `speakLetter` uses `GameSettings.voiceType` for pitch selection.
