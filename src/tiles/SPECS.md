# src/tiles — Specs
> Tile overlay, gizmo drag commit rules, and Foundry refresh gotchas.

## Key Gotchas

- **`hasPreview` blink guard:** during drag-drop, Foundry fires `refreshTile` on the original tile (with old doc position) before destroying the preview clone. Guard `if (tile.hasPreview) return` in overlay/gizmo refresh to suppress this frame.
- **`imageOffset` stored as `WORLD-px / gridSize`:** `startImgOffX = imgOff.x * gridSize` in `beginDrag`; stored back as `imgOffX / gridSize`. Displacement is in WORLD space relative to `baseCenterWorld`.
- **Drag commits:** `commitDrag` calls `setFlag` for image handles (`imgOffset`/`imgScale`/`imgYScale`) and `document.update` for volume handles; `startPointerDrag` currently calls `commitDrag` on both move and end (see B14 in `ISSUES.md`).
