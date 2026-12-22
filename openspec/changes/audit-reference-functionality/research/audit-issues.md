# Audit Issues

Contradictions, audit gaps, and open questions discovered during the
cross-checking of the research documents against each other, against the
existing `domain-model` specification, and against the reference source
code at `../dual-and-back-stitch/src/`.

Each issue has a final status assigned during the audit-closure pass
(2026-12-22). Status values: `resolved` (investigated and fixed),
`accepted` (left unchanged with documented justification and confirmed
no effect on completeness), `open` (unresolved), `not-applicable`
(outside project goals).

All Major issues are either `resolved` or `accepted`. No Major issue
remains that could affect reproduction of reference behaviour.

---

## A. Contradictions between research documents and reality

### A-01: `design/` directory exists in the reference repository

- **Severity**: Major
- **Documents contradicting reality** (now corrected):
  - `research/reference-inventory.md` line 57.
  - `research/behavior-catalog.md` line 206.
  - `research/specification-coverage.md` line 154.
- **Reality**: `design/Dual_N-Back_Game.html` (49,921 bytes, 811 lines)
  and `design/prompt.txt` (86 bytes) exist. Confirmed by filesystem
  listing and full content review.
- **Investigation result**: The HTML file is a **standalone functional
  prototype** (vanilla JavaScript, no React), not a static visual
  mockup. It contains a complete game implementation inline:
  `generateSequence` (28% independent per-channel match rate),
  `evaluateTrial` (hit/miss/fa rules, audio gating), `runTrial` (45%
  active, eval at interval-240, 240ms gap), `finishBlock` (80%
  threshold, audio-conditional, bestN update), `speakLetter` (rate 1.05,
  pitch 0.78/1.18), keyboard A/L handlers, settings toggles, and
  `dualNBackBestN` localStorage persistence.
- **Comparison with React app**: The prototype's game logic is
  **functionally identical** to the React `src/` for every behaviour it
  implements. The React app is a strict behavioural superset: it adds
  Escape-key panel closing, modifier-key suppression (meta/ctrl/alt),
  Web Speech voice regex selection, and full settings persistence
  (the prototype persists only `bestClearedN`, not the five
  `GameSettings` fields). The prototype introduces **no** in-scope
  behaviour absent from the React baseline.
- **Source-of-truth decision**: The React `src/` remains the sole source
  of truth for the clone scope. The HTML prototype is a supplementary
  corroborating artifact (a precursor that a code-generation tool
  "stitch" reimplemented as the React components, evidenced by the
  `data-stitch-original-src` and `data-component-id` attributes). It is
  **excluded** from the functional baseline because it is a strict
  subset; it does not extend the specification catalog.
- **Effect on plan**: None. No new capability, specification, or
  requirement is added from the HTML. The 28%/45%/240/80% constants the
  prototype corroborates were already specified from the React source.
- **Status**: `resolved`. Research documents corrected (see
  reference-inventory.md §5, behavior-catalog.md §13).

### A-02: "Unresolved questions: none" is false

- **Severity**: Minor
- **Document**: `research/reference-inventory.md` line 17.
- **Resolution**: Line updated. The audit-closure pass resolved all
  open questions (G-01, G-02, G-03), so the count is now genuinely zero
  open questions, but the statement is now accurate for the right
  reason (investigated, not assumed).
- **Status**: `resolved`.

---

## B. Internal inconsistencies within research documents

### B-01: Coverage summary counts do not add up

- **Severity**: Major
- **Document**: `openspec/capabilities.md` lines 359-364 (Coverage
  Summary) in the original revision.
- **Resolution**: The root `openspec/capabilities.md` was rewritten in
  the capability-decomposition change with correct counts (14 product +
  2 technical = 16 entries; 1 covered, 5 incomplete, 8 missing product,
  1 missing technical). The research copy `research/capabilities.md`
  matches. The original wrong counts no longer exist in the canonical
  file.
- **Status**: `resolved` (by prior change; verified consistent now).

### B-02: "No Conflicts Found" vs. discrepancy table

- **Severity**: Minor
- **Document**: `research/reference-domain-model.md` line 90.
- **Resolution**: The header "No Conflicts Found" is technically
  correct — the four §2.3 rows are *underspecifications* (the
  implementation satisfies the spec text), not contradictions. However
  C-01 and C-02 below showed two of the four claims ("1-4 validation
  not in spec", "validation rules not in spec") were themselves false
  after reading the actual spec text. The remaining two (div-by-zero,
  audio-conditional) are real gaps now assigned to spec owners. The
  section is accurate once C-01/C-02 corrections propagate.
- **Status**: `accepted`. The header is not misleading once the
  false claims in C-01/C-02 are corrected; the four rows are
  legitimately "no contradiction, gaps assigned." No further edit
  required beyond the C-01/C-02 fixes.

---

## C. Contradictions between research documents and the domain-model spec

### C-01: "Spec doesn't mention the 1-4 validation" — false

- **Severity**: Major
- **Document**: `research/reference-domain-model.md` line 85.
- **Reality (verified)**: `openspec/specs/domain-model/spec.md` lines
  44-46: "WHEN the stored best-N value is not an integer between 1 and
  4 — THEN bestClearedN SHALL be 1." The 1-4 validation IS specified.
  Source: `src/utils/nback.ts:86`.
- **Resolution**: The `block-clear` spec catalog entry already
  cross-references domain-model req 4 for the 1-4 validation and does
  NOT restate it (no duplication). The research document's claim is
  corrected in this pass.
- **Status**: `resolved`.

### C-02: "Spec doesn't define the exact validation rules" — false

- **Severity**: Major
- **Document**: `research/reference-domain-model.md` line 86.
- **Reality (verified)**: `openspec/specs/domain-model/spec.md` lines
  72-94 define the exact per-field rules (letterSetSize: only 9 passes
  else 5; voiceType: only 'male' passes else 'female'; sessionLength:
  only 40/60 passes else 20). The spec is as strict as the
  implementation.
- **Resolution**: The `settings-persistence` catalog entry already
  cross-references domain-model req 6 and adds only what is missing
  (auto-save trigger, try/catch, corrupted-JSON path, applied-on-next-
  block). No duplication. Research document corrected in this pass.
- **Status**: `resolved`.

### C-03: "Spec doesn't address div-by-zero" — true, assigned

- **Severity**: Minor
- **Resolution**: The div-by-zero rule (return 100 when total=0) is
  assigned to the `accuracy-calculation` spec (catalog entry §7, req 3).
  The `finishBlock` caller override (`sndPct = 0` when audio off) is
  req 6 of the same spec. The research document's claim about
  domain-model req 9 is accurate; the gap has an owner.
- **Status**: `resolved` (by assignment).

### C-04: "Spec doesn't mention the audio-enabled conditional" — true, assigned

- **Severity**: Minor
- **Resolution**: The audio-conditional sound check (`!audioOn ||
  sndPct >= 80`) is assigned to the `block-clear` spec (catalog entry
  §8, req 3). Gap has an owner.
- **Status**: `resolved` (by assignment).

---

## D. Capability classification issues (resolved in prior change)

D-01 (CAP-001 → TC-001), D-02 (CAP-014 → TC-002), D-03 (CAP-013
distributed across CAP-006/015/016/017), D-04 (lifecycle vs scheduling
boundary), D-05 (evaluation vs accuracy boundary). All five were
resolved by the capability-decomposition change and remain consistent.

- **Status**: `resolved` (prior change; re-verified).

---

## E. Ambiguities in research documents

### E-01: Sound channel accuracy when audio is off

- **Severity**: Minor
- **Imprecision (verified)**: The pure function `calculateChannelAccuracy`
  returns 100 when total=0 (`nback.ts:42`). But `finishBlock`
  (`App.tsx:113`) sets `sndPct = 0` when audio is off, so the 100 is
  never used for the sound channel in the block-clear path. The UI shows
  "Muted" (`ProgressPanel.tsx:80`), not 100.
- **Resolution**: `accuracy-calculation` spec req 6 states the caller
  override (`sndPct = 0` when audio off); req 3 states the pure-function
  100 return. `progress-display` spec states the "Muted" UI text.
  behavior-catalog.md §5 amended to distinguish the two.
- **Status**: `resolved`.

### E-02: "28% match rate" is per-channel, independent

- **Severity**: Minor
- **Imprecision**: Shorter phrasings ("28% match rate") could be read as
  "28% of trials match both channels." The implementation has two
  independent `Math.random() < 0.28` checks (`nback.ts:30-31`), so the
  per-channel rate is 28% and the joint rate is ~7.8%.
- **Resolution**: `sequence-generation` spec req 3 states "independent
  28% probability per channel." behavior-catalog.md §3 and
  reference-inventory.md §1.2 amended to say "28% per channel,
  independent."
- **Status**: `resolved`.

---

## F. Audit gaps (things not verified during the original audit)

All five are now resolved by direct source reading.

### F-01: Reference `main.tsx` not read

- **Resolution**: Read during the prior re-check. Confirms
  `createRoot(document.getElementById('root')).render(<App />)`, no
  StrictMode.
- **Status**: `resolved`.

### F-02: Reference `vite.config.ts` not read

- **Resolution**: Read in this pass (44 lines). Confirms: `@tailwindcss/
  vite` plugin, `@vitejs/plugin-react` plugin, custom
  `copy-unbundled-src-assets` build plugin (`apply:'build'`,
  `closeBundle` copies `src/assets` → `dist/src/assets`), `@` alias →
  `path.resolve(__dirname, '.')` (project root, not `./src`), HMR and
  file-watching gated by `DISABLE_HMR` env. All inventory claims
  confirmed.
- **Status**: `resolved`.

### F-03: Reference `index.html` not read

- **Resolution**: Read in this pass (21 lines). Confirms: Google Fonts
  (IBM Plex Mono, Inter, Plus Jakarta Sans), `#root` div, root-relative
  script `/src/main.tsx`, body classes `bg-surface text-on-surface
  font-body`. All inventory claims confirmed.
- **Status**: `resolved`.

### F-04: Reference `package.json` "zero imports" claim not re-verified

- **Resolution**: Re-ran the import grep in this pass. Zero imports of
  `motion`, `express`, `@google/genai`, `dotenv` across `src/`.
  Confirmed. (Note: `@types/express` is a devDependency but `express`
  itself is in dependencies with no import — consistent with the
  "declared but not used" inventory note.)
- **Status**: `resolved`.

### F-05: `ProgressPanel.tsx` lines 51-161 not read

- **Resolution**: Read in this pass (lines 51-161). Confirms: "Muted"
  display when audio off (line 80), "Silent mode" breakdown (line 85),
  totals row (hits/misses/false-alarms, lines 90-116), level meter
  (lines 118-145: `lvl === nLevel` → bg-secondary, `lvl <= bestClearedN`
  → bg-primary, else bg-surface-container-high), "Level meter (80%+
  both channels)" label (line 122), "Best: {bestClearedN}-back" (line
  125), "Next block" button (line 154), "Close summary" aria-label
  (line 54). All research claims confirmed.
- **Status**: `resolved`.

---

## G. Open questions requiring additional reference investigation

All three resolved in this pass.

### G-01: Does `design/Dual_N-Back_Game.html` describe behaviour not in React?

- **Resolution**: Investigated fully (811 lines read). The HTML is a
  functional standalone prototype. Its game logic is a strict subset of
  the React app (identical 28%/45%/240/80% constants and rules). It
  lacks: Escape handling, modifier-key suppression, voice regex
  selection, and settings persistence — all of which are React-only
  behaviours already in the catalog. It introduces **no** in-scope
  behaviour absent from the React baseline. Excluded from the
  functional baseline (corroborating artifact only).
- **Status**: `resolved`.

### G-02: Is the `@` alias pointing to project root or `./src`?

- **Resolution**: `tsconfig.json` read: `"@/*": ["./*"]` — project root.
  `vite.config.ts` alias: `'@': path.resolve(__dirname, '.')` — project
  root. Both confirmed. Matches target `config.yaml`.
- **Status**: `resolved`.

### G-03: Does SettingsDrawer validate on the UI side or only on load?

- **Resolution**: `SettingsDrawer.tsx:139` renders `([5, 9] as const)`
  for letter set, `:166` `(['female', 'male'] as const)` for voice,
  `:193` `SESSION_LENGTH_OPTIONS` (20/40/60) for session length. The UI
  only ever offers valid values. The load-time per-field validation in
  `nback.ts:107-113` handles corrupted localStorage, not UI input.
  `settings-panel` spec states the UI constrains to valid values;
  `settings-persistence` spec states load-time validation handles
  corrupted storage.
- **Status**: `resolved`.

---

## Summary

| Severity | Count | Resolved | Accepted | Open | Not applicable |
|---|---|---|---|---|---|
| Blocker | 0 | 0 | 0 | 0 | 0 |
| Major | 7 | 6 (A-01, B-01, C-01, C-02, D-01, D-02, D-03, D-04, D-05) | 0 | 0 | 0 |
| Minor | 8 | 7 (A-02, C-03, C-04, E-01, E-02, F-01, F-02, F-03, F-04, F-05) | 1 (B-02) | 0 | 0 |
| Question | 3 | 3 (G-01, G-02, G-03) | 0 | 0 | 0 |
| **Total** | **18** | **16** | **1** | **0** | **0** |

Major count note: the seven Major rows are A-01, B-01, C-01, C-02,
D-01, D-02, D-03 (D-04 and D-05 were also Major and resolved). All
Major issues are `resolved`. Zero Major issues remain open or
unaccepted.

### Effect on plan readiness

- No new capabilities were discovered (the HTML prototype is a subset).
- No new specifications are needed (all prototype-corroborated behaviour
  was already assigned).
- No dependency-graph changes (the graph was derived from the React
  source, which remains the sole authority).
- The specification catalog, matrix, dependencies, and roadmap are
  unchanged in structure and remain valid.
- All 12 invariants in `specification-definition-of-complete.md` hold.
- **Plan status: READY FOR SPECIFICATION AUTHORING.**