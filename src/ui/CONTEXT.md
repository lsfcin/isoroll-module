# src/ui/
> Config form tab injection for SceneConfig, TileConfig, and TokenConfig (AppV2).
> spec: SPECS.md

Guard `addIsorollTab` against repeated render hooks; custom tab `stopPropagation` leaves AppV2 `tabGroups` stale so native-tab switches need explicit `active` class restoration.
See [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the ui module — config form tab injection for SceneConfig, TileConfig, TokenConfig |
| `scene-config-html.ts` | `readSceneFlags`, `buildSceneHtml`, `PROJ_KEYS`, `PROJ_LOC_KEYS`, `projOptionHtml` | HTML builders for the scene-config Isoroll tab panel. |
| `scene-config.ts` | `onRenderSceneConfig`, `numInput`, `getFlagValue`, `syncPreview`, `bindSceneEvents` | ← add first-line comment |
| `tab-helpers.ts` | `addIsorollTab`, `flagNumber`, `flagSelect`, `flagCheckbox`, `findNav` | AppV2 tab injection and flag checkbox builder shared across TileConfig, TokenConfig, SceneConfig. |
| `tile-config-html.ts` | `buildWallSection`, `buildDoorSection`, `readTileFlags`, `buildTileTabHtml`, `buildDoorSectionInner` | HTML builders for the tile-config Isoroll tab panel. |
| `tile-config.ts` | `onRenderTileConfig`, `bindDoorEvents`, `bindWallEvents`, `bindFlagChanges`, `bindShadowToggle` | ← add first-line comment |
| `token-config.ts` | `onRenderTokenConfigState`, `onCloseTokenConfig`, `onRenderTokenConfigTab`, `buildShadowElevHtml`, `buildTokenTabHtml` | Registers the isoroll Iso tab in the TokenConfig AppV2 sheet. |
<!-- routing:end -->
