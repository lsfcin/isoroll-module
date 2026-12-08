# src/preset — Specs
> Image preset storage, caching, auto-apply/upsert lifecycle, and Foundry API gotchas.

## Contract & Gotchas

- **Storage & key:** one JSON per image plus `_index.json` cache preload (`preset-storage.ts`); console API exposed via `globalThis.ISOROLL_PRESETS` (`preset-api.ts`) and wired through `core/hook-registry.ts` (`preset-manager.ts`).
- **`preCreateTile` blink prevention:** `doc.updateSource(data)` in `preCreateTile` modifies creation data synchronously; calling `doc.update()` again in `createTile` with the same data causes a PIXI sprite blink. Skip the `createTile` fallback when `getCachedPreset(key)` confirms `preCreateTile` already applied.
- **`presetEnabled` flag:** per-object opt-out — when `false`, auto-apply and auto-upsert are skipped for that tile/token.
- **`FilePicker.upload` 5-param API:** param 4 is `body` (pass `{}`), param 5 is `options` (`{ notify: false }` lives here). Passing `{ notify: false }` as param 4 silently ignores it.
