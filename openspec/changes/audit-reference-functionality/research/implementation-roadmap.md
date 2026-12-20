# Implementation Roadmap

Proposed capabilities and implementation order, derived from the corrected
audit of the reference application at `../app/src/`.

## 1. Capability Proposals

Each capability should become a `specs/<capability-path>/spec.md` in a future
change. The existing `domain-model` spec covers the data layer; everything
else below is new.

| # | Capability | Path | Description | Depends on | Reference Source |
|---|---|---|---|---|---|
| 1 | `game-core` | `game-core` | State machine (idle/running/stopped/complete), trial scheduler, timer lifecycle, closure-safe refs | domain-model | `App.tsx:35-369` |
| 2 | `sequence-generation` | `sequence-generation` | N-back sequence generation with 28% independent match rate per channel | domain-model | `nback.ts:17-38` |
| 3 | `stimulus-presentation` | `stimulus-presentation` | 3×3 grid cell lighting, phase hint text, visual-hints ring | game-core | `StimulusGrid.tsx`, `App.tsx:186-195` |
| 4 | `response-evaluation` | `response-evaluation` | Hit/miss/false-alarm classification per channel, accuracy formula, div-by-zero edge case | sequence-generation | `App.tsx:125-168`, `nback.ts:40-43` |
| 5 | `block-clear` | `block-clear` | 80% threshold on both channels (sound conditional on audio), bestN update | response-evaluation | `App.tsx:94-123`, `:115` |
| 6 | `settings-persist` | `settings-persist` | localStorage save/load, per-field merge validation, auto-save on change | domain-model | `nback.ts:101-125`, `App.tsx:72-75` |
| 7 | `stats-history` | `stats-history` | Per-session accuracy display, totals, level meter, bestN display | block-clear | `ProgressPanel.tsx` |
| 8 | `ui-components` | `ui-components` | Header, ActionBar, SettingsDrawer (presentational) | game-core | `components/*.tsx` |
| 9 | `keyboard-input` | `keyboard-input` | A/L/Escape keys, modifier-key suppression | stimulus-presentation | `App.tsx:274-291` |
| 10 | `audio-engine` | `audio-engine` | Web Speech API letter speak, voice selection, cancel, audio-enabled gating | stimulus-presentation | `nback.ts:45-79`, `App.tsx:158,188` |
| 11 | `app-bootstrap` | `app-bootstrap` | Vite config, Tailwind plugin, asset copy, `@` alias, HMR gate, index.html fonts | (none) | `vite.config.ts`, `index.html`, `main.tsx` |

## 2. Dependency-Ordered Implementation Phases

### Phase 0: Foundation (no internal deps)

1. **domain-model** (already specified) — verified complete. No changes needed.
2. **app-bootstrap** — Vite + Tailwind + asset copy + fonts. Needed before any
   UI renders.

### Phase 1: Core Game Loop

3. **game-core** — state machine, trial scheduler, timer management.
4. **sequence-generation** — `generateSequence` with 28% match rate.

### Phase 2: Presentation

5. **stimulus-presentation** — grid, hint text, visual-hints ring.
6. **audio-engine** — speech synthesis, voice selection, cancel.

### Phase 3: Interaction

7. **keyboard-input** — A/L/Escape, modifier suppression.
8. **response-evaluation** — hit/miss/fa classification, accuracy formula.

### Phase 4: Scoring and Persistence

9. **block-clear** — 80% threshold, bestN update.
10. **settings-persist** — localStorage, merge validation, auto-save.

### Phase 5: UI Shell

11. **ui-components** — Header, ActionBar, SettingsDrawer (all presentational).
12. **stats-history** — ProgressPanel, level meter.

### Phase 6: Post-MVP (out of scope per plan.md)

- Animations (motion library is present but unused).
- Server-side integration (express is present but unused).
- Gemini AI features (@google/genai is present but unused).
- Data export.
- N>4.

## 3. Dependency Graph

```
domain-model ──┬──> settings-persist ──> game-core ──> stimulus-presentation
               │                              │              │
               │                              │              ├──> audio-engine
               │                              │              └──> keyboard-input
               │                              │
               │                              └──> sequence-generation
               │                                     │
               │                                     └──> response-evaluation
               │                                            │
               │                                            └──> block-clear
               │                                                  │
               │                                                  └──> stats-history
               │
               └──> app-bootstrap (parallel, no deps on game logic)

game-core ──> ui-components (presentational, depends on state shape)
```

## 4. Specs to Create

12 new capability specs (see table in §1). The existing `domain-model` spec
needs no changes — all 10 requirements verified.

New specs should cover:
- `GamePhase` values and transitions.
- Trial scheduling timing (45% active, eval at interval-240ms, 240ms gap).
- Timer cleanup requirements.
- Closure-safe ref pattern (or specify behavior, not implementation).
- Sequence generation: 28% match rate, independent per channel, 0-8 positions.
- Response evaluation: hit/miss/fa definitions per channel.
- Accuracy formula with div-by-zero → 100.
- Block-clear: 80% both channels, sound conditional on audioEnabled.
- Settings: per-field validation rules (9-or-5, male-or-female, 40/60-or-20).
- localStorage: exact keys, try/catch, corrupted-JSON fallback.
- Speech: Web Speech API, voice selection regex, pitch values, cancel behavior.
- Keyboard: A/L/Escape, modifier suppression.
- UI: component inventory, aria attributes, responsive breakpoints.
- Unused deps: `motion`, `express`, `@google/genai`, `dotenv` declared but not
  imported — decide whether to keep or remove.

## 5. Verified Out-of-Scope (per README and plan.md)

- Audio beyond Web Speech API letter cues.
- N>4 difficulty.
- Animations (motion is a dependency but unused).
- Server-side features (express is a dependency but no server code).
- Gemini AI features (@google/genai is a dependency but no imports).
- Data export.
