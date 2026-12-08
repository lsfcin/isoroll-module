# src/import — Specs
> Scene manifest import pipeline, validation guarantees, and coordinate conventions.

## Contract

- **Validate-before-write:** `importSceneManifest()` validates the full manifest (`validateManifest()`, mirroring `isoroll-content/src/cli/wall_schema.py`) before creating any Foundry tiles or walls. Exposed on `globalThis.isoroll`.
- **v14 tile center convention:** `import-tiles.ts` (`manifestTileToData()`) maps manifest tiles to Foundry Tile creation data using v14 center coordinates (`x`, `y`) and sets `flags.isoroll.sprite` / `flags.isoroll.cell`.
- **Coordinate conventions:** manifest wall anchors are **scene-grid-normalized** (over the full `cols × rows` layout), distinct from per-tile IMAGE-normalized `WallDef` space. `import-walls.ts` bridges them via `wall-coords.canvasToAnchor` (`.craft/module-walls-import/3-arch.md` Deferred #1); `bake-frame.ts` converts bake-grid cells to world space.
