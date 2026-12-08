# src/draw/
> PIXI drawing utilities: constants, dashed shapes, mesh contour, 3D box geometry, and ground shadows.

`shapes.ts` stays pure PIXI primitives (no domain constants); `volume-box.ts` is purely functional (no canvas reads, uses `heightDir` from projection).
Shared by `tiles/`, `tokens/`, and `gizmos/` overlays.

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the draw module — PIXI drawing utilities and geometry |
| `constants.ts` | `ORANGE`, `BLACK`, `DASH_LEN`, `GAP_LEN`, `ANCHOR_DASH` | Visual constants shared across all overlay and gizmo drawing code. |
| `contour.ts` | `drawMeshContour` | Unified dashed image-contour drawing shared by tile and token overlays. |
| `shadow.ts` | `shadowTexture`, `shadowAlpha`, `circleTexture`, `rectTexture` | Ground shadow — cached radial gradient textures, elevation-scaled opacity. |
| `shapes.ts` | `suppressMipmap`, `drawDash`, `drawDashedContour` | Pure PIXI drawing primitives — no domain knowledge, no constants imported. |
| `volume-box.ts` | `drawAnchorLine`, `drawBox` | PIXI drawing utilities for the 3D volume box. Purely functional — no canvas reads. |
<!-- routing:end -->
