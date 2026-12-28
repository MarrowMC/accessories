# Accessories Parity Manifest

- **Upstream:** https://github.com/wisp-forest/accessories
- **Pinned branch / version:** `1.21.11` / `1.4.3-beta`
- **Pinned commit SHA:** `d089ca5b96a990fd0aafd26251a8f426e0bd0486`
- **License:** MIT (`LICENSE` blob `c5a0835b2dc3d76e35f75a3645e14a558f210330`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`snap-94aee11e`, `marrow 0.3.7` / post-`v0.3.7` `main` `94aee11e`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`)
- **Upstream content counts:** 0 blocks, 0 items, 0 creative tabs, 0 recipes, 0 entities, 0 mob effects, 0 fluids, 0 particles, 0 `.ogg` sounds, 12 default shared slots, 6 built-in unique cosmetic armor slots, 7 default slot groups, 4 entity binding files, 10 upstream tag files (+16 empty `AccessoriesTags` stubs), 6 custom data components, 2 keybinds, 2 advancement triggers, 1 gamerule, 5 locales.

## Status Summary

- **Done:** 105 rows
- **Todo:** 0 rows
- **Blocked:** 0 rows
- **Release gate:** Cleared for `v0.0.1` (requires Marrow `v0.3.8+`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`).

## 1. Data-Driven Slots, Groups, Entity Bindings & Tags

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `DATA-01` | 12 default shared slots (`anklet`, `back`, `belt`, `cape`, `charm`, `face`, `hand` x2, `hat`, `necklace`, `ring` x2, `shoes`, `wrist`) | `data/accessories/accessories/slot/*.json` | `done` | Exact `amount`, `order`, `icon`, `validators`; loaded from `.clot` VFS via `Assets.read_asset`. |
| `DATA-02` | 6 built-in unique cosmetic armor slots (`accessories_cosmetics:{head,chest,legs,feet,animal_body,saddle}`) | `ArmorSlotTypes.java` | `done` | `amount=1`, `StrictMode.Partial`, `allow_resizing=false`, `allow_equip_from_use=false`, `allow_tooltip_info=false`. |
| `DATA-03` | 7 default slot groups (`misc` 120, `head` 100, `chest` 80, `arm` 60, `leg` 40, `feet` 20, `unsorted` 10) + unique namespace groups (order 5) | `data/accessories/accessories/group/*.json`, `SlotGroupLoader.java` | `done` | Descending order sort, duplicate-slot rejection, unassigned shared slots -> `unsorted`. |
| `DATA-04` | Discovering other mods' & user datapacks' `data/<ns>/accessories/{slot,group,entity}/**/*.json` | `SlotTypeLoader`, `SlotGroupLoader`, `EntitySlotLoader` | `done` | Wired in `load_registry_from_data` via `Data.list_data_resources` and `Data.read_data_resource` (`DATA_DOMAIN_SERVER`). |
| `DATA-05` | Multi-mod stacking of identical `data/<ns>/accessories/*.json` paths | `ReplaceableJsonResourceReloadListener` | `done` | Applies all `0..stack_depth` layers bottom-to-top for colliding `data/<ns>/accessories/*.json` paths across mods and datapacks. |
| `DATA-06` | Live `/reload` hook & automatic player revalidation | `AccessoriesEventHandler.revalidatePlayersOnReload` | `done` | Polls `Data.data_revision()` in `reload_datapacks_if_changed`, reloads registry/renderers/labels/catalog, and runs `revalidate_holder_pure` (returning evicted stacks). |
| `DATA-07` | 4 default entity bindings (`default`, `cosmetic_armor`, `cosmetic_animal_armor`, `cosmetic_saddle`) | `data/accessories/accessories/entity/*.json` | `done` | Binds `player`, `armor_stand`, `mannequin`, `wolf`, `horse`, `donkey`, `mule`, `camel`, `llama`, `pig`, `strider`. |
| `DATA-08` | Item & entity-type tags (`all`, `any`, 12 slot tags, `valid_glider_equip`, `valid_totem_equip`, 8 entity-type tags, `c:*` tag merging) | `AccessoriesTags.java`, `data/accessories/tags/**` | `done` | Merged via `marrow fuse` `MTAG` and queried via `Data.tag_has`. Deduplicated `minecraft:horse` in `cosmetic_saddle_targets.json`. |
| `DATA-09` | Enchantment tags (`valid_for_redirection`, `invalid_for_redirection`) | `data/accessories/tags/enchantment/*.json` | `done` | Queried via `Data.tag_has` against `Registries.ENCHANTMENT` tags in `enchantment_allows_redirection`. |

## 2. Validators & Action Responses

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `VAL-01` | `ValidationState` + `ActionResponse` + `ReasonCode` | `api/action/*` (PR #375) | `done` | Zero-alloc `@budget(max_heap_allocs: 0)` evaluation. |
| `VAL-02` | `accessories:all`, `accessories:none` | `SlotValidatorRegistry` | `done` | Exact semantics. |
| `VAL-03` | `accessories:tag` (`#accessories:<slot>`, `#<ns>:<slot>`, `#accessories:any`, `#accessories:all`) | `SlotValidatorRegistry` | `done` | Live `Data.tag_has` + pure `ValidatorTable`. |
| `VAL-04` | `accessories:component` (`valid_slots`, `invalid_slots`, `any`) | `SlotValidatorRegistry` | `done` | Explicit `invalid_slots` takes precedence over `tag`; reads decoded `MCP1` item-stack components from `ComponentStore`. |
| `VAL-05` | `accessories:attribute` (`used_in_slot_validation`) | `SlotValidatorRegistry` | `done` | Reads `used_in_slot_validation` from decoded `MCP1` `accessories:attributes` entries in `ComponentStore`. |
| `VAL-06` | `accessories:elytra_item` (config + `#accessories:valid_glider_equip`) | `VanillaItemPredicates` | `done` | Maps `marrow.ITEM_FLAG_GLIDER` to `STACK_FLAG_GLIDER` alongside `minecraft:elytra`, `#accessories:valid_glider_equip`, and config. |
| `VAL-07` | `accessories:totem_item` (config + `#accessories:valid_totem_equip`) | `VanillaItemPredicates` | `done` | Maps `marrow.ITEM_FLAG_DEATH_PROTECTION` to `STACK_FLAG_DEATH_PROTECTION` (fixes upstream PR #375 inverted guard). |
| `VAL-08` | `accessories:banner_item` (`#minecraft:banners` + config) | `VanillaItemPredicates` | `done` | All 16 vanilla banners + `#minecraft:banners` tag. |
| `VAL-09` | `accessories_cosmetics:{head,chest,legs,feet,animal_body,saddle}` | `ArmorSlotTypes` | `done` | Uses `ItemDetails` `ITEM_EQUIP_*` (`#435`). |
| `VAL-10` | `accessories:entity_based` / custom predicate rules | `EntitySlotValidator` | `done` | Table-driven in `ValidatorTable`. Cross-mod registration uses declarative `AccessorySpec` via `accessories.api.v1` (`API_OP_REGISTER_SPEC`); arbitrary cross-mod predicate callbacks are outside Marrow's sandboxed IPC contract. |
| `VAL-11` | `Curse of Binding` (`minecraft:binding_curse`) unequip lock | `Accessory.canUnequip` | `done` | Blocks Survival/Adventure unequip/swap/drop; allows Creative; ignores `STORED_ENCHANTMENTS` on `enchanted_book`. Custom `PREVENT_ARMOR_CHANGE` enchantments tracked under `ENCH-03`. |

## 3. Containers, Equipping, Death Rules & Data Components

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `CNT-01` | Primary + cosmetic override slot + per-slot `render_visible` toggle | `AccessoriesContainerImpl` | `done` | Zero-alloc `container_rendered_stack` and `holder_cosmetic_armor_override`. |
| `CNT-02` | Slot-count modifiers (`add_value`, `add_multiplied_base`, `add_multiplied_total`, persistent/transient) | `AccessoriesContainerImpl.update` | `done` | Rejects `NaN`/`Inf`, clamps `0..=64`, evicts overflow stacks on shrink with zero void. |
| `CNT-03` | `Accessory.maxStackSize` + `AccessoryStackSettings` (`use_stack_size`, `size_override`) | `AccessoriesBasedSlot` | `done` | Default `1`, clamped to item `max_stack` (`1..=99`). |
| `EQ-01` | Right-click quick-equip from hand (`PlayerEquipControl`: `MUST_CROUCH`, `MUST_NOT_CROUCH`, `DISABLED`) | `AccessoriesEventHandler.attemptEquipFromUse` | `done` | Wired in `on_item_action` for both vanilla (`Mc264Adapter.onBeforeUseItem`, `face == 255`) and Marrow items, ignoring non-use sub-events and block-face clicks. |
| `EQ-02` | Shift-right-click equip onto `#accessories:equipment_manageable` (armor stand) | `AccessoriesEventHandler.attemptEquipOnEntity` | `done` | Wired in `on_entity_interact` (`ENTITY_INTERACT_EV_INTERACT_ON`, sneaking, `#accessories:equipment_manageable`, owner/whitelist/admin check). |
| `EQ-03` | Dispenser auto-equip onto living entities | `AccessoryEquipmentDispenseItemBehavior` | `done` | Wired in `on_dispense` (`.Dispense`) with `WorldRead.entity_query_box`, `attempt_equip_from_dispenser`, and `WorldWrite.dispense_set_result`. |
| `DEATH-01` | Synchronous `onDeath` / `dropEquipment` hook (players + living entities, ordered before `yigd`) | `AccessoriesEventHandler.onDeath` | `done` | Wired in `on_living_death` (`LIVING_DEATH_EV_DEATH`); refunds open sessions synchronously, emits `API_EV_BEFORE_DEATH`, drops non-player items immediately, and stages player drops so grave mods (`yigd`) in `HOOK_LIVING_DEATH` or `EXT_HOOK_PLAYER_DEATH` can call `ExtractDeathDrops` first. |
| `DEATH-02` | Respect vanilla `GameRules.KEEP_INVENTORY` | `AccessoriesEventHandler.onDeath` | `done` | Reads `LIVING_DEATH_FLAG_KEEP_INVENTORY` and `WorldRead.game_rule_bool(dim, xxh64("minecraft:keep_inventory"))`. |
| `DEATH-03` | `DropRule` (`DEFAULT`, `KEEP`, `DROP`, `DESTROY`) + `Curse of Vanishing` + nested items | `DropRule`, `dropStack` | `done` | Verified in unit tests and 10,000-step conservation test; resets `prev_items` on kept stacks. |
| `DEATH-05` | Custom gamerule `accessories.keepAccessoryInventory` | `AccessoriesGameRules` | `done` | Registered via `ContentPackBuilder.add_game_rule_bool` as `accessories:keep_accessory_inventory` (MC `26.4.1` snake_case `Identifier`) with `en_us.json` translation keys. |
| `DEATH-06` | Respawn / `restoreFrom` re-equip & attribute restore | `PlayerList.respawn`, `ServerPlayer.restoreFrom` | `done` | Wired in `on_living_death` (`LIVING_DEATH_EV_RESPAWN`); flushes unclaimed pending death drops, remaps entity ID, re-applies attributes and traits, and resyncs S2C. |
| `COMP-01` | `accessories:nested_accessories` | `AccessoryNestContainerContents` | `done` | Encoded/decoded under canonical `MCP1` key `accessories:nested_accessories` in `mcp1_codec.blood` (carried via `marrow:mcp1` across inventories, chests, drops, and saves). |
| `COMP-02` | `accessories:slot_validation` | `AccessorySlotValidationComponent` | `done` | Encoded/decoded under canonical `MCP1` key `accessories:slot_validation` and enforced by `accessories:component`. |
| `COMP-03` | `accessories:attributes` | `AccessoryItemAttributeModifiers` | `done` | Encoded/decoded under canonical `MCP1` key `accessories:attributes`, collected recursively, and applied via `WorldWrite.entity_attr_modifier_set`. |
| `COMP-04` | `accessories:stack_settings` | `AccessoryStackSettings` | `done` | Encoded/decoded under canonical `MCP1` key `accessories:stack_settings` and enforced in `accessory_max_stack`. |
| `COMP-05` | `accessories:custom_renderer` | `AccessoryCustomRendererComponent` | `done` | Encoded/decoded under canonical `MCP1` key `accessories:custom_renderer` and consumed by `build_entity_attachments`. |
| `COMP-06` | `accessories:mob_effects` | `AccessoryMobEffectsComponent` | `done` | Encoded/decoded under canonical `MCP1` key `accessories:mob_effects` and applied on tick to players and tracked non-player `LivingEntity`s via `WorldWrite.entity_effect_ex` with independent `EFFECT_APPLY_SHOW_PARTICLES` and `EFFECT_APPLY_SHOW_ICON` flags. |
| `ATTR-01` | Apply/remove live `AttributeInstance` modifiers on equip/unequip/respawn | `AccessoryAttributeLogic` | `done` | Applied and removed as transient modifiers via `WorldWrite.entity_attr_modifier_set/remove` (plus transient `SlotModifier`s for `accessories:<slot>`). |
| `ADV-01` | `accessories:equip_accessory` & `accessories:unequip_accessory` triggers | `AccessoryChangedCriterion` | `done` | Registered via `ContentPackBuilder.add_criterion_trigger` (`equip_accessory`, `unequip_accessory`) and fired in `reconcile_holder_effects` via `WorldWrite.trigger_criterion`. |

## 4. Extra Events, Enchantments & Cross-Mod API

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `EV-05` | Totem of Undying activation from accessory slot (`OnTotemActivate`/`OnTotemConsumption`) | `LivingEntityMixin.checkTotemDeathProtection` | `done` | Wired in `on_living_death` (`LIVING_DEATH_EV_TOTEM_CHECK`); checks hands first, emits `API_EV_TOTEM_ACTIVATE`, cancels death, restores health/effects, spawns particles/sound, and triggers `Ui.display_item_activation`. |
| `EV-06` | `PiglinNeutralInducer` + `#minecraft:piglin_safe_armor` | `PiglinAiMixin`, `ExtraEventHandler` | `done` | Pushed via `WorldWrite.entity_set_traits` (`TRAIT_PIGLIN_SAFE` / `TRAIT_DENY_PIGLIN`). |
| `EV-07` | `AllowWalkingOnSnow` | `PowderSnowBlockMixin` | `done` | Pushed via `WorldWrite.entity_set_traits` (`TRAIT_WALK_ON_SNOW` / `TRAIT_DENY_SNOW`). |
| `EV-08` | `ShouldFreezeEntity` + `#minecraft:freeze_immune_wearables` | `LivingEntityMixin.canFreeze` | `done` | Pushed via `WorldWrite.entity_set_traits` (`TRAIT_NO_FREEZE` / `TRAIT_FORCE_FREEZE`). |
| `EV-09` | `IsGazeDisguised` / `EndermanMasked` + `#minecraft:gaze_disguise_equipment` | `LivingEntityMixin.isLookingAtMe` | `done` | Pushed via `WorldWrite.entity_set_traits` (`TRAIT_GAZE_DISGUISED`). |
| `EV-10` | Elytra/glider flight from accessory slot + durability wear | `LivingEntityMixin.canGlide/updateFallFlying` | `done` | Pushed via `TRAIT_CAN_GLIDE`; `tick_glider_wear` applies 1 durability per 20 `PLAYER_FLAG_FALL_FLYING` ticks (respecting `UNBREAKABLE`, `minecraft:unbreaking`, and vanilla chest glider) via `mcp1_set_damage`. |
| `EV-11` | `FortuneAdjustment` & `LootingAdjustment` | `ApplyBonusCountMixin`, `EnchantedCountIncreaseFunctionMixin` | `done` | Pushed via `WorldWrite.entity_set_traits` additive `fortune_bonus` and `looting_bonus` (specs plus redirected enchantments). |
| `ENCH-01` | `EnchantmentHelper` redirection (Mending, `getEnchantmentLevel`, `forEachModifier`, location effects) | `EnchantmentHelperMixin` | `done` | Mending repaired in `on_xp_orb` (`XP_ORB_EV_PICKUP`, gated by `#accessories:valid_for_redirection`); Fortune/Looting and vanilla attribute enchantments (`swift_sneak`, `depth_strider`, `aqua_affinity`, `respiration`, `sweeping_edge`, `efficiency`) redirected via `entity_set_traits` and `entity_attr_modifier_set` (gated by `#accessories:invalid_for_redirection`). |
| `ENCH-03` | Custom enchantments with `PREVENT_ARMOR_CHANGE` / `PREVENT_EQUIPMENT_DROP` | `Accessory`, `AccessoriesEventHandler` | `done` | Maps `ITEM_FLAG_PREVENT_ARMOR_CHANGE` and `ITEM_FLAG_PREVENT_EQUIPMENT_DROP` (ignoring `STORED_ENCHANTMENTS` on enchanted books). |
| `API-01` | Cross-mod runtime `accessories.api.v1` IPC (11 ops + events for `inmis`, `artifacts`, `ironjetpacks`, `yigd`) | `api/*` | `done` | Wired via `has_services: true`, `provides: ["accessories.api.v1"]`, `on_service_call` (11 opcodes, `.WorldWrite` gated), and `accessories.events.v1` topic (`Core.service_emit`). |
| `ENT-01` | `AllowEntityModificationCallback` blacklist/whitelist + reach + same-dim | `Accessories.init` | `done` | Fails closed on non-whitelisted entities. |
| `ENT-02` | `OwnableEntity` pet-owner check (e.g. tamed wolf) | `Accessories.init` | `done` | Checks `WorldRead.entity_details` (`ED_FLAG_HAS_OWNER`, `owner_uuid_hi/lo`) in `open_player_session` and `on_entity_interact`. |
| `ENT-03` | Non-player `LivingEntity` vanilla armor/body/saddle slots in `AccessoriesScreen` | `AccessoriesMenu` | `done` | Synced and edited via `WorldRead.entity_equip_mask`, `WorldRead.entity_item` (`2..=7`), `WorldWrite.entity_equip_set`, and `ClickTarget.EntityEquip` (with cosmetic saddle/body slots). |

## 5. GUIs, HUDs, Tooltips & Keybinds

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `GUI-01` | 8x8 toggle button on `InventoryScreen` `(66,8)` & `CreativeModeInventoryScreen` inv tab `(96,6)` + recipe-book shift + JEI exclusion | `AccessoriesClient.initLayer` | `done` | Verified live at `1280x720` and `3440x1440`; rendered in `HUD_PHASE_CONTAINER_WIDGETS` under carried items and vanilla tooltips. |
| `GUI-02` | 8x8 toggle button on `HorseInventoryScreen` `(69,18)` | `AccessoriesScreenTransitionHelper` | `done` | Detects `MENU_SCREEN_FLAG_MOUNT` at default `(69, 18)` and opens `Ui.menu_mount_entity()`'s `AccessoriesScreen`; drawn in `HUD_PHASE_CONTAINER_WIDGETS` below vanilla tooltips. |
| `GUI-03` | Back button returns to `InventoryScreen` / previous screen when `backButtonClosesScreen == false` | `AccessoriesScreenTransitionHelper.openPrevScreen` | `done` | Calls `Ui.open_vanilla_screen` (`VANILLA_SCREEN_INVENTORY`, `CREATIVE_OR_INVENTORY`, or `RETURN_PARENT` for mounts) with `ScreenClose { keep_client_screen: true }`. |
| `GUI-04` | `prioritizeCreativeScreen` opens vanilla creative inventory on keybind | `AccessoriesClient.handleKeyMappings` | `done` | Calls `Ui.open_vanilla_screen(VANILLA_SCREEN_CREATIVE_OR_INVENTORY)` when `prioritize_creative_screen` is enabled in Creative mode. |
| `GUI-05` | 3D player/entity preview (single & double front/back, drag rotate & mouse-follow) | `InventoryEntityComponent` | `done` | Rendered via `Ui.entity` (single and double front/back, drag rotate and cursor-follow, humanoid scaling with head-banner headroom). |
| `GUI-06` | `AccessoriesScreen` v2 layout (scrollable & paginated, 1..9 cols, switch & side-by-side cosmetic, light & dark, left/right, together/separate, centered, hover line & `clickbait`) | `AccessoriesScreen.java` | `done` | Verified live; 3D hover brighten/darken of worn items tracked under `RND-07`. |
| `GUI-07` | Per-slot 5x5 visibility toggle dot + cosmetic rim + slot darkening + empty-slot icons | `AccessoriesScreen.java` | `done` | Verified live (clicking dot never picks up slot item). |
| `GUI-08` | Group filter sidebar + hover-slot group highlight + reset button | `AccessoriesScreen.createGroupFilters` | `done` | Verified live. |
| `GUI-09` | Inline `Screen Options` drawer (all 12 controls + `Config...` button) | `AccessoriesScreenSettingsLayout` | `done` | Verified live with zero overlap against crafting grid/inventory. |
| `GUI-10` | Collapsible 2x2 crafting grid (slots + refund + recipe output) | `AccessoriesMenuBase` | `done` | Matched server-side via `WorldRead.match_crafting` with remainders, shift-click multi-craft (up to 64), and exact close/disconnect refund. |
| `GUI-11` | Armor (4), cosmetic armor (4), offhand (1), player inv (36), `Ui.slot_ex` flags, `Ui.set_screen_menu_meta`, all click gestures, two-step `Escape` + refund, JEI exclusions | `AccessoriesMenu`, `AccessoriesClientJEIPlugin` | `done` | Verified live + 10,000-step conservation test. |
| `GUI-12` | Vanilla-screen item tooltips (`Slot: ...`, `When Equipped in ...`) | `AccessoriesEventHandler.getTooltipData` | `done` | Wired in `on_item_tooltip` (`HOOK_ITEM_TOOLTIP`) using `Ui.tooltip_add_line` (`Slot:`/`Slots:` after title, `When Equipped in <Slot>:`, formatted modifiers, nested count). |
| `GUI-13` | Creative destroy-item `Shift+LMB` -> `NukeAccessories` | `CreativeInventoryScreenMixin` | `done` | Wired via `MENU_SCREEN_FLAG_HOVER_DESTROY_ITEM` + `HOOK_SCREEN_MOUSE`; server enforces Creative. |
| `KEY-01` | Register `open_accessories_screen` & `open_others_accessories_screen` (`TBL_KEYBIND`, default `H`, category `accessories:main`) | `AccessoriesClient` | `done` | Both registered (`mcnt = 2`) with localized `key.accessories.*` and `key.category.accessories.main`. |
| `KEY-02` | Honor user-rebound keys & `OPEN_SCREEN.same(OPEN_OTHERS_SCREEN)` | `AccessoriesClient.handleKeyMappings` | `done` | Polls `Input.keybind_just_pressed` for both registered keybinds and tracks `OPEN_SCREEN.same(OPEN_OTHERS_SCREEN)` via `Input.keybinds` / `keybinds_revision`. |

## 6. Commands, Config, Networking, Persistence, Rendering, Audio & Localization

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `CMD-01` | `/accessories edit [entity]` (`perm >= 2`) | `AccessoriesCommands` | `done` | Enforces `perm_level >= 2` (and `>= 3` for admin override on others). |
| `CMD-02` | `/accessories feature <enable\|disable> <banner\|glider\|totem>` | `AccessoriesCommands` | `done` | Saves config and broadcasts `SyncOverrides` to all players. |
| `CMD-03` | `/accessories dump <slots\|groups\|entity_bindings>` | `AccessoriesCommands` | `done` | Logs all entries. |
| `CMD-04` | `/accessories slot get <entity> <slot> [scale]` | `AccessoriesCommands` | `done` | Verified live & in `SimHost`. |
| `CMD-05` | `/accessories slot modifier clear <entity> [slot]` | `AccessoriesCommands` | `done` | Returns evicted items to inventory/ground. |
| `CMD-06` | `/accessories slot modifier <entity> <slot> <id> <add\|remove\|get>` | `AccessoriesCommands` | `done` | Verified live & in `SimHost`. |
| `CMD-07` | `/accessories item replace entity <e> <path> with <item> [count]` | `AccessoriesItemCommands` | `done` | Verified live & in `SimHost`. |
| `CMD-08` | `/accessories item replace entity <e> <path> from entity <src> <src_path>` | `AccessoriesItemCommands` | `done` | Verified in `SimHost`. |
| `CMD-09` | `/accessories item modify` & inline `[components]` / `<modifier>` | `AccessoriesItemCommands` | `done` | Supports inline `item[k=v,!k2]` via `component_intern_snbt` plus `/accessories item modify {entity,block}` and trailing `[modifier]` (datapack `item_modifier` or inline JSON, both MC `26.4.1` `type` and legacy `function`, plus direct SNBT component patches). |
| `CMD-10` | `/accessories item replace block` & `from block` | `AccessoriesItemCommands` | `done` | Wired via `WorldRead.port_slot_count`, `WorldRead.port_slot_get`, and `WorldWrite.storage_transfer_ex` (supports `container.N`, bare `N`, and `~` relative coords). |
| `CMD-11` | `/accessories enchant <targets> <enchantment> [level]` | `AccessoriesCommands` | `done` | Wired via `mcp1_set_enchantment` (`minecraft:enchantments` `MCP1` merge) and `WorldWrite.set_player_slot`. |
| `CMD-12` | `/accessories components {effect/add, nest, slot, stack-sizing, attribute}` | `AccessoriesCommands` | `done` | All 5 branches (`effect add` / `effect/add`, `nest`, `slot`, `stack-sizing`, `attribute`) wired onto main-hand stack via `mcp1_write_accessory_components`. |
| `CMD-13` | `/accessories rendering {create-renderer-stack, listen-to-renderer}` | `AccessoriesCommands` | `done` | Both `create-renderer-stack` (`minecraft:item_model` + `custom_name` + `accessories:custom_renderer`) and `listen-to-renderer` (with `S2C ReloadRenderers` polling) wired. |
| `CMD-14` | Native per-player chat `sendSystemMessage` feedback | `CommandSourceStack` | `done` | Wired via `WorldWrite.send_player_message(player_id, MSG_KIND_SYSTEM, ...)` (console output when `player_id == 0`). |
| `CMD-15` | Brigadier command tree & tab-complete | `CommandGenerators` | `done` | Declarative `commands: [Command { name: "accessories", ... }]` (`MCMD` v1) in `marrow.blood` (`config` perm 0; server subcommands perm 2). |
| `CMD-16` | Client `/accessories config` | Marrow config entrypoint | `done` | Verified live from `ChatScreen`. |
| `CFG-01` | All `contentOptions` (6 + `keep_accessory_inventory`), `clientOptions` (5), `screenOptions` (12 + 3 button offsets), `hoveredOptions` (4), `unHoveredOptions` (4), `modifiers` | `AccessoriesConfigModel` | `done` | Persisted in `config/accessories.bcfg`. |
| `CFG-02` | All 14 per-player synced `PlayerOptions` | `PlayerOptions.java` | `done` | Persisted per-UUID in `.msav` and synced via `SyncOptions`. |
| `CFG-03` | Native 4-tab `kit_vanilla` `ConfigScreen` (light & dark, `Reset`, `Cancel`, `Save`, two-step `Escape`) | `ExtendedConfigScreen` | `done` | Verified live. |
| `CFG-04` | Mod Menu config-screen entrypoint | `ConfigScreenProviders` | `done` | Declares `has_config_screen: true` and handles `SCREEN_EVENT_OPEN_CONFIG` in `on_screen_lifecycle` via `Ui.open_local_screen_ex`. |
| `NET-01` | Server-authoritative `C2S` (8 msg types) & `S2C` (8 msg types), exact-length, rate-limited (64/s) | `AccessoriesNetworking` | `done` | Zero client-supplied item stacks; rejects spoofed/stale/dead/spectator/out-of-reach. |
| `NET-02` | `send_tracking` broadcast on equip/visibility/modifier/death/dim-change | `AccessoriesNetworking.sendToTrackingAndSelf` | `done` | Wired via `marrow.Net.send_tracking`. |
| `NET-03` | Admin `perm_level` check on remote-entity `C2S ScreenOpen` | `ScreenOpen.java` | `done` | Checks `WorldRead.player_perm_level(pid) >= 3` on `C2S ScreenOpen`. |
| `NET-09` | Sync holder when a player starts tracking an entity | `AccessoriesEventHandler.onTracking` | `done` | Wired in `on_entity_track` (`.EntityTrack`); sends `SyncMcp1` + `SyncHolder` on start and `InvalidateCache` on stop. |
| `SAVE-01` | Per-UUID sharded `.msav` (`WorldSaveEnvelope`, primary + backup, corruption lock, no ghost screen) | `AccessoriesHolderImpl` | `done` | Verified in unit tests & `SimHost`. |
| `SAVE-02` | Persistent vs transient slot-modifier separation on save | `AccessoriesContainerImpl.write` | `done` | Transient modifiers excluded from `.msav`, included in `S2C`. |
| `SAVE-03` | JVM-originated `meta_id` (`MCP1`) survival across save -> quit -> reload | `ItemStackWithSlot.CODEC` | `done` | Exports and pins canonical `MCP1` patches in the Blood range (`mcp1_pin_server`), embeds `mcp1_entries` in `.msav`, and restores/remaps them on `on_world_load` (plus `S2C SyncMcp1` -> `Ui.component_intern_client`). |
| `RND-01` | 3D worn-accessory `RenderLayer` (`DefaultAccessoryRenderer`, 12 bone transforms) | `AccessoriesRenderLayer`, `DefaultAccessoryRenderer` | `done` | Wired via `Gpu.entity_attachments_set` with all 12 upright (`rx = 180`) `default_worn_attachment` bone transforms. |
| `RND-02` | First-person arm rendering | `AvatarRendererMixin` | `done` | Sets `ATTACH_FLAG_FIRST_PERSON_ARM` on `wrist`, `hand`, and `ring` attachments (and custom renderers with `first_person_arm`/`arm_target`). |
| `RND-03` | Cosmetic armor/body/saddle override & hide | `cosmetic/LivingEntityMixin` | `done` | Wired via `Gpu.entity_equip_override` (`CLEAR`/`HIDE`/`REPLACE`) across slots `2..=7` (feet, legs, chest, head, body, saddle). |
| `RND-04` | `WingsLayer` / `CapeLayer` / `CustomHeadLayer` for equipped gliders & banners | `WingsLayerMixin`, `CapeLayerMixin`, `CustomHeadLayerMixin` | `done` | Uses `ATTACH_KIND_WINGS` + `ATTACH_FLAG_HIDE_CAPE` for gliders, `ATTACH_FLAG_HIDE_CAPE` for `cape`, and `ATTACH_KIND_HEAD_BANNER` for banners in `hat`. |
| `RND-06` | Data-driven `CustomRendererLoader` & `RendererBindingLoader` | `data/CustomRendererLoader.java` | `done` | Loads `accessories/render/renderer` (server data then client overrides) and `accessories/render/binding` in `render.blood`. |
| `RND-07` | 3D hover brighten/cycle & unhovered darken/hide in preview | `AccessoriesFunkyRenderingState` | `done` | Applies `ATTACH_FLAG_FULLBRIGHT`, 20-tick triangle-wave brightness pulse, and unhovered darken/hide via `EntityAttachment.tint_rgba`. |
| `RND-08` | `AccessoryBreak` item-break particles | `AccessoryBreak.java` | `done` | Spawns `minecraft:item` `ItemParticleOption` burst (`PARTICLE_FLAG_ITEM`) via `WorldWrite.spawn_particle` plus `minecraft:entity.item.break` sound and `S2C AccessoryBreak`. |
| `AUD-01` | Server-side equip sound (`minecraft:item.armor.equip_generic` or `AccessorySpec.equip_sound_hash`) | `LivingEntityMixin.onEquipItem` | `done` | Wired via `WorldWrite.play_sound` (`SOUND_SRC_PLAYERS`). |
| `AUD-02` | Client UI button click sound | Vanilla `AbstractButton` | `done` | Calls `Ui.play_client_sound` (`minecraft:ui.button.click`, `SOUND_SOURCE_UI`) via `ui_play_click` on button, toggle, tab, visibility-dot, and injected-button clicks. |
| `LOC-01` | All 5 upstream translations (`en_us`, `es_mx`, `ru_ru`, `tr_tr`, `zh_tw`) | `assets/accessories/lang/*.json` | `done` | Flattened from owo-lib rich-text JSON to plain UTF-8 (`mloc2 = 1033`), zero raw keys, zero em dashes. |
| `ART-01` | All original MIT slot, group, toggle, widget, and logo PNGs (48 files); zero Mojang-derived sheets | `assets/accessories/textures/gui/**` | `done` | Full audit in `THIRD_PARTY_NOTICES.md`. |
