# Configuration

> Customize your fletching experience. Fletcher's Trestle provides
> several options to balance difficulty and visual preference.

## 🛠️ Configuration Files

* **Client Settings:** `config/fletcherstrestle-client.toml`
* **Server Settings:** `config/fletcherstrestle-server.toml`

### Client (local UI only)

* **Quiver HUD Position** (`quiver_hud_x`, `quiver_hud_y`): adjust
  the X and Y coordinates of the Quiver ammo overlay on your screen.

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

#### Eagles

* `natural_spawning` (default `true` since 2.3.0): master toggle for
  natural eagle spawning (mountain-biome spawn pool + nest worldgen
  feature). The spawn-egg item works regardless.

```toml
[eagles]
  natural_spawning = true
```

See [[Eagles]] for the full system the toggle gates.
