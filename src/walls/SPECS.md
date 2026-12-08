# src/walls — Specs
> Coordinate conventions, undo interception, and overlay invariants for linked walls.

## Coordinate Conventions

- Wall anchor points are stored in **IMAGE `[0,1]²` space** (same as `imageOffset` UV).
- `canvasToAnchor()` / `anchorToCanvas()` in `wall-coords.ts` convert between IMAGE and WORLD, accounting for tile position, elevation (`heightDir.x = +1, heightDir.y = -1` hardcoded for all isoroll projections), and `imageOffset`.

## Lifecycle & Overlay Invariants

- **Live drag & preview clones:** `WallOverlay` computes wall coordinates from `imageRect(tile.document) + anchor` (not `wdoc.c`), and `tile-gizmos` marks `_dragActive` via `WallManager.markWallDrag` so `hide()` is suppressed during gizmo move drags.
- **Undo interception:** `wall-keys.ts` intercepts `Ctrl+Z` on the Tiles layer to route `WallHistory` ahead of Foundry's tile history.
- **Paste cloning:** `wall-paste.ts` preserves linked walls across tile copy/paste (`B30`).
