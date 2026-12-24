# app-bootstrap Specification

## Purpose

Document the existing Dual N-Back application build and mount infrastructure
as a read-only technical contract: the Vite build configuration, the React
and Tailwind Vite plugins, the build-only asset copy plugin, the `@` path
alias, HMR and file-watching gating, the HTML entry point, the React mount,
the TypeScript configuration, and the `dev` server launch command. Nothing
here describes game logic or the domain data model; those belong to the
`domain-model` and game-behaviour specifications.

## Requirements

### Requirement: Vite build toolchain and plugin order

The system SHALL be built and served with Vite (`vite` ^8.3.0). The Vite
plugin array SHALL contain, in this exact order: the React plugin
(`@vitejs/plugin-react`), the Tailwind CSS Vite plugin (`@tailwindcss/vite`),
and the custom `copy-unbundled-src-assets` build plugin. The first two plugins
run in both dev and build; the third is build-scoped (`apply: 'build'`).
Vite SHALL resolve the `@` alias to the project root (see Requirement: Path
alias `@`).

#### Scenario: Plugin array order
- **WHEN** `vite.config.ts` is evaluated
- **THEN** `plugins` SHALL be `[react(), tailwindcss(), {name:'copy-unbundled-src-assets', ...}]`

#### Scenario: Build succeeds
- **WHEN** `npm run build` (which runs `vite build`) executes
- **THEN** the build SHALL complete and produce a `dist` directory without
  modifying `vite.config.ts`, `package.json`, or any source file

Reference source: `vite.config.ts:1-44` (plugin array `:9-30`, alias `:31-35`,
server block `:36-42`). Capability: TC-001. Catalog: app-bootstrap §1.

---

### Requirement: Unbundled asset copying

The system SHALL include a custom Vite plugin named
`copy-unbundled-src-assets` that, during the build phase only, copies the
`src/assets` directory into `dist/src/assets` (`apply: 'build'`, on the
`closeBundle` hook, when no build error is present). The copy SHALL be
recursive and overwrite existing files. Root-relative `/src/assets/...` URLs
(for example `generate_image` outputs) resolve in production builds only
because the assets land at `dist/src/assets`. If the plugin is absent, those
root-relative asset URLs break in production builds. When `dist` or
`src/assets` does not exist, the plugin performs no copy and does not fail
the build.

#### Scenario: Assets present after build
- **WHEN** a production build runs and `src/assets` contains files
- **THEN** `dist/src/assets` SHALL contain the same files after the build

#### Scenario: No assets directory
- **WHEN** `src/assets` does not exist at build time
- **THEN** the build SHALL still complete and the plugin SHALL not error

Reference source: `vite.config.ts:12-29` (comment `:12-14` explains the
root-relative `/src/assets/...` purpose; `:15-29` is the plugin object with
`apply:'build'` `:16` and `closeBundle` `:17-28`). Capability: TC-001.
Catalog: app-bootstrap §2.

---

### Requirement: Path alias `@`

The system SHALL expose a path alias `@` that resolves to the project root
directory, not to `./src`. The Vite alias (`resolve.alias['@']`) and the
TypeScript `paths` alias SHALL be consistent with each other: Vite maps `@`
to `path.resolve(__dirname, '.')` and `tsconfig.json` maps `"@/*"` to
`"./*"` (the project root). No `baseUrl` is set in `tsconfig.json`; the
relative `"./*"` target resolves against the config file location.

#### Scenario: Alias resolves to project root
- **WHEN** a source file imports from `@/utils/nback`
- **THEN** the module SHALL resolve from the project root, not from `src/`

Reference source: `vite.config.ts:31-35` (`resolve.alias['@']` → `path.resolve(__dirname, '.')`);
`tsconfig.json:19-23` (`"paths": {"@/*": ["./*"]}`, no `baseUrl`). Capability:
TC-001. Catalog: app-bootstrap §3.

---

### Requirement: HMR and file watching via `DISABLE_HMR`

The system SHALL gate hot module replacement and file watching on the
`DISABLE_HMR` environment variable. HMR SHALL be enabled unless
`DISABLE_HMR` is exactly the string `'true'`. File watching SHALL be
disabled (set to `null`) when `DISABLE_HMR` is exactly `'true'`, and SHALL
use the default watcher otherwise. The behaviour is defined in the Vite
server configuration, not in an npm script. No other environment variable
affects HMR or file watching in this configuration.

#### Scenario: HMR enabled when DISABLE_HMR unset
- **WHEN** `DISABLE_HMR` is not the string `'true'` (unset or any other
  value)
- **THEN** `server.hmr` SHALL be truthy and `server.watch` SHALL not be null

#### Scenario: HMR disabled when DISABLE_HMR is 'true'
- **WHEN** `DISABLE_HMR` is exactly the string `'true'`
- **THEN** `server.hmr` SHALL be false and `server.watch` SHALL be null

Reference source: `vite.config.ts:36-42` (`hmr: process.env.DISABLE_HMR !== 'true'` `:39`;
`watch: process.env.DISABLE_HMR === 'true' ? null : {}` `:41`; comment `:37-38`).
Capability: TC-001. Catalog: app-bootstrap §4.

---

### Requirement: HTML entry point

The system SHALL use `index.html` as the HTML entry point. The document
SHALL declare `lang="en"`, a UTF-8 charset meta tag, a viewport meta tag,
and the title `Dual N-Back`. It SHALL load the Google Fonts IBM Plex Mono
(weight 500), Inter (weights 400 and 600), and Plus Jakarta Sans (weights
600 and 700) via the Google Fonts CSS2 stylesheet, with `preconnect` links
to `fonts.googleapis.com` and `fonts.gstatic.com` (crossorigin). The body
SHALL contain a single `<div id="root"></div>` mount node and a root-relative
module script `src="/src/main.tsx"`. The body SHALL carry the classes
`bg-surface text-on-surface font-body antialiased selection:bg-surface-variant selection:text-on-surface`.

#### Scenario: Root mount node present
- **WHEN** `index.html` is parsed
- **THEN** a single element with `id="root"` SHALL exist for React mounting

#### Scenario: Fonts stylesheet linked
- **WHEN** `index.html` is loaded
- **THEN** the IBM Plex Mono, Inter, and Plus Jakarta Sans font families SHALL
  be requested from Google Fonts

Reference source: `index.html:1-21` (`lang` `:2`; charset `:4`; viewport `:5`;
title `:6`; og meta `:8-11`; preconnect `:12-13`; fonts `:14`; body classes
`:16`; `#root` `:17`; script `:18`). Capability: TC-001. Catalog:
app-bootstrap §5.

---

### Requirement: React mounting

The system SHALL mount the React application in `src/main.tsx` by calling
`createRoot(document.getElementById('root')).render(<App />)`. `createRoot`
SHALL come from `react-dom/client`. `App` SHALL be imported from
`./App.tsx` and `index.css` SHALL be imported for global styles. The mount
SHALL NOT wrap `<App />` in `<StrictMode>`. No other operations SHALL occur
in `main.tsx` before or after the render call.

#### Scenario: App mounts to #root
- **WHEN** the module script runs
- **THEN** `createRoot` SHALL receive the element with `id="root"` and render
  `<App />` with no `StrictMode` wrapper

Reference source: `src/main.tsx:1-5` (`createRoot` import `:1`; `App` import
`:2`; `index.css` import `:3`; mount `:5`). Capability: TC-001. Catalog:
app-bootstrap §6.

---

### Requirement: TypeScript configuration

The system SHALL use a `tsconfig.json` whose compiler options include
`target: "ES2022"`, `lib: ["ES2022", "DOM", "DOM.Iterable"]`, `module:
"ESNext"`, `moduleResolution: "bundler"`, `jsx: "react-jsx"`,
`isolatedModules: true`, `noEmit: true`, `allowJs: true`,
`allowImportingTsExtensions: true`, `moduleDetection: "force"`,
`skipLibCheck: true`, `types: ["vite/client"]`, and `paths: {"@/*": ["./*"]}`.
The top-level `exclude` array SHALL be `["dist"]`. Two confirmed repository
quirks SHALL be preserved exactly as configured and SHALL NOT be "fixed" as
technical debt: `experimentalDecorators: true` and `useDefineForClassFields:
false`. No `baseUrl` SHALL be set. The build SHALL rely on Vite/esbuild for
transpilation (`noEmit: true`), and `tsc --noEmit` SHALL be the lint command.

#### Scenario: Decorator options preserved
- **WHEN** `tsconfig.json` is read
- **THEN** `experimentalDecorators` SHALL be `true` and
  `useDefineForClassFields` SHALL be `false`

#### Scenario: No emit lint
- **WHEN** `npm run lint` runs
- **THEN** it SHALL execute `tsc --noEmit` and SHALL NOT write output files

Reference source: `tsconfig.json:1-28` (`target` `:3`; `experimentalDecorators`
`:4`; `useDefineForClassFields` `:5`; `module` `:6`; `types` `:7`; `lib` `:8-12`;
`moduleResolution` `:14`; `isolatedModules` `:15`; `moduleDetection` `:16`;
`allowJs` `:17`; `jsx` `:18`; `paths` `:19-23`; `allowImportingTsExtensions` `:24`;
`noEmit` `:25`; `skipLibCheck` `:13`; `exclude` `:27`). Capability: TC-001.
Catalog: app-bootstrap §7.

---

### Requirement: Development server command

The system SHALL launch the development server with the npm script
`dev`, defined as `vite --port=3000 --host=0.0.0.0`. The port (3000) and
host (0.0.0.0) SHALL be specified in the npm script, not in
`vite.config.ts` (the Vite `server` block contains only `hmr` and `watch`).
The remaining scripts SHALL be `build` (`vite build`), `preview`
(`vite preview`), `clean` (`rm -rf dist server.js`), and `lint`
(`tsc --noEmit`).

#### Scenario: Dev server starts on port 3000
- **WHEN** `npm run dev` is executed
- **THEN** Vite SHALL start on host `0.0.0.0` and port `3000`

Reference source: `package.json:7-11` (`dev` `:7`, `build` `:8`, `preview` `:9`,
`clean` `:10`, `lint` `:11`); `vite.config.ts:36-42` (server block has no
port/host). Capability: TC-001. Catalog: app-bootstrap §8.

---

## Dependencies

This specification has no dependencies on other OpenSpec specifications. It
is a foundational technical contract (Tier 1 in the dependency graph) and
must not depend on any game-lifecycle, UI, persistence, or audio spec. The
`domain-model` spec defines data types and is a peer; this spec does not
restate any domain-model requirement.

## Completeness criteria

- All 8 catalog areas for app-bootstrap (build toolchain, asset copy, path
  alias, HMR, HTML entry point, React mounting, TypeScript configuration,
  development server) are covered by exactly one requirement each.
- Every requirement cites a reference source file and line range that was
  read directly from the reference project during the closure pass and
  re-verified for this change.
- No requirement duplicates `domain-model` or any game-behaviour spec.
- No requirement mandates application implementation, dependency changes,
  or configuration edits.
- All scenarios are checkable against the reference project without running
  game logic.