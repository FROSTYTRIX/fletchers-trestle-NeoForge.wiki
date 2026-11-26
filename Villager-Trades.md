# Villager Trades

> Fletcher's Trestle rewrites the **Fletcher's** trades so villagers deal in modular gear instead of vanilla bows, and gives the **Shepherd** a line in raw flax.

> [!IMPORTANT]
> A villager's trades are rolled **once**, when it takes its profession. An existing villager will keep the trades it already has: to see these, use a villager that gains its profession *after* installing/updating the mod (break and replace its workstation, or find a fresh one). The one exception: a Fletcher that rolled black hole arrows before 2.10.0 switches them to another head the first time it loads, at the same price.

## 🏹 Fletcher

The fletcher no longer sells vanilla bows and crossbows. Every weapon it sells is a **fully assembled modular weapon** with randomised limbs, riser, and string, including the enchanted ones.

| Level | Trade |
| :--- | :--- |
| **Novice** | 32x Stick → 1 Emerald |
| **Novice** | 1 Emerald + 10x Gravel → 10x Flint |
| **Novice** | 1 Emerald → 12x **Modular Arrow** *(randomised head, shaft, fletching; never the creative-only black hole head)* |
| **Apprentice** | 1 Emerald → 4x **Flax String** |
| **Apprentice** | 2 Emeralds → **Modular Bow** *(randomised parts)* |
| **Journeyman** | 3 Emeralds → **Modular Crossbow** *(randomised parts)* |
| **Expert** | Emeralds → **Enchanted Modular Bow** |
| **Master** | Emeralds → **Enchanted Modular Crossbow** |

*(The fletcher keeps its vanilla buy-trades: flint, string, feathers, tripwire hooks, and its tipped-arrow trade.)*

### About the randomised weapons
* **Parts are drawn from the material registries**, so any limbs, risers, or strings added by a modpack can show up in trades automatically. Parts tagged `#fletcherstrestle:never_random` never do: the black hole head is one (see [[Developer API & Tags]]).
* **Tuning is randomised between 55% and 90%.** A village-made weapon is respectable, but a good run at the [[Fletching Table|The Fletching Table]] still beats it: buying is convenience, not the best gear.
* **Enchanted weapons** use the same enchantment roll and price scaling as vanilla's enchanted-gear trades, and can roll this mod's own enchantments.
* **Every weapon is a buildable one**: a high-tension string always comes on a metal riser.
* Bought weapons carry a maker's stamp: *Made by a village fletcher*.

## 📚 Librarian
The Librarian sells this mod's six enchantments as books, like any vanilla enchantment.

## 🐑 Shepherd

The shepherd works raw fibre, so it deals in unspun **Flax**.

| Level | Trade |
| :--- | :--- |
| **Novice** | 1 Emerald → 6x **Flax** |
| **Apprentice** | 12x **Flax** → 1 Emerald |

The buy-back trade gives flax farmers somewhere to sell a surplus.

## See also
* [[Flax Farming]]: growing flax, and where to *find* it
* [[Modular Bows]] · [[Modular Crossbows]] · [[Modular Arrows]]
* [[Materials & Stats]]
