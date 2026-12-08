# src/assemble/
> Pure TS twin of the isoroll-content scene assembler (parse, massing, painter-sorted plan) — safe per-stroke, no Foundry/PIXI writes.
> goal: [rpg-isoroll](../../../../brain/goals/rpg-isoroll.md)
> spec: SPECS.md

Must match the Python pipeline (`isoroll-content`) on rotation, painter order, piece selection, and projection; trust `kit.json` sizes, never texture dimensions.
Verify: `npm run test` (`assemble-*.test.ts`, `dsl-v2-*.test.ts`); see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — T6 — public facade for the assembler. Re-exports pure plan + parse + massing, no Foundry/PIXI surface. |
| `assemble.ts` | `pieceFor`, `planScene`, `comparePaintOrder`, `paintOrderBoxes`, `projectBox` | T5 — TS twin of scene_assemble.assemble, returning the pure plan (no rasterization). |
| `layout-dsl-v2-validate.ts` | `validateLevel`, `validateGroups`, `touchesWall`, `collectGroupVoxels`, `reportDoubleBooked` | T4 (dsl-v2-ts-twin, .craft/dsl-v2-ts-twin/3-arch.md) — DSL v2 grid + group validation, split |
| `layout-dsl-v2.ts` | `parseTextV2`, `num`, `isHeader`, `readBlock`, `readDirectives` | T4 (dsl-v2-ts-twin, .craft/dsl-v2-ts-twin/3-arch.md) — "level N:"/"layer X:"/"roof:"/"stair:" |
| `layout-groups.ts` | `diagSolid`, `grpBaseData`, `grpCellVoxels`, `NLVL`, `WALLISH` | T3 (dsl-v2-ts-twin, .craft/dsl-v2-ts-twin/3-arch.md) — pure geometry helpers for sloped-surface |
| `layout-parse.ts` | `validate`, `parseText`, `kind`, `rotateCw`, `splitDirectives` | T3 — TS twin of layout_parse.py (DSL subset): parse, validate, rotate. |
| `layout-serialize.ts` | `toDsl`, `groupLine`, `attrRows`, `levelLines` | T6 (dsl-v2-ts-twin, .craft/dsl-v2-ts-twin/3-arch.md) — Layout -> canonical DSL v2 text, TS twin |
| `load.ts` | `load` | Node-only file loader for the layout DSL. Split out of layout-parse.ts so browser bundles |
| `massing.ts` | `massing`, `floorBoxes`, `runOpenings`, `cellAxis`, `cellWallBoxes` | T4 — TS twin of layout_massing.massing(layout, merge=False) with stairs skipped (C3). |
| `types.ts` | `WALL`, `FLOOR`, `VOID`, `DOOR`, `WINDOW` | T2 — pure types for the deterministic per-cell scene assembler (TS twin of scene_assemble.py). |
<!-- routing:end -->
