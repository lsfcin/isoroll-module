# core
> ← add description

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the core module — module ID, volume flags, and shared utilities |
| `canvas-env.ts` | `CanvasEnv` | Single typed accessor for canvas/game globals. |
| `flags.ts` | `getElevation`, `isTransformedToken`, `isTransformedTile`, `MODULE_ID` | ← add first-line comment |
| `history.ts` | `IsoHistory` | Canonical pre-drag history push. Unifies the 4 inconsistent canvas.X.history.push sites. |
| `hook-registry-placeables.ts` | `registerTileAndTokenHooks` | Tile/token placeable hooks — split from hook-registry.ts (200-line gate). Same rules: |
| `hook-registry.ts` | `registerAllHooks`, `registerCanvasAndSceneHooks` | Central hook registry — all Hooks.on/once calls in one place (placeable hooks split |
| `module.ts` | `registerIsorollGlobal` | ← add first-line comment |
| `settings.ts` | `registerVolumeSettings` | ← add first-line comment |
| `util.ts` | `suppressTooltip`, `scheduleWrap`, `canvasZoom`, `gridDistance`, `elevToCanvas` | ← add first-line comment |
<!-- routing:end -->
