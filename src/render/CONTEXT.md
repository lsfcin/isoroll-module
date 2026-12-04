# src/render/
> Central PIXI layer registry for all isoroll overlay layers.

## Files

| File | Responsibility |
|------|---------------|
| `layer-manager.ts` | `LayerManager` — `ensureLayer(key)`, `bringToTop(key)`, `clearLayer(key)`, `declareOrder()`. All PIXI overlay containers (gizmos, overlays, walls) are registered here to control z-order. |

## Routing

| Subdirectory | Description |
|--------------|-------------|
| _(none)_ | All files at this level |

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the render module — central PIXI layer registry |
| `fog-apply.ts` | `docAlpha`, `applyDocState`, `getViewers`, `applyTokenFogContainer`, `applyTokenFog` | Public fog-state application: docAlpha, getViewers, applyTokenFog*, applyTileFog. |
| `fog-helpers.ts` | `clearSeenTiles`, `saveSessionToStorage`, `tryRestoreFromStorage`, `maybeInvalidateRestoredTiles` | Fog-of-war session storage and tile visibility helpers. Re-exports public fog API. |
| `fog-state.ts` | `isRestoreChecked`, `setRestoreChecked`, `isGM`, `testPointVisible`, `buildPerimeterPoints` | Fog system shared state, private helpers, and per-frame computation. |
| `iso-geometry.ts` | `IsoGeometry`, `pt`, `buildVerts` | Footprint math for tiles and tokens. |
| `iso-renderer-paint.ts` | `paintSpec` | PIXI paint helpers for IsoRenderer. |
| `iso-renderer-types.ts` | — | shared type declarations for the IsoRenderer façade. |
| `iso-renderer.ts` | `isoRendererSightRefresh`, `IsoRenderer` | Rendering façade — single entry point for all isoroll visuals. |
| `iso-sprite-layer.ts` | `IsoSpriteLayer` | Iso Sprite Layer — PIXI.Container on canvas.stage outside VisibilityFilter scope. |
| `iso-tile-debug-paint.ts` | `makeText`, `drawCutLines`, `drawCutMarkers`, `drawFrontierDots`, `drawSliceOutlines` | PIXI drawing helpers for the iso tile debug overlay. |
| `iso-tile-debug.ts` | `drawSliceDebug`, `maybeDrawSliceDebug`, `clearSliceDebug`, `clearAllSliceDebug`, `drawGridDebug` | visual debug overlay for iso tile slices |
| `iso-tile-depth.ts` | `frontierFaces`, `sliceDepthCell`, `tileSortBand`, `DEPTH_SCALE`, `TOKEN_BAND` | slice→cell depth assignment and zIndex banding for the iso sprite layer. |
| `iso-tile-fog-sync.ts` | `syncAllTileFog` | per-tile fog application broadcast to all slices (sightRefresh path). |
| `iso-tile-geom.ts` | `gridMetrics`, `tileSliceCount`, `computeSliceCuts`, `sliceStateChanged` | pure slice-cut math: grid metrics, frontier-face projection, structural diff. |
| `iso-tile-rects.ts` | `dumpStageMetrics`, `dumpTileRects`, `stageRect`, `assetOf`, `flagNumber` | dumpTileRects — where every tile's sprite ACTUALLY landed, as numbers. |
| `iso-tile-renderer.ts` | `IsoTileRenderer` | IsoTileRenderer — depth-sorted iso-diagonal sliced tile sprites for the iso layer. |
| `iso-tile-slice-build.ts` | `getMesh`, `cloneSliceTexture`, `syncSlicePos`, `initSliceAnchor`, `buildSlice` | PIXI sprite construction for tile slices (split from iso-tile-geom). |
| `iso-tile-state.ts` | `tileSlices`, `tileSliceCuts` | shared registries for live tile slices and their slice-cut state. |
| `iso-tile-zdebug.ts` | `debugSlices`, `debugGrid`, `debugZOrder`, `scheduleDumpZOrder`, `consumeDumpFlag` | console/z-order debug switches and dump for iso tile slices. |
| `iso-tile-zsync.ts` | `tileBand`, `syncTileZ`, `schedulePeerResync` | per-slice z/visibility assignment and cross-tile peer band resync. |
| `iso-token-renderer.ts` | `getMesh`, `cloneSprite`, `syncSprite`, `tokenClones`, `IsoTokenRenderer` | IsoTokenRenderer: depth-sorted token clone sprites for the iso layer. |
| `layer-manager.ts` | `destroyMapped`, `LayerManager`, `LAYER_KEYS`, `stage` | Central PIXI layer registry: creation, z-order policy, and teardown for all overlay layers. |
| `mesh-accessor.ts` | `meshQuad`, `boundsOf`, `meshBounds`, `MeshAccessor` | Typed, null-safe reader of tile/token mesh geometry. |
| `render-gate.ts` | — | Dual role: (1) renderer registry — module.ts calls registerToken/Tile to enroll renderers; |
| `render-lifecycle-state.ts` | `classifyToken`, `classifyTile` | Shared state type and classifier helpers for render-lifecycle handlers. |
| `render-lifecycle-tile.ts` | `drawTile`, `refreshTile`, `flagsChangeTile`, `selectTile`, `deselectTile` | Tile-specific lifecycle handlers: draw, refresh, flags, select/deselect, destroy. |
| `render-lifecycle-token.ts` | `drawToken`, `refreshToken`, `flagsChangeToken`, `selectToken`, `deselectToken` | Token-specific lifecycle handlers: draw, refresh, flags, select/deselect, destroy. |
| `render-lifecycle.ts` | `registerTokenRenderer`, `registerTileRenderer`, `onCanvasReady`, `onCanvasTeardown`, `onSceneChange` | Named lifecycle entry points for all rendering decisions. |
| `tile-renderer.ts` | — | ← add first-line comment |
| `token-renderer.ts` | — | ← add first-line comment |
<!-- routing:end -->
