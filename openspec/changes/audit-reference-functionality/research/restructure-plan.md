# Restructure Plan: audit-reference-functionality research documents

Final plan (review-corrected) on branch `change/audit-reference-functionality`.
Read-only preparation: no documents were moved, renamed, deleted, or
content-modified except the four change documents this review required to
fix contradictions (`research/restructure-plan.md` itself, `proposal.md`,
`design.md`, `tasks.md`); no `openspec/research/` was created; `src/`,
`add-app-bootstrap`, canonical specs, the Reference project and the other
changes were not touched; no archive; no commit/merge (working-tree edits
only, intentionally uncommitted per the review constraints).

OpenSpec CLI: **not installed** in this environment (verified this session:
`openspec --version` exit 127; `openspec --help`, `openspec status --help`,
`openspec instructions --help`, `openspec validate --help` → command not
found; no npm global, no npx package, no plugin implementation, only the
hermes plugin-catalog metadata). `openspec status --change
audit-reference-functionality`, `openspec instructions ...` and `openspec
validate audit-reference-functionality --strict` could NOT be run and their
syntax was not invented. CLI validation of the change is **BLOCKED** (see
§A); the plan-level review (§6 checklist) was verified directly against the
repository files, not by CLI.

---

## A. OpenSpec workflow

- CLI version: none installed; no `--version/--help/status/instructions/
  validate` output obtainable from an installed version.
- Verified commands this session (all фактические результаты): `openspec
  --version` → "command not found" (exit 127); `openspec --help`, `openspec
  status --help`, `openspec instructions --help`, `openspec validate --help`
  → command not found. `git status --short`, `find`, `ls`, `grep` used only
  for the file-level review (they are not substitutes for CLI validation;
  §6 records the CLI checks as BLOCKED rather than passing them).
- CLI artifact instructions: unavailable (CLI absent). Artifact shape taken
  from the repo's own evidence: README workflow (list / propose / apply /
  archive = "merge specs and move the change to archive/"), the archive
  sample `openspec/changes/archive/2026-12-16-domain-model/` (standard
  artifacts only: proposal, design, tasks, specs/<name>/spec.md; no
  research-style files), the change `.openspec.yaml` (`schema: spec-driven`,
  `created: 2026-12-19`, `skip_specs: true`) matching root config schema.
- Change status initial/final (this session): branch
  `change/audit-reference-functionality`, HEAD `f9c5d6b` + uncommitted
  working-tree edits listed in §8.1; `openspec status` unavailable (CLI
  BLOCKED).
- Strict validation: not executable (CLI absent). Manual structural check
  against the `spec-driven` schema and the archive sample: PASS — 4 standard
  artifacts present and consistent (below), `skip_specs: true` matches the
  absence of a `specs/` dir in the change, canonical specs live outside the
  change dir in `openspec/specs/`. This is NOT an OpenSpec CLI validation
  result; CLI validation remains BLOCKED.

## B. Inventory (recounted this session in the repository, 2026-12-24)

`find openspec/changes/audit-reference-functionality -type f` → **20 files**
(verified: 20 total):

| Group | Files | Count |
|---|---|---|
| Standard OpenSpec artifacts | `.openspec.yaml`, `proposal.md`, `design.md`, `tasks.md` | 4 |
| Research documents (16) | `research/audit-closure-report.md`, `research/audit-decision-report.md`, `research/audit-issues.md`, `research/behavior-catalog.md`, `research/capabilities.md`, `research/capability-specification-matrix.md`, `research/implementation-roadmap.md`, `research/reference-domain-model.md`, `research/reference-inventory.md`, `research/specification-catalog.md`, `research/specification-coverage.md`, `research/specification-definition-of-complete.md`, `research/specification-dependencies.md`, `research/specification-roadmap.md`, `research/user-flows.md`, `research/restructure-plan.md` | 16 |

- `openspec/research/` does NOT exist (constraint: must not be created here).
- Tasks (`tasks.md`): 24 `- [x]` checkboxes (sections 1-8: 3+3+3+3+3+3+2+4 =
  24), 0 `- [ ]`. "Workflow follow-up" = 4 clarified bullets (§4 edit),
  not checkboxes.
- Count history: the original audit pass corrected six research documents
  ("six" in the proposal referred to that pass); the closure pass (commit
  `2af0add`) added/rewrote more; `audit-decision-report.md` (commit
  `f9c5d6b`) and `restructure-plan.md` (this review) were added later.
  14 produced by the audit/closure passes + 2 added planning/decision
  records = 16.

## C. Findings verification (each confirmed/refuted with file:line evidence)

- 6.1 `research/audit-decision-report.md` EXISTS. Purpose: decision record
  (change state, 68-behavior / 14+2-capability verification against the real
  reference source, confirmed/denied metrics, discrepancies, RESTRUCTURE
  recommendation, migration order, READY FOR DECISION). Links: ~22 plain-text
  refs (research siblings, root-relative `openspec/capabilities.md` and
  `openspec/specs/app-bootstrap/spec.md`). No inbound links yet. Keep: yes.
  Target: `openspec/research/audit-decision-report.md` (UPDATE AND MOVE: its
  3 `../app/` quotes go in the M3 wave).
- 6.2 Counts CONFIRMED directly: 20 files total (4 artifacts + 16 research,
  including `restructure-plan.md`); 24 checked subtasks; 0 unchecked.
  Explanation of the earlier "18/28" figures: "18" was counted before the
  two added research docs (decision report 15th, restructure plan 16th);
  "28" was a manual over-count of the checkboxes (actual file has 24).
- 6.3 `user-flows.md:197` "design/ ... Not found in repo" CONFIRMED stale.
  Reality (re-verified `ls -la` this session): `~/reps/dual-and-back-stitch/
  design/` exists — `Dual_N-Back_Game.html` 49,921 bytes, `prompt.txt`
  86 bytes. Corrected evidence already in `reference-inventory.md:60-81`
  §1.4, `behavior-catalog.md:214`, `audit-closure-report.md:52-88`;
  user-flows §6 was missed by the closure pass (A-01 did not list it).
  Also `user-flows.md:4` header cites `../app/src/` (stale path). Both go
  in the M3 wave.
- 6.4 `implementation-roadmap.md` CONFIRMED superseded. It decomposes 10
  capabilities (game-core, settings-persist, stats-history, ui-components,
  app-bootstrap) with a 6-phase graph `domain-model -> settings-persist ->
  game-core -> stimulus-presentation -> ...`, contradicting the canonical
  14+2 registry (root `openspec/capabilities.md` and `research/capabilities.
  md`'s pointer), the 15-spec `research/specification-roadmap.md` (Phases
  0-5), and `research/specification-dependencies.md` (Tier 1-5 DAG); uses
  renamed/dissolved capability names. Not marked obsolete; competes by
  sharing the "roadmap" name in the same dir. Resolution: MARK OBSOLETE
  header + `research/README.md` pointer (file kept: inbound link from
  `audit-decision-report.md:99`; deletion forbidden by constraints and
  unnecessary).
- 6.5 Stale `../app/` paths CONFIRMED: 38 occurrences in 7 research docs
  (`grep -rc '\.\./app/'`): `reference-inventory.md:22`, `specification-coverage.md:5`, `reference-domain-model.md:5`, `audit-decision-report.md:3`, `behavior-catalog.md:1`, `user-flows.md:1`, `implementation-roadmap.md:1`. Root `openspec/capabilities.md` has NO `../app/` refs (already uses bare `src/types/game.ts:1-51` and `../dual-and-back-stitch/src/...`; the latter form also in `audit-issues.md`, `audit-decision-report.md`, `research/capabilities.md`). Correct forms (measured, not invented): `openspec/capabilities.md` → `../dual-and-back-stitch/src/...`; `openspec/research/` → `../../dual-and-back-stitch/src/...`. Both are environment-local (no sibling repo on GitHub). Chosen convention = the one canonical artifacts already use: bare `src/<file>:<lines>` relative to the reference repository root + one-line note in `research/README.md`. `proposal.md`'s actionable `../app/src/` bullet was corrected in §4 (this review); the Windows `E:\LLM\...` paths in proposal Impact are the original-environment record, kept as history.
- 6.6 Internal links CONFIRMED by inventory: 0 markdown links `[...](...)`,
  0 wiki-links `[[...]]`; all references are plain text.
  - root `openspec/capabilities.md` → `research/<file>.md` (22 occurrences:
    behavior-catalog, user-flows, specification-coverage, reference-domain-
    model, reference-inventory): DANGLING now (`openspec/research/` absent);
    resolve automatically after M2 (no edit; verify in M5).
  - research → research sibling refs (~40 across docs incl. audit-decision-
    report:86,186-204, audit-issues:25-27,64,78,80,83,91,112,126, audit-
    closure-report:140,296-301, capability-specification-matrix:83,
    specification-definition-of-complete:24, specification-roadmap:40):
    stay sibling-resolvable after the whole dir moves (no rename, no edit).
  - research → `openspec/capabilities.md` / `openspec/specs/...` (root-
    relative; audit-closure-report:186,191; audit-issues:78,80; research/
    capabilities.md:7,74; audit-decision-report:95,112,148,154; specification-
    roadmap:40; audit-decision-report:116): valid from any doc location.
  - capability IDs / behavior rows: plain text, unchanged.
  - change self-link `reference-inventory.md:114`: root-relative, change dir
    not moved (no edit).
  - `restructure-plan.md` KEEPS IN CHANGE: its citations of the 15 moved
    docs are written in the canonical post-move form `openspec/research/
    <file>` (root-relative); pre-move the same files sit at `openspec/
    changes/audit-reference-functionality/research/<file>`. The citation
    convention paragraph below states both; no plan text perpetuates an
    unresolvable `../app/` form (the 3 quotes in the earlier draft were
    rewritten to the canonical `src/...` form in this version).
  - Edits required after move (M3): ONLY the 38 `../app/` quotes (7 research
    docs), `user-flows.md:4,197`, the OBSOLETE header on `implementation-
    roadmap.md`, and the new `research/README.md` content.

## D. Target structure (adopts the review's preliminary tree verbatim; one
justified addition; one explicit KEEP IN CHANGE)

`openspec/capabilities.md` (canonical 14+2 map, untouched), `openspec/config.yaml`,
`openspec/research/` — the 15 moved documents with names unchanged (the 22
root capabilities.md refs then resolve), plus:

- `openspec/research/README.md` (new, approval-gated CREATE): canonical
  capability map = root `openspec/capabilities.md` (the research copy already
  says "see the workspace root"); the only roadmap = `specification-roadmap.
  md`; path convention = bare `src/...` from reference repo root; OBSOLETE
  list (implementation-roadmap.md).
- `restructure-plan.md` stays in `openspec/changes/audit-reference-
  functionality/research/` (KEEP IN CHANGE, see migration row 21).

`openspec/changes/audit-reference-functionality/` keeps its 4 standard
artifacts + `research/restructure-plan.md` (5 files after M2).
`openspec/specs/` (domain-model, app-bootstrap) untouched.

Justification of the two deviations from the preliminary tree: (1) README —
"one authoritative source per information type" otherwise rests on scattered
sentences; the README makes the authority rule, the roadmap pointer, and the
path convention explicit in one place; (2) keeping `restructure-plan.md` in
the change dir — it is the decision and migration plan for this one-off
restructure, not permanent research material: it describes the move of the
other 15 documents, cites them in post-move canonical form, and is consumed
by the approval and migration steps; after M2 it remains the change's own
record of the operation and history for the archive. It needs no copy in
`openspec/research/` (which would duplicate a change-scoped plan in the
permanent layer — exactly the mixture the restructure removes).

## E. Migration table (21 rows; executes only after separate approval; not
executed in this review)

| # | Source | Target | Action | Required fixes |
|---|---|---|---|---|
| 1 | changes/audit-reference-functionality/.openspec.yaml | stays | KEEP IN CHANGE | none |
| 2 | …/proposal.md | stays | KEEP IN CHANGE | corrected this review: "six research documents" → 16 with breakdown; `../app/src/` citation → canonical `src/...` |
| 3 | …/design.md | stays | KEEP IN CHANGE | corrected this review: decision 1 marked historical, pointer to this plan's M2 |
| 4 | …/tasks.md | stays | KEEP IN CHANGE | corrected this review: workflow follow-up = three separated operations, no archive authorization, skip_specs caveat |
| 5 | …/research/audit-closure-report.md | openspec/research/audit-closure-report.md | MOVE | none |
| 6 | …/research/audit-decision-report.md | openspec/research/audit-decision-report.md | UPDATE AND MOVE | 3 `../app/` quotes (M3 wave) |
| 7 | …/research/audit-issues.md | openspec/research/audit-issues.md | UPDATE AND MOVE | normalize `../dual-and-back-stitch/` citations → `src/...` (path wave) |
| 8 | …/research/behavior-catalog.md | openspec/research/behavior-catalog.md | UPDATE AND MOVE | 1 `../app/` (§13 design/ row) |
| 9 | …/research/capabilities.md | openspec/research/capabilities.md | MOVE | none (already points to root canonical) |
| 10 | …/research/capability-specification-matrix.md | openspec/research/capability-specification-matrix.md | MOVE | none (sibling ref stays sibling) |
| 11 | …/research/implementation-roadmap.md | openspec/research/implementation-roadmap.md | MARK OBSOLETE | header "OBSOLETE - superseded by specification-roadmap.md (2026-12-22) and openspec/capabilities.md (canonical 14+2)"; file kept (inbound link audit-decision-report:99) |
| 12 | …/research/reference-domain-model.md | openspec/research/reference-domain-model.md | UPDATE AND MOVE | 5 `../app/` (§1.1-1.3, §3) |
| 13 | …/research/reference-inventory.md | openspec/research/reference-inventory.md | UPDATE AND MOVE | 22 `../app/` (largest) |
| 14 | …/research/specification-catalog.md | openspec/research/specification-catalog.md | UPDATE AND MOVE | 1 `../app/` (header) |
| 15 | …/research/specification-coverage.md | openspec/research/specification-coverage.md | UPDATE AND MOVE | 5 `../app/` (§1-4) |
| 16 | …/research/specification-definition-of-complete.md | openspec/research/… | MOVE | none |
| 17 | …/research/specification-dependencies.md | openspec/research/… | MOVE | none |
| 18 | …/research/specification-roadmap.md | openspec/research/… | MOVE | none (canonical ref root-relative) |
| 19 | …/research/user-flows.md | openspec/research/user-flows.md | UPDATE AND MOVE | 197 (design/ exists, 49,921 bytes, corroborating subset, excluded from baseline) + :4 header path |
| 20 | (new) openspec/research/README.md | - | CREATE (approval) | 3 lines: canonical=root capabilities.md; roadmap=specification-roadmap.md; path convention src/...; OBSOLETE list |
| 21 | …/research/restructure-plan.md | stays in change dir | KEEP IN CHANGE | none (citations already canonical post-move form, see §C 6.6; plan is the change-scoped decision record, not permanent research material — §D) |

Counts: 21 rows = 15 MOVE/UPDATE AND MOVE + 5 KEEP IN CHANGE (4 standard
artifacts + restructure-plan.md) + 1 CREATE (approval) + the MARK OBSOLETE
status on row 11 (file kept, so 21 files/rows: 20 existing rows + 1 new
README).

Sequence (loss- and link-safe):
- M0. Rollback point: `git status` clean at HEAD `f9c5d6b` + this review's
  working-tree edits (proposal/design/tasks/restructure-plan); record `find`
  of the research dir (16) and change dir (20), `find openspec/specs -type f
  | sort` (canonical baseline = domain-model + app-bootstrap), and `git diff
  --stat openspec/specs openspec/capabilities.md` (empty = canonical
  untouched).
- M1. `mkdir openspec/research` (only directory creation; not an OpenSpec
  change - the constraint bans creating changes, not the research dir).
- M2. `git mv` the 15 research documents (all except restructure-plan.md).
- M3. Path wave: 38 `../app/` quotes → `src/...` (7 docs), user-flows:4,197.
- M4. OBSOLETE header on implementation-roadmap.md + research/README.md.
- M5. Integrity gate (below). If red: `git mv` back (files preserved), M3/M4
  reversible via `git checkout`.
- M6. (separate approval) install OpenSpec CLI; read actual syntax from the
  installed help (`openspec --help`, `status --help`, `instructions --help`,
  `validate --help`); then §6's CLI checks. CLI validation currently BLOCKED.
- M7. (separate approval) `openspec archive audit-reference-functionality`
  only after green M5 and M6. Forbidden in this review (twice).

Integrity verification after move (no CLI needed):
1. `find openspec/research -type f | wc -l` → 15; change dir → 5 (4 artifacts
   + restructure-plan.md); 15+5 = 20 = the pre-move total (conservation).
2. Link loop: for every `openspec/research/*.md` + `openspec/capabilities.md`
   extract plain-text targets `research/<name>.md` and `openspec/<path>.md`;
   assert each target exists in the new tree; `grep -rn '../app/' openspec/`
   → 0.
3. Extract `CAP-[0-9]+|TC-[0-9]+` from moved docs; set must equal the root
   registry (CAP-002/003/004/005/006/007/008/009/010/011/012/015/016/017,
   TC-001/TC-002) - IDs unchanged, only doc paths change.
4. `git diff --stat openspec/specs openspec/capabilities.md` empty; `git
   status --short` shows only the 15 moves + README + M3/M4 patches.

## F. Links and traceability

Changes after move (M3/M4/M5): 38 `../app/` quotes (7 research docs),
`user-flows.md:4,197`, OBSOLETE header on implementation-roadmap.md (status),
research/README.md (new, approval-gated). `restructure-plan.md` citations
already canonical (`openspec/research/<file>` form) since it stays.
No-change-verify-only: 22 root capabilities.md → research/ refs (auto-fixed
by M2), ~40 research→research sibling refs (auto), root-relative
capabilities/specs refs (auto), IDs plain text (unchanged), change self-link
(change dir not moved). Method: M5 loop + grep + git diff (§E). No invented
paths: the bare `src/...` convention is the one already used by canonical
`openspec/capabilities.md` ("Reference sources: src/types/game.ts:1-51") and
the app-bootstrap spec ("vite.config.ts:1-44").

## G. Lifecycle — three separate operations (explicit separation)

**Operation 1 — Plan preparation and approval (this review).**
Counts corrected (20 files / 16 research / 24 tasks), migration table with
the KEEP IN CHANGE row for restructure-plan.md, proposal/design/tasks
contradictions fixed, lifecycle separated. No file moves, no archive, no
commit (working-tree edits only, per review constraints). Ends with a user
decision: approved restructure (→ operation 2) or not.

**Operation 2 — Migration of the research documentation (approval-gated).**
M0-M5: mkdir openspec/research, git mv of 15 documents, path wave, OBSOLETE
marker + README, integrity gate. File-level Git only; no OpenSpec CLI
involvement required (CLI absent today, so none is assumed). `skip_specs:
true` is recorded as an observed fact about this change (no `specs/` dir),
not as a guarantee about archive; archive plays no part in operation 2.

**Operation 3 — Change completion and archival (separate approval, CLI
required).**
After M5 green and CLI installed: `openspec status --change
audit-reference-functionality` and `openspec validate audit-reference-
functionality --strict` with the installed version's actual syntax (never
invented); pre-archive assertions (skip_specs fact + no delta specs; tasks
done; research already outside the change dir so nothing remains to lose
even if archive moves only standard artifacts); post-archive assertions:
archive/<date>-audit-reference-functionality/ contains the 4 standard
artifacts, openspec/research/ unchanged, openspec/specs/ unchanged,
openspec/capabilities.md unchanged (git diff). **Archive runs only on an
explicit separate user decision** (forbidden in this review).

What is NOT claimed: that `skip_specs: true` by itself guarantees archive
has no side effects. Archive behavior (which files move, whether non-
standard files are touched, whether anything outside the change dir is
written) is UNESTABLISHED — the CLI is not installed and no archive was run;
the repo's single archive sample contained standard artifacts only. The
pre/post assertions above are the verification, not an a priori guarantee.

## H. Risks

1. Loss of the only permanent-plan copies if archive ran before M2: the 15
   moving research documents are the sole instance of the 15-spec catalog,
   68-behavior ownership matrix, Tier DAG, Phases 0-5 roadmap,
   definition-of-complete, closure report, issue registry. Evidence gap:
   CLI archive behavior on non-standard files unestablished (CLI absent;
   one archive sample, standard artifacts only). Eliminated by M1-M2 before
   any archive: after M2 the change dir holds only the 4 standard artifacts
   + restructure-plan.md — nothing permanent left to lose.
2. Roadmap competition: implementation-roadmap.md (10 capabilities, different
   graph), unnamed, next to specification-roadmap.md (15 specs). Closed by
   M4 (OBSOLETE header + README pointer; file kept for its inbound link).
3. 22 root capabilities.md → research/ refs dangling until M2 (pre-existing
   defect, not plan-introduced); auto-fixed by M2, verified in M5.
4. 38 `../app/` citations resolve nowhere (not in this environment —
   ~/reps/dual-and-back-stitch/app/ does not exist, source sits at the repo
   root src/ — and not on GitHub, no sibling repo). M3 converts to the bare
   `src/...` canonical convention; GitHub human readability is the documented
   residual limit (same limit the canonical docs already accept).
5. CLI not installed → status/validate/archive/artifact instructions
   unavailable; "strict PASS" unprovable (manual structural PASS only, gap
   recorded); no archive may run until operation 3 (syntax from installed
   help, not assumption). `openspec instructions` for proposal/design/tasks
   could not be fetched; corrections followed the repo's own artifact
   conventions (README workflow prose, archive sample shape) with CLI
   absence recorded, per review rule "fixed as BLOCKED for CLI validation".
6. design.md decision 1 becomes stale after M2; left as change history
   (moves to archive/ in operation 3), current rule declared by research/
   README.md. Non-blocking.
7. Content changes in this review were limited to the four change documents
   required to remove contradictions (§8.1): restructure-plan.md (counts,
   row 21, lifecycle separation, no-skip_specs-guarantee, canonical
   citation form), proposal.md (six-research claim + path), design.md
   (decision 1 historical note), tasks.md (workflow follow-up separated).
   No other research document was content-edited; implementation-roadmap's
   OBSOLETE header belongs to operation 2 (M4), not to this review.

## I. Decision

Plan review: **READY FOR RESTRUCTURE** — recounted inventory (20 files / 16
research / 24-0 tasks) verified directly in the repo; the KEEP IN CHANGE row
for restructure-plan.md added with justification (change-scoped decision and
migration plan, not permanent research material); migration table 21 rows,
conservation 15+5=20; proposal/design/tasks contradictions fixed (six-
research claim, historical decision 1, separated workflow follow-up with no
archive authorization, skip_specs stated as observed fact not guarantee);
lifecycle split into three explicitly separate operations with archive last
and doubly gated; the 7 §6 checks re-verified (§8.4); no contradictions
remain between the standard artifacts and the future permanent structure.

CLI validation: **BLOCKED** — `openspec` is not installed (this session:
`openspec --version` exit 127; status/instructions/validate help all command
not found). No `openspec status --change`, `openspec instructions
proposal/design/tasks`, or `openspec validate ... --strict` output could be
produced; none was fabricated or substituted by manual checks. Operation 3
(un-install-possible CLI + actual syntax + validation + archive) waits for
the CLI and separate approval.

Single final status of this review: **READY FOR RESTRUCTURE** (plan complete
and verified; the CLI blocker is recorded in §A/§G-3/§H-5 as BLOCKED for
CLI validation and gates operation 3 only, not the restructure decision).