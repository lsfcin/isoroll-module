# src/walls/
> Linked wall system: generate, sync, door, undo, overlay, and lifecycle management.
> spec: SPECS.md

Wall anchors live in IMAGE `[0,1]²` space (`wall-coords.ts` bridges to WORLD with hardcoded `heightDir = {x:+1, y:-1}`, elevation, and `imageOffset`).
Gizmo move drags must call `markWallDrag` / `clearWallDrag` so `WallOverlay` stays live; see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the walls module — linked wall system |
| `wall-coords.ts` | `wallsLayer`, `scene`, `tileRect`, `imageRect`, `imageRectAt` | Canvas coordinate helpers and Foundry shims for the walls system. |
| `wall-crud.ts` | `generateBaseWallDefs`, `createWallsFromDefs`, `deleteLinkedWalls`, `linkSelectedWalls`, `unlinkAllWalls` | Create, delete, link, and extract linked wall documents for a tile. |
| `wall-dblclick.ts` | `wallDblClick` | Shared double-click detection for wall overlay handles. |
| `wall-door.ts` | `applyDoorBehavior`, `cycleDoorBehavior` | Door-behavior application and cycling for linked-wall tiles. |
| `wall-flags.ts` | `getLinkedWallIds`, `setLinkedWallIds`, `pruneLinkedWalls`, `getDoorBehavior`, `setDoorBehavior` | Linked-wall and door-behavior flag accessors for tile documents. |
| `wall-history.ts` | `WallHistory`, `tileHistLen`, `undoToggle`, `undoMove`, `undoCreate` | Undo stack for isoroll wall operations on the Tiles layer. |
| `wall-keys.ts` | `handleKeydown`, `currentTileHistLen`, `isInputTarget` | Ctrl+Z keydown interception — routes undo to WallHistory ahead of Foundry's tile history. |
| `wall-manager-impl.ts` | `handleNativeSizeChange`, `scheduleWallUpdate`, `doUpdateWall`, `wrap` | Implementation helpers for WallManager hook handlers (split out to stay under 200 lines). |
| `wall-manager.ts` | `wrap` | ← add first-line comment |
| `wall-overlay-ops.ts` | `wallColor`, `drawEpDot`, `drawWallLine`, `lineVis`, `toCanvas` | Per-wall IsoRenderer drawing + endpoint drag logic. |
| `wall-overlay-select.ts` | `drawWallSelect`, `toggleWallLink`, `renderSelectWall` | Wall select-mode overlay: toggle link, double-click to open sheet, render select handles. |
| `wall-overlay.ts` | — | PIXI overlay: shows linked walls when tile is selected, with select-mode picking. |
| `wall-paste.ts` | `onPreCreateTilePaste`, `onCreateTilePaste`, `pendingPasteWalls` | Tile paste/duplicate wall cloning — preserves linked walls across copy operations (B30). |
| `wall-sync.ts` | `updateLinkedWallPositions`, `flipLinkedWallAnchorsX` | Linked-wall position synchronization when a tile moves or flips. |
| `wall-types.ts` | — | ← add first-line comment |
<!-- routing:end -->
