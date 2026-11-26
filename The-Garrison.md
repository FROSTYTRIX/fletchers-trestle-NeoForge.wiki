# The Garrison

> A crossbow **Emplacement** and the **Bolt Warden**, a clockwork golem that crews it. The post is inert on its own and the warden has no weapon of its own: together they defend your base along the sightlines you choose.

## 🔩 Building a Bolt Warden

Build it like an iron golem: a **stripped log**, a **gold block** on top of it, a stripped log either side of the gold block, and a **carved pumpkin** or **jack o'lantern** on top. The arms can run either way, and a dispenser can put the pumpkin on.

```
        [pumpkin]
[log] [gold block] [log]
          [log]
```

The blocks become a **statue** of a warden, facing the way the pumpkin faced, and it's **yours**: whoever places the pumpkin owns the warden for good. A statue stays put until you [wind it up](#-winding-it-up).

The warden is a wooden toy soldier in a shako: a clockwork heart turns behind a brass porthole in its chest, and a wind-up key in its back spins faster the busier it is. It is made of the **wood of the bottom log**:

| Woods with their own look |
|---|
| Oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, crimson, warped, bamboo |

Stripped logs, woods, stems, hyphae and bamboo blocks all count. A **modded log** gets whichever of these looks is closest to its map colour, and a mod's **brass block** works in place of the gold one.

*Before 2.10.0 a warden was a T of four logs woken with a Mechanical Trigger. The trigger has no part in it now; it only fits the [Crossbow Bench](The-Crossbow-Bench).*

## 🗿 Statues

A warden is a statue until it's wound, and turns back into one when it runs down.

* **Poses:** sneak and use a statue empty-handed to move it on to the next pose:

| Pose | |
|---|---|
| **At attention** | How a new statue stands |
| **Saluting** | |
| **At ease** | |
| **On guard** | |
| **Slumped** | How a warden that ran down ends up |

* **Moving one:** break a statue and it drops **whole**, keeping the warden's wood, cracks, owner, name, [orders](#-garrison-orders) and pose. Set it down anywhere with two blocks of room: wardens can be carried off to wherever they're needed.
* **Naming:** rename the statue in an anvil and the warden takes that name.
* **Repairs:** planks patch up a statue as well as a warden.
* The statue item's tooltip shows its wood, owner, cracks and orders.

## 🔑 Winding it up

**Use a statue or a warden empty-handed** and a clockwork dial opens.

* **Hold use** (right click) to wind the spring: about seven seconds from slack to full.
* **Skill checks:** now and then a needle sweeps the dial. **Press jump** as it crosses the marked arc.
  * Catch the arc's **bright end** and the spring **overwinds** past full, 5% a time, up to 125%.
  * Miss, or let it pass, and the ratchet **slips back** a tenth and jams for a moment.
  * The checks come faster and the arc narrows as the spring tightens.
* Walking more than 6 blocks away, or getting hurt, stops the winding.
* A **statue** wound at all comes to life where it stands and guards the ground around it: its home is where it wakes. A statue nobody owns becomes **whoever winds it first**.
* A warden being wound stops what it's doing and turns its key to you.

A server can turn the skill checks off (`winding_minigame`): winding is then a plain hold.

## ⏳ Running down

* A full spring lasts **two hours** with nothing to do and a **quarter of that** manning a post, and every **bolt** takes a little more (a full spring fires 256).
* Below 15% a warden **slows down**, more and more.
* When the spring is spent it **shrugs, slumps and turns back into a statue** where it stood, keeping its owner, name, cracks and orders. Wind it up again to put it back to work.
* With `run_down` off on the server, springs never run down.

## 🏹 The Emplacement

An iron-banded wooden trestle with a turntable. The crossbow lies in a cradle on a swivel yoke, which turns and tilts to follow the aim and **stops visibly at the edge of its cone**. The quiver hangs on one of its legs.

| | |
|---|---|
| **Recipe** | Iron ingot on top; iron, log, iron; log, empty, log |
| **Facing** | The way you look when you place it: the middle of its firing cone |
| **Cone** | 45° either side of the facing |
| **Range** | 16 blocks, 32 with a Scope fitted, measured across the ground: a post up a wall or tower reaches as far, up to 32 blocks above or below it |

* **Right-click with a crossbow** to mount it (modular or vanilla).
* **Right-click with a quiver** to fit its ammunition, and **with arrows** to top the quiver up.
* **Empty-handed**, you take back the quiver first; **sneak** to take the crossbow.
* A **comparator** reads how full the quiver is.
* A **redstone signal** holds its fire, and no warden will crew it.
* Breaking it drops the crossbow and the quiver.

## 🛡️ How a warden works

* It stays within **16 blocks** of where it woke and crews **any** emplacement in that area, so one warden can serve several posts and several wardens can share a garrison. A post is only ever crewed by one at a time.
* When a hostile mob enters a loaded post's cone and the post can see it, a warden **springs to its feet**, then **runs to that post**. Its eyes and heart glow while it's on duty.
* If more than one post has the shot, it goes to the nearest, but a **Scope** counts for a far target and a **Magazine** for a crowd of three or more.
* At the post it stands behind the crossbow and **shuffles round as it traverses**. It cranks the reload at the **crossbow's own reload time**, so lighter woods, better tuning and Quick Charge make a faster post. A **Magazine** loads several bolts and fires them in a burst.
* It leads moving targets and aims high enough to cover the drop. The crossbow tilts up to 80° up or down.
* A target that steps out of the cone is followed with the crossbow pinned at its limit, and if another post can take the shot, the warden **runs over to it**.
* **Out of bolts**, it shrugs, puffs smoke from its key and moves on to the next loaded post. If every post is dry, it stands by. A crossbow that's still loaded gets its last shot first.
* With nothing left to shoot at, it stands down after a few seconds.

## 🪵 Off duty

* It **potters about**: now and then it walks up to one of its armed posts and tinkers with the crossbow.
* It **salutes** players walking by, once a minute each. Sneak past and it won't notice.
* It ticks quietly as it stands.

## 🔧 Upkeep

* A warden **cracks** in three stages as it takes damage, and its statue keeps the cracks.
* **Right-click it, or its statue, with planks** to patch it up: each plank mends a quarter of its health. It never mends by itself.
* A destroyed warden drops **two of its logs** and **a gold ingot or two**.
* **Its owner** can hit it and it only cowers, backs away and keeps an eye on them.

## ⚖️ Rules of engagement

* Wardens shoot **hostile mobs**, and players only as set out under [Friend or foe](#-friend-or-foe). Never villagers or animals.
* They **hold fire** while anything that isn't a target stands in the line of the shot.
* Every shot costs the crossbow **durability**: the garrison needs a fletcher.
* Bolts can be **picked back up**: the ammunition was yours.
* Kills give **no archery XP**: the warden is the shooter.

## 🤝 Friend or foe

Like a dog, a warden stands up for its owner:

* It shoots at a **player** who **hurts it**, **hurts its owner** nearby, or **meddles with one of its posts** (takes the crossbow or quiver, or starts breaking it), for **30 seconds** after the last offence.
* It **doesn't join in** when its owner picks a fight, or a post would be a trap to lure people into.
* It never shoots its **owner**, players in **creative** or **spectator**, or **anyone at all** when the server has **pvp off**.
* Its owner's **teammates** count as owners: it never shoots them and stands up for them too. Teams are vanilla scoreboard teams (`/team`) and **FTB Teams** parties. A vanilla team with friendly fire off is safe from its own wardens.
* A player it won't shoot who hits it makes it cower instead.

### 📜 Garrison Orders

A sheet of names that tells wardens who's who.

| | |
|---|---|
| **Recipe** | Paper, an ink sac and a gold nugget (shapeless) |
| **Holds** | 32 names |

* **Use the sheet** to write on it. Type a name and press Enter; **Tab** completes the names of players online.
* Each name is a **friend** or a **foe**: click its tag to switch. Hover over a name and click the cross to strike it off.
  * **Friends** are never shot, and wardens stand up for them as they do for their owner.
  * **Foes** are shot on sight, as hostile mobs are.
* **Everyone else:** one switch, **only if they attack** (the rules above) or **on sight**. A name you add starts on the other side: a foe, or a friend when everyone else is shot on sight.
* A name **nobody has played under** on the server gets a red **?**, in case it's a typo. Wardens go by the name until that player turns up. Names the server knows are kept by UUID, so a player who changes their name stays on the sheet.
* **Use the sheet on a warden or a statue** to give it these orders. You keep the sheet, so one sheet briefs a whole garrison, and an idle warden salutes. A blank sheet clears a warden's orders.
* **Sneak and use** the sheet on a warden or a statue to copy its orders onto the sheet.
* Only a warden's **owner** and their **teammates** can give it orders or copy them. Anyone can, for a warden nobody owns.
* A statue keeps its orders, and so does a statue you pick up. The sheet's tooltip lists its names.
* **Shooting on sight needs the server's go-ahead** (`on_sight_orders`). Without it, friends are still spared, and foes and everyone else are only shot if they attack: the sheet warns you.

Server options, under `[garrison]` (see [Configuration](Configuration)):

| Option | Default | |
|---|---|---|
| `retaliate` | on | Shoot back as above |
| `teammates_are_owners` | on | Teammates are friends |
| `on_sight_orders` | off | For PvP servers: Garrison Orders can have wardens shoot players on sight, as they do hostile mobs: the foes the orders name, or everyone they don't |

## 🗼 In the wild

**Ranger's Watchtowers** stand in forests, taigas, hills and savannas: an old post with three emplacements on its platform and a spruce warden that ran down long ago, slumped, a little cracked and nobody's. Patch it up and wind it, and it's yours. See [Structures](Structures).

## 🎄 At Christmas

From **24 to 26 December**, the days vanilla's chests turn into presents, every warden and every statue wears a **nutcracker**'s uniform: red coat, gold epaulettes, white breeches and black boots. Each keeps its own wooden head, so a spruce warden still looks like spruce. It goes by the date on each player's own computer.

## 🔍 Jade and WTHIT

Looking at a warden shows its spring, its owner and its orders; looking at a statue shows its wood, owner, cracks and orders.

## 🏆 Advancements

| Advancement | How |
|---|---|
| **Wind It Up** | Build a Bolt Warden and wind it up |
| **Field of Fire** *(challenge)* | Have a Bolt Warden of yours, with three or more posts to man, shoot down a captain |
