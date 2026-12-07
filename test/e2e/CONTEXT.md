# e2e
> Headless Playwright end-to-end tests against live Foundry VTT v14 (B-spec regressions and golden visual diffs).
> spec: none

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`assets/`](assets/CONTEXT.md) | Tracked fixture scenes and baked tile assets used by Playwright e2e tests. |

| File | API | Description |
|------|-----|-------------|
| `dsl-v2-twin-scenario.test.ts` | `runPythonOracle`, `tsLevelsAsPairs` | Loop 5 (.craft/dsl-v2-ts-twin/5-user.md) — DSL v2 twin guarantee, scripted end-to-end scenario. |
| `fixtures/calibration-scene.json` | — | ← add first-line comment |
| `fixtures/l-room.manifest.json` | — | ← add first-line comment |
<!-- routing:end -->
