# QuarterMaster Modding Wiki

Everything a mod author can use in QuarterMaster (QM) for *Mud and Blood* v0.5.3b, from swapping a sound to patching the game's code and publishing the mod.

The pages are grouped by what they change. **Getting started** covers what every mod has, how the data tables work, and the game's modes. Five groups follow, one for each part of the game: soldiers and the commander, weapons and fire support, vehicles, battles and the Campaign, and the battle map. Their pages need no code, only a few lines of TOML, and each ends with the `QM` module that does the same from Lua; the few tables there that only a faction takes say so. After them come faction mods, code and Lua, working with other mods, testing and publishing, and reference pages to look things up in.

The examples share one made-up mod, **Example Mod** (`example_mod`).

## Where to start

| You want to... | You need | Read |
|---|---|---|
| Replace sounds, music, sprites or fonts | Files in a folder. No code. | [What a mod is](#what-a-mod-is), [Replacing art and sound](#replacing-art-and-sound-assets) |
| Learn how the data tables work, or keep something to part of the Campaign | A few lines of TOML. No code. | [Game data](#game-data-qmtoml) |
| Change one game mode only (the Campaign, Classic, advanced trench mode, rush, a special event), or check which mode a table reaches | A key on some tables, or a few lines of Lua. | [Game modes](#game-modes) |
| Change soldiers' buffs, perks, classes and skills or the commander's abilities, or give soldiers a battery, stamina or ammunition to spend | A few lines of TOML. No code. | [Buffs and perks](#buffs-and-perks), [Classes and skills](#classes-and-skills), [Commander abilities](#commander-abilities), [Resources](#resources) |
| Change how weapons behave, what the dead and the supply crates leave, or add grenades, mortars, artillery, air strikes, drones or aircraft | A few lines of TOML. No code. | [Weapon behaviour](#weapon-behaviour), [Loot and weapon pools](#loot-and-weapon-pools), [Ordnance](#ordnance), [Fire support](#fire-support), [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) |
| Change how vehicles fight, or give them turrets, images, guns and wrecks of their own | A few lines of TOML. No code. | [Vehicle numbers](#vehicle-numbers), [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), [Vehicle wrecks and debris](#vehicle-wrecks-and-debris) |
| Change the Campaign's maps, the enemy's waves, battle conditions or objectives | A few lines of TOML. No code. | [Campaign maps and waves](#campaign-maps-and-waves), [Battle conditions](#battle-conditions), [Objectives](#objectives) |
| Build battle maps, place objects, give buildings walls and cover, or add civilians | A few lines of TOML. No code. | [Map types](#map-types), [Map objects](#map-objects), [Structures](#structures), [Civilians](#civilians) |
| Put a different army on one side | One data file plus art and sound. No code. | [Faction mods](#faction-mods-factiontoml) |
| Change a number or a line in the game | A few lines of TOML. | [Changing game code](#changing-game-code-qmtoml) |
| Add your own Lua code | TOML plus Lua. | [Adding your own Lua files](#adding-your-own-lua-files), [Events, saves and the AI](#events-saves-and-the-ai) |
| Give players settings, keybinds or a menu page | A `config.toml`, plus Lua to act on it. | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) |
| Make your mod work with another mod | Anchors and compatibility patches. | [Working with other mods](#working-with-other-mods), [Compatibility patches](#compatibility-patches-and-adjusted-copies) |
| Look up a game table or function, or a key | | [Game reference](#game-reference), [Quick reference](#quick-reference) |
| Test, debug, package, publish | | [Testing and debugging](#testing-and-debugging), [Packaging and publishing](#packaging-and-publishing), [Tools](#tools) |
| Make mods inside the launcher, with checks as you type | A workspace folder. | [The Mod Engine](#the-mod-engine) |

This wiki describes the newest version of QuarterMaster, the one at the top of the [changelog](../Quartermaster/CHANGELOG.md).

---

<!-- group: Getting started -->

# What a mod is

## How QuarterMaster loads mods

QuarterMaster never changes the game's files on disk. A small library (`winmm.dll`) sits next to `mnb.exe` and loads with the game. Each time the game loads one of its own Lua files, QuarterMaster edits the text in memory first, using the patches from every enabled mod. Remove the mods and the game is vanilla again.

The launcher keeps your mods in a library and builds a `Mods` folder for the active profile, which the game reads. While you develop, the launcher can run the mods of a workspace folder as they are instead (see [Testing and debugging](#testing-and-debugging)).

## The files in a mod

A mod is a folder (or a `.zip` of one). Every file is optional, but the mod must contain something QuarterMaster can load.

```
ExampleMod/
  mod.json          who the mod is: id, name, version, what it needs
  qm.toml           changes to game data and game code (patches)
  config.toml       settings, keybinds and menu entries
  faction.toml      a faction that replaces the Allies or the Germans
  structures.toml   walls, windows and cover on buildings and map objects
  assets/           sounds, music, sprites and fonts that replace the game's
  example.lua       your own Lua files, loaded through qm.toml
  README.md         shown on the mod's page when published
```

| File | Read by | Needed when |
|---|---|---|
| `mod.json` | Launcher and game | Always recommended. Without it the mod is named after its folder. |
| `qm.toml` | Game | You change game data ([Game data](#game-data-qmtoml)) or change or add game code. |
| `config.toml` | Game and launcher | You offer settings, keybinds or menu entries. |
| `faction.toml` | Game | You make a faction. |
| `structures.toml` | Game | You give buildings and map objects [walls, windows and cover](#structures-structurestoml). |
| `assets/` | Game | You replace or add art and sound. |

Other layouts QuarterMaster accepts:

- **A version folder.** `ExampleMod/1.0.0/mod.json` and so on. When the top folder has no mod files, the newest version folder is used. The launcher's library stores mods this way.
- **A zip.** `ExampleMod.zip` in the Mods folder works like the folder, with the files in one folder inside it (`ExampleMod/mod.json`, as `qm pack` builds it) or loose at its top. The launcher unpacks zips on import, so this matters only for zips placed by hand.
- **One copy per mod id.** When two folders or zips in the Mods folder have the same mod id, only one loads: a folder before a zip, otherwise the first by name. `qm validate` shows a warning for the other.
- **Several patch files.** Every `.toml` file under a `qm/` subfolder of the mod is loaded as a patch file too, in file-name order, for splitting a large mod.
- `quartermaster.toml` is another name for `qm.toml`.

An empty file named `.qmignore` in a mod folder makes QuarterMaster skip it.

Template: [`empty`](#starting-from-a-template).

## mod.json

`mod.json` identifies the mod and says how it relates to other mods.

```json
{
  "$schema": "../../Quartermaster/schemas/mod.schema.json",
  "schema_version": 1,
  "id": "example_mod",
  "name": "Example Mod",
  "version": "1.0.0",
  "authors": ["Your Name"],
  "description": "A short sentence about what the mod does.",
  "category": "Gameplay",
  "tags": ["Example"],
  "load_priority": 50,
  "game_version": ">=0.5.3"
}
```

Only `id`, `name` and `version` are required. The `$schema` line gives completion and error checking in editors that support JSON Schema; point it at your copy of the schema (`qm schema --out <folder>` writes one).

| Key | Meaning |
|---|---|
| `id` | The mod's permanent identifier: 1 to 64 lowercase letters, digits, `_` and `-` (`example_mod`). The site's mod list takes no other id; `qm lint` and the Mod Engine warn about one, and packing a release refuses it. Other mods, saves and settings refer to it, so don't change it after release. |
| `name` | The name players see. |
| `version` | A version such as `1.0.0`. Raise it with every release. |
| `authors` | A list of names. A single `"author": "Your Name"` is also accepted. |
| `description` | A short summary. |
| `category` | One of `Core`, `UI`, `Gameplay`, `Content`, `Audio`, `Visuals`, `Tools`, `Dev`, `Modpack`, `Other`; `qm lint` warns about any other. |
| `tags` | Free-form labels for searching. |
| `load_priority` | When the mod's changes run compared with other mods. Lower numbers run first. Default 50. Mods that others build on use low numbers (5 or 10); tools that should run last use high ones (90). |
| `game_version` | The game versions the mod supports, as a range (`">=0.5.3"`). |
| `entry_patch` | The patch file name, if it isn't `qm.toml`. |
| `homepage`, `github`, `nexus` | Links shown on the mod's page. |
| `update_keys` | Where the launcher looks for updates: `"GitHub:owner/repo#ExampleMod.zip"` or `"Nexus:1234"`. |
| `relationships` | How the mod relates to other mods (below). |
| `min_qm`, `qm_features` | The QuarterMaster version or features the mod needs. See [Feature gates](#feature-gates-min_qm-and-qm_features). |
| `overrides` | Launcher code-check findings you have reviewed and want silenced. See [Code checks](#code-checks). |
| `save_content` | Weapons the mod adds, with the game weapon each becomes while the mod is off. See [Saves and your mod](#saves-and-your-mod). |

### Relationships

```json
{
  "relationships": {
    "requires": { "other_mod": ">=1.0.0" },
    "recommends": { "another_mod": "*" },
    "conflicts": { "old_mod": "<2.0.0" },
    "load_after": ["other_mod"],
    "load_before": [],
    "provides": []
  }
}
```

| Key | Meaning |
|---|---|
| `requires` | Mods this mod can't run without, each with a version range. If one is missing or fails to load, this mod is skipped too. |
| `recommends`, `suggests` | Mods that go well with this one. Shown to the player; nothing is enforced. |
| `conflicts` | Mods (and versions) that can't run together with this one. |
| `load_after`, `load_before` | Ordering only: load after or before these mods when they are present. No error if they are missing. |
| `provides` | Other ids this mod answers to. A mod that `provides` `"other_mod"` satisfies another mod's `requires` on `other_mod`. |

Version ranges use `>=`, `<=`, `>`, `<`, `=`, `^` and `~`, combined with spaces (`">=1.2 <2"`). `"*"` means any version.

You often want both `requires` and `load_after`: the first says the other mod must be there, the second that your changes run after its changes.

### Saves and your mod

The game keeps a save in the `player` table and writes all of it, so anything your mod puts there stays in the save after the mod is turned off.

**Values.** When your code sets `player.<name> = ...` for a name the game's own code never sets, the value is recorded as your mod's (`player._qm_meta` lists the profile, the enabled mods and the values each writes). When no profile on that save slot loads your mod any more, the launcher's Saves screen says the save holds values from it and offers **Clean up**. Clean up runs only when the player asks, makes a backup first, and removes only values that one mod alone wrote. Use a name of your own (`player.example_mod_points`, not `player.points`) so the value is yours alone.

**Weapons.** A saved soldier carrying a weapon your mod adds would break the save once the mod is off, because the game no longer knows the weapon. Declare your weapons in `mod.json` with the game weapon each becomes:

```json
{
  "save_content": {
    "weapons": {
      "example_rifle": "k98",
      "example_smg": "mp40"
    }
  }
}
```

The key is your weapon's tag; the value is one of the game's weapon tags (the K98 when it is not one). While your mod is off, a saved weapon with one of these tags is rebuilt as its base weapon when the save loads, in squads, class unlocks and swapped weapons. While it is on, nothing changes, and a test launch without mods leaves saves alone. A `faction.toml` needs no entry; factions handle their own weapons ([Players, profiles and saves](#players-profiles-and-saves)).

An undeclared weapon is caught only when the game could not draw it: a soldier's weapon the game neither knows nor has a `top_<tag>` image for becomes the K98 when the save loads, and the log names it. Before a launch, the launcher also says when the profile's save slot was last played with mods the profile does not load.

## Feature gates: `min_qm` and `qm_features`

A mod that uses newer QuarterMaster features says so in `mod.json`. A QuarterMaster that lacks one skips the mod, and every mod that requires it, and tells the player why ("needs QuarterMaster 1.8.0 or newer (this is 1.7.0)") instead of loading it half-working.

```json
{
  "min_qm": "1.8.0",
  "qm_features": ["anchors", "apply_as"]
}
```

`min_qm` is a version (`"1.8.0"` means that version or newer) or a range (`">=1.8 <2"`); a value that is not a version also skips the mod. `qm_features` lists features by name: the ones the mod uses, and only those. You don't have to write the list yourself: the [Mod Engine](#the-mod-engine) adds a name to it each time it checks the mod and finds the name missing, and so does `qm lint <mod> --fix`. Without `--fix`, `qm lint` names the missing ones in a single warning. The gates cover a whole mod; a single patch or entry can't be gated.

For `faction.toml` this matters most: an older QuarterMaster can't read a table it doesn't know and leaves the whole faction out. `ordnance`, `ordnance_tables`, `skills`, `weapon_kinds`, `placed_objects`, `map_variants`, `objectives`, `wave_tables`, `guided_ordnance`, `loiter_ordnance` and `aircraft_ordnance` also tell QuarterMaster to add the hooks in the game's code that those features work through; a faction gets them from the keys it sets. Patch-level `requires` has no feature name; if your mod depends on it being checked, set `min_qm`.

Each page names the feature its keys need. The full list, oldest first:

| Feature name | List it when you use | Since |
|---|---|---|
| `overrides` | `[[overrides]]` entries | 1.6.0 |
| `anchors` | `anchors`, `within`, `sites`, `replace_anchors` | 1.6.0 |
| `regex_anchors` | Anchors on regex patches | 1.6.0 |
| `stack_hint` | The `stack` key | 1.6.0 |
| `stack_rules` | `stack_below` / `stack_above` in an override | 1.6.0 |
| `apply_as` | `apply_as = "edits"` | 1.6.0 |
| `skip_hunks` | `skip_hunks` in an override | 1.6.0 |
| `run_as` | Adjusted copies that run as their base mod (written by the launcher) | 1.6.0 |
| `min_qm` | The `min_qm` key itself | 1.6.0 |
| `sprite_sizes` | `[sprites]` rules, or images that rely on being shown at the original's size | 1.8.0 |
| `asset_choices` | `[[asset_choices]]` entries | 1.8.0 |
| `short_patches` | Patches in the short form: `[[pattern]]`, `[[regex]]`, `[[copy]]`, `[[module]]` | 2.0.0 |
| `config_submenus` | `type = "submenu"` options | 2.0.2 |
| `events` | `QM.Events` in Lua | 2.1.0 |
| `ordnance` | `QM.Ordnance` or `QM.Explosions` in Lua, or `[[ordnance]]` in `faction.toml` | 2.2.0 |
| `skills` | `QM.Skills` in Lua, or `[[skills]]` in `faction.toml` | 2.2.0 |
| `ranks` | `[ranks]` in `faction.toml` | 2.2.0 |
| `faction_sprite_sizes` | `[sprites]` entries with a size or a place in `faction.toml` | 2.2.0 |
| `sprite_transforms` | `offset`, `draw_size`, `rotate` or `flip` in a `[sprites]` rule of `qm.toml` | 2.2.0 |
| `grenade_reskins` | An `[[ordnance]]` entry with `reskin` in `faction.toml` | 2.2.2 |
| `skill_backdrops` | `backdrop` or `sprite_icon` on a skill in `faction.toml` | 2.2.2 |
| `faction_intro` | `[intro]` in `faction.toml` | 2.2.2 |
| `promotion_skill` | `promotion_skill` in the `[ranks]` of `faction.toml` | 2.2.2 |
| `weapon_traits` | `heavy_hits`, `suppressed` or `reveal_chance` on a weapon or kind in `faction.toml` | 2.2.2 |
| `weapon_kinds` | `[weapon_kinds]`, or `kind`, `replaces_pickup` or another behaviour key on a weapon in `faction.toml`; `QM.Weapons` in Lua | 2.2.2 |
| `faction_sides` | An `[allied]` or `[axis]` table in `faction.toml` (both sides in one file) | 2.2.2 |
| `faction_blocks` | [`[[faction]]` blocks](#both-sides-in-one-file) in `faction.toml`, one per side, or an `id` on an `[allied]` or `[axis]` table | 2.4.0 |
| `ordnance_replaces` | `replaces` or `sides` on an `[[ordnance]]` entry in `faction.toml`, or in `QM.Ordnance.register` | 2.2.2 |
| `ordnance_effects` | An `[[ordnance]]` `explosion` that is one of the game's grenade effects (`smoke`, `molotov`, ...) | 2.2.2 |
| `ordnance_speed` | `speed` on an `[[ordnance]]` entry | 2.2.2 |
| `weapon_prone` | `prone` on a weapon or kind in `faction.toml` | 2.3.0 |
| `weapon_melee` | `melee_damage`, `melee_skill` or `melee_defense` on a weapon or kind in `faction.toml` | 2.3.0 |
| `vehicle_damage` | `vehicle_damage` on a weapon or kind in `faction.toml` | 2.3.0 |
| `strings` | `[strings]` in `qm.toml` or `faction.toml`; `QM.Strings` in Lua | 2.3.0 |
| `buffs` | `[buffs]` in `qm.toml` or `faction.toml`, or `buff` on a weapon, kind, skill or class; `QM.Buffs` in Lua | 2.3.0 |
| `vehicles` | `stats`, `scale`, `deflect`, `deflect_behind` and `swap` on a faction's vehicle; `[vehicles]` in `qm.toml`; `QM.Vehicles` and the `vehicle_spawned` event in Lua | 2.3.0 |
| `ordnance_walls` | `wall_immune`, `wall_pass` and `wall_pass_range` on ordnance | 2.3.0 |
| `ordnance_scatter` | `scatter` on ordnance | 2.3.0 |
| `perks` | `[perks]` in `qm.toml` or `faction.toml`; `QM.Perks` and the `perk_gained` event in Lua | 2.3.0 |
| `abilities` | `[abilities]` in `qm.toml` or `faction.toml`; `QM.Abilities` in Lua | 2.3.0 |
| `conditions` | `[conditions]` in `qm.toml` or `faction.toml`; `QM.Conditions` and the `condition_start` event in Lua | 2.3.0 |
| `vehicle_variants` | `[[vehicle_variants]]` and a vehicle's `weight` in `faction.toml`; `QM.Vehicles.variant` in Lua | 2.3.0 |
| `item_pools` | An item pool (`loot`, `ammo_loot`, `supply`), or `weights` or `only` on any pool, in `faction.toml`; `[pools]` in `qm.toml`; `QM.Pools` in Lua | 2.3.0 |
| `ordnance_vehicle_damage` | [`vehicle_damage`](#against-vehicles) on ordnance: what its explosion does to each vehicle | 2.4.0 |
| `buff_numbers` | [QuarterMaster's buff numbers](#quartermasters-buff-numbers): `plates`, `morale_resist`, `bleed_resist`, `wall_pass_bonus`, `block_front`, `morale_damage`, `ammo_bonus` and `max_ammo_bonus` | 2.4.0 |
| `buff_auras` | [`held_by` and `aura`](#auras-unit-and-rank-buffs) on a buff: held by a class, unit, rank, side or vehicle, and given to those around its holder | 2.4.0 |
| `combat_events` | The events [`soldier_killed`, `vehicle_destroyed`, `promoted`, `skill_level`, `battle_won` and `battle_lost`](#kills-promotions-and-battle-results) | 2.4.0 |
| `mod_save` | [`QM.Save`](#mod-data-in-the-save-qmsave): a mod's own values kept in the save | 2.4.0 |
| `debrief_lines` | [`QM.Debrief`](#lines-after-a-battle-qmdebrief): a mod's lines on the screens after a battle | 2.4.0 |
| `ordnance_tables` | `[[ordnance]]` and `[[explosions]]` in `qm.toml` | 2.4.0 |
| `icon_files` | An `icon` from a file on a perk, ability or condition in `qm.toml` | 2.4.0 |
| `faction_unit_tags` | `[units.<unit>]` for `grunt` and the Axis units from `ss` on, and `keep_game`, in `faction.toml` | 2.4.0 |
| `condition_sprites` | `sprites` on a battle condition, in `qm.toml` or `faction.toml` | 2.4.0 |
| `campaign_where` | A [`where`](#where-in-the-campaign-where) block on a battle condition, in `qm.toml` or `faction.toml` | 2.4.0 |
| `campaign_maps` | [`[campaign]`](#campaign-maps-campaign): the map builder of Campaign steps, snow and images while a map holds, in `qm.toml` or `faction.toml` | 2.4.0 |
| `new_images` | `new = true` on a faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds) entry: an image the game does not have | 2.4.0 |
| `unit_own_size` | [`own_size`](#unit-art-unitsunit) on a faction's `[units.<unit>]`: frames drawn at their file's own size | 2.4.0 |
| `condition_call_ins` | A battle condition's [call-ins through the battle](#battle-conditions-conditions) (`every`, `first`, `times`, `by`) and the places `squad` and `line`, in `qm.toml` or `faction.toml` | 2.4.0 |
| `condition_keys` | A battle condition's [`bc_mods`, `darkness` and `blocks`](#game-numbers-darkness-and-blocks): the game's battle-condition numbers, the battle drawn dark and call-ins refused, in `qm.toml` or `faction.toml` | 2.4.0 |
| `ability_kinds` | A commander ability's [`reveal`, `heal`, `reinforce` and `uses`](#reveal-heal-reinforcements-and-uses), in `qm.toml` or `faction.toml` | 2.4.0 |
| `unit_art` | A unit's [variants and a class's look](#art-variants-and-class-looks) in `faction.toml`; `QM.Art` in Lua | 2.4.0 |
| `held_launchers` | [Launchers drawn over the soldier](#held-launchers-launchers): `[launchers]` and `hold` in `faction.toml`; `QM.Art.launcher` and `QM.Art.hold` in Lua | 2.4.0 |
| `vehicle_wrecks` | A vehicle's own [`wreck`](#a-vehicles-own-wreck) in `qm.toml`'s `[vehicles]`; `wreck` in `QM.Vehicles.set` | 2.4.0 |
| `placed_objects` | [`place`](#objects-on-the-map-map-and-place) on a battle condition or commander ability, in `qm.toml` or `faction.toml`; `[map]` in `qm.toml`; `QM.Map` in Lua | 2.4.0 |
| `map_variants` | [`variants`](#variants-other-looks-for-map-objects) on a `[sprites]` entry: other looks for the map's cars, buildings, trees and the rest, in `qm.toml` or `faction.toml` | 2.4.0 |
| `objectives` | A battle condition's [`objective`](#objectives-what-the-squad-has-to-do) in `qm.toml` or `faction.toml`; `QM.Objectives` and the `objective_met` and `objective_failed` events in Lua | 2.4.0 |
| `wave_tables` | [`[[waves]]`](#the-enemys-waves-waves) in `qm.toml` or an Axis `faction.toml`: the enemy's soldiers and vehicles by wave and battle; `QM.Waves` in Lua | 2.4.0 |
| `guided_ordnance` | [`guided`](#guided-rounds-guided) on an `[[ordnance]]` entry, in `qm.toml`, `faction.toml` or Lua: a round that steers itself onto the enemy | 2.4.0 |
| `loiter_ordnance` | [Drones](#drones-loiter): `[[ordnance]]` of `kind = "loiter"`, in `qm.toml`, `faction.toml` or Lua, and the `ordnance_downed` event | 2.4.0 |
| `aircraft_ordnance` | [Aircraft that land](#aircraft-that-land-lands): `[[ordnance]]` of `kind = "lands"`, in `qm.toml`, `faction.toml` or Lua, `QM.Air`, and the `ordnance_delivered` event | 2.4.0 |
| `civilians` | [Civilians](#civilians-civilians): `[[civilians]]` in `qm.toml` or `faction.toml`, `QM.Civilians`, and the civilian events | 2.4.0 |
| `structures` | [Structures](#structures-structurestoml): `structures.toml`, `QM.Structures` and the `structures_changed` event | 2.4.0 |
| `sound_lines` | [Sound lines](#sound-lines-sound_lines): `[sound_lines]` in `qm.toml`, `sounds.toml` and a faction | 2.4.0 |
| `vehicle_overlays` | A vehicle's [`overlays`](#overlays-images-on-a-vehicle), in `qm.toml`'s `[vehicles]`, on a faction's vehicle or variant, or in `QM.Vehicles.set`; with them the `vehicle_fired` event | 2.4.0 |
| `vehicle_shots` | A vehicle's [`fires`](#fires-ordnance-from-a-vehicles-gun), in `qm.toml`'s `[vehicles]`, on a faction's vehicle or variant, or in `QM.Vehicles.set`; and the `vehicle_fired` [event](#game-events-qmevents) alone: each main-gun shot of a vehicle | 2.4.0 |
| `vehicle_turrets` | A vehicle's [`turrets`](#turrets-on-a-vehicle), in `qm.toml`'s `[vehicles]`, on a faction's vehicle or variant, or in `QM.Vehicles.set`; `QM.Vehicles.turrets` and `aim`, and the `turret_fired` event | 2.4.0 |
| `map_types` | [Map types](#map-types-map_types): `[map_types]` and `[map] types` in `qm.toml`, a faction's `[campaign]` builder naming one; `QM.Maps` and the `map_type_built` event in Lua | 2.4.0 |
| `ai_hook` | [The AI hook](#the-ai-hook-qmai): `QM.AI` in Lua | 2.4.0 |
| `resources` | [Resources](#resources-resources): `[resources]` in `qm.toml` and a faction, `cost` on skills, weapons and abilities, a buff's `drain`; `QM.Resources` in Lua | 2.4.0 |

---

# Replacing art and sound (`assets/`)

The simplest kind of mod is nothing but an `assets/` folder: no code and no patch file. QuarterMaster loads its files over the game's own.

**Modes.** Every [game mode](#game-modes): a replaced file stands in for the game's everywhere the game loads it.

```
ExampleSounds/
  assets/
    sounds/
      garand1.wav
      garand2.wav
    sprites/
      allied_idle.png
```

A file replaces the game's file with the same name. The game's own files are packed inside `mnb.exe`: start the game once in [debug mode](#debug-mode) and press Ctrl+Shift+Alt+D to extract all of them to `Mods/qm/game-dump-full/`, with every name, to use as references.

## What it can replace

Any sound, image, font or text the game loads from a file can be replaced, at startup or whenever the game loads it later (a battle's map, a screen opened for the first time):

- **Sound effects** (about 1,300 files in `sounds/`): weapons firing and handled (`garand1`, `mg42Sound`, `boltOpen1`), explosions and hits (`airBurst1`, `ricochet3`, `metalHit2`), vehicles and planes (`pantherIdle`, `p47Flyby`), soldiers moving and falling (`bushMove1`, `bodyFalls1`), the battlefield around them (`rainSound`, `distantWar1`, `dogBark1`) and the interface (`mapClick`, `perkClick`, `button7`).
- **Voice lines** (about 2,000 files in `sounds/vo/allied`, `vo/axis` and `vo/frenchies`): everything the soldiers say, from `contact1` when they spot the enemy to the debriefing after a battle.
- **Music** (`music/`): the menu, battle, victory and defeat tracks (`introLoop`, `MudAndBloodLoop1`, `victorySong`, `squadLost`).
- **Images** (about 2,900 in `sprites/`, and `ui/`, `cheevos/`, `splash/`): soldiers, weapons, vehicles, buildings, map objects, craters, icons, the interface, achievements and the splash screens.
- **Fonts and text**: the game's font, and the text strings of its `localisation.lua`.
- **Files of your own**, for your patches and factions to use (a file that matches nothing is loaded as a new asset).

What an asset doesn't do, and what does:

- **When, how often or how loud** a sound plays, and where an image is drawn, are the game code's: a replacement keeps the original's volume, looping and size. `[sprites]` rules move and resize images; a [patch](#changing-game-code-qmtoml) or Lua changes behaviour.
- **What the game draws in code** has no file to replace: shapes, the text it writes with the font (use [`[strings]`](#text-written-into-the-code-strings)), and the screen effects such as film grain and fog, which are shaders.
- **One side or faction only**: an asset is on whenever the mod is. A faction's [`[voices]`](#voices-voices), [`[sounds]`](#other-images-and-sounds-sprites-sounds) and `[sprites]` apply only while that faction is active.
- **One file for several names**: copy the file under each name.
- **Taking a sound out**: replace it with a silent file.

## Folders

| Put the file in | It is loaded as | File types |
|---|---|---|
| `assets/sounds/` | A sound effect | `.wav`, `.ogg`, `.mp3` |
| `assets/sounds/vo/` or `assets/vo/` | A voice line (streamed) | `.wav`, `.ogg`, `.mp3` |
| `assets/music/` | Music (streamed, so long files are fine) | `.wav`, `.ogg`, `.mp3` |
| `assets/sprites/` | An image | `.png`, `.jpg`, `.jpeg`, `.bmp` |
| `assets/ui/`, `assets/cheevos/`, `assets/splash/` | An image from that game folder | same |
| `assets/fonts/` | A font: the game's are `impact.ttf` (all of its text) and `korean.ttf` (shipped, not used) | `.ttf`, `.otf` |
| `assets/text/` | A game text string | `.txt` |

Folder names are forgiving: `sfx` and `audio` work like `sounds`, `voice` and `voices` like `vo`, `bgm` like `music`, `gfx` and `images` like `sprites`, and `descriptions` like `text`. A file placed directly in `assets/` is sorted by its type. Subfolders are only for your own tidiness, except `ui`, `cheevos` and `splash`, which stand for the game's folders of those names (`ui` holds files named as some in `sprites`).

Templates: [`replace-sounds`](#starting-from-a-template) (music), [`replace-text`](#starting-from-a-template) (fonts).

## How a file finds what it replaces

For each file, QuarterMaster looks for a match in this order:

1. A game file with the same folder and name (`assets/sounds/garand1.wav` replaces the game's `sounds/garand1.wav`), even where the game stores it under a differently named variable.
2. For audio, a game variable named after the file plus `Sound` or `Music`.
3. A game file with the same name in any folder.
4. A game variable with exactly the file's name.

A replacement sound keeps the original's volume, looping and streaming mode. A file that matches nothing is loaded as a **new** asset under its own name, for a patch or a faction to use: a new image `top_example.png` becomes the game variable `top_example`.

Template: [`replace-sounds`](#starting-from-a-template).

## Numbered sound pools

Many sounds come in numbered sets, and the game picks one at random each time it plays one: a rifle's shots (`garand1.wav` to `garand4.wav`), a soldier spotting the enemy (`contact1.wav` to `contact35.wav`), a soldier moving through bushes (`bushMove1.wav` to `bushMove5.wav`), the distant battle (`distantWar1.wav` to `distantWar42.wav`). The same rules hold for every kind: sound effects, voice lines and music.

- Replace any of them by number. The numbers you don't replace keep the game's recording.
- Add more than the game has (`garand5.wav`, `contact36.wav`): the game picks from the larger set. No code needed.
- Where the game has a single sound, add numbered versions of it (`mg42Sound1.wav`, `mg42Sound2.wav`) and each play picks one.
- With fewer recordings than the game's set, the game's own still play for the numbers you leave out. A [sound line](#sound-lines-sound_lines) plays a few recordings in place of the whole set instead, so none of the game's plays, for any sound; a faction's [`[voices]`](#voices-voices) does it for a folder of voice lines.

Template: [`replace-sounds`](#starting-from-a-template).

## Sound lines: `[sound_lines]`

A sound line is a sound of your own, one file or several the game picks from, played in place of one or more of the game's sounds. It takes any game sound, whatever its shape: a single sound (`rainSound`), a whole numbered set (`contact`, every one of `contact1` to `contact35`), or one number of a set (`contact7`). The size of the game's set stops mattering: two recordings can stand in for 35, or 50 for 4. One recording can stand in for several sounds, a set can come up by weight, and a sound can be silenced.

```toml
[sound_lines.spotted]
files = ["vo/spotted_a.wav", { file = "vo/spotted_b.wav", weight = 3 }]
replaces = ["contact"]

[sound_lines.medic]
files = ["vo/medic.wav"]
replaces = ["manDown", "bleeding"]

[sound_lines.quiet]
files = []
replaces = ["crateJoke"]
```

- **`files`**: your files, `.wav`, `.ogg` or `.mp3`, anywhere in the mod. Each time the game plays a sound the line replaces, it picks one. A file with `weight = 3` comes up three times as often as one without (1). An empty list plays nothing, so the sounds it replaces go quiet.
- **`replaces`**: the game's sounds, by the names its code knows them by: usually the file's name without its number (`contact1.wav` to `contact35.wav` are the set `contact`), the names in the [game dump](#replacing-art-and-sound-assets). One line can replace several sounds: above, a soldier going down and a soldier bleeding make the same call.
- **How they play**: at the volume, looping and streaming of the game's sound each replaces. A sound the game loops and later stops (rain, the menu music) takes the line's first file, since the game must be able to stop it.
- **Where they go**: `[sound_lines]` in `qm.toml`; the same tables in a `sounds.toml` beside it, for a mod with many lines; or a faction's `faction.toml`, where they apply only while the faction is active. In a file for both sides, a line's Allied voices stay out while only its German side is picked, and the German voices the other way round.
- **When two lines meet**: when two mods replace the same sound, the one loaded later holds, with a warning naming both. Within one mod, the line later in name order holds.
- **What they don't do**: they play a sound where the game plays its own, never somewhere new, and they don't change how loud or how often the game plays it. A line with a missing file is left out whole, so a mistake never silences a sound.

A `sounds.toml` holds `[sound_lines]` tables and nothing else. Its first line can name its schema, for completion and checks in your editor ([Editor schemas](#editor-schemas)):

```toml
#:schema https://gamiseus.github.io/schemas/sounds.schema.json
[sound_lines.spotted]
files = ["vo/spotted_a.wav", { file = "vo/spotted_b.wav", weight = 3 }]
replaces = ["contact"]
```

`qm lint` checks the files and the names: a name the game doesn't have gets a warning with the nearest ones it does. Needs `sound_lines` in `qm_features`.

Template: [`sound-lines`](#starting-from-a-template).

### `QM.Sounds`

`QM.Sounds` points more of the game's sounds at sound lines, plays a line or a game sound, and makes lines from Lua. It exists in every modded game. Lines given before the game has loaded its sounds apply once it has; later, at once.

```lua
-- example_mod's qm.toml has [sound_lines.spotted]: its line is "example_mod:spotted".
QM.Sounds.replace("pinned", "example_mod:spotted")   -- pinned plays the same recordings
QM.Sounds.play("example_mod:spotted", 0.8)          -- now, at 80% volume
QM.Sounds.play("rainSound")                         -- a game sound, by its name
```

| Function | Does |
|---|---|
| `line(id, { files, replaces, except })` | A sound line, as `[sound_lines]` writes one: `files` are `{ path, weight }` with a full path (a patch's `{{qm_hack:patch_dir}}` is your mod's folder: [Variables](#variables-vars)), `replaces` the game's sounds, `except` numbers of a set it leaves to the game (`"contact3"`). A line given again under the same id takes the place of the first. |
| `replace(name, id)` | The game's sound `name` plays line `id` too. A line from `qm.toml` or `sounds.toml` is `<mod id>:<key>`; a faction's, `<faction id>:<key>`. |
| `play(what, volume)` | Plays a line (one of its files, by weight) or a game sound by its name (a set: one of its numbers). Returns the sound playing, a copy, so it can sound over itself. |
| `find(name)` | The game's sound: `{ set, count, slot }` (`slot` is its game file, as the launcher's asset list names it), or `nil`. |
| `catalogue()` | Every sound the game has loaded, its sets together, in name order: a list of what `find` gives, each with its `name`. |
| `lines` | The lines given, by id. |

Needs `sound_lines` in `qm_features`.

## Text files

A `.txt` file in `assets/text/` sets the game text variable named after the file: `assets/text/weaponText_m1.txt` replaces the M1's description on the squad screen. The names are the variables in the game's `includes/localisation.lua`.

Template: [`replace-text`](#starting-from-a-template).

## Text written into the code: `[strings]`

Much of what the game shows is not a text variable but text written into its code: the campaign's sector names ("OMAHA BEACH", "ST-LO"), the "DDAY +" day count, announcements, floating texts over soldiers. `[strings]` in `qm.toml` replaces it where it is drawn:

```toml
[strings]
"OMAHA BEACH" = "EXAMPLE BEACH"         # wherever it appears in a text
"DDAY + " = "DAY "
"Berlin" = { to = "Example Town", whole = true }   # only a text that is exactly "Berlin"
```

QuarterMaster makes the replacements as the game draws text (`love.graphics.print` and `printf`, and a font's width and wrap, so centred and wrapped text still fits). They reach every text on screen but never change what the code does: a name the game compares stays as it is in the code. A key is plain text, matched with its letter case; longer keys are replaced first. A short key replaced inside every text gets a warning from `qm lint`: use `whole` for it.

A faction has the same `[strings]` table, applied while it is active. From Lua: `QM.Strings.set(from, to, { whole = true })`, `QM.Strings.remove(from)` and `QM.Strings.apply(text)`, which gives a text with the replacements made. `QM.Strings.setYears(year, late_year)` puts a fallen soldier's years and the memorial's in another war: `year` stands for the game's 1944 and `late_year` (or `year` again) for its 1945, and `QM.Strings.setYears(nil)` gives the game's back. It changes a text ending in a birth year and 1944 or 1945; other dates stay. Needs `strings` in `qm_features`.

Template: [`replace-text`](#starting-from-a-template).

## Image resolution and size

The game draws an image at its pixel size: a 100x40 sprite covers 100x40 pixels of the game's 1280x720 screen. QuarterMaster separates a file's pixels from the size it is shown at, so your file can have any resolution. A replacement needs nothing; a new image, or a size you choose, needs a line in `[sprites]`.

### A replacement takes the original's size

A replacement is shown at the size of the image it replaces: a 400x400 `top_m1.png` in place of the game's 100x100 one looks sharper and takes up the same space. The same holds for images a faction replaces. A file of another shape (another ratio of width to height) is stretched to the original's box, and the log says so; give it a size rule, or [line it up](#lining-an-image-up) with a `draw_size`. A file within a pixel of the original's shape at its size (as when a scaled copy rounds each side) counts as the same shape.

**Icons.** An image file given as the icon of a perk, ability, battle condition, class or class skill (a skill's own or an ordnance's) is shown at the size of the game's icon in that place (the first one's for a new perk, ability or condition), whatever its resolution. One of another shape is not stretched: it is drawn whole inside that box at its own proportions, centred, so a square icon in the game's 53 by 46 box shows at 46 by 46. A class skill's icon goes in the 46 by 46 box of the class icons, since the game centres every skill button's picture on it, whatever the size of its own icon for that slot.

**The battle's ground.** The image under the whole map is loaded when a battle starts, from one of six files: `bg` (the open field), `mudBg`, `bgSnow`, `bgCologne`, `bgBrest` or `bgBrestActual`. A replacement of any of them, by that file name (`assets/sprites/bgBrest.png`, or `bgBrest` under a faction's `[sprites]`), is the one the battle loads, at the size of the game's file: a 2564x1440 `bg.png` shows at the game's 1282x720.

### New images and sizes of your own: `[sprites]`

A new image is shown at its pixel size, since there is no original to copy. To show it at another size, or to overrule the size of a replacement, add a `[sprites]` table to `qm.toml`. Each entry is named after the image's global name in the game, which for a file in `assets/` is its file name without the extension:

```toml
[sprites.example_badge]
new = true                 # a new image, not one of the game's
scale = 0.25               # a quarter of its own pixels: a 400x400 file shows at 100x100

[sprites.top_example_smg]
new = true
like = "top_m3"            # the size another image is shown at

[sprites.side_example_smg]
new = true
size = [150, 100]          # an exact size, in the game's pixels
```

| Key | Meaning |
|---|---|
| `scale` | A fraction of the file's own pixel size: `0.5` for a file drawn at twice the game's resolution. |
| `like` | Another image's global name: shown at the size that one is shown at. |
| `size` | `[width, height]` in the game's pixels. |
| `new` | `true` for an image of your mod's that the game does not have. |

Use one of `scale`, `like` and `size` per entry, with any of the keys that [line an image up](#lining-an-image-up). An entry can also give the map's objects drawn with the image [other looks](#variants-other-looks-for-map-objects) with `variants`.

**Names are checked.** `qm lint` warns for an entry named after no image of the game's, and gives the game's names nearest to it: `jeep` gets jeepBody, jeep_husk, jeepDriver, jeepGunner and jeepTurret. A misspelt name would size nothing, and the game would show the image as before. Mark the entries for your mod's own new images with `new = true` and they are not checked. The rules apply once the game has loaded, so they see every mod's images; a later mod's rule for the same image wins, and a rule for a name with no image is reported in the log. A faction sizes its images in its own [`[sprites]`](#other-images-and-sounds-sprites-sounds) table.

**Ordnance images.** The images of an [`[[ordnance]]`](#ordnance-ordnance-and-explosions) entry, in `qm.toml` or a faction, are named after its full id (`<mod or faction id>:<id>`) with every character other than a letter, a digit or `_` made `_`: `qmf_example_mod_grenade` for the sprite of `grenade` in the mod `example_mod`, with `_plane` after it for an air strike's or a drop's plane and `_wreck` for an aircraft's wreck. Size them with `new = true` entries of those names, as `qmf_example_mod_grenade = { new = true, scale = 0.5 }` for art at twice the game's resolution. A skill's icon needs no entry: it takes the game's icon size.

**In code**, `image:getWidth()`, `getHeight()` and `getDimensions()` return the shown size, and `love.graphics.draw(image, x, y, r, sx, sy, ox, oy)` scales the image to it (the origin `ox, oy` in shown pixels), so code written for the original size keeps working. A draw with a Quad is left as it is, since a Quad addresses the file's real pixels. From Lua the same controls are on [`QM.Sprites`](#qmsprites).

Needs `sprite_sizes` in `qm_features` ([Feature gates](#feature-gates-min_qm-and-qm_features)).

Template: [`replace-images`](#starting-from-a-template).

### Pictures in menus: `menu_<name>`

Some menus draw a class skill's or an ability's icon as the icon of something else: MnB2's Vehicles button and its Stuart are the officer's third skill icon, its jeep the commando's, its partisan the French resistance ability's (`playerSkillIcon27`), and the Trench mode's pools and the vehicles' mouse-over cards do the same. A class skill given a new icon keeps the game's picture in those menus. To show another picture there, or one for an ability whose new icon would not fit, add an image named `menu_<name>`: `assets/menu_officer_skill_3.png`, or in a faction's `[sprites]` `menu_officer_skill_3 = { file = "icons/tank.png", size = [46, 46], new = true }`. Only those menus show it. The menus ask for these pictures while a faction is active or a mod uses class skills or ordnance.

## Lining an image up

A replacement takes the original's box, from the same corner. When your drawing sits differently in its file (more space above the soldier, the rifle held further forward, a figure facing the other way), it shows out of place. Four more keys move, size, turn and mirror the picture inside the box:

```toml
[sprites.allied_fire]
offset = [-18, -22]        # 18 pixels left and 22 up
draw_size = [120, 120]     # drawn at 120x120 inside the box
rotate = -5                # turned 5 degrees anticlockwise about its middle
flip = "x"                 # mirrored left to right
```

| Key | Meaning |
|---|---|
| `offset` | `[x, y]` in the game's pixels: how far right and down the picture's top-left corner is from the box's. |
| `draw_size` | `[width, height]` the picture is drawn at. Without it the picture fills the box. |
| `rotate` | Degrees clockwise, about the middle of the picture. |
| `flip` | `"x"` mirrors it left to right, `"y"` top to bottom, `"xy"` both, about its middle. |

The box itself stays the same: `getWidth()` and `getHeight()` still give the original's size (or the one `size`, `scale` or `like` sets), so the game places, centres and turns the image as before and your picture follows. When the game turns or mirrors the image, your fix turns and mirrors with it. A later mod's rule for the same image wins as a whole.

The Mod Engine's [Sprites](#sprites-lining-up-images) view shows your image over the game's, lets you drag it into place, and writes these lines for you. A faction lines up its images in its own `[sprites]` table, and Lua with `QM.Sprites.setTransform`. Needs `sprite_transforms` in `qm_features`.

Template: [`replace-images`](#starting-from-a-template).

## When two mods replace the same file

The mod that loads later wins, so players see the one with the higher `load_priority` number. The launcher's mod page lists which files an asset mod replaces and which are new.

Players can overrule that in the **Assets** view of the launcher's Patches tab. It lists every sound, image and font that two sources replace (two mods, or a mod and a faction), grouped by folder or by numbered set, and for a group or one file the player picks the winner: a mod, the faction, or the game's own file. The others' files are then not loaded; where the picked mod lacks a file in the group, that file stays with whoever had it. The choice is stored in the profile as a fix and can be undone.

The view marks a mod that replaces only part of a numbered set (29 of the game's 30 lines), and an image whose size differs from the game's, since the game draws most images at fixed places. A font file changes every size of that font, because the game makes all sizes from one file. Numbers above the game's count are additions; nothing is renumbered.

Two other things can each have only one setting, and the launcher's checks warn before the game starts when two mods both set them:

- An image's `[sprites]` rule (its size or place), when two mods give the same image different rules. A faction's sizes count. The game uses only one rule.
- A weapon tag that both active factions define in their `faction.toml`. The game keeps the Axis faction's weapon.

While the game runs, the Health card's last run also names the two mods when it happens there: the same image's `[sprites]` rule, or the same weapon tag or kind set through [`QM.Weapons`](#weapon-behaviour-qmweapons). The one set last is used.

## Other ways to replace assets

| Way | Use it when |
|---|---|
| `assets/` folder | The swap should apply whenever the mod is on. The usual choice. |
| `[sprites]`, `[sounds]`, `[voices]` in `faction.toml` | The swap belongs to a faction and should apply only while it is active. See [Faction mods](#faction-mods-factiontoml). |
| A patch that sets the game variable | You need logic: a random pick, a setting that turns it on, a seasonal swap. See [Changing game code](#changing-game-code-qmtoml). |

---

# Game data (`qm.toml`)

Any mod can change some of the game's data with a table in its `qm.toml`, with no code. Most pages between here and [Faction mods](#faction-mods-factiontoml) are such tables. Some change what the game already has: buffs, perks, commander abilities, the [loot and weapon pools](#loot-and-weapon-pools), how vehicles fight, battle conditions, the Campaign's maps and the enemy's waves. Others add what it doesn't: [ordnance](#ordnance), [fire support](#fire-support), [map objects](#map-objects), [map types](#map-types), [civilians](#civilians), [objectives](#objectives) and [resources](#resources). This page covers what they share, and the [`where`](#where-in-the-campaign-where) block that keeps an entry to part of the Campaign.

The tables sit in the same `qm.toml` as [patches](#changing-game-code-qmtoml), next to its `[manifest]`, and each needs its feature name (given on its page) in `qm_features`. Files the tables name, such as an icon or a grenade's image, are relative to the mod folder: `icons/party.png`, never `./icons/party.png`, a drive letter or `..`. A path of another shape is skipped with the warning a missing file gets.

A faction's `faction.toml` takes the same tables, and they then apply while the faction is active. [Game data in a faction](#game-data-in-a-faction) says what differs there. Lua reaches the same data through the `QM` module at the end of each page; [Adding your own Lua files](#adding-your-own-lua-files) says how a mod's Lua is loaded.

Which [game modes](#game-modes) each table reaches is in the table on that page: most hold in every battle, and some only in the Campaign or only in Classic.

## Where in the Campaign: `where`

A Campaign goes through the game's sectors one battle at a time. A `where` block keeps something to part of it, by the Campaign's step (1 for the beach, one more for each battle won, and two for a battle won at the first try) or by the sector that step is in. [Battle conditions](#battle-conditions-conditions) and [Campaign maps](#campaign-maps-campaign) take it:

```toml
[conditions.sniper_alley]
title = "SNIPER ALLEY"
text = "Every street is a firing lane for their snipers."
where = { sectors = { operation_luttich = "always", brest_fortress = 3 } }   # every battle of sector 6, often in 8

[conditions.night_assault]
title = "NIGHT ASSAULT"
text = "The assault goes in after dark."
like = "night_op"
where = { steps = [5, 120], not_in = ["vire"] }   # from the hedgerows to Aachen, but not at Vire
```

| Key | Meaning |
|---|---|
| `steps` | `[from, to]`: the steps it holds in, both included. |
| `sectors` | The sectors it holds in, by number or name (table below): a list, `[3, "st_lo"]`, or a table of sector to `"always"` or a weight there. Without it, every sector. |
| `not_in` | Sectors it never holds in. |

All the keys a block gives have to hold. The Campaign also counts days beside the steps: one for each battle, one to four more when a battle's link-up is missed. It is won at step 333 and lost at day 333, and the step is kept at most ten ahead of the day. The sector goes by the step, also when the Campaign's maps are shuffled: the map changes, the sector and the briefing's name for it don't. A battle's conditions are drawn as the battle before it is won, for the step of the battle ahead. Outside a Campaign a `where` block has no effect. When more than three conditions are `"always"` in one sector, only the first three are drawn (game conditions a mod changed first, then new ones in the order the mods load), and the check warns. Needs `campaign_where` in `qm_features`.

| # | Name | Steps | The game's name |
|---|---|---|---|
| 1 | `omaha_beach` | 1 | Omaha Beach |
| 2 | `aure_valley` | 2 to 4 | Aure Valley |
| 3 | `hedgerows` | 5 to 24 | Hedgerows |
| 4 | `st_lo` | 25 to 47 | St-Lo |
| 5 | `vire` | 48 to 61 | Vire |
| 6 | `operation_luttich` | 62 to 67 | Operation Lüttich |
| 7 | `outskirts_of_brest` | 68 to 84 | Outskirts of Brest |
| 8 | `brest_fortress` | 85 to 104 | Brest Fortress |
| 9 | `siegfried_line` | 105 to 107 | Siegfried Line |
| 10 | `aachen` | 108 to 136 | Aachen |
| 11 | `hurtgen_forest` | 137 to 162 | Hürtgen Forest |
| 12 | `rhine` | 163 to 184 | Rhine |
| 13 | `ardenne` | 185 to 215 | Ardenne |
| 14 | `roer` | 216 to 231 | Roer |
| 15 | `cologne_plain` | 232 to 261 | Cologne Plain |
| 16 | `munchen_gladbach` | 262 to 267 | München-Gladbach |
| 17 | `heart_of_germany` | 268 to 329 | Heart of Germany |
| 18 | `elbe_river` | 330 to 332 | Elbe River |
| 19 | `berlin` | 333 on | Berlin |

Lua: `QM.Where.check(where)` says whether a block holds now (`nil`, `true`, `"always"` or the weight there), and `QM.Where.sector()` gives the sector's number and name.

Template: [`ordnance-tables`](#starting-from-a-template).

---

# Game modes

*Mud and Blood* has two games in one: the Campaign, a war fought sector by sector with a squad that carries over, and Classic, one long battle against waves. Classic has several start modes, a rush mode, an advanced trench mode and special events. This page says how code tells them apart, which of QuarterMaster's tables and modules reach each one, and how to keep a change to one mode.

## The modes

| Mode | How a player starts it | `player.gameType` | `player.mnb2SubGame` |
|---|---|---|---|
| The Campaign | A new or loaded Campaign. Training or war difficulty, maps in order or shuffled, and a choice of how the beach landing goes. | `0` | not used |
| Classic | Classic's usual start: four soldiers, waves about every minute, tactical points (TP) to spend on the bottom bar. | `1` | `0` |
| Random squad | A Classic start mode. | `1` | `2` |
| Build your own squad | A Classic start mode: 20 TP and no soldiers. | `1` | `3` |
| Commandos | A Classic start mode: six commandos, TP starting at -10. | `1` | `4` |
| Last game's TP | A Classic start mode: the TP left from the last game. | `1` | `5` |
| Last stand | A Classic start mode: 50 TP and 10 more for each rank above Division Commander, with no TP limit. | `1` | `6` |
| Para challenge | Classic with paratroopers only, costing a para challenge credit until the player has earned his wings; no vehicles or upgrades to buy. | `1` | `7` |
| Advanced trench mode | Classic's trench mode: no waves, five trenches across the field, ability cards, a German commander with TP of his own, and its own end screen. | `1` | `8` |
| Rush | Classic with faster waves (`player.mnb2Hardcore` is `1`). | `1` | `9` |
| Special event | The event the date gives, on its own map: Halloween (5 October to 5 November), Christmas (12 December to 12 January), Remembrance Day (11 to 13 November), and through the rest of the year Brest, Heart of Germany, Aachen and Cologne in turn. | `1` | `99` |

Most of Classic's start modes unlock with Classic's commander rank, `player.mnb2Rank`: rush at 2, random squad at 4, build your own squad at 5, commandos at 6, last game's TP at 7 and last stand at 8. The usual start and advanced trench mode are open from the first game, and the para challenge goes by its credits.

## Telling the modes apart

Code reads the mode from the `player` table whenever a battle is on. This function gives each mode a name:

```lua
-- "campaign", "classic", "trench", "rush" or "event" (with the event's name).
function ExampleMod.mode()
  if player.gameType == 0 then return "campaign" end
  local sub = player.mnb2SubGame
  if sub == 8 then return "trench" end
  if sub == 99 then return "event", specialEvent end  -- and which event
  if sub == 9 then return "rush" end
  return "classic"                       -- Classic's other start modes: 0, 2 to 7
end
```

- `player.gameType` is `0` for the Campaign and `1` for Classic and every mode started from it.
- `player.mnb2SubGame` says which Classic mode runs. Read it only while `gameType` is `1`.
- `specialEvent` is a global, not a `player` field: the event the date gives, `"Halloween"`, `"Xmas"`, `"Remembrance"`, `"Brest"`, `"HoG"` (Heart of Germany), `"Aachen"` or `"Cologne"`. It is set on every day, so check `mnb2SubGame == 99` before reading it as the battle's event.
- In the Campaign, [`where`](#where-in-the-campaign-where) and [`QM.Where`](#where-in-the-campaign-where) say which sector and battle it is.

[Game reference](#game-reference) lists the other mode fields: waves, kills, misses and Classic's rank.

## What reaches which mode

QuarterMaster's tables and modules work through the game's own functions, so each one reaches the modes where the game calls those functions. "Every mode" means the Campaign, Classic and its start modes, rush, advanced trench mode and the special events.

| Page | Campaign | Classic, its start modes and rush | Advanced trench mode | Special events |
|---|---|---|---|---|
| [Replacing art and sound](#replacing-art-and-sound-assets), `[sounds]`, `[strings]` | yes | yes | yes | yes |
| [Buffs](#buffs-and-perks) | yes | yes | yes | yes |
| [Perks](#perks-perks) | yes | no: Classic's promotions raise a soldier's skill and give no perks | no | no |
| [Classes and skills](#classes-and-skills) | yes | no: Classic has no class skills | no | no |
| [Commander abilities](#commander-abilities) | yes: offered on the career panel | no: Classic's bottom bar has its own calls | no | no |
| [Resources](#resources) | yes | yes, except the bars in the squad's row of faces, which Classic does not draw | yes, the same | yes, the same |
| [Weapon behaviour](#weapon-behaviour) | yes | yes | yes | yes |
| [Loot and weapon pools](#loot-and-weapon-pools) | yes | yes | the item lists, and `getRandomSMG`; its soldiers' rifles, LMGs and carbines come from lists the pools don't reach | yes |
| [Ordnance](#ordnance), [fire support](#fire-support), [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | yes | yes | yes | yes |
| [Vehicles](#vehicle-numbers): numbers, turrets, overlays, wrecks, riders | yes | yes | yes; Axis riders that `dismounts` puts in make for the nearest trench | yes |
| [`[[waves]]`](#the-enemys-waves-waves) | entries with `where`, or with neither `where` nor `wave` | entries with `wave`, or with neither | no: trench mode sends no waves | entries with `wave`, or with neither |
| [Battle conditions](#battle-conditions) | yes: drawn before each battle | no | no | no |
| [Objectives](#objectives) | yes | from Lua only (`QM.Objectives.begin`), as a task with its events; its experience reward is the Campaign's | from Lua only, the same | from Lua only, the same |
| [Campaign maps](#campaign-maps-campaign) | yes | no | no | no |
| [Map types](#map-types) | through a `[campaign]` entry that names one | yes, by `[map] types` | yes, under the five trenches | no: each event has its own map |
| [Map objects](#map-objects) (`[map] place`, variants), [structures](#structures) | yes | yes | yes | yes |
| [Civilians](#civilians) | yes, and entries with `where` | yes, entries without `where` | yes, entries without `where` | yes, entries without `where` |
| [Faction mods](#faction-mods-factiontoml) | yes | yes: the squad, reinforcements and waves | yes | yes |
| [`QM.Events`](#game-events-qmevents) | yes | yes; `wave_start` for each wave | yes; `battle_won` says `"held"`, `battle_lost` says `"overrun"` | yes |
| [`QM.Debrief`](#lines-after-a-battle-qmdebrief) | yes: after a battle won, and after the squad is lost or retreats | no: Classic's end screen is another | no: trench mode's end screen is another | no |
| [`QM.Save`](#mod-data-in-the-save-qmsave) | yes, in the Campaign's save (`saveMNB3.lua`) | yes, in Classic's own save (`saveMNB2.lua`): what the Campaign's save holds is not there | yes, Classic's save | yes, Classic's save |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | yes | yes | yes | yes |

## Changing one mode only

Two tables have a key per mode: [`[[waves]]`](#the-enemys-waves-waves) and [civilians](#civilians). An entry with `wave` and no `where` is Classic's only, and one with `where` and no `wave` is the Campaign's only:

```toml
# Classic only: SS from wave 10 (an entry with wave and no where is Classic's).
[[waves]]
wave = [10, 999]
units = [{ unit = "ss", count = [2, 3] }]

# The Campaign only: two snipers in every Hurtgen Forest battle.
[[waves]]
where = { sectors = ["hurtgen_forest"] }
units = [{ unit = "base", count = 2, class = "sniper" }]
```

Other tables have no mode key: a `[[buffs]]` entry, a `[pools]` edit or a `[vehicles]` change holds in every mode. To keep one of those to one mode, make the change from Lua as a battle starts, and undo it as the battle ends. Here the M1 Carbine is quiet in advanced trench mode only:

```lua
-- The M1 Carbine is quiet in advanced trench mode, and itself again after the battle.
QM.Events.on("battle_start", function()
  if ExampleMod.mode() == "trench" then
    QM.Weapons.set("m1Carbine", { suppressed = true })
  end
end, "example_mod")

QM.Events.on("battle_end", function()
  QM.Weapons.clear("m1Carbine")
end, "example_mod")
```

`battle_start` comes once a battle is on and its mode is set, so the check sees the right mode. `QM.Weapons.clear` gives the tag back to the game's own behaviour, not to what another mod set, so use it for a weapon only your mod changes. Other modules undo the same way, such as `QM.Pools.clear` and `QM.Buffs.class` with `nil`. The mod lists `weapon_kinds` and `weapon_traits` in `qm_features`, as for any [weapon behaviour](#weapon-behaviour-qmweapons) set from Lua.

To change what a game function does in one mode, [wrap it](#wrapping-a-game-function) and call the original as it was in every other mode. `giveTp` is the function Classic gives tactical points through; here each point counts twice in the commandos start mode:

```lua
-- In the commandos start mode (sub-game 4), each tactical point the game gives counts twice.
local give_tp = giveTp
function giveTp(nbr, ...)
  if player.gameType == 1 and player.mnb2SubGame == 4 then
    nbr = nbr * 2
  end
  return give_tp(nbr, ...)              -- always call the original
end
```

Classic's own functions are in `includes/mnb2.lua`, and advanced trench mode's in `includes/trench.lua` ([Game reference](#game-reference)).

## What can't be kept to one mode

- Perks, class skills, commander abilities and battle conditions belong to the Campaign. Nothing in QuarterMaster brings them to Classic.
- `QM.Debrief` lines show only on the Campaign's screens after a battle. Classic's and advanced trench mode's end screens show none.
- Map types don't reach the special events, and Campaign maps reach only the Campaign.
- A table without a `where` or `wave` key can't be told which mode it is for. Use Lua, as above.

Template: [`game-modes`](#starting-from-a-template).

---

<!-- group: Soldiers and the commander -->

# Buffs and perks

Buffs hold a soldier's combat modifiers for a time; perks are what a promoted soldier draws. Both take entries of a mod's own and changes to the game's: `[buffs]` and `[perks]` in `qm.toml`, and `QM.Buffs` and `QM.Perks` from Lua.

**What they reach:**
- Any soldier's combat numbers, on either side: the game's (`damage_resist = 10`, `move_bonus = 15`) and [QuarterMaster's own](#quartermasters-buff-numbers) (`plates`, `morale_resist` and the rest).
- A soldier for a time, when something gives the buff: a [perk](#perks-perks), a [class skill](#skills-skills) (`buff`), a [commander ability](#commander-abilities-abilities), a [battle condition](#battle-conditions-conditions), a [weapon's behaviour](#weapon-behaviour-weapon_kinds), or Lua (`QM.Buffs.give`).
- Every soldier who matches, for as long as he matches: a class, a unit, a rank or a side ([`held_by`](#auras-unit-and-rank-buffs), `held_by = { classes = ["medic"] }`).
- The soldiers around a holder, or around a vehicle ([`aura`](#auras-unit-and-rank-buffs), `aura = { radius = 200 }`).
- What a promoted soldier draws: perks of your own, and the game's 21 perks changed or left out ([`[perks]`](#perks-perks)).

**What they don't reach:**
- A vehicle's own numbers: a vehicle wears no buffs, and only gives an aura. Use [`[vehicles]`](#vehicle-numbers-vehicles).
- A weapon's own numbers (damage, range, rate of fire): use a faction's [`[[weapons]]`](#weapons-weapons) or [weapon behaviour](#weapon-behaviour).
- Civilians: use [`[[civilians]]`](#civilians-civilians).
- `extinguish_bonus`: the game keeps it, and nothing reads it.

**Modes.** Buffs hold in every [game mode](#game-modes). Perks are drawn only at a promotion in the Campaign: in Classic and its modes a promotion raises a soldier's skill and gives no perk.

## Buffs: `[buffs]`

The game keeps a soldier's combat modifiers on buffs: the charge skill's pin resistance, the AP rounds' penetration, the overwatch's detection. Each buff runs for a time and the game adds up the numbers of every buff a soldier has, every second. `[buffs]` names buffs of your own:

```toml
[buffs.inspired]
like = "rally"                          # the game's rally: 10 seconds, no pinning
name = "Inspired"                       # shown when it runs out: "Inspired elapsed"
time = 20
damage_resist = 10
stack = false                           # given again, it starts over
```

| Key | Meaning |
|---|---|
| `like` | A game buff to start from, its time and numbers: `charge`, `AP rounds`, `hold fast`, `bipod`, `overwatch`, `incendiary`, `care`, `hawk eye`, `head shot`, `flamer`, `observe`, `highGround`, `stealth`, `camo`, `rally`, `tactical`, `lone wolf`, `valor`, `courage`, `bacon`, `iron cross`. |
| `name` | Shown over the soldier when it runs out ("<name> elapsed"). The buff's own name unless set. |
| `time` | Seconds, or `"lasting"`: until the battle ends. 30 unless set (or `like`'s). |
| `stack` | `false`: given again while it is on, it starts over instead of adding a second. |
| the numbers | Any of the table below; a number can be below 0, a penalty. |

| Number | What it does (on the soldier who has the buff) |
|---|---|
| `pin_resist` | Percent chance to shrug off being pinned; 100 is never pinned. |
| `damage_resist` | Percent less damage taken. |
| `penetration` | Taken off the chance a target's cover stops his shots, in points (cover 50, penetration 10: 40). |
| `soft_skin_bonus` | Adds a tenth of itself to the 25% chance that a hit on a soft-skinned vehicle hits its crew. |
| `burst_bonus` | Percent more rounds in an automatic weapon's burst. |
| `detect_bonus` | Percent more detection range. |
| `damage_bonus` | Percent more damage his shots do. |
| `skill_bonus` | Percent more chance to hit. |
| `reaction_bonus` | Percent quicker reactions. |
| `bulk_bonus` | Percent less time handling his weapon (aiming, readying it). |
| `move_bonus` | Percent faster movement. |
| `heal_bonus` | Percent faster healing he gives. |
| `extinguish_bonus` | Kept by the game (its bacon buff sets 50), but nothing in the game reads it, so it has no effect. |
| `incineration` | Above 0: incendiary rounds. |
| `stealth` | 100: unseen, as with the stealth and camo buffs. |
| `hawk_eye`, `head_shot`, `flamer`, `observing` | 1: the sniper's hawk eye or head shots, the flamethrower's mode, the scout's Observe. |

A buff is named `<mod id>:<name>` in Lua, and by its plain name in the mod's own tables. Wherever a table takes a buff (a perk, an ability, a condition, a weapon's behaviour), it can be one of the mod's `[buffs]`, one of the game's (`"charge"`), one a mod's Lua defines, or a table of numbers written in place. A weapon's [`buff`](#weapon-behaviour-weapon_kinds) is held while it is in his hands; a faction's classes and skills give buffs too ([Buffs from classes and skills](#buffs-from-classes-and-skills)). A held buff (a weapon's, a class's, an aura's) can be one of the game's as well, with the game's numbers. The game puts some of its own buffs on and takes them off by name (`highGround` outside its circle, `bipod` when he moves, `overwatch`, `observe`, `flamer`, `head shot`, `stealth` and `camo`), so a held one of those is named with a capital (`High ground`, `Bipod`) and the game leaves it on. Needs `buffs` in `qm_features`.

Lua: [`QM.Buffs`](#buffs-qmbuffs). Template: [`faction-classes`](#starting-from-a-template).

### QuarterMaster's buff numbers

Eight more numbers, which the game's code doesn't have, so QuarterMaster makes them work:

```toml
[buffs.body_armour]
name = "Body armour"
time = "lasting"
plates = 2                              # stops two bullets; filled again at a supply crate
morale_resist = 0.25                    # a quarter less morale lost
bleed_resist = 0.5                      # half the chance to bleed while down

[buffs.riot_shield]
name = "Riot shield"
time = "lasting"
block_front = 0.6                       # stops 6 bullets in 10 from in front of him
```

| Number | What it does (on the soldier who has the buff) |
|---|---|
| `plates` | Bullets stopped before their damage, a whole number from 0 to 20. A plate is used up when a bullet fired by a soldier would hurt him, after cover and the game's own saves have had their turn, and "plate stopped it, 1 left" shows over him. Explosions, fire, close combat and vehicle guns are not stopped. His plates fill when the buff starts, at each battle's start, and when he picks up an item (from a supply crate or off the ground). |
| `morale_resist` | 0 to 1: the share of each morale loss he doesn't take (an Axis soldier's momentum loss for the Germans). |
| `bleed_resist` | 0 to 1: the share of the chance to bleed while he is down that he doesn't have; 1 never bleeds. |
| `wall_pass_bonus` | -100 to 100: added to the chance in 100 that his grenades go through a building's wall, as [`wall_pass`](#walls-and-scatter) on the ordnance (a grenade without `wall_pass` starts from 0). It counts for ordnance thrown through QuarterMaster: a mod's own grenades and the ones that stand in for the game's. |
| `block_front` | 0 to 1: the share of bullets fired at him from in front that he stops, as a shield would: from the front third of the way he faces (120 degrees). "blocked" shows over him. It works where plates do (bullets fired by a soldier), and before them, so a blocked bullet uses no plate. |
| `morale_damage` | -1 to 2: the morale his shots take from the soldiers he fires at, more by this share (0.5: half as much again) or less (-1: none). It counts for the morale a bullet takes when it hits, misses close by or is fired. |
| `ammo_bonus` | -100 to 100: added to his penetration when cover on the ground (woods, ruins, a field's cover) would save the soldier he hits, as the game's own special ammo adds 10. The game's `penetration` counts everywhere cover is rolled; this only there. |
| `max_ammo_bonus` | -1 to 3: his gun's magazine, larger by this share (0.5: half as many again) or smaller, at least 1 round. It follows the gun he holds, within a second of the buff starting or ending, and the game's size comes back when the buff ends. |

Several buffs add up. A faction's buffs take them too. `QM.Buffs.plates(soldier)` and `QM.Buffs.refill(soldier)` read and fill his plates from Lua, for a resupply of your own. Needs `buff_numbers` in `qm_features`, which also has QuarterMaster add the plate hook in the game's code.

### Auras, unit and rank buffs

Two more keys on a buff decide who holds it and whom it reaches. `held_by` gives the buff to every soldier who matches, for as long as he matches. `aura` has whoever holds the buff give it to the soldiers around him, for as long as they stand in range:

```toml
[buffs.jump_training]
name = "Jump training"
time = "lasting"
pin_resist = 10
held_by = { units = ["para"], side = "allied" }   # every Allied paratrooper

[buffs.squad_leader]
name = "Squad leader"
pin_resist = 20
aura = { radius = 200, targets = "squad", self = false }
held_by = { ranks = [3] }                         # a sergeant steadies the squad around him

[buffs.armour_cover]
name = "Armour cover"
damage_resist = 5
aura = { radius = 150 }
held_by = { vehicles = ["sherman"] }              # Allies near a Sherman
```

| `held_by` key | A soldier holds the buff when |
|---|---|
| `classes` | his class is one of these: `rifle`, `light`, `gunner`, `medic`, `comms`, `officer`, `engy`, `scout`, `sniper`, `commando`, `sapper`, `intel`. |
| `units` | his unit is one of these, as [`[units.<unit>]`](#unit-art-unitsunit) names them: `base`, `sarge`, `para`, `french`, `grunt`, `officer`, `volks`, `ss`, `fj`, `feld`, `luft`, `jager`, `vg`, `crew`, `frie`. |
| `ranks` | his rank is one of these: 0 to 3 (Private to Sergeant, or Second Lieutenant to Major for an officer), or `"recruit"` for a soldier with no rank yet (a Recruit or a Cadet). The game starts every soldier at rank 0 and the Germans stay there, so `ranks = [0]` matches them; `"recruit"` matches only a soldier whose rank was left unset. |
| `side` | he is on this side, `"allied"` or `"axis"`. `side` alone gives the buff to every soldier of that side. |
| `vehicles` | Vehicles of these tags hold it while they are not destroyed. A vehicle wears no buffs, so this needs an `aura`: the vehicle gives the buff to those around it. |

A soldier holds the buff when he matches every list given: `{ classes = ["medic"], ranks = [2, 3] }` is a medic of rank 2 or 3. He loses it when he no longer matches: promoted out of the ranks listed, or given a new unit.

| `aura` key | Meaning |
|---|---|
| `radius` | How far it reaches from the holder, in the game's distances. The officer's Tactical skill reaches 200. |
| `targets` | Whom it reaches: `"allies"`, the holder's side (unless set); `"squad"`, the player's own soldiers; `"enemies"`, the other side; `"all"`, anyone. |
| `self` | `false`: the holder gives the buff but goes without it himself, unless another holder stands near him. |

Any holder gives an aura: a soldier who holds the buff through `held_by`, his class, his weapon, his perk or a battle condition, and a vehicle of `held_by.vehicles`. Only living soldiers give it and get it. A soldier who walks out of range loses it when the game next adds up his buffs, every second. A buff reaching him from two holders counts once.

In a faction, `held_by` means the faction's own side unless it sets `side`. Lua takes the same keys in `QM.Buffs.define`, and `QM.Buffs.near` takes the same targets for a buff given once. Needs `buff_auras` in `qm_features`.

### Drain: a buff that costs a resource

`drain = { battery = 1 }` takes that much a second from the soldier's [resources](#resources-resources) while he holds the buff: a sniperscope on a battery, a sprint on stamina. When he can't pay, the buff comes off; one he holds through `held_by`, his class, weapon, perk or an aura stays off until he has 5 seconds' worth again. A soldier without the resource holds it free. Lua's `QM.Buffs.define` takes `drain` too. Needs `resources` in `qm_features`.

## Buffs: `QM.Buffs`

The [buffs](#buffs-buffs) of `[buffs]`, from Lua:

```lua
QM.Buffs.define("example_mod:inspired", { like = "rally", name = "Inspired", time = 20,
  damage_resist = 10, stack = false })
QM.Buffs.define("example_mod:steady", { skill_bonus = 5, move_bonus = -10 })
QM.Buffs.class("sniper", "example_mod:steady")          -- every sniper holds it

QM.Skills.add({ class = "medic", name = "Second wind", description = "allies near him take less damage",
  unlock = 5, cooldown = 60, use = function(soldier)
    QM.Buffs.near(soldier, "example_mod:inspired", 150, "allies")
    buffSound:clone():play()
  end })
```

| Function | Does |
|---|---|
| `QM.Buffs.define(name, keys)` | A buff, with the keys of `[buffs]`. The game's `buffer(dude, name)` gives it too. Returns its definition. |
| `QM.Buffs.give(soldier, name, { time = n })` | Gives a buff (the game's names work too), with another time if set. False for a name with no buff. |
| `QM.Buffs.remove(soldier, name)`, `QM.Buffs.has(soldier, name)` | Takes it off; whether he has it. |
| `QM.Buffs.near(soldier, name, radius, who)` | Gives it once to every soldier within `radius` of him: `"allies"` (his side, him too), `"squad"` (the player's soldiers), `"enemies"` or `"all"`. Returns how many got it. For a buff that stays while they are near, give it an [`aura`](#auras-unit-and-rank-buffs). |
| `QM.Buffs.in_front(soldier, other)` | Whether `other` stands in the front third of the way the soldier faces (120 degrees), for a buff that only works one way. |
| `QM.Buffs.class(class, name, side)` | A buff every soldier of a class holds (on `side` only, when given); `nil` takes it away. |
| `QM.Buffs.get(name)` | A buff's definition. `QM.Buffs.GAME` holds the game's buffs, `QM.Buffs.STATS` the numbers and `QM.Buffs.NUMBERS` [QuarterMaster's](#quartermasters-buff-numbers). |
| `QM.Buffs.total(soldier, number)` | His buffs' number added up, such as `"damage_resist"` or `"plates"`. |
| `QM.Buffs.plates(soldier)`, `QM.Buffs.refill(soldier)` | His plates left and the most he can carry; fills them. Needs `buff_numbers`. |

`QM.Skills.set` and `add` take `buff`, `buff_radius` and `buff_targets` as a faction's `[[skills]]` do, and `QM.Weapons` takes `buff` (a held buff). Needs `buffs` in `qm_features`.

Template: [`class-skills`](#starting-from-a-template).

## Perks: `[perks]`

A promoted soldier draws his next perk at random from the game's 21. `[perks]` adds perks to that draw, and changes or takes out the game's, by their names:

```toml
[perks.party_member]
name = "Party Member"
text = "Holds the line under fire."
icon = "icons/party.png"                # shown at the game's 46 by 46
buff = { pin_resist = 30 }              # held while he has the perk
weight = 2                              # twice as likely as a game perk
classes = ["rifle", "gunner"]           # only riflemen and gunners draw it

[perks.avenger]
remove = true                           # the game's Avenger is never drawn

[perks.slugger]
text = "throws grenades 15% farther and faster, and fears nothing"
buff = "valor"
```

| Key | Meaning |
|---|---|
| `name`, `text` | Shown on the perk's icon as "name: text". Required for a new perk; on a game perk, setting one keeps the game's other. |
| `icon` | Its icon: an image file, or the name of an image in the game. A file is shown at the size of the game's perk icons (46 by 46), whatever its resolution. A new perk without one shows a blank icon. |
| `buff` | A [buff](#buffs-buffs) the soldier holds while he has the perk: its name, or a table of numbers. A game perk keeps what it does and adds the buff. |
| `weight` | How often it comes up next to a game perk, whose weight is 1. 0 keeps it out of the draw. |
| `classes` | Only soldiers of these classes draw it. |
| `remove` | A game perk, `true`: never drawn. A soldier who has it keeps it. |

| Name | Number | The game's perk |
|---|---|---|
| `slugger` | 1 | Throws grenades 15% farther and faster. |
| `collector` | 2 | Enemies he kills may drop a collector item. |
| `recon` | 3 | Reveals more when reading intel. |
| `inglorious_basterd` | 4 | Double experience for killing officers. |
| `avenger` | 5 | When he dies, four paratroopers are dropped. |
| `mentor` | 6 | A kill may call a sergeant. |
| `supply_enthusiast` | 7 | A chance of another lootable when using one. |
| `golden_boy` | 8 | Immune to standardisation. |
| `mud_for_blood` | 9 | May stop his own bleeding. |
| `liaison_officer` | 10 | His kills keep nearby vehicles longer. |
| `combat_pioneer` | 11 | Picks up and lays HE mines. |
| `psyko` | 12 | Health and morale back on hand-to-hand kills. |
| `village_burner` | 13 | Aims faster when both he and his target are inside buildings. |
| `shell_shocked` | 14 | May shrug off being stunned. |
| `line_backer` | 15 | May hold fast on his own. |
| `oathkeeper` | 16 | Morale back to full when an ally dies nearby. |
| `no_mercy` | 17 | Better aim at badly wounded enemies. |
| `raider` | 18 | More damage to enemies near the finish line. |
| `unshaken` | 19 | Unaffected by incoming fire until someone is hurt. |
| `eye_for_an_eye` | 20 | More damage for each squad mate down. |
| `gunfighter` | 21 | Tactical reloads with semi-automatics. |

A new perk is named `<mod id>:<key>` in Lua and keeps its number in saves. With the mod gone, the soldiers who had it lose it, and draw again if it was their next. Perks are the Allied soldiers'. Needs `perks` in `qm_features`, and an icon from a file needs `icon_files` too.

Lua: [`QM.Perks`](#perks-qmperks). Template: [`faction-classes`](#starting-from-a-template).

## Perks: `QM.Perks`

The [perks](#perks-perks) of `[perks]`, from Lua:

```lua
QM.Perks.define("example_mod:party_member", { name = "Party Member", text = "Holds the line under fire.",
  icon = "example_mod_party", buff = "example_mod:steady", classes = { "rifle", "gunner" } })
QM.Perks.change("avenger", { remove = true })

QM.Events.on("perk_gained", function(soldier, id)
  if id == "example_mod:party_member" then soldier.morale = 100 end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Perks.define(id, keys)` | A new perk, with the keys of `[perks]` (`icon` is an image's name) and `on_gain = function(soldier)`. Returns its number. |
| `QM.Perks.change(perk, keys)` | One of the game's, by name or number (1 to 21), changed or, with `remove = true`, taken out of the draw. |
| `QM.Perks.has(soldier, perk)`, `give`, `take` | Whether he has a perk (a game perk's name or number, or a new perk's id); give it to him; take it away. |
| `QM.Perks.number(perk)` | Its number, for the game's own `hasPerk(soldier, n)`. `QM.Perks.GAME` lists the game's perks by number. |

A perk gained is sent as the `perk_gained` [event](#game-events-qmevents). Needs `perks` in `qm_features`.

---

# Classes and skills

The Allied side's classes and the skills shown above a soldier's portrait: `[classes]` and `[[skills]]` in a faction, and `QM.Skills` from Lua for any mod.

**What they reach:**
- The three skills of each of the game's twelve Allied classes, for any mod ([`QM.Skills`](#class-skills-qmskills)): changed, given your own code, [ordnance](#ordnance) or another class's skill, removed, moved to another level, or added past the third (`QM.Skills.add`).
- A class's name, weapons, bonus and badge, in a faction that replaces the Allies ([`[classes.<slot>]`](#classes-classesslot-allied-side)).
- What a skill does in place of the game's: a [buff](#buffs-and-perks) (`buff`), ordnance (`ordnance`), or a function (`use`), each with a cooldown and a [resource](#resources) cost.

**What they don't reach:**
- New classes: a faction renames and re-equips the game's twelve; there is no thirteenth.
- The Germans' classes: the enemy has no skills to change. Give them [buffs by class](#auras-unit-and-rank-buffs) instead (`held_by = { classes = ["sniper"], side = "axis" }`).
- Classic and its modes: they have no class skills. Classic's own calls are on its bottom bar.

**Modes.** The Campaign only ([Game modes](#game-modes)).

## Classes: `[classes.<slot>]` (Allied side)

The game has 12 class slots: `rifle`, `light`, `gunner`, `medic`, `comms`, `officer`, `engy`, `scout`, `sniper`, `commando`, `sapper`, `intel`. You can rename and rebalance them, but not add new ones.

```toml
[classes.rifle]
name = "Rifleman"
description = "Medium to long range with the M1."
start_weapon = "m1"                        # given on promotion to this class
unlocks = ["m1", "m3", "bar"]              # weapon upgrade tiers 1 to 3
bonus = { speed = 0, skill = 5 }           # replaces the game's bonus for this class
icon = "icons/rifle.png"                   # class badge
```

- `unlocks` and `start_weapon` take any weapon tag, the faction's own new weapons too.
- `bonus` keys: `speed`, `skill`, `max_health` (also heals by the same amount) and `hth_damage` are added to the soldier; `detect_range` and `mine_detect_range` are multiplied.
- `skills = ["Smoke, ...", "Frag, ...", "Charge, ..."]` renames the class's three skills (name, then text). To change what they do, their icons and levels, or how many there are, use [`[[skills]]`](#skills-skills).
- With only a `name`, the vanilla description is kept, and the other way round.
- `buff` gives every soldier of the class a [buff](#buffs-buffs) he holds.
- `folder` and `frames` give the class a [look of its own](#art-variants-and-class-looks), drawn for every soldier of the class.

The vanilla values, for balancing against:

| Slot | Vanilla name | Start weapon | Vanilla bonus | Unlocks |
|---|---|---|---|---|
| `rifle` | Heavy Infantry | `m1` | none | `matchGarand`, `m1941`, `t20` |
| `light` | Light Infantry | `m1Carbine` | speed +10 | `m1CarbinePara`, `m2Carbine`, `m2CarbineA1` |
| `gunner` | Gunner | `bar` | speed -10, detect range +200 | `bren`, `m1919`, `vicker` |
| `medic` | Medic | keeps weapon | skill -15 | `sten`, `m3`, `m1` |
| `comms` | Signaller | keeps weapon | speed -10 | `sten`, `m3`, `tommy` |
| `officer` | Officer | keeps weapon | none | `m1Carbine`, `tommy`, `m1` |
| `engy` | Engineer | `shotgun` | mine detect x3 | `m3`, `m1Carbine`, `m1` |
| `scout` | Scout | `shotgun` | detect range x2 | `sten`, `m3`, `tommy` |
| `sniper` | Sniper | `1917` | skill +15 | `scopedGarand`, `scopedSpringfield`, `scopedEnfield` |
| `commando` | Commando | `sten` | hand-to-hand +25, health +20 | `m3`, `tommy`, `stenMKVI` |
| `sapper` | Sapper | `shotgun` | mine detect x3 | `sten`, `m3`, `tommy` |
| `intel` | Intel | `sten` | none | `m3`, `mp40`, `stg44` |

Template: [`faction-classes`](#starting-from-a-template).

## Skills: `[[skills]]`

A faction changes its classes' skills as [Class skills](#class-skills-qmskills) does from Lua: change a game skill, give it another class's skill, the faction's ordnance or another skill level, remove it, or add new ones.

```toml
[[skills]]
class = "rifle"
slot = 1
name = "Tungsten rounds"
description = "armour-piercing rounds, ready sooner"
icon = "icons/tungsten.png"
cooldown = 120

[[skills]]
class = "rifle"
slot = 3
game = "light:3"                        # the light infantry's charge

[[skills]]
class = "gunner"
slot = 3
remove = true                           # no incendiary rounds

[[skills]]
class = "sniper"
slot = 3
unlock = 1                              # head shots from the start

[[skills]]
class = "medic"
slot = 4                                # a new skill above the three
game = "officer:1"                      # the officer's rally
unlock = 4                              # at a skill level past 3
```

| Key | Meaning |
|---|---|
| `class`, `slot` | Required. The class ([class slots](#classes-classesslot-allied-side)) and the skill: 1 to 3 are the class's own, 4 and up new ones, above the third. |
| `game` | A game skill: `2` (the class's own skill 2) or `"light:3"` (any class's). The radio operator's calls go through only for radio operators. |
| `ordnance` | An `[[ordnance]]` id of this faction, thrown, fired or called in where the player clicks next (as its `skill` key does). |
| `remove` | `true`: the class has no skill in this slot. |
| none of these | On slots 1 to 3, the game's own skill stays, with the other keys' changes. A new slot needs `game` or `ordnance`. |
| `name`, `description` | The mouse-over text and the promotion's text for its skill level. They win over the class's `skills` names. |
| `icon` | An image file, shown at the size of the game's skill icons (46 by 46) whatever its resolution. A new skill without one shows the game's blank skill button. |
| `backdrop` | `true`: the icon is drawn on the game's blank skill button, fitted inside its circle, as the game's skill icons look. Leave it out for an icon with its own button drawn in. |
| `sprite_icon` | `true`, with `ordnance`: the ordnance's sprite on the game's blank skill button is the icon. It works on a game slot too, which otherwise keeps its own icon. |
| `cooldown` | Seconds before it can be used again (the game's own unless set). |
| `unlock` | The skill level it comes with; unless set, its slot number, or 3 for a new skill. Past 3, promotions offer more skill levels. |
| `buff`, `buff_radius`, `buff_targets` | What the skill does: gives a [buff](#buffs-buffs) to the soldier, or with `buff_radius` to every soldier within that distance (`buff_targets`: `"allies"`, `"enemies"` or `"all"`). |
| `cost` | `{ stamina = 40 }`: paid from the soldier's [resources](#resources-resources) when the skill is used. If he is short, the click is refused with "<label> too low". A skill that waits for a throw or a click pays when its cooldown starts, so one armed and never used costs nothing. A game skill takes it too. Needs `resources`. |

One entry per class and slot, and none on a slot the faction's ordnance takes. Class skills are the player's, so on the Axis side they are never used. Needs `skills` in `qm_features`, and `skill_backdrops` for `backdrop` and `sprite_icon` (here and on an `[[ordnance]]` entry's `skill`).

Template: [`faction-classes`](#starting-from-a-template).

## Class skills: `QM.Skills`

Each class has three skills, one per skill level, shown above the soldier's portrait in a Campaign battle (classic mode has no class skills). A mod can change any of them (give it its own code, ordnance, another class's skill or another skill level), remove one, or add new skills, at skill levels past 3 too.

The simplest is a new skill. `QM.Skills.add` puts it on the class's next free slot above the game's three:

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Skills.add({
  class = "rifle",                    -- the class that gets the skill
  name = "Rally",
  description = "charge forward, as the light infantry do",
  icon = "example_mod_rally",         -- assets/sprites/example_mod_rally.png
  cooldown = 90,                      -- seconds before it is ready again
  use = function(soldier)
    buffer(soldier, "charge")         -- the game's own charge buff
    buffSound:clone():play()
  end,
})

return ExampleMod
```

Everything else is `QM.Skills.set` on a slot: 1 to 3 are the class's own skills, 4 and up new ones.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

-- Change a game skill: the riflemen's armour-piercing rounds, with a new name, icon and cooldown.
QM.Skills.set({ class = "rifle", slot = 1, name = "Tungsten rounds",
  description = "armour-piercing rounds, ready sooner", icon = "example_mod_tungsten", cooldown = 120 })

-- Give a game skill your own code: the riflemen's rifle grenade becomes a steadying buff.
QM.Skills.set({ class = "rifle", slot = 2, name = "Hold fast", description = "steady under fire",
  cooldown = 90, use = function(soldier)
    buffer(soldier, "hold fast")          -- the game's own buff
    buffSound:clone():play()
  end })

-- Another class's game skill: the riflemen's third is the light infantry's charge.
QM.Skills.set({ class = "rifle", slot = 3, game = "light:3" })

-- Remove a skill, and give another an earlier level.
QM.Skills.remove("gunner", 3)                               -- no incendiary rounds
QM.Skills.set({ class = "sniper", slot = 3, unlock = 1 })   -- head shots from the start

-- New skills, as many as you like, at skill levels past 3 too.
QM.Skills.add({ class = "medic", game = "officer:1", unlock = 4 })   -- the officer's rally

return ExampleMod
```

`set` and `add` take the keys of a faction's [`[[skills]]`](#skills-skills) (`class`, `slot`, `game`, `ordnance`, `remove`, `name`, `description`, `icon`, `backdrop`, `sprite_icon`, `cooldown`, `unlock`), with these differences:

| Key | In Lua |
|---|---|
| `slot` | Required for `set`; `add` takes the next free one. New skills go above the third, seven to a column, then in a column to the right. |
| `use` | `function(soldier, index)`: what the skill does, at once, when it is clicked. |
| `ordnance` | An entry or its id from [`QM.Ordnance`](#ordnance-qmordnance). |
| `icon` | An image's name in the game (an image in `assets/sprites/`). |
| `name`, `description` | Shown as "name: description". |
| `cooldown` | The game's own, the ordnance's, or 60 for `use`, unless set. The button shows the time left. |
| `unlock` | Up to the class's highest skill level. |

`QM.Skills.remove(class, slot)` is `set` with `remove = true`, and `QM.Skills.get(class, slot)` returns what is set. `QM.Skills.maxLevel(class)` is the class's highest skill level: 3, or the highest `unlock` a mod gave one of its skills. For a mod that draws its own buttons, the blank skill button (46 by 47) is the image `qm_skill_blank` once the game has loaded, and `QM.Skills.onButton(image)` returns that image drawn on it. A skill level whose skills have all moved or gone is still a step in promotions, with no text. Several mods can change the same class; for one slot, the last one loaded holds, with a line in the log.

Needs `skills` in `qm_features` (or `ordnance` when a skill uses ordnance), which also has QuarterMaster add the hooks skills work through. `backdrop`, `sprite_icon` and the blank skill button need QuarterMaster 2.2.2 (`min_qm`).

Template: [`class-skills`](#starting-from-a-template).

---

# Commander abilities

The ability cards the player picks from after a battle: `[abilities]` in `qm.toml`, and `QM.Abilities` from Lua.

**What they reach:**
- The game's abilities: how often each is offered (`weight`), its cooldown, what it calls in or gives, its icon and text, or left out (`remove = true`) ([`[abilities]`](#commander-abilities-abilities)).
- Abilities of your own, doing what the game's do: reveal the enemy, heal, send reinforcements, call in [ordnance](#ordnance), give a [buff](#buffs-and-perks), or run your own code (`use`).
- A cost in [command points](#resources) or another commander resource.

**What they don't reach:**
- Classic's bottom bar: its radio calls, reinforcements and gear are the game's own menus, not abilities. [Ordnance](#ordnance) with `replaces` changes what a call fires, and the [code recipes](#a-button-in-the-battle) show a button of your own.
- How many cards are dealt: the game deals three. A mod changes how often an ability comes up (`weight`), not how many are dealt.
- Advanced trench mode's ability cards: they are that mode's own, not these abilities.

**Modes.** The Campaign only: the cards are picked on the Campaign's career panel, and Classic has none ([Game modes](#game-modes)).

## Commander abilities: `[abilities]`

When a battle promotes the commander, the player picks one of three ability cards drawn from the game's 34, each with a rarity from bronze (1) to 5. `[abilities]` adds abilities to that offer and changes or takes out the game's, by their names:

```toml
[abilities.heavy_barrage]
name = "Heavy barrage"
text = "Heavy shells on the spot you click: 5, and 2 more for each tier."
icon = "icons/barrage.png"              # shown at the game's 46 by 46
ordnance = "heavy_barrage"              # an [[ordnance]] of kind artillery, airstrike or drop
per_rarity = { shots = 2, cooldown = -60 }   # each tier above the first

[abilities.armour]
name = "Armour support"
text = "A Sherman for 3 minutes, and 1 more for each tier."
vehicle = "sherman"
minutes = 3
per_rarity = { minutes = 1 }

[abilities.hold_the_line]
name = "Hold the line"
text = "The squad shrugs off fire for 30 seconds."
buff = { pin_resist = 100, damage_resist = 10 }
time = 30
cooldown = 900

[abilities.mortars]
remove = true                           # the game's 81mm mortars are never offered
```

| Key | Meaning |
|---|---|
| `name`, `text` | Shown on the card. Required for a new ability; on a game ability, setting one keeps the game's other. |
| `icon` | Its icon: an image file, or the name of an image in the game. A file is shown at the size of the game's ability icons (46 by 46), whatever its resolution. A new ability without one shows a blank icon. |
| `weight` | How often it is offered next to a game ability, whose weight is 1. 0: never. |
| `remove` | A game ability, `true`: never offered. One already picked stays. |
| `cooldown` | Seconds before it can be used again: 1800 unless set. |
| `ordnance` | What it calls in on the spot the player clicks: an [`[[ordnance]]`](#ordnance-ordnance-and-explosions) of kind `artillery`, `airstrike` or `drop`, a [drone](#drones-loiter) (`loiter`), an [aircraft that lands](#aircraft-that-land-lands) (`lands`), or a [guided](#guided-rounds-guided) round, fired in at the spot from the player's edge of the screen. The mod's own by its id, or another mod's by its full id. |
| `vehicle`, `minutes` | A vehicle sent in from the start line, and how many minutes it stays (3). |
| `buff`, `time` | A [buff](#buffs-buffs) every soldier of the squad gets, and its seconds (the buff's own unless set). |
| `sound`, `announce` | A game sound played when it is used (`buffSound` unless set), and a line shown. |
| `place` | Objects put down where the player clicks: a [`place` list](#objects-on-the-map-map-and-place), such as a sandbag wall. |
| `per_rarity` | What grows with each tier above the first: `shots` (the ordnance's), `minutes`, `cooldown` and `time`. Below 0 shrinks it. |

What an ability does is its `ordnance`, `vehicle`, `buff`, `place`, and the [kinds below](#reveal-heal-reinforcements-and-uses); with several, they all happen when it is used. On a game ability, any of them replaces what the game's does.

The game's abilities, by the name `[abilities]` takes and the number Lua takes:

| Name | Number | On the card |
|---|---|---|
| `reinforcements` | 1 | Reinforcements |
| `spirit_of_the_29th` | 2 | Spirit of the 29th |
| `strategic_bombing` | 3 | Strategic Bombing |
| `sherman` | 4 | Sherman |
| `mortars` | 5 | 81mm Mortars |
| `greyhound` | 6 | GreyHound |
| `supply_drop` | 7 | Supply Drop |
| `spotter_plane` | 8 | Spotter Plane |
| `precision_strike` | 9 | Precision strike |
| `tactical_advantage` | 10 | Tactical advantage |
| `flanking` | 11 | Flanking |
| `westpointer` | 12 | Westpointer |
| `informant` | 13 | Informant |
| `smoke_screen` | 14 | Smoke Screen |
| `wp_barrage` | 15 | WP Barrage |
| `lets_go` | 16 | 29th Lets Go!! |
| `anti_tank_support` | 17 | Anti Tank support |
| `airburst` | 18 | AirBurst |
| `ranger_training` | 19 | Ranger Training |
| `dismiss` | 20 | Dismiss |
| `ambulance` | 21 | Ambulance |
| `m10` | 22 | M10 |
| `p38` | 23 | P38 |
| `p47` | 24 | P47 |
| `meat_grinder` | 25 | Meat Grinder |
| `ht105` | 26 | 105 HT |
| `french_resistance` | 27 | French Resistance |
| `para_drop` | 28 | Para Drop |
| `take_charge` | 29 | Take Charge |
| `land_mattress` | 30 | Land Mattress |
| `howitzer` | 31 | Howitzer |
| `big_red_one` | 32 | Big Red One |
| `churchill` | 33 | Churchill |
| `scrounger` | 34 | Scrounger |

A new ability is named `<mod id>:<key>` in Lua and keeps its number in saves. With the mod gone, a slot that held it is emptied. Abilities are the player's, on the Allied side. Needs `abilities` in `qm_features`. Some keys need more: `ordnance` needs `ordnance`; an icon from a file needs `icon_files`; `reveal`, `heal`, `reinforce` or `uses` need `ability_kinds`; and `place` needs `placed_objects`.

Lua: [`QM.Abilities`](#commander-abilities-qmabilities). Templates: [`faction-fire-support`](#starting-from-a-template), [`ordnance-tables`](#starting-from-a-template).

### Reveal, heal, reinforcements and uses

Four more keys: a spotter's sight, a medic's work, men sent up, and how often a battle allows it:

```toml
[abilities.aid_station]
name = "Aid station"
text = "Medics to the spot you click: everyone near it patched up. Twice a battle."
heal = { radius = 200 }                 # to full health, on a clicked spot
uses = 2
cooldown = 300

[abilities.recon_flight]
name = "Recon flight"
text = "Every enemy marked for 40 seconds, 10 more for each tier."
reveal = 40
per_rarity = { reveal = 10 }

[abilities.rifle_platoon]
name = "Rifle platoon"
text = "A rifle squad and its medic come up from the start line."
reinforce = { soldiers = [{ class = "rifle", count = 6 }, { class = "medic" }] }

[abilities.spotter_plane]
uses = 1                                # the game's spotter plane, once a battle
```

| Key | Meaning |
|---|---|
| `reveal` | Seconds every enemy soldier and vehicle is marked, as the spotter plane marks them (30 to 50 seconds); soldiers hidden by stealth or camo are shown. |
| `heal` | `{ amount, radius, at }`: the player's soldiers within `radius` (150) of a spot brought to their most health, or up by `amount` health points (`"full"` unless set). `at` is `click` (the default: the spot the player clicks), `all` (every soldier of the side, wherever he is), or a place: `start`, `front`, `squad`, `line`. |
| `reinforce` | `{ soldiers = [{ unit, class, count }], at }`: soldiers of the player's side, led by the AI. `unit` is one of the side's (`base` unless set, `sarge`, `para`, `french`, `grunt`), `class` gives the class and its weapon (without one, a rifleman's gun), `count` 1 to 20 (1); 40 in all at most. `at` is `start` (the default; they walk up to the front), `front`, `squad`, `line` or `click`. |
| `uses` | How many times it can be used in a battle, 1 to 99. A game ability takes it too. |
| `cost` | `{ command = 3 }`: paid from the commander's [resources](#resources-resources) (`scope = "commander"`) when it is used. If the commander is short, the ability is refused with "<label> too low" and its timer doesn't start. A game ability takes it too; it pays when its timer starts. Needs `resources`. |

**Heal** gets a downed soldier healed above 10 health back up, as the medic's patch does; unlike the medic's, it also stops the bleeding of one still down, and always stops a frangible round's bleeding. A click where no one is hurt does not use the ability. **Reinforcements** are not the player's squad: they fight under the AI, as the paratroopers of the game's Para Drop do, and a [faction](#faction-mods-factiontoml)'s units and classes dress and arm them. **Uses** come back with each new battle; the player is told how many are left after each one, and refused after the last. A game ability's use counts when its timer starts, so one that waits for a click counts at the click.

`per_rarity` takes `reveal` (seconds) and `heal` (a heal's `amount`) too. Each needs `ability_kinds` in `qm_features`.

## Commander abilities: `QM.Abilities`

The [abilities](#commander-abilities-abilities) of `[abilities]`, from Lua, with `use` for anything else:

```lua
ExampleMod.rockets = QM.Ordnance.register({
  id = "example_mod:rockets",
  kind = "artillery",
  explosion = "artyExplosion",
  shots = 12,
  spread = 300,
  interval = 0.2,
})

QM.Abilities.define("example_mod:rockets", { name = "Rocket barrage",
  text = "12 rockets on the spot you click, 4 more for each tier.", icon = "example_mod_rockets",
  ordnance = "example_mod:rockets", per_rarity = { shots = 4 } })

QM.Abilities.define("example_mod:radio_check", { name = "Radio check", cooldown = 300,
  use = function(slot, rarity)
    anounceStuff("All stations, radio check. Rarity " .. rarity)
    return true                           -- false: not used, no cooldown
  end })

QM.Abilities.change("spotter_plane", { weight = 3 })   -- offered three times as often
```

| Function | Does |
|---|---|
| `QM.Abilities.define(id, keys)` | A new ability, with the keys of `[abilities]` (`icon` is an image's name, `ordnance` a full id), or `use = function(slot, rarity)` that returns `false` when it wasn't used. Returns its number. |
| `QM.Abilities.change(ability, keys)` | One of the game's, by name or number (1 to 34): renamed, given a new use, weighted, or with `remove = true` never offered. |
| `QM.Abilities.uses_left(ability)` | How many [uses](#reveal-heal-reinforcements-and-uses) it has left this battle, or `nil` without a limit. |
| `QM.Abilities.reveal(seconds)`, `QM.Abilities.heal(heal, x, y, amount)`, `QM.Abilities.reinforce(reinforce, x, y)` | What `reveal`, `heal` and `reinforce` do, from a mod's own `use`: each returns how many soldiers it reached. `x`, `y` are a spot on the map; `amount` is `"full"` or points. |
| `QM.Abilities.number(ability)`, `QM.Abilities.GAME` | Its number (`player.skill[slot].id`); the game's abilities by number. |

Needs `abilities` in `qm_features`, and `ordnance` as well for an ability that calls in ordnance.

---

# Resources

An amount kept for each soldier or for the commander, such as a battery or command points, that skills, weapons and abilities cost and buffs drain: `[resources]` in `qm.toml`, and `QM.Resources` from Lua.

**What they reach:**
- An amount for each soldier who matches: of a side, a class or a unit (`scope = "soldier"`, `classes = ["sniper"]`), on either side.
- One amount for the commander (`scope = "commander"`), which [commander abilities](#commander-abilities) cost.
- Costs and drains: a [class skill](#classes-and-skills) or a [weapon](#weapon-behaviour) that costs it (`cost = { rounds = 1 }`), and a [buff](#buffs-and-perks) that drains it while held (`drain = { battery = 1 }`).
- A bar under each of the player's soldiers, and over his face in the squad's row of faces. The enemy's amounts are kept and spent, and not drawn.

**What they don't reach:**
- The game's own counts: Classic's tactical points (`player.tp`), a soldier's health or ammunition. Code reads and sets those directly ([Game reference](#game-reference)).
- Vehicles: they keep no resources.
- A cost in a resource the payer doesn't keep: it is free. A class skill's or weapon's `cost` in a commander resource, or in one only other classes keep, costs nothing.

**Modes.** Every [game mode](#game-modes). Classic does not draw the squad's row of faces, so there the bars show only under the soldiers. Of the tables, only a commander ability's `cost` spends a commander resource, so only in the Campaign; from Lua, `QM.Resources` spends and gives it in any mode.

## Resources: `[resources]`

A resource is an amount kept for each soldier, or one for the commander: a battery, stamina, rounds carried, command points. Skills, weapons and commander abilities cost them, and buffs drain them while they are on:

```toml
# A battery each scout and sniper carries, drained while his sniperscope is on.
[resources.battery]
label = "Battery"
max = 60
regen = 0.2
colour = [120, 255, 120]
classes = ["scout", "sniper"]
side = "allied"

# Stamina: every Allied soldier's, for the scouts' sprint.
[resources.stamina]
label = "Stamina"
max = 100
regen = 4
colour = [255, 210, 90]
side = "allied"

# Rounds a gunner carries: each shot of his machine gun takes one (resources.lua).
[resources.rounds]
label = "Rounds"
max = 300
colour = [200, 200, 200]
classes = ["gunner"]
side = "allied"

# Command points: the commander's, for abilities.
[resources.command]
label = "Command"
scope = "commander"
max = 10
start = 3
regen = 0.05

# The sniperscope: held by scouts and snipers while the battery lasts (1 a second).
[buffs.sniperscope]
name = "Sniperscope"
detect_bonus = 25
held_by = { classes = ["scout", "sniper"], side = "allied" }
drain = { battery = 1 }

# An air recon for 4 command points: every enemy marked for 15 seconds.
[abilities.air_recon]
name = "Air Recon"
text = "Every enemy marked for 15 seconds."
reveal = 15
cooldown = 120
cost = { command = 4 }
```

| Key | Meaning |
|---|---|
| `label` | The name shown: "Battery too low". The key unless set. |
| `max` | The most there can be: 100 unless set. |
| `start` | How much each soldier, or the commander, starts a battle with: `max` unless set. |
| `regen` | Added each second; below 0, taken away. 0 unless set: it comes back only through Lua. |
| `shown` | `"bar"` (the default) or `"none"`: see below. |
| `colour` | The bar's colour, `[r, g, b]`, each 0 to 255. A light blue unless set. |
| `scope` | `"soldier"` (the default): each soldier keeps his own. `"commander"`: one amount, the player's, which abilities cost. |
| `side` | A soldier resource: only the soldiers of this side keep it, `"allied"` or `"axis"`. In a faction, the faction's own side unless set. |
| `classes` | A soldier resource: only soldiers of these classes keep it, by the game's name (`sniper`, `gunner`, `medic`, `scout`, `rifle` and `light` for the riflemen ...; a soldier with no class yet is `""`). |
| `units` | A soldier resource: only soldiers of these units keep it (`base` for a side's own, `para`, `ss` ...). |

A soldier keeps a resource when he matches each of `side`, `classes` and `units` that is given. A skill, weapon or buff that costs a resource he doesn't keep is free for him.

**Bars.** A resource shown as a bar is drawn under each of the player's soldiers, one line per resource, and above his health in the squad's row of faces where the game shows it (not in Classic, which has no faces). The commander's are at the bottom right, above the abilities, with their labels.

**Each battle** starts at `start`, with regen from there. The amounts are part of the save, so a battle loaded from a save goes on with what each soldier had. A save opened without the mod loses nothing of the game's.

**In Lua**, a `qm.toml` resource is `<mod id>:<key>`, and its key alone when no other resource has that key; costs and drains name it either way. Lua can read and change the amounts with [`QM.Resources`](#resources-qmresources).

Needs `resources` in `qm_features`, and the features of what costs them (`skills`, `weapon_kinds`, `abilities`, `buffs`).

Template: [`resources`](#starting-from-a-template).

### What costs them

A cost is a table of resources and amounts, `{ stamina = 40 }`, and is paid in full or not at all:

| Where | Key | Paid |
|---|---|---|
| A class skill ([`[[skills]]`](#skills-skills), `QM.Skills`) | `cost` | When it is used. Short, the click is refused. |
| A weapon ([behaviour](#weapon-behaviour-weapon_kinds), `QM.Weapons`) | `cost` | For each round fired. Short, he doesn't fire. |
| A commander ability ([`[abilities]`](#commander-abilities-abilities)) | `cost` | From the commander's resources, when it is used. Short, it is refused. |
| A buff ([`[buffs]`](#buffs-buffs)) | `drain` | Each second while he holds it. Short, it comes off. |

A refusal says "<label> too low" over the soldier, or on the commander's line for an ability.

## Resources: `QM.Resources`

[Resources](#resources-resources) are defined in `qm.toml` or a faction, or by Lua with `QM.Resources.define`. Lua can read and change the amounts and give costs wherever the tables take them. Here a skill and a weapon get costs, and the gunners' rounds are refilled at each wave:

```lua
-- A sprint for the scouts: faster for 8 seconds, for 40 stamina (refused when he has less).
QM.Skills.add({
  class = "scout",
  name = "Sprint",
  description = "Faster for 8 seconds. Costs 40 stamina.",
  icon = "example_mod_sprint",       -- assets/sprites/example_mod_sprint.png
  buff = { name = "Sprint", time = 8, move_bonus = 40 },
  cooldown = 20,
  cost = { stamina = 40 },
})

-- Each shot of these Allied machine guns takes one of the gunner's rounds; out of rounds, he
-- does not fire.
for _, tag in ipairs({ "bar", "bren", "m1919", "johnson" }) do
  QM.Weapons.set(tag, { cost = { rounds = 1 } })
end

-- Fresh rounds for every gunner as a wave starts.
QM.Events.on("wave_start", function(wave)
  for _, s in ipairs(player.deployedTroops) do
    if QM.Resources.has(s, "rounds") then
      QM.Resources.set(s, "rounds", 300)
    end
  end
end, "example_mod")
```

`who` is a soldier, or `nil` for the commander. `name` is a resource's full id (`example_mod:battery`) or its key.

| Function | Does |
|---|---|
| `QM.Resources.define(id, keys)` | A resource from Lua, with the keys of [`[resources]`](#resources-resources). Its id is used as it is. |
| `QM.Resources.get(who, name)` | The amount, or `nil` when the resource isn't his. |
| `QM.Resources.set(who, name, n)` | Sets it, kept between 0 and `max`; returns the amount. |
| `QM.Resources.give(who, name, n)` | Adds `n` (takes it away below 0); returns the amount. |
| `QM.Resources.has(who, name)` | True when the resource is his. |
| `QM.Resources.can(who, cost)` | True when he has all of `cost` (`{ [name] = n }`); else `false` and the first one he is short of. |
| `QM.Resources.spend(who, cost)` | Pays all of `cost`, or nothing: true when paid. |
| `QM.Resources.find(name)` | A resource's definition: `id`, `label`, `max`, `start`, `regen`, `scope` ... |

`QM.Skills.set` and `add`, `QM.Weapons.set` and `kind`, `QM.Abilities.define` and `change`, and `QM.Buffs.define` take `cost` (a buff `drain`) as the tables do. A soldier's amounts are kept in `soldier.qmRes`, the commander's in `player.qmRes`, so the save keeps them.

Needs `resources` in `qm_features`.

Template: [`resources`](#starting-from-a-template).

---

<!-- group: Weapons and fire support -->

# Weapon behaviour

What a weapon does beyond its numbers: `[weapon_kinds]` in a faction, and `QM.Weapons` from Lua. New weapons, and the game's reskinned, are a faction's: [Weapons](#weapons-weapons).

**What it reaches**, for any weapon tag of either side, or a kind several tags share:
- Its ammunition: charges, what happens when it runs dry, casings (`ammo`, `when_empty`, `casing`).
- Its shots: pellets, close range, tracers, heavy hits that smash cover, a burst against vehicles, gibs, armour hits (`pellets = 8`, `heavy_hits = true`).
- Being seen: quiet shots and night sights (`suppressed`, `reveal_chance`, `night_sight`).
- What it counts as for the game's SMG and LMG checks (`counts_as = "smg"`), and a second round it fires, such as a grenade from a rifle (`fires`).
- Lying down to fire, close combat, damage to vehicles, a buff while it is held, and a [resource](#resources) each shot costs (`prone`, `melee_damage`, `vehicle_damage`, `buff`, `cost`).

**What it doesn't reach:**
- A weapon's numbers (damage, range, accuracy, rate of fire, magazine): a faction's [`[[weapons]]`](#weapons-weapons), which also makes new weapons and reskins the game's.
- Who carries it: [weapon pools](#loot-and-weapon-pools) and a faction's [classes](#classes-classesslot-allied-side).
- Grenades and rounds that explode: [ordnance](#ordnance).
- A vehicle's guns: [vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns).

**Modes.** Every [game mode](#game-modes).

## Weapon behaviour: `[weapon_kinds]`

The game decides some of a weapon's behaviour by its class or tag: an AT rifle fires a set number of shots and is dropped when they run out, only the Boys rifle smashes cover, only the Sten Mk VI fires quietly. A copy made with `based_on` gets a new tag and so loses that behaviour. Behaviour keys set it on any weapon, reskin or new, and a **kind** is a named set of them that weapons share:

```toml
[weapon_kinds.at_rifle]
like = "boysRifle"                 # start from the Boys rifle: charges, heavy hits
ammo = "magazine"                  # but fire from its own magazine, and reload
prone = true                       # lie down to fire it
vehicle_damage = { armor_1 = [10, 40], armor_2 = [1, 5], puma = [5, 15] }

[[weapons]]
tag = "example_at_rifle"
based_on = "boysRifle"
name = "Example AT Rifle"
stats = { ammo = 4, maxAmmo = 4 }
kind = "at_rifle"

[[weapons]]
tag = "example_quiet_smg"
based_on = "stenMKVI"
name = "Example Quiet SMG"
suppressed = true                  # firing does not always break stealth or camo
reveal_chance = 3                  # percent per enemy who sees the shooter
```

A kind is `[weapon_kinds.<name>]` (letters, digits and underscores), and a weapon takes it with `kind = "<name>"`. Kinds are the mod's own: the game has none, so `at_rifle` above is only the example's name, and the game's AT rifles keep their own behaviour. The keys go on a kind, on a weapon, or both; a weapon's own keys win over its kind's, and a key nobody sets keeps the game's behaviour. `like` (kinds only) names a game weapon to start from, with every key as that weapon has it: `"boysRifle"` brings everything the Boys rifle does, `"stenMKVI"` the quiet shots, `"shotgun"` the spread and close range. An AT rifle is a weapon based on `boysRifle` or `pz39`, or with `class = "atRifle"`. The game's AT rifles are loot with a set number of shots; the example above reloads instead, and stays in the soldier's hands when empty.

The last column is what the game does when the key is left unset; no game weapon sets these keys.

| Key | Values | Meaning | Unset (the game's behaviour) |
|---|---|---|---|
| `ammo` | `"magazine"`, `"charges"` | Where shots come from: the weapon's own `ammo` and `maxAmmo`, refilled by reloading, or the set shots of an AT rifle picked up as loot ("N shots left" over the soldier, no reloading; AT rifles only). | charges for AT rifles |
| `when_empty` | `"reload"`, `"switch_back"` | Reload, or go back to the gun the soldier had before he readied an AT rifle (with none, he reloads). With only `ammo` set it follows: a magazine reloads, charges switch back. | switch back for AT rifles |
| `casing` | `"shell"`, `"small_shell"`, `"big_shell"`, `"shotgun_shell"`, `"none"` | The casing each shot drops. | small for SMGs, big for AT rifles, the shotgun's own |
| `pellets` | `true`, `false` | A shotgun's spread: a miss leaves four tracers and no dirt splash. | on for the shotgun |
| `close_range` | `true`, `false` | A shotgun's range: much more accurate and twice the damage up close, weaker far off. | on for the shotgun |
| `tracer` | `"normal"`, `"red"`, `"armor_piercing"`, `"incendiary"`, `"heavy"` | The tracer a miss leaves. A soldier's special rounds keep their own. | heavy for AT rifles |
| `miss_morale` | `true`, `false` | Three misses in four shake the target's morale once more. | on for AT rifles |
| `breaks_trees` | `true`, `false` | A miss that hits a tree breaks it. | on for AT rifles |
| `heavy_hits` | `true`, `false` | A shot that strikes light cover smashes it, and one miss in four bursts on the ground by the target (`flakExplosion` unless `vehicle_burst` says otherwise). | on for the Boys rifle |
| `vehicle_burst` | an explosion, or `"none"` | The explosion one miss in four sets off on the ground by the target: one of the game's (as in [`[[explosions]]`](#ordnance-ordnance-and-explosions), or a game name such as `flakExplosion` or `pzExplosion`), or one of your `[[explosions]]`. | `flakExplosion` for the Boys rifle, `pzExplosion` for the PzB 39 |
| `gibs` | `true`, `false` | A hit that cover doesn't stop kills an Axis soldier outright and blows him apart; an Allied one, (difficulty + 1) times in 10. | on for AT rifles |
| `armor_hit` | `true`, `false` | A hit on armour plays the AT rifle's hit sound and sparks. | on for AT rifles |
| `suppressed` | `true`, `false` | Firing does not always break the stealth or camo buff: each shot rolls to give the shooter away. | on for the Sten Mk VI |
| `reveal_chance` | 0 to 100 | With `suppressed`: the chance in percent, per enemy who can see the shooter, that a shot gives him away. | 5 |
| `counts_as` | `"smg"`, `"lmg"`, `"rifle"` | The role the game's SMG and LMG checks see: an SMG's accuracy up close, an LMG's drop at long range, the gunner's assistant, the AI's squad role. | the weapon's class |
| `night_sight` | `true`, `false` | The IR StG 44's sight: sees through smoke, spots as well at night, finds hidden enemies and vehicles, and spots ambushes while standing still. | on for the IR StG 44 |
| `fires` | an `[[ordnance]]` id | Each shot leaves as that ordnance, towards the target and spread by the shooter's skill. A thrown ordnance is lobbed (`impact = true` makes it go off where it lands, like a rocket); a rifle or launcher one (`kind = "rifle"` or `"launcher"`) flies flat. | bullets |
| `fires_chance` | 0 to 100 | With `fires`: the share of shots, in percent, that leave as the ordnance; the rest are bullets. | every shot |
| `fires_ammo` | 1 or more | With `fires`: the ordnance's own rounds, apart from the magazine, full again each battle. A shot as the ordnance uses one and shows the rounds left; with none left the weapon fires bullets. | the magazine is the ordnance |
| `prone` | `true`, `false` | The soldier lies down to fire it, as with a bipod set up. `false` keeps him standing when he readies an AT rifle he carries. | on for an AT rifle the player's soldier readies |
| `vehicle_damage` | `{ armor_1 = [10, 40], puma = [5, 15] }` | What a hit does to a vehicle, by armour level (`armor_0`, `armor_1`, `armor_2`) and by vehicle tag; a tag wins over its armour level. An AT rifle (`armor_hit`) rolls it in place of the game's; any other weapon with it damages vehicles too (a heavy machine gun, an autocannon), with the metal chunks of an AT rifle's hit. A shot that leaves as ordnance (`fires`) hurts a vehicle by its explosion instead. | AT rifles: 1 to 50 against armour 1, else 1 to 10; other weapons none |
| `melee_damage` | a number, or `[min, max]` | Added to the soldier's hand-to-hand damage roll: a bayonet, a knife, a shovel. A number below 0 is a penalty. | 0 |
| `melee_skill` | a number | Added to his hand-to-hand attack roll, which is out of 100 (the commando's is +10). | 0 |
| `melee_defense` | a number | Added to his roll to fend off a hand-to-hand attack: a shield, a long weapon. | 0 |
| `buff` | a buff's name, or a table | A [buff](#buffs-buffs) he holds while the weapon is in his hands: cover penetration, accuracy, slower movement for a heavy gun. | none |
| `cost` | `{ rounds = 1 }` | Paid from the soldier's [resources](#resources-resources) for each round fired. If he is short, he doesn't fire, as when his gun is not ready. A soldier without the resource fires free. | none |

Where a table takes `[min, max]`, each roll is a whole number between the two; a single number is always that number. The keys work on both sides. They need `weapon_kinds` in `qm_features`, except `heavy_hits`, `suppressed` and `reveal_chance` (`weapon_traits`), `prone` (`weapon_prone`), the three melee keys (`weapon_melee`), `vehicle_damage` (`vehicle_damage`) and `cost` (`resources`); `fires` also needs `ordnance`, for the `[[ordnance]]` it fires. A mod's Lua sets the same keys with [`QM.Weapons`](#weapon-behaviour-qmweapons).

Template: [`faction-weapon-kinds`](#starting-from-a-template).

### Launchers and pick-ups

A weapon that `fires` ordnance is a launcher. `replaces_pickup` (on a new weapon) puts a weapon in place of the game's AT rifle loot for the faction's soldiers:

```toml
[[ordnance]]
id = "example_rocket"
sprite = "weapons/example_rocket.png"
explosion = "faust"
impact = true                      # goes off where it lands

[[weapons]]
tag = "example_launcher"
based_on = "m1"
name = "Example Launcher"
stats = { ammo = 1, maxAmmo = 1, range = 300 }
fires = "example_rocket"           # each shot is the rocket
casing = "none"

[weapon_kinds.pickup_rifle]
like = "boysRifle"                 # all of the Boys rifle's behaviour

[[weapons]]
tag = "example_pickup_rifle"
based_on = "boysRifle"
name = "Example Pick-up AT Rifle"
kind = "pickup_rifle"
replaces_pickup = "boysRifle"      # what our soldiers get from the Boys rifle loot
```

A launcher's round with [`guided`](#guided-rounds-guided) goes for what the soldier shot at. A faction's [drones](#drones-loiter) (`kind = "loiter"`) and [aircraft](#aircraft-that-land-lands) (`kind = "lands"`) are called in by its abilities, conditions and class skills; an aircraft brings the faction's side's soldiers.

`replaces_pickup` is `"boysRifle"` or `"pz39"`. A soldier of the faction's side who picks up that AT rifle gets this weapon instead, with the loot's shots. The loot itself, the rifle on his back and its text stay the game's; change them in `[sprites]` and `[text]` (`loot_boysRifle`, `pack_boysRifle`, `lootText_boysRifle`). A weapon based on an AT rifle needs a kind `like` it to keep its behaviour, since its new tag loses what the old tag gave.

### A grenade launcher on a gun

With `fires_chance` and `fires_ammo`, a gun fires bullets and, now and then, the ordnance from a few rounds of its own:

```toml
[[ordnance]]
id = "example_launcher_grenade"
kind = "rifle"                     # flies flat, as a rifle grenade
sprite = "weapons/example_launcher_grenade.png"
explosion = "rifle_grenade"
range = 400

[[weapons]]
tag = "example_grenade_rifle"
based_on = "m1"
name = "Example Grenade Rifle"
fires = "example_launcher_grenade"
fires_chance = 20                  # one shot in five
fires_ammo = 3                     # three grenades a battle, apart from the magazine
```

### Close combat: bayonets, knives, shields

The melee keys change hand-to-hand combat, which the game rolls in two steps: the attacker's skill roll to land a blow (out of 100) against the defender's skill roll to fend it off, then the attacker's damage roll.

```toml
[weapon_kinds.bayonet]
like = "m1"
melee_damage = [10, 50]            # added to his hand-to-hand damage
melee_skill = 10                   # and to his attack roll

[[weapons]]
tag = "example_bayonet_rifle"
based_on = "m1"
name = "Example Bayonet Rifle"
kind = "bayonet"
```

A heavy weapon can take a penalty (`melee_damage = -5`), and `melee_defense` makes its holder harder to hit: a shield, a pike. They add to what the game already gives (the class's `hth_damage` bonus, the commando's +10).

## Weapon behaviour: `QM.Weapons`

What the game decides by a weapon's class or tag (AT rifle shots, the Boys rifle's hits, the Sten Mk VI's quiet shots, the shotgun's spread, the IR StG 44's sight) can be set for any weapon tag from Lua, with the keys of a faction's [weapon behaviour](#weapon-behaviour-weapon_kinds):

```lua
-- A kind with the IR StG 44's night sight and the Sten Mk VI's quiet shots.
QM.Weapons.kind("night_raider", { night_sight = true, suppressed = true, reveal_chance = 2 })

-- The game's M1 Carbine and Sten get it.
QM.Weapons.set("m1Carbine", { kind = "night_raider" })
QM.Weapons.set("sten", { kind = "night_raider", tracer = "red" })

-- The PzB 39 smashes cover, and its misses burst with the Boys rifle's explosion.
QM.Weapons.set("pz39", { heavy_hits = true, vehicle_burst = "flakExplosion" })
```

| Function | Does |
|---|---|
| `QM.Weapons.kind(name, keys)` | Names a set of keys. `like = "<game weapon>"` starts it from that weapon's behaviour. Kind names are shared by all mods, so give yours a prefix of your own (`example_mod_heavy`). Returns the kind's keys. |
| `QM.Weapons.set(tag, keys)` | The behaviour of every weapon with that tag. `kind` and `like` work here too, with its own keys on top. Setting a tag again replaces what it had; when another mod set it before, the Health card's last run names both mods. Returns the keys it ended up with. |
| `QM.Weapons.get(tag)` | A copy of a tag's keys, or nil. |
| `QM.Weapons.clear(tag)` | The tag goes back to the game's behaviour. |
| `QM.Weapons.game(tag)` | A game weapon's own behaviour, every key set: what `like` copies. |
| `QM.Weapons.rounds(weapon)` | The ordnance rounds a weapon (a soldier's `weapon` table) has left this battle, with `fires_ammo`; nil without. |
| `QM.Weapons.roll(dice)` | A roll of a number or `{ min, max }`, as the keys roll them. |

Behaviour belongs to the tag, and the game's checks read it as they run, so a soldier who changes guns, or is loaded from a save, gets the behaviour of the gun in his hands. A key not on the list, or a value it doesn't take, is left out with a line in the log. `fires` names a `QM.Ordnance` id. Needs `weapon_kinds` in `qm_features`, which also has QuarterMaster add the hooks that read the behaviour.

Template: [`weapon-behaviour`](#starting-from-a-template).

---

# Loot and weapon pools

What the game draws at random: the weapons of reinforcements and of loot, the items a dead enemy drops, and what a supply crate holds. `[pools]` in `qm.toml` or a faction, and `QM.Pools` from Lua. A faction's new weapons can also join pools with their own [`pools`](#weapons-weapons) key.

**What they reach:**
- Eight of the game's weapon lists, one function each: `getRandomAlliedGun`, `getRandomAlliedSniper`, `getRandomGruntGun`, `getRandomParaGun`, `getRandomResistanceGun`, `getRandomSMG`, `getRandomGermGun` and `getRandomGermCrewGun`. They arm the soldiers and reinforcements the game equips at random, and loot.
- The three item lists: what a dead enemy drops (`lootTable`), the special ammunition a drop of ammo becomes (`ammoLoot`), and what a supply crate holds (`supplyLoot`).
- Each list: entries added or taken out, weighted, or replaced by a list of your own (`add`, `remove`, `weights`, `only`).

**What they don't reach:**
- A weapon the game's code names outright, such as a class's own weapon: a faction's [classes](#classes-classesslot-allied-side), or a faction's [`[spawn_swap]`](#swapping-a-weapon-everywhere-spawn_swap) to put another weapon in its place everywhere.
- What a supply drop of your own holds: its ordnance's `contents` ([fire support](#fire-support)).
- The game's other weapon lists: `getRandomRifle`, `getRandomLMG`, `getRandomCarbine`, `getRandomTier1` to `3` and `getRandomAll`. Advanced trench mode arms its soldiers from the first three and the last.

**Modes.** Every [game mode](#game-modes), wherever the game draws from one of the eight lists. Advanced trench mode's soldiers come from lists the pools don't reach, except `getRandomSMG`.

## Pools: `[pools]`

Loot and reinforcement weapons are drawn from these pools: `allied`, `allied_sniper`, `grunt`, `para`, `resistance`, `smg`, `axis`, `axis_crew` (which the game itself never draws from). Add and remove weapons by tag:

```toml
[pools.grunt]
add = ["stenMKVI"]
remove = ["springfield"]
```

An added weapon comes up as often as any other in the pool.

Three more pools hold items instead of weapons: `loot` (what a dead enemy drops), `ammo_loot` (the special ammo a `loot_ammo` drop becomes) and `supply` (what a supply crate holds). Their entries are the game's item names (`loot_medPack`, `loot_contactFrag`, `side_<gun tag>` for a gun). Every pool also takes `weights` and `only`:

```toml
[pools.loot]
remove = ["loot_contactFrag"]          # no more contact grenades from the dead
weights = { loot_medPack = 3 }         # med packs three times as often as one entry

[pools.supply]
only = ["loot_medPack", "loot_ration", "loot_ammo"]   # the whole list, in place of the game's
```

| Key | Meaning |
|---|---|
| `add` | Entries that join the pool. One listed twice comes up twice as often. |
| `remove` | The game's entries taken out. |
| `weights` | `entry = n`: the entry is in the pool `n` times, so it comes up `n` times as often as one listed once; `0` takes it out. |
| `only` | The whole pool, in place of the game's; `add` and `weights` still apply. A weapon pool with `only` or `weights` draws from its own list alone. |

Every mod's edits to a pool add up, in load order; a later `only` replaces an earlier one. Needs `item_pools` in `qm_features`.

Lua: [`QM.Pools`](#pools-qmpools). Template: [`faction-weapons`](#starting-from-a-template).

## Pools: `QM.Pools`

The random weapon and item pools of [`[pools]`](#pools-pools), from Lua:

```lua
QM.Pools.edit("loot", { remove = { "loot_contactFrag" }, weights = { loot_medPack = 3 } })
QM.Pools.edit("grunt", { add = { "example_smg" } })
local item = QM.Pools.draw("supply")      -- one entry, drawn as the game would
```

| Function | Does |
|---|---|
| `QM.Pools.edit(name, edit)` | Changes a pool with `add`, `remove`, `weights` and `only`, as in `[pools]`. Edits add up: a second call adds to the first, and `only` replaces an earlier `only`. Returns false for a name that is not a pool. |
| `QM.Pools.get(name)` | The pool now: its entries, each as often as it comes up. An item pool's list is the game's once the game has made it. |
| `QM.Pools.draw(name)` | One entry, drawn as the game would. |
| `QM.Pools.clear(name)` | Back to the game's. |

Weapon pools are the game's draw functions (`getRandomGruntGun` ...), wrapped the first time one is edited, so edit them once the game's files are loaded. Needs `item_pools` in `qm_features`.

---

# Ordnance

Grenades, rifle grenades and their explosions, new ones or stand-ins for the game's own: `[[ordnance]]` and `[[explosions]]` in `qm.toml`, and `QM.Ordnance` from Lua. The same entries, with another `kind`, are [fire support](#fire-support) and [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft).

**What it reaches:**
- Grenades a soldier throws, rifle grenades and launcher rounds of your own, with their own explosions (`kind = "thrown"`, `"rifle"`, `"launcher"`).
- The game's own, stood in for by yours (`replaces`): the frag and every other grenade the game throws (the frag a dead enemy drops, the molotov, the smokes, the flare and the rest), the rifle grenade, the mortar round, the artillery shell, the bomb, the strafing run and the supply drop.
- An explosion's blast: its radius, what it does to walls and vehicles, how far off it lands, and code of your own when it goes off (`frag`, `wall_pass`, `scatter`, `vehicle_damage`, `on_blast`).
- Either side (`sides`), and a [class skill](#skills-skills) or a [commander ability](#commander-abilities) that uses it.

**What it doesn't reach:**
- The game's other explosions: a tank's shell, a mine, a vehicle blowing up, and the shells of the Wespe, the howitzers and the heavy mortar. `replaces` takes only the names in its table.
- Bullets: [weapon behaviour](#weapon-behaviour).
- When a soldier throws: the game's AI decides; the ordnance decides what he throws.

**Modes.** What soldiers throw and fire on their own, and `replaces`, hold in every [game mode](#game-modes). Ordnance on a class skill, a commander ability or a battle condition comes only where those are: the Campaign.

## Ordnance: `[[ordnance]]` and `[[explosions]]`

Grenades and rifle grenades, mortars and artillery, air strikes and supply drops, each with its explosion and who throws, fires or calls it in:

```toml
[[explosions]]
id = "big_frag"
based_on = "frag"                       # the frag grenade's numbers, then these
frag_radius = 150
frag_damage = 75

[[ordnance]]
id = "example_grenade"
sprite = "grenades/example_grenade.png"
explosion = "big_frag"
range = 1000                            # the farthest a soldier throws it
cooldown = 120                          # seconds before the skill is ready again
skill = { class = "light", slot = 2 }   # the light infantry's second skill throws it
replaces = "frag"                       # and soldiers throw it for frags

[[ordnance]]
id = "example_rifle_grenade"
kind = "rifle"                          # fired from a rifle, as the game's rifle grenade
sprite = "grenades/example_rifle_grenade.png"
replaces = "rifle_grenade"              # soldiers fire it for rifle grenades
```

| Key | Meaning |
|---|---|
| `id` | The entry's name in this mod. Required, except on a faction's [reskin](#reskinning-the-games-grenades). |
| `kind` | `"thrown"` (the default): a hand grenade, as the frag. `"rifle"`: a [rifle grenade](#rifle-grenades), fired from a rifle that takes them. `"launcher"`: a [launcher's round](#launchers), fired by a class skill as the game's bazooka. `"mortar"`, `"artillery"`, `"airstrike"` and `"drop"`: see [Mortars, artillery and air support](#mortars-artillery-and-air-support). |
| `sprite` | The image it flies as; required for a thrown or rifle grenade and a launcher's round. A mortar round, a shell or a bomb shows only its blast, and a drop's sprite is its parachute (the game's unless set). |
| `explosion` | An `[[explosions]]` id of this mod, one of the game's explosions (below), or one of the game's grenade effects (these need `ordnance_effects`): `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `molotov` (fire) or `blendkorper`. Left out, the game's own for the kind: `frag`, `rifle_grenade`, `faust` (the bazooka's rocket, for a launcher), `mortar`, `artillery` or `bomb`. A drop has none. |
| `range` | The farthest it is thrown or fired: 1000, or no limit for what is called in. |
| `cooldown` | The seconds before its skill is ready again: 120; 180 for a rifle grenade or a mortar, 240 for an air strike, 300 for artillery, a drop or a launcher's round. |
| `tension` | The battle's tension after the blast: 40 for a thrown grenade; the others leave it unless set. |
| `spin` | A thrown grenade: how fast it turns in the air (the frag's is 0.1 to 1, at random). `0` keeps it pointing the way it was thrown, as a stick grenade flies. The bottom of its image (+Y) leads, as soldier and `top_` weapon images face, so draw the head at the bottom. |
| `speed` | A thrown or rifle grenade or a launcher's round: how fast it flies. The game's frag flies at 500, its contact grenade at 600. Needs `ordnance_speed`. |
| `pose` | A launcher's round: the frames its soldier is drawn with as he shoulders and fires it, in place of the bazooka's: [Its own pose](#launchers). |
| `impact` | A thrown grenade, `true`: it goes off where it lands or hits a wall, as an impact fuse, instead of bouncing until its fuse runs out. |
| `guided` | A thrown or rifle grenade or a launcher's round that steers itself onto the enemy: [Guided rounds](#guided-rounds-guided). |
| `shots`, `spread` | A mortar, artillery or an air strike: the rounds, shells or hits each time its skill fires it (6, 5 or 1), and how far each lands (150, 250 or 100). A drop: the items in its crate (3). |
| `delay`, `interval` | Artillery, an air strike or a drop: the seconds from the call to the first shell, hit or plane (5 to 15 at random; an air strike 5 to 25). Artillery or an air strike: the seconds between its shells (1 to 10 at random) or hits (a fifteenth). A mortar fire mission called in from off the map, by an [ability](#commander-abilities-abilities) or a [condition](#battle-conditions-conditions), is `kind = "artillery"` with a mortar's `explosion`, a short `delay` and `interval`. |
| `plane`, `contents` | `plane`: an air strike's or a drop's plane, an image file (the game's unless set). `contents`: the game's loot names a drop's crate holds, such as `"loot_medPack"` (the game's own mix unless set). |
| `skill` | `{ class = "<class>", slot = <n> }`: that class's skill `n` uses it. Slots 1 to 3 are the class's own skills, which keep their icon and text unless set. Slot 4 and up are new skills above them; unless set, a mortar, artillery, air strike or drop shows the game's matching icon, and anything else the blank skill button (`sprite_icon = true` puts the grenade's sprite on it). It takes `unlock`, `icon`, `backdrop` and `sprite_icon` as in [Skills](#skills-skills). A class skill is the player's, on the Allied side. |
| `name`, `description` | Its skill's mouse-over text. |
| `replaces`, `sides` | What of the game's it stands in for, and on which sides: [below](#standing-in-for-the-games-replaces). |
| `vehicle_damage` | What its explosion does to each vehicle: [Against vehicles](#against-vehicles). |

`[[explosions]]` start from one of the game's explosions (`based_on`: `frag`, `contact`, `at_grenade`, `rifle_grenade`, `mortar`, `faust`, `artillery`, `heavy_mortar`, `bomb` or `strafe`; `frag` when left out) and change any of its numbers: `at_radius` and `at_damage` (against vehicles), `blast_radius`, `blast_damage`, `frag_radius`, `frag_damage`, `demo_radius` (buildings), `morale_hit`, `stun_range`, `stun_time`, `size` and `crater` (0 for none).

An entry is named `<mod id>:<id>` in Lua; the mod's own abilities, conditions and ordnance name it by its id. An entry with an error is reported by the launcher's checks and `qm lint`, and the game then loads neither table. Needs `ordnance_tables` in `qm_features`. Lua makes the same ordnance with [`QM.Ordnance`](#ordnance-qmordnance).

Templates: [`ordnance-tables`](#starting-from-a-template), [`faction-grenades`](#starting-from-a-template).

### Rifle grenades

`kind = "rifle"` makes a rifle grenade. A soldier fires it from a rifle that takes rifle grenades (`rgCapable = 1`, see [Weapons](#weapons-weapons)), as the game's own: it flies straight to where it was aimed and goes off where it lands, or on the first wall, and each shot uses one of the soldier's rifle grenades.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Explosions.register({
  id = "example_mod:rifle_blast",
  based_on = "rifle_grenade",             -- the game's rifle grenade numbers, then these
  fragRadius = 140,
})

ExampleMod.rifleGrenade = QM.Ordnance.register({
  id = "example_mod:rifle_grenade",
  kind = "rifle",                         -- fired from a rifle, as the game's rifle grenade
  sprite = "example_mod_rifle_grenade",   -- assets/sprites/example_mod_rifle_grenade.png
  explosion = "example_mod:rifle_blast",
  skill = { class = "rifle", slot = 2 },  -- the riflemen's rifle grenade skill fires it
  replaces = "rifle_grenade", sides = "axis",   -- and Axis soldiers fire it instead of theirs
})

return ExampleMod
```

| | Thrown (the default) | `kind = "rifle"` |
|---|---|---|
| Flies as | the frag | the game's rifle grenade |
| `explosion` when left out | the frag's | the game's rifle grenade explosion |
| `cooldown` when left out | 120 | 180, as the game's rifle grenade skill |
| `tension` when left out | 40 | left as it is |
| Uses up | `uses` (`"frags"`) | one of the soldier's rifle grenades |
| `sound` | the throw (`"tossFrag"`) | when its skill is armed (`"rifleGrenadeEquip"`); the shot is the game's own |

With `replaces = "rifle_grenade"`, soldiers of the `sides` fire it wherever they would fire the game's rifle grenade: the AI's, and on the Allied side the rifle class's second skill. `skill` puts it on any class skill or a [fourth skill](#class-skills-qmskills); the soldier still needs a rifle that takes rifle grenades.

### Launchers

`kind = "launcher"` is a launcher's round: a bazooka's, a recoilless rifle's, a disposable rocket's. A class skill fires it as the game's engineer fires his bazooka: the soldier shoulders the launcher (his `bazooka` frame), and the click fires it with the game's sound, flash and back-blast (`bazookaFired`). The round flies flat with its own sprite, as a rifle grenade does, and needs no rifle grenades and no particular weapon in his hands. Without its own `scatter` it strays as the game's rocket does, more the farther it goes.

```toml
[[explosions]]
id = "heavy_rocket"
based_on = "faust"                      # the bazooka rocket's numbers, then these
at_damage = 400

[[ordnance]]
id = "example_bazooka_round"
kind = "launcher"                       # fired by a class skill as the game's bazooka
sprite = "grenades/example_bazooka_round.png"  # the bottom of the image (+Y) leads
explosion = "heavy_rocket"
range = 800
cooldown = 30
skill = { class = "engy", slot = 1 }    # the engineer's bazooka fires it
```

| | `kind = "launcher"` |
|---|---|
| Flies as | the game's rifle grenade, flat, with its sprite |
| `explosion` when left out | the bazooka's rocket (`faust`) |
| `cooldown` when left out | 300 |
| `range` when left out | 1000, as the bazooka |

**Its own pose.** The soldier shoulders the game's bazooka in his `bazooka` and `bazookaFired` frames unless the round has a `pose`, one word of letters and digits:

```toml
[[ordnance]]
id = "example_rocket"
kind = "launcher"
sprite = "grenades/example_rocket.png"
skill = { class = "engy", slot = 1 }
pose = "rocket"                         # drawn in rocket_bazooka and rocket_bazookaFired
```

Firing it, he is drawn in the frames `<pose>_bazooka` and `<pose>_bazookaFired` (`rocket_bazooka.png` and `rocket_bazookaFired.png` in a unit's `folder`, or keys of its `frames`), from his class look, his variant or his unit, whichever has them first; a soldier whose art has neither is drawn with the bazooka. A faction can instead draw the frames empty-handed and have the round's launcher drawn over them: [Held launchers](#held-launchers-launchers). The pose ends with the shot's frame, or as soon as he is drawn in any other. A faction gives the frames in [`[units.<unit>]`](#unit-art-unitsunit) and its variants; any mod can give them in [`QM.Art`](#unit-art-qmart). `pose` on another kind is left out with a warning.

A launcher's rounds can be counted: give its skill a `cost` in a [resource](#resources-resources) the class keeps (`[[skills]]` with `ordnance` and `cost = { rockets = 1 }`), and refill it from Lua or let it come back each battle. A weapon's [`fires`](#weapon-behaviour-weapon_kinds) can fire a launcher's round too.

### Standing in for the game's: `replaces`

`replaces` names what of the game's an entry stands in for: one name below, a list (`["frag", "loot_frag"]`), or a table of name and side (`{ frag = "allied", contact_frag = "both" }`). The soldiers then use it wherever they would use the game's own. A thrown grenade flies in place of the game's (the game still counts it and plays the throw), no farther than its `range`. `sides` (`"allied"`, `"axis"` or `"both"`) says whose, for a name or a list; without it, both sides.

| Name | The game's | Kinds that fit |
|---|---|---|
| `frag` | Each side's frag, thrown by the AI. | thrown |
| `loot_frag`, `contact_frag`, `at_grenade`, `molotov`, `blendkorper`, `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `flare`, `kitchen_sink` | Every other grenade the game throws: the AI's, and the player's from loot. | thrown (lobbed), or rifle (flies flat) |
| `rifle_grenade` | The rifle grenade, and on the Allied side the rifle class's second skill. | rifle |
| `mortar` | The mortar men's rounds, and on the Allied side the rifle class's third skill. | mortar |
| `artillery` | The side's barrages. | artillery |
| `bombing`, `strafing` | The side's bombing runs, and every hit of its strafing runs. | airstrike |
| `supply_drop` | The Allies' supply crates, which hold its `contents`. | drop |

One entry per name and side. A faction's own stand-in wins on the side it holds, whatever the load order; between two mods' `qm.toml`, the later one in the load order wins.

### Walls and scatter

A thrown grenade or a launcher's round that meets a bunker, a house or a pillbox bounces off it, unless it was thrown from inside; the game's rifle grenade goes off against it. A skill's throw lands up to 1/8 of its distance off the clicked spot; the AI's lands exactly on the mark. These keys change both, for a grenade of your own or a stand-in for one of the game's:

```toml
[[ordnance]]
id = "example_satchel"
sprite = "grenades/example_grenade.png"
explosion = "big_frag"
range = 300                             # a short, heavy throw
scatter = [0.2, 0.05]                   # lands within a fifth of the throw; a veteran's, a twentieth
wall_pass = 70                          # 70% go in through a door or window
wall_pass_range = [100, 300]            # all of that up to 100 away, none from 300
wall_immune = 0.2                       # and it clears a wall right in front of the thrower
replaces = "at_grenade"                 # soldiers throw it for AT grenades
```

| Key | Meaning |
|---|---|
| `wall_immune` | Seconds after the throw it flies through walls (the game's, thrown from inside a building: 0.3; a rifle grenade fired from inside: 0.4). Needs `ordnance_walls`. |
| `wall_pass` | Percent chance to go into a building through its wall instead of bouncing off. Once inside, the walls bounce it back in. Needs `ordnance_walls`. |
| `wall_pass_range` | `[near, far]` from the thrower: the full `wall_pass` up to `near`, falling to none at `far`. |
| `scatter` | How far off every throw of it lands, the AI's too, as a share of the throw's distance on each axis: `0.125` is the game's skill throw, `0` on the mark. `[a, b]` goes from `a` for a soldier with no experience to `b` for one with 100. A rifle grenade's scatter takes the place of the game's aim by experience. Needs `ordnance_scatter`. |

### Against vehicles

An explosion hurts a vehicle in two ways. Inside its `at_radius` it rolls up to its `at_damage`; the Tiger and the Churchill turn half of these hits aside unless hit from behind or from above by a [top-attack round](#guided-rounds-guided); the game's howitzer shells, AT mines and precision strikes always get through. Inside its `frag_radius` it rolls up to half its `frag_damage`. `vehicle_damage` multiplies both rolls, vehicle by vehicle, for an anti-tank round that cracks a tank or a fragmentation shell that only scratches it:

```toml
[[ordnance]]
id = "example_rifle_grenade"
kind = "rifle"                          # fired from a rifle, as the game's rifle grenade
sprite = "grenades/example_rifle_grenade.png"
replaces = "rifle_grenade"              # soldiers fire it for rifle grenades
vehicle_damage = { armor_1 = 2, tiger = 0.5, default = 1.5 }   # twice against soft-skinned vehicles, half against the Tiger
```

A key is a vehicle's tag (`sherman`, `tiger`, `puma` ...), a [vehicle variant](#variants-vehicle_variants)'s id, an armour level (`armor_1` soft-skinned, `armor_2` armoured) or `default` for every vehicle the others leave out. Where several match, a variant wins over its tag, and a tag over its armour level. A vehicle with no entry and no `default` takes the roll as it is, and `0` leaves it unhurt (the hit still shows). Each roll is rounded to a whole number.

`vehicle_damage` holds however the ordnance goes off: thrown, fired from a launcher (a weapon's [`fires`](#weapon-behaviour-weapon_kinds)), called in, or standing in for the game's with `replaces`. A drop has no explosion and takes none. Every explosion of an ordnance carries its id (`qmOrdnance`). Needs `ordnance_vehicle_damage`.

## Ordnance: `QM.Ordnance`

Ordnance is anything a soldier throws, fires or calls in. Register it from a module, and QuarterMaster gives it numbers the game uses for nothing else (so two mods never pick the same one) and adds the hooks in the game's code it needs. The simplest is a grenade: it flies as the frag does, with its own sprite.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Explosions.register({
  id = "example_mod:blast",
  based_on = "frag",                 -- the frag grenade's numbers, then these
  fragRadius = 150,
  fragDamage = 75,
})

ExampleMod.grenade = QM.Ordnance.register({
  id = "example_mod:grenade",
  sprite = "example_mod_grenade",    -- assets/sprites/example_mod_grenade.png
  explosion = "example_mod:blast",
  range = 1000,                      -- the farthest a soldier throws it
  cooldown = 120,                    -- seconds before the skill is ready again
  skill = { class = "light", slot = 2 },   -- the light infantry's second skill throws it
})

return ExampleMod
```

`QM.Ordnance.register` takes the keys of [`[[ordnance]]`](#ordnance-ordnance-and-explosions) (`kind`, `range`, `cooldown`, `tension`, `spin`, `speed`, `impact`, `shots`, `spread`, `delay`, `interval`, `skill`, `name`, `description`, `replaces`, `sides`, the [wall and scatter keys](#walls-and-scatter), [`vehicle_damage`](#against-vehicles), [`guided`](#guided-rounds-guided), a [drone](#drones-loiter)'s `loiter`, `radius`, `drops`, `health` and `shot_chance`, and an [aircraft](#aircraft-that-land-lands)'s `size`, `hover`, `land`, `soldiers`, `cargo`, `heal`, `wreck` and `overlays` ...), with these differences:

| Key | In Lua |
|---|---|
| `id` | Required. Start it with your mod id. |
| `sprite`, `icon`, `plane`, `wreck` | An image's name in the game, not a file (an aircraft's `overlays` take one as `image`): a new image in `assets/sprites/` is named after its file. Without that image a grenade flies as the game's, and the log says so. |
| `explosion` | An explosion you registered, or one of the game's by its tag (`"mineExplosion"` is the frag's). |
| `on_blast` | Instead of `explosion`: `function(x, y, particle)`, your own code where a thrown or rifle grenade lands. |
| `uses` | What a throw uses up on the soldier: `"frags"` unless set; `false` for nothing. |
| `sound`, `sounds` | The sound of the throw or the call, by the game's name; with `sounds = 3`, one of `sound1` to `sound3`. Each kind has its own (below). |
| `on_open` | A drop's: `function(x, y, soldier)` when its crate is opened ([Air strikes and supply drops](#air-strikes-and-supply-drops)). |
| `sides` | `"both"` unless set. |

`register` returns the entry: its `id`, `type` and `prompt` (the numbers the game uses). `QM.Ordnance.giveSkill(class, slot, ordnance)` and `QM.Ordnance.replace(name, side, ordnance)` do what `skill` and `replaces` do, at any later time, for instance from a faction's hooks. `replace` returns false, with a line in the log, for a name the game doesn't have or a kind that doesn't fit. `QM.Ordnance.REPLACES` has the names as its keys. The keys and calls from QuarterMaster 2.2.0 (`replaces_frag = "axis"` ..., `swapFrag`, `swapRifle`, `swapMortar`, `swapArtillery`, `swapBombing`, `swapStrafing`, `swapDrop`) still work.

`QM.Explosions.register` takes an `id`, `based_on` (a preset), and any numbers to change: `atRadius`, `atDamage` (against vehicles), `blastRadius`, `blastDamage`, `fragRadius`, `fragDamage`, `demoRadius` (buildings), `moraleHit`, `stunRange`, `stunTime`, `size`, `crater` (its size, 0 for none), and `sound` (with `sounds = 3`, one of `sound1` to `sound3`). The presets are the game's explosions, as for a faction, or a game tag such as `"mineExplosion"`. A registered explosion goes off wherever the game's own do: `createExplosion("example_mod:blast", x, y)` works from any of your code, and sends the [event](#game-events-qmevents) `explosion`.

Needs `ordnance` in `qm_features`, which also has QuarterMaster add the hooks. Some keys need a feature of their own as well: `ordnance_replaces` for `replaces`, `ordnance_walls` for `wall_pass` (its own hook in the game's wall check), `guided_ordnance` for `guided` (its own hook where the game turns a flying grenade), `loiter_ordnance` for a drone (the same hook flies it), and `aircraft_ordnance` for an aircraft (its own hook where the game draws its planes).

The steering a guided round uses is there for your own code too: `QM.Ordnance.seek(x, y, radius, targets, side)` returns the nearest of the enemy's soldiers or vehicles (`targets` as in `guided`) within `radius` of a spot, for a soldier of `side`, or nil. `QM.Ordnance.home(particle, x, y, turn_rate, dt)`, called each frame (`dt`), turns a flying grenade towards a spot by at most `turn_rate` degrees a second. `QM.Ordnance.drones()` lists the drones in the air, and `QM.Ordnance.down(particle)` brings one down (a diver goes off where it falls). For aircraft, `QM.Air.call(ordnance or id, x, y, side)` sends one to a spot (`side` `"allied"` unless given) and returns it, `QM.Air.list()` lists those in the air (each a table with `x`, `y`, `side`, `state` and `g`, its ordnance), and `QM.Air.down(aircraft)` brings one down.

Template: [`custom-grenade`](#starting-from-a-template).

---

# Fire support

Mortars, artillery, air strikes and supply drops: [ordnance](#ordnance) with a `kind`, fired or called in on a spot, from `qm.toml` or from Lua.

**What it reaches:**
- Mortar rounds fired by a soldier's mortar, artillery barrages, air strikes and supply drops: how many shots, how far they spread, their delay and sound, and the plane that brings them (`shots`, `spread`, `delay`, `plane`).
- The game's own barrages, bombing, strafing and drops, stood in for by yours (`replaces`). An artillery stand-in also changes the shells an Allied half-track's second turret fires, which the game sends the same way.
- A class skill, a commander ability or a battle condition that calls one in.

**What it doesn't reach:**
- Classic's radio menu and its prices in tactical points: they are the game's own menu. `replaces` changes what a call the game makes there fires.
- Drones, guided rounds and aircraft that land: [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft).

**Modes.** `replaces` holds in every [game mode](#game-modes). A call-in on a class skill, a commander ability or a battle condition comes only in the Campaign.

## Mortars, artillery and air support

These need no image: only the blast shows. Here the riflemen fire heavy mortar rounds with their mortar (their third skill), the barrages land as heavier shells, the radio operators call in a bomber run as their fourth skill, strafing hits are lighter, and supply crates hold med packs, rations and ammunition:

```toml
[[explosions]]
id = "heavy_shell"
based_on = "artillery"                  # the game's artillery shell, then these
frag_radius = 150

[[explosions]]
id = "light_strafe"
based_on = "strafe"                     # a strafing hit, then these
frag_damage = 35

[[ordnance]]
id = "heavy_mortar"
kind = "mortar"                         # mortar rounds, as the game's
explosion = "heavy_mortar"              # the game's heavy mortar
replaces = "mortar"                     # the riflemen's mortar fires it

[[ordnance]]
id = "heavy_barrage"
kind = "artillery"                      # a barrage, as the game's
explosion = "heavy_shell"
replaces = "artillery"                  # barrages land as heavy shells

[[ordnance]]
id = "bombers"
kind = "airstrike"                      # a plane's run, as the game's
explosion = "bomb"                      # the game's bomb
shots = 2                               # bombs when the radio operators call it
skill = { class = "comms", slot = 4 }
replaces = "bombing"                    # and bombing runs drop it

[[ordnance]]
id = "fighters"
kind = "airstrike"
explosion = "light_strafe"
replaces = "strafing"                   # every hit of the strafing runs

[[ordnance]]
id = "supplies"
kind = "drop"                           # a supply crate by parachute
contents = ["loot_medPack", "loot_ration", "loot_ammo"]
replaces = "supply_drop"                # supply crates hold these
```

What each kind does, and its defaults, are under [Mortars and artillery](#mortars-and-artillery) and [Air strikes and supply drops](#air-strikes-and-supply-drops) below.

Templates: [`ordnance-tables`](#starting-from-a-template), [`faction-fire-support`](#starting-from-a-template).

## Mortars and artillery

Two kinds go off without flying across the screen, as the game's own do: only the explosion shows, so they need no sprite.

- `kind = "mortar"`: a soldier sets up a mortar and fires `shots` rounds at the spot clicked, each landing up to `spread` from it, as the game's mortar (the rifle class's third skill). As in the game, it can't be set up indoors, under a camouflage net or under a tree.
- `kind = "artillery"`: a barrage on the spot clicked, as the game's radio call: `shots` shells, each a far shot, its whistle and its blast, each landing up to `spread` from the last.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Explosions.register({
  id = "example_mod:heavy_shell",
  based_on = "artillery",                 -- the game's artillery shell, then these
  fragRadius = 150,
})

-- A mortar: the riflemen fire it with their third skill (the game's mortar), and the Axis
-- mortar men fire it too.
ExampleMod.mortar = QM.Ordnance.register({
  id = "example_mod:heavy_mortar",
  kind = "mortar",
  explosion = "hvyExplosion",             -- the game's heavy mortar
  shots = 4,                              -- rounds each time the skill fires it
  skill = { class = "rifle", slot = 3 },
  replaces = "mortar", sides = "axis",
})

-- A barrage the officers call in where you click, as their fourth skill.
ExampleMod.barrage = QM.Ordnance.register({
  id = "example_mod:barrage",
  kind = "artillery",
  name = "Heavy barrage",
  description = "eight heavy shells where you click",
  icon = "example_mod_barrage",           -- assets/sprites/example_mod_barrage.png
  explosion = "example_mod:heavy_shell",
  shots = 8,
  skill = { class = "officer", slot = 4 },
})

return ExampleMod
```

| | `kind = "mortar"` | `kind = "artillery"` |
|---|---|---|
| `explosion` when left out | the game's mortar (`"mortarExplosion"`) | the game's artillery shell (`"artyExplosion"`) |
| `shots` | rounds each time a skill fires it (6) | shells in a barrage (5) |
| `spread` | how far a round lands from the spot (150) | how far each shell lands from the last (250) |
| `cooldown` when left out | 180, as the game's mortar skill | 300, as the game's radio call |
| `delay`, `interval` | | seconds before the first shell (5 to 15), and between shells (1 to 10) |
| `sound` | when the mortar is set up (`"deployMortar"`) | the radio call (`"barrage"`, with `sounds = 5`) |
| `replaces` | `"mortar"`: that side's mortar men fire it, and on the Allied side the rifle class's third skill | `"artillery"`: that side's barrages land with its explosion |

`range` limits how far from the soldier the spot can be (no limit unless set). A stand-in keeps the game's own rounds, shells and timing and changes only what goes off; `shots`, `spread`, `delay` and `interval` apply to its skill alone. `QM.Ordnance.callIn(ordnance, x, y)` calls a barrage on a spot of the map from any of your code; `QM.Ordnance.callIn(ordnance, x, y, nil, "axis")` calls it as the enemy's.

Template: [`fire-support`](#starting-from-a-template).

## Air strikes and supply drops

Two more kinds are called in on the spot clicked, as the game's radio operators call them:

- `kind = "airstrike"`: a plane flies over and its `shots` hit the spot, each up to `spread` from it, `interval` seconds apart; one bomb, as the game's bomber, unless set.
- `kind = "drop"`: a cargo plane flies over and a supply crate comes down by parachute. Opened, it holds `shots` items from `contents` (the game's loot names), or the game's own mix.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Explosions.register({
  id = "example_mod:big_bomb",
  based_on = "bomb",                      -- the game's bomber's bomb, then these
  blastRadius = 150,
})

-- A bomber run the radio operators call in where you click, as their fourth skill.
ExampleMod.bombers = QM.Ordnance.register({
  id = "example_mod:bombers",
  kind = "airstrike",
  name = "Bomber run",
  description = "three heavy bombs where you click",
  explosion = "example_mod:big_bomb",
  shots = 3,                              -- bombs
  spread = 150,                           -- how far each lands from the spot
  interval = 0.5,                         -- seconds between them
  skill = { class = "comms", slot = 4 },
})

-- A supply drop the medics call in, as their fourth skill.
ExampleMod.medicalDrop = QM.Ordnance.register({
  id = "example_mod:medical_drop",
  kind = "drop",
  name = "Medical drop",
  description = "a crate of med packs and rations where you click",
  contents = { "loot_medPack", "loot_ration" },
  shots = 4,                              -- items in the crate
  skill = { class = "medic", slot = 4 },
})

return ExampleMod
```

| | `kind = "airstrike"` | `kind = "drop"` |
|---|---|---|
| What comes | `explosion` (the game's bomb, `"bombExplosion"`, unless set) | a supply crate |
| `shots` | hits (1) | items in the crate (3) |
| `spread`, `interval` | how far each hit lands from the spot (100), and seconds between hits (a fifteenth) | |
| `contents`, `on_open` | | the game's loot names the crate holds, such as `"loot_medPack"`, `"loot_ration"`, `"loot_ammo"` (one of the game's special ammo kinds) or `"side_<gun>"`; and `function(x, y, soldier)` when it is opened |
| `delay` | seconds before the plane comes (5 to 25) | seconds before the cargo plane comes (5 to 15) |
| `plane` | the plane that flies over (the game's fighter unless set) | the cargo plane (the game's unless set) |
| `sprite` | | the parachute (the game's unless set) |
| `cooldown` when left out | 240, as the game's bomber call | 300 |
| `sound` | the radio call (`"airStrike"`, with `sounds = 5`) | when the call is accepted (`"callAccepted"`) |
| `replaces` | `"bombing"`: that side's bombing runs (the Allies' bomber, the Axis Stukas) drop its explosion; `"strafing"`: every hit of that side's strafing runs is its explosion | `"supply_drop"`: the Allies' supply crates hold its `contents` (as many items as the game's crate) and run its `on_open` |

A strafing run is some 50 hits, so give a stand-in for `strafing` a light explosion, such as one based on `strafe`; `replaces = ["bombing", "strafing"]` takes both runs. A stand-in keeps the game's planes and timing. `QM.Ordnance.callIn(ordnance, x, y)` calls an air strike or a drop from any of your code, and with `"axis"` as its fifth argument as the enemy's (the Stuka, or the Ju 52).

Template: [`fire-support`](#starting-from-a-template).

---

# Guided rounds, drones and aircraft

Three more kinds of [ordnance](#ordnance): grenades that steer themselves onto the enemy, drones that circle a spot before they strike, and aircraft that come down where they are sent.

**What they reach:**
- A round that steers itself: how fast it turns, what it looks for, and whether it hits from above (`turn_rate`, `seek`, `targets`, `top_attack`).
- A drone that circles a spot, then strikes or drops what it carries (`loiter`, `radius`, `drops`), and can be shot down (`health`, `shot_chance`).
- An aircraft that lands where it is sent, with soldiers, crates and healing, and can be shot down on the way (`lands`, `soldiers`, `contents`, `heal`).

**What they don't reach:**
- The game's own planes (its strafing runs and bombers): they are the game's, and `replaces` on [fire support](#fire-support) changes what they drop.
- A drone or aircraft the player flies: they go where they are sent.

**Modes.** As [ordnance](#ordnance): every [game mode](#game-modes) for what soldiers fire on their own, the Campaign for class skills, abilities and battle conditions.

## Guided rounds: `guided`

A thrown or rifle grenade or a launcher's round with `guided` steers itself: it picks the nearest enemy soldier or vehicle within `seek` of where it was aimed, turns towards it as it flies, follows it if it moves, and goes off where it meets it. What it goes for depends on what fired it: from a launcher (a faction weapon's [`fires`](#launchers-and-pick-ups)), what the soldier shot at; from a vehicle's gun ([`fires`](#fires-ordnance-from-a-vehicles-gun)), what the gun shot at; from a skill or in place of one of the game's grenades, what is near the spot:

```toml
[[ordnance]]
id = "example_guided_rocket"
kind = "rifle"                          # flies flat
sprite = "weapons/example_missile.png"
explosion = "faust"
range = 1500
speed = 350
guided = { turn_rate = 90, seek = 300, targets = "vehicles", top_attack = true }
vehicle_damage = { default = 2 }

[[weapons]]
tag = "example_guided_launcher"
based_on = "m1"
name = "Example Guided Launcher"
stats = { ammo = 1, maxAmmo = 1, range = 1500 }
fires = "example_guided_rocket"         # each shot is the missile
```

| Key | Meaning |
|---|---|
| `turn_rate` | The most it turns, in degrees a second: 120 unless set. A slow round turns tighter at the same rate; a fast one with a low rate can circle a target until its fuse runs out (twice its flight to the mark, and a second). |
| `seek` | How far from where it was aimed it looks for a target: 250 unless set. With none in reach it flies to the spot, and if its target dies on the way it looks again from there. |
| `targets` | `"vehicles"` (unless set), `"soldiers"` or `"both"`: the enemy's, never its own side's. |
| `top_attack` | `true`: it climbs, then dives onto its target, so a vehicle's [glancing blows](#numbers-glancing-blows-and-swaps) never turn it aside, from the front or behind. |

`guided = true` takes all four at their defaults. A guided round always goes off where it meets its target or a wall, as `impact` does. Needs `guided_ordnance` in `qm_features`.

An [ability](#commander-abilities-abilities) or a [battle condition](#battle-conditions-conditions) can fire a guided round where it would call in artillery. The round comes in from its side's half of the map (the left for the Allies, the right for the Axis), from up to 720 pixels to that side of the spot and above it, and goes for what is near the spot. With `shots` it fires that many, one above the other. A round fired from off the map is made this way:

```toml
[abilities.example_overwatch]
name = "Overwatch"
text = "A missile on the enemy nearest the spot you click."
ordnance = "example_guided_rocket"
```

Template: [`faction-weapon-kinds`](#starting-from-a-template).

## Drones: `loiter`

`kind = "loiter"` is a drone. It is called in where an ability, a battle condition or a class skill calls in artillery, and flies in from its side's half of the map (the left for the Allies, the right for the Axis). Over the spot it circles, drawn bigger while it is up. Then it either dives onto the nearest target, getting smaller as it comes down, or drops grenades on the spot and flies home:

```toml
[[ordnance]]
id = "example_loiter"
kind = "loiter"
sprite = "drones/example_loiter.png"    # seen from above, its nose up
explosion = "rifle_grenade"
speed = 200
loiter = 15                             # seconds round the spot, then it dives
guided = { seek = 400, targets = "vehicles" }   # what it dives on

[[ordnance]]
id = "example_drop"
sprite = "drones/example_drop.png"
impact = true                           # goes off where it lands

[[ordnance]]
id = "example_dropper"
kind = "loiter"
sprite = "drones/example_dropper.png"
radius = 80
drops = { id = "example_drop", count = 3, every = 4 }
health = 2

[abilities.example_circling_drone]
name = "Circling drone"
text = "A drone circles the spot you click, then dives on the nearest vehicle."
ordnance = "example_loiter"
```

| Key | Meaning |
|---|---|
| `loiter` | Seconds it circles the spot before it dives: 20 unless set. |
| `radius` | How far from the spot it circles, 20 to 1000: 150 unless set. |
| `speed` | How fast it flies: 150 unless set. |
| `guided` | How it dives. [`guided`](#guided-rounds-guided)'s `seek` and `targets` pick what it goes for near the spot (the nearest enemy vehicle within 250 unless set), and `turn_rate` how quickly it follows one that moves. With nothing in reach it dives on the spot. It always comes down on top, so a vehicle's [glancing blows](#numbers-glancing-blows-and-swaps) never turn it aside. |
| `drops` | `{ id, count, every }`: instead of diving, it drops `count` (1) of that thrown or rifle grenade on the spot below it, `every` (2) seconds apart, then flies home. The grenade goes off as its own entry says (where it lands, with `impact = true`). |
| `health` | The hits that bring it down: 1 unless set. |
| `shot_chance` | Each second, the chance in 100 that each enemy soldier within his weapon's range hits it: 2 unless set, and 0 is never. Shot down, it falls where it is: a diver goes off there, a dropper only crashes. |
| `shots` | How many come, one behind the other: 1 unless set. |

A drone is called in as an air strike is: a battle condition that blocks air strikes for a side blocks its drones too, and a new class skill shows the air strike's icon. From Lua, `QM.Ordnance.drones()` lists the drones in the air (their particles), `QM.Ordnance.down(particle)` brings one down, and the event [`ordnance_downed`](#game-events-qmevents) tells when one is. Needs `loiter_ordnance` in `qm_features`.

Template: [`drones`](#starting-from-a-template).

## Aircraft that land: `lands`

`kind = "lands"` is an aircraft, a helicopter or anything else that comes down where it is sent. It is called in where an ability, a battle condition or a class skill calls in artillery, and flies in from its side's half of the map (the left for the Allies, the right for the Axis). Over the spot it comes down, hovers there (or sets down, with `land = true`), delivers what it carries, then climbs and flies back out the way it came. It is drawn from above as its `sprite`, its nose at the bottom of the file as a vehicle's is, bigger while it is high, over its shadow:

```toml
[[ordnance]]
id = "example_medical_flight"
kind = "lands"
sprite = "aircraft/example_medical_flight.png"   # seen from above, its nose at the bottom
size = [70, 110]                          # drawn at this size on the ground
overlays = [{ file = "aircraft/example_rotor.png", size = [120, 120], offset = [0, 14], spin = 900 }]
hover = 6                                 # seconds over the spot
heal = { amount = "full", radius = 250 }
soldiers = [{ class = "medic" }]
wreck = "aircraft/example_wreck.png"      # left where it crashes

[[ordnance]]
id = "example_air_landing"
kind = "lands"
sprite = "aircraft/example_transport.png"
size = [80, 150]
overlays = [
  { file = "aircraft/example_rotor.png", size = [130, 130], offset = [0, -50], spin = 700 },
  { file = "aircraft/example_rotor.png", size = [130, 130], offset = [0, 50], spin = -700 },
]
land = true                               # sets down instead of hovering
hover = 4
soldiers = [{ unit = "para", class = "rifle", count = 4 }, { unit = "para", class = "gunner", count = 2 }]
health = 10                               # hits to bring it down
wreck = "aircraft/example_wreck.png"

[abilities.example_medical_flight]
name = "Medical flight"
text = "An aircraft comes down over the spot you click, heals the soldiers around it and leaves a medic."
ordnance = "example_medical_flight"
```

| Key | Meaning |
|---|---|
| `sprite` | Required: the aircraft seen from above, its nose at the bottom of the image, as a [vehicle's](#vehicles-vehicles) image lies. The same picture can be a parked one on the map. |
| `size` | `[width, height]` it is drawn at on the ground, in game pixels: its image's own size unless set. Up high it is drawn bigger. |
| `overlays` | Images drawn on it that turn and grow with it, such as rotors: `{ file, size, offset, pivot, spin }`, the keys a [vehicle's overlays](#overlays-images-on-a-vehicle) take, with `offset` from the middle of the aircraft's image as it lies in its file. `spin` turns one by itself, in degrees a second (a negative one turns the other way). |
| `speed` | How fast it flies in and out: 150 unless set. |
| `hover` | Seconds over the spot before it leaves, 0 to 600: 8 unless set. |
| `land` | `true`: it sets down on the spot and stands there for its `hover` seconds, where it can't be shot at. |
| `soldiers` | `[{ unit, class, count }]`: soldiers of the side that called it in, led by the AI, as [`reinforce`](#reveal-heal-reinforcements-and-uses) sends them. `unit` is one of that side's (`base` unless set), `class` gives the class and its weapon, `count` 1 to 20 (1); 40 in all at most. |
| `contents`, `cargo`, `shots` | Supply crates: `cargo` (1 to 10) of the game's supply crates, each holding `shots` (3) items picked from `contents`, as a [drop's](#mortars-artillery-and-air-support) crate holds them. With `contents` and no `cargo`, one crate; with `cargo` and no `contents`, the game's own mix. |
| `heal` | `{ amount, radius }`: the player's soldiers within `radius` (150) of the spot healed to full, or by `amount` health points (`"full"` unless set), as an [ability's `heal`](#reveal-heal-reinforcements-and-uses). An Axis aircraft heals no one. |
| `health` | The hits that bring it down: 6 unless set. |
| `shot_chance` | Each second, the chance in 100 that each enemy soldier within his weapon's range hits it while it is in the air: 2 unless set, and 0 is never. The other side's anti-aircraft guns (the Allies' Bofors; the Axis Flak 30, Flak 38 and Flakpanzer) have five times as much, from 900 away. |
| `explosion` | What goes off where it crashes: `bomb` unless set. |
| `wreck` | An image file laid on the map where it crashes. |

It delivers once, as it comes down over the spot: shot down before that, it crashes, goes off as its `explosion`, leaves its `wreck`, and what it carried is lost. `shots` on an aircraft is each crate's items, not how many aircraft come. An aircraft is called in as an air strike is: a battle condition that blocks air strikes for a side blocks its aircraft too, and a new class skill shows the supply drop's icon. The events [`ordnance_delivered`](#game-events-qmevents) and `ordnance_downed` tell when one delivers and when one is shot down. From Lua, `QM.Air.call(id, x, y, side)` sends one, `QM.Air.list()` lists those in the air and `QM.Air.down(aircraft)` brings one down. Aircraft are not kept in a save: one in the air when the game is saved is gone when it is loaded. Needs `aircraft_ordnance` in `qm_features`.

Template: [`aircraft`](#starting-from-a-template).

---

<!-- group: Vehicles -->

# Vehicle numbers

How the game's vehicles fight, what the game sends in their place and who rides in them: `[vehicles]` in `qm.toml` or a faction, and `QM.Vehicles` from Lua. Turrets of their own, images drawn on them and ordnance from their guns are on [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), and their wrecks and debris on [Vehicle wrecks and debris](#vehicle-wrecks-and-debris). A faction reskins its side's vehicles and gives them variants: [Faction vehicles and weapons](#faction-vehicles-and-weapons).

**What they reach**, for one vehicle by its tag, or every vehicle (`all`), or one side's (`allied`, `axis`):
- Its numbers: health, armour, speed, turning, sight, its crew's skill and morale, and its guns' damage, reload, bursts, rockets and smoke (`stats = { health = 400 }`, or `scale = { speed = 0.9 }` for a share).
- How often hits glance off, from the front and from behind (`deflect`, `deflect_behind`).
- What the game sends in its place (`swap = "opel"`), its call signs, and who rides in it and gets out (`dismounts`).
- One spawned now from Lua, with all of the above (`QM.Vehicles.spawn`).

**What they don't reach:**
- New kinds of vehicle: a faction reskins its side's and gives them [variants](#variants-vehicle_variants), each drawn and set apart, on the game's vehicles.
- Where a vehicle drives and what it shoots at: the game's AI. [`QM.AI`](#the-ai-hook-qmai) hooks a vehicle's update.
- When the game sends vehicles: [`[[waves]]`](#the-enemys-waves-waves) adds vehicles to the enemy's waves.
- Buffs: a vehicle wears none, and only gives an [aura](#auras-unit-and-rank-buffs).

**Modes.** Every [game mode](#game-modes). In advanced trench mode, Axis riders that `dismounts` puts in make for the nearest trench.

## Vehicle numbers: `[vehicles]`

How a vehicle fights, and what the game sends in its place. `[vehicles.<tag>]` sets one vehicle of either side, by its tag:

```toml
[vehicles.sherman]
stats = { health = 220, reload_time = 8, smoke = [1, 3] }   # [min, max] is rolled as it spawns
scale = { speed = 1.2 }                 # 20% faster than the game's
deflect = 30                            # 30% of direct anti-tank hits glance off
deflect_behind = 0                      # but none from behind
call_signs = ["Old Faithful", "Lucky Seven"]   # names it spawns with

[vehicles.jeep]
swap = { weasel = 2, none = 1 }         # wherever the game sends a jeep: a Weasel, or nothing

[vehicles.deuce]
stats = { small_arms_kill = 2, crew_hit = 40 }   # rifle fire wrecks 2 in 100, hits the crew 40 in 100
```

`[vehicles.all]`, `[vehicles.allied]` and `[vehicles.axis]` set every vehicle, or a side's. A vehicle's own entry wins over its side's, and its side's over `all`; scales multiply together.

```toml
[vehicles.all]
scale = { health = 1.1 }                # every vehicle 10% tougher

[vehicles.axis]
deflect = 10

[vehicles.horseCart]
swap = "opel"                           # every horse cart becomes an Opel truck
```

| Key | Meaning |
|---|---|
| `stats` | The vehicle's numbers as it spawns, from the table below: a number, or `[min, max]` rolled each time (a whole number between whole numbers). `health` sets `max_health` too, unless that is set. |
| `scale` | Multipliers on the game's numbers (or on `stats`): `{ health = 1.5 }` is half as tough again. A whole number stays whole. |
| `deflect` | Percent of direct anti-tank hits from the front and sides that glance off ("glancing blow"). The game gives the Tiger and Churchill 50, every other vehicle 0. Howitzer shells, AT mines and precision strikes always go in. |
| `deflect_behind` | The same for hits from behind: a hit is from behind when the soldier who fired faces the way the vehicle does, as the game decides it. A hit with no one who fired, such as a barrage's, counts as from the front. 0 unless set. |
| `swap` | What the game sends in place of this vehicle, wherever it sends one (reinforcements, battle conditions, the Feldgendarmerie): another vehicle's tag, `"none"`, or weights, `{ kubel = 2, none = 1 }`. A vehicle of the other side fights for its own side. `bofor`, `m2hb`, `r35`, `armoredCannon` and `brestCannon` are placed at a spot when they spawn, so they only swap among themselves. |
| `call_signs` | Names the vehicle spawns with, one at random. |
| `wreck` | An image file in the mod: the [wreck](#a-vehicles-own-wreck) the vehicle leaves. One vehicle's tag only. |
| `overlays` | [Images drawn on the vehicle](#overlays-images-on-a-vehicle) over the game's own: hatches, a machine gun that turns to its target, a rotor. |
| `fires`, `muzzle` | An ordnance the main gun's shots [leave as](#fires-ordnance-from-a-vehicles-gun), guided or not, and where it leaves the gun. |
| `turrets` | [Turrets](#turrets-on-a-vehicle) on its body, on its turret or on each other, that travel with what they sit on and turn and fire on their own. |
| `dismounts` | [Soldiers who ride in it](#soldiers-who-ride-in-it-dismounts) and get out at the front. |

| Number | What it is |
|---|---|
| `health` | Hit points; max_health follows unless set. |
| `max_health` | Hit points when repaired to full. |
| `armor` | 1: soft-skinned (rifle fire can kill the crew); 2: armoured (only anti-tank weapons hurt it). |
| `speed` | Top speed. |
| `pivot_speed` | How fast the hull turns. |
| `turret_speed` | How fast the turret turns. |
| `turret_fov` | How wide the turret looks for targets, in degrees. |
| `vehicle_fov` | How wide the hull looks for targets, in degrees. |
| `detect_range` | How far it sees. |
| `skill` | The crew's aim. |
| `morale` | The crew's morale. |
| `max_morale` | The crew's highest morale. |
| `reload_time` | Least seconds between main gun shots; the game adds up to as much again at random. |
| `at_dam` | Main gun damage against vehicles (game: 75; 125 Sherman and Churchill; 150 Tiger and Panther; 175 M10, M5 and Pak 88). |
| `cannon_ammo` | Main gun rounds. |
| `coax_damage` | Machine-gun damage. |
| `coax_max_burst` | Rounds in a machine-gun burst. |
| `coax_max_burst_timer` | Seconds between machine-gun rounds. |
| `coax_current_ammo` | Machine-gun rounds loaded. |
| `coax_max_ammo` | Machine-gun rounds carried. |
| `second_turret_damage` | Second gun damage, on vehicles that have one. |
| `second_turret_max_burst` | Rounds in a second-gun burst. |
| `rockets` | Rockets loaded, on rocket launchers. |
| `max_rockets` | Rockets in a full load. |
| `rockets_rof` | Seconds between rockets. |
| `operational_timer` | Seconds it stays before it leaves (999: it stays). |
| `no_fire_timer` | How many of its decisions (one to two seconds apart) pass after it arrives before it may fire. |
| `max_passengers` | Soldiers it carries. |
| `smoke` | Smoke grenades it can pop. |
| `extinguisher` | Fire extinguishers. |
| `small_arms_kill` | Chance in 100 that a rifle or machine-gun hit destroys it outright (game: 25 for the Goliath, 0 for the rest; 100: every hit). |
| `crew_hit` | Chance in 100 that a rifle or machine-gun hit on a soft-skinned vehicle (armor 1) hits its crew, plus the shooter's soft-skin bonus (game: 25; 100: every hit). |

The game's vehicles and guns, by tag:

| Side | Vehicles and guns |
|---|---|
| Allied | `sherman`, `stuart`, `churchill`, `m10`, `m20`, `m5`, `greyHound`, `jeep`, `deuce`, `weasel`, `weaselBoxed`, `halfTrack`, `ambulance`, `howitzer`, `landMattress`, `bofor`, `m2hb`, `clownCar` |
| Axis | `panzer4`, `panther`, `tiger`, `stug`, `flakPanzer`, `wespe`, `puma`, `sdkfz`, `sdkfz2`, `sdkfz2Boxed`, `sdkfz222`, `opel`, `kubel`, `benz`, `bike`, `horseCart`, `goliath`, `r35`, `nebel`, `flak30`, `flak38`, `germHowitzer`, `pak36`, `pak38`, `pak88`, `zb60`, `armoredCannon`, `brestCannon` |

For anything else, a Lua handler for the `vehicle_spawned` [event](#game-events-qmevents) gets every vehicle once these are set. Needs `vehicles` in `qm_features`.

Lua: [`QM.Vehicles`](#vehicles-qmvehicles). Template: [`events`](#starting-from-a-template).

### Soldiers who ride in it: `dismounts`

Trucks in the game carry soldiers who get out at the front: an Axis truck or half-track drops riflemen one at a time as it meets the player's soldiers, and the deuce and the Free French car the player calls in drop the AI's riflemen. `dismounts` gives any vehicle riders of a unit of its side:

```toml
[vehicles.halfTrack]
dismounts = { unit = "grunt", count = [4, 6] }   # four to six grunts ride in every half-track

[vehicles.opel]
dismounts = { unit = "ss" }                      # the Opel's riflemen get out as SS
```

| Key | Meaning |
|---|---|
| `unit` | Their unit. On an Allied vehicle: `base`, `grunt`, `para` or `french`, the soldiers the game makes for its AI. On an Axis one: any Axis [unit](#unit-art-unitsunit), made as the enemy's [waves](#the-enemys-waves-waves) make it. For `[vehicles.all]`, `base` fits both sides; another unit fits its own side, and the other side's vehicles keep the game's riders. |
| `count` | How many ride in it as it comes: a number, or `[min, max]` drawn each time. Unset, as many as the game puts in it, which is none in a vehicle the game sends empty: a tank given only a `unit` carries no one. The deuce and the Free French car the player calls in are filled after they come, and keep the game's count. |

The riders get out as the game's do: one at a time while the crew has an enemy soldier in sight, beside the vehicle, and in Trench Warfare an Axis rider makes for the nearest trench. A soldier of the player's riding in it keeps his seat. A vehicle that stops for infantry instead never drops them: the Axis Panzer IV, StuG and Tiger, and its Sd.Kfz. 222, flak tank and Kubelwagen while their gun is manned. A faction's [vehicles](#numbers-glancing-blows-and-swaps) and [variants](#variants-vehicle_variants) take `dismounts` too. Needs `vehicles` in `qm_features`.

## Vehicles: `QM.Vehicles`

The [vehicle keys](#vehicle-numbers-vehicles) of `qm.toml` and of a faction, from Lua:

```lua
QM.Vehicles.set("tiger", { stats = { health = { 400, 500 } }, deflect = 60 })
QM.Vehicles.set("axis", { scale = { speed = 0.9 } })     -- every Axis vehicle
QM.Vehicles.swap("bike", { kubel = 1, none = 1 })

QM.Events.on("battle_start", function()
  local tank = QM.Vehicles.spawn("sherman", 400, 300)    -- one now, the game's way
  if tank then tank.callSign = "Cobra King" end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Vehicles.set(tag, keys)` | Sets `stats`, `scale`, `deflect`, `deflect_behind`, `swap` and `call_signs` for a vehicle, or for `"all"`, `"allied"` or `"axis"`. Keys already set stay unless given again. `wreck`, one vehicle's only: an image, or an image's name, as its [own wreck](#a-vehicles-own-wreck) (needs `vehicle_wrecks` in `qm_features`). `debris`, one vehicle's only: a list of images or images' names, its [own debris](#debris). `dismounts`: `{ unit = "grunt", count = { 4, 6 } }`, its [riders](#soldiers-who-ride-in-it-dismounts). `overlays`, `fires` and `muzzle`, and `turrets`: see [their Lua](#turrets-overlays-and-guns-qmvehicles). |
| `QM.Vehicles.swap(tag, to)` | What the game sends in place of a vehicle: a tag, `"none"`, `{ tag = weight }`, or `nil` to stop. |
| `QM.Vehicles.spawn(tag, x, y)` | Spawns one now with the game's own function and every mod's settings, at `x`, `y` if given. Returns the vehicle. |
| `QM.Vehicles.settle(vehicle)` | Moves a vehicle off any building and any other vehicle, and on a [map type](#map-types-map_types) onto a road along the map near it, nearest first and back the way it came. Every vehicle the game brings in is settled; returns whether it moved. |
| `QM.Vehicles.get(tag)`, `QM.Vehicles.deflect(vehicle)` | What is set for a tag; a vehicle's glancing-blow percents from the front and from behind. |
| `QM.Vehicles.variant(tag, id, keys)` | A [variant](#variants-vehicle_variants): `weight`, `name`, `images` (part to an image or an image's name: `{ Body = "my_body", _husk = "my_husk" }`), `debris` (a list), `stats`, `scale`, `deflect`, `deflect_behind`, `call_signs`, `overlays`, `fires`, `muzzle`, `turrets`, `dismounts`. Needs `vehicle_variants` in `qm_features`. |
| `QM.Vehicles.base(tag, weight)`, `QM.Vehicles.label(vehicle)` | How often the vehicle comes as itself among its variants (0 unless set); a vehicle's variant name. |
| `QM.Vehicles.roll(value)` | A number, or `{ min, max }` rolled. `QM.Vehicles.STATS` holds the numbers and their game fields, `QM.Vehicles.SPAWN` each vehicle's spawn function. |

Every new vehicle is also sent as the `vehicle_spawned` [event](#game-events-qmevents). Needs `vehicles` in `qm_features`.

---

# Vehicle turrets, overlays and guns

What QuarterMaster adds to the game's vehicles: turrets that sit on a vehicle, on its turret or on each other and turn and fire on their own, images drawn on a vehicle, and ordnance from its main gun. Each goes in `[vehicles]` in `qm.toml` (by tag, or `all`, `allied`, `axis`, as [Vehicle numbers](#vehicle-numbers-vehicles)), on a faction's [`[[vehicles]]`](#vehicles-vehicles) and [variants](#variants-vehicle_variants), or through [`QM.Vehicles`](#turrets-overlays-and-guns-qmvehicles).

**What they reach:**
- Turrets of your own on a vehicle, on its turret or on another of yours, each turning and firing on its own: a machine gun or [ordnance](#ordnance), its arc, range and targets (`turrets`).
- Images drawn on a vehicle, still or turning with its body, its turret or what it aims at (`overlays`).
- Ordnance the vehicle's own main gun fires, in place of its shell or as well (`fires`).

**What they don't reach:**
- The vehicle's own body and turret images: [Replacing art and sound](#replacing-art-and-sound-assets), or a faction's [vehicle art](#faction-vehicles-and-weapons).

**Modes.** Every [game mode](#game-modes).

## Turrets on a vehicle

`turrets` puts turrets of the mod's on a vehicle. Each sits on something and travels with it: the vehicle's body, the game's own turret, or another of its turrets, as many deep as you like. One on the game's turret turns as that turret turns; one on that one turns with both, and can turn further on its own. Any number can sit on the same thing: a machine gun in the hull beside the game's turret, two guns on one turret, a second barrel beside the cannon.

```toml
[vehicles.sherman]
turrets = [
  # On the game's turret: it travels and turns with it, and turns further on its own.
  { id = "cupola", parent = "turret", file = "vehicles/sherman/cupola.png", offset = [15, -20], aims = "target", arc = [-120, 120], range = 700 },
  # On the cupola: it points where the cupola points and fires at the cupola's target.
  { id = "cupola_mg", parent = "cupola", file = "vehicles/sherman/cupola_mg.png", pivot = [0, -10], gun = { damage = 150, burst = [4, 8], sound = "fifty", muzzle = [0, 24] } },
  # In the cupola: the commander, seen only while the vehicle's gunner is in.
  { id = "commander", parent = "cupola", file = "vehicles/sherman/commander.png", when = "manned" },
  # In the hull, no picture: it turns a little either side of straight ahead.
  { id = "bow_mg", offset = [20, 58], aims = "target", arc = [-25, 25], targets = "soldiers", gun = { ammo = 600 } },
]

# Beside the Puma's cannon: a second barrel that points where the cannon points.
[vehicles.puma]
turrets = [
  { id = "launcher", parent = "turret", file = "vehicles/puma/launcher.png", offset = [22, 10], pivot = [0, -10], range = 1500, gun = { fires = "example_rocket", muzzle = [0, 24], reload = 8, ammo = 6 } },
]
```

The cupola rides on the Sherman's turret and turns to its own targets up to 120 degrees either side of the turret's front; its machine gun rides on the cupola, and the commander stands in it while the tank's gunner is in. The bow gun is a gun with no picture. The Puma's launcher is paired with the cannon: it points where the cannon points and fires the mod's rocket when the cannon's target, or another in front of it, is in its sights.

| Key | Meaning |
|---|---|
| `id` | Its name among the vehicle's turrets: letters, digits, `_` and `-`, not `body` or `turret`. A turret on it names it as its `parent`. |
| `parent` | What it sits on: `body` (the default), `turret` (the game's turret, or the second gun on a vehicle that has one; the body on a [vehicle with no turret](#vehicles-vehicles)), or another turret's `id`. The order of the list does not matter. |
| `file` | An image file in the mod. Without one the turret is a mount with no picture: a gun in the hull, or a place for other turrets to sit. |
| `size` | `[width, height]` in game pixels (the file's own size). |
| `offset` | `[x, y]` game pixels from its parent's pivot, right and down as the parent's image lies in its file: where its own pivot sits. The pivot of the body and of the game's turret is the middle of the vehicle. `[0, 0]` unless set. |
| `pivot` | `[x, y]` game pixels from the middle of its image: the point it turns about, which sits at `offset`. |
| `facing` | Degrees from its parent's front it rests at, clockwise: `180` for a gun that faces back. 0 unless set. |
| `aims` | `parent` (the default): it points where its parent points. `target`: it turns by itself to its own target, and back to where it rests with none. |
| `arc` | `aims = "target"`: `[from, to]`, the degrees either side of where it rests that it may turn within, clockwise: `[-25, 25]` for a bow gun. All the way round unless set. |
| `turn_rate` | `aims = "target"`: degrees a second it turns (120). |
| `range` | How near an enemy it takes as a target, in game pixels. Its parent turret's unless set; 600 for one on the body or the game's turret. |
| `targets` | What it takes as a target: `any`, `soldiers` or `vehicles`. Its parent turret's unless set; `any` for one on the body or the game's turret. |
| `layer` | Where it is drawn, as an [overlay](#overlays-images-on-a-vehicle): `above_body`, `above_turret` or `top`. Its parent's unless set, so one on the body is drawn over the body and one on the game's turret over that turret. A turret is drawn after the one it sits on. |
| `when` | When its image shows: `always` (the default), `manned` while the vehicle's gunner is in, or `unmanned` while he is out; a crewman in a hatch, or the hatch's closed lid. Its gun fires only while the gunner is in either way. |
| `gun` | A gun on it, with the keys below. |

As on the game's images, the front of a turret's image is its bottom edge. A turret that aims, or has a gun, takes as its target the first of these it can take: one a mod's Lua gave it ([`QM.Vehicles.aim`](#turrets-overlays-and-guns-qmvehicles)), the target its parent turret turned to (for one that points with its parent), one [`QM.AI`](#the-ai-hook-qmai) ordered the vehicle to fire at, the target of the vehicle's own machine gun, else the nearest enemy. It can take an enemy within `range`, of the kind in `targets` and inside its `arc`; a turret that points with its parent takes only an enemy inside its gun's `cone`.

| `gun` key | Meaning |
|---|---|
| `fires` | An `[[ordnance]]` id of the mod (a `thrown`, `rifle` or `launcher` one), or another mod's as `"<mod id>:<id>"`: each shot leaves the muzzle as that round, as a vehicle's [`fires`](#fires-ordnance-from-a-vehicles-gun) does. Without it the gun is a machine gun. |
| `damage` | A machine gun's hit on a soldier, in percent of the game's machine-gun hit (100). |
| `burst` | `[min, max]` rounds in a burst (`[3, 6]`; with `fires`, `[1, 1]`). |
| `interval` | Seconds between the rounds of a burst (0.12). |
| `reload` | Seconds between bursts (1.5; with `fires`, 4). |
| `ammo` | Rounds it has for the battle. No limit unless set. |
| `muzzle` | `[x, y]` game pixels from the turret's pivot, as `offset`: where the rounds leave. `[0, 0]` unless set. |
| `cone` | How many degrees off its target it may point and still fire (10). |
| `sound` | The sound of each round: a game sound's name, such as `fifty` or `mg34Sound`, or a sound the mod adds in [`assets/`](#replacing-art-and-sound-assets), by its name. The game's machine-gun sounds unless set. |

A gun fires while its vehicle is whole, its gunner is in, and the game lets the vehicle fire (not in its first seconds on the field: `no_fire_timer`). Each machine-gun round is the game's own: heard as loud as the game's for where it is, a flash at the muzzle and a spent case, the vehicle marked on the map, and the game's roll to hit with the vehicle's `skill`, likelier up close. A hit on a soldier lands after its flight as the game's machine-gun hit, cover and all, with `damage` applied; a hit on a vehicle is the game's small-arms hit. Each round or shot is also sent as the [event](#game-events-qmevents) `turret_fired(vehicle, turret_id, target)`.

`turrets` goes on `[vehicles.all]`, `allied` and `axis` too; the most specific entry that sets it gives a vehicle all of its own (a [variant's](#variants-vehicle_variants) over its vehicle's), and `turrets = []` takes them away. Turrets are drawn where the game draws the vehicle, so the enemy's only once it is spotted, and they fire either way. Where each points and the rounds it has left are not kept in a save; a save opened without the mod has the vehicle without them. `qm lint` reports a parent that is not there, two turrets that sit on each other, and an id used twice. Needs `vehicle_turrets` in `qm_features`, with `vehicles` (and the ordnance's own features for a gun that `fires`). The [`vehicle-turrets`](#starting-from-a-template) template has the Sherman's and the Puma's.

## Overlays: images on a vehicle

`overlays` draws images of the mod's on a vehicle, over the game's own: an open hatch, a machine gun that turns to its target by itself, a muzzle flash, a rotor. Each overlay is a table:

```toml
[vehicles.sherman]
overlays = [
  { file = "vehicles/sherman/hatch.png", follows = "turret", offset = [-14, -16], layer = "above_turret" },
  { file = "vehicles/sherman/mg.png", follows = "target", offset = [-28, -40], pivot = [0, -8], range = 500 },
  { file = "vehicles/sherman/mg_flash.png", follows = "target", offset = [-28, -40], pivot = [0, -36], range = 500, when = "firing", gun = "coax" },
  { file = "vehicles/sherman/dust.png", when = "moving", offset = [0, -110], size = [90, 40] },
]
```

| Key | Meaning |
|---|---|
| `file` | An image file in the mod. |
| `size` | `[width, height]` in game pixels (the file's own size). |
| `offset` | `[x, y]` game pixels from the middle of the vehicle's image, right and down as the image lies in its file: where the overlay sits. It turns with what the overlay follows (`target`: with the body). |
| `pivot` | `[x, y]` game pixels from the middle of the overlay: the point it turns about, which sits at `offset` (its middle). |
| `follows` | What it turns with: `body` (the default), `turret` (the turret, or the second gun where the vehicle has one), or `target`: it turns by itself towards a target [`QM.AI`](#the-ai-hook-qmai) ordered within `range`, else what the vehicle shoots at, else the nearest enemy soldier or vehicle within `range`, and back to the front with none. |
| `range` | `target`: how near an enemy it turns to, in game pixels (600). |
| `turn_rate` | `target`: degrees a second it turns (180). |
| `spin` | Degrees a second it turns on its own, clockwise (a rotor; negative the other way). |
| `layer` | Where it is drawn: `above_body` (over the body, under the crew and turret; the default), `above_turret` (over the turret, under the gunner), or `top` (over every vehicle). |
| `when` | When it shows: `always` (the default), `moving`, `stopped`, `firing`, `manned` (while the vehicle's gunner is in, as the game draws its gunner) or `unmanned` (while he is out). |
| `gun` | `firing`: which gun's shots: `any` (the default), `main` (the main gun) or `coax` (the machine gun). |
| `flash` | `firing`: the seconds it shows after each shot (0.15). |

The game draws a vehicle's images facing down the screen before it turns them, so the front of an overlay's image is its bottom edge, as on the game's turret images. Overlays go on `[vehicles.all]`, `allied` and `axis` too; the most specific entry that sets `overlays` gives a vehicle all of its own (a vehicle's over its side's, a [variant's](#variants-vehicle_variants) over its vehicle's), and `overlays = []` takes them away. They are drawn where the game draws the vehicle, so the enemy's only once they are spotted. A save opened without the mod draws the vehicle without them.

Each main-gun shot, hit or miss, is also sent as the [event](#game-events-qmevents) `vehicle_fired(vehicle, target)`. Needs `vehicle_overlays` in `qm_features`, with `vehicles`; a mod that only listens for `vehicle_fired` lists `vehicle_shots`. The [`vehicle-overlays`](#starting-from-a-template) template has a working set.

## Fires: ordnance from a vehicle's gun

`fires` makes a vehicle's main gun fire an ordnance in place of the game's shell: a guided missile, a rocket, a grenade from a launcher. Each shot leaves the muzzle as that round, at what the gun shot at. Whether it hits is up to the round, its `scatter` and its [guidance](#guided-rounds-guided), not the game's roll; a guided one goes for the gun's target. Its explosion hurts what it lands on as the ordnance's does, and its [`vehicle_damage`](#against-vehicles) applies. The game's placed guns, such as the M5 and the Pak 38, are vehicles too:

```toml
[[ordnance]]
id = "example_guided_rocket"
kind = "rifle"
sprite = "ordnance/example_guided_rocket.png"
guided = { turn_rate = 90, seek = 300, targets = "vehicles", top_attack = true }

[vehicles.m5]
fires = "example_guided_rocket"
muzzle = [0, 30]                        # 30 in front of the middle of the gun
```

| Key | Meaning |
|---|---|
| `fires` | An `[[ordnance]]` id of the mod, a `thrown`, `rifle` or `launcher` one, or another mod's as `"<mod id>:<id>"`. `""` is the game's gun again, where a less specific entry sets one. |
| `muzzle` | `[x, y]` game pixels from the middle of the vehicle's image, right and down as the image lies in its file (its front is the bottom edge): where the round leaves the gun. It turns with the turret (with the body on a vehicle without one). `[0, 0]` unless set. |

`fires` goes on `[vehicles.all]`, `allied` and `axis` too, and the most specific entry that sets it wins (a [variant's](#variants-vehicle_variants) over its vehicle's). Only the main gun fires it; the machine guns are the game's. Each shot is still sent as the `vehicle_fired` [event](#game-events-qmevents). An id that is not registered when the gun fires leaves the shot to the game. Needs `vehicle_shots` in `qm_features`, with `vehicles` and the ordnance's own features (`ordnance_tables`, `guided_ordnance` for a guided round). The [`vehicle-guns`](#starting-from-a-template) template has a guided missile and a rocket.

## Turrets, overlays and guns: `QM.Vehicles`

The keys above, from Lua: `QM.Vehicles.set` (and `QM.Vehicles.variant` for a variant) takes `turrets`, `overlays`, `fires` and `muzzle`. A turret or an overlay takes `image` (an image, or an image's name) in place of `file`, and a gun's `fires` is the ordnance's full id.

```lua
QM.Vehicles.set("sherman", { turrets = {
  { id = "cupola", parent = "turret", image = "example_cupola", aims = "target", arc = { -120, 120 } },
  { id = "cupola_mg", parent = "cupola", image = "example_cupola_mg", gun = { burst = { 4, 8 } } },
} })

QM.Events.on("turret_fired", function(vehicle, turret_id, target)
  if turret_id == "cupola_mg" then print("[Example Mod] the cupola gun fired") end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Vehicles.turrets(vehicle)` | A vehicle's turrets as they are now, parents first: `{ id, parent, x, y, angle, target, ammo }` each, `angle` in radians as the game turns its images. |
| `QM.Vehicles.aim(vehicle, turret_id, target)` | Gives a turret a target, a soldier's or vehicle's table, which it keeps while it can take it; `nil` lets it choose again. True when the vehicle has that turret. |
| `QM.Vehicles.overlays(vehicle)` | The overlays a vehicle is drawn with, as the most specific setting gives them. |
| `QM.Vehicles.fires(vehicle)` | What its main gun fires, as the most specific setting gives it: `{ id, mod, muzzle }`, or `nil` for the game's gun. |

Needs `vehicle_turrets`, `vehicle_overlays` or `vehicle_shots` in `qm_features` for what it uses, with `vehicles`.

---

# Vehicle wrecks and debris

What a vehicle leaves when it is destroyed: its wreck, and the pieces it throws. `wreck` in `[vehicles]`, a faction vehicle's `husk` and `debris`, and `QM.Vehicles.set` from Lua. The Mod Engine draws first versions from a vehicle's body image: [Make wreck](#making-a-wreck) and [Make debris](#making-debris).

**What they reach:** the wreck a destroyed vehicle leaves (`wreck`, a faction's `husk`), and the pieces it throws (`debris`), for one vehicle or a faction's.

**What they don't reach:** the explosion as it is destroyed, which is the game's own.

**Modes.** Every [game mode](#game-modes).

## A vehicle's own wreck

When a vehicle is destroyed the game leaves its wreck, an image named `<tag>_husk`. A few vehicles leave another vehicle's: the `m20` the `greyHound_husk`, the `churchill` the `sherman_husk`, and the `howitzer`, `germHowitzer` and `landMattress` the `m5_husk`. The `goliath` leaves none, only debris. Replacing `sprites/m20_husk.png` therefore changes nothing in a battle.

`wreck` gives a vehicle a wreck of its own, which is put in place of the game's wherever it is left:

```toml
[vehicles.m20]
wreck = "vehicles/m20/wreck.png"        # an image file in the mod
```

The image is shown in the box of the game's wreck for that vehicle (its own `<tag>_husk` where the game has one), like any image that stands in for one of the game's. A save keeps the wreck; with the mod gone, the game's is drawn. Needs `vehicle_wrecks` in `qm_features`, with `vehicles`.

A faction's [`husk`](#vehicles-vehicles) is its vehicle's wreck in the same way, and a [variant's](#variants-vehicle_variants) `husk` is that variant's, also for these vehicles.

Template: [`events`](#starting-from-a-template).

## Debris

A wreck also throws pieces, the images `<tag>_debris1` onward, and many vehicles throw other vehicles' pieces as well or instead: the `landMattress` the `m5`'s, the `germHowitzer` the `howitzer`'s, the `m20` the `greyHound`'s and `kubel`'s, the `nebel`, `flak38` and `m2hb` the `pak38`'s, and many an `opel` piece or two. A faction's [`debris`](#vehicles-vehicles) makes all of them its vehicle's own: its images stand in for the other vehicles' pieces in turn, each sized like the first piece it replaces. From Lua, `debris` in `QM.Vehicles.set` is a list of images or images' names for one vehicle, and an empty list gives the game's pieces back:

```lua
QM.Vehicles.set("m20", { debris = { "my_bit1", "my_bit2" } })
```

Lua: [`QM.Vehicles`](#vehicles-qmvehicles).

---

<!-- group: Battles and the Campaign -->

# Campaign maps and waves

The map each Campaign battle is fought on, and the enemy soldiers and vehicles sent at the squad: `[campaign]` and `[[waves]]` in `qm.toml`, and `QM.Waves` from Lua. Both can be kept to part of the Campaign with [`where`](#where-in-the-campaign-where).

**What they reach:**
- Which builder makes each Campaign battle's map, by step and sector and by weight, with snow and images of its own, or a [map type](#map-types) (`[campaign]`).
- Enemy soldiers and vehicles added to Classic's waves by wave number, or to Campaign battles by step and sector, or put in place of the game's own (`[[waves]]`, `mode = "replace"`), with a chance per wave or battle.
- Soldiers and vehicles spawned now from Lua (`QM.Waves.spawn`).

**What they don't reach:**
- Classic's battle map: [map types](#map-types) (`[map] types`).
- The special events' maps: each event builds its own.
- The time between Classic's waves: a pattern patch ([Change a number in a game line](#change-a-number-in-a-game-line)).
- The player's own reinforcements: [commander abilities](#commander-abilities) (`reinforce`) and `QM.Abilities.reinforce`.

Where a mode has no waves, `QM.Waves.spawn` still sends soldiers and vehicles from Lua, in any battle.

**Modes.** `[campaign]` and `[[waves]]` entries with `where`: the Campaign. Entries with `wave`: Classic, its start modes, rush and the special events. Entries with neither: every Classic wave and every Campaign battle. An entry with both comes by `wave` in Classic and by `where` in the Campaign. Advanced trench mode sends no waves ([Game modes](#game-modes)).

## Campaign maps: `[campaign]`

Each Campaign battle is fought on a map that one of the game's 15 map builders makes, picked by the step: the beach for the first battle, the swamp of the Aure Valley until step 4, and so on. `[campaign]` picks the builder for any steps or sectors, says whether it snows, and shows the mod's images while a map holds:

```toml
[campaign]
snow = false                            # no map snows

[[campaign.maps]]
where = { steps = [1, 1] }              # the first battle...
builder = "ruined"                      # ...in a ruined town, with no landing

[[campaign.maps]]
where = { sectors = [9, 10, 11] }
builder = "town"
weight = 2                              # twice as often as...

[[campaign.maps]]
where = { sectors = [9, 10, 11] }
builder = "ruined"                      # ...a ruined town there

[[campaign.maps]]
where = { sectors = { ardenne = "always" } }
builder = "town"                        # every battle of the Ardennes

[[campaign.maps]]
where = { sectors = ["hurtgen_forest"] }
sprites = { bg1 = "art/sand1.png", bg2 = "art/sand2.png" }   # the ground there, whatever the map
```

| Key | Meaning |
|---|---|
| `snow` | In `[campaign]`: `false`, no map snows; `true`, every map does; unset, the game's chance (some Hürtgen Forest maps, half the Ardennes'). |
| `maps` | The entries, each with the keys below. |

| Entry key | Meaning |
|---|---|
| `where` | Where in the Campaign it holds: a [`where` block](#where-in-the-campaign-where). Without one, every step. |
| `builder` | The game's builder that makes the map (table below), or a [map type](#map-types-map_types)'s key (another mod's as `<mod id>:<key>`). |
| `weight` | How often its builder is taken against the others that hold at the same step; 1 unless set. A sector's weight in `where` takes its place there, and `"always"` takes it over the others. |
| `snow` | `true` or `false`: whether its map snows. |
| `sprites` | Game image: an image file shown in its place while the map holds, sized and placed as a [condition's `sprites`](#battle-conditions-conditions). The ground patches are `bg1` to `bg6`. |

**Which entry.** An Allied faction's entries come first, then each mod's `qm.toml` in load order. Of the entries with a builder that hold at a step, one that is `"always"` there is taken (the last, if several, and the check warns), else one is drawn by weight. An entry without a builder adds its snow and images to whatever map the step gets. Snow comes from the taken entry; if it doesn't set snow, from the last entry with no builder that does; then from `[campaign]`; then the game's chance. With Shuffle Maps on, the game picks every map after the first as before; snow and images still hold.

**The first battle.** When the first battle uses another builder, it starts as any other: no landing, the squad at the start line, the Germans and replacements where they come in elsewhere, no Hardcore D-Day. A faction's [`[intro]`](#the-opening-intro) date and unit open it on black, fading into the field after a few seconds; the landing's difficulty and map cycle choices are in Options. The map is chosen as the battle is set up, before either side's soldiers come in, so they come in as that map's. A new profile's first field, which the game builds as it starts and before any mod loads, is built again by the entry's builder as its battle starts. The beach at a later step has no landing either. The rest of a battle goes by its step as before: the sector's name, what the Germans carry, which conditions can be drawn. A Roer map (the river across the middle) has its river, bridges and wading wherever its builder is taken, and no other map has them.

**Images.** A map's images stay until the next map is built, and a loaded save shows its map's. A battle condition's image on the same game image is shown over the map's. Outside a Campaign nothing changes. Needs `campaign_maps` in `qm_features`, and `campaign_where` for the `where` blocks.

| Builder | The game's maps |
|---|---|
| `beach` | Omaha Beach (1) |
| `swamp` | Aure Valley (2) |
| `hedgerow` | Hedgerows (3) |
| `town` | St-Lo (4), Elbe River (18) |
| `ruined` | Vire (5), München-Gladbach (16) |
| `mortain` | Operation Lüttich (6), Siegfried Line (9) |
| `rural_brest` | Outskirts of Brest (7) |
| `new_brest` | Brest Fortress (8) |
| `aachen` | Aachen (10) |
| `forest` | Hürtgen Forest (11) |
| `rhine` | Rhine (12) |
| `ardenne` | Ardenne (13) |
| `roer` | Roer (14) |
| `cologne` | Cologne Plain (15) |
| `heart_of_germany` | Heart of Germany (17) |

**How the game makes a Campaign map.** As a battle starts, the game builds its map with the sector's builder, then adds the anti-tank guns it rolls for: Pak 38s, Pak 88s and ZB-60s, and Pak 36s from step 6. Every step of a sector builds the same way: the builders read the step only to tell the first battle (the landing) from the others, and to know the Roer's steps. Two sectors with one builder build the same way too. Before it builds, the battle's [conditions](#battle-conditions-conditions) may lengthen the map or make it night. The enemy's soldiers, guns and vehicles, the mines and the crates not found yet stay hidden until they are spotted. The Mod Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) builds any sector this way, with your mod's entries.

Lua: `QM.Campaign.builder()` gives the builder of the battle now (`nil` when the game chose), `QM.Campaign.beach()` whether it starts with the landing, and the `map_built` [event](#game-events-qmevents) comes as a Campaign map is built.

Template: [`campaign-maps`](#starting-from-a-template).

## The enemy's waves: `[[waves]]`

The game sends the enemy by its own mix: in Classic a wave every minute or so, more soldiers and some vehicles the later it gets; in a Campaign battle 30 soldiers spread over the map as it starts (45 in an assault), topped up when it is fought again. `[[waves]]` adds soldiers of any of the enemy's units and its vehicles to that, by wave number in Classic and by [`where`](#where-in-the-campaign-where) in the Campaign, or puts them in place of the game's own:

```toml
[[waves]]
wave = [10, 30]                         # Classic waves 10 to 30...
units = [{ unit = "ss", count = [2, 4] }, { unit = "fj", count = 2, class = "gunner" }]

[[waves]]
wave = [40, 999]
vehicles = [{ tag = "tiger" }]          # a Tiger from wave 40...
chance = 25                             # ...in one wave in four

[[waves]]
where = { sectors = ["hurtgen_forest"] }
mode = "replace"                        # the battle's enemy is only this
units = [
  { unit = "jager", count = [16, 20] },
  { unit = "base", count = 8, class = "sniper" },
  { unit = "officer", count = 1 },
]

[[waves]]
units = [{ unit = "volks", count = [1, 3], weapon = "mp40" }]   # in every wave and battle
```

| Key | Meaning |
|---|---|
| `wave` | Classic: the wave it comes in (1 is the first), or `[from, to]`. |
| `where` | The Campaign: the battles it comes in, a [`where` block](#where-in-the-campaign-where). With `wave` and no `where`, an entry is Classic's only; with `where` and no `wave`, the Campaign's only; with neither, it comes in every wave and battle of both. |
| `units` | Soldiers: each with `unit` (table below), `count` (a number, or `[min, max]` drawn each time; 1 unless set), `class` (`gunner` with the game's machine gun or `sniper` with its scoped rifle) and `weapon` (a weapon's tag, in place of the one the game gives). |
| `vehicles` | Vehicles: each with `tag` (one of the enemy's vehicles, as in [`[vehicles]`](#vehicle-numbers-vehicles)) and `count`. They come as the game's own do, from the far end of the map. |
| `mode` | `add` (unless set): with the game's own. `replace`: the game's soldiers are left out when the entry has `units`, and its vehicles when it has `vehicles`. |
| `chance` | The chance in 100 that it comes, each wave or battle it may: 100 unless set. |

| Unit | The game's |
|---|---|
| `base` | Wehrmacht soldier |
| `officer` | German Officer, with a rank |
| `volks` | Volkssturm |
| `ss` | SS soldier |
| `fj` | Fallschirmjäger |
| `feld` | Feldgendarmerie |
| `luft` | Luftwaffe soldier |
| `jager` | Jäger |
| `vg` | Volksgrenadier |
| `crew` | A vehicle's crew, on foot |
| `frie` | Brandenburg soldier |

Each is made as the game makes its own: a plain soldier (with the skill, health and gear the step or wave gives), then made one of the unit by the game's own function, so an SS soldier has the SS's health, morale and guns. A faction's art for the unit is its own.

**Classic.** Every wave the game sends counts, in Classic and its modes (Trench Warfare has no waves); the table's soldiers come where the game sends the wave's. All entries that hold at a wave come, each by its `chance`.

**The Campaign.** The entries that hold come as a battle starts. When the battle is fought again (after a retreat), each entry that came is topped up to its count, as the game tops up its own; a loaded save knows which came. A battle's tanks come with its conditions, and `replace` does not remove them. Outside these, the enemy the game sends for its conditions (Brandenburgers, a Luftwaffe squad) comes as before.

**Factions.** An Axis faction can have `[[waves]]` too, and so can a file with both sides (at its top level or in the German side's block); its entries come before the mods'. Needs `wave_tables` in `qm_features`: QuarterMaster adds the two hooks that leave the game's own out only for a mod that lists it.

Lua: [`QM.Waves`](#the-enemys-waves-qmwaves) makes one of the enemy's soldiers of any unit, or an entry's soldiers and vehicles, at any time.

Template: [`waves`](#starting-from-a-template).

## The enemy's waves: `QM.Waves`

The enemy's soldiers of any unit, made as the game makes its own, and [`[[waves]]`](#the-enemys-waves-waves) entries sent at any time:

```lua
QM.Events.on("objective_failed", function(id)
  if id == "example_mod:hold_the_corner" then
    -- A counterattack on the corner: six SS and an officer, with a half-track.
    QM.Waves.spawn({ units = { { unit = "ss", count = 6 }, { unit = "officer" } },
      vehicles = { { tag = "sdkfz" } } }, 6000, 400)
  end
end, "example_mod")

QM.Events.on("wave_start", function(wave)
  if wave % 10 == 0 then
    local d = QM.Waves.soldier("fj", 9000, 360, "sniper")
    d.name = "Oberjager Kurz"
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Waves.soldier(unit, x, y[, class[, weapon]])` | One of the enemy's soldiers of a unit (the units of `[[waves]]`), at x, y, with a class (`gunner`, `sniper`) and a weapon if given. Returns the soldier, or `nil`. |
| `QM.Waves.spawn(entry[, x, y])` | An entry's `units` and `vehicles` (counts drawn as in `[[waves]]`): around x, y when given, else where the game sends the enemy (a Classic wave's place, or over a Campaign battle's map). Returns the soldiers and the vehicles. |
| `QM.Waves.matching([wave])` | The entries of every mod and faction that hold at a Classic wave, or with none at the Campaign battle now. |
| `QM.Waves.list()` | Every entry. |
| `QM.Waves.UNITS` | Each unit and the tag the game gives its soldiers. |

A soldier an entry made carries `qmWave`, the entry's id and the unit's place in it. Needs `wave_tables` in `qm_features`.

---

# Battle conditions

The conditions each Campaign battle draws and shows in its briefing: `[conditions]` in `qm.toml`, and `QM.Conditions` from Lua. A condition can also give the battle an [objective](#objectives).

**What they reach:**
- The game's conditions: their title, icon and how often each is drawn, or left out (`weight`, `remove`).
- Conditions of your own, doing what the game's do (`like`) and more: buffs for a side, vehicles swapped, loot, ordnance at the start, objects placed, an [objective](#objectives), the game's own battle numbers (`bc_mods`), darkness, and call-ins blocked (`blocks`).
- Where in the Campaign each can be drawn ([`where`](#where-in-the-campaign-where)).

**What they don't reach:**
- How many are drawn: the game draws three for each battle.
- Classic and its modes: they draw none. A change kept to one Classic battle is code ([Game modes](#changing-one-mode-only)).

**Modes.** The Campaign only ([Game modes](#game-modes)).

## Battle conditions: `[conditions]`

Each Campaign battle draws three battle conditions from [the game's 74](#the-games-conditions) and shows them in the briefing. `[conditions]` adds conditions to that draw and changes or takes out the game's, by their names:

```toml
[conditions.preliminary_bombardment]
title = "PRELIMINARY BOMBARDMENT"
text = "The corps artillery shells the enemy lines as you move up."
icon = "icons/bombardment.png"          # shown at the game's 76 by 76
ordnance = [{ id = "heavy_barrage", count = 2, at = "enemy" }]

[conditions.harassing_fire]
title = "HARASSING FIRE"
text = "Enemy mortars range in on your squads all battle long."
ordnance = [{ id = "light_mortars", every = [40, 70], first = 20, by = "axis", at = "squad" }]

[conditions.fistful_of_fausts]
title = "FISTFUL OF FAUSTS"
text = "A crate of Panzerfausts waits at the start line."
loot = [{ item = "loot_panzerFaust", count = 4, at = "start" }]

[conditions.mud_season]
title = "MUD SEASON"
text = "Rain and deep mud: everyone is slower, and no tanks come."
like = "rainy_day"                      # everything the game's Rainy Day does too
buffs = { both = { move_bonus = -15 } } # every soldier of both sides holds it
vehicle_swap = { sherman = "none", panzer4 = "none" }
where = { sectors = ["hurtgen_forest", "ardenne"] }   # drawn only in those sectors

[conditions.burning_town]
title = "BURNING TOWN"
text = "The town burns: black smoke drifts over the field."
like = "heavy_clouds"                   # the game's dark clouds drift over the battle...
sprites = { cloud1 = "art/smoke1.png", cloud2 = "art/smoke2.png", cloud3 = "art/smoke1.png", cloud4 = "art/smoke2.png" }   # ...drawn as smoke

[conditions.replacements]
remove = true                           # the game's Replacements is never drawn
```

| Key | Meaning |
|---|---|
| `title`, `text` | Shown in the briefing. A new condition needs a title. |
| `icon` | Its image in the briefing: an image file, or the name of an image in the game. A file is shown at the size of the game's condition images (76 by 76), whatever its resolution. A new condition without one shows the game's first condition's. |
| `weight` | How often it is drawn next to a game condition, whose weight is 1. 0: never. |
| `remove` | A game condition, `true`: never drawn. |
| `like` | Game conditions whose effects it has too, by name or number: `"rainy_day"`, or `["rainy_day", 5]`. Whenever the game's code checks for one of those conditions during the battle, it is told yes. |
| `buffs` | `allied`, `axis` or `both`: a [buff](#buffs-buffs) every soldier of that side holds while the condition holds, its name or a table of numbers. |
| `vehicle_swap` | Vehicle tag: what the game sends in its place while the condition holds, as a [vehicle's `swap`](#vehicle-numbers-vehicles) (another tag, `"none"`, or weights). |
| `loot` | `[{ item, count, at }]`: loot on the ground as the battle starts, a loot name such as `loot_panzerFaust` (it stays until picked up). It is laid once for each draw: a mission tried again after a retreat keeps its conditions and what is left of the loot. |
| `ordnance` | `[{ id, count, at }]`: ordnance called in as the battle starts: an [`[[ordnance]]`](#ordnance-ordnance-and-explosions) of kind `artillery`, `airstrike` or `drop`, a [drone](#drones-loiter) (`loiter`), an [aircraft that lands](#aircraft-that-land-lands) (`lands`), or a [guided](#guided-rounds-guided) round (fired in from the edge of the screen on its side), the mod's own by its id, or another mod's by its full id. With `every`, it comes again and again through the battle, and `by` says whose it is ([below](#call-ins-through-the-battle)). |
| `place` | Objects put on the map as the battle starts: a [`place` list](#objects-on-the-map-map-and-place), such as a line of wire at the front. Needs `placed_objects`. |
| `objective` | What the squad has to do in the battle, for double experience or none: reach a spot, hold it, destroy an object, win in time, carry a crate, escort someone, clear an area. See [Objectives](#objectives-what-the-squad-has-to-do). Needs `objectives`. |
| `not_with` | Conditions never drawn on the same card as this one: the game's by name (`["rainy_day"]`), the same file's by key, another mod's as `"<mod id>:<key>"`. One of the two naming the other is enough. A condition drawn every time (`"always"`) is drawn all the same. |
| `sprites` | Game image: an image file shown in its place while the condition holds ([below](#images-while-it-holds-sprites)). |
| `where` | Where in the Campaign it is drawn, by step and sector: a [`where` block](#where-in-the-campaign-where). A sector's weight there takes the place of `weight`, and `"always"` draws it in every battle of that sector, ahead of the others. |

`at` is the area, with a random spot in it each time: `start` (the start line; the default for loot), `front` (around the front line), `enemy` (the far half of the map; the default for ordnance), `anywhere`, `squad` (around a soldier of the side being fired on, picked each time) or `line` (along the front line). With no soldier of that side on the field, `squad` falls back to `front`. A Lua handler for the `condition_start` [event](#game-events-qmevents) does anything else.

A new condition is named `<mod id>:<key>` in Lua and keeps its number in saves; with the mod gone, a save's drawn condition is drawn again. Conditions are the Allied player's Campaign. Needs `conditions` in `qm_features`. Some keys need more: `ordnance` needs `ordnance`; an icon from a file needs `icon_files`; `sprites` needs `condition_sprites`; `where` needs `campaign_where`; `every`, `first`, `times`, `by`, `squad` or `line` need `condition_call_ins`; and `bc_mods`, `darkness` or `blocks` need `condition_keys`.

Lua: [`QM.Conditions`](#battle-conditions-qmconditions). Template: [`faction-fire-support`](#starting-from-a-template).

### Call-ins through the battle

An `ordnance` entry takes these keys too:

| Key | Meaning |
|---|---|
| `every` | Seconds between call-ins, 5 or more, or `[min, max]` for a random wait each time. Without it, the ordnance comes once, as the battle starts. |
| `first` | Seconds before the first call-in. Unset, the first comes after one wait of `every`; 0, as the battle starts. |
| `times` | How many times it comes at most. Unset, it comes all battle long. |
| `by` | Whose it is: `"allied"` (the player's side, the default) or `"axis"` (the enemy's). The Axis's air strikes fly the game's Stuka, with its sound and the soldiers' warning, and its drops the game's Ju 52; `squad` is then around an Allied soldier. |

Each call-in is `count` of the ordnance, each on a spot of its own. They stop when the battle ends. The explosions of a call-in carry its ordnance id and side (`qmOrdnance`, `qmSide`), and the [`ordnance_fired`](#game-events-qmevents) event gets the side as a third argument. Needs `condition_call_ins` in `qm_features`.

### Images while it holds: `sprites`

`sprites` names game images by their global names and the file each is drawn as while the condition holds. A file is shown at the size of the image it stands in for, so it can have any resolution. A table gives it a size of its own (`size`, `scale` or `like`, as in [Image resolution and size](#image-resolution-and-size)) or a place (`offset`, `draw_size`, `rotate`, `flip`, as in [Lining an image up](#lining-an-image-up)):

```toml
[conditions.moonlight]
title = "MOONLIGHT"
text = "A full moon over the field."
like = "night_op"                       # the game's night...
sprites = { nightSky = { file = "art/moonlight.png", offset = [0, -4] } }   # ...lit by the moon
```

The images are shown from when the battle's conditions are drawn until the next draw, as the game's own effects of the conditions are, and a loaded save shows its conditions' images. When two of the three conditions set the same image, the later one's is shown. A game condition changed by its name takes `sprites` too, and so do its `vehicle_swap`, `loot` and `ordnance`. The weather is drawn only under the conditions that bring it: the clouds (`cloud1` to `cloud4`) under Heavy Clouds, the rain (`rain1` to `rain16`) under Rainy Day, `nightSky` at night, so a condition that wants them must be `like` one of those. A name the game has no image by is reported by `qm lint` with the nearest names, since nothing would draw it. Needs `condition_sprites` in `qm_features`.

### Game numbers, darkness and blocks

Three keys reach into the game's own battle conditions while a condition holds: its numbers, its night and its call-ins.

```toml
[conditions.low_ceiling]
title = "LOW CEILING"
text = "Cloud down to the treetops: nothing flies today, and the guns are rationed."
like = "heavy_clouds"                   # the game's clouds over the field
darkness = 0.4                          # drawn darker, not night
blocks = { both = ["airstrike", "spotter"], allied = ["artillery"] }

[conditions.forced_pace]
title = "FORCED PACE"
text = "Battalion wants the crossroads by noon. Move fast; they know you are coming."
bc_mods = { allies_speed = 10, axis_detect = 20, xp_gift = 50 }
```

| Key | Meaning |
|---|---|
| `bc_mods` | The game's battle-condition numbers by name (the table below), added to what the game's own conditions set. A flag is `1` (on) or `0` (off). |
| `darkness` | The battle drawn dark, from 0 (day) to 1 (as dark as the game's night). |
| `blocks` | Call-ins refused: `artillery`, `airstrike`, `spotter`, `supply` or `armour`. A list is the Allies'; a table gives `allied`, `axis` and `both` lists. |

**Numbers.** The game adds up its three conditions' numbers as the battle's conditions are drawn, and a condition's `bc_mods` is added to those, once: a battle started again or a save loaded adds nothing more. Most are read as the battle starts, and some are used up then (a morale gift, guns placed on the map); the rest work all battle long. A flag is set rather than added, so `night = 0` turns off a night another drawn condition brought. The names say Allies and Germans as the game does: the Germans are the Axis side, whichever faction stands there.

| Name | What it does |
|---|---|
| `allies_speed` | Added to the move speed of the player's soldiers (about 50 to 95). |
| `axis_speed` | Added to the move speed of the Germans. |
| `allies_detect` | Percent more sight range for the Allies. |
| `axis_detect` | Percent more sight range for the Germans. |
| `allies_jam` | Percent more chance an Allied weapon jams. |
| `axis_jam` | Percent more chance a German weapon jams. |
| `allies_burst_length` | Percent more rounds in an Allied burst, for weapons with a burst bonus. |
| `axis_burst_length` | Percent more rounds in a German burst, for weapons with a burst bonus. |
| `allies_surprised` | Percent slower Allied reactions. |
| `axis_surprised` | Percent slower German reactions. |
| `allies_morale_regen` | Added to the 25% chance an Allied soldier under 50 morale gets a point back. |
| `allies_morale_buff` | Added to the Allies' morale as the battle starts. |
| `allies_max_health` | Added to the most health of the Allied soldiers there as the battle starts. |
| `axis_max_health` | Added to the most health of the Germans there as the battle starts. |
| `allies_hp_bonus` | Added to the health of the Allied soldiers there as the battle starts. |
| `axis_skill` | Added to the skill of the Germans there as the battle starts. |
| `axis_troop_bonus` | Added to how many Germans the battle keeps on the field (30, or 45 in a full assault). |
| `allies_no_air` | Percent chance an Allied air asset is cancelled; 100 is always. |
| `axis_no_air` | Percent chance a German air attack is cancelled; 100 is always. |
| `axis_air_repeat` | Percent chance a German air attack comes again; above 0, a Luftwaffe squad joins too. |
| `axis_no_gear` | Percent chance a new German soldier comes without special gear. |
| `allies_traverse` | Each second, this times 3 in 1000 chance an Allied vehicle drives across the front. |
| `axis_traverse` | Each second, this times 3 in 1000 chance a German vehicle drives across. |
| `arty` | Each second, this in 240 chance of a German barrage somewhere on the field. |
| `spawn_fj` | Percent chance a German death brings a paratrooper drop at the Allied front. |
| `spawn_jagers` | Percent chance a German death brings 4 to 8 Jager (in the Campaign, no more than are left from earlier battles). |
| `spawn_haltrack_on_death` | Percent chance a German death brings a German halftrack. |
| `gravy` | Percent chance a German death brings an Allied Weasel. |
| `partisan` | Percent chance partisans join when an Allied soldier spots an enemy. |
| `replacement` | How many dead squad members a fresh recruit replaces. |
| `field_increase` | Percent longer map. |
| `team_cap` | Win with at least this many in the squad for double experience; while above 0, morale losses are doubled. |
| `time_cap` | Win within this many seconds for double experience, else none. |
| `xp_gift` | Experience given as the battle starts. |
| `extra_item` | More items in supply drops and crates, and one free supply drop. |
| `voluntold` | This many of the first soldiers start with less morale and a little experience. |
| `master_sniper` | This many Germans there at the start become elite snipers. |
| `spear_tip` | This many more Germans in one group. |
| `rear_gear` | This many fewer Germans at the start. |
| `pak88` | This many 88 guns on the map. |
| `pak40` | This many Pak 38 guns (`pak38`) on the map; the game's text calls them Pak 38/40. |
| `pak36` | This many Pak 36 guns on the map. |
| `jeep` | This many Allied jeeps. |
| `stuart` | This many Allied Stuarts. |
| `mine` | This many minefields. |
| `uxo` | This many unexploded shells and their craters. |
| `fort` | Sandbag walls added (above 0) or taken away (below 0). |
| `flag_all_enemies` | The German vehicles are marked for 30 seconds each, and spotter planes fly. |
| `night` | Night: dark, half sight range (not with the IR StG 44), short muzzle-flash marking, no German counter-attacks. A flag: 1 or 0. |
| `rain` | Rain: its particles and sound; small fires may go out. A flag: 1 or 0. |
| `dark_clouds` | Clouds over the field; thunder with rain. A flag: 1 or 0. |
| `blind` | The briefing hides the battle conditions. A flag: 1 or 0. |
| `assault` | A full assault: 45 Germans placed near the end line, Allied troops alongside. A flag: 1 or 0. |
| `last_stand` | The Germans hold near the end line. A flag: 1 or 0. |
| `brandies` | Six Brandenburg soldiers out in the field, in place of the battle's other German soldiers. A flag: 1 or 0. |
| `escort` | A new lieutenant to keep alive, for double experience. A flag: 1 or 0. |
| `link` | Link up within 5 minutes for double experience, else none. A flag: 1 or 0. |
| `supply` | Carry the supply crate for double experience, else none. A flag: 1 or 0. |
| `titan` | A howitzer duel: two on each side. A flag: 1 or 0. |
| `tiger_fight` | A Tiger, and a Sherman platoon after it. A flag: 1 or 0. |
| `tank_hunter` | A German tank-hunter crew may come when an Allied vehicle fires. A flag: 1 or 0. |
| `maverick` | Three free Allied planes. A flag: 1 or 0. |
| `standard` | Allied soldiers carrying captured enemy weapons or training Springfields get the M1 (gunners the BAR). A flag: 1 or 0. |
| `start_boys` | A Boys anti-tank rifle at the start. A flag: 1 or 0. |
| `start_gun_crate` | A gun crate at the start. A flag: 1 or 0. |
| `wire_cutter` | Allied soldiers carry wire cutters. A flag: 1 or 0. |

**Darkness** draws the game's night over the battle at that strength, the fires' light included, and nothing else: sight, muzzle flashes and the rest of the night's rules come with `bc_mods = { night = 1 }`. With both, `darkness` sets how dark the night is drawn, and 0 doesn't draw it at all. When two conditions set `darkness`, the darker one wins.

**Blocks** refuse a call-in as the game refuses an air strike under its own conditions: it does not come, and the player is told ("Artillery cancelled due to battle conditions!!") with the game's sound. A refused ability button keeps its charge and its wait. What each covers:

| Kind | Allies | Axis |
|---|---|---|
| `artillery` | Mortar, artillery, smoke, white phosphorus and airburst barrages, from abilities and the radioman's calls | German barrages: counter-attack shelling, the Barrage condition's, kill zones and flare calls |
| `airstrike` | Strafing runs, bombing, B-17s, P-38s, P-47s, airborne drops and air support | Strafing runs, Stukas, paratrooper drops, propaganda leaflets and the Me 262 |
| `spotter` | The spotter plane | The German spotter plane |
| `supply` | Supply drops | (nothing: the Germans have none) |
| `armour` | Abilities that bring a vehicle | The German radioman's calls for help: vehicles mostly, from motorbikes to tanks |

A mod's own [ordnance](#ordnance-ordnance-and-explosions) is refused by its kind: `artillery` and `mortar` as `artillery`, `airstrike`, and `drop` as `supply`; a mod's ability that brings a vehicle as `armour`. `QM.Conditions.refuses(kind, side)` tells a mod's Lua whether a drawn condition refuses one now.

Each needs `condition_keys` in `qm_features`, and works in a Campaign, as the game's conditions do.

### The game's conditions

The game's conditions, by the name `[conditions]` takes and the number Lua takes:

| Name | Number | Name | Number |
|---|---|---|---|
| `violence_of_action` | 1 | `voluntold` | 38 |
| `uphill_battle` | 2 | `standardization` | 39 |
| `highground` | 3 | `wirecutters` | 40 |
| `rainy_day` | 4 | `good_coffee` | 41 |
| `open_warfare` | 5 | `forced_march` | 42 |
| `barrage` | 6 | `no_mans_land` | 43 |
| `replacements` | 7 | `achtung_minen` | 44 |
| `dug_in` | 8 | `old_maps` | 45 |
| `pinch_maneuver` | 9 | `new_maps` | 46 |
| `warm_meal` | 10 | `sickness` | 47 |
| `k_rations` | 11 | `panzer_grenadier` | 48 |
| `cold_day` | 12 | `gerhardts_pressure` | 49 |
| `heavy_clouds` | 13 | `earned_trust` | 50 |
| `surprise_attack` | 14 | `hard_case` | 51 |
| `stray_cat` | 15 | `master_sniper` | 52 |
| `day_of_defeat` | 16 | `drop_zone` | 53 |
| `hail_mary` | 17 | `compromised_lines` | 54 |
| `tactical_opportunity` | 18 | `night_op` | 55 |
| `eastern_front_veterans` | 19 | `the_crucible` | 56 |
| `failing_industry` | 20 | `h_hour` | 57 |
| `new_gear` | 21 | `fight_of_the_titans` | 58 |
| `well_rested` | 22 | `tank_hunters` | 59 |
| `known_ground` | 23 | `gravy_train` | 60 |
| `hasty_prep` | 24 | `secondary_duties` | 61 |
| `reinforced_positions` | 25 | `no_brief` | 62 |
| `scattered_positions` | 26 | `butter_bar` | 63 |
| `air_superiority` | 27 | `rat_nest` | 64 |
| `last_of_the_luftwaffe` | 28 | `partisan` | 65 |
| `on_site_acquisition` | 29 | `link_up` | 66 |
| `pin_up` | 30 | `maverick` | 67 |
| `deadly_overwatch` | 31 | `tiger_hunt` | 68 |
| `motorized_infantry` | 32 | `tip_of_the_spear` | 69 |
| `eyes_in_the_sky` | 33 | `rear_echellon` | 70 |
| `iron_wall` | 34 | `boys_club` | 71 |
| `rough_times` | 35 | `killzones` | 72 |
| `fresh_run` | 36 | `a_bridge_too_far` | 73 |
| `industrialism` | 37 | `vultures_nest` | 74 |

## Battle conditions: `QM.Conditions`

The [battle conditions](#battle-conditions-conditions) of `[conditions]`, from Lua, with `on_start = function()` for anything else:

```lua
QM.Conditions.define("example_mod:fog", { title = "FOG OF WAR",
  text = "Thick fog: nobody sees far.", like = { "heavy_clouds" }, weight = 2 })

QM.Events.on("condition_start", function(id)
  if id == "example_mod:fog" then print("[Example Mod] the fog rolls in") end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Conditions.define(id, keys)` | A new condition, with the keys of `[conditions]` (`icon` is an image's name, `sprites` names images, `{ image = img, scale = 2 }` for one with a size or a place, `ordnance` ids in full) and `on_start`. Returns its number. |
| `QM.Conditions.change(condition, keys)` | One of the game's, by name or number (1 to 74), changed or, with `remove = true`, never drawn. |
| `QM.Conditions.get(condition)` | A copy of its keys as they stand now, with what mods and factions changed, or `nil` for an unknown one. Change the copy and hand it back to `change` (`define` for a mod's own) to scale a weight, such as each sector's in its `where`. |
| `QM.Conditions.drawn()` | The conditions drawn now: a list of `{ id, number }`. |
| `QM.Conditions.holds(condition)` | Whether one is drawn now. `QM.Conditions.GAME` lists the game's by number. |
| `QM.Conditions.refuses(kind, side)` | The drawn condition that [blocks](#game-numbers-darkness-and-blocks) a call-in of `kind` for `side` (`"allied"` unless given) now, or `false`. |
| `QM.Conditions.place(at, by)` | A spot on the map for one of the places of `at`, x and y; `by` (`"allied"` or `"axis"`) says whose fire it is, for `squad`. |

The battle's start sends `condition_start` once for each of its three conditions. Needs `conditions` in `qm_features`.

---

# Objectives

A task for a battle, given by a [battle condition](#battle-conditions): the battle's experience is doubled when it is met. `objective` in `[conditions]`, and `QM.Objectives` from Lua.

**What they reach:** a task for the battle, of one of seven kinds: reach a spot, hold it, destroy a target, win in time, carry a crate, escort a soldier or vehicle, or clear an area (`kind`). Each has its own target, time and reward: the battle's experience times `reward` when it is met, times `fail` when it is not.

**What they don't reach:** rewards other than the battle's experience. Answer [`objective_met`](#game-events-qmevents) with your own code for those. `fail` is 0 unless set, so a failed objective takes the whole battle's experience away.

**Modes.** A condition's objective comes in the Campaign, where conditions are. `QM.Objectives.begin` from Lua starts one in any battle, in every [game mode](#game-modes), but the experience reward is applied only when a Campaign battle is won; elsewhere the objective gives its lines and its `objective_met` and `objective_failed` events, and nothing more.

## Objectives: what the squad has to do

An `objective` gives a condition a task for its battle, as the game's own LINK UP, SECONDARY DUTIES and BUTTER BAR do: the battle's experience is doubled when it is met, and none is given when it is not.

```toml
[conditions.destroy_the_workshop]
title = "DESTROY THE WORKSHOP"
text = "The enemy mends his tanks in a workshop in our sector. Blow it up: x2 XP, 0 XP if it still stands."
objective = { kind = "destroy", target = { object = "mediumGermanBuilding", at = "enemy" } }

[conditions.wounded_man]
title = "WOUNDED MAN"
text = "A wounded soldier has to reach the aid station at the start line alive."
objective = { kind = "escort", from = "front", target = "start", name = "the wounded", minutes = 10 }

[conditions.hold_the_corner]
title = "HOLD THE CORNER"
text = "Hold the crossing for three minutes with no enemy in it."
objective = { kind = "hold", target = { object = "sandBags", at = "front" }, seconds = 180, radius = 200, reward = 1.5 }
```

| Key | Meaning |
|---|---|
| `kind` | What it asks (table below). |
| `target` | Where: a place (`front`, `enemy`, `anywhere`, `start` or `line`, as a condition's loot and call-ins), `[x, y]` on the map, or an object put down for it as the marker the player looks for: a [`place` entry](#objects-on-the-map-map-and-place) with one object (`object`, `image`, `at` and the rest; `at` is `front` unless set). |
| `radius` | How near the target counts: 150 unless set. |
| `minutes` | The time it has from the start of the battle. When they run out, it is failed. |
| `seconds` | `hold`: how long the spot is held, in all. `clear`: how long it stays clear, on end. |
| `reward` | The battle's experience is multiplied by this when it is met: 2 unless set. |
| `fail` | And by this when it is not: 0 unless set. |
| `text` | A line on screen as the battle starts. |
| `met_text`, `failed_text` | The lines on screen when it is met and failed: "Objective met: " or "Objective failed: " and the condition's title unless set. |
| `from` | `carry`: where the crate lies. `escort`: where the escort starts. A place or `[x, y]`; `start` unless set. |
| `unit`, `vehicle`, `name` | `escort`: who is escorted, either a soldier of one of the player's side's units (`base` unless set) named `name`, or a vehicle the game spawns, by its tag (`deuce`, `ambulance` ...). |

| Kind | Met when | Failed when | Needs |
|---|---|---|---|
| `reach` | A soldier of the squad is within the radius of the target. | The minutes run out, or the battle ends first. | `target` |
| `hold` | The squad is at the target with no enemy there, for `seconds` in all. | As `reach`. | `target`, `seconds` |
| `destroy` | The target object is destroyed: blown up, or a building brought down. | As `reach`. | `target`, an object that stands (not a flat one) |
| `timer` | The battle is won within the minutes. | The minutes run out. | `minutes` |
| `carry` | A soldier carrying the game's supply crate reaches the target; with no target, the battle is won with the crate carried. The crate is the game's: a soldier picks it up, and drops it when he goes down. | As `reach`. | |
| `escort` | The escorted soldier or vehicle reaches the target. It goes there by the game's own movement orders, never more than 100 ahead of the squad's front. | It dies (or the vehicle is destroyed), or as `reach`. | `target` |
| `clear` | No enemy is within the radius of the target for `seconds` on end. | As `reach`. | `target`, `seconds` |

A condition with an objective begins it as its battle starts, and a battle loaded from a save goes on with it. With two objectives in a battle, each multiplies the experience. The game's own objective conditions still work as they did. Objectives are a Campaign's, as battle conditions are.

Needs `objectives` in `qm_features`: QuarterMaster adds the hook that pays the experience only for a mod that lists it.

Lua: [`QM.Objectives`](#objectives-qmobjectives), and the events `objective_met` and `objective_failed`. Template: [`objectives`](#starting-from-a-template).

## Objectives: `QM.Objectives`

The [objectives](#objectives-what-the-squad-has-to-do) of `[conditions]`, begun from Lua at any time, and kinds of a mod's own:

```lua
QM.Events.on("battle_start", function()
  QM.Objectives.begin({ kind = "reach", target = "enemy", minutes = 8, reward = 1.5,
    text = "Find the downed crew." }, "example_mod:crew")
end, "example_mod")

QM.Events.on("soldier_killed", function(victim)  -- combat_events
  if victim.spec == "officer" then QM.Objectives.complete("example_mod:officer") end
end, "example_mod")

QM.Events.on("objective_met", function(id, kind)
  print("[Example Mod] objective met: " .. id .. " (" .. kind .. ")")
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Objectives.begin(def, id)` | An objective from now to the end of the battle: `def` takes the keys of `objective`, and `title` for its lines. Begun again with the same id in the same battle, it goes on with the first. Returns its state. |
| `QM.Objectives.complete(id)`, `QM.Objectives.fail(id)` | Met or failed now, for a kind the mod checks itself. |
| `QM.Objectives.get(id)` | Its state: `kind`, `state` (`"active"`, `"met"` or `"failed"`), `x`, `y`, `r` and `held` (seconds held or clear). |
| `QM.Objectives.list()` | Every objective of the battle. |

The states are kept in the save, so a battle loaded from one goes on with them. Needs `objectives` in `qm_features`.

---

<!-- group: The battle map -->

# Map types

Battle maps built from the game's own pieces, for Classic or a Campaign entry: `[map_types]` in `qm.toml`, and `QM.Maps` from Lua.

**What they reach:**
- A battle map built from the game's own pieces: its length, ground and background, snow, roads, buildings in rows or city blocks, rooftops that hold the high ground, trees and objects (`length`, `ground`, `roads`, `buildings`, `rooftops`, `trees`, `objects`).
- Classic's map, one map type or the game's own field drawn by weight (`[map] types`).
- A Campaign battle's map, through a [`[campaign]`](#campaign-maps-campaign) entry that names the map type as its builder.

**What they don't reach:**
- Pieces the game doesn't have: a map type lays the game's buildings and objects. Images of your own go on [map objects](#map-objects), and walls and cover on [structures](#structures).
- The game's own builders (the beach, the hedgerows, the towns): a `[campaign]` entry picks one or a map type, without changing it.
- The special events' maps.

**Modes.** Classic, its start modes and rush, advanced trench mode (its five trenches are laid on the map type), and Campaign battles whose entry names one. Not the special events ([Game modes](#game-modes)).

## Map types: `[map_types]`

A map type is a kind of battle map built from the game's own pieces: the ground, roads, buildings in rows or city blocks, rooftops, trees, rocks, hedges and objects. Classic can fight on one in place of its open field, and a [Campaign entry](#campaign-maps-campaign) can name one as its builder:

```toml
[map_types.old_town]
name = "Old town"
length = 10000                          # the game's maps are 12600
background = "bgCologne"
ground = { spots = 60, mud = 6, leaves = 300 }
roads = [{ kind = "dirt", count = 1, from = 900, to = 1500 }]
buildings = [
  { object = "smallHouse", count = 6, layout = "rows", from = 1800, to = 4400 },
  { object = "germanBuilding", count = 8, layout = "blocks", from = 5000, to = 8800 },
  { object = "ruins", count = 4, layout = "rows", from = 8900 },
]
rooftops = { chance = 50, on = ["germanBuilding"] }   # a sniper's spot on half of them
trees = 40
rocks = 20
objects = [
  { object = "car", count = 4 },
  { object = "sandBags", count = 6 },
]

# Classic: the old town or the game's own field, one battle in two.
[map]
types = [{ type = "old_town" }, { type = "game" }]

# The Campaign: every Aachen battle in the old town.
[campaign]
maps = [{ where = { sectors = ["aachen"] }, builder = "old_town" }]
```

| Key | Meaning |
|---|---|
| `name` | Its name in the Mod Engine and in messages; the key unless set. |
| `length` | How long the map is, from 3000 to 40000 (the game's maps are 12600). A Campaign battle's own longer field still stretches it. The battle's own length unless set. |
| `start` | One of the game's Campaign [builders](#campaign-maps-campaign) run first, for what only it lays (the `roer` river and its bridges, the `beach` and its landing); the type's pieces go on top. The game's map sounds go by it. Unless set, the map starts empty. |
| `background` | The image under the whole map: `bg`, `mudBg`, `bgSnow`, `bgCologne`, `bgBrest` or `bgBrestActual`. The battle's own unless set. |
| `snow` | `true` or `false`: snow on the ground and in the footprints. The battle's own unless set; a Campaign entry's own `snow` comes first. |
| `sprites` | Images shown while it is the map: a game image's name and a file, as a [condition's `sprites`](#battle-conditions-conditions). `cobbleRoad = "art/stone_road.png"` gives its streets another look. |
| `ground` | `{ spots, mud, leaves, flowers, plants }`: how many patches of the game's ground images (50 unless set), mud pools, leaves, flowers and plants. |
| `roads` | Roads across the map, top to bottom as the game's, each `{ kind, count, from, to }`: `dirt` (the default) or `cobble`, how many (1), and the stretch of the map they are put in (from 700 to 300 short of the end unless set). Two roads stand at least 300 apart. With `along = true`, roads along the map instead (below). |
| `buildings` | Buildings, each entry one kind (or a few, mixed) laid out (below). |
| `rooftops` | Spots on the buildings' roofs that hold the high ground (below). |
| `trees`, `rocks`, `hedges` | How many of the game's trees, rocks and hedgerows are scattered where the buildings leave room. |
| `objects` | Objects scattered over the map: [`place`](#objects-on-the-map-map-and-place) entries without a spot (no `at`, `spread`, `line` or `where`), with their images, cover and auras, and `on_roads` (below). |

### Buildings on a map type

Each `buildings` entry is one kind of building (or a few, mixed), laid out in a stretch of the map:

| `buildings` key | Meaning |
|---|---|
| `object` | One of the buildings below, or a list of them: one is picked for each place, so a name listed twice comes up twice as often. In `blocks` the largest sets the grid, and each building stands in the middle of its place, set toward the street. |
| `count` | How many: 1 unless set. |
| `layout` | `scatter` (the default): anywhere in the stretch, `gap` apart all round. `rows`: side by side along rows at the `rows` heights, `gap` apart and up to 40 more. `blocks`: city blocks in columns, one under another at the `rows` heights, with a street between each column and the next. |
| `from`, `to` | The stretch of the map the entry is laid out in: from 700 to 300 short of the end unless set. |
| `gap` | Room kept between buildings: 60 unless set. Roads keep at most 60 clear, so a wide gap still lets buildings stand beside a road. In `blocks` it is the room between columns of a section, and other buildings are kept at most 10 clear: `gap = 0` with `rows` one building's length apart puts them wall to wall, as one large building made of several. |
| `rows` | The height of each row (the map is 720 high): 180 and 540 for `rows`, and for `blocks` as many rows as fit, in the middle. |
| `street` | `blocks`: the road between the columns, `cobble` (the default), `dirt` or `none`. |
| `street_width` | `blocks`: the room between the columns, 160 unless set (80 with no street); at least 120 with a street. |
| `cross_streets` | `blocks`: `true` puts a street along the map between each row of blocks and the next too, so the streets cross. |
| `section` | `blocks`: how many columns stand side by side, `gap` apart, before the next street: 1 unless set. |
| `vacant` | The chance in 100 that a building's place is left empty: a lot of bare ground and rubble, where the layout keeps room for one. 0 unless set. |

| Building | Floors, width by length | Roof |
|---|---|---|
| `smallHouse` | 260 by 180 | yes |
| `tinyHouse` | 140 by 140 | yes |
| `bigHouse` | 280 by 260 | yes |
| `farmHouse` | 440 by 440, turned at random | yes |
| `barn` | 330 by 330, turned at random | yes |
| `manor` | 440 by 660 | yes |
| `workshop` | 260 by 180 | yes |
| `church` | 870 by 300 | yes |
| `tent` | 130 by 130 | yes |
| `woodBunker` | 70 by 180 | yes |
| `concreteBunker` | 100 by 180 | yes |
| `germanBuilding` | 320 by 490 | yes |
| `mediumGermanBuilding` | 430 by 430, turned at random | yes |
| `cityBlock` | 585 by 585 | yes |
| `boxCar` | 90 by 300 | yes |
| `ruins` | 240 by 240 | no |
| `ruinedTower` | 200 by 200 | no |

**Where they go.** The roads are laid first, then each entry in turn, each building where no road or earlier building stands. One that finds no room is left out, and the check warns when some don't fit. Each battle draws a seed, and the same seed gives the same roads, buildings and rooftops. The Mod Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) builds and draws the map for a seed.

**Doors onto the street.** A building whose [structure profile](#structures-structurestoml) has doors (`door`, `closed_door` or `opening` zones) is turned so a door faces a street: a road within 400 straight out from the door. With no street in reach it faces an alley instead, the next building within 200. A building is turned half round, or a quarter round when it is square, and left as it stands when no turn does better. Its cover, its rooftop spot and its zones turn with it. Buildings without such a profile stand as the game puts them.

### Roads and streets

The `roads` key lays roads top to bottom across the map, as the game's are. A road entry with `along = true` runs left to right instead, from `from` to `to` (the whole map unless set), at the heights in `rows` or, without them, at heights drawn 200 apart; `count` is how many (one per height in `rows` unless set). It is the game's road image turned, laid end to end, and at least that image's length (1186). Buildings keep off it as off any road, and where it meets a road down the map the two cross. A street between blocks runs on to meet a road along the map at the same height that ends or starts within 600 of it, when no building or lot stands between, so a high street and the blocks' streets make one road. To end a street short of the map's ends, put a road down the map where it stops (`from` and `to` both 80 short of its end), so it turns off the map instead of stopping in the open. A town centre of houses on a grid, with a high street through it:

```toml
[map_types.market_town]
length = 10000
roads = [{ kind = "cobble", along = true, rows = [360], from = 0, to = 2200 }]
buildings = [
  # Two rows of houses, two to a block, with streets between them both ways:
  # two small houses to every tiny one.
  { object = ["smallHouse", "smallHouse", "tinyHouse"], count = 24, layout = "blocks", from = 2400, to = 7000, cross_streets = true, section = 2, vacant = 10 },
  # The edge of town: a line of farms, about one plot in three left empty.
  { object = "farmHouse", count = 4, layout = "rows", rows = [360], from = 7200, vacant = 30 },
]
```

The more streets, the closer to the middle of a town a map feels: `section = 1` with `cross_streets` gives a crossing at every block, a larger `section` fewer and longer blocks, and a scatter of `ruins` with `vacant` the edge of town. Lua's `QM.Maps.crossings()` gives where the streets cross and `QM.Maps.lots()` the empty lots, for a checkpoint at a crossing or a car in a lot.

### Objects on a map type

Each object stands where the whole of its image is clear of the buildings and the other objects. Things a street has stand on a road about one time in three: vehicles and carts (`car`, `civilianTruck`, `tanker`, `cart`, `bigCart`) along it, roadblocks (`sandBags`, `barricade`, `barrelWall`, `barbWire`, `entanglement`) across it, and `crate`, `barrel`, `ammoCrate`, `wheelBarrow`, `obstacle`, `dragonTooth`, `rubble` and `prop` as they fall. The rest keep off the roads. `on_roads = true` puts every one of an entry on the roads (turned along them unless the object is a roadblock), and `on_roads = false` keeps them all off. An object that finds no room is left out, and the log says how many.

```toml
[map_types.market_town]
objects = [
  { object = "car", count = 8 },                       # some parked on the street
  { object = "car", count = 3, on_roads = true },      # left where they stopped
  { object = "crate", count = 10, on_roads = false },  # stacked in the yards
]
```

The game puts its scatter down until it finds room, so each count is capped by the length. Per 1000 of map: 40 trees, 10 rocks, 2 hedges, 150 leaves, 60 flowers, 60 plants, 4 mud pools, 20 ground patches and 40 objects. The check warns of a count past the cap, and the game puts down the most the map holds.

### Rooftops

| `rooftops` key | Meaning |
|---|---|
| `chance` | Each building with a roof has one at this chance in 100: 50 unless set. |
| `on` | Only on these buildings. |
| `object`, `image`, `size`, `rotation`, `cover` | What stands on the roof, as in a `place` entry: sandbags unless set. An `image` alone stands on a crate, at a crate's size; to show it larger, give the `object` whose image it is drawn like. |
| `buff` | The [buff](#buffs-buffs) held there: a buff's name, or `false` for none. The game's `highGround` unless set, shown as `High ground`. |
| `radius` | How near the spot a soldier holds the buff: 80 unless set. |

What stands on a roof is drawn over the roof, and fades with it when soldiers go inside. One longer than its roof is turned a quarter if it fits better that way (unless `rotation` is set), then made smaller until it stays inside the walls. A soldier on a rooftop holds its buff, on either side. Lua's `QM.Maps.rooftops()` gives where they are, to send snipers up.

### Where map types are used

**Classic.** `[map] types` is a list of `{ type, weight }`: a map type by its key (another mod's as `<mod id>:<key>`), or `"game"` for the game's own open field. One is drawn by weight (1 unless set) for each new field, from the lists of every mod together. Without any, Classic is the game's.

**The Campaign.** A [`[campaign]`](#campaign-maps-campaign) entry's `builder` can be a map type's key, and the battles where it holds are fought on that type. In `qm.toml`, a builder that is neither the game's nor a map type is an error. In `faction.toml`, the same mod's map types are known by their key, and any other name only warns, as it may be another mod's. The battle's own length, sounds and snow go as with any builder.

**Saves.** The map is part of the save, so a loaded battle has the same streets and rooftops, and the type's images come back. A save opened without the mod keeps the map's pieces, which are the game's, without the type's images or the rooftops' buff.

Needs `map_types` in `qm_features`, and `campaign_maps` for a `[campaign]` builder.

Lua: [`QM.Maps`](#map-types-qmmaps). Template: [`map-types`](#starting-from-a-template).

## Map types: `QM.Maps`

The [map types](#map-types-map_types) of `qm.toml`, defined, planned and built from Lua:

```lua
QM.Maps.define("example_mod:bridgehead", {
  length = 8000, start = "roer",
  buildings = { { object = "barn", count = 3 } },
  rooftops = { chance = 100 },
})
QM.Maps.classic("example_mod", { { type = "bridgehead", weight = 2 }, { type = "game" } })

QM.Events.on("map_type_built", function(id, seed)
  for _, r in ipairs(QM.Maps.rooftops()) do
    print("[Example Mod] a rooftop on a " .. r.object .. " at " .. r.x .. ", " .. r.y)
  end
end, "example_mod")
```

| Function | What it does |
|---|---|
| `QM.Maps.define(id, t)` | A map type, with the keys of `[map_types.<key>]`; `id` is `<mod id>:<key>`. |
| `QM.Maps.classic(owner, list)` | Classic's maps for a mod, as `[map] types`. |
| `QM.Maps.find(name)` | A map type by its id, or by its key. |
| `QM.Maps.plan(t, seed, length)` | Where a seed puts the roads, buildings and rooftops, without building: `{ roads, buildings, rooftops, crossings, lots, dropped }`. A road is `{ kind, x, y, length, along }`, its middle and length. |
| `QM.Maps.type()` | The id of the map type the battle is on, or `nil`. |
| `QM.Maps.rooftops()` | The battle's rooftops: `{ x, y, object }` each. |
| `QM.Maps.crossings()` | Where the battle's streets cross: `{ x, y }` each. |
| `QM.Maps.lots()` | The battle's empty lots: `{ x, y, w, l }` each, its middle and size. |

Needs `map_types` in `qm_features`.

---

# Map objects

The game's map objects (sandbags, wire, cars, crates and the rest) put down where a mod wants them, drawn with its own images, and in other looks: `[map]` and `place` in `qm.toml`, and `QM.Map` from Lua.

**What they reach:**
- The game's objects (sandbags, wire, cars, crates, barrels, ruins and the rest) put down where a mod says: at the start line, the front, the enemy's side, anywhere, around the squad, or at a spot (`at`), alone, scattered or in a line (`count`, `spread`, `line`).
- Each with images of your own, standing and destroyed, its cover and an [aura](#auras-unit-and-rank-buffs) (`image`, `destroyed`, `cover`, `aura`).
- Other looks for the objects the game puts down itself, by weight ([variants](#variants-other-looks-for-map-objects)).
- From a battle condition, a commander ability or Lua (`place`, `QM.Map.place`).

**What they don't reach:**
- Walls, windows and doors that block sight: [structures](#structures).
- New kinds of object with behaviour of their own: each object stands on one of the game's (`object`) and acts as it does.
- Whole maps: [map types](#map-types).

**Modes.** `[map] place` puts its entries down in every battle; an entry with `where`, only in the Campaign. Variants come in every [game mode](#game-modes); their `where` picks them in the Campaign, and outside it they can be picked anywhere.

## Objects on the map: `[map]` and `place`

`place` puts the game's map objects down (sandbags, wire, cars, crates and the rest) as the game builds them, with their cover. Each can be drawn with an image of the mod's own, leave an image of its own when it is destroyed, have its cover changed, and give a [buff](#buffs-buffs) to the soldiers near it. A `place` list goes on `[map]` (put down as every battle starts), on a [battle condition](#battle-conditions-conditions) (as its battle starts) and on a [commander ability](#commander-abilities-abilities) (where the player clicks):

```toml
[[map.place]]
object = "sandBags"
image = "props/log_wall.png"               # the game's sandbags, drawn as a log wall
count = 6
at = "front"
line = true                             # one under another along the front line...
gap = 130                               # ...130 apart
cover = 70

[[map.place]]
image = "props/tank_trap.png"             # with no object, the image stands on a prop (a crate)
count = 4
at = "start"
spread = 200
cover = { shape = "box", value = 60, width = 40, length = 90 }

[[map.place]]
object = "car"
image = "props/farm_truck.png"
destroyed = "props/farm_truck_burnt.png"    # left where a blast destroys it
at = "enemy"
where = { steps = [10, 30] }            # only in those Campaign steps

[conditions.wired_front]
title = "WIRED FRONT"
text = "Engineers wired the front overnight."
place = [
  { object = "barbWire", count = 4, at = "front", line = true },
  { object = "ammoCrate", at = "front", aura = { buff = { pin_resist = 20 }, radius = 150 } },
]

[abilities.engineers]
name = "Engineers"
text = "A sandbag wall where you click."
place = [{ object = "sandBags", cover = 80 }]
```

| Key | Meaning |
|---|---|
| `object` | One of the game's map objects ([below](#the-games-map-objects)). Without it, an `image` stands on `prop`. |
| `image` | A new image for it: an image file in the mod, or the name of an image in the game. It is drawn at the size of the game's image it stands in for, so it can have any resolution. The object under it stays the game's: its cover, its size and what destroys it. Not for buildings: [`[sprites]`](#image-resolution-and-size) changes their floor and roof. |
| `destroyed` | The image it leaves when a blast destroys it, as `image`. Standing objects only. |
| `count` | How many: 1 unless set. |
| `at` | Where: `front` (the default), `start`, `enemy`, `anywhere`, `squad` or `line`, as a [condition's call-ins](#battle-conditions-conditions), or `[x, y]` on the map. On an ability, `click` is the default: the spot the player clicks. With any other place, the ability puts its objects down as soon as it is used. |
| `spread` | How far from that spot they are scattered: 150 for more than one, 0 for one. A spot where the object's image would cover a building or another object is tried again. |
| `line`, `gap` | `line = true`: one under another through the spot, `gap` apart (the object's length unless set). |
| `cover` | Its cover: a value from 0 to 100, laid as the object's own (a box around one that has none), `false` for none, or a table ([below](#cover-shapes)). The game's cover unless set. |
| `aura` | `{ buff, radius, targets }`: a [buff](#buffs-buffs), its name or a table of numbers, held by the soldiers within `radius` (150) while the object stands. `targets` is `allies` (the default: its side's), `enemies` or `all`. |
| `side` | Whose it is, for its aura: `allied` (the default) or `axis`. |
| `size`, `rotation` | Its size, as the game's (10 is the image's own size), and its turn in degrees. The game's unless set. |
| `where` | `[map]` only: where in the Campaign it is put down, a [`where` block](#where-in-the-campaign-where). An entry with `where` is the Campaign's only; one without it goes in every battle. |

**Destroyed.** The game destroys standing objects in blasts as it always does, cover and all. One with `destroyed` leaves that image where the game leaves its wreck. Where the game leaves only debris flying off (sandbags, piles, barrel walls), a wreck is laid for it, a crate's debris without the mod.

**Saves.** The objects are part of the map, so the save keeps them. Each keeps the name of the game's image, with its own image named after the mod and the file. A save opened without the mod draws the game's sandbags, car or crate in its place, and its own image again once the mod is back. `[map]` puts its objects down once a battle: a battle loaded from a save, or a map the game keeps from one battle to the next, keeps the ones it has.

**Fortified floors.** The game draws a fortified building's floor about the middle of its plain floor, so a fortified picture of another size lands off the building: the box car's (232 by 425 pixels over a 109 by 348 floor) sat 61.5 pixels right and 38.5 down from its wagon. QuarterMaster centres such a picture on its building. A mod that [lines the fortified picture up](#lining-an-image-up) itself places it instead.

**Camouflage nets.** A net the game hangs (a soldier's, or one at an ambush) is moved off any building it would cover, to the nearest open ground that still covers the spot where it can, else beside the building, kept on the map where it fits. A soldier inside a building hangs none, and a player's soldier says so.

Needs `placed_objects` in `qm_features`: QuarterMaster draws a placed object's own image only for a mod that lists it, and a QuarterMaster older than 2.4.0 ignores `place` and `[map]`. A condition or an ability with `place` needs its own feature too.

Lua: [`QM.Map`](#map-objects-qmmap). Template: [`placed-objects`](#starting-from-a-template).

### Cover shapes

Cover is laid as the game lays it, in one of three shapes:

| `shape` | Laid as | Keys |
|---|---|---|
| `sides` | Two boxes either side of the object, as the game lays a car's or a fence's: a soldier behind either one, seen from the shooter, is covered. The default. | `value` (50), `length` (100), `width` (30), `gap` (10, from its middle to each box) |
| `box` | One box around it, covering from every side. | `value` (50), `width` (60), `length` (60) |
| `round` | A circle around it. The shape when only `radius` is given. | `value` (50), `radius` (50) |

### The game's map objects

Standing objects are drawn with a shadow and destroyed by blasts, and flat ones lie on the ground under the soldiers. Those with a game builder are built by it: everything it puts down comes with them (the dirt under sandbags, a bunker's floor and roof), their size and turn are the builder's unless set, and `cover` changes the value of the cover it lays. A house, church, barn, tent or ruin is built as the game builds one and then moved, floors and all, so the middle of its floors stands at the spot; the objects of the map's own under it are taken away. A ruin is walls without a roof, drawn on the ground. The game turns a barn, a farmhouse, a `mediumGermanBuilding` and a `cityBlock` at random.

| Object | Kind | The game's image | Cover | A blast leaves | Game builder |
|---|---|---|---|---|---|
| `sandBags` | standing | `sandBags` | the game's | debris only | yes |
| `barrelWall` | standing | `barrelWall1`, `barrelWall2` | the game's | debris only | yes |
| `barricade` | standing | `barricade` | the game's | `barricade_destroyed` | yes |
| `civilianTruck` | standing | `civilianTruck1` | the game's | `civilianTruckDestroyed` | yes |
| `tanker` | standing | `tanker` | none | `tankerDestroyed` | yes |
| `entanglement` | standing | `entanglement` | none; slows those crossing | `entanglementDestroyed` | yes |
| `cisternWagon` | standing | `cisternWagon` | none | `boxCar_destroyed` | yes |
| `radar` | standing | `radarBase2` | none | debris only | yes |
| `defensivePosition` | flat | `defensivePosition` | the game's |  | yes |
| `mortarPit` | flat | `mortarPit` | the game's |  | yes |
| `shellScrape` | flat | `shellScrape` | the game's |  | yes |
| `improvisedTrench` | flat | `improvisedTrench` | the game's |  | yes |
| `rubble` | flat | `achRubbles` | the game's |  | yes |
| `reinforcedWagon` | flat | `trainReinforcedWagon` | the game's |  | yes |
| `flatBed` | flat | `flatBed` | none |  | yes |
| `germanBuilding` | building | `germanBuilding` | its walls |  | yes |
| `mediumGermanBuilding` | building | `mediumGermanBuilding` | its walls |  | yes |
| `cityBlock` | building | `cityBlock` | its walls |  | yes |
| `boxCar` | building | `boxCar` | its walls |  | yes |
| `bunker` | building | `bunker2b` | its walls |  | yes |
| `church` | building | `church` | its walls |  | yes |
| `bigHouse` | building | `bigHouse` | its walls |  | yes |
| `barn` | building | `barn` | its walls |  | yes |
| `farmHouse` | building | `farmHouse` | its walls |  | yes |
| `smallHouse` | building | `smallHouse` | its walls |  | yes |
| `tinyHouse` | building | `tinyHouse` | its walls |  | yes |
| `manor` | building | `manor` | its walls |  | yes |
| `workshop` | building | `workshop` | its walls |  | yes |
| `tent` | building | `tent` | its walls |  | yes |
| `woodBunker` | building | `bunker1` | its walls |  | yes |
| `concreteBunker` | building | `bunker2a` | its walls |  | yes |
| `ruins` | ruin | `ruins1`, `ruins2` | its walls |  | yes |
| `ruinedTower` | ruin | `fortRuined` | its walls |  | yes |
| `rock` | rock | `rock1` to `rock5` | none |  | yes |
| `car` | standing | `car` | 50, either side | `car_destroyed` |  |
| `cart` | standing | `cart` | 50, either side | `crate2_destroyed` |  |
| `bigCart` | standing | `bigCart` | 50, either side | `crate2_destroyed` |  |
| `hayStack` | standing | `hayStack` | 35, either side | `hayStack_destroyed` |  |
| `hayBale` | standing | `hayBale` | none | `hayBale_destroyed` |  |
| `brickStack` | standing | `brickStack` | 40, either side | `crate2_destroyed` |  |
| `woodPile` | standing | `woodPile1` | 50, either side | debris only |  |
| `plankPile` | standing | `plankPile` | 50, either side | debris only |  |
| `obstacle` | standing | `obstacle` | 40, either side | debris only |  |
| `fence1` | standing | `fence1` | 50, either side | `fence1_destroyed` |  |
| `fence2` | standing | `fence2` | 50, either side | `fence2_destroyed` |  |
| `fence3` | standing | `fence3` | 50, either side | `fence3_destroyed` |  |
| `achWall` | standing | `achWall` | 50, either side | `achWallDestroyed` |  |
| `barbWire` | standing | `barbWire` | none; slows those crossing | `barbWireDestroyed` |  |
| `dragonTooth` | standing | `dragonTooth` | none | `dragonTooth_destroyed` |  |
| `crate` | standing | `crate1` to `crate6` | none | `crate1_destroyed` or `crate2_destroyed` |  |
| `barrel` | standing | `barrel1`, `barrel2` | none | `crate2_destroyed` |  |
| `wheelBarrow` | standing | `wheelBarrow` | none | `crate2_destroyed` |  |
| `ammoCrate` | standing | `ammoCrateLargeClosed`, `ammoCrateMedClosed`, `ammoCrateSmallClosed` | none | `crate1_destroyed` |  |
| `bench` | standing | `bench` | none | `bench_destroyed` |  |
| `trench` | flat | `trench` | 76, a box |  |  |
| `prop` | standing | `crate1` | none | `crate1_destroyed` |  |
| `decal` | flat | `dirt1` | none |  |  |

### Variants: other looks for map objects

A `[sprites]` entry can give the map's objects other looks. Each car, building or tree on the map (the game's own and those a `place` list puts down) is drawn with one of them, picked by weight when it first appears and kept in the save:

```toml
[sprites.car]
variants = [
  { file = "props/staff_car.png", destroyed = "props/staff_car_burnt.png" },
  { file = "props/farm_truck.png", weight = 2 },
  { file = "props/delivery_van.png", where = { steps = [10, 30] } },
]

[sprites.church]                     # a building: its floor and roof
weight = 1                           # the game's own church as often as the variant
variants = [{ floor = "props/chapel_floor.png", roof = "props/chapel_roof.png" }]

[sprites.tree3]
variants = [{ file = "props/poplar.png", destroyed = "props/poplar_stump.png" }]
```

| Key | Meaning |
|---|---|
| `variants` | The other looks, a list. |
| `file` | An image file in the mod, drawn at the size of the game's image it stands in for. |
| `floor`, `roof` | A building's, in place of `file`. The entry is named after the building (`church`, `cityBlock`), whose images in the game are `<name>_floor` and `<name>_roof`; one left out stays the game's. |
| `destroyed` | The image it leaves when a blast destroys it, on the wreck the game leaves: for standing objects, trees and buildings. |
| `weight` | On a variant: its chance against the others (1). On the entry: the game's own image's chance against them (0 unless set: every object gets a variant). |
| `where` | A [`where` block](#where-in-the-campaign-where): the Campaign steps and sectors where it can be picked (a sector weight there is its weight, `"always"` picks it). Outside a Campaign it can be picked anywhere. |

The entry's name is the game image the object is drawn with: `car`, `cart`, `hayStack`, `crate3`, `barrel1`, `rock2`, `tree1` to `tree10`, a wreck such as `car_destroyed`, or a building (`barn`, `bigHouse`, `church`, `cityBlock`, `farmHouse`, `manor`, `smallHouse`, `tinyHouse` and the rest). The game's numbered sets keep their own roll, so `crate1` to `crate6` each take a list of their own. A fortified building's floor stays the game's.

An object keeps its pick, so a loaded save shows the same street; a save opened without the mod draws the game's images, and the picks again once the mod is back. If the entry also has `size` or `scale`, those still size the game's own image. Its place (`offset`, `rotate`, `flip` and `draw_size`) is the variants' too, so art drawn another way round than the game's turns as the game's image does; the images a [`place` list](#objects-on-the-map-map-and-place) gives its objects keep their own. A faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds) takes the same keys, for while the faction is active; there a missing file is an error; in `qm.toml` the variant with the missing file is left out.

Needs `map_variants` in `qm_features`: an older QuarterMaster ignores variants in `qm.toml` and leaves a faction with them out.

Lua: [`QM.Map.set_variants`](#map-objects-qmmap). Template: [`placed-objects`](#starting-from-a-template).

## Map objects: `QM.Map`

Put down, find and take away the [objects on the map](#objects-on-the-map-map-and-place) of `place` from Lua:

```lua
local logs = love.graphics.newImage("log_wall.png")

QM.Events.on("battle_start", function()
  if #QM.Map.objects({ placed = "example_mod:wall" }) == 0 then   -- a map kept from the last battle has it
    QM.Map.place("sandBags", 900, 400, { image = logs, image_key = "example_mod:log_wall", cover = 70,
      id = "example_mod:wall" })
  end
end, "example_mod")

QM.Events.on("vehicle_destroyed", function(v)  -- combat_events
  for _, o in ipairs(QM.Map.objects({ near = { v.x, v.y, 120 }, object = "crate" })) do
    QM.Map.remove(o.entry)               -- the crates by a burning vehicle gone
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Map.place(object, x, y, opts)` | One of the game's map objects (`QM.Map.OBJECTS`) at x, y. `opts` takes the keys of a `place` entry (`image`, `destroyed`, `cover`, `aura`, `side`, `size`, `rotation`), where `image` and `destroyed` are an image or a game image's name, plus `image_key` and `destroyed_key` (the names saves keep them under) and `id` (what `objects` finds it by). Returns its entry in the game's list. |
| `QM.Map.place_list(list, ctx)` | A `place` list, as a condition's or `[map]`'s: `ctx` gives `x`, `y` for `click`, `by` (whose fire `squad` follows), `side` and `id`. Returns how many were put down. |
| `QM.Map.objects(filter)` | The objects on the map, or those a filter picks: `object` (a name), `placed` (`true`: put down by QuarterMaster, or the id they were put down with: `"map:<mod id>"`, `"condition:<id>"`, `"ability:<id>"`), `near = { x, y, radius }`, `list`. A list of `{ entry, list }`. |
| `QM.Map.remove(entry)` | An object taken away, with its cover and everything its builder put down with it. |
| `QM.Map.image_name(image, key)` | An image named `key` for saves: an object saved with it draws it again once the mod gives it the same name. |
| `QM.Map.img(entry)` | What draws an object: its own image while it is loaded, the game's otherwise. |
| `QM.Map.footprint(entry, list)` | The box `{ x0, y0, x1, y1 }` an object's image covers as drawn (its size and turn); a building's floors. |
| `QM.Map.turn(entry, quarters)` | Turns an object a quarter round each (1 to 3, clockwise) about the middle of its footprint, with its cover and what its builder put down with it. Odd quarters only for a square one. Returns whether it turned. |
| `QM.Map.occupied()` | What stands on the map now: a list of `{ box, kind, entry }`, `kind` being `"building"` (ruins too), `"road"` or `"object"`. |
| `QM.Map.in_building(x, y)` | Whether a point lies inside a building's footprint on the map now, ruins too. |
| `QM.Map.fits(box, opts)` | Whether a box is clear of what stands on the map, `pad` apart (10 unless set). `roads = true` lets it lie on a road; `objects = false` minds only buildings and roads. |
| `QM.Map.set_variants(name, list, weight)` | [Variants](#variants-other-looks-for-map-objects) for the objects drawn with the game image `name`: each `{ image, destroyed, weight, where }` (a building's `{ floor, roof, ... }`), the images as for `place` with `image_key`, `destroyed_key`, `floor_key`, `roof_key`; `weight` the game's own image's chance (0). A later call for the same name adds to its list. Returns how many were added. |

An image given to `place` is drawn while its name is loaded, so a mod gives its images the same `image_key` every time it runs. Needs `placed_objects` in `qm_features`.

---

# Structures

Walls, windows, doors and cover drawn on the game's buildings and map objects, or on a mod's own images, so sight and cover follow what the picture shows: `structures.toml`, and `QM.Structures` from Lua.

**What they reach:** walls, windows, doors and cover laid over the game's buildings and map objects, or over a mod's own images, as lines, boxes, circles and shapes (`line`, `box`, `circle`, `poly`). Each is a wall, a window, a door, an opening, an obstacle or a patch of cover, which decides whether sight and movement pass (`kind`), with cover for a soldier standing in it, and holds while the building stands, is fortified or is destroyed (`when`).

**What they don't reach:** where buildings stand ([map types](#map-types), [map objects](#map-objects)), and their pictures ([Replacing art and sound](#replacing-art-and-sound-assets)).

**Modes.** Every [game mode](#game-modes).

## Structures: `structures.toml`

In the game, a building is its floors: one or a few cover areas over the whole of it, and a line of sight that goes in one side and out the other is blocked, wherever its windows are. A profile gives a structure parts: walls that block sight, windows and doors that let it through, objects that soldiers walk round, and the ground beside them where a soldier takes cover. Profiles go in `structures.toml` at the mod's root, keyed by the image the structure is drawn with:

```toml
#:schema https://gamiseus.github.io/schemas/structures.schema.json

# The game's church: stone walls with windows and a door in them, and the altar and a pew to hide behind.
[church]
floor_cover = 40

[[church.zones]]
name = "north wall"
kind = "wall"
line = [[-300, -115.5], [414, -115.5]]
thickness = 12

[[church.zones]]
name = "north window"
kind = "window"
line = [[22, -115.5], [81, -115.5]]
thickness = 14

# Cover is where a soldier stands: inside, under the window, against shooters outside.
[[church.zones]]
name = "under the north window"
line = [[22, -94.5], [81, -94.5]]
thickness = 30
cover = 60
facing = "out"

[[church.zones]]
name = "east wall"
kind = "wall"
line = [[406.5, -121], [406.5, 181]]
thickness = 16

[[church.zones]]
name = "east door"
kind = "door"
line = [[406.5, 10], [406.5, 70]]
thickness = 18

# The altar and a pew are obstacles: seen over, walked round. Their cover lies beside them.
[[church.zones]]
name = "altar"
kind = "obstacle"
box = [-349, -24, -289, 77]

[[church.zones]]
name = "behind the altar"
line = [[-274, -24], [-274, 77]]
thickness = 30
cover = 65
facing = "right"

[[church.zones]]
name = "pew"
kind = "obstacle"
line = [[-180, -84], [-163, 13]]
thickness = 33

[[church.zones]]
name = "east of the pew"
line = [[-149, -89.5], [-132, 7.5]]
thickness = 30
cover = 55
facing = "right"

[[church.zones]]
name = "west of the pew"
line = [[-211, -78.5], [-194, 18.5]]
thickness = 30
cover = 55
facing = "left"

# The game's ruins: a broken wall that blocks nothing, with cover on either side of it.
[[ruins1.zones]]
name = "outside the north wall"
line = [[-95, -110], [95, -110]]
thickness = 30
cover = 50
facing = "right"

[[ruins1.zones]]
name = "inside the north wall"
line = [[-95, -58], [95, -58]]
thickness = 30
cover = 50
facing = "left"
```

The points are in the picture's frame: the game's pixels at size 10, with 0, 0 the middle of the image and y going down. A building's frame is its floor image (`church_floor`). The zones turn and scale with the object on the map, as the game draws it. The [Mod Engine's Structures view](#structures-drawing-walls-and-cover) draws them on the picture, so you rarely type a point.

| Key | Meaning |
|---|---|
| `[<key>]` | One profile. The key is the image the structure is drawn with: a building's name (`church`, `smallHouse`), a map object's image (`sandBags`, `ruins1`), a file of the mod's own (`"props/hut.png"`, quoted, as `place` and [variants](#variants-other-looks-for-map-objects) draw it), or another mod's (`"other_mod:props/hut.png"`). |
| `floor_cover` | A building's floors' cover where no zone decides: one number, or `{ standing = 40, fortified = 80 }`. Unset, the game's (75 once fortified). |
| `[[<key>.zones]]` | The parts, in order: [zones](#zones-walls-windows-doors-and-cover). |

A profile in force is the last loaded mod's: two mods can share one `structures.toml` of the game's buildings, and a later mod replaces a profile by its key. Movement is not enforced by the game's soldiers; a mod that moves soldiers asks `QM.Structures.crosses` with `"move"`.

QuarterMaster changes nothing in the game until a loaded mod has a profile that needs it: the sight hook only for zones that block sight or a building with windows, the cover areas and the roll only for zones with cover or `resist`. The game's own functions always run.

Needs `structures` in `qm_features`. A `structures.toml` mistake leaves out only its profile, with the reason in the log. A mod can be only `mod.json` and `structures.toml`.

Lua: [`QM.Structures`](#structures-qmstructures), and the event `structures_changed`. Template: [`structures`](#starting-from-a-template).

### Zones: walls, windows, doors and cover

A zone has one shape:

| Shape | Written |
|---|---|
| `line` | `[[x1, y1], [x2, y2]]`, `thickness` wide (8 unless set): a wall, a window, a door. |
| `box` | `[x1, y1, x2, y2]`, two corners. |
| `circle` | `[x, y, radius]`. |
| `poly` | Three or more points: `[[x, y], [x, y], [x, y]]`. |

And what it does:

| Key | Meaning |
|---|---|
| `kind` | `wall` (blocks sight and movement), `window` (sight passes, movement doesn't), `door` (both pass), `closed_door` (movement passes, sight doesn't), `opening` (a gap: both pass), `obstacle` (a low object such as a pew, sandbags or a crate: sight passes, movement doesn't) or `cover` (ground a soldier stands on: both always pass; the default). A window, door or opening over a wall lets through the wall what it lets through. |
| `sight`, `move` | `true` or `false`: what passes, over the kind's. A door with `sight = false` is shut. Not on a `cover` zone. |
| `cover` | Cover for a soldier standing in the zone, 0 to 100, as the game's own cover areas: a hit is stopped when a roll of 1 to 100 is below the cover less the shooter's penetration. Only on a zone soldiers can stand in: a `cover` zone, a door or an opening. |
| `facing` | Which shooters the cover holds against: `all` (the default), `out` (shooters on its outer side, away from the object's middle; across it, for a line), `in` (on its inner side), and for a line `left` or `right` (shooters on that side, looking from its first point to its second). |
| `resist` | Taken off the shooter's penetration for a soldier standing in the zone, 0 to 100, but never below none: cover behind a stone wall that rifle rounds don't go through. Only where `cover` may be. |
| `when` | The states it holds in: `"standing"`, `"fortified"`, `"destroyed"`, or a list. Standing and fortified unless set. |
| `name` | A name to tell it by, in the Mod Engine and in Lua. |

### Sight, cover and wrecks

**Sight.** A line of sight that crosses a zone sight doesn't pass is blocked; a zone holding the soldier at either end doesn't count, so a soldier at a wall sees past it. A window, door or opening drawn over a wall of the same profile is a gap in it for what it lets through: draw the whole wall, then the windows and doors over it. A building with a profile that has windows, doors, openings or walls is no longer blocked by its floors: its zones decide.

A [map type](#map-types-map_types) turns a building with doors so one faces a street or an alley.

**Cover.** Cover is the ground a soldier stands on, so draw it beside what gives it: a strip along each side of a pew or a broken wall, facing it (`left` or `right` of the strip, toward the object), or a strip inside a window, facing `out`. A zone soldiers can't walk into (a wall, a window, an obstacle, anything with `move = false`) gives none, and a `cover` zone always lets sight and movement pass. A soldier's cover comes from the first area that holds him, as in the game: a profile's zones come first, in the order written, then the game's own areas (a building's floors, sandbags). A zone holds a soldier inside its own shape, so a slanted strip covers only the strip. A zone facing away from a shooter is passed over for that shot.

**Wrecks.** When a building is destroyed, its zones with `when = "destroyed"` hold over the wreck it leaves, unless the wreck has a profile of its own (`church_destroyed`). A map object's wreck works the same way. A ruin's broken walls can block nothing: leave the wall out and draw `cover` zones on either side of it.

## Structures: `QM.Structures`

The [profiles](#structures-structurestoml) from Lua, and the zones on the map:

```lua
QM.Structures.define("example_mod:props/hut.png", {
  zones = {
    { kind = "wall", box = { -30, -30, 30, 30 } },
    { kind = "door", line = { { -30, 0 }, { -30, 12 } }, thickness = 10 },
  },
}, "example_mod")

QM.Events.on("structures_changed", function()
  local walls = QM.Structures.zones({ blocks = "sight", key = "church" })
  print("[Example Mod] church walls on the map: " .. #walls)
end, "example_mod")

-- A sniper's view: the first wall in the way, and where.
local function blocked(a, b)
  local zone, x, y = QM.Structures.crosses(a.x, a.y, b.x, b.y, "sight")
  return zone ~= nil, x, y
end
```

| Function | Does |
|---|---|
| `QM.Structures.define(key, profile, owner)` | A profile as `structures.toml` takes it (the zones a list, the shapes as tables), or `nil` to take one away. `owner` is the mod's id. |
| `QM.Structures.profile(key)` | The profile in force for a key, or `nil`. |
| `QM.Structures.keys(owner)` | The keys of the profiles in force, sorted; with `owner` (a mod's id), only that mod's, its `structures.toml` included. With `profile` and `define`, a mod can take its own profiles away (an option to play without them) and put them back. Needs QuarterMaster 2.4.1 (`min_qm`). |
| `QM.Structures.zones(filter)` | The zones on the map now, in the world's coordinates. A filter picks: `key`, `blocks = "sight"` or `"move"`, `cover = true`, `near = { x, y, radius }`. |
| `QM.Structures.crosses(x1, y1, x2, y2, what)` | The first zone on the line that blocks `"sight"` or `"move"`, and the x and y where the line meets it; `nil` when clear. Zones holding either end don't count. |
| `QM.Structures.at(x, y)` | The zones holding a point. |
| `QM.Structures.doors(entry, list)` | An object's doors (its `door`, `closed_door` and `opening` zones) on the map: a list of `{ x, y, nx, ny, name }`, `nx`, `ny` pointing out of the building. `list` is `"buildings"` unless set. |
| `QM.Structures.changed()` | A count that goes up each time the zones are matched to the map again. |
| `QM.Structures.rebuild()` | Match the profiles to the map now, after a mod moved or added objects itself. |

A zone on the map has `key`, `object` (the game's entry), `state`, `name`, `kind`, `sight`, `move`, `cover`, `resist`, `facing`, `shape`, its outline (`pts`, or `cx`, `cy` and `r` for a circle; a line also has `line`), and the box round it (`minx`, `miny`, `maxx`, `maxy`).

The zones are matched to the map as it changes (a building put down, fortified or destroyed), no more than five times a second; `structures_changed` fires each time. Needs `structures` in `qm_features`.

---

# Civilians

People of neither side on the battle map: `[[civilians]]` in `qm.toml`, and `QM.Civilians` from Lua.

**What they reach:** groups of people of neither side, by count and chance: their looks, speed and health, how they wander, take fright and lie down, hidden fighters who turn into enemy soldiers, and what killing one costs (`count`, `looks`, `stray`, `scared`, `hidden`, `penalty`).

**What they don't reach:** a side. Civilians don't fight; a hidden fighter who shows himself becomes one of the enemy's soldiers, which [buffs](#buffs-and-perks) and [weapon pools](#loot-and-weapon-pools) then reach.

**Modes.** Every battle, in every [game mode](#game-modes). An entry with `where` comes only in the Campaign.

## Civilians: `[[civilians]]`

The game has no civilians: its only bystanders are a few animals. `[[civilians]]` puts people of neither side on the battle map. They are drawn as the game's soldiers are, with fewer frames; what sets them apart is what they do. They stand and wander in and around the buildings, run from gunfire and blasts, drop when it is close, burn in fire, and can be hit by stray shots and explosions. Each entry is a group, with its own number, battles and looks:

```toml
# Townspeople, in every battle.
[[civilians]]
count = [6, 10]                         # how many each battle
spawn = "houses"                        # in and around the map's buildings
looks = [
  { id = "man", folder = "civilians/man", weight = 2 },
  { id = "woman", folder = "civilians/woman" },
]
penalty = { xp = 10 }                   # taken from the soldier who kills one

# In the Aachen battles, a few more; some of them fighters in hiding.
[[civilians]]
where = { sectors = ["aachen"] }
count = 4
looks = [{ id = "man", folder = "civilians/man" }]
hidden = { unit = "volks", chance = 25, range = 200 }
```

| Key | Meaning |
|---|---|
| `count` | How many each battle: a number, or `[min, max]` drawn each battle. 8 unless set. |
| `chance` | The chance in 100 that the group comes at all, each battle it may: 100 unless set. A crowd at 30 that comes on top of a smaller group in every battle makes some battles busy and most quiet. |
| `where` | The Campaign battles they are in, a [`where` block](#where-in-the-campaign-where). An entry with `where` is the Campaign's only; one without it is in every battle, Classic's too. |
| `spawn` | Where they start: `houses` (unless set) puts most inside the map's buildings (houses, churches, city blocks, workshops and ruins) and the rest close around them, or anywhere on a map without buildings; `anywhere` spreads them over the map ahead of the start line. |
| `looks` | How they are drawn: each civilian takes one look, by `weight` (1 unless set). A look has an `id` (its name, unique in the entry), a `folder` of frames, and `frames` for single frames from anywhere in the mod, ahead of the folder's. |
| `scale` | How big they are drawn against the game's soldiers: 1 unless set (0.8 for children, say). |
| `speed` | Walking speed in game pixels a second: 30 unless set, as the game's animals walk. A scared one runs at three times it. |
| `health` | 100 unless set. A stray bullet takes 26 to 60. |
| `stray` | The chance in 100 that a missed shot passing close to one hits the first on its line: 30 unless set, and 0 is never. |
| `penalty` | `{ xp }`: experience taken from the soldier who kills one. |
| `hidden` | `{ unit, class, chance, range }`: enemy fighters among them, below. |

**Frames.** A look's folder is a unit's folder with fewer frames, named as the game's soldier frames and drawn as they are: each is shown at the size of the game's frame of that name, so art made for a soldier fits a civilian, at 2x too (see [Unit art](#unit-art-unitsunit)).

| Frame | When | Without it |
|---|---|---|
| `idle` | Standing, and walking, as soldiers walk in theirs | needed |
| `scared` | Running from gunfire or a blast; shown at `idle`'s size | runs in `idle` |
| `pinned` | Down for 3 to 5 seconds when gunfire or a blast comes within 100 | does not drop |
| `dead` | Dead | lies down in `idle` |
| `deadBBQ` | Burnt to death | the soldiers' own |
| `buringMan1` to `buringMan4` | Burning (the game's own spelling) | the soldiers' own |

The living cast the soldiers' shadow. `qm lint` names a missing `scared` or `dead` frame.

**What they do.**

- **Wander and flee.** Each wanders a little way from where it started, stopping now and then. Gunfire near one (a shot at a soldier within 150 of it, or fired from within 75) or a blast within 300 makes it run the other way for 6 to 10 seconds. Soldiers never aim at them.
- **Stray shots.** A missed shot, from a soldier or a vehicle's machine gun, flies on past its target: the first civilian close to its line, up to 150 past the target, is hit by the entry's `stray` chance.
- **Explosions** hurt them as they hurt the game's animals, where they can see the blast: within half its blast radius killed, within its fragments' reach up to its fragment damage, and twice as far a third of that; an artillery air burst hurts each one within 300 by up to 35.
- **Fire** burns them as it burns the game's soldiers: once a second a fire hurts those in its reach and may set them alight, and a flamethrower's flame sets alight those in its cone within 300. A burning one runs about until it dies, as the soldiers' burnt body; a body in a fire burns too. Those near a fire run from it.
- **The dead** lie where they fell until the next map. The soldier whose shot, explosion or flame kills one loses the `penalty` from his experience, shown over his head; a blast or fire with no soldier behind it, such as a mine's, costs no one.

**Hidden fighters.** With `hidden`, each civilian of the entry is a fighter by `chance` in 100. He looks and acts as the others do until one of your soldiers comes within `range` (250 unless set): then, once a second, he may show himself (one chance in four), and an enemy soldier of `unit` (`base` unless set; the units of [`[[waves]]`](#the-enemys-waves-waves)) with `class` (`gunner` or `sniper`) stands where he was. One killed before he shows himself costs no `penalty`.

**Battles and saves.** The groups come as each battle starts, in Classic and the Campaign. They are kept in the save: a battle loaded comes back with its civilians where they were. A save loads without QuarterMaster too, with no civilians.

**Factions.** A `faction.toml` of either side can have `[[civilians]]`, with its own frames; they come while the faction is played, with any mod's.

**Events.** [`civilian_hit`, `civilian_killed` and `civilian_revealed`](#game-events-qmevents) tell Lua when one is hit, killed or shows himself, and who did it. [`QM.Civilians`](#civilians-qmcivilians) puts one down, hurts or scares them, and lists them. Needs `civilians` in `qm_features`.

Template: [`civilians`](#starting-from-a-template).

## Civilians: `QM.Civilians`

The [civilians](#civilians-civilians) on the map, and the groups of every mod and faction:

```lua
-- A tally: each civilian your soldiers kill counts against the battle.
local score = 0
QM.Events.on("battle_start", function() score = 0 end, "example_mod")
QM.Events.on("civilian_killed", function(c, by)
  if by and by.faction == "allied" and not c.hidden then
    score = score + 1
    if score == 3 then QM.Civilians.scare(by.x, by.y, 600) end
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Civilians.list()` | Those on the map, the dead too: each a table with `x`, `y`, `health`, `look` (its look's id), `dead`, `burn` (on fire), `bbq` (burnt), `hidden` (a fighter not yet shown) and `gone` (a fighter who has shown himself). |
| `QM.Civilians.spawn(x, y[, owner[, look]])` | One more at x, y, of the first group of `owner` (a mod or faction id; any group unless given), with the look of that id or one by weight. Returns it, or `nil`. |
| `QM.Civilians.hurt(c, amount[, by])` | Takes `amount` health from one, as a hit from `by` (a soldier or vehicle) would. |
| `QM.Civilians.scare(x, y[, radius])` | Sends those within `radius` (300 unless given) running from x, y; those within 100 with a `pinned` frame drop first. |
| `QM.Civilians.burn(c[, by])` | Sets one on fire, as a flame from `by` (a soldier) would. |
| `QM.Civilians.reveal(c)` | Makes a hidden fighter show himself now. Returns the enemy soldier. |
| `QM.Civilians.add(owner, list)` | More groups, written as `[[civilians]]` entries, each look's `frames` given as images or the names of the game's images, one a frame. |
| `QM.Civilians.groups` | Every group. |

Needs `civilians` in `qm_features`.

---

<!-- group: Faction mods -->

# Faction mods (`faction.toml`)

A faction mod puts a different army on one side of the game: one data file, `faction.toml`, plus art and sound, and no code. Faction support is built into QuarterMaster, so players need nothing else installed.

This page covers a faction's file, its names and text, and how it works with the game and other mods. The pages after it cover its [art and sound](#faction-art-and-sound) and its [vehicles and weapons](#faction-vehicles-and-weapons). Its [weapon behaviour](#weapon-behaviour) and [classes and skills](#classes-and-skills) are with the weapons and the soldiers, as `QM.Weapons` and `QM.Skills` give the same to any mod.

## The idea

The game marks every unit `allied` or `axis` and checks that in hundreds of places, so a faction **takes over** a side instead of adding a third one. Your soldiers are still "allied" to the game; only what is attached to them changes: frames, weapons, classes, names, voices, text and vehicle skins. So every rule in the game keeps working for your army, anything you leave out stays vanilla (so you can build a faction a piece at a time), and turning the mod off gives the vanilla game back, saves included.

## Starting one

```bash
qm new example_army "Example Army" --template faction
```

This makes the smallest faction: a `faction.toml` that takes over the Allied side with a new name. Each other part of a faction has a template of its own, and the Mod Engine's **Add example** adds one to your faction (see [Starting from a template](#starting-from-a-template)). Check your work at any time:

```bash
qm faction check ExampleArmy
```

It reports errors (the faction won't load until they are fixed), warnings, and which frames still show vanilla art. `qm lint ExampleArmy` runs the same checks along with its other checks. In the game, the log has a line like `[QM][Faction] Example Army replaces the Allies: 64 frames, 3 weapons, 2 classes`.

## The smallest faction

```toml
schema = 1
id = "example_army"          # lowercase letters, digits, underscores; stored in saves
name = "Example Army"
replaces = "allied"          # or "axis"
side_name = "Example"        # optional: the word the game uses for the side
```

That is a complete, valid faction that changes nothing. Each section you add changes one thing. All paths are relative to the mod folder.

The pages that follow write a side's keys at the top level, as here. A file for both sides puts each side in a `[[faction]]` block instead, with `faction.` in front of that side's tables: see [Both sides in one file](#both-sides-in-one-file).

Template: [`faction-minimal`](#starting-from-a-template).

## Both sides in one file

One `faction.toml` can hold both sides of the game. Each side is a `[[faction]]` block with its own `id`, `name` and `replaces`, and what the two sides share goes at the top level, above the blocks:

```toml
schema = 1

[[weapons]]                             # shared, at the top: weapons, ordnance, images, text ...
tag = "example_axis_rifle"
based_on = "g43"
name = "Example Axis Rifle"
top_sprite = "weapons/example_axis_rifle_top.png"
side_sprite = "weapons/example_axis_rifle_side.png"

[[ordnance]]
id = "example_grenade"
sprite = "grenades/example_grenade.png"
explosion = "faust"
impact = true
speed = 450                             # slower than the game's contact grenade (600)
replaces = "contact_frag"               # every side the file holds throws it

[[faction]]                             # the Allied side
id = "example_war"                      # stored in saves; also names what both sides share
name = "Example War"
replaces = "allied"
side_name = "Example"

[[faction.vehicles]]                    # this block's own: under it, with faction. in front
reskin = "m20"
husk = "vehicles/example_wreck.png"     # its own wreck (without it, the game leaves the Greyhound's)

[[faction]]                             # the German side
id = "example_war_axis"
name = "Example War Axis"
replaces = "axis"
side_name = "Axis"
spawn_swap = { g43 = "example_axis_rifle" }

[faction.names]
last = ["Brandt", "Vogel", "Keller"]

[[faction.vehicles]]
reskin = "panzer4"
name = "Example Tank"
```

- **A block** holds who its side is (`id`, `name`, `replaces`, `side_name`, `description`) and that side's own keys: `units`, `spawn_swap`, `names`, `voices`, `vehicles`, `vehicle_variants` and `ranks`, and on the Allied side also `classes`, `[[skills]]` and `[intro]`. Write its tables with `faction.` in front, such as `[faction.units.base]`, `[faction.names]` and `[[faction.vehicles]]`: each belongs to the `[[faction]]` block above it.
- **Shared, at the top level:** `[[weapons]]`, `[weapon_kinds]`, `[buffs]`, `[perks]`, `[abilities]`, `[conditions]`, `[resources]`, `[pools]`, `[[explosions]]`, `[[ordnance]]` (with its reskins), `[sprites]`, `[sounds]`, `[text]`, `[strings]` and `[hooks]`. Inside a block, `qm faction check` says to move them. Weapon tags, ordnance and images belong to the whole game, so a weapon goes to one side through that side's [`spawn_swap`](#swapping-a-weapon-everywhere-spawn_swap).
- **The file's once:** `[campaign]`, `[[waves]]` and `[[civilians]]` go at the top level or in a block, but only once. The Campaign's maps are used by the Allied side and the waves by the German side, wherever they are written.
- **Ids:** a side's `id` is what a save stores for that side and what a profile picks. The first block's `id` also names what both sides share (a new perk is `<that id>:<key>`), so keep the blocks in the same order once the mod is out.
- **Ordnance:** `replaces` stands in for the game's ordnance on every side the file holds (both, here); `sides` picks which.
- **Picking:** the two sides are picked separately, so a player can run this mod's Germans with another mod's Allies. The shared part comes along with whichever side, or sides, run, except what belongs to the side that doesn't. With only one side running, the other side's weapon pools stay out (`allied`, `allied_sniper`, `grunt`, `para`, `resistance` and `smg` are the Allies'; `axis` and `axis_crew` the Germans'), weapons added by `loot_side` included. With the Allies out, each `[[ordnance]]` entry's `skill` stays out too, as the class skills are the Allies'; the ordnance itself is kept. QuarterMaster's log names what it left out.
- **Hooks:** the hooks file loads once, and `on_enable` is called for each side that runs.
- **Messages:** `qm faction check` names the second block's keys with its side, such as `axis.ranks.sarge`.

A file for one side can be one `[[faction]]` block, or the short form the other pages show: that side's `id`, `name`, `replaces` and keys at the top level, with no block. Blocks need `faction_blocks` in `qm_features`.

**The older form.** Before blocks, the top level was the side the file `replaces` and an `[allied]` or `[axis]` table was the other side. Files written that way still load. The table takes the same keys as a block, but not `replaces`; its `id` needs `faction_blocks`, and without one the side shares the file's `id`. That form needs `faction_sides` in `qm_features`, and a file uses one form or the other.

Template: [`faction-both-sides`](#starting-from-a-template).

## Names: `[names]`

The simplest section: a list of surnames.

```toml
[names]
last = ["Smith", "Jones", "Brown"]
```

Everything it can hold:

```toml
[names]
last_file = "names/last.txt"       # one name per line; # starts a comment
first_file = "names/first.txt"
format = "full"                    # "Alex Smith"; the default "initial" gives "A. Smith"
vehicles = ["Old Faithful", "Lucky Seven"]     # vehicle call signs
french = { last = ["Martin", "Bernard"] }      # names for the french unit
units = { grunt = { last = ["Hill", "Ward"] } }  # a unit's own: the soldiers a truck drops
```

`units` gives a unit its own names, in the same keys: `grunt` (the soldiers a truck drops, and the crew who leave a knocked-out vehicle), `para`, and `french` (the same as `french` above). Other units take `[names]` itself.

`first` and `last` suit short lists, `first_file` and `last_file` long ones. On the Axis side the soldier names go to the German commander, because vanilla German soldiers have no names.

Template: [`faction-names-text`](#starting-from-a-template).

## Text: `[text]`

Any game string, by its name in the game's `includes/localisation.lua`:

```toml
[text]
mouseOverRifleSpec = "Rifleman, the backbone of the Example Army"
```

Text written into the game's code instead (sector names, "DDAY +") is replaced with [`[strings]`](#text-written-into-the-code-strings), which a faction takes too.

## The opening: `[intro]`

The words of the game's opening: the date and unit over the landing (or on black as the first battle starts, when it is on [another map](#campaign-maps-campaign)), lines of your own on the first screen, and the war's years.

```toml
[intro]
date = "March 3, 1945"                    # over the landing
unit = "1st Platoon, Example Army"        # under the date
lines = ["Example Army loaded!"]          # on the first screen
years = [1945]                            # on the fallen and the memorial, for the game's 1944 and 1945
```

| Key | Meaning |
|---|---|
| `date` | The date over the landing; the game's is "June 6, 1944". The Allies' only. |
| `unit` | The line under the date; the game's is "Company C, 116th Regiment, 29th div". The Allies' only. |
| `lines` | Lines on the first screen, under "URB and the MNB community presents", fading in with it. About four fit. Either side; with two factions, the Allied faction's lines come first. |
| `years` | The war's years, in place of the game's 1944 and 1945 where a fallen soldier's years show ("A. Smith, 1922 - 1944" over him, and in the memorial): `[1945]`, or two such as `[1944, 1945]` for the second from the late sectors on, where the game turns to 1945 over a fallen soldier (its memorial always shows 1944). His age is kept. The Allies' only. |

Needs `faction_intro` in `qm_features`.

## Ranks: `[ranks]`

The rank names the game writes before a soldier's name (also on the memorial and among a battle's best soldiers), and what a promotion gives:

```toml
[ranks]
soldier = ["Private", "Lance Corporal", "Corporal", "Sergeant"]   # ranks 0 to 3
officer = ["Second Lieutenant", "Lieutenant", "Captain", "Major"]
recruit = "Recruit"                       # a soldier with no rank yet
sarge = "Top"                             # the Sarge's title
promotion_skill = [5, 5, 5]               # skill gained at promotion to ranks 1, 2 and 3
```

| Key | Meaning |
|---|---|
| `soldier` | Ranks 0 to 3; the game's are Private, Private First Class, Corporal and Sergeant. New soldiers start at rank 0, and each promotion is one rank up. |
| `officer` | The officer's ranks 0 to 3; the game's are Second Lieutenant, First Lieutenant, Captain and Major. |
| `recruit`, `cadet` | A soldier, or an officer, with no rank yet (the game's Recruit and Cadet). The first of the list unless set. |
| `sarge` | The Sarge's title. With it the hero unit takes the title as his name, and the game's lines and texts about him use it too ("HEADS UP, SARGE IN THE AO!!", the Call Sarge button, the Mentor perk). A Sarge from an earlier save still counts as the one Sarge. The Allies' only. |
| `promotion_skill` | The combat skill gained at each promotion, to rank 1, 2 and 3; the game's are 5, 10 and 15. A class's own bonus at a promotion (the Sniper's, for one) is unchanged. The Allies' only. |

A shorter list changes the first ranks or promotions and leaves the rest as the game's. The promote buttons are game text (`rankText_1` to `rankText_3` in `[text]`), and the rank badges are images (`rank_0` to `rank_3` for soldiers, `rank_4` to `rank_7` for officers, in `[sprites]`).

Needs `ranks` in `qm_features`, and `promotion_skill` for that key.

Template: [`faction-names-text`](#starting-from-a-template).

## Game data in a faction

A `faction.toml` takes the [game-data tables](#game-data-qmtoml) of `qm.toml`: [`[buffs]`](#buffs-buffs), [`[perks]`](#perks-perks), [`[abilities]`](#commander-abilities-abilities), [`[conditions]`](#battle-conditions-conditions), [`[campaign]`](#campaign-maps-campaign), [`[[waves]]`](#the-enemys-waves-waves), [`[[civilians]]`](#civilians-civilians), [`[[ordnance]]` and `[[explosions]]`](#ordnance-ordnance-and-explosions), [`[pools]`](#random-pools) and [vehicles' numbers](#numbers-glancing-blows-and-swaps). The keys and feature names are the same. What differs:

- **Only while it is active.** A faction's tables apply while it is picked for its side, and turn off with it.
- **Names.** A new buff, perk, ability, condition or ordnance is `<faction id>:<key>` in Lua, in place of the mod id. The faction's own tables name them by their key.
- **Icons and images** are files, relative to the mod folder; no `icon_files` is needed.
- **Its side.** Perks, abilities, conditions and Campaign maps are the Allied player's, so an Axis faction's are never used, and neither are its class skills. An ordnance entry's `replaces` without `sides` stands in on the sides the faction holds: its own, and the other one too when the file has [both sides](#both-sides-in-one-file).
- **It wins its side.** On the side it holds, a faction's stand-in for one of the game's grenades or fire support wins over another mod's `qm.toml`, whatever the load order. A side the faction doesn't hold, such as the Germans' contact grenade from an Allied faction, takes its stand-in only while no other mod's faction holds that side.
- **More places give buffs:** the faction's weapons and kinds, classes and skills ([Buffs from classes and skills](#buffs-from-classes-and-skills)). A buff can use [QuarterMaster's numbers](#quartermasters-buff-numbers), such as `plates` for body armour, and be [held by a unit or rank, or given as an aura](#auras-unit-and-rank-buffs): a unit's armour, a squad leader's steadiness.
- **Abilities** can [reveal the enemy, heal, send soldiers and be limited per battle](#reveal-heal-reinforcements-and-uses): reinforcements of the faction's own units, an aid station twice a battle.
- **Conditions** can [change the game's numbers, draw the battle dark and refuse call-ins](#game-numbers-darkness-and-blocks), for a faction's own weather.
- **Conditions and abilities** can [put objects on the map](#objects-on-the-map-map-and-place) with `place`: a faction's own barriers at the front, or a wall where the player clicks, drawn with the faction's images. `[map]` is `qm.toml`'s alone.
- **Conditions** can give the squad an [objective](#objectives-what-the-squad-has-to-do): a faction's own raids, rescues and holding actions, its marker drawn with the faction's image.
- **`[[waves]]`** are the enemy's, so an Axis faction's [waves](#the-enemys-waves-waves) come ahead of the mods' (its own soldiers by Classic wave and by Campaign sector, in the faction's art) and an Allied faction's are never used.
- **`[[civilians]]`** come while the faction is played, on either side, drawn with the faction's own frames: [Civilians](#civilians-civilians).
- **`[resources]`** are kept by soldiers of the faction's own side unless an entry sets `side`, and are `<faction id>:<key>` in Lua: [Resources](#resources-resources). Its skills, weapons, abilities and buffs name them by their key.
- **`[sprites]`** can give the map's cars, buildings and trees [other looks](#variants-other-looks-for-map-objects) with `variants`, while the faction is active.
- **[Map types](#map-types-map_types)** are `qm.toml`'s alone; a faction's `[campaign]` entries can name a mod's map type as their `builder`.
- **Grenade reskins** are a faction's alone: [Reskinning the game's grenades](#reskinning-the-games-grenades).

The feature names: `ordnance` for `[[ordnance]]` (not `ordnance_tables`), and `ordnance_replaces` for `replaces`. The keys from QuarterMaster 2.2.0 (`replaces_frag`, `replaces_rifle_grenade`, `replaces_mortar`, `replaces_artillery`, `replaces_bombing`, `replaces_strafing` and `replaces_drop` = `true`) still work in a faction: each is read as `replaces` with that one name (`replaces_mortar = true` is `replaces = "mortar"`).

### Buffs from classes and skills

A weapon or kind, a class and a skill can each carry a `buff`:

```toml
[classes.rifle]
buff = { skill_bonus = 5 }              # held by every rifleman; a table is a buff of its own

[buffs.inspired]
like = "rally"                          # the game's rally: 10 seconds, no pinning
name = "Inspired"                       # shown when it runs out: "Inspired elapsed"
time = 20
damage_resist = 10
stack = false                           # given again, it starts over

[[skills]]
class = "medic"
slot = 5
name = "Inspire"
description = "allies near him take less damage"
buff = "inspired"
buff_radius = 150                       # every Allied soldier within 150 of him
unlock = 4
```

- **A weapon or kind**, `buff`: held while the weapon is in his hands, gone when he changes guns (`buff = { penetration = 35 }` takes 35 points off the chance the target's cover stops the weapon's shots). A behaviour key, so `QM.Weapons` sets it too.
- **A class**, `buff` in `[classes.<slot>]`: held by every soldier of the class.
- **A skill**, `buff` on a `[[skills]]` entry: given when it is clicked. With `buff_radius`, every soldier within that distance gets it, the soldier himself included, and `buff_targets` picks which ones: `"allies"` (the default), `"enemies"` (a debuff: give them a buff with numbers below 0) or `"all"`.

Template: [`faction-classes`](#starting-from-a-template).

## Code: `[hooks]`

For anything the data can't express, point at a Lua file:

```toml
[hooks]
lua = "hooks.lua"
```

```lua
-- hooks.lua returns a table with any of these four functions.
local H = {}

function H.on_enable(faction)                    -- after the faction is applied, once per side it holds
  print(faction.name .. " is active")
end

function H.on_soldier_created(dude, unit, side)  -- unit is "base", "sarge", ... (the units table of Unit art)
  if unit == "base" then dude.speed = dude.speed + 5 end
end

function H.on_weapon_created(weapon, tag)        -- after every weapon is built
end

function H.on_vehicle_created(vehicle, tag, side) -- every vehicle of its side, once its numbers are set
  if tag == "sherman" then vehicle.smoke = vehicle.smoke + 2 end
end

return H
```

A faction mod can also carry an ordinary `qm.toml` beside its `faction.toml` for changes beyond these hooks ([Changing game code](#changing-game-code-qmtoml)).

For kills, deaths, promotions and battle results, `hooks.lua` can listen with [`QM.Events.on`](#kills-promotions-and-battle-results) as any mod does.

Template: [`faction-hooks`](#starting-from-a-template).

## Reading the active faction from another mod

While a faction is active, the global `QMFactions` describes it:

```lua
local army = QMFactions and QMFactions.get("allied")
if army then
  print(army.name)           -- "Example Army"; also army.id, army.side_name, army.replaces, army.mod_id
end

local w = QMFactions and QMFactions.weapon("example_smg")   -- { tag, mode, based_on, faction } or nil
local n = QMFactions and QMFactions.vehicle_name("sherman") -- "Example Tank" or nil
```

`QMFactions` exists only while at least one faction is active, so test for it first.

Template: [`faction-reader`](#starting-from-a-template).

## Players, profiles and saves

- **One faction per side.** When a profile enables two factions for one side, the launcher's Assets view lets the player pick which runs; without a pick, the higher `load_priority` wins and the log names the other. A pick stays put when the load order changes. One Allied and one Axis faction together is fine, and the two sides of a [two-sided file](#both-sides-in-one-file) are picked separately.
- **A player can give a file back.** In the Assets view a player can choose another mod's file, or the game's own, over a faction's image, sound or voice line. The faction leaves that one alone and the rest of it still applies.
- **Faction art survives a reload.** The game gets the faction's version when it loads the same file again later.
- **A faction can keep values of its own** in the save with [`QM.Save`](#mod-data-in-the-save-qmsave), from its [`[hooks]`](#code-hooks) code.
- **Saves follow the faction.** When a save loads with the faction active, a weapon its side holds whose tag `spawn_swap` maps becomes the swap's weapon, and a weapon the faction defines takes its current numbers, so a change to the faction reaches a Campaign in progress.
- **Saves stay loadable.** A save remembers its faction. Loaded without it, it gets the vanilla class unlocks back, and weapons the game doesn't know become their base weapon (a weapon `based_on = "m3"` becomes an M3). A weapon another loaded mod adds is left alone.
- The launcher's mod list shows a faction mod as "Replaces the Allies", "Replaces the Germans", or "Replaces the Allies and the Germans".

## What a faction can't do

A third side, new class slots, new vehicle types (a vehicle with behaviour of its own), and the German side's spawn roles. Later schema versions may add some; `schema = 1` files will keep working.

**Modes.** A faction holds in every [game mode](#game-modes): the Campaign's squad, Classic's soldiers and reinforcements, and the enemy's waves all come from the game's own soldier makers (`createAlliedSoldier`, `spawnAxisTroops`), so what a faction changes reaches them all. Its classes and skills and its battle conditions come only in the Campaign. A `where` block decides only in the Campaign: a condition, a `place` entry or a wave or civilians entry with one comes only there, while a look or object variant with one can be picked anywhere outside it.

---

# Faction art and sound

A faction's soldiers, its other images and its sounds, kept in the faction's folder and named in `faction.toml`. `QM.Art` gives the same unit looks to any mod, from Lua.

**Modes.** A faction's art and sound show in every [game mode](#game-modes), on its side's soldiers, reinforcements and waves alike. A unit look with `where` is picked by it in the Campaign; outside the Campaign every look can come.

## Unit art: `[units.<unit>]`

Each unit is a folder with one image per animation frame, named after the frame (`idle.png`, `aim.png`, `reload1.png` ...).

| Unit | Side | Who they are |
|---|---|---|
| `base` | Allied | Riflemen |
| `sarge` | Allied | The sergeant |
| `para` | Allied | Paratroopers |
| `french` | Allied | The Free French |
| `grunt` | Allied | First Div: the riflemen the AI leads, troops off a truck and reinforcements in some modes. A unit key QuarterMaster adds: the game has no art of its own for them and draws them with the sergeant's images, so replacing his in `assets/` changes theirs too. |
| `base` | Axis | Soldiers |
| `officer` | Axis | Officers |
| `volks` | Axis | Volkssturm |
| `ss` | Axis | Waffen-SS |
| `fj` | Axis | Fallschirmjäger |
| `feld` | Axis | Feldgendarmerie |
| `luft` | Axis | Luftwaffe troops |
| `jager` | Axis | Jäger |
| `vg` | Axis | Volksgrenadiers |
| `crew` | Axis | Crews who bail out of a vehicle |
| `frie` | Axis | Brandenburgers |

```toml
[units.base]
folder = "units/base"

[units.sarge]
folder = "units/sarge"
copy_from = "base"                                # frames the sergeant lacks use your base frames
frames = { idle = "units/shared/idle_cap.png" }   # point single frames anywhere
own_size = true                                   # each frame at its file's own size, centred
```

`copy_from` fills the frames a unit lacks from another unit, as that unit is drawn: its own frames first, then the ones it copies in turn, so `copy_from = "sarge"` here gives your sergeant's frames and the base frames he copies.

Files that match no frame name are reported and skipped. A frame can have any resolution: it is shown at the size of the vanilla frame it replaces ([Image resolution and size](#image-resolution-and-size)), so keep the vanilla frame's proportions or it is stretched.

**Frames of another size.** `own_size = true` shows each of the unit's frames at its file's own pixel size, centred where the game draws its frame, instead of squeezed into the game frame's box: a longer rifle, a wider pose, a bigger kit. Draw such frames at the game's scale, one file pixel to one game pixel. The units that wear this unit's frames ([below](#unit-art-unitsunit)) show them at their own size too. A frame with its own `[sprites]` rule is drawn as the rule says, and `qm faction check` names it. Needs `unit_own_size` in `qm_features`.

**Units you leave out wear your `base` art.** Every unit of your side without a `[units.<unit>]` section takes your `base` frames, so the game's elite troops, crews and reinforcements look like your army too, First Div (`grunt`) included; `copy_from = "sarge"` draws them as your sergeant, as the game does. A frame `base` doesn't have keeps the game's image, such as the Jäger's `jagerMove`, the run only he is drawn with. To dress it too, give `[units.jager]` a `jagerMove` frame and `copy_from = "base"`. A frame a unit wears from another (left out, or through `copy_from`) is drawn at the size of the game's frame it was made for, centred where the game draws this unit's: the game cuts some units' frames to other sizes (the SS parry is 49x57, the Axis riflemen's 100x100), and your `base` art keeps its scale on them. `keep_game` keeps a unit as the game draws it:

```toml
[units.french]
keep_game = true                                  # the game's Free French, not your base art

[units.grunt]
copy_from = "sarge"                               # First Div drawn as your sergeant, as the game does
```

`qm faction check` lists the units that take your base art. Without a faction, a mod replaces a unit's images in `assets/` by the game's file names (`sprites/ss_idle.png`, [Replacing art and sound](#replacing-art-and-sound-assets)). A unit added in QuarterMaster 2.4.0 (`grunt` and the Axis units from `ss` on) or `keep_game` needs `faction_unit_tags` in `qm_features`.

Template: [`faction-art`](#starting-from-a-template).

### Art variants and class looks

A unit can have other looks, its variants: mixed kit, another uniform, a later issue. Each soldier of the unit is drawn with one of them, picked by weight the first time he is drawn and kept with him, in the save too. A class can have a look of its own, drawn for every soldier of that class:

```toml
[units.base]
folder = "units/base"
weight = 1                                # the unit as itself, among its variants

[[units.base.variants]]
id = "desert"
weight = 3                                # three times as often as the plain one
folder = "units/desert"                   # idle.png, aim.png ... as the unit's folder

[[units.base.variants]]
id = "winter"
folder = "units/winter"
where = { sectors = ["ardenne"] }         # only in that part of the Campaign

[classes.medic]
folder = "units/medic"                    # every medic, whatever his unit

[classes.gunner]
folder = "units/gunner"
units = ["base", "sarge"]                 # only the base and sergeant units' gunners
```

| Key | Meaning |
|---|---|
| `id` | The variant's name: letters, digits and `_`. A soldier keeps it in the save. |
| `weight` | How often it comes among the unit's variants: 1 unless set. |
| `folder`, `frames` | Its frames, as the unit's own. Each frame it leaves out is the unit's. |
| `where` | Where in the Campaign it comes, a [`where` block](#where-in-the-campaign-where); outside a Campaign it comes anywhere. A sector's weight in `where` wins over `weight` in that sector, and `"always"` makes it the only variant there. |

The unit itself comes among its variants only with a `weight` on its `[units.<unit>]`; without one, every soldier wears a variant. The units that wear a unit's art ([above](#unit-art-unitsunit)) wear its variants too.

Each frame of a variant or a class look is shown at the size of the unit's frame of that name, as the unit's own are, so art drawn at twice the scale fits the same way.

A class look gives the class's soldiers frames from its `folder` and `frames`, by the same frame names. It is drawn ahead of the soldier's unit and variant looks, and each frame it leaves out is theirs. It follows the soldier: promoted from rifleman to medic, he is drawn as a medic. `units` limits it to soldiers of those units and of the units that wear their art ([above](#unit-art-unitsunit)): a class's soldiers of other units keep their unit's look, so a medic look drawn for your own army stays off your allies' medics. Class looks are the Allied side's, as classes are.

A soldier's corpse keeps his look. With the mod gone, soldiers in a save are drawn as the game draws them. `qm faction check` reports a file that matches no frame name and lists the frames a variant leaves to its unit. In Lua the same comes from [`QM.Art`](#unit-art-qmart). Needs `unit_art` in `qm_features`.

### Frame names

All units have: `idle`, `aim`, `fire`, `parry`, `pinned`, `pinCover`, `call`, `observe`, `dead`, `proneAim`, `proneFire`, `unjam1`-`unjam2`, `attack1`-`attack4`, `fragThrow1`-`fragThrow3`, `faustToss`, `reload1`-`reload10`, `buringMan1`-`buringMan4` (the game's own spelling).

| Unit | Also has |
|---|---|
| Allied `base`, `para`, `french` | `deadBBQ`, `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Allied `sarge`, `grunt` | `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `smoking1`-`smoking2` |
| Axis `base`, `ss`, `fj`, `feld`, `luft`, `frie` | `deadBBQ`, `bazooka1`-`bazooka3`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Axis `officer`, `volks`, `jager`, `vg`, `crew` | The same as Axis `base`, plus `jagerMove` |

A launcher round's [`pose`](#launchers) adds two frames to every unit: `<pose>_bazooka` and `<pose>_bazookaFired`. A frame a launcher is drawn over can have a `<frame>_over` frame ([Held launchers](#held-launchers-launchers)).

### Held launchers: `[launchers]`

The game's launcher frames have the launcher drawn in: the bazooka in `bazooka` and `bazookaFired`, the Panzerfaust in `bazooka1` and `faustFired` (Allied units) or `bazooka1` and `bazooka2` (Axis units), whichever one he fires. A faction can draw those frames empty-handed and have the launcher he holds drawn over them as the battle runs, so one set of frames fits every launcher. It goes frame by frame: a launcher is drawn only in a frame with a hold point, so frames with their launcher drawn in are shown as they are.

```toml
[launchers.faust]
image = "launchers/faust.png"             # as he aims it, seen from above as the frames are
fired = "launchers/faust_fired.png"       # after the shot (image unless set)
grip = [16, 6]                            # the pixel of the image held at the hold point

[units.base]
folder = "units/base"
# bazooka1.png, bazooka2.png and faustFired.png are drawn empty-handed; the launcher goes here
hold = { bazooka1 = [112, 96], bazooka2 = [112, 96], faustFired = [110, 97, 10] }
```

| Key | Meaning |
|---|---|
| `[launchers.<id>]` | A launcher as held. Ids: the game's `faust` (the one from loot too), `improved_faust`, `fliegerfaust`, `shrek` and `bazooka`, or the id of one of the file's `kind = "launcher"` rounds ([Launchers](#launchers)). |
| `image`, `fired` | The launcher as he aims it, and after the shot (`image` unless set). |
| `grip` | `[x, y]`, the pixel of the image put on the hold point: its centre unless set. |
| `hold` | In `[units.<unit>]`, a variant or `[classes.<class>]`: frame name to `[x, y]`, the pixel of the frame's file where the grip goes, or `[x, y, turn]` to turn the launcher by `turn` degrees clockwise; `false` for none. |

The launcher he holds:

| Frames | Launcher |
|---|---|
| `bazooka`, `bazookaFired` | The launcher round he fires, else `bazooka` |
| `bazooka1`, `bazooka2` (the AI aims, then fires) | By what he carries: `fliegerfaust`, `shrek`, `improved_faust`, else `faust` |
| `faustFired` (the player's shot) | The one he fired |
| `<pose>_bazooka`, `<pose>_bazookaFired` | The round with that [`pose`](#launchers) |

One with no `[launchers]` entry is drawn as `faust` (the faust family) or as `bazooka` (a launcher round). `bazooka3` and `faustToss`, the throw, are drawn as they are.

The launcher is drawn at the same scale as the frame it is held in, so a launcher drawn at the frames' resolution fits, at twice the size too. It turns with the soldier, and his shadow has one. A frame named `<frame>_over` (`bazooka1_over.png` in the unit's folder) from the same look is drawn over the launcher: fingers round the grip, a helmet rim.

A variant takes its unit's hold points unless it has its own, and the units that wear a unit's art ([above](#unit-art-unitsunit)) take them too. A faction's launchers are drawn in its own soldiers' frames only. `qm faction check` reports an unknown id, a hold point on a frame that holds no launcher or that the unit has no file for, and hold points with no `[launchers]`. In Lua: [`QM.Art.launcher` and `QM.Art.hold`](#unit-art-qmart). Needs `held_launchers` in `qm_features`.

Template: [`faction-art`](#starting-from-a-template).

## Unit art: `QM.Art`

The same [unit variants and class looks](#art-variants-and-class-looks) a faction has, set from Lua by any mod, no faction needed.

```lua
QM.Art.variant("sarge", "desert", { weight = 3, images = { idle = desertIdle, aim = "desert_aim" } })
QM.Art.base("sarge", 1)                                  -- the sergeant as himself, now and then
QM.Art.class_look("medic", { images = { idle = medicIdle } })
```

| Function | Does |
|---|---|
| `QM.Art.variant(tag, id, keys)` | Another look of a unit, by its game tag (`allied`, `sarge`, `para`, `french`, `grunt`, `axis`, `officer` ...): `weight`, `where`, and `images`, a table of frame name to an image or an image's name. Returns the look's name. |
| `QM.Art.base(tag, weight)` | How often the unit comes as itself among its variants (0 unless set). |
| `QM.Art.class_look(class, keys)` | A class's look (`rifle`, `medic`, `gunner` ...): `images`, `side` (`"allied"` unless set), and `tags`, the unit tags it is drawn on (every unit unless set). A class can have a look for some tags and another for the rest: the last one set that fits a soldier is drawn, and one set again for the same tags takes the old one's place. |
| `QM.Art.launcher(id, keys)` | A [held launcher](#held-launchers-launchers): `image`, `fired` (each an image or an image's name) and `grip` (`{ x, y }`). A faction's own come ahead of these in its soldiers' frames. |
| `QM.Art.hold(tag, frames)` | A unit's hold points, by its tag: frame name to `{ x, y }`, `{ x, y, turn }` or `false`. `QM.Art.variant` and `QM.Art.class_look` take a `hold` table too. |
| `QM.Art.pick(soldier)` | His look's name, picked now if it isn't yet (`soldier.qmArt`; `false` is the unit's own). |
| `QM.Art.image(instance, suffix)`, `QM.Art.name(instance, suffix)` | The image a soldier or vehicle is drawn with for a frame or part (`"_idle"`, `"Body"`), and its global name: his class look's, his variant's, else the game's. |

A frame a look leaves out is the unit's. Each image is shown at the size of the unit's frame it stands in for; one given by its global name is left at that image's size. A launcher's [`pose`](#launchers) frames go in `images` by their names (`rocket_bazooka`, `rocket_bazookaFired`); a unit's own are the image globals `<tag>_<pose>_bazooka` and `<tag>_<pose>_bazookaFired` (`allied_rocket_bazooka`). Needs `unit_art` in `qm_features`; `QM.Art.launcher` and `QM.Art.hold` need `held_launchers`.

## Voices: `[voices]`

What a faction's soldiers say: the voice lines of the side it replaces, while the faction is active for that side. `[voices]` is a short way to write [sound lines](#sound-lines-sound_lines) for a whole folder of recordings: QuarterMaster makes a line for each of the game's voice lines and sets you have recordings for. Sound effects and music go in [`[sounds]`](#other-images-and-sounds-sprites-sounds) or sound lines.

```toml
[voices]
folder = "voices"                   # replaces lines in sounds/vo/allied (or vo/axis)
map = { hurt = "alliedHurt" }       # lets you ship hurt1.wav instead of alliedHurt1.wav
dirs = { frenchies = "voices_fr" }  # the french unit's own folder
fill_missing = true                 # the default
```

- **Name your files like the game's files**: `contact1.wav`, `pinned3.wav`, `alliedHurt1.wav`, in any letter case. The originals are in the game's `sounds/vo/allied/` and `sounds/vo/axis/`, and the French resistance's in `sounds/vo/frenchies/`. A few are known in the game's code by another name (`bestOfUs.wav` plays as `newGuy`, `fs_1.wav` to `fs_9.wav` as the set `enemyFJ`): the file's name is enough, QuarterMaster finds the line.
- **`fill_missing`** (the default): each time the game plays a line of a set you have recordings for, it plays one of yours, picked at random. Five `contact` recordings stand in for the game's 35, and none of the game's slips through.
- **`fill_missing = false`**: each recording replaces only the number it is named for (`contact3.wav` is `contact3`), and the numbers you have no recording for keep the game's.
- **A line you have no recording for at all** keeps the game's. A file no game line in that folder takes gets a warning, with the names the folder's files start with.
- **To go further**, give the same sounds [sound lines](#sound-lines-sound_lines) of your own in the faction: they hold over its voices, so a set can come up by weight, or one recording can stand in for several sets.

In the launcher's asset list, a player can give one line of a set back to the game or to another mod; that number then plays theirs.

Template: [`faction-art`](#starting-from-a-template).

## Other images and sounds: `[sprites]`, `[sounds]`

Any other image or sound, by the name the game's code knows it by: a sound effect, a piece of music or a single voice line, an icon, a map object or a piece of the interface. The name is the game's variable: usually the file's name (`rainSound` is `sounds/rainSound.mp3`), sometimes another (`b17Flyby` is `sounds/b17.wav`). For example:

```toml
[sprites]
parachuteAllied = "misc/parachute.png"
rank_1 = { file = "misc/rank_1.png", size = [18, 22] }   # the game's is 32 by 20
allied_fire = { offset = [2, -1] }                       # the soldier firing, 2 pixels right and 1 up

[sounds]
b17Flyby = "misc/plane.wav"
```

Unlike an `assets/` folder, these apply only while the faction is active for its side, and `qm faction check` checks them.

An image is shown at the size of the one it replaces ([Image resolution and size](#image-resolution-and-size)). For another shape, as the rank stripe above, write a table:

| Key | Meaning |
|---|---|
| `file` | The image. Leave it out to size or place the game's own image. |
| `size` | `[width, height]` in the game's pixels. |
| `scale` | A fraction of the file's own pixel size: `0.5` for a file drawn at twice the game's resolution. |
| `like` | Another image's global name: shown at the size that one is shown at. |
| `offset`, `draw_size`, `rotate`, `flip` | Where the picture sits in its box, as in [Lining an image up](#lining-an-image-up). |
| `new` | `true` for an image the game does not have, which the faction's own code shows. |
| `variants`, `weight` | Other looks for the map objects drawn with the image, one picked for each: see [Variants](#variants-other-looks-for-map-objects). Needs `map_variants`. |

The battle's ground goes by its file's name, since the game loads it when a battle starts from one of several files ([The battle's ground](#a-replacement-takes-the-originals-size)): `bg = "ground/dust.png"` for the open field, `bgBrest`, `bgBrestActual`, `bgCologne`, `mudBg` and `bgSnow` for the others.

Use at most one of `size`, `scale` and `like`; the other keys combine with any of them. `qm faction check` warns for a name the game has no image by and gives the nearest ones; `new = true` marks a name of the faction's own, which needs `new_images` in `qm_features`. An entry with only `offset`, `draw_size`, `rotate` or `flip` places the image wherever it comes from: the game, or the faction's own frames, weapons and vehicles (`allied_fire` above is the frame `fire` of the base unit). The table form needs `faction_sprite_sizes` in `qm_features`.

Template: [`faction-art`](#starting-from-a-template).

## Reskinning the game's grenades

An `[[ordnance]]` entry with `reskin` in place of `id` draws one of the game's grenades with your images and gives its loot your text, as a [weapon reskin](#weapons-weapons) does for a gun. It still goes off as the game's.

```toml
[[ordnance]]
reskin = "contact_frag"                 # the game's contact frag
sprite = "grenades/example_contact_frag.png"             # in the air
pack_sprite = "grenades/example_contact_frag_pack.png"   # on a soldier who carries it
loot_sprite = "grenades/example_contact_frag_loot.png"   # on the ground as loot
description = "An anti-tank grenade on a stick. Goes off as soon as it lands. Right click to deploy once equipped."
```

| Key | Meaning |
|---|---|
| `reskin` | The game's grenade: `frag` (the Allied frag), `stick_frag` (the German stick grenade), `contact_frag`, `at_grenade`, `molotov`, `blendkorper` (the gas grenade), `smoke` or `rifle_grenade`. One entry each. |
| `sprite` | The image it flies as. |
| `pack_sprite` | The image on a soldier who carries it, drawn over him as the game's is (a 100 by 100 image, the grenade in a corner). Not for `frag` or `rifle_grenade`, which the game draws on no one. |
| `loot_sprite` | Its loot on the ground. `at_grenade`, `molotov` and `blendkorper` fly as their loot image, so for them `sprite` and `loot_sprite` are one image (`sprite` when both are set). Not for `frag` or `rifle_grenade`, which are never loot. |
| `description` | The text over its loot. The game shows no grenade name, so put the name in it. |

Each image is shown at the size of the game's; a [`[sprites]`](#other-images-and-sounds-sprites-sounds) entry for the same image (`pack_contactFrag = { draw_size = [24, 30] }`) sizes or places yours. The reskin applies wherever the game uses the grenade, on both sides, while the faction is active. Other ordnance keys are left out with a warning: to change what a grenade does, add an entry with an `id` and `replaces = "contact_frag"`. Without a faction, a mod replaces the grenade's images in `assets/` ([Replacing art and sound](#replacing-art-and-sound-assets)) and its text with [`[strings]`](#text-written-into-the-code-strings). Needs `grenade_reskins` in `qm_features`.

Template: [`faction-grenades`](#starting-from-a-template).

---

# Faction vehicles and weapons

The vehicles and weapons of a faction's side: reskinned, renamed and retuned, and new weapons copied from the game's.

**Modes.** Every [game mode](#game-modes): the vehicles the game sends and spawns, and the weapons it gives, whatever the mode. A faction's classes and skills come only where class skills do, in the Campaign ([Classes and skills](#classes-and-skills)).

## Vehicles: `[[vehicles]]`

Reskin, rename and retune a vehicle of your side. New vehicle types aren't supported, because the game writes each vehicle's behaviour separately.

```toml
[[vehicles]]
reskin = "sherman"
name = "Example Tank"                # shown in the vehicle tooltip
body = "vehicles/tank/body.png"
turret = "vehicles/tank/turret.png"
husk = "vehicles/tank/husk.png"      # the wreck
debris = "vehicles/tank/debris"      # debris1.png, debris2.png ..., spread over the game's pieces
call_signs = ["Old Faithful", "Lucky Seven"]
```

`husk` is the vehicle's wreck, also for the vehicles that leave another's in the game (the `m20`, `churchill`, `howitzer`, `germHowitzer` and `landMattress`; see [A vehicle's own wreck](#a-vehicles-own-wreck)). The Mod Engine's [Make wreck](#making-a-wreck) draws a first one from your body image.

`driver`, `gunner` and `icon` take images as well. The game has its own number of debris pieces for each vehicle (13 for the Sherman, 17 for the StuG, 2 for the bike); fewer images are spread over them. They also stand in for the pieces of other vehicles that the game throws with this one's (see [Debris](#debris)). The Mod Engine's [Make debris](#making-debris) cuts a first set out of your body or wreck image. `parts` sets any other sprite of the vehicle, named after the game's `<tag><part>` sprite: `parts = { SecondTurret1 = "vehicles/halftrack/second.png" }` on the `halfTrack` replaces `halfTrackSecondTurret1`. A name the game has no image for is never drawn, and lint warns about it with the nearest names. Keep each image in the proportions of the game's (twice the size is fine), or it is stretched and the log says so.

**Vehicles with no turret.** The game never draws a turret on the `opel`, `deuce`, `clownCar`, `m5`, `howitzer`, `germHowitzer`, `pak36`, `pak38`, `nebel`, `landMattress`, `flak30`, `goliath`, `sdkfz2`, `weasel`, `bike`, `horseCart`, `ambulance`, `stug` and `wespe`: their guns are part of the body. A `turret` image for one of them never shows, and neither does a `[sprites]` rule for its `<tag>Turret`; `qm lint` warns for both. Draw the gun into `body`, or give it as one of the vehicle's [`turrets`](#turrets-on-a-vehicle) (on these, a turret whose `parent` is `turret` turns with the body).

`overlays` draws images of the faction's on the vehicle over its own, such as hatches or a machine gun that turns to its target, with the keys of [Overlays](#overlays-images-on-a-vehicle); a variant's `overlays` are its own, in place of the vehicle's (`[]` for none). Needs `vehicle_overlays` in `qm_features`.

`fires` and `muzzle` make the vehicle's main gun fire an ordnance, as in [Fires](#fires-ordnance-from-a-vehicles-gun): the faction's own `[[ordnance]]` by its id, or a mod's as `"<mod id>:<id>"`; a variant's are its own. Needs `vehicle_shots` in `qm_features`.

`turrets` puts [turrets](#turrets-on-a-vehicle) on the vehicle. Their files are in the faction's folder, and a gun's `fires` names the faction's own `[[ordnance]]` by its id (or a mod's as `"<mod id>:<id>"`). A variant's `turrets` are its own, in place of the vehicle's (`[]` for none). Needs `vehicle_turrets` in `qm_features`.

The vehicles' tags, by side, are under [Vehicle numbers](#vehicle-numbers-vehicles).

Template: [`faction-art`](#starting-from-a-template).

### Numbers, glancing blows and swaps

The same entry sets how the vehicle fights, and what the game sends in its place:

```toml
[[vehicles]]
reskin = "sherman"
stats = { health = 220, reload_time = 8, smoke = [1, 3] }   # [min, max] is rolled as it spawns
scale = { speed = 1.2 }                 # 20% faster than the game's
deflect = 30                            # 30% of direct anti-tank hits glance off
deflect_behind = 0                      # but none from behind

[[vehicles]]
reskin = "jeep"
swap = { weasel = 2, none = 1 }         # wherever the game sends a jeep: a Weasel, or nothing

[[vehicles]]
reskin = "deuce"
stats = { small_arms_kill = 2, crew_hit = 40 }   # rifle fire wrecks 2 in 100, hits the crew 40 in 100
```

The keys are those of [`[vehicles]`](#vehicle-numbers-vehicles) in `qm.toml`, with its table of numbers: `stats`, `scale`, `deflect`, `deflect_behind`, `swap`, `call_signs` and [`dismounts`](#soldiers-who-ride-in-it-dismounts), on the vehicle's own entry. They apply to your side's vehicle while the faction is active, on top of any mod's `[vehicles]`. A Lua function in [`[hooks]`](#code-hooks), `on_vehicle_created`, gets every vehicle of your side once these are set, for anything else. Needs `vehicles` in `qm_features`.

### Variants: `[[vehicle_variants]]`

A variant is another look and set of numbers for one of your side's vehicles. Each time the game sends that vehicle, it comes as one of its variants, by weight:

```toml
[[vehicles]]
reskin = "sherman"
weight = 1                              # the vehicle as itself, among its variants

[[vehicle_variants]]
of = "sherman"                          # behaves as a Sherman
id = "late_tank"
weight = 2                              # twice as often as the plain one (weight 1 above)
name = "Example Tank (late)"
body = "vehicles/tank_late/body.png"
turret = "vehicles/tank_late/turret.png"
husk = "vehicles/tank_late/husk.png"
stats = { health = 260, reload_time = 7 }
```

| Key | Meaning |
|---|---|
| `of`, `id` | The vehicle it is a variant of, and its own id (not a game vehicle's tag). |
| `weight` | How often it comes among the vehicle's variants: 1 unless set. The vehicle itself comes only with a `weight` on its `[[vehicles]]` entry. |
| `name` | Shown in the vehicle tooltip. |
| `body`, `turret`, `driver`, `gunner`, `icon`, `husk`, `debris`, `parts` | Its images, as a [reskin's](#vehicles-vehicles). Each one left out is the vehicle's own (or its reskin's). Each is shown as the vehicle's own image of that part: at its size and in its place, `[sprites]` rule and all, so draw a variant on the same canvas as the vehicle's own art. |
| `call_signs`, `stats`, `scale`, `deflect`, `deflect_behind` | As the vehicle's, on top of them. |
| `overlays` | Its own [overlays](#overlays-images-on-a-vehicle), in place of the vehicle's; `[]` for none. |
| `fires`, `muzzle` | Its own [round](#fires-ordnance-from-a-vehicles-gun), in place of the vehicle's; `fires = ""` for the game's gun. |
| `turrets` | Its own [turrets](#turrets-on-a-vehicle), in place of the vehicle's; `[]` for none. |
| `dismounts` | Its own [riders](#soldiers-who-ride-in-it-dismounts), in place of the vehicle's. |

A variant behaves as the vehicle it is of: its guns, its AI, its side. Weapons' [`vehicle_damage`](#weapon-behaviour-weapon_kinds) can name a variant by its id. A save keeps each vehicle's variant; with the mod gone, they are drawn as the game's. Needs `vehicle_variants` in `qm_features`.

## Weapons: `[[weapons]]`

A **reskin** changes a vanilla weapon in place. Its tag stays the same, so everything in the game that looks for that weapon still works. Use it for most of your weapons.

```toml
[[weapons]]
reskin = "m1"                      # the Garand becomes...
description = "Example Rifle. Reliable and accurate."
top_sprite = "weapons/example_rifle_top.png"
side_sprite = "weapons/example_rifle_side.png"
sound = "springfieldSound"
stats = { action = "bolt", ammo = 5, maxAmmo = 5, range = 480, damage = 110 }
```

A **new** weapon has its own tag and starts as a copy of a vanilla weapon's stats:

```toml
[[weapons]]
tag = "example_smg"
based_on = "m3"
name = "Example SMG"
top_sprite = "weapons/example_smg_top.png"
side_sprite = "weapons/example_smg_side.png"
sound = "weapons/example_smg"
stats = { maxAmmo = 35 }           # ammo follows maxAmmo unless you set it
loot_side = "allied"               # also drops as Allied loot
pools = ["smg", "grunt"]           # and joins these random pools
```

| Key | Meaning |
|---|---|
| `reskin` | The vanilla weapon tag to change in place. Use this or `tag`, not both. |
| `tag`, `based_on` | A new weapon's own tag, and the vanilla weapon it copies its stats from. |
| `name` | The weapon's name. |
| `description` | The squad screen text. With only a `name`, the name is used. |
| `top_sprite`, `side_sprite` | The weapon from above (in a soldier's hands) and from the side (in menus). |
| `mag_sprite` | The magazine a soldier drops on reload: one of the game's (`genericMag`, `m3Mag`, `g43Mag`, `mg15Mag`, `ammoBox`, `ammoPan`, `barMag`, `brenMag`, `tommyMag`, `m1CarbineMag`, `mp40Mag`, `stgMag`, `ppshMag`), an image file, or a name from your `[sprites]` table for an image several weapons share. |
| `sound` | The firing sound: a game sound's name with no slash or dot (`"springfieldSound"`), a file (`"weapons/example_rifle.wav"`), or a path without a number or extension (`"weapons/example_smg"`), which picks up `example_smg1.wav`, `example_smg2.wav` and so on for the game to vary between. |
| `stats` | Any of `action` (`"semi"`, `"bolt"`, `"auto"`), `class` (`""`, `"smg"`, `"lmg"`, `"atRifle"`), `ammo`, `maxAmmo`, `range`, `damage`, `recoil`, `bulk`, `rof`, `rofTime`, `jam`, `rgCapable` (0 or 1: can fire rifle grenades). The rest keep the base weapon's values. |
| `loot_side` | `"allied"` or `"axis"`: a new weapon also drops as that side's loot. |
| `pools` | Random pools a new weapon joins. |
| `kind` and the behaviour keys | How the weapon behaves: [Weapon behaviour](#weapon-behaviour-weapon_kinds). |

Template: [`faction-weapons`](#starting-from-a-template).

### Random pools

A faction edits the random weapon and item pools with the [`[pools]`](#pools-pools) tables, which apply while it is active, and a new weapon joins pools with its own `pools` key, as above. Weapons another mod's Lua adds to a pool's function stay in the pool: the faction still calls that function for the draw, and redraws only when it returns a weapon the faction removed.

### Swapping a weapon everywhere: `[spawn_swap]`

The game hands out weapons by name in about 300 places. `spawn_swap` replaces one with another wherever your side receives it:

```toml
[spawn_swap]
tommy = "example_smg"
```

Unlike a reskin, the weapon's tag really changes, so the game's own checks for the old tag stop matching for those soldiers. `qm faction check` says how many such checks each swap affects (`k98` has 14, `shotgun` 9, `m1` 3; most have none). Prefer a reskin when it does the job.

---

<!-- group: Code and Lua -->

# Changing game code (`qm.toml`)

A patch is an instruction: find this line in a game file, then put this code before it, after it, or in its place. Patches go in `qm.toml`.

To see the code you are patching, start the game once in [debug mode](#debug-mode) and press Ctrl+Shift+D: every Lua file of the game is written to `Mods/qm/game-dump/`. Without debug mode, that folder still holds the files your mods patch, as the game loaded them.

## Choosing a tool

Most changes can be made more than one way. Take the first row that does what you need: the ones higher up keep working when the game or another mod changes the same thing.

| Tool | Use it when | Works with other mods |
|---|---|---|
| A data table in `qm.toml` (the pages before this group) | A table covers the change: weapons, buffs, waves, vehicles, maps. | Best: QuarterMaster merges every mod's entries, and warns when two set the same thing. |
| A `QM` function from Lua ([The `QM` modules](#the-qm-modules)) | You need a condition or a computed value a table can't hold, or the change happens during the battle. | As a table: the same merging, from code. |
| [`QM.Events`](#game-events-qmevents) | You answer something that happens: a battle starting, a wave, a kill, a save. | Good: every mod's handlers run, each protected from the others' errors. |
| [Wrapping a game function](#wrapping-a-game-function) | You act before or after a whole game function, or change its arguments or result. | Good, as long as every wrapper calls the original. |
| A [pattern patch](#pattern-patches) | You change lines inside a game function: a number, a condition, a call. | Fair: two mods that change the same line need [anchors or a compatibility patch](#working-with-other-mods). |
| A [regex patch](#regex-patches) | A pattern can't pick the line out, or you change part of a line. | As a pattern patch, and harder to read when it fails. |
| [Replacing a whole game file](#replacing-a-whole-game-file) | Nothing else does it. | Poor: only one mod can replace a file, and every patch other mods make to it is lost. |

The [code recipes](#code-recipes) show several of these at work.

## Your first patch

```toml
[manifest]
version = "1.0.0"

[[patches]]
[patches.pattern]
id = "example_mod:hello"
target = "main.lua"
pattern = 'require "includes/directives"'
position = "after"
payload = '''
print("[Example Mod] loaded")
'''
```

- Every patch file starts with `[manifest]` and a `version`.
- Each patch starts with `[[patches]]`, then a table that names its type: this one is a **pattern** patch.
- `target` is the game file, `pattern` the line to find, and `position` says where the `payload` goes.

Launch the game and the line appears in the log (`Mods/qm/log/latest.log`).

Template: [`first-patch`](#starting-from-a-template).

## Two ways to write a patch

Every patch has a type: `pattern`, `regex`, `copy` or `module`. **The long form**, above, starts a patch with `[[patches]]` and names its type on the next line. **The short form** puts the type in the header, one line instead of two:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:hello"
target = "main.lua"
pattern = 'require "includes/directives"'
position = "after"
payload = 'print("[Example Mod] loaded")'
```

```toml
[[pattern]]
id = "example_mod:hello"
target = "main.lua"
pattern = 'require "includes/directives"'
position = "after"
payload = 'print("[Example Mod] loaded")'
```

| Long form | Short form |
|---|---|
| `[[patches]]` then `[patches.pattern]` | `[[pattern]]` |
| `[[patches]]` then `[patches.regex]` | `[[regex]]` |
| `[[patches]]` then `[patches.copy]` | `[[copy]]` |
| `[[patches]]` then `[patches.module]` | `[[module]]` |

The keys under the header are the same in both forms.

- **You can mix them**: one file may hold both forms, in any order, read top to bottom.
- **Each header starts a new patch.** Leaving one out puts the next patch's keys into the one before it, and the file fails with a "duplicate key" error.
- **Give every patch an `id`.** A patch without one is numbered by its place in the file, so moving patches renumbers it ([Name your patches](#name-your-patches-and-declare-what-you-need)).
- The short form needs `short_patches` in `qm_features`; an older QuarterMaster leaves those patches out. The long form works on every version, so this wiki writes its examples in it.

### Sorting patches into groups: `group`

Any patch, in either form, takes an optional `group`, a label of your choosing:

```toml
[[pattern]]
id = "example_mod:music_note"
group = "Logging"
target = "main.lua"
pattern = 'tensionLoop:setLooping(true)'
position = "after"
payload = 'print("[Example Mod] the music is ready")'

[[pattern]]
id = "example_mod:quit_note"
group = "Logging"
target = "main.lua"
pattern = 'function love.quit()'
position = "after"
payload = 'print("[Example Mod] the game is closing")'

[[regex]]
id = "example_mod:faster_reload"
group = "Balance"
target = "includes/urb_engine.lua"
pattern = 'reloadTime = \d+'
position = "at"
payload = "reloadTime = 3"
```

The launcher's **Patches** tab lists a mod's patches under their groups, in the order the groups first appear in the file, with ungrouped patches last under "Other patches". The game ignores `group`: it changes neither what patches do nor the order they run in (`priority`, `before` and `after` set that). An older QuarterMaster only warns about the key, so it needs no feature name. A comment line right above a patch's header (`# Draws the clock`) names a patch that has no `name` of its own.

Template: [`pattern-patches`](#starting-from-a-template).

## Pattern patches

A pattern patch matches whole lines of the game file.

| Key | Meaning |
|---|---|
| `target` | The game file, such as `"main.lua"` or `"includes/urb_engine.lua"`. A list patches several files: `["includes/ai.lua", "includes/urb_engine.lua"]`. |
| `pattern` | The line to find. Leading and trailing spaces are ignored on both sides. `*` matches any run of characters and `?` any single character. Several lines match those lines in a row. |
| `position` | `"before"` or `"after"` inserts the payload next to the match. `"at"` replaces the matched lines with it. |
| `payload` | The code to insert. |
| `match_indent` | `true` indents the payload like the line it matched, which keeps the patched file readable in dumps. |
| `times` | How many matches to patch; without it, every match. A different number of matches gives a warning, and extra matches are left alone. `expect` is another name for it. |

Write patterns and payloads as TOML literal strings, so backslashes and quotes need no escaping: `'single quotes'` for one line, `'''triple quotes'''` for several.

### The three positions

Insert after a line:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:after_load"
target = "main.lua"
pattern = 'print("loading Save")'
position = "after"
payload = 'print("[Example Mod] a save was found")'
match_indent = true
```

Replace a line (`at`). The payload stands in for the matched line, so repeat anything you want to keep:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:replace_log"
target = "main.lua"
pattern = 'print("loading Save")'
position = "at"
payload = 'print("loading Save (Example Mod is active)")'
match_indent = true
```

Match several lines in a row, to pin down a line that appears in more than one place:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:new_profile_note"
target = "main.lua"
pattern = '''
player = {}
newProfile(player)
'''
position = "after"
payload = 'print("[Example Mod] started a new profile")'
match_indent = true
```

Template: [`pattern-patches`](#starting-from-a-template).

### Choosing a good line

- Pick a line that appears once in the file, use several lines, or set `times = 1` to take the first match.
- Prefer `before` and `after` to `at`. Inserted code stacks with other mods' code on the same line; a replaced line is gone for every mod that wanted to find it.
- If you must use `at` and the payload keeps some of the original lines, add `apply_as = "edits"` so those lines stay in place for other mods ([Keeping lines other mods need](#keeping-lines-other-mods-need-apply_as)).

## Regex patches

A regex patch matches inside a line with a regular expression, and can change just part of it, such as a number:

```toml
[[patches]]
[patches.regex]
id = "example_mod:frag_cooldown"
target = "includes/urb_engine.lua"
pattern = 'player\.deployedTroops\[foo\]\.skill2Timer = (?P<seconds>120)'
root_capture = "seconds"
position = "at"
payload = "60"
times = 1
```

The pattern finds the line that sets the light infantry's frag cooldown, `root_capture` narrows the change to the group named `seconds`, and `position = "at"` replaces that group with `60`.

| Key | Meaning |
|---|---|
| `pattern` | A regular expression (Rust `regex` syntax). `^` and `$` match at line starts and ends. |
| `root_capture` | The capture group the position applies to, by name or number. Without it, the whole match. |
| `position` | `"at"` replaces the match or group; `"before"` and `"after"` insert next to it, inside the line. |
| `payload` | The text to insert. `$1`, `$name` or `${name}` insert what a group matched. |
| `line_prepend` | Text put at the start of each payload line, typically a captured indent: `line_prepend = "$indent"`. |
| `verbose` | `true` ignores spaces and line breaks in the pattern, so a long one can be laid out over several lines. |
| `times` | As for pattern patches. |

Reusing part of the match in the payload:

```toml
[[patches]]
[patches.regex]
id = "example_mod:log_wave"
target = "includes/mnb2.lua"
pattern = '(?P<indent>[ \t]*)function spawnMNB2Wave\(\)'
position = "after"
payload = '''

print("[Example Mod] a wave is spawning")'''
line_prepend = "$indent  "
times = 1
```

Template: [`regex-patch`](#starting-from-a-template).

### Pattern or regex?

| Use a pattern patch when | Use a regex patch when |
|---|---|
| You insert whole lines next to a line. | You change part of a line: a number, a name, one argument. |
| The line is plain text you can copy from the game file. | The line varies and you need alternatives or groups. |
| You want the simplest thing that works. | The same change applies to many similar lines. |

## Keys every patch type shares

These go in the same table as the keys above.

| Key | Meaning |
|---|---|
| `id` | The patch's name, written `mod_id:something`. Other mods, the launcher's fixes and crash reports refer to patches by id, and an id you choose stays the same when you add patches above it. |
| `name`, `description` | Shown in the launcher's Patches tab. |
| `priority` | Overrides the mod's priority for this one patch. Lower runs first. |
| `before`, `after` | Run before or after other patches: a list of ids, `mod_id:patch_id`, or `mod_id:*` for every patch of a mod. |
| `requires` | Patches this one needs; if a needed patch in the same file didn't apply, this one is skipped ([A patch that needs another patch](#a-patch-that-needs-another-patch)). |
| `on_failure` | What to do when the patch finds no match: `"warn"` (the default: log it and carry on), `"skip_patch"`, `"skip_mod"` (skip the rest of this mod's patches in that file), or `"abort"` (stop the game with an error). |

### Order

Patches on the same file run in priority order, lowest number first. A mod's priority comes from the player's profile, then `load_priority` in `mod.json`, then `priority` under `[manifest]` in `qm.toml`; a patch's own `priority` overrides it. Order matters when one patch changes a line another looks for. When two mods only insert code at the same line, both apply, and [Working with other mods](#working-with-other-mods) covers whose goes on top.

## Variables: `[vars]`

A `[vars]` table holds text that is filled into payloads wherever `{{qm:name}}` appears, to keep a tunable number in one place:

```toml
[vars]
example_mod_cooldown = "60"

[[patches]]
[patches.regex]
id = "example_mod:frag_cooldown"
target = "includes/urb_engine.lua"
pattern = 'player\.deployedTroops\[foo\]\.skill2Timer = (?P<seconds>120)'
root_capture = "seconds"
position = "at"
payload = "{{qm:example_mod_cooldown}}"
times = 1
```

All mods share one set of variables, and a later mod's value replaces an earlier one's, so start names with your mod id. Values are text. `{{quartermaster:name}}` is another spelling of `{{qm:name}}`. One built-in works anywhere in a patch file: `{{qm_hack:patch_dir}}` becomes the full path of your mod's folder, for code that reads the mod's own files.

Template: [`regex-patch`](#starting-from-a-template).

---

# Adding your own Lua files

Past a few lines, keep your code in a Lua file and have patches call into it.

## Module patches

A module patch registers one of your files under a name the game can `require`.

`example.lua`:

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod      -- make it reachable from patches, keybinds and other mods

function ExampleMod.update(dt)
  -- runs every frame once hooked up below
end

return ExampleMod
```

`qm.toml`:

```toml
[manifest]
version = "1.0.0"

# 1. Register the file.
[[patches]]
[patches.module]
id = "example_mod:module"
source = "example.lua"
name = "includes/example_mod"
before = "main.lua"

# 2. Load it once the game's own files are loaded.
[[patches]]
[patches.pattern]
id = "example_mod:require"
target = "main.lua"
pattern = 'require "includes/directives"'
position = "after"
payload = 'ExampleMod = require "includes/example_mod"'

# 3. Call it every frame.
[[patches]]
[patches.pattern]
id = "example_mod:update"
target = "main.lua"
pattern = 'function love.update(dt)'
position = "after"
payload = '''
if ExampleMod and ExampleMod.update then ExampleMod.update(dt) end
'''
match_indent = true
```

| Key | Meaning |
|---|---|
| `source` | Your file, inside the mod folder; a path with `..` or an absolute path fails the mod. |
| `name` | The name to `require`. The game's own files are named `includes/<file>`. Name yours after your mod, as `includes/example_mod` is: all mods share one list of names, and when two register the same name, the game loads only the last one's file for both (the log warns). |
| `before` | The game file the module must be ready before. Use `"main.lua"`. |
| `load_now` | `true` runs the module just before the `before` file loads, instead of waiting for a `require`. |

`require "includes/directives"` comes after the game's other scripts at the top of `main.lua` (only the save serializer and the Steam library load later), which makes "after it" the usual place to load a module: every game function exists by then, but `love.load` has not run. The `player` table and the game's images and sounds exist only after `love.load`, so code that needs them belongs in a function you call later, not at the top of your file.

Template: [`module`](#starting-from-a-template).

### Ways to run your code

| Way | When it runs | Use it for |
|---|---|---|
| Payload of a pattern patch | Wherever you put it | A line or two. |
| Module + `require` patch | When the `require` line runs | Most mods. Error messages carry your file's name and line numbers. |
| Module with `load_now = true` | Before `main.lua` starts; no game functions exist yet | Setting up something the game's own top-level code reads. |
| [Copy patch](#copy-patches) | As part of the game file | A block of functions in a game file's scope. |
| [Event handler](#game-events-qmevents) | When a battle or wave starts or ends, or the game saves or loads | Answering what happens in the game, without patching its lines. |

## Replacing a whole game file

Give a module the same `name` as a game file and the game loads yours instead:

```toml
[[patches]]
[patches.module]
id = "example_mod:particles"
source = "particlesSystem.lua"
name = "includes/particlesSystem"
before = "main.lua"
```

This is the bluntest tool there is: other mods' patches for the original no longer apply to it, and your copy won't pick up a game update. Use it only to rewrite most of a file, starting from the game's own version.

## Copy patches

A copy patch adds text to the start or end of a game file, from files in your mod or from an inline payload.

```toml
[[patches]]
[patches.copy]
id = "example_mod:extra_functions"
target = "includes/urb_engine.lua"
position = "append"            # or "prepend"
sources = ["extra_functions.lua"]
```

| Key | Meaning |
|---|---|
| `position` | `"append"` (end of file) or `"prepend"` (start). |
| `sources` | Your files to copy in, in order, each inside the mod folder. |
| `payload` | Text to copy in, instead of or as well as `sources`. |

Copied code becomes part of the game file, so pattern and regex patches on that file can match it. Appended code can't follow a top-level `return` at the end of the file.

Template: [`module`](#starting-from-a-template).

## Wrapping a game function

The cleanest way to change what a game function does is often to wrap it from your module instead of patching its lines: keep the original and call it.

```lua
local original = floatyText            -- a game function: floatyText(dude, text)
function floatyText(dude, text)
  print("[Example Mod] " .. tostring(text))
  return original(dude, text)          -- always call the original
end
```

A module loaded after `require "includes/directives"` can do this at its top level, since the game's functions exist by then.

| Patch the lines when | Wrap the function when |
|---|---|
| The change is inside a long function. | You act before or after the whole function, or change its arguments or result. |
| You need the function's local variables. | You only need its arguments and globals. |

Always call the original. A wrapper that doesn't call it silently turns off every other mod that wrapped the same function, and the launcher flags it ([Code checks](#code-checks)).

QuarterMaster wraps some game functions itself: `updateProfile` (the save check); for an active faction `weaponCreator`, `specClick`, `newProfile`, the name functions and the soldier and vehicle spawners; and the functions its tables work through, such as a weapon pool's function once `[pools]` edits it, and the game functions buffs, ordnance and skills use. If your mod replaces one of these, QuarterMaster puts its own part back around your version when `love.load` ends, and within a second if you replace it later while the game runs. The save check, the faction, the pools and the rest then keep working whether or not you call the original, and QuarterMaster's part still runs only once per call.

Template: [`module`](#starting-from-a-template).

## Code recipes

Each recipe is code that runs as it is, in a file loaded as in [Module patches](#module-patches). The template [`code-recipes`](#starting-from-a-template) holds the ones on this page, and the other templates named below hold the rest.

| You want to | Recipe or page |
|---|---|
| Change a number inside a game function | [Change a number in a game line](#change-a-number-in-a-game-line) |
| Change a game function in one mode only | [Game modes](#changing-one-mode-only) (template `game-modes`) |
| Run code every frame | [Module patches](#module-patches), step 3 |
| Run code on a timer in the battle | [Code on a timer](#code-on-a-timer) |
| Draw on the battle screen | [Draw on the battle screen](#draw-on-the-battle-screen) |
| Add a button to the battle | [A button in the battle](#a-button-in-the-battle) |
| Act on a click on the map after a button | [A click on the map after a button](#a-click-on-the-map-after-a-button) |
| Charge tactical points for a button | [Charge for a button](#charge-for-a-button) |
| Go through the soldiers and change them | [Go through the soldiers](#go-through-the-soldiers) |
| Spawn soldiers and vehicles | [Spawn soldiers and vehicles](#spawn-soldiers-and-vehicles) |
| Keep a mod's values in the save | [`QM.Save`](#mod-data-in-the-save-qmsave) (template `mod-save`) |
| Answer kills, waves and the battle's end | [`QM.Events`](#game-events-qmevents) (template `events`) |
| Work with another mod's code | [Working with other mods](#working-with-other-mods) (template `other-mods`) |

### Change a number in a game line

Classic sends a wave when `player.deployTimer` passes 60 plus one for each German on the field. After each wave the game sets the timer back by wave number: to 50 before wave 5, 40 before wave 10, 30 before wave 20, a random 1 to 30 before wave 30, and 0 after. So the waits grow from about 10 seconds to 60. A pattern patch with `position = "at"` puts the line back with 55: every wait is 5 seconds shorter. The same line also times advanced trench mode's clock, so the new line keeps 60 there:

```toml
# Each of Classic's waits between waves 5 seconds shorter; advanced trench mode's clock,
# timed by the same line, stays.
[[patches]]
[patches.pattern]
id = "example_mod:wave_timer"
target = "includes/urb_engine.lua"
pattern = 'if(player.deployTimer > 60 + totalAxis()) then'
position = "at"
payload = 'if(player.deployTimer > (player.mnb2SubGame == 8 and 60 or 55) + totalAxis()) then'
match_indent = true
times = 1
```

Find the line in the [game dump](#debug-mode) first, and check how many times it appears: `times` makes the patch warn if the count changes in a later version of the game. Before you patch a line, look around it for what else it controls and what feeds it, as the trench clock and the timer's reset here: a number of 50 or less would send a wave every second until wave 5.

### Code on a timer

[`QM.Events.after`](#game-events-qmevents) runs a function after some seconds of battle. Its clock stops while the game is paused, and timers left over are dropped when the battle ends. A function that starts its own timer again repeats:

```lua
-- On a timer: a message every 30 seconds of battle (the clock stops while the game is paused).
local function every_30_seconds()
  anounceStuff("EXAMPLE MOD: 30 MORE SECONDS")
  QM.Events.after(30, every_30_seconds, "example_mod")
end

QM.Events.on("battle_start", function()
  QM.Events.after(30, every_30_seconds, "example_mod")
end, "example_mod")
```

`anounceStuff(text)` is the game's own message: a line in the middle of the battle screen that fades.

### Draw on the battle screen

The game draws a battle in `drawState0` (in `includes/drawFiles.lua`), moved by the camera: a point on the map is drawn at its own `x`, `y`, and a point fixed on the screen at `x + player.screenx`, `y + player.screeny`. Wrap `drawState0` to draw over everything the game draws there, its bars and menus included:

```lua
-- Drawing on the battle screen, over everything the game draws there.
local draw_battle = drawState0
function drawState0(...)
  local r = { draw_battle(...) }
  -- The battle is drawn moved by the camera: add player.screenx and screeny to stay put.
  local x, y = 1180 + player.screenx, 560 + player.screeny
  love.graphics.setColor(0, 0, 0, 0.6)
  love.graphics.rectangle("fill", x, y, 80, 30)
  love.graphics.setColor(1, 1, 1, 1)
  love.graphics.printf("SANDBAGS", x, y + 8, 80, "center")
  return unpack(r)
end
```

- Under the game's bars and menus, but over the map and its soldiers: put the call in a pattern patch on `displayMousePromptIcons()` in `includes/drawFiles.lua`, `position = "before"`, `times = 1`. That line comes after the map, the soldiers, the explosions and the weather, and before the faces, the bottom bar and the hover text.
- Set the colour back to white (`setColor(1, 1, 1, 1)`) when you are done, so nothing drawn after your code is tinted.
- The game's screen is 1280 by 720.

### A button in the battle

A button is a box the game watches for clicks: `Button.new(x, y, width, height, label, status, hoverable, tooltip)` ([Game reference](#game-reference)). In a battle the game makes its list of buttons again every 0.05 seconds (`buttonEngine`), so a button of your own goes back in each time, at the box you draw:

```lua
-- A button on the box. The game makes its list of buttons again every 0.05 seconds, so the
-- button goes back in each time it does.
local build_buttons = buttonEngine
function buttonEngine(...)
  local r = { build_buttons(...) }
  if butCpt == 0 then                     -- the list was made again just now
    buttons[#buttons + 1] = Button.new(1180 + player.screenx, 560 + player.screeny, 80, 30,
      "example_mod_sandbags", "active", true, "Sandbags: click a spot")
  end
  return unpack(r)
end
```

- A click on it calls the global function named after its label with `Button` added: `example_mod_sandbagsButton()`, in the next recipe.
- The tooltip shows by the mouse while it is over the button (`hoverable` is `true`).
- Start labels with your mod id, and keep the game's own words out of them anywhere: a label that contains `troop_`, `veh_`, `icon_`, `skill_` or another of those in [Game reference](#game-reference) goes to the game's code instead, and one that contains `mnb2` shows other hover text.
- The button has no picture of its own: draw one where it is, as in the recipe before.

### Charge for a button

Classic's own buttons cost tactical points, `player.tp`. A button of your own can too: check, take them, or refuse with the game's own line and sound. The Campaign has no tactical points, so here the button is free there:

```lua
-- Paying for it: tactical points in Classic and its modes. The Campaign has none, so it is free
-- there. noTp() is the game's own "not enough TP" line and sound.
function ExampleMod.pay(tp)
  if player.gameType ~= 1 then return true end
  if player.tp < tp then noTp() return false end
  player.tp = player.tp - tp
  return true
end
```

The next recipe calls it as the sandbags go down. In the Campaign, a [commander resource](#resources) such as command points does the same job: `QM.Resources.can`, `spend` and `give`.

### A click on the map after a button

A button that needs a spot sets `mousePrompt`: the next click goes to the code for that number instead of moving the squad. The game's numbers are 1 to 109 and QuarterMaster's start at 9001, so take one between them for your mod:

```lua
-- The next click goes to the mod. The game's prompts are 1 to 109 and QuarterMaster's from
-- 9001: take a number of your own between them.
ExampleMod.SANDBAGS_PROMPT = 5101

-- A click on the button calls <label>Button.
function example_mod_sandbagsButton()
  buttoned = 1                            -- this click is the button's: no move order
  mousePrompt = ExampleMod.SANDBAGS_PROMPT
  mousePromptLock = 1                     -- the prompt waits for the next click
end

-- The click on the map after the button: sandbags where it lands. qm.toml calls this first
-- thing in love.mousereleased (main.lua makes that function after this file loads).
function ExampleMod.released(x, y, button)
  if mousePrompt ~= ExampleMod.SANDBAGS_PROMPT or mousePromptLock ~= 0 then return end
  if button == 2 then
    mousePrompt = 0                       -- a right click puts the button away
  elseif button == 1 and distanceCheck(x, y, selectionX, selectionY) < 25 then  -- a click, not a drag
    mousePrompt = 0
    mousePromptLock = 1                   -- the game's own click code leaves this click alone
    if ExampleMod.pay(2) then
      QM.Map.place("sandBags", x + player.screenx, y + player.screeny)
      buildSound:clone():play()           -- the game's sound for building
    end
  end
end
```

The game's `love.mousereleased` is made in `main.lua` after the mods' modules load, so a wrapper made as the module loads would be replaced. A patch calls the module instead:

```toml
# The click after the button: first thing in love.mousereleased.
[[patches]]
[patches.pattern]
id = "example_mod:recipes_click"
target = "main.lua"
pattern = 'function love.mousereleased(x,y,button)'
position = "after"
payload = 'if ExampleMod and ExampleMod.released then ExampleMod.released(x, y, button) end'
match_indent = true
```

- `mousePromptLock = 1` keeps the button's own click from being taken as the spot, and on the spot's click it keeps the game from also moving the squad there. The game sets it back to 0 at the end of every click.
- `x`, `y` are on the screen: add `player.screenx` and `player.screeny` for the spot on the map.
- The game counts a release as a click only when it is within 25 pixels of the press (`selectionX`, `selectionY`); further away it is the end of a drag that selects soldiers.
- `QM.Map.place` needs `placed_objects` in `qm_features` ([Map objects](#map-objects)).

### Spawn soldiers and vehicles

Spawn through QuarterMaster's modules, so that factions and other mods' settings apply to what arrives:

```lua
-- Spawning: a Sherman of your own at wave 5, and four SS men at wave 10 (Classic's waves).
QM.Events.on("wave_start", function(wave)
  if wave == 5 then
    QM.Vehicles.spawn("sherman")
  elseif wave == 10 then
    QM.Waves.spawn({ units = { { unit = "ss", count = 4 } } })
  end
end, "example_mod")
```

| Function | Spawns |
|---|---|
| [`QM.Vehicles.spawn(tag, x, y)`](#vehicles-qmvehicles) | A vehicle of either side, by its tag, with every mod's settings. Needs `vehicles`. |
| [`QM.Waves.spawn(entry, x, y)`](#the-enemys-waves-qmwaves) | Enemy soldiers and vehicles, as a `[[waves]]` entry lists them, where the game sends the enemy unless `x`, `y` are given. Needs `wave_tables`. |
| [`QM.Abilities.reinforce(reinforce, x, y)`](#commander-abilities-qmabilities) | Soldiers of the player's side, led by the AI, as an ability's `reinforce` lists them. |
| [`QM.Civilians.spawn(x, y)`](#civilians-qmcivilians) | A civilian. |

### Go through the soldiers

`player.deployedTroops` holds every soldier on the field, of both sides; the player's have `playerControlled` at 1. Change a field and the game uses it from then on ([Game reference](#game-reference) lists them):

```lua
-- Going through the soldiers: at each wave, the player's wounded soldiers get 10 health back,
-- with a line over each one. A soldier at 10 or less is out of action and is left alone.
QM.Events.on("wave_start", function(wave)
  for _, s in ipairs(player.deployedTroops) do
    if s.playerControlled == 1 and s.health > 10 and s.health < s.maxHealth then
      s.health = math.min(s.maxHealth, s.health + 10)
      floatyText(s, "+10")
    end
  end
end, "example_mod")
```

`floatyText(soldier, text)` is the game's line over a soldier. `player.deployedVehicles` holds the vehicles the same way.

Template: [`code-recipes`](#starting-from-a-template).

## The `QM` modules

Each of QuarterMaster's Lua modules is described next to what it changes, in the order of the wiki's pages:

| Module | What it covers | Where |
|---|---|---|
| [`QM.Sprites`](#qmsprites), `QM.Strings` | Image sizes and places; text written into the code | [Replacing art and sound](#replacing-art-and-sound-assets), [The `qm` Lua module](#the-qm-lua-module) |
| [`QM.Sounds`](#qmsounds) | Sound lines, and playing a line or a game sound | [Replacing art and sound](#replacing-art-and-sound-assets) |
| `QM.Where` | Where in the Campaign | [Game data](#game-data-qmtoml) |
| [`QM.Buffs`](#buffs-qmbuffs), [`QM.Perks`](#perks-qmperks) | Buffs, perks | [Buffs and perks](#buffs-and-perks) |
| [`QM.Skills`](#class-skills-qmskills) | Class skills | [Classes and skills](#classes-and-skills) |
| [`QM.Abilities`](#commander-abilities-qmabilities) | Commander abilities | [Commander abilities](#commander-abilities) |
| [`QM.Resources`](#resources-qmresources) | Batteries, stamina, command points | [Resources](#resources) |
| [`QM.Weapons`](#weapon-behaviour-qmweapons) | Weapon behaviour | [Weapon behaviour](#weapon-behaviour) |
| [`QM.Pools`](#pools-qmpools) | Loot and weapon pools | [Loot and weapon pools](#loot-and-weapon-pools) |
| [`QM.Ordnance`](#ordnance-qmordnance), `QM.Explosions`, `QM.Air` | Grenades, fire support, drones, aircraft | [Ordnance](#ordnance), [Fire support](#fire-support), [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) |
| [`QM.Vehicles`](#vehicles-qmvehicles) | Vehicles' numbers, turrets, overlays, guns, wrecks and debris | [Vehicle numbers](#vehicle-numbers), [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), [Vehicle wrecks and debris](#vehicle-wrecks-and-debris) |
| [`QM.Waves`](#the-enemys-waves-qmwaves), `QM.Campaign` | The enemy's soldiers; the Campaign's maps | [Campaign maps and waves](#campaign-maps-and-waves) |
| [`QM.Conditions`](#battle-conditions-qmconditions) | Battle conditions | [Battle conditions](#battle-conditions) |
| [`QM.Objectives`](#objectives-qmobjectives) | Objectives | [Objectives](#objectives) |
| [`QM.Maps`](#map-types-qmmaps) | Map types | [Map types](#map-types) |
| [`QM.Map`](#map-objects-qmmap) | Objects on the map | [Map objects](#map-objects) |
| [`QM.Structures`](#structures-qmstructures) | Walls, windows and cover | [Structures](#structures) |
| [`QM.Civilians`](#civilians-qmcivilians) | Civilians | [Civilians](#civilians) |
| [`QM.Art`](#unit-art-qmart) | Unit looks and held launchers | [Faction art and sound](#faction-art-and-sound) |
| [`QM.Events`](#game-events-qmevents), [`QM.Save`](#mod-data-in-the-save-qmsave), [`QM.Debrief`](#lines-after-a-battle-qmdebrief), [`QM.AI`](#the-ai-hook-qmai) | Events, the save, lines after a battle, the AI | [Events, saves and the AI](#events-saves-and-the-ai) |
| [`QM.Menu`](#qmmenu-functions), [`QM.Input`](#qminput-functions) | Menus and keybinds | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) |

**When to call them.** Every module is there when your module loads, before the game's `love.load`. Calls that define or change something (`define`, `set`, `register`, `add`, `edit`, `on`) can run then, at the top of your file, and keep working in every battle after. Calls that act on what is in a battle (`give`, `spawn`, `place`, `near`, a soldier's or vehicle's table) need a battle on: call them from a battle's events (`battle_start`, `wave_start`, a kill) or a battle button. Elsewhere, a keybind or a `game_loaded` handler included, check `player.gameState == 0` first.

---

# Events, saves and the AI

Lua that needs no patch: functions QuarterMaster calls when something happens in the game, a mod's values kept in the save, its lines on the screens after a battle, and orders the game's AI keeps to. Each is a `QM` module, used from a [module](#module-patches).

## Game events: `QM.Events`

Your code can answer what happens in the game without patching its lines: register a function for an event from a module, and QuarterMaster calls it when the event happens.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Events.on("battle_start", function()
  print("[Example Mod] a battle started")
end, "example_mod")

QM.Events.on("wave_start", function(wave)
  print("[Example Mod] wave " .. wave)
end, "example_mod")

QM.Events.on("game_saved", function(file)
  print("[Example Mod] the game saved " .. file)
end, "example_mod")

QM.Events.on("game_loaded", function(file)
  print("[Example Mod] the game loaded " .. file)
end, "example_mod")

QM.Events.on("vehicle_spawned", function(vehicle)
  print("[Example Mod] a " .. vehicle.tag .. " arrived with " .. vehicle.health .. " health")
end, "example_mod")

return ExampleMod
```

The events, by what they are about. Each needs `events` in `qm_features`, and some a feature of their own as well.

**Battles and saves**

| Event | Happens when | The handler gets |
|---|---|---|
| `battle_start` | A battle or mission begins. | nothing |
| `map_built` | A Campaign battle's map is built. | its builder or [map type](#map-types-map_types) (`nil` when the game chose), and the step |
| `map_type_built` | A [map type](#map-types-map_types) is built, in Classic or the Campaign. Needs `map_types` in `qm_features`. | the map type's id (`<mod id>:<key>`) and the seed |
| `wave_start` | A new wave starts in a wave mode, such as classic. A wave ends when the next one starts or the battle ends. | the wave number |
| `condition_start` | A Campaign battle starts, once for each of its three battle conditions. Needs `conditions` in `qm_features`. | the condition (a game condition's name or a new one's id) and its number |
| `objective_met`, `objective_failed` | An [objective](#objectives-qmobjectives) is met or failed: as it happens, or as the battle ends for one still open. Needs `objectives` in `qm_features`. | its id (the condition's) and its kind |
| `battle_won` | A battle ends in a win, before `battle_end`. | how: `"advanced"` (the squad reached the map's end) or `"held"` (a trench battle with fewer than 10 misses) |
| `battle_lost` | A battle ends in a loss, before `battle_end`. | how: `"retreated"`, `"squad_lost"` or `"overrun"` (a trench battle) |
| `battle_end` | The battle is over and the game is back in its menus. | nothing |
| `game_saved` | The game wrote a save file. | its name, such as `saveMNB3.lua` |
| `game_loaded` | The game read a save file into play (at start, and when it switches between saves). | its name |

`battle_won` and `battle_lost` need `combat_events` in `qm_features`.

**Soldiers**

| Event | Happens when | The handler gets |
|---|---|---|
| `soldier_killed` | A soldier of either side dies. | the soldier, the killer and the weapon ([Kills, promotions and battle results](#kills-promotions-and-battle-results)) |
| `promoted` | The player promotes a soldier. | the soldier and the new rank |
| `skill_level` | The player gives a soldier his next skill level, past the game's third too. | the soldier and his new skill level |
| `perk_gained` | A soldier gains a perk (at a promotion, or from `QM.Perks.give`). Needs `perks` in `qm_features`. | the soldier, the perk (a game perk's name or a new perk's id) and its number |

`soldier_killed`, `promoted` and `skill_level` need `combat_events` in `qm_features`.

**Vehicles**

| Event | Happens when | The handler gets |
|---|---|---|
| `vehicle_spawned` | A vehicle of either side spawns, once [`QM.Vehicles`](#vehicles-qmvehicles) has set its numbers. Needs `vehicles` in `qm_features`. | the vehicle's table (`tag`, `faction`, `health`, `x`, `y` ...) |
| `vehicle_fired` | A vehicle fires its main gun, a hit or a miss. Needs `vehicle_shots` (or `vehicle_overlays`) in `qm_features`. | the vehicle, and its target (a soldier's or vehicle's table) |
| `turret_fired` | A gun on one of a vehicle's [turrets](#turrets-on-a-vehicle) fires a round or a shot. Needs `vehicle_turrets` in `qm_features`. | the vehicle, the turret's `id`, and its target |
| `vehicle_destroyed` | A vehicle of either side is destroyed. | the vehicle, the killer and the weapon |

`vehicle_destroyed` needs `combat_events` in `qm_features`.

**Ordnance**

| Event | Happens when | The handler gets |
|---|---|---|
| `ordnance_fired`, `ordnance_blast` | [Ordnance](#ordnance-qmordnance) is thrown, fired or called in, or a thrown or rifle grenade goes off. | its id, then for `ordnance_fired` the soldier (and for a call-in, `"allied"` or `"axis"`), for `ordnance_blast` x and y |
| `explosion` | An explosion registered with `QM.Explosions` goes off. | its id, x and y |
| `ordnance_downed` | A [drone](#drones-loiter) or an [aircraft](#aircraft-that-land-lands) is shot down. | its id, x and y, and whose it was (`"allied"` or `"axis"`) |
| `ordnance_delivered` | An [aircraft](#aircraft-that-land-lands) comes down over its spot and delivers its soldiers, crates and healing. Needs `aircraft_ordnance` in `qm_features`. | its id, x and y, and whose it is |

**Civilians and the map**

| Event | Happens when | The handler gets |
|---|---|---|
| `civilian_hit` | A [civilian](#civilians-civilians) is hit. | the civilian, the soldier or vehicle that hit it (`nil` when none did), and the damage |
| `civilian_killed` | A civilian dies. | the civilian, the killer, and how: `"shot"`, `"explosion"` or `"fire"` |
| `civilian_revealed` | A hidden fighter shows himself. | the civilian and the enemy soldier he became |
| `structures_changed` | The [structures' zones](#structures-qmstructures) were matched to the map again: a building put down, fortified or destroyed. Needs `structures` in `qm_features`. | the count `QM.Structures.changed()` returns |

The civilian events need `civilians` in `qm_features`.

**Modes.** An event comes in every [game mode](#game-modes) where what it reports happens. `wave_start` comes in Classic, its start modes, rush and the special events; the Campaign and advanced trench mode have no waves. `map_built`, `condition_start`, `promoted`, `skill_level` and a promotion's `perk_gained` come in the Campaign only, and `map_type_built` in Classic and the Campaign. `battle_won` says `"advanced"` in the Campaign and `"held"` in advanced trench mode, and `battle_lost` says `"overrun"` only there.

| Function | Does |
|---|---|
| `QM.Events.on(name, handler, owner)` | Calls `handler` each time the event happens, with the values above. `owner`, usually your mod id, names the handler in the log. Returns an id. |
| `QM.Events.off(id)` | Stops a handler. |
| `QM.Events.emit(name, ...)` | Sends an event to every handler of `name`. Name your mod's own events `<mod_id>:<event>`, such as `example_mod:supply_drop`, so other mods can answer them too. |
| `QM.Events.after(seconds, fn, owner)` | Calls `fn` once, when the battle has gone on `seconds` more. Returns an id; `QM.Events.off(id)` cancels it. |

**Later in the battle.** `QM.Events.after` keeps time by the battle's own clock, which stands still while the game is paused, and runs `fn` protected, as a handler. What is still waiting when the battle ends is dropped, and a save does not keep it, so set it up again from `battle_start`. Two minutes into each battle, a half-track comes up:

```lua
QM.Events.on("battle_start", function()
  QM.Events.after(120, function()
    spawnHalfTrack()
  end, "example_mod")
end, "example_mod")
```

Every handler runs protected: an error is written to the log with its owner, and the game and the other handlers go on. A handler that fails three times in a row is removed. QuarterMaster finds battles and waves by watching the game once a frame, so a handler runs on the frame after the change, before the game's own update. Needs `events` in `qm_features`.

Template: [`events`](#starting-from-a-template).

### Ordnance, civilians and the map

The ordnance events report QuarterMaster's own [ordnance](#ordnance-qmordnance), not the game's. `ordnance_fired` comes for all of it; `ordnance_blast` only where a mod's thrown or rifle grenade (or a round fired as one) goes off, not for mortars, artillery, air strikes or drops. The civilian events need [civilians](#civilians) on the map. Here a line goes to the log where each one goes off, and the screen says so when the squad kills a civilian:

```lua
-- Ordnance and civilians: where a mod's thrown and rifle grenades go off (mortars and call-ins
-- send ordnance_fired only), and a line on the screen when the squad kills a civilian.
QM.Events.on("ordnance_blast", function(id, x, y)
  print("[Example Mod] " .. id .. " went off at " .. math.floor(x) .. ", " .. math.floor(y))
end, "example_mod")

QM.Events.on("civilian_killed", function(civilian, killer, how)
  if killer and killer.faction == "allied" then
    anounceStuff("A CIVILIAN WAS KILLED (" .. how .. ")")
  end
end, "example_mod")
```

### Kills, promotions and battle results

`soldier_killed`, `vehicle_destroyed`, `promoted`, `skill_level`, `battle_won` and `battle_lost` let a mod pay for kills, count losses, follow a soldier's training or answer a result. This tallies the battle's kills by weapon and shows them when it is won:

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

local tally = {}

QM.Events.on("battle_start", function()
  tally = {}
end, "example_mod")

QM.Events.on("soldier_killed", function(victim, killer, weapon)
  if victim.faction == "axis" and killer and killer.faction == "allied" then
    local key = weapon or "unknown"
    tally[key] = (tally[key] or 0) + 1
  end
end, "example_mod")

QM.Events.on("vehicle_destroyed", function(vehicle, killer, weapon)
  print("[Example Mod] a " .. vehicle.tag .. " was destroyed with " .. tostring(weapon))
end, "example_mod")

QM.Events.on("promoted", function(soldier, rank)
  print("[Example Mod] " .. soldier.name .. " is now rank " .. rank)
end, "example_mod")

QM.Events.on("battle_won", function(how)
  for weapon, n in pairs(tally) do
    print("[Example Mod] " .. n .. " killed with " .. weapon)
  end
end, "example_mod")

QM.Events.on("battle_lost", function(how)
  print("[Example Mod] the battle was lost: " .. how)
end, "example_mod")

return ExampleMod
```

The killer is the soldier or vehicle whose damage came last, or `nil` when none did (a mine, fire on the ground). The weapon is one of these:

| Weapon | Meaning |
|---|---|
| a weapon tag, such as `"m1"` | The killer's gun. |
| an ordnance id, such as `"example_mod:shell"` | [Ordnance](#ordnance-qmordnance) that QuarterMaster set off. |
| `"explosion"` | Any other explosion: a grenade, a shell, a mine, a vehicle blowing up. The killer is who fired it, when the game knows. |
| `"vehicle_gun"` | A vehicle's machine gun. The killer is the vehicle. |
| `"melee"` | Hand to hand. |
| `"bleed"` | A wounded soldier bled out. The killer is who made the wound. |
| `"fire"` | The soldier burned, or stood in fire. |
| `nil` | The game killed the soldier some other way. |

Soldiers and vehicles often die on the frame after the shot that downed them; the event comes then, with that shot's killer and weapon. Each death is reported once. A soldier who climbs into a vehicle or leaves at the map's edge is taken off the field, not killed, so no event comes. A crew member killed inside a vehicle is reported, and so is the body the game puts down for a crew member it has no soldier for. A faction's `hooks.lua` listens the same way.

QuarterMaster wraps the game's damage functions only once a mod listens for one of these five events, so a mod without them costs nothing. Needs `combat_events` in `qm_features`.

## Mod data in the save: `QM.Save`

A mod's own values, kept in the save being played: they last from battle to battle and come back when the game loads the save. This counts the Axis soldiers the squad kills over every battle on the slot, and keeps a record of the battles it wins:

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Events.on("soldier_killed", function(victim, killer, weapon)
  if victim.faction == "axis" and killer and killer.faction == "allied" then
    local kills = QM.Save.get("example_mod", "kills") or 0
    QM.Save.set("example_mod", "kills", kills + 1)
  end
end, "example_mod")

QM.Events.on("battle_won", function(how)
  local record = QM.Save.get("example_mod", "record") or { wins = 0, by = {} }
  record.wins = record.wins + 1
  record.by[how] = (record.by[how] or 0) + 1
  QM.Save.set("example_mod", "record", record)   -- get gives a copy, so set it again
end, "example_mod")

QM.Events.on("game_loaded", function(file)
  print("[Example Mod] kills on this slot so far: " .. (QM.Save.get("example_mod", "kills") or 0))
end, "example_mod")

return ExampleMod
```

| Function | Does |
|---|---|
| `QM.Save.get(mod_id, key)` | The value, or `nil`. A table comes back as a copy: change it, then `set` it again. |
| `QM.Save.set(mod_id, key, value)` | Keeps the value; `nil` removes the key. Returns false, and the log says why, when no save is loaded yet. |
| `QM.Save.all(mod_id)` | A copy of all the mod's keys and values. |
| `QM.Save.clear(mod_id)` | Removes all of them. |

- **The mod's id** is the first value of each call: your `id` from mod.json, so the launcher can name whose values they are.
- **A value** is a number, a string, a boolean, or a table of them whose keys are strings or numbers, up to 16 tables deep. A function, a table that holds itself, or a key of another kind is an error that names the key.
- **When it reaches the disk.** A value is in the game's save table at once, and on disk the next time the game saves, as everything else in the save is. Each save keeps its own values: another save slot starts without them.
- **A mod that is turned off** leaves its values in the save, and the game ignores them. The launcher's Saves screen lists each mod's values in the slot's dossier, under Mod data, where a player can remove them (a backup is made first). Once no profile on the slot loads the mod, Clean up offers them too.

Needs `mod_save` in `qm_features`.

## Lines after a battle: `QM.Debrief`

A mod's own lines on the screens after a battle: under MISSION SUCCESSFUL when the battle is won, and under the tip when it is lost. This puts the slot's kill count from [`QM.Save`](#mod-data-in-the-save-qmsave) on both:

```lua
QM.Debrief.add("example_mod", function(result)
  local kills = QM.Save.get("example_mod", "kills") or 0
  if result.won then
    return "AXIS SOLDIERS KILLED ON THIS SLOT: " .. kills
  end
  return { "THE SQUAD IS LOST.", "AXIS SOLDIERS IT KILLED: " .. kills }
end)
```

| Function | Does |
|---|---|
| `QM.Debrief.add(owner, fn)` | Calls `fn(result)` as each of the two screens opens, and returns an id. `fn` returns a line, a list of lines, or `nil` for none. |
| `QM.Debrief.remove(id)` | Stops one. |
| `QM.Debrief.lines(result)` | Every handler's lines, in the order they were added, to check them yourself. |

- **The result** is `{ won = true }` or `{ won = false }`, with `how`: the reason [`battle_won` or `battle_lost`](#kills-promotions-and-battle-results) gave, such as `"advanced"`, or `nil` when the game gave none.
- **When it is asked.** Once as a screen opens, after the battle's events, so a line can read what the battle left: the save, or a count the mod kept. It is not asked again while the screen stays open.
- **Room.** Three lines on the won screen and four on the lost one, from every mod together in the order their handlers were added; the rest are left off. Each line is centred in 900 pixels, in the game's white with a black outline, and fades with the screen. A line wider than that wraps over the next, so keep it short.
- **An error** in `fn` is logged as a warning, and that handler's lines are left off.

Needs `debrief_lines` in `qm_features`.

## The AI hook: `QM.AI`

The game's AI chooses, for each soldier and vehicle, where to go, what to shoot and when to stop. A mod's Lua can check each of them a few times a second and give orders the game's AI keeps to. Here, Axis snipers pick out officers and radiomen, and tanks go for the nearest Allied vehicle:

```lua
local function alive(e) return e.dead ~= 1 and e.health > 0 end

-- Snipers: once a second, an officer or a radioman in sight, held for 20 s.
QM.AI.on({ side = "axis", class = "sniper" }, function(s)
  local now = QM.AI.order(s)
  if now and now.target then return end
  for _, e in ipairs(player.deployedTroops) do
    if e.faction == "allied" and (e.spec == "officer" or e.spec == "comms") and alive(e) and los3(s, e) then
      QM.AI.target(s, e)
      QM.AI.hold(s, 20)
      return
    end
  end
end, 1)

-- Tanks: the nearest Allied vehicle, looked for every 2 s.
QM.AI.vehicle({ side = "axis" }, function(v)
  local best, bd
  for _, e in ipairs(player.deployedVehicles) do
    if e.faction == "allied" and alive(e) then
      local d = (e.x - v.x) ^ 2 + (e.y - v.y) ^ 2
      if not best or d < bd then best, bd = e, d end
    end
  end
  if best then QM.AI.target(v, best) end
end, 0.5)
```

| Function | Does |
|---|---|
| `QM.AI.on(filter, fn[, rate])` | Calls `fn(soldier, dt)` for each living soldier the filter picks, `rate` times a second (2 when left out, from 0.1 to 30); `dt` is the time since his last call. Returns a handle. |
| `QM.AI.vehicle(filter, fn[, rate])` | The same for vehicles: `fn(vehicle, dt)`. |
| `QM.AI.off(handle)` | Stops a hook. True when there was one. |
| `QM.AI.target(who, enemy)` | `who` (a soldier or a vehicle) fires at `enemy`, a soldier or a vehicle of the other side, whenever he can. `nil` clears it. False when it can't be his target: dead, of his own side, or, for a soldier, a vehicle the game's soldiers don't fire at. |
| `QM.AI.worth(vehicle)` | True when the game's soldiers fire at the vehicle: someone is aboard, or it is one of the armed kinds they always fire at (`m10`, `greyHound`, `m20`, `halfTrack`, `flakPanzer`, `sdkfz222`). A horse cart only counts while its gunner is aboard. |
| `QM.AI.move(who, x, y[, force])` | `who` goes to `x`, `y`, as the player's own move order; with `force`, he doesn't stop on the way. The order ends once he is there. |
| `QM.AI.hold(who[, seconds])` | `who` stays where he is, still fighting; for good without `seconds`. |
| `QM.AI.state(soldier, pose[, seconds])` | A soldier holds one of the game's poses: `idle`, `aim` and `proneAim`, in which he fights, or `observe`, `point`, `call`, `analyze` and `brief`, in which he doesn't. `nil` clears it. |
| `QM.AI.clear(who)` | Every order on `who`. |
| `QM.AI.order(who)` | The orders on `who` now: `{ target, move = { x, y, force }, hold, state }`, or `nil`. |
| `QM.AI.is_vehicle(e)` | True for a deployed vehicle. |

- **The filter** has `side` (`"allied"` or `"axis"`). For soldiers it also takes `unit` (`base` for the side's plain soldiers, whose game tag is their side, or a unit tag: `sarge`, `officer`, `jager`, `ss` ...) and `class` (`sniper`, `gunner`, `medic`, `comms`, `officer`, `rifle` ...; a soldier with no class yet is `""`). For vehicles it takes `tag` (`sherman`, `tiger` ...). Each takes a name or a list; `{}` picks everyone. A key it doesn't know is left out, with a line in the log.
- **The calls are spread out:** each soldier's comes at its own point in the period, so 200 soldiers at 2 a second are about 20 calls a frame. A hook that fails is reported in the log and called again next time.
- **A target** goes through the game's own choice: the soldier prefers the enemy as he would one the player marked for him, aiming and firing at it with his own weapon. He takes it once it is in his line of sight and within the distance he sees enemies at, or spotted and within 1280 px; until then he goes on fighting the enemy the game chose. A machine gunner doesn't take marks: he fires at the enemies he finds himself, switching between them shot by shot, so once the ordered enemy is among those, he fires at that one alone. A soldier ordered to target a vehicle aims at it once he stands still with it in sight; the order ends when no one is left aboard and the game's soldiers would stop firing at it. A vehicle engages an ordered target in sight on its turns, with the game's own shot, in place of the target it chose, or when it chose none. A vehicle's [overlays](#overlays-images-on-a-vehicle) that follow the target turn to it too, and its [turrets](#turrets-on-a-vehicle) take it when they can. A target that dies ends the order.
- **Orders hold** against the game's AI: each frame, after the game's own update, a moving or holding soldier's destination is put back, and a pose is kept on. A soldier who is pinned still takes cover as the game has him.
- **Not saved:** orders are gone after a load; hooks are called again and give them anew.

Needs `ai_hook` in `qm_features`.

Template: [`ai-hook`](#starting-from-a-template).

---

# Settings, keybinds and menus (`config.toml`)

QuarterMaster builds three screens into the game's main menu and fills them from every mod's `config.toml`:

- **Mod Settings**: one tab per mod with its options, 14 to a page; a mod with more gets page buttons, and the mouse wheel turns the pages.
- **Keybinds**: every mod's keybinds plus the game's own controls, all rebindable.
- **Mod Operations**: cards that open a mod's page or start a mod's game mode.

The screens appear when at least one enabled mod has a config. In Lua they are `QM.Menu` and `QM.Input`; since they may be absent, test before use (`if QM and QM.Menu then`).

`config.toml` starts with the mod's name as its tab shows it, `name = "Example Mod"`. Settings and keybinds are stored under the mod's `id` from `mod.json`.

## Options

```toml
name = "Example Mod"

[[options]]
id = "double_xp"
label = "Double XP"
type = "checkbox"
default = false
description = "Soldiers earn experience twice as fast."

[[options]]
id = "squad_size"
label = "Squad Size"
type = "cycle"
options = [6, 8, 12]
labels = ["Small (6)", "Medium (8)", "Large (12)"]
default = 6
description = "How many soldiers you can field."
```

| Key | Meaning |
|---|---|
| `id` | The option's name in code. |
| `label` | The text on its row. |
| `type` | `"checkbox"` (on/off), `"cycle"` (step through a list), `"button"` (run an action), or `"submenu"` (a row that opens a page of options, [below](#grouping-options-in-a-submenu)). |
| `default` | The starting value. |
| `description` | The tooltip. |
| `options` | For `cycle`: the values, as numbers or text. |
| `labels` | For `cycle`: the text shown for each value; without it, the values themselves. |
| `button_text` | For `button`: the text on the button. |
| `on_click` | For `button`: the global function to call, by name ([below](#acting-when-an-option-changes)). |
| `show_if` | Show the option only when another option has a certain value (below). |
| `submenu` | Show the option inside a submenu: the `id` of a `"submenu"` option. |
| `aliases` | Extra names the value is also stored under ([below](#reading-an-option-in-lua)). |

The launcher's mod page has an Options tab that edits the same options outside the game.

Template: [`options`](#starting-from-a-template).

### Showing an option only when it applies

```toml
[[options]]
id = "difficulty"
label = "Difficulty"
type = "cycle"
options = ["Normal", "Hard", "Custom"]
default = "Normal"

[[options]]
id = "custom_enemy_count"
label = "Extra Enemies"
type = "cycle"
options = [1, 2, 3]
default = 1
show_if = { id = "difficulty", value = "Custom" }
```

`show_if` names another option of the same mod, with `value` for one value or `values = ["Hard", "Custom"]` for several. For a checkbox, `value = true` also matches a value saved as `1`, and `false` matches `0`. A hidden option keeps its value, in the game and in the launcher alike.

### Grouping options in a submenu

A `"submenu"` option is one row that opens a page of its own. Each option on that page names it in its `submenu` key:

```toml
[[options]]
id = "double_xp"
label = "Double XP"
type = "checkbox"
default = false

[[options]]
id = "advanced"
label = "Advanced"
type = "submenu"
description = "Finer settings for experienced players."

[[options]]
id = "xp_for_medics"
label = "Medics Earn XP"
type = "checkbox"
default = true
submenu = "advanced"

[[options]]
id = "xp_cap"
label = "XP Cap"
type = "cycle"
options = [100, 200, 500]
default = 200
submenu = "advanced"
```

- In the game, the Advanced row opens a page with Medics Earn XP and XP Cap, and **Back** returns to the mod's first page. In the launcher, Advanced is a group that opens in place.
- A submenu holds no value, so it takes no `default`. The options in it are stored and read like any other: `QM.settings.example_mod.xp_cap`.
- A submenu can sit inside another and have a `show_if`, and options in it can use `show_if` as usual.
- An option whose `submenu` names no `"submenu"` option of the same mod is shown on the mod's first page.
- Needs `config_submenus` in `qm_features`: without it, an older QuarterMaster would load the mod with no options at all.

### Reading an option in Lua

The current value is in three places. Pick one and stay with it.

| Where | Example | Value of a checkbox | Notes |
|---|---|---|---|
| `QM.settings.<mod_id>.<option_id>` | `QM.settings.example_mod.double_xp` | `true` / `false` | The clearest. Separate per mod, so names can't clash. |
| `modSettings.<name>` | `modSettings.double_xp` | `1` / `0` | One table shared by all mods. |
| `player.option_<name>` | `player.option_double_xp` | `1` / `0` | On the save table, like the game's own options. |

```lua
if QM and QM.settings.example_mod and QM.settings.example_mod.double_xp then
  xpGain = xpGain * 2
end
```

Where the option acts is your code's choice. Double XP acts where the game gives experience, `giveXp`, wrapped so the original still runs:

```lua
-- Double XP at work: the game gives a soldier experience through giveXp(soldier, xp).
local give_xp = giveXp
function giveXp(dude, xp, ...)
  return give_xp(dude, ExampleMod.xpFor(xp), ...)
end
```

`ExampleMod.xpFor` is the check above in a function: it doubles the number while the option is on, and returns it as it was otherwise. The option is read on each call, so a change in the menu works from the next soldier's experience on.

In `modSettings` and `player` a checkbox is the number 1 or 0, as the game's own options are. Lua treats 0 as true, so compare with `== 1`: `if modSettings.double_xp then` is always true. Those two tables store each option under several names: its `id`, the id in camelCase (`doubleXp`), both with `Enabled` added (`doubleXpEnabled`), and anything in `aliases`, which keeps older code that reads a particular name working.

Settings are saved in `saveModSettings.lua` in the game's save folder and loaded before your module's code at `love.load` runs. Each launcher profile keeps its own copy: a change in the game's menu goes into the profile that ran it, and one in the launcher's Options tab into the active profile.

### Acting when an option changes

Your code reads an option declared in `config.toml` when it needs the value. To run code the moment the player changes one, register the option from Lua instead, with a `set` function:

```lua
if QM and QM.Menu then
  QM.Menu.registerOption("example_mod", "Example Mod", {
    id = "double_xp",
    label = "Double XP",
    type = "checkbox",
    default = false,
    description = "Soldiers earn experience twice as fast.",
    set = function(value) print("double_xp is now", value) end,
  })
end
```

A `button` option runs a function when clicked. In `config.toml`, `on_click` names a global function; a dotted name reaches one level into a global table:

```toml
[[options]]
id = "reset_stats"
label = "Reset Statistics"
type = "button"
button_text = "RESET"
on_click = "ExampleMod.resetStats"
```

Registered from Lua, `on_click` can be the function itself:

```lua
QM.Menu.registerOption("example_mod", "Example Mod", {
  id = "reset_stats",
  label = "Reset Statistics",
  type = "button",
  button_text = "RESET",
  on_click = function() ExampleMod.resetStats() end,   -- or a name: "ExampleMod.resetStats"
})
```

Register options at startup, in your module's setup code after the `require`.

### Other places to declare a config

| Where | Notes |
|---|---|
| `config.toml` | The usual place. |
| A `[config]` table in `qm.toml` | The same keys, nested: `[[config.options]]`, `[[config.keybinds]]`. Keeps a small mod to one file. |
| `config.lua` | The older format (`return { name = ..., options = { ... } }`), still read. It is read as text, not run, so keep it to plain tables. |
| `QM.Menu.registerOption` / `QM.Input.registerAction` in Lua | For an option with a callback, or one built at run time. |

QuarterMaster uses the first of these it finds, in this order: `config.toml`, the `[config]` table, `config.lua`.

## Keybinds

```toml
[[keybinds]]
id = "example_mod_ping"
name = "Ping Location"
category = "Orders"
tab = "Example Mod"
default = "t"
modifiers = ["ctrl"]
description = "Marks the spot under the cursor."
on_trigger = "ExampleMod.onPing"
```

```lua
function ExampleMod.onPing()
  local x = love.mouse.getX() + player.screenx    -- screen position to map position
  local y = love.mouse.getY() + player.screeny
  print("[Example Mod] ping at", x, y)
end
```

| Key | Meaning |
|---|---|
| `id` | The action's name. All mods share keybind ids, so start yours with your mod id. |
| `name` | The text in the Keybinds list. |
| `category` | A heading inside the tab. |
| `tab` | The tab it appears under; without it, "Uncategorized". |
| `default` | The key: a LÖVE key name such as `"t"`, `"f6"`, `"space"`, `"kp1"`, or a mouse button `"mouse1"` to `"mouse8"`. |
| `modifiers` | Keys held with it: any of `"ctrl"`, `"shift"`, `"alt"`. `default` can also hold a combination: `"ctrl+shift+t"`. |
| `secondary` | A second key for the same action. |
| `description` | The tooltip. |
| `on_trigger` | The function to call, by a name reachable from the global table: `"ExampleMod.onPing"`. |

Players rebind keys on the Keybinds screen, and bindings are saved in `saveKeybinds.lua`. A key that triggers a mod action is not passed on to the game.

Template: [`keybind`](#starting-from-a-template).

### A keybind that gives an order

A keybind's function runs in the menus too, so one that gives an order checks for a battle first, and for what the game's own move order checks: not paused, and the squad off the boat. This one sends the selected soldiers to the spot under the cursor, setting what the game's move order sets:

```toml
[[keybinds]]
id = "example_mod_rally"
name = "Rally Selected Soldiers"
category = "Orders"
tab = "Example Mod"
default = "g"
modifiers = ["ctrl"]
description = "Sends the selected soldiers to the spot under the cursor."
on_trigger = "ExampleMod.onRally"
```

```lua
-- An order: the selected soldiers move around the spot under the cursor, spread out, and stay
-- selected. In a battle only, not while paused or before the squad is off the boat.
function ExampleMod.onRally()
  if player.gameState ~= 0 or pause ~= 0 or player.landed ~= 1 then return end
  local x = love.mouse.getX() + player.screenx
  local y = love.mouse.getY() + player.screeny
  for _, s in ipairs(player.deployedTroops) do
    if s.selected and s.playerControlled == 1 and s.onFire <= 0 then
      s.targetx, s.targety = x + 50 - randNbr(100), y + 50 - randNbr(100)
      sanityCheck(s)                                     -- the game's: keeps the spot on the map
      if s.pinned == 0 then s.state = "idle" end
      s.stateTimer, s.targetPointer, s.temporaryStop = 0.3, 0, 0
    end
  end
end
```

A soldier's `selected`, `playerControlled`, `onFire`, `pinned` and `targetx`, `targety` are the game's own fields ([Game reference](#game-reference)). `player.gameState` is `0` while a battle is on.

### Other ways to use a keybind

**Attach the function in Lua** instead of naming it in the config, for a local function or a closure:

```lua
if QM and QM.Input then
  QM.Input.onTrigger("example_mod_ping", function() ExampleMod.onPing() end)
end
```

**Test whether a key is held**, for something that happens every frame while it is down:

```lua
function ExampleMod.update(dt)
  if QM and QM.Input and QM.Input.isDown("example_mod_ping") then
    -- held this frame
  end
end
```

**Register the whole action in Lua**, for keybinds made at run time. It takes the config's keys, and `on_trigger` may be a function:

```lua
QM.Input.registerAction({
  id = "example_mod_mark",
  name = "Mark Target",
  category = "Orders",
  tab = "Example Mod",
  default = "m",
  on_trigger = function() print("marked") end,
})
```

The game's own controls are on the "Vanilla Controls" tab and can be rebound too. Their ids, for `QM.Input.isDown`: `camera_left`, `camera_right`, `squad_halt`, `grouping`, `alt_move`, `selection_mod`, `deselect`, `pause`, `toggle_faces`, `fade_roofs`, `tactical_view`, `windowed`, `fullscreen`, and `group_0` to `group_9` (the game uses 1 to 6 for control groups and 7 to select every soldier; 8, 9 and 0 do nothing in it).

### QM.Input functions

| Function | Does |
|---|---|
| `isDown(actionId)` | True while the action's key or combination is held. |
| `onTrigger(actionId, fn)` | Sets the function an action calls, before or after the action is registered. |
| `trigger(actionId)` | Runs the action's function as if its key were pressed. |
| `registerAction(def)` | Adds an action, or updates one with the same id. |
| `isBindingDown("ctrl+t")` | True while that combination is held, without an action. |
| `setBindingSlot(actionId, slot, combo)` | Sets the primary (`1`) or secondary (`2`) binding. |
| `clearBinding(actionId)`, `clearBindingSlot(actionId, slot)` | Unbinds. |
| `resetAction(actionId)`, `resetTab(tab)` | Restores defaults. |
| `findConflict(actionId, combo, slot)` | The id of another action already using that combination, if any. |
| `formatKey("ctrl+t")` | The display form, `"CTRL+T"`. |
| `saveCurrentKeybinds()`, `loadSavedKeybinds()` | Writes and reads `saveKeybinds.lua`. |

## Mod Operations: cards and pages

A **mode** is a card on the Mod Operations screen. A **page** is a simple screen with a title, text and one action button.

```toml
[[modes]]
id = "example_briefing"
title = "Example Operation"
subtitle = "A sample mission"
description = "Opens the briefing for the example operation."
priority = 50
on_click = "page:briefing"

[[pages]]
id = "briefing"
title = "Example Operation"
content = "Hold the line for ten minutes. Reinforcements arrive at dawn."
action_label = "Begin"
action_on_click = "exampleStartOperation"
```

```lua
function exampleStartOperation()        -- a plain global function
  print("[Example Mod] operation started")
end
```

| Mode key | Meaning |
|---|---|
| `id`, `title` | Required. |
| `subtitle`, `description` | Text on the card, and its tooltip. |
| `icon` | An image on the card, as a path the game can open, such as `Mods/ExampleMod/card.png`. |
| `priority` | Cards with higher numbers come first. Default 50. |
| `on_click` | `"page:<page id>"` opens one of your pages; any other text names the function to call. |

| Page key | Meaning |
|---|---|
| `id`, `title` | Required. |
| `content` | The text. |
| `action_label` | The text of the action button; without it there is no button. |
| `action_on_click` | The function the button calls, as for `on_click`. |

A function name in `on_click` or `action_on_click` is a global function (`exampleStartOperation`) or one a level into a global table (`ExampleMod.start`; a dotted name in a card or page needs QuarterMaster 2.1.0). It is looked up when the click happens, so the function may be defined after the card. From Lua, use `QM.Menu.registerMenuButton(def)` and `QM.Menu.registerPage(def)`, where `on_click` and `action_on_click` may also be functions. Give a card or page registered from Lua its `modId`, so `page:<page id>` finds your page.

Template: [`mod-operations`](#starting-from-a-template).

## A fully custom screen

For a screen you draw yourself, ask for a page number and give two functions: one draws, one makes the buttons. This one counts the battles fought since the game started, with a button that starts the count again and one back to the main menu:

```lua
local battles = 0                        -- battles fought since the game started
QM.Events.on("battle_end", function() battles = battles + 1 end, "example_mod")

local function draw()
  love.graphics.printf("Example Mod statistics", 50, 200, 800, "left")
  love.graphics.printf("Battles fought: " .. battles, 50, 240, 800, "left")
  love.graphics.printf("Back", 35, 690, 100, "left")     -- the labels of the buttons below
  love.graphics.printf("Reset", 135, 690, 100, "left")
end

local function registerButtons()
  -- Button.new(x, y, width, height, label, status, hoverable, tooltip)
  buttons[#buttons + 1] = Button.new(32, 686, 60, 30, "example_mod_back", "active", true, "Back")
  buttons[#buttons + 1] = Button.new(132, 686, 70, 30, "example_mod_reset", "active", true, "Start the count again")
end

function example_mod_backButton()  -- clicking a button calls the global <label>Button
  menuPage = 1                     -- 1 is the main menu
end

function example_mod_resetButton()
  battles = 0
end

local pageNumber = QM.Menu.allocatePage("example_mod", "stats", draw, registerButtons)
-- Open it from anywhere with: menuPage = pageNumber
```

The game shows whichever screen `menuPage` holds. `allocatePage` hands out numbers from 100 up so mods never collide, and returns the same number for the same mod id and page id; `QM.Menu.getPage("example_mod", "stats")` looks one up. A button's click handler is always the global function named after its label plus `Button`; every mod shares that name, so start your labels with your mod id.

Template: [`mod-operations`](#starting-from-a-template).

### QM.Menu functions

| Function | Does |
|---|---|
| `registerOption(modId, modName, def)` | Adds or replaces an option. |
| `getOptionValue(modId, def)`, `setOptionValue(modId, def, value)` | Reads or sets an option by its definition table (`{ id = "double_xp" }` is enough). Setting saves at once. |
| `getVisibleOptions(modId)` | The mod's options whose `show_if` currently passes. |
| `isOptionShown(modId, def)` | Whether one option's `show_if` passes now. |
| `openSubmenuPage(modId, submenuId)`, `closeSubmenuPage(modId)`, `currentSubmenu(modId)` | Opens one of the mod's submenus on its options page; goes up one level (false when already at the top); the submenu open now, or `nil` for the top page. |
| `registerMenuButton(def)`, `registerPage(def)` | Adds a Mod Operations card or a simple page. |
| `allocatePage(modId, pageId, drawFn, buttonsFn)`, `getPage(modId, pageId)` | Custom screens. |
| `saveCurrentSettings()`, `loadSavedSettings()` | Writes and reads `saveModSettings.lua`. |
| `PAGE_MOD_MODES`, `PAGE_MOD_OPTIONS` | The screen numbers 85 and 86. `QM.Input.PAGE_CONTROLS` is 87. |

---

<!-- group: Working with other mods -->

# Working with other mods

Two mods often patch near the same line, and most of the time both apply: each inserts its code and QuarterMaster stacks the blocks. Trouble starts when one mod rewrites the very line another hooks, so the second mod's code lands in the wrong place or is lost. This page and [Compatibility patches](#compatibility-patches-and-adjusted-copies) cover the tools for that, lightest first. The launcher's Patches tab runs the same patch code as the game, so what it shows is what the game gets.

Words used on both pages:

- **A** is the patch being placed or changed: yours, or the one a compatibility patch changes.
- **B** is the other patch that A is placed on.
- A **site** is one place where A's own `pattern` matches the unchanged game file. A patch with `times = 3` can have three sites.
- A **block** is the code one patch inserted at a line.

The examples use three made-up mods: `example_mod` (yours), `other_mod` and `third_mod`.

Template: [`other-mods`](#starting-from-a-template).

## Name your patches and declare what you need

Two habits prevent most trouble:

- Give every patch an `id`. Everything on these pages refers to patches by name, `mod_id:patch_id`, with the mod id from `mod.json`, not the folder name; an `id` that already starts with its mod id (`example_mod:require`) is used as it is. Without an `id`, QuarterMaster numbers the patch by its place in the file, and the number changes as soon as you add a patch above it.
- If your mod builds on another, list it in `mod.json` under `requires` (it must be present) and `load_after` (your changes come after its changes).

A mod delivered as a `.zip` has its id, version and relationships read from the `mod.json` inside it, so all of this works for it too. If that `mod.json` can't be read, the zip loads under its file name, with a warning.

## Where your block goes at a shared line

When several mods insert at the same line, their blocks stack. In a profile set to dependency order (the default for new profiles), a mod that `requires` or loads after another has its block placed below that mod's blocks. Mods with no relationship, and profiles still on the older order, stack in load order. If "below the other mod's block" is all you need, `load_after` is enough.

To ask for the top or the bottom of the stack, add `stack` to a pattern or regex patch:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:require"
target = "main.lua"
pattern = 'require "includes/directives"'
position = "after"
payload = 'ExampleMod = require "includes/example_mod"'
stack = "last"               # or "first"
```

- `"first"` puts the block on top of the code at that line, so it runs first; `"last"` at the bottom. Both work in every stacking mode.
- In dependency order, a mod you need still stays above your block and a mod that needs yours below it, so a `"first"` block goes right below the last mod it needs.
- The hint stays with the block: code another mod adds later at that line never goes above a `"first"` block or below a `"last"` one, unless dependency order or a [stack rule](#stack-rules) says otherwise.
- Two blocks of one mod keep their usual order. Any other value is ignored with a warning.

## A patch that needs another patch

A pattern or regex patch can list the patches it depends on:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:use_helper"
requires = ["example_mod:add_helper", "other_mod:load_module"]
target = "main.lua"
pattern = 'tensionLoop:setLooping(true)'
position = "before"
payload = 'ExampleMod.useHelper()'
```

- Each entry is a patch name, or `mod_id:*` for all of a mod's patches.
- A needed patch in the same file runs first. If it did not apply (it found no line, or it is turned off), this patch is skipped too, with the warning `needs_patch`, and so is any patch that needs this one.
- A needed patch in another file is only checked for being loaded and on, since the game patches each file when it loads it.
- A name that matches no loaded patch gives a warning, and the patch still runs.
- When two patches need each other, the one that runs first is not checked and gets a warning.

This is separate from `requires` in `mod.json`, which is about whole mods.

## Anchors: placing your code on another mod's code

An anchor says "put my code next to the code that patch added", with your own `pattern` as the fallback when that patch isn't there. Add `[[patches.pattern.anchors]]` tables under the patch:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:after_other"
target = "main.lua"
pattern = 'require "includes/directives"'    # the fallback, used when other_mod is off
position = "after"
payload = 'print("[Example Mod] after Other Mod")'

[[patches.pattern.anchors]]
within = "other_mod:load_module"
edge = "end"                                 # after the last line of that patch's block
```

With `other_mod` on, your line goes directly after the last line of its block, not somewhere among the blocks at that line. With it off, your line goes after `require "includes/directives"`. An anchor on another mod's patch is used only when your `mod.json` lists that mod under `requires`; anchors on your own patches need nothing.

### The three kinds of anchor

**The other patch's first or last line.** `within` with `edge = "start"` (before B's first line) or `edge = "end"` (after B's last line), as above. It is used only when B's lines at that place close every block they open: an edge on a patch that ends inside an open `if` is never used.

**A line inside the other patch's code.** `within` with `pattern`:

```toml
[[patches.pattern.anchors]]
within = "other_mod:halt_fix"
pattern = "OtherMod.clearPath(soldier)"
exact = true
```

The text must be in the lines B wrote or kept at that place; lines a third mod added in between don't count. Without `exact`, `*` and `?` work as in a normal `pattern`; with `exact = true` the line must match exactly, spaces trimmed. The match must be unique unless you set `nth`.

**A line anywhere in the file.** `pattern` without `within` searches the whole file as it is at that point, other mods' changes included, to move a patch to a line another mod added.

### Anchor keys

| Key | Meaning |
|---|---|
| `within` | The other patch (B), as `mod_id:patch_id`. One patch only; `mod_id:*` is not allowed. |
| `edge` | `"start"` or `"end"`. Needs `within`; can't be combined with `pattern`. |
| `pattern` | The text to find: inside B's code with `within`, otherwise in the whole file. |
| `exact` | `true`: whole-line match, no wildcards. Default `false`. |
| `nth` | Which match to use (1 is the first) when the text is found more than once. |
| `position` | `"before"` or `"after"` the anchor line. Default: the patch's own `position`. |
| `b_site` | Which of B's places to use (0 is the first), when B matches in several places and A is at none of them. |
| `check` | A hash of B's boundary line, written by the launcher for edge anchors. Leave it out by hand. |

### How an anchor is chosen

A patch can list several anchors. At each of A's sites QuarterMaster tries them in order and uses the first that works, with A's own `pattern` as the last resort. An anchor on B works at a site only where B is at that same place (it inserts on the same line, rewrites it, or keeps it while rewriting the lines around it), and A is never inserted more times than it has sites. An anchor also makes B run before A, so that B's code is there to find; a priority or a `before`/`after` that says otherwise is dropped and reported.

An anchor is not used when:

- B or its mod is off, or B patches another file.
- The text is not in B's lines, or is there more than once without `nth`.
- B changed since the launcher made the edge anchor.
- Using it would make a loop of ordering rules with other anchors.

The patch then uses its own `pattern` at that site, and the patch report says why.

To move only some of A's sites, add a `sites` list next to `anchors` (`[[patches.pattern.sites]]`); the others keep A's own line. Each entry is `{ context = "<32 hex>", ordinal = 1 }`: a hash of the lines around the site in the unchanged game file, and which match it is among those with the same surroundings. The launcher's anchor picker and **Save as compatibility patch...** write them; they are not practical by hand.

### What can take anchors

`pattern` patches with `position = "before"` or `"after"`, and `regex` patches. An anchor on a `copy` or `module` patch, or with `position = "at"`, is skipped and reported, and B can never be a module patch.

An `at` pattern patch can take anchors only when it runs as separate edits ([next section](#keeping-lines-other-mods-need-apply_as)) and only keeps lines and adds new ones. Its anchors then say where to find its own lines: `within` alone looks for them inside B's code at that place (`nth` picks among several); `within` with `pattern`, or `pattern` alone, finds a line its own lines must contain exactly once. `edge` and an anchor `position` are skipped and reported.

A regex patch takes `anchors` and `sites` too, its sites being its matches in the unchanged game file. The anchor says where to search, and the regex changes or inserts at its match as usual:

- `within` alone searches only B's lines.
- `within` with `pattern`, or `pattern` alone, finds a line the regex must match exactly once.
- `edge` puts the payload in as whole lines before B's first line or after its last. It works only for a regex that inserts (not `"at"`) and uses no capture group in `payload` or `line_prepend`; otherwise the anchor is skipped with the reason `needs_capture`.

Leave `position` off a regex's anchor. Anchors on regex patches need `regex_anchors` in `qm_features`.

## Keeping lines other mods need: `apply_as`

An `at` patch removes the lines it matched and writes its payload in their place. If the payload repeats some of those lines, any code another mod attached to them is lost, and a later patch no longer finds its line. `apply_as = "edits"` on an `at` pattern patch runs it as separate edits instead:

```toml
[[patches]]
[patches.pattern]
id = "example_mod:new_profile_extra"
target = "main.lua"
pattern = '''
player = {}
newProfile(player)
'''
position = "at"
payload = '''
player = {}
newProfile(player)
ExampleMod.onNewProfile(player)
'''
apply_as = "edits"
```

QuarterMaster compares the pattern lines with the payload lines, ignoring indentation:

- A line both have is **kept**: it stays exactly as the game wrote it, and other mods can still attach code to it.
- Payload lines between kept lines are **inserted** next to the kept line above them (or below, at the top), and stack there like a `before` or `after` patch.
- Other lines are changed or removed in place.

Here both original lines are kept and only the third is added. (This case could be an `after` patch; `apply_as` earns its place when new lines sit between kept ones.)

- A pattern line with `*` or `?` is never kept; it counts as changed.
- The patch still needs all its pattern lines to match, in order. New lines another mod inserted between them are skipped over and stay where they are; lines another mod changed are never skipped.
- A place where one of your changed or removed lines has another mod's lines in the middle is skipped with the warning `edits_refused:split_change`, so no mod's code is removed.
- On a `before` or `after` patch with a multi-line pattern, `apply_as = "edits"` only does the skipping-over, so the patch still finds its lines when another mod's new lines sit between them.

The patch falls back to one replacement, with the warning `edits_refused:<reason>`, when:

| Reason | Cause |
|---|---|
| `ambiguous` | The lines can be paired in more than one way, often because of repeated `end` lines. |
| `scope` | A new line next to a kept line opens or closes a block, as when the payload wraps a kept `function` line in a new function. |
| `long_string` | A kept or new line is inside a long string or long comment. |
| `too_large` | The pattern and payload are too long to compare. |

### Two mods changing the same line

When two mods' `at` patches change the same game line, only the first change can stay: the second patch no longer finds the line. The launcher reports this as "both change line N" and offers to keep one mod's change or the other's. The patch whose change is dropped runs as separate edits and skips only that one, with the warning `hunk_skipped:<n>`, so its other edits still apply. A compatibility patch makes the same choice with [`skip_hunks`](#skipping-one-edit-of-an-at-patch). QuarterMaster does not merge two mods' changes to one line.

## Order and failures within one file

- `on_failure = "skip_mod"` skips the rest of that mod's patches **in that file only**, since the game patches each file when it loads it.
- `on_failure = "abort"` stops the game with a Lua error when it loads that file; the launcher reports it as an error before launch.
- Copy patches run before the pattern and regex patches of the same file, so those can patch the copied code. A copy that names a pattern or regex patch of the file in its `after` runs right after it instead; a `mod_id:*` rule never moves a copy.
- QuarterMaster adds a block of its own at the top of `main.lua` (the Steam safety code) and one at the end. A `prepend` copy goes below the top block and an `append` above the end block; an append that ends in a top-level `return` stays at the very end, with the warning `copy_after_footer:return`.
- No patch can match the lines QuarterMaster adds to `main.lua`. The lines it changes in place (the save folder line in `conf.lua`, the score upload in `includes/external.lua`) work as a `before` or `after` line, but a patch that would remove or rewrite one is not applied there (`matched_qm_startup_code: skipped`).

## Code checks

The launcher also reads what the patched code means, in the order the game runs it, and warns about combinations that probably don't do what their authors meant. These are warnings and notes; none blocks a launch.

| Check | Raised when |
|---|---|
| `redefined_global` | Two mods define the same global function and the one that runs last doesn't call the other, so the other never runs. |
| `double_hook` | Two mods wrap the same global function and the later wrapper drops the earlier one: it copied the function too early, or never calls its copy. |
| `capture_before_define` | A patch copies a global (`local orig = someFunction`) before another mod's patch defines it, so the copy holds the old value, or nil. |
| `table_literal_reset` | A patch sets a shared global table to a new table (`modSettings = { ... }`) after another mod added fields to it. Write `modSettings = modSettings or {}` instead. |
| `shared_file_writer` | Two mods write the same file and one doesn't read it first in the same function, so it drops what the other saved. When both read first, it is only a note. |
| `key_collision` | Two mods act on the same key with the same modifiers in their own key handlers. Keybinds in `config.toml` go through the Controls screen and are not flagged. |
| `name_collision` | Two mods add a button with the same label (a click calls one shared global, `<label>Button`), or use the same `menuPage` number. |
| `shared_field` | Two mods set the same field on a soldier, the player or another game table, which the game itself never sets. A note: both store their own data in one field. |
| `dead_code` | A patch adds code inside a branch that never runs (`if false then`, `if(1 == 0) then`). |
| `early_return_shadow` | A patch adds code after another patch's unconditional `return` in the same function. A `return` inside an `if` is not counted. |
| `bypassed_hook` | A mod's `at` patches removed a call or test from every game line that had it, and another mod's code still calls or tests it the old way, going around the first mod's change. |
| `block_balance` | One mod's patches on a file open more blocks than they close, or the reverse. Patches that open and close one block as a pair leave the file broken when one of them is off or didn't apply. |
| `moved_scope` | Only when previewing a fix: the fix moves a patch's code into another function, so it runs at another time and sees other locals. |
| `free_name_changed` | Only when previewing a fix: a name the moved code uses means something else at the new place. |

The checks read tokens and blocks rather than fully parsing Lua, so they can be wrong on unusual code, and they see only literal names: a file name or key built at run time is not seen.

A finding you have looked at and found fine can be silenced in `mod.json`, as `<check>:<name>`, or `<check>:*` for every name:

```json
{ "overrides": ["redefined_global:loadModSettings", "key_collision:ctrl+f9", "early_return_shadow:*"] }
```

| Check | What `<name>` is |
|---|---|
| `redefined_global`, `double_hook`, `capture_before_define` | The global's name. |
| `table_literal_reset` | The table's name. |
| `shared_file_writer` | The file name as written in the code (`shared_file_writer:example_settings.lua`). |
| `key_collision` | The modifiers and the key, modifiers in the order alt, ctrl, gui, shift (`key_collision:ctrl+f9`). |
| `dead_code`, `early_return_shadow` | The function the code is in, or the file name for code outside functions. |
| `bypassed_hook` | The function name or the test as shown (`bypassed_hook:calcDamage`). |
| `shared_field` | The field (`shared_field:pathQueue`). |
| `name_collision` | `<label>Button` or `menuPage=<n>` (`name_collision:menuPage=101`). |
| `block_balance` | The file (`block_balance:main.lua`). |

A finding is silenced when either of the two mods it names lists it. This `overrides` list in `mod.json` is unrelated to the `[[overrides]]` tables in `qm.toml`.

### Checking in the running game: a diagnostic test run

The code checks read the code without running it. To see what really happens, open **Diagnostics** in the launcher and choose **Trace globals...**, which starts the game once with tracing on:

- **Globals to watch.** While the game loads (to the end of its first frame), each time one of these names gets a new value the game notes the file and line that set it. The result lists the changes in order, each with the mod and patch that owns the line, or "the game's own code". Two mods setting the same name is the usual cause of one mod's function disappearing.
- **Functions whose callers to count.** After the game has loaded, each of these functions (`name`, or `Table.name`) counts the places that call it for the rest of the run, which tells you whether your hook runs once or several times per event.

The fields start with the names the code checks flagged (`redefined_global`, `capture_before_define`, `double_hook` and `name_collision` findings on a plain global), and you can change them before starting. A diagnostic run leaves nothing out of the profile: the save is backed up first, the game loads more slowly while traced, and the result stays in the profile's run log. Normal launches are never traced.

## What isn't supported

- Anchors on copy and module patches, and on `at` pattern patches that run as one replacement.
- Stacking for an `at` patch that runs as one replacement: it removes its lines and writes them again, so it has no block to stack (run it as separate edits and its new lines stack). Likewise a regex that replaces text or inserts inside a line keeps its place; only a regex that inserts whole lines stacks.
- Merging two mods' changes to one line into a single line.
- `on_failure = "skip_mod"` across files.
- Moving an appended copy above a `return` at the end of a file. The launcher's compile check stops a launch with such a file and names the patch.
- Gating a single entry on a QuarterMaster version.

---

# Compatibility patches and adjusted copies

For when placing your own patches well isn't enough: a small mod that changes another mod's patches, and copies of a patch that a player adjusts in the launcher. **A**, **B**, a **site** and a **block** mean what they do in [Working with other mods](#working-with-other-mods).

## Compatibility patches

A compatibility patch is a small mod that changes *another* mod's patches, so two mods work together without editing either. It is an ordinary mod: a `mod.json`, and a `qm.toml` with `[[overrides]]` entries, and patches of its own if it needs them.

```json
{
  "id": "compat_example_other",
  "name": "Example Mod + Other Mod",
  "version": "1.0.0",
  "relationships": {
    "requires": { "example_mod": ">=1.0.0", "other_mod": ">=1.0.0" },
    "load_after": ["example_mod", "other_mod"]
  },
  "qm_features": ["overrides", "anchors"]
}
```

```toml
[manifest]
version = "1.0.0"

# Turn off a patch that the other mod makes unnecessary.
[[overrides]]
patch = "other_mod:old_halt"
disable = true

# Run one patch after another.
[[overrides]]
patch = "example_mod:require"
after = ["other_mod:load_module"]

# Keep Example Mod's halt code next to Other Mod's copy of the line it hooks.
[[overrides]]
patch = "example_mod:halt_extra"
[[overrides.anchors]]
within = "other_mod:halt_fix"
pattern = "OtherMod.clearPath(soldier)"
exact = true
```

The easy way to make one is from fixes in the launcher ([next](#making-one-from-fixes-in-the-launcher)), which also writes the hashes. The sections after that describe the entries for reading or writing them by hand.

Template: [`compat-patch`](#starting-from-a-template).

### Making one from fixes in the launcher

This is the easy way, and the only practical way to get fingerprints and site hashes. Fix the conflict in the launcher first: turn a patch off, order two patches, move a patch next to another mod's code, run an `at` patch as separate edits, keep one of two changes to a line, order two blocks at a shared line, or pick whose files load in the Assets view. Then, in **Mods > Patches > Fixes**, choose **Save as compatibility patch...** on the fix.

- The mod's id is `compat_<mod>_<mod>`; you choose the name. `requires` and `load_after` list every mod the fixes touch, at the version you have or newer, and `qm_features` exactly the features its `qm.toml` uses.
- Each fix becomes one `[[overrides]]` entry with its fingerprint, and a `README.txt` says what it does. A choice from the Assets view becomes one `[[asset_choices]]` entry per file it decides; a choice that leaves no file out has nothing to save.
- Before saving, the launcher runs the profile with the new mod in place of the fixes and compares every file, and saves only when the game code comes out the same.
- Saving installs the mod, turns it on in the profile and removes the fixes it replaces; **Undo** reverses all of that.

Load order changes and [adjusted copies](#adjusted-copies) can't be saved this way, and a paused fix, or a fix on a mod that is off, has to be resumed or turned on first. The saved mod is an ordinary folder, to share like any other mod.

### Override keys

| Key | Meaning |
|---|---|
| `patch` | The patch to change, as `mod_id:patch_id`. Required. |
| `disable` | `true` turns the patch off. |
| `priority` | Gives the patch a new priority. |
| `before`, `after` | Patch names: run this patch before or after them. |
| `anchors` | Anchors, tried before the patch author's own. |
| `replace_anchors` | `true` drops the author's anchors and uses only yours. |
| `sites` | Which of the patch's sites the anchors apply to. |
| `apply_as` | `"edits"` or `"literal"`: how an `at` patch runs. |
| `skip_hunks` | Edits of an `at` patch that should not run, so another patch's change to the same line stays. |
| `stack_below`, `stack_above` | At a shared line, put the patch's block below or above another patch's block. |
| `stack_site`, `stack_side` | The line and side a stack rule is for. Optional. |
| `fingerprint` | The patch's content when the entry was written. Optional, but recommended. |

An entry needs at least one change. A key QuarterMaster doesn't know (a typo such as `disabled`) makes the whole entry invalid, so a half-read entry is never applied; the mod still loads without that entry.

An override applies only when the compatibility mod `requires` every mod the entry refers to: the mod of `patch`, of each `within`, of each name in `before` and `after`, and of `stack_below` and `stack_above`, matched by id (ignoring case) and through `provides`. `load_after`, `recommends` and `suggests` don't count. Because an override changes how another mod's patch runs, a mod may only change mods it was built for: an entry naming one you don't require is ignored and reported.

### Fingerprints

```toml
[[overrides]]
patch = "other_mod:old_halt"
fingerprint = { anchor = "<32 hex>", payload = "<32 hex>" }
disable = true
```

`anchor` hashes where the patch goes (target, pattern, position) and `payload` its code; ids, names, priorities and `before`/`after` are not part of them. When the other mod later changes that patch, the entry switches off instead of applying to code it wasn't written for, and when the patch only got a new id, the entry finds it again by its content. Without a fingerprint, the entry applies to whatever patch has that name.

### Stack rules

A stack rule puts one patch's block directly below or above another patch's block at a shared line. It is stronger than a `stack` hint and works in every stacking mode.

```toml
[[overrides]]
patch = "example_mod:require"
stack_below = "other_mod:load_module"
stack_side = "after"
```

`stack_below` or `stack_above` names the other patch. `stack_site` (`{ context = "<32 hex>", ordinal = 1 }`) limits the rule to one game line, as the launcher's stack view writes it; without it, the rule acts at every line where both blocks meet. `stack_side` is `"before"` or `"after"` the line; without it, both. The rule does nothing where the other block is absent. When placements disagree, the strongest wins: first the player's own rule, then a compatibility patch's rule, then dependency order, and last the author's `stack` hint.

### Skipping one edit of an `at` patch

`skip_hunks` records the choice described under [Two mods changing the same line](#two-mods-changing-the-same-line):

```toml
[[overrides]]
patch = "example_mod:armor_change"
fingerprint = { anchor = "<32 hex>", payload = "<32 hex>" }

[[overrides.skip_hunks]]
fp = { anchor = "<32 hex>", payload = "<32 hex>" }
vanilla = "u.armor = 2"
ordinal = 0
keep = "other_mod:armor_change"
```

`ordinal` counts the patch's edits from 0 (kept lines don't count), `vanilla` is that edit's pattern lines, trimmed, and `fp` is the patch's content. `keep` names the patch whose change stays; its mod must be in `requires` too. If the patch changed or the edit is gone, nothing is skipped and the entry is reported.

### Choosing whose file loads

When two mods you require replace the same sound, image or font, the one loaded last wins. An `[[asset_choices]]` entry names the winner for one file:

```toml
[[asset_choices]]
key = "sounds/garand1"
group = "sounds/garand#"
winner = "example_mod"

[asset_choices.leaves_out]
other_mod = ["assets/sounds/garand1.wav"]
```

| Key | Meaning |
|---|---|
| `key` | The file, as the launcher's Assets view names it: its folder and name in lowercase, without the extension. |
| `group` | The group the Assets view lists it under: its numbered set (`sounds/garand#`) or its folder. Optional. |
| `winner` | A mod id, `faction:<faction id>`, or `vanilla` for the game's own file. |
| `leaves_out` | For each other source, what it does not load: a mod's `assets/...` files, or for `faction:<faction id>` the game names the faction leaves alone. |

The winner's mod and every mod under `leaves_out` must be in this mod's `requires` (a faction counts as the mod that has it). Nothing happens while the winner's mod is off, and a player's own choice for the file or its group wins over the entry. When two compatibility patches name the same file, the later one in load order wins. The Assets view shows the file as chosen by your mod.

### Who wins, and what the player sees

The player's own fixes in the profile win, then compatibility patches (the later in load order, when two change the same thing on one patch), then the patch author's own keys. A compatibility patch's `disable` always applies: the player has no fix that turns a patch back on.

Every entry gets a status, written to the game log and to `patch-report.json`, and shown on the launcher's Patches tab:

| Status | Meaning |
|---|---|
| `applied` | The change is in effect. |
| `rejected_not_required` | It refers to a mod this mod doesn't require. Ignored. |
| `waiting` | The target mod is off. Nothing happens until it is turned on. |
| `target_missing` | The target mod has no such patch. |
| `suspended_drift` | The patch changed since the entry was made, or several patches could be the one meant. Off. |
| `superseded` | A later compatibility patch changes the same thing. |
| `superseded_by_profile` | The player's own fix on that patch wins. |
| `invalid` | The entry could not be read (unknown key, bad name, no change). Skipped. |

## Adjusted copies

A player can replace one of your patches with an adjusted copy: the launcher copies the patch, the player edits the lines it looks for, and the profile runs the copy instead. Copies live in the player's profile, not in a mod, so `qm.toml` has no key for them. How they behave:

- A copy runs as the mod it was copied from, at the original's place in the order. That mod's `on_failure = "skip_mod"` covers it, `mod_id:*` ordering rules match it, and a crash in it names the mod, the copy and its fix.
- A copy's lines match only their exact text: `*` and `?` in them are not wildcards.
- A copy keeps the original's number of places, and a copy of a regex stays a regex. A regex with capture groups or `root_capture` is not offered as a copy.
- A copy does not run while its mod is off, failed to load or is missing, and a compatibility patch cannot change it.

---

<!-- group: Testing and publishing -->

# Testing and debugging

How to try a mod while you build it, watch what QuarterMaster does with it, and find out why something went wrong.

## A working loop

1. Keep your mods in one workspace folder, one subfolder per mod, and point the launcher at it (**Settings > Paths**; a folder that doesn't exist yet is made). Then pick how the launcher uses it (below).
2. After each change, run `qm lint <mod>`, or edit in the launcher's [Mod Engine](#the-mod-engine), which runs the same check when you save. It catches a pattern that no longer matches without starting the game.
3. Launch from the launcher or with `qm launch`.
4. Read the log, or turn on [debug mode](#debug-mode) to watch it in a console window as the game runs.

`qm watch` automates steps 2 and 3.

A change kept to one [game mode](#game-modes) needs a battle in that mode to show it works, and one in another mode to show it stays out. Classic's usual start reaches a battle fastest; [Game modes](#the-modes) says how each of the others starts.

### Library or Workspace

With a workspace folder set, a **Library | Workspace** switch appears beside the profile picker. It chooses which set of mods the launcher shows and the game runs, and switching restarts the launcher.

| Side | Mods | Profiles |
|---|---|---|
| Library | The mods you installed. **Sync now** in Settings copies the workspace folder's mods into the library (the launcher does it once for an empty library). Mods you uninstall stay uninstalled until you sync. | Your normal profiles. |
| Workspace | Only the workspace folder's mods, run from the folders themselves, so an edit is in the next launch with no copy step. **Sync now** reads the folder again after you add or remove a mod folder. | Its own profiles, kept apart from the library's. |

On the Workspace side a mod is removed by deleting its folder, and the workspace folder can't be changed or cleared until you switch back to Library. Both sides share the save slots.

A subfolder whose name starts with `_` or `.` is never read as a mod. **Write the game's files here** (Settings > Paths) fills `_game_dump` in the workspace folder with every file in the game's archive (code, images, sounds, fonts), to read while you work. `qm sync-workspace <folder>` copies a folder's mods into the library from the command line.

## Debug mode

Normally there is no console window and no full dump of the game's files: QuarterMaster writes its log quietly and saves only the files your mods patch. Debug mode turns on the tools a mod author wants. Any one of these starts it:

| How | Where |
|---|---|
| The **Debug mode** switch | Launcher, Settings > Launch. |
| `-debug` (or `--debug`) | On the game's command line, for example in a shortcut to `mnb.exe` or in Steam's launch options. |
| `QM_DEBUG=1` | As an environment variable. |

In debug mode a console window opens next to the game and shows the log as it is written, including everything the game and your mods `print`. Every Lua file the game loads is saved to the dump folders, not only the patched ones, and the dump commands work, from code (`qm.dump_game_files`, `qm.dump_patched`; see [the `qm` Lua module](#the-qm-lua-module)) and from these keys:

| Key | Writes | To |
|---|---|---|
| Ctrl+Shift+D | Every original Lua file of the game | `Mods/qm/game-dump/` |
| Ctrl+Shift+Alt+D | Every game file: scripts, images, audio, fonts | `Mods/qm/game-dump-full/` |
| Ctrl+Shift+P | Every Lua file with all patches applied | `Mods/qm/dump/` |

The keys cover the whole game, files it hasn't loaded yet included. When an enabled mod has a `config.toml`, they are listed on the Controls screen under a **QuarterMaster** tab and can be rebound there.

`require("qm").debug` tells your code whether debug mode is on, to keep noisy logging out of players' games:

```lua
local qm = require "qm"
if qm.debug then
  print("[ExampleMod] squad size is " .. tostring(#player.deployedTroops))
end
```

Template: [`debug-page`](#starting-from-a-template).

## Developer commands

The game has a few developer tools of its own, switched off in the released version, which QuarterMaster can unlock. They are meant for testing; a player would call them cheats. Turn them on with the **Developer commands** switch (Settings > Launch), with `-dev` on the game's command line, or with `QM_DEV=1`.

| Key | Does |
|---|---|
| F1 | Shows or hides the AI overlay: what each soldier is doing and why. |
| F5 | Turns the dev blast on or off. While it is on, a right-click on the battlefield calls an air strike on that spot. |

Like the dump keys, these appear under the **QuarterMaster** tab of the Controls screen. `require("qm").dev` is `true` while they are unlocked. Debug mode and developer commands are independent of each other.

## Files QuarterMaster writes

All under the game's `Mods/qm/` folder:

| Path | Holds |
|---|---|
| `log/latest.log` | This run's log: every mod loaded, every patch applied or missed, and everything the game `print`s. `prev.log` is the run before. |
| `log/err.log` | Only the errors. |
| `log/crashes/` | One report per crash: what the error usually means, the mods it points at and how sure QuarterMaster is, the values on the line that failed, the call stack with the owner of each step, and the last lines of the log. See [Crashes](#crashes). |
| `patch-report.json` | The outcome of every patch, override and anchor, as data, and the warnings QuarterMaster's Lua code logged while the game ran. |
| `game-dump/` | Game files as the game loaded them, before patching: normally only the files your mods patch; in debug mode every file the game loads, and all of them after Ctrl+Shift+D. |
| `dump/` | The same files after patching. When something misbehaves, read your patch in place here. Each patched file has a `.json` beside it listing which patch wrote which lines. |
| `game-dump-full/` | Everything in the game's archive, after Ctrl+Shift+Alt+D in debug mode. |
| `load-order.json` | The active profile's mods, order and fixes, written by the launcher. |
| `blacklist.txt` | Mod folder names to skip, one per line. |

## Common problems

| What you see | Likely cause | Fix |
|---|---|---|
| "resulted in no matches" in the log or lint | The `pattern` isn't in the target file, or another mod changed the line first. | Copy the line again from `game-dump/`, and check `target`. `dump/` shows the line as it is when your patch runs. |
| "resulted in N matches, wanted 1" | The line appears more than once. | Match several lines, or take the first with `times = 1`. |
| The game stops with a syntax error naming a game file | A payload left the file unbalanced: a missing `end`, or an `at` patch that removed one. | Open the file in `dump/` at the line given. |
| "attempt to call a nil value" for your function | The code ran before your module was required, or the function isn't global. | Check the order of your patches; assign the module to a global (`_G.ExampleMod = ExampleMod`). |
| "attempt to index global 'player'" | Your code ran at the top of a file, before `love.load` created `player`. | Move it into a function called later. |
| A setting is always on | Testing `modSettings.x` or `player.option_x` for truth. | Compare with `== 1`, or use `QM.settings`. |
| A keybind does nothing | `on_trigger` names something not reachable from the global table. | Make the module global, and check the spelling. |
| The mod doesn't load at all | A missing `requires`, a failed feature gate, or an unreadable `mod.json`. | The log and the launcher say which. |
| "expected, got nil" in a crash, such as `bad argument #1 to 'draw' (Drawable expected, got nil)` | A name in your data or code points at nothing: misspelt, or never loaded. | The crash report's values show the name. For names in your `qm.toml` data, a `[QM][Check]` line in the log names the key and the nearest name that exists. |
| `[QM][Check] ... is not a loaded image` in the log | An item pool entry names no image the game has loaded. QuarterMaster leaves it out of the pool, so the game never draws it. | Fix the name; the line suggests the nearest loaded one. |
| "duplicate key `id` in table `patches.pattern`", and the mod is skipped | One patch has the same key twice: the `[[patches]]` and `[patches.<type>]` lines that start the next patch are usually missing, so its keys fell into the patch above. | Add the two header lines above the line the error names. |
| A replacement image looks stretched | Its shape (width to height) differs from the original's, and it is fitted to the original's box. | Keep the original's proportions, or set its size under `[sprites]`. |
| A new image is far too large | With no original to take a size from, it is shown at its pixel size. | Add a `[sprites]` rule: `scale`, `like` or `size`. |

## Crashes

When Lua code crashes, QuarterMaster reads the game's state at the moment it failed and saves a report in `Mods/qm/log/crashes/`. That includes a crash while the game starts, such as a module that does not compile or fails as it is required, and a crash in a faction's `hooks.lua`; the report places it at the line that failed in your file and quotes it. The game's crash screen gets a short summary under "QuarterMaster Crash Attribution": what the error usually means, the likely cause and how sure that is, the values on the failing line, and the report's file name. Reports and the screen are always in English, so a player anywhere can send one to a mod author.

The line that failed is often only where bad content showed up. A misspelt name in a mod's data can crash the game's own drawing code, far from the mod that gave it. So the report looks further than that line:

| Finding | Means |
|---|---|
| A patch wrote the failing line | That patch's code failed. |
| A mod's code was running | A mod's module, or a line a mod's patch wrote, is on the call stack: at the failing line (high confidence) or further up (medium). |
| A value came from a mod | A value on the failing line is in a mod's `qm.toml` or `faction.toml` data, or a mod's code handed it to a `QM` function such as `QM.Pools.edit`. A name that the line looked up and found missing is high confidence. |
| QuarterMaster's own code failed | The report names the file and line in QuarterMaster, and the mod whose code called it. With no mod named, it is a QuarterMaster bug: please report it. |
| A warning shortly before | The log named a loaded mod in a warning just before the crash (low confidence). |

A report with no finding says so plainly rather than blaming the last patch on the file. It also lists what each mod gave the game besides patches (Lua modules, data tables, a `faction.toml`, files in `assets/`), since none of that shows on any line of a game file.

The launcher's crash list shows each report's findings, and its Details hold the values, the call stack with the owner of each step and the log lines before the crash. It offers to turn the suspected mod off when a patch on the line or a high or medium finding names it. **Find the cause** on the Health card tests the crash's suspect, the mods its findings name, fixes changed since the last run without problems and the patches of the file that crashed, leaving out half of what is left on each test run. When all of those are ruled out, it goes on to every mod in the profile.

Reports are most useful when your patches have ids and your code is in modules, where error messages carry your own file name and line number.

Not every problem crashes. The Health card's "Last run" also lists:

- problems in the mods' files found as the game loaded them, first a `faction.toml` left out because of errors (the game then runs without that faction);
- the warnings QuarterMaster logged while the game ran, counted by mod: a `QM.Events` handler that failed, a `hooks.lua` that does not compile, a name a faction or `[pools]` gives that the game doesn't have. [`QM.Log`](#qmlog-and-qmcheck) adds your own.

---

# Packaging and publishing

What QuarterMaster already protects in every modded game, how to build a release, how players get your updates, and how to list a mod on the site and in the launcher's Browse tab.

## Saves, Steam and safety

QuarterMaster does these for every modded game, so you don't have to:

- **Steam stats.** Leaderboard uploads and new leaderboards, achievements, stats and resetting stats are off while mods are loaded, so a modded game never changes the player's Steam record. Don't try to turn them back on.
- **Steam must be running.** The game needs Steam to start. Without it, QuarterMaster shows a message box ("Steam is not running, or this Steam account does not own the game") and closes the game when it is dismissed; the log has a `[QM] Steam did not start` line.
- **Save slots.** Each profile has its own save slot, so a modded game never touches a vanilla save. A slot used with mods is marked as modded for good, and a slot locked as vanilla can't be launched with mods.
- **Damaged saves.** A save that fails to load does not stop the game. The damaged file is kept as `<name>.damaged`, and the game gets the newest copy that loads: `backUp.lua` (for `saveMNB3.lua`), then `<name>.prev`, then a fresh profile. The log says which, in lines starting `[QM] Save guard:`.
- **Previous copies.** Before the game overwrites `saveMNB3.lua` or `saveMNB2.lua`, the copy on disk becomes `<name>.prev`, so one lost write costs one save point and not the save. When a write never reached the disk, the game loads the `.prev` copy. The `.prev` files belong to the save slot and move with it; restoring a backup makes the slot's save files exactly the backup's. When the game deletes one of those saves (the menu's Reset Classic does), its `.prev` copy goes with it.
- **Faction saves.** A save made with a faction loads without it ([Players, profiles and saves](#players-profiles-and-saves)).

Fields you add to `player` are saved with the game: name them after your mod (`player.example_mod_kills`) and cope with them being absent in a save made before your mod was installed.

## Building a release

```bash
qm lint ExampleMod
qm pack ExampleMod --out dist
```

`qm pack` writes `ExampleMod.zip` and prints its entry for a release index, with the SHA-256 checksum. The zip holds one folder named after the mod (`ExampleMod/mod.json`, `ExampleMod/qm.toml` ...), so unpacking it into the Mods folder gives `Mods/ExampleMod/`. Players install the zip from the launcher, or drop it into the Mods folder as it is. Don't leave it next to the folder it was packed from: only one of the two loads ([The files in a mod](#the-files-in-a-mod)). The Mod Engine's [Release](#releasing) view does these steps for you.

Before you pack, raise `version` in `mod.json`, include a `README.md` (it becomes the mod's page), and list what you need under `relationships`, and `min_qm` / `qm_features` if you use newer features.

## Updates

`update_keys` in `mod.json` tells the launcher where newer versions appear:

```json
{ "update_keys": ["GitHub:your-name/your-repo#ExampleMod.zip"] }
```

The part after `#` is the file name attached to your GitHub release. `"Nexus:1234"` points at a Nexus Mods page id.

What the launcher does with them, for players:

- It checks at startup and every 6 hours while open (Settings > Updates turns this off; **Check now** checks at once). Listed mods are checked through the site's mod list, others through the latest release of the repository in their update key. A listed mod's repository is asked for its latest release too, so a release out before the site's mod list names it is offered at once: with each mod's version from the release's `qm-release-index.json` (a release of several mods), or, for a repository of one mod, from a tag that is a version (`v1.2.0`).
- An update is offered in a note and on the Mods screen (the **Updates** filter and **Update all**). With **Install mod updates automatically** on, it installs while the game is closed; a mod's Overview can set this for that mod alone.
- Browse shows the version each install gives, and asks first when it is older than the version you have, since installing it would put the older one in its place.
- By default the new version takes the old one's place in every profile. With **Keep the old version when a mod updates** on, both stay installed: the profile in use moves to the new version and the other profiles stay on the old.
- A mod in the workspace mods folder is never updated this way; it updates from its folder.

QuarterMaster updates itself the same way: Settings > Updates shows the installed version and, when a newer release is out, **Update and restart**, which downloads it, replaces the launcher and the loader together, and starts the launcher again (the loader in the game folder is replaced at the next launch). The replaced launcher is kept beside it, and **Go back to the previous version** puts it and its loader back.

## Listing a mod in the launcher's Browse tab

Published mods appear on the QuarterMaster site and in the launcher's **Mods > Browse** tab, where players install them with one click and get updates automatically. The site checks for new releases every 15 minutes; GitHub sometimes delays a check, so allow an hour or two. Players who have the mod are offered a new release sooner: their launcher asks the repository for its latest release when it checks for updates. A mod needs three things to be listed.

Template: [`publish-ready`](#starting-from-a-template).

### 1. Make the repository findable

Either:

- **A topic.** Add the topic `quartermaster-mod` to your GitHub repository (the gear next to "About" on its page). Mods found this way are marked **Discovered**.
- **A registration.** Open a pull request on [gamiseus.github.io](https://github.com/Gamiseus/gamiseus.github.io) that adds one file, `registry/<owner>.toml`, named after your GitHub account:

  ```toml
  repository = "your-name/your-repo"
  ```

  The pull request is checked automatically ([What the site checks](#what-the-site-checks)), and when everything passes it is merged for you and the mod is listed, marked **Registered**. With mods in several repositories, list them all in the one file, up to ten; to add one later, open a pull request that adds it to your file.

  ```toml
  repositories = ["your-name/your-repo", "your-name/another-repo"]
  contact = "optional: how to reach you"
  ```

### 2. Add a `[publish]` table

In the mod's `qm.toml`, next to its `mod.json`. The game ignores this table.

```toml
[manifest]
version = "1.0.0"

[publish]
repository = "your-name/your-repo"
asset = "ExampleMod.zip"
summary = "One line shown in the mod list."
image = "preview.png"
```

| Key | Meaning |
|---|---|
| `repository` | Your repository's exact `owner/name` (letter case doesn't matter). Required. It keeps forks and copies from being listed by accident: a fork is listed only once its own `[publish]` table names the fork. |
| `asset` | The release file to install. Without it, the first `.zip` or `.qmpack` in the release. |
| `summary` | One line of at most 200 characters for the list. Without it, the first line of the mod's description, shortened at a word with "…" when it is longer. |
| `image` | A picture for the mod's card: a `.png`, `.jpg`, `.webp` or `.gif` in the mod's folder (a subfolder is fine: `"art/preview.png"`), at most 1 MB, cropped to 16:9 on the card. Without it, the card shows the first letter of the mod's name. |
| `channel` | Only `"stable"` for now. |

The index looks for `qm.toml` files up to three folders deep, so `qm.toml` at the repository's root, `mods/<id>/qm.toml` and `<Mod name>/<version>/qm.toml` all work. The mod's id comes from the `mod.json` in the same folder.

### 3. Publish a release

Create a GitHub release and attach the mod archive: a `.zip` holding the mod folder with its `mod.json` (what `qm pack` builds), or a `.qmpack` exported from the launcher with **Put every mod's files in the modpack** turned on, which can hold several mods. Without that box, a modpack names the mods Browse already lists instead of holding their files.

Only the **latest** release is listed. The index checks that the archive holds a `mod.json` with the same id as the folder that published it, and records the archive's SHA-256. The launcher refuses a download whose hash doesn't match, so never replace a release's files after publishing; make a new release instead.

### What the site checks

Every release of every listed mod is checked, registered or found by its topic. A registration pull request gets the same checks, and a comment saying which it failed.

**The pull request** changes exactly one file, `registry/<owner>.toml` (or `registry/<owner>-<name>.toml`), which lists only repositories of that owner. It may add the file or add repositories to it. The repositories must be public, not archived, and not registered already.

**The mod's id** is 1 to 64 lowercase letters, digits, `_` or `-` (`example_mod`, not `ExampleMod`); a mod with any other id is not listed. It belongs to the first repository that lists it and stays there, so nobody else can publish a mod under your id. Choose one nobody uses.

**The archive** is read, never run. These are refused, and the pull request says where each was found:

| Refused | Why |
|---|---|
| Program files and native libraries (`.exe`, `.dll`, `.so` and the like, whatever they are named) | Their contents can't be checked. |
| Compiled Lua | It can't be read. Ship the source. |
| Paths that leave the mod's folder, links, zip bombs | Nothing honest needs them. |
| Code that is downloaded and then run | |
| Code hidden by encoding it: long lists of character codes, escaped text, decoded text passed to `loadstring` | |
| Windows command-line tools, and places where passwords, keys or browser data are kept | |

These are held for the site's owner, who decides whether the mod may be listed with them:

| Held | |
|---|---|
| Running programs, native code | The two capabilities QuarterMaster rates High ([the security scan](#the-security-scan)). Say in the pull request what the mod uses them for. |
| System functions reached indirectly (`getfenv`, `os[...]`, `debug.sethook`) | The capability scan can't follow them. |
| Reading where the user's files are (`os.getenv("APPDATA")` and the like) | |
| Network use and run-time code loading in the same file | Code could arrive over the network. |
| Packed code (a line over 4,000 characters, long encoded blocks), scripts the game doesn't use (`.bat`, `.py`), archives inside the archive | |
| A pull request from an account under a week old, or from someone other than the repositories' owner | A public member of the owning organization counts as the owner. |

Network access, raw file access and run-time code loading on their own are not held; the mod's page shows them under "Can do". A later release that is refused or held is not listed: the version before it stays until the new one is cleared, and its page says a newer release is being checked. `qm lint` shows the capability findings before you publish.

### Several mods in one repository

Give each mod its own folder with a `mod.json` and a `qm.toml` containing `[publish]`. They can share one archive (a `.qmpack`, or a `.zip` with each mod in its own folder) or have one file each, chosen with `asset`.

### The mod's page, and removal

Each listed mod gets a card in the site's mod list and a page with its picture (the `image` above), its README (`README.md` in the mod's folder, or else the repository's root `README.md`), the latest release's notes as its changelog, and the `requires` and `conflicts` from its `mod.json`. Scripts, frames, styles and plain `http` links are removed from the README, and relative links and images point at your repository's files.

The launcher shows the README of an installed mod from the mod's folder, with its `https` images, and a relative image when the picture is in the mod's folder (png, jpg, gif or webp, up to 2 MiB). Ship the pictures your README shows inside the mod's folder so both places have them.

A mod that breaks the rules or harms players is removed by adding its repository to the site's denylist. To take your own mod off the list, remove its `[publish]` table or the topic; for a registered repository, open a pull request that removes it from your file. Copies already installed stay on players' machines.

---

# The Mod Engine

The Mod Engine is the launcher's own place to make mods: a file list, an editor that knows QuarterMaster's files, the checks `qm lint` runs while you type, the [Patch Studio](#the-patch-studio) for writing patches against the game's code, the [Sprites](#sprites-lining-up-images) view for lining images up with the game's, a [test run](#testing-your-mod) of the mod alone, and the steps of a [release](#releasing). Open it with the **Mod Engine** switch at the bottom of the sidebar; the switch takes you back.

It works on the mods in your workspace folder, so set one first (**Settings > Paths**, see [A working loop](#a-working-loop)), on either the Library or the Workspace side. The two sides work as usual: on the Workspace side a saved file is in the next launch, and on the Library side **Sync now** copies the workspace into the library.

## The three columns

| Column | Shows |
|---|---|
| Workspace | Each mod folder in the workspace: its name, what kind of mod it is (patches, faction, assets, or no mod files yet), its version, and the result of its last full check. Folders whose names start with `_` or `.`, and the `qm` folder, are not listed. |
| Files | The open mod's files and folders. **New file** and **New folder** make them in the folder you picked (a picked file stands for its folder), and a name with `/` makes folders on the way. **Rename** renames, and moves with a `/` in the new name. **Move to the Recycle Bin** puts a file or folder there, to be restored. Names starting with `.` are not listed. |
| Editor | The open files as tabs, with a `*` on each with unsaved changes, and the problems found below them. |

**Library** under the workspace list shows the installed mods, which open read-only: the launcher keeps them as installed. **Copy to workspace** copies one into a new workspace folder named after the mod (with `-2` and so on when the name is taken) and opens the copy to change. On a mod's **Overview** tab, **Edit in Mod Engine** opens a workspace mod, and **Open in Mod Engine** a library mod read-only.

## Starting from a template

A template is a small mod that works as it is, made for one area of the modding kit, with comments on the lines that matter. Its first lines say what it does, what to change first and where this wiki explains it. Templates use this wiki's made-up names (`example_mod`, Example Mod, `ExampleMod`); a mod made from one gets your names in their place, in its files and their names.

- **New mod** above the workspace list (and on the page shown before a mod is picked) opens the catalog, sorted by the groups and pages of this wiki, with a search box. Pick a template to read its files and what to try next; **Read it** opens its section of this wiki. Then name the mod: the id is made from the name until you type one of your own, and the folder is the name without spaces or punctuation. **Create mod** makes the folder in the workspace and opens the template's first file.
- **Add example** in the Mod Engine's header adds a template to the open mod, with your mod's names. Its files are copied in, and its patches, config entries and faction sections go into your `qm.toml`, `config.toml` and `faction.toml` under a comment naming the template (your faction's id, name and side stay yours). Any feature it needs is added to `mod.json`. The dialog lists every change first and overwrites nothing of yours: when a file, an id, a module name or a faction key is already in the mod with something else, it says so and adds nothing. **Empty mod** and **A compatibility patch** are mods of their own, so only New mod offers them.
- On the command line, `qm new` makes the same mods ([Templates](#templates)).

Unsaved changes are asked about before either dialog opens.

| Page | Template | Shows |
|---|---|---|
| [What a mod is](#what-a-mod-is) | `empty` | A mod.json and a qm.toml with no patches yet: the start of any mod. |
| [Replacing art and sound](#replacing-art-and-sound-assets) | `replace-sounds` | Game sounds and music replaced by files of the same name, and sound pools made larger. No code. |
| [Replacing art and sound](#replacing-art-and-sound-assets) | `sound-lines` | Two files for all 35 of the game's contact calls, one call for two of its sets, and the crate jokes silenced, with sound lines. No code. |
| [Replacing art and sound](#replacing-art-and-sound-assets) | `replace-images` | A game image replaced at four times its resolution, new images given a size, and a replacement lined up with the game's. No code. |
| [Replacing art and sound](#replacing-art-and-sound-assets) | `replace-text` | A game text (the M1's description) replaced by a .txt file, text written into the game's code replaced where it is drawn, and how to replace a font. No code. |
| [Game modes](#game-modes) | `game-modes` | Changes kept to one game mode: enemy waves for Classic or the Campaign, a weapon that changes in advanced trench mode only, and more tactical points in one of Classic's start modes. |
| [Classes and skills](#classes-and-skills) | `class-skills` | Class skills changed, given your own code or another class's skill, removed, moved and added (a fourth for the riflemen, two past level 3 for the medics), with buffs and a new perk. |
| [Classes and skills](#classes-and-skills) | `faction-classes` | An Allied class renamed, with its own weapons, bonus and badge, and class skills changed, taken from another class, removed, moved and added. |
| [Resources](#resources) | `resources` | Resources: a battery the scouts' and snipers' sniperscopes drain, stamina for a sprint, rounds a gunner carries, one spent a shot, and command points the commander spends on an air recon. |
| [Weapon behaviour](#weapon-behaviour) | `faction-weapon-kinds` | New weapons that behave like others: an AT rifle that reloads and is fired lying down, a quiet SMG, a rocket launcher, a weapon in place of the Boys rifle loot, a rifle that fires the odd grenade, a bayonet, and a guided missile. |
| [Weapon behaviour](#weapon-behaviour) | `weapon-behaviour` | Game weapons given other behaviour with QM.Weapons: a quiet night-sight kind on the M1 Carbine and the Sten, the PzB 39 bursting like the Boys rifle, a bayonet on the M1, and an M1919 that damages armoured cars. |
| [Ordnance](#ordnance) | `ordnance-tables` | Grenades, mortars, barrages, air strikes and supply drops for any mod, without Lua: a grenade in place of the frag and on a class skill, a rifle grenade, heavier fire support, commander abilities that call in a barrage, heal, reveal and send a rifle platoon, and battle conditions, one opening with a barrage. |
| [Ordnance](#ordnance) | `custom-grenade` | A grenade and a rifle grenade with their own sprites and explosions, each on a class skill; the Axis also fire the rifle grenade in place of their own. |
| [Fire support](#fire-support) | `fire-support` | A heavy mortar for the riflemen and the Axis; a barrage, a bomber run and a supply drop called in as fourth skills; and commander abilities: a rocket barrage, a radio check in Lua and the spotter plane offered more often. |
| [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | `drones` | Drones without Lua: a drone that circles a clicked spot and dives on the nearest vehicle, a drone on the radio operators' fourth skill that drops grenades, and the enemy's diving drones over the squad all through a battle. |
| [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | `aircraft` | Aircraft that land, without Lua: a medical aircraft that heals the soldiers around a clicked spot and leaves a medic, a transport that sets down with six paratroopers, and a supply aircraft that brings two crates to the front through a battle. |
| [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns) | `vehicle-overlays` | Images on the game's vehicles without Lua: an open hatch on the Sherman's turret, a machine gun on its back deck that turns to its targets by itself and flashes when it fires, dust behind it while it moves, and a searchlight that sweeps round on the half-track. |
| [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns) | `vehicle-guns` | Vehicle guns that fire the mod's own rounds without Lua: the Allied M5 anti-tank gun fires a guided missile that comes down on top of its target, and the German Pak 38 an unguided rocket. |
| [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns) | `vehicle-turrets` | Turrets on the game's vehicles without Lua: a commander's cupola on the Sherman's turret that turns to its own targets with a machine gun on it, a bow machine gun in its hull, and a rocket launcher paired with the Puma's cannon. |
| [Campaign maps and waves](#campaign-maps-and-waves) | `campaign-maps` | Which of the game's map builders makes each Campaign battle, without Lua: the first battle in a ruined town with no landing, towns and ruins for some sectors, no snow, and a sector's ground as sand. |
| [Campaign maps and waves](#campaign-maps-and-waves) | `waves` | The enemy's soldiers and vehicles by Classic wave and Campaign sector, without Lua: SS and Fallschirmjäger in the middle waves, a Tiger late on, a forest held only by Jäger and snipers, and Volkssturm in every wave and battle. |
| [Objectives](#objectives) | `objectives` | Battle conditions that give the squad a task for its battle, without Lua: blow up a workshop, bring a wounded soldier back alive, hold a crossing, win in time and carry a supply crate, most for double experience or none. |
| [Map types](#map-types) | `map-types` | Map types, without Lua: an old town of houses, city blocks with cobbled streets and rooftops that hold the high ground, then ruins; Classic fights on it one battle in two, the Campaign in its Aachen battles. |
| [Map objects](#map-objects) | `placed-objects` | The game's map objects put down without Lua: log walls along the front drawn with the mod's own image, tank traps at the start line and a farm truck that leaves its own wreck. Also a battle condition that wires the front and leaves an ammo crate that steadies those near it, and a commander ability that builds a wall where the player clicks. |
| [Structures](#structures) | `structures` | Walls with a window and a door in the game's church, its altar and a pew, and a broken wall in its ruins, without Lua: sight through the window and door only, cover under the window against shooters outside, cover beside the altar and the pew, and cover either side of the ruins' wall. |
| [Civilians](#civilians) | `civilians` | Civilians, without Lua: townspeople in and around the map's buildings who run from gunfire and can be hit by stray shots and blasts, a penalty for killing one, and fighters hidden among them in the Aachen battles. |
| [Faction mods](#faction-mods-factiontoml) | `faction-minimal` | A faction that takes over the Allied side with a new name. No art, no code. |
| [Faction mods](#faction-mods-factiontoml) | `faction-names-text` | A faction's soldier names from text files, vehicle call signs, a game text, the opening's words, and rank names with the skill each promotion gives. |
| [Faction mods](#faction-mods-factiontoml) | `faction-grenades` | A grenade with its own explosion, thrown by a class skill and in place of the frag, a rifle grenade in place of the game's, a satchel charge that goes through doors, and the contact frag reskinned. |
| [Faction mods](#faction-mods-factiontoml) | `faction-fire-support` | Heavier mortar rounds and barrages, a bomber run as a radio operator's skill, lighter strafing hits, supply crates of the faction's own, commander abilities (a barrage, a tank, a squad buff) and battle conditions. |
| [Faction mods](#faction-mods-factiontoml) | `faction-hooks` | A faction's Lua for what the file can't express: run once, and on every soldier, weapon and vehicle made. |
| [Faction mods](#faction-mods-factiontoml) | `faction-reader` | A code mod that asks which faction holds each side, and what a faction's weapons and vehicles are called. |
| [Faction mods](#faction-mods-factiontoml) | `faction-both-sides` | One faction for both sides: a German side with its own rifle, names and tank name, and a grenade both sides throw. |
| [Faction art and sound](#faction-art-and-sound) | `faction-art` | A faction's soldiers drawn with frames of its own, the Sherman reskinned, its own voice lines, and other game images and sounds replaced while it is active. |
| [Faction vehicles and weapons](#faction-vehicles-and-weapons) | `faction-weapons` | A game weapon reskinned with new art, sound and stats, a new weapon based on another, weapon and loot pools, and a weapon swapped in everywhere. |
| [Changing game code](#changing-game-code-qmtoml) | `first-patch` | One pattern patch: a line of the game's code found, and your code put after it. |
| [Changing game code](#changing-game-code-qmtoml) | `pattern-patches` | Pattern patches in the three positions, a pattern of two lines, and patches in the short form sorted into groups for the Patches tab. |
| [Changing game code](#changing-game-code-qmtoml) | `regex-patch` | Regex patches: a number in the game's code set from a variable, and a line added inside a function. |
| [Adding your own Lua files](#adding-your-own-lua-files) | `module` | Your own Lua file, loaded with the game, called every frame and wrapping a game function, and a file of functions added to a game file. |
| [Adding your own Lua files](#adding-your-own-lua-files) | `code-recipes` | Code for the battle: a number changed in a game line (shorter waits between Classic's waves), a message on a timer, a box drawn on the battle screen with a button on it that costs tactical points, sandbags where you click after the button, reinforcements as the waves go on, and the wounded patched up at each wave. |
| [Events, saves and the AI](#events-saves-and-the-ai) | `events` | Lua that answers the game's events without patching its lines: a battle starting, a new wave, a save, a load, a vehicle arriving, kills, promotions and the battle's result. Also the vehicles the game sends changed and a fog condition. |
| [Events, saves and the AI](#events-saves-and-the-ai) | `mod-save` | A mod's own values kept in the save with QM.Save: a count of the squad's kills over every battle on the slot, and a record of the battles won and how. |
| [Events, saves and the AI](#events-saves-and-the-ai) | `ai-hook` | The Axis steered with QM.AI: snipers that pick out officers and radiomen and stay put, officers who stop to point out the enemy, a rush at the start of each wave, and tanks that hunt Allied vehicles. |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | `options` | Options in the game's Mod Settings and the launcher: a checkbox, a choice, a button, a submenu and an option shown only when it applies, read from Lua. |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | `keybind` | A key of your choosing that runs your code; players can rebind it in the game. |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | `mod-operations` | Cards on the game's Mod Operations screen: one opens a page with a button, the other a screen the mod draws itself. |
| [Working with other mods](#working-with-other-mods) | `other-mods` | Patches that share lines with other mods: on top of or below their code, needing another patch, anchored on another mod's code, and keeping lines others need. |
| [Compatibility patches and adjusted copies](#compatibility-patches-and-adjusted-copies) | `compat-patch` | A small mod that makes two other mods work together: it turns a patch off, orders another and anchors a third. |
| [Testing and debugging](#testing-and-debugging) | `debug-page` | A Mod Operations card and page for the mod's author, shown only in debug mode. |
| [Packaging and publishing](#packaging-and-publishing) | `publish-ready` | A mod with a README, a changelog, an update source and a [publish] table, ready for the Release view. |

## Editing

The editor colours Lua, TOML, JSON and Markdown. **Ctrl+S** saves the file, **Save all** every open file, **Ctrl+F** finds and replaces, and **Ctrl+Space** shows suggestions:

| In | Suggests |
|---|---|
| `qm.toml` and `qm/*.toml` | The keys of the table you are in, such as those of `[patches.pattern]`. |
| `faction.toml` | The keys of the table you are in. |
| `structures.toml` | A zone's keys, and the kinds and facings. |
| `mod.json` | The manifest's keys. |
| Lua files | QuarterMaster's Lua API (`QM.settings`, `QM.Menu`, ...), the game's own global functions and tables with the file and line they are in, and Lua's keywords. |

The keys and their descriptions come from the [editor schemas](#editor-schemas) the site publishes. A file keeps its line endings and a UTF-8 byte order mark as it had them. Sounds and files over 2 MB are not opened in the editor; a click on an image opens it in the [Sprites](#sprites-lining-up-images) view.

## Checks

A short pause in typing checks the open file:

| File | Checked like |
|---|---|
| `qm.toml`, `quartermaster.toml`, `qm/*.toml` | The loader reads it: TOML mistakes with their place, and keys the loader ignores. |
| `config.toml` | The options rules of [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml). |
| `faction.toml` | `qm faction check`. |
| `structures.toml` | The loader reads it: each profile's mistakes at its table, and keys that name no image of the game or file of the mod. |
| `mod.json` | The manifest rules of [mod.json](#modjson). |
| Other TOML and JSON | Syntax only. |
| Lua | Compiled with the game's own Lua, so a syntax error shows with its line. This needs the game folder set; without it the problems list says Lua was not checked. |

Saving also runs the full check of the mod, the one `qm lint` runs: every file, and whether each patch finds its place in the game's code. A patch that finds none is listed on its line in `qm.toml`, the summary under the problems says how many patches found their place, and the mod's row in the workspace list shows the result. **Check mod** runs it without saving. Click a problem to open its file at its line. A [feature name](#feature-gates-min_qm-and-qm_features) the mod uses and doesn't list is added to `mod.json`'s `qm_features`, and the check says which.

## Files changed elsewhere

You can keep using another editor. A file open in the Mod Engine that changes on disk is read again when it has no unsaved changes. When it has some, the editor offers **Reload** (take the file from disk) or **Keep mine** (save yours over it), and refuses to save until you choose. Leaving the Mod Engine, opening another mod, or closing the launcher with unsaved changes asks first: **Save all**, **Don't save**, or **Cancel**.

## The Patch Studio

**Patch Studio** at the top of the Mod Engine (beside **Files**, for a workspace mod) writes patches against the game's code without typing the lines to find by hand. Its right side lists the mod's patches: **Edit** opens one in the form, and **New patch** starts a pattern, regex, module or copy patch. On a workspace mod's **Patches** tab, **Edit** opens that patch here.

1. **Pick a game file.** The list has every Lua file of the game, each saying how many of the active profile's patches change it. The game's files are read once the game folder is set.
2. **Choose the lines to find.** Click a line, or drag over several; **Extend up**, **Extend down** and **Shrink** change the choice a line at a time. Above the file the studio says where the lines are found. A pattern patch usually wants one place; with several, the patch changes each of them (or as many as **Times** says), so extend the choice until it is found once. A click on a listed line number scrolls to that place.
3. **New patch > Pattern patch** takes the chosen lines, without the indentation they share (the loader matches lines whatever their indentation). The id starts as `<mod_id>:` and follows the name until you type one of your own.
4. **Write the code to add.** The payload editor shows the game's lines around where the code goes, dimmed above and below it.
5. **Result** shows the file as the game would load it, with the mod's patches, including the one you are writing, run by the engine the game uses. The new lines are marked, and above them the studio says whether the patch applies, finds nothing, or finds another number of places than **Times** asks, and whether the result compiles (with the game's own Lua, when the game folder is set).
6. **Add to qm.toml** (or **Save** for a patch you opened) writes it into `qm.toml`, keeping the file's comments and layout. A new patch is written in the short form (`[[pattern]]`), with `short_patches` added to `qm_features`, unless `qm.toml` already uses the long form or the mod has no `mod.json`. A patch you opened is saved back in its own form and file (`qm.toml` or one of the mod's `qm/*.toml`), and keys the form doesn't show stay as they were. **Remove** takes a patch out.

**Other mods' changes** marks the lines the active profile's mods add to the file, with the patch that wrote each. With it on, the result starts from the file as those mods leave it, as if your mod loaded last, since a line another mod already changed may no longer be found. When the active profile loads your mod too, its saved patches are already in that file, and the result says so.

**Requires**, **Run before** and **Run after** are picked from patches that exist (your mod's and the active profile's): a mod, then one of its patches. Module and copy patches get smaller forms of their own: for a module, the mod's Lua file and the game file it loads before; for a copy, the files copied and where they go.

## Sprites: lining up images

**Sprites** at the top of the Mod Engine shows one of your mod's images over the game's, as the game draws them, so you can line yours up and save where it sits. Your file is never changed, only the lines that place it.

1. **Pick your sprite**, an image of the mod (a click on an image in the Files view opens it here too). The view finds where the game shows it (an image under `assets/` replaces the game's image of that name; a faction's image goes where `faction.toml` puts it) and draws the game's image under it. The dashed outline is the **game's box**, the space the game gives the image. **Drawn at** says how many times the game's resolution your file is drawn at.
2. **Compare with** any other image instead: the game's, this mod's or another mod's. In a numbered set (`allied_attack1`, `allied_attack2`, ...) the arrows step through the set, for frames that should line up with each other.
3. **Line it up.** **Match the drawing** sizes and moves your sprite so its drawn part covers the drawn part of the image you compare with. Then drag it to move it, a corner to size it, and the round handle to turn it, or use the arrow keys (Shift for ten pixels) and the **X**, **Y**, **W**, **H**, **Turn** and **Mirror** fields. **Reset** fills the game's box again; **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.
4. **See it clearly** with **See-through**, **On top**, **Blink** (one image, then the other) and the zoom (mouse wheel, **Fit**, **Game size**).
5. **Save to mod** (Ctrl+S) writes the place into the mod: `[sprites.<name>]` in `qm.toml`, or the image's entry in the `[sprites]` table of `faction.toml`. Only what differs from the game's box is written, the rest of the file stays as it was, and the feature the place needs is added to `mod.json`. **Revert** goes back to the place saved in the mod.

Your image is read again when its file changes on disk, so you can keep it open in your art program, save there and see it here. A place not saved yet is asked about before you pick another image or leave the mod.

### Making debris

**Make debris** cuts jagged pieces out of your sprite (a vehicle's body or wreck), sized like the game's debris pieces for a vehicle you pick and scaled as your image is to that vehicle's body. They are a start for its debris images, to draw over in your art program. Set how many pieces and how jagged their edges are, **Cut again** for other pieces, and the file name before the number (`vehicles/example_tank/debris` writes `debris1.png`, `debris2.png` ...). Files of those names are replaced. A [vehicle reskin or variant](#vehicles-vehicles) takes them with `debris = "vehicles/example_tank/debris"`.

The pieces come finished as the game's debris is drawn: **Burnt** darkens them and scorches them brown toward the middle, and **Ink** gives each a near-black outline 1 to 3 pixels wide, drawn inside its edge so the piece keeps its size. Turn **Burnt** off and set **Ink** to **None** for pieces cut clean.

### Making a wreck

**Make wreck** draws a burnt wreck from your sprite (a vehicle's body), at the size of the game's wreck for a vehicle you pick, scaled as your image is to that vehicle's body. It is a start for its wreck image, to draw over in your art program. The dialog says how big the game's wreck is, and when the game leaves another vehicle's wreck for it.

- **Turret**: none, the game's turret for that vehicle, or one of the mod's images (a turret beside your body image is picked first). It lies **On the hull**, turned as far as the slider says, **Blown off** to one side, or is **Gone**.
- **Scorch marks**, **Burnt** and **Ink**: dark marks over the wreck, then darkened and outlined as [debris](#making-debris) is.
- **Again** for other scorch marks and another fall of the turret.

**Save wreck** writes one PNG (a file of that name is replaced). A [vehicle reskin or variant](#vehicles-vehicles) takes it with `husk = "vehicles/example_tank/wreck.png"`, and any mod with `wreck` on [`[vehicles.<tag>]`](#a-vehicles-own-wreck).

### Making a crater

**Make crater** draws a crater in the game's look: a dark, half-clear splash thrown out in spikes, a lighter floor in the middle and stones scattered round it. Pick which of the game's craters it is for: `crater` (left by explosions outside a roofed building, drawn larger for a bigger blast), `deepCrater` (the heavy bomber's bombs and the V-1) or `uxoCrater` (under an unexploded bomb). It is drawn at twice the size of the game's, and the game shows it at its own size.

- **Spikes**, **Spike reach**, **Floor**, **Stones** and **Darkness** shape it; **Ink** outlines the floor and the stones.
- **Again** for other spikes and stones with the same settings.
- The game's crater is shown under yours, on the ground of an open field, to compare.

**Save crater** writes one PNG. Saved as `assets/sprites/crater.png` (the name it starts with), it [replaces](#replacing-art-and-sound-assets) the game's while the mod is on. The game turns each crater at random, so a crater that points one way looks wrong.

## Vehicles: putting a vehicle together

**Vehicles** at the top of the Mod Engine shows a game vehicle as the game draws it with your mod on: its images in the game's order (body, driver, turret, passengers, gunner), each your image or the game's, at the size and place your `[sprites]` rules give it, with your [turrets](#turrets-on-a-vehicle) and [overlays](#overlays-images-on-a-vehicle) at their offsets.

1. **Pick the vehicle** (the ones your mod changes are marked) and, if your mod gives it [variants](#variants-vehicle_variants), the variant.
2. **Turn** the hull and the game's turret with the sliders. Your turrets turn with what they sit on. A vehicle starts facing the way the game spawns it: an Allied one to the right, a German one to the left.
3. **Set the crew and state.** Only what changes something on this vehicle is offered: the driver and gunner (the images drawn while they are in, whether the game's turret takes aim, whether guns fire), the passengers when the vehicle has their picture, and moving or firing when one of your overlays shows only then.
4. **Pick a turret** in the list, or its pivot on the drawing. Its fields hold every key a turret takes; an empty field uses the default or its parent's value, shown in grey. On the drawing, drag its pivot to move it, the dots at the ends of its arc to set how far it turns each way, and the red dot to place its gun's muzzle. A turret that aims gets a slider to turn it by hand, held inside its arc.
5. **Arrange the drawing.** **Drawn** puts a turret above the body, above the turret or on top; **Move up** and **Move down** set the order it is drawn in among the others there (a turret is always drawn after the one it sits on). **Add turret** and **Remove** add and take out turrets. Overlays have the same fields, buttons and order.
6. **Save** writes your changes to the file the list comes from, named under **Turrets** and **Overlays**. Only the turrets and keys you changed are written: comments and the rest of the file stay as they were. A change the game would refuse (an id with a space, an arc written the wrong way round) is not saved, and the view says why. **Discard** goes back to the file. Another vehicle, another mod or leaving the view asks first. Saving adds `vehicle_turrets` or `vehicle_overlays` to `mod.json` when they are missing.
7. **Show** the arcs (from where each turret rests; one that points with its parent shows its gun's cone when picked), the ranges, and the pivots with a line to each turret's parent.
8. **Set targets** to see the turrets in action. **One per turret** puts a marker for each turret that turns to a target, and one for the game's turret; each turret is ordered at its own, as `QM.Vehicles.aim` orders it. **One for all** puts a single marker, and each turret takes it or not as it picks a target in a battle. The turrets start at once and keep going, with a clock, until **Pause**. Drag a marker, or move it with the arrow keys (Shift for farther), and the turrets turn to it at their own speeds and fire: a dashed line joins each turret to the marker it holds, each shot shows as a line from its muzzle, and the list counts each gun's rounds (and what it has left, with `ammo`) through its bursts and reloads. **Targets are vehicles** makes the markers vehicles; it is offered when a turret takes only one kind, or the vehicle has the game's turret.

The turrets are run by the code the game runs, on the game's own Lua, so the view needs the game set in Settings. Your turrets go through QuarterMaster's turret code itself: range, the kind they take, their arc, and for a gun that points with its parent, its cone. The game's turret turns as the game's code turns it, at the vehicle's own speed and only while the game would man it. Like the game's, it sometimes turns the long way round, and it stops about 4 degrees counterclockwise of its target (the game's code adds 1.5 radians where a quarter turn is 1.571), so in the view, as in a battle, its barrel passes beside the marker. A line shows where it points: solid once its main gun has locked on, where the game fires it when loaded. The list says when the target is in its machine gun's sights (15 degrees either side for a soldier, 5 for a vehicle), why a turret doesn't take the marker meant for it (beyond its range, outside its arc, the wrong kind) or holds its fire (the gunner is out), and what QuarterMaster warned about your turrets. A turret whose own marker it can't take turns to another one it can, as it would turn to another enemy in a battle.

The list under the turrets says where they come from: the most specific entry that sets `turrets` (a variant's, the faction's vehicle, then `[vehicles.<tag>]`, the side's and `all` in `qm.toml`) gives the vehicle all of its own, as in the game. Turrets from `[vehicles.all]` or a side's entry are shared, so a change there reaches every vehicle that takes them. **Images** says which file each of the game's images is and where it sits in the game's box. A turret the game would leave out (its parent missing, a mistake in it) is listed and noted, and an image the mod does not have is noted.

## Structures: drawing walls and cover

**Structures** at the top of the Mod Engine draws a [structure's profile](#structures-structurestoml) over its picture: the zones in their colours, and for a building the floors the game lays under it with their cover.

1. **Open** one of the mod's profiles, a building of the game, an image picked from the game, this mod or another, or a name typed in.
2. **Draw** with **Line**, **Box**, **Circle** and **Polygon** (click each corner; a double click, Enter or a click on the first corner closes it). Points snap to the picture's edges and the other zones' corners; hold Alt to place freely.
3. **Select** a zone to drag it, or drag its handles to reshape it; the arrow keys move it (Shift for ten), Delete takes it out. Its card sets the kind, what passes, cover, resist, facing, the states it holds in, the shape and each point. **Cover beside** lays a strip of cover along each long side of the selected object, facing it, and turns a `cover` zone drawn over an object into an `obstacle`; drag a strip's ends for its length and set its **Width** for its depth. **Earlier** and **Later** change its place in the list, which decides a soldier's cover when two zones hold him.
4. **Test** with **Test**: drag from a shooter to a soldier. The line shows where sight is blocked, and the card says which zone blocks it, the cover the soldier gets and from where, and the share of hits it stops for the **Penetration** set.
5. **Look at it** standing, fortified or destroyed (the wreck's picture), turned and at another size as the map may draw it, on checks, a dark or a light ground. **Floors** and **Picture** hide the floors and the image.
6. **Save to mod** writes the profile into `structures.toml`, keeping the file's comments and the rest of its profiles, and adds `structures` to `mod.json`. **Revert** goes back to the profile as saved; **Remove from mod** takes it out of the file. **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.

A profile not saved yet is asked about before you leave the mod. When `structures.toml` changes on disk, the list follows, and an open profile with nothing unsaved is read again.

## Maps: a battle map as the game draws it

**Maps** at the top of the Mod Engine builds a whole battle map and shows it as the game draws it. The game's own code builds it, with your mod's map types, `[campaign]` and `[map]` entries and images, and the game's own drawing code draws it: the ground under each screen, its patches and roads, the buildings' floors and roofs, the objects with their shadows, the trees, rocks and the small things on the ground, each image at the size and place the game shows it. It needs the game set in Settings, since it runs the game's own Lua.

- **Map** picks what builds it:
  - one of your mod's [map types](#map-types-map_types);
  - a sector of the Campaign, by the game's name, with the [steps](#where-in-the-campaign-where) it covers ("Hedgerows (Campaign, steps 5 to 24)"). Every step of a sector builds the same way, so the sector is all there is to pick; it is built as a battle there starts ([How the game makes a Campaign map](#campaign-maps-campaign));
  - a Classic battle, or one of its advanced trench mode, built as a Classic battle starts: the squad on the left, the first Germans, and the ground the game lays for it;
  - one of the game's events (Brest, Heart of Germany, Aachen, Christmas around Bastogne, Cologne, Hill 103 in the outskirts of Brest, Moongrave, the Remembrance Day Offensive), each with its own map and ground.

  When your mod's `[campaign]` or `[map]` puts one of your map types in place of the game's map there, the map is built with it, and the line above the map says so.
- **Seed**, or **New seed** for another, builds another map from the same code. Your map type's roads, buildings and rooftops are the ones a battle with that seed gets; the scatter around them, and the game's own maps, are another draw of what the same code builds, since a battle draws its numbers from the game's own random generator.
- **Build again** reads your mod's files again after you change them.
- **Zoom** fits the map's height to the view, or shows it from 10% to the game's size; the wheel or a drag moves along it. **Screens** marks each 1280-pixel screen the game shows, and the battle's end.
- **Show hidden** draws what a battle keeps hidden until it is spotted: the enemy's soldiers, guns and vehicles, the mines, and the crates not found yet. Off, the map is as a battle starts.
- **Night**, on a night battle (Moongrave), lays the game's night over each screen, as the game does; off, the map is lit.

A line above the map says how many buildings, roads, trees, rocks, objects and small things it holds, how many enemies, mines or crates are hidden, and how many of its images are your mod's. Under it: what the game's code or QuarterMaster said while it built the map, and for one of your map types, its length and the check's errors and warnings. The battle's conditions are not drawn (a Campaign battle rolls them as it starts), nor the interface or the weather the game draws over the screen.

## Testing your mod

**Test in game** in the Mod Engine's header runs the game with the open mod, the mods it requires (its `requires` in `mod.json`, followed through theirs), and nothing else. It is a test run of the active profile: the other mods are off for that run only, the profile itself is unchanged, and the profile's save slot is backed up before the game starts. Unsaved changes are asked about first, so the game runs what the editor shows.

The launcher must be able to run the mod, and the mod must be on in the active profile. On the Workspace side every workspace mod can run; on the Library side the library needs a copy with the same id (**Sync now**). When a test can't run, the **Test run** panel says why and offers the fix: turn on the mod or a mod it requires, or sync. A required mod that isn't installed has to be installed first.

The **Test run** panel follows the game's log while it runs: errors and warnings, or every line with **Every line**. A line that names a file of your mod (`Mods/example_mod/includes/hud.lua:12`, or a module patch's `[string "includes/example_mod"]:12`) is a link that opens the file at that line. The panel also says whether [debug mode](#debug-mode) is on, which gives the run a console window and writes the patched files. When the game has closed, **Put the save back** returns the save slot to how it was before the test. The run is listed in Diagnostics like any other test run.

## Releasing

**Release** at the top of the Mod Engine (beside **Files**, **Patch Studio**, **Sprites**, **Vehicles**, **Structures** and **Maps**) goes through [Building a release](#building-a-release) in four steps:

1. **Version.** Pick the next fix, feature or major version, or type one newer than the mod's version now.
2. **Changelog.** One line per change. **Write version and changelog** puts the version in `mod.json` and under `[manifest]` in `qm.toml` (each file otherwise as it was), and the lines under a new `## <version>` at the top of `CHANGELOG.md`, made when the mod has none.
3. **Check and pack.** The full check runs first; the zip is made only when it passes and the mod's `id` is one the site's mod list takes, and the problems are listed when it does not. The zip goes to `_releases\<folder>` in the workspace folder, never next to the mod's own folder, with its size and SHA-256 shown. **Open the folder** shows it in Explorer.
4. **Publish.** **Open new release page** opens GitHub's new release page for the mod's repository (`repository` in `[publish]`, else `github` in `mod.json`) with the tag `v<version>`, the title and the changelog lines filled in. Attach the zip there and publish; QuarterMaster uploads nothing. When `qm.toml` has no `[publish]` table yet, the view shows one to copy, and the registry line for the site ([Listing a mod in the launcher's Browse tab](#listing-a-mod-in-the-launchers-browse-tab)).

---

<!-- group: Reference -->

# Game reference

The game is about 130,000 lines of Lua. This page lists what mods use most, checked against the v0.5.3b sources; for anything else, extract the files (Ctrl+Shift+D in [debug mode](#debug-mode)) and search them.

## Files

| File | Holds |
|---|---|
| `conf.lua` | Window and engine settings. |
| `main.lua` | Start-up, asset loading (`love.load`), and input handling. |
| `includes/urb_engine.lua` | Most of the game: soldiers, weapons, classes, vehicles, menus, saving. |
| `includes/ai.lua` | Enemy and friendly AI, and enemy spawning. |
| `includes/drawFiles.lua` | Drawing: the map, units, HUD and menus. |
| `includes/mnb2.lua` | Classic (wave) mode. |
| `includes/trench.lua` | Trench mode. |
| `includes/bcChecks.lua` | Battle conditions. |
| `includes/directives.lua` | Directive cards. |
| `includes/vehicleEngine.lua` | Vehicle damage. |
| `includes/mapBuild.lua`, `includes/mapGeneration.lua` | Map building. |
| `includes/particlesSystem.lua` | Particles, fire, destruction, loot drops. |
| `includes/localisation.lua` | Most of the game's text, as plain global variables. |
| `includes/ser.lua` | The save serializer. |

`main.lua` loads the others with `require` lines at its top; `require "includes/directives"` is the last of the game's own scripts (only the save serializer and the Steam library load later).

## When things run

| Function in `main.lua` | Runs |
|---|---|
| `love.load()` | Once at start. Loads every image and sound, then the save, then calls `setOptionVolume()`. Asset mods load just before that call; factions and mod configs just after. |
| `love.update(dt)` | Every frame, before drawing. |
| `love.draw()` | Every frame. |
| `love.keypressed(key)`, `love.keyreleased(key)` | On key presses. |
| `love.mousepressed(x, y, button)`, `love.mousereleased(x, y, button)` | On mouse clicks. |
| `love.quit()` | On exit. |

To run code in one of these, add a pattern patch `after` its `function` line, as in [Module patches](#module-patches).

## The `player` table

`player` is one global table holding the whole game state. It is also what gets saved, so anything you add to it is written to the save file.

| Field | Holds |
|---|---|
| `player.deployedTroops` | Every soldier on the map, both sides. |
| `player.deployedVehicles` | Every vehicle and gun on the map. |
| `player.screenx`, `player.screeny` | The camera offset. Map position = mouse position + this. |
| `player.tp`, `player.command` | Tactical points, and the seconds left of the commander's take-command skill (while above 0 the player orders every Allied soldier). |
| `player.gameType` | `0` the Campaign, `1` Classic and every mode started from it. |
| `player.mnb2SubGame` | Which Classic mode runs, while `gameType` is `1`: `0` the usual start with four soldiers, `2` a random squad, `3` a squad you build with 20 TP, `4` six commandos, `5` last game's TP, `6` last stand, `7` the para challenge, `8` advanced trench mode, `9` rush, `99` a special event. |
| `specialEvent` | A global, not a `player` field: the special event the date gives, such as `"Xmas"`, `"Halloween"` or `"Brest"`. The event's own battle runs when `mnb2SubGame` is `99`, and some of the game's map code reads it in other battles too (from 12 December to 12 January, gifts and lights in the Ardennes). |
| `player.currentWave`, `player.currentKills` | Classic's wave number and kills this battle. |
| `player.mnb2Miss` | In Classic, the enemy soldiers that got behind your start line, up to 10. |
| `player.mnb2Rank` | Classic's commander rank, which unlocks its start modes. |
| `player.gameState` | `0` in battle, `1` in menus. |
| `player.diff` | Difficulty level. |
| `player.unlock` | The weapon upgrade tiers for each class: `player.unlock.rifle[1]` and so on. |
| `player.buildings`, `player.placeables`, `player.deco` | Buildings, placed objects (wire, sandbags), and decals. |
| `player.groundType`, `player.forest`, `player.fire` | Terrain patches, trees, and active fires. |
| `player.lootables` | Items lying on the ground. |
| `player.particles` | Active particles. |

## A soldier

Each entry of `player.deployedTroops` is a table, which game code usually calls `dude` or `soldier`.

| Field | Holds |
|---|---|
| `id` | A unique number. `convertedId(id)` turns it into the soldier's index in `player.deployedTroops`, or -1. |
| `faction` | `"allied"` or `"axis"`. |
| `tag` | Which unit art to draw, such as `"allied"`, `"sarge"`, `"para"`, `"french"`, `"grunt"`, `"crew"`, `"axis"`, `"officer"`, `"volks"`, `"vg"`, `"ss"`, `"fj"`, `"jager"`, `"luft"`, `"feld"`. |
| `playerControlled` | `1` for the player's soldiers, `0` for AI. |
| `name` | Display name. |
| `x`, `y`, `rotation` | Position and facing. |
| `targetx`, `targety` | Where the soldier is walking to. |
| `health`, `maxHealth` | Health. A soldier with 10 or less is out of action. |
| `dead` | `0` alive, `1` dead. |
| `state` | The animation frame, such as `"idle"`, `"aim"`, `"fire"`, drawn as the image `<tag>_<state>`. |
| `spec` | Class: `""` for a recruit, or `"rifle"`, `"light"`, `"gunner"`, `"medic"`, `"comms"`, `"officer"`, `"engy"`, `"scout"`, `"sniper"`, `"commando"`, `"sapper"`, `"intel"`. AI soldiers also have `"crew"`, `"mortarMan"`, `"sarge"` and `"AT"`. |
| `weapon` | The weapon table (below). |
| `skill`, `speed`, `detectRange`, `mineDetectRange`, `hthDamage`, `armor` | Combat stats. |
| `rank`, `xp`, `kills`, `patrols` | Progress. |
| `morale`, `pinned`, `stress` | Morale state. |
| `onFire` | Above `0` while the soldier burns; a burning soldier takes no move orders. |
| `selected` | Whether the player has the soldier selected. |
| `flagged` | Seconds the soldier stays revealed to the enemy. |
| `save`, `maxSave` | Veterancy saves left and earned. |
| `skill1Timer`, `skill2Timer`, `skill3Timer` | Cooldowns of the three class skills, in seconds. |

```lua
for i = 1, #player.deployedTroops do
  local dude = player.deployedTroops[i]
  if dude.faction == "allied" and dude.health > 10 then
    -- an Allied soldier who is still fighting
  end
end
```

## A weapon

`dude.weapon` is filled in by `weaponCreator(weapon, tag)`.

| Field | Holds |
|---|---|
| `tag` | The weapon's name, such as `"m1"`. Its images are `top_<tag>` and `side_<tag>` and its text is `weaponText_<tag>`. |
| `action` | `"semi"`, `"bolt"` or `"auto"`. |
| `class` | `""`, `"smg"`, `"lmg"` or `"atRifle"`. |
| `ammo`, `maxAmmo` | Rounds in the magazine and its size. |
| `range`, `damage`, `recoil`, `bulk` | Stats. |
| `rof`, `rofTime` | Rate of fire as shown, and the real delay between automatic shots. |
| `jam`, `jammed` | Jam chance per thousand, and whether it is jammed now. |
| `sound`, `magSprite` | The names of the fire sound and magazine image. |
| `rgCapable` | `1` if it can fire rifle grenades. |

To add a weapon without a faction, wrap `weaponCreator` ([Wrapping a game function](#wrapping-a-game-function)): build your weapon when your tag is asked for, and call the original for every other tag. The game falls back to a `k98` for tags it doesn't know.

## A vehicle

Entries of `player.deployedVehicles` have `tag` (`"sherman"`, `"tiger"` ...), `faction`, `callSign`, `x`, `y`, `rotation`, `health`, and `operationalTimer` (seconds before it leaves). A vehicle's images are mostly named `<tag>Body`, `<tag>Turret`, `<tag>_husk` and `<tag>_debris1` onward.

## Menus and buttons

| | |
|---|---|
| `menuPage` | The screen shown. `1` is the main menu; the game uses 0 to 20, QuarterMaster 85 to 87, and mods 100 and up. |
| `buttons` | The buttons on the current screen, rebuilt each time the screen changes. |
| `Button.new(x, y, width, height, label, status, hoverable, tooltip)` | Creates a button. `status` is `"active"` to accept clicks. |
| `<label>Button()` | The global function a click calls. |
| `uiFade` | The menu's current opacity (0 to 255), for fading your drawing with it. |
| `bigFont`, `cardFont` | The menu fonts. |
| `mousePrompt` | The click the game is waiting for after a button such as a gear buy or a radio call, as a number: the game's run from 1 to 109, QuarterMaster's from 9001 up. While it is set, the next click on a soldier or the map goes to the code for that number instead of selecting or moving. |

The game's screens by `menuPage`: 1 the main menu, 2 the career panel, 3 the squad panel, 4 a Campaign battle won, 5 the squad lost or retreated, 6 the briefing before a battle, 7 the commander ability pick, 8 options, 9 the demo screen, 10 Classic's debrief, 11 the first-time warning, 12 credits, 13 Classic's start modes, 14 the war won, 15 the war lost, 16 advanced options, 17 resetting profiles, 18 the memorial, 19 training or war, 20 trench mode's result.

**Buttons in a battle.** The game rebuilds the battle's buttons every 0.05 seconds (`buttonEngine` in `urb_engine.lua`), and draws their pictures elsewhere, so a button your mod adds has to be added again on each rebuild and drawn by your own code. A click calls `<label>Button()`, except that a label holding one of these anywhere goes to the game's own handler for it: `troop_`, `veh_`, `icon_`, `tipCuez`, `specking_`, `skill_`, `menu_soldier`, `menu_name`, `menu_skillSelect_`, `playerSkill_`, `headStone_`, `conditionSelect_`, `trenchAbility_`, `trenchShopAbility_`, `directiveOffer_` and `myDirectives_`. A label holding `mnb2` shows the global of the same name as its hover text above Classic's bar. Start your labels with your mod id and keep these words out of them.

## Useful functions

| Function | Does |
|---|---|
| `randNbr(max)` | A random whole number from 1 to `max`. |
| `distanceCheck(x1, y1, x2, y2)` | The distance between two points. |
| `distanceCheck2(a, b)` | The distance between two units. |
| `los(x1, x2, y1, y2)`, `los2(shooter, target)` | Line of sight between points or units. `los` takes both x values, then both y values. |
| `underCover(dude)` | Whether a soldier is in cover. |
| `floatyText(dude, text)` | Shows text floating above a soldier. |
| `anounceStuff(text)` | Shows an announcement. |
| `createGrunt(x, y, spec)` | Spawns an Allied soldier. |
| `spawnAxisTroops(x, y, spec)` | Spawns a German soldier. |
| `createAlliedSoldier(dude)` | Fills an empty table with a new Allied soldier's fields. |
| `weaponCreator(weapon, tag)` | Fills a weapon table for a tag. |
| `death(dude)` | Carries out a soldier's death once his `health` is 0 or less; set it first, as it does nothing otherwise. |
| `moraleHit(dude, amount)` | Applies a morale hit. |
| `buffer(dude, buffType)`, `hasBuffByTag(tag, dude)` | Gives a timed buff, and tests for one. |
| `giveAward(dude, award, icon)`, `hasAward(dude, name)` | Medals. |
| `revealAllEnemies()` | Reveals every enemy for a while. |
| `spawnMNB2Wave()` | Spawns a classic-mode wave. |
| `offerDirective(amount)` | Offers the player a choice of directives. |
| `createFire(x, y, size)` | Starts a fire. |
| `createExplosion(tag, x, y, dad)` | Sets off an explosion. `tag` picks the kind: `"mortarExplosion"`, `"mineExplosion"` and others listed in the function. `dad` is the soldier responsible, or nil. |
| `p38Strike(x, y, shots)` | Calls an air strike on a point. |
| `destruction(x, y, radius, foo)` | Destroys cover and decals in an area. |
| `createLootByName(name, x, y)` | Drops an item. |
| `addParticle(particle, type, x, y, rotation)` | Fills a particle table; then `table.insert(player.particles, particle)`. |
| `newProfile()`, `updateProfile(player)` | Creates a fresh save, and upgrades a loaded one. |
| `setOptionVolume()` | Applies the volume options. |

Text shown in the game lives in global variables in `includes/localisation.lua`: `weaponText_<tag>`, `<spec>_skillText_1` to `_3`, `mouseOver<Class>Spec`, `conditionTitle_<n>` and `conditionText_<n>`, `lootText_<item>`, and so on. Changing one is a one-line assignment in a patch, a `.txt` file in `assets/text/`, or a `[text]` entry in a faction.

---

# Tools

The launcher also has its own editor for mods, the [Mod Engine](#the-mod-engine).

## The `qm` command line

`qm.exe` comes with QuarterMaster: the installer puts it beside the launcher and can add it to PATH, and the zip has it next to `qm-launcher.exe`. It works on the same library, profiles and saves as the launcher. The commands a mod author uses:

| Command | Does |
|---|---|
| `qm new <id> "<name>" [--template <t>]` | Creates a new mod folder from a template (below). |
| `qm lint <mod_dir> [--fix]` | Checks `mod.json`, runs every patch against the game's files to find patterns that don't match, checks a `faction.toml`, names the features used without their name in `qm_features` (`--fix` adds them), and lists what the code can do. Run it before every release. |
| `qm validate [--mod-dir <dir>] [--json]` | Runs all enabled mods together offline and reports conflicts between them. |
| `qm test-patches [--target <file.lua>] [--mod-dir <dir>]` | Lists, for each game file, the patches that ran on it in order, with their result and the lines they wrote. |
| `qm faction check <mod_dir> [--json]` | Checks a faction and lists what it changes. |
| `qm watch [--relaunch]` | Watches your workspace folder and re-checks mods as you save. With `--relaunch`, restarts the game. |
| `qm pack <mod_dir> [--out <dir>]` | Builds the release `.zip` and prints its checksum entry. |
| `qm schema [--out <dir>]` | Writes the editor schemas `mod.schema.json`, `qm.schema.json`, `faction.schema.json`, `structures.schema.json` and `sounds.schema.json` into `schemas` (or `--out`). |
| `qm sync-workspace [<dir>]` | Imports every mod in a workspace folder into the launcher's library. |
| `qm import <path>` | Imports one mod (folder or zip). |
| `qm launch [--profile <id>] [--vanilla]` | Starts the game with a profile, or without mods. |
| `qm status` | Shows the game path, version, library and profiles. |

`qm profile ...` and `qm save ...` manage profiles and save slots; `qm --help` lists everything.

### Templates

`qm new <id> "<name>" --template <template>` makes a folder named after the mod from one of the [templates](#starting-from-a-template), with your id and name in place of the template's, and a `README.md` (with what to try next) when the template has none. Without `--template` you get `first-patch`. `--author "<name>"` fills in `authors`, and `--dir <folder>` makes the mod somewhere other than the current folder. Every template passes `qm lint` as it is, so you start from a mod that loads. `qm --help` lists the templates.

Older template names still work and give the template that took them in: `patch` and `single_anchor_patch` (`first-patch`), `multi_file_engine_hook` and `gameplay_patch` (`module`), `settings`, `gmenu_settings` and `gmenu_config` (`options`), `assets`, `sound_replacer`, `asset_file_injection` and `custom_battle_music` (`replace-sounds`), `sprite_replacer` (`replace-images`), `faction` and `faction_mod` (`faction-minimal`), and every template id from before 2.2.2 that was merged into another.

## Editor schemas

The schema files give completion and error checking as you type:

- `mod.json`: add `"$schema": "<path>/mod.schema.json"`.
- `qm.toml`, `faction.toml`, `structures.toml` and `sounds.toml`: make the first line `#:schema <path>/qm.schema.json` (or `faction.schema.json`, `structures.schema.json`, `sounds.schema.json`), in editors with a TOML extension that reads schemas, such as Even Better TOML for VS Code.

`<path>` is a folder with your own copy (`qm schema --out <folder>` writes one) or the QuarterMaster site, which always has the current ones:

```
https://gamiseus.github.io/schemas/mod.schema.json
https://gamiseus.github.io/schemas/qm.schema.json
https://gamiseus.github.io/schemas/faction.schema.json
https://gamiseus.github.io/schemas/structures.schema.json
https://gamiseus.github.io/schemas/sounds.schema.json
```

## The `qm` Lua module

Inside the game, `require "qm"` (or `require "quartermaster"`) returns a table of information and helpers.

```lua
local qm = require "qm"
print(qm.name, qm.version)       -- "QuarterMaster", "1.8.2"
print(qm.mod_dir)                -- the Mods folder
```

| Member | Is |
|---|---|
| `name`, `short_name`, `version` | `"QuarterMaster"`, `"QM"`, and the version. |
| `mod_dir` | The path of the Mods folder. |
| `log_path` | The path of the current log file. |
| `debug`, `dev` | `true` when the game was started in [debug mode](#debug-mode) or with [developer commands](#developer-commands). |
| `dump_game_files(target, filter)` | Debug mode only. Extracts the game's original files, loaded yet or not. `target` is a folder (relative to the Mods folder, default `qm/game-dump`); `filter` is `"lua"` (default) for scripts or `"*"` for everything. Returns `true, count, path` or `false, message`. `dump_vanilla` is the same function. |
| `dump_patched()` | Debug mode only. Writes every game Lua file with all patches applied to `Mods/qm/dump/`, including files the game hasn't loaded yet. Returns `true, count, path` or `false, message`. |
| `get_var(name)`, `set_var(name, value)`, `remove_var(name)` | Reads and changes the [`[vars]`](#variables-vars) values. Values are text. |
| `reload_patches()` | Re-reads every mod's patch files from disk. Game files already loaded stay as they were patched. |
| `set_dump_all(on)`, `is_dump_all()` | Whether every file the game loads is saved to the dump folders, not only the ones your mods patch. Off by default, on in debug mode. |

### `QM.Sprites`

`QM.Sprites` controls the size an image is shown at ([Image resolution and size](#image-resolution-and-size)) and where it sits in its box ([Lining an image up](#lining-an-image-up)). It exists in every modded game.

```lua
local badge = love.graphics.newImage("example_badge.png")   -- a 400x400 file
QM.Sprites.setScale(badge, 0.25)
print(badge:getWidth())                                      -- 100
```

| Function | Does |
|---|---|
| `setSize(image, w, h)` | Shows the image at an exact size. |
| `setScale(image, k)` | Shows it at `k` times its own pixel size. `1` is its pixel size. |
| `matchSize(image, other)` | Shows it at the size `other` is shown at. |
| `setTransform(image, t)` | Moves, sizes, turns and mirrors the picture in its box: `t` is `{ offset = { x, y }, draw_size = { w, h }, rotate = degrees, flip = "x" }`, any of them, as the `[sprites]` keys. `nil` takes it off. |
| `transformOf(image)` | The image's place as `setTransform` takes it, or `nil` when it has none. |
| `reset(image)` | Back to its pixel size, with no place. |
| `rawSize(image)` | The file's real width and height. |
| `scaleOf(image)` | Shown size over pixel size, as two numbers (width, height); `1, 1` at its pixel size. |

To copy an image's own pixels, for example onto a Canvas or into an atlas, draw it with a scale of one over `scaleOf`: `love.graphics.draw` shows it at its shown size, so a plain draw of a 400x400 file shown at 100x100 copies 100x100 pixels.

```lua
local kx, ky = QM.Sprites.scaleOf(badge)
love.graphics.draw(badge, 0, 0, 0, 1 / kx, 1 / ky)          -- 400x400 pixels
```

### `QM.Log` and `QM.Check`

`QM.Log` writes a warning to the log and keeps it for the launcher, which lists the last run's warnings by mod on the Health card. `QM.Check` checks names your mod gives once the game has loaded.

```lua
QM.Log.warn("ExampleMod", "no spawn point on this map, using the edge")
QM.Check.ref("image", "example_badge", "example_mod", "[example.badge]")
```

| Function | Does |
|---|---|
| `QM.Log.warn(area, text[, mod_id])`, `QM.Log.error(...)` | Writes `[QM][area] text` to the log and keeps it, with the mod it is about: `mod_id`, else the mod whose code called. The launcher keeps the first 300 of a run and counts the rest. |
| `QM.Check.ref(kind, name[, mod_id[, where]])` | Checks after `love.load` (at once, when called later) that `name` names something the game has: `kind` is `"image"` for a loaded image, `"global"` for any value. A missing name is a `[QM][Check]` warning with the nearest name that exists and `where`, your label for it. |
| `QM.Check.bad[name]` | `true` for a name the check found missing. |

QuarterMaster checks the entries of item pools this way, whether they come from `[pools]` or `QM.Pools.edit`, and leaves a missing one out of the pool, so the game never draws it.

## The launcher

What the launcher shows on a mod's page:

| Tab | Shows |
|---|---|
| Overview | The description, authors, links, README, and every file the mod comes with, by folder and with sizes; click a file's name to view it. It also sets the mod's colour in the patch views (the launcher picks one until you do). |
| Options | The mod's `config.toml` options, editable outside the game. |
| Patches | Every patch and whether it applied, conflicts with other mods, and the fixes for them. |
| Load Order | Where the mod sits and what it depends on. |
| Security | What the [code scan](#the-security-scan) found. |

On the Patches tab, a file's changes scroll sideways for long lines (**Wrap** wraps them). **Assets** lists every sound, image and font a mod or faction replaces, and **View** on a file shows the game's version and each mod's side by side: images shown, sounds played, text as text. Conflicts that belong to no line (a module that replaces a whole game file, two mods setting one `[vars]` name) are listed above the files, each with **View** for the game file it names and **Dismiss**. A dismissed conflict stays under "Dismissed" for that profile and stops counting until **Show again**. Errors can't be dismissed.

**Versions.** With more than one version of a mod installed, its version in the mod list is a picker: each profile chooses its version, the newest until you pick another. Installing a version of a mod that is already there asks: **Upgrade** puts it in place of the installed one (a version another profile uses stays), **Install alongside** keeps the installed versions too. An update from the Mods screen works like Upgrade. The Overview tab lists the versions, each removable there; a profile set to a removed version goes back to the newest.

**Sharing a profile.** **Manage profiles** shares a profile two ways:

- **Copy share code** copies a code starting `QM2-`: the profile's mods and their versions, the load order and the mod options. **Import share code** in the profile menu shows each mod as installed, to download or missing, then downloads the missing ones from Browse, checked against the published files, and makes the profile, set to those versions. A code can't bring a mod that isn't in Browse; the launcher names those when it copies the code.
- **Export as modpack...** saves a `.qmpack` file. Mods in Browse are named by their release and downloaded when the modpack is imported; the files of every other mod go in the file. **Put every mod's files in the modpack** puts them all in, for a modpack you attach to a release or for players without the internet. **Import modpack...** in the profile menu, or dropping the file on the launcher, imports it the same way as a code. A modpack holds at most 512 MB of mods.

A launcher older than the one that made a code or modpack refuses it: update QuarterMaster first. A mod version that can no longer be downloaded is replaced by the one Browse lists now, and the import says so. A mod that needs a newer QuarterMaster (its `min_qm` or `qm_features`) is named before the import, when it is installed or in the modpack.

A share code also travels as a link, `qm://import-profile?code=QM2-...`, and a `.qmpack` file can be opened from Windows. Either opens the same import in the launcher, the one already running if there is one; nothing is made until you press **Import**. The installer registers both. With the zip download, run `qm register-protocols` once in the launcher's folder.

A mod states its version in `mod.json` or in the `[manifest]` of its `qm.toml`. One with neither (a folder of `assets/`, or only a `faction.toml`) is installed as `0.0.0`, and the launcher says so; any version the author gives it later counts as newer.

The Diagnostics screen has the crash list (see [Crashes](#crashes)), the live log, and a health report. Two switches under **Settings > Launch** matter to mod authors, in every profile: **Debug mode** starts the game in [debug mode](#debug-mode), and **Developer commands** unlocks the game's own [developer commands](#developer-commands).

**Language.** The launcher shows its text in the language Windows uses when it has a translation for it; **Settings > Appearance > Language** picks another once a second language is in. The results of mod checks, the logs and crash reports stay in English. A translation is one text file; `TRANSLATING.md` in QuarterMaster's repository explains how to add one.

### Game window settings

**Settings > Game window** sets the game's window size, fullscreen and its type, borderless, resizable, VSync and monitor, each starting on "Game default". The launcher writes your values into a small mod of its own, **Game window settings** (id `qm_game_window`), turned on in the active profile. The mod appends to `conf.lua`, runs the game's own `love.conf` and then sets your values, so they apply over a mod that edits the same lines. It shows on the Patches tab like any other patch. Turn it on in other profiles from the mod list, and don't use `qm_game_window` as your own mod's id.

### Old Mods folders and manual installs

If the game folder holds a real `Mods` folder the launcher did not make, the launcher copies it into its `backups` folder before putting its own `Mods` in place. **Settings > Copies of old Mods folders** lists those copies, with their size and contents, and deletes the ones you no longer need.

Before the launcher, QuarterMaster was installed by hand: `winmm.dll` and a `Mods` folder in the game folder. When the launcher finds that, **Import** copies every mod in that `Mods` folder into the library and turns it on in the active profile, moves the folder into `backups`, and deletes the old `winmm.dll` (the launcher puts its own there at each launch). A folder that can't be read as a mod is listed with the reason. **Not now** changes nothing, and the offer returns at the next start.

### Where the launcher keeps its data

| How it was installed | Data folder |
|---|---|
| With the installer | `qm-data` in the install folder, by default `C:\Program Files\QuarterMaster\qm-data` |
| The zip, unpacked anywhere | `qm-data` beside `qm-launcher.exe` (the zip's `portable.txt` asks for this) |
| `qm-launcher.exe` alone, with no `portable.txt` beside it | `%APPDATA%\QuarterMaster` |

The data folder holds the library, the profiles, the save slots, the backups and the settings; **Settings > Folders** opens it. A launcher that keeps its data beside itself and finds earlier data in `%APPDATA%\QuarterMaster` offers once, at its first start, to move it over. The first start also asks for the game, the save folder and a workspace mods folder (only for making mods; the suggested one is `mod-workspace` beside the launcher, and any folder you already keep mods in works).

The installer can put `qm.exe` beside the launcher and add that folder to PATH, so `qm` works in any terminal. Uninstalling takes QuarterMaster's files out of the game folder, and its checkbox decides whether `qm-data` goes too. A workspace mods folder is never deleted.

### Reporting a problem

**Report a problem** (Diagnostics, and Settings > About) asks what the problem is about, a title and what happened, then opens a new issue on QuarterMaster's GitHub page with that text filled in; the launcher itself sends nothing. With **Make a report file to attach** on, it also writes a zip to drag onto the issue: your description, the mod list and load order, the launcher's settings, the last lines of the launcher and game logs and the recent crash reports, with your Windows user name and Steam id removed. When a player reports a problem with your mod, ask for that file.

## The security scan

QuarterMaster reads every mod's Lua and lists what it is able to do, so players can decide what to trust. It reads the `.lua` and `.toml` files, any other file a patch names as a `source`, and any file of the mod its Lua names in quotes (`dofile("extra.dat")`), whatever the extension. Images, sounds and fonts are never read as code, and a file whose name is built at run time is not seen. Nothing is blocked, and a mod that does none of these is reported as plain sandboxed Lua.

| Capability | Found by | Rated |
|---|---|---|
| Running programs | `os.execute`, `io.popen`, `os.remove`, `os.rename` | High |
| Native code | `require "ffi"`, `ffi.load`, `ffi.cdef`, `package.loadlib` | High |
| Network access | `require "socket"`, `socket.http`, `ssl.https`, `enet` | Medium |
| Reading or writing any file | `io.open` and its relatives | Low |
| Loading code at run time | `loadstring`, `loadfile`, `dofile` | Low |

Use `love.filesystem` for files where you can: it is confined to the game's save folder and isn't flagged. `qm lint` shows the same findings before you publish.

---

# Quick reference

## Patch keys

A patch starts with `[[patches]]` and `[patches.<type>]`, or with `[[<type>]]` alone ([Two ways to write a patch](#two-ways-to-write-a-patch)).

| Key | Pattern | Regex | Copy | Module |
|---|---|---|---|---|
| `id` | yes | yes | yes | yes |
| `group` (a label for the launcher) | yes | yes | yes | yes |
| `name`, `description` | yes | yes | `name` | |
| `target` | yes | yes | yes | |
| `pattern`, `payload`, `position` | yes | yes | `payload`, `position` | |
| `times` / `expect` | yes | yes | | |
| `match_indent` | yes | | | |
| `root_capture`, `line_prepend`, `verbose` | | yes | | |
| `sources` | | | yes | |
| `source`, `name` (to require), `before` (file), `load_now` | | | | yes |
| `priority`, `on_failure` | yes | yes | yes | yes |
| `before`, `after` (patch order) | yes | yes | yes | |
| `requires`, `anchors`, `sites`, `stack` | yes | yes | | |
| `apply_as` | yes | | | |

## Positions

| Patch type | Values |
|---|---|
| Pattern, regex | `"before"`, `"after"`, `"at"` |
| Copy | `"prepend"`, `"append"` |

## qm.toml data tables

In the order of the wiki's pages. Which game modes each one reaches: [Game modes](#what-reaches-which-mode).

| Table | In `qm_features` | Section |
|---|---|---|
| `[strings]` | `strings` | [Text written into the code](#text-written-into-the-code-strings) |
| `[sprites]` | `sprite_sizes` | [Image resolution and size](#image-resolution-and-size) |
| `[buffs.<name>]` | `buffs` | [Buffs](#buffs-buffs) |
| `[perks.<name>]` | `perks` | [Perks](#perks-perks) |
| `[abilities.<name>]` | `abilities` | [Commander abilities](#commander-abilities-abilities) |
| `[resources.<name>]` | `resources` | [Resources](#resources-resources) |
| `[pools.<pool>]` | `item_pools` | [Loot and weapon pools](#pools-pools) |
| `[[ordnance]]`, `[[explosions]]` | `ordnance_tables` | [Ordnance](#ordnance-ordnance-and-explosions) |
| `[vehicles.<tag>]` | `vehicles` | [Vehicle numbers](#vehicle-numbers-vehicles) |
| `[campaign]` | `campaign_maps` | [Campaign maps](#campaign-maps-campaign) |
| `[[waves]]` | `wave_tables` | [The enemy's waves](#the-enemys-waves-waves) |
| `[conditions.<name>]` | `conditions` | [Battle conditions](#battle-conditions-conditions) |
| `[conditions.<name>] objective` | `objectives` | [Objectives](#objectives-what-the-squad-has-to-do) |
| `[map_types.<key>]`, `[map] types` | `map_types` | [Map types](#map-types-map_types) |
| `[map]` | `placed_objects` | [Objects on the map](#objects-on-the-map-map-and-place) |
| `[sprites.<image>] variants` | `map_variants` | [Variants](#variants-other-looks-for-map-objects) |
| `[[civilians]]` | `civilians` | [Civilians](#civilians-civilians) |

An `icon` from a file needs `icon_files` as well. Structures have a file of their own, `structures.toml` (`structures`): [Structures](#structures-structurestoml).

## config.toml tables

| Table | Required keys | Optional keys |
|---|---|---|
| top level | | `name` |
| `[[options]]` | `id`, `label` | `type`, `default`, `description`, `options`, `labels`, `button_text`, `on_click`, `show_if`, `submenu`, `aliases` |
| `[[keybinds]]` | `id`, `name`, `default` | `category`, `tab`, `modifiers`, `secondary`, `description`, `on_trigger` |
| `[[modes]]` | `id`, `title` | `subtitle`, `description`, `icon`, `priority`, `on_click` |
| `[[pages]]` | `id`, `title` | `content`, `action_label`, `action_on_click` |

## Where things are stored

| What | Where |
|---|---|
| Mod settings | `saveModSettings.lua` in the game's save folder; in Lua, `QM.settings.<mod_id>.<option_id>` |
| Keybinds | `saveKeybinds.lua` in the game's save folder |
| The game save | `saveMNB3.lua` (with `backUp.lua`), loaded into `player` |
| Logs, dumps, crash reports | `Mods/qm/` |

## Ids to keep unique

Every mod shares these names, so start each with your mod id:

- patch ids (`example_mod:name`)
- keybind ids (`example_mod_ping`)
- `[vars]` names
- button labels, and so their `<label>Button` functions
- global variables and fields you add to `player` or to soldiers
- files you write with `love.filesystem`
