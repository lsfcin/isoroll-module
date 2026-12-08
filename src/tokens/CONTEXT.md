# src/tokens/
> Token selection overlay (box, contour, handles, shadow) and always-visible indicators (elevation line).

Selection content lives in `token-gizmos.ts`; always-visible ground shadow, elevation line, and unselected label live in `token-background.ts` (hooked on `controlToken` + `refreshToken`).
Elevated indicators must pass ground-center `testPoint` to `IsoRenderer` (`../../SPECS-decisions.md`).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the tokens module |
| `token-background-color.ts` | `resolveUserColor`, `resolveElevLineColor` | Elevation line color helpers: resolve user color and elev-line color for a token. |
| `token-background-render.ts` | `renderShadow`, `renderIndicator`, `renderLabel`, `drawIndicator` | Render helpers for TokenBackground: shadow, elevation indicator, and label layers. |
| `token-background-state.ts` | `getState`, `buildGeoKey`, `buildShadowKey` | Background state key builders: cache keys for geo and shadow layers. |
| `token-background.ts` | — | Always-visible token indicators: ground shadow (sight-tracked), elevation line, elevation label. |
| `token-elev-drag.ts` | `beginElevDrag`, `pushElevHistory`, `commitElevDrag` | Elevation drag logic for TokenElevGizmo — extracted to keep gizmo file under line limit. |
| `token-gizmos-drag.ts` | `showVolHandle`, `beginDrag`, `pushHistory`, `commit` | Drag logic and vol/img handle setup extracted from TokenGizmos. |
| `token-gizmos.ts` | — | Selection overlay for tokens: image handles, volume box, image contour, elevation handle. |
<!-- routing:end -->
