# src/assemble — Specs
> Contract for the pure TypeScript scene assembler twin (`isoroll-content` pipeline parity).

## Contract

- **Pure plan, external rasterization:** `planScene` never touches PIXI, Foundry documents, or pixels; callers rasterize `AssemblyPlan` (PIXI compositor in Foundry, Node/`pngjs` compositor in `test/unit/helpers/composite.ts`).
- **Python pipeline parity:** rotation, painter order, piece selection, projection, and DSL v2 parsing/serialization must match `isoroll-content` (`scene_assemble.py`, `layout_parse.py`, `layout_massing.py`; adversarial pins in `.craft/ts-assembler/3-arch.md`).
- **Kit dimensions:** piece sizes are trusted from `kit.json` metadata, never read from loaded textures.
- **Browser bundle boundary:** Node-only file loading (`load.ts`) stays separate from `layout-parse.ts` so browser bundles stay clean.
