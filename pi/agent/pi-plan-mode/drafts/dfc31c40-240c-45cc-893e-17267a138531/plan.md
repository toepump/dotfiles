# Inventory System — Design Reference & Implementation Tickets

> First-draft content for the standalone HTML reference page. Save system and save migration are intentionally out of scope.

## 1. Summary

- **One flat `Item` resource** defines every item type (weapons, consumables, wearables, materials, collectibles). No subclasses. Capabilities are data (`slot`, `controller_script`, `stat_modifiers`).
- **`ItemDB`** stores read-only `Item` templates and hands out live copies via `spawn(id)`.
- **Two store classes**: `ItemContainer` (bulk slot storage) and `SlotSet` (named equipment/wear slots).
- **Three player categories**:
  - `player.equipment: SlotSet` — active-use slots `{melee: 1, ranged: 1, utility: 2}`
  - `player.worn: SlotSet` — passive wearable slots `{head: 1, neck: 1}`
  - `player.inventory: ItemContainer` (backpack) and `player.vault: ItemContainer` (huge capacity)
- **Active use** = item has `controller_script` and sits in an `equipment` slot. **Passive stats** = `stat_modifiers` from items in `equipment` + `worn` only; backpack/vault contribute nothing.
- **Durability**: hits wear melee weapons, shots wear ranged weapons (1 point per event). At `durability <= 0` the item is deleted from its slot.
- **Slots** are named: `melee`, `ranged`, `utility`, `head`, `neck`. The slot name is the accept rule, the save key, and the visual anchor name on the character.
- **NPCs/enemies** do not use containers or slot sets; they reference `Item` definitions only for drops/vendor stock.
- **Removed**: `Equipment`, `EquipmentDB`, `*_equipment.tres`, `attach_socket`, run/vault split, numbered equipment-slot rules, id-string equipment references.

---

## 2. Entities

### `Item` (`Resource`) — `entities/items/item.gd`

**Properties**

| Property | Type | Default | Notes |
|---|---|---|---|
| `id` | `String` | — | Unique key in `ItemDB`. |
| `display_name` | `String` | — | |
| `description` | `String` | — | |
| `icon` | `Texture2D` | — | UI icon. |
| `in_game_sprite` | `Texture2D` | — | |
| `rarity` | `Rarity` | `COMMON` | Existing enum. |
| `slot` | `StringName` | `&""` | One of `melee`, `ranged`, `utility`, `head`, `neck`, or empty = not equippable. Max one slot per item. |
| `max_stack` | `int` | `1` | `>1` for stackables (ammo, materials, potions). Items with durability must use `1`. |
| `max_durability` | `int` | `0` | `0` = indestructible / no durability tracking. |
| `durability` | `int` | — | **Runtime copy only.** Initialized to `max_durability` by `ItemDB.spawn`. Never edited on templates. |
| `count` | `int` | `1` | **Runtime copy only.** Stack count. |
| `stat_modifiers` | `Array[StatModifier]` | `[]` | Passive modifiers, applied only while in `equipment` or `worn`. |
| `display_scene` | `PackedScene` | — | World/character visual; instanced under the character anchor matching `slot`. |
| `controller_script` | `Script` | `null` | Non-null means "actively usable". |
| `cooldown` | `float` | `0.0` | Seconds; used by `EquipmentRuntime`. Moved here from `Equipment`. |

**Functions**

- `is_equippable() -> bool` — `slot != &""`
- `is_usable() -> bool` — `controller_script != null`
- `is_stackable() -> bool` — `max_stack > 1`
- `has_durability() -> bool` — `max_durability > 0`

**Rules**
- `.tres` files are templates. Never mutate a template's `durability` or `count`; only copies from `ItemDB.spawn` are mutable.
- `duplicate()` is shallow; `stat_modifiers` is shared by reference, which is fine because it is never mutated.

---

### `ItemDB` (autoload) — `globals/item_db.gd`

**Properties**
- `items: Dictionary[String, Item]` — `id -> template` (read-only at runtime).

**Functions**
- `get_item(id: String) -> Item` — returns the shared template. Read-only use only.
- `spawn(id: String) -> Item` — returns `get_item(id).duplicate()`, sets `count = 1`, and `durability = max_durability` when `has_durability()`. This is the only way to create live items.

---

### `ItemContainer` (`Resource`) — bulk storage

**Properties**
- `@export var capacity: int` — max number of entries (stacks/items) held.
- `var entries: Array[Item] = []` — live copies; each entry owns a `count`.

**Signals**
- `changed` — emitted after any mutation (`add`, `remove`, `clear`).

**Functions**
- `accepts(item: Item) -> bool` — base returns `true`. Overridable for filtered containers.
- `add(item: Item) -> int` — returns leftover count not added (`0` = fully added).
  - If `accepts(item)` is false → returns `item.count`.
  - Merges into existing entries with the same `id` when `item.is_stackable()`, filling up to `item.max_stack`.
  - Creates new entries while `entries.size() < capacity`, splitting at `max_stack`.
  - On partial add, the passed item keeps the leftover `count`.
  - Emits `changed` if anything was added.
- `remove(item: Item, count: int = 1) -> int` — removes up to `count` from the matching entry (same object first, else same `id`); returns amount removed; deletes emptied entries; emits `changed`.
- `count_of(id: String) -> int` — total count across entries.
- `has_space() -> bool` — `entries.size() < capacity` or an existing stack is not full.
- `clear() -> void` — empties and emits `changed`.

**Rules**
- One entry (stack) occupies one capacity unit.
- Durability items always use `max_stack = 1`, so stacking never merges two different durabilities.

---

### `SlotSet` (`Resource`) — named equipment/wear slots

**Properties**
- `@export var slot_capacities: Dictionary[StringName, int]` — slot name → capacity. Examples:
  - equipment: `{ &"melee": 1, &"ranged": 1, &"utility": 2 }`
  - worn: `{ &"head": 1, &"neck": 1 }`
- `var entries: Dictionary[StringName, Array]` — slot name → `Array[Item]` of live copies. Initialized to an empty array for every key in `slot_capacities`.

**Signals**
- `changed` — emitted after any mutation (`add`, `remove`, `wear`, `clear`).

**Functions**
- `add(item: Item) -> int` — routes by `item.slot`; returns leftover count.
  - Unknown/empty `slot` not in `slot_capacities` → no-op, returns `item.count`.
  - Merges stackable entries by `id` up to `max_stack`; creates entries while slot count `< slot_capacities[slot]`.
  - Emits `changed` if anything was added.
- `remove(item: Item, count: int = 1) -> int` — removes from the item's slot; returns amount removed; deletes empty entries; emits `changed`.
- `get_slot(slot: StringName) -> Array` — entries for a slot (`[]` if unknown).
- `items() -> Array[Item]` — flattened list of every held item across all slots.
- `wear(item: Item, amount: int = 1) -> void` — no-op if `not item.has_durability()`. Decrements `item.durability`; if `<= 0`, deletes the entry outright (breaks). Emits `changed`. Fails silently if the item is not in this set.
- `count_of(id: String) -> int`
- `clear() -> void`

**Rules**
- A slot of capacity 1 holds at most one entry; `utility` capacity 2 holds two entries (e.g. grenade + potion).
- Slot names double as visual anchor names on the player character.

---

### Player stores — on the player character script

Created in `_ready()` (or exported/assigned in the player scene):

| Property | Type | Config |
|---|---|---|
| `equipment` | `SlotSet` | `{melee: 1, ranged: 1, utility: 2}` |
| `worn` | `SlotSet` | `{head: 1, neck: 1}` |
| `inventory` | `ItemContainer` | `capacity = backpack capacity` |
| `vault` | `ItemContainer` | very high capacity (or owned by stash node) |

**Functions / helpers**
- `get_active_modifiers() -> Array[StatModifier]` — concatenates `stat_modifiers` from every item in `equipment.items()` and `worn.items()`.
- `get_equipped_item(slot: StringName) -> Item` — first entry of `equipment.get_slot(slot)` or `worn.get_slot(slot)` helper as needed.
- Money stays a plain player/save field; not a container entry.

**Signals / wiring**
- `equipment.changed` and `worn.changed` → recompute stats, refresh slot visuals, notify `EquipmentRuntime`/hotbar, refresh equipment UI.
- `inventory.changed` → refresh inventory UI.
- `vault.changed` → refresh vault UI.
- `InventoryManager` no longer owns inventory/equipment state and is removed; consumers connect directly to the store signals.

---

### Consumers

**`EquipmentRuntime`** (`entities/shared_components/equipment_runtime/`)
- Reads `player.equipment`.
- On `equipment.changed`: rebuild bindings for occupied slots. For each item with `controller_script != null`, instantiate `item.controller_script.new()` as its `EquipmentController`; cooldown duration comes from `item.cooldown`; destroy controllers for removed/emptied slots.
- On activation: run the slot's controller (existing input/hotbar behavior).
- Melee controllers call `player.equipment.wear(item, 1)` on a successful hit; ranged controllers call it on firing. `slot` determines which use case applies (`melee` = hit, `ranged` = shot).

**`character_stats`**
- `recompute(modifiers: Array[StatModifier])` (replaces `recompute(inventory)`).
- Driven by `equipment.changed` / `worn.changed` via `player.get_active_modifiers()`.

**Visuals**
- Character has one anchor `Node2D` per slot name under `%SlotAnchors`: `melee`, `ranged`, `utility`, `head`, `neck` (positions authored in the player scene).
- When an item enters `equipment`/`worn`, if it has `display_scene`, instantiate it under the anchor named `item.slot`.
- When it leaves (unequip, break), free that instance.
- Items with `slot = &""` (storage-only) never get a character visual.

**HUD hotbar / equipment UI**
- Read `player.equipment`; display `item.icon`, `item.display_name`, cooldown from `item.cooldown`.
- Equipment selection writes to `player.equipment.add(item)` / `remove(item)`.
- Inventory/vault UI reads `player.inventory.entries` / `player.vault.entries` (lists of live `Item`s).

**`FloatingItemDrop`** (world pickups)
- Carries a live `Item` copy (spawned or previously owned), not just an id, so pickups preserve `count` and `durability`.
- Picking up calls `player.inventory.add(item)`; leftover stays in the drop.

**NPCs / enemies**
- No containers/slot sets. Hardcoded loadouts/attacks. Loot/vendor entries spawn fresh items from `ItemDB` for the player.

---

## 3. Relationship diagram

```
                         ItemDB (autoload)
                    items: id -> Item (TEMPLATES, read-only)
                              │
                              │ spawn(id) -> duplicate()
                              ▼
                    live Item copy { count, durability }
                              │
        ┌─────────────────────┼────────────────────────┐
        │                     │                        │
        ▼                     ▼                        ▼
 player.equipment        player.worn             player.inventory
   SlotSet                 SlotSet                 ItemContainer
 {melee:1, ranged:1,     {head:1, neck:1}        capacity = N
  utility:2}                                          │
        │                     │                        │
        │                     │            player.vault ItemContainer
        │                     │            capacity = huge
        ▼                     ▼                        │
 ┌──────────────┐     ┌──────────────┐                ▼
 │EquipmentRuntime│    │ CharacterStats│          Inventory UI
 │ hotbar/input  │     │ visuals      │
 └──────┬───────┘     └──────────────┘
        │ on hit (melee) / on shot (ranged)
        ▼
  equipment.wear(item)  ──► durability -= 1 ──► <= 0: delete entry
                                                  │
                                                  └─► changed
                                                      ├─ stats recompute
                                                      ├─ visual freed
                                                      ├─ hotbar slot cleared
                                                      └─ controller torn down

Consumers listen directly to store signals:
  equipment.changed / worn.changed / inventory.changed / vault.changed

Slots: item.slot routes adds            Slot names map 1:1 to
  &"melee" -> equipment                  %SlotAnchors/<slot> on the character
  &"ranged" -> equipment
  &"utility" -> equipment (cap 2)
  &"head" -> worn
  &"neck" -> worn
  &"" -> storage only (backpack / vault)
```

---

## 4. Implementation tickets

Each ticket is one commit (or a small ordered series inside one branch) that leaves the project booting and playable. Order matters.

### T1 — Item data model + spawn (additive)
- Add to `Item`: `slot`, `max_stack`, `max_durability`, `durability`, `count`, `cooldown`; helpers `is_equippable`, `is_usable`, `is_stackable`, `has_durability`.
- Add `ItemDB.spawn(id)`.
- Keep `attach_socket`, `controller_script`, `display_scene`, `Equipment`, `EquipmentDB` untouched.
- **Done when:** project boots, no `.tres` changes required (defaults cover new fields), existing items behave as before.

### T2 — `ItemContainer` class (additive)
- Create `utilities/resources/inventory/item_container.gd` with the API above.
- Not referenced by existing code yet.
- **Done when:** script parses/loads; `add`/`remove` stacking and capacity work in isolation.

### T3 — `SlotSet` class (additive)
- Create `utilities/resources/inventory/slot_set.gd` with the API above (including `wear` and `changed`).
- Not referenced yet.
- **Done when:** script parses/loads; routing by `item.slot`, per-slot capacity, and stack merge/removal work in isolation.

### T4 — Fold `Equipment` into `Item`
- Copy `cooldown`, `controller_script`, `display_scene` from `knife_equipment.tres` / `rifle_equipment.tres` onto the corresponding `*_item.tres` (verify values match or update to intended).
- Update readers to resolve `ItemDB.get_item(id)` and read `item.controller_script`, `item.cooldown`, `item.display_scene`:
  - `entities/shared_components/equipment_runtime/equipment_runtime.gd`
  - `ui/menus/hud/hot_bar_slot.gd`
  - `ui/menus/inventory/equipment_slot_button.gd`
  - `ui/menus/inventory/available_equipment_button.gd`
- Delete `Equipment` class, `EquipmentDB` autoload registration/script, `equipment_db.gd`, and `*_equipment.tres`.
- **Done when:** hotbar, equipment UI, and equipment runtime work using `Item` data only.

### T5 — Player `equipment` and `worn` SlotSets
- Add `equipment := SlotSet.new()` configured `{melee:1, ranged:1, utility:2}` and `worn := SlotSet.new()` configured `{head:1, neck:1}` to the player script.
- Assign initial `slot` values on existing item `.tres` files: `knife → melee`, `rifle → ranged`, `grenade → utility`, `scarf → neck`; everything else stays `&""` for now. Assign `max_durability` for knife/rifle as intended (weapons breakable).
- Replace `InventoryManager.equipment_slots: Array[String]` usage:
  - Equipment selection UI writes to `player.equipment` via `add`/`remove`.
  - `EquipmentRuntime` and HUD hotbar read `player.equipment` and connect to `equipment.changed`.
- Backpack (`Inventory` dictionary / `InventoryRuntime`) still works unchanged this ticket.
- **Done when:** equipping/unequipping weapons/grenades through the UI fills/empties `equipment` slots; hotbar and runtime use it; game boots.

### T6 — Backpack/vault as `ItemContainer`; remove `Inventory`/`InventoryManager`
- Add `inventory := ItemContainer.new()` (capacity N) and `vault := ItemContainer.new()` (huge capacity) to player/stash; add `get_active_modifiers()` helper.
- Rewrite `InventoryRuntime` / inventory acquisition to `player.inventory.add(spawned_item)`; remove the run/vault inventory split and `InventoryManager` state/signals; move money to player.
- Update inventory and vault UI to read `player.inventory.entries` / `player.vault.entries` and connect to their `changed` signals.
- Update `FloatingItemDrop` to hold a live `Item` copy and pass it to `inventory.add`.
- Remove old `Inventory` dictionary class (or reduce it to a thin alias used nowhere).
- **Done when:** picking up, displaying, removing, and storing items in backpack/vault works through `ItemContainer`; old inventory code is gone.

### T7 — Slot visuals and removal of `attach_socket`
- Add `%SlotAnchors` with children named `melee`, `ranged`, `utility`, `head`, `neck` to the player scene; position them as desired.
- Implement visual add/remove driven by `equipment.changed` / `worn.changed`: instance `item.display_scene` under the matching anchor; free it when the item leaves; no visual for slot-less items.
- Remove `attach_socket` from `Item` and all `.tres` files; remove the old socket-based visual setup from `InventoryRuntime`.
- **Done when:** equipping/unequipping shows/removes visuals at the right anchor; picking up a material in the backpack no longer pins a visual to the character.

### T8 — Stats from equipped + worn only
- Replace `character_stats.recompute(inventory)` with `recompute(modifiers)`.
- Wire `player.equipment.changed` / `player.worn.changed` → `get_active_modifiers()` → `recompute`.
- **Done when:** only items in `equipment`/`worn` affect stats; backpack/vault items never do.

### T9 — Durability wear and breaking
- `EquipmentRuntime` passes the live equipped `Item` to its controller.
- On melee hit → `player.equipment.wear(item, 1)`; on ranged shot → `player.equipment.wear(item, 1)`.
- On break (`durability <= 0`), `SlotSet.wear` deletes the entry and emits `changed`; consumers already react (stats recompute, visual freed, hotbar cleared, controller torn down).
- Items without durability (`max_durability == 0`) ignore wear.
- **Done when:** repeated hits/shots reduce the weapon's durability; when it reaches 0 the weapon disappears from its slot, character visual, hotbar, and stats; other slots unaffected.

### T10 — Cleanup pass
- Delete remaining dead code/signals from `InventoryManager`, old socket constants, and unused `.tres` references.
- Ensure no id string is used as persisted/runtime item state anywhere; all stored items are live copies.
- **Done when:** grep for `EquipmentDB`, `attach_socket`, `run_inventory`, `equipment_slots` returns nothing; project boots and all above behaviors hold.
