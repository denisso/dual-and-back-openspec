# Capability → Specification Matrix

Matrix mapping every capability to its owning OpenSpec specification.
No capability is left without a specification owner. No specification is
without at least one capability.

---

## Product Capabilities

| Capability | Name | Owning specification | Existing spec? | Parts already covered | Parts not yet described | Action required |
|---|---|---|---|---|---|---|
| CAP-002 | Domain Model | `domain-model` | Yes (10 reqs, verified) | All 10 requirements verified against source | 13 source entities not in spec (GamePhase, TrialItem, ChannelStats, BlockStats, N_LEVELS, SPEED_OPTIONS, SESSION_LENGTH_OPTIONS, storage key constants, calculateChannelAccuracy, speakLetter, cancelSpeech, generateSequence, load/save functions) | Extend `domain-model` spec with the 13 missing entities, OR assign each to its owning capability spec (preferred — see notes) |
| CAP-003 | Sequence Generation | `sequence-generation` | No | — | Entire capability | Create new spec |
| CAP-004 | Game Lifecycle | `game-lifecycle` | No | — | Entire capability | Create new spec |
| CAP-005 | Trial Scheduling | `trial-scheduling` | No | — | Entire capability | Create new spec |
| CAP-006 | Stimulus Presentation | `stimulus-presentation` | No | CellFeedback type (domain-model req 7); 220ms duration (req 8) | Grid rendering, cell lighting, feedback flash colours, visual-hints ring, phase hint text, aria attributes, sound-only no-feedback rule | Create new spec; domain-model reqs 7-8 remain as type/foundation |
| CAP-007 | Response Evaluation | `response-evaluation` | No | Formula text (domain-model req 9) | Hit/miss/fa definitions per channel; first-N-cannot-match; audio-enabled gating; double-press prevention; out-of-range guard | Create new spec; domain-model req 9 formula text moved here (or cross-referenced) |
| CAP-008 | Accuracy Calculation | `accuracy-calculation` | No | Formula text (domain-model req 9) | Function name; div-by-zero → 100; integer percentage; audio-off caller override (sndPct=0) | Create new spec |
| CAP-009 | Block Clear and Best N | `block-clear` | No | bestClearedN default 1 (domain-model req 4); 80% threshold (req 9); localStorage key (req 10) | Audio-conditional sound check; bestN update only when strictly greater; 1-4 range validation on load; level meter UI (moved to CAP-017) | Create new spec; domain-model reqs 4/9/10 cross-referenced |
| CAP-010 | Settings Persistence | `settings-persistence` | No | Defaults (req 1); partial merge concept (req 6); storage key (req 10) | Exact per-field validation rules (9-or-5, male-or-female, 40/60-or-20); auto-save trigger; try/catch on all storage functions; corrupted JSON path; settings applied on next block | Create new spec |
| CAP-011 | Audio Engine | `audio-engine` | No | — | Entire capability | Create new spec |
| CAP-012 | Keyboard Input | `keyboard-input` | No | — | Entire capability | Create new spec |
| CAP-015 | Game Controls | `game-controls` | No | — | Entire capability (Header + ActionBar) | Create new spec |
| CAP-016 | Settings Panel | `settings-panel` | No | — | Entire capability (SettingsDrawer) | Create new spec |
| CAP-017 | Progress Display | `progress-display` | No | — | Entire capability (ProgressPanel, level meter) | Create new spec |

## Technical Capabilities

| Capability | Name | Owning specification | Existing spec? | Parts already covered | Parts not yet described | Action required |
|---|---|---|---|---|---|---|
| TC-001 | Application Bootstrap | `app-bootstrap` | Yes (`add-app-bootstrap` change created the spec; 8 reqs) | All 8 catalog areas (build toolchain, asset copy, path alias, HMR, HTML entry point, React mounting, TypeScript configuration, development server) | None (all areas enumerated with source citations) | Created; no action remaining |
| TC-002 | Dependency Inventory | Not spec-tracked | — | — | — | Record in technical inventory only; no spec |

## Notes on multi-capability specifications

No specification covers more than one capability in this plan. Each
capability has exactly one owning specification. This is deliberate:

- The previous CAP-013 (UI Components) bundled five unrelated presentational
  components into one capability. That bundling was by React component, not
  by functional responsibility. The corrected decomposition assigns each
  UI area to its own capability and spec:
  - StimulusGrid → CAP-006 / `stimulus-presentation` (visual presentation
    of game state)
  - Header controls + ActionBar → CAP-015 / `game-controls` (user input
    for game control)
  - SettingsDrawer → CAP-016 / `settings-panel` (settings UI)
  - ProgressPanel → CAP-017 / `progress-display` (results display)
- `domain-model` currently covers only CAP-002. The 13 source entities not
  yet in the spec are each assigned to the capability that owns their
  behaviour (e.g., `generateSequence` → CAP-003, `GamePhase` → CAP-004,
  `speakLetter` → CAP-011). The `domain-model` spec should be extended only
  with the type/constant entities that are truly foundational (GamePhase,
  TrialItem, ChannelStats, BlockStats, N_LEVELS, SPEED_OPTIONS,
  SESSION_LENGTH_OPTIONS, storage key constants) — not with runtime
  functions belonging to other capabilities.

## Verification of coverage rules

1. **Every capability has at least one specification**: Yes. 14 product
   capabilities + 1 technical capability each map to exactly one planned or
   existing spec directory. TC-002 is not spec-tracked by design (inventory
   only).
2. **Every planned specification is tied to at least one capability**: Yes.
   All 13 remaining planned specs list their capabilities explicitly; the
   created `app-bootstrap` spec is tied to TC-001.
3. **No requirement is without an owner**: The 68 behaviours catalogued in
   `specification-coverage.md` are distributed:
   - 10 domain-model requirements → `domain-model` spec (existing).
   - 50 missing behaviours → assigned to their respective planned specs
     (see mapping below).
   - 8 incomplete behaviours → the missing parts are assigned to the
     planned specs that own them.
4. **All existing specifications are accounted for**: `domain-model` and
   `app-bootstrap` are the existing/created specs. `domain-model` is the
   owner of CAP-002 and is cross-referenced by 5 other specs for
   type/constant dependencies. `app-bootstrap` is the owner of TC-001 and
   is a dependency-free foundation (Tier 1, no internal spec deps).

## Missing-behaviour → specification mapping

From `research/specification-coverage.md` (50 missing + 8 incomplete):

| Coverage section | Behaviour | Assigned spec |
|---|---|---|
| 2.1 Project Structure | Vite+React+Tailwind config | `app-bootstrap` |
| 2.1 | main.tsx mount (no StrictMode) | `app-bootstrap` |
| 2.1 | index.html fonts, #root | `app-bootstrap` |
| 2.1 | @ alias | `app-bootstrap` |
| 2.1 | copy-unbundled-src-assets plugin | `app-bootstrap` |
| 2.1 | HMR gated by DISABLE_HMR | `app-bootstrap` |
| 2.3 Game Mechanics | Sequence generation | `sequence-generation` |
| 2.3 | N-back matching rules | `response-evaluation` |
| 2.3 | Position + sound independent channels | `sequence-generation` + `response-evaluation` |
| 2.3 | Response evaluation logic | `response-evaluation` |
| 2.3 | Accuracy function | `accuracy-calculation` |
| 2.3 | First-N trials cannot match | `response-evaluation` |
| 2.3 | Sound channel skipped when audio off | `response-evaluation` |
| 2.4 Game Lifecycle | 4 game phases | `game-lifecycle` |
| 2.4 | Phase transitions | `game-lifecycle` |
| 2.4 | Trial scheduling timing | `trial-scheduling` |
| 2.4 | Timer cleanup | `trial-scheduling` |
| 2.4 | Closure-safe refs | `trial-scheduling` |
| 2.4 | Speech cancel on stop/start/unmount | `audio-engine` |
| 2.4 | Restart behaviour | `game-lifecycle` |
| 2.5 UI | 5 presentational components | `stimulus-presentation`, `game-controls`, `settings-panel`, `progress-display` |
| 2.5 | Level selector | `game-controls` |
| 2.5 | Speed selector | `game-controls` |
| 2.5 | Trial counter | `game-controls` |
| 2.5 | 3×3 grid | `stimulus-presentation` |
| 2.5 | Cell feedback colours | `stimulus-presentation` |
| 2.5 | Visual hints ring | `stimulus-presentation` |
| 2.5 | Phase hint text | `stimulus-presentation` |
| 2.5 | Position/Sound buttons | `game-controls` |
| 2.5 | Start/Stop/Next label switching | `game-controls` |
| 2.5 | Progress panel | `progress-display` |
| 2.5 | Settings drawer | `settings-panel` |
| 2.5 | Keyboard A/L/Escape | `keyboard-input` |
| 2.5 | Modifier keys ignored | `keyboard-input` |
| 2.5 | Responsive layout | `game-controls` + `stimulus-presentation` (per-component) |
| 2.5 | Accessibility attributes | Per-component spec |
| 2.6 Settings | Settings inventory constraints | `settings-persistence` |
| 2.6 | Per-field merge validation | `settings-persistence` |
| 2.6 | Auto-save on change | `settings-persistence` |
| 2.6 | Settings applied on next block | `settings-persistence` |
| 2.6 | bestClearedN persistence + 1-4 validation | `block-clear` |
| 2.6 | try/catch on storage | `settings-persistence` + `block-clear` |
| 2.6 | Corrupted JSON → defaults | `settings-persistence` |
| 2.7 Audio | Web Speech API | `audio-engine` |
| 2.7 | Voice selection | `audio-engine` |
| 2.7 | Speech cancel | `audio-engine` |
| 2.7 | Audio-enabled toggle skips sound | `response-evaluation` (gating) + `audio-engine` (playback) |
| 2.7 | No speechSynthesis → no-op | `audio-engine` |
| 2.8 Edge | Div-by-zero → 100 | `accuracy-calculation` |
| 2.8 | Sound channel 0% when audio off | `accuracy-calculation` (caller override) |
| 2.8 | Double-press prevention | `response-evaluation` |
| 2.8 | Press outside running → ignored | `response-evaluation` |
| 2.8 | Level/speed change during running → ignored | `game-lifecycle` |
| 2.8 | localStorage unavailable → silent fallback | `settings-persistence` |
| 2.8 | Invalid settings values → default fallback | `settings-persistence` |
| 2.8 | Unmount during running → cleanup | `game-lifecycle` + `trial-scheduling` |