# Changelog

## Unreleased

### Highlights

- Initial unofficial Marrow port of `wisp-forest/accessories` (`1.4.3-beta`, commit `d089ca5b96a990fd0aafd26251a8f426e0bd0486`) in Blood for standalone vanilla Minecraft `26.4.1`. Not yet released as `v0.0.1` while remaining Marrow core gaps in `PARITY.md` are open.

### Core & Data

#### Improvements

- Added bounded JSON loader for all 12 default shared slots, 6 `accessories_cosmetics:*` unique slots, 7 default slot groups, and 4 entity binding files.
- Added all built-in slot validators, `ActionResponse` reasoning, `Curse of Binding` / `Curse of Vanishing` handling, slot-count modifiers with overflow eviction, and `DropRule` (`DEFAULT`, `KEEP`, `DROP`, `DESTROY`) resolution.
- Added server-authoritative, rate-limited `accessories:c2s` and `accessories:s2c` binary protocol with zero client-supplied item stacks.
- Added per-UUID sharded, checksummed `.msav` persistence with backup recovery and corruption overwrite protection.
- Added the `accessories.api.v1` cross-mod service contract (`docs/API.md`).

### UI, Commands & Config

#### Improvements

- Added the 8x8 `InventoryScreen` and `CreativeModeInventoryScreen` toggle button anchored to `leftPos`/`topPos` (shifts with the recipe book) with JEI exclusion rects.
- Added native `kit_vanilla` `AccessoriesScreen` v2 in light-stone and dark-slate themes with scrollable/paginated layouts, cosmetic slots, visibility toggle dots, group filters, slot darkening, inline `Screen Options` drawer, and collapsible 2x2 crafting grid.
- Added native 4-tab `ConfigScreen` (`/accessories config`) covering all upstream `AccessoriesConfigModel` options with two-step `Escape`.
- Added `/accessories` server commands (`edit`, `feature`, `dump`, `slot`, `item replace entity`) enforcing `perm_level >= 2`.
- Migrated all 5 upstream translations (`en_us`, `es_mx`, `ru_ru`, `tr_tr`, `zh_tw`) and 48 original MIT RGBA textures.
