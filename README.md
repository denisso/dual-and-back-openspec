# OpenSpec workspace: Dual N-Back

This repository is an **OpenSpec spec-driven workspace** scaffolded on the React + TypeScript + Vite template. It does not contain the application itself — it is the *planning/spec layer* that describes and governs the sibling `app/` project, a **Dual N-Back** working-memory training game.

The two directories play distinct roles:

- **`app/`** — the source of truth (read-only scan target). The actual Dual N-Back game: React 19 + TypeScript 7 + Vite 8 + Tailwind CSS 4, with optional Gemini (`@google/genai`) and Express server support. Its own `app/README.md` documents the game in detail.
- **`openspec/openspec/`** — the OpenSpec workspace data: `config.yaml` (project context + per-artifact rules), `specs/` (current behavior), and `changes/` (planned changes, archived under `changes/archive/`).

The `src/`, `public/`, `index.html`, and `package.json` at the root of this repo are the **stock Vite "Get started" scaffold** (a counter demo) left over from `openspec init`. They are not the Dual N-Back app; treat them as the dev/hosting shell, not the product.

## Quick Start

```bash
# 1. Install dependencies (this scaffold)
npm install

# 2. Run the Vite dev server
npm run dev
```

The OpenSpec workspace itself is driven by the `openspec` CLI (not part of this scaffold's `package.json`). Typical flow:

```bash
openspec list            # show workspace / active changes
openspec propose <name>  # plan a change (proposal, specs, design, tasks)
openspec apply <name>    # implement the change's tasks
openspec archive <name>  # merge specs and move the change to archive/
```

## Repository Layout

```
dual-and-back-stitch-main/
├── app/                       # Dual N-Back game (source of truth, read-only)
│   ├── src/                   # App.tsx (game logic/state machine), types/game.ts,
│   │                          # utils/nback.ts, components/ (presentational only)
│   ├── index.html             # root entry; Google Fonts (IBM Plex Mono, Inter,
│   │                          # Plus Jakarta Sans), root-relative /src/main.tsx
│   ├── metadata.json          # app metadata + Gemini capability flag
│   ├── vite.config.ts         # Vite + Tailwind + copy-unbundled-src-assets plugin
│   └── ... 
├── openspec/                  # this repo: OpenSpec workspace scaffold (React+Vite shell)
│   ├── src/                   # stock Vite demo app (counter), not the product
│   └── openspec/              # OpenSpec workspace data
│       ├── config.yaml        # project context + per-artifact rules
│       ├── specs/             # current behavior (empty .gitkeep)
│       └── changes/           # planned changes
│           └── archive/       # archived (merged) changes
│           └── dual-and-back-openspec/  # worktree for the active change
```

## The App It Describes: Dual N-Back

A focused working-memory training game. You track two simultaneous streams — a **visual position** on a 3×3 grid and a **spoken letter** — and signal when either matches the stimulus from *N* steps back.

- Configurable N-level: 1-back through 4-back.
- Adjustable stimulus pacing: 2.5 s / 2.0 s / 1.5 s per trial.
- Spoken audio cues via the Web Speech API (female/male voice).
- Optional visual hints for the position channel.
- Two letter sets: compact 5-letter (A, B, C, G, K) or expanded 9-letter.
- Session length: 20 / 40 / 60 trials per block.
- Block summary: accuracy tracked separately per channel; a block is "cleared" when both channels reach ≥ 80 %.
- Best cleared N-level persisted in `localStorage` (`dualNBackBestN`); settings under `dualNBackSettings`.

### Keyboard Controls

| Key        | Action                      |
|------------|-----------------------------|
| **A**      | Mark position match         |
| **L**      | Mark sound match            |
| **Escape** | Close settings / progress panel |

## Scaffold Tech Stack

This shell is the default Vite React template:

- **[React](https://react.dev) 19** — UI framework
- **[TypeScript](https://www.typescriptlang.org)** ~6.0 — type safety
- **[Vite](https://vitejs.dev) 8** — build tool and dev server
- **[ESLint](https://eslint.org) 10** + **typescript-eslint** — linting (`eslint.config.js` lives here, not in `app/`)

The `app/` it describes additionally uses Tailwind CSS 4, lucide-react, motion, Express (optional), and `@google/genai` (Gemini, gated on `GEMINI_API_KEY`).

## Scripts

| Script          | Description                              |
|-----------------|------------------------------------------|
| `npm run dev`   | Start the Vite dev server                |
| `npm run build` | Type-check (`tsc -b`) then `vite build`  |
| `npm run preview`| Preview the production build locally    |
| `npm run lint`  | Run ESLint over the project              |

## OpenSpec Configuration (`openspec/openspec/config.yaml`)

Key constraints baked into the workspace (do not drift from them without updating config.yaml):

- **Artifact language:** Russian; keep technical terms (`N-Back`, `localStorage`, `Vite`, `generateSequence`, …) in English.
- **One task = one file/component.** Game logic stays in `App.tsx`; `components/` are presentational only.
- **Specs** reference types/constants from `src/types/game.ts` by name (`NLevel`, `IntervalMs`, `SessionLength`, `LetterSetSize`, `GamePhase`); accuracy is `hits/(hits+misses+fa)` with the ≥80 % both-channels block-clear threshold.
- **Design** reuses the existing Material 3-informed token set in `src/index.css` `@theme` (`surface/primary/secondary/error/success`, `font-mono/font-body/font-headline`) — no new palette or fonts.
- **Vite plugin order matters**: `react()`, `tailwindcss()`, then the custom `copy-unbundled-src-assets` plugin (copies `src/assets/` → `dist/src/assets` on build; required for root-relative `/src/assets/...` URLs in production).
- **Dev server** port/host live in the npm script (`vite --port=3000 --host=0.0.0.0`); HMR is driven by the `DISABLE_HMR` env var (AI Studio constraint) — do not modify.
- **MVP scope** (from `plan.md`): sequence round-core → N-level → session-flow → score-feedback → settings-persist → stats-history. Out of scope: audio beyond a single tone, N>3 at initial launch, animations/polish, server-side integration/auth/data export.

## Notes

- `app/design/` (referenced in the app README) does not exist in this snapshot.
- No `.github/workflows` CI, no `docs/`, no `AGENTS.md`/`CLAUDE.md`.
- Testing: none — no vitest/jest, no `__tests__`. `lint` here is ESLint; in `app/` `lint` is `tsc --noEmit`.
- `vite` and `@vitejs/plugin-react` are declared in `dependencies` (not `devDependencies`) in both package manifests — a repo-confirmed quirk, not a bug to fix.

## Expanding the ESLint configuration

If you are developing this as a production application, update `eslint.config.js` to enable type-aware lint rules:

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