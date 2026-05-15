# Materials & Stats

> Every component in a modular weapon influences its final performance. Use this guide to balance weight, speed, and durability and modifiers.

## 🛠️ Riser Materials
The Riser is the core of your weapon. Metal risers are heavier but significantly more durable and capable of supporting high-tension strings.

| Material | Durability | Modifiers |
| :--- | :--- | :--- |
| **Wood** | 250 | None |
| **Copper** | 400 | Conductive |
| **Iron** | 750 | High Precision (x0.2) |

**Conductive** : If an entity is shot by a bow that has a copper riser, and a thunderstorm is ongoing, the entity will get struck by lightning.
**High Precision** : Bows have a passive innacuracy, when an arrow is shot it has a random initial angle applied to it. The Iron Riser divides this angle by five!

## 🪵 Limb Materials (Wood Types)
The wood type of your **Pliable Limbs** determines the primary firing characteristics.

| Wood Type | Draw speed (ticks:second) | Danage Mult | Modifiers |
| :--- | :--- | :--- | :--- |
| **Oak** | 20:1| 1x | None |
| **Birch** | 10:0.5 | 0.7x | None |
| **Spruce** | 22:1.1 | 1x | Punch |
| **Jungle** | 18:1.9 | 0.9x | Agility |
| **Acacia** | 20:1 | 1x | Speedy |
| **Dark Oak** | 35:1.75 | 1.6x | None |
| **Mangrove** | 22:1.1 | 1x | Amphibious |
| **Cherry** | 20:1 | 0.85x | Slow Fall |
| **Pale Oak** | 26:1.3 | 1x | None |
| **Crimson** | 24:1.2 | 1.1x | Ignited |
| **Warped** | 20:1 | 1x | No Gravity |

**Punch**: Has Punch I enchant by default
**Agility**: Allows the player to walk normally while drawing their bow. (no speed debuff)
**Speedy**: Gives the player Speed II after shooting for 30 seconds.
**Amphibious**: Lowers drag while the arrow is underwater.
**Slow Fall**: While the player draws/aims mid-air, he is given the slow-falling effect.
**Ignited**: Bow has Flame enchant by default
**Warped**: Arrows shot from this bow will fly straight. They are not affected by gravity.

## 🧵 String Types
| String | Velocity Mult | Durability Cost | Modifiers |
| :--- | :--- | :--- | :--- |
| **Spider String** | 1.0x | 1 | None |
| **Flax String** | 1.3x | 1 | Shaky |
| **High Tension**| 1.8x | 2 | None |

**Shaky** : If the draw is held for too long, the player gets shaky aim.
