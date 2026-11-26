# Structures

> Hand-built structures that generate in the world, giving the mod a footprint beyond the crafting bench.

## Fletcher's Camp
A small, abandoned woodworking camp: a fletcher's outdoor workshop left to the wilds. It features the mod's workstations in situ and a supply chest, making it a handy early-game find.

### Where it generates
Fletcher's Camp appears on the surface of these biomes:

* Forests (`#minecraft:is_forest`)
* Taigas (`#minecraft:is_taiga`)
* Plains & Sunflower Plains
* Meadows

It uses random spread placement with **spacing 28 / separation 9**, so it's roughly as common as a village: common enough to stumble across, spread out enough to feel like a find.

### What's inside
The camp's chest rolls from a loot table tuned for a fletcher just getting started:

* **Flax** and **Flax String**
* **Rough Oak Limb** and a **Wood Riser**
* A **Drawknife**
* A **Fletcher's Guide**
* Vanilla **Arrows**, **Sticks**, and **Bread**

### Finding & testing
```
/locate structure fletcherstrestle:fletchers_camp   # find the nearest one
/place structure fletcherstrestle:fletchers_camp    # drop one at your feet (creative/op)
```

### Technical details
* **Structure:** `fletcherstrestle:fletchers_camp`
* **Loot table:** `fletcherstrestle:chests/fletchers_camp`
* **Biome tag:** `#fletcherstrestle:has_structure/fletchers_camp`

Modpack makers can tune the rarity (the structure set's `spacing`/`separation`), the biome list (the `has_structure` tag), and the loot via datapack overrides.

## Ranger's Watchtower
An abandoned rangers' lookout: a stone base with [[arrow slits|The Arrow Slit]] and a bunk room, a tall timber trestle climbed by a ladder up its middle post, and a railed platform under a hipped roof, about 27 blocks tall. An eagle has nested on the peak.

On the platform stand **three Emplacements**, one still holding a worn crossbow, and a spruce **Bolt Warden** that ran down long ago: a slumped statue, a little cracked, that belongs to nobody. Patch it up with planks and wind it, and it's yours, with the old post to work (see [The Garrison](The-Garrison)). A trapdoor closes the ladder hole so a warden can't fall through.

### Where it generates
* Forests and taigas (`#minecraft:is_forest`, `#minecraft:is_taiga`)
* Meadows, plains and sunflower plains
* Windswept hills, forests and gravelly hills
* Savannas and savanna plateaus

It uses random spread placement with **spacing 36 / separation 12**, rarer than a Fletcher's Camp, and only stands on **level, dry ground**: a spot where the ground under it rises or falls by more than 3 blocks, or has water on it, is skipped, so you'll find towers on hilltops and plateaus rather than half-buried in a slope. Its stonework comes out mossy and cracked in a different pattern each time.

### What's inside
* **Platform chest:** always a **Mechanical Trigger** (for a crossbow); one of a random **modular crossbow** or **modular bow**, a **Leather Quiver** or an **Iron Quiver**; then a mix of arrows, flax, flax string, stripped spruce logs, spruce planks, bread, iron, emeralds, maybe a spyglass and, rarely, an **Eagle Egg**.
* **Platform barrel:** vanilla fletcher's house loot.
* **Bunk room barrel:** vanilla taiga house loot.

Finding one earns **The High Ground**.

### Finding & testing
```
/locate structure fletcherstrestle:ranger_watchtower
/place structure fletcherstrestle:ranger_watchtower
```

### Technical details
* **Structure:** `fletcherstrestle:ranger_watchtower`
* **Loot table:** `fletcherstrestle:chests/ranger_watchtower`
* **Biome tag:** `#fletcherstrestle:has_structure/ranger_watchtower`
* **Weathering:** processor list `fletcherstrestle:ranger_watchtower`
* **Structure type:** `fletcherstrestle:level_jigsaw` (see [Modpack Integration](Modpack-Integration))

## Village Archery Range
Not a structure of its own: a village building, built in the village's style (plains, savanna, taiga, snowy and desert, and zombie villages too). Where a street ends, a roofed shed holds a **Range Post** on its shooting line, a **fletching table**, a bench and a chest, and a villager who takes the table and becomes its Fletcher; behind it a fenced lane runs out of the village to **three Archery Targets** at 14, 25 and 35 blocks and a straw backstop, lit by lanterns. See [Tournaments](Tournaments) for what the post does.

### Where it generates
At the end of a village street, in about half of all villages, wherever the land beyond the street is free for its 42-block lane.

### What's inside
* **Chest:** vanilla fletcher's house loot.
* **A villager**, who takes the fletching table and becomes the range's Fletcher (a zombie fletcher in desert and savanna zombie villages).
* **Fletching table**, so a villager can take it as a workstation.

### Technical details
* **Templates:** `fletcherstrestle:village/<style>/archery_range` (and `archery_range_zombie` for desert and savanna)
* **Added to:** vanilla's street caps, the pools `minecraft:village/<style>/terminators` (and `zombie/terminators` for desert and savanna), through the pools `fletcherstrestle:additions/...` (see [Modpack Integration](Modpack-Integration))
* **Size:** 11 x 8 x 42. Too long for a house slot (a house has to fit inside the street piece it hangs off), so it caps a street instead.
