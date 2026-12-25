# Accessories Parity Manifest

- **Upstream:** https://github.com/wisp-forest/accessories
- **Pinned branch / version:** `1.21.11` / `1.4.3-beta`
- **Pinned commit SHA:** `d089ca5b96a990fd0aafd26251a8f426e0bd0486`
- **License:** MIT (`LICENSE` blob `c5a0835b2dc3d76e35f75a3645e14a558f210330`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`snap-8a9777f1`, `SDK_SCHEMA_HASH = 0xBFABA0E1EF51CD97`)
- **Upstream content counts:** 0 blocks, 0 items, 0 creative tabs, 0 recipes, 0 entities, 0 mob effects, 0 fluids, 0 particles, 0 `.ogg` sounds, 12 default shared slots, 6 built-in unique cosmetic armor slots, 7 default slot groups, 4 entity binding files, 10 upstream tag files (+16 empty `AccessoriesTags` stubs), 6 custom data components, 2 keybinds, 2 advancement triggers, 1 gamerule, 5 locales.

## Status Summary

- **Done:** 46 rows
- **Blocked on Marrow core:** 59 rows (zero `todo`, zero fake stubs, zero `Admin.exec_cmd` hacks)
- **Release gate:** Do **not** tag `v0.0.1` or register until every `blocked:*` row moves to `done`.

## 1. Data-Driven Slots, Groups, Entity Bindings & Tags

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `DATA-01` | 12 default shared slots (`anklet`, `back`, `belt`, `cape`, `charm`, `face`, `hand` x2, `hat`, `necklace`, `ring` x2, `shoes`, `wrist`) | `data/accessories/accessories/slot/*.json` | `done` | Exact `amount`, `order`, `icon`, `validators`; loaded from `.clot` VFS via `Assets.read_asset`. |
| `DATA-02` | 6 built-in unique cosmetic armor slots (`accessories_cosmetics:{head,chest,legs,feet,animal_body,saddle}`) | `ArmorSlotTypes.java` | `done` | `amount=1`, `StrictMode.Partial`, `allow_resizing=false`, `allow_equip_from_use=false`, `allow_tooltip_info=false`. |
| `DATA-03` | 7 default slot groups (`misc` 120, `head` 100, `chest` 80, `arm` 60, `leg` 40, `feet` 20, `unsorted` 10) + unique namespace groups (order 5) | `data/accessories/accessories/group/*.json`, `SlotGroupLoader.java` | `done` | Descending order sort, duplicate-slot rejection, unassigned shared slots -> `unsorted`. |
| `DATA-04` | Discovering other mods' & user datapacks' `data/<ns>/accessories/{slot,group,entity}/**/*.json` | `SlotTypeLoader`, `SlotGroupLoader`, `EntitySlotLoader` | `blocked:GAP-ACC-02` | Parser & merge (`replace`, `set`/`add`/`sub`, `dropRule`/`drop_rule`, `StrictMode`) are complete and tested; needs `ResourceManager.listResourceStacks` opcode. |
| `DATA-05` | Multi-mod stacking of identical `data/<ns>/accessories/*.json` paths | `ReplaceableJsonResourceReloadListener` | `blocked:GAP-ACC-02` | `marrow fuse` deduplicates non-tag `SECT_ASSET_VFS` entries by `xxh64(path)`. |
| `DATA-06` | Live `/reload` hook & automatic player revalidation | `AccessoriesEventHandler.revalidatePlayersOnReload` | `blocked:GAP-ACC-02` | `revalidate_holder_pure` is complete and tested; needs `Data.data_revision()` / reload event. |
| `DATA-07` | 4 default entity bindings (`default`, `cosmetic_armor`, `cosmetic_animal_armor`, `cosmetic_saddle`) | `data/accessories/accessories/entity/*.json` | `done` | Binds `player`, `armor_stand`, `mannequin`, `wolf`, `horse`, `donkey`, `mule`, `camel`, `llama`, `pig`, `strider`. |
| `DATA-08` | Item & entity-type tags (`all`, `any`, 12 slot tags, `valid_glider_equip`, `valid_totem_equip`, 8 entity-type tags, `c:*` tag merging) | `AccessoriesTags.java`, `data/accessories/tags/**` | `done` | Merged via `marrow fuse` `MTAG` and queried via `Data.tag_has`. Deduplicated `minecraft:horse` in `cosmetic_saddle_targets.json`. |
| `DATA-09` | Enchantment tags (`valid_for_redirection`, `invalid_for_redirection`) | `data/accessories/tags/enchantment/*.json` | `blocked:GAP-ACC-02` | JSONs shipped; `Mc264Adapter.publishVanillaTagsFrom` does not yet publish `Registries.ENCHANTMENT`. |

## 2. Validators & Action Responses

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `VAL-01` | `ValidationState` + `ActionResponse` + `ReasonCode` | `api/action/*` (PR #375) | `done` | Zero-alloc `@budget(max_heap_allocs: 0)` evaluation. |
| `VAL-02` | `accessories:all`, `accessories:none` | `SlotValidatorRegistry` | `done` | Exact semantics. |
| `VAL-03` | `accessories:tag` (`#accessories:<slot>`, `#<ns>:<slot>`, `#accessories:any`, `#accessories:all`) | `SlotValidatorRegistry` | `done` | Live `Data.tag_has` + pure `ValidatorTable`. |
| `VAL-04` | `accessories:component` (`valid_slots`, `invalid_slots`, `any`) | `SlotValidatorRegistry` | `done` | Explicit `invalid_slots` takes precedence over `tag`. Live item-stack read awaits `GAP-ACC-08`. |
| `VAL-05` | `accessories:attribute` (`used_in_slot_validation`) | `SlotValidatorRegistry` | `done` | Pure logic done; live item-stack read awaits `GAP-ACC-08`. |
| `VAL-06` | `accessories:elytra_item` (config + `#accessories:valid_glider_equip`) | `VanillaItemPredicates` | `blocked:GAP-ACC-08` | `minecraft:elytra` + tag + config work live; arbitrary custom `DataComponents.GLIDER` items need `ITEM_FLAG_GLIDER`. |
| `VAL-07` | `accessories:totem_item` (config + `#accessories:valid_totem_equip`) | `VanillaItemPredicates` | `blocked:GAP-ACC-08` | `minecraft:totem_of_undying` + tag + config work live (fixes upstream PR #375 inverted `if (stack.has(DEATH_PROTECTION)) return;` typo); custom `DEATH_PROTECTION` items need `ITEM_FLAG_DEATH_PROTECTION`. |
| `VAL-08` | `accessories:banner_item` (`#minecraft:banners` + config) | `VanillaItemPredicates` | `done` | All 16 vanilla banners + `#minecraft:banners` tag. |
| `VAL-09` | `accessories_cosmetics:{head,chest,legs,feet,animal_body,saddle}` | `ArmorSlotTypes` | `done` | Uses `ItemDetails` `ITEM_EQUIP_*` (`#435`). |
| `VAL-10` | `accessories:entity_based` / custom predicate rules | `EntitySlotValidator` | `done` | Table-driven in `ValidatorTable`; cross-mod registration awaits `GAP-ACC-01`. |
| `VAL-11` | `Curse of Binding` (`minecraft:binding_curse`) unequip lock | `Accessory.canUnequip` | `done` | Blocks Survival/Adventure unequip/swap/drop; allows Creative; ignores `STORED_ENCHANTMENTS` on `enchanted_book`. Custom `PREVENT_ARMOR_CHANGE` enchantments tracked under `ENCH-03`. |

## 3. Containers, Equipping, Death Rules & Data Components

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `CNT-01` | Primary + cosmetic override slot + per-slot `render_visible` toggle | `AccessoriesContainerImpl` | `done` | Zero-alloc `container_rendered_stack` and `holder_cosmetic_armor_override`. |
| `CNT-02` | Slot-count modifiers (`add_value`, `add_multiplied_base`, `add_multiplied_total`, persistent/transient) | `AccessoriesContainerImpl.update` | `done` | Rejects `NaN`/`Inf`, clamps `0..=64`, evicts overflow stacks on shrink with zero void. |
| `CNT-03` | `Accessory.maxStackSize` + `AccessoryStackSettings` (`use_stack_size`, `size_override`) | `AccessoriesBasedSlot` | `done` | Default `1`, clamped to item `max_stack` (`1..=99`). |
| `EQ-01` | Right-click quick-equip from hand (`PlayerEquipControl`: `MUST_CROUCH`, `MUST_NOT_CROUCH`, `DISABLED`) | `AccessoriesEventHandler.attemptEquipFromUse` | `blocked:GAP-ACC-05` | Engine + `on_item_action` done for `MarrowItem`; vanilla items need `Mc264Adapter.onBeforeUseItem` dispatch. |
| `EQ-02` | Shift-right-click equip onto `#accessories:equipment_manageable` (armor stand) | `AccessoriesEventHandler.attemptEquipOnEntity` | `blocked:FD-GAP-06` | Needs vanilla-entity `interactOn` hook. |
| `EQ-03` | Dispenser auto-equip onto living entities | `AccessoryEquipmentDispenseItemBehavior` | `blocked:GAP-ACC-10` | Needs `HOOK_DISPENSE` (`DispenserBlock.getDispenseMethods`). |
| `DEATH-01` | Synchronous `onDeath` / `dropEquipment` hook (players + living entities, ordered before `yigd`) | `AccessoriesEventHandler.onDeath` | `blocked:GAP-ACC-06` | `resolve_death_drops` is complete; `on_server_tick` detects `PLAYER_FLAG_DEAD` as interim, not synchronous with `yigd`. |
| `DEATH-02` | Respect vanilla `GameRules.KEEP_INVENTORY` | `AccessoriesEventHandler.onDeath` | `blocked:GAP-ACC-06` | Needs `WorldRead.gamerule_bool`. |
| `DEATH-03` | `DropRule` (`DEFAULT`, `KEEP`, `DROP`, `DESTROY`) + `Curse of Vanishing` + nested items | `DropRule`, `dropStack` | `done` | Verified in unit tests and 10,000-step conservation test; resets `prev_items` on kept stacks. |
| `DEATH-05` | Custom gamerule `accessories.keepAccessoryInventory` | `AccessoriesGameRules` | `blocked:GAP-ACC-06` | Config option `keep_accessory_inventory` wired; native `BuiltInRegistries.GAME_RULE` registration blocked. |
| `DEATH-06` | Respawn / `restoreFrom` re-equip & attribute restore | `PlayerList.respawn`, `ServerPlayer.restoreFrom` | `blocked:GAP-ACC-06` | Holder is UUID-keyed and persists across respawn; synchronous hook + `GAP-ACC-04` needed. |
| `COMP-01` | `accessories:nested_accessories` | `AccessoryNestContainerContents` | `blocked:GAP-ACC-08` | Modeled in `AccessoryComponents`; live `DataComponentType` storage blocked. |
| `COMP-02` | `accessories:slot_validation` | `AccessorySlotValidationComponent` | `blocked:GAP-ACC-08` | Modeled & validated; live `DataComponentType` storage blocked. |
| `COMP-03` | `accessories:attributes` | `AccessoryItemAttributeModifiers` | `blocked:GAP-ACC-08` | Modeled & collected (`holder_collect_attributes`); live `DataComponentType` + `GAP-ACC-04` blocked. |
| `COMP-04` | `accessories:stack_settings` | `AccessoryStackSettings` | `blocked:GAP-ACC-08` | Modeled & enforced; live `DataComponentType` storage blocked. |
| `COMP-05` | `accessories:custom_renderer` | `AccessoryCustomRendererComponent` | `blocked:GAP-ACC-08` | Modeled; live `DataComponentType` + `GAP-ACC-03` blocked. |
| `COMP-06` | `accessories:mob_effects` | `AccessoryMobEffectsComponent` | `blocked:GAP-ACC-08` | Tick application wired via `WorldWrite.player_effect`; live `DataComponentType`, non-player targets, and `show_icon` blocked. |
| `ATTR-01` | Apply/remove live `AttributeInstance` modifiers on equip/unequip/respawn | `AccessoryAttributeLogic` | `blocked:GAP-ACC-04` | Needs `WorldWrite.entity_attr_modifier_set/remove`. |
| `ADV-01` | `accessories:equip_accessory` & `accessories:unequip_accessory` triggers | `AccessoryChangedCriterion` | `blocked:GAP-ACC-10` | Needs `BuiltInRegistries.TRIGGER_TYPES` support. |

## 4. Extra Events, Enchantments & Cross-Mod API

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `EV-05` | Totem of Undying activation from accessory slot (`OnTotemActivate`/`OnTotemConsumption`) | `LivingEntityMixin.checkTotemDeathProtection` | `blocked:FW-GAP-05` | `holder_consume_first_totem` done; needs `HOOK_LIVING_DEATH` totem sub-event. |
| `EV-06` | `PiglinNeutralInducer` + `#minecraft:piglin_safe_armor` | `PiglinAiMixin`, `ExtraEventHandler` | `blocked:GAP-ACC-07` | Pure `holder_evaluate_traits` done; needs host trait hook. |
| `EV-07` | `AllowWalkingOnSnow` | `PowderSnowBlockMixin` | `blocked:GAP-ACC-07` | Pure `holder_evaluate_traits` done; needs host trait hook. |
| `EV-08` | `ShouldFreezeEntity` + `#minecraft:freeze_immune_wearables` | `LivingEntityMixin.canFreeze` | `blocked:GAP-ACC-07` | Pure `holder_evaluate_traits` done; needs host trait hook. |
| `EV-09` | `IsGazeDisguised` / `EndermanMasked` + `#minecraft:gaze_disguise_equipment` | `LivingEntityMixin.isLookingAtMe` | `blocked:GAP-ACC-07` | Pure `holder_evaluate_traits` done; needs host trait hook. |
| `EV-10` | Elytra/glider flight from accessory slot + durability wear | `LivingEntityMixin.canGlide/updateFallFlying` | `blocked:GAP-ACC-07` | Also references `GAP-CW-03` for `hurtAndBreak`. |
| `EV-11` | `FortuneAdjustment` & `LootingAdjustment` | `ApplyBonusCountMixin`, `EnchantedCountIncreaseFunctionMixin` | `blocked:GAP-ACC-07` | Pure `holder_evaluate_traits` done; needs host trait hook. |
| `ENCH-01` | `EnchantmentHelper` redirection (Mending, `getEnchantmentLevel`, `forEachModifier`, location effects) | `EnchantmentHelperMixin` | `blocked:GAP-ACC-07` | Also references `GAP-CLM-03`. |
| `ENCH-03` | Custom enchantments with `PREVENT_ARMOR_CHANGE` / `PREVENT_EQUIPMENT_DROP` | `Accessory`, `AccessoriesEventHandler` | `blocked:GAP-ACC-07` | Vanilla `binding_curse` and `vanishing_curse` already work live. |
| `API-01` | Cross-mod runtime `accessories.api.v1` IPC (11 ops + events for `inmis`, `artifacts`, `ironjetpacks`, `yigd`) | `api/*` | `blocked:GAP-ACC-01` | Full binary codec & `handle_api_call` implemented, documented (`docs/API.md`), and unit-tested; awaits `Core.service_call` + `on_service_call`. |
| `ENT-01` | `AllowEntityModificationCallback` blacklist/whitelist + reach + same-dim | `Accessories.init` | `done` | Fails closed on non-whitelisted entities. |
| `ENT-02` | `OwnableEntity` pet-owner check (e.g. tamed wolf) | `Accessories.init` | `blocked:GAP-ACC-09` | Needs `WorldRead.entity_owner_uuid`. |
| `ENT-03` | Non-player `LivingEntity` vanilla armor/body/saddle slots in `AccessoriesScreen` | `AccessoriesMenu` | `blocked:GAP-ACC-09` | Needs `entity_equip_get/set`. |

## 5. GUIs, HUDs, Tooltips & Keybinds

| ID | Surface | Upstream Reference | Status | Notes |
| --- | --- | --- | --- | --- |
| `GUI-01` | 8x8 toggle button on `InventoryScreen` `(66,8)` & `CreativeModeInventoryScreen` inv tab `(96,6)` + recipe-book shift + JEI exclusion | `AccessoriesClient.initLayer` | `done` | Verified live at `1280x720` and `3440x1440`. (Minor stratum polish under vanilla tooltips tracked in `GAP-CS-8`.) |
| `GUI-02` | 8x8 toggle button on `HorseInventoryScreen` `(69,18)` | `AccessoriesScreenTransitionHelper` | `blocked:GAP-ACC-09` | Needs mount screen ID + `mount` entity ID. |
| `GUI-03` | Back button returns to `InventoryScreen` / previous screen when `backButtonClosesScreen == false` | `AccessoriesScreenTransitionHelper.openPrevScreen` | `blocked:GAP-ACC-09` | Currently closes to world; needs `Ui.open_vanilla_screen`. |
| `GUI-04` | `prioritizeCreativeScreen` opens vanilla creative inventory on keybind | `AccessoriesClient.handleKeyMappings` | `blocked:GAP-ACC-09` | Needs `Ui.open_vanilla_screen`. |
| `GUI-05` | 3D player/entity preview (single & double front/back, drag rotate & mouse-follow) | `InventoryEntityComponent` | `blocked:GAP-TOP-02` | Recessed well + yaw/pitch drag & mouse-follow state wired; awaits `Ui.entity`. |
| `GUI-06` | `AccessoriesScreen` v2 layout (scrollable & paginated, 1..9 cols, switch & side-by-side cosmetic, light & dark, left/right, together/separate, centered, hover line & `clickbait`) | `AccessoriesScreen.java` | `done` | Verified live; 3D hover brighten/darken of worn items tracked under `RND-07`. |
| `GUI-07` | Per-slot 5x5 visibility toggle dot + cosmetic rim + slot darkening + empty-slot icons | `AccessoriesScreen.java` | `done` | Verified live (clicking dot never picks up slot item). |
| `GUI-08` | Group filter sidebar + hover-slot group highlight + reset button | `AccessoriesScreen.createGroupFilters` | `done` | Verified live. |
| `GUI-09` | Inline `Screen Options` drawer (all 12 controls + `Config...` button) | `AccessoriesScreenSettingsLayout` | `done` | Verified live with zero overlap against crafting grid/inventory. |
| `GUI-10` | Collapsible 2x2 crafting grid (slots + refund + recipe output) | `AccessoriesMenuBase` | `blocked:tomsstorage-GAP-10` | 2x2 input slots + `SLOT_FLAG_OUTPUT` + exact close/disconnect refund done; server-side recipe match blocked. |
| `GUI-11` | Armor (4), cosmetic armor (4), offhand (1), player inv (36), `Ui.slot_ex` flags, `Ui.set_screen_menu_meta`, all click gestures, two-step `Escape` + refund, JEI exclusions | `AccessoriesMenu`, `AccessoriesClientJEIPlugin` | `done` | Verified live + 10,000-step conservation test. |
| `GUI-12` | Vanilla-screen item tooltips (`Slot: ...`, `When Equipped in ...`) | `AccessoriesEventHandler.getTooltipData` | `blocked:GAP-SBT-3` | In-`AccessoriesScreen` tooltips (slot name, `Equipped in:`, curses, durability, validation reasoning) are `done`. |
| `GUI-13` | Creative destroy-item `Shift+LMB` -> `NukeAccessories` | `CreativeInventoryScreenMixin` | `done` | Wired via `MENU_SCREEN_FLAG_HOVER_DESTROY_ITEM` + `HOOK_SCREEN_MOUSE`; server enforces Creative. |
| `KEY-01` | Register `open_accessories_screen` & `open_others_accessories_screen` (`TBL_KEYBIND`, default `H`, category `accessories:main`) | `AccessoriesClient` | `done` | Both registered (`mcnt = 2`) with localized `key.accessories.*` and `key.category.accessories.main`. |
| `KEY-02` | Honor user-rebound keys & `OPEN_SCREEN.same(OPEN_OTHERS_SCREEN)` | `AccessoriesClient.handleKeyMappings` | `blocked:GAP-TOP-09` | Default `H` / `Shift+H` works live; rebound query awaits `Input.keybind_just_pressed`. |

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
| `CMD-09` | `/accessories item modify` & inline `[components]` / `<modifier>` | `AccessoriesItemCommands` | `blocked:GAP-ACC-08` | Fails closed with clear error. |
| `CMD-10` | `/accessories item replace block` & `from block` | `AccessoriesItemCommands` | `blocked:tomsstorage-GAP-01` | Fails closed with clear error. |
| `CMD-11` | `/accessories enchant <targets> <enchantment> [level]` | `AccessoriesCommands` | `blocked:GAP-ACC-08` | Fails closed with clear error. |
| `CMD-12` | `/accessories components {effect/add, nest, slot, stack-sizing, attribute}` | `AccessoriesCommands` | `blocked:GAP-ACC-08` | Fails closed with clear error. |
| `CMD-13` | `/accessories rendering {create-renderer-stack, listen-to-renderer}` | `AccessoriesCommands` | `blocked:GAP-ACC-03` | Fails closed with clear error. |
| `CMD-14` | Native per-player chat `sendSystemMessage` feedback | `CommandSourceStack` | `blocked:FW-GAP-06` | Uses `S2C Feedback` toast + `Core.log` until `FW-GAP-06` lands. |
| `CMD-15` | Brigadier command tree & tab-complete | `CommandGenerators` | `blocked:GAP-TOP-13` | Intercepted cleanly via `HOOK_COMMAND_EXEC` / `HOOK_CLIENT_COMMAND`. |
| `CMD-16` | Client `/accessories config` | Marrow config entrypoint | `done` | Verified live from `ChatScreen`. |
| `CFG-01` | All `contentOptions` (6 + `keep_accessory_inventory`), `clientOptions` (5), `screenOptions` (12 + 3 button offsets), `hoveredOptions` (4), `unHoveredOptions` (4), `modifiers` | `AccessoriesConfigModel` | `done` | Persisted in `config/accessories.bcfg`. |
| `CFG-02` | All 14 per-player synced `PlayerOptions` | `PlayerOptions.java` | `done` | Persisted per-UUID in `.msav` and synced via `SyncOptions`. |
| `CFG-03` | Native 4-tab `kit_vanilla` `ConfigScreen` (light & dark, `Reset`, `Cancel`, `Save`, two-step `Escape`) | `ExtendedConfigScreen` | `done` | Verified live. |
| `CFG-04` | Mod Menu config-screen entrypoint | `ConfigScreenProviders` | `blocked:GAP-MM-02` | Accessible via `/accessories config` and `Config...` button. |
| `NET-01` | Server-authoritative `C2S` (8 msg types) & `S2C` (8 msg types), exact-length, rate-limited (64/s) | `AccessoriesNetworking` | `done` | Zero client-supplied item stacks; rejects spoofed/stale/dead/spectator/out-of-reach. |
| `NET-02` | `send_tracking` broadcast on equip/visibility/modifier/death/dim-change | `AccessoriesNetworking.sendToTrackingAndSelf` | `done` | Wired via `marrow.Net.send_tracking`. |
| `NET-03` | Admin `perm_level` check on remote-entity `C2S ScreenOpen` | `ScreenOpen.java` | `blocked:FW-GAP-07` | Fails closed to `false` outside `/accessories edit` (which checks `CommandEvent.perm_level >= 3`). |
| `NET-09` | Sync holder when a player starts tracking an entity | `AccessoriesEventHandler.onTracking` | `blocked:GAP-ACC-06` | Needs `ServerEntity.addPairing` hook. |
| `SAVE-01` | Per-UUID sharded `.msav` (`WorldSaveEnvelope`, primary + backup, corruption lock, no ghost screen) | `AccessoriesHolderImpl` | `done` | Verified in unit tests & `SimHost`. |
| `SAVE-02` | Persistent vs transient slot-modifier separation on save | `AccessoriesContainerImpl.write` | `done` | Transient modifiers excluded from `.msav`, included in `S2C`. |
| `SAVE-03` | JVM-originated `meta_id` (`MCP1`) survival across save -> quit -> reload | `ItemStackWithSlot.CODEC` | `blocked:GAP-ACC-08` | `.msav` v1 reserves `mcp1_entries`; unresolved JVM `meta_id`s are tagged `STACK_FLAG_META_UNRESOLVED` so they are never voided. |
| `RND-01` | 3D worn-accessory `RenderLayer` (`DefaultAccessoryRenderer`, 12 bone transforms) | `AccessoriesRenderLayer`, `DefaultAccessoryRenderer` | `blocked:GAP-ACC-03` | `default_worn_attachment` done; awaits `Gpu.entity_attachments_set`. |
| `RND-02` | First-person arm rendering | `AvatarRendererMixin` | `blocked:GAP-ACC-03` | Awaits `GAP-ACC-03`. |
| `RND-03` | Cosmetic armor/body/saddle override & hide | `cosmetic/LivingEntityMixin` | `blocked:GAP-ACC-03` | `holder_cosmetic_armor_override` done; awaits `Gpu.entity_equip_override`. |
| `RND-04` | `WingsLayer` / `CapeLayer` / `CustomHeadLayer` for equipped gliders & banners | `WingsLayerMixin`, `CapeLayerMixin`, `CustomHeadLayerMixin` | `blocked:GAP-ACC-03` | Awaits `GAP-ACC-03`. |
| `RND-06` | Data-driven `CustomRendererLoader` & `RendererBindingLoader` | `data/CustomRendererLoader.java` | `blocked:GAP-ACC-02` | Also requires `GAP-ACC-03`. |
| `RND-07` | 3D hover brighten/cycle & unhovered darken/hide in preview | `AccessoriesFunkyRenderingState` | `blocked:GAP-ACC-03` | 2D hover line, `clickbait.png`, and group-button highlight are `done`. |
| `RND-08` | `AccessoryBreak` item-break particles | `AccessoryBreak.java` | `blocked:FD-GAP-11` | Packet codec wired; awaits `ItemParticleOption` particle opcode. |
| `AUD-01` | Server-side equip sound (`minecraft:item.armor.equip_generic` or `AccessorySpec.equip_sound_hash`) | `LivingEntityMixin.onEquipItem` | `done` | Wired via `WorldWrite.play_sound` (`SOUND_SRC_PLAYERS`). |
| `AUD-02` | Client UI button click sound | Vanilla `AbstractButton` | `blocked:GAP-CS-5` | Awaits `Ui.play_sound`. |
| `LOC-01` | All 5 upstream translations (`en_us`, `es_mx`, `ru_ru`, `tr_tr`, `zh_tw`) | `assets/accessories/lang/*.json` | `done` | Flattened from owo-lib rich-text JSON to plain UTF-8 (`mloc2 = 1033`), zero raw keys, zero em dashes. |
| `ART-01` | All original MIT slot, group, toggle, widget, and logo PNGs (48 files); zero Mojang-derived sheets | `assets/accessories/textures/gui/**` | `done` | Full audit in `THIRD_PARTY_NOTICES.md`. |
