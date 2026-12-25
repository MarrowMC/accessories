# Third-Party Notices and Provenance

This repository is an **unofficial Marrow port** of **Accessories** written from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Wisp Forest or the upstream authors.

## Upstream Project

- **Name:** Accessories
- **Repository:** https://github.com/wisp-forest/accessories
- **Pinned branch:** `1.21.11` (upstream `mod_version = 1.4.3-beta`, 1 commit ahead of default branch `1.21.9`)
- **Pinned commit SHA:** `d089ca5b96a990fd0aafd26251a8f426e0bd0486`
- **License:** MIT License (`Copyright (c) 2024 Wisp Forest`)
- **License blob SHA:** `c5a0835b2dc3d76e35f75a3645e14a558f210330` (preserved verbatim in `LICENSE-UPSTREAM`)
- **Upstream authors:** blodhgarm (https://github.com/Dragon-Seeker), chyzman (https://chyz.xyz/), Dr.Zeal (https://linktr.ee/miscellaneouszeal)
- **Upstream contributors:** glisco, BasiqueEvangelist, mpustovoi, EvanHsieh0415, notlin4, RuyaSavascisi, TheLegendofSaram
- **Upstream credits:** Emi (https://github.com/emilyploszaj, Trinkets) and C4 (https://github.com/TheIllusiveC4, Curios)

## Nested License Audit

- Scanned the full repository tree at `d089ca5b96a990fd0aafd26251a8f426e0bd0486` (735 tracked files).
- No nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or `LICENSE.ASSETS` files exist.
- Both `fabric/src/main/resources/fabric.mod.json` and `neoforge/src/main/resources/META-INF/neoforge.mods.toml` declare `${mod_license}` = `MIT`.
- No sound files (`.ogg`) or third-party font binaries exist in upstream.
- No non-permissive license headers (`All Rights Reserved`, `CC-BY*`, `GPL`, `LGPL`) appear in `common/src/main`, `fabric/src/main`, or `neoforge/src/main`.

## Included Upstream Static Assets (MIT)

- `assets/accessories/icon.png` (original Wisp Forest rainbow charm icon, 864x864 RGBA).
- 15 original 16x16 RGBA empty-slot icons under `assets/accessories/textures/gui/sprites/container/slot/` (`anklet`, `back`, `belt`, `cape`, `charm`, `cosmetic`, `empty`, `face`, `hand`, `hat`, `necklace`, `ring`, `shoes`, `socks`, `wrist`).
- 7 original 8x8 RGBA slot-group icons under `assets/accessories/textures/gui/sprites/container/slot/group/` (`arm`, `chest`, `feet`, `head`, `leg`, `misc`, `unknown`).
- 14 original RGBA GUI button/toggle icons under `assets/accessories/textures/gui/` (`accessories_open_icon*`, `accessories_back_icon*`, `charm_toggle_icon*`, `cosmetic_toggle_icon*`, `crafting_toggle_icon*`, `reset_icon*`, `settings_icon*`).
- 6 original 12x12 RGBA widget icons under `assets/accessories/textures/gui/sprites/widget/` (`back`, `back_dark`, `line_hidden`, `line_shown`, `unused_slots_hidden`, `unused_slots_shown`).
- `assets/accessories/textures/gui/sprites/highlight/clickbait.png` (original hand-drawn highlight overlay, 512x512 RGBA).
- `assets/accessories/textures/gui/theme/all_arrow_directions.png`, `cosmetic_rainbow_icon.png`, `dark/charm_icon.png`, `light/charm_icon.png`.
- 5 localization files under `assets/accessories/lang/` (`en_us`, `es_mx`, `ru_ru`, `tr_tr`, `zh_tw`), migrated from owo-lib rich-text JSON arrays/objects to plain UTF-8 Minecraft `26.4.1` strings, with `#comment` keys removed, emoji markers converted to ASCII-safe glyphs, and `key.accessories.*` / `key.category.accessories.main` aliases added.
- 33 data definitions under `data/accessories/` (12 slot JSONs, 7 group JSONs, 4 entity binding JSONs, 7 entity-type tags with the duplicate `minecraft:horse` entry deduplicated in `cosmetic_saddle_targets.json`, 2 item tags `all`/`any`, and 1 enchantment tag `valid_for_redirection`), plus 16 empty `replace: false` default tag files matching `AccessoriesTags.java`.

## Excluded Upstream Assets

- `textures/gui/new_gui_image_crop.png` and `textures/gui/original_gui_image_crop.png`: excluded because they embed screenshots of a Mojang player skin and vanilla armor slot icons.
- `textures/gui/container/accessories_inventory.png`, `accessories_panel.png`, `horizontal_tabs*.png`, `slot_frame.png`, `sprites/background_patch.png`, `sprites/scroll_bar*.png`, `sprites/8x8/button*.png`, `sprites/widget/{8x8,12x12}/button*.png`, and `theme/{dark,light}/{button*,crafting_grid,inset,panel,scrollbar,slot,toggle_background,entity_view/**,player_inv/**}.png`: excluded to avoid shipping vanilla-derived GUI container/button sheets. All panels, slots, tabs, scrollbars, and buttons are rendered natively with Marrow's original `kit_vanilla` 9-slice bevels, and vanilla empty armor/shield/saddle/mount-armor slot sprites are loaded at runtime from the player's own Minecraft `26.4.1` `ResourceManager` via `Ui.sprite`.
- `nine_patch_textures/**`, `font/one_space.json`, and `assets/minecraft/atlases/*.json`: excluded (owo-lib / legacy atlas metadata not used by Marrow).
- `shaders/core/{fish,spectrum_position_tex}.*`: excluded (legacy OpenGL GLSL core shaders; Marrow targets Renderpearl/MRHI).
- All Java source, Mixins, Gradle scripts, and Fabric/NeoForge/Curios/Trinkets/owo-lib bindings: excluded (clean-room Blood implementation on standalone Marrow).
