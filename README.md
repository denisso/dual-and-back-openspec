# dual-and-back-openspec

This repository is an **OpenSpec spec-driven workspace** scaffold. It is not the
application itself — it is the *planning/spec layer* that describes and governs
a project, holding the OpenSpec workspace data (`config.yaml`, `specs/`,
`changes/`) on top of a stock React + TypeScript + Vite shell.

The root `src/`, `public/`, `index.html`, and `package.json` are the default
Vite "Get started" scaffold (a counter demo) left over from `openspec init`.
They are a dev/hosting shell, not the product. The OpenSpec workspace data lives
in the nested `openspec/` directory.

## Quick Start

```bash
# 1. Install dependencies (this scaffold)
npm install

# 2. Run the Vite dev server
npm run dev
```

The OpenSpec workspace is driven by the `openspec` CLI (not part of this
scaffold's `package.json`). Typical flow:

```bash
openspec list            # show workspace / active changes
openspec propose <name>  # plan a change (proposal, specs, design, tasks)
openspec apply <name>    # implement the change's tasks
openspec archive <name>  # merge specs and move the change to archive/
```

## Repository Layout

```
openspec/                    # this repo: OpenSpec workspace scaffold (React+Vite shell)
├── src/                     # stock Vite demo app (counter), not the product
│   ├── assets/              # hero.png, react.svg, vite.svg
│   ├── App.tsx / App.css    # counter demo
│   ├── index.css            # scaffold styles
│   └── main.tsx             # mount point
├── public/                  # favicon.svg, icons.svg
├── openspec/                # OpenSpec workspace data
│   ├── config.yaml          # project context + per-artifact rules
│   ├── specs/               # current behavior (active specs)
│   │   └── domain-model/    # active spec: existing app data model
│   └── changes/             # planned changes
│       └── archive/         # archived (merged) changes
│           └── 2026-12-16-domain-model/  # archived change (proposal, design, specs, tasks)
├── index.html               # scaffold entry
├── vite.config.ts           # Vite config (react plugin only)
├── eslint.config.js         # ESLint 10 + typescript-eslint (lives here, not in the app)
├── tsconfig.json            # TypeScript ~6.0 (references .app/.node configs)
├── package.json             # "vite-project", private; dependencies: react 19, react-dom 19
└── package-lock.json
```

## OpenSpec Workspace

### `openspec/config.yaml`

Project context and per-artifact rules that guide every OpenSpec artifact
(`proposal`, `specs`, `design`, `tasks`). It records the scanned project
context (a single app, not a monorepo; source of truth is the app's `src/`,
flat structure with `App.tsx` holding the core logic and `components/`
presentational only), the design-system token set to reuse, Vite plugin order,
dev-server constraints, MVP scope, and the artifact language (Russian, with
technical terms kept in English). The per-artifact rules constrain specs to
reference existing types/constants by name, designs to reuse existing tokens,
and tasks to one file/component each.

### `openspec/specs/`

Current (active) behavior. Currently holds one spec:

- **`domain-model`** — documents the existing app data model: `GameSettings`
  defaults (`audioEnabled: true`, `visualHints: false`, `letterSetSize: 5`,
  `voiceType: female`, `sessionLength: 20`), `NLevel` default `2`,
  `IntervalMs` default `2000`, `bestClearedN` default `1`, the 5- and 9-letter
  pools, partial-JSON merge of stored settings against defaults on a per-field
  basis, the `CellFeedback` shape (`index`, `kind` of `hit`/`miss`) cleared
  after 220 ms, the >= 80 % both-channels block-clear threshold, and the
  `dualNBackSettings` / `dualNBackBestN` localStorage keys.

### `openspec/changes/archive/`

Merged changes. `2026-12-16-domain-model` contains the archived
`proposal.md`, `design.md`, `tasks.md`, `.openspec.yaml`, and the
`specs/domain-model/spec.md` that was promoted into `openspec/specs/`.
`openspec/specs/` and `openspec/changes/` root are otherwise empty (`.gitkeep`).

## Scaffold Tech Stack

This shell is the default Vite React template:

- **[React](https://react.dev) 19.3.1** — UI framework
- **[TypeScript](https://www.typescriptlang.org)** ~6.0.3 — type safety
- **[Vite](https://vitejs.dev) 8.4.0** — build tool and dev server
- **[ESLint](https://eslint.org) 10.15.0** + **typescript-eslint 8.73.0** +
  **eslint-plugin-react-hooks / react-refresh** — linting (`eslint.config.js`
  lives here)

## Scripts

| Script           | Description                              |
|------------------|------------------------------------------|
| `npm run dev`    | Start the Vite dev server                |
| `npm run build`  | Type-check (`tsc -b`) then `vite build`  |
| `npm run preview`| Preview the production build locally     |
| `npm run lint`   | Run ESLint over the project              |

## Notes

- This is the spec/planning layer, not the runtime product. The counter demo in
  `src/` is the stock Vite scaffold and can be replaced or ignored.
- Testing: none — no vitest/jest, no `__tests__`. `npm run lint` here is
  ESLint.
- `vite` and `@vitejs/plugin-react` are declared in `dependencies` (not
  `devDependencies`) — a repo-confirmed quirk, not a bug to fix.
- No `.github/workflows` CI, no `docs/`, no `AGENTS.md`/`CLAUDE.md`.

## Expanding the ESLint configuration

If you are developing this as a production application, update
`eslint.config.js` to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

## License

Private — see `package.json`.
