# Design

## Approach

Document the existing data model as a read-only OpenSpec capability. No code
changes. The spec references types and constants by their existing names in
`app/src/types/game.ts` and `app/src/utils/nback.ts`.

## Data Model

See `specs/domain-model/spec.md` for the full requirement list.

## Storage

- `localStorage` key `dualNBackSettings` for `GameSettings`.
- `localStorage` key `dualNBackBestN` for the best cleared N level.
- Both wrapped in try/catch; failures fall back to defaults.

## Thresholds

- Block-clear: 80% accuracy on both channels (`App.tsx:115`).
- Feedback timeout: 220 ms (`App.tsx:155`).
