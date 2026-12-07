# src/transform/
> Coordinate math, stage/object counter-transforms, HUD patches — no UI, no PIXI drawing.

Entry facade: [`index.ts`](index.ts) and [`coord-map.ts`](coord-map.ts) (`transformCoord` routes all conversions `fromSys → WORLD → toSys`).

Coordinate systems (`WORLD`, `VIEWPORT`, `SCREEN`, `IMAGE`, `GRID`, `ISO3D`), variable naming, and PIXI/Foundry counter-transform gotchas (`setFlag`, `tokenBase`, box-fit vs baked-sprite placement, `groundFactor`): [`SPECS.md`](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the transform module — stage, object, and coordinate transforms |
| `SPECS.md` | — | Coordinate systems, variable naming, and PIXI/Foundry counter-transform gotchas for `src/transform/`. |
| `bg-transform.ts` | `getBgYScale`, `setBgYScaleOverride`, `applyGridConfigPatch`, `findPreviewContainer` | Background sprite counter-transform: undistorted background while stage is isometric. |
| `constants.ts` | `getProjection`, `currentProjection`, `PROJECTION_TYPES`, `DIMETRIC_2_1` | ← add first-line comment |
| `coord-debug-dom.ts` | `clearDOM`, `drawDOMText`, `getOrCreateDebugDOMLayer`, `drawDOM`, `renderScreen` | DOM helpers and primitive render functions for coordinate debug visualization. |
| `coord-debug.ts` | `drawCoordDebug`, `DEBUG_COORD`, `nativeRender`, `buildTransformContext`, `renderPair` | Coordinate system debug overlay: renders colored markers for each CoordSystem at sample points. |
| `coord-map.ts` | `transformCoord`, `toWorldScreen`, `toWorldViewport`, `toWorldImage`, `toWorldGrid` | ← add first-line comment |
| `coord-sys-grid.ts` | `toWorld`, `fromWorld` | GRID ↔ WORLD: scale by gridSize (canvas pixels per grid unit). |
| `coord-sys-image.ts` | `toWorld`, `fromWorld` | IMAGE ↔ WORLD: normalised [0,1]² texture space via PIXI mesh transform. |
| `coord-sys-iso3d.ts` | `toWorld`, `fromWorld` | ISO3D ↔ WORLD: 3D isometric space with elevation via heightDir. |
| `coord-sys-screen.ts` | `toWorld`, `fromWorld` | SCREEN ↔ WORLD: browser window pixels via viewport affine inverse. |
| `coord-sys-viewport.ts` | `toWorld`, `fromWorld` | VIEWPORT ↔ WORLD: affine matrix inverse/forward. |
| `coord-types.ts` | — | ← add first-line comment |
| `object-transform.ts` | — | ← add first-line comment |
| `ruler-patch.ts` | `registerRulerPatch`, `patchRulerProto`, `applyTileHudPosition`, `patchTileHUDProto`, `applyTokenHudPosition` | ← add first-line comment |
| `stage-transform.ts` | — | Stage isometric transform coordinator: rotation/skew, preview override, object refresh. |
| `tile-mesh-place.ts` | `applyMeshTransform`, `EPS`, `boxFitUniform`, `applyTileCounter`, `setMeshAnchor` | Where a tile's mesh sits and how big it is — the geometry half of the tile counter-transform. |
| `tile-sprite-anchor.ts` | `groundFactor`, `spriteUniformScale`, `spriteAnchorUV`, `spriteOriginWorld`, `readSpriteMeta` | Baked-sprite placement: scale from the sprite's own pixel density, anchor on its origin pixel. |
| `tile-transform-rescale.ts` | `onPreUpdateScene`, `onUpdateSceneGridRescale`, `syncWallsAfterRescale`, `buildRescaleUpdates`, `doRescale` | Grid-rescale scene update handlers: pre-update capture, rescale apply, wall sync. |
| `tile-transform.ts` | `onUpdateTileFlags`, `onPreUpdateTileFlip`, `onRefreshTile`, `applyNativeRefresh` | Tile counter-transform hooks: refreshTile, flag-change trigger, flip mirroring, grid rescale. |
| `token-transform.ts` | `onRefreshToken` | Token counter-transform: refreshToken hook handler. |
<!-- routing:end -->
