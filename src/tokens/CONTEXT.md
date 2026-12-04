# src/tokens/
> Token selection overlay (box, contour, handles, shadow) and always-visible indicators (elevation line).

## Files

| File | Responsibility |
|------|---------------|
| `token-gizmos.ts` | `TokenGizmos` — ALL selection-based content: image handles (circle/squares), volume box, image contour, elevation handle/label, test sprite, ground shadow. Hook: `controlToken` + `refreshToken`. |
| `token-background.ts` | `TokenBackground` — always-visible indicators: elevation line + unselected label. Hook: `controlToken` + `refreshToken`. |
| `token-elev-drag.ts` | Elevation drag logic (used by TokenGizmos). |

## Routing

| Subdirectory | Description |
|--------------|-------------|
| _(none)_ | All files at this level |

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
