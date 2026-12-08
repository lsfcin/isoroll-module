# src/tiles/
> Tile volume overlay (3D box + contour) and interactive gizmos (resize, elevation, image handles).
> spec: SPECS.md

Guard `if (tile.hasPreview) return` in overlay/gizmo refresh to prevent drag-drop blink; `imageOffset` is WORLD-px / `gridSize` relative to `baseCenterWorld`.
See [SPECS.md](SPECS.md) for drag-commit details (`B14` in `ISSUES.md`).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the tiles module — tile volume overlay and interactive gizmos |
| `tile-drag-commit.ts` | `commitDrag`, `commitSizeDrag`, `commitPosDrag` | Commit helpers: apply drag results to TileDocument with undo-suppressed updates. |
| `tile-drag-history.ts` | `storeDragHistory`, `buildHistorySize`, `buildHistoryPos`, `pushDragHistory` | History helpers: push pre-drag document state into canvas.tiles.history for Ctrl+Z. |
| `tile-drag.ts` | `handlePositions`, `projectDrag`, `handleTypeMap`, `applyScaleDrag`, `applySizeDrag` | Pure drag-math helpers for VolumeGizmos: axis projection, snapping, handle positions. |
| `tile-gizmos-drag.ts` | `swapSide`, `beginDrag`, `handlePointerDown` | Drag and swap-side interaction logic for VolumeGizmos handles. |
| `tile-gizmos-render.ts` | `isFlat`, `handleCursor`, `handleVisual`, `circleVisual`, `rectVisual` | Visual factory helpers for VolumeGizmos handles: shape specs, cursor, and flatness flag. |
| `tile-gizmos.ts` | — | Interactive square handles for tile volume (width, height, boundHeight, elevation) + Flip button. |
| `tile-overlay.ts` | — | Renders a 3D bounding box on selected tiles (VOLUME_OVERLAY) + always-on shadow (TILE_SHADOW). |
<!-- routing:end -->
