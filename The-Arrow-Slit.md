# The Arrow Slit

> A firing port for your walls. Arrows fly through its narrow gap, mobs can't follow them through, and it can wear any full block, so from outside it disappears into the wall around it.

## 🔨 Crafting

| Pattern | Ingredients |
| :--- | :--- |
| `PPP` <br> `S S` <br> `PPP` | **P** = any Planks, **S** = Stick |

Makes 1 Arrow Slit.

## 🏹 Placing it

* **The gap runs the way you face** when you place it, and it's open at both ends.
* **The gap is 4 pixels wide and 10 high**, from 3 to 13 pixels up the block. Set the slit in the second row of a wall and the gap sits at eye level, so you can look and shoot straight through it.
* **Mobs can't squeeze through**, and neither can you: it's solid cover with a hole in it. Being open at both ends, a mob lined up with the gap can see you through it too.

## 🎭 Disguises

Right-click a slit with a block to make it wear that block. In survival the block is used up. The slit then takes on the block's:

* **Look**: its textures on every face, biome tint for grass and leaves, and see-through blocks like glass stay see-through.
* **Hardness**: it takes as long to break as that block, with the same tools.
* **Blast resistance**: dressed as obsidian, it shrugs off a creeper.
* **Light**: glowstone or a sea lantern makes it glow. The glow is only for show: the server doesn't count it, so it won't keep mobs from spawning.

**Plain full blocks only.** Slabs, stairs, other slits, and blocks that hold their own data, like chests and furnaces, won't go in.

* **Swap the disguise** by right-clicking with another block: the old one drops.
* **Take it back:** sneak and right-click with an empty hand. The block drops.

## ⛏️ Taking it down

Break it with any tool and you get back both the slit and the block it wears (nothing drops on a creative break). It breaks like the block it wears, so a slit dressed as stone goes quickest with a pickaxe, and a bare slit with an axe.

> **Before 2.10.0** a slit only dropped when broken with an axe, so a pickaxe on a slit dressed as stone lost both blocks. Pop the disguise off by hand first if you're on an older version.

## 🏰 Where you'll see them

The stone base of a [[Ranger's Watchtower|Structures]] has slits dressed as cobblestone on three sides.

## 🔧 Technical details

* **Block:** `fletcherstrestle:arrow_slit`, with block entity `fletcherstrestle:arrow_slit_be`, which saves the disguise as a block state under `Mimic`.
* **Mineable with:** axe (`#minecraft:mineable/axe`). No tool is needed for the drops.
* **Bare stats:** hardness 1.5, blast resistance 6, like stone bricks.

## See also
* [[The Garrison]] · [[Structures]]
