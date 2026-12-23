# Developer Info (API & Tags)

> Information for modders and pack makers who wish to extend or
> integrate with Fletcher's Trestle.

As of 2.0.0, **the bow and arrow material system is fully data-driven**
modpack makers can add new materials in JSON without writing any
Java. See the [[Modpack Integration]] page (or
[`MODPACK_INTEGRATION.md`](https://github.com/FROSTYTRIX/fletchers-trestle-NeoForge/blob/main/MODPACK_INTEGRATION.md)
in the source) for the full reference.

---

## 🏷️ Item Tags

A Fletching Table slot accepts any item a material def's `ingredient`
matches, so a new material needs **only** its def JSON (see
[[Modpack Integration]]). These tags are a second way in, for items you
want a slot to take without a def of their own.

| Tag | Slot it gates |
|-----|---------------|
| `fletcherstrestle:bow_risers` | Riser slot |
| `fletcherstrestle:bow_limbs` | Bow limb slot (pliable / steamed limbs) |
| `fletcherstrestle:rough_limbs` | Arrow shaft slot (unsteamed limbs) |
| `fletcherstrestle:bow_strings` | Bow string slot |
| `fletcherstrestle:arrow_heads` | Arrow head slot |
| `fletcherstrestle:arrow_fletching` | Arrow fletching slot |

(Before 2.10.1 a part also had to be in its tag: the slot took it, but
nothing came out.)

Other tags:

| Tag | Use |
|-----|-----|
| `fletcherstrestle:garland_strings` (item) | Strings a garland can be woven on |
| `fletcherstrestle:mechanisms` (item) | Fits the Crossbow Bench's trigger slot |
| `fletcherstrestle:quivers` (item) | Every quiver |
| `fletcherstrestle:enchantable/quiver` (item) | What Gathering and Sorting go on (holds `#quivers`) |
| `minecraft:dyeable` (item) | The mod adds its quivers, the modular bow and the hunting garb: dye recipe and cauldron wash, as for leather armour |
| `fletcherstrestle:garrison_golem_body` (block) | The T a Bolt Warden is built from (stripped logs and woods) |
| `fletcherstrestle:garrison_golem_core` (block) | The middle of a Bolt Warden's T (a gold block, and `c:storage_blocks/brass` where a mod adds one) |
| `fletcherstrestle:garrison_targets` (entity type) | Shot by emplacements even though they aren't hostile |
| `fletcherstrestle:garrison_ignores` (entity type) | Never shot by emplacements |
| `fletcherstrestle:game` (entity type) | Game: the antler head's bonus applies (deer, pheasants, rabbits, goats, hoglins) |
| `fletcherstrestle:hunting_garb` (item) | Head or chest pieces that conceal a hunter, half each |
| `fletcherstrestle:eagle_food` (item) | Tames, heals and breeds an eagle (raw rabbit, cod, salmon, venison, pheasant) |
| `fletcherstrestle:deer_food`, `pheasant_food` (item) | Tempts and breeds deer, pheasants |
| `fletcherstrestle:has_spawn/deer`, `has_spawn/pheasant` (biome) | Where they spawn |
| `fletcherstrestle:never_random` (any of the six material registries) | Never picked at random: the Fletcher's trades and the `random_assembly` loot function skip it. Holds the black hole head |

---

## 📦 Datapack Registries

Six datapack registries hold material definitions:

* `fletcherstrestle:bow_limb`: at `data/<pack>/fletcherstrestle/bow_limb/<id>.json`
* `fletcherstrestle:bow_riser`: at `data/<pack>/fletcherstrestle/bow_riser/<id>.json`
* `fletcherstrestle:bow_string`: at `data/<pack>/fletcherstrestle/bow_string/<id>.json`
* `fletcherstrestle:arrow_head`: at `data/<pack>/fletcherstrestle/arrow_head/<id>.json`
* `fletcherstrestle:arrow_shaft`: at `data/<pack>/fletcherstrestle/arrow_shaft/<id>.json`
* `fletcherstrestle:arrow_fletching`: at `data/<pack>/fletcherstrestle/arrow_fletching/<id>.json`

All six are **synced to clients**: modpacks must ship the datapack
on both server and client.

They take tags like any registry, under the registry's id:
`data/<ns>/tags/fletcherstrestle/<registry>/<tag>.json`. The black hole head's
`never_random` tag, for example, is
`data/fletcherstrestle/tags/fletcherstrestle/arrow_head/never_random.json`.

Schema for each JSON: ingredient + stats + optional texture override +
optional list of behaviors (effects). Full schemas in
[[Modpack Integration]].

---

## 🧩 Data Components

The mod uses custom **Data Components** to store assembly information
on items:

* `fletcherstrestle:bow_assembly`: stores limb, riser, and string ids
  plus a tuning float on a modular bow / crossbow.
* `fletcherstrestle:arrow_assembly`: stores head, shaft, and fletching
  ids on a modular arrow.

Material ids in these components are stored as **namespaced
`ResourceLocation` strings** (e.g. `"fletcherstrestle:oak"`,
`"mypack:steel"`). Legacy bare-path strings (`"oak"`) and pre-2.0.0
display-form strings (`"Dark Oak"`, `"High Tension"`) resolve through
a three-tier fallback for backward compatibility.

Other components used:
* `fletcherstrestle:quiver_selected_slot`: int, current selected
  ammo slot on a quiver.
* `fletcherstrestle:max_quiver_slots`: int, capacity of a quiver.
* `fletcherstrestle:bound_eagle`: UUID, eagle bound to an
  Eagle Whistle.
* `fletcherstrestle:warden`: the Bolt Warden a statue item holds (wood,
  logs, health, owner and name).
* `fletcherstrestle:orders`: Garrison Orders, on the sheet and on a
  statue item: `players` (a list of `name`, optional `id` UUID and
  `foe`) and `others_on_sight`.

---

## 🪄 Custom registry: `MaterialEffectType`

The effect vocabulary itself is **extensible** via a custom registry, on
both loaders. A companion mod can register new effect types (NeoForge shown;
on Fabric, `Registry.register` into `ModMaterialEffectTypes.REGISTRY` while
your mod initialises):

```java
public static final DeferredRegister<MaterialEffectType<?>> EFFECT_TYPES =
    DeferredRegister.create(
        net.frostytrix.fletcherstrestle.material.ModMaterialEffectTypes.REGISTRY_KEY,
        "mypack");

public static final Supplier<MaterialEffectType<MyCustomEffect>> MY_EFFECT =
    EFFECT_TYPES.register("my_effect",
        () -> new MaterialEffectType<>(MyCustomEffect.CODEC));
```

`MyCustomEffect` implements `MaterialEffect` and overrides whichever
lifecycle hooks it cares about (seven hooks total: see
[[Modpack Integration]]).

---

## 🪝 KubeJS bridge (no Java required)

Use the `fletcherstrestle:scripted_callback` effect type to attach
script-side behavior to a material def:

```js
const Callbacks = Java.loadClass(
    'net.frostytrix.fletcherstrestle.material.ScriptedEffectCallbacks');
const RL = Java.loadClass('net.minecraft.resources.ResourceLocation');

Callbacks.register(RL.parse('mypack:my_hit'), {
    onArrowHit: (arrow, hit) => { /* … */ }
});
```

Material JSON references it as
`{ "type": "fletcherstrestle:scripted_callback", "id": "mypack:my_hit" }`.

---

## ✅ No reserved ids

Every special behavior is an effect or a stat now, so no material id is
special-cased in code. The splash potion, resonance, grapple, rope,
phasing and black hole behaviors are the effects `splash_potion`,
`resonance`, `grapple`, `deploy_rope`, `phase_through_blocks` and
`black_hole`; the flax shake is the string stat `overdraw_shake`; and
Photosynthesis reads the limb stat `photosynthetic`. See
[[Modpack Integration]].
