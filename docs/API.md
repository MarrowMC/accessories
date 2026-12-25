# `accessories.api.v1` Cross-Mod Contract

`accessories` declares `provides: ["accessories.api.v1"]` in `marrow.blood` and implements a versioned, bounded, little-endian binary IPC contract in `api.blood` for downstream Marrow mods (`inmis`, `artifacts`, `ironjetpacks`, `yigd`, and other wearable mods).

## Why Binary IPC

In Marrow, `Core.state_handle_get()` is scoped strictly to the calling `mod_slot`, Blood has zero global mutable state, and `marrow fuse --sandbox` isolates each mod's `package.blood` dependencies. Two stateful `Mod`s therefore communicate through a runtime-mediated service call (`GAP-ACC-01`: `Core.service_call` -> `on_service_call`) rather than sharing a `StateLease`.

Once `GAP-ACC-01` lands in Marrow core, `accessories.on_service_call` forwards directly into `accessories.handle_api_call` with `allow_write = (caller_caps & CAP_WORLD_WRITE) != 0` on the server domain.

## Adding Items to Accessory Slots (Zero Code)

Downstream mods bind items to existing slots through standard datapack item tags (already merged across mods by `marrow fuse` into `MTAG`):

- `data/accessories/tags/item/<slot>.json` (`anklet`, `back`, `belt`, `cape`, `charm`, `face`, `hand`, `hat`, `necklace`, `ring`, `shoes`, `wrist`)
- `data/accessories/tags/item/any.json` (equippable in any tag-validated slot)
- `data/accessories/tags/item/valid_glider_equip.json` / `valid_totem_equip.json`

Custom slot types, slot groups, and entity bindings live in `data/<ns>/accessories/{slot,group,entity}/*.json` (loaded automatically once `GAP-ACC-02` lands).

## Opcodes (`API_VERSION = 1`)

Every request starts with `version: u8 = 1`. Every response starts with `version: u8 = 1, status: u8, kind: u8`.

Status codes: `0 = OK`, `1 = BAD_REQ`, `2 = NOT_FOUND`, `3 = DENIED`.

| Opcode | Name | Requires Write | Purpose |
| --- | --- | --- | --- |
| `1` | `API_OP_IS_EQUIPPED` | No | Check if `uuid` has `item_hash` equipped in any primary slot. |
| `2` | `API_OP_GET_EQUIPPED` | No | List all non-empty equipped stacks (optionally including cosmetics) on `uuid`. |
| `3` | `API_OP_GET_SLOT` | No | Read one `(slot_hash, index, cosmetic)` stack and visibility flag. |
| `4` | `API_OP_SET_SLOT` | Yes | Replace one `(slot_hash, index, cosmetic)` stack; returns previous stack. |
| `5` | `API_OP_LIST_SLOT_TYPES` | No | List `(name_hash, amount, drop_rule)` for every registered `SlotType`. |
| `6` | `API_OP_ADD_SLOT_MODIFIER` | Yes | Add or replace a slot-count modifier; returns evicted overflow entries. |
| `7` | `API_OP_REMOVE_SLOT_MODIFIER` | Yes | Remove a slot-count modifier; returns evicted overflow entries. |
| `8` | `API_OP_REGISTER_SPEC` | Yes | Register a declarative `AccessorySpec` (drop rule, max stack, equip flags, sound, Piglin/snow/freeze/gaze `TriState`, Fortune/Looting bonus, `hide_default_render`). |
| `9` | `API_OP_GET_TRAITS` | No | Query aggregated `WearableTraits` for `uuid`. |
| `10` | `API_OP_EXTRACT_DEATH_DROPS` | Yes | Extract death-droppable entries with original `(slot_hash, index, cosmetic)` coordinates (for `yigd`). Respects `DropRule`, `keep_inventory`, and `Curse of Vanishing`. |
| `11` | `API_OP_RESTORE_SLOTS` | Yes | Restore entries into their original empty slots (for `yigd`); returns any occupied/missing-slot overflow without overwriting or voiding. |

See `api.blood` for `encode_api_request`, `decode_api_response`, `ApiRequest`, `ApiResponse`, `ApiSlotEntry`, and `handle_api_call`.
