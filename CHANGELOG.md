# Changelog

All notable changes to the unofficial Marrow port of Accessories are documented here.

## 2026-12-25 v0.0.1

### Highlights

- **Data-Driven Accessory Slots and Live `/reload`**: You can now equip accessories across 12 default shared slots and 6 `accessories_cosmetics:*` slots, stack custom `data/<ns>/accessories/{slot,group,entity}` files from other mods and datapacks, and run `/reload` to revalidate online players without losing items. ([`c1a9280`](https://github.com/MarrowMC/accessories/commit/c1a9280d564204012fbe13a17a4ef30666e3d1c0), [#1](https://github.com/MarrowMC/accessories/pull/1))
- **3D Worn Rendering and Cosmetic Overrides**: Equipped accessories now render in 3D on players, armor stands, and mounts, including Elytra wings, head banners, first-person arm rings/gloves/wrists, and cosmetic hide or replace overrides for armor, body armor, and saddles. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- **Live Gameplay Traits, Totems, and Death Rules**: Totems of Undying in accessory slots save you from lethal damage, equipped gliders grant flight with durability wear, `accessories:attributes` and `accessories:mob_effects` apply live, and deaths respect `DropRule`, `minecraft:keep_inventory`, and `/gamerule accessories:keep_accessory_inventory`. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- **Accessories Screen v2 and Vanilla Tooltips**: Open the screen with `H` (rebindable) or the 8x8 button on survival, creative, and mount inventories to use single or double 3D entity previews, a live 2x2 crafting grid, non-player equipment slots, and a 4-tab config screen accessible from `/accessories config` or Mod Menu. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- **Cross-Mod `accessories.api.v1` Service**: Other Marrow mods can now call `accessories.api.v1` through `Core.service_call` (11 opcodes, including `ExtractDeathDrops` and `RestoreSlots` for grave mods) and subscribe to `accessories.events.v1`. ([#1](https://github.com/MarrowMC/accessories/pull/1))

### Core & Runtime

#### Improvements

- Added multi-mod and datapack discovery and bottom-to-top stacking for `accessories/{slot,group,entity}` JSON files via `Data.list_data_resources` and `Data.read_data_resource`, plus automatic `/reload` revalidation on `Data.data_revision()` changes. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added all 6 `accessories:*` data components (`nested_accessories`, `slot_validation`, `attributes`, `stack_settings`, `custom_renderer`, `mob_effects`) and lossless `MCP1` pinning and `.msav` persistence across full JVM restarts. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added right-click quick-equip for vanilla and Marrow items, shift-right-click equip onto `#accessories:equipment_manageable` entities, and dispenser auto-equip via `.Dispense`. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added live `AttributeInstance` modifier sync (with cleanup and `accessories:<slot>` slot-count modifiers), wearable gameplay traits (Piglin neutrality, powder-snow walking, freeze immunity, gaze disguise, glider flight, Fortune/Looting), glider durability wear, and Mending plus attribute enchantment redirection gated by `#accessories:{valid,invalid}_for_redirection`. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added `HOOK_LIVING_DEATH` totem protection (with `Ui.display_item_activation`, effects, sound, and particles), `minecraft:keep_inventory` and `accessories:keep_accessory_inventory` game rule handling, respawn attribute/trait restore, and grave-mod-safe staged player death drops. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added `accessories:equip_accessory` and `accessories:unequip_accessory` advancement criterion triggers, `OwnableEntity` owner checks, `perm_level >= 3` admin checks on remote `ScreenOpen`, and `.EntityTrack` holder sync. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added declarative Brigadier `/accessories` command tree with native per-player chat feedback covering `config`, `edit`, `feature`, `dump`, `slot`, `item {replace,modify} {entity,block}` (inline `[components]` and MC `26.4.1` `type` / legacy `function` item modifiers), `enchant`, `components`, and `rendering`. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added `accessories.api.v1` `on_service_call` dispatch and `accessories.events.v1` topic events (`API_EV_SLOT_CHANGED`, `API_EV_BEFORE_DEATH`, `API_EV_TOTEM_ACTIVATE`). ([#1](https://github.com/MarrowMC/accessories/pull/1))

#### Bug fixes

- Fixed upstream PR #375's inverted `DEATH_PROTECTION` guard in the `accessories:totem_item` validator so totems and custom `ITEM_FLAG_DEATH_PROTECTION` items validate properly. ([`c1a9280`](https://github.com/MarrowMC/accessories/commit/c1a9280d564204012fbe13a17a4ef30666e3d1c0), [#1](https://github.com/MarrowMC/accessories/pull/1))
- Deduplicated `minecraft:horse` in `data/accessories/tags/entity_type/cosmetic_saddle_targets.json`. ([`c1a9280`](https://github.com/MarrowMC/accessories/commit/c1a9280d564204012fbe13a17a4ef30666e3d1c0))

### Renderer

#### Improvements

- Added retained 3D bone-attached rendering (`Gpu.entity_attachments_set`) across all 12 default slots, first-person arm attachments, `ATTACH_KIND_WINGS` gliders with cape hiding, `ATTACH_KIND_HEAD_BANNER` banners, and nested accessories. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added cosmetic hide and replace overrides (`Gpu.entity_equip_override`) for humanoid armor, animal body armor, and saddles, plus hover brighten/pulse and unhovered darken/hide in the preview. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added data-driven `accessories/render/renderer` (server data with client overrides) and `accessories/render/binding` loaders, plus `ItemParticleOption` break particles on `AccessoryBreak`. ([#1](https://github.com/MarrowMC/accessories/pull/1))
- Added single and double (front/back) live 3D `Ui.entity` previews in `AccessoriesScreen`, `HUD_PHASE_CONTAINER_WIDGETS` placement for the 8x8 toggle button on survival, creative, and mount inventory screens (under vanilla tooltips), live 2x2 crafting, non-player equipment slots, Back-to-previous-screen navigation, vanilla `HOOK_ITEM_TOOLTIP` lines, `minecraft:ui.button.click` audio, rebound keybind support, and Mod Menu `SCREEN_EVENT_OPEN_CONFIG` integration. ([#1](https://github.com/MarrowMC/accessories/pull/1))

### Site & Docs

#### Improvements

- Updated `PARITY.md` (105/105 rows `done`), `docs/API.md`, `README.md`, and `docs/cover.webp`, and added `en_us.json` keys for `gamerule.accessories.keep_accessory_inventory`. ([#1](https://github.com/MarrowMC/accessories/pull/1))
