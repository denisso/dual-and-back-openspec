# Audit Decision Report: audit-reference-functionality

Decision record for the OpenSpec change
`openspec/changes/audit-reference-functionality/`. Produced on the branch
`change/audit-reference-functionality` (HEAD `9f93a58`, working tree clean).
Branch created 2026-12-24 from `app-bootstrap`; read-only investigation; no
files of the change, Reference project, `src/`, `add-app-bootstrap`, other
changes, or canonical specs were modified for this report. The report itself
is a new file in the change's `research/` directory.

---

## A. State of the change

- **Purpose**: corrected research/audit of the reference application
  (`~/reps/dual-and-back-stitch/`, sole source of truth for observable
  behaviour) and derivation of the specification plan: behavioral inventory
  -> 14 Product + 2 Technical capabilities -> dependency graph ->
  15-spec catalog -> roadmap Phases 0-5 -> definition-of-complete standard.
  Pure documentation. `skip_specs: true` in `.openspec.yaml`; no `specs/`
  directory in the change (consistent).
- **Git state**: change history `79119ad` (2026-12-20, corrected audit),
  `ac6ce36` (2026-12-21, capability decomposition), `2af0add` (2026-12-22,
  closure + plan validation; already on `main`), plus app-bootstrap ripple
  updates (2026-12-24). Branch HEAD `9f93a58`, clean working tree.
- **Files (18)**: standard artifacts `.openspec.yaml`, `proposal.md`,
  `design.md`, `tasks.md` (8 sections, 28 subtasks, all `[x]`; the only
  remaining line is the lifecycle follow-up "Archive the change after the
  audit documents are reviewed" - not an open research task), and 14
  research documents in `research/` (audit-issues, audit-closure-report,
  behavior-catalog, capabilities registry, capability-specification-matrix,
  implementation-roadmap (superseded), reference-domain-model,
  reference-inventory, specification-catalog, specification-coverage,
  specification-definition-of-complete, specification-dependencies,
  specification-roadmap, user-flows).
- **Delta specs**: none (declared `skip_specs: true`).
- **OpenSpec CLI**: not installed in this environment (no `openspec`
  binary, no npm package, no plugin implementation; only the hermes plugin
  catalog entry). `openspec --help`/`status`/`validate` could not be run and
  their syntax was not guessed. Structural validation was done by hand
  against the `spec-driven` schema declared in `config.yaml`:
  `.openspec.yaml` keys (`schema`, `created`, `skip_specs`) are valid,
  standard artifacts present, no `specs/` dir. The repo's only archived
  change (`archive/2026-12-16-domain-model/`) contains only standard
  artifacts and no research files, so **the behavior of `openspec archive`
  toward non-standard files could not be established**. No CLI version or
  archive rules could be read from an installed version.

## B. Reference audit results (verified against the real source)

Direct reading of `~/reps/dual-and-back-stitch/src/` confirmed the research
evidence: file sizes/line counts match (App.tsx 369, types/game.ts 51,
utils/nback.ts 125, Header 117, ActionBar 119, StimulusGrid 76,
SettingsDrawer 221, ProgressPanel 161, main.tsx 5, index.html 21,
vite.config.ts 44); `design/Dual_N-Back_Game.html` 49,921 bytes and
`prompt.txt` 86 bytes exist (A-01 corrected claim is true); key behaviours
match the cited lines (GamePhase idle/running/stopped/complete at game.ts:7;
independent 28% per-channel match at nback.ts:30-31; accuracy div-by-0 -> 100
at nback.ts:40-43; 80% audio-conditional threshold at App.tsx:115; per-field
merge validation at nback.ts:101-125; storage keys at nback.ts:14-15;
A/L/Escape + modifier suppression at App.tsx:276-291; 45%/interval-240/240ms
at App.tsx:192-200; 4 declared-but-unused deps confirmed by import grep).

Confirmed metrics:
- 14 Product Capabilities (CAP-002/003/004/005/006/007/008/009/010/011/012/
  015/016/017) + 2 Technical (TC-001 Bootstrap spec created, TC-002 not
  spec-tracked). Non-contiguous IDs are explained reclassifications
  (CAP-001->TC-001, CAP-014->TC-002, CAP-013 split into CAP-006/015/016/017).
- "68/68 behaviors have owners": true only in the owner-assignment sense
  (capability-specification-matrix maps all 68 rows of
  specification-coverage: 50 missing + 8 incomplete + 10 verified). It is
  NOT "68 specs exist": only domain-model (10 req) and app-bootstrap (8 req)
  are written; 13 catalog specs remain unwritten. The docs distinguish
  coverage from verification; the closure header "Covered 68" redefines
  covered as "has a planned owner" and is internally consistent.
- Zero behaviors without an owner: yes (matrix covers all 68).
- Zero dependency cycles: claimed via the tier argument in
  specification-dependencies.md (Tier 1->5 DAG, app-bootstrap isolated);
  no machine check performed; one stray "(parallel)" node in the ASCII
  graph is notation noise, not a cycle.
- READY FOR SPECIFICATION AUTHORING: consistent with the current project
  stage; Phase 0 is partially realized (domain-model exists, app-bootstrap
  spec created by `add-app-bootstrap`), Phases 1-5 remain plan-only.

New discrepancies found (doc-level, not previously recorded):
1. `research/user-flows.md:197` still says design/ "Not found in repo" -
   stale; contradicts reference-inventory §1.4, behavior-catalog §13 and
   audit-closure-report §2 (design/ exists, 49,921 bytes).
2. Mixed citation paths: 8 research docs cite `../app/src/...`, which does
   not resolve in this environment (reference is `../dual-and-back-stitch/`
   from the target repo root; no `app/` dir exists). Five docs use the
   corrected path. Content was verified against the real files; only the
   path strings are stale.
3. Dangling links from the canonical artifact: root
   `openspec/capabilities.md` "Related research: research/..." resolves only
   if `research/` lived at `openspec/research/` (it does not; it lives in
   the change dir). Already broken today and would stay broken after
   archive.
4. `research/implementation-roadmap.md` is superseded (10 capabilities:
   game-core, settings-persist, stats-history, ui-components, app-bootstrap;
   different dependency graph) and not marked as such; it contradicts the
   current 14+2 registry, the matrix and specification-roadmap. Most
   significant structural defect of the research set.
5. Cosmetic: audit-issues.md summary counts (7 Major listed with 9 IDs; 8
   Minor with 10 IDs); "13 additional entities" vs ~14 enumerated; missing
   §2.2 heading in specification-coverage.

## C. Preservation of research results

- The 14 research files are the ONLY copy of the specification plan
  (catalog, matrix, dependency graph, roadmap, definition-of-complete,
  closure report, issue registry). Root `openspec/capabilities.md` is a
  derived summary, not a copy.
- Already used by later work: `add-app-bootstrap` (proposal/design/tasks)
  cites the audit closure pass and TC-001; its canonical spec
  (`openspec/specs/app-bootstrap/spec.md`) is derived from the catalog's 8
  areas; root capabilities.md is a direct product of this change.
- At risk under archive: no evidence the archive command preserves
  non-standard files (the repo's single archive sample had none). If
  archive moves only standard artifacts, `research/` is orphaned or lost
  and the plan disappears from the active workspace with no copy anywhere.
  If it moves the whole dir, the docs survive under `archive/` but root
  capabilities.md links stay dangling and plan documents end up in a
  lifecycle container that future Phase 1-5 changes must cite.

## D. Recommendation

**RESTRUCTURE** (exactly one status).

The research is complete and verified (ARCHIVE is not wrong on completion
grounds), but archiving as-is risks losing the only copy of the plan
documents (no evidence the CLI keeps non-standard files) and would merely
conserve the documented defects (stale user-flows §6 line, 8 stale
`../app/` path citations, superseded implementation-roadmap without a
marker, dangling research/ links from root capabilities.md). KEEP ACTIVE is
not needed: no open research tasks remain (the archive line in tasks.md is
a lifecycle follow-up, not an open requirement).

Restructure plan (requires approval, not executed):
1. Move `openspec/changes/audit-reference-functionality/research/` ->
   `openspec/research/` (the path root capabilities.md already assumes).
   Keep all 14 files; mark or remove `implementation-roadmap.md` as
   superseded by `specification-roadmap.md` (2026-12-22) - removal only
   with approval.
2. Fix `../app/src/...` citations -> `../dual-and-back-stitch/src/...` in
   the 8 affected docs (or one shared "Paths" note).
3. Fix `user-flows.md:197` (design/ exists; corroborating subset).
4. Update root `openspec/capabilities.md` "Related research" links to
   `research/...` (resolves after the move).
5. Keep the change's standard artifacts (`.openspec.yaml`, proposal,
   design, tasks) in the active dir until archiving.
6. After approval: run `openspec archive audit-reference-functionality`
   (the archive step itself requires explicit approval and was not run).
7. Re-verify link integrity from `openspec/specs/`, `openspec/capabilities.md`
   and `add-app-bootstrap/` after the move. IDs (CAP-xxx/TC-xxx, behavior
   rows, spec names) do not change - traceability is preserved.

## E. Next actions (in order)

1. Done: branch `change/audit-reference-functionality` created at `9f93a58`,
   clean; full audit and source verification done (this report).
2. Pending approval: the restructure plan (file move, superseded marker,
   path fixes, link updates).
3. Pending approval: install the OpenSpec CLI (or a sandbox archive
   experiment on a throwaway copy) to establish archive behavior with
   non-standard files empirically.
4. Pending approval: `openspec archive audit-reference-functionality`
   (forbidden without separate approval).
5. Never without approval: commit/merge of any change to `src/`,
   `add-app-bootstrap`, canonical specs, other changes; deletion of research
   documents; file moves.

**Final status: READY FOR DECISION.** All facts are gathered (18-file
inventory, 68 behavior / 14+2 capability / DAG / roadmap verification
against the real reference source, usage and link analysis, archive
evidence limits). The one unestablished fact - empirical archive behavior -
cannot be obtained without the CLI and cannot be tested on the live change
under the task constraints; it does not block the RESTRUCTURE decision.
The decision to archive remains with the reviewer.

---

## File inventory (as audited)

| File | Purpose | Status | Keep |
|---|---|---|---|
| `.openspec.yaml` | schema spec-driven, created 2026-12-19, skip_specs: true | valid | Yes |
| `proposal.md` | motivation and scope of the corrected audit | complete | Yes |
| `design.md` | research-in-change-dir decision, evidence format, capability map | complete | Yes |
| `tasks.md` | 8 sections x 28 subtasks, all checked; archive as follow-up | complete | Yes |
| `research/audit-issues.md` | 18 issues, all closed (16 resolved, 1 accepted) | closed | Yes |
| `research/audit-closure-report.md` | closure: 68/68 owned, 0 cycles, READY | closed | Yes |
| `research/behavior-catalog.md` | behavioral rules/state machine/timing/edge cases | source-verified | Yes |
| `research/capabilities.md` | 14+2 registry (copy of root capabilities.md summary) | consistent | Yes |
| `research/capability-specification-matrix.md` | CAP->spec owner mapping of all 68 behaviors | current (TC-001) | Yes |
| `research/implementation-roadmap.md` | superseded early decomposition (10 capabilities) | SUPERSEDED | No (mark/remove) |
| `research/reference-domain-model.md` | spec-vs-source: 10 req verified, 13-14 entity gaps | source-verified | Yes |
| `research/reference-inventory.md` | module/deps/entry-point inventory, design/ | source-verified | Yes |
| `research/specification-catalog.md` | 15 specs (1 existing + 13 planned + app-bootstrap) | current | Yes |
| `research/specification-coverage.md` | 50 missing / 8 incomplete / 10 verified | closed | Yes |
| `research/specification-definition-of-complete.md` | 12 conditions + 13-item checklist | defined | Yes |
| `research/specification-dependencies.md` | Tier 1-5 DAG, 14 explanations, zero cycles | reasoned | Yes |
| `research/specification-roadmap.md` | Phases 0-5, completion criteria | current | Yes |
| `research/user-flows.md` | game/settings/response/persistence flows | verified; §6 line stale | Yes (fix §6) |