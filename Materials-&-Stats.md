# Materials & Stats

> Every component in a modular weapon influences its final performance. Use this guide to balance weight, speed, and durability and modifiers.


## 🏹 Bow/Crossbow
### 🛠️ Riser Materials
The Riser is the core of your weapon. Metal risers are heavier but significantly more durable and capable of supporting high-tension strings.

| Material | Durability | Modifiers |
| :--- | :--- | :--- |
| **Wood** | 250 | None |
| **Copper** | 400 | Conductive |
| **Iron** | 750 | High Precision (x0.2) |

**Conductive** : During a thunderstorm, an entity shot with a copper-riser bow is struck by lightning half a second after the hit: 5 more damage, and whatever else lightning does (a creeper becomes charged, a pig turns into a zombified piglin). Only the target is struck: nothing near it gets hurt and no fires start.
**High Precision** : Bows have a passive innacuracy, when an arrow is shot it has a random initial angle applied to it. The Iron Riser divides this angle by five!

### 🪵 Limb Materials (Wood Types)
The wood type of your **Pliable Limbs** determines the primary firing characteristics.

| Wood Type | Draw speed (ticks:second) | Damage Mult | Modifiers |
| :--- | :--- | :--- | :--- |
| **Oak** | 20:1| 1x | None |
| **Birch** | 10:0.5 | 0.7x | None |
| **Spruce** | 22:1.1 | 1x | Punch |
| **Jungle** | 18:0.9 | 0.9x | Agility |
| **Acacia** | 20:1 | 1x | Speedy |
| **Dark Oak** | 35:1.75 | 1.6x | None |
| **Mangrove** | 22:1.1 | 1x | Amphibious |
| **Cherry** | 20:1 | 0.85x | Slow Fall |
| **Pale Oak** | 18:0.9 | 1.1x | Untraceable |
| **Crimson** | 24:1.2 | 1.1x | Ignited |
| **Warped** | 20:1 | 1x | No Gravity |

**Punch**: Has Punch I enchant by default
**Agility**: Allows the player to walk normally while drawing their bow. (no speed debuff)
**Speedy**: Gives the player Speed II after shooting (30 ticks = 1.5 seconds, so quite short).
**Amphibious**: Lowers drag while the arrow is underwater.
**Slow Fall**: While the player draws/aims mid-air, he is given the slow-falling effect.
**Ignited**: Bow has Flame enchant by default
**Warped**: Arrows shot from this bow will fly straight. They are not affected by gravity.
**Untraceable**: A mob hit by the bow's arrows doesn't learn who shot it. It won't come after you or rouse its friends, unless it was already after you or can see you. The kill, the XP and the drops are still yours. Deer and pheasants still run, but not away from you: a herd scatters every which way. Piglins, hoglins, zoglins, the Warden and [[Bolt Wardens|The Garrison]] aren't fooled.

These traits travel with **any** arrow the bow fires, vanilla arrows included, and with the arrows of mobs carrying modular bows.

> **Pale oak** doesn't grow in this version of the game, so its limbs are only found, in Trial Chamber vaults and supply chests. See [[Out in the World]]. On Minecraft 1.20.1, which has no Trial Chambers, they're in dungeon, stronghold and ancient city chests: see [[Minecraft 1.20.1]].

### 🧵 String Types
| String | Velocity Mult | Durability Cost | Modifiers |
| :--- | :--- | :--- | :--- |
| **Spider String** | 1.0x | 1 | None |
| **Flax String** | 0.85x | 1 | Shaky |
| **High Tension**| 1.4x | 2 | None |
| **Sinew** | 1.2x | 1 | Damp |

**Shaky**: If the draw is held for too long, the player gets shaky aim.
**Damp**: Slackens in rain or water: while you're wet, shots leave at 80% speed. Sinew comes from deer, see [[The Hunt]].
**Flax** is farmable and fully renewable, so it trades raw power (and that shaky overdraw) for convenience: grow it by the stack instead of hunting spiders.

## 🎯 Modular Arrow Components
An arrow's flight path, damage, and utility are determined by the combination of its three parts.

### 1. Arrow Heads

| Head Type | Made from | Damage Mult| Modifiers |
| :--- | :--- | :--- | :--- |
| **Flint** | Flint | 1x | None |
| **Broadhead** | Iron Ingot | 1.15x | Hemorrhage |
| **Bodkin Point**| Copper Ingot | 1x | Piercing |
| **Barbed Tip** | Iron Nugget | 1x | Puller |
| **Resonance Tip** | Echo Shard | 1x | Resonance |
| **Weighted Blunt**| Gold Ingot | 1.05x | Distance |
| **Antler** | Antler | 1x | Hunts Game |
| **Weighted Hook**| Weighted Hook | 0.5x | Grappling |
| **Trailing Rope**| Rope | 0.3x | Rope |
| **Glass Vial** | Glass Bottle | 0.4x | Potion Payload |
| **Black Hole** ⚠️ | Barrier | - | Singularity (creative-only) |

**Hemorrhage**: Applies the **Bleed** status effect for 3 seconds (60 ticks).
**Piercing**: Ignores a portion of the target's armor value.
**Puller**: Pulls the entity hit toward the shooter.
**Resonance**: Hits as usual, then again 1 second later for 30% of that damage.
**Distance**: For each block travelled, the arrow deals 1% more damage.
**Hunts Game**: 1.5x damage against game: deer, pheasants, rabbits, goats and hoglins (the `#fletcherstrestle:game` entity tag). Antlers drop from bucks, see [[The Hunt]].
**Grappling**: Acts as a grapple, pulling the player to where the arrow landed. Beware of the speed and fall damage.
**Rope**: If the arrow lands on the bottom of a block, it will place up to 20 rope blocks, allowing for easy vertical movement. Beware of the time, as it will only last 30 seconds. If broken, the rope won't drop itself.
**Potion Payload**: Dip the empty Glass-Vial arrow in a Dipping Vat filled with any potion to tip it with that potion. On hit, the vial shatters and splashes the potion onto whatever it struck. See the [[Glass Vial Potion Arrows]] page for the full flow.
**Singularity** ⚠️ *(creative-only)*: Assembled with a **Barrier**, so it stays creative-only. On impact it spawns a black hole set piece that, over roughly 35 seconds, frictionlessly drags in and devours everything nearby: mobs, players and dropped items from up to 52 blocks away, and blocks (including block entities like chests) out to 34 blocks, carving an expanding crater. Crossing the event horizon is instant death.

### 2. Arrow Shafts
The shaft material sets the arrow's weight: how fast it falls in flight.

| Wood Type | Made from | Gravity Mult | Velocity Mult | Modifier |
| :--- | :--- | :--- | :--- | :--- |
| **Oak** | Rough Oak Limb or Stick | 1x | 1x | None |
| **Birch** | Rough Birch Limb | 0.7x  | 1x | None |
| **Spruce** | Rough Spruce Limb | 1.3x  | 1x | None |
| **Jungle** | Rough Jungle Limb | 1x  | 1x | Bounce |
| **Acacia** | Rough Acacia Limb | 1x | 1x | Boost |
| **Dark Oak** | Rough Dark Oak Limb | 1x | 1x | Pierce |
| **Mangrove** | Rough Mangrove Limb | 1x | 1x | Slower |
| **Cherry** | Rough Cherry Limb | 1x | 1x  | Health Steal |
| **Pale Oak** | Rough Pale Oak Limb | 1x | 1x | Backstab |
| **Crimson** | Rough Crimson Limb | 1x | 1x  | Executioner |
| **Warped** | Rough Warped Limb | 1x | 1x | Translocation |

**Bounce**: Allows the arrow to bounce up to 3 times off a block, keeping 66% of its speed each time, so you can bank a shot round a corner. Each bounce has an 85% chance of happening.
**Boost**: After 0.5s, the arrow receives a 40% speed boost.
**Pierce**: Has the Piercing enchant by default: passes through one entity before stopping.
**Slower**: Gives the enemy Slowness III for 4 seconds (80 ticks).
**Health Steal**: Gives the shooter 1 heart back if the arrow hits an entity.
**Backstab**: If shot from behind, the enemy receives 40% more damage.
**Executioner**: If the enemy is below 50% health, the arrows deals 50% more damage.
**Translocation**: Swapped the enemy and the shooter's positions.

### 3. Fletchings (Stability & Accuracy)
Fletchings control the arrow's "Drag" (how fast it slows down in the air) and its "Spread" (random deviation).

| Fletching Type | Made from | Inaccuracy Mult | Modifiers |
| :--- | :--- | :--- | :--- |
| **Feather** | Feather | 1.0x | None |
| **Rigid** | Flint | 0.84x | None |
| **Trailing** | String | 0.75x | Stable |
| **Serrated** | Phantom Membrane | 1x | Homing |
| **Bound** | Leather | 1x | Recovery |
| **Vex** | Vex Armor Trim (smithing template) | 1x | Ghostly |
| **Coloured Feathers** (Red, Blue, Green, Cyan, Light Gray, Brown) | The coloured feather | 1.0x | None |
| **Pheasant Feather** | Pheasant Feather | 0.9x | None |


**Homing**: Will (partially) home toward the aimed entity.
**Recovery**: When the arrow hits an entity, it has a 25% chance of dropping instead of disappearing.
**Ghostly**: Passes through the first block it's supposed to hit
**Coloured Feathers**: Cosmetic variants of the plain feather with identical accuracy; they just tint the fletching on the finished arrow. The five bright colours drop from the matching **parrot** variants (red, blue, green, cyan, light gray); **brown** drops from **eagles**. They also weave into [[Nails & Garlands|garlands]].
