# The Garrison

> A crossbow **Emplacement** and the **Bolt Warden**, a clockwork golem that crews it. The post is inert on its own and the warden has no weapon of its own: together they defend your base along the sightlines you choose.

> 🚧 **Work in progress.** A first playable version: the models and textures are placeholders, and the numbers and behaviour may still change.

## 🔩 Building a Bolt Warden

Stand three **stripped logs** in a row on top of a fourth, like a T (the arms can run either way). Use a **Mechanical Trigger** on the middle log of the top row. The logs become a Bolt Warden, facing you.

The trigger is its clockwork heart: when a warden is destroyed it drops the trigger again, with a couple of logs. Building one earns the **Wind It Up** advancement.

## 🏹 The Emplacement

| | |
|---|---|
| **Recipe** | Iron ingot on top; iron, log, iron; log, empty, log |
| **Facing** | The way you look when you place it: the middle of its firing cone |
| **Cone** | 45° either side of the facing |
| **Range** | 16 blocks, 32 with a Scope fitted |

* **Right-click with a crossbow** to mount it (modular or vanilla).
* **Right-click with a quiver** to fit its ammunition, and **with arrows** to top the quiver up.
* **Empty-handed**, you take back the quiver first; **sneak** to take the crossbow.
* A **comparator** reads how full the quiver is.
* A **redstone signal** holds its fire, and no warden will crew it.
* Breaking it drops the crossbow and the quiver.

## 🛡️ How a warden works

* It stays within **16 blocks** of where it was built and crews **any** emplacement in that area, so one warden can serve several posts and several wardens can share a garrison. A post is only ever crewed by one at a time.
* When a hostile mob enters a loaded post's cone and the post can see it, the nearest free warden **runs to that post**, stands behind it and fires.
* It **reloads at the crossbow's own charge time**, so tuning and Quick Charge make a faster post. A **Magazine** loads several bolts and fires them in a burst.
* It leads moving targets and aims high enough to cover the drop.
* With nothing left to shoot at, it stands down after a few seconds and goes back to pottering around.

## ⚖️ Rules of engagement

* Wardens only shoot **hostile mobs**. Never players, villagers or animals.
* They **hold fire** while anything that isn't hostile stands in the line of the shot.
* Every shot costs the crossbow **durability**: the garrison needs a fletcher.
* Bolts can be **picked back up**: the ammunition was yours.
* Kills give **no archery XP**: the warden is the shooter.
