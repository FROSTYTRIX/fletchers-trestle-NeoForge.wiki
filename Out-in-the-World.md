# Out in the World

> Where the mod meets you away from your workshop: archers carrying modular weapons, Trial Chamber loot, and the one wood you can only find.
>
> On Minecraft 1.20.1 there are no bogged and no Trial Chambers. The Trial Chamber loot below turns up in dungeon, stronghold and ancient city chests there instead: see [[Minecraft 1.20.1]].

## 💀 Armed mobs

Every **skeleton**, **stray**, **bogged** and **pillager** carries a modular weapon instead of a vanilla one. The plain one is oak limbs, a wooden riser and spider string: the modular twin of the vanilla bow.

Between **a third and two thirds** of them (more in harder regions) carry their **own wood** instead, in at least one limb. Their limbs tell you what's coming:

| Mob | Its own wood |
|-----|--------------|
| Skeleton | Whatever grows where it spawned: birch in a birch forest, spruce in a taiga, acacia on a savanna |
| Stray | Spruce |
| Bogged | Mangrove, so its arrows can cut through water |
| Pillager | Whatever grows where it spawned, like a skeleton |

| Biome | Native woods |
|-------|--------------|
| Taigas, grove, snowy plains, windswept hills | Spruce |
| Forest, flower forest, birch forests, meadow | Birch |
| Dark forest | Dark oak, birch |
| Jungles | Jungle |
| Savannas | Acacia |
| Cherry grove | Cherry |
| Mangrove swamp | Mangrove |
| Crimson forest, soul sand valley, nether wastes | Crimson |

Where nothing but oak grows (plains, deserts, beaches, peaks), a skeleton or pillager carries a random Overworld wood instead.

This covers natural spawns, spawners, raids, patrols, spawn eggs and a plain `/summon`. A mob summoned **with NBT** keeps exactly the gear the command gave it.

Every armed mob also rolls its **riser** and **string**:

| Riser | Chance | | String | Weight |
|-------|--------|-|--------|--------|
| Wood | 2/3 | | Spider | 3 |
| Copper | 1/6 | | Flax | 2 |
| Iron | 1/6 | | High tension | 1, metal risers only |

High tension still needs a metal riser, so on a wooden riser its share goes to spider and flax: across all mobs that's roughly 57% spider, 38% flax and 6% high tension. In a thunderstorm, a copper riser's arrows call lightning, mob or not.

* **Composites:** where the server allows [[composite bows|Composite Bows]], some laminate their own wood with oak or a second local wood: an oak-and-mangrove bogged bow, an oak-and-birch skeleton bow. With composites off, a bow is only ever one wood.
* Arrows inherit the bow's traits: crimson arrows burn, mangrove ones cut through water, spruce ones punch.
* Their weapon keeps whatever enchantments the mob spawned with, so difficulty still scales as in vanilla.
* Like any mob's weapon, it **sometimes drops** when they die.
* Server config `armed_mobs` turns it all off; packs can change mobs, chances and woods through the `mob_armory` and `native_woods` data maps (see [[Modpack Integration]]).

## 🏛️ Trial Chambers

| Where | Chance | What you can find |
|-------|--------|-------------------|
| **Vault** | 35% | A modular bow or crossbow (60 to 90% tuning), an enchanted book of this mod's enchantments, 1 to 3 rough pale oak limbs, flax string |
| **Ominous vault** | 60% | Better-tuned weapons (75 to 100%): bows of pale oak, dark oak or crimson, and crossbows; enchanted books; 2 to 4 rough pale oak limbs |
| **Corridor & supply chests** | 50% | Flax string, flax, the odd pale oak limb |

These are bonus rolls on top of vanilla's rewards, which are left untouched.

## 🌫️ Pale oak

Pale oak trees don't grow in this version of the game, so pale oak limbs can only be **found**, in Trial Chamber vaults and supply chests. Steam a rough pale oak limb in the [[Steam Box|The Steam Box]] to make it pliable, then build with it as usual.

See [[Materials & Stats]] for what pale oak does.
