# Structures

> Hand-built structures that generate in the world, giving the mod a footprint beyond the crafting bench.

## Fletcher's Camp
A small, abandoned woodworking camp — a fletcher's outdoor workshop left to the wilds. It features the mod's workstations in situ and a supply chest, making it a handy early-game find.

### Where it generates
Fletcher's Camp appears on the surface of these biomes:

* Forests (`#minecraft:is_forest`)
* Taigas (`#minecraft:is_taiga`)
* Plains & Sunflower Plains
* Meadows

It uses random spread placement with **spacing 28 / separation 9**, so it's roughly as common as a village — common enough to stumble across, spread out enough to feel like a find.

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
