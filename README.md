# Accessories (Unofficial Marrow Port)

An **unofficial Marrow port** of [Accessories](https://github.com/wisp-forest/accessories) (`1.4.3-beta`, branch `1.21.11`, commit `d089ca5b96a990fd0aafd26251a8f426e0bd0486`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Wisp Forest or the upstream authors. Original mod by blodhgarm, chyzman, and Dr.Zeal, with credit to Emi (Trinkets) and C4 (Curios). See `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`.

![Accessories on standalone Minecraft 26.4.1](docs/cover.webp)

## Status

**`v0.0.1` (105/105 `PARITY.md` rows `done`, 0 `todo`, 0 `blocked`).** Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `94aee11e+`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`).

## Features

- **Data-driven slots, groups, entity bindings, and `/reload`:** All 12 default shared slots (`anklet`, `back`, `belt`, `cape`, `charm`, `face`, `hand` x2, `hat`, `necklace`, `ring` x2, `shoes`, `wrist`), 6 built-in unique `accessories_cosmetics:*` slots, 7 default groups (`misc`, `head`, `chest`, `arm`, `leg`, `feet`, `unsorted`), and 4 entity binding files. Discovers and stacks `data/<ns>/accessories/{slot,group,entity}/**/*.json` bottom-to-top across mods and user datapacks, and revalidates online players automatically on `/reload`.
- **Validators, components, and curses:** All built-in validators (`accessories:{all,none,tag,component,attribute,elytra_item,totem_item,banner_item,entity_based}`), `ITEM_FLAG_GLIDER` and `ITEM_FLAG_DEATH_PROTECTION` support, custom `PREVENT_ARMOR_CHANGE` / `PREVENT_EQUIPMENT_DROP` enchantments, and all 6 `accessories:*` data components (`nested_accessories`, `slot_validation`, `attributes`, `stack_settings`, `custom_renderer`, `mob_effects`) persisted losslessly via canonical `MCP1`. Fixes upstream PR #375's inverted `DEATH_PROTECTION` check in `accessories:totem_item`.
- **Equipping, gameplay traits, and death rules:** Right-click quick-equip from hand for vanilla and Marrow items (`MUST_CROUCH`, `MUST_NOT_CROUCH`, `DISABLED`), shift-right-click equip onto `#accessories:equipment_manageable` entities (such as armor stands), dispenser auto-equip, live `AttributeInstance` modifiers (plus `accessories:<slot>` slot-count modifiers), Totem of Undying activation from accessory slots with floating activation animation and particles, Elytra/glider flight with 1-per-20-tick durability wear and `ItemParticleOption` break particles, Mending and attribute/Fortune/Looting enchantment redirection gated by `#accessories:{valid,invalid}_for_redirection`, Piglin neutrality, powder-snow walking, freeze immunity, and gaze disguise. Respects `DropRule` (`DEFAULT`, `KEEP`, `DROP`, `DESTROY`), vanilla `minecraft:keep_inventory`, and the registered `accessories:keep_accessory_inventory` game rule, plus `accessories:equip_accessory` and `accessories:unequip_accessory` advancement triggers.
- **3D worn rendering and cosmetic overrides:** Retained bone-attached 3D rendering for all 12 default slots, first-person arm attachments (`wrist`, `hand`, `ring`), `WingsLayer` gliders with cape hiding, `CustomHeadLayer` head banners, cosmetic hide/replace overrides for armor, animal body armor, and saddles, hover brighten/pulse and unhovered darken/hide inside the preview, and data-driven `accessories/render/renderer` and `accessories/render/binding` loaders.
- **Minecraft-native UI and keybinds:** 8x8 toggle button injected onto `InventoryScreen` `(66, 8)`, `CreativeModeInventoryScreen` `(96, 6)`, and mount inventory screens `(69, 18)` inside `HUD_PHASE_CONTAINER_WIDGETS` (strictly below carried items and vanilla tooltips). `AccessoriesScreen` v2 includes single and double (front/back) live 3D `Ui.entity` previews, light and dark `kit_vanilla` themes, scrollable and paginated layouts, side-by-side and switch cosmetic modes, visibility dots, group filter bar, collapsible 2x2 crafting grid backed by live `RecipeManager` matching, non-player armor/body/saddle slots, Back-to-previous-screen navigation, vanilla-screen `Slot:` and `When Equipped` tooltips, UI button click audio, and a 4-tab `ConfigScreen` (also wired to Mod Menu via `SCREEN_EVENT_OPEN_CONFIG`). Honors user-rebound `open_accessories_screen` and `open_others_accessories_screen` keybinds (default `H`) and `prioritizeCreativeScreen`.
- **Brigadier `/accessories` commands:** Full command tree with tab completion and native per-player chat feedback: `config` (perm 0, client-side), and operator (`perm_level >= 2`) `edit`, `feature`, `dump`, `slot`, `item {replace,modify} {entity,block}` (with inline `[components]` and datapack/inline item modifiers), `enchant`, `components {effect add,nest,slot,stack-sizing,attribute}`, and `rendering {create-renderer-stack,listen-to-renderer}`.
- **Cross-mod IPC (`accessories.api.v1`):** Live `Core.service_call` handler (11 opcodes, including `ExtractDeathDrops` and `RestoreSlots` ordered cleanly for grave mods such as `yigd`) and `accessories.events.v1` topic. See [`docs/API.md`](docs/API.md).
- **Persistence and localization:** Per-UUID sharded, checksummed `.msav` saves with backup recovery, corruption overwrite protection, and embedded canonical `MCP1` component patches. Includes 5 locales (`en_us`, `es_mx`, `ru_ru`, `tr_tr`, `zh_tw`).

## Building and Testing

```bash
marrow check . --strict-wiring
marrow test .
marrow fuse --compile --release . -o accessories.clot --mc 26.4.1
```

## License and Attribution

This repository is licensed under the MIT License (`LICENSE`). Original `wisp-forest/accessories` code, data definitions, translations, and 48 verified original MIT PNG icons are credited in `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`. Mojang-derived GUI sheets and skin-bearing preview crops from upstream are excluded; panels render natively with `kit_vanilla` and vanilla empty-slot icons.
