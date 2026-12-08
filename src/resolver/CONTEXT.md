# src/resolver/
> Asset stance fallback chain for token sprite resolution.

Walks the stance fallback chain (`attack/shoot/cast/... -> ready -> idle`) to pick the best available token sprite; see [`../../SPECS-decisions.md`](../../SPECS-decisions.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the resolver module — asset stance fallback chain |
| `asset-resolver.ts` | `stanceFallbackChain`, `resolveTokenAsset`, `resolveBestTokenAsset`, `resolveTileAsset` | ← add first-line comment |
<!-- routing:end -->
