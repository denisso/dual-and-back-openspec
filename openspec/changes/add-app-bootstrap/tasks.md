# Tasks

## Tasks

- [x] Write `specs/app-bootstrap/spec.md` with ADDED requirements for the
  existing build/mount infrastructure (no code changes).
  Evidence: `openspec/changes/add-app-bootstrap/specs/app-bootstrap/spec.md`
  exists (229 lines) with 8 requirements (one per catalog area) and 13
  scenarios, all citing reference file:line ranges. Live copy at
  `openspec/specs/app-bootstrap/spec.md` was created by the same change.
  Verified in this review pass: 8 `### Requirement:` lines are unique and
  each has >=1 `#### Scenario:`.
- [x] Verify each requirement's reference source (file and line range)
  against the reference project during review.
  Evidence: reference `vite.config.ts` (44 lines), `index.html` (21 lines),
  `src/main.tsx` (5 lines), `package.json` (36 lines), `tsconfig.json`
  (28 lines) were re-read directly in the creation pass and re-read for
  the TypeScript (`lib` `:8-12`, `exclude` `:27`) and HTML body-class
  (`index.html:16`) corrections in this review pass. All 8 requirements'
  sources confirmed.
- [x] Confirm the change does not modify `domain-model`, any game spec,
  the reference project, or the target `src/`.
  Evidence: `git status --short` on branch `app-bootstrap` shows only
  `openspec/changes/add-app-bootstrap/` (new) + `openspec/specs/app-bootstrap/`
  (new, from the prior commit) + capabilities/catalog/matrix/roadmap
  traceability updates (OpenSpec artifacts). No `src/`, no
  `dual-and-back-stitch/`, no `openspec/specs/domain-model/`, no
  `package.json`/config changes.