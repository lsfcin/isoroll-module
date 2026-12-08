# test
> Verification suites: unit/ (vitest + fast-check) and e2e/ (Playwright headless Foundry). See workspace VERIFY.md.
> spec: SPECS.md

`unit/` (`npm run test`) runs pure math with `unit/setup.ts` stubs; `e2e/` (`node test/e2e/run.mjs`) asserts on `isoroll.dumpZOrderJSON()`, never pixels.
`ISSUES.md` status flips to `FIXED` only with a matching `b<N>-<name>.spec.mjs` spec (open bugs mark `xfail`); see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`e2e/`](e2e/CONTEXT.md) | Headless Playwright end-to-end tests against live Foundry VTT v14 (B-spec regressions and golden visual diffs). |
| [`unit/`](unit/CONTEXT.md) | — |

| File | Description |
|------|-------------|
| `manual/cabin-test.js` | Manual test setup — builds the cabin test scene from scratch in a live world. |
<!-- routing:end -->
