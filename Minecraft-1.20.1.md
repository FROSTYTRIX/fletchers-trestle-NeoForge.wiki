# Minecraft 1.20.1

> Fletcher's Trestle 2.10.1 also runs on Minecraft **1.20.1**, on **Forge** (47.1.3 or newer). The same jar works on **NeoForge 1.20.1**. There's no Fabric version for 1.20.1.

The 1.20.1 version has everything 2.10.1 has on 1.21.1, so the rest of this wiki applies to it too, apart from the few things below. It gets bug fixes from now on: new features come out on 1.21.1.

## 📥 Installing

1. Install [Forge](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html) 47.1.3 or newer for Minecraft 1.20.1 (or [NeoForge](https://neoforged.net/) 1.20.1). Minecraft 1.20.1 runs on Java 17.
2. Download the jar named `fletchers-trestle-Forge-1.20.1-…` from [Modrinth](https://modrinth.com/mod/fletchers-trestle) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fletchers-trestle).
3. Drop it in your `mods` folder, as in the [[Installation Guide]].

## 🧭 What's different on 1.20.1

| | 1.21.1 | 1.20.1 |
|---|---|---|
| Trial Chamber loot | Bows, crossbows, enchanted books, pale oak limbs, flax | 1.20.1 has no Trial Chambers, so their loot is in older chests: the supply chests' in half of all dungeon chests, the vaults' in half of all stronghold corridor chests, the ominous vaults' in one ancient city chest in five |
| Pale oak limbs | Found in Trial Chamber vaults and supply chests | Found in dungeon, stronghold corridor and ancient city chests |
| Armed mobs | Skeletons, strays, bogged, pillagers | Skeletons, strays, pillagers (no bogged in 1.20.1). Skeletons in mangrove swamps still carry mangrove |
| [[Gale Force|Enchantments]]'s gust | Wind charge sound and particles | A dragon's wing beat and puffs of cloud |
| Pale oak shaft backstab sound | Wind charge burst | Critical hit |
| Config screen | In game | None: edit the files (below) |
| Server config file | `config/fletcherstrestle-server.toml` | `serverconfig/fletcherstrestle-server.toml` in each world (a copy in `defaultconfigs/` is used for new worlds) |
| Worn quivers | Curios (NeoForge), Trinkets (Fabric) | Curios |
| Potion Blender | Supported | Not supported |
| Farmer's Delight tags | `c:foods/raw_chicken`, `c:foods/cooked_chicken`, `c:foods/raw_meat`, `c:foods/cooked_meat` | `forge:raw_chicken`, `forge:cooked_chicken` |

The client file is `config/fletcherstrestle-client.toml` on both. Every option is the same: see [[Configuration]].

## 🛠️ For modpacks and datapacks

Datapacks use 1.20.1's folder names (`recipes`, `loot_tables`, `advancements`, `structures`, `tags/items`, `tags/blocks`...), and recipe results name their item with `"item"`, not `"id"`. The mod's own registries (limbs, risers, strings, heads, shafts, fletchings, attachments) and data maps read the same JSON as on 1.21.1. See [[Modpack Integration]] and [[Developer API & Tags]].
