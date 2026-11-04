# Eagles

> A feathered companion. Eagles fetch your shot arrows, dive on what you
> mark, roost on perches and in nests, and ride thermals over the
> mountains they live in. Wild ones can be tamed.

---

## Acquiring an eagle

### Spawn Egg

The **Eagle Spawn Egg** is in the creative tab.

### Wild eagles

Wild eagles live on exposed, sunlit ridges in mountain biomes, around
naturally generated **Eagle Nests**. They aren't hostile to players.

---

## Taming

Feed a wild eagle **raw rabbit, cod, salmon, venison or pheasant** until it bonds (each
feeding has a 30% chance). A tamed eagle:

- **Keeps you company, falconry style.** While you're on the move it
  circles overhead, a little ahead of where you're heading. Stand still
  for a few seconds and it comes down to a lookout nearby, a post, a
  branch or the top of a wall, and waits there until you set off again.
  Under a roof or underground it stays close and lands sooner.
- Catches up by teleporting if it's left more than 48 blocks behind.
- **Flies as your wingman** when you take off on an elytra, matching your
  speed off your right wingtip.
- **Guards you** (on by default): when a mob hurts you, it stoops on the
  attacker. Players and your own pets are never targeted. Turn it off with
  the whistle's orders.
- **Goes fishing** now and then when it's idle near water: it stoops to the
  surface and brings you a fish from the vanilla fishing catch, the same way
  it brings back arrows.
- Calls out when it lands beside you.
- Sits / stands on command (right-click with an empty hand). Told to sit
  in mid-air, it glides down first.
- Can be addressed by an [Eagle Whistle](#eagle-whistle).

---

## Care

- **Healing.** Feed a hurt eagle raw rabbit, venison or pheasant (heals 3 hearts) or fish (2 hearts).
  A hurt eagle always eats to heal first; only a healthy one goes into love mode.
- **Injury.** Below 30% health an eagle **can't fly**: it glides down, one wing
  hanging loose, and limps along the ground at half speed. Its owner is told
  once. A tame eagle stays grounded until you feed it back up; a wild one
  mends slowly on its own.
- **Moulting.** Every 5 to 10 minutes a tame eagle sheds a **brown feather**
  (wild ones about half as often): a slow, free source of fletching.
- **Waxing.** Use a **honeycomb** on your eagle to set its feathers, like
  waxing copper: no more moulting. A waxed eagle gives off the odd wax
  sparkle. Rain, a swim or a splash from a water bucket washes it out.
- **Dropping prey.** Hit in the air, an eagle lets go of whatever it's
  carrying: prey, a fish, or the arrows it was fetching.

---

## Fetch mode

The headline ability: a tamed eagle picks up arrows you've shot and
returns them to your inventory.

- Toggle fetch mode per-eagle (right-click with the Eagle Whistle, or
  via the eagle's interaction menu).
- The eagle's "beak inventory" holds up to **16 arrows of mixed
  types** before it has to come back to drop them off.
- Has a built-in unstuck guard: if the eagle's pathing or busy state
  gets confused, it resets cleanly instead of standing frozen.

---

## Hunting

With a tamed eagle nearby, **aim through a spyglass** at a mob for three
seconds to mark it. The eagle **stoops** on it like a real raptor:

1. It climbs high above the target, on the side it's coming from.
2. It folds and **dives** at speed, leading a moving target.
3. Each strike does its attack damage (3) and makes the target **glow**
   for 3 seconds, so you can see it through the trees.
4. It pulls up, circles, climbs, and goes again.

The eagle softens and spots the target; the kill is yours. If the target
is under cover there's no dive to be had, so it circles overhead marking
it instead. Players and your own pets are only ever marked, never
struck. It gives up after a minute, or once the target dies.

### Wild hunting

In daylight, wild eagles hunt for themselves every few minutes: a
**rabbit** or a **pheasant** in the open, or a **fish** just under the surface, taken in a
single stoop and **carried off in the talons**. With a nest, the eagle flies
the meal home and feeds any **eaglets** there, which grow faster for it;
without one, it lands on a lookout to eat.

### Nest defence

Wild eagles with **eggs or eaglets** won't let you near the nest. Come
within 10 blocks and the parents screech and circle; the first two dives
are bluffs that pull up just over your head, but stay close to the nest
and the next ones hit. Back off and they leave you alone.

---

## In flight

Eagles fly like birds rather than like a vanilla flying mob:

- **Momentum and banking.** They keep their speed, turn in smooth banked
  curves, dive much faster than they climb, and slow down as they arrive
  instead of overshooting.
- **They look ahead.** Hills, trees and walls are flown over or around
  without stopping; the grid pathfinder is only used when the way is
  genuinely closed in, and even then the route is flown as a curve.
- **Thermals.** With nothing to do, an eagle circles wide and climbs over
  its territory, glides off to the next thermal, and now and then comes
  down to rest on its nest or a high lookout.
- **Ridge soaring.** Over a steep mountainside it rides the updraft
  instead, beating back and forth along the slope just above the crest.
- **Day and night.** Eagles fly in good daylight. At dusk a roaming eagle
  heads for its nest or a high lookout and **roosts** there till morning,
  head tucked back over its shoulder; any eagle standing still at night
  dozes off the same way. In the rain they come down and wait it out; in a
  thunderstorm they shelter under a tree's leaves.
- **What it carries shows**: prey, a fish, or a bundle of fetched arrows
  hangs from its talons.
- **Landings.** It comes in on a long glide and flares its wings to touch
  down exactly, on a perch, a nest or a fence post.

---

## Eagle Whistle

A craftable utility item for remote control of your eagles.

- **Bound mode**: sneak-right-click an eagle to bind the whistle to
  that specific eagle. The whistle now controls *only* that eagle.
- **Open mode**: leave the whistle unbound. It addresses any tamed
  eagle of yours within range.

- **Right-click in air** cycles the addressed eagles' **orders**: fetch and
  guard, fetch only, guard only, neither.
- **Sneak + right-click in air** **recalls** them: each drops what it's doing
  (a hunt, a perch, a fetch, though it still brings back any arrows it picked
  up) and comes straight in to land beside you.

---

## Eagle Perch (block)

A craftable block. Claim one for a tamed eagle, and whenever you're
away (more than 32 blocks off, offline, or in another dimension) it
glides home and lands on the crossbar to wait for you. Come back within
12 blocks and it wakes up and rejoins you.

---

## Eagle Nest (block) & egg-hatching

The nest is the eagle's nursery:

- Auto-fills with **eagle eggs** over time as long as a tamed eagle
  is nearby.
- Eggs hatch into baby eagles on a timer; baby eagles grow into adults
  and inherit owner-bond from the parent.
- In wild generation, mountain ridges may spawn nests with 0–3 eggs
  and 1–2 wild eagles guarding the nest.

---

## Turning wild spawning off

Wild eagles spawn by default. To turn them off, edit
`config/fletcherstrestle-server.toml`:

```toml
[eagles]
  natural_spawning = false
```

This stops both the spawn pool and nest generation; the spawn egg still
works.
