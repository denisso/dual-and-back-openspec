# Specification Coverage

Mapping between discovered reference functionality and existing OpenSpec
specifications. Identifies missing, incomplete, conflicting, and verified
requirements.

## 1. Existing Spec Inventory

The target OpenSpec workspace has one active spec:

| Spec ID | Path | Requirements | Scope |
|---|---|---|---|
| `domain-model` | `openspec/specs/domain-model/spec.md` | 10 | Data model: defaults, types, persistence keys, partial merge, CellFeedback, 220ms feedback, 80% threshold, localStorage keys |

No other specs exist.

## 2. Coverage Matrix

### 2.1 Project Structure & Bootstrap

| Behavior | Spec Coverage | Status |
|---|---|---|
| Vite + React + Tailwind build config | No spec | **Missing** |
| `main.tsx` mounts `App` (no StrictMode) | No spec | **Missing** |
| `index.html` loads Google Fonts, `#root` div | No spec | **Missing** |
| `@` alias → project root | No spec | **Missing** |
| `copy-unbundled-src-assets` Vite plugin | No spec | **Missing** |
| HMR gated by `DISABLE_HMR` env | No spec | **Missing** |

### 2.2 Domain Model

| Behavior | Spec Req | Status |
|---|---|---|
| GameSettings defaults (audioEnabled, visualHints, letterSetSize, voiceType, sessionLength) | Req 1 | **Verified** |
| NLevel default 2 | Req 2 | **Verified** |
| IntervalMs default 2000 | Req 3 | **Verified** |
| bestClearedN default 1 | Req 4 | **Verified** |
| LETTERS_5 / LETTERS_9 pools | Req 5 | **Verified** |
| Partial JSON merge | Req 6 | **Verified** (implementation stricter than spec text) |
| CellFeedback type `{index, kind: hit\|miss}` | Req 7 | **Verified** |
| Feedback cleared after 220ms | Req 8 | **Verified** |
| 80% threshold on both channels | Req 9 | **Verified** (audio-conditional nuance not in spec) |
| localStorage keys `dualNBackSettings` / `dualNBackBestN` | Req 10 | **Verified** |

### 2.3 Game Mechanics

| Behavior | Spec Coverage | Status |
|---|---|---|
| Sequence generation (`generateSequence`) | No spec | **Missing** — 28% match rate not specified |
| N-back matching rules (compare current vs. N-back trial) | No spec | **Missing** |
| Position + sound as independent channels | No spec | **Missing** |
| Response evaluation (hit/miss/fa per channel) | Implied in req 9 formula | **Incomplete** — formula present but evaluation logic not specified |
| Accuracy formula `hits/(hits+misses+fa)*100` | Req 9 (text only) | **Incomplete** — no requirement defines the function or div-by-zero behavior |
| First-N trials cannot match | No spec | **Missing** |
| Sound channel skipped when audio disabled | No spec | **Missing** |

### 2.4 Game Lifecycle

| Behavior | Spec Coverage | Status |
|---|---|---|
| 4 game phases (idle/running/stopped/complete) | No spec | **Missing** — `GamePhase` type not in spec |
| Phase transitions (start/stop/finish) | No spec | **Missing** |
| Trial scheduling (45% active, eval at interval-240ms, 240ms gap) | No spec | **Missing** |
| Timer cleanup (clearTimers on stop/finish/unmount) | No spec | **Missing** |
| Closure-safe refs for timer callbacks | No spec | **Missing** |
| Speech cancel on stop/start/unmount | No spec | **Missing** |
| Restart behavior (startBlock resets all state) | No spec | **Missing** |

### 2.5 UI and Interactions

| Behavior | Spec Coverage | Status |
|---|---|---|
| 5 presentational components (Header, StimulusGrid, ActionBar, ProgressPanel, SettingsDrawer) | No spec | **Missing** |
| Level selector (1-4 buttons, disabled when running) | No spec | **Missing** |
| Speed selector (2.5s/2.0s/1.5s, disabled when running) | No spec | **Missing** |
| Trial counter display | No spec | **Missing** |
| 3×3 stimulus grid with cell lighting | No spec | **Missing** |
| Cell feedback (green hit, red miss, 220ms) | Req 7-8 (type + duration only) | **Incomplete** — visual representation not specified |
| Visual hints ring | No spec | **Missing** |
| Phase hint text (idle/running/stopped/complete) | No spec | **Missing** |
| Position/Sound response buttons with pressed state | No spec | **Missing** |
| Start/Stop/Next button label switching | No spec | **Missing** |
| Progress panel (per-channel accuracy, totals, level meter) | No spec | **Missing** |
| Settings drawer (audio, hints, letter set, voice, session length) | No spec | **Missing** |
| Keyboard: A position, L sound, Escape close panels | No spec | **Missing** |
| Modifier keys ignored (meta/ctrl/alt) | No spec | **Missing** |
| Responsive layout (Tailwind `sm:`, `md:`, 1024px breakpoint) | No spec | **Missing** |
| Accessibility: aria-pressed, role=grid, aria-modal, focus-visible | No spec | **Missing** |

### 2.6 Settings and Persistence

| Behavior | Spec Coverage | Status |
|---|---|---|
| Settings inventory (5 fields) | Req 1 (defaults only) | **Incomplete** — no constraints/validation rules |
| Per-field merge validation rules | Req 6 (concept only) | **Incomplete** — exact rules (9-or-5, male-or-female, 40/60-or-20) not in spec |
| Auto-save on every settings change | No spec | **Missing** |
| Settings applied on next block (not mid-block) | No spec | **Missing** |
| bestClearedN persistence and 1-4 validation | Req 4 (default only) | **Incomplete** — range validation not specified |
| Error handling: try/catch on all storage | No spec | **Missing** |
| Corrupted JSON → DEFAULT_SETTINGS | Req 6 (implied) | **Incomplete** — no explicit error path requirement |

### 2.7 Audio / Speech

| Behavior | Spec Coverage | Status |
|---|---|---|
| Web Speech API for letter cues | No spec | **Missing** |
| Voice selection (female/male pitch, regex matching) | No spec | **Missing** |
| Speech cancel on stop/start/unmount | No spec | **Missing** |
| Audio-enabled toggle skips sound channel | No spec | **Missing** |
| No speechSynthesis → no-op | No spec | **Missing** |

### 2.8 Edge Cases

| Behavior | Spec Coverage | Status |
|---|---|---|
| Division by zero → accuracy returns 100 | Not addressed | **Missing** |
| Sound channel 0% when audio off (not evaluated) | Not addressed | **Missing** |
| Double-press prevention (ref guards) | No spec | **Missing** |
| Press outside running → ignored | No spec | **Missing** |
| Level/speed change during running → ignored | No spec | **Missing** |
| localStorage unavailable → silent fallback | No spec | **Missing** |
| Invalid settings values → default fallback | Req 6 (partial) | **Incomplete** |
| Unmount during running → cleanup | No spec | **Missing** |

## 3. Summary Statistics

| Category | Missing | Incomplete | Verified | Conflicting |
|---|---|---|---|---|
| Project Structure | 6 | 0 | 0 | 0 |
| Domain Model | 0 | 0 | 10 | 0 |
| Game Mechanics | 6 | 2 | 0 | 0 |
| Game Lifecycle | 7 | 0 | 0 | 0 |
| UI & Interactions | 16 | 1 | 0 | 0 |
| Settings & Persistence | 3 | 4 | 0 | 0 |
| Audio / Speech | 5 | 0 | 0 | 0 |
| Edge Cases | 7 | 1 | 0 | 0 |
| **Total** | **50** | **8** | **10** | **0** |

**Verified**: 10 domain-model requirements, all confirmed against reference source.

**Incomplete**: 8 requirements where the spec covers the concept but not the
full implementation detail (e.g., accuracy formula without div-by-zero,
settings merge without exact validation rules).

**Missing**: 50 behaviors with no spec coverage at all — the entire game
lifecycle, UI, audio, and edge-case domains are unspecified.

**Conflicting**: 0. No requirement contradicts the source.

### README Discrepancy (resolved in closure pass)

| Item | README | Source | Status |
|---|---|---|---|
| `design/` directory | Documented in README §Project Structure | Exists at `dual-and-back-stitch/design/Dual_N-Back_Game.html` + `prompt.txt` | **Resolved** — the earlier "Absent from repo" claim was wrong (audit issue A-01). The HTML is a functional vanilla-JS prototype whose game logic is a strict behavioural subset of the React `src/`; it is a corroborating artifact, excluded from the functional baseline. See `audit-closure-report.md` §2. |

## 4. Traceability

Each domain-model requirement traces to:
- Spec: `openspec/specs/domain-model/spec.md`
- Reference: `../app/src/types/game.ts` and `../app/src/utils/nback.ts`
- Verified by reading both files.

All 10 requirements have **confirmed source evidence**. No requirement is
unverified or assumed.

Game mechanics, lifecycle, UI, audio, and edge-case behaviors trace to:
- `../app/src/App.tsx` (primary logic)
- `../app/src/components/*.tsx` (UI)
- `../app/src/utils/nback.ts` (algorithms)
- `../app/src/types/game.ts` (types)

These have zero spec coverage and would need new capability specs.
