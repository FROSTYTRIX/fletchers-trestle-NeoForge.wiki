# Configuration

> Customize your fletching experience. Fletcher's Trestle provides
> several options to balance difficulty and visual preference.

## 🛠️ Configuration Files

* **Client Settings:** `config/fletcherstrestle-client.toml`
* **Server Settings:** `config/fletcherstrestle-server.toml`

The files are the same on NeoForge and Fabric (Fabric reads them through Forge Config API Port). You can also edit them in game: from the Mods screen on NeoForge, or from [Mod Menu](https://modrinth.com/mod/modmenu) on Fabric (the same screen).

On **Minecraft 1.20.1** there's no config screen, and the server file is in each world's `serverconfig/` folder instead (a copy in `defaultconfigs/` is used for new worlds). The options are the same: see [[Minecraft 1.20.1]].

### Client (local UI only)

* `quiver_on_back` (default `true`, under `[rendering]`): show quivers on
  players' backs.
* `bow_on_back` (default `true`, under `[rendering]`): sling a modular bow the
  player isn't holding across their back.
* **Quiver HUD Position** (`quiver_hud_x` default `0`, `quiver_hud_y`
  default `15`, under `[hud_settings]`): adjust the X and Y coordinates
  of the Quiver ammo overlay on your screen. X is measured from the
  middle of the screen, Y down from the top.

### Server (synced & locked to server)

#### Tuning minigame difficulty

* `cursor_speed` (default `0.02`): speed of the cursor.
* `punish_multiplier` (default `3.0`): penalty multiplier for
  missing the sweet spot.
* `minimum_score` (default `0.2`): minimum quality score on a total
  miss.

#### Crafting

* `composite_bows` (default `false`): allows a bow to be built from
  **two different woods**. A composite averages the pair's draw time
  and damage but keeps every trait either wood has, which is strong
  enough that a server should opt in deliberately. While it is off,
  mismatched limbs will not assemble.

```toml
[crafting]
  composite_bows = true
```

See [[Composite Bows]] for what the toggle unlocks.

* `restring_repair` (default `0.5`): share of a weapon's durability one
  restring at the Fletching Table gives back.
* `retune_cost` (default `0.1`): share of durability a retune costs when
  you don't restring at the same time. A retune that would break the
  weapon is refused.

#### Marksmanship

Under `[marksmanship]`:

* `archery_skill_enabled` (default `true`): master switch for archery XP
  and the skill tree. Off, nobody earns XP or spends points, and skills
  and capstones have no effect.
* `xp_per_hit` (default `2`): archery XP for landing an arrow on a living
  target.
* `xp_headshot_bonus` (default `3`): extra XP when that hit is a headshot.
* `xp_per_kill` (default `5`): extra XP when the hit kills the target.
* `max_level` (default `50`): the archery level cap. Each level gives one
  skill point.
* `capstone_cost` (default `10`): skill points a capstone costs.
* `max_capstones` (default `2`): how many of the three capstones one
  archer may own. With the default `max_level` of 50, three maxed
  branches plus two capstones spend every point.

See [[Archery Skills]] for what counts as a headshot and what the
capstones do.

#### World

* `armed_mobs` (default `true`): whether skeletons, strays, bogged and
  pillagers can spawn with modular bows and crossbows. Which mobs, how
  often and which woods live in the `mob_armory` data map, see
  [[Modpack Integration]].

#### Garrison

Under `[garrison]`:

* `range` (default `16`): how far an emplacement shoots, in blocks.
* `scoped_range` (default `32`): its range with a scope fitted.
* `half_cone` (default `45`): degrees either side of its facing.
* `home_radius` (default `16`): how far a Bolt Warden strays from where it woke up, and how far from there it looks for emplacements.
* `run_down` (default `true`): whether a warden's spring runs down. Off, a warden wound once keeps going and never turns back into a statue.
* `spring_minutes` (default `120`): how many minutes a full spring lasts with nothing to do. Manning a post runs it down four times as fast.
* `spring_bolts` (default `256`): how many bolts a full spring fires, on top of that.
* `winding_minigame` (default `true`): skill checks while winding. Off, winding is a plain hold.
* `retaliate` (default `true`): whether wardens shoot at a player who hurts them, their owner or one of their posts, for half a minute. Never their owner, players in creative or spectator, or anyone when the server has pvp off.
* `teammates_are_owners` (default `true`): whether a warden treats its owner's teammates (vanilla teams, FTB Teams) as owners: it never shoots them and stands up for them too.
* `on_sight_orders` (default `false`): for PvP servers, whether [Garrison Orders](The-Garrison#-garrison-orders) can have wardens shoot players on sight, as they do hostile mobs: the foes the orders name, or everyone they don't. Off, wardens still spare the friends the orders name, and shoot players only when they attack.

See [The Garrison](The-Garrison) for how these play out.

#### Hunt

Under `[hunt]`:

* `natural_spawning` (default `true`): whether deer and pheasants spawn
  naturally. Spawn eggs work regardless.
* `ambush_damage` (default `1.25`, 1 to 4): the damage multiplier for an
  arrow loosed from hiding. See [[The Hunt]].

#### Eagles

* `natural_spawning` (default `true` since 2.3.0): master toggle for
  natural eagle spawning (mountain-biome spawn pool + nest worldgen
  feature). The spawn-egg item works regardless.

```toml
[eagles]
  natural_spawning = true
```

See [[Eagles]] for the full system the toggle gates.
