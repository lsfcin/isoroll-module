# isoroll — Specs

> Design decisions, algorithms, conventions, and repo structure.

## Core Principles

1. **Reliability** — no glitches, no flicker, no broken transforms at edge cases
2. **Speed** — optimized render path, no unnecessary recomputation
3. **UX magic** — WYSIWYG editing, gizmo handles, anticipate intent, no bureaucratic menus

## Projection Math

Dimetric 2:1 applied to `canvas.app.stage`:
- `rotation = -45°`, `skewX = skewY = 18.435°`, `ratio = 2.0`, `counterFactor = √10/4 ≈ 0.7906`
- Grid untouched; objects with `transformToken/Tile = false` counter-transform; `true` renders as-is in iso space.

## Flags

| Flag | Type | Scope | Default | Purpose |
|------|------|-------|---------|---------|
| `flags.isoroll.enabled` | boolean | scene | false | Enable isometric stage transform |
| `flags.isoroll.transformBackground` | boolean | scene | false | Apply isometric to background image |
| `flags.isoroll.projection` | string | scene | `"dimetric_2_1"` | Projection preset key; `"custom"` enables 4 extra flags |
| `flags.isoroll.customRotation` | number | scene | -45 | Custom projection rotation (degrees) |
| `flags.isoroll.customSkewX` | number | scene | 18.435 | Custom projection skewX (degrees) |
| `flags.isoroll.customSkewY` | number | scene | 18.435 | Custom projection skewY (degrees) |
| `flags.isoroll.customRatio` | number | scene | 2.0 | Custom projection vertical ratio |
| `flags.isoroll.transformToken` | boolean | token | false | Apply isometric stage to token sprite |
| `flags.isoroll.transformTile` | boolean | tile | false | Apply isometric stage to tile sprite |
| `flags.isoroll.boundHeight` | number | tile+token | tile:1 / token:2 | 3D volume height in grid units (token default from `defaultTokenHeight`) |
| `flags.isoroll.imageOffset` | {x,y} | tile+token | {0,0} | WORLD-space displacement from natural center, normalized by gridSize |
| `flags.isoroll.imageScale` | number | tile+token | 1 | Image uniform scale multiplier |
| `flags.isoroll.imageYScale` | number | tile+token | 1 | Image Y-axis scale multiplier |
| `flags.isoroll.backgroundYScale` | number | scene | 1 | Background image Y-scale multiplier (GridConfig Vertical Scale) |
| `flags.isoroll.tileFlipped` | boolean | tile | false | Swap tile width↔height (mirror) |
| `flags.isoroll.showImageManipulation` | boolean | tile+token | true | Show image contour + imgOffset/imgScale/swapSide handles on select |
| `flags.isoroll.showVolumeManipulation` | boolean | tile+token | true | Show 3D box + elevation handle on select |
| `flags.isoroll.presetEnabled` | boolean | tile+token | true | Opt-out of image preset auto-apply/upsert for this object |
| `flags.isoroll.sprite` | `{originPx:{x,y}, pxPerVoxel}` | tile | — | Baked-sprite geometry from imported manifest (`transform/tile-sprite-anchor.ts`) |
| `flags.isoroll.cell` | `{u,v}` | tile | — | Bake-frame cell an imported tile came from (`import/import-tiles.ts`) |

---

<!-- routing:start -->
## Routing

| Part | Description | Governs |
|------|-------------|---------|
| [`SPECS-decisions.md`](SPECS-decisions.md) | Every decision the module is built on, and what each one rules out. | src/ |
| [`SPECS-practice.md`](SPECS-practice.md) | What bites when implementing against Foundry, and where each thing lives. | src/, test/ |
<!-- routing:end -->
