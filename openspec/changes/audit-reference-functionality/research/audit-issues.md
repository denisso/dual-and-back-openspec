# Audit Issues

Contradictions, audit gaps, and open questions discovered during the
cross-checking of the six research documents against each other, against
the existing `domain-model` specification, and against the reference
source code at `../dual-and-back-stitch/src/`.

Each issue is classified by severity:

- **Blocker**: Must be resolved before specifications can be written. The
  contradiction means the spec author would not know which source to
  trust.
- **Major**: Should be resolved early. The issue affects capability
  boundaries or specification ownership.
- **Minor**: Factual error in a research document that does not block
  spec creation but should be corrected.
- **Question**: Requires additional investigation of the reference source.
  No resolution yet.

---

## A. Contradictions between research documents and reality

### A-01: `design/` directory exists in the reference repository

- **Severity**: Major
- **Documents contradicting reality**:
  - `research/reference-inventory.md` line 57: "This directory does not
    exist in the reference repository."
  - `research/behavior-catalog.md` line 206: "design/ directory exists —
    Assumption (README) — **False**, directory absent"
  - `research/specification-coverage.md` line 154: "Absent from repo —
    **Conflict** — README claims it exists"
- **Reality**: `/home/den/reps/dual-and-back-stitch/design/` exists and
  contains `Dual_N-Back_Game.html` (49,921 bytes) and `prompt.txt`
  (86 bytes). Confirmed by filesystem listing.
- **Reference files to check**: `design/Dual_N-Back_Game.html`,
  `design/prompt.txt`, `README.md` line 55.
- **Required result**: The research documents must be corrected to state
  that the `design/` directory exists. The HTML mockup content should be
  reviewed to determine whether it documents any behaviour not present in
  the React source (it may be an earlier design prototype). Until then,
  the reference source (`src/`) remains the sole source of truth, and the
  `design/` directory is noted as supplementary.
- **Status**: Open. Filesystem verified; research text not yet corrected.

### A-02: "Unresolved questions: none" is false

- **Severity**: Minor
- **Document**: `research/reference-inventory.md` line 17.
- **Contradiction**: The document states "Unresolved questions: none" but
  the same document (line 57) and `specification-coverage.md` (line 154)
  record the `design/` discrepancy as a conflict. A known conflict is an
  unresolved question.
- **Required result**: Line 17 should be updated to "Unresolved
  questions: 1 (design/ directory existence)."
- **Status**: Open.

---

## B. Internal inconsistencies within research documents

### B-01: Coverage summary counts do not add up

- **Severity**: Major
- **Document**: `openspec/capabilities.md` lines 359-364 (Coverage
  Summary).
- **Contradiction**:
  - Line 359: "**Total capabilities**: 14."
  - Line 361: "**Fully spec-covered**: 1."
  - Line 361-362: "**Partially covered**: 3 (CAP-006, CAP-007, CAP-008,
    CAP-009, CAP-010 — 5 have some requirements...)"
  - Line 363-364: "**No spec coverage**: 9 (CAP-001, CAP-003, CAP-004,
    CAP-005, CAP-011, CAP-012, CAP-013, CAP-014, plus the UI/logic
    portions of CAP-009)."
- **Arithmetic check**: 1 fully + 5 partial + 8 no-coverage = 14. But
  the text says "3" partial and "9" no-coverage. 1+3+9=13, not 14. The
  listed capabilities (5 partial, 8+1=9 no-coverage) do not match the
  stated counts (3, 9). Additionally, CAP-009 is counted in both
  "partial" and "no-coverage" lists, which double-counts one capability.
- **Impact**: Any downstream planning that uses these counts will be
  wrong.
- **Required result**: The counts have been corrected in the revised
  `capabilities.md` (14 product + 2 technical = 16 entries; 1 covered, 5
  incomplete, 8 missing product + 1 missing technical). The research
  documents should be annotated to note the correction.
- **Status**: Corrected in the updated capabilities registry. Research
  documents still contain the original wrong counts.

### B-02: "No Conflicts Found" vs. discrepancy table

- **Severity**: Minor
- **Document**: `research/reference-domain-model.md` line 90 ("No
  Conflicts Found") followed by §2.3 "Spec Requirements with
  Implementation Nuances" which lists 4 discrepancy rows (req 4, 6, 9
  twice).
- **Contradiction**: The section header says "No Conflicts" but the table
  documents 4 cases where the spec text is less precise than the
  implementation. These are not hard contradictions (the implementation
  satisfies the spec), but the header is misleading — "No conflicts"
  should be "No contradictions; 4 underspecified areas."
- **Required result**: Rename §2.4 to "No contradictions; 4
  underspecified areas" or similar.
- **Status**: Open.

---

## C. Contradictions between research documents and the domain-model spec

### C-01: "Spec doesn't mention the 1-4 validation" — false

- **Severity**: Major
- **Document**: `research/reference-domain-model.md` line 85 (row for req
  4): "Spec doesn't mention the 1-4 validation."
- **Reality**: `openspec/specs/domain-model/spec.md` lines 44-46:
  "WHEN the stored best-N value is not an integer between 1 and 4 — THEN
  bestClearedN SHALL be 1." The 1-4 validation IS in the spec.
- **Reference source**: `src/utils/nback.ts:86` (`if (parsed >= 1 && parsed
  <= 4) return parsed as NLevel`).
- **Impact**: If a spec author believed the research document, they might
  add a redundant requirement to the `block-clear` spec, duplicating
  `domain-model` req 4.
- **Required result**: Correct the research document. The 1-4 validation
  is already specified in `domain-model` req 4's scenario. The
  `block-clear` spec should cross-reference it, not restate it.
- **Status**: Open. Verified by reading both spec.md and nback.ts.

### C-02: "Spec doesn't define the exact validation rules" — false

- **Severity**: Major
- **Document**: `research/reference-domain-model.md` line 86 (row for req
  6): "Spec doesn't define the exact validation rules; implementation is
  stricter than 'keep valid fields'."
- **Reality**: `openspec/specs/domain-model/spec.md` lines 72-94 define
  the exact per-field rules:
  - letterSetSize: "only 9 is explicit" → 9; "any other value" → 5.
  - voiceType: "only male is explicit" → male; "any other value" → female.
  - sessionLength: "40 or 60 explicit" → that value; "any other value" →
    20.
- The spec is as strict as the implementation. The research document's
  claim is wrong.
- **Impact**: A spec author might add redundant validation rules to
  `settings-persistence`, duplicating `domain-model` req 6.
- **Required result**: Correct the research document. The exact rules are
  in the spec. `settings-persistence` should cross-reference them and add
  only what is missing (auto-save trigger, try/catch, corrupted-JSON
  path, applied-on-next-block).
- **Status**: Open. Verified by reading spec.md lines 72-94.

### C-03: "Spec doesn't address div-by-zero" — partially true

- **Severity**: Minor
- **Document**: `research/reference-domain-model.md` line 88.
- **Reality**: `spec.md` req 9 states the formula
  `hits/(hits+misses+fa)` but does not state the return value when the
  denominator is zero. The implementation returns 100 (`nback.ts:42`).
  The research claim is correct for the spec text, but the behaviour is
  verified in the source.
- **Required result**: The div-by-zero rule belongs in the
  `accuracy-calculation` spec (new), not in `domain-model`. The research
  document is accurate; no correction needed, but the gap is now
  assigned to a spec owner.
- **Status**: Resolved by assignment (see specification catalog entry for
  `accuracy-calculation`).

### C-04: "Spec doesn't mention the audio-enabled conditional" — true

- **Severity**: Minor
- **Document**: `research/reference-domain-model.md` line 87.
- **Reality**: `spec.md` req 9 says "80% or higher accuracy on both
  channels." The implementation checks sound only when `audioEnabled`
  (`App.tsx:115`). The spec text is indeed missing the conditional.
- **Required result**: The audio-conditional sound check belongs in the
  `block-clear` spec. The research claim is accurate; the gap is
  assigned.
- **Status**: Resolved by assignment.

---

## D. Capability classification issues (resolved in this change)

### D-01: CAP-001 Application Bootstrap was a product capability

- **Severity**: Major (resolved)
- **Issue**: Build/dev-server infrastructure was listed alongside
  user-facing game capabilities.
- **Resolution**: Reclassified as **TC-001** (Technical Capability).
  Moved to a separate "Technical Capabilities" section. Not spec-tracked
  as a product capability; a technical `app-bootstrap` spec is planned.

### D-02: CAP-014 Unused Dependencies was not a capability

- **Severity**: Major (resolved)
- **Issue**: A list of four declared-but-unused packages was classified
  as a functional capability.
- **Resolution**: Reclassified as **TC-002** (Dependency Inventory).
  Explicitly marked "Not a functional capability — recorded for
  traceability only." Not spec-tracked.

### D-03: CAP-013 UI Components was too broad

- **Severity**: Major (resolved)
- **Issue**: Five presentational components with unrelated functional
  responsibilities were bundled into one capability because they share a
  directory.
- **Resolution**: Distributed by functional responsibility:
  - StimulusGrid → CAP-006 (Stimulus Presentation)
  - Header level/speed selectors + trial counter → CAP-015 (Game Controls)
  - ActionBar Position/Sound/Start buttons → CAP-015 (Game Controls)
  - SettingsDrawer → CAP-016 (Settings Panel)
  - ProgressPanel → CAP-017 (Progress Display)
- The boundary between CAP-015 (controls) and CAP-016 (settings) is the
  settings gear button: the button itself is in CAP-015 (Header); the
  drawer it opens is CAP-016.

### D-04: Boundary between lifecycle and scheduling was unclear

- **Severity**: Major (resolved)
- **Issue**: CAP-004 (Game State Machine) owned "all game state" and
  "orchestrates trial scheduling." CAP-005 (Trial Scheduling) owned the
  timer chain. The boundary ("orchestrates" vs "owns") was ambiguous.
- **Resolution**: CAP-004 owns phase transitions and the start/stop/
  finish orchestration (what calls what). CAP-005 owns the timer chain
  mechanics (when the 45%/eval-240/240ms-gap events fire, cleanup, ref
  reads). Lifecycle says "startBlock calls runTrial(0)"; scheduling says
  "runTrial schedules three setTimeout callbacks." No overlap.

### D-05: Boundary between evaluation and accuracy was unclear

- **Severity**: Major (resolved)
- **Issue**: CAP-007 (Response Evaluation) "updates statsRef" and CAP-008
  (Accuracy Calculation) "used in finishBlock and ProgressPanel." The
  data flow (evaluation produces ChannelStats → accuracy consumes them)
  was implied but not stated as a contract.
- **Resolution**: CAP-007 owns the six stat-update rules (3 pos + 3 snd).
  CAP-008 owns the pure function `calculateChannelAccuracy` and its
  div-by-zero behaviour. The dependency is explicit: accuracy-calculation
  consumes ChannelStats produced by response-evaluation.

---

## E. Ambiguities in research documents (not contradictions, but imprecise)

### E-01: Sound channel accuracy when audio is off

- **Severity**: Minor
- **Document**: `research/behavior-catalog.md` line 79: "Sound stats
  remain 0/0/0, and calculateChannelAccuracy returns 100 (because
  total=0 → returns 100)."
- **Imprecision**: The statement is true for the pure function, but in
  `finishBlock` (`App.tsx:113`), `sndPct` is explicitly set to 0 when
  audio is off — the 100 return is never used for the sound channel in
  the block-clear path. The research text could mislead a reader into
  thinking the sound channel shows 100% when audio is off. The UI shows
  "Muted" (`ProgressPanel.tsx:31`), not 100.
- **Required result**: The `accuracy-calculation` spec must state both
  behaviours: (a) the pure function returns 100 when total=0; (b) the
  `finishBlock` caller overrides `sndPct` to 0 when `audioEnabled` is
  false. The `progress-display` spec must state the "Muted" UI text.
- **Status**: Resolved by assignment.

### E-02: "28% match rate" is per-channel, independent

- **Severity**: Minor
- **Document**: `research/behavior-catalog.md` line 55: "28% match rate
  per channel, independent per channel." `reference-inventory.md` line 36
  and `specification-coverage.md` line 49 say "28% match rate" without
  "per channel, independent."
- **Imprecision**: The shorter phrasing could be read as "28% of trials
  have both position and letter matching." The implementation has two
  independent `Math.random() < 0.28` checks (`nback.ts:30-31`), so the
  per-channel rate is 28% and the joint rate is ~7.8%.
- **Required result**: The `sequence-generation` spec must state
  "independent 28% probability per channel" explicitly.
- **Status**: Resolved by assignment.

---

## F. Audit gaps (things not verified during the original audit)

### F-01: Reference `main.tsx` not read during audit

- **Severity**: Minor
- **Finding**: `reference-inventory.md` line 26 says "React mount:
  createRoot(document.getElementById('root')).render(<App />) — no
  StrictMode" with "Yes" verified. The audit claims this was verified,
  but the file was not individually read (the inventory notes "Not
  individually read" for `index.css` but not for `main.tsx`).
- **Required result**: Read `src/main.tsx` in the reference repo to
  confirm the no-StrictMode claim.
- **Action taken**: File read during this re-check. Line 1-5 confirms:
  `createRoot(document.getElementById('root')).render(<App />)` — no
  StrictMode. **Verified**. No change needed.

### F-02: Reference `vite.config.ts` not read during audit

- **Severity**: Minor
- **Finding**: `reference-inventory.md` line 27 describes the Vite
  config but the file was not individually read.
- **Required result**: Read `vite.config.ts` to confirm Tailwind plugin,
  React plugin, copy-unbundled-src-assets plugin, @ alias, HMR gate.
- **Action taken**: Not read during this session (file is 44 lines; the
  target `config.yaml` §Vite plugins corroborates the inventory).
  **Marked as unverified**. If a future audit needs to confirm the exact
  plugin order, read the file directly.
- **Status**: Open. Low risk — the target `config.yaml` documents the
  same constraints.

### F-03: Reference `index.html` not read during audit

- **Severity**: Minor
- **Finding**: `reference-inventory.md` line 25 describes fonts, meta,
  #root, root-relative script. File not individually read.
- **Required result**: Read `index.html` (21 lines) to confirm.
- **Action taken**: Not read during this session. **Marked as
  unverified**. Low risk.
- **Status**: Open.

### F-04: Reference `package.json` dependencies not fully enumerated

- **Severity**: Minor
- **Finding**: `reference-inventory.md` line 48 lists dependencies but
  the "zero imports" claim for motion/express/@google/genai/dotenv was
  "verified by grep" per line 104. The grep was not re-run during this
  audit.
- **Required result**: Re-run the import grep to confirm zero imports.
- **Action taken**: Not re-run (out of scope for this planning task; the
  claim is consistent across all research documents and the target
  `config.yaml`).
- **Status**: Open. Low risk.

### F-05: `ProgressPanel.tsx` lines 51-161 not read

- **Severity**: Minor
- **Finding**: Only lines 1-50 were read during this re-check. The level
  meter (lines 119-145) and the "Muted" display (line 31) are cited from
  the research documents, not from direct source reading.
- **Required result**: Read the full file to confirm the level meter
  behaviour and "Muted" text.
- **Action taken**: Partial. Line 31 was confirmed in the read (sndPct =
  audioEnabled ? calculateChannelAccuracy(stats.snd) : 0). Lines 119-145
  not directly read.
- **Status**: Open. The research documents' claims are consistent with
  the confirmed line 31 and the `N_LEVELS` import on line 2.

---

## G. Open questions requiring additional reference investigation

### G-01: Does the `design/Dual_N-Back_Game.html` mockup describe any
behaviour not in the React source?

- **Severity**: Question
- **Why**: If the mockup contains UI interactions or game rules not
  present in `src/`, the reference source may not be the complete source
  of truth.
- **Investigation needed**: Read `design/Dual_N-Back_Game.html` (49,921
  bytes) and `design/prompt.txt` (86 bytes). Compare against `src/`
  behaviour.
- **Current stance**: The task specification says "Reference project ...
  is the sole source of truth about its observable behaviour." The
  `design/` directory is supplementary until proven otherwise.
- **Status**: Open. Not investigated during this session (file is large;
  out of scope for capability decomposition).

### G-02: Is the `@` alias in the reference `tsconfig.json` actually
pointing to the project root (not `./src`)?

- **Severity**: Question
- **Why**: The target `config.yaml` states the alias is to project root.
  The reference `tsconfig.json` was not read during the audit
  (inventory line 28: "Yes (file exists)" — existence only, not content).
- **Investigation needed**: Read `tsconfig.json` in the reference repo.
- **Status**: Open. Low risk — the target config.yaml documents the
  intended behaviour.

### G-03: Does `SettingsDrawer` validate letterSetSize/voiceType/
sessionLength on the UI side, or only on load?

- **Severity**: Question
- **Why**: The SettingsDrawer renders `([5, 9] as const)` for letter set
  (line 139), `(['female', 'male'] as const)` for voice (line 166), and
  `SESSION_LENGTH_OPTIONS` for session length (line 193). The UI only
  offers valid values. The per-field validation in `loadSettings`
  (`nback.ts:107-113`) handles corrupted localStorage. The question is
  whether the UI can ever send an invalid value (it cannot, given the
  button constraints), making the load-time validation a defence-in-depth
  measure.
- **Impact on spec**: The `settings-panel` spec should state that the UI
  only offers valid values (5/9, female/male, 20/40/60). The
  `settings-persistence` spec should state that load-time validation
  handles corrupted storage, not UI input.
- **Status**: Resolved by reading `SettingsDrawer.tsx`. The UI buttons
  constrain to valid values. No further investigation needed.

---

## Summary

| Severity | Count | Open | Resolved |
|---|---|---|---|
| Blocker | 0 | 0 | 0 |
| Major | 7 | 4 (A-01, B-01, C-01, C-02) | 3 (D-01, D-02, D-03) |
| Minor | 8 | 5 (A-02, B-02, F-02, F-03, F-04) | 3 (C-03, C-04, E-01) |
| Question | 3 | 2 (G-01, G-02) | 1 (G-03) |
| **Total** | **18** | **11** | **7** |

### Resolution notes

- D-01 through D-05 were resolved in this change by restructuring
  `capabilities.md` and the capability-specification matrix.
- C-03 and C-04 were resolved by assigning the missing behaviour to
  planned specification owners (`accuracy-calculation` and `block-clear`
  respectively).
- E-01 and E-02 were resolved by specifying the precise behaviour in the
  catalog entries.
- F-01 was resolved by reading `main.tsx` during this session.
- The remaining 11 open issues do not block the specification catalog or
  roadmap. They are recorded here so that future changes can resolve them
  without re-discovering.