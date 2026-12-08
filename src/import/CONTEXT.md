# src/import/
> Programmatic scene manifest import — validate, map, and create tiles/walls (module-walls-import).
> spec: SPECS.md

Manifest wall anchors are scene-grid-normalized (`cols×rows`), NOT per-tile IMAGE-normalized (`import-walls.ts` bridges via `wall-coords.canvasToAnchor`); `importSceneManifest` validates atomically before any Foundry write.
Verify: `npm run test` (`import-*.test.ts`, `manifest-validate.test.ts`); see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the import module — programmatic scene manifest import. |
| `bake-frame.ts` | `cellToWorld` | The bake's grid, the module's world, and the one turn between them. |
| `import-scene-manifest.ts` | `importSceneManifest`, `toV14WallConfig` | Orchestrates a scene-manifest import: validate-before-write atomic guard (C3), then creates |
| `import-tiles.ts` | `manifestTileToData`, `footprintBox`, `spriteFlag` | Pure manifest-tile → Foundry Tile creation-data mapping (C1, T2). v14 center convention. |
| `import-walls.ts` | `manifestWallsToDefs`, `inCells`, `centreline` | Manifest wall[] → per-tile WallDef[] for createWallsFromDefs (C1/C2, T3). Bridges the |
| `manifest-types.ts` | — | Scene manifest shapes for programmatic import — mirrors isoroll-content's scene_manifest.py output. |
| `manifest-validate.ts` | `validateManifest`, `inUnit`, `validateWall`, `validateTile` | Pure structural validator for scene manifests (C3) — mirrors isoroll-content's |
<!-- routing:end -->
