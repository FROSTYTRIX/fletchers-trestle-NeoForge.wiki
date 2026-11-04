# The Quiver

> A specialized equipment piece used to store and manage your various Modular Arrows efficiently.

### Crafting
The Leather Quiver is crafted like this:
| String  | Leather | String  |
|---------|---------|---------|
| Leather | Chest   | Leather |
| String  | Leather | String  |

### Tiers
| Quiver | Slots | Made from |
|---|---|---|
| Leather | 3 | the recipe above |
| Iron | 5 | a Leather Quiver surrounded by 6 iron ingots (top middle, both sides, bottom row) |
| Diamond | 6 | an Iron Quiver surrounded by 6 diamonds, same shape |
| Netherite | 7 | a Diamond Quiver + Netherite Upgrade + netherite ingot at the Smithing Table |

**Upgrading keeps everything**: the arrows inside, enchantments, dye and name all carry over to the new quiver. The Netherite Quiver survives fire and lava like netherite gear.

### Dyeing
Every quiver dyes **like leather armour**: combine it with any number of dyes in a crafting grid (colours mix), and wash the dye out in a water cauldron. Only the leather tube takes the colour; iron, diamond and netherite fittings keep theirs.

## Usage
### Storage
Right-click while holding the Quiver to open its internal inventory. You can also input arrows the same way you would do a bundle. Arrows top up matching stacks before they take an empty slot.

### On your back
Keep a quiver in your inventory, or, with **[Curios](https://modrinth.com/mod/curios)** (NeoForge) or **[Trinkets](https://modrinth.com/mod/trinkets)** (Fabric) installed, wear it in the **back** slot. Bows and crossbows draw from a worn quiver first, the HUD and the scroll key follow it, and Gathering fills it. A worn quiver shows on your back to every player; one in your inventory only shows on your own back, since other players' inventories aren't sent to you.

The **selected arrow sticks out of the quiver**, fletching up, in your inventory and where it **hangs on your back** (mouth over the right shoulder), so other players can see your coloured feathers. A **modular bow you aren't holding is slung across your back** under it, grip wrap and all. A quiver or bow in your hand isn't also drawn on your back. Both are hidden under an elytra, sit clear of a chestplate, and can be turned off with `quiver_on_back` and `bow_on_back` in the client config.

## Controls & HUD
While holding a bow or crossbow, the Quiver allows you to cycle through your available ammunition without opening your inventory.

* **Cycle Left:** `left arrow` (Default)
* **Cycle Right:** `right arrow` (Default)

### Quiver HUD
A dedicated overlay appears on your screen to show which arrow is currently selected. The position of this HUD can be adjusted in the mod's configuration file.

## Mechanics
When you fire a bow, the mod automatically pulls the selected arrow from the Quiver. If the selected slot runs out, the selection moves on to the next slot that still holds arrows, so the Quiver keeps feeding your bow until it is genuinely empty.

### Enchantments
Quivers can be enchanted at the table, with books on an anvil, or bought from Librarians.

* **[[Gathering|Enchantments]]**: arrows you pick up go straight into the quiver: loose ones, ones stuck where they landed, and the ones your eagle fetches.
* **[[Sorting|Enchantments]]**: matching arrows merge, loaded slots move to the front, scrolling skips empty slots, and the selection stays on its arrow.

### Quick Nock
The **[[Quick Nock|Enchantments]]** bow enchantment advances the selection after *every* shot, so you cycle through your loaded arrow types as you fire instead of committing to one.
