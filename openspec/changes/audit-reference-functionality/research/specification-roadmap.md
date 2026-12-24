# Specification Roadmap

Creation order for all OpenSpec specifications. The order respects the
dependency graph: no specification is scheduled before its dependencies.
UI specifications do not redefine domain logic. Implementation does not
begin until all specifications are complete and mutually consistent.

---

## Phase 0 — Foundation (existing + technical)

**Specifications**:
1. `domain-model` — already exists. No changes needed for the 10 verified
   requirements. A future change may extend it with the 13 missing source
   entities that are truly foundational (GamePhase, TrialItem, ChannelStats,
   BlockStats, N_LEVELS, SPEED_OPTIONS, SESSION_LENGTH_OPTIONS, storage key
   constants). The 8 runtime functions (generateSequence, calculateChannelAccuracy,
   speakLetter, cancelSpeech, load/save functions) belong to their owning
   capability specs and should NOT be added here.
2. `app-bootstrap` — technical spec for Vite + Tailwind + asset copy +
   fonts + HMR gate. **Created** by the `add-app-bootstrap` change (8
   requirements across the 8 catalog areas; sources verified).

**Reason for order**: Every other specification references types or
constants from `domain-model`. `app-bootstrap` has no dependencies and can
be written in parallel, but it is technical and does not block product
specs.

**Prerequisites**: None.

**Completion criteria**:
- `domain-model`: All 10 existing requirements remain verified; the 13
  missing entities are explicitly assigned to their owning specs (documented
  in the capability-specification matrix); no orphaned entities remain.
- `app-bootstrap`: All 8 catalog areas specified (build toolchain, asset
  copy, path alias, HMR, HTML entry point, React mounting, TypeScript
  configuration, development server); every requirement traces to a
  verified reference source (`vite.config.ts`, `index.html`, `src/main.tsx`,
  `package.json`, `tsconfig.json`). Change `add-app-bootstrap` created;
  spec lives at `openspec/specs/app-bootstrap/spec.md`.

---

## Phase 1 — Engine core

**Specifications**:
3. `sequence-generation`
4. `game-lifecycle`
5. `settings-persistence`
6. `response-evaluation`

**Reason for order**: These four specs depend only on `domain-model` (Tier
2). They define the computational core: what sequence is generated, how the
game state machine transitions, how settings are persisted, and how
responses are classified. Writing them together ensures the data contracts
(TrialItem flow from generation → evaluation; GamePhase transitions
triggering persistence) are consistent before any timing or presentation
spec is written.

**Prerequisites**: Phase 0 complete (`domain-model` available for type
references).

**Completion criteria**:
- `sequence-generation`: 28% independent match rate specified; first-N
  cannot-match specified; input constraints stated; traces to
  `nback.ts:17-38`.
- `game-lifecycle`: All 6 phase values and all legal transitions specified;
  illegal transitions explicitly excluded; start/stop/finish orchestration
  enumerated; closure-safe ref pattern specified; traces to `App.tsx`.
- `settings-persistence`: All 5 per-field validation rules with exact
  pass/fail values; auto-save trigger; corrupted JSON path; try/catch on
  storage; applied-on-next-block; traces to `nback.ts:101-125`.
- `response-evaluation`: All 6 stat-update rules (3 pos + 3 snd) with exact
  conditions; first-N-cannot-match; audio-enabled gating; double-press
  prevention; out-of-range guard; traces to `App.tsx:125-168`.

---

## Phase 2 — Timing, audio, and presentation

**Specifications**:
7. `trial-scheduling`
8. `audio-engine`
9. `stimulus-presentation`
10. `accuracy-calculation`

**Reason for order**: These depend on Phase 1 specs. `trial-scheduling`
needs `game-lifecycle` (timer chain started/stopped by lifecycle).
`audio-engine` needs `game-lifecycle` (cancel on stop/start/unmount).
`stimulus-presentation` needs `game-lifecycle` (phase) and `trial-scheduling`
(activeCell, 220ms feedback timer). `accuracy-calculation` needs
`response-evaluation` (ChannelStats input).

Writing them after Phase 1 ensures the contracts they consume (when does
a trial start, when is speech cancelled, when is feedback shown, what stats
are produced) are already defined.

**Prerequisites**: Phase 1 complete.

**Completion criteria**:
- `trial-scheduling`: 45% active, eval at interval-240, 240ms gap specified
  with exact values; timer cleanup on all 4 exit paths; closure-safe ref
  reads specified; interval constraints (2500/2000/1500); traces to
  `App.tsx:81-206`.
- `audio-engine`: Web Speech API usage; rate 1.05; pitch 0.78/1.18; voice
  regex patterns verbatim; English-voice-first filter; cancel on stop/
  start/unmount; no-op when API unavailable; try/catch; traces to
  `nback.ts:45-79`.
- `stimulus-presentation`: All 5 visual states specified with exact
  conditions; aria attributes enumerated; 220ms feedback duration; phase
  hint text verbatim; sound-only no-feedback rule; traces to
  `StimulusGrid.tsx`.
- `accuracy-calculation`: Formula exact (Math.round); div-by-zero → 100;
  audio-off caller override (sndPct=0); integer percentage return; traces
  to `nback.ts:40-43`.

---

## Phase 3 — Scoring and persistence trigger

**Specifications**:
11. `block-clear`

**Reason for order**: `block-clear` depends on `accuracy-calculation`
(posPct/sndPct) and `game-lifecycle` (finishBlock context). It must come
after Phase 2.

**Prerequisites**: Phase 2 complete (accuracy-calculation available).

**Completion criteria**:
- Threshold formula exact (`posPct >= 80 && (!audioOn || sndPct >= 80)`);
  audio-conditional sound check specified; bestN update only when strictly
  greater; 1-4 validation on load; storage key and try/catch specified;
  traces to `App.tsx:115-120` and `nback.ts:81-99`.

---

## Phase 4 — UI and interaction

**Specifications**:
12. `game-controls`
13. `settings-panel`
14. `progress-display`
15. `keyboard-input`

**Reason for order**: UI specs depend on lower tiers for state shape and
behavioural contracts but own no domain logic. They are written last so
they can reference already-defined domain contracts without redefining
them. `keyboard-input` is written alongside (not after) the panel specs
because it references their open/close state but does not depend on their
full content.

**Prerequisites**: Phase 3 complete (all domain and engine specs available
for reference).

**Completion criteria**:
- `game-controls`: All 5 control groups specified; disabled-when-running
  behaviour; aria attributes enumerated; label switching logic; traces to
  `Header.tsx`, `ActionBar.tsx`, `App.tsx`.
- `settings-panel`: All 5 setting controls with exact options; aria
  attributes; close interactions (backdrop, X, Escape); footer text
  verbatim; traces to `SettingsDrawer.tsx`.
- `progress-display`: All display fields; "Muted" when audio off; next-
  block and close actions; aria label; traces to `ProgressPanel.tsx`.
- `keyboard-input`: A/L/Escape mappings; modifier suppression; listener
  lifecycle; Escape priority (settings first, then progress); traces to
  `App.tsx:274-291`.

---

## Phase 5 — Cross-spec consistency audit (no new specs)

**Activity**: After all 15 specs are drafted, perform a consistency pass:

1. Verify no requirement is duplicated across specs (each behaviour has
   exactly one owner).
2. Verify no spec contradicts another (e.g., `stimulus-presentation` does
   not redefine the 220ms duration differently from `domain-model` req 8).
3. Verify all reference-source line numbers are still accurate.
4. Verify the dependency graph has no cycles (re-run the tier check).
5. Verify the capability-specification matrix has no empty cells.

**Prerequisites**: Phases 0-4 complete.

**Completion criteria**:
- Zero duplicate requirements across all specs.
- Zero contradictions (checked by comparing every numeric constant and
  every state transition across specs).
- Every spec's "Completeness criteria" section is satisfied.
- The 10 verification checks from `specification-definition-of-complete.md`
  pass for every spec.

---

## Summary table

| Phase | Specs | Count | Prerequisite phase | Key dependency enforced |
|---|---|---|---|---|
| 0 | `domain-model`, `app-bootstrap` | 2 | None | Foundation types and build exist first |
| 1 | `sequence-generation`, `game-lifecycle`, `settings-persistence`, `response-evaluation` | 4 | Phase 0 | Engine core has no timing/presentation deps |
| 2 | `trial-scheduling`, `audio-engine`, `stimulus-presentation`, `accuracy-calculation` | 4 | Phase 1 | Timing/audio/presentation consume lifecycle contracts |
| 3 | `block-clear` | 1 | Phase 2 | Scoring consumes accuracy values |
| 4 | `game-controls`, `settings-panel`, `progress-display`, `keyboard-input` | 4 | Phase 3 | UI references domain contracts, does not redefine them |
| 5 | Consistency audit (no new specs) | 0 | Phase 4 | Cross-spec verification before implementation |

**Total specifications to create**: 13 remaining new + 1 existing + 1
created (`app-bootstrap` via the `add-app-bootstrap` change) = 15.
**Implementation begins**: Only after Phase 5 completion criteria are met.

---

## Non-goals for this roadmap

- No implementation tasks are created.
- No OpenSpec change directories are created for the planned specs (this
  is a plan only).
- No `src/` changes are made.
- No existing specifications are modified or deleted (the `domain-model`
  spec is left as-is; extension is a future change).
- No behaviour is marked as verified solely because a spec is planned.
  Verification requires checking the spec text against the reference
  source, which happens when each spec is actually written.