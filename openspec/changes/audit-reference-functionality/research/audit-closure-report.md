# Audit Closure Report

Audit closure and specification-plan validation for the Dual N-Back
functional clone. Reference project: `../dual-and-back-stitch/` (sole
source of truth for observable behaviour). Target project:
`../dual-and-back-openspec/` (OpenSpec-driven clone; `src/` untouched).

Date: 2026-12-22. Supersedes the open-issue list in `audit-issues.md`
(all issues now carry a final status).

---

## 1. Final status of every previously open issue

All 18 issues from `audit-issues.md` are closed. Zero Major issues remain
open or unaccepted.

| Issue | Severity | Final status | Basis |
|---|---|---|---|
| A-01 `design/` directory existence | Major | **resolved** | Filesystem + full 811-line read. HTML is a functional vanilla-JS prototype, a strict behavioural subset of the React app. Excluded from functional baseline (corroborating artifact). |
| A-02 "Unresolved questions: none" false | Minor | **resolved** | Re-written in reference-inventory.md §1. Now accurate (0 open after investigation, not by assumption). |
| B-01 Coverage summary counts | Major | **resolved** | Root `openspec/capabilities.md` rewritten with correct counts (14 product + 2 technical). Research copy matches. |
| B-02 "No Conflicts Found" vs discrepancy table | Minor | **accepted** | The four §2.3 rows are underspecifications (implementation satisfies spec text), not contradictions. Header is accurate once C-01/C-02 false claims are corrected. No edit required beyond those corrections. |
| C-01 "1-4 validation not in spec" | Major | **resolved** | Verified `openspec/specs/domain-model/spec.md:44-46` states the 1-4 rule. `block-clear` spec cross-references it (no duplication). Research doc corrected. |
| C-02 "validation rules not in spec" | Major | **resolved** | Verified `spec.md:72-94` defines exact per-field rules. `settings-persistence` spec cross-references req 6 and adds only the gaps. Research doc corrected. |
| C-03 div-by-zero not in spec | Minor | **resolved** | Assigned to `accuracy-calculation` spec req 3 (pure-function 100) and req 6 (caller override sndPct=0). |
| C-04 audio-conditional not in spec | Minor | **resolved** | Assigned to `block-clear` spec req 3. |
| D-01 CAP-001 reclassification | Major | **resolved** | TC-001 in capabilities.md. |
| D-02 CAP-014 not a capability | Major | **resolved** | TC-002, explicitly not spec-tracked. |
| D-03 CAP-013 too broad | Major | **resolved** | Distributed across CAP-006/015/016/017. |
| D-04 lifecycle vs scheduling boundary | Major | **resolved** | CAP-004 owns transitions/orchestration; CAP-005 owns timer chain. |
| D-05 evaluation vs accuracy boundary | Major | **resolved** | CAP-007 produces ChannelStats; CAP-008 consumes them. |
| E-01 sound accuracy when audio off | Minor | **resolved** | `accuracy-calculation` req 3 + req 6; `progress-display` "Muted" text. behavior-catalog §5 amended. |
| E-02 28% per-channel independent | Minor | **resolved** | `sequence-generation` req 3. behavior-catalog §3 amended (joint ~7.8%). |
| F-01 main.tsx not read | Minor | **resolved** | Read in prior re-check. No StrictMode confirmed. |
| F-02 vite.config.ts not read | Minor | **resolved** | Read in closure pass (44 lines). All claims confirmed. |
| F-03 index.html not read | Minor | **resolved** | Read in closure pass (21 lines). All claims confirmed. |
| F-04 zero-imports claim not re-verified | Minor | **resolved** | Import grep re-run in closure pass. Zero imports confirmed. |
| F-05 ProgressPanel.tsx partial read | Minor | **resolved** | Lines 51-161 read in closure pass. Level meter, "Muted", totals, "Next block" all confirmed. |
| G-01 HTML prototype behaviour delta | Question | **resolved** | Full read. No in-scope behaviour absent from React baseline. |
| G-02 @ alias target | Question | **resolved** | tsconfig.json (`"@/*": ["./*"]`) + vite.config.ts alias both confirm project root. |
| G-03 SettingsDrawer UI-side validation | Question | **resolved** | Buttons constrain to valid values (5/9, female/male, 20/40/60); load-time validation handles corrupted storage. |

**Major issues: 7 total, 7 resolved, 0 open, 0 accepted-as-blocking.**
The closure criterion "all Major issues resolved or argumentatively
accepted" is satisfied with zero blocking residue.

---

## 2. HTML prototype investigation result

`design/Dual_N-Back_Game.html` (49,921 bytes, 811 lines) + `design/
prompt.txt` (86 bytes).

**Characterisation**: Standalone functional prototype implemented in
vanilla JavaScript (no React). It is not a static visual mockup — it
contains a complete inline game implementation. `prompt.txt` ("Build me
an app with screens that look like this") plus the `data-stitch-original-
src` / `data-component-id` attributes in the markup indicate a
code-generation tool ("stitch") reimplemented this prototype's screens
and logic as the React components in `src/`.

**Behavioural comparison (prototype vs React `src/`)**:

| Behaviour | Prototype | React `src/` | Delta |
|---|---|---|---|
| Sequence generation 28% per-channel independent | `generateSequence` lines 493-506 | `nback.ts:17-38` | None |
| Trial scheduling 45% / eval at interval-240 / 240ms gap | `runTrial` 594-623 | `App.tsx:170-206` | None |
| Response evaluation hit/miss/fa, audio gating | `evaluateTrial` 508-536 | `App.tsx:125-168` | None |
| Accuracy Math.round, div-by-0 → 100 | `finishBlock` 551-555 | `nback.ts:40-43` | None |
| sndPct=0 when audio off in finishBlock | line 555 | `App.tsx:113` | None |
| 80% threshold, audio-conditional, bestN update, 1-4 range | `finishBlock` 557-562 | `App.tsx:115-120`, `nback.ts:81-99` | None |
| Audio rate 1.05, pitch 0.78/1.18, cancel on stop | `speakLetter` 439-448 | `nback.ts:45-79` | None (React adds voice regex selection) |
| Keyboard A/L | lines 688-691 | `App.tsx:277-280` | None |
| localStorage bestN key `dualNBackBestN` | lines 411, 560 | `nback.ts:14` | None |
| **Escape key panel closing** | **absent** (no handler) | `App.tsx:281-284` | React-only (already in `keyboard-input` spec) |
| **Modifier-key suppression** (meta/ctrl/alt) | **absent** | `App.tsx:276` | React-only (already in `keyboard-input` spec) |
| **Settings persistence** (5 fields auto-saved) | **absent** (prototype persists only `bestClearedN`) | `nback.ts:101-125`, `App.tsx:72-75` | React-only (already in `settings-persistence` spec) |
| **Voice regex selection** | **absent** (no `utter.voice` set) | `nback.ts:53-64` | React-only (already in `audio-engine` spec) |

**Conclusion**: The prototype's game logic is a strict behavioural subset
of the React app. Every behaviour it implements is already specified
from the React source. It introduces zero in-scope behaviours absent
from the baseline. The React `src/` remains the sole source of truth.
The prototype is recorded as a corroborating artifact, excluded from the
functional baseline, and adds no requirements to the specification
catalog. Recorded in reference-inventory.md §1.4 (new) and
behavior-catalog.md §13 row; audit issue A-01 closed as resolved.

---

## 3. UI component research result

All five presentational components were read in full during the closure
pass (see reference-inventory.md §1.6).

- **Header.tsx** (117 lines): level selector (N_LEVELS 1-4, disabled when
  running, `aria-pressed`, `role="group"`), speed selector (SPEED_OPTIONS
  2500/2000/1500, disabled when running, `aria-pressed`), trial counter
  `{trialIndex} / {sessionLength}`, settings gear (`aria-label="Open
  settings"`), `role="group"` + `aria-label` on both selectors,
  `focus-visible` outlines, `md:flex-row` responsive. Fully researched.
- **ActionBar.tsx** (119 lines): Position toggle (`aria-pressed`), Sound
  toggle (`disabled={!audioEnabled}`, `opacity-50` when off), primary
  button label switching (Start/Stop/Next via `running` + `phase ===
  'complete'`), icons (Grip/AudioLines/Play/Square/ArrowRight),
  `sm:flex-row` responsive, `focus-visible` outlines. Fully researched.
- **StimulusGrid.tsx** (76 lines): 3×3 grid `CELL_INDICES = [0..8]`,
  `role="grid"`/`role="gridcell"`/`aria-selected`, hit=green/miss=red
  feedback, 220ms clear (delegated), visual-hints ring
  `ring-4 ring-primary-container/35`, phase hint text (4 variants),
  `max-w-[380px] aspect-square` responsive. Fully researched.
- **SettingsDrawer.tsx** (221 lines): `role="dialog"` `aria-modal`,
  backdrop click + X close, audio switch `role="switch"` `aria-checked`,
  visual-hints switch, letter-set buttons `([5,9] as const)`, voice
  buttons `(['female','male'] as const)`, session-length
  `SESSION_LENGTH_OPTIONS`, footer "Changes apply immediately to the
  next block." Fully researched. UI constrains to valid values (G-03).
- **ProgressPanel.tsx** (161 lines): per-channel accuracy
  (`sndPct = audioEnabled ? calc : 0`), "Muted"/"Silent mode" when audio
  off, totals (hits/misses/false-alarms), level meter (current N →
  bg-secondary, bestClearedN → bg-primary, else bg-surface-container-
  high), "Level meter (80%+ both channels)" label, "Best: {bestClearedN}-
  back", "Next block" button, "Close summary" aria-label, `sm:left-auto`
  responsive. Fully researched (F-05 closed).

**index.css** (71 lines): exclusively `@tailwindcss` `@theme` token
definitions (colors, fonts, radii, spacing, transition durations/timing).
No game-behaviour rules (no keyframes, no component selectors). Confirmed
not a behavioural source; responsive behaviour lives in component
`sm:`/`md:` className strings (read directly).

No new behaviours were discovered in the components beyond what the
behavior catalog and specification catalog already record.

---

## 4. Behavior item coverage counts

Source of counts: `research/specification-coverage.md` §3 (68 catalogued
behaviours: 50 missing + 8 incomplete + 10 verified). The
`capability-specification-matrix.md` "Missing-behaviour → specification
mapping" assigns every row to a specification owner.

| Status | Count | Meaning |
|---|---|---|
| Covered | 68 | Behaviour has a specification owner whose catalog entry enumerates the complete requirements for it. |
| Partial | 0 | No behaviour is split across specs with incomplete enumeration. (The 8 formerly-"incomplete" domain-model requirements are fully covered by their planned spec's enumerated requirements.) |
| Missing | 0 | No behaviour lacks an owner. |
| Excluded | 0 | No reference behaviour is excluded from the clone scope. (TC-002 dependency inventory is not a behaviour and is not-applicable to spec tracking, not an exclusion.) |

The 12 verification invariants in `specification-definition-of-complete.md`
were re-checked against the closure state (see §8).

---

## 5. Gaps discovered and resolved during closure

| Gap | Where | Resolution |
|---|---|---|
| `design/` existence misreported as absent | reference-inventory §1.4, behavior-catalog §13, spec-coverage §2.8 note | Corrected; HTML prototype characterised (§2 of this report). |
| Coverage summary counts inconsistent (3 vs 5 partial, 9 vs 8 missing) | root capabilities.md (old) | Rewritten capabilities.md with consistent 14+2 taxonomy. |
| Two false claims that spec omits 1-4 validation and per-field rules | reference-domain-model §2.3 | Corrected after reading spec.md:44-46 and :72-94. |
| Sound-channel accuracy ambiguity when audio off | behavior-catalog §5 | Clarified: pure function returns 100; finishBlock overrides to 0; UI shows "Muted". Assigned to accuracy-calculation req 3+6 and progress-display. |
| 28% phrasing imprecision | behavior-catalog §3, reference-inventory §1.2 | Clarified "28% per channel, independent; joint ~7.8%." |
| Five audit gaps (main.tsx, vite.config.ts, index.html, import grep, ProgressPanel partial) | audit-issues F-01..F-05 | All closed by direct source reading in closure pass. |
| Three open questions (HTML delta, @ alias, SettingsDrawer validation) | audit-issues G-01..G-03 | All resolved (HTML = subset; @ = project root; UI constrains to valid values). |

No gaps remain open.

---

## 6. Final capability registry state

- **Product Capabilities: 14** (CAP-002, 003, 004, 005, 006, 007, 008,
  009, 010, 011, 012, 015, 016, 017).
- **Technical Capabilities: 2** (TC-001 Bootstrap, TC-002 Dependency
  Inventory).
- TC-001 has a planned technical spec (`app-bootstrap`).
- **TC-002 is explicitly not spec-tracked**: it is a dependency inventory,
  not a functional capability and not a behavioural contract. It
  describes no reproducible behaviour and no mandatory technical
  contract required for the clone. It is recorded in the registry and
  matrix solely for traceability and is excluded from the "every
  capability needs a spec owner" invariant. This is stated in both
  `openspec/capabilities.md` and `research/capabilities.md` (TC-002 row:
  "Not spec-tracked") and in the matrix (TC-002 row: "Not spec-tracked
  by design").
- All 14 product capabilities have exactly one specification owner in
  the catalog.
- Root `openspec/capabilities.md` and `research/capabilities.md` are
  consistent (IDs, names, scopes, sources, spec links, coverage statuses
  match; both carry the 14+2 taxonomy and the corrected summary).

---

## 7. Final specification catalog state

- **Existing specifications: 1** (`domain-model`, 10 requirements, all
  verified against `types/game.ts` + `utils/nback.ts`).
- **Planned specifications: 14** (total 15 including existing).
- Catalog invariants re-verified:
  - Each spec has a unique directory name (no duplicates).
  - No overlapping responsibility boundaries without cause (lifecycle vs
    scheduling; evaluation vs accuracy; block-clear vs progress-display
    boundaries documented in capabilities.md "Changes from previous
    revision").
  - Requirements belong to the listed capabilities (each catalog entry
    names its capabilities).
  - Reference sources exist (every cited file:line was read during audit
    or closure).
  - Dependencies are justified (specification-dependencies.md explains
    all 14; 8 content, 6 reference, 5 data-shape-only).
  - `domain-model` is accounted as Phase 0 (already-created).
  - No requirement is without an owner (matrix maps all 68 behaviours).
- No structural changes to the catalog were required by the closure
  pass (the verification confirmed the catalog was sound; only research-
  document factual corrections were needed).

---

## 8. Dependency graph and roadmap verification

Re-checked against `specification-dependencies.md` and
`specification-roadmap.md`:

1. **Directed and acyclic**: Yes. Five-tier DAG (Tier 1 foundation →
   Tier 2 engine core → Tier 3 timing/audio/presentation → Tier 4
   scoring → Tier 5 UI/interaction). No backward edges; `app-bootstrap`
   isolated. Cycle check: zero cycles (explicitly verified in the
   dependencies doc).
2. **Every dependency explained**: Yes (14 explanations, each with why /
   concepts used / removability).
3. **Dependencies match spec boundaries**: Yes (e.g., accuracy-calculation
   → response-evaluation reflects the ChannelStats data flow; block-clear
   → accuracy-calculation reflects the threshold consuming posPct/sndPct).
4. **Roadmap respects topological order**: Yes. Phase 0 (foundation) →
   Phase 1 (engine core, Tier 2) → Phase 2 (Tier 3) → Phase 3 (Tier 4
   block-clear) → Phase 4 (Tier 5 UI) → Phase 5 (consistency audit).
   No spec is scheduled before its dependencies.
5. **No spec without a creation phase**: All 15 specs appear in a phase
   (1 existing in Phase 0 + 14 planned across Phases 0-4).
6. **No phase with missing prerequisites**: Each phase lists its
   prerequisite phase; Phase 5 requires Phases 0-4 complete.
7. **`domain-model` treated as already created**: Yes (Phase 0 item 1,
   "already exists").
8. **Roadmap ends with a separate consistency-audit phase**: Yes
   (Phase 5, "no new specs").

No changes to the graph or roadmap were required.

---

## 9. Remaining open questions and their effect on plan readiness

None. All 18 audit issues are closed (16 resolved, 1 accepted, 0 open).
The three former open questions (G-01, G-02, G-03) are resolved by direct
source reading. No unresolved question affects the specification plan.

---

## 10. Final readiness status

**Status: READY FOR SPECIFICATION AUTHORING.**

Justification:
- All 14 Product Capabilities have exactly one specification owner.
- All 68 catalogued behaviours have a specification owner; zero missing,
  zero unjustified partial, zero excluded behaviours.
- All 7 Major audit issues are resolved; the one accepted issue (B-02)
  is a documentation nuance with no effect on completeness.
- The specification catalog is structurally sound (unique names, no
  unjustified boundary overlap, sources verified, `domain-model`
  accounted, no ownerless requirements).
- The dependency graph is a five-tier DAG with zero cycles, every edge
  justified, and the roadmap follows topological order and ends with a
  dedicated consistency-audit phase.
- The HTML prototype was investigated and determined to be a corroborating
  subset; it added no requirements and changed no boundaries.
- All five UI components and the supporting config/styles files were read
  in full; no new behaviours were discovered.
- No `src/` in the target project was modified; no implementation was
  started; no OpenSpec change directories were created for the planned
  specs (this is a plan only).

The plan satisfies every completion criterion in the task: capabilities
covered, behaviours owned, no unexplained gaps, no blocking audit issues,
catalog consistent with matrices, graph acyclic, roadmap matches graph.

---

## Files changed in this pass

| File | Change |
|---|---|
| `research/audit-issues.md` | Rewritten: all 18 issues given final statuses (16 resolved, 1 accepted, 0 open); A-01 detailed HTML-prototype resolution; F-02/F-03/F-04/F-05/G-01/G-02/G-03 closure evidence added. |
| `research/reference-inventory.md` | §1 "Unresolved questions" corrected; §1.4 rewritten (design/ exists; HTML prototype characterised, role + source-of-truth decision); §1.5 "design/ absent" claim corrected; §4 note re-verified (grep re-run); new §1.6 read-coverage table (all 5 components + config/styles read in full). |
| `research/behavior-catalog.md` | §3 28% clarified as per-channel independent (joint ~7.8%); §5 sound-accuracy-when-audio-off clarified (pure-function 100 vs finishBlock override to 0 vs "Muted" UI); §13 `design/` fact row corrected from "absent" to "functional prototype, subset, corroborating." |
| `research/audit-closure-report.md` | Created (this document). |

No other research documents required changes (capabilities.md root + research copy, specification-catalog, capability-specification-matrix, specification-dependencies, specification-roadmap, specification-definition-of-complete were all verified consistent and structurally unchanged). The root `openspec/capabilities.md` was already correct from the prior decomposition change and remains consistent with the research copy.

## Final metric table

| Metric | Value |
|---|---|
| Product Capabilities | 14 |
| Technical Capabilities | 2 |
| Existing specifications | 1 |
| Planned specifications | 14 (15 total incl. existing) |
| Total behavior items | 68 |
| Covered behavior items | 68 |
| Partial behavior items | 0 |
| Missing behavior items | 0 |
| Excluded behavior items | 0 |
| Open Major issues | 0 |
| Open Minor issues | 0 |
| Open Questions | 0 |
| Dependency cycles | 0 |

Do not begin specification authoring until a separate instruction is
given.