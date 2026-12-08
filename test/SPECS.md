# test — Specs
> Verification layout, regression spec rules, and oracle invariants for unit and e2e suites.

## Layout

- **`unit/` (`npm run test`, vitest + fast-check):** pure math tests (`iso-tile-depth`, `iso-tile-geom`, `coord-map`, `assemble-*`, `dsl-v2-*`, `import-*`, `painter-*`) with minimal Foundry/PIXI stubs in `unit/setup.ts`.
- **`e2e/` (`node test/e2e/run.mjs`, Playwright headless Foundry):** fixture scenes (`fx-*`), `isoroll.dumpZOrderJSON()` oracle assertions, and one spec per `ISSUES.md` bug (`b<N>-<name>.spec.mjs`).

## Rules

- Regression specs are named `b<N>-<name>.spec.mjs` — `ISSUES.md` status flips to `FIXED` only with a matching spec (enforced by workspace hook).
- Specs for `OPEN` bugs set `xfail` with the bug id; the runner treats their failure as expected and flags `XPASS` when the bug is gone.
- Oracles assert on the JSON dump only, never on pixels; the dump calls live-path functions (never re-derives depth). (Exception: offline unit pixel-diff golden tests in `unit/assemble-golden.test.ts`.)
- Every visually-confirmed bug exports its scene as a fixture under `test/e2e/`.
