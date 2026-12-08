# src/ui — Specs
> AppV2 config tab injection gotchas for SceneConfig, TileConfig, and TokenConfig.

## Key Gotchas

- **Double-inject guard in `addIsorollTab`:** if `renderSceneConfig` (or config render) fires more than once for the same dialog, the Iso tab can appear twice unless guarded (`$html.find('a[data-tab="' + TAB + '"]').length`).
- **AppV2 `stopPropagation` stale `tabGroups`:** clicking a custom tab stops propagation, leaving `tabGroups[group]` stale. Clicking back to native tabs requires explicit `addClass("active")` on the content section.
