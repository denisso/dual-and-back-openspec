# Tasks

## 1. Audit: Project Structure (corrected)

- [x] 1.1 Inventory all source files in `../app/src/` and record each file's
  purpose, exports, and role in `research/reference-inventory.md`; verified
  by reading every file (App.tsx, types/game.ts, utils/nback.ts, 5
  components, main.tsx, index.css, vite.config.ts, index.html, package.json)
- [x] 1.2 Identify entry points (`../app/index.html`, `../app/src/main.tsx`,
  `../app/vite.config.ts`) and document the module dependency graph in
  `research/reference-inventory.md`; verified by tracing imports
- [x] 1.3 List all external dependencies from `../app/package.json` and
  browser APIs used in `../app/src/`; verified by cross-referencing imports
  with package.json (4 deps unused: motion, express, @google/genai, dotenv)

## 2. Audit: Domain Model (corrected)

- [x] 2.1 Extract all types, constants, and default values from
  `../app/src/types/game.ts` and record in `research/reference-domain-model.md`;
  verified by reading the file (51 lines, all entities confirmed)
- [x] 2.2 Compare observed types/constants against
  `openspec/specs/domain-model/spec.md` and list discrepancies in
  `research/reference-domain-model.md`; verified — all 10 requirements
  confirmed, 13 additional entities not in spec
- [x] 2.3 Document localStorage keys, merge behavior, and persistence logic
  from `../app/src/utils/nback.ts:14-15,81-125`; verified by reading source

## 3. Audit: Game Mechanics (corrected)

- [x] 3.1 Document sequence generation from `../app/src/utils/nback.ts:17-38`
  (28% independent match rate per channel); recorded in
  `research/behavior-catalog.md`; verified
- [x] 3.2 Document N-back matching rules from `../app/src/App.tsx:125-168`
  (evaluateTrial); recorded in `research/behavior-catalog.md`; verified
- [x] 3.3 Document accuracy calculation from `../app/src/utils/nback.ts:40-43`
  and edge case (returns 100 when total=0); recorded in
  `research/behavior-catalog.md`; verified

## 4. Audit: Game Lifecycle (corrected)

- [x] 4.1 Identify all game states from `../app/src/types/game.ts:7`
  (idle/running/stopped/complete) and transitions from `App.tsx`; recorded
  in `research/behavior-catalog.md`; verified
- [x] 4.2 Document trial scheduling (`App.tsx:81-92,170-206`), timer cleanup,
  and speech cancel; recorded in `research/behavior-catalog.md`; verified
- [x] 4.3 Document async edge cases (unmount cleanup `App.tsx:293-299`,
  double-press guards `:251,257`, modifier-key suppression `:276`); recorded
  in `research/behavior-catalog.md`; verified

## 5. Audit: UI and Interactions (corrected)

- [x] 5.1 Inventory all 5 UI components in `../app/src/components/`; recorded
  in `research/reference-inventory.md`; verified by reading each file
- [x] 5.2 Document user actions, keyboard shortcuts (`App.tsx:274-291`),
  button behavior, and visual feedback; recorded in `research/user-flows.md`;
  verified
- [x] 5.3 Document responsive behavior (Tailwind sm:/md: prefixes, 1024px
  breakpoint in `index.css`) and accessibility attributes (aria-pressed,
  role=grid, aria-modal, focus-visible); recorded in `research/user-flows.md`

## 6. Audit: Settings and Persistence (corrected)

- [x] 6.1 Inventory all 5 settings and their defaults from
  `types/game.ts:45-51`; recorded in `research/behavior-catalog.md`; verified
- [x] 6.2 Document storage mechanisms, keys, per-field merge validation,
  and error handling from `nback.ts:101-125`; recorded in
  `research/behavior-catalog.md`; verified
- [x] 6.3 Document auto-save on settings change (`App.tsx:72-75`) and
  bestN persistence; recorded in `research/behavior-catalog.md`; verified

## 7. Audit: Edge Cases and Error Handling (corrected)

- [x] 7.1 Identify boundary conditions (first-N trials can't match,
  div-by-zero returns 100, invalid settings fallback); recorded in
  `research/behavior-catalog.md`; verified
- [x] 7.2 Document behavior when browser APIs unavailable (speechSynthesis
  no-op, localStorage try/catch); recorded in `research/behavior-catalog.md`;
  verified

## 8. Synthesis (corrected)

- [x] 8.1 Map all discovered functionality to existing OpenSpec specs in
  `research/specification-coverage.md`; 10 verified, 8 incomplete, 50
  missing, 0 conflicting; verified by cross-referencing each requirement
- [x] 8.2 Propose 14 capabilities and implementation order in
  `research/implementation-roadmap.md`; verified dependency ordering
- [x] 8.3 Create `openspec/capabilities.md` with stable IDs, source
  locations, dependencies, and coverage status for all 14 capabilities
- [x] 8.4 Verify README claims against source: all game features match;
  `design/` directory documented but absent (1 discrepancy noted)

## Workflow follow-up

- Prepare and approve the restructure plan (`research/restructure-plan.md`):
  operation 1 — plan preparation and approval. Not a migration, not an
  archival.
- Migrate the 15 permanent research documents to `openspec/research/`
  (operation 2): a separate approval-gated file-level step (`git mv` of the
  15 documents, path fixes, OBSOLETE marker on `implementation-roadmap.md`,
  `openspec/research/README.md`). Not executed inside this change without
  approval.
- Complete and archive the OpenSpec change (operation 3): requires the
  OpenSpec CLI, `openspec status --change audit-reference-functionality` and
  `openspec validate audit-reference-functionality --strict` on the
  installed version's actual syntax, the pre-archive checks, and a separate
  explicit user decision. Archive is NOT authorized by this follow-up and
  must not run before operations 1-2 are approved and done.
- `skip_specs: true` records that this change carries no delta specs (no
  `specs/` directory). It is a statement about this change's contents, not
  an automatic guarantee that archive has no side effects; archive behaviour
  must be verified on the installed CLI version and by the pre/post archive
  assertions in the plan.
