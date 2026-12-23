# Compatibility

> Fletcher's Trestle ships optional integrations with several popular utility mods. Each one activates only when that mod is installed: no hard dependencies.

## 🧵 NeoForge and Fabric
The mod runs on both loaders, with the same content and the same config files. A few integrations differ:

| | NeoForge | Fabric |
|---|---|---|
| Worn quivers | [Curios](https://modrinth.com/mod/curios) back slot | [Trinkets](https://modrinth.com/mod/trinkets) back slot |
| JEI, Jade, WTHIT, Patchouli | ✅ | ✅ |
| TheOneProbe | ✅ | (no Fabric version) |
| In-game config screen | Mods screen → Config | [Mod Menu](https://modrinth.com/mod/modmenu) → Config |

On Fabric the mod needs [Fabric API](https://modrinth.com/mod/fabric-api) and [Forge Config API Port](https://modrinth.com/mod/forge-config-api-port).

The **Forge version for Minecraft 1.20.1** has the NeoForge integrations above, but no config screen and no Potion Blender support: see [[Minecraft 1.20.1]].

## 🔍 Just Enough Items (JEI)
JEI displays custom tabs for the mod-specific mechanics:

* **Steaming:** Shows which Rough Limbs can be processed in the **Steam Box** and the time required.
* **Shaving:** Displays the wood types compatible with the **Shaving Horse** and Drawknife.
* **Fletching:** Illustrates the 3-slot assembly process for **Modular Bows** and **Crossbows**.
* **Fletching (Arrows):** one page per **arrow head**, with the item that makes it (an Iron Ingot for a Broadhead, a Copper Ingot for a Bodkin Point...). Press `R` over an arrow to see its own head, shaft and fletching, or `U` over a shaft or fletching item to see every head it goes with.
* **Dipping:** Shows the **Dipping Vat** potion-arrow recipes.

**Pro-Tip:** Hover over a component (like a **Wood Riser**) in JEI and press `U` (default) to see every modular recipe that component can be used in.

## 🛠️ Jade / TheOneProbe / WTHIT
All three "what am I looking at" tooltip mods are supported (TheOneProbe on NeoForge only, as it has no Fabric version). Pointing at a **Steam Box** shows:

* its **water tank** and current **contents** (through each mod's built-in fluid/inventory providers), and
* a **live status line**: *Steaming: 42%*, *Steaming paused: no heat below*, *Steaming paused: needs water*, or *Idle*.

With Jade or WTHIT, pointing at a **Bolt Warden** shows its spring, its owner and its orders, and at a **warden statue** its wood, owner, cracks and orders.

These integrations are soft dependencies: install whichever you prefer (or none) and everything else works the same.

## 🧪 Potion Blender and other potion mods
The **Dipping Vat** stores the whole potion it's given, not just its name, so
potions made of custom effects work like any other:

* **Potion Blender**: pour a combined potion into the vat and every effect
  goes onto your glass-vial arrows and vanilla tipped arrows. Bottles filled
  back out of the vat are still Combined Potions.
* Any mod that adds potions through the vanilla system works the same way.

## 🎒 Curios (NeoForge) and Trinkets (Fabric)
Quivers fit Curios' **back** slot on NeoForge, or Trinkets' **back** slot on Fabric (Fletcher's Trestle gives players one). Bows and crossbows draw from a worn quiver before anything else, the quiver HUD and scroll key follow it, Gathering fills it, and it hangs on your back where everyone can see it. See [[The Quiver]]. Both are optional: without them, quivers live in your inventory as before.

## 🤝 FTB Teams
A **Bolt Warden** treats its owner's teammates as owners: it never shoots them and stands up for them when another player hurts them. With [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-forge) installed its parties count, as well as vanilla scoreboard teams (`/team`). Server owners can switch this off with `teammates_are_owners`. Teammates can also give the wardens [Garrison Orders](The-Garrison#-garrison-orders), and on PvP servers (`on_sight_orders`) those orders can have them shoot everyone else on sight. See [The Garrison](The-Garrison).

## 🌦️ Serene Seasons
Flax is a **spring and summer** crop (block and item tags `sereneseasons:spring_crops` and `summer_crops`). What happens out of season is Serene Seasons' own `out_of_season_crop_behavior` setting.

## 🍳 Farmer's Delight
* **Cutting board** (with a knife): pheasant → 2 Chicken Cuts + bone meal, cooked pheasant → 2 Cooked Chicken Cuts + bone meal, venison → 2 Minced Beef.
* Pheasant counts as **chicken** (`c:foods/raw_chicken`, `c:foods/cooked_chicken`), so chicken soup, dumplings and the chicken sandwich take it; venison and pheasant count as **meat** (`c:foods/raw_meat`, `c:foods/cooked_meat`) for cabbage rolls, dog food and the barbecue stick.
* Both are in `minecraft:meat`, so wolves eat them, Farmer's Delight or not.

## ⚒️ Overgeared
[Overgeared](https://modrinth.com/mod/overgeared) opens its own fletching station when you use a fletching table. With both mods installed, a plain click on a fletching table opens this mod's [[Fletching Table|The Fletching Table]], where modular bows, crossbows and arrows are made, and a click while **sneaking** opens Overgeared's station. (Before 2.10.1, Overgeared's station always opened and this mod's table never did.) Tested with Overgeared 1.7.2.1.

To keep only this mod's table, set `enableFletchingRecipes` to `false` under "Arrow Fletching Settings" in Overgeared's server config. On 1.21.1 vanilla arrows can't be crafted then, as Overgeared's recipe for them only works in its station. This mod's [plain arrows](Modular-Arrows#plain-arrows) (flint, a stick and a feather) can take their place: they make tipped arrows in the Dipping Vat and spectral ones with glowstone dust.

## ⚔️ Apotheosis
Tested with Apotheosis 8.5.4: modular bows and crossbows fall in its **bow** loot category, so they roll affixes and sockets at the Reforging Table and in loot, and fire as usual once reforged. Nothing to set up.

## 🔧 Tech & automation mods
Because the **Steam Box** and **Dipping Vat** expose their tanks and slots the standard way on each loader (NeoForge capabilities, Fabric's Transfer API), fluid pipes/pumps and item conduits from tech mods can interact with them directly:

* The Steam Box tank accepts **water only**; the Dipping Vat accepts **water or its own potion fluid**.
* Hoppers and item pipes can feed Rough Limbs into the Steam Box.
* A Redstone Comparator reads the Steam Box's water level (0–15).

See [[The Steam Box]] for the full automation breakdown.
