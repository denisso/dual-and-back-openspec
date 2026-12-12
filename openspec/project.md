# project.md

Source of values: `../app` (finished project, read-only) — `package.json`,
`vite.config.ts`, `tsconfig.json`, `src/App.tsx`. The current repository
(`openspec/`) is where this file lives; its own versions are NOT the source.

## Boundaries (not carried over)

- `node_modules/` — none.
- `dist/` — none (source `tsconfig.json` has `exclude: ["dist"]`).
- `public/` — the source `../app` has no `public/` folder at all; `index.html`
  sits in the source root and is not carried over as a config (mentioned here
  only).
- Fixtures/tests — none found in the source (no `__tests__`, `*.test.*`,
  no `vitest`/`jest` in deps).
- Also not carried over: `README.md`, `metadata.json`, `.gitignore`,
  `package-lock.json` (absent in the source), the whole `src/` (code, not config).

## Identification

- `name`: `react-example`
- `version`: `0.0.0`
- `private`: `true`
- `type`: `module`

## Dependencies (character-for-character from `../app/package.json`)

### dependencies

| Package | Version |
|---|---|
| `@google/genai` | `^2.4.0` |
| `@tailwindcss/vite` | `^4.3.3` |
| `@vitejs/plugin-react` | `^6.1.1` |
| `lucide-react` | `^0.546.0` |
| `react` | `^19.0.1` |
| `react-dom` | `^19.0.1` |
| `vite` | `^8.3.0` |
| `express` | `^4.21.2` |
| `dotenv` | `^17.2.3` |
| `motion` | `^12.23.24` |

### devDependencies

| Package | Version |
|---|---|
| `@types/node` | `^22.14.0` |
| `@types/react` | `^19.3.0` |
| `@types/react-dom` | `^19.3.0` |
| `autoprefixer` | `^10.4.21` |
| `esbuild` | `^0.25.0` |
| `tailwindcss` | `^4.3.3` |
| `tsx` | `^4.21.0` |
| `typescript` | `^7.0.2` |
| `@types/express` | `^4.17.21` |

Note: `@vitejs/plugin-react` and `vite` are declared in `dependencies`, not
`devDependencies` — that is how it is in the source; do not "improve" it.

## Scripts (from `../app/package.json`, factual)

- `dev`: `vite --port=3000 --host=0.0.0.0`
- `build`: `vite build`
- `preview`: `vite preview`
- `clean`: `rm -rf dist server.js`
- `lint`: `tsc --noEmit`

## Template

- `react-ts` (TypeScript): `src/App.tsx` (`.tsx` extension), `src/main.tsx`,
  `tsconfig.json` with `"jsx": "react-jsx"`, `"types": ["vite/client"]`,
  `"moduleResolution": "bundler"`, `"isolatedModules": true`, `"noEmit": true`.
- The current repository's scaffold is also `react-ts` (`src/` + tsconfig),
  but it is not the source of values.

## Dev server (Vite)

- Port: `3000` (from `scripts.dev` `--port=3000`; the source `vite.config.ts`
  has no `server.port` section).
- Host: `0.0.0.0` (from `scripts.dev` `--host=0.0.0.0`; `server.host` is not
  set in the source `vite.config.ts`).
- `open`: not set anywhere — neither in `vite.config.ts` nor in `scripts.dev`
  (effectively the default behavior is false, but it is not written explicitly,
  so "none", not "false" as a config value).
- `server.hmr`: `process.env.DISABLE_HMR !== 'true'` (from `vite.config.ts`).
- `server.watch`: `process.env.DISABLE_HMR === 'true' ? null : {}`.

## `resolve.alias` (in full, from `../app/vite.config.ts`)

```js
resolve: {
  alias: {
    '@': path.resolve(__dirname, '.'),
  },
}
```

i.e. `@` → the source project root (`../app`), NOT `./src`.
Consistent with `tsconfig.json` → `compilerOptions.paths`: `"@/*": ["./*"]`.

## Vite plugins (from `../app/vite.config.ts`, factual order)

1. `react()` (`@vitejs/plugin-react`)
2. `tailwindcss()` (`@tailwindcss/vite`)
3. custom plugin `copy-unbundled-src-assets` (`apply: 'build'`,
   `closeBundle` copies `src/assets` to `dist/src/assets`; in-source comment:
  do not remove)

Imports in the config: `@tailwindcss/vite`, `@vitejs/plugin-react`, `fs`,
`path`, `{ defineConfig } from 'vite'`. The config is a function
`defineConfig(() => {...})`.

## Config files list

### In the source `../app` (factual)

- `vite.config.ts` (the only `vite.config.*`)
- `tsconfig.json` (the only `tsconfig*.json`; `tsconfig.app.json` /
  `tsconfig.node.json` are absent in the source)
- `eslint.config.*` — none (absent in the source)
- next to the source root (not build configs, listed for completeness):
  `index.html`, `.env.example`, `metadata.json`, `README.md`, `.gitignore`

### In the current repository (where openspec/ lives)

- `vite.config.ts` — minimal: only `plugins: [react()]`; `server`,
  `resolve.alias` are not set (values come from the source, not from here)
- `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`
- `eslint.config.js`
- `package-lock.json` (absent in the source)

## `VITE_*` env variables

- Not found in `../app/src/**` code (`App.tsx`, `main.tsx`, `index.css`,
  `components/`, `types/`, `utils/`) — grep for `VITE_` across the whole source
  folder: 0 matches.
- `../app/.env.example` contains only `GEMINI_API_KEY` and `APP_URL` — neither
  is `VITE_*`.
- Result: no `VITE_*` env variables in the source — "none", not invented.

## Source `tsconfig.json` (options affecting template/aliases)

- `target`: `ES2022`
- `experimentalDecorators`: `true`
- `useDefineForClassFields`: `false`
- `module`: `ESNext`
- `lib`: `ES2022`, `DOM`, `DOM.Iterable`
- `skipLibCheck`: `true`
- `moduleResolution`: `bundler`
- `isolatedModules`: `true`
- `moduleDetection`: `force`
- `allowJs`: `true`
- `jsx`: `react-jsx`
- `paths`: `{"@/*": ["./*"]}`
- `allowImportingTsExtensions`: `true`
- `noEmit`: `true`
- `exclude`: `["dist"]`

## Summary for visual cross-check

| Item | Value (from `../app`) |
|---|---|
| react | `^19.0.1` |
| react-dom | `^19.0.1` |
| vite | `^8.3.0` |
| @vitejs/plugin-react | `^6.1.1` |
| template | `react-ts` (`App.tsx`, jsx `react-jsx`) |
| dev server port | `3000` (from `scripts.dev`; not set in `vite.config.ts`) |
| host | `0.0.0.0` (from `scripts.dev`; not set in `vite.config.ts`) |
| open | not set (none) |
| resolve.alias | `@` → `path.resolve(__dirname, '.')` (project root, not `./src`) |
| VITE_* in code | none |
