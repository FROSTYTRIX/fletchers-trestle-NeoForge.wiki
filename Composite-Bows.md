# Composite Bows

> Laminate two woods into one bow and keep the powers of both. *New in 2.6.0.*

Normally a bow's two limbs must be the same wood. Lay **two different woods** in
the [[Fletching Table|The Fletching Table]] instead and you build a **Composite
Bow**: one limb of each, and the stats of both.

> [!IMPORTANT]
> Composite bows are **off by default**. A server opts in by setting
> `composite_bows = true` under `[crafting]` in `fletcherstrestle-server.toml`.
> See [[Configuration]]. While it is off, mismatched limbs will not assemble at all.

## How the stats blend

| Property | Result |
| --- | --- |
| Draw time | The **average** of the two woods |
| Damage multiplier | The **average** of the two woods |
| Traits | **Every** trait either wood has |
| Effects | Both woods' effects apply |

So the numbers meet in the middle, but the perks stack. That is the whole point
of a composite, and the reason it is config-gated rather than watered down.

### Pairings worth trying

* **Crimson + Warped**: Ignited *and* No Gravity on one bow. Arrows that burn and
  fly perfectly flat.
* **Dark Oak + Birch**: lands between a slow hammer (35t, 1.6x) and a fast flicker
  (10t, 0.7x), giving a middling draw with respectable damage.
* **Jungle + Mangrove**: Agility *and* Amphibious, for moving and fighting in water.

See [[Materials & Stats]] for every wood's numbers and traits.

## How it looks

Both woods are visible on the item. Each limb shows its own wood, upper and lower,
so a composite is recognisable at a glance rather than only in the tooltip.

The tooltip names both woods on the limbs line and adds **Composite: blends both
woods**.

## Composite crossbows

A composite bow converted at the [[Crossbow Bench|The Crossbow Bench]] keeps both
woods, so composite crossbows work exactly the same way. See [[Modular Crossbows]].

## Spawning one directly

Ops can skip the pipeline entirely:

```
/ft give bow <limb> <riser> <string> [tuning] [lower_limb]
```

The command ignores the config, so it will hand you a composite even when crafting
one is switched off, and it says so when it does. See [[Commands]].
