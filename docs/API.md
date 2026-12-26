# `accessories.api.v1` Cross-Mod Contract

`accessories` declares `has_services: true` and `provides: ["accessories.api.v1"]` in `marrow.blood`, and exposes a versioned, bounded, little-endian binary IPC contract in `api.blood` plus the `accessories.events.v1` topic for downstream Marrow mods (`inmis`, `artifacts`, `ironjetpacks`, `yigd`, and other wearable mods).

## Calling the Service

In Marrow, `Core.state_handle_get()` is scoped strictly to the calling `mod_slot`, Blood has zero global mutable state, and `marrow fuse --sandbox` isolates each mod's `package.blood` dependencies. Downstream mods call `accessories` synchronously through Marrow's runtime service bus:

- **Service ID:** `accessories.api.v1` (`marrow.service_hash("accessories.api.v1")`)
- **Discovery:** `marrow.Core.service_exists(service_hash)`
- **Invocation:** `marrow.Core.service_call(service_hash, op, req, mut out)` -> `accessories.on_service_call`
- **Write gate:** Mutating opcodes require the caller to hold `.WorldWrite` (`marrow.CALLER_CAP_WORLD_WRITE`); otherwise `accessories` returns `API_STATUS_DENIED` (`3`).
- **Read-only fallback:** On a remote multiplayer client, read-only opcodes read from the client's synced `EntityHolder` cache.

## Adding Items, Slots, and Renderers (Zero Code)

Downstream mods and user datapacks bind items to existing slots through standard datapack item tags:

- `data/accessories/tags/item/<slot>.json` (`anklet`, `back`, `belt`, `cape`, `charm`, `face`, `hand`, `hat`, `necklace`, `ring`, `shoes`, `wrist`)
- `data/accessories/tags/item/any.json` (equippable in any tag-validated slot)
- `data/accessories/tags/item/valid_glider_equip.json` / `valid_totem_equip.json`
- `data/accessories/tags/enchantment/valid_for_redirection.json` / `invalid_for_redirection.json`

Custom slot types, slot groups, entity bindings, and renderers are discovered and stacked bottom-to-top across all mods and datapacks (and reloaded automatically on `/reload`):

- `data/<ns>/accessories/slot/<name>.json` (shared slot) or `data/<ns>/accessories/slot/<sub_ns>/<name>.json` (unique `<sub_ns>:<name>` slot)
- `data/<ns>/accessories/group/<name>.json`
- `data/<ns>/accessories/entity/<name>.json`
- `data/<ns>/accessories/render/renderer/<name>.json` (and client overrides under `assets/<ns>/accessories/render/renderer/<name>.json`)
- `assets/<ns>/accessories/render/binding/<name>.json` (`{ "<item_id>": "<renderer_id>" }`)

## Frame Format (`API_VERSION = 1`)

- **Request:** `[u8 version = 1][opcode-specific little-endian body]` (max `32,768` bytes).
- **Response:** `[u8 version = 1][u8 status][u8 kind][kind-specific little-endian body]`.
- **Status codes:** `0` = `OK`, `1` = `BAD_REQ`, `2` = `NOT_FOUND`, `3` = `DENIED`.
- **Response kinds:** `0` = `Error`, `1` = `Bool`, `2` = `Slot`, `3` = `Entries`, `4` = `Traits`, `5` = `SlotTypes`.

## Opcodes (`accessories.api.v1`)

| Op | Constant | Requires `.WorldWrite` | Description |
| --- | --- | --- | --- |
| `1` | `API_OP_IS_EQUIPPED` | No | Query whether `uuid` has `item_hash` equipped in any primary slot. |
| `2` | `API_OP_GET_EQUIPPED` | No | Read all non-empty primary (and optionally cosmetic) stacks for `uuid`. |
| `3` | `API_OP_GET_SLOT` | No | Read one `(slot_hash, index, cosmetic)` stack and visibility flag. |
| `4` | `API_OP_SET_SLOT` | Yes | Write one `(slot_hash, index, cosmetic)` stack; returns previous stack. Returns `DENIED` without modifying the slot when the save cannot hold the stack's component data. |
| `5` | `API_OP_LIST_SLOT_TYPES` | No | List `(name_hash, amount, drop_rule)` for every registered `SlotType`. |
| `6` | `API_OP_ADD_SLOT_MODIFIER` | Yes | Add or replace a slot-count modifier; returns evicted overflow entries. |
| `7` | `API_OP_REMOVE_SLOT_MODIFIER` | Yes | Remove a slot-count modifier; returns evicted overflow entries. |
| `8` | `API_OP_REGISTER_SPEC` | Yes | Register a declarative `AccessorySpec` (drop rule, max stack, equip flags, sound, Piglin/snow/freeze/gaze `TriState`, Fortune/Looting bonus, `hide_default_render`). |
| `9` | `API_OP_GET_TRAITS` | No | Query aggregated `WearableTraits` for `uuid`. |
| `10` | `API_OP_EXTRACT_DEATH_DROPS` | Yes | Extract death-droppable entries with original `(slot_hash, index, cosmetic)` coordinates (for grave mods such as `yigd`). Respects `DropRule`, `keep_inventory`, `accessories:keep_accessory_inventory`, and `PREVENT_EQUIPMENT_DROP`. |
| `11` | `API_OP_RESTORE_SLOTS` | Yes | Restore entries into their original empty slots; returns any occupied, missing-slot, or save-budget overflow without overwriting or voiding. |

## Event Topic (`accessories.events.v1`)

Subscribe with `marrow.Core.service_subscribe(marrow.service_hash("accessories.events.v1"), true)` (requires `has_services: true` and `on_service_call`):

| Op | Constant | Payload | Reply |
| --- | --- | --- | --- |
| `1` | `API_EV_SLOT_CHANGED` | `ver(1) + uuid(16) + slot_hash(8) + index(4) + old_stack + new_stack` | Ignored |
| `2` | `API_EV_BEFORE_DEATH` | `ver(1) + uuid(16) + flags(1: bit0=keep_inv, bit1=keep_acc, bit2=is_player)` | `[1]` claims non-player drops |
| `3` | `API_EV_TOTEM_ACTIVATE` | `ver(1) + uuid(16) + item_hash(8) + meta_id(4)` | `[0]` denies activation |

## Grave-Mod Death Ordering (`yigd`)

On player death, `accessories` refunds any open `AccessoriesScreen` cursor and 2x2 crafting grid synchronously inside `HOOK_LIVING_DEATH`, emits `API_EV_BEFORE_DEATH`, and stages the player's accessory drops until `on_server_tick`, `LIVING_DEATH_EV_RESPAWN`, `on_player_leave`, or `on_world_save`. A grave mod calling `API_OP_EXTRACT_DEATH_DROPS` during either `HOOK_LIVING_DEATH` or `EXT_HOOK_PLAYER_DEATH` (in any mod load order) extracts the exact droppable slots and cancels the staged world drop, with zero duplication and zero voiding.

See `api.blood` for `encode_api_request`, `decode_api_response`, `ApiRequest`, `ApiResponse`, `ApiSlotEntry`, and `handle_api_call`.
