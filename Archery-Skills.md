# Archery Skills

> A lightweight progression system that rewards you for using bows and crossbows. Introduced in the **2.1.0 Marksmanship** update.

## Earning XP
You gain **Archery XP** by landing arrows on living targets. XP is per-player and survives death.

| Action | XP (default) |
|--------|--------------|
| Land an arrow on a living target | **+2** |
| Headshot (see below) | **+3** bonus |
| The arrow hit kills the target | **+5** bonus |

All values are configurable, and the whole system can be toggled off: see [[Configuration]].

**What counts as a headshot.** No per-mob setup: the hitbox's shape decides. On upright mobs (players, zombies, skeletons, creepers) it's the top 30% of the hitbox. On long, low mobs (cows, pigs, horses, wolves, spiders) the head is out front, so it's the front of the body at head height, whichever side you shoot from.

## Levels
The level curve is a simple quadratic: the cumulative XP to reach level **L** is `10 × L²`. Each level grants **one skill point**. The default level cap is **50**.

When you level up you get a chat message, a sound, and a skill point to spend.

## The Skill Tree
Press **`K`** (default) to open the skill screen and spend your points. There are three branches, each up to **rank 10**:

| Branch | Effect at max rank |
|--------|--------------------|
| **Draw** | Faster draw - down to **0.8×** draw time. |
| **Crit** | Critical hits - up to **30%** chance for bonus arrow damage. |
| **Aim** | Steadier aim - down to **0.7×** spread, plus a longer grace window before flax-string shaky-aim kicks in. |

Skills apply to both **Modular Bows** and **Modular Crossbows**.

## Capstones
Max a branch and a **capstone** lights up at its tip (the **+** button becomes a **★**). Each costs **10 points** and you may own **two of the three**: at the default level cap of 50 that spends every point exactly, so the last stretch of levelling becomes a choice of build. Hover a capstone on the skill screen to read it.

| Capstone | Branch | Effect |
|----------|--------|--------|
| **Snap Shot** | Draw | Release within about a third of a second of reaching full draw: **no spread** and **+10% damage**. A glint off the string and a chime tell you that you nailed it. |
| **Called Shot** | Crit | **Headshots always crit** (x1.5). Never stacks with a lucky crit roll. |
| **Dead Calm** | Aim | **Sneak and hold still for a second**: no spread on bows and crossbows, no flax-string shake, and a scoped crossbow zooms one step further. A soft chime tells you when the calm settles. |

Cost and the two-of-three limit are server config (`capstone_cost`, `max_capstones`), see [[Configuration]].

## Commands
Operators can inspect and adjust progression with the [[Commands]] tree:

```
/ft archery info          # show your level, XP and skill ranks
/ft archery xp <amount>   # grant XP
/ft archery max           # max out every branch
/ft archery reset         # wipe progression
```

(`/archery …` works as a top-level alias too.)

## See also
* [[Marksmanship Advancements]]: milestones tied to your skill level.
* [[The Fletcher's Guide]]: in-game book with a visual skill-tree page.
