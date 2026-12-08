# src/hud/
> HUD patches and DOM helpers for TileHUD and TokenHUD iso-correct positioning.
> spec: SPECS.md

Never position via `render*HUD` hooks or touch `pos.scale` (`_updatePosition` prototype patches live in `transform/ruler-patch.ts`); set height `0` (auto) and align CSS `left` for AppV2 `transform-origin: top-left`.
All direct HUD DOM access goes through `hud-utils.ts`; see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the hud module — HUD patches and DOM helpers |
| `hud-utils.ts` | `hudButton`, `clearIsorollHud`, `appendHudButtons`, `onHudAction`, `onHudToggle` | Façade to Foundry's HUD DOM. All direct HUD jQuery access lives here. |
| `tile-hud.ts` | `buildDoorBtn`, `buildHudButtons` | TileHUD wall control buttons. |
| `token-hud.ts` | — | TokenHUD repositioning is handled by patchTokenHUDProto in ruler-patch.ts, |
<!-- routing:end -->
