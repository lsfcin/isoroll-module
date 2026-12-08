# src/gizmos/
> Handle factories, mesh corner helpers, and image drag math — shared by tiles and tokens.

`handlePositions()` and `makeHandleForType()` take scalar `heightDirX, heightDirY` params (call sites pass `proj.heightDir.x / .y`).
`img-drag.ts` math returns WORLD-space canvas-px displacements; `createRotateBlocker()` masks Foundry's native rotate handle.

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the gizmos module — handle factories, image drag math, mesh corner helpers |
| `handle-draw.ts` | `HANDLE_SIZE`, `HALF` | Size constants for gizmo handles — used by bg-gizmos, tile-gizmos, token-gizmos. |
| `handle-factories.ts` | `createRotateBlocker` | Handle utilities — rotate-blocker factory only. |
| `img-drag.ts` | `projectImgOffset`, `projectImgYScale`, `projectImgScale`, `IMG_YSCALE_SNAP_PX` | Shared pure-math helpers for image-manipulation drag (offset, scale, Y-scale). |
| `mesh-corners.ts` | `imageBottomLeft`, `imageTopRight`, `imageBottomCenter`, `imageTopCenter`, `snapQuarterPx` | Mesh corner, snap, and client-to-canvas coordinate helpers for gizmo placement. |
<!-- routing:end -->
