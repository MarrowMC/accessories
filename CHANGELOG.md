# Changelog

All notable changes to the unofficial Marrow port of Accessories are documented here.

## 2026-12-27 v0.0.3

### Highlights

- Banners and other Minecraft items can be put on with a right click again on Marrow `v0.3.17` and newer. ([#15](https://github.com/MarrowMC/accessories/pull/15))
- Accessories drop when an armor stand that wears them breaks. ([#13](https://github.com/MarrowMC/accessories/pull/13))
- Empty accessory slots stay visible after `/reload` on a server. ([#12](https://github.com/MarrowMC/accessories/pull/12))
- Items with too much data to fit in the save are refused, so they are no longer lost. ([#14](https://github.com/MarrowMC/accessories/pull/14))
- Removed a regular stutter in worlds with many items. ([#5](https://github.com/MarrowMC/accessories/pull/5))
- Effects of accessories show or hide their icon as the item says. ([#18](https://github.com/MarrowMC/accessories/pull/18))
- Requires Marrow `v0.3.17`.

**Full Changelog**: https://github.com/MarrowMC/accessories/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- **Clean Mod Menu Upstream Link**: The upstream repository link in Mod Menu now displays as `Upstream` instead of the raw `accessories.upstream` key. ([#3](https://github.com/MarrowMC/accessories/pull/3))
- **Reliable `accessories:s2c` Packet Draining**: Join and sync packets on `accessories:s2c` now drain reliably without `NET_UNREAD_DROPPED` warnings in large multi-mod packs, and untracking mobs with no accessories no longer sends redundant invalidation packets. ([#3](https://github.com/MarrowMC/accessories/pull/3))

### Core & Runtime

#### Bug fixes

- Switched `on_net_s2c` and `on_net_c2s` from `state_try_claim` to `claim_state` so early packets arriving before state initialization are drained instead of left unread, and raised per-call drain caps to 1024 (S2C) and 512 (C2S). ([#3](https://github.com/MarrowMC/accessories/pull/3))
- Added zero-allocation `Net.peek`-guarded packet sweeps in `on_client_tick`, `on_hud_2d`, and `on_server_tick` (sizing S2C reads to the peeked payload length) so packets left behind by an edge-triggered `HOOK_NET_S2C` notification, a busy lease, or an unset local player ID during join are drained promptly instead of timing out with `NET_UNREAD_DROPPED`. ([#3](https://github.com/MarrowMC/accessories/pull/3))
- Restricted `on_entity_track` stop notifications to entities that actually own an `EntityHolder`, and kept `InvalidateCache` from clearing cached used-slot tags on single-entity untrack (`entity_id != 0`). ([#3](https://github.com/MarrowMC/accessories/pull/3))
- Updated `marrow.blood` to `version: "0.0.2"` and `sdk: "^0.3.8"` with no changes to the `accessories.api.v1` IPC contract. ([#3](https://github.com/MarrowMC/accessories/pull/3))

### Site & Docs

#### Bug fixes

- Changed the `links` entry key in `marrow.blood` from `accessories.upstream` to `Upstream` so Mod Menu renders a readable label. ([#3](https://github.com/MarrowMC/accessories/pull/3))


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
