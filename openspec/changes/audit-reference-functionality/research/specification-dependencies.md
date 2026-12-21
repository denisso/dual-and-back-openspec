# Specification Dependencies

Directed dependency graph between OpenSpec specifications. No cycles exist.
Dependencies are grouped into five tiers.

---

## Dependency graph

```
domain-model ──────────────────────────────────────────────────────────────┐
   │                                                                       │
   ├──→ sequence-generation ───────────────────────────┐                   │
   │                                                  │                   │
   ├──→ game-lifecycle ─────────────┐                 │                   │
   │        │                       │                 │                   │
   │        ├──→ trial-scheduling ──┼──→ stimulus-presentation          │
   │        │                       │        │                          │
   │        ├──→ audio-engine ──────┘        │                          │
   │        │                                │                          │
   │        └──→ game-controls ──────────────┘                          │
   │                                                                    │
   ├──→ settings-persistence ───→ settings-panel                        │
   │                                                                    │
   ├──→ response-evaluation ───→ accuracy-calculation ───→ block-clear ───→ progress-display
   │        │                    (reads ChannelStats)      (reads posPct/      (reads
   │        │                                              sndPct, bestN)      bestClearedN)
   │        └──→ game-controls (response buttons trigger
   │            handlePositionPress/handleSoundPress)
   │
   └──→ app-bootstrap (no internal deps; parallel to all)

keyboard-input ──→ game-lifecycle (running state)
                 ──→ settings-panel (settingsOpen state)
                 ──→ progress-display (progressPanelOpen state)

game-controls ──→ game-lifecycle (phase, running)
              ──→ stimulus-presentation (parallel, no direct dep)
              ──→ settings-panel (gear button opens drawer)

settings-panel ──→ settings-persistence (changes auto-save)
               ──→ domain-model (GameSettings type)

progress-display ──→ block-clear (bestClearedN)
                 ──→ accuracy-calculation (formula)
                 ──→ domain-model (BlockStats, N_LEVELS)
```

---

## Tier classification

### Tier 1 — Foundational specifications

These have no internal dependencies on other product specs. They define
types, constants, and build infrastructure that everything else assumes.

| Spec | Dependencies | Why foundational |
|---|---|---|
| `domain-model` | None | Defines all types, constants, defaults, and storage keys. Every other spec references at least one type from this spec. |
| `app-bootstrap` | None (technical) | Build and mount infrastructure. No product spec depends on it at runtime; it is a prerequisite for the app to exist. |

### Tier 2 — Engine core specifications

Depend only on Tier 1. They define the game's computational core.

| Spec | Dependencies | Reason |
|---|---|---|
| `sequence-generation` | `domain-model` | Needs `NLevel`, `SessionLength`, `LetterSetSize`, `LETTERS_5/9`, `TrialItem`. |
| `game-lifecycle` | `domain-model`, `sequence-generation` | Needs `GamePhase`, `NLevel`, etc.; calls `generateSequence` on `startBlock`. |
| `settings-persistence` | `domain-model` | Needs `GameSettings`, `DEFAULT_SETTINGS`, storage key constants. |
| `response-evaluation` | `domain-model`, `sequence-generation` | Needs `ChannelStats`, `TrialItem`, `NLevel`; reads sequence data to compute matches. |

### Tier 3 — Timing and presentation specifications

Depend on Tier 2 (lifecycle controls their activation).

| Spec | Dependencies | Reason |
|---|---|---|
| `trial-scheduling` | `domain-model`, `game-lifecycle` | Timer chain is started by `startBlock` and stopped by `stopBlock`/`finishBlock`. Needs `IntervalMs`. |
| `audio-engine` | `domain-model`, `game-lifecycle` | `speakLetter` called from `runTrial`; `cancelSpeech` called on stop/start/unmount. Needs `VoiceType`. |
| `stimulus-presentation` | `domain-model`, `game-lifecycle`, `trial-scheduling` | Grid receives `activeCell` (set by scheduler) and `phase` (lifecycle); feedback cleared after 220ms by scheduler. |
| `accuracy-calculation` | `domain-model`, `response-evaluation` | Consumes `ChannelStats` produced by response evaluation. Pure function but depends on the data shape. |

### Tier 4 — Scoring and persistence specifications

Depend on Tier 3 (accuracy feeds threshold).

| Spec | Dependencies | Reason |
|---|---|---|
| `block-clear` | `domain-model`, `accuracy-calculation`, `game-lifecycle` | Threshold check happens inside `finishBlock`; consumes `posPct`/`sndPct`; persists `bestClearedN`. |

### Tier 5 — UI and interaction specifications

Depend on lower tiers for state shape and behavioural contracts but own no
domain logic.

| Spec | Dependencies | Reason |
|---|---|---|
| `game-controls` | `domain-model`, `game-lifecycle`, `settings-panel` | Button disabled states depend on `running`/`phase`; gear button opens settings drawer; needs `NLevel`, `IntervalMs`. |
| `settings-panel` | `domain-model`, `settings-persistence` | Renders `GameSettings` fields; changes trigger auto-save. |
| `progress-display` | `domain-model`, `accuracy-calculation`, `block-clear` | Displays `BlockStats` accuracy; shows `bestClearedN` level meter. |
| `keyboard-input` | `domain-model`, `game-lifecycle`, `settings-panel`, `progress-display` | Reads `runningRef`; Escape closes settings or progress panel. |

---

## Dependency explanations

### 1. `sequence-generation` → `domain-model`

- **Why**: `generateSequence` parameters and return type are defined in
  `domain-model` (`NLevel`, `SessionLength`, `LetterSetSize`, `TrialItem`,
  `LETTERS_5/9`).
- **Concepts used**: Type constraints (1-4, 20/40/60, 5/9), letter pool
  arrays.
- **Can it be removed?**: No. The spec cannot define input/output types
  without referencing the domain model. Could be merged into `domain-model`
  but that would violate cohesion (domain model is pure definitions;
  sequence generation is an algorithm).

### 2. `game-lifecycle` → `domain-model`

- **Why**: `GamePhase` enum, `NLevel`, `IntervalMs`, `GameSettings` are all
  domain-model entities.
- **Concepts used**: Phase values, type constraints.
- **Can it be removed?**: No. Lifecycle spec must reference the phase
  type.

### 3. `game-lifecycle` → `sequence-generation`

- **Why**: `startBlock` calls `generateSequence(sessionLength, nLevel,
  letterSetSize)`. The lifecycle spec must state that a sequence is
  generated on block start.
- **Concepts used**: `generateSequence` function contract.
- **Can it be removed?**: Yes, if sequence generation is specified as an
  opaque contract ("the system SHALL generate a valid N-Back sequence")
  and the lifecycle spec does not restate the algorithm. The dependency
  becomes a reference, not a content dependency. Recommended: keep as a
  reference dependency (lifecycle spec references sequence-generation spec
  for the algorithm details).

### 4. `trial-scheduling` → `game-lifecycle`

- **Why**: The timer chain is started by `startBlock` (calls `runTrial(0)`)
  and cancelled by `stopBlock`/`finishBlock`/unmount. The scheduling spec
  must define when timing begins and ends.
- **Concepts used**: `runningRef` guard, phase transitions that trigger
  timer cleanup.
- **Can it be removed?**: Not without merging lifecycle and scheduling.
  They are separated because lifecycle owns state transitions while
  scheduling owns timing constants and the timer chain. Merging would
  create a 50+ requirement spec with two cohesive responsibilities.

### 5. `stimulus-presentation` → `trial-scheduling`

- **Why**: `activeCell` is set by `runTrial` (scheduler); feedback is
  cleared after 220ms by a scheduled timer. The presentation spec must
  state the visual contract but the timing contract belongs to scheduling.
- **Concepts used**: `activeCell` prop, 220ms feedback duration.
- **Can it be removed?**: The 220ms duration is already in `domain-model`
  req 8. The presentation spec can reference `domain-model` req 8 and
  `trial-scheduling` for when the timer is set. Keep as a weak reference
  dependency.

### 6. `audio-engine` → `game-lifecycle`

- **Why**: `cancelSpeech` is called on `stopBlock`, `startBlock` (before
  new sequence), and unmount. The audio spec must define the cancel
  contract but the lifecycle spec defines when it is triggered.
- **Concepts used**: Cancel-on-stop/start/unmount.
- **Can it be removed?**: Same pattern as scheduling — the lifecycle spec
  references the audio-engine spec for the cancel behaviour. Keep as a
  reference dependency.

### 7. `response-evaluation` → `sequence-generation`

- **Why**: `evaluateTrial` reads `sequenceRef.current[idx]` and
  `sequenceRef.current[idx - nLevel]` to compute `posMatch`/`sndMatch`.
  The evaluation spec must define the data shape it reads.
- **Concepts used**: `TrialItem.pos`, `TrialItem.letter`, N-back index
  arithmetic.
- **Can it be removed?**: The sequence data shape is defined in
  `domain-model` (`TrialItem`). The evaluation spec can reference
  `domain-model` for the type and `sequence-generation` for the guarantee
  that `seq[idx - nLevel]` exists when `idx >= nLevel`. Keep as a
  reference dependency.

### 8. `accuracy-calculation` → `response-evaluation`

- **Why**: `calculateChannelAccuracy` consumes `ChannelStats` produced by
  `evaluateTrial`. The accuracy spec must define the input shape.
- **Concepts used**: `ChannelStats` type (also in `domain-model`).
- **Can it be removed?**: The `ChannelStats` type is in `domain-model`.
  The dependency is on the data, not the evaluation logic. Can be reduced
  to `domain-model` only if accuracy spec does not discuss when stats are
  populated. Recommended: keep as a documentation dependency ("accuracy is
  calculated from ChannelStats populated by response evaluation").

### 9. `block-clear` → `accuracy-calculation`

- **Why**: `finishBlock` calls `calculateChannelAccuracy` for both
  channels, then compares against 80%. The block-clear spec must state the
  formula source.
- **Concepts used**: `posPct`, `sndPct`, the 100-return for div-by-zero.
- **Can it be removed?**: No. The threshold check depends on the accuracy
  values. The accuracy spec owns the formula; block-clear owns the
  threshold.

### 10. `progress-display` → `block-clear`

- **Why**: ProgressPanel shows `bestClearedN` which is updated by
  `finishBlock` in block-clear.
- **Concepts used**: `bestClearedN` value, level meter.
- **Can it be removed?**: The `bestClearedN` state shape is in
  `domain-model`. The progress spec can reference `domain-model` for the
  type and `block-clear` for when the value changes. Keep as a reference
  dependency.

### 11. `game-controls` → `game-lifecycle`

- **Why**: Button disabled states depend on `running` and `phase`. The
  Start/Stop/Next label switching depends on `phase === 'complete'`.
- **Concepts used**: `running` boolean, `GamePhase` values.
- **Can it be removed?**: No. The controls spec must state when buttons
  are disabled, which is a lifecycle behaviour.

### 12. `keyboard-input` → `game-lifecycle`, `settings-panel`,
     `progress-display`

- **Why**: A/L keys are gated by `runningRef` (lifecycle). Escape closes
  settings or progress panel (panel state).
- **Concepts used**: `runningRef`, `settingsOpen`, `progressPanelOpen`.
- **Can it be removed?**: The panel-open state shapes are in
  `domain-model` (the state variables). The keyboard spec can reference
  `domain-model` for the state and the respective panel specs for the
  close behaviour. Keep as reference dependencies.

### 13. `settings-panel` → `settings-persistence`

- **Why**: Every settings change triggers auto-save. The panel spec must
  state that changes persist, but the persistence mechanics belong to
  `settings-persistence`.
- **Concepts used**: Auto-save trigger.
- **Can it be removed?**: Yes, if the panel spec says "changes are
  persisted" without detailing the mechanism. The persistence spec owns
  the how. Reference dependency.

### 14. `app-bootstrap` — no dependencies

- **Why**: Technical foundation. Build config is not referenced by any
  product spec.
- **Can it be removed?**: N/A.

---

## Cycle check

The graph is a directed acyclic graph (DAG). Verification:

- Tier 1 has no incoming edges from lower tiers.
- Tier 2 depends only on Tier 1.
- Tier 3 depends on Tier 1 and Tier 2.
- Tier 4 depends on Tier 1 and Tier 3.
- Tier 5 depends on Tiers 1-4.
- No backward edges exist (no Tier 3 → Tier 2, etc.).
- `app-bootstrap` is isolated (no edges in either direction).
- `keyboard-input` has reference-only dependencies on panel specs; these
  are documentation references, not content dependencies, and do not
  create cycles because the panel specs do not depend on keyboard-input.

**Result**: Zero cycles.

---

## Dependency strength classification

| Strength | Meaning | Count in this graph |
|---|---|---|
| **Content** | Dependent spec must include requirements that reference the dependency's defined concepts or contracts. | 8 |
| **Reference** | Dependent spec mentions the dependency's behaviour but does not restate it ("see spec X for details"). | 6 |
| **Data-shape only** | Dependency is on a type defined in `domain-model`; no behavioural dependency. | 5 (all Tier 2+ specs → `domain-model`) |

Content dependencies cannot be removed without merging specs. Reference
dependencies can be reduced to a single sentence.