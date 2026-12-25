# Accessories (Unofficial Marrow Port)

An **unofficial Marrow port** of [Accessories](https://github.com/wisp-forest/accessories) (`1.4.3-beta`, branch `1.21.11`, commit `d089ca5b96a990fd0aafd26251a8f426e0bd0486`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Wisp Forest or the upstream authors. Original mod by blodhgarm, chyzman, and Dr.Zeal, with credit to Emi (Trinkets) and C4 (Curios). See `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`.

## Status

**In progress (blocked on Marrow core primitives; not yet tagged `v0.0.1`).**

The core slot engine, data-driven JSON loader, validators, `AccessoriesScreen` v2, vanilla inventory toggle button, 4-tab `ConfigScreen`, server-authoritative `NetC2s`/`NetS2c` protocol, per-UUID checksummed `.msav` persistence, `/accessories` commands, and `accessories.api.v1` contract are built, unit-tested (15/15 including a 10,000-step randomized conservation test and `@budget(max_heap_allocs: 0)`), and verified live on headless Minecraft `26.4.1` at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`).

See `PARITY.md` for the full row-by-row parity matrix and remaining Marrow core gaps (cross-mod IPC, `ResourceManager` data-file discovery, 3D bone-attached worn rendering, `Ui.entity` preview, `AttributeInstance` modifiers, vanilla-item `useItem` hook, `HOOK_LIVING_DEATH` / `GameRules`, wearable predicate traits, and `MCP1` persistence across reload).

## Features Working Today

- **Data-driven slots, groups, and entity bindings:** All 12 default slots (`anklet`, `back`, `belt`, `cape`, `charm`, `face`, `hand` x2, `hat`, `necklace`, `ring` x2, `shoes`, `wrist`), 6 built-in unique `accessories_cosmetics:*` slots, 7 default groups (`misc`, `head`, `chest`, `arm`, `leg`, `feet`, `unsorted`), and 4 entity binding files loaded from `data/accessories/accessories/`.
- **Validators & curses:** `accessories:{all,none,tag,component,attribute,elytra_item,totem_item,banner_item,entity_based}` and `accessories_cosmetics:*`, plus `Curse of Binding` (blocks Survival unequip/swap/drop) and `Curse of Vanishing` (destroys on death when `DropRule.DEFAULT` and keep-inventory is off).
- **Inventory toggle button:** Authentic 8x8 button on `InventoryScreen` (default `66, 8`) and `CreativeModeInventoryScreen` inventory tab (default `96, 6`), anchored to `leftPos`/`topPos` so it shifts cleanly with the recipe book, with JEI exclusion rects.
- **Native `AccessoriesScreen` v2:** Built with `kit_vanilla` light-stone and dark-slate 9-slice bevels. Supports scrollable and paginated modes, 1 to 9 columns, switch and side-by-side cosmetic slots, per-slot 5x5 visibility toggle dots, slot darkening while carrying incompatible items, group filters with hover-slot linking, inline `Screen Options` drawer, armor/cosmetic-armor/offhand slots, collapsible 2x2 crafting grid, `Mouse Tweaks` / `ClientSort` `Ui.slot_ex` flags, and exact carried-stack refund on `Escape`/close/disconnect.
- **Config & keybinds:** All upstream `AccessoriesConfigModel` options persisted in `config/accessories.bcfg` with a native 4-tab `ConfigScreen` (`/accessories config` or `Config...` button). Registers `key.accessories.open_accessories_screen` and `key.accessories.open_others_accessories_screen` (default `H`).
- **Commands (`perm_level >= 2`):** `/accessories edit`, `feature`, `dump`, `slot get`, `slot modifier {clear,add,remove,get}`, and `item replace entity`.
- **Cross-mod API:** `accessories.api.v1` binary service contract (see `docs/API.md`) for `inmis`, `artifacts`, `ironjetpacks`, and `yigd`.
- **Translations & art:** All 5 upstream locales (`en_us`, `es_mx`, `ru_ru`, `tr_tr`, `zh_tw`) and 48 verified original MIT RGBA PNGs (zero Mojang-derived GUI sheets).

## Build & Test

```sh
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o accessories.clot --mc 26.4.1 --sdk <marrow-sdk-dir>
```

## License

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
