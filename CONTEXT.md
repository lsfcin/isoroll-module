# isoroll-module
> Foundry VTT v14 isometric projection module — TypeScript + Vite + SCSS.
> goal: [rpg-isoroll](../../brain/goals/rpg-isoroll.md)

Load `/foundry` (`core/skills/foundry.md`) before changing Foundry v14 code; offline art pipeline lives in `../isoroll-content/`.
Verify: `npm run verify:fast` (commit-gated lint + unit) and `npm run verify:full` (adds Playwright e2e; oracle `isoroll.dumpZOrderJSON()`).
See [`SPECS.md`](SPECS.md), [`SPECS-practice.md`](SPECS-practice.md), and [`SETUP.md`](SETUP.md) for math, flags, gotchas, and local dev.

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`refs/`](refs/CONTEXT.md) | Captured references for isoroll-module — level-1 links in `refs/REFS.md`; promote to `refs/<name>.yaml` for deep study (schema: `academy/papers/*/refs/CONTEXT.md`). |
| [`src/`](src/CONTEXT.md) | All TypeScript source for isoroll-module. Entry point: module.ts. |
| [`test/`](test/CONTEXT.md) | Verification suites: unit/ (vitest+fast-check, T1 pure math) and e2e/ (Playwright headless Foundry, T2 regression specs). See workspace VERIFY.md. |

| File | Description |
|------|-------------|
| `ISSUES.md` | isoroll-module — Issues |
| `ROADMAP.md` | Pending work only — a finished item is cut, not ticked; done work is deleted and git is the history. See [SPECS.md](SPECS.md) for design decisions and [SETUP.md](SETUP.md) for dev setup. |
| `SETUP.md` | isoroll — Development Setup |
| `SPECS-decisions.md` | Every decision the module is built on, and what each one rules out. |
| `SPECS-practice.md` | What bites when implementing against Foundry, and where each thing lives. |
| `SPECS.md` | isoroll — Specs |
| `eslint.config.js` | ESLint flat config — TypeScript rules for isoroll-module; extends workspace shared rules (R1-R6). |
| `lang/en.json` | ← add first-line comment |
| `lang/pt-br.json` | ← add first-line comment |
| `module.json` | ← add first-line comment |
| `package-lock.json` | ← add first-line comment |
| `package.json` | ← add first-line comment |
| `styles/isoroll.scss` | Global SCSS styles for isoroll-module — settings form, HUD, scene config tab |
| `tsconfig.declarations.json` | ← add first-line comment |
| `tsconfig.json` | ← add first-line comment |
| `vite.config.ts` | Vite build config — bundles isoroll-module to FoundryVTT-compatible IIFE |
| `vitest.config.ts` | Vitest config — T1 unit tests for pure math modules (see workspace VERIFY.md). |
| `vitest.scenario.config.ts` | Loop 5 (.craft/dsl-v2-ts-twin) — scratch config to run the DSL v2 twin user-scenario script, |
<!-- routing:end -->
