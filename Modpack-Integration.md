# Modpack Integration

> 2.0.0 makes the entire bow & arrow material system **data-driven**.
> Modpack makers can add new bow limbs, risers, strings, arrow heads,
> shafts, and fletchings, with their own stats *and* behaviors,
> purely in JSON. No companion mod required.

The canonical reference is
[**MODPACK_INTEGRATION.md**](https://github.com/FROSTYTRIX/fletchers-trestle-NeoForge/blob/main/MODPACK_INTEGRATION.md)
in the mod's source repo. This wiki page is a navigable summary.

---

## At a glance

A "material" is one of six things. Each lives in its own datapack
registry:

| Slot | Datapack folder |
|------|-----------------|
| Bow limb | `data/<pack>/fletcherstrestle/bow_limb/<id>.json` |
| Bow riser | `data/<pack>/fletcherstrestle/bow_riser/<id>.json` |
| Bow string | `data/<pack>/fletcherstrestle/bow_string/<id>.json` |
| Arrow head | `data/<pack>/fletcherstrestle/arrow_head/<id>.json` |
| Arrow shaft | `data/<pack>/fletcherstrestle/arrow_shaft/<id>.json` |
| Arrow fletching | `data/<pack>/fletcherstrestle/arrow_fletching/<id>.json` |

Each JSON has the same shape:

```json
{
  "ingredient": { "tag": "c:ingots/steel" },
  "stats": { "damage_multiplier": 1.5 },
  "texture": "mypack:item/modular_bow/limbs/steel",
  "effects": [
    { "type": "fletcherstrestle:apply_effect",
      "effect": "minecraft:wither",
      "duration": 80,
      "amplifier": 1 }
  ]
}
```

- **`ingredient`**: full vanilla `Ingredient` codec (item, tag, or list).
- **`stats`**: typed per part. Schemas in MODPACK_INTEGRATION.md.
- **`texture`**: optional override; falls back to a conventional path
  in the material's own namespace.
- **`effects`**: optional list of declarative behaviors.
- **Stat flags worth knowing**: limbs take `agility` and `photosynthetic`
  (default true; false for Nether woods), risers take `metal`, strings take
  `requires_metal_riser` and `overdraw_shake` (the flax wobble).
- **`release_sound`** *(strings only)*: the sound id the bow plays when this string looses an arrow. A plain id, so it can name a sound defined only in your resource pack's `sounds.json`; no registration needed.

### Mobs with modular weapons
The data map `data/<pack>/data_maps/entity_type/mob_armory.json` lists the mobs that carry modular weapons. Every listed mob that spawns holding a vanilla bow or crossbow gets the modular one: both limbs from the first `common` wood, with `riser` and `string`. Some are then **modified** so at least one limb is a *signature* wood:

```json
{ "values": {
    "minecraft:skeleton": { "common": ["oak"], "native_woods": true,
                            "fallback": ["spruce", "birch", "jungle", "acacia", "dark_oak", "cherry"],
                            "composite_chance": 0.25 },
    "minecraft:bogged":   { "common": ["oak"], "woods": ["mangrove"], "composite_chance": 0.5 }
} }
```

* `min_chance` / `max_chance` (defaults 0.33 / 0.66): chance the weapon is modified, sliding with local difficulty.
* `common` (default `["oak"]`): the base wood. In a modified weapon, common woods only ever pair with a signature wood in a composite.
* `woods`: signature woods the mob always has.
* `native_woods`: also count the spawn biome's woods as signature, from the second data map below.
* `fallback`: signature woods for when the above give none (oak-only or treeless biomes).
* `composite_chance`: chance a modified weapon laminates two woods. Ignored while the server's `composite_bows` is off.
* `risers` / `strings`: weighted tables, e.g. `{ "wood": 4, "copper": 1, "iron": 1 }` (the defaults) and `{ "spider": 3, "flax": 2, "high_tension": 1 }`. The riser rolls first; a string that needs a metal riser is only rolled on one.
* `min_tuning` / `max_tuning` (defaults 0.4 / 0.8).

The mob's enchantments carry over. Avoid gravity-free limbs for mobs: their aim leads for gravity. Brain-driven mobs (piglins) can't use modular crossbows.

The biome side lives in `data/<pack>/data_maps/worldgen/biome/native_woods.json`. Keys are biome ids or `#tags`; match each biome once:

```json
{ "values": {
    "#minecraft:is_taiga": { "woods": ["spruce"] },
    "mypack:redwood_grove": { "woods": ["mypack:redwood"] }
} }
```

Oak isn't listed per biome since it grows nearly everywhere; mobs that want it name it in their own `limbs`. The mob must spawn holding a vanilla bow or crossbow; its enchantments carry over. Avoid gravity-free limbs for mobs: their aim leads for gravity. Brain-driven mobs (piglins) can't use modular crossbows.

### Loot function: `fletcherstrestle:random_assembly`
Turns a bare `fletcherstrestle:modular_bow` or `modular_crossbow` in any loot table into a finished weapon with random parts (metal-riser rule respected):

```json
{ "function": "fletcherstrestle:random_assembly", "min_tuning": 0.6, "max_tuning": 0.95, "limbs": ["pale_oak"] }
```

### Loot modifiers: `fletcherstrestle:add_item`
The flax, flax seeds and Mechanical Triggers the mod adds to vanilla loot are loot modifiers in `data/fletcherstrestle/loot_modifiers/`:

```json
{ "type": "fletcherstrestle:add_item",
  "conditions": [
    { "condition": "neoforge:loot_table_id", "loot_table_id": "minecraft:chests/village/village_fletcher" },
    { "condition": "minecraft:random_chance", "chance": 0.72 } ],
  "item": "fletcherstrestle:flax_string", "min_count": 2, "max_count": 5 }
```

`min_count` and `max_count` are optional (1 by default). A `random_chance` is the chance the item turns up. Before 2.10.1, NeoForge rolled it twice (a chance of 0.7 gave 49%); the built-in chances were changed in 2.10.1 to match what NeoForge players got, apart from grass (0.03) and the pillager outpost's trigger (0.5).

### Random parts: `#fletcherstrestle:never_random`
The Fletcher's trades (arrows, bows, crossbows) and `random_assembly` pick from every registered material, so your materials turn up there on their own. A part tagged `#fletcherstrestle:never_random` is left out. The tag exists on all six material registries, and the mod puts the black hole head in it (it's made from a barrier, so it stays in creative). To keep one of your own parts out, add it at `data/fletcherstrestle/tags/fletcherstrestle/arrow_head/never_random.json` (or `bow_limb`, `arrow_fletching`, ...):

```json
{ "values": ["mypack:wish_tip"] }
```

Lists you write yourself are used as written: the `limbs` of `random_assembly` and the `mob_armory` data map ignore the tag. A tag that covers a whole registry is ignored too, so a roll always finds a part.

### Recipes that take modular arrows
A `fletcherstrestle:dipping` recipe whose result is a modular arrow fills the arrow's head, which needs the `splash_potion` effect, and keeps its parts. With any other result the parts are lost, so only the **basic arrow** (flint head, oak shaft, plain feather) goes in. A recipe that gives modular or tipped arrows also needs a potion in the vat, not plain water.

`fletcherstrestle:basic_arrow_crafting` is a `minecraft:crafting_shaped` recipe under another type, where a modular arrow has to be the basic one. The mod's `fletcherstrestle:spectral_arrow` is one. JEI shows these recipes, the recipe book doesn't.

### Effect descriptions (Java)
`MaterialEffect` has an optional `describe()` returning a short trait name. The guidebook's material tables are generated from the registries and list whatever traits your effects describe; effects that return nothing simply don't appear.

---

## The effect vocabulary

25 built-in effect types cover everything the built-in materials do:

**On-hit damage modifiers** (run BEFORE damage applies, on
head/shaft/fletching defs):

- `damage_multiplier`: flat scale
- `damage_multiplier_if_target_below_health`: executioner (crimson shaft)
- `damage_multiplier_on_backstab`: pale_oak shaft
- `damage_multiplier_by_distance`: weighted_blunt head
- `damage_multiplier_if_target_armored`: bodkin_point head
- `pierce_level`: dark_oak shaft

**On-hit side effects** (after damage, on head/shaft/fletching):

- `apply_effect`: broadhead bleed, mangrove slowness
- `heal_shooter`: cherry shaft
- `pull_target_to_shooter`: barbed_tip head
- `teleport_swap_with_target`: warped shaft
- `drop_self_on_hit`: bound fletching

**Tick-time** (every tick in flight, on head/shaft/fletching):

- `set_velocity_multiplier_at_tick`: acacia shaft mid-flight boost
- `subtle_homing`: serrated fletching magnetism

**Block-hit** (on head/shaft/fletching):

- `bounce_on_block`: jungle shaft ricochet

**Bow / crossbow release** (on limb/riser/string):

- `ignite_arrow`: crimson limb
- `set_arrow_no_gravity`: warped limb
- `set_arrow_flag`: spruce punch, copper conductive, pale oak untraceable (its arrows hurt as the damage type `fletcherstrestle:untraceable_arrow`: a vanilla arrow hit that's also in `#minecraft:no_anger`)
- `apply_effect_to_shooter`: acacia limb speed buff

**Arrow specials** (the arrow carries them out; on head/shaft/fletching):

- `black_hole`: collapses into a black hole on impact
- `splash_potion` (`radius`): can be filled in the Dipping Vat; splashes its potion on impact
- `resonance` (`delay`, `damage_factor`): delayed follow-up hit
- `phase_through_blocks` (`blocks`): slips through cover (vex fletching)
- `grapple` (`pull`, `max_ticks`, `max_distance`): reels the shooter in
- `deploy_rope` (`max_length`): lets a rope down from a ceiling

**Scripted escape hatch** (any def):

- `scripted_callback`: invokes a Java-side handler registered by id;
  KubeJS scripts or companion mods register the handler.

The full parameter list for each is in
[MODPACK_INTEGRATION.md → Effects reference](https://github.com/FROSTYTRIX/fletchers-trestle-NeoForge/blob/main/MODPACK_INTEGRATION.md#effects-reference).

---

## End-to-end example: a Steel Spike arrow head

`data/mypack/fletcherstrestle/arrow_head/steel_spike.json`:

```json
{
  "ingredient": { "tag": "c:ingots/steel" },
  "stats": { "damage_multiplier": 1.5 },
  "effects": [
    { "type": "fletcherstrestle:damage_multiplier_if_target_armored",
      "multiplier": 1.25 },
    { "type": "fletcherstrestle:apply_effect",
      "effect": "minecraft:wither",
      "duration": 80,
      "amplifier": 1 }
  ]
}
```

Pair it with a PNG at
`assets/mypack/textures/entity/projectiles/head/steel_spike.png`
and a lang entry `"material.mypack.steel_spike": "Steel Spike"`.

Done. Steel ingots are now a valid head in the fletching menu, the
arrow has 1.5× damage, +25% to armored targets, applies Wither II for
4 seconds on hit.

---

## KubeJS scripts

Use the `scripted_callback` effect type to hook custom behavior from
a KubeJS startup script:

```js
const Callbacks = Java.loadClass(
    'net.frostytrix.fletcherstrestle.material.ScriptedEffectCallbacks');
const RL = Java.loadClass('net.minecraft.resources.ResourceLocation');

Callbacks.register(RL.parse('mypack:wither_on_hit'), {
    onArrowHit: (arrow, hit) => {
        const target = hit.getEntity();
        if (target) target.addEffect(/* … */);
    }
});
```

Then reference `"id": "mypack:wither_on_hit"` in any material's
effect list.

The handler object can override any of the seven lifecycle hooks
(`onArrowSpawn`, `onArrowTick`, `onPreArrowHit`, `onArrowHit`,
`onArrowHitBlock`, `onBowRelease`, `onProjectileFired`).

---

## Java companion mods (extending the vocabulary)

If your behavior won't fit the existing vocabulary even with
`scripted_callback`, you can register a brand-new `MaterialEffectType`
in a small companion mod:

```java
public static final DeferredRegister<MaterialEffectType<?>> EFFECT_TYPES =
    DeferredRegister.create(
        net.frostytrix.fletcherstrestle.material.ModMaterialEffectTypes.REGISTRY_KEY,
        "mypack");
```

Your custom effect class implements `MaterialEffect`, overrides
whichever lifecycle hooks it needs, and exposes a `MapCodec` for JSON
parsing. Pack JSONs then reference `"type": "mypack:my_effect"`.

`replacesArrowHit` and `replacesArrowHitBlock` let an effect take an
impact over entirely: return `true` and the arrow skips everything else
for that hit, so finish the arrow off yourself.

---

## What's still hardcoded

No material id is special-cased any more. Left in code: the crossbow
stock texture (`item/mechanical_trigger`), the villager trade tiers and
prices, and the rope block that `deploy_rope` uses.

---

## Beyond materials

| What | Where |
|------|-------|
| Garland feathers and their colours | item data map `data/<ns>/data_maps/item/garland_feather.json`, e.g. `{"values": {"mypack:peacock_feather": {"colour": "#1F7A8C"}}}` |
| Garland strings | item tag `fletcherstrestle:garland_strings` |
| Bolt Warden body blocks | block tags `fletcherstrestle:garrison_golem_body` (the T) and `fletcherstrestle:garrison_golem_core` (the middle: a gold block, and `c:storage_blocks/brass`) |
| Warden drops | loot table `fletcherstrestle:entities/garrison_golem` (one or two gold ingots), plus two of the logs it was built from |
| Statue drop | block loot table `fletcherstrestle:blocks/warden_statue` (copies the warden, its name, its orders and its pose onto the item) |
| Warden and statue repairs | item tag `minecraft:planks` |
| Springs, winding and which players a warden shoots | server config `[garrison]`: `run_down`, `spring_minutes`, `spring_bolts`, `winding_minigame`, `retaliate`, `teammates_are_owners`, `on_sight_orders` |
| Garrison Orders | item `fletcherstrestle:garrison_orders`; the orders are the data component `fletcherstrestle:orders` (`players`: a list of `name`, optional `id` UUID and `foe`; `others_on_sight`), on the sheet and on a statue item |
| Warden looks | by log name for the eleven vanilla woods, else the closest map colour; textures in `textures/entity/garrison_golem/` (`nutcracker.png` is drawn over the wood from 24 to 26 December: its clear pixels, the head among them, show the wood) |
| Emplacement targets | entity type tags `fletcherstrestle:garrison_targets` / `garrison_ignores` |
| Emplacement range and cone, warden radius | server config `[garrison]` (range is measured across the ground) |
| Structure biomes | tags `fletcherstrestle:has_structure/fletchers_camp` and `has_structure/ranger_watchtower` |
| Structure rarity | structure sets `fletcherstrestle:fletchers_camp` and `ranger_watchtower` |
| Structure loot | loot tables `fletcherstrestle:chests/fletchers_camp` and `chests/ranger_watchtower` |
| Watchtower weathering | processor list `fletcherstrestle:ranger_watchtower` |
| Village ranges | template pools `fletcherstrestle:additions/minecraft/village/<style>/terminators` (and `zombie/terminators` for desert and savanna), weight 1 against vanilla's four street caps: override with other weights, or with an empty `elements` list to stop them (the desert pools also carry a second copy of desert's two caps) |
| Sounds | every sound event is in `assets/fletcherstrestle/sounds.json`: replace or retune any of them from a resource pack |

### Bolt Warden statues in structures
A warden statue is the block `fletcherstrestle:warden_statue` (two blocks tall, `half=lower|upper`, `facing`, `pose` = `attention`, `salute`, `at_ease`, `on_guard` or `run_down`). Its warden lives in the lower half's block entity: `Wood`, `Logs`, `Health` (out of 40), `Owner`, `OwnerName`, `CustomName`, and `Orders` (as the `fletcherstrestle:orders` component). Leave `Owner` out and the statue belongs to the first player who winds it up, as the Ranger's Watchtower does. The item carries the same data as the component `fletcherstrestle:warden`, its orders as `fletcherstrestle:orders`, and the pose as `minecraft:block_state`.

### Level ground: `fletcherstrestle:level_jigsaw`
The Ranger's Watchtower uses this structure type: every field of
`minecraft:jigsaw`, plus `footprint_radius` (default 5) and
`max_height_difference` (default 3). It checks the ground on a 3x3 grid that
many blocks either side of the structure's middle and skips the spot if the
ground rises or falls by more than `max_height_difference`, or if any of it is
under water, so a building never ends up half-buried on a hillside. It works
for any single-building jigsaw structure.

### Adding to other pools: `fletcherstrestle:additions/...`
When the server starts, every template pool named
`fletcherstrestle:additions/<namespace>/<path>` has its elements appended, with
their weights, to the pool `<namespace>:<path>`. That's how the archery range
joins the vanilla village street caps without replacing them, and a datapack
can do the same to put it into another mod's villages, e.g.
`data/fletcherstrestle/worldgen/template_pool/additions/somemod/village/terminators.json`.
Mind the size: a village house must fit inside the bounding box of the street
piece it hangs off (at most 17 blocks deep), while a street's own connectors
point out of its box, so a big building belongs at a street's end.

---

## On Fabric

The Fabric jar reads the same datapacks: materials, attachments, data maps,
tags, recipes, loot tables, structures, pools and sounds all work the same way.
Three things differ:

* **Loot modifiers** (`data/<ns>/loot_modifiers`: flax and seeds in chests and
  grass, coloured parrot feathers, Trial Chamber loot) become extra pools on
  their loot tables, read from the mod's own files. Overriding those files in
  a datapack changes nothing on Fabric: edit the loot tables themselves.
* **Biome modifiers**: deer and pheasant spawns and eagle nests are added in
  code. The biome tags `#fletcherstrestle:has_spawn/deer`, `has_spawn/pheasant`
  and `has_eagle` still decide where.
* **Resource conditions**: files gated with `neoforge:conditions` get a matching
  `fabric:load_conditions` in the Fabric jar. In your own files, write both if
  the pack runs on both loaders.

Worn quivers use Trinkets (`#trinkets:chest/back`) instead of Curios.

## Sanity checklist

Adding a material to your pack:

1. JSON at `data/<pack>/fletcherstrestle/<part>/<id>.json` ✓
2. Texture at `assets/<pack>/textures/entity/projectiles/<part>/<id>.png` ✓
3. Translation key `material.<pack>.<id>` in your lang file ✓
4. Ingredient (single item / item list / tag) ✓
5. Nothing else: the Fletching Table accepts any item your `ingredient`
   matches ✓

Full reference in
[MODPACK_INTEGRATION.md](https://github.com/FROSTYTRIX/fletchers-trestle-NeoForge/blob/main/MODPACK_INTEGRATION.md).
