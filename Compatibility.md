# Compatibility

> Fletcher's Trestle ships optional integrations with several popular utility mods. Each one activates only when that mod is installed: no hard dependencies.

## 🔍 Just Enough Items (JEI)
JEI displays custom tabs for the mod-specific mechanics:

* **Steaming:** Shows which Rough Limbs can be processed in the **Steam Box** and the time required.
* **Shaving:** Displays the wood types compatible with the **Shaving Horse** and Drawknife.
* **Fletching:** Illustrates the 3-slot assembly process for **Modular Bows**, **Crossbows**, and **Arrows**.
* **Dipping:** Shows the **Dipping Vat** potion-arrow recipes.

**Pro-Tip:** Hover over a component (like a **Wood Riser**) in JEI and press `U` (default) to see every modular recipe that component can be used in.

## 🛠️ Jade / TheOneProbe / WTHIT
All three "what am I looking at" tooltip mods are supported. Pointing at a **Steam Box** shows:

* its **water tank** and current **contents** (through each mod's built-in fluid/inventory providers), and
* a **live status line**: *Steaming: 42%*, *Steaming paused: no heat below*, *Steaming paused: needs water*, or *Idle*.

These integrations are soft dependencies: install whichever you prefer (or none) and everything else works the same.

## 🧪 Potion Blender and other potion mods
The **Dipping Vat** stores the whole potion it's given, not just its name, so
potions made of custom effects work like any other:

* **Potion Blender**: pour a combined potion into the vat and every effect
  goes onto your glass-vial arrows and vanilla tipped arrows. Bottles filled
  back out of the vat are still Combined Potions.
* Any mod that adds potions through the vanilla system works the same way.

## 🔧 Tech & automation mods
Because the **Steam Box** and **Dipping Vat** expose standard NeoForge capabilities, fluid pipes/pumps and item conduits from tech mods can interact with them directly:

* The Steam Box tank accepts **water only**; the Dipping Vat accepts **water or its own potion fluid**.
* Hoppers and item pipes can feed Rough Limbs into the Steam Box.
* A Redstone Comparator reads the Steam Box's water level (0–15).

See [[The Steam Box]] for the full automation breakdown.
