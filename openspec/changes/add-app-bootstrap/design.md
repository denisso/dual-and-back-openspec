# Design

## Approach

Document the existing build and mount infrastructure as a read-only
OpenSpec technical specification (`app-bootstrap`). No code changes. The
spec references each configuration file and entry point by its existing
name and line range in the reference project.

## Eight contract areas

See `specs/app-bootstrap/spec.md` for the full requirement list. The eight
areas are: (1) Vite build toolchain and plugin order; (2) the
`copy-unbundled-src-assets` build-only asset copy plugin; (3) the `@` path
alias to project root; (4) HMR/file-watching gating via `DISABLE_HMR`;
(5) `index.html` entry point with Google Fonts and `#root`; (6) React
mounting via `createRoot` without `StrictMode`; (7) the `tsconfig.json`
compiler options (preserving the `experimentalDecorators` and
`useDefineForClassFields` quirks); (8) the `dev` script
`vite --port=3000 --host=0.0.0.0`.

## Decisions

- The `@` alias points to the project root in both Vite and TypeScript
  (not `./src`). This is confirmed by `vite.config.ts:31-35` and
  `tsconfig.json:19-23` and is a cross-check requirement, not an
  assumption.
- Port and host live in the npm `dev` script, not in `vite.config.ts`,
  whose `server` block only sets `hmr` and `watch`. The spec states this
  so the clone does not misplace the port/host into the Vite config.
- `DISABLE_HMR` gates both `hmr` and `watch`. The only configured
  truthy value is the exact string `'true'`. The spec does not invent
  behaviour for other environment variables.
- The two TypeScript quirks (`experimentalDecorators: true`,
  `useDefineForClassFields: false`) are preserved as-is per the target
  `config.yaml` quirk note ("repo-confirmed, do not fix"). The spec
  mandates they remain exactly configured; it does not propose changes.

## Asset copy rationale

Root-relative `/src/assets/...` URLs (for example `generate_image`
outputs) resolve in production builds only because the
`copy-unbundled-src-assets` plugin copies `src/assets` into
`dist/src/assets` at `closeBundle`. Without the plugin those URLs break.
The spec codifies this as a behaviour that must be reproducible, not as
an implementation task.

## Storage / server

Not applicable to this technical spec (no persistence or server runtime
is part of the bootstrap contract; `express` is declared but unused and
is outside TC-001 scope).