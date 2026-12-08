# src/hud — Specs
> HUD positioning contract and AppV2 DOM invariants for TileHUD and TokenHUD.

## Key Gotchas

- **Prototype `_updatePosition` patch:** positioning is patched on `CONFIG.Tile/Token.hudClass.prototype._updatePosition` in `src/transform/ruler-patch.ts` (`TokenHud` in `token-hud.ts` is a no-op shell). Never use `renderTileHUD`/`renderTokenHUD` for positioning — they miss document-update re-renders and RAF timing can stomp Foundry's `transform: scale(uiScale)`. Set only `pos.left`/`top`/`width`, never `pos.scale`.
- **AppV2 `transform-origin: top-left`:** `CSS left = tile visual left edge = center.left - visualCssW / 2`. Height is set to `0` (auto) to avoid `docH` dependency across tile dimension swaps.
- **DOM facade:** all direct HUD jQuery/DOM access lives in `hud-utils.ts`.
