# Inventory & Equipment — Class Outline

Scope: the `Inventory` data model and the player's equipment, as discussed. Crafting, vendors' stock logic, loot tables, UI layout and save-file format are out of scope.

---

## 1. Classes involved

### 1.1 `Item extends Resource` — pure data

One item type. Stacking, slot eligibility, use behaviour and cooldown are all properties of the type, so no subclasses and no branching on "what kind of item is this".

**Properties (existing)**

| Property | Type | Purpose |
|---|---|---|
| `id` | `String` | key in `ItemDB` and in every inventory |
| `display_name` | `String` | UI |
| `description` | `String` | UI |
| `icon` | `Texture2D` | inventory grid |
| `in_game_sprite` | `Texture2D` | dropped/pickup visual |
| `rarity` | `Rarity` | sorting, UI |
| `stat_modifiers` | `Array[StatModifier]` | applied when equipped, never when carried |
| `display_scene` | `PackedScene` | held/worn visual |
| `attach_socket` | `String` | `Character.get_socket()` key |

**Properties (new)**

| Property | Type | Default | Purpose |
|---|---|---|---|
| `stack_size` | `int` | `1` | max count per stack; `1` = never stacks |
| `equip_slot` | `StringName` | `&""` | the single slot tag this item fits; `&""` = not equippable |
| `usable` | `bool` | `false` | can be used at all |
| `consumes` | `bool` | `true` | using it decrements the stack |
| `hotbar_only` | `bool` | `false` | requires active input, so the menu cannot trigger it |
| `cooldown` | `float` | `0.0` | seconds between uses, enforced in all containers |
| `effect_script` | `Script` | `null` | the behaviour, when `usable` |
| `last_used_msec` | `int` | `0` | runtime only, not exported |

**Functions**

```gdscript
func can_equip_in(slot_tag: StringName) -> bool      # equip_slot == slot_tag
func can_use_from(source: StringName) -> bool        # usable and not hotbar_only when source is menu
func is_on_cooldown() -> bool                        # Time.get_ticks_msec() - last_used_msec < cooldown
func mark_used() -> void                             # last_used_msec = now
func accepts_stack(count: int) -> bool               # count <= stack_size
```

`ItemDB` stays as-is: `get_item(id) -> Item`, resources loaded once and shared, so `last_used_msec` is shared per item type — one timer per item for every stack and every owner.

### 1.2 `Inventory extends Resource` — any container

Used unchanged for the pocket, the backpack, chests, vendors and NPCs. Holds one stack per item type (no duplicate stacks of the same item), so the existing `Dictionary[String, int]` shape is kept and current call sites keep working.

**Properties**

| Property | Type | Purpose |
|---|---|---|
| `money` | `int` | separate from items; vendor transactions |
| `capacity` | `int` | max number of distinct item types |
| `items` | `Dictionary[String, int]` | item id -> count |

**Functions**

```gdscript
func can_accept(item_id: String, count: int) -> bool      # new type needs a free slot, or a stack with room
func add_item(item_id: String, count: int = 1) -> int     # returns the leftover that did not fit
func remove_item(item_id: String, count: int = 1) -> bool
func get_count(item_id: String) -> int
func is_full() -> bool
func transfer_to(target: Inventory, item_id: String, count: int = 1) -> bool
func sorted_ids() -> Array[String]                        # display order, does not mutate storage
func to_save_dict() -> Dictionary                         # {money, items, capacity}
func from_save_dict(data: Dictionary) -> void
```

No signals, no scene access, no `InventoryManager` coupling: a chest can own one, a vendor can own one, and the player owns two (pocket, backpack).

### 1.3 `EquipmentRuntime extends Node` — player only (existing class, extended)

The player's equipped slots: four hotbar slots and any number of worn slots. Equipping **moves** the item out of the inventory, so exactly one container owns a stack at a time.

**Constants**

```gdscript
const ACTIONS: Array[StringName] = [&"primary", &"secondary", &"tertiary", &"utility"]
const SLOT_TAGS: Array[StringName] = [&"melee", &"ranged", &"quick", &"quick"]
```

**Properties**

| Property | Type | Purpose |
|---|---|---|
| `hotbar` | `Array[String]` | `["", "", "", ""]`, index = slot, value = item id |
| `worn` | `Dictionary[StringName, String]` | `"neck"` / `"armor"` / ... -> item id |
| `counts` | `Dictionary[String, int]` | item id -> count, only for stackable equipped items |
| `slots` | `Array[EquipmentController]` | existing per-slot input/visual controllers |
| `character` | `GunBeast` | existing |

**Functions**

```gdscript
func can_place(slot_index: int, item: Item) -> bool      # SLOT_TAGS[slot_index] == item.equip_slot
func equip(slot_index: int, item_id: String, count: int = 1) -> bool
func unequip(slot_index: int) -> bool                    # clears hotbar + counts, frees controller
func equip_worn(tag: StringName, item_id: String) -> bool
func unequip_worn(tag: StringName) -> bool
func get_item(slot_index: int) -> Item
func get_count(slot_index: int) -> int
func use_slot(slot_index: int) -> bool                   # instant items (potion, grenade)
func commit_use(slot_index: int, item: Item) -> void     # cooldown, decrement, clear at zero
func _clear_slot(slot_index: int) -> void
```

`can_place` is the single validation rule. Slot 1 accepts only `equip_slot == &"melee"`, slot 2 only `&"ranged"`, slots 3 and 4 only `&"quick"`. Worn slots accept whatever tag they are named (`&"neck"`, `&"armor"`).

### 1.4 Effect scripts — duck-typed, no base class

One script per *kind* of use, shared by every item that behaves that way. Referenced from `Item.effect_script` and instantiated lazily, the same way the project already handles `controller_script`.

```gdscript
# instant use: potion, grenade
func apply(user: Character, item: Item) -> bool

# active use: weapons and other held items, all optional
func on_press(user: Character, item: Item) -> bool
func on_hold(user: Character, item: Item, delta: float) -> void
func on_release(user: Character, item: Item) -> bool      # returning true == this counts as a use
```

Returning `false` means "nothing happened": no cooldown, no consumption, slot untouched.

### 1.5 Existing classes touched

| Class | Change |
|---|---|
| `EquipmentController` | Keeps visuals and input forwarding; cooldown state (`cooldown_remaining`, `tick_cooldown`, `is_ready`, `start_cooldown`) is removed — cooldown now lives on `Item` |
| `InventoryRuntime` | `add_item` no longer triggers `character_stats.recompute(inventory)` |
| `CharacterStats` | `recompute(equipment: EquipmentRuntime)` reads equipped stacks only; `stat_modifiers` of carried items do nothing; debug `print`s removed |
| `InventoryManager` | `equipment_slots: Array[String]` removed in favour of `EquipmentRuntime`; signals kept (`item_stack_changed`, `money_changed`, `equipment_changed`) |
| `Equipment` (Resource) | Absorbed into `Item`; `EquipmentDB` deleted, `EquipmentController` gets its data from the `Item` |
| `VaultMenu`, `InventoryPanel`, `HotBar` | Read from `Inventory` / `EquipmentRuntime` new fields; the menu renders pocket + backpack + equipment together so equipped stacks remain visible and usable |

---

## 2. Item archetypes as data

| | `stack_size` | `equip_slot` | `usable` | `consumes` | `hotbar_only` | `cooldown` |
|---|---|---|---|---|---|---|
| melee weapon | 1 | `melee` | true | false | true | swing rate |
| ranged weapon | 1 | `ranged` | true | false | true | fire rate |
| quick-use weapon (grenade) | 5 | `quick` | true | true | true | throw rate |
| one-time use (potion) | 10 | `quick` | true | true | false | e.g. 2.0 |
| resource / material | 999 | *(empty)* | false | — | — | — |
| worn gear (scarf, armor) | 1 | `neck` / `armor` | false | — | — | — |

Nothing in the code asks "is this a weapon". The four behaviours come from these fields.

---

## 3. Walkthroughs

### 3.1 Melee weapon — `knife`

**Data** (`knife_item.tres`)

```
id = "knife"        stack_size = 1        equip_slot = "melee"
usable = true       consumes = false      hotbar_only = true
cooldown = 0.45     effect_script = knife_swing.gd
stat_modifiers = [] (or damage_scale)
```

**Equipping**

1. Player picks the knife up: `pocket.add_item("knife", 1)`.
2. Menu (or auto-equip) calls `equipment.equip(0, "knife")`.
3. `equip()` validates `can_place(0, knife)` -> `SLOT_TAGS[0] == &"melee"` and `knife.equip_slot == &"melee"` -> true.
4. Because `stack_size == 1`, `counts` is untouched; `hotbar[0] = "knife"`.
5. `pocket.remove_item("knife", 1)` — the stack now lives only in the equipment slot.
6. A `KnifeController` (an `EquipmentController`) is created for slot 0: attaches `item.display_scene` to `item.attach_socket`, forwards the `primary` action to the effect script.

**Using** — one-phase, `primary` pressed:

1. Controller: `if not item.can_use_from(&"hotbar"): return` -> `usable` and `hotbar_only` are fine.
2. Controller: `if item.is_on_cooldown(): return` -> false on first press.
3. Controller: `effect.on_press(character, item)` -> starts the swing animation, enables the hitbox.
4. `equipment.commit_use(0, item)` -> `item.mark_used()`; `consumes == false` so no count change.
5. Pressing again within 0.45 s fails at step 2, whether the press came from the hotbar or anywhere else.

**Menu** shows the knife with `Drop` only: `usable` is true but `can_use_from(&"inventory")` is false because of `hotbar_only`, so no `Use` verb is offered.

### 3.2 Ranged weapon — `rifle`

**Data** (`rifle_item.tres`)

```
id = "rifle"        stack_size = 1        equip_slot = "ranged"
usable = true       consumes = false      hotbar_only = true
cooldown = 0.8      effect_script = rifle_fire.gd
stat_modifiers = [] (damage_scale)
```

**Equipping** — identical to the knife with slot 1: `can_place(1, rifle)` -> `SLOT_TAGS[1] == &"ranged"`, `hotbar[1] = "rifle"`, `counts` untouched, controller created for the `secondary` action.

**Using** — two-phase, because aiming is an input:

*Press (`secondary` down)*

1. `if not item.can_use_from(&"hotbar"): return`
2. `if item.is_on_cooldown(): return` -> aiming is refused while the weapon is cooling down.
3. `effect.on_press(character, item)` -> the existing `RifleController` behaviour: `state_machine.transition_to("Aim")`, `equipment_runtime.show_visual_for(self)`, laser sight on.
4. No commit: release may still be cancelled.

*Hold* — `effect.on_hold(character, item, delta)` runs per frame (charge, sway).

*Release*

1. `effect.on_release(character, item)` -> fires, hides the laser sight, resets the camera. Returns `true`.
2. `equipment.commit_use(1, item)` -> `item.mark_used()`; `consumes == false`.
3. Releasing again inside 0.8 s is refused at `is_on_cooldown()`, so the fire rate is enforced in one place rather than per controller.

If the state machine refuses the transition (e.g. mid-climb), `on_release` returns `false` and no cooldown is consumed.

### 3.3 Quick-use weapon — `grenade`

Not a melee or ranged weapon: `equip_slot = "quick"`, so it fits slots 3 and 4 only, it stacks, and it needs aiming, so it is `hotbar_only`.

**Data** (`grenade_item.tres`)

```
id = "grenade"      stack_size = 5        equip_slot = "quick"
usable = true       consumes = true       hotbar_only = true
cooldown = 1.5      effect_script = throw_grenade.gd
```

**Equipping**

1. `pocket.add_item("grenade", 5)` -> `items = { "grenade": 5 }` (one stack, type count 5).
2. `equipment.equip(2, "grenade", 5)` -> `can_place(2, grenade)` -> `"quick" == "quick"` -> true.
3. `hotbar[2] = "grenade"`, `counts["grenade"] = 5`, `pocket.remove_item("grenade", 5)`.
4. Controller created for the `tertiary` action.

**Using** — one-phase, `tertiary` pressed:

1. `item.can_use_from(&"hotbar")` -> true.
2. `item.is_on_cooldown()` -> false.
3. `effect.apply(character, grenade)` -> spawns the projectile along the aim direction, returns `true`.
4. `commit_use(2, item)`:
   - `item.mark_used()`
   - `counts["grenade"] -= 1` -> 4
   - count is still above zero, so the slot stays and the controller remains.
5. Fifth throw: `counts["grenade"]` reaches 0 -> `_clear_slot(2)` sets `hotbar[2] = ""`, erases `counts["grenade"]`, frees the controller. The HUD slot empties itself; the player must drag another stack from the bag.

**Menu** shows the equipped stack (the menu renders equipment alongside pocket and backpack) with `Drop` and `Unequip` only — no `Use`, because `hotbar_only` is true and a throw needs a direction.

### 3.4 One-time use item — health potion

The only archetype triggerable from both containers, because it is instant and needs no aim.

**Data** (`health_potion_item.tres`)

```
id = "health_potion"   stack_size = 10      equip_slot = "quick"
usable = true          consumes = true      hotbar_only = false
cooldown = 2.0         effect_script = heal.gd     (heal_amount = 25)
```

`heal.gd` is `apply(user, item)` -> `user.health.heal(25)` -> `true`.

**Path A — from the hotbar**

1. `equipment.equip(3, "health_potion", 3)` -> `hotbar[3] = "health_potion"`, `counts["health_potion"] = 3`.
2. Player presses `utility` -> `equipment.use_slot(3)`:
   - `item.can_use_from(&"hotbar")` -> true
   - `item.is_on_cooldown()` -> false
   - `effect.apply(character, item)` -> health goes up
   - `commit_use(3, item)` -> `item.mark_used()`, count 3 -> 2
3. Pressing again immediately fails `is_on_cooldown()` until 2 s pass.

**Path B — from the bag (menu)**

The potion may also sit unequipped: `pocket.add_item("health_potion", 3)`. The menu offers `Use` because `can_use_from(&"inventory")` is true for `hotbar_only == false`.

1. Menu calls the same sequence against the inventory:
   - `if not item.can_use_from(&"inventory"): return`
   - `if item.is_on_cooldown(): return`
   - `effect.apply(character, item)`
   - `inventory.remove_item("health_potion", 1)`, `item.mark_used()`
2. The count decrements, the stack disappears at zero, the grid refreshes.

**Shared cooldown, which is the point of putting it on the `Item`:** `last_used_msec` belongs to the item type, so drinking from the bag puts the hotbar stack on cooldown and vice versa. A player cannot dodge the timer by moving the potion between the bag and a slot, and two potion stacks (one carried, one equipped) cannot be chained.

**Equipping more than one stack**: `counts["health_potion"]` tracks only the equipped portion; `pocket.items["health_potion"]` tracks the carried portion. Both stacks exist, both are usable, but the cooldown is shared.

---

## 4. Consequences worth knowing

- One stack per item type per container. Two separate stacks of the same item are not supported, by decision; the type count is the stack.
- `capacity` counts distinct item types, so a full pocket refuses a new type but accepts more of an existing one (up to `stack_size`).
- Sorting is a view operation (`sorted_ids()`), not a storage reorder, so nothing needs to be re-saved when the player changes the sort.
- Equipped items are not in the inventory. The menu must render equipment as well or equipped stacks become invisible; `vault_menu.tscn` already has the grid for it.
- Cooldowns live on the shared `Item` resource. Fine for one player; if NPCs ever share a potion resource, move `last_used_msec` behind a per-owner lookup.
- `Item.last_used_msec` is runtime state: exclude it from saves, or it will persist a stale timer.

## 5. Out of scope

Crafting consumption, vendor stock/restock and pricing, loot tables, quest items, ammo/reload on the rifle (`consumes = false` today), per-instance item state (durability, affixes), multiple currencies, save-file structure, and inventory UI layout.
