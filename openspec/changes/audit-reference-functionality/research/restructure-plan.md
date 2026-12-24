# Restructure Plan: audit-reference-functionality research documents

Final plan prepared 2026-12-24 on branch `change/audit-reference-functionality`
(HEAD `f9c5d6b` + this commit). Read-only preparation: no files were moved,
renamed, deleted, or content-modified; no archive executed; no commit/merge of
any change, `src/`, `add-app-bootstrap`, canonical specs, or the Reference
project. OpenSpec CLI is not installed in this environment (`command -v
openspec` not found, no npm global, no npx package, no plugin implementation -
only `~/.hermes/hermes-agent/plugin-catalog/openspec.yaml` catalog metadata),
so `openspec status/validate/archive` and artifact instructions could not be
run; the plan uses the repo's own evidence (README workflow prose, the
`archive/2026-12-16-domain-model` sample, `config.yaml` schema `spec-driven`,
the change `.openspec.yaml` with `skip_specs: true`) and invents no CLI syntax.

Decision: **READY FOR RESTRUCTURE** (single status). CLI absence is a
documented execution gap (lifecycle step G-3), not a correctness blocker:
restructure is file-level `git mv` + content waves after approval; archive is
a separate later step that needs the CLI and its own approval.

## A. OpenSpec workflow (factual)

- CLI version: not installed; no `--version/--help/status/ instructions/validate`
  output obtainable; command syntax not invented.
- Checked: `command -v openspec` (absent on PATH incl. ~/.local/bin,
  ~/.opencode/bin, ~/.mimocode/bin), `npm ls -g --depth=0` (absent),
  `npx --no-install openspec --version` (no package), `find` over PATH and
  ~/.hermes (only plugin-catalog metadata).
- Available project documentation instead: README workflow verbs
  (list / propose / apply / archive = "merge specs and move the change to
  archive/"); archive sample `openspec/changes/archive/2026-12-16-domain-model/`
  contains only standard artifacts (proposal, design, tasks,
  specs/domain-model/spec.md) - no research-style non-standard files, so
  archive behavior toward non-standard files is UNESTABLISHED (evidence gap,
  risk H-1).
- Change artifacts match the sample shape: `.openspec.yaml` (schema
  `spec-driven`, created 2026-12-19, `skip_specs: true`), proposal.md,
  design.md, tasks.md (24/24 subtasks checked, 0 unchecked).
- Strict validation: not executable (CLI absent). Manual structural check
  against the `spec-driven` schema and the archive sample: PASS (artifacts
  present and consistent; `skip_specs: true` matches absence of `specs/` in
  the change; canonical specs live outside the change dir in `openspec/specs/`).

## B. Inventory (recounted this session, not from prior reports)

- Total files in `openspec/changes/audit-reference-functionality/`: **19**
  (4 standard artifacts + 15 research documents in `research/`).
- Standard artifacts: `.openspec.yaml`, `proposal.md`, `design.md`, `tasks.md`.
- Research documents (15): audit-closure-report.md, audit-decision-report.md,
  audit-issues.md, behavior-catalog.md, capabilities.md,
  capability-specification-matrix.md, implementation-roadmap.md,
  reference-domain-model.md, reference-inventory.md, specification-catalog.md,
  specification-coverage.md, specification-definition-of-complete.md,
  specification-dependencies.md, specification-roadmap.md, user-flows.md.
- Tasks: 24 `- [x]` checkboxes (sections 1-8: 3+3+3+3+3+3+2+4), 0 `- [ ]`.
  "Workflow follow-up" = 2 plain bullets without checkboxes (lifecycle
  reminders, not tasks).
- Discrepancy explanation: earlier "18 files" predated the decision report
  (commit f9c5d6b added the 15th research doc -> 19). Earlier "28 subtasks"
  was a manual miscount; the file has 24 checkboxes (verified by grep).

## C. Findings verification (each confirmed/refuted with file:line evidence)

- 6.1 `research/audit-decision-report.md` EXISTS (204 lines, commit f9c5d6b).
  Purpose: decision record (change state, 68-behavior/14+2-capability
  verification against the real reference source, confirmed/denied metrics,
  discrepancies, RESTRUCTURE recommendation, migration order, READY FOR
  DECISION). Links: ~22 plain-text refs (research siblings resolve from the
  research dir; root-relative `openspec/capabilities.md`,
  `openspec/specs/app-bootstrap/spec.md`). No inbound links yet. Keep:
  yes (only decision rationale + inventory baseline the migration cites).
  Target: `openspec/research/audit-decision-report.md` (UPDATE AND MOVE: fix
  its 3 `../app/` quotes in the path wave).
- 6.2 Counts CONFIRMED: 19 files; 24 checked subtasks; 0 unchecked (see §B).
- 6.3 `user-flows.md:197` "design/ ... Not found in repo" CONFIRMED stale.
  Reality: `~/reps/dual-and-back-stitch/design/` exists (Dual_N-Back_Game.html
  49,921 bytes, prompt.txt 86 bytes; `ls -la` this session). Corrected
  evidence already in reference-inventory.md:60-81 (§1.4), behavior-catalog
  §13, closure report §2 - user-flows §6 was missed by the closure pass.
  Also `user-flows.md:4` header cites `../app/src/` (stale path). Fix in wave.
- 6.4 `implementation-roadmap.md` CONFIRMED superseded. It decomposes 10
  capabilities (game-core, settings-persist, stats-history, ui-components,
  app-bootstrap) with a 6-phase graph `domain-model -> settings-persist ->
  game-core -> stimulus-presentation -> ...` - contradicting the canonical
  14+2 registry (root `openspec/capabilities.md` + `research/capabilities.md`
  pointer), the 15-spec `research/specification-roadmap.md` (Phases 0-5), and
  `research/specification-dependencies.md` (Tier 1-5 DAG); uses renamed
  capabilities (settings-persistence, response-evaluation) and dissolved ones
  (CAP-013 split into CAP-006/015/016/017). Not marked obsolete; competes by
  sharing the "roadmap" name in the same directory. Resolution: MARK OBSOLETE
  header + research/README.md pointer (file kept: incoming link from
  audit-decision-report.md:99; deletion forbidden and unnecessary).
- 6.5 Stale `../app/` paths CONFIRMED: 38 occurrences in 7 files
  (grep -rc): reference-inventory.md:22, specification-coverage.md:5,
  reference-domain-model.md:5, audit-decision-report.md:3,
  behavior-catalog.md:1, user-flows.md:1, implementation-roadmap.md:1.
  Root `openspec/capabilities.md` has NO `../app/` refs (already uses bare
  `src/types/game.ts:1-51` and `../dual-and-back-stitch/src/...`; the latter
  form also appears in audit-issues.md, audit-decision-report.md,
  research/capabilities.md). Correct forms (measured, not invented):
  from `openspec/capabilities.md` -> `../dual-and-back-stitch/src/...`; from
  `openspec/research/` -> `../../dual-and-back-stitch/src/...`. Both are
  environment-local (no sibling repo on GitHub). Chosen convention = the one
  the canonical artifacts already use: bare `src/<file>:<lines>` relative to
  the reference repository root + a one-line note in research/README.md
  ("source citations are relative to the reference repository root
  dual-and-back-stitch"). GitHub viewing stays a documented limitation (path
  is human-readable; no auto-resolution either way - but no false `../app/`
  that exists nowhere).
- 6.6 Internal links CONFIRMED by inventory: 0 markdown links `[...](...)`,
  0 wiki-links `[[...]]` - all references are plain text.
  - root `openspec/capabilities.md` -> `research/<file>.md` (22 occurrences,
  behavior-catalog/user-flows/specification-coverage/reference-domain-model/
  reference-inventory): currently DANGLING (`openspec/research/` does not
  exist); resolve automatically after the move (no edit, verify in M5).
  - research -> research sibling refs (~40 across docs, incl.
  audit-decision-report:86,186-204, audit-issues:25-27,64,78,80,83,91,112,126,
  audit-closure-report:140,296-301, capability-specification-matrix:83,
  specification-definition-of-complete:24, specification-roadmap:40): stay
  sibling-resolvable after the whole dir moves (no rename, no edit).
  - research -> `openspec/capabilities.md` (root-relative; audit-closure-report
  186,191; audit-issues 78,80; research/capabilities.md 7,74; audit-decision-
  report 95,112,148,154): valid from any doc location (no edit).
  - research -> canonical specs (`openspec/specs/domain-model/spec.md` in
  audit-issues:113,127 / reference-inventory:112 / specification-coverage:13,159;
  `openspec/specs/app-bootstrap/spec.md` in specification-roadmap:40,
  audit-decision-report:116): root-relative, valid after move (no edit).
  - capability IDs / behavior rows: plain text, unchanged.
  - change self-link `reference-inventory.md:114` (`openspec/changes/audit-
  reference-functionality/`): root-relative, change dir not moved (no edit).
  - Edits required after move: ONLY the 38 `../app/` quotes (7 files),
  user-flows.md:4,197, and the OBSOLETE header on implementation-roadmap.md.

## D. Target structure (adopts the task's preliminary tree verbatim; one
justified addition)

`openspec/capabilities.md` (canonical 14+2 map, untouched), `openspec/config.yaml`,
`openspec/research/` with the 15 moved documents (names unchanged - the 22
root capabilities.md refs then resolve), plus ONE addition:
`openspec/research/README.md` (new, with approval) declaring: canonical
capability map = root `openspec/capabilities.md` (the research copy already
says "see the workspace root"); the only roadmap = `specification-roadmap.md`;
path convention = bare `src/...` from reference repo root; OBSOLETE list.
Justification: "one authoritative source per information type" otherwise
rest on scattered sentences inside the docs; the README makes the authority
rule explicit and fixes the stale-path convention in one place. No other
deviation from the preliminary tree (it already matches the 15-file inventory
exactly, including implementation-roadmap.md and audit-decision-report.md).
Standard artifacts stay in `openspec/changes/audit-reference-functionality/`
(KEEP IN CHANGE; archive later moves them per CLI behavior). `openspec/specs/`
(domain-model, app-bootstrap) untouched.

## E. Migration table (20 rows; executes only after separate approval)

| # | Source | Target | Action | Required fixes |
|---|---|---|---|---|
| 1 | changes/audit-reference-functionality/.openspec.yaml | stays | KEEP IN CHANGE | none |
| 2 | …/proposal.md | stays | KEEP IN CHANGE | none |
| 3 | …/design.md | stays | KEEP IN CHANGE | none (decision-1 "research lives in change dir" remains history; README declares the current rule) |
| 4 | …/tasks.md | stays | KEEP IN CHANGE | none (24/24) |
| 5 | …/research/audit-closure-report.md | openspec/research/audit-closure-report.md | MOVE | none |
| 6 | …/research/audit-decision-report.md | openspec/research/audit-decision-report.md | UPDATE AND MOVE | 3 `../app/` quotes |
| 7 | …/research/audit-issues.md | openspec/research/audit-issues.md | UPDATE AND MOVE | normalize `../dual-and-back-stitch/` -> `src/` (path wave) |
| 8 | …/research/behavior-catalog.md | openspec/research/behavior-catalog.md | UPDATE AND MOVE | 1 `../app/` |
| 9 | …/research/capabilities.md | openspec/research/capabilities.md | MOVE | none (already points to root canonical) |
| 10 | …/research/capability-specification-matrix.md | openspec/research/capability-specification-matrix.md | MOVE | none (sibling ref stays sibling) |
| 11 | …/research/implementation-roadmap.md | openspec/research/implementation-roadmap.md | MARK OBSOLETE | header "OBSOLETE - superseded by specification-roadmap.md (2026-12-22) and openspec/capabilities.md (canonical 14+2)"; keep file (incoming link audit-decision-report:99) |
| 12 | …/research/reference-domain-model.md | openspec/research/reference-domain-model.md | UPDATE AND MOVE | 5 `../app/` |
| 13 | …/research/reference-inventory.md | openspec/research/reference-inventory.md | UPDATE AND MOVE | 22 `../app/` (largest) |
| 14 | …/research/specification-catalog.md | openspec/research/specification-catalog.md | UPDATE AND MOVE | 1 `../app/` |
| 15 | …/research/specification-coverage.md | openspec/research/specification-coverage.md | UPDATE AND MOVE | 5 `../app/` |
| 16 | …/research/specification-definition-of-complete.md | openspec/research/… | MOVE | none |
| 17 | …/research/specification-dependencies.md | openspec/research/… | MOVE | none |
| 18 | …/research/specification-roadmap.md | openspec/research/… | MOVE | none (canonical ref root-relative) |
| 19 | …/research/user-flows.md | openspec/research/user-flows.md | UPDATE AND MOVE | 197 (design/ exists: 49,921 bytes, corroborating subset, excluded from baseline) + :4 header path |
| 20 | (new) openspec/research/README.md | - | CREATE (approval) | 3 lines: canonical=root capabilities.md; roadmap=specification-roadmap.md; path convention src/…; OBSOLETE list |

Sequence (loss- and link-safe):
- M0. Rollback point: `git status` clean, HEAD f9c5d6b, record `find` of
  research/ + change dir and `find openspec/specs -type f | sort` (canonical
  baseline), `git diff --stat openspec/specs openspec/capabilities.md` (empty
  = canonical untouched).
- M1. `mkdir openspec/research` (the only directory creation; not an OpenSpec
  change - the constraint bans creating changes, not the research dir).
- M2. `git mv` all 15 research files (whole dir; sibling refs independent of
  intermediate dir names).
- M3. Path wave: 38 `../app/` -> `src/...` + user-flows:4,197 in one reviewable
  patch (reference-inventory 22 is the bulk).
- M4. OBSOLETE header on implementation-roadmap.md + research/README.md.
- M5. Integrity gate (below). If red: rollback M2 (files preserved), M3/M4 are
  content patches reversible via `git checkout`.
- M6. (separate approval) install OpenSpec CLI; read actual syntax from the
  installed version's help (`openspec --help`, `status --help`,
  `instructions --help`, `validate --help`); only then do G-3/G-5.
- M7. (separate approval) `openspec archive audit-reference-functionality`
  after green M5 and M6. Never run in this session (forbidden twice).

Integrity verification after move (no CLI needed):
1. `find openspec/research -type f | wc -l` -> 15; change dir -> 4.
2. Link loop: for every `openspec/research/*.md` + `openspec/capabilities.md`
   extract plain-text targets `research/<name>.md` and `openspec/<path>.md`;
   assert each target exists in the new tree; `grep -rn '../app/' openspec/`
   -> 0.
3. Extract `CAP-[0-9]+|TC-[0-9]+` from moved docs; set must equal the root
   registry (CAP-002/003/004/005/006/007/008/009/010/011/012/015/016/017,
   TC-001/TC-002) - IDs unchanged, only doc paths change.
4. `git diff --stat openspec/specs openspec/capabilities.md` empty;
   `git status --short` shows only the 15 moves + README + M3/M4 patches.

## F. Links and traceability

Changes after move: the 38 `../app/` quotes (7 files), user-flows :4/:197,
implementation-roadmap header (status, not link), research/README.md (new).
No-change-verify-only: 22 root capabilities.md -> research/ refs (auto-fix by
M2), ~40 research->research sibling refs (auto), root-relative
openspec/capabilities.md / specs/ refs (auto), IDs plain text (unchanged),
change self-link (change dir not moved). Method: M5 loop + grep + git diff
(§E). No invented paths: the bare `src/...` convention is the one already used
by canonical `openspec/capabilities.md` ("Reference sources:
src/types/game.ts:1-51") and the app-bootstrap spec ("vite.config.ts:1-44").

## G. OpenSpec lifecycle (safe completion order after migration)

1. Now: change structurally complete (24/24 tasks, skip_specs true, no specs/
   dir in change, no delta specs to merge; canonical specs live OUTSIDE the
   change dir -> archive cannot structurally alter them; README defines
   archive as "merge specs and move the change to archive/").
2. M5 gate green.
3. Install CLI + read actual help (closes the only evidence gap: archive
   behavior toward non-standard files + this version's archive rules and
   preconditions). `openspec status --change audit-reference-functionality`,
   `openspec validate … --strict` from the installed help syntax.
4. Pre-archive checks (no archive run): skip_specs true -> empty merge;
   tasks done; research already outside the change dir (nothing left to
   lose even if archive moves only standard artifacts); post-archive
   assertions: archive/<date>-audit-reference-functionality/ contains the 4
   standard artifacts, openspec/research/ unchanged, openspec/specs/
   unchanged, capabilities.md unchanged (git diff).
5. Archive: only with separate approval (forbidden in this task).

## H. Risks

1. Loss of the only plan copies if archive ran before the move: research/ is
   the sole instance of the 15-spec catalog, 68-behavior ownership matrix,
   Tier DAG, Phases 0-5 roadmap, definition-of-complete, closure report,
   issue registry. Evidence gap: CLI archive behavior on non-standard files
   unestablished (CLI absent; the repo's one archive sample has standard
   artifacts only). Eliminated by M1-M2 before any archive: after the move
   the change dir contains only the 4 standard artifacts - nothing to lose.
2. Roadmap competition: implementation-roadmap.md (10 capabilities, different
   graph) unnamed next to specification-roadmap.md (15 specs) - a future
   change could pick the stale decomposition. Closed by M4 (OBSOLETE header +
   README pointer, file kept for its incoming link).
3. 22 root capabilities.md -> research/ refs dangling until M2 (pre-existing
   defect, not a plan regression); auto-fixed by M2, verified in M5.
4. 38 `../app/` citations resolve nowhere (not in this environment -
   ~/reps/dual-and-back-stitch/app/ does not exist; source is at the repo
   root src/ - and not on GitHub - no sibling repo). M3 converts to the bare
   `src/...` canonical convention; GitHub human-readability is the documented
   residual limit (same limit the canonical docs already accept).
5. CLI not installed: status/validate/archive + artifact instructions
   unavailable; "strict PASS" unprovable (manual structural PASS only, gap
   recorded); no archive may run until G-3 (syntax from installed help, not
   assumption). Turned into an explicit step, not a guess.
6. design.md decision 1 ("research lives inside the change dir") becomes
   stale after M2; left as change history (moves to archive/ later), current
   rule declared by research/README.md. Non-blocking.
7. This session changed no research-doc content (constraint): all content
   steps (M3/M4/README) are deferred to the approval phase.

## I. Decision

READY FOR RESTRUCTURE. Verified this session: 19 files (4+15), 24/0 tasks,
existence/purpose of audit-decision-report.md, 38 stale ../app/ occurrences
in 7 files with per-file counts, user-flows.md:197 stale design/ claim vs
the real design/ (49,921 bytes), superseded implementation-roadmap.md vs the
14+2 canon and 15-spec roadmap, full plain-text link inventory (0 markdown/
wiki links; 22 dangling root refs auto-fixed by move; ~40 sibling refs
stay valid; root-relative capabilities/specs refs stay valid), target tree =
preliminary tree + one justified research/README.md, 20-row migration table
(15 MOVE/UPDATE-AND-MOVE, 4 KEEP-IN-CHANGE, 1 CREATE-with-approval, 1 MARK
OBSOLETE without deletion), M5 integrity gate (15/4 count, link loop, zero
grep, ID-set equality, empty canonical git diff), lifecycle order with
archive last and gated, risks incl. the single unestablished fact (CLI
archive behavior, behind G-3/approval). The CLI gap blocks execution of
archive and CLI validation, not the restructure plan (file-level git mv +
content waves after approval). Nothing was moved, renamed, deleted, content-
edited, archived, committed or merged in this session except the commit of
this plan file.