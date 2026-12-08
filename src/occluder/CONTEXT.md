# src/occluder/
> Tile alpha fade when a token moves behind it.

Iso-sliced tiles (`tileSlices.has(tile.id)`) must keep native `mesh.alpha = 0` so `canvas.perception.update()` cannot flash the native mesh; see [`../../SPECS-decisions.md`](../../SPECS-decisions.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the occluder module — tile alpha fade when a token moves behind it |
| `occluder.ts` | `evaluateAll` | Alpha occlusion — fades tiles when a token is behind them. |
<!-- routing:end -->
