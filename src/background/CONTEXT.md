# src/background/
> Background image gizmos for GridConfig: HTML injection, PIXI handles, and drag math.
> spec: SPECS.md

Instance-patch `app._processSubmitData` (native skips module fields) and include `bgYScale` in `scY` centering (`updateTransform`).
`renderGridConfig` also fires on Reset Changes while the preview container persists; see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the background module — background image gizmos for GridConfig |
| `bg-drag.ts` | `commitBgDrag`, `BG_YSCALE_SNAP_PX` | Drag math for BackgroundGizmos: translate, uniform scale, Y-scale. |
| `bg-gizmos-geom.ts` | `computeBgGeom`, `bgCorner` | Background gizmo corner/scale geometry, extracted from bg-gizmos.ts. |
| `bg-gizmos.ts` | — | Interactive handles + dashed contour for background image, shown only in GridConfig. |
| `bg-html-keys.ts` | `buildKeyHandler`, `buildWheelHandler`, `isCtrlArrowCode`, `isBareArrowCode`, `nudgeInput` | Keydown/wheel handler builders for GridConfig arrow-key + scroll background nudging, extracted from bg-html.ts. |
| `bg-html-yscale.ts` | `setupYScaleField`, `insertYScaleField`, `bindYScaleInput`, `patchSubmitData` | Vertical Scale field injection + _processSubmitData patch for GridConfig, extracted from bg-html.ts. |
| `bg-html.ts` | — | GridConfig HTML injection: Vertical Scale field, key/wheel handlers, _processSubmitData patch. |
<!-- routing:end -->
