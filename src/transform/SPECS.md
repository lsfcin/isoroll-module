# src/transform — Specs
> Coordinate systems, variable naming, and PIXI/Foundry counter-transform gotchas for `src/transform/`.

Split from [`CONTEXT.md`](CONTEXT.md) on 2026-12-07 to keep `CONTEXT.md` under `CONTEXT_HEAD_BLOCK`.

## Coordinate Systems

| System | Unit | Notes |
|--------|------|-------|
| `WORLD` | canvas px | Hub. `tile.document.x/y` = CENTER; `token.document.x/y` = TOP-LEFT |
| `VIEWPORT` | canvas element px | Affine matrix inverse of stage worldTransform |
| `SCREEN` | browser px | VIEWPORT + `getBoundingClientRect()` offset |
| `IMAGE` | [0,1]² | Per-mesh texture UV. `(0,0)` = top-left, `(1,1)` = bottom-right |
| `GRID` | grid units | `world = grid × gridSize` |
| `ISO3D` | mixed | `x/y` = WORLD footprint at elev=0, `z` = elevation in gridDistance units |

All conversions: `fromSys → WORLD → toSys` via `transformCoord()`. Curried API: `toWorld(params)(point)` / `fromWorld(params)(point)` in each `coord-sys-*.ts`.

## Variable Naming

| Name | Meaning |
|------|---------|
| `gridSize` | `canvas.grid.size` — canvas px per grid unit |
| `gridDist` | `canvas.grid.distance` — world distance per grid unit |
| `elevPx` | elevation in canvas px: `elevToCanvas(elev, gridSize, gridDist)` |
| `heightDir` | `proj.heightDir` — `{x:1, y:-1}` for all built-in presets |
| `baseCenterWorld` | tile CENTER + elevation offset: `doc.x + heightDir * elevPx` |
| `anchorUV` | IMAGE-space UV that maps to `baseCenterWorld` (anchor pivot) |
| `imgOffPx` | `imageOffset * gridSize` — WORLD-space displacement from `baseCenterWorld` to mesh.x/y |

## Key Gotchas

- **`setFlag` does NOT trigger `refreshTile`**: `Tile._onUpdate` only sets render flags for `x/y/width/height/rotation/alpha/elevation`. `onUpdateTileFlags` detects `flags.isoroll.*` in `changes` and sets `{ refreshMesh: true }` manually.
- **`mesh.scale.set()` is absolute** (safe every refresh); only guard `*=` patterns.
- **Animation frames fire `refreshMesh`, not `refreshPosition`**: do NOT capture `tokenBase` on `refreshMesh` or offset drifts.
- **`imageOffset` coordinate space**: stored as `canvas_px / gridSize` (WORLD displacement normalized). `mesh.x = baseCenterWorld.x + imgOff.x * gridSize`; convert to IMAGE via two `transformCoord` calls and subtract.
- **Two placement rules, one hook (`tile-mesh-place.ts`)**, chosen by `flags.isoroll.sprite`:
  - *Box fit* (hand-placed art): `applyTileCounter` → temp `anchor=(0.5,0.5)` at `boxTopCenter` → `anchorUV = WORLD→IMAGE(baseCenterWorld)` → `mesh.x/y = baseCenterWorld + imgOffPx`.
  - *Baked sprite* (imported manifest): scale `a * gridSize / pxPerVoxel`, anchor `originPx / texSize`; mesh lands on footprint's screen-TOP corner.
- **Screen factor `a = cos(rotation + skewY)`** (`groundFactor`, ~0.894 for dimetric 2:1): a 1×1 cell projects to `2a*gridSize` wide; omitting `a` is off by √5/2 = 1.118.
- **`coord-sys-image.ts` uses `Math.abs(scale.x)`** (UV mirrored for flipped tiles).
- **`worldTransform` cache on `canvasReady`**: stale until next PIXI frame. Use `syncHudAfterStageApply()` in `stage-transform.ts`; never call `stage.updateTransform()`.
- **HUD patches**: `ruler-patch.ts` patches prototypes; never use `renderTileHUD`/`renderTokenHUD` hooks.
