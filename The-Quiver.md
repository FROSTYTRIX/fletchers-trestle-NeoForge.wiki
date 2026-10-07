# The Quiver

> A specialized equipment piece used to store and manage your various Modular Arrows efficiently.

### Crafting
The Quiver is a wooden utility block crafted like this : 
| String  | Leather | String  |
|---------|---------|---------|
| Leather | Chest   | Leather |
| String  | Leather | String  |

## Usage
### Storage
Right-click while holding the Quiver to open its internal inventory. You can also input arrows the same way you would do a bundle. It can hold multiple stacks of different arrow types.

### Equipping
The Quiver is designed to be kept in your inventory. (Curios/Bobbles compatibility WIP)

The **selected arrow sticks out of the quiver**, fletching up, in your inventory and where it **hangs on your back**, so other players can see your coloured feathers. Hidden under an elytra; turn it off with `quiver_on_back` in the client config.

## Controls & HUD
While holding a bow or crossbow, the Quiver allows you to cycle through your available ammunition without opening your inventory.

* **Cycle Left:** `left arrow` (Default)
* **Cycle Right:** `right arrow` (Default)

### Quiver HUD
A dedicated overlay appears on your screen to show which arrow is currently selected. The position of this HUD can be adjusted in the mod's configuration file.

## Mechanics
When you fire a bow, the mod automatically pulls the selected arrow from the Quiver. If the selected slot runs out, the selection moves on to the next slot that still holds arrows, so the Quiver keeps feeding your bow until it is genuinely empty.

### Quick Nock
The **[[Quick Nock|Enchantments]]** enchantment advances the selection after *every* shot, so you cycle through your loaded arrow types as you fire instead of committing to one.