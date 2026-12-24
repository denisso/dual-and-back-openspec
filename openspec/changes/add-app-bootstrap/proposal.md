# Proposal

## Why

The Dual N-Back reference application builds, mounts, and serves through a
specific Vite + React + Tailwind infrastructure. Without a written
`app-bootstrap` specification, the clone has no contract for reproducing
the build, the asset copy behaviour, the path alias, HMR gating, the HTML
entry point, the React mount, the TypeScript configuration, and the dev
server launch command. The audit closure pass confirmed (by direct reading
of `vite.config.ts`, `index.html`, `src/main.tsx`, `package.json`, and
`tsconfig.json`) exactly what this infrastructure is.

## What Changes

- Add a new `app-bootstrap` technical specification that documents the
  existing build/mount infrastructure as a read-only contract.
- No code changes. No behaviour changes. Pure documentation of existing
  reference-project configuration and entry points.
- The spec covers TC-001 (Application Bootstrap), the second entry in
  Phase 0 of the specification roadmap.

## Capabilities

### New Capabilities
- (none — TC-001 Application Bootstrap already exists in the capability
  registry as a Technical Capability; this change adds its specification.)

### Modified Capabilities
- (none)

## Impact

- Reference sources of truth: `vite.config.ts`, `index.html`,
  `src/main.tsx`, `package.json`, `tsconfig.json` (all in the reference
  project `dual-and-back-stitch/`).
- No code is modified; the spec is a read-only contract.
- `openspec/specs/domain-model/` is untouched.