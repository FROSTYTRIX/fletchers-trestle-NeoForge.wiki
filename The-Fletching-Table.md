# Fletching Table

> The center of the fletching craft where modular components are assembled into finished weapons and arrows.

## Obtaining
Fletcher's Trestle utilizes the standard vanilla **Fletching Table**. If you have the mod installed, right-clicking the table will open a custom assembly interface instead of the vanilla UI (nothing lol). To place a block against it, sneak, as at any workstation.

## Usage
The Fletching Table interface features two tabs: **Modular Bow** and **Modular Arrow**. 
The first tab has four primary input slots and a unique **Tuning Minigame**.
The second tab has three primary input slots.

### Weapon Assembly
To build a **Modular Bow**, place your components in the grid:
* **Top and Bottom Slot:** 2x Pliable Limbs
* **Left Slot:** 1x Riser (Wood, Copper, or Iron)
* **Right Slot:** 1x String (Flax String, String or High Tension String)

Each part clunks into place as you set it in a slot.

### The Tuning Minigame
When you begin assembly, a minigame will appear. Your goal is to click or release during the **"Sweet Spot"**.
* **Precision:** your score becomes the weapon's **Tuning %**, shown in green on its tooltip. Higher tuning means a **faster draw** (and, on a crossbow, a faster reload). It doesn't change durability.
* **Failure:** a poor score still assembles the weapon, just a slower one. The string's pluck tells you how you did: it rings high on a clean result and thuds low on a poor one.

### Bench Work: restringing and retuning
A finished weapon isn't finished forever. Put a finished **bow or crossbow in the riser slot** (where its riser would go) and leave both limb slots empty. The Assemble button becomes **Retune**.
* **Restring:** add a string to the string slot. The string is swapped (a high-tension string still needs a metal riser) and **half the weapon's durability** comes back.
* **Retune:** press Retune and replay the minigame. The new score replaces the old one, at a cost of **10% durability**: tuning works the string. Restringing at the same time waives that cost.
* Everything else is kept: enchantments, name, both woods of a [[Composite Bows|composite]], a crossbow's attachment, the maker's stamp.

Both numbers are server config (`restring_repair`, `retune_cost`), see [[Configuration]]. The other repair route is the [[Photosynthesis|Enchantments]] enchantment, for wooden bows.

### The Maker's Stamp
Every weapon finished here records **who made it**: its tooltip reads *Made by &lt;you&gt;*. Weapons bought from a Fletcher read *Made by a village fletcher*. The stamp survives restringing and the [[Crossbow Bench|The Crossbow Bench]].

### Arrow Assembly
The Fletching Table is also used to create **Modular Arrows** by combining an **Arrow Head**, **Shaft**, and **Fletching**. Flint, a stick and a feather make four plain ones.
This has no minigame (for now ?).

## Technical Details
* **Configuration:** Minigame speed and difficulty can be adjusted in the `fletcherstrestle-client.toml` file.