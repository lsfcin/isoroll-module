# src/preset/
> Image preset system: auto-save and auto-apply per-tile/token/background image settings.
> spec: SPECS.md

Skip `createTile` `doc.update()` on cache hit (`preCreateTile` `updateSource` already applied, avoids sprite blink); pass `{ notify: false }` as param 5 (not 4) of `FilePicker.upload`.
Respect `flags.isoroll.presetEnabled === false` opt-out; see [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `index.ts` | — | **facade** — Public API for the preset module — image preset system |
| `preset-api.ts` | `selectedTile`, `selectedToken`, `tileApiFn`, `tileSaveFn`, `tokenApiFn` | Public isoroll preset API: save/apply helpers wired to globalThis.ISOROLL_PRESETS. |
| `preset-apply.ts` | `tilePresetData`, `applyTile`, `applyToken`, `applyBackground`, `autoApplyTile` | Preset apply: compute update data, apply to doc, auto-apply from file/cache. |
| `preset-diff.ts` | `changedFlagKeys`, `intersects`, `bgNativeChanged`, `TILE_PRESET_KEYS`, `TOKEN_PRESET_KEYS` | Change-detection helpers: flag-key sets and changed-field predicates. |
| `preset-manager.ts` | — | Preset event handlers wired to Foundry hooks in core/hook-registry.ts. |
| `preset-ops.ts` | `asTD`, `asUD`, `toScene`, `asFD`, `asTDp` | Shared type shims and helpers used across preset-apply, preset-upsert, preset-diff. |
| `preset-storage.ts` | `deriveKey`, `getCachedPreset`, `preloadCache`, `readPreset`, `writePreset` | ← add first-line comment |
| `preset-types.ts` | — | ← add first-line comment |
| `preset-upsert.ts` | `debounced`, `upsertTile`, `upsertToken`, `upsertBackground`, `tileUpsertTimers` | Preset upsert: debounce + extract + write for tile, token, and background presets. |
<!-- routing:end -->
