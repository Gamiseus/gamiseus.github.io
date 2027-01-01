# QuarterMaster Modding Wiki

Everything a mod author can use in QuarterMaster (QM) for *Mud and Blood* 1.0, from swapping a sound to patching the game's code and publishing the mod.

After **Getting started**, five groups cover one part of the game each, from soldiers to the battle map. Most of their pages take a few lines of TOML and no code, and end with the `QM` Lua module that does the same. Tables only a faction takes say so. The camera, obstacles, particles and decals are mostly for Lua. After these groups come faction mods, code and Lua, working with other mods, testing and publishing, and reference pages.

The examples share one made-up mod, **Example Mod** (`example_mod`).

## Where to start

| You want to... | You need | Read |
|---|---|---|
| Replace sounds, music, sprites or fonts | Files in a folder | [What a mod is](#what-a-mod-is), [Replacing art and sound](#replacing-art-and-sound-assets) |
| Learn how the data tables work, or keep a change to part of the Campaign | TOML only | [Game data](#game-data-qmtoml) |
| Change one game mode only (the Campaign, Classic, Trench mode, Rush, a special event), or check which modes a table reaches | A key on some tables, or a little Lua | [Game modes](#game-modes) |
| Change buffs, perks, classes, skills or the commander's abilities, or give soldiers a battery, stamina or ammunition to spend | TOML only | [Buffs and perks](#buffs-and-perks), [Classes and skills](#classes-and-skills), [Commander abilities](#commander-abilities), [Resources](#resources) |
| Change weapons or what the dead and supply crates leave, or add grenades, mortars, artillery, air strikes, drones or aircraft | TOML only | [Weapon behaviour](#weapon-behaviour), [Loot and weapon pools](#loot-and-weapon-pools), [Ordnance](#ordnance), [Fire support](#fire-support), [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) |
| Change how vehicles fight, or give them turrets, images, guns and wrecks | TOML only | [Vehicle numbers](#vehicle-numbers), [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), [Vehicle wrecks and debris](#vehicle-wrecks-and-debris) |
| Change the Campaign's maps, the enemy's waves, battle conditions or objectives | TOML only | [Campaign maps and waves](#campaign-maps-and-waves), [Battle conditions](#battle-conditions), [Objectives](#objectives) |
| Make a game mode of your own, with its card, save and battles | TOML, and Lua for its rules | [Making a game mode](#making-a-game-mode) |
| Give the player a place between battles: a camp to walk about in, a chart to pick from, people to talk to, a shop | TOML only | [Scenes](#scenes) |
| Build battle maps, place objects, give buildings walls and cover, or add civilians | TOML only | [Map types](#map-types), [Map objects](#map-objects), [Structures](#structures), [Civilians](#civilians) |
| Add ground to fight over, enemy groups that come out of a place, or plans and patrols | TOML, or a little Lua | [Zones and spawns](#zones-and-spawns) |
| Move the camera, use taller maps, make soldiers walk round something, or draw particles and marks on the ground | Mostly Lua | [Camera and taller maps](#camera-and-taller-maps), [Obstacles](#obstacles), [Particles and decals](#particles-and-decals) |
| Put a different army on one side | One data file plus art and sound | [Faction mods](#faction-mods-factiontoml) |
| Change a number or a line in the game's code | TOML patches | [Changing game code](#changing-game-code-qmtoml) |
| Add your own Lua code | TOML plus Lua | [Adding your own Lua files](#adding-your-own-lua-files), [Events, saves and the AI](#events-saves-and-the-ai) |
| Give players settings, keybinds or a menu page | A `config.toml`, plus Lua to act on it | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) |
| Make your mod work with another mod | Anchors and compatibility patches | [Working with other mods](#working-with-other-mods), [Compatibility patches](#compatibility-patches-and-adjusted-copies) |
| Look up a game table, function or key | | [Game reference](#game-reference), [Quick reference](#quick-reference) |
| Test, debug, package and publish | | [Testing and debugging](#testing-and-debugging), [Packaging and publishing](#packaging-and-publishing), [Tools](#tools) |
| Make mods in an editor that checks them as you type | A workspace folder | [QM Engine](#qm-engine) |

The wiki describes the newest QuarterMaster, the top entry of the [changelog](../Quartermaster/CHANGELOG.md).

---

<!-- group: Getting started -->

# What a mod is

## How QuarterMaster loads mods

QuarterMaster never changes the game's files on disk. Its `winmm.dll`, next to `mnb.exe`, loads with the game. As the game loads each of its Lua files, QuarterMaster patches that file in memory with the changes of every enabled mod. Remove the mods and the game is vanilla again.

The launcher keeps mods in a library and builds the active profile's `Mods` folder, which the game reads. While you develop, it can run a workspace folder's mods directly ([Testing and debugging](#testing-and-debugging)).

## The files in a mod

A mod is a folder or a `.zip` of one. Every file is optional, but there must be something to load: `qm.toml` or another patch file, `config.toml`, `faction.toml`, `structures.toml`, `sounds.toml` or a file in `assets/`.

```
ExampleMod/
  mod.json          who the mod is: id, name, version, what it needs
  qm.toml           changes to game data and game code (patches)
  config.toml       settings, keybinds and menu entries
  faction.toml      a faction that replaces the Allies or the Germans
  structures.toml   walls, windows and cover on buildings and map objects
  sounds.toml       sound lines, for a mod with many
  assets/           sounds, music, sprites and fonts that replace the game's
  languages/        the mod's texts in other languages
  example.lua       your own Lua files, loaded through qm.toml
  README.md         shown in the launcher, and on the mod's page when published
  CHANGELOG.md      shown in the launcher
```

| File | Read by | Needed when |
|---|---|---|
| `mod.json` | Launcher and game | Always recommended. Without it the mod is named after its folder, and can't list `qm_features`. |
| `qm.toml` | Game | You change game data ([Game data](#game-data-qmtoml)) or change or add game code. |
| `config.toml` | Game and launcher | You offer settings, keybinds or menu entries. |
| `faction.toml` | Game | You make a faction. |
| `structures.toml` | Game | You give buildings and map objects [walls, windows and cover](#structures-structurestoml). |
| `sounds.toml` | Game | You keep [sound lines](#sound-lines-sound_lines) in a file of their own. |
| `assets/` | Game | You replace or add art and sound. |
| `languages/` | Game | You [translate your mod](#other-languages-languages). |

Other layouts QuarterMaster accepts:

- Version folders (`ExampleMod/1.0.0/mod.json`): when the top folder has no mod files, the newest is used. The launcher's library stores mods this way.
- A zip works like a folder. Its files are in one folder inside (`ExampleMod/mod.json`, as `qm pack` builds it) or loose at the top. The launcher unpacks zips on import, so this matters only for zips placed by hand.
- Every `.toml` under the mod's `qm/` folder loads as a patch file too, after `qm.toml`, in file-name order. Each needs its own `[manifest]` with a `version`, as `qm.toml` does: without one the game leaves out the whole mod. A list (`[[waves]]`) in two files is one list.
- `quartermaster.toml` is another name for `qm.toml` (`qm.toml` wins if both exist).

One copy loads per mod id. When two folders or zips have the same id, a folder wins over a zip; otherwise the first by name wins. `qm validate` warns about the other. A mod folder holding a `.qmignore` file is skipped.

Template: [`empty`](#starting-from-a-template).

## mod.json

```json
{
  "$schema": "https://gamiseus.github.io/schemas/mod.schema.json",
  "schema_version": 1,
  "id": "example_mod",
  "name": "Example Mod",
  "version": "1.0.0",
  "authors": ["Your Name"],
  "description": "A short sentence about what the mod does.",
  "category": "Gameplay",
  "tags": ["Example"],
  "load_priority": 50,
  "game_version": ">=1.0"
}
```

Only `id`, `name` and `version` are required. `$schema` gives completion and error checks in editors that support JSON Schema; `qm schema --out <folder>` writes a copy to point it at offline.

| Key | Meaning |
|---|---|
| `schema_version` | The format of `mod.json`: 1, also when left out. |
| `id` | Permanent identifier: 1 to 64 lowercase letters, digits, `_` and `-` (`example_mod`). Never change it after release. |
| `name` | The name players see. |
| `version` | Such as `1.0.0`, or `1.1.0-beta.1` for a version before 1.1.0. Raise it with every release. |
| `authors` | A list of names; `"author": "Your Name"` also works. |
| `description` | A short summary. |
| `category` | One of `Core`, `UI`, `Gameplay`, `Content`, `Audio`, `Visuals`, `Tools`, `Dev`, `Modpack`, `Other`; `qm lint` warns about any other. |
| `tags` | Free-form labels. The launcher and the site don't show or search them. |
| `load_priority` | When the mod's changes run; lower first. Default 50. |
| `game_version` | Supported game versions, as a range (`">=1.0"`). The launcher warns when the game's is outside it; the mod still loads. |
| `entry_patch` | Not used: the game loads `qm.toml` (or `quartermaster.toml`) and `qm/*.toml`. `qm lint` warns when it names another file. |
| `homepage`, `github`, `nexus` | `https` links on the mod's Overview tab in the launcher. `github` can also be `owner/repo`. |
| `update_keys` | Where the launcher looks for updates: `"GitHub:owner/repo#ExampleMod.zip"`. |
| `relationships` | How the mod relates to other mods (below). |
| `min_qm`, `qm_features` | The QuarterMaster version or features the mod needs ([Feature gates](#feature-gates-min_qm-and-qm_features)). |
| `overrides` | Launcher code-check findings you have reviewed and want silenced ([Code checks](#code-checks)). |
| `save_content` | Weapons the mod adds, with the game weapon each becomes while the mod is off ([Saves and your mod](#saves-and-your-mod)). |

- `id`: other mods, saves and settings refer to it. The site's mod list takes no other form: `qm lint` and QM Engine warn about one, and packing a release refuses it.
- `load_priority`: a mod always runs after the mods it `requires` or loads after. Otherwise, mods with equal priority run in the order of their folder names (the ids, in the launcher). Players can change a mod's priority. Mods others build on use 5 or 10, tools that should run last 90.
- `update_keys`: other keys, such as a Nexus Mods page id, are kept but not checked, and `qm lint` warns about them. `github` in either form also counts as an update key, after those listed here.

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
| `requires` | Mods this mod can't run without, each with a version range. Each also counts as `load_after`. |
| `recommends`, `suggests` | Mods that go well with this one, each with a version range. Shown in the launcher, not enforced. |
| `conflicts` | Mods (and versions) that can't run together with this one. The launcher reports an error before a launch; the game does not check. |
| `load_after`, `load_before` | Which mod's code stands first where both add at one game line ([in dependency order](#where-your-block-goes-at-a-shared-line)). No error if the other is missing. |
| `provides` | Other ids this mod answers to: providing `"other_mod"` satisfies another mod's `requires` on it. Version ranges are then checked against this mod's `version`. |

- `requires`: the launcher reports an error before a launch when a required mod is off, missing or of another version. If the player launches anyway, this mod still loads. When a required mod fails to load in the game, this mod is skipped too.
- `recommends`: the launcher also shows a note while the recommended mod is off.
- `requires`, `load_after` and `load_before` also decide when patches run: yours run after those of a mod you load after, whatever either mod's `load_priority` is. A patch with a `priority` of its own goes by that. Two mods that each load after the other count as unrelated, with a warning in the log.

Version ranges use `>=`, `<=`, `>`, `<`, `=`, `^` and `~`, combined with spaces (`">=1.2 <2"`). A bare version means exactly that version; `"*"` means any. A letter counts as newer than the plain number, so `">=1.0"` includes game 1.0a, while `"1.0"` and `"<=1.0"` leave it out.

### Saves and your mod

The game saves the whole `player` table, so anything your mod puts there stays after the mod is turned off. Put only numbers, strings, booleans and tables of them there. An image or a sound in it makes every save fail.

**Values.** When your code sets a `player.<name>` that the game's own code never sets, QuarterMaster records it as your mod's. `player._qm_meta` lists the profile, the enabled mods and each mod's values. Use a name of your own (`player.example_mod_points`, not `player.points`). Names that start with `qm` or `_qm` are QuarterMaster's and are not recorded. [`QM.Save`](#mod-data-in-the-save-qmsave) picks the name for you.

Once no profile on that save slot loads your mod, the launcher's Saves screen offers **Clean up** for the slot's Campaign, Classic and Mazocore saves. It runs only when the player asks, makes a backup first, and removes only values one mod alone wrote.

**Weapons.** Once your mod is off, the game no longer knows the mod's weapons that saved soldiers carry. Declare each one in `mod.json` with the game weapon it becomes:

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

Keys are your weapon tags, values game weapon tags (anything else becomes the K98). While your mod is on, these weapons are left alone. While it is off but still installed in the launcher, they are rebuilt as their base weapon when a save loads, in squads, class unlocks and swapped weapons. Factions need no entry ([Players, profiles and saves](#players-profiles-and-saves)).

The list is not read once the mod is removed from the launcher, or in a launch without mods. Its weapons then count as undeclared. Before a launch without mods from a profile that has mods, the launcher backs up the save slot, and offers to put the save back afterwards.

An undeclared weapon is replaced only when the game could not draw it. A soldier's weapon the game neither knows nor has a `top_<tag>` image for becomes the K98 on load, and the log names it. An undeclared tag in an unlock list or a swapped weapon is not changed.

Before a launch, the launcher also warns when the profile's save slot was last played with mods the profile does not load.

Game files: `includes/urb_engine.lua` (`updateProfile`, `postMissionAdmin`, `weaponCreator`), `includes/weapons.lua`, `includes/profileStore.lua`, `includes/profileMigrations.lua`, `includes/ser.lua`, `includes/drawFiles.lua` (`drawState0`).

## Feature gates: `min_qm` and `qm_features`

A QuarterMaster older than a mod's `min_qm`, or without a feature in its `qm_features`, skips the mod and every mod that requires it, and tells the player why ("needs QuarterMaster 1.8.0 or newer (this is 1.7.0)").

```json
{
  "min_qm": "1.8.0",
  "qm_features": ["anchors", "apply_as"]
}
```

`min_qm` is a version (that version or newer) or a range (`">=1.8 <2"`); anything else also skips the mod. `qm_features` lists the features the mod uses, and only those. A name QuarterMaster doesn't know, such as a misspelled one, also skips the mod.

Gates cover a whole mod, never a single patch or entry. Patch-level [`requires`](#a-patch-that-needs-another-patch) has no feature name: set `min_qm` if your mod relies on it.

[QM Engine](#qm-engine)'s **Check mod** and `qm lint <mod> --fix` add most missing names; plain `qm lint` lists them in one warning. The check looks in `qm.toml`, the files in `qm/`, `faction.toml`, `config.toml`, `structures.toml`, `sounds.toml` and your Lua files. It never asks for `min_qm` or `tall_maps`, so add those yourself.

Many feature names also make QuarterMaster add the game-code hooks their features run through, so an unlisted feature can do nothing. A faction gets its hooks from its keys. List its features all the same: an older QuarterMaster leaves out a whole faction that has a table or key it can't read.

Each page names the feature its keys need. All of them, oldest first:

| Feature name | List it when you use | Since |
|---|---|---|
| `overrides` | `[[overrides]]` | 1.6.0 |
| `anchors` | `anchors`, `within`, `sites`, `replace_anchors` | 1.6.0 |
| `regex_anchors` | Anchors on regex patches | 1.6.0 |
| `stack_hint` | `stack` | 1.6.0 |
| `stack_rules` | `stack_below` / `stack_above` in an override | 1.6.0 |
| `apply_as` | `apply_as = "edits"` | 1.6.0 |
| `skip_hunks` | `skip_hunks` in an override | 1.6.0 |
| `run_as` | Adjusted copies that run as their base mod (written by the launcher) | 1.6.0 |
| `min_qm` | `min_qm` itself | 1.6.0 |
| `sprite_sizes` | `[sprites]` rules, or images that must be shown at the original's size | 1.8.0 |
| `asset_choices` | `[[asset_choices]]` | 1.8.0 |
| `short_patches` | Short-form patches: `[[pattern]]`, `[[regex]]`, `[[copy]]`, `[[module]]` | 2.0.0 |
| `config_submenus` | `type = "submenu"` options | 2.0.2 |
| `events` | `QM.Events` | 2.1.0 |
| `ordnance` | `QM.Ordnance`, `QM.Explosions`, `[[ordnance]]` or `[[explosions]]` in `faction.toml`, or an ability or battle condition in `qm.toml` that calls in ordnance | 2.2.0 |
| `skills` | `QM.Skills`, or `[[skills]]` in `faction.toml` | 2.2.0 |
| `ranks` | `[ranks]` in `faction.toml` | 2.2.0 |
| `faction_sprite_sizes` | A `[sprites]` entry in `faction.toml` written as a table (`{ file = ... }`), such as one with a size or a place | 2.2.0 |
| `sprite_transforms` | `offset`, `draw_size`, `rotate` or `flip` in a `[sprites]` rule of `qm.toml` | 2.2.0 |
| `grenade_reskins` | An `[[ordnance]]` entry with `reskin` in `faction.toml` | 2.2.2 |
| `skill_backdrops` | `backdrop` or `sprite_icon` on a skill in `faction.toml`, an ordnance's `skill` too | 2.2.2 |
| `faction_intro` | `[intro]` in `faction.toml` | 2.2.2 |
| `promotion_skill` | `promotion_skill` in `faction.toml`'s `[ranks]` | 2.2.2 |
| `weapon_traits` | `heavy_hits`, `suppressed` or `reveal_chance` on a weapon or kind in `faction.toml` | 2.2.2 |
| `weapon_kinds` | `[weapon_kinds]`, or `kind`, `replaces_pickup` or another behaviour key on a weapon in `faction.toml`; `QM.Weapons` | 2.2.2 |
| `faction_sides` | An `[allied]` or `[axis]` table in `faction.toml` (both sides in one file) | 2.2.2 |
| `ordnance_replaces` | `replaces` or `sides` on an `[[ordnance]]` entry in `faction.toml`, or in `QM.Ordnance.register` | 2.2.2 |
| `ordnance_effects` | An `[[ordnance]]` `explosion` that is one of the game's grenade effects (`smoke`, `molotov`, ...) | 2.2.2 |
| `ordnance_speed` | `speed` on an `[[ordnance]]` entry, except a drone's or an aircraft's | 2.2.2 |
| `weapon_prone` | `prone` on a weapon or kind in `faction.toml` | 2.3.0 |
| `weapon_melee` | `melee_damage`, `melee_skill` or `melee_defense` on a weapon or kind in `faction.toml` | 2.3.0 |
| `vehicle_damage` | `vehicle_damage` on a weapon or kind in `faction.toml` | 2.3.0 |
| `strings` | `[strings]` in `qm.toml` or `faction.toml`; `QM.Strings` | 2.3.0 |
| `buffs` | `[buffs]` in `qm.toml` or `faction.toml`, or `buff` on a weapon, kind, skill or class; `QM.Buffs` | 2.3.0 |
| `vehicles` | `stats`, `scale`, `deflect`, `deflect_behind` and `swap` on a faction's vehicle; `[vehicles]` in `qm.toml`; `QM.Vehicles` and the `vehicle_spawned` event | 2.3.0 |
| `ordnance_walls` | `wall_immune`, `wall_pass` and `wall_pass_range` on ordnance | 2.3.0 |
| `ordnance_scatter` | `scatter` on ordnance | 2.3.0 |
| `perks` | `[perks]` in `qm.toml` or `faction.toml`; `QM.Perks` and the `perk_gained` event | 2.3.0 |
| `abilities` | `[abilities]` in `qm.toml` or `faction.toml`; `QM.Abilities` | 2.3.0 |
| `conditions` | `[conditions]` in `qm.toml` or `faction.toml`; `QM.Conditions` and the `condition_start` event | 2.3.0 |
| `vehicle_variants` | `[[vehicle_variants]]` and a vehicle's `weight` in `faction.toml`; `QM.Vehicles.variant` | 2.3.0 |
| `item_pools` | An item pool (`loot`, `ammo_loot`, `supply`), or `weights` or `only` on any pool, in `faction.toml`; `[pools]` in `qm.toml`; `QM.Pools` | 2.3.0 |
| `faction_blocks` | [`[[faction]]` blocks](#both-sides-in-one-file) in `faction.toml`, one per side, or an `id` on an `[allied]` or `[axis]` table | 2.4.0 |
| `ordnance_vehicle_damage` | [`vehicle_damage`](#against-vehicles) on ordnance | 2.4.0 |
| `buff_numbers` | [QuarterMaster's buff numbers](#quartermasters-buff-numbers): `plates`, `morale_resist`, `bleed_resist`, `wall_pass_bonus`, `block_front`, `morale_damage`, `ammo_bonus` and `max_ammo_bonus` | 2.4.0 |
| `buff_auras` | [`held_by` and `aura`](#auras-unit-and-rank-buffs) on a buff | 2.4.0 |
| `combat_events` | The events [`soldier_killed`, `vehicle_destroyed`, `promoted`, `skill_level`, `battle_won` and `battle_lost`](#kills-promotions-and-battle-results) | 2.4.0 |
| `mod_save` | [`QM.Save`](#mod-data-in-the-save-qmsave) | 2.4.0 |
| `debrief_lines` | [`QM.Debrief`](#lines-after-a-battle-qmdebrief) | 2.4.0 |
| `ordnance_tables` | `[[ordnance]]` and `[[explosions]]` in `qm.toml` | 2.4.0 |
| `icon_files` | An `icon` from a file on a perk, ability or condition in `qm.toml` | 2.4.0 |
| `faction_unit_tags` | `[units.<unit>]` for `grunt` and the Axis units from `ss` on, and `keep_game`, in `faction.toml` | 2.4.0 |
| `condition_sprites` | `sprites` on a battle condition, in `qm.toml` or `faction.toml` | 2.4.0 |
| `campaign_where` | A [`where`](#where-in-the-campaign-where) block in any table of `qm.toml` or `faction.toml` | 2.4.0 |
| `campaign_maps` | [`[campaign]`](#campaign-maps-campaign) in `qm.toml` or `faction.toml`; `QM.Campaign` and the `map_built` event | 2.4.0 |
| `new_images` | `new = true` on a faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds) entry | 2.4.0 |
| `unit_own_size` | [`own_size`](#unit-art-unitsunit) on a faction's `[units.<unit>]` | 2.4.0 |
| `condition_call_ins` | A battle condition's [call-ins through the battle](#battle-conditions-conditions) (`every`, `first`, `times`, `by`) and the places `squad` and `line`, in `qm.toml` or `faction.toml` | 2.4.0 |
| `condition_keys` | A battle condition's [`bc_mods`, `darkness` and `blocks`](#game-numbers-darkness-and-blocks), in `qm.toml` or `faction.toml` | 2.4.0 |
| `ability_kinds` | A commander ability's [`reveal`, `heal`, `reinforce` and `uses`](#reveal-heal-reinforcements-and-uses), in `qm.toml` or `faction.toml` | 2.4.0 |
| `unit_art` | A unit's [variants and a class's look](#art-variants-and-class-looks) in `faction.toml`; `QM.Art` | 2.4.0 |
| `held_launchers` | [Launchers drawn over the soldier](#held-launchers-launchers): `[launchers]` and `hold` in `faction.toml`; `QM.Art.launcher` and `QM.Art.hold` | 2.4.0 |
| `vehicle_wrecks` | A vehicle's own [`wreck`](#a-vehicles-own-wreck) in `qm.toml`'s `[vehicles]`; `wreck` in `QM.Vehicles.set` | 2.4.0 |
| `placed_objects` | [`place`](#objects-on-the-map-map-and-place) on a battle condition or commander ability, in `qm.toml` or `faction.toml`; `[map]` in `qm.toml`; `QM.Map` | 2.4.0 |
| `map_variants` | [`variants`](#variants-other-looks-for-map-objects) on a `[sprites]` entry, in `qm.toml` or `faction.toml` | 2.4.0 |
| `objectives` | A battle condition's [`objective`](#objectives-what-the-squad-has-to-do) in `qm.toml` or `faction.toml`; an `objective` on a map type's piece or area; `QM.Objectives` and the `objective_met` and `objective_failed` events | 2.4.0 |
| `wave_tables` | [`[[waves]]`](#the-enemys-waves-waves) in `qm.toml` or an Axis `faction.toml`; `QM.Waves` | 2.4.0 |
| `guided_ordnance` | [`guided`](#guided-rounds-guided) on an `[[ordnance]]` entry, in `qm.toml`, `faction.toml` or Lua | 2.4.0 |
| `loiter_ordnance` | [Drones](#drones-loiter): `[[ordnance]]` of `kind = "loiter"`, in `qm.toml`, `faction.toml` or Lua, and the `ordnance_downed` event | 2.4.0 |
| `aircraft_ordnance` | [Aircraft that land](#aircraft-that-land-lands): `[[ordnance]]` of `kind = "lands"`, in `qm.toml`, `faction.toml` or Lua, `QM.Air`, and the `ordnance_delivered` event | 2.4.0 |
| `civilians` | [Civilians](#civilians-civilians): `[[civilians]]` in `qm.toml` or `faction.toml`, `QM.Civilians`, and the civilian events | 2.4.0 |
| `structures` | [Structures](#structures-structurestoml): `structures.toml`, `QM.Structures` and the `structures_changed` event | 2.4.0 |
| `sound_lines` | [Sound lines](#sound-lines-sound_lines): `[sound_lines]` in `qm.toml` or a faction, `sounds.toml`, `QM.Sounds` | 2.4.0 |
| `vehicle_overlays` | A vehicle's [`overlays`](#overlays-images-on-a-vehicle), in `qm.toml`'s `[vehicles]`, a faction's vehicle or variant, or `QM.Vehicles.set`; with them the `vehicle_fired` event | 2.4.0 |
| `vehicle_shots` | A vehicle's [`fires`](#fires-ordnance-from-a-vehicles-gun), in `qm.toml`'s `[vehicles]`, a faction's vehicle or variant, or `QM.Vehicles.set`; or the `vehicle_fired` [event](#game-events-qmevents) alone | 2.4.0 |
| `vehicle_turrets` | A vehicle's [`turrets`](#turrets-on-a-vehicle), in `qm.toml`'s `[vehicles]`, a faction's vehicle or variant, or `QM.Vehicles.set`; `QM.Vehicles.turrets` and `aim`, and the `turret_fired` event | 2.4.0 |
| `map_types` | [Map types](#map-types-map_types): `[map_types]` and `[map] types` in `qm.toml`, a faction's `[campaign]` builder naming one; `QM.Maps` and the `map_type_built` event | 2.4.0 |
| `ai_hook` | [The AI hook](#the-ai-hook-qmai): `QM.AI` | 2.4.0 |
| `resources` | [Resources](#resources-resources): `[resources]` in `qm.toml` and a faction, `cost` on skills, weapons and abilities, a buff's `drain`; `QM.Resources` | 2.4.0 |
| `soldier_events` | The [`soldier_spawned`](#game-events-qmevents) event | 2.5.0 |
| `config_text` | [`type = "text"` options](#locked-rows-and-text-options) | 2.5.0 |
| `ribbons` | [Ribbons](#ribbons-qmribbons): `QM.Ribbons` | 2.5.0 |
| `tp_cap` | [`QM.TP.cap`](#classics-tp-qmtp) | 2.6.0 |
| `campaign_length` | [`[campaign]` `length` and `days`](#the-wars-length-length-and-days), `QM.Campaign.setLength` | 2.6.0 |
| `crews` | [Crews who leave their vehicles](#crews-who-leave-their-vehicles-qmcrews): `[units.tank_crew]`, a `bailout` frame, `QM.Crews`, `crew_bailed_out` | 2.6.0 |
| `era_weapons` | [Weapons of another era](#weapons-of-another-era): `ranged`, `charge`, `reload_time`, `muzzle_smoke`, `volley_stagger`, an ability's `volley`, `[[explosions]]` `impact` and `solid_shot`, `soldier_fired` | 2.6.0 |
| `object_buffs` | [Buffs held by map objects](#buffs-held-by-map-objects): `held_by` `objects`, `trees` and `groups`, an aura's `scale`, `max` and `targets = "objects"`, and the numbers `cover`, `sight`, `blast_resist`, `burns` and `damage_per_second` | 2.6.0 |
| `map_groups` | [Groups](#groups-objects-trees-and-rocks-by-rules) in a map type: `[map_types.<key>.groups]` | 2.6.0 |
| `obstacles` | [Obstacles](#obstacles): `QM.Obstacles`, and `obstacle` on a map type's marks and areas | 3.0.0 |
| `zones` | [Zones](#zones-and-spawns): `QM.Zones` and the `zone_taken` event, and `zone` in a map type | 3.0.0 |
| `spawn_zones` | [Spawn zones](#zones-and-spawns): `[[spawn_zones]]`, `QM.Spawns` and the `zone_spawned` event, and `spawns` in a map type | 3.0.0 |
| `particles` | [Particles](#particles-qmparticles): `QM.Particles`, and `QM.Draw`'s particle layers | 3.0.0 |
| `decals` | [Decals](#decals-qmdecals): `QM.Decals`, and `QM.Draw`'s decal layers | 3.0.0 |
| `ai_orders` | [Plans and patrols](#plans-and-patrols): `QM.AI.plan`, `patrol`, `follow`, `noise` and `mood`; [sight cones and tracks](#sight-and-tracks), and a weapon's `noise`; a patrol in a spawn zone's or garrison's `orders`, `side = "allied"` there, and a zone's `retake` | 3.1.0 |
| `damage_hook` | [Wounds](#wounds-qmdamage): `QM.Damage` | 3.1.0 |
| `tall_maps` | A map type's [`height`](#taller-maps) as ground to fight on | 3.1.0 |
| `camera` | [`QM.Camera`](#camera-and-taller-maps): zoom, positions, and an interface that keeps its place | 3.1.0 |
| `language` | [`QM.Language`](#other-languages-languages): the language the player picked | 3.1.0 |
| `fire` | [Fire](#fire-qmfire): `QM.Fire`, and the map object `fire` | 3.1.0 |
| `vehicle_guns` | A vehicle's [`fixed_gun`](#a-gun-fixed-in-the-hull-fixed_gun), a turret gun's [`crew` and `flame`](#turrets-on-a-vehicle), and `gibs` on [`dismounts`](#soldiers-who-ride-in-it-dismounts) | 3.1.0 |
| `weapon_poses` | A weapon's [`pose`](#how-a-soldier-holds-it-pose) | 3.1.0 |
| `standard_issue` | A faction's [`[standard_issue]`](#standard-issue-standard_issue) | 3.1.0 |
| `steady_morale` | A buff's [`morale_per_second`](#quartermasters-buff-numbers) | 3.1.0 |
| `ui` | [The game's menu pages](#the-games-menu-pages-qmui): `QM.UI` | 3.2.0 |
| `draw_layers` | [`QM.Draw`](#drawing-the-games-layers-qmdraw)'s soldiers, animals, vehicles and planes, `QM.Draw.run` and `QM.Draw.at` | 4.0.0 |
| `hud` | [Battle screen](#battle-screen): `[hud]` in `qm.toml`, and `QM.Hud` | 4.0.0 |
| `bodies` | [A soldier's size](#a-soldiers-size-bodies-and-qmbodies): `[bodies]` in `qm.toml` and a faction; `QM.Bodies` | 4.0.0 |
| `game_explosions` | [`replaces`](#ordnance-ordnance-and-explosions) on an `[[explosions]]` entry; a game explosion without a short name (`tigerExplosion`) in `based_on`, `explosion` or `vehicle_burst` | 4.0.0 |
| `variant_tables` | [`[[vehicle_variants]]`](#variants-from-any-mod-vehicle_variants) and a vehicle's `weight` in `qm.toml` | 4.0.0 |
| `soldiers` | [A soldier's numbers](#a-soldiers-numbers-soldiers-and-qmsoldiers): `[soldiers]` in `qm.toml` and a faction; `QM.Soldiers` | 4.0.0 |
| `weapon_looks` | A weapon's [`beam`](#what-a-shot-looks-like-beam-tracer-casing), and a tracer or casing of your own; a vehicle's `machine_gun` and `main_gun` | 4.0.0 |
| `weapon_tables` | [`[[weapons]]` and `[weapon_kinds]`](#weapons-in-qmtoml-weapons) in `qm.toml`; `QM.Weapons.define` | 4.0.0 |
| `obstruction` | A weapon's `obstruction` | 4.0.0 |
| `formations` | [`[formations]`](#formations-formations-and-qmformations) and `QM.Formations`; a group's `formation` | 4.0.0 |
| `hold_fire` | [`QM.AI.fire`](#holding-fire) and `QM.AI.shoot`; `fire` in a plan or a group's `orders` | 4.0.0 |
| `class_own_size` | `own_size` on a faction's [class look](#art-variants-and-class-looks) | 4.0.0 |
| `vehicle_hits` | [Hits on vehicles](#hits-on-vehicles-qmdamageon_vehicle): `QM.Damage.on_vehicle`; a vehicle's [`damage_from`](#vehicle-numbers-vehicles) | 4.0.0 |
| `mod_files` | [Files of a mod](#files-of-a-mod-qmfiles): `QM.Files` | 4.0.0 |
| `game_modes` | [Making a game mode](#making-a-game-mode): `[[game_modes]]`, and `QM.Mode` beyond `name()` | 4.0.0 |
| `scenes` | [Scenes](#scenes): `[scenes]` in `qm.toml`; `QM.Scenes` | 4.0.0 |
| `shared_save` | [`QM.Save.shared`](#one-store-for-a-whole-slot-qmsaveshared) | 4.0.0 |
| `sound_limits` | `most` on a [sound line](#sound-lines-sound_lines), `sound_most` on a [weapon](#weapons-weapons), `QM.Sounds.limit` | 4.0.0 |
| `change_conditions` | [`QM.Conditions.set`](#other-conditions-while-a-battle-runs-qmconditionsset) and the `condition_end` event | 4.0.0 |
| `on_sight` | [`QM.AI.on_sight`](#who-sees-whom-qmaion_sight) | 4.0.0 |

---

# Replacing art and sound (`assets/`)

The simplest mod is an `assets/` folder and nothing else: each file replaces the game's file of the same name.

**Modes.** Every [game mode](#game-modes). In Mazocore, the ground keeps the game's image.

```
ExampleSounds/
  assets/
    sounds/
      garand1.wav
      garand2.wav
    sprites/
      allied_idle.png
```

The game's files are packed inside `mnb.exe`. To get them, start the game in [debug mode](#debug-mode) and press Ctrl+Shift+Alt+D, which extracts them all to `Mods/qm/game-dump-full/`. With the launcher, the game folder has `Mods/qm/` only while the game runs; afterwards it is in the profile's folder in the data folder.

## What it can replace

Nearly any sound, image, font or text the game loads from a file, at startup or later:

- **Sound effects** (about 1,300 in `sounds/`), such as `garand1`, `boltOpen1`, `airBurst1`, `pantherIdle`, `bodyFalls1`, `rainSound` and `mapClick`.
- **Voice lines** (about 2,000 in `sounds/vo/allied`, `vo/axis` and `vo/frenchies`): everything soldiers say.
- **Music** (`music/`): the menu, landing, victory and defeat tracks (`MudAndBloodFull`, `beachTrack`, `victorySong`, `squadLost`).
- **Images** (about 3,000 in `sprites/`, plus `ui/`, `cheevos/` and `splash/`), from soldiers to achievements and splash screens.
- **The window's icon**: `assets/ui/mnb.png`, or `icone = "icons/window.png"` under a faction's `[sprites]` (3.1.0).
- **Fonts and text**: the game's font and the strings in its `localisation.lua`.
- **Files of your own**, as new assets for your patches and factions.

What an asset can't do:

- It can't replace what the game has already read when mods' files load:
  - The main menu's map and mode photos: `ui/menuMap.png`, `ui/menuCampaign.jpg`, `ui/menuClassic.jpg`, `ui/menuTrench.jpg`, and `ui/squadLostPic.png` as the Mazocore photo.
  - The main menu's button sounds: `menuHover`, `menuSelect` and `menuBack`.
  - The German pioneers' body frames and packs, which the game makes from `axis_*.png` and `pionier_*.png` as it starts.
- It can't change when, how often or how loud a sound plays, or where an image is drawn. `[sprites]` rules move and resize images, and a [patch](#changing-game-code-qmtoml) or Lua changes behavior.
- Shapes, text the game writes with the font, and shader effects such as film grain and fog have no file to replace. For text, use [`[strings]`](#text-written-into-the-code-strings).
- An asset applies whenever the mod is on, for both sides. For one faction only, use its [`[voices]`](#voices-voices), [`[sounds]`](#other-images-and-sounds-sprites-sounds) and `[sprites]`.
- One file can't stand for several names: copy it under each name.
- To silence a sound, replace it with a silent file.

Game files: `main.lua` (`love.load`), `includes/localisation.lua`.

## Folders

| Put the file in | It is loaded as | File types |
|---|---|---|
| `assets/sounds/` | A sound effect | `.wav`, `.ogg`, `.mp3` |
| `assets/sounds/vo/` or `assets/vo/` | A voice line (streamed) | `.wav`, `.ogg`, `.mp3` |
| `assets/music/` | Music (streamed, so long files are fine) | `.wav`, `.ogg`, `.mp3` |
| `assets/sprites/` | An image | `.png`, `.jpg`, `.jpeg`, `.bmp` |
| `assets/ui/`, `assets/cheevos/`, `assets/splash/` | An image from that game folder | same |
| `assets/fonts/` | A font | `.ttf`, `.otf` |
| `assets/text/` | A game text string | `.txt` |

The game's font is `impact.ttf`, used for nearly all of its text. Small print in the menus and the letters home use LÖVE's own font, which has no file. The game also ships `korean.ttf` and doesn't use it.

Other folder names work too: `sfx` and `audio` as `sounds`, `voice` and `voices` as `vo`, `bgm` as `music`, `gfx` and `images` as `sprites`, `descriptions` as `text`. A file directly in `assets/`, or in a folder with any other name, is sorted by type; an image there counts as one in `sprites/`. Further subfolders inside these folders are only for keeping your files in order.

`ui`, `cheevos` and `splash` are the game's own folders. `ui` shares some file names with `sprites`.

Templates: [`replace-sounds`](#starting-from-a-template) (music), [`replace-text`](#starting-from-a-template) (fonts).

## How a file finds what it replaces

QuarterMaster tries, in order:

1. A game file with the same folder and name (`assets/sounds/garand1.wav` replaces `sounds/garand1.wav`), even when the game keeps it under a variable of another name.
2. For audio, a game variable named after the file plus `Sound` or `Music`.
3. A game file with the same name in any folder. This doesn't work for images between `sprites`, `ui` and `cheevos`: `assets/sprites/cond1.png` does not replace the game's `ui/cond1.png`, and the log says which folder it belongs in.
4. A game variable with exactly the file's name, unless the game loads that variable from a file of another name. The game loads `supplyCrate` from `sprites/lootCrate.png` and `m5_debris1` from `sprites/m5_debris_1.png`, so `assets/sprites/m5_debris1.png` replaces nothing; the log names the file to use instead.

Letter case and file type don't matter: `garand1.ogg` replaces `garand1.wav`. If your mod has two files with the same folder and name but different types, only one is loaded. A replacement sound keeps the original's volume, looping and streaming.

A file that matches nothing is a **new** asset under its own name: `top_example.png` becomes the game variable `top_example`. A new font is made at size 16.

Template: [`replace-sounds`](#starting-from-a-template).

## Numbered sound pools

Many sounds come in numbered sets the game picks from at random (`garand1.wav` to `garand4.wav`, `contact1.wav` to `contact35.wav`), for sound effects, voice lines and music alike:

- Replace any of them by number; the rest keep the game's recording. To have only yours play, use a [sound line](#sound-lines-sound_lines). For a folder of voice lines, a faction can use [`[voices]`](#voices-voices).
- Add numbers beyond the game's (`garand5.wav`, `contact36.wav`) and the game picks from the larger set. Leave no gap: the set ends at the first missing number. Name an added file after the game's variable, which for some sets is spelled differently from the file: the game loads `halfWay1.wav` as `halfway1`, so a 14th is `halfway14.wav`.
- Add numbered versions of a single sound (`mg42Sound1.wav`, `mg42Sound2.wav`) and each play picks one of them. The game's own no longer plays. You need at least two, numbered from 1.

Game files: `main.lua` (`love.load`), `includes/ai.lua`, `includes/urb_engine.lua` (`randNbr`).

Template: [`replace-sounds`](#starting-from-a-template).

## Sound lines: `[sound_lines]`

A sound line is one or more of your files, played in place of game sounds: a single sound (`rainSound`), a whole set (`contact`, all of `contact1` to `contact35`) or one number of a set (`contact7`). Two recordings can stand in for 35, or 50 for 4.

```toml
[sound_lines.spotted]
files = ["vo/spotted_a.wav", { file = "vo/spotted_b.wav", weight = 3 }]
replaces = ["contact"]
most = 3

[sound_lines.medic]
files = ["vo/medic.wav"]
replaces = ["manDown", "bleeding"]

[sound_lines.quiet]
files = []
replaces = ["crateJoke"]
```

| Key | Meaning |
|---|---|
| `files` | Your files (`.wav`, `.ogg` or `.mp3`, anywhere in the mod); each play picks one. `weight = 3` makes a file three times as likely as one without (1). An empty list silences the sounds it replaces. |
| `replaces` | The game's sounds by the names its code uses, usually the file name without its number (`contact1.wav` to `contact35.wav` are `contact`), as in the [game dump](#replacing-art-and-sound-assets). One line can replace several. |
| `most` | How many of the line may play at once, whichever sounds it replaces. A nearer one takes the place of the one farthest off, and one that isn't nearer than any of them isn't played. No limit unless set. Needs `sound_limits` in `qm_features`. |

- A line plays where and as often as each sound it replaces, at its volume, looping and streaming. A line for a set takes the volume and streaming of the set's first number.
- When a line replaces a single sound the game loops, such as `rainSound` or the battlefield's `bgSound`, only the line's first file plays, so that the game can stop it.
- For any other sound the game stops, such as the menu music (`mnbMusic`), give the line one file. With several, the game may try to stop the wrong one.
- Lines go in `qm.toml`, in a `sounds.toml` in the mod's folder (with or without a `qm.toml`), or in a `faction.toml`, where they apply while the faction is active.
- In a faction file for both sides, a line's Allied voices are left out while only its German side is picked, and the other way round.
- A line with a missing file is left out whole, so a mistake never silences a sound.

When several lines replace the same sound:

- Between two mods, the one loaded later wins, and a warning names both.
- Within one file, the line later in name order wins.
- A set and one of its numbers follow the same order, without a warning: a line for `contact7` has to come after the one for `contact`.
- A faction's lines come after every mod's.
- Any line wins over a file in `assets/`.

A `sounds.toml` holds only `[sound_lines]` tables; its first line can name its schema for your editor ([Editor schemas](#editor-schemas)):

```toml
#:schema https://gamiseus.github.io/schemas/sounds.schema.json
[sound_lines.spotted]
files = ["vo/spotted_a.wav", { file = "vo/spotted_b.wav", weight = 3 }]
replaces = ["contact"]
```

`qm lint` checks the files and names, and suggests the nearest game names for an unknown one. Needs `sound_lines` in `qm_features`.

Template: [`sound-lines`](#starting-from-a-template).

### `QM.Sounds`

`QM.Sounds` (in every modded game) makes sound lines from Lua, points more game sounds at them, and plays lines and game sounds. Lines given before the game loads its sounds apply once it has; later ones apply at once.

`replace` works only when its line already exists; otherwise it logs a warning and does nothing. The lines of a `.toml` file are made near the end of `love.load`, so call `replace` after that, such as in a patch after `tensionLoop:setLooping(true)` in `main.lua`.

```lua
-- example_mod's qm.toml has [sound_lines.spotted]: its line is "example_mod:spotted".
QM.Sounds.replace("pinned", "example_mod:spotted")   -- pinned plays the same recordings
QM.Sounds.play("example_mod:spotted", 0.8)          -- now, at 80% volume
QM.Sounds.play("rainSound")                         -- a game sound, by its name
```

| Function | Does |
|---|---|
| `line(id, { files, replaces, except, most })` | Makes a sound line, as `[sound_lines]` does. `files` is a list of `{ path = "...", weight = 1 }` with full paths. |
| `replace(name, id)` | The game's sound `name` also plays line `id`: `<mod id>:<key>` for a line from `qm.toml` or `sounds.toml`, `<faction id>:<key>` for a faction's. |
| `play(what, volume)` | Plays a line (one file, by weight) or a game sound by name (one number of a set). Returns the playing sound, or `nil` when the line's `most` left it out. |
| `limit(sources, most)` | The same limit for sounds you loaded yourself: a list of LÖVE sources, counted together with every clone of them. |
| `find(name)` | The game's sound as `{ set, count, slot }` (`slot` is its game file, as the launcher's asset list names it), or `nil`. |
| `catalogue()` | Every loaded game sound, sets grouped, in name order: `find`'s result plus `name`. |
| `lines` | The lines given, by id. |

More on `line`:

- A plain string in `files` is ignored, and a line left with no files is silent.
- For the full path in a Lua file, use `QM.Files.path("example_mod", "vo/a.wav")` (feature `mod_files`). In the text of `qm.toml`, and only there, `{{qm_hack:patch_dir}}` is your mod's folder ([Variables](#variables-vars)).
- `except` lists numbers of a set left to the game (`{ "contact3" }`).
- Giving the same id again replaces the line. A sound that only the old line replaced keeps the old files.

Without `volume`, `play` plays a line at full volume and a game sound at its own. It plays a copy, so a sound can overlap itself.

How near a sound is, `most` tells by its volume: the game plays what is far away more quietly. In `play`, that is the `volume` you give.

Needs `sound_lines` in `qm_features`, and `sound_limits` for `most` and `limit`.

## Text files

A `.txt` file in `assets/text/` sets the game text variable of the same name, one of those in `includes/localisation.lua`: `assets/text/weaponText_m1.txt` replaces the M1's description on the squad screen. Save it as UTF-8. Letter case in the file name doesn't matter, and line breaks at the end of the text are dropped. A name the game doesn't have makes a new variable.

Game files: `includes/localisation.lua`.

Template: [`replace-text`](#starting-from-a-template).

## Text written into the code: `[strings]`

Much of the game's text is written into its code: the Campaign's sector names ("OMAHA BEACH", "ST-LO"), the "D-DAY +" day count, floating texts over soldiers. `[strings]` in `qm.toml` replaces it as it is drawn:

```toml
[strings]
"OMAHA BEACH" = "EXAMPLE BEACH"         # wherever it appears in a text
"D-DAY +" = "DAY "
"BERLIN" = { to = "EXAMPLE TOWN", whole = true }   # only a text that is exactly "BERLIN"
```

QuarterMaster replaces text in `love.graphics.print` and `printf`, and in a font's width and wrap, so centered and wrapped text still fits. Only the shown text changes, never a name the code compares.

- Keys are plain text and case-sensitive.
- Longer keys are replaced first. A shorter key also applies to what a longer one put in.
- When two mods replace the same key, the one loaded later wins. A faction's keys come after every mod's.
- `qm lint` warns about a key of one or two characters that would be replaced inside every text. Use `whole` for it.
- The `CBT`, `MRL`, `EXP` and `HP` labels on a soldier's mouse-over card are drawn another way and can't be replaced.

A faction has the same `[strings]` table, applied while it is active. From Lua:

- `QM.Strings.set(from, to, { whole = true })` and `QM.Strings.remove(from)` add and remove a replacement.
- `QM.Strings.apply(text)` returns a text with the replacements made.
- `QM.Strings.setYears(year, late_year)` moves a fallen soldier's years and the memorial's to another war. `year` stands for 1944 and `late_year` (default `year`) for 1945; the soldier's age stays the same. It changes only a text ending in a birth year and 1944 or 1945. `QM.Strings.setYears(nil)` restores the game's years.

Needs `strings` in `qm_features`.

Game files: `includes/urb_engine.lua` (`sectorTell2`), `includes/drawFiles.lua`.

Template: [`replace-text`](#starting-from-a-template).

## Other languages: `languages/`

Players pick a language in the launcher, and the game is shown in it. Your mod's own texts are translated when the mod brings a translation file: `languages/<code>.json`, named after the language (`de`, `pt-BR`, `zh-Hans`), with each English text and its translation:

```json
{
 "EXAMPLE BEACH": "BEISPIELSTRAND",
 "EXAMPLE TOWN": "BEISPIELSTADT",
 "{1#} crates found": "{1} Kisten gefunden",
 "{1} joins {2}": "{1} schließt sich {2} an"
}
```

- Write your mod in English and draw its text as usual. A translation needs no code and no feature name.
- A text is matched whole where it is drawn: an entry for `mine` never touches `a bounding mine`.
- A text of several lines or sentences can also be put together from an entry for each. A text drawn all in capitals uses the entry in normal letters.
- `{1}`, `{2}` stand for what your code puts into the text, `{1#}` for a number. Number them from 1 in the order of the English, with text between them. The translation uses the same ones, in any order. What they stand for is translated too when it has an entry.
- The launcher offers the languages it has a pack for, and the player can add a pack from a file. Your translation is read only when the player uses that language.
- What has no translation shows in English. The game's own texts can't be changed here: use [`[strings]`](#text-written-into-the-code-strings) or [text files](#text-files), whose new text is then translated like any other.
- A mod with a translation is still a mod: Steam achievements are off while it is loaded.

`qm lint` names every entry that can't be used. A translator can also put your mod's texts into a language pack; yours count first. How to translate the game and the launcher: [TRANSLATING.md](https://github.com/Gamiseus/QuarterMaster/blob/main/TRANSLATING.md).

From Lua:

- `QM.Language.code`: the language in use, `"en"` when it is English.
- `QM.Language.translate(text)`: what is shown for a text. The drawing functions do this themselves; you need it only to work with the text shown, such as its length.

Needs `language` in `qm_features` when your Lua uses `QM.Language`.

Template: [`replace-text`](#starting-from-a-template).

## Image resolution and size

The game draws an image at its pixel size on the 1280x720 screen. QuarterMaster separates a file's pixels from its shown size, so your file can have any resolution. A new image is shown at its pixel size; for a size of your own, add a `[sprites]` line.

### A replacement takes the original's size

A replacement, in `assets/` or a faction, is shown at the size of the image it replaces: a 400x400 `top_m1.png` in place of the game's 100x100 one looks sharper in the same space. A file of another shape (more than a pixel off) is stretched to the original's box, and the log says so; give it a size rule, or [line it up](#lining-an-image-up) with `draw_size`.

**Icons.** The `icon` file of a perk, ability, battle condition, class or class skill (a skill's own or an ordnance's) shows at the size of the game's icon in that place. For a new perk, ability or condition, that is the size of the first game icon of its kind. Class skill icons always use the 46 by 46 class icon box, where the game centers every skill button's picture.

An icon of another shape is drawn whole and centered in that box: a square icon in place of a 52 by 46 ability icon shows at 46 by 46.

**The battle's ground.** The image under the map is loaded when a battle starts, from one of seven files: `bg` (the open field), `mudBg`, `bgSnow`, `bgCologne`, `bgMagdeburg`, `bgBrest` or `bgBrestActual`. A replacement under that name (`assets/sprites/bgBrest.png`, or `bgBrest` in a faction's `[sprites]`) is used at the game file's size: a 2564x1440 `bg.png` shows at 1282x720. Mazocore reads its ground another way and always shows the game's.

Game files: `main.lua` (`love.load`), `includes/bcChecks.lua` (`menu_goButton`).

### New images and sizes of your own: `[sprites]`

To give a new image a size, or to overrule a replacement's, add a `[sprites]` table to `qm.toml` with one entry per image, by its global name (for a file in `assets/`, the file name without extension):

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
| `scale` | A fraction of the file's own pixel size: `0.5` for art at twice the game's resolution. |
| `like` | Shown at the size of another image, by its global name. |
| `size` | `[width, height]` in the game's pixels. |
| `new` | `true` for an image the game does not have. Only the check (`qm lint`) reads it. |

Use at most one of `scale`, `like` and `size` per entry, plus any of the keys that [line an image up](#lining-an-image-up). An entry with two of them, or with nothing in it, is ignored with a warning. `variants` gives the map objects drawn with the image [other looks](#variants-other-looks-for-map-objects).

**Names are checked.** `qm lint` warns about an entry named after no game image and suggests the nearest names (`jeep` gets jeepBody, jeepTurret and others); `new = true` entries are not checked. The rules apply once the game has loaded, so they see every mod's images. A later mod's rule for the same image wins; a rule for a name with no image is logged. A faction uses its own [`[sprites]`](#other-images-and-sounds-sprites-sounds) table.

**Ordnance images.** An [`[[ordnance]]`](#ordnance-ordnance-and-explosions) entry's images are named `qmf_` plus its full id (`<mod or faction id>:<id>`), with every character other than a letter, digit or `_` turned into `_`: `qmf_example_mod_grenade` for `grenade` in `example_mod`. Add `_plane` for an air strike's or drop's plane and `_wreck` for an aircraft's wreck. Size them with `new = true` entries, such as `qmf_example_mod_grenade = { new = true, scale = 0.5 }`. A skill's icon needs no entry.

**In code**, `image:getWidth()`, `getHeight()` and `getDimensions()` return the shown size, and `love.graphics.draw(image, x, y, r, sx, sy, ox, oy)` scales the image to it (`ox, oy` in shown pixels), so code written for the original size keeps working. A draw with a Quad or a Transform is neither scaled nor lined up. A Quad addresses the file's real pixels. From Lua, use [`QM.Sprites`](#qmsprites).

Needs `sprite_sizes` in `qm_features` ([Feature gates](#feature-gates-min_qm-and-qm_features)).

Template: [`replace-images`](#starting-from-a-template).

### Pictures in menus: `menu_<name>`

Some menus reuse class skill and ability icons. In Classic, the Vehicles button and the Stuart use the officer's third skill icon, the jeep uses the commando's, and the partisan uses the French resistance ability's (`playerSkillIcon27`). Trench mode's card pools and the vehicles' mouse-over cards reuse icons too. A new class skill icon doesn't reach these menus.

To show another picture there, or one for an ability whose new icon would not fit, add an image named `menu_<name>`: `assets/menu_officer_skill_3.png`, or in a faction's `[sprites]`, `menu_officer_skill_3 = { file = "icons/tank.png", size = [46, 46], new = true }`. Only those menus show it, and only while a faction is active or a mod uses class skills or ordnance.

Game files: `includes/mnb2.lua`, `includes/urb_engine.lua`.

## Lining an image up

A replacement is drawn in the original's box from the same corner, so a drawing placed differently in its file shows out of place. Four keys move, size, turn and mirror it inside the box:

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
| `draw_size` | `[width, height]` to draw at; without it, the picture fills the box. |
| `rotate` | Degrees clockwise, about the picture's middle. |
| `flip` | `"x"` mirrors it left to right, `"y"` top to bottom, `"xy"` both, about its middle. |

The box doesn't change: `getWidth()` and `getHeight()` still give the size the game or your rule sets. The game places, centers, turns and mirrors the image as before, and your changes go with it. A later mod's rule for the same image wins whole.

QM Engine's [Sprites](#sprites-lining-up-images) view shows your image over the game's, lets you drag it into place and writes these lines. Factions use their own `[sprites]` table; Lua uses `QM.Sprites.setTransform`. Needs `sprite_transforms` in `qm_features`.

Template: [`replace-images`](#starting-from-a-template).

## When two mods replace the same file

The mod that loads later wins: one that `requires` or loads after the other, else the one with the higher `load_priority`. A faction's files load after every mod's `assets/`, and [sound lines](#sound-lines-sound_lines) after both. The launcher's mod page lists which files an asset mod replaces and which are new.

Under **Assets** on the launcher's Patches page, players see every sound, image and font a mod or faction replaces, grouped by folder or numbered set. They pick a mod, the faction or the game's own file for a group, or for one file that two of them replace. The others' files are not loaded; a file the picked mod lacks stays with whoever had it. The choice is stored in the profile as a fix and can be undone.

The view marks a mod that replaces only part of a numbered set (29 of the game's 30 lines), and an image whose size differs from the game's, since most images are drawn at fixed places. A font file changes every size of that font, since the game makes all sizes from one file. Numbers above the game's count are additions; nothing is renumbered.

The launcher's checks warn before the game starts when two mods set something that can have only one value:

- An image's `[sprites]` rule (size or place), counting a faction's.
- A weapon tag that both active factions define in `faction.toml`. The game keeps the Axis faction's weapon.

When the same image's `[sprites]` rule, or the same weapon tag or kind through [`QM.Weapons`](#weapon-behaviour-qmweapons), is set twice while the game runs, the one set last is used and the Health card's last run names the two mods.

## Other ways to replace assets

| Way | Use it when |
|---|---|
| `assets/` folder | The swap applies whenever the mod is on. The usual choice. |
| `[sprites]`, `[sounds]`, `[voices]` in `faction.toml` | The swap belongs to a faction and applies only while it is active. See [Faction mods](#faction-mods-factiontoml). |
| A patch that sets the game variable | You need logic: a random pick, a setting, a seasonal swap. See [Changing game code](#changing-game-code-qmtoml). |

---

# Game data (`qm.toml`)

Most pages up to [Faction mods](#faction-mods-factiontoml) are `qm.toml` tables that need no code. Some change what the game has (buffs, perks, commander abilities, the [loot and weapon pools](#loot-and-weapon-pools), vehicles, battle conditions, the Campaign's maps, the enemy's waves); others add to it ([ordnance](#ordnance), [fire support](#fire-support), [map objects](#map-objects), [map types](#map-types), [civilians](#civilians), [resources](#resources)). An [objective](#objectives) is a key of a battle condition.

The tables sit beside the [patches](#changing-game-code-qmtoml) and `[manifest]`, and each needs its feature name (given on its page) in `qm_features`. File paths in a table are relative to the mod folder: `icons/party.png`, never `./icons/party.png`, a drive letter or `..`. A path in any other form is skipped with the missing-file warning.

A faction's `faction.toml` takes most of the same tables, applied while the faction is active ([Game data in a faction](#game-data-in-a-faction) lists the differences). Most pages end with the `QM` module for the same data in Lua ([Adding your own Lua files](#adding-your-own-lua-files) says how a mod's Lua loads). [Game modes](#game-modes) lists which tables hold in which mode.

## Where in the Campaign: `where`

A `where` block limits an entry to some game modes, or to part of the Campaign by step or sector. The step (`player.gainz`) is 1 on the beach and rises by one per battle won, two if won at the first try. Each step belongs to a sector (table below).

These take a `where` block:

- [battle conditions](#battle-conditions-conditions), [Campaign maps](#campaign-maps-campaign) and the [enemy's waves](#the-enemys-waves-waves)
- [civilians](#civilians) and [spawn zones](#spawn-zones-spawn_zones)
- [map objects](#map-objects) put down by `[map] place`, and variants of map objects
- a faction's [art variants](#art-variants-and-class-looks)
- a map type's [areas](#areas-on-a-map-type) and [groups](#groups-objects-trees-and-rocks-by-rules), with the groups' members and looks

```toml
[conditions.sniper_alley]
title = "SNIPER ALLEY"
text = "Every street is a firing lane for their snipers."
where = { sectors = { operation_luttich = "always", brest_fortress = 3 } }   # every battle of sector 6, weight 3 in sector 8

[conditions.night_assault]
title = "NIGHT ASSAULT"
text = "The assault goes in after dark."
like = "night_op"
where = { steps = [5, 120], not_in = ["vire"] }   # from the Hedgerows to Aachen, but not at Vire
```

| Key | Meaning |
|---|---|
| `modes` | The [game modes](#telling-the-modes-apart) it holds in, by the names `QM.Mode.name()` gives: `["classic", "trench"]`. `"event"` stands for every special event, `"<mod id>:<id>"` is a [mod's own](#making-a-game-mode). Without it, every mode. |
| `not_modes` | Game modes it never holds in. |
| `steps` | `[from, to]`, both included. |
| `sectors` | By number or name (table below): a list, `[3, "st_lo"]`, or a table of sector to `"always"` or a weight there (0: never there). Without it, every sector. |
| `not_in` | Sectors it never holds in. None of them can be in `sectors` too. |

Every key a block gives must hold.

**Weights.** A sector's weight and `"always"` count where one entry is picked among several: battle conditions, Campaign maps, and variants of map objects and art. In the other tables a sector in `sectors` is only listed, whatever its weight. A weight of 0 means never there, in every table.

**Outside the Campaign.** `modes` and `not_modes` count in every mode. `steps`, `sectors` and `not_in` are the Campaign's. In any other mode, Mazocore included, a block that gives one of them:

- doesn't hold for civilians, map objects put down by `[map] place`, map type groups and areas, spawn zones, and wave entries without `wave`
- goes by its modes alone for art and map object variants, and for wave entries with `wave`

Needs `campaign_where` in `qm_features`. `modes` and `not_modes` need QuarterMaster 2.6.0 (`min_qm`). `"mazocore"` and the Magdeburg Corridor need 3.0.0.

```toml
# Classic and Rush only, never in the Campaign or Trench mode.
[[civilians]]
count = [2, 4]
looks = [{ id = "farmer", folder = "civilians/farmer" }]
where = { modes = ["classic", "rush"] }
```

- Days (`player.dayz`) go up by one per battle, won or lost. Retreating from a Link Up battle adds one to four more. After each battle the step is held to at most eleven ahead of the day.
- The war is won at step 333 and lost at day 333. Reaching step 333 ends the war, so no battle is fought in `berlin`.
- A mod can change the winning step and the losing day ([the war's length](#the-wars-length-length-and-days)). `steps` are then that war's own, and `sectors` the sectors its steps stand for.
- The sector, and the briefing's name for it, follow the step even when the Campaign's maps are shuffled.
- A battle's conditions are drawn when the battle before it is won, with the step already moved on but not yet held back to the days. They stay after a lost battle, unless the squad retreated after using Flanking. The Tactical advantage ability draws them again from the briefing.
- When more than three conditions are `"always"` in one sector, only the first three are drawn: game conditions a mod changed come first, then new ones in mod load order. `qm lint` warns when more than three are in one file.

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
| 17 | `heart_of_germany` | 268 to 299 | Heart of Germany |
| 18 | `magdeburg_corridor` | 300 to 319 | Magdeburg Corridor |
| 19 | `elbe_river` | 320 to 332 | Elbe River |
| 20 | `berlin` | 333 on | Berlin |

The briefing and the top bar print these names in capitals and word some of them differently, such as OP LUTTICH, or BREST for the Brest Fortress.

Game files: `includes/urb_engine.lua` (`postMissionAdmin`, `sectorTell2`, `zoneNbrTell`), `includes/mnb2.lua` (`sectorTell`), `includes/bcChecks.lua` (`setNewBc`). `sectorTell` differs from the table: it gives Heart of Germany up to step 329, through the Magdeburg Corridor and the first Elbe River steps.

Lua:

- `QM.Where.check(where)` says whether a block holds now: `nil` (it doesn't), `true`, `"always"` or the weight there. With a step as second argument, as in `QM.Where.check(where, 90)`, it answers for that Campaign step.
- `QM.Where.sector()` gives the sector's number and name now, or at a step given to it.
- `QM.Where.campaign()` says whether the game is in the Campaign. It is `false` in Mazocore.

Template: [`ordnance-tables`](#starting-from-a-template).

---

# Game modes

The game's modes, how a mod tells them apart, and what works in which. To add one: [Making a game mode](#making-a-game-mode).

## The modes

The main menu has the Campaign, Classic, Mazocore and Trench mode. Trench mode has a button in Classic's menu too. The Airborne challenge starts from the Career page, and the other modes from Classic's menu.

Mazocore shares the Campaign's `player.gameType` (0) and is told apart by `player.mazocore`. All the other modes are Classic (`player.gameType` 1), told apart by `player.mnb2SubGame`.

| Mode | `player.gameType` | `player.mnb2SubGame` | What differs | Unlocks at (`player.mnb2Rank`) |
|---|---|---|---|---|
| The Campaign | `0` | not used | | |
| Mazocore | `0` | not used | One squad on one long map (`player.mazocore` is a table). | always |
| Classic | `1` | `0` | The standard start: four soldiers. | always |
| Rush | `1` | `9` | Four soldiers; the wave timer runs three times as fast (`player.mnb2Hardcore` is `1`). | 2 |
| Trench mode | `1` | `8` | No waves: five trenches, ability cards, a German commander with his own TP, its own end screen. | always |
| Hasty | `1` | `2` | Four soldiers with random roles. | 4 |
| Close protection | `1` | `3` | 20 TP and no soldiers. | 5 |
| Special operation | `1` | `4` | Six commandos and TP at -10. | 6 |
| Proper planning | `1` | `5` | Four soldiers and the TP left from the last Classic game. | 7 |
| Last stand | `1` | `6` | 50 TP plus 10 per rank above Division Commander (rank 8). `giveTp` adds nothing, so waves and loot give no more. | 8 |
| Airborne challenge | `1` | `7` | Paratroopers only, para drops as reinforcements, no vehicles or upgrades to buy. | credits |
| Special event | `1` | `99` | Four soldiers on the event's own map. | the date |

The Airborne challenge costs a credit per try while the player has no wings. Each Classic promotion gives one credit.

The special event follows the date:

- Halloween: 5 October to 5 November
- Remembrance Day: 11 to 13 November
- Christmas: 12 December to 12 January
- Brest, Heart of Germany, Aachen and Cologne: one quarter of the remaining days each, in that order from January

The game has maps for two more events, `"Outskirt"` (Hill 103) and `"chaos"` (a random Campaign map). No date picks them, so they come only when a mod sets `specialEvent`.

Game files: `main.lua` (`specialEventForDate`), `includes/urb_engine.lua` (`mnb2SubDeploy1Button`, `paraChallengeButton`), `includes/mnb2.lua` (`preMNB2Admin`), `includes/localisation.lua`.

## Telling the modes apart

`QM.Mode.name()` gives the mode the game is set to, which in a battle is the battle's. Classic's modes go by the names on their buttons:

| `QM.Mode.name()` | Mode |
|---|---|
| `"campaign"` | The Campaign |
| `"mazocore"` | Mazocore |
| `"classic"` | Classic |
| `"rush"` | Rush |
| `"trench"` | Trench mode |
| `"hasty"` | Hasty |
| `"close_protection"` | Close protection |
| `"special_operation"` | Special operation |
| `"proper_planning"` | Proper planning |
| `"last_stand"` | Last stand |
| `"airborne_challenge"` | Airborne challenge |
| `"event:<name>"` | A special event, by `specialEvent` in lower case: `"event:halloween"`, `"event:xmas"`, `"event:remembrance"`, `"event:brest"`, `"event:hog"`, `"event:aachen"`, `"event:cologne"` |
| `"<mod id>:<id>"` | A [mod's own mode](#making-a-game-mode), from its page to the way back |
| `"scene"` | No battle: the map of one of QuarterMaster's [scenes](#scenes) |

It is `nil` before any game is set up. As a Classic or Trench mode game ends, the game goes back to the Campaign's profile, so after the battle it says `"campaign"`. In the `battle_lost` and `battle_end` of a Classic battle it still says the battle's mode. [`QM.Debrief`](#lines-after-a-battle-qmdebrief) hands its handlers the mode the battle began in. The same names go in a [`where`](#where-in-the-campaign-where) block's `modes`. Needs QuarterMaster 2.6.0 (`min_qm`).

```lua
if QM.Mode.name() == "trench" then
  -- Trench mode only
end
```

Without QuarterMaster's helper, read the mode from `player`:

- `player.gameType` is `0` in the Campaign and Mazocore (where `player.mazocore` is a table) and `1` in every other mode. Read `player.mnb2SubGame` only while it is `1`.
- `specialEvent` is a global: `"Halloween"`, `"Xmas"`, `"Remembrance"`, `"Brest"`, `"HoG"` (Heart of Germany), `"Aachen"` or `"Cologne"`. The game sets it from the date at startup, whatever is played, so check `mnb2SubGame == 99` first.
- In the Campaign, [`where`](#where-in-the-campaign-where) and [`QM.Where`](#where-in-the-campaign-where) go by the sector and the step.

[Game reference](#game-reference) lists the other mode fields: waves, kills, misses and Classic's rank.

Game files: `main.lua` (`specialEventForDate`), `includes/mnb2.lua` (`preMNB2Admin`).

## What reaches which mode

Each table and module works through the game's own functions, so it reaches the modes where the game calls them. Here "Classic" means every Classic mode except Trench mode and the special events.

Mazocore is a mode of its own (`"mazocore"`), though it shares the Campaign's game type. It differs from the Campaign's column in these ways:

- These don't reach it: `[[waves]]` entries, Campaign maps, map types, the war's length, a `where` block's steps and sectors, a mod's lines after a battle, and an objective's experience.
- Battle conditions: Mazocore draws three of the game's own for each sector, never a mod's. The buffs, vehicle swaps and images a mod gives a game condition hold in the Campaign only.
- Commander abilities: its field commands are the game's abilities, with the changes a mod makes to them. A mod's new abilities aren't found there.
- `[map] place` objects and civilians come once, as the run starts, and not again in each sector.
- `QM.Save` is kept in `saveMazocore.lua`.
- `battle_lost` comes when the squad is lost or retreats. Reaching the end sends no `battle_won`.

Perks and class skills work there as in the Campaign.

A [mod's own mode](#making-a-game-mode) stands on the Campaign's machinery: everything with "yes" under Campaign works in it, with these differences. Its battle's table says the conditions and the map, so `[campaign]`, the war's length and a `where` block's steps, sectors and weights are not asked. A `where` of `modes` that names it holds there. `[[waves]]` with neither `where` nor `wave` come too, unless the battle has `enemies = false`. `QM.Debrief`'s lines show on its page, and `QM.Save` is its own.

| Page | Campaign | Classic | Trench mode | Special events |
|---|---|---|---|---|
| [Replacing art and sound](#replacing-art-and-sound-assets), `[sounds]`, `[strings]` | yes | yes | yes | yes |
| [Buffs](#buffs-and-perks) | yes | yes | yes | yes |
| [Perks](#perks-perks) | yes | no: promotions there give no perks (from Lua, `QM.Perks.give` does) | the same | the same |
| [Classes and skills](#classes-and-skills) | yes | no: Classic has no class skills | no | no |
| [Commander abilities](#commander-abilities) | yes, the cards picked in the menus | no: its bottom bar has its own calls | no | no |
| [Resources](#resources) | yes | yes, except bars in the row of faces, which Classic doesn't draw | yes, except soldiers' bars | as Classic |
| [Classic's TP](#classics-tp-qmtp) | no use there | yes; in Last stand `QM.TP.give` adds nothing | yes, with no cap | yes |
| [Weapon behaviour](#weapon-behaviour) | yes | yes | yes | yes |
| [Loot and weapon pools](#loot-and-weapon-pools) | yes | yes | the item lists and four of the pools (below) | yes |
| [Ordnance](#ordnance), [fire support](#fire-support), [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | yes | yes | yes | yes |
| [Vehicles](#vehicle-numbers): numbers, turrets, overlays, wrecks, riders | yes | yes | yes; Axis riders from `dismounts` head for the nearest trench | yes |
| [Crews who leave their vehicles](#crews-who-leave-their-vehicles-qmcrews) | yes | yes | yes | yes, wherever a crew leaves a vehicle or gun |
| [`[[waves]]`](#the-enemys-waves-waves) | entries whose `where` holds, or with neither `where` nor `wave` | entries with `wave`, with neither, or with a `where` of `modes` alone | no: Trench mode sends no waves | the same as Classic |
| [Battle conditions](#battle-conditions) | yes, drawn before each battle | no | no | no |
| [Objectives](#objectives) | yes | from Lua only (`QM.Objectives.begin`); it pays no experience | the same, but `reach` and `hold` can't be met | as Classic |
| [Campaign maps](#campaign-maps-campaign), [the war's length](#the-wars-length-length-and-days) | yes | no | no | no |
| [Map types](#map-types) | through a `[campaign]` entry naming one | yes, by `[map] types` | yes, under the five trenches | no: each event has its own map |
| [Map objects](#map-objects) (`[map] place`, variants), [structures](#structures) | yes | yes | yes | yes |
| [Zones and spawns](#zones-and-spawns) | yes | yes | yes | `[[spawn_zones]]` and those from Lua; a map type's areas don't come |
| [Fire](#fire-qmfire), [obstacles](#obstacles), [particles and decals](#particles-and-decals), [the AI hook](#the-ai-hook-qmai), [wounds](#wounds-qmdamage) | yes | yes | yes | yes |
| [Camera and taller maps](#camera-and-taller-maps) | yes, but not during the landing or in Mazocore | yes | yes | zoom yes; the events' maps are as tall as the screen |
| [Civilians](#civilians) | yes, and entries with `where` | entries without `where`, or with a `where` of `modes` alone | the same | the same |
| [Faction mods](#faction-mods-factiontoml) | yes | yes: squad, reinforcements, waves | yes | yes |
| [`QM.Events`](#game-events-qmevents) | yes | yes, with `wave_start`, but never `battle_won` | yes, without `wave_start` | as Classic |
| [`QM.Debrief`](#lines-after-a-battle-qmdebrief) | yes: after a win, a lost squad or a retreat | yes, on Classic's end screen | yes, on Trench mode's screen after a battle | yes, on Classic's end screen |
| [Scenes](#scenes) | opened from the menus; over a battle, overlays and drawn ones | the same | the same | the same |
| [`QM.Save`](#mod-data-in-the-save-qmsave) | yes, in `saveMNB3.lua` | yes, in Classic's `saveMNB2.lua`, separate from the Campaign's | yes, Classic's save | yes, Classic's save |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | yes | yes | yes | yes |

Details for some rows:

- Trench mode's soldiers are not player controlled. Soldiers' resource bars show only for soldiers the player controls, and `reach` and `hold` objectives count only those.
- Loot and weapon pools in Trench mode: the pools it draws from are `smg`, `allied_sniper` (sniper teams), `para` (air drops) and `allied` (supply crates). Its cards' other guns come from lists of their own.
- `[[waves]]` in Classic: a `where` beside `wave` counts by its modes.
- Objectives begun from Lua outside the Campaign are tasks with their events.
- `QM.Events`: every Classic battle ends in `battle_lost`. Trench mode sends `battle_won` with `"held"` or `battle_lost` with `"overrun"`.

Game files: `includes/mnb2.lua` (`preMNB2Admin`, `postMNB2Mission`), `includes/trench.lua`, `includes/urb_engine.lua` (`postMissionAdmin`).

## Changing one mode only

A [`[[waves]]`](#the-enemys-waves-waves) entry with only `wave` is for Classic (every Classic mode except Trench mode, and the special events). One with only a `where` of steps or sectors is for the Campaign. A `where` block's `modes` limits [civilians](#civilians), waves, map objects and the other tables that take `where` to some modes ([`where`](#where-in-the-campaign-where)).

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

`[[waves]]` needs `wave_tables` in `qm_features`, and `where` needs `campaign_where`.

Other tables, such as `[buffs]`, `[pools]` and `[vehicles]`, hold in every mode. To limit one, change it from Lua when a battle starts and undo it when the battle ends:

```lua
-- The M1 Carbine is suppressed in Trench mode, and itself again after the battle.
QM.Events.on("battle_start", function()
  if QM.Mode.name() == "trench" then
    QM.Weapons.set("m1Carbine", { suppressed = true })
  end
end, "example_mod")

QM.Events.on("battle_end", function()
  QM.Weapons.clear("m1Carbine")
end, "example_mod")
```

`battle_start` comes after the mode is set, and again when a saved battle is resumed. `QM.Weapons.clear` restores the game's behavior, not another mod's, so use it only for a weapon your mod alone changes. Other modules undo the same way (`QM.Pools.clear`, `QM.Buffs.class` with `nil`).

The example needs `events` in `qm_features`, and `weapon_kinds` and `weapon_traits` as for any [weapon behaviour](#weapon-behaviour-qmweapons).

To change a game function in one mode, [wrap it](#wrapping-a-game-function) and call the original unchanged in every other mode. Classic gives most of its tactical points through `giveTp`. Some are added without it, such as a withdrawn soldier's refund and a directive's points.

```lua
-- In Special operation, each tactical point given through giveTp counts twice.
local give_tp = giveTp
function giveTp(nbr, ...)
  if QM.Mode.name() == "special_operation" then
    nbr = nbr * 2
  end
  return give_tp(nbr, ...)              -- always call the original
end
```

[`QM.TP`](#classics-tp-qmtp) gives TP and changes the cap.

Game files: `includes/mnb2.lua` (`giveTp`), `includes/trench.lua`.

## What can't be kept to one mode

- Class skills, commander abilities, battle conditions, Campaign maps and the perks drawn at a promotion belong to the Campaign. Class skills and perks work in Mazocore too. Nothing in QuarterMaster brings any of these to Classic.
- Map types don't reach the special events.

Template: [`game-modes`](#starting-from-a-template).

---

<!-- group: Soldiers and the commander -->

# Buffs and perks

Buffs are timed combat modifiers on a soldier. `[buffs]` and `[perks]` in `qm.toml`, or `QM.Buffs` and `QM.Perks` in Lua, add your own and change the game's.

**What they reach:**
- Any soldier's combat numbers on either side, for a time: the game's and [QuarterMaster's own](#quartermasters-buff-numbers). A buff can come from a [perk](#perks-perks), [class skill](#skills-skills), [commander ability](#commander-abilities-abilities), [battle condition](#battle-conditions-conditions), [weapon's behaviour](#weapon-behaviour-weapon_kinds) or Lua.
- Every soldier of a class, unit, rank or side, or near a holder or vehicle ([`held_by` and `aura`](#auras-unit-and-rank-buffs)).
- The [perk draw](#perks-perks).

**What they don't reach:** a vehicle's own numbers (use [`[vehicles]`](#vehicle-numbers-vehicles)), a weapon's own numbers (use a faction's [`[[weapons]]`](#weapons-weapons) or [weapon behaviour](#weapon-behaviour)) and civilians ([`[[civilians]]`](#civilians-civilians)).

**Modes.** Buffs work in every [game mode](#game-modes). `move_bonus` and `burst_bonus` need `buffs` in `qm_features` for that. Without it the game's rule holds: `move_bonus` works in Trench mode only, and both work only above 0. Soldiers get perks only in the Campaign and Mazocore; promotions in Classic and Trench mode give none.

## Buffs: `[buffs]`

Game buffs (the charge skill's pin resistance, the AP rounds' penetration) run for a time. Once a second the game adds up each soldier's buff numbers, so a new buff counts within a second. `[buffs]` defines your own:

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
| `like` | A game buff to copy time and numbers from: `charge`, `AP rounds`, `hold fast`, `bipod`, `overwatch`, `incendiary`, `care`, `hawk eye`, `head shot`, `flamer`, `observe`, `highGround`, `stealth`, `camo`, `rally`, `tactical`, `lone wolf`, `valor`, `courage`, `bacon`, `iron cross`. `hold fast` gives its aim bonus (see below). |
| `name` | Shown over the soldier when the buff's time runs out ("<name> elapsed"); the key unless set. A held buff comes off without this text. |
| `time` | Seconds, more than 0, or `"lasting"`, which never runs out (999 seconds or more is the same). 30 unless set, or `like`'s. |
| `stack` | `false`: given again while on, the buff restarts. Unless set, each time adds another copy, and their numbers add up. |
| the numbers | Any from the table below. Most can go below 0 as a penalty. |

`like = "hold fast"` copies the 30 seconds and the aim bonus the game gives by that buff's name, which is no number in the table below.

Buffs carry over between Campaign battles. A soldier who lives takes a lasting buff, or the seconds left of a timed one, into the next battle. The game takes off only its own `stealth`, `camo`, `flamer`, `head shot` and `assassination` there.

| Number | Effect on the soldier who has the buff |
|---|---|
| `pin_resist` | Chance in 100 to shrug off pinning; 100: never pinned. It is rolled twice for a soldier's bullet that misses him, and once for a vehicle's or for an explosion. |
| `damage_resist` | Percent less damage from bullets, vehicle guns, explosion fragments and fire. It doesn't lower close combat damage, and the middle of an explosion still kills outright. |
| `penetration` | Points off the chance that ground cover stops his shots (cover 50, penetration 10: 40). Above 0, his tracers are armor-piercing ones. |
| `soft_skin_bonus` | Adds a tenth of itself to the 25% chance that his hit on a soft-skinned vehicle hits the crew. |
| `burst_bonus` | Percent more rounds in an automatic weapon's burst. Below 0 it means fewer, but never none, and needs `buffs` in `qm_features`. |
| `detect_bonus` | Percent more detection range. |
| `damage_bonus` | Percent more damage from his shots. |
| `skill_bonus` | Percent more chance to hit. |
| `reaction_bonus` | Percent quicker reactions. |
| `bulk_bonus` | Percent less time handling his weapon before he fires. |
| `move_bonus` | Percent faster movement; below 0, slower (-100 or less: he stands still). Without `buffs` in `qm_features` it works in Trench mode only, and only above 0. |
| `heal_bonus` | Percent more healing he gives as a medic. |
| `extinguish_bonus` | No effect: the game never reads it (its bacon buff sets 50). |
| `incineration` | Chance in 100 that his hit sets the target alight or his miss starts a small fire. Above 0, his tracers are incendiary ones. |
| `stealth` | Chance in 100 that an enemy fails to spot him. Some enemies see him anyway (see below). |
| `hawk_eye`, `head_shot`, `flamer`, `observing` | 1: the sniper's hawk eye (trees don't block his sight) or head shot (three times the damage), the flamethrower's mode, the scout's Observe. |

These see a soldier whatever his `stealth`:
- scouts, and soldiers who are observing
- anyone but a gunner with the infrared StG 44
- the Sd.Kfz. 222
- in Classic, German snipers

The game's own `stealth` and `camo` buffs set `stealth` to 100. Only these two end when the soldier fires or is spotted, and only these draw an Allied soldier faded.

Where a table takes a buff, give one of these:
- one of the mod's `[buffs]` (in Lua, `<mod id>:<name>`)
- a game buff (`"charge"`)
- a buff defined in Lua
- a table of numbers

A weapon's [`buff`](#weapon-behaviour-weapon_kinds) is held while the weapon is in his hands. Classes and skills give buffs too ([Buffs from classes and skills](#buffs-from-classes-and-skills)).

A held buff (a weapon's, class's or aura's) can be a game buff. The game adds and removes some of its buffs by name: `highGround` outside its circle, `bipod` when he moves, `overwatch`, `observe`, `flamer`, `head shot`, `stealth` and `camo`. Held copies of these are capitalized (`High ground`, `Bipod`), so the game leaves them on. Needs `buffs` in `qm_features`.

Game files: `includes/urb_engine.lua` (`buffer`, `buffUpdate`, `removeBuffByTag`, `hasBuffByTag`), `includes/ai.lua`.

Lua: [`QM.Buffs`](#buffs-qmbuffs). Template: [`faction-classes`](#starting-from-a-template).

### QuarterMaster's buff numbers

QuarterMaster adds nine numbers the game's code doesn't have:

```toml
[buffs.body_armour]
name = "Body armour"
time = "lasting"
plates = 2                              # stops two bullets; filled again when he picks up an item
morale_resist = 0.25                    # a quarter less morale lost
bleed_resist = 0.5                      # half the chance to bleed while down

[buffs.riot_shield]
name = "Riot shield"
time = "lasting"
block_front = 0.6                       # stops 6 bullets in 10 from in front of him
```

| Number | Effect on the soldier who has the buff |
|---|---|
| `plates` | Bullets stopped before their damage, a whole number from 0 to 20. Plates work after cover and the game's own saves, and "plate stopped it, 1 left" shows over him. They don't stop explosions, fire, close combat or vehicle guns. |
| `morale_resist` | 0 to 1: the share he doesn't take of the morale that incoming fire costs him. Other losses are taken in full (see below). |
| `bleed_resist` | 0 to 1: cuts his chance to bleed while down by this share; 1 never bleeds. |
| `wall_pass_bonus` | -100 to 100: added to the ordnance's [`wall_pass`](#walls-and-scatter) (0 without it), the chance in 100 that his grenades pass through a building's wall. It works only for grenades thrown through QuarterMaster: a mod's own and those standing in for the game's. |
| `block_front` | 0 to 1: the share of bullets from his front 120 degrees he stops, like a shield; "blocked" shows over him. It is checked before plates, so a blocked bullet uses none. |
| `morale_damage` | -1 to 2: the morale his shots take, scaled up by this share (0.5: half as much again) or down (-1: none), for bullets that hit or land close. It is for fire at Allied soldiers (see below). |
| `ammo_bonus` | -100 to 100: added to his `penetration` in the ground cover roll (woods, ruins, a field's cover), as the game's armor-piercing ammo adds 10. His tracers don't change. |
| `max_ammo_bonus` | -1 to 3: his gun's magazine, scaled by this share (0.5: half as many again), at least 1 round. It follows the gun he holds, checked once a second. The game's size returns when the buff ends. |
| `morale_per_second` | -100 to 100: morale he gets each second, up to his most, or loses below 0. On a German it is his momentum. |

Plates fill when the buff starts, at each battle's start or resume, and when he picks up an item.

A bullet stopped by `plates` or `block_front` does no damage. It neither sets him alight nor makes him bleed, and an anti-tank rifle's doesn't kill him.

`morale_resist` and `morale_damage` work on the losses that go through the game's `moraleHit`. These losses don't, and neither number changes them:
- the morale Allied soldiers lose when one of the squad dies near them
- the 25 momentum a German loses when a bullet hits him or a comrade near him goes down, which is most of his momentum loss

When `morale_per_second` is below 0, an Allied soldier loses morale as he does to fire: `morale_resist` lowers the loss, and a Ranger with no ally ahead of him loses none. `morale_resist` doesn't lower a German's loss. With an [aura](#auras-unit-and-rank-buffs), a soldier steadies or unsettles those near him.

Several buffs add up, and a faction's buffs take these numbers too. Needs `buff_numbers` in `qm_features`, which also adds QuarterMaster's plate hook to the game's code. `morale_per_second` needs `steady_morale`.

Game files: `includes/urb_engine.lua` (`soldierHit`, `moraleHit`, `savedByCover`, `applyLoot`), `includes/bcChecks.lua` (`ribNoBleed`).

### Auras, unit and rank buffs

`held_by` gives a buff to every soldier who matches, while he matches. `aura` makes a holder give it to the soldiers in range, while they stay there:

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
| `classes` | his class is one of these: `rifle`, `light`, `gunner`, `medic`, `comms`, `officer`, `engy`, `scout`, `sniper`, `commando`, `sapper`, `intel`, or a class of a mod's own (`soldier.spec`). |
| `units` | his unit is one of these, as [`[units.<unit>]`](#unit-art-unitsunit) names them: `base`, `sarge`, `para`, `french`, `grunt`, `officer`, `volks`, `ss`, `fj`, `feld`, `luft`, `jager`, `vg`, `crew`, `frie`, `tank_crew`. |
| `ranks` | his rank is one of 0 to 4 (0 to 3: Private to Sergeant, or Second Lieutenant to Major for an officer; 4: see below), or `"recruit"` for no rank yet (a Recruit or Cadet). |
| `side` | he is on this side, `"allied"` or `"axis"`; alone, it gives the buff to every soldier of that side. |
| `vehicles` | Vehicles with these tags hold it until destroyed; they wear no buffs, so this needs an `aura`. |

A soldier must match every list given: `{ classes = ["medic"], ranks = [2, 3] }` is a medic of rank 2 or 3.

In `units`, `base` is a side's regular soldier. `tank_crew` is an Allied tank's crew who left it, and needs `crews` in `qm_features` too.

For `ranks`:
- A soldier starts at 0, and a sergeant sent in at 3. The Germans stay at 0, so `ranks = [0]` matches them.
- The game always sets a rank, so `"recruit"` matches only a soldier whose `rank` a mod's Lua cleared.
- In Classic a soldier with 100 experience goes on to rank 4. For sergeants there too, write `ranks = [3, 4]`.

| `aura` key | Meaning |
|---|---|
| `radius` | Reach from the holder, in the game's distance units (the officer's Tactical Movement reaches 200). |
| `targets` | `"allies"`, the holder's side (the default); `"squad"`, the player's soldiers; `"enemies"`; `"all"`. |
| `self` | `false`: the holder doesn't get it, unless another holder stands near him. |

Every holder gives the aura, vehicles included, whether he holds the buff through `held_by`, his class, his weapon, a perk or a battle condition. A buff given for a time (by a skill, a commander ability or `QM.Buffs.give`) gives no aura. Those the aura reaches don't pass it on.

Only soldiers on their feet (more than 10 health) give and get an aura. One who leaves the radius loses the buff within a second. Two holders in range still give it once.

In a faction, `held_by` means the faction's own side unless it sets `side`. Needs `buff_auras` in `qm_features`.

Game files: `includes/urb_engine.lua` (`buffUpdate`, `soldierRankTell`, `massTactical`).

### Buffs held by map objects

Objects on the map hold buffs too: a car, the sandbags, every tree. Their aura reaches the soldiers near them, and a buff can give numbers to the objects themselves.

```toml
[buffs.woods]
name = "Woods"
time = "lasting"
move_bonus = -10
stealth = 20
held_by = { trees = true }
aura = { radius = 60, targets = "all", scale = 0.5, max = 4 }   # thicker woods, slower going

[buffs.sandbag_wall]
time = "lasting"
cover = 15
blast_resist = 50                       # one blast in two leaves it standing
held_by = { objects = ["sandBags"] }

[buffs.field_engineer]
time = "lasting"
cover = 10
held_by = { classes = ["engy"] }
aura = { radius = 120, targets = "objects" }   # the cover round an engineer holds better

[buffs.razor_wire]
time = "lasting"
damage_per_second = 2                   # cuts whoever pushes through
held_by = { objects = ["barbWire"] }
aura = { radius = 40, targets = "all" }
```

| `held_by` key | Held by |
|---|---|
| `objects` | Map objects of these names while they stand. A name is a [map object's](#objects-on-the-map-map-and-place) (`"car"`, `"sandBags"`, `"hayStack"`) or that of the game image it is drawn with. |
| `trees` | `true` for every tree, or a list of the game's tree types (1 to 10). |
| `groups` | Every object a map type's group put down, by the group's full name: `"<mod id>:<map type>:<group>"`. |

An object has no side of its own, so it holds a buff for the buff's side: `held_by`'s `side`, in a faction the faction's, or `"allied"` when none is set. An object [placed](#objects-on-the-map-map-and-place) with a `side` doesn't hold the other side's buffs, and holds a buff with no side for its own. `"allies"` then means that side's soldiers.

| `aura` key | Meaning |
|---|---|
| `scale` | Each further holder in reach adds this share of the buff's numbers: with `scale = 0.5`, a soldier among three trees gets the numbers twice over. Unset, several holders give the buff once. |
| `max` | The most holders counted with `scale`, 5 unless set. |
| `targets = "objects"` | The buff's object numbers go on every object within `radius` of a holder, soldier or vehicle. No soldier gets the buff from the aura. |

With `targets = "objects"`, an object gets the numbers once for each holder in reach; `scale` and `max` don't count. A buff given for a time reaches the objects too.

The object numbers, added up over every buff an object holds or that reaches it:

| Number | Effect on the object |
|---|---|
| `cover` | -100 to 100: added to the cover the game lays with the object (sandbags, a wall, a building's floors), kept from 0 to 100. A tree or a decoration has no cover to add to. |
| `sight` | 0 to 1000: the object blocks sight within this radius, as a smoke cloud does. |
| `blast_resist` | 0 to 100: the chance in 100 that an explosion that would take the object (a tree, a standing object, a decoration or a building) leaves it standing. |
| `burns` | 0 to 100: each second, the chance in 100 that a fire near the object catches it. |

An object that catches starts one of the game's fires, as big as the object: its width / 25, from 3 to 20, or 4 for an object the game put down itself. When that fire is out, the object has burnt down. It is destroyed as a blast leaves it, and never catches again. At most 20 objects burn at once.

`damage_per_second` (0 to 1000) is for soldiers: the health taken each second from whoever has the buff, through an aura or any other way. `damage_resist` doesn't lower it. As with the game's other damage, he goes down at 10 health or less and dies at 0. Once down he loses no more to it.

The holders are found again when the map's objects change (an object put down, destroyed or removed), not every second. Object numbers come off when the buff stops reaching the object. Needs `object_buffs` in `qm_features`.

Template: [`object-auras`](#starting-from-a-template).

Game files: `includes/urb_engine.lua` (`los`, `removeSmokeLos`, `buffUpdate`), `includes/particlesSystem.lua` (`destruction`, `createFire`), `includes/mapBuild.lua` (`createTree`).

### Drain: a buff that costs a resource

`drain = { battery = 1 }` takes that much a second from the soldier's [resources](#resources-resources) while he has the buff (a scope's battery, a sprint's stamina). When he can't pay, the buff comes off. A buff he holds (through `held_by`, class, weapon, perk or aura) stays off until he has 5 seconds' worth again. A soldier without that resource holds it for free. Needs `resources` in `qm_features`.

## Buffs: `QM.Buffs`

[`[buffs]`](#buffs-buffs) from Lua:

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
| `QM.Buffs.define(name, keys)` | A buff with the keys of `[buffs]`, which the game's `buffer(dude, name)` then gives too. Returns its definition. |
| `QM.Buffs.give(soldier, name, { time = n })` | Gives a buff (game names too), with another time if set. Returns false for a name with no buff. |
| `QM.Buffs.remove(soldier, name)`, `QM.Buffs.has(soldier, name)` | Takes the buff off; whether he has it. |
| `QM.Buffs.near(soldier, name, radius, who)` | Gives the buff once to every soldier within `radius`: `"allies"` (his side, him too; the default), `"squad"`, `"enemies"` or `"all"`. Returns how many. For a lasting one, use an [`aura`](#auras-unit-and-rank-buffs). |
| `QM.Buffs.in_front(soldier, other)` | Whether `other` is in the soldier's front 120 degrees, for a one-way buff. |
| `QM.Buffs.class(class, name, side)` | A buff every soldier of a class holds (only on `side`, if given); `nil` takes it away. A class has one such buff for each side; without `side` it is both sides' (see below). |
| `QM.Buffs.get(name)` | A buff's definition. `QM.Buffs.GAME` holds the game's buffs, `QM.Buffs.STATS` the game's numbers, `QM.Buffs.NUMBERS` [QuarterMaster's](#quartermasters-buff-numbers) and `QM.Buffs.OBJECT_NUMBERS` [the object numbers](#buffs-held-by-map-objects). |
| `QM.Buffs.total(soldier, number)` | One number summed over his buffs, such as `"damage_resist"` or `"plates"`. |
| `QM.Buffs.plates(soldier)`, `QM.Buffs.refill(soldier)` | `plates` returns his plates left and the most he can carry (two values). `refill` fills them and returns the most. Needs `buff_numbers`. |

`QM.Buffs.class` and a faction's class `buff` share one place per class and side: the last one set holds. To give a class more buffs, use [`held_by`](#auras-unit-and-rank-buffs).

[`QM.Skills`](#class-skills-qmskills) and `QM.Weapons` take buffs too. Needs `buffs` in `qm_features`. `QM.Skills` needs `skills`, and the keys and numbers above need the same names as in `qm.toml`.

Game files: `includes/urb_engine.lua` (`buffer`).

Template: [`class-skills`](#starting-from-a-template).

## Perks: `[perks]`

`[perks]` adds perks to the random draw at promotion, and changes or removes the game's 21 by name:

```toml
[perks.party_member]
name = "Party Member"
text = "Holds the line under fire."
icon = "icons/party.png"                # shown at 46 by 46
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
| `name`, `text` | Shown on the icon as "name: text". A new perk needs a `name`. On a game perk, set one and the other stays the game's, with three exceptions (see below). |
| `icon` | An image file or a game image's name. A file is shown at 46 by 46, or for a game perk at the size of the icon it replaces (44 by 44 for most). A new perk without an icon shows a blank one. |
| `buff` | A [buff](#buffs-buffs) held with the perk: a name or a table of numbers. A game perk keeps its own effect too. |
| `weight` | Draw weight next to a game perk's 1, 0 or more; 0 keeps it out of the draw. |
| `classes` | Only these classes draw it, by the names in [`held_by`](#auras-unit-and-rank-buffs). |
| `remove` | On a game perk, `true`: never drawn. A soldier who has it keeps it. |

For `supply_enthusiast`, `mud_for_blood` and `liaison_officer`, set both `name` and `text`. The game writes each of those as one sentence with no name to keep.

The squad's soldiers also start with one perk, which the game picks at random from its own 21 without the draw. `remove`, `weight` and `classes` don't change that pick, and it is never a new perk.

| Name | Number | The game's perk |
|---|---|---|
| `slugger` | 1 | Throws grenades 15% farther and faster. |
| `collector` | 2 | Enemies he kills may drop a collector item. |
| `recon` | 3 | Reveals enemies and mines around him when he comes to dropped intel papers, farther with more experience. In Mazocore he names a current battle condition instead. |
| `inglorious_basterd` | 4 | Double experience for hits on officers, except a hit that takes more health than the officer has left. |
| `avenger` | 5 | Four paratroopers drop when he dies, unless a battle condition keeps the planes away. |
| `mentor` | 6 | A kill may call a sergeant, one at most. |
| `supply_enthusiast` | 7 | A chance of another lootable when using one. |
| `golden_boy` | 8 | Immune to standardization. |
| `mud_for_blood` | 9 | May stop his own bleeding. |
| `liaison_officer` | 10 | His kills keep every crewed Allied vehicle longer, by a second for each 2 of his experience. |
| `combat_pioneer` | 11 | Picks up spotted enemy HE mines, up to 5, and lays them. |
| `psyko` | 12 | Health and morale back on hand-to-hand kills. |
| `village_burner` | 13 | Aims faster when he and his target are both in buildings. |
| `shell_shocked` | 14 | May shrug off being stunned. |
| `line_backer` | 15 | His hits may make him and those near him hold fast. |
| `oathkeeper` | 16 | Morale back to full when an ally dies nearby. |
| `no_mercy` | 17 | Better aim at badly wounded enemies. |
| `raider` | 18 | More damage to enemies near the finish line. |
| `unshaken` | 19 | Unaffected by incoming fire until someone is hurt. |
| `eye_for_an_eye` | 20 | More damage for each squad mate down. |
| `gunfighter` | 21 | Tactical reloads; a semi-automatic may fire one more shot at vehicles. |

A new perk is `<mod id>:<key>` in Lua and keeps its number in saves. If the mod is removed, soldiers who had the perk lose it, and draw again if it was their next.

Only Allied soldiers draw perks, but the game gives some Luftwaffe soldiers `line_backer` and Feldgendarmerie soldiers `gunfighter`. A `buff` on those two perks reaches these Germans as well.

Needs `perks` in `qm_features`; an icon from a file also needs `icon_files`.

Game files: `main.lua` (`perks`), `includes/urb_engine.lua` (`assignNextPerk`, `hasPerk`, `giveXp`), `includes/localisation.lua` (`perkText1` to `perkText21`).

Lua: [`QM.Perks`](#perks-qmperks). Template: [`faction-classes`](#starting-from-a-template).

## Perks: `QM.Perks`

[`[perks]`](#perks-perks) from Lua:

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
| `QM.Perks.change(perk, keys)` | Changes a game perk, by name or number (1 to 21); `remove = true` takes it out of the draw. |
| `QM.Perks.has(soldier, perk)`, `give`, `take` | `has`: whether he has the perk. `give` gives it, and returns false if he has it already. `take` takes it away. `perk` is a game perk's name or number, or a new perk's id. |
| `QM.Perks.number(perk)` | Its number, for the game's own `hasPerk(soldier, n)`. `QM.Perks.GAME` lists the game's perks by number. |

A gained perk fires the `perk_gained` [event](#game-events-qmevents) with the soldier, the perk's id (a game perk's name) and its number. Needs `perks` in `qm_features`; `QM.Events` needs `events`.

Game files: `includes/urb_engine.lua` (`hasPerk`, `assignNextPerk`).

---

# Classes and skills

The Allied classes and their skills: `[classes]` and `[[skills]]` in a faction, and `QM.Skills` from Lua for any mod.

**What they reach:** the three skills of each of the twelve Allied classes, from any mod ([`QM.Skills`](#class-skills-qmskills)). A skill can be changed, removed or moved to another skill level, and given a cooldown or a [resource](#resources) cost. It can run your own code, give a [buff](#buffs-and-perks), use [ordnance](#ordnance) or do what another class's skill does. New skills can be added past the third. A faction that replaces the Allies also sets each class's name, weapons, bonus and badge ([`[classes.<slot>]`](#classes-classesslot-allied-side)).

**What they don't reach:** new classes, and the Germans' classes, which have no skills. Give those [buffs by class](#auras-unit-and-rank-buffs) instead (`held_by = { classes = ["sniper"], side = "axis" }`).

**Modes.** The Campaign and Mazocore. Classic has no class skills ([Game modes](#game-modes)).

## Classes: `[classes.<slot>]` (Allied side)

A faction renames and rebalances the game's 12 class slots (table below).

```toml
[classes.rifle]
name = "Rifleman"
description = "Medium to long range with the M1."
start_weapon = "m1"                        # given on promotion to this class
unlocks = ["m1", "m3", "bar"]              # weapon upgrade tiers 1 to 3
bonus = { speed = 0, skill = 5 }           # replaces the game's bonus for this class
icon = "icons/rifle.png"                   # class badge
```

- `unlocks` and `start_weapon` take any weapon tag, the faction's new weapons too.
- `unlocks` and `skills` are lists of exactly three.
- `bonus` replaces the whole of the game's bonus for the class, so a number left out gives nothing. `speed`, `skill`, `max_health` (which also heals that much) and `hth_damage` add. `detect_range` and `mine_detect_range` multiply, so the game's gunner +200 detection range can only be approximated.
- `skills = ["Smoke, ...", "Frag, ...", "Charge, ..."]` renames the class's three skills (name, then text). For anything else about skills, use [`[[skills]]`](#skills-skills).
- Setting only `name` or only `description` keeps the game's other.
- `icon` is shown at the size of the game's badge for that class (about 46 by 46), whatever its resolution.
- `buff`: a [buff](#buffs-buffs) every soldier of the class holds.
- `folder` and `frames`: a [look of its own](#art-variants-and-class-looks) for the class.

The game's classes:

| Slot | Game's name | Start weapon | Game's bonus | Unlocks |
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

Game files: `includes/urb_engine.lua` (`specClick`, `displaySpecMenu`, `player.unlock`), `includes/localisation.lua` (`mouseOverRifleSpec` and the rest).

Template: [`faction-classes`](#starting-from-a-template).

## Skills: `[[skills]]`

A faction changes its classes' skills as [`QM.Skills`](#class-skills-qmskills) does from Lua:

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
| `class`, `slot` | Required: the class ([class slots](#classes-classesslot-allied-side)) and the skill. 1 to 3 are the class's own, 4 and up are new ones. |
| `game` | A game skill: `2` (the class's skill 2) or `"light:3"` (any class's). |
| `ordnance` | An `[[ordnance]]` id of this faction, used where the player clicks next, as its `skill` key does. |
| `buff`, `buff_radius`, `buff_targets` | A [buff](#buffs-buffs) for the soldier, or with `buff_radius` for every soldier within that distance. `buff_targets` says whom it reaches there: `"allies"` (default), `"squad"` (the player's soldiers), `"enemies"` or `"all"`. |
| `remove` | `true`: no skill in this slot. |
| none of these | On slots 1 to 3, the game's skill stays, with the other keys' changes. A new slot needs `game`, `ordnance` or `buff`. |
| `name`, `description` | The mouse-over text and the promotion text for its level. They win over the class's `skills` names. Set one alone and only that one is shown. |
| `icon` | An image file, shown at 46 by 46 like the game's skill icons. |
| `backdrop` | `true`: the icon is drawn inside the circle of the game's blank skill button, like the game's icons. Leave it out for an icon with its own button. |
| `sprite_icon` | `true`, with `ordnance`: the icon is the ordnance's sprite on the blank skill button, on a game slot too. |
| `cooldown` | Seconds until ready again. Unset: the game's own, the ordnance's, or 60 for `buff`. |
| `unlock` | The skill level it comes with: its slot number unless set, or 3 for a new skill. |
| `cost` | `{ stamina = 40 }`, paid from his [resources](#resources-resources) on use. If he is short, the click is refused with "<label> too low". Needs `resources`. |

There is one entry per class and slot, and none on a slot the faction's ordnance takes. An entry has one of `game`, `ordnance`, `buff` and `remove`, or none of them.

- **`game`:** the radio operator's calls work only for radio operators, or a soldier at a headquarters. The rifle grenade (`"rifle:2"`) needs a weapon that can fire one.
- **`icon` left out:** a `game` skill shows that skill's icon. Slots 1 to 3 otherwise keep theirs. A new skill shows its ordnance's icon, the game's icon for a fire-support or launcher ordnance, or the blank skill button.
- **`cooldown`:** the radio operator's strafe and bomb drop also keep the wait the whole side shares (180 and 240 seconds). Intel's first two skills have no cooldown and take none.
- **`unlock`:** past 3, promotions offer more skill levels. A soldier earns ten promotions in all. The first is for his class and each skill level takes one, so a squad soldier reaches level 9 at most.
- **`cost`:** a skill that waits for a throw or a click pays when its cooldown starts. Game skills take a cost too, except Intel's first two, which have no cooldown.

Class skills are the player's, so the Axis side never uses them.

Needs `skills` in `qm_features`, `buffs` for `buff`, and `skill_backdrops` for `backdrop` and `sprite_icon` (here and on an `[[ordnance]]` entry's `skill`).

Game files: `includes/urb_engine.lua` (`skillClick`, `displayAbilityMenuz`, `skillTimerUpdate`), `includes/localisation.lua` (`rifle_skillText_1` and the rest).

Template: [`faction-classes`](#starting-from-a-template).

## Class skills: `QM.Skills`

`QM.Skills.add` puts a new skill on the class's next free slot above the game's three:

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

Everything else is `QM.Skills.set` on a slot:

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

`set` and `add` take every key of a faction's [`[[skills]]`](#skills-skills), with these differences:

| Key | In Lua |
|---|---|
| `slot` | Required for `set`; `add` takes the next free one. |
| `use` | `function(soldier, index)`: what the skill does when clicked. `index` is his place in `player.deployedTroops`. |
| `ordnance` | An entry or its id from [`QM.Ordnance`](#ordnance-qmordnance). |
| `icon` | A game image's name (an image in `assets/sprites/`). Make it 46 by 46: on slots 1 to 3 it is drawn at its own size. |
| `name`, `description` | Shown as "name: description", or the one that is set. |
| `cooldown` | The game's own, the ordnance's, or 60 for `use` and `buff`, unless set. The button shows the time left. |
| `unlock` | Any level from 1. The class's highest skill level rises to the highest `unlock` its skills have. |

The cooldown starts after every `use`, whatever the function returns. Given both `use` and `buff`, `use` wins.

New skills' buttons go above the third. A column holds seven, counting the game's three, and the next columns go to the right. A skill level whose skills have all moved or gone is still a promotion step, with no text.

When several mods set one slot, the last loaded wins, with a line in the log. Nothing of the earlier one is kept.

| Function | Does |
|---|---|
| `QM.Skills.remove(class, slot)` | The same as `set` with `remove = true`. |
| `QM.Skills.get(class, slot)` | Returns what is set. |
| `QM.Skills.maxLevel(class)` | Returns the class's highest skill level. |
| `QM.Skills.button()` | Returns the blank skill button (46 by 47) once the game has loaded, for a mod that draws its own buttons. |
| `QM.Skills.onButton(image)` | Returns that image drawn on the blank button. |

Needs `skills` in `qm_features` (or `ordnance` when a skill uses ordnance), which also adds the hooks skills work through. `cost` needs `resources`. `backdrop`, `sprite_icon` and the blank skill button need QuarterMaster 2.2.2 (`min_qm`).

Game files: `includes/urb_engine.lua` (`skillClick`, `displayAbilityMenuz`, `displaySkillMenu`, `skillTimerUpdate`), `main.lua` (`rifle_skill_1` and the rest).

Template: [`class-skills`](#starting-from-a-template).

---

# Commander abilities

The ability cards the player picks from when he himself is promoted: `[abilities]` in `qm.toml`, and `QM.Abilities` from Lua.

**What they reach:**
- The game's abilities: offer weight, cooldown, effect, icon and text, or removal ([`[abilities]`](#commander-abilities-abilities)).
- New abilities that reveal the enemy, heal, send reinforcements, call in [ordnance](#ordnance), give a [buff](#buffs-and-perks), or run your own code (`use`).
- A cost in [command points](#resources) or another commander resource.

**What they don't reach:**
- Classic's bottom bar (radio calls, reinforcements, gear), which is the game's own menus. [Ordnance](#ordnance) with `replaces` changes what a call fires, and the [code recipes](#a-button-in-the-battle) add a button.
- The number of cards dealt: always three.
- Trench mode's cards, which belong to that mode.

**Modes.** The Campaign, where cards are picked from the career screen or the briefing before a battle ([Game modes](#game-modes)).

Mazocore has no cards. The squad finds most of the game's abilities on the ground, each good for one use at tier 1. A game ability you give a new effect has it there too, except `take_charge`. New abilities, `weight` and `remove` change nothing there.

## Commander abilities: `[abilities]`

Each promotion of the player, not of his soldiers, lets him pick one of three cards. They are drawn from the game's 35 abilities, and the same ability can be on two cards. Each card has a tier from bronze (1) to 5 (each step up is a 1 in 6 roll). He has 12 slots.

The three cards on offer are kept in the save until he picks or rerolls. In a Campaign already under way, a change to the draw therefore shows from the next three.

`[abilities]` adds to the draw and changes or removes the game's, by name:

```toml
[abilities.heavy_barrage]
name = "Heavy barrage"
text = "Heavy shells on the spot you click: 5, and 2 more for each tier."
icon = "icons/barrage.png"              # shown at 46 by 46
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
| `name`, `text` | Shown on the card. A new ability needs `name`; on a game ability, setting one keeps the game's other. |
| `icon` | An image file, or an image name in the game. A file is drawn at the game's icon size (46 by 46), whatever its resolution. Without one, a new ability shows a blank icon. |
| `weight` | Offer weight; each game ability has 1. 0: never, for one that only a [button](#battle-screen) uses. |
| `remove` | Game ability, `true`: never offered. One already picked, or on offer now, stays. |
| `cooldown` | Seconds of battle between uses (1800). |
| `ordnance` | An [`[[ordnance]]`](#ordnance-ordnance-and-explosions) called in on the clicked spot. Your own by id, another mod's by full id. |
| `vehicle`, `minutes` | A vehicle sent in from the start line, and its minutes on the field (3). |
| `buff`, `time` | A [buff](#buffs-buffs) for every Allied soldier on the map who is not down, and its seconds (the buff's own unless set). |
| `sound`, `announce` | A game sound played on use (`buffSound` by default), and a line announced. |
| `place` | A [`place` list](#objects-on-the-map-map-and-place) put down at the clicked spot unless an entry's `at` says otherwise, such as a sandbag wall. |
| `per_rarity` | Added per tier above bronze: `shots` (the ordnance's), `minutes`, `cooldown`, `time`, and [more below](#reveal-heal-reinforcements-and-uses). A number below 0 takes away. |

`ordnance` takes the kinds `artillery`, `airstrike` and `drop`, a [drone](#drones-loiter) (`loiter`), an [aircraft that lands](#aircraft-that-land-lands) (`lands`), or a [guided](#guided-rounds-guided) round, which is fired in from the player's screen edge.

An Axis `vehicle` comes from the enemy's side and fights for the Axis. The guns the game places at a spot can't be sent (`bofor`, `m2hb`, `r35`, `armoredCannon`, `brestCannon`).

An ability's effects are its `ordnance`, `vehicle`, `buff`, `place` and the [kinds below](#reveal-heal-reinforcements-and-uses). All of them happen on use.

On a game ability, any effect replaces the game's. Without one, the game's own ability runs, with your `cooldown`, `sound` (beside its own), `announce` and `per_rarity = { cooldown = ... }`. `time` and the other `per_rarity` keys count only with an effect of yours.

`tactical_advantage` and `westpointer` are spent on the briefing and card screens. An effect, `uses` or `cost` on them changes only their button in battle, where the game's do nothing. Without an effect, `cooldown`, `sound`, `announce` and `per_rarity` do nothing on them.

Game ability names for `[abilities]`, and their numbers for Lua:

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
| `priest` | 35 | M7 Priest |

In Lua a new ability is `<mod id>:<key>`, or `<faction id>:<key>` for a faction's. It keeps its number in saves, and without the mod its slot is emptied. Abilities are the Allied player's.

Needs `abilities` in `qm_features`, plus:

- `ordnance` for `ordnance`
- `icon_files` for an icon file
- `ability_kinds` for `reveal`, `heal`, `reinforce` and `uses`
- `placed_objects` for `place`

Game files: `includes/urb_engine.lua` (`shuffleAbilities`, `abilityClick`, `performPlayerSkill1`), `includes/localisation.lua` (`skillText_1`, `playerSkillText_1`), `main.lua` (`playerSkillIcon1`), `includes/campaignBriefing.lua` (the cards).

Lua: [`QM.Abilities`](#commander-abilities-qmabilities). Templates: [`faction-fire-support`](#starting-from-a-template), [`ordnance-tables`](#starting-from-a-template).

### Reveal, heal, reinforcements and uses

These keys need `ability_kinds` in `qm_features` (`cost` needs `resources`):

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
| `reveal` | Seconds every enemy soldier and vehicle is marked, up to 600. It also lifts stealth and camo. |
| `heal` | `{ amount, radius, at }`: Allied soldiers within `radius` (150) of a spot are healed. `amount` is `"full"` (default) or points, up to 1000. |
| `reinforce` | `{ soldiers = [{ unit, class, count }], at }`: AI-led soldiers of the player's side. `count` is 1 to 20 (1), 40 in all at most. |
| `uses` | Uses per battle, 1 to 99. |
| `volley` | `true`, or `{ weapons = [...], stagger = s }`: every Allied soldier with a volley weapon and an enemy in reach fires at once, also those the player does not control ([Weapons of another era](#weapons-of-another-era)). Needs `era_weapons`. |
| `cost` | `{ command = 3 }`: paid on use from the commander's [resources](#resources-resources) (`scope = "commander"`). Needs `resources`. |

**`reveal`** marks the enemy as the game's spotter plane does (30 to 50 seconds by tier). The plane also holds off the enemy's artillery; `reveal` does not.

**`heal`** takes `at = "click"` (default), `"all"` (the whole side), or a place: `"start"`, `"front"`, `"squad"`, `"line"`. A heal that lifts a downed soldier above 10 health gets him up. One left at 10 or below stops bleeding. It also clears a frangible round's bleeding. An ability that only heals and finds no one hurt is not used.

**`reinforce`** has these keys:

- `unit`: `base` (default), `sarge`, `para`, `french`, `grunt`.
- `class` sets the class and its start weapon. With no class, or one that keeps its weapon, the soldier has a random Allied gun.
- `at`: `start` (default; they walk to the front), `front`, `squad`, `line`, `click`.

Reinforcements are not the player's squad. A [faction](#faction-mods-factiontoml)'s units and classes dress and arm them.

**`uses`** reset each battle. The player is told how many are left after each use, and refused after the last.

**`cost`**: when the commander is short, the ability is refused with "<ability>: <label> too low" and the timer does not start.

A game ability takes `uses` and `cost` too. The use counts and the cost is paid when its timer starts, so one that waits for a click counts at the click.

`per_rarity` also takes `reveal` (seconds), `heal` (a numeric `amount`) and, since 3.1.0, `soldiers` (more of the first entry in `reinforce`). `per_rarity = { soldiers = 1 }` sends one more each tier.

Game files: `includes/urb_engine.lua` (`spotAllEnemies`, `performPlayerSkill8`, `unstealth`).

## Commander abilities: `QM.Abilities`

The same [abilities](#commander-abilities-abilities) from Lua, plus `use` for your own code:

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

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

return ExampleMod
```

| Function | Does |
|---|---|
| `QM.Abilities.define(id, keys)` | A new ability with the keys of `[abilities]`, and optionally `use = function(slot, rarity)`. Returns its number. |
| `QM.Abilities.change(ability, keys)` | Changes a game ability, by name or number (1 to 35): a new name, effect or weight, or `remove = true`. Keys set before and not named again stay. |
| `QM.Abilities.uses_left(ability)` | [Uses](#reveal-heal-reinforcements-and-uses) left this battle, or `nil` with no limit. |
| `QM.Abilities.reveal(seconds)`, `QM.Abilities.heal(heal, x, y, amount)`, `QM.Abilities.reinforce(reinforce, x, y)` | The `reveal`, `heal` and `reinforce` effects, for your own `use`. Each returns how many it reached (`reveal` counts vehicles). |
| `QM.Abilities.number(ability)`, `QM.Abilities.GAME` | Its number (`player.skill[slot].id`); the game's abilities by number. |

**Keys in Lua.** `icon` is an image name and `ordnance` a full id. `buff` is the name of a [`QM.Buffs`](#buffs-qmbuffs) or game buff, or a table of one.

**`use`** gets `slot`, the ability's place in `player.skill`, and `rarity`, its tier. It returns `false` when the ability was not used. With `use`, none of the ability's other effects run. Its cooldown, `uses`, `cost`, `sound` and `announce` still count.

**`heal` and `reinforce`** take a table as in `[abilities]`, and `x`, `y` as a map spot. `QM.Abilities.heal` takes its points from its `amount` argument (`"full"` unless given), and without `x` it heals the whole side. `QM.Abilities.reinforce` uses `x`, `y` only with `at = "click"`.

Needs `abilities` in `qm_features`, plus `ordnance` for an ability that calls in ordnance, and the features of the [other keys](#commander-abilities-abilities).

Game files: `includes/urb_engine.lua` (`player.skill`, `performPlayerSkill1`), `includes/mnb2.lua` (`anounceStuff`).

---

# Resources

Resources are amounts kept per soldier or for the commander, such as a battery or command points. Skills, weapons and abilities cost them, and buffs drain them. `[resources]` in `qm.toml` defines them, and `QM.Resources` does so from Lua.

**What they reach:**
- Soldiers of a given side, class or unit, on either side (`scope = "soldier"`).
- The commander (`scope = "commander"`), whose amount [commander abilities](#commander-abilities) cost.
- A `cost` on a [class skill](#classes-and-skills) or [weapon](#weapon-behaviour), and a `drain` on a [buff](#buffs-and-perks) while held.
- Bars for the player's soldiers and the commander. Enemy amounts are kept and spent but not drawn.

**What they don't reach:**
- The game's own counts: Classic's tactical points (`player.tp`), health, ammunition. Code reads and sets those directly ([Game reference](#game-reference)).
- Vehicles.
- A payer who doesn't keep the resource: the cost is free for him. `qm lint` gives an error when a table's cost names one of the file's own resources of the wrong `scope`, such as a skill's cost in a commander resource.

**Modes.** Every [game mode](#game-modes). Of the tables, only an ability's `cost` and a [button of the battle's screen](#battle-screen) spend a commander resource. An ability does so only in the Campaign, and in Mazocore for a game ability that is a field command. A button does it in any mode. `QM.Resources` spends and gives it in any mode.

## Resources: `[resources]`

Four resources and what uses them:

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
| `label` | The name shown, as in "Battery too low" (default: the key). |
| `max` | The most there can be (100). |
| `start` | Each battle's starting amount (`max`). |
| `regen` | Added each second; below 0, taken away. 0 unless set: only Lua refills it. |
| `shown` | `"bar"` (default) or `"none"`. |
| `colour` | The bar's `[r, g, b]`, each 0 to 255 (light blue). |
| `scope` | `"soldier"` (default): each soldier keeps his own. `"commander"`: one amount, the player's. |
| `side` | Soldier resources: `"allied"` or `"axis"` only. In a faction, the faction's side unless set (both, in a file with both sides). |
| `classes` | Soldier resources: these classes only (`rifle` for Heavy Infantry, `light` for Light Infantry, `gunner`, `medic`, `scout`, `sniper` ...; no class yet is `""`). |
| `units` | Soldier resources: these units only (`base` for a side's own, `para`, `ss` ...). |
| `keep` | The commander's: `true` carries what is left into the next battle, and between battles, as [scenes](#scenes) take and give it (`false`). |

A resource's key uses letters, digits and underscores and doesn't start with a digit. A soldier keeps a resource when he matches every one of `side`, `classes` and `units` that is set.

In a [faction file with both sides](#both-sides-in-one-file), a soldier resource without `side` is kept by both sides' soldiers.

**Bars.** Each `"bar"` resource draws a line under each soldier the player controls, so there are none in Trench mode. It also draws one above his health in the row of faces while that is shown. Tab toggles the row, and Classic never draws it. The commander's bars are at the bottom right above the abilities, with labels.

**Each battle** starts at `start`, but for a resource with `keep`. Amounts are saved, so a loaded battle goes on with what each soldier had. A save opened without the mod loses nothing of the game's.

**In Lua**, a `qm.toml` resource is `<mod id>:<key>`, or its key alone when no other resource has that key. Costs and drains accept either. Your `qm.toml`'s costs and drains always find your own. In Lua, when a mod loaded earlier has the same key, the key alone means that mod's resource, so write yours in full there. A faction's resource is `<faction id>:<key>`, and the faction's own costs always find it. [`QM.Resources`](#resources-qmresources) reads and changes the amounts.

Needs `resources` in `qm_features`, and the features of what costs them (`skills`, `weapon_kinds`, `abilities`, `buffs`). The example also needs `buff_auras` for `held_by` and `ability_kinds` for `reveal`.

Game files: `includes/drawFiles.lua` (`drawState0`, `displayMousePromptIcons`), `main.lua` (`showFaces`), `includes/localisation.lua` (`mouseOverRifleSpec`, `mouseOverLightSpec`).

Template: [`resources`](#starting-from-a-template).

### What costs them

A cost is a table of resources and amounts, `{ stamina = 40 }`, paid in full or not at all:

| Where | Key | Paid |
|---|---|---|
| A class skill ([`[[skills]]`](#skills-skills), `QM.Skills`) | `cost` | When the skill is used, or for a grenade skill when he throws. Short: the click is refused. |
| A weapon ([behavior](#weapon-behaviour-weapon_kinds), `QM.Weapons`) | `cost` | Per round fired. Short: he doesn't fire. |
| A commander ability ([`[abilities]`](#commander-abilities-abilities)) | `cost` | From the commander's resources, on use. Short: refused. |
| A buff ([`[buffs]`](#buffs-buffs)) | `drain` | Each second while held. Short: it comes off. |

A refusal shows "<label> too low" over the soldier. For an ability, the game announces "<ability>: <label> too low".

## Resources: `QM.Resources`

[Resources](#resources-resources) come from `qm.toml`, a faction, or `QM.Resources.define`. Lua reads and changes amounts, and sets costs where the tables do. Here a skill and a weapon get costs, and gunners' rounds refill each wave:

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
| `QM.Resources.define(id, keys)` | A resource from Lua, with the keys of [`[resources]`](#resources-resources). The id is used as given. |
| `QM.Resources.get(who, name)` | The amount, or `nil` when the resource isn't his. |
| `QM.Resources.set(who, name, n)` | Sets it, kept between 0 and `max`; returns the amount. |
| `QM.Resources.give(who, name, n)` | Adds `n` (below 0 takes away); returns the amount. |
| `QM.Resources.has(who, name)` | True when the resource is his. |
| `QM.Resources.can(who, cost)` | True when he has all of `cost` (`{ [name] = n }`); else `false` and the name of one he is short of. A resource that isn't his counts as paid. |
| `QM.Resources.spend(who, cost)` | Pays all of `cost` or nothing; true when paid. |
| `QM.Resources.find(name)` | A resource's definition: `id`, `label`, `max`, `start`, `regen`, `scope` ..., or `nil`. |

`QM.Skills.set` and `add`, `QM.Weapons.set` and `kind`, `QM.Abilities.define` and `change`, and `QM.Buffs.define` take `cost` (a buff `drain`) as the tables do. Amounts live in `soldier.qmRes` and `player.qmRes`, so saves keep them.

Needs `resources` in `qm_features`; the example also needs `skills`, `weapon_kinds` and `events`.

Template: [`resources`](#starting-from-a-template).

## Classic's TP: `QM.TP`

TP are the commander's tactical points in Classic, which its bottom bar's calls cost. The game gives most of them through `giveTp`. That function caps them at 20, and five ribbons raise the cap by one to three each. It gives none in Last stand and has no cap in Trench mode. A few bonuses are added directly, such as a situation report's 5 TP.

```lua
-- Room for 40 TP, and one more at the start of each wave.
QM.TP.cap(40)
QM.Events.on("wave_start", function()
  QM.TP.give(1)
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.TP.get()` | The TP now. |
| `QM.TP.give(n)` | Gives `n` through the game's `giveTp` and returns the TP now. The game's cap and Last stand's rule apply, and so do other mods that [wrap](#wrapping-a-game-function) `giveTp`. |
| `QM.TP.cap(n)` | Sets the cap before ribbons add to it, 20 in the game, and returns it. `nil` puts the game's back. Takes effect at the next TP given. |

TP for each kill works the same way with [`soldier_killed`](#kills-promotions-and-battle-results), which needs `combat_events` in `qm_features`. `QM.TP.cap` needs `tp_cap` in `qm_features`, and `QM.Events` needs `events`.

Game files: `includes/mnb2.lua` (`giveTp`, `mnb2LootTP`).

---

<!-- group: Weapons and fire support -->

# Weapon behaviour

What a weapon does beyond its numbers is set with `[weapon_kinds]` in a faction, and with `QM.Weapons` from Lua. New weapons and reskins belong to a faction's [Weapons](#weapons-weapons).

**What it reaches**, for any weapon tag of either side, or a kind several tags share:
- Ammunition, running dry and casings (`ammo`, `when_empty`, `casing`).
- Shots: pellets, close range, tracers, cover-smashing hits, bursts, gibs, armor hits (`pellets`, `heavy_hits`).
- Quiet shots and night sights (`suppressed`, `reveal_chance`, `night_sight`).
- The role the game's SMG and LMG checks see (`counts_as = "smg"`), and a second round it fires, such as a rifle grenade (`fires`).
- Firing prone, close combat, vehicle damage, a held buff, and a [resource](#resources) cost per shot (`prone`, `melee_damage`, `vehicle_damage`, `buff`, `cost`).
- Weapons of another era: swords that are never fired and charge, slow reloads, smoke at the muzzle, volleys (`ranged`, `charge`, `reload_time`, `muzzle_smoke`, `volley_stagger`).

**What it doesn't reach:**
- A weapon's numbers (damage, range, accuracy, rate of fire, magazine): a faction's [`[[weapons]]`](#weapons-weapons).
- Who carries it: [weapon pools](#loot-and-weapon-pools) and a faction's [classes](#classes-classesslot-allied-side).
- Grenades and explosive rounds: [ordnance](#ordnance).
- A vehicle's guns: [vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns).

**Modes.** Every [game mode](#game-modes).

## Weapon behaviour: `[weapon_kinds]`

The game ties some behavior to a weapon's class or tag. AT rifles fire a set number of shots and are dropped when empty, only the Boys rifle smashes cover, and only the Sten Mk VI fires quietly.

A `based_on` copy keeps its base's class, so a copy of an AT rifle still fires a set number of shots. Its tag is new, so it loses what the game ties to the tag.

Behavior keys set any of this on any weapon. A **kind** is a named set of keys that weapons share:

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

A kind is `[weapon_kinds.<name>]` (letters, digits and underscores), taken with `kind = "<name>"`. The game has none of its own. Keys go on a kind, a weapon or both; the weapon's own win.

`like` (kinds only) copies a game weapon's behavior: `"boysRifle"` all of the Boys rifle's, `"stenMKVI"` the quiet shots, `"shotgun"` the spread and close range. It copies everything [`QM.Weapons.game`](#weapon-behaviour-qmweapons) lists, so a kind with `like = "m1"` also gives an SMG a rifle's casing and role. Leave `like` out to change only the keys you set.

An AT rifle is a weapon based on `boysRifle` or `pz39`, or with `class = "atRifle"`.

| Key | Values | Meaning | Unset (the game's behavior) |
|---|---|---|---|
| `ammo` | `"magazine"`, `"charges"` | Where shots come from: the magazine, or the shots an AT rifle's loot came with. | charges for AT rifles |
| `when_empty` | `"reload"`, `"switch_back"` | Reload, or switch back to the gun he had before readying an AT rifle (reload if none). | the one that goes with `ammo` when that is set; else switch back for AT rifles |
| `casing` | `"shell"`, `"small_shell"`, `"big_shell"`, `"shotgun_shell"`, `"none"`, or [your own](#what-a-shot-looks-like-beam-tracer-casing) | The casing each shot drops. | small for SMGs, big for AT rifles, the shotgun's own |
| `pellets` | `true`, `false` | Shotgun spread: a miss leaves four tracers in place of one. | on for the shotgun |
| `close_range` | `true`, `false` | Shotgun range: more accuracy and damage up close, less far away. | on for the shotgun |
| `tracer` | `"normal"`, `"red"`, `"armor_piercing"`, `"incendiary"`, `"heavy"`, `"none"`, or [your own](#what-a-shot-looks-like-beam-tracer-casing) | The tracer a miss leaves; a soldier's special rounds keep theirs. | heavy for AT rifles |
| `miss_morale` | `true`, `false` | Three misses in four shake the target's morale again, unless the shooter has special rounds. | on for AT rifles |
| `breaks_trees` | `true`, `false` | A miss that hits a tree breaks it. | on for AT rifles |
| `heavy_hits` | `true`, `false` | A shot stopped by cover that shields from one side, such as a fence, smashes it. One miss in four also bursts by the target. | on for the Boys rifle |
| `vehicle_burst` | an explosion, or `"none"` | The explosion that one miss in four sets off by the target, with or without `heavy_hits`. | `flakExplosion` for the Boys rifle and with `heavy_hits`, `pzExplosion` for the PzB 39 |
| `gibs` | `true`, `false` | A hit that no cover or save stops kills and gibs an Axis soldier. For an Allied one the chance is (difficulty + 1) in 10. | on for AT rifles |
| `armor_hit` | `true`, `false` | A hit on armor plays the AT rifle's hit sound and flash, and does its damage (see `vehicle_damage`). | on for AT rifles |
| `suppressed` | `true`, `false` | Firing may keep the stealth or camo buff: each shot rolls to give the shooter away. | on for the Sten Mk VI |
| `reveal_chance` | 0 to 100 | With `suppressed`: the percent chance, per enemy who can see the shooter, that a shot gives him away. | 5 |
| `noise` | 0 to 20000 | How far in pixels its shots are heard by soldiers who [listen](#plans-and-patrols). Needs `ai_orders`. | as far as they hear; 150 with `suppressed` |
| `counts_as` | `"smg"`, `"lmg"`, `"rifle"` | The role the game's checks see. | the weapon's class |
| `night_sight` | `true`, `false` | The IR StG 44's sight, through smoke and at night. | on for the IR StG 44 |
| `fires` | an `[[ordnance]]` id | Each shot leaves as that ordnance, aimed at the target with spread by the shooter's skill. It goes no farther than the ordnance's `range`. | bullets |
| `fires_chance` | 0 to 100 | With `fires`: the percent of shots that leave as the ordnance; the rest are bullets. | every shot |
| `fires_ammo` | 1 or more | With `fires`: the ordnance's own rounds, apart from the magazine, refilled each battle. A battle resumed from a save goes on with those left. | the magazine is the ordnance |
| `prone` | `true`, `false` | He lies down to fire it, as with a bipod. The game lays him down with a picked-up AT rifle he has readied; `false` keeps him standing with it. | on with a bipod set up, or a picked-up AT rifle he has readied |
| `vehicle_damage` | `{ armor_1 = [10, 40], puma = [5, 15] }` | A hit's damage to a vehicle by armor level (`armor_0` to `armor_2`), tag or [variant](#variants-vehicle_variants) id. The most specific wins. | AT rifles and `armor_hit`: 1 to 50 against armor 1, else 1 to 10; other weapons none |
| `melee_damage` | a number, or `[min, max]` | Added to his hand-to-hand damage roll (a bayonet, a knife, a shovel); below 0 is a penalty. | 0 |
| `melee_skill` | a number | Added to his hand-to-hand attack roll, out of 100 (the commando gets +10). | 0 |
| `melee_defense` | a number | Added to his roll to fend off a hand-to-hand attack (a shield, a long weapon). | 0 |
| `pose` | a table | How a soldier with the weapon is drawn, state by state ([below](#how-a-soldier-holds-it-pose)). | the game's |
| `ranged` | `true`, `false` | `false`: a hand-to-hand weapon, never aimed or fired ([below](#weapons-of-another-era)). | `true` |
| `charge` | `true`, `false` | With `ranged = false`: he runs at the enemy he would have fired at. | off |
| `reload_time` | 0.1 to 120 | Seconds a reload takes. | 5.7 for every gun |
| `muzzle_smoke` | 0 to 30 | Seconds each shot's smoke hangs in front of the muzzle, blocking sight. | none |
| `volley_stagger` | 0 to 10 | Makes it a volley weapon: the seconds an ability's `volley` spreads its shots over. | not a volley weapon |
| `beam` | a table | A line from the muzzle to where each shot ended ([below](#what-a-shot-looks-like-beam-tracer-casing)). | none |
| `obstruction` | 0 to 5 | Times what soldiers of his side within 20 pixels take off his aim. The game takes 25 points off the chance to hit for each of them, though its text says 5%. 0: nothing, and no text. A mortar man's check for room stays the game's. | 1 |
| `buff` | a buff's name, or a table | A [buff](#buffs-buffs) he has while holding it: cover penetration, accuracy, slower movement. | none |
| `cost` | `{ rounds = 1 }` | Paid from his [resources](#resources-resources) per round fired. Short of it, he doesn't fire. | none |

`[min, max]` rolls a whole number in that range. The keys work on both sides.

More on some of the keys:

- `ammo`: `"magazine"` uses the weapon's `ammo` and `maxAmmo`, and he reloads. `"charges"` shows "N shots left" and has no reloading. It is for AT rifles only.
- `when_empty`: with only `ammo` set, a magazine reloads and charges switch back.
- `close_range`: accuracy gets +50 under 200 and +25 under 300, and is halved from 500. Damage is doubled under 200, halved from 400 and quartered from 600.
- `miss_morale`: the game's own code for this does nothing. With `weapon_kinds` it works.
- `vehicle_burst`: a game explosion by its short name or tag ([the list](#ordnance-ordnance-and-explosions)), or one of your `[[explosions]]`.
- `counts_as`: SMGs get accuracy up close and a small casing. LMGs lose accuracy at long range and can have an assistant gunner. The key also decides the AI's squad role.
- `night_sight`: he sees through smoke, keeps his range at night, and finds hidden enemies and hidden vehicles. A gunner doesn't find hidden enemies with it. Standing still, he spots ambushes.
- `fires`: thrown ordnance is lobbed, and with `impact = true` it goes off where it lands. Ordnance with `kind = "rifle"` or `"launcher"` flies flat.
- `fires_ammo`: each ordnance shot uses one round and shows the count. With none left the gun fires bullets.
- `vehicle_damage`: it replaces the damage roll of an AT rifle or of `armor_hit`. Any other weapon that has it hurts vehicles too, with metal chunks (a heavy machine gun, an autocannon). A `fires` shot uses its explosion instead.
- `cost`: when he is short, it is as if his gun weren't ready. A soldier without the resource fires free.

**Shots at vehicles.** Some keys act on shots at soldiers only: `pellets`, `close_range`, `tracer`, `miss_morale`, `breaks_trees`, `heavy_hits`, `vehicle_burst` and `gibs`. A miss at a vehicle leaves the game's usual tracer and never bursts. A shot at a vehicle always ends stealth, `suppressed` or not.

Against armor 0 and 1, about one hit in four goes for the driver, the gunner or a passenger. When it kills one, the vehicle takes no damage.

A picked-up AT rifle he has readied does extra damage on top of its roll or your `vehicle_damage`: up to 20 against armor 0 and 1 (up to 6 on some, such as the Greyhound), and up to 2 against armor 2.

The keys need `weapon_kinds` in `qm_features`, except these:

| Keys | Feature |
|---|---|
| `heavy_hits`, `suppressed`, `reveal_chance` | `weapon_traits` |
| `prone` | `weapon_prone` |
| `melee_damage`, `melee_skill`, `melee_defense` | `weapon_melee` |
| `vehicle_damage` | `vehicle_damage` |
| `buff` | `buffs` |
| `cost` | `resources` |
| `noise` | `ai_orders` |
| `pose` | `weapon_poses` |
| `ranged`, `charge`, `reload_time`, `muzzle_smoke`, `volley_stagger` | `era_weapons` |
| `beam`, and a tracer or casing of your own | `weapon_looks` |
| `obstruction` | `obstruction` |

`fires` needs `ordnance` as well. A `[weapon_kinds]` table needs `weapon_kinds` whatever is in it, and so does `replaces_pickup`. Lua sets the same keys with [`QM.Weapons`](#weapon-behaviour-qmweapons).

Game files: `includes/urb_engine.lua` (`weaponFiring`, `smallArmMiss`, `stenStealth`, `soldierHit`, `bulletHitMetal`), `includes/ai.lua` (`weaponFiring2`).

Template: [`faction-weapon-kinds`](#starting-from-a-template).

### What a shot looks like: `beam`, `tracer`, `casing`

```toml
[weapon_kinds.flare_rifle]
beam = { colour = [255, 70, 40], width = 2, time = 0.15, glow = true }

[weapon_kinds.green_tracer]
tracer = { colour = [90, 255, 90], scale = 2 }
casing = { image = "weapons/example_case.png", scale = 0.5 }
```

| Key | Meaning |
|---|---|
| `beam` | A line from the muzzle to the target on a hit, and past him on a miss, until a wall, a tree or a rock stops it. `colour` (`[r, g, b]`, each 0 to 255; white), `width` in pixels (2), `time` in seconds to fade (0.12), `glow` (off). A weapon with a beam leaves no tracer unless it sets one. |
| `tracer` | What a miss leaves: a name, or `image` (a file in the mod, pointing up), `scale` and `colour`. With `colour` alone, a thin line. |
| `casing` | What drops out of the gun: a name, or `image` and `scale`. |

For the game's own guns on a vehicle, set them on the [vehicle](#vehicle-numbers-vehicles): `machine_gun = { beam, tracer, casing, muzzle }` for its machine guns and `main_gun = { beam, muzzle }` for its cannon. A [turret's](#turrets-on-a-vehicle) `gun` takes `beam`, `tracer` and `casing` beside its other keys. `muzzle` is `[x, y]` as for `fires`. Ordnance flies as its own sprite, so a weapon's `fires` shots have none of these. In Lua, `image` can also be an image or the name of one. Needs `weapon_looks` in `qm_features`.

Game files: `includes/urb_engine.lua` (`smallArmMiss`, `soldierMissed2`, `vehicleMainGunExplo`, `vehicleTracer`), `includes/particlesSystem.lua` (`addParticle`).

### Launchers and pick-ups

A weapon that `fires` ordnance is a launcher. `replaces_pickup` puts a new weapon in place of the game's AT rifle loot:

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

A launcher round with [`guided`](#guided-rounds-guided) goes for what the soldier shot at. A faction's [drones](#drones-loiter) (`kind = "loiter"`) and [aircraft](#aircraft-that-land-lands) (`kind = "lands"`) are called in by its abilities, conditions and class skills; an aircraft brings soldiers of the faction's side.

`replaces_pickup` is `"boysRifle"` or `"pz39"`. A soldier of the faction's side who picks up that AT rifle gets this weapon, with the loot's shots. With `ammo = "magazine"` he reloads it lying down. Set `when_empty = "switch_back"` too for him to go back to his own gun when it is empty.

The loot item, the rifle on his back and its text stay the game's. Change them in `[sprites]` and `[text]` (`loot_boysRifle`, `pack_boysRifle`, `lootText_boysRifle`).

A weapon based on `boysRifle` or `pz39` keeps the AT rifle's charges, tracer, gibs and damage by its class. The Boys rifle's cover smashing and either one's burst need a kind `like` it.

Game files: `includes/urb_engine.lua` (`aiLootage`, `lootClickButton`), `includes/mnb2.lua` (`dropExtraLoot`), `main.lua` (`loot_boysRifle`, `pack_boysRifle`).

### A grenade launcher on a gun

With `fires_chance` and `fires_ammo`, a gun fires bullets and now and then the ordnance, from a few rounds of its own:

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

The game rolls hand-to-hand combat in three steps: the attacker's skill (out of 100) to land the blow, the defender's skill (out of 100) to fend it off, then the attacker's damage. The melee keys add to these rolls. Trench mode doubles both skills, `melee_skill` and `melee_defense` included.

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

A heavy weapon can take a penalty (`melee_damage = -5`), and `melee_defense` makes its holder harder to hit (a shield, a pike). The keys stack with the game's own bonuses (the class's `hth_damage`, the commando's +10).

Game files: `includes/urb_engine.lua` (`cqc`).

### How a soldier holds it: `pose`

The game draws every weapon the same way in a given state. In hand-to-hand combat it is a rifle butt swung from the side. `pose` changes the picture for one weapon or kind, here to a stab straight ahead:

```toml
[weapon_kinds.bayonet.pose]
name = "thrust"                                # frames of his own, when his unit has them
attack1 = { view = "top", forward = -8 }       # drawn back as he winds up
attack2 = { view = "top", forward = 16 }       # the stab
attack3 = { view = "top", forward = 16 }
attack4 = { view = "top", forward = -8 }
```

| Key | Meaning |
|---|---|
| `name` | One word. Frames named `<name>_<frame>` (`thrust_attack1.png`) are drawn in place of his usual ones while he holds the weapon. |
| a state | How the weapon is held in that state. One left out is the game's. |

The frames `name` picks come from his [unit's](#unit-art-unitsunit), [variant's or class look's](#art-variants-and-class-looks) art. Any frame can have one, and a unit without them keeps its own. The pose's `attack2` also serves for `attack3`, and its `attack1` for `attack4`, so a stab takes two pictures.

| In a state | Meaning |
|---|---|
| `view` | `top` (the weapon's image from above), `side` (the one in menus) or `none`. The game's for that state unless set. A weapon with only one of the images shows that one. |
| `angle` | Degrees clockwise from straight ahead (0). |
| `forward`, `side` | Pixels ahead of him and to his right (0, below 0 the other way). |
| `scale` | Its size, times the game's for that view (1). |

The states are `idle`, `aim`, `fire`, `proneAim`, `proneFire`, `pinned`, `pinCover`, `reload1` to `reload10`, `unjam1`, `unjam2`, `attack1` to `attack4`, `parry`, `fragThrow1` to `fragThrow3`, `flare1` to `flare3`, `call`, `observe`, `smoking`, `analyze`, `brief` and `jagerMove`.

A pose is only a picture: how long each state lasts and what a hit does stay the game's and the weapon's. In Lua, `pose` goes in [`QM.Weapons`](#weapon-behaviour-qmweapons) like the other keys. Needs `weapon_poses` in `qm_features`, with `weapon_kinds`.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/ai.lua` (`infantryUpdate`).

### Weapons of another era

Swords, bows, muskets and cannon are made from these keys, an [impact explosion](#impact-explosions-arrows-and-round-shot) and an ability's `volley`:

```toml
[weapon_kinds.blade]
like = "m1"
ranged = false                     # never aimed or fired
charge = true                      # he runs at the enemy instead
melee_damage = [20, 60]

[[weapons]]
tag = "example_sabre"
based_on = "m1"
name = "Example Sabre"
kind = "blade"
casing = "none"

[[weapons]]
tag = "example_musket"
based_on = "springfield"
name = "Example Musket"
stats = { ammo = 1, maxAmmo = 1 }
casing = "none"
reload_time = 20                   # twenty seconds to load
muzzle_smoke = 4                   # its smoke hangs four seconds
volley_stagger = 1.5               # a volley's shots spread over a second and a half

[abilities.fire_by_rank]
name = "Fire by rank"
text = "Every musket fires at once."
volley = { weapons = ["example_musket"] }
cooldown = 600
```

**Hand-to-hand weapons.** A soldier with a `ranged = false` weapon never fires or aims it, and leaves vehicles alone. Within 30 pixels of his target the game's hand-to-hand runs as for any soldier, with the [melee keys](#close-combat-bayonets-knives-shields). Beyond that he still throws grenades and uses launchers.

The game stops a German soldier for three seconds as he takes aim. One with a hand-to-hand weapon doesn't stop and walks his path on, while an Allied one holds his place. With `charge = true` he runs at the enemy he would have fired at, as the game's zombies do, and he looks again as he goes.

**Reloads.** The game's reload is ten steps that take 5.7 seconds for every gun, after the last round in the magazine. `reload_time` scales all ten.

**Muzzle smoke.** Each shot puts a small cloud 24 pixels in front of the muzzle for `muzzle_smoke` seconds. It blocks sight as a smoke grenade's does. A shot by a cloud still hanging there thickens it, so a line of muskets keeps one bank of smoke. There are never more than 48 clouds at once.

**Volleys.** An [ability](#commander-abilities-abilities) with `volley` makes every Allied soldier with a volley weapon (one with `volley_stagger`) fire, those the player doesn't control included. Each fires at the nearest enemy he can see within four times his weapon's range.

`volley = { weapons = ["example_musket"] }` takes those weapons instead, and its `stagger` spreads the shots where the weapons have no `volley_stagger`. The first shot goes at once and the last after the stagger.

Each shot is the game's own, so it can miss, costs a round, and starts a reload when the magazine is empty. A soldier reloading or with nobody in sight doesn't fire. When no one can, the ability isn't used. `QM.Weapons.volley` fires one from Lua.

**Bows and cannon.** A bow is a weapon whose [`fires`](#weapon-behaviour-weapon_kinds) is an arrow: a thrown [`[[ordnance]]`](#ordnance-ordnance-and-explosions) with `impact = true` and an impact explosion. A cannon fires a flat (`kind = "launcher"`) round whose explosion has `solid_shot`.

The keys work on both sides and need `era_weapons` in `qm_features`. A mod that only sets them from Lua lists it too, for the hooks.

Game files: `includes/ai.lua` (`combatDecision`, `infantryUpdate`), `includes/urb_engine.lua` (`infantryVsInfantry`, `weaponFiring`, `removeSmokeLos`).

Template: [`faction-era-weapons`](#starting-from-a-template).

## Weapons in `qm.toml`: `[[weapons]]`

A mod that isn't a faction makes its own weapons, or changes the game's, with a faction's [`[[weapons]]`](#weapons-weapons) keys:

```toml
[weapon_kinds.example_beam]
beam = { colour = [255, 70, 40], width = 2, time = 0.15, glow = true }
casing = "none"
obstruction = 0                    # nobody gets in each other's way

[[weapons]]
tag = "example_beam_rifle"
based_on = "m1"
name = "Example Beam Rifle"
top_sprite = "weapons/example_beam_rifle_top.png"
side_sprite = "weapons/example_beam_rifle_side.png"
kind = "example_beam"
stats = { ammo = 20, maxAmmo = 20, damage = 45 }
pools = ["allied"]                 # handed out as the game's guns are
```

`[weapon_kinds]` works as [above](#weapon-behaviour-weapon_kinds). `reskin = "m1"` in place of `tag` and `based_on` changes the game's weapon for everyone. `replaces_pickup` stays a faction's. The new tag can be given wherever a weapon's tag can: a unit in [`[[waves]]`](#the-enemys-waves-waves), [pools](#loot-and-weapon-pools), the game's `weaponCreator(soldier.weapon, tag)`. A save made with the mod gets the `based_on` weapon back once the mod is off.

From Lua, `QM.Weapons.define(tag, keys)` makes one: `based_on`, `name`, `description`, `stats`, `pools`, `top` and `side` (images or image names), `sound` (a game sound's name, a sound or a list of them), `sound_most`, `mag`, and any behavior key. Name the `based_on` weapon under [`save_content`](#modjson) in `mod.json` then. Needs `weapon_tables` in `qm_features`.

Template: [`weapon-behaviour`](#starting-from-a-template).

## Weapon behaviour: `QM.Weapons`

The keys of a faction's [weapon behaviour](#weapon-behaviour-weapon_kinds), set from Lua for any weapon tag:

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
| `QM.Weapons.kind(name, keys)` | Names a set of keys and returns them. `like = "<game weapon>"` starts from that weapon's behavior. |
| `QM.Weapons.set(tag, keys)` | Sets the behavior of every weapon with that tag and returns the resulting keys. `kind` and `like` work too, with its own keys on top. |
| `QM.Weapons.get(tag)` | A copy of a tag's keys, or nil. |
| `QM.Weapons.clear(tag)` | Back to the game's behavior. |
| `QM.Weapons.game(tag)` | What `like` copies: the keys the game decides for that weapon. They are those from `ammo` to `night_sight` in the [table of keys](#weapon-behaviour-weapon_kinds), without `noise`. |
| `QM.Weapons.rounds(weapon)` | The `fires_ammo` rounds a soldier's `weapon` table has left this battle, or nil. |
| `QM.Weapons.roll(dice)` | Rolls a number or `{ min, max }` as the keys do. |
| `QM.Weapons.volley(opts)` | Fires a [volley](#weapons-of-another-era) now and returns how many soldiers fire. Needs `era_weapons`. |

**Kinds from Lua.** Kind names are shared by all mods, so prefix yours (`example_mod_heavy`). Call `QM.Weapons.kind` before the weapons that take the kind: changing it later doesn't change them. A faction's `[weapon_kinds]` aren't among them. When `QM.Weapons.set` gets both `kind` and `like`, `like` wins over the kind.

**Setting a tag again** with `QM.Weapons.set` replaces its behavior. If another mod set it, a warning names both mods.

**Volley options.** `QM.Weapons.volley` takes `weapons` (tags; every volley weapon unless set), `stagger` (seconds, where a weapon has no `volley_stagger`) and `side` (`"allied"` unless set). `who` picks the soldiers: one, a list, `{ side, unit, class }` or a `function(soldier)`. `x`, `y` and `radius` pick those near a spot. With `who` or a spot any gun fires, of either side, unless `weapons` or `side` says otherwise. `at` is the one enemy to fire at.

Behavior belongs to the tag and is read at each check, so it follows the gun in a soldier's hands, after a swap or a load. An unknown key or value is left out with a log line, but numbers aren't held to the table's ranges. `fires` names a `QM.Ordnance` id. `vehicle_burst` names a game explosion, by its short name or tag, or a `QM.Explosions` id.

Needs `weapon_kinds` in `qm_features`, which also adds the hooks that read the behavior.

Template: [`weapon-behaviour`](#starting-from-a-template).

---

# Loot and weapon pools

What the game draws at random: `[pools]` in `qm.toml` or a faction, and `QM.Pools` from Lua. A faction's new weapons can also join pools with their own [`pools`](#weapons-weapons) key.

**What they reach:**
- Eight weapon lists, one game function each: `getRandomAlliedGun`, `getRandomAlliedSniper`, `getRandomGruntGun`, `getRandomParaGun`, `getRandomResistanceGun`, `getRandomSMG`, `getRandomGermGun` and `getRandomGermCrewGun`. They arm randomly equipped soldiers and reinforcements, and loot.
- Three item lists. `lootTable` is the random loot of supply depots, wrecked supply vehicles and the loot ribbons (a dead enemy drops what he carried). `ammoLoot` is the special ammunition an ammo drop becomes. `supplyLoot` is what supply crates, cargo crates, presents and Weasel deliveries hold.

**What they don't reach:**
- A weapon the game's code names outright, such as a class's own. A faction's [classes](#classes-classesslot-allied-side) change that, and [`[spawn_swap]`](#swapping-a-weapon-everywhere-spawn_swap) replaces a weapon everywhere.
- Your own supply drop's contents: its ordnance's `contents` ([fire support](#fire-support)).
- The game's other lists (`getRandomRifle`, `getRandomLMG`, `getRandomCarbine`, `getRandomTier1` to `3`, `getRandomAll`), used by Trench mode's random-weapon units.

**Modes.** Every [game mode](#game-modes), wherever the game draws from the lists. In Trench mode, that is its random-SMG units, sniper teams, paratroopers dropped by plane, supply crates and the guns in cargo crates.

## Pools: `[pools]`

Loot and reinforcement weapons come from these pools:

| Pool | What the game draws from it |
|---|---|
| `allied` | Guns in cargo crates, presents and Weasel deliveries; what an Axis soldier takes from a cargo crate or Weasel; the Allied infantry of Mazocore. |
| `allied_sniper` | Trench mode's sniper teams. |
| `grunt` | Grunts who come as reinforcements, the supply man and the new lieutenant. |
| `para`, `resistance` | Paratroopers; French fighters. |
| `smg` | Trench mode's random-SMG units. |
| `axis` | Guns in German weapon crates, and what Axis soldiers take from a supply depot or an SdKfz 2. The weapons they arrive with do not come from it. |
| `axis_crew` | Nothing: the game never draws from it. |

Outside the Campaign and Mazocore, an Axis soldier at a supply depot takes from `allied`.

Add and remove weapons by tag:

```toml
[pools.grunt]
add = ["stenMKVI"]
remove = ["springfield"]
```

An added weapon comes up as often as any other in the pool.

Three pools hold items: `loot` (`lootTable`), `ammo_loot` (`ammoLoot`, what a `loot_ammo` drop becomes) and `supply` (`supplyLoot`). Their entries are the game's item names, such as `loot_medPack` and `loot_contactFrag`. A gun is `side_<gun tag>`; a bare gun tag has no image and is left out.

The game keeps a separate supply list for each kind of crate, and an edit to `supply` changes them all. Cargo crates (dropped by parachute), presents and Weasels also give a gun from `allied` now and then, whatever `supply` holds.

Every pool also takes `weights` and `only`:

```toml
[pools.loot]
remove = ["loot_contactFrag"]          # no contact grenades in random loot
weights = { loot_medPack = 3 }         # med packs three times as often as one entry

[pools.supply]
only = ["loot_medPack", "loot_ration", "loot_ammo"]   # the whole list, in place of the game's
```

| Key | Meaning |
|---|---|
| `add` | Entries that join the pool. One already in it, or added by two mods, comes up twice as often. |
| `remove` | The game's entries taken out. Entries from `only` or `add` stay. |
| `weights` | `entry = n`: the entry is in the pool `n` times; `0` takes it out. |
| `only` | The whole pool, replacing the game's; `add` and `weights` still apply. A weapon pool with `only` or `weights` draws from its own list alone. |

Edits from every mod add up in load order. A later `only` replaces an earlier one, and a later weight for an entry replaces the earlier weight. A pool left with nothing in it keeps the game's list.

Needs `item_pools` in `qm_features` (not for a faction's weapon pools with only `add` and `remove`).

Game files: `includes/urb_engine.lua` (`getRandomAlliedGun`, `getRandomGermGun`, `createLoot`, `cargoCratezButton`), `main.lua` (`lootTable`, `ammoLoot`), `includes/trench.lua` (`trenchWeaponCreator`).

Lua: [`QM.Pools`](#pools-qmpools). Template: [`faction-weapons`](#starting-from-a-template).

## Pools: `QM.Pools`

[`[pools]`](#pools-pools) from Lua:

```lua
QM.Pools.edit("loot", { remove = { "loot_contactFrag" }, weights = { loot_medPack = 3 } })
QM.Pools.edit("grunt", { add = { "example_smg" } })
local item = QM.Pools.draw("supply")      -- one entry, drawn as the game would
```

| Function | Does |
|---|---|
| `QM.Pools.edit(name, edit)` | Changes a pool with `add`, `remove`, `weights` and `only`, as in `[pools]`. Calls add up; `only` replaces an earlier `only`. Returns false for a name that is not a pool. |
| `QM.Pools.get(name)` | The pool now, each entry as often as it comes up. An item pool holds the game's entries only once the game has made its list. |
| `QM.Pools.draw(name)` | One entry, drawn as the game would. |
| `QM.Pools.clear(name)` | Takes back every mod's edits to the pool, so it is the game's again. |

The game makes the `supply` list each time a crate is opened, so `QM.Pools.get("supply")` gives the list of the last one opened.

A weapon pool is one of the game's draw functions (`getRandomGruntGun` ...), wrapped at its first edit. Edit weapon pools after the game's files load: an earlier edit does not take hold, and the log says so.

Needs `item_pools` in `qm_features`.

---

# Ordnance

Grenades and their explosions: `[[ordnance]]` and `[[explosions]]` in `qm.toml`, and `QM.Ordnance` from Lua. The same entries with another `kind` are [fire support](#fire-support) and [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft).

**What it reaches:**
- Your own hand grenades, rifle grenades and launcher rounds, with their explosions (`kind = "thrown"`, `"rifle"`, `"launcher"`).
- Stand-ins for the game's (`replaces`): every grenade it throws, the rifle grenade, mortar round, artillery shell, bomb, strafing run and supply drop.
- An explosion's blast, walls, vehicle damage, scatter, and your own code when it goes off (`frag_radius`, `wall_pass`, `scatter`, `vehicle_damage`, `on_blast`).
- Either side (`sides`), and a [class skill](#skills-skills) or [commander ability](#commander-abilities) that uses it.

**What it doesn't reach:**
- The game's other explosions: bazooka, Panzerfaust and Panzerschreck rockets, tank shells, mines, exploding vehicles, and the Wespe's, Priest's, howitzers' and heavy mortar's shells. `replaces` takes only the names in its table.
- Bullets: [weapon behaviour](#weapon-behaviour).
- When a soldier throws: the game's AI decides that.

**Modes.** What soldiers throw and fire on their own, and `replaces`: every [game mode](#game-modes). Ordnance on class skills: the Campaign and Mazocore. On battle conditions: the Campaign. On commander abilities: the Campaign; in Mazocore, a game ability you changed works as a field command.

## Ordnance: `[[ordnance]]` and `[[explosions]]`

Each entry has its explosion and who uses it:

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
| `id` | The entry's name in this mod: lowercase letters, digits and underscores. Required, except on a faction's [reskin](#reskinning-the-games-grenades). |
| `kind` | What it is: `"thrown"` (default) or one of the kinds listed below. |
| `sprite` | The image it flies as. Required for thrown, rifle and launcher rounds, drones and aircraft. A mortar round, shell or bomb shows only its blast; a drop's sprite is its parachute (the game's unless set). |
| `explosion` | An `[[explosions]]` id of this mod, a game explosion (by a short name or tag, listed below) or a game grenade effect. Unset, the kind's own. |
| `range` | The farthest it is thrown or fired: 1000 for thrown, rifle and launcher rounds; no limit for other kinds. The Slugger perk throws a grenade 15% farther. |
| `cooldown` | Seconds until its skill is ready again. Unset, the kind's own. |
| `tension` | Thrown, rifle or launcher round: the battle's tension after the blast. Unset, 40 for a thrown grenade, as the game's frag, and 30 for the others, as any explosion. |
| `spin` | Thrown: how fast it turns in flight (the frag: 0.1 to 1, at random). `0` keeps it pointing where thrown, like a stick grenade; draw the head at the bottom of the image (+Y leads, as in soldier and `top_` weapon images). |
| `speed` | Thrown, rifle or launcher round: flight speed. The frag flies at 500, the contact grenade at 600. Needs `ordnance_speed`. |
| `pose` | Launcher round: the soldier's frames as he shoulders and fires it, in place of the bazooka's: [Its own pose](#launchers). |
| `impact` | Thrown, `true`: an impact fuse. It goes off where it lands or hits a wall; without it, it bounces until its 4-second fuse ends. |
| `guided` | Thrown, rifle or launcher round that steers itself onto the enemy: [Guided rounds](#guided-rounds-guided). |
| `shots` | Rounds, shells or hits per firing: 6 for a mortar, 5 for artillery, 1 for an air strike. Drop: items in its crate (3). [Guided](#guided-rounds-guided) round: how many come when it is called in (1). |
| `spread` | Mortar, artillery or air strike: how far off each may land on each axis. 150 from the spot for a mortar, 100 for an air strike; for artillery, 250 from the shell before. |
| `delay` | Artillery, air strike or drop: seconds from the call until it starts. 6 to 15 at random; 6 to 25 for an air strike. |
| `interval` | Artillery or air strike: seconds between shells (unset, at random: see below) or hits (1/15). |
| `plane` | The plane image of an air strike or drop (the game's unless set). |
| `contents` | The game's loot names a drop's crate holds, such as `"loot_medPack"` (the game's mix unless set). |
| `skill` | `{ class = "<class>", slot = <n> }`: that class's skill `n` uses it. Class skills belong to the player's Allied soldiers. |
| `name`, `description` | Its skill's mouse-over text. |
| `replaces`, `sides` | What of the game's it stands in for, and for which sides: [below](#standing-in-for-the-games-replaces). |
| `vehicle_damage` | Its explosion's effect on each vehicle: [Against vehicles](#against-vehicles). |

The kinds, with the `explosion` and `cooldown` each has when unset:

| `kind` | What it is | `explosion` | `cooldown` |
|---|---|---|---|
| `"thrown"` | A hand grenade. | `frag` | 120 |
| `"rifle"` | A [rifle grenade](#rifle-grenades). | `rifle_grenade` | 180 |
| `"launcher"` | A [launcher round](#launchers), fired by a class skill like the bazooka. | `faust` (the bazooka rocket) | 300 |
| `"mortar"` | [Mortar rounds](#mortars-artillery-and-air-support). | `mortar` | 180 |
| `"artillery"` | [A barrage](#mortars-artillery-and-air-support). | `artillery` | 300 |
| `"airstrike"` | [An air strike](#mortars-artillery-and-air-support). | `bomb` | 240 |
| `"drop"` | [A supply drop](#mortars-artillery-and-air-support). | none | 300 |
| `"loiter"` | A [drone](#drones-loiter). | `frag` | 240 |
| `"lands"` | An [aircraft that lands](#aircraft-that-land-lands). | `bomb`, when it crashes | 300 |

More on some of the keys:

- `explosion`: the game's grenade effects are `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `molotov` (fire) and `blendkorper`. They work on every kind that explodes. Needs `ordnance_effects`.
- `speed`: keep `range` within reach of a slow round. A thrown grenade goes off 4 seconds after the throw wherever it is: at 500 it covers about 1500 in that time, at 300 about 700. A rifle or launcher round flies for 4 seconds at most, so it covers `speed` times 4, and is then gone without exploding.
- `delay`: an air strike's first hit and a drop's parachute come 2 seconds after it.
- `interval`: a barrage's first shell is fired one `interval` after `delay`, and each shell lands 5 seconds after it is fired. Unset, each shell is fired at 1 to 10 seconds times its number: the second 2 to 20 seconds after `delay`, the third 3 to 30, and so on.
- `skill`: slots 1 to 3 are the class's own skills, and their icon and text stay unless set. Slots 4 and up are new skills. A new one shows the blank button for a thrown or rifle grenade, and the game's matching icon for the other kinds; `sprite_icon = true` shows the ordnance's sprite. The table also takes `unlock`, `icon` and `backdrop`, as in [Skills](#skills-skills).

An off-map mortar mission for an [ability](#commander-abilities-abilities) or [condition](#battle-conditions-conditions) is `kind = "artillery"` with a mortar `explosion` and short `delay` and `interval`.

`[[explosions]]` start from a game explosion (`based_on`, default `frag`): they have its numbers and its sound, and change any of the numbers, each 0 or more:

| Key | What the game does with it |
|---|---|
| `blast_radius` | Kills every soldier within half of it, unless cover or a wall saves him. |
| `frag_radius`, `frag_damage` | Within `frag_radius`, a soldier takes up to `frag_damage`, less his damage resistance. Out to twice as far, he takes up to a third of it. |
| `at_radius`, `at_damage` | [Against vehicles](#against-vehicles). |
| `demo_radius` | Destroys buildings (most pillboxes survive), trees, fences, crates and other objects within twice this. |
| `stun_range`, `stun_time` | Stuns soldiers within `stun_range` for up to `stun_time` seconds. Experience and cover make it less likely. |
| `blast_damage` | The amount of smoke and fire drawn. It hurts no one. |
| `size`, `crater` | How big the explosion and its crater are drawn; `crater = 0` for none. |
| `morale_hit` | Only an [impact explosion](#impact-explosions-arrows-and-round-shot) uses it. |

Ten of the game's explosions have a short name: `frag`, `contact`, `at_grenade`, `rifle_grenade`, `mortar`, `faust`, `artillery`, `heavy_mortar`, `bomb` and `strafe`. The others go by the game's tag:

`atMineExplosion`, `b17Explosion`, `bangaloreExplosion`, `boatExplosion`, `boforExplosion`, `brestExplosion`, `fakeExplosion`, `faustExplosion2`, `fleigExplosion`, `goliathExplosion`, `greyExplosion`, `howitzerExplosion`, `leuchtGrenadeExplosion`, `medAPExplosion`, `pakExplosion`, `pantherExplosion`, `pantherWPExplosion`, `precisionExplosion`, `pumaExplosion`, `pzExplosion`, `rocketExplosion`, `shrekExplosion`, `snapExplosion`, `stuartExplosion`, `stugExplosion`, `stukaExplosion`, `tigerExplosion`, `tntExplosion`, `v1Explosion`.

`based_on`, `replaces`, an ordnance's `explosion` and a weapon's `vehicle_burst` take any of them. One of the second list needs `game_explosions` in `qm_features`.

```toml
[[explosions]]
id = "example_shell"
based_on = "pakExplosion"               # an anti-tank gun's shell: its numbers and its sound
at_damage = 200                         # the most it does to a vehicle (the game's: 300)
```

What a few of them do besides (the smoke of `pzExplosion` and `pantherWPExplosion`, the deep crater of `b17Explosion` and `v1Explosion`, the rocks `tntExplosion` clears) stays with the game's own. One `based_on` them has only the numbers and the sound.

`replaces` in place of `id` and `based_on` changes one of the game's own explosions, wherever the game makes it:

```toml
[[explosions]]
replaces = "tigerExplosion"             # the Tiger's own shell
frag_radius = 60                        # its fragments reach less far; every other number stays the game's
```

- The game uses some for several things: a burning car blows up as `frag`.
- An explosion `based_on` the one you changed still starts from the game's numbers.
- When two mods change the same number of one explosion, the later one in the load order wins.

`replaces` here needs `game_explosions` in `qm_features` too.

Two of the game's rules go by the explosion:

- Soldiers under the same roof as the blast are hurt only by `frag`, `rifle_grenade` and an explosion of your own based on either.
- Bridges break only from the game's own `mortar`, `artillery`, `bomb`, `stukaExplosion`, `howitzerExplosion`, `goliathExplosion`, `precisionExplosion`, `b17Explosion`, `v1Explosion` and `tntExplosion`, not from one based on them.

In Lua an entry is `<mod id>:<id>`; the mod's own abilities, conditions and ordnance use the plain id. An explosion of another mod's, or one registered in Lua, goes by that full id in TOML too. The launcher's checks and `qm lint` report an entry with an error, and the game then loads neither table.

Needs `ordnance_tables` in `qm_features`. In a `faction.toml` it needs `ordnance`, and `ordnance_replaces` for `replaces` or `sides`.

Lua makes the same ordnance with [`QM.Ordnance`](#ordnance-qmordnance).

Game files: `includes/urb_engine.lua` (`createExplosion`, `throwFrag`, `rifling`), `includes/particlesSystem.lua` (`particleUpdate`, `updateParticle`).

### Rifle grenades

`kind = "rifle"` makes a rifle grenade. A soldier fires it from a rifle that takes them (`rgCapable = 1`, see [Weapons](#weapons-weapons)), and it uses one of his rifle grenades. Like the game's, it flies flat towards the aimed spot and goes off where it lands or against a wall.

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
| `explosion` when unset | the frag's | the game's rifle grenade explosion |
| `cooldown` when unset | 120 | 180, as the game's rifle grenade skill |
| `tension` when unset | 40 | 30, as any explosion |
| Uses up | `uses` (`"frags"`) | one of the soldier's rifle grenades |
| `sound` | the throw (`"tossFrag"`) | when its skill is armed (`"rifleGrenadeEquip"`); the shot is the game's own |

`replaces = "rifle_grenade"` makes it [stand in](#standing-in-for-the-games-replaces) for the game's. `skill` puts it on any class skill or a [fourth skill](#class-skills-qmskills); the soldier still needs a rifle that takes rifle grenades.

Game files: `includes/urb_engine.lua` (`rifling`), `main.lua` (`love.mousereleased`).

### Launchers

`kind = "launcher"` is a launcher round (bazooka, recoilless rifle, disposable rocket). A class skill fires it as the engineer fires his bazooka: he shoulders it (`bazooka` frame), and the click fires it with the game's sound, flash and back-blast (`bazookaFired`).

The round flies flat with its own sprite, like a rifle grenade. It needs no rifle grenades or particular weapon. Without its own `scatter` it strays like the game's rocket, more with distance.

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

Unset, its `explosion` is the bazooka rocket (`faust`), its `cooldown` 300 and its `range` 1000.

**Its own pose.** Without a `pose`, the soldier shoulders the game's bazooka in his `bazooka` and `bazookaFired` frames. A `pose` is one word of letters and digits:

```toml
[[ordnance]]
id = "example_rocket"
kind = "launcher"
sprite = "grenades/example_rocket.png"
skill = { class = "engy", slot = 1 }
pose = "rocket"                         # drawn in rocket_bazooka and rocket_bazookaFired
```

He is then drawn in `<pose>_bazooka` and `<pose>_bazookaFired`: `rocket_bazooka.png` and `rocket_bazookaFired.png` in a unit's `folder`, or keys of its `frames`. They come from his class look, variant or unit, whichever has them first; with none, he shoulders the bazooka. The pose ends with the shot's frame or any other frame.

A faction gives the frames in [`[units.<unit>]`](#unit-art-unitsunit) and its variants, or draws them empty-handed with the launcher on top ([Held launchers](#held-launchers-launchers)). Any mod can give them in [`QM.Art`](#unit-art-qmart). `pose` on another kind is left out with a warning.

To count rounds, give the skill a `cost` in a [resource](#resources-resources) the class keeps, refilled from Lua or each battle. That is a faction's `[[skills]]` or Lua's `QM.Skills.set`, with `ordnance` and `cost = { rockets = 1 }`.

A weapon's [`fires`](#weapon-behaviour-weapon_kinds) can fire a launcher round too.

Game files: `includes/urb_engine.lua` (`zooking`, `backBlasting`), `includes/drawFiles.lua` (`drawState0`).

### Standing in for the game's: `replaces`

`replaces` takes one of these:

- a name from the table below;
- a list of names (`["frag", "loot_frag"]`);
- a table of name and side (`{ frag = "allied", contact_frag = "both" }`).

For a name or a list, `sides` (`"allied"`, `"axis"` or `"both"`) says whose. Unset, it is both, or in a faction the sides it holds. Those soldiers then use the entry wherever they would use the game's.

A thrown stand-in flies no farther than its `range`; the game still counts the throw and plays its sound. It takes nothing else from what it replaces: a contact grenade's or Molotov's stand-in bounces until its fuse ends unless it has `impact = true`.

| Name | The game's | Kinds that fit |
|---|---|---|
| `frag` | Each side's frag: the AI's, and on the Allied side the light infantry's second skill. | thrown |
| `loot_frag`, `contact_frag`, `at_grenade`, `molotov`, `blendkorper`, `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `flare`, `kitchen_sink` | Every other grenade the game throws: the AI's, the player's from loot, and for `smoke` the light infantry's first skill. | thrown (lobbed), or rifle (flies flat) |
| `rifle_grenade` | The rifle grenade, and on the Allied side the rifle class's second skill. | rifle |
| `mortar` | The mortar men's rounds, and on the Allied side the rifle class's third skill. | mortar |
| `artillery` | The side's barrages, and the Allied 105 half-track's shells. | artillery |
| `bombing`, `strafing` | The side's bombing runs, and every hit of its strafing runs. | airstrike |
| `supply_drop` | The Allies' cargo crates, dropped by parachute or lying by a glider, which then hold its `contents`. | drop |

`flare` is also the red flare and the Leuchtpistole's shot. Its stand-in marks nothing and calls no German barrage or jet.

One entry per name and side. A faction's own stand-in wins on its side whatever the load order; between two mods' `qm.toml`, the later one wins.

Game files: `includes/urb_engine.lua` (`throwFrag`, `throwLootFrag`, `alliedArtyIncoming`, `alliedBomb`), `includes/ai.lua`.

### Walls and scatter

A thrown grenade that meets the wall of a building bounces off, and a rifle grenade or launcher round goes off against it. Some get in: about a quarter at a concrete bunker or pillbox, four in ten at an earth bunker, and half at a wooden house, through a window. A round from a soldier inside passes the wall on its way out.

How far off the mark a throw lands, on each axis:

- A skill's throw: up to 1/8 of its distance; AT and contact grenades from loot, 1/6.
- The AI's frags, contact grenades, Molotovs and colored smoke: aimed at the mark.
- The AI's AT grenades, Blendkorper and plain smoke: up to 1/8 of the distance; AT grenades and Blendkorper against a vehicle, 1/10.

These keys change how a round meets a wall and how far off it lands:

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
| `wall_immune` | Seconds after the throw that it flies through walls (the game's, from inside a building: 0.3; a rifle grenade from inside: 0.4). Needs `ordnance_walls`. |
| `wall_pass` | Percent chance to enter a building through its wall where it would bounce or go off, on top of the game's own chance (above). Once inside, the walls bounce a thrown one back in. Needs `ordnance_walls`. |
| `wall_pass_range` | `[near, far]` from the thrower: full `wall_pass` up to `near`, falling to none at `far`. |
| `scatter` | How far off a throw lands, as a share of the distance on each axis, from 0 to 2: `0.125` is the game's skill throw, `0` on the mark. `[a, b]` runs from `a` at no experience to `b` at 100. Needs `ordnance_scatter`. |

- `wall_pass`: to hurt the soldiers under that roof, the entry needs the `frag` or `rifle_grenade` explosion, or one based on either.
- `scatter` on a stand-in is added to the game's own aim (above).
- `scatter` on a rifle grenade's skill replaces the game's aim by experience, but the game's rifle shot still strays by up to 1/20 of the distance.

Game files: `includes/particlesSystem.lua` (`particleUpdate`, `updateParticle`), `includes/urb_engine.lua` (`throwFrag`, `performFragToss`, `rifling`).

### Against vehicles

Inside an explosion's `at_radius`, a vehicle takes a roll up to its `at_damage`. One that survives may lose a part or a crewman, or catch fire. Outside `at_radius` but inside `frag_radius`, it takes up to half the `frag_damage`.

The Tiger and the Churchill turn half of the hits inside `at_radius` aside, unless a gun or a rocket hits them from behind, or a [top-attack round](#guided-rounds-guided) does. Howitzer shells, AT mines and precision strikes always get through.

`vehicle_damage` multiplies both rolls per vehicle:

```toml
[[ordnance]]
id = "example_rifle_grenade"
kind = "rifle"                          # fired from a rifle, as the game's rifle grenade
sprite = "grenades/example_rifle_grenade.png"
replaces = "rifle_grenade"              # soldiers fire it for rifle grenades
vehicle_damage = { armor_1 = 2, tiger = 0.5, default = 1.5 }   # twice against soft-skinned vehicles, half against the Tiger
```

A key is one of these:

- a vehicle tag (`sherman`, `tiger`, `puma` ...);
- a [vehicle variant](#variants-vehicle_variants) id;
- an armor level: `armor_1` soft-skinned, `armor_2` armored;
- `default`, for every other vehicle.

A variant wins over its tag, a tag over its armor level. With no entry and no `default` the roll is unchanged. Each roll is rounded to a whole number. `0` takes no health, but the hit still shows and can still damage a part or the crew.

It applies however the ordnance goes off: thrown, fired by a weapon's [`fires`](#weapon-behaviour-weapon_kinds), called in, or standing in with `replaces`. A drop has no explosion. Needs `ordnance_vehicle_damage`.

In Lua, an explosion in `player.explosions` has its ordnance's id as `qmOrdnance`.

Game files: `includes/urb_engine.lua` (`createExplosion`), `includes/vehicleEngine.lua` (`ATdirectHit`).

### Impact explosions: arrows and round shot

`impact = true` makes an explosion that only hurts the soldier it hits, of either side. It has no blast, smoke, sparks, fire or crater, and does nothing to vehicles or buildings.

```toml
[[explosions]]
id = "arrow_hit"
impact = true
frag_damage = 45                   # up to 45 to the soldier it lands on
frag_radius = 8                    # within 8 pixels of where it lands

[[explosions]]
id = "round_shot"
impact = true
solid_shot = true                  # every soldier along the ball's line
frag_damage = 120
frag_radius = 10
```

| Key | Meaning |
|---|---|
| `impact` | Only the soldier nearest where it lands, within `frag_radius` (8 unless set), takes `frag_damage` (the `based_on` explosion's unless set). The one who fired it is never hit. |
| `solid_shot` | With `impact`: hits every soldier within `frag_radius` of the line from the soldier who fired it to where it lands. Called in, with no one firing it, it hits only the nearest. |

- **Damage.** A hit is rolled as the game's fragments are: up to `frag_damage`, less his damage resistance. A soldier left at 10 health or less goes down.
- **Sight.** A soldier hit has to be in sight of the spot, or for solid shot of the gun, past walls and buildings. One on a rock is always in reach.
- **Men by the gun.** Solid shot passes the men within 30 pixels of the gun.
- **Morale and sound.** `morale_hit` shakes the ones hit (none unless set). The explosion makes a sound only if it has one of its own.

The other numbers do nothing on an impact explosion; `qm lint` warns. The [`explosion` event](#game-events-qmevents) still comes.

Needs `era_weapons` in `qm_features`. Lua's `QM.Explosions.register` takes both keys.

Templates: [`ordnance-tables`](#starting-from-a-template), [`faction-grenades`](#starting-from-a-template).

## Ordnance: `QM.Ordnance`

Register ordnance from a module. QuarterMaster gives it numbers of its own, so mods never clash, and adds the hooks it needs. The simplest is a grenade that flies like the frag, with its own sprite:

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

`QM.Ordnance.register` takes the keys of [`[[ordnance]]`](#ordnance-ordnance-and-explosions), including the [wall and scatter keys](#walls-and-scatter), [`vehicle_damage`](#against-vehicles), [`guided`](#guided-rounds-guided), and the keys of a [drone](#drones-loiter) and an [aircraft](#aircraft-that-land-lands), with these differences:

| Key | In Lua |
|---|---|
| `id` | Required. Start it with your mod id. |
| `sprite`, `icon`, `plane`, `wreck` | An image's name in the game, where TOML takes a file (an aircraft's `overlays` take one as `image`). A new image in `assets/sprites/` is named after its file. |
| `explosion` | An explosion you registered, a game one by its short name or tag (`"frag"` or `"mineExplosion"`), or a grenade effect (`"smoke"`). |
| `on_blast` | Instead of `explosion`: `function(x, y, particle)`, run where a thrown, rifle or launcher round lands. |
| `uses` | The soldier's field that a skill's throw, or a `frag` stand-in's, takes one from: `"frags"` unless set; `false` for nothing. |
| `sound`, `sounds` | The sound of the throw or call, by the game's name; with `sounds = 3`, one of `sound1` to `sound3`. Each kind has its own default. |
| `on_open` | A drop's `function(x, y, soldier)`, run when its crate is opened ([Air strikes and supply drops](#air-strikes-and-supply-drops)). |
| `sides` | `"both"` unless set. |

A grenade whose `sprite` names no image flies as the game's, and the log says so.

`register` returns the entry, with its `id`, `type` and `prompt` (the game's numbers for it). Two more functions do what `skill` and `replaces` do, at any time (from a faction's hooks, say):

- `QM.Ordnance.giveSkill(class, slot, ordnance, options)`. `options` is a table of `unlock`, `icon`, `backdrop`, `sprite_icon`, `name` and `description`.
- `QM.Ordnance.replace(name, side, ordnance)`. It returns false, with a log line, for an unknown name or a kind that doesn't fit. `QM.Ordnance.REPLACES` has the names as keys.

The QuarterMaster 2.2.0 keys and calls (`replaces_frag = "axis"` ..., `swapFrag`, `swapRifle`, `swapMortar`, `swapArtillery`, `swapBombing`, `swapStrafing`, `swapDrop`) still work.

`QM.Explosions.register` takes:

- `id`.
- `based_on`: a game explosion by its short name or tag, as in `[[explosions]]`.
- The `[[explosions]]` numbers in camel case: `atRadius`, `atDamage`, `blastRadius`, `blastDamage`, `fragRadius`, `fragDamage`, `demoRadius`, `moraleHit`, `stunRange`, `stunTime`, `size`, `crater`.
- `impact` and `solid_shot`.
- `sound`; with `sounds = 3`, one of `sound1` to `sound3`. Without `sounds` it is one sound.

`createExplosion("example_mod:blast", x, y)` sets one off from any of your code, like the game's own, and sends the `explosion` [event](#game-events-qmevents).

Needs `ordnance` in `qm_features`, which also adds the hooks. Some keys need their own feature, most of them for a hook of their own:

| Feature | For |
|---|---|
| `ordnance_replaces` | `replaces` |
| `ordnance_walls` | `wall_pass` |
| `ordnance_scatter` | `scatter` |
| `ordnance_speed` | `speed` |
| `ordnance_vehicle_damage` | `vehicle_damage` |
| `guided_ordnance` | `guided` |
| `loiter_ordnance` | a drone |
| `aircraft_ordnance` | an aircraft |
| `era_weapons` | an impact explosion |

Your code can steer grenades, drones and aircraft too:

| Function | Does |
|---|---|
| `QM.Ordnance.seek(x, y, radius, targets, side)` | Returns the nearest enemy soldier or vehicle (`targets` as in `guided`) within `radius` of a spot, for a soldier of `side`, or nil. |
| `QM.Ordnance.home(particle, x, y, turn_rate, dt)` | Called each frame, turns a flying grenade towards a spot by at most `turn_rate` degrees a second. |
| `QM.Ordnance.drones()` | Lists the drones in the air. |
| `QM.Ordnance.down(particle)` | Brings a drone down. A diver goes off where it falls. |
| `QM.Air.call(ordnance or id, x, y, side)` | Sends an aircraft to a spot and returns it. `side` defaults to `"allied"`. |
| `QM.Air.list()` | Lists the aircraft in the air: tables with `x`, `y`, `side`, `state` and `g`, the ordnance. |
| `QM.Air.down(aircraft)` | Brings an aircraft down. |

Template: [`custom-grenade`](#starting-from-a-template).

---

# Fire support

Mortars, artillery, air strikes and supply drops are [ordnance](#ordnance) with a `kind`. They are fired or called in on a spot, from `qm.toml` or Lua.

**What it reaches:**

- How many shots come, their spread, delay and sound, and the plane (`shots`, `spread`, `delay`, `plane`).
- Stand-ins for the game's mortar rounds, barrages, bombing, strafing and supply drops (`replaces`). An artillery stand-in also changes the shells of the 105 half-track, which is a commander ability, and a half-track upgrade in Classic.
- A class skill, commander ability or battle condition that calls one in.

**What it doesn't reach:**

- Classic's radio menu and its tactical point prices. `replaces` changes what those calls fire.
- The game's 81mm mortars and precision strike, its smoke, WP and air burst barrages, and the runs of the B-17, P-38 and Me 262.
- Drones, guided rounds and landing aircraft, which have [their own page](#guided-rounds-drones-and-aircraft).

**Modes.** `replaces` and `QM.Ordnance.callIn` work in every [game mode](#game-modes). Class skills work in the Campaign and Mazocore, commander abilities and battle conditions in the Campaign. A game ability you change also works as a Mazocore field command.

## Mortars, artillery and air support

None of these needs an image. A mortar round, shell or bomb shows only its blast. In this example:

- Both sides' mortars fire heavy rounds, the riflemen's third skill among them.
- Both sides' barrages land heavier shells.
- Radio operators get a bomber run as a fourth skill, and the game's bombing runs drop its bomb.
- Strafing hits are lighter.
- Supply crates hold med packs, rations and ammunition.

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
replaces = "mortar"                     # both sides' mortars fire it, the riflemen's too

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

Needs `ordnance_tables` in `qm_features`. In `qm.toml`, a `replaces` without `sides` is for both sides. In `faction.toml` it is for the sides the faction holds.

Game files: `includes/ai.lua` (`infantryUpdate`), `includes/urb_engine.lua` (`alliedArtyIncoming`, `alliedBomb`, `alliedStrafe`, `cargoCratezButton`).

Templates: [`ordnance-tables`](#starting-from-a-template), [`faction-fire-support`](#starting-from-a-template).

## Mortars and artillery

- `kind = "mortar"`: a soldier sets up and fires `shots` rounds at the clicked spot, as the rifle class's Light mortar skill does. He can't set up indoors, under a camouflage net or under a tree.
- `kind = "artillery"`: a barrage on the clicked spot, as the radio operator's Artillery call. Each shell has its far shot, whistle and blast.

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

Needs `ordnance` in `qm_features`, and `ordnance_replaces` for `replaces`.

| | `kind = "mortar"` | `kind = "artillery"` |
|---|---|---|
| `explosion` when left out | the game's mortar (`mortar`) | the game's artillery shell (`artillery`) |
| `shots` | rounds per use (6) | shells per barrage (5) |
| `spread` | how far a round can land from the spot on each axis (150) | how far each shell can land from the last on each axis (250), so a barrage wanders |
| `cooldown` when left out | 180, as the game's mortar skill | 300, as the game's Artillery call |
| `delay`, `interval` | | `delay`: seconds before the barrage starts (6 to 15 at random). `interval`: seconds between shells (random unless set, see below). |
| `sound` (Lua only) | on setting up (`"deployMortar"`) | the radio call (`"barrage"`, with `sounds = 5`) |
| `replaces` | `"mortar"`: the rounds of that side's mortar men, and for the Allies the rifle class's third skill | `"artillery"`: that side's barrages land with its explosion |

`range` caps the distance from soldier to spot (none unless set). A mortar skill's spot is off the click by up to an eighth of that distance.

The first shell of a barrage is fired one `interval` after `delay`. With no `interval`, each shell is fired 1 to 10 seconds times its number after `delay`, so several can come together. A shell lands 5 seconds after its far shot.

A stand-in changes only what goes off: the game's rounds, shells and timing stay. `shots`, `delay` and `interval` apply only where the entry itself is fired or called in. A mortar stand-in's `spread` also moves the rounds it replaces, unless it is 150.

`QM.Ordnance.callIn(ordnance, x, y)` calls a barrage from any code. `ordnance` is what `register` returned, or its full id (`"example_mod:barrage"`). `QM.Ordnance.callIn(ordnance, x, y, nil, "axis")` calls it as the enemy's. It returns false when a battle condition blocks that side's artillery.

A mortar needs a soldier, so an ability, a battle condition or `callIn` can't use one. Give `kind = "artillery"` a mortar `explosion` instead.

Game files: `main.lua` (`love.mousereleased`), `includes/ai.lua` (`infantryUpdate`), `includes/urb_engine.lua` (`alliedArtyIncoming`, `germanArtyIncoming`, `performPlayerSkill26`, `vehicleMainGunExplo`), `includes/localisation.lua`.

Template: [`fire-support`](#starting-from-a-template).

## Air strikes and supply drops

- `kind = "airstrike"`: a plane flies over the clicked spot and drops its hits, as the radio operator's Bomb Drop. It drops one bomb unless set.
- `kind = "drop"`: a cargo plane flies over and a supply crate comes down by parachute. It holds items from `contents`, or the game's own mix.

```lua
local ExampleMod = _G.ExampleMod or {}   -- the mod's table, shared by all its files
_G.ExampleMod = ExampleMod

QM.Explosions.register({
  id = "example_mod:big_bomb",
  based_on = "bomb",                      -- the game's bomb, then these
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

Needs `ordnance` in `qm_features`.

| | `kind = "airstrike"` | `kind = "drop"` |
|---|---|---|
| What comes | `explosion` (the game's `bomb` unless set) | a supply crate |
| `shots` | hits (1) | items in the crate (3) |
| `spread`, `interval` | how far each hit can land from the spot on each axis (100), and seconds between hits (1/15) | |
| `contents`, `on_open` | | `contents`: loot names, such as `"loot_medPack"`, `"loot_ration"`, `"loot_ammo"` or `"side_<gun>"`. `on_open` (Lua only): `function(x, y, soldier)`, run when the crate is opened. |
| `delay` | seconds before the plane is heard (6 to 25 at random); the first hit lands 2 seconds later | seconds before the cargo plane comes (6 to 15 at random); the parachute opens 2 seconds later |
| `plane`, `sprite` | the plane (the game's fighter unless set) | the cargo plane, and the parachute (the game's unless set) |
| `cooldown` when left out | 240, as the game's Bomb Drop call | 300 |
| `sound` (Lua only) | the radio call (`"airStrike"`, with `sounds = 5`) | when the call is accepted (`"callAccepted"`) |
| `replaces` | `"bombing"`: that side's bombing runs drop its explosion. `"strafing"`: each of that side's strafing hits is its explosion. | `"supply_drop"`: the crates of Allied supply drops and gliders hold its `contents` and run its `on_open`. |

Each item in a crate is picked at random from `contents`. `"loot_ammo"` gives a random special ammo kind. In `on_open`, `soldier` is nil when the player opens the crate with its button. A `supply_drop` stand-in keeps the game's item count and leaves the crates at supply depots alone.

A `bombing` stand-in is one bomb from the Allied plane and four from an Axis Stuka. A fighter's strafing run is 51 hits and a P-47's 40 to 65. The Ground controller ribbon adds up to 10 to the Allies' runs. Give a `strafing` stand-in a light explosion, such as one based on `strafe`. `replaces = ["bombing", "strafing"]` takes both. A stand-in keeps the game's planes and timing.

`QM.Ordnance.callIn` works here too. As the enemy's, the plane is a Stuka, or a Ju 52 for a drop, unless `plane` is set.

Game files: `includes/urb_engine.lua` (`alliedBomb`, `stukaStrafe`, `alliedStrafe`, `cargoCratezButton`), `includes/trench.lua` (`cargoCrateOpening`).

Template: [`fire-support`](#starting-from-a-template).

---

# Guided rounds, drones and aircraft

Three more kinds of [ordnance](#ordnance): rounds that steer onto the enemy, drones that circle before they strike, and aircraft that land.

**What they reach:**

- A round's steering (`turn_rate`, `seek`, `targets`, `top_attack`).
- A drone's circling, then its strike or drop (`loiter`, `radius`, `drops`).
- An aircraft's soldiers, crates and healing (`lands`, `soldiers`, `contents`, `heal`).
- Shooting drones and aircraft down (`health`, `shot_chance`).

**What they don't reach:** the game's own planes (`replaces` on [fire support](#fire-support) changes what they drop), and a drone or aircraft the player steers.

**Modes.** As for [ordnance](#ordnance): soldiers' own fire, `QM.Ordnance.callIn` and `QM.Air.call` work in every [game mode](#game-modes). Class skills work in the Campaign and Mazocore, abilities and battle conditions in the Campaign. A game ability you change also works as a Mazocore field command.

## Guided rounds: `guided`

A thrown grenade, rifle grenade or launcher round with `guided` picks the nearest enemy within `seek` of its aim point. It turns towards that enemy in flight, follows it and goes off where it meets it.

Fired from a launcher (a weapon's [`fires`](#launchers-and-pick-ups)) or a vehicle's gun ([`fires`](#fires-ordnance-from-a-vehicles-gun)), it first goes for what was shot at. From a skill or as a grenade stand-in, it goes for whatever is near the spot.

This example is for a `faction.toml`, as `[[weapons]]` is a faction's table:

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
| `turn_rate` | Most degrees it turns a second, up to 3600 (120). |
| `seek` | How far from the aim point it looks, 0 to 5000 (250). With nothing in reach it flies to the spot. If its target dies, it looks again from where that one was. |
| `targets` | `"vehicles"` (default), `"soldiers"` or `"both"`, always the enemy's. |
| `top_attack` | `true`: it climbs, then dives, so a vehicle's [glancing blows](#numbers-glancing-blows-and-swaps) never turn it aside. |

`guided = true` takes all four defaults. A guided round goes off where it meets its target or a wall, as with `impact`.

A fast round with a low `turn_rate` can circle its target until its fuse runs out. The fuse is twice its flight time to the mark plus a second, and at least 4 seconds. The round then goes off where it is.

Needs `guided_ordnance` in `qm_features`. The example also needs `ordnance`, `weapon_kinds` (for `fires`), `ordnance_speed` and `ordnance_vehicle_damage`.

An [ability](#commander-abilities-abilities) or [battle condition](#battle-conditions-conditions) can fire one where it would call in artillery. The round comes in from its side's half of the map (left for the Allies, right for the Axis). It starts above the spot and up to 720 pixels to that side, and goes for what is near the spot.

One round comes unless `shots` on the ordnance says more, one above the other. An ability's `per_rarity = { shots = 1 }` adds one for each tier above the first:

```toml
[abilities.example_overwatch]
name = "Overwatch"
text = "A missile on the enemy nearest the spot you click."
ordnance = "example_guided_rocket"
```

Game files: `includes/particlesSystem.lua`, `includes/urb_engine.lua` (`createExplosion`, `shooterBehind`).

Template: [`faction-weapon-kinds`](#starting-from-a-template).

## Drones: `loiter`

`kind = "loiter"` is a drone, called in wherever an ability, battle condition or class skill calls in artillery. It flies in from its side's half of the map and circles the spot, drawn larger while up. Then it dives onto the nearest target, or drops grenades and flies home:

```toml
[[ordnance]]
id = "example_loiter"
kind = "loiter"
sprite = "drones/example_loiter.png"    # seen from above, its nose at the bottom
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
| `loiter` | Seconds it circles before diving, up to 600 (20). |
| `radius` | Circling distance from the spot, 20 to 1000 (150). |
| `speed` | Flying speed (150). |
| `explosion` | What it goes off as (`frag` unless set). One with `drops` has none. |
| `guided` | How it dives. [`guided`](#guided-rounds-guided)'s `seek` and `targets` pick the target near the spot (nearest enemy vehicle within 250 by default), and `turn_rate` is how fast it follows. |
| `drops` | `{ id, count, every }`: instead of diving, it drops `count` (1, up to 50) of that thrown or rifle grenade, `every` (2) seconds apart, then flies home. `loiter` is ignored. |
| `health` | Hits that bring it down, 1 to 100 (1). |
| `shot_chance` | Each second, the chance in 100 that each enemy soldier in weapon range hits it (2; 0 is never). |
| `shots` | How many come, one behind the other (1). |
| `cooldown` | On a class skill: seconds until it is ready again (240). |

With nothing in reach, a drone dives on the spot. It always hits from above, so [glancing blows](#numbers-glancing-blows-and-swaps) never turn it aside. Shot down, it falls: a diver goes off, and one with `drops` only crashes.

The grenades of `drops` fall below the drone, so they land on its circle. A small `radius` keeps them near the spot. Each goes off as its own entry says.

A drone sets off at once; it takes no `delay`. It counts as an air strike, so a battle condition that blocks a side's air strikes blocks its drones. A new class skill with no icon shows the radio operator's Bomb Drop icon.

From Lua, `QM.Ordnance.drones()` lists drones in the air (their particles) and `QM.Ordnance.down(particle)` brings one down. The [`ordnance_downed`](#game-events-qmevents) event fires when one falls.

Needs `loiter_ordnance` in `qm_features`, `ordnance` for what calls it in, and `ordnance_tables` for `[[ordnance]]` in `qm.toml`.

Template: [`drones`](#starting-from-a-template).

## Aircraft that land: `lands`

`kind = "lands"` is an aircraft, such as a helicopter, called in wherever an ability, battle condition or class skill calls in artillery. It flies in from its side's half of the map, comes down over the spot and hovers, or sets down with `land = true`. It delivers its load, then climbs and leaves the way it came. It is drawn over its shadow, larger while high:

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
| `sprite` | Required: the aircraft from above, nose at the bottom of the image, as a [vehicle's](#vehicles-vehicles) image lies. The same picture can serve as a parked one on the map. |
| `size` | `[width, height]` on the ground, in game pixels (the image's own size unless set). |
| `overlays` | Images that turn and grow with it, such as rotors: `{ file, size, offset, pivot, spin }` as on a [vehicle](#overlays-images-on-a-vehicle). `offset` is in game pixels from the image's middle as it lies in its file. `spin` is degrees a second (negative: the other way). |
| `speed` | Flying speed in and out (150). |
| `hover` | Seconds over the spot before it leaves, 0 to 600 (8). |
| `land` | `true`: it sets down for its `hover` seconds and can't be shot at there. |
| `soldiers` | `[{ unit, class, count }]`: AI-led soldiers of the calling side, as [`reinforce`](#reveal-heal-reinforcements-and-uses) sends them. `unit` is that side's (`base` unless set), `class` sets class and weapon. `count` is 1 to 20 (1), with 40 in all at most. |
| `contents`, `cargo`, `shots` | `cargo` (1 to 10) is how many of the game's supply crates it brings. Each holds `shots` (3) items from `contents`, as a [drop's](#air-strikes-and-supply-drops) crate does. |
| `heal` | `{ amount, radius }`: heals the player's soldiers within `radius` (150) of the spot, as an [ability's `heal`](#reveal-heal-reinforcements-and-uses). `amount` is health points (up to 1000) or `"full"` (the default). An Axis aircraft heals no one. |
| `health` | Hits that bring it down, 1 to 100 (6). |
| `shot_chance` | Each second in the air, the chance in 100 that each enemy soldier in weapon range hits it (2; 0 is never). Anti-aircraft guns hit more often, see below. |
| `explosion` | What goes off where it crashes (`bomb` unless set). |
| `wreck` | An image file laid on the map where it crashes. |
| `cooldown` | On a class skill: seconds until it is ready again (300). |

`contents` alone gives one crate, and `cargo` alone gives crates with the game's own mix. `shots` is the items in each crate; one aircraft comes.

Enemy anti-aircraft guns have five times the `shot_chance`, from up to 900 away. They are the Allies' Bofors and the Axis Flak 30, Flak 38 and Flakpanzer.

It delivers once, when it has come down over the spot and before its `hover` seconds. Shot down before that, it crashes, goes off as its `explosion` and leaves its `wreck`, and its load is lost. The events [`ordnance_delivered`](#game-events-qmevents) and `ordnance_downed` fire on delivery and when it is shot down.

It counts as an air strike for battle conditions, as a drone does. A new class skill with no icon shows the radio operator's strafing-call icon.

From Lua, `QM.Air.call(id, x, y, side)` sends one. `id` is the full id (`"example_mod:example_medical_flight"`), and `side` is `"allied"` unless set. It sends the aircraft even where a battle condition blocks air strikes; `QM.Ordnance.callIn` respects the block. `QM.Air.list()` lists those in the air and `QM.Air.down(aircraft)` brings one down.

Aircraft are not saved: one in the air at saving is gone after loading.

Needs `aircraft_ordnance` in `qm_features`, `ordnance` for what calls it in, and `ordnance_tables` for `[[ordnance]]` in `qm.toml`.

Template: [`aircraft`](#starting-from-a-template).

---

<!-- group: Vehicles -->

# Vehicle numbers

How the game's vehicles fight, what the game sends in their place and who rides in them: `[vehicles]` in `qm.toml` or a faction, and `QM.Vehicles` from Lua. See also [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), [Vehicle wrecks and debris](#vehicle-wrecks-and-debris), and, for a faction's reskins and variants, [Faction vehicles and weapons](#faction-vehicles-and-weapons).

**What they reach**, for one vehicle by tag, every vehicle (`all`) or one side's (`allied`, `axis`):
- Health, armor, speed, turning, sight, crew skill, main gun damage, reload, bursts, rockets and smoke (`stats`, `scale`).
- Glancing blows from the front and behind (`deflect`, `deflect_behind`).
- How much of a hit's damage it takes from the front, the side and the rear (`damage_from`).
- What the game sends instead (`swap`, one vehicle by tag only).
- Call signs (`call_signs`) and riders (`dismounts`).
- Spawning one from Lua (`QM.Vehicles.spawn`).

**What they don't reach:**
- New kinds of vehicle: [variants](#variants-from-any-mod-vehicle_variants) build on the game's.
- Where a vehicle drives and what it shoots. That is the game's AI; [`QM.AI`](#the-ai-hook-qmai) hooks a vehicle's update.
- When the game sends vehicles. [`[[waves]]`](#the-enemys-waves-waves) adds them to the enemy's waves.
- Buffs: a vehicle wears none and can only give an [aura](#auras-unit-and-rank-buffs).

**Modes.** Every [game mode](#game-modes). In Trench mode, Axis riders added by `dismounts` head for the nearest trench.

## Vehicle numbers: `[vehicles]`

`[vehicles.<tag>]` sets one vehicle of either side:

```toml
[vehicles.sherman]
stats = { health = 220, reload_time = 8, smoke = [1, 3] }   # [min, max] is rolled as it spawns
scale = { speed = 1.2 }                 # 20% faster than the game's
deflect = 30                            # 30% of anti-tank explosions glance off
deflect_behind = 0                      # but none from behind
call_signs = ["Old Faithful", "Lucky Seven"]   # names it spawns with

[vehicles.jeep]
swap = { weasel = 2, none = 1 }         # wherever the game sends a jeep: a Weasel, or nothing

[vehicles.deuce]
stats = { small_arms_kill = 2, crew_hit = 40 }   # rifle fire wrecks 2 in 100, hits the crew 40 in 100
```

`[vehicles.all]`, `[vehicles.allied]` and `[vehicles.axis]` set every vehicle or one side's. A vehicle's own entry beats its side's, which beats `all`; scales multiply.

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
| `stats` | Numbers from the table below, set as it spawns: a number, or `[min, max]` rolled each time (whole when both ends are). `health` sets `max_health` too unless that is set. |
| `scale` | Multipliers on the game's numbers (or on `stats`): `{ health = 1.5 }` is half as tough again. Whole numbers stay whole, rounded. |
| `deflect` | Percent of anti-tank explosions (bazookas, Panzerfausts, shells) striking the front and sides that glance off ("glancing blow"). The game gives the Tiger and Churchill 50, every other vehicle 0. |
| `deflect_behind` | The same from behind (0 unless set). |
| `damage_from` | `{ front = 0.5, side = 1, rear = 2 }`: how much of a hit's damage it takes from each side. 1 unless set; 0 stops the hit. Needs `vehicle_hits`. |
| `swap` | What the game sends instead: another tag, `"none"`, or weights in whole numbers, `{ kubel = 2, none = 1 }`. One tag only. |
| `call_signs` | Names it spawns with, one at random. A repaired vehicle keeps its name. |
| `weight` | How often it comes as itself among its [variants](#variants-from-any-mod-vehicle_variants). One tag only. Needs `variant_tables`. |
| `wreck` | An image file: the [wreck](#a-vehicles-own-wreck) it leaves. One tag only. |
| `overlays` | [Images drawn on it](#overlays-images-on-a-vehicle): hatches, a machine gun that turns to its target, a rotor. |
| `fires`, `muzzle` | An ordnance the main gun's shots [leave as](#fires-ordnance-from-a-vehicles-gun), and where it leaves the gun. |
| `turrets` | [Turrets](#turrets-on-a-vehicle) on its body, turret or each other, that turn and fire on their own. |
| `fixed_gun` | `true`: its main gun is [fixed in the hull](#a-gun-fixed-in-the-hull-fixed_gun). |
| `machine_gun`, `main_gun` | [What the shots of its own guns look like](#what-a-shot-looks-like-beam-tracer-casing). |
| `dismounts` | [Riders](#soldiers-who-ride-in-it-dismounts) who get out. |

**`stats`.** The game may change a number after the spawn: its call-in abilities add to `operational_timer` or set it.

**`deflect`.** Some hits always go in:
- Direct hits by a vehicle's or anti-tank gun, about 70 in 100 of its hits on vehicles.
- Howitzer shells, AT mines and precision strikes.
- A mod's `top_attack` rounds and drones.

A hit is from behind when the round comes at the vehicle within 90 degrees of the way it faces: a vehicle's shell by its path, a soldier's rocket by the way he faces. Of the game's blasts only guns and rockets can hit from behind: a grenade's or a barrage's counts as from the front. A mod's own explosion hits from behind whenever a soldier or vehicle fired it from there.

**`damage_from`.** This Tiger takes half the damage from the front and twice as much from behind:

```toml
[vehicles.tiger]
damage_from = { front = 0.5, rear = 2 }
```

- `front` and `rear` are a quarter turn each, `side` is what is left between them.
- A shot, a tank's round or a rocket that strikes the vehicle counts from where it was fired. A blast beside it counts from where it went off, and so does one whose owner the game doesn't know.
- A hit from right above or below, such as a mine, has no side and does its full damage.
- The game takes no health for a soldier's bullets, except an anti-tank rifle's, and `damage_from` doesn't change that. With 0 they don't hurt the crew from that side either.
- Glancing blows (`deflect`) are rolled first.
- To decide hit by hit, use [`QM.Damage.on_vehicle`](#hits-on-vehicles-qmdamageon_vehicle).

**`swap`.** It works wherever the game sends the vehicle: reinforcements, battle conditions, the Feldgendarmerie. The vehicle's own tag among the weights keeps some as they are. An other-side vehicle fights for its own side. `bofor`, `m2hb`, `r35`, `armoredCannon` and `brestCannon` spawn at a set spot, so swap only among themselves.

| Number | What it is |
|---|---|
| `health`, `max_health` | Hit points, and hit points when repaired to full (`max_health` follows `health` unless set). |
| `armor` | 1: soft-skinned, rifle fire can kill the crew. 2: armored, rifle fire does nothing; explosions and anti-tank weapons hurt it. |
| `speed` | Top speed in pixels a second. |
| `pivot_speed`, `turret_speed` | How fast the hull and the turret turn, in radians a second. |
| `turret_fov`, `vehicle_fov` | How far to either side of straight ahead the turret and the hull look for soldiers, in degrees (360: all round). They always look all round for vehicles. |
| `detect_range` | How far it sees, in pixels. |
| `skill` | The crew's aim: about the chance in 100 that a main gun shot hits, before bonuses. The game's vehicles have 1 to 25. |
| `morale`, `max_morale` | No effect on a crew. `qm lint` warns about these two and every other number marked "No effect" here. |
| `reload_time` | Least seconds between main gun shots. The game adds up to as much again at random. |
| `at_dam` | The most a direct hit by the main gun takes off a vehicle, rolled from 1 (game: 75; 125 Sherman and Churchill; 150 Tiger and Panther; 175 M10, M5 and Pak 88). |
| `cannon_ammo` | Main gun rounds. Classic and Trench mode use none up. |
| `coax_max_burst`, `coax_max_burst_timer` | A machine-gun burst is 3 rounds to `coax_max_burst` plus 2, `coax_max_burst_timer` seconds apart. |
| `coax_damage` | No effect: the game rolls the same damage whatever it is. |
| `coax_current_ammo` | Machine-gun rounds loaded as it arrives. Every reload loads 250. |
| `coax_max_ammo` | No effect: the machine gun never runs out for good. |
| `second_turret_damage`, `second_turret_max_burst` | No effect: the half-track's second gun sets its own when it is fitted. |
| `rockets`, `max_rockets`, `rockets_rof` | `nebel` and `landMattress` only: rockets loaded, a full load, seconds between rockets. |
| `operational_timer` | Seconds it stays before it leaves (999: it stays). Classic and Trench mode send none away for it. |
| `no_fire_timer` | How many of its decisions pass after it arrives before it may fire. It decides every one to two seconds. |
| `max_passengers` | No effect: the game never checks it. [`dismounts`](#soldiers-who-ride-in-it-dismounts) sets the riders. |
| `smoke` | Smoke grenades it can pop. |
| `extinguisher` | No effect: no vehicle uses one. |
| `small_arms_kill` | Chance in 100 that a rifle or machine-gun hit destroys it outright (game: 25 for the Goliath, 0 for the rest; 100: every hit). |
| `crew_hit` | Chance in 100 that a rifle or machine-gun hit on a soft-skinned vehicle (`armor` 1) hits a crewman or rider (game: 25; 100: every hit). A tenth of the shooter's soft-skin bonus is added. The horse cart never rolls it. |

**`turret_fov`, `vehicle_fov`.** For its first ten decisions (a Puma's first 120) a vehicle looks all round for soldiers too.

**`reload_time`.** The Priest's total is doubled. An M5's gets 10 seconds more for each M5 in action, itself included.

**`at_dam`.** Shots that don't hit directly do their explosion's damage. The Pak 36, Priest, Wespe, howitzers and rocket launchers don't use `at_dam`.

**`cannon_ammo`.** What uses a round up outside Classic and Trench mode, and what happens with none left:

| Gun | A shot at a vehicle | A shot at a soldier | With 0 |
|---|---|---|---|
| In a turret | uses one | uses none | doesn't fire |
| In the hull | uses none | uses one | fires at vehicles only |
| The Priest's | uses one | uses one | doesn't fire |

**`crew_hit`.** A hit that comes up goes for the driver, the gunner or the riders, a third of the time each. Where that place is empty, it does nothing.

**`rockets`.** A salvo starts only with a full load, so set `rockets` to 0 or to `max_rockets`. With 0 it loads before its first salvo. A full load on any other vehicle stops its guns.

The game's vehicles and guns, by tag:

| Side | Vehicles and guns |
|---|---|
| Allied | `sherman`, `stuart`, `churchill`, `m10`, `m20`, `m5`, `greyHound`, `jeep`, `deuce`, `weasel`, `weaselBoxed`, `halfTrack`, `ambulance`, `howitzer`, `landMattress`, `bofor`, `m2hb`, `clownCar`, `priest` |
| Axis | `panzer4`, `panther`, `tiger`, `stug`, `flakPanzer`, `wespe`, `puma`, `sdkfz`, `sdkfz2`, `sdkfz2Boxed`, `sdkfz222`, `opel`, `kubel`, `benz`, `bike`, `horseCart`, `goliath`, `r35`, `nebel`, `flak30`, `flak38`, `germHowitzer`, `pak36`, `pak38`, `pak88`, `zb60`, `armoredCannon`, `brestCannon` |

`weaselBoxed` and `sdkfz2Boxed` are a Weasel and an Sd.Kfz. 2 while they carry a supply crate. They spawn as `weasel` and `sdkfz2` and keep those settings, so set `stats`, `scale`, `swap` and `dismounts` there.

The game's spawn functions hold some Axis vehicles back early in the Campaign, and a swap to one (nothing comes then) or `QM.Vehicles.spawn` meets the same limit:
- Before step 6, `sdkfz` and `stug` don't come. A `tiger` or `brestCannon` comes as a `bike`, except a `tiger` in the game's Tiger battle condition.
- On step 1, `pak36`, `pak38`, `pak88`, `nebel`, `flak30`, `goliath`, `puma`, `sdkfz222`, `flakPanzer`, `kubel`, `benz`, `zb60` and `wespe` don't come, unless D-Day is played hardcore.

When the player's soldiers repair a tank, armored car, half-track, Priest, M5 or Bofors to full, the game spawns a new one in its place, so ranges, swaps and [variants](#variants-vehicle_variants) are rolled again. This happens in the Campaign, Mazocore and some Classic modes.

For anything else, the `vehicle_spawned` [event](#game-events-qmevents) gets every vehicle after these apply. Needs `vehicles` in `qm_features`.

Game files: `includes/urb_engine.lua` (`standarize`, `spawnSherman`, `createExplosion`, `vehicleHitBySmallArms`).

Lua: [`QM.Vehicles`](#vehicles-qmvehicles). Template: [`events`](#starting-from-a-template).

### Soldiers who ride in it: `dismounts`

In the game an Axis truck or half-track drops riflemen as it meets the player's soldiers, and the deuce and French Resistance car the player calls in drop AI soldiers. `dismounts` gives any vehicle riders from a unit of its side:

```toml
[vehicles.halfTrack]
dismounts = { unit = "grunt", count = [4, 6] }   # four to six grunts ride in every half-track

[vehicles.opel]
dismounts = { unit = "ss" }                      # the Opel's riflemen get out as SS
```

| Key | Meaning |
|---|---|
| `unit` | Allied vehicle: `base`, `grunt`, `para` or `french`, the soldiers the game makes for its AI. Axis vehicle: any Axis [unit](#unit-art-unitsunit), made as the enemy's [waves](#the-enemys-waves-waves) make it. |
| `count` | Riders as it arrives: a number, or `[min, max]` rolled each time. Unset, the game's count, which is none for a vehicle the game sends empty, such as a tank. |
| `gibs` | Riders still aboard when the vehicle is destroyed die with it: this many in 100 are blown apart, the rest leave a body of their unit (25, as in the game's trucks). Needs `vehicle_guns`. |

**In `[vehicles.all]`**, `base` fits both sides. Another unit fits its own side; the other side's vehicles take the `count` but drop only the soldiers the game would.

**`count` on a deuce or French Resistance car.** The game fills a deuce again after it arrives when the player calls it in or it crosses on a road, so `count` is lost there. To a French Resistance car the player calls in, the game adds its own riders on top.

Riders get out one at a time while the crew has an enemy soldier in sight and no enemy vehicle. In Trench mode an Axis rider heads for the nearest trench. A vehicle that stops for infantry never drops riders: the Panzer IV, StuG and Tiger, and the Sd.Kfz. 222, Flakpanzer and Kubelwagen while their gun is manned.

A faction's [vehicles](#numbers-glancing-blows-and-swaps) and [variants](#variants-vehicle_variants) take `dismounts` too. Needs `vehicles` in `qm_features`.

Game files: `includes/ai.lua` (`vehicleUpdate`, `spawnAxisTroops`), `includes/urb_engine.lua` (`createGrunt`, `createFrenchy`), `includes/trench.lua` (`getAxisDismountHomeTrench`).

## Vehicles: `QM.Vehicles`

The [vehicle keys](#vehicle-numbers-vehicles) of `qm.toml` and of a faction, from Lua:

```lua
QM.Vehicles.set("tiger", { stats = { health = { 400, 500 } }, deflect = 60 })
QM.Vehicles.set("axis", { scale = { speed = 0.9 } })     -- every Axis vehicle
QM.Vehicles.swap("bike", { kubel = 1, none = 1 })

QM.Events.on("battle_start", function()
  if player.missionTime ~= 0 then return end             -- a battle left earlier goes on
  local tank = QM.Vehicles.spawn("sherman", 400, 300)    -- one now, the game's way
  if tank then tank.callSign = "Cobra King" end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Vehicles.set(tag, keys)` | Sets the keys below for a vehicle, or for `"all"`, `"allied"` or `"axis"`. Keys not given again stay. |
| `QM.Vehicles.swap(tag, to)` | What the game sends instead: a tag, `"none"`, `{ tag = weight }`, or `nil` to stop. |
| `QM.Vehicles.spawn(tag, x, y[, opts])` | Spawns one now through the game's function, with every mod's settings, swaps included. It comes at `x`, `y` if given, or the nearest clear spot (`settle`). Returns the vehicle, or `nil` when none came, as with a swap to `"none"`. `opts.variant` is the id of the [variant](#variants-vehicle_variants) to spawn, whatever its weight, or `false` for none. `opts.side` (`"allied"`, `"axis"`) has it fight for that side. |
| `QM.Vehicles.settle(vehicle)` | Moves a vehicle off buildings and other vehicles, nearest spot first, back the way it came. On a [map type](#map-types-map_types) it goes onto a nearby road along the map. Returns whether it moved. |
| `QM.Vehicles.fixed(vehicle)` | Whether it is a gun the game puts on a spot of its own, which is never settled. |
| `QM.Vehicles.get(tag)` | What is set for a tag, or `nil`. |
| `QM.Vehicles.deflect(vehicle)` | A vehicle's glancing-blow percents from the front and from behind. |
| `QM.Vehicles.variant(tag, id, keys)` | Adds a [variant](#variants-vehicle_variants) with the keys below. Needs `vehicle_variants` or `variant_tables` in `qm_features`. |
| `QM.Vehicles.base(tag, weight)` | How often the vehicle comes as itself among its variants (0 unless set). |
| `QM.Vehicles.label(vehicle)` | A vehicle's variant name, or `nil`. |
| `QM.Vehicles.roll(value)` | A number, or `{ min, max }` rolled. |
| `QM.Vehicles.STATS`, `QM.Vehicles.SPAWN` | `STATS` maps the numbers to game fields. `SPAWN[tag].fn` is the name of a vehicle's spawn function. |

**Keys of `QM.Vehicles.set`:**
- `stats`, `scale`, `deflect`, `deflect_behind`, `damage_from`, `call_signs`, as in `qm.toml`.
- `swap`, for one vehicle only.
- `wreck`, for one vehicle only: an image or image name, its [own wreck](#a-vehicles-own-wreck). Needs `vehicle_wrecks` in `qm_features`.
- `debris`, for one vehicle only: a list of images or names, its [own debris](#debris).
- `dismounts`: `{ unit = "grunt", count = { 4, 6 } }`, its [riders](#soldiers-who-ride-in-it-dismounts).
- `fixed_gun`: [a gun in the hull](#a-gun-fixed-in-the-hull-fixed_gun).
- `overlays`, `fires`, `muzzle`, `turrets`: [their Lua](#turrets-overlays-and-guns-qmvehicles).

**Keys of `QM.Vehicles.variant`:**
- `weight` and `name`.
- `images`: part to image or image name, `{ Body = "my_body", _husk = "my_husk" }`.
- `debris`: a list.
- `stats`, `scale`, `deflect`, `deflect_behind`, `damage_from`, `call_signs`, `overlays`, `fires`, `muzzle`, `turrets`, `dismounts`, `fixed_gun`, as in `QM.Vehicles.set`.

**Settling.** Every vehicle the game brings in is settled as it spawns, before the game gives it any other spot. The guns the game puts on a spot of their own stay there: the naval gun in its bunker, the R35 turret on its Tobruk, the armored train's cannon, and the Bofors and .50 the player puts down.

Every new vehicle also fires the `vehicle_spawned` [event](#game-events-qmevents). Needs `vehicles` in `qm_features`, and `events` for `QM.Events`.

## Variants from any mod: `[[vehicle_variants]]`

Another look and set of numbers for one of the game's vehicles, in `qm.toml`. Each time the game sends the vehicle, it comes as itself or as one of its variants, by weight:

```toml
[vehicles.stuart]
weight = 3                              # as itself three times as often as the variant (1 unless set)

[[vehicle_variants]]
of = "stuart"                           # behaves as a Stuart
id = "example_late_stuart"              # yours alone, so start it with your mod's id
name = "Late Stuart"                    # shown in the vehicle tooltip
weight = 1
stats = { health = 180, reload_time = 5 }
```

It takes the keys of a faction's [`[[vehicle_variants]]`](#variants-vehicle_variants), images included, for vehicles of both sides. One thing differs: here the vehicle still comes as itself with a weight of 1 unless you set another. With `weight = 0` only its variants come.

An entry with an error is left out, with a line in the log.

Needs `variant_tables` in `qm_features`, and what its keys need: `vehicle_overlays`, `vehicle_turrets` and so on.

---

# Vehicle turrets, overlays and guns

Turrets, overlays and guns all go in `[vehicles]` in `qm.toml` (by tag, or `all`, `allied`, `axis`, as in [Vehicle numbers](#vehicle-numbers-vehicles)), on a faction's [`[[vehicles]]`](#vehicles-vehicles) and [variants](#variants-vehicle_variants), or with [`QM.Vehicles`](#turrets-overlays-and-guns-qmvehicles).

**What they reach:**
- Turrets on a vehicle's body, its turret or each other, with a machine gun or [ordnance](#ordnance), an arc, a range and targets (`turrets`).
- Images on a vehicle, fixed or turning with its body, turret or target (`overlays`).
- Ordnance the main gun fires in place of its shell (`fires`).

**What they don't reach:** the vehicle's own body and turret images: see [Replacing art and sound](#replacing-art-and-sound-assets) or a faction's [vehicle art](#faction-vehicles-and-weapons).

**Modes.** Every [game mode](#game-modes).

## Turrets on a vehicle

Each turret sits on the body, the game's turret or another turret (to any depth) and travels with it. One on the game's turret turns with it and can turn further on its own. Any number can share a parent.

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

The Puma's launcher points where the cannon points and fires at any enemy inside its `cone`, usually the cannon's target.

A turret aims at enemies its vehicle can see, as the game's own guns do, and holds its fire while a house or a wood stands between. A gun whose `fires` is a thrown ordnance lobs it over them.

| Key | Meaning |
|---|---|
| `id` | Its name on this vehicle: letters, digits, `_` and `-`, not `body` or `turret`. |
| `parent` | `body` (the default), `turret`, or another turret's `id`. `turret` is the game's turret, or the second gun where there is one. On a [vehicle with no turret](#vehicles-vehicles) it is the body. List order does not matter. |
| `file` | An image file in the mod. Without one the turret has no picture: a hull gun, or a mount for other turrets. |
| `size` | `[width, height]` in game pixels. The file's size unless set. |
| `offset` | `[x, y]` game pixels from the parent's pivot to this turret's pivot, right and down as the parent's image lies in its file. `[0, 0]` unless set. The body's and the game turret's pivot is the vehicle's middle. |
| `pivot` | `[x, y]` game pixels from the middle of its image to the point it turns about. |
| `facing` | Degrees clockwise from the parent's front where it rests: `180` faces back. 0 unless set. |
| `aims` | `parent` (the default): points where its parent points. `target`: turns to its own target, and back to rest with none. |
| `arc` | `aims = "target"`: `[from, to]` degrees clockwise from rest it may turn within (`[-25, 25]` for a bow gun). The smaller comes first, and they are at most 360 apart. A full circle unless set. |
| `turn_rate` | `aims = "target"`: degrees per second (120). |
| `range` | How near an enemy must be to be a target, in game pixels. The parent turret's unless set; 600 on the body or the game's turret. |
| `targets` | `any`, `soldiers` or `vehicles`. The parent turret's unless set; `any` on the body or the game's turret. |
| `layer` | `above_body`, `above_turret` or `top`, as for [overlays](#overlays-images-on-a-vehicle). The parent's unless set (`above_body` on the body, `above_turret` on the game's turret). A turret draws after its parent. |
| `when` | When its image shows, for a crewman in a hatch or a closed lid: `always` (the default), `manned` (the vehicle's gunner is in) or `unmanned` (he is out, or the vehicle has none). When its gun fires is up to the gun's `crew`. |
| `gun` | A gun on it, with the keys below. |

The front of a turret's image is its bottom edge, as on the game's images.

A turret that aims or has a gun takes the first target it can of:
1. One given by [`QM.Vehicles.aim`](#turrets-overlays-and-guns-qmvehicles).
2. Its parent turret's, if it points with its parent.
3. The vehicle's [`QM.AI`](#the-ai-hook-qmai) order.
4. The vehicle's machine-gun target.
5. The nearest enemy.

A target must be within `range`, match `targets` and be inside `arc`. For a turret that points with its parent, it must be inside its gun's `cone` instead.

| `gun` key | Meaning |
|---|---|
| `fires` | An `[[ordnance]]` id from the mod (a `thrown`, `rifle` or `launcher` one), or another mod's as `"<mod id>:<id>"`. Each shot leaves as that round, as with a vehicle's [`fires`](#fires-ordnance-from-a-vehicles-gun). An unregistered id holds its fire. Without `fires`, a machine gun. |
| `damage` | A machine-gun hit on a soldier, in percent of the game's (100). |
| `burst` | `[min, max]` rounds per burst (`[3, 6]`; with `fires`, `[1, 1]`). |
| `interval` | Seconds between rounds in a burst (0.12). |
| `reload` | Seconds between bursts (1.5; with `fires`, 4). |
| `ammo` | Rounds for the battle. Unlimited unless set. |
| `muzzle` | `[x, y]` game pixels from the turret's pivot, as `offset`: where rounds leave. `[0, 0]` unless set. |
| `cone` | Degrees off its target it may point and still fire (10). |
| `sound` | A game sound's name, such as `fifty` or `mg34Sound`, or one the mod adds in [`assets/`](#replacing-art-and-sound-assets). The game's machine-gun sounds unless set. |
| `crew` | Whose place has to be manned for it to fire: `gunner` (the default), `driver`, `any` (either) or `none`. The game's Weasel, trucks, ambulance and French Resistance car have no gunner, so a gun on one needs another. Needs `vehicle_guns`. |
| `flame` | A [flamethrower](#a-flamethrower-flame) in place of a machine gun. Needs `vehicle_guns`. |

A gun fires while its vehicle is intact, its `crew` is in, and its `no_fire_timer` has run out.

Machine-gun rounds work like the game's:
- They have sound by distance, a muzzle flash and a spent case, and the vehicle gets spotted.
- They use the game's hit roll against the vehicle's `skill`, likelier up close.
- A hit on a soldier lands after the round's flight as the game's machine-gun hit, cover included, scaled by `damage`.
- A hit on a vehicle is the game's small-arms hit.

Each round or shot sends the [event](#game-events-qmevents) `turret_fired(vehicle, turret_id, target)`.

`turrets` also goes on `[vehicles.all]`, `allied` and `axis`. The most specific entry that sets it gives a vehicle its whole list (a [variant's](#variants-vehicle_variants) over its vehicle's); `turrets = []` removes them.

An enemy's turrets show once it is spotted, and fire either way. Aim and remaining ammo are not saved. Without the mod, a save has the vehicle without them.

`qm lint` reports a missing parent, turrets that sit on each other, and a repeated id. Needs `vehicle_turrets` in `qm_features`, with `vehicles` (and the ordnance's features for a gun with `fires`). The [`vehicle-turrets`](#starting-from-a-template) template has both examples.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/urb_engine.lua` (`delayUpdate`, `soldierHit2`, `vehicleHitBySmallArms`).

### A flamethrower: `flame`

```toml
# A flamethrower in the Churchill's hull, straight ahead, worked by the driver. ammo is its fuel.
[vehicles.churchill]
turrets = [
  { id = "flamer", offset = [0, 75], targets = "soldiers", gun = { crew = "driver", ammo = 250, flame = { range = 250 } } },
]
```

Each round is a puff of flame that sets soldiers in it alight, as the game's flamethrower does; a burst is 8 to 16 of them unless `burst` is set. It fires only when its target is within the flame. The gun's `fires`, `damage` and `cone` do nothing beside `flame`. `flame = {}` takes every number as it is:

| `flame` key | Meaning |
|---|---|
| `range` | Pixels it reaches from the muzzle (300, as the game's flamethrower). |
| `cone` | Degrees either side of straight ahead (20). |
| `width` | Pixels either side at the muzzle (15). |
| `chance` | The chance in 100 that one puff sets a soldier in it alight (35). |
| `friendly` | `false` spares the vehicle's own side. They burn too unless set, as with the game's. |

Game files: `includes/ai.lua` (`infantryUpdate`), `includes/particlesSystem.lua` (`addParticle`).

## A gun fixed in the hull: `fixed_gun`

```toml
# The M10's gun fixed in its hull: the whole vehicle turns to its target.
[vehicles.m10]
fixed_gun = true
```

The vehicle fights as the game's StuG does: it stops, turns all of itself to its target and fires, as fast as its `pivot_speed` lets it. Against soldiers it hits a little less often, as the game adds 10 to `skill` only for a gun in a turret. [Turrets](#turrets-on-a-vehicle) of the mod's own still turn.

The turret's image is drawn pointing as the hull does. When the gun is drawn on the body, give the vehicle an empty turret image.

It works on vehicles with a main gun in a turret: `sherman`, `stuart`, `churchill`, `m10`, `greyHound`, `panzer4`, `panther`, `tiger` and `puma`. A [variant](#variants-vehicle_variants) can set it, or put the gun back in the turret with `false`. Needs `vehicle_guns` in `qm_features`, with `vehicles`.

Game files: `includes/urb_engine.lua` (`vehicleVsInfantry`, `startBodyGunReload`), `includes/ai.lua` (`vehicleUpdate`), `includes/drawFiles.lua` (`drawState0`).

## Overlays: images on a vehicle

`overlays` draws the mod's images over a vehicle: an open hatch, a machine gun that turns to its target, a muzzle flash, a rotor.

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
| `size` | `[width, height]` in game pixels. The file's size unless set. |
| `offset` | `[x, y]` game pixels from the middle of the vehicle's image, right and down as the image lies in its file. It turns with what the overlay follows (`target`: with the body). |
| `pivot` | `[x, y]` game pixels from the overlay's middle to the point it turns about, which sits at `offset`. |
| `follows` | `body` (the default), `turret` (or the second gun where there is one), or `target`: it turns towards a target, chosen as below. |
| `range` | `target`: how near an enemy must be, in game pixels (600). |
| `turn_rate` | `target`: degrees per second (180). |
| `spin` | Degrees per second it spins, clockwise; negative the other way. |
| `layer` | `above_body` (the default: under the crew and turret), `above_turret` (under the gunner) or `top` (over every vehicle). |
| `when` | `always` (the default), `moving`, `stopped`, `firing`, `manned` (the gunner is in) or `unmanned` (he is out, or the vehicle has none). |
| `gun` | `firing`: whose shots: `any` (the default), `main` or `coax` (the machine gun). |
| `flash` | `firing`: seconds it shows after each shot (0.15). |

With `follows = "target"` an overlay turns to the first of these within `range`, and back to the front with none:
1. A target [`QM.AI`](#the-ai-hook-qmai) ordered.
2. What the main gun fired at in the last 5 seconds.
3. The machine gun's target.
4. The nearest enemy.

The game draws vehicle images facing down the screen before turning them, so an overlay's front is its bottom edge.

`overlays` also goes on `[vehicles.all]`, `allied` and `axis`. The most specific entry that sets it gives a vehicle its whole list (tag over side, [variant](#variants-vehicle_variants) over tag), and `overlays = []` removes them. An enemy's overlays show once it is spotted. A save opened without the mod draws the vehicle without them.

Each main-gun shot, hit or miss, sends the [event](#game-events-qmevents) `vehicle_fired(vehicle, target)`. Needs `vehicle_overlays` in `qm_features`, with `vehicles`; a mod that only listens for `vehicle_fired` lists `vehicle_shots`. The [`vehicle-overlays`](#starting-from-a-template) template has a working set.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/urb_engine.lua` (`vehicleMainGunExplo`, `vehicleTracer`).

## Fires: ordnance from a vehicle's gun

`fires` makes the main gun fire an ordnance instead of the game's shell, at the gun's target. The round's `scatter` and [guidance](#guided-rounds-guided) replace the game's hit roll, and it does the ordnance's damage, [`vehicle_damage`](#against-vehicles) included.

`fires` and `vehicle_fired` leave out the `nebel`'s and `landMattress`'s rockets and the autocannons (`bofor`, `flak30`, `flak38`, `flakPanzer`, `sdkfz222`), which are not main guns. Placed guns such as the M5 and the Pak 38 are vehicles too:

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
| `fires` | An `[[ordnance]]` id from the mod (a `thrown`, `rifle` or `launcher` one), or another mod's as `"<mod id>:<id>"`. `""` brings back the game's gun over a less specific entry. |
| `muzzle` | `[x, y]` game pixels from the middle of the vehicle's image, right and down as it lies in its file: where the round leaves. `[0, 0]` unless set. It turns with the turret (the body on a vehicle without one), and goes in the same entry as `fires`. |

`fires` also goes on `[vehicles.all]`, `allied` and `axis`; the most specific entry wins (a [variant's](#variants-vehicle_variants) over its vehicle's). The machine guns stay the game's. Each shot still sends `vehicle_fired`. An id not registered when the gun fires leaves the shot to the game.

Needs `vehicle_shots` in `qm_features`, with `vehicles` and the ordnance's features (`ordnance_tables`; `guided_ordnance` for a guided round). The [`vehicle-guns`](#starting-from-a-template) template has a guided missile and a rocket.

Game files: `includes/urb_engine.lua` (`vehicleMainGunExplo`, `vehicleTracer`).

## Turrets, overlays and guns: `QM.Vehicles`

`QM.Vehicles.set` (and `QM.Vehicles.variant`) takes `turrets`, `overlays`, `fires` and `muzzle`. A turret or overlay takes `image` (an image, or its name) in place of `file`, and a gun's `fires` is the ordnance's full id.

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
| `QM.Vehicles.turrets(vehicle)` | Its turrets now, parents first: `{ id, parent, x, y, angle, target, ammo }` each, `angle` in radians. |
| `QM.Vehicles.aim(vehicle, turret_id, target)` | Gives a turret a target (a soldier or vehicle table), kept while it can take it; `nil` lets it choose again. True when the vehicle has that turret. |
| `QM.Vehicles.overlays(vehicle)` | The overlays it is drawn with, or `nil`. |
| `QM.Vehicles.fires(vehicle)` | What its main gun fires: `{ id, mod, muzzle }`, or `nil` for the game's gun. |

Needs `vehicle_turrets`, `vehicle_overlays` or `vehicle_shots` in `qm_features` for what it uses, with `vehicles`, and `events` for `QM.Events`.

---

# Vehicle wrecks and debris

A destroyed vehicle's wreck and the pieces it throws: `wreck` in `[vehicles]`, a faction vehicle's `husk` and `debris`, and `QM.Vehicles.set`. QM Engine draws first versions from a body image: [Make wreck](#making-a-wreck) and [Make debris](#making-debris).

**What they reach:** one vehicle's wreck (`wreck`, a faction's `husk`) and pieces (`debris`).

**What they don't reach:** the explosion, which stays the game's.

**Modes.** Every [game mode](#game-modes).

## A vehicle's own wreck

A destroyed vehicle leaves the image `<tag>_husk`, with exceptions:
- The `churchill` leaves the `sherman_husk`, so replacing `sprites/churchill_husk.png` changes nothing in a battle.
- The `howitzer`, `germHowitzer` and `landMattress` leave the `m5_husk`.
- The `goliath` leaves only debris.

Some wrecks share a file, so replacing it changes them all:
- `tiger_husk.png` is also the Panther's.
- `stug_husk.png` is also the Wespe's.
- `pak38_husk.png` is also the `nebel`'s, `zb60`'s, `flak38`'s and `m2hb`'s.

Three files are named otherwise: `deuceHusk.png`, `flak30Husk.png` and `m5Husk.png`.

`wreck` gives a vehicle its own wreck wherever the game leaves one:

```toml
[vehicles.m20]
wreck = "vehicles/m20/wreck.png"        # an image file in the mod
```

The image fills the box of the game's wreck for that vehicle. `wreck` takes one vehicle's tag, not `all`, `allied` or `axis`. A save keeps the wreck; without the mod, the game's is drawn. Needs `vehicle_wrecks` in `qm_features`, with `vehicles`.

A faction's [`husk`](#vehicles-vehicles), and a [variant's](#variants-vehicle_variants), works the same way, the vehicles above included.

Game files: `main.lua` (`churchill_husk`, `sherman_husk`, `m5_husk`), `includes/urb_engine.lua` (`churchillExplo`, `landMattressExplo`, `goliathExplo`).

Template: [`events`](#starting-from-a-template).

## Debris

A wreck throws the images `<tag>_debris1` onward. Many vehicles throw other vehicles' pieces as well or instead:
- The `landMattress` throws the `m5`'s.
- The `germHowitzer` throws the `howitzer`'s.
- The `m20` throws the `greyHound`'s and `kubel`'s.
- The `nebel`, `zb60`, `flak38` and `m2hb` throw the `pak38`'s.
- Many throw some of the `opel`'s, `panzer4`'s or `sdkfz`'s.

The horse cart throws only planks.

A faction's [`debris`](#vehicles-vehicles) replaces all of them for its vehicle, in turn, each sized like the first piece it replaces. A [variant's](#variants-vehicle_variants) does the same for the variant. From Lua, `debris` in `QM.Vehicles.set` (images or image names) replaces only the other vehicles' pieces, and an empty list restores the game's:

```lua
QM.Vehicles.set("m20", { debris = { "my_bit1", "my_bit2" } })
```

Name your own images there, not the game's: a game image is resized to the piece it stands in for, wherever the game shows it.

A faction's pieces are the game's `<tag>_debrisN` images, so they also fly wherever the game throws that vehicle's pieces:
- Other vehicles' wrecks (many throw the `panzer4`'s).
- A vehicle damaged by a blast (the `panzer4`'s).
- A destroyed radar base (the `jeep`'s).
- An armored train (the `stug`'s).

Game files: `includes/urb_engine.lua` (`landMattressExplo`, `nebelExplo`, `shermanExplo`), `includes/particlesSystem.lua` (`addParticle`, `radarBase`, `trainArmored`).

Lua: [`QM.Vehicles`](#vehicles-qmvehicles).

---

<!-- group: Battles and the Campaign -->

# Campaign maps and waves

`[campaign]` chooses the map of each Campaign battle. `[[waves]]` and `QM.Waves` send enemies at the squad. Entries of both tables can be limited to part of the Campaign with [`where`](#where-in-the-campaign-where).

**What they reach:**
- Which builder or [map type](#map-types) makes each Campaign map, by step, sector and weight, with its own snow and images (`[campaign]`).
- Enemy soldiers and vehicles added to Classic waves by number or to Campaign battles by step and sector, or replacing the game's own, with a chance each time (`[[waves]]`).
- Soldiers and vehicles spawned from Lua in any battle (`QM.Waves.spawn`).

**What they don't reach:**
- Classic's map: [map types](#map-types) (`[map] types`).
- Special events' maps: each event builds its own.
- The time between Classic waves: a pattern patch ([Change a number in a game line](#change-a-number-in-a-game-line)).
- The player's reinforcements: [commander abilities](#commander-abilities) (`reinforce`) and `QM.Abilities.reinforce`.

**Modes.**
- `[campaign]`: the Campaign.
- `[[waves]]` entries with `wave`: every Classic mode but Trench mode, which has no waves ([Game modes](#game-modes)).
- Entries with `where`: the Campaign battles it holds in.
- Entries with neither: every Classic wave and Campaign battle.
- Entries with both: the Campaign goes by `where` alone. Classic goes by `wave` and by the `modes` and `not_modes` of the `where`; steps and sectors don't count there.

A `where` that gives only modes, with no `wave` beside it, holds at every wave of the Classic modes it names. Mazocore has no `[campaign]` maps and no `[[waves]]`.

## Campaign maps: `[campaign]`

The game has 16 map builders and picks one for each Campaign map by step: the beach for the first battle, the swamp for steps 2 to 4, and so on (table below). `[campaign]` picks the builder for any steps or sectors, sets snow, and shows the mod's images while a map holds:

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
sprites = { bg1 = "art/sand1.png", bg2 = "art/sand2.png" }   # two of the ground patches there, whatever the map
```

| Key | Meaning |
|---|---|
| `snow` | Every map's snow: `true`, `"patchy"` or `false` (below). Unset: the game's chance (about 1 in 7 `forest` maps, half the `ardenne` maps). |
| `maps` | The entries, with the keys below. |

| Entry key | Meaning |
|---|---|
| `where` | Where it holds: a [`where` block](#where-in-the-campaign-where). Every step without one. |
| `builder` | A builder (table below), or a [map type](#map-types-map_types)'s key (another mod's as `<mod id>:<key>`). |
| `weight` | How often it is picked against the other builders that hold at the step; 1 unless set. A sector's weight in `where` replaces it there, and `"always"` beats the others. |
| `snow` | Its map's snow: `true`, `"patchy"` or `false` (below). |
| `sprites` | A game image name and the image file shown in its place while the map holds, sized and placed as a [condition's `sprites`](#battle-conditions-conditions). The ground patches are `bg1` to `bg6`. |

**Snow.** In the game, snow falls only at steps 185 to 215 or under the `cold_day` [condition](#the-games-conditions), and only on a `forest` or `ardenne` map whose chance came up. The ground is snowy (`bgSnow`) at those steps, whatever the map. `snow` sets both the snowfall and the ground, for the map it is given to:

- `true`: snowy ground and snow falling, at any step and in any mode. The map has no grass patches and no mud, so no mud slows soldiers.
- `"patchy"`: the same, with the map's grass patches and mud left on the snow.
- `false`: no snow falling, and the plain ground (`bg`) where the step's would be snowy.

A map type's `background`, or a `sprites` entry for `bg`, is drawn over the snow's ground. From Lua: `QM.Maps.snow(player, value)` as a map is built.

**Which entry.** An Allied faction's entries come first, then each mod's in load order. Of the entries with a builder that hold at a step, one that is `"always"` there is taken. If several are, the last one is taken, and `qm lint` warns. With no `"always"`, one is drawn by weight.

An entry without a builder adds its snow and images to whatever map the step gets.

Snow comes from the first of these that sets it:

1. the taken entry
2. a map type's own `snow`
3. the last entry without a builder that sets it
4. `[campaign]`
5. the game's chance

With Shuffle Maps on, the game picks every map after the first. Snow, and the images of entries without a builder, still apply.

**The first battle.** On another builder the first battle plays like any other: no landing, the squad at the start line, the Germans and replacements arriving as elsewhere, no Hardcore D-Day. A faction's [`[intro]`](#the-opening-intro) date and unit show on black for three seconds, then fade. The map is chosen before either side deploys. A new profile's first field is built before mods load, so the entry's builder builds it again.

The beach at a later step has no landing either. The rest still follows the step: the sector's name, the ground (below), the Germans' gear, which conditions can be drawn. Only the `roer` builder, and a map type that starts from it, has the Roer's river, bridges and wading, wherever it is taken.

**Images.** A map's images stay until the next map is built, and a loaded save shows its map's. A battle condition's image on the same game image draws over the map's. Outside the Campaign nothing changes. Needs `campaign_maps` in `qm_features`, and `campaign_where` for `where` blocks.

| Builder | Sectors (number) |
|---|---|
| `beach` | Omaha Beach (1) |
| `swamp` | Aure Valley (2) |
| `hedgerow` | Hedgerows (3) |
| `town` | St-Lo (4), Elbe River (19) |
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
| `magdeburg` | Magdeburg Corridor (18) |

**How the game builds it.** As a battle starts, the game runs the sector's builder, then rolls for anti-tank guns: Pak 38s, Pak 88s and ZB-60s from step 2, and Pak 36s from step 6. The battle's [conditions](#battle-conditions-conditions) may first lengthen the map or make it night. Enemy soldiers, guns and vehicles, mines and unfound crates stay hidden until spotted.

A battle fought again after a retreat keeps its map. A flanking retreat is the exception: it gives a new map and new conditions.

Builders read the step only to spot the first battle (the landing) and the Roer's steps. Every step of a sector therefore builds the same way, and so do two sectors sharing a builder. QM Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) builds any sector this way, with your entries.

The ground under the map goes by the step, whatever the builder. A `sprites` entry for `bg` replaces whichever image it is.

| Steps | Ground |
|---|---|
| 50 to 61 | `bgBrest` |
| 68 to 84 | `bgBrestActual` |
| 137 to 162 | `mudBg` |
| 185 to 215 | `bgSnow` |
| 232 to 267 | `bgCologne` |
| 300 to 319 | `bgMagdeburg` |
| the others | `bg` |

Game files: `includes/mapBuild.lua` (`generateBiome`, `createForest`, `createArdenne`), `includes/urb_engine.lua` (`mapReset`), `includes/bcChecks.lua` (`menu_goButton`, `affectMap`).

Lua: `QM.Campaign.builder()` gives the battle's builder or map type (`nil` when the game chose). `QM.Campaign.beach()` tells whether the battle starts with the landing. The `map_built` [event](#game-events-qmevents) comes as a Campaign map is built, before the battle's `battle_start`, and only while a loaded mod or faction has a `[campaign]` table. After a battle won it comes twice: the game builds one map behind the debrief and another as the next battle starts. The second is the one that is played.

### The war's length: `length` and `days`

The game's war is won at step 333 and lost on day 333 (steps and days: [`where`](#where-in-the-campaign-where)). `length` and `days` in `[campaign]` move both:

```toml
[campaign]
length = 200        # the war is won at step 200
days = 200          # and lost on day 200 (unset: the same as length)
```

| Key | Meaning |
|---|---|
| `length` | The step that wins the war, 2 to 3330. |
| `days` | The day the war is lost on, 1 to 3330. Unset: the same as `length`. |

The game checks the step against fixed numbers in about 380 places: which sector it is, the Germans' gear and vehicles, events, ribbons, snow, the map built. On a war of another length, each of those checks reads the step of the game's war that this step stands for. The steps are spread evenly from step 1 to the last. In a 200-step war, step 100 stands for step 166, so the squad meets the game's content at the same points of the war, only sooner.

- A check for one exact step, such as leaving the beach at step 2, holds once, at the first step that stands for it.
- Each sector's ribbon comes as the war reaches the sector. The game gives it for the battle that brings the war to the sector's first step or past it (the last one at step 300). A battle won gives one ribbon at most: where a shorter war passes two sectors at once, the second comes at the next battle won.
- A war under 96 steps can have no step for the shortest sectors, the Aure Valley and the Siegfried Line first. `qm lint` names the sectors that never come.
- These go by the step it stands for: the top bar's count through the sector, the debrief's sector, `sectors` in a [`where` block](#where-in-the-campaign-where) and the snowy ground. `steps` in a `where` block are this war's own.
- Comparisons of steps with days stay this war's own: how many days ahead the squad is, and the limit that holds the step to at most eleven ahead of the day. A war whose `days` is more than ten under its `length` can't be won; `qm lint` warns.

An Allied faction's `[campaign]` comes first, then each mod's in load order; the last that sets a key wins. Nothing changes outside the Campaign. Needs `campaign_length` in `qm_features`, as well as `campaign_maps`.

Lua: `QM.Campaign.length()` and `QM.Campaign.days()` give the war's end. `QM.Campaign.setLength(mod_id, length, days)` sets them from a mod's own code, for an option say, and `QM.Campaign.setLength(mod_id)` takes them back.

The last one set wins. A mod's Lua files load before the tables, so a `length` in any `[campaign]`, your own too, wins over a call made as the file loads. Leave `length` and `days` out of your table when Lua sets them.

A save keeps its step, but not the length. A war that changes length halfway moves what its steps stand for, so offer the choice for a new war.

`QM.Campaign.vanillaStep(step)` gives the step of the game's war that a step stands for (the step now if left out). `QM.Campaign.stepOf(vanilla_step)` gives the first step that stands for one.

```lua
-- A short war as the player's option (a checkbox short_war in config.toml).
local s = QM.settings and QM.settings.example_mod
if s and s.short_war then
  QM.Campaign.setLength("example_mod", 120)
end
```

Template: [`campaign-maps`](#starting-from-a-template).

## The enemy's waves: `[[waves]]`

In Classic the game sends a wave every minute plus a second for each German on the field (three times as fast in Rush). Waves grow bigger and bring more vehicles as they go on.

A Campaign battle starts with 30 soldiers spread over the map, topped up when it is fought again. Under the `h_hour` condition there are 45; `reinforced_positions` adds 5 and `scattered_positions` takes 5 off. In the Magdeburg Corridor more may join them in the houses.

`[[waves]]` adds soldiers of any enemy unit, and enemy vehicles, or replaces the game's own. Entries go by wave in Classic and by [`where`](#where-in-the-campaign-where) in the Campaign:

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
mode = "replace"                        # the game's 30 soldiers are left out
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
| `wave` | Classic: the wave (1 is the first), or `[from, to]`. |
| `where` | The Campaign: a [`where` block](#where-in-the-campaign-where). For its modes in Classic, and entries with both or neither, see Modes above. |
| `units` | Soldiers: `unit` (table below), `count`, `class` and `weapon`. |
| `vehicles` | Vehicles: `tag` (an enemy vehicle, as in [`[vehicles]`](#vehicle-numbers-vehicles)) and `count`. |
| `mode` | `add` (the default), or `replace`: the game's soldiers are left out when the entry has `units`, its vehicles when it has `vehicles` (limits below). |
| `chance` | The chance in 100 that it comes, each wave or battle it holds in (100). Whole numbers: under 1 it never comes. |
| `formation` | Its soldiers come in this [formation](#formations-formations-and-qmformations) and keep it. Needs `formations`. |

In `units` and `vehicles`:

- `count`: a number, or `[min, max]` drawn each time; 1 unless set.
- `class` (`units`): `gunner` with the game's machine gun, or `sniper` with its scoped rifle.
- `weapon` (`units`): a weapon tag, in place of the game's.

Vehicles arrive as the game's do: most from the far end, anti-tank and flak guns somewhere on the map. `r35`, `armoredCannon` and `brestCannon` need a place: send those with `QM.Waves.spawn` and x, y. `qm lint` warns when an entry has one.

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

Each soldier starts as a plain one with the step's or wave's skill, health and gear. The game's own function then makes him the unit, so an SS soldier has the SS's health, morale and guns. A faction's art for the unit applies.

As a Campaign battle starts, the game can turn plain soldiers on the map into other units, and `base` soldiers of an entry are among those it takes. Each German there has a 1 in 100 chance to bring in a squad of SS, Luftwaffe or Fallschirmjäger. From step 19 each can also bring in Volkssturm or Volksgrenadiers, a chance that grows with the step to about 3.5 in 100 at the war's end.

In the Magdeburg Corridor (steps 300 to 319) the game then makes every German on the map Volkssturm as the battle starts, with half the health and morale, whatever his unit. A `volks` soldier is halved twice. This doesn't happen under the `hard_case` condition.

**Classic.** Every entry that holds at a wave comes, by its `chance`, where the game sends that wave. `replace` drops the wave's regular soldiers and its main vehicle roll. The game's rarer extras still come: special squads, placed guns, the combined force sent against a big squad. The few soldiers on the field before the first wave don't count as a wave, so entries neither add to them nor replace them.

**The Campaign.** The entries that hold come as a battle starts. When it is fought again after a retreat, each entry that came is topped up to its count; a loaded save knows which came.

`replace` with `units` drops the game's 30 (or 45) soldiers. It leaves these in:

- the game's vehicles, which come from the map (anti-tank guns) and the battle's conditions (tanks)
- the other enemies conditions send, such as a Luftwaffe squad
- those who join in the Magdeburg Corridor's houses

An entry with only `vehicles` leaves nothing out there.

Before step 6 the game's spawn functions send no `sdkfz` or `stug`, and a `bike` for a `tiger` or `brestCannon`. At step 1 most other vehicles don't come either ([the list](#vehicle-numbers-vehicles)).

Under the `the_crucible` condition the game takes every German soldier and some of the enemy vehicles off the map, an entry's too. It sends six Brandenburgers in their place.

**Factions.** An Axis faction can have `[[waves]]`, as can a two-sided file (at its top level or in the German side's block). Its entries come before the mods'.

Needs `wave_tables` in `qm_features`: QuarterMaster adds the hooks that leave the game's own out only for a mod that lists it. `where` blocks need `campaign_where` too.

Game files: `includes/mnb2.lua` (`spawnMNB2Wave`), `includes/urb_engine.lua` (`resetEnemies`, `replenishEnemies`), `includes/ai.lua` (`spawnAxisTroops`, `officify`, `createSS`).

Lua: [`QM.Waves`](#the-enemys-waves-qmwaves).

Template: [`waves`](#starting-from-a-template).

## The enemy's waves: `QM.Waves`

`QM.Waves` makes enemy soldiers of any unit the game's way, and sends [`[[waves]]`](#the-enemys-waves-waves) entries at any time:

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
| `QM.Waves.soldier(unit, x, y[, class[, weapon]])` | One enemy soldier of a `[[waves]]` unit at x, y, with a class (`gunner`, `sniper`) and weapon if given. Returns him, or `nil`. |
| `QM.Waves.spawn(entry[, x, y])` | Sends an entry's `units` and `vehicles`, counts drawn as in `[[waves]]`, within 60 pixels of x, y if given. Returns the soldiers and the vehicles. |
| `QM.Waves.spawn_at(entry, spot[, top[, most]])` | The same, each soldier and vehicle at the `x, y` that `spot()` returns. `most` caps the lot. |
| `QM.Waves.matching([wave])` | Every mod's and faction's entries that hold at a Classic wave, or, with none, in the Campaign battle now. `chance` is not rolled. |
| `QM.Waves.list()` | Every entry. |
| `QM.Waves.UNITS` | Each unit and the tag the game gives its soldiers. |

Without x, y, `QM.Waves.spawn` sends soldiers where the game sends the enemy: the next Classic wave's place, or across a Campaign map. Vehicles come where their own kind arrives.

With `top`, `QM.Waves.spawn_at` sends only up to the entry's counts, less those of it still alive. Give the entry an `id` of its own then, since every Lua entry without one counts as `lua`.

Soldiers and vehicles an entry made carry `qmWave`: the entry's id and their place in its list. Needs `wave_tables` in `qm_features`.

---

# Battle conditions

Each Campaign battle draws three conditions and shows them in its briefing. Change them with `[conditions]` in `qm.toml` or `QM.Conditions` from Lua. A condition can also set an [objective](#objectives).

**What they reach:**
- The game's conditions: title, icon, draw weight, removal (`weight`, `remove`).
- Your own: game conditions' effects (`like`), side buffs, vehicle swaps, loot, ordnance, placed objects, an [objective](#objectives), the game's battle numbers (`bc_mods`), darkness and blocked call-ins (`blocks`).
- Where in the Campaign each is drawn ([`where`](#where-in-the-campaign-where)).

**What they don't reach:** how many are drawn (always three), and Classic, which draws none: a change for one Classic battle is code ([Game modes](#changing-one-mode-only)).

**Modes.** The Campaign only ([Game modes](#game-modes)).

## Battle conditions: `[conditions]`

`[conditions]` adds conditions to the draw and changes or removes [the game's 74](#the-games-conditions) by name:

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
text = "Rain and deep mud: everyone is slower, and no Shermans or Panzer IVs come."
like = "rainy_day"                      # everything the game's Rainy Day does too
buffs = { both = { reaction_bonus = -15 } }   # every soldier of both sides holds it: slower to react
bc_mods = { allies_speed = -10, axis_speed = -10 }   # and slower on his feet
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
| `title`, `text` | Shown in the briefing when the mouse is on the icon. A new condition needs a title. |
| `icon` | Briefing image: an image file or a game image's name. A file is drawn at the game's icon size (76 by 76), whatever its resolution. Unset, a new condition shows the icon of the game's first condition. |
| `weight` | Draw weight; a game condition's is 1. 0: never drawn. |
| `remove` | `true` on a game condition: never drawn (more below the table). |
| `like` | For a new condition only (`qm lint` warns on a game condition): game conditions whose effects it also has, by name or number (`"rainy_day"` or `["rainy_day", 5]`). Wherever the game checks for one of them, the answer is yes. |
| `buffs` | `allied`, `axis` or `both`: a [buff](#buffs-buffs) (a name or a table of numbers) every soldier of that side holds while the condition holds. |
| `vehicle_swap` | Vehicle tag: what the game sends instead while the condition holds, as a [vehicle's `swap`](#vehicle-numbers-vehicles) (a tag, `"none"` or weights). |
| `loot` | `[{ item, count, at }]`: loot laid at battle start, by loot name (`loot_panzerFaust`). `count` is 1 unless set. |
| `ordnance` | `[{ id, count, at }]`: ordnance called in at battle start, your mod's by id, another's by full id. `count` is 1 unless set. Repeats and sides: [below](#call-ins-through-the-battle). |
| `place` | Objects put on the map at battle start, as a [`place` list](#objects-on-the-map-map-and-place), such as sandbags at the start line. Needs `placed_objects`. |
| `objective` | A task for double experience or none ([Objectives](#objectives-what-the-squad-has-to-do)). Needs `objectives`. |
| `not_with` | Conditions never drawn with this one: the game's by name (`["rainy_day"]`), this file's by key, another mod's as `"<mod id>:<key>"`. It is enough that one of the two names the other. |
| `sprites` | Game images, each replaced by a file while the condition holds ([below](#images-while-it-holds-sprites)). |
| `where` | Where in the Campaign it is drawn, by step and sector ([`where` block](#where-in-the-campaign-where)). A sector's weight there replaces `weight`. `"always"` draws it in every battle there, ahead of the rest and whatever `not_with` says. |

**`at`** is an area. Each item or call-in gets a random spot in it:

| `at` | Area |
|---|---|
| `start` | The start line, x 100 to 400. The default for loot. |
| `front` | Within 200 of the foremost Allied soldier. |
| `line` | Within 50 of the foremost Allied soldier. |
| `middle` | Within 200 of half the map's length (since 4.0.0). |
| `enemy` | The far half of the map. The default for ordnance. |
| `anywhere` | Anywhere on the map. |
| `squad` | Around a living soldier of the side fired on, else `front`. For loot, that is an enemy soldier. |

At battle start the squad is still at the start line, so `front` and `line` are there too. In the Campaign's first battle the squad comes in by boat and lands past `start`. For any other spot, handle the `condition_start` [event](#game-events-qmevents) in Lua.

**`remove`.** The game turns some drawn conditions into others: `tip_of_the_spear` and `rear_echellon` become each other by how the Campaign stands, and in the Campaign's first battle `violence_of_action` becomes `warm_meal`. A removed condition never comes that way either: the one that would become it isn't drawn then. A `weight` of 0 works the same way. With fewer than three conditions left to draw from, the briefing shows an empty card for each that is missing.

**`loot`** lies for 999 seconds, then until no Allied soldier is within 500 of it. It is laid once per draw: a mission retried after a retreat gets no new loot.

**`ordnance`** takes these:

- An [`[[ordnance]]`](#ordnance-ordnance-and-explosions) of kind `artillery`, `airstrike` or `drop`.
- A [drone](#drones-loiter) (`loiter`).
- An [aircraft that lands](#aircraft-that-land-lands) (`lands`).
- A [guided](#guided-rounds-guided) round, fired in from its side's screen edge.

In Lua a new condition is `<mod id>:<key>`. Its number is fixed, so saves keep it. With the mod gone, a save's drawn condition is replaced by a random game condition.

Needs `conditions` in `qm_features`. Some keys need more:

| Key | Also needs |
|---|---|
| `ordnance` | `ordnance` |
| `every`, `first`, `times`, `by`, and `at` with `squad` or `line` | `condition_call_ins` |
| An `icon` file | `icon_files` |
| `sprites` | `condition_sprites` |
| `where` | `campaign_where` |
| `bc_mods`, `darkness`, `blocks` | `condition_keys` |
| `place` | `placed_objects` |
| `objective` | `objectives` |

Game files: `includes/bcChecks.lua` (`setNewBc`, `affectBc`, `checkBc`, `bcReset`), `includes/campaignBriefing.lua` (`conditions`), `includes/localisation.lua` (`conditionTitle_1`, `conditionText_1`), `main.lua` (`cond1`).

Lua: [`QM.Conditions`](#battle-conditions-qmconditions). Template: [`faction-fire-support`](#starting-from-a-template).

### Call-ins through the battle

An `ordnance` entry also takes:

| Key | Meaning |
|---|---|
| `every` | Seconds between call-ins (5 or more), or `[min, max]` for a random wait. Unset: once, at battle start. |
| `first` | With `every`: seconds before the first. Unset: one `every` wait; 0: at battle start. |
| `times` | With `every`: the most times it comes. Unset: all battle. |
| `by` | `"allied"` (the default) or `"axis"`. With `"axis"`, `squad` means around an Allied soldier. |

Each call-in brings `count`, each on its own spot. Call-ins stop when the battle ends.

A battle resumed from the menu or a save, or fought again after a retreat, begins its call-ins anew. Those without `every` come once more, and `first` and `times` count from the start.

Axis air strikes fly as the game's Stuka, with its sound and the soldiers' warning. Axis drops fly as its Ju 52.

A call-in's explosions carry the ordnance id (`qmOrdnance`). A barrage's, an air strike's and a downed landing aircraft's also carry the side (`qmSide`). [`ordnance_fired`](#game-events-qmevents) gets the side as a third argument.

Needs `condition_call_ins` in `qm_features`.

Game files: `includes/urb_engine.lua` (`stukaStrafe`, `addPlane`).

### Images while it holds: `sprites`

`sprites` maps game images, by global name, to files drawn in their place while the condition holds. A file is drawn at the size of the image it replaces, whatever its resolution. A table sets a size (`size`, `scale` or `like`, see [Image resolution and size](#image-resolution-and-size)) or a placement (`offset`, `draw_size`, `rotate`, `flip`, see [Lining an image up](#lining-an-image-up)):

```toml
[conditions.moonlight]
title = "MOONLIGHT"
text = "A full moon over the field."
like = "night_op"                       # the game's night...
sprites = { nightSky = { file = "art/moonlight.png", offset = [0, -4] } }   # ...lit by the moon
```

The images show from the start of the battle until the next conditions are drawn, and come back with a loaded save. If two drawn conditions set one image, the later wins.

A game condition changed by name takes `sprites` too. It takes every other key but `like`, on top of its own effects.

The game draws weather only while it is on:

- Clouds (`cloud1` to `cloud4`) under Heavy Clouds.
- Rain (`rain1` to `rain16`) under Rainy Day.
- `nightSky` at night or with [`darkness`](#game-numbers-darkness-and-blocks).

To replace them, make the condition `like` one of those, or turn the weather on with [`bc_mods`](#game-numbers-darkness-and-blocks) (`dark_clouds`, `rain`, `night`).

`qm lint` warns about an image name the game lacks and lists the nearest. Needs `condition_sprites` in `qm_features`.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/bcChecks.lua` (`affectBc`), `main.lua` (`love.load`, `nightSky`).

### Game numbers, darkness and blocks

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
| `bc_mods` | The game's battle-condition numbers by name (tables below), added to what its own conditions set. |
| `darkness` | Draws the battle dark, from 0 (day) to 1 (as dark as the game's night). |
| `blocks` | Call-ins refused: `artillery`, `airstrike`, `spotter`, `supply` or `armour`. A plain list is the Allies'. A table gives `allied`, `axis` and `both` lists. |

**Numbers.** As the battle starts, the game adds up its three conditions' numbers, and each `bc_mods` is added on top. This happens once: restarting the battle or loading a save adds nothing. Most numbers are read at that moment, and some are used up (a morale gift, guns on the map). The rest work all battle.

A flag is set, not added, so `night = 0` turns off another condition's night. "Germans" means the Axis side, whatever faction holds it. Kill zones, the bridge and the manor have no number: use `like` with `killzones`, `a_bridge_too_far` or `vultures_nest`.

**The Campaign's first battle** lacks some of them:

- `escort` and `supply` put down no lieutenant and no crate there, so a win pays no experience. Keep them out with `where = { not_in = ["omaha_beach"] }`.
- `titan`, `tiger_fight`, `axis_traverse`, the guns (`pak88`, `pak40`, `pak36`) and the free supply drop of `extra_item` do nothing there.

| Name | What it does |
|---|---|
| `allies_speed`, `axis_speed` | Added to move speed (85 for most soldiers, less weapon bulk). For the Allies, only the player's soldiers. |
| `allies_detect`, `axis_detect` | Percent more sight range for soldiers. |
| `allies_jam`, `axis_jam` | Percent more jam chance. |
| `allies_burst_length`, `axis_burst_length` | Percent more rounds per burst, only for a soldier with a burst bonus from a buff, such as the bipod's. |
| `allies_surprised`, `axis_surprised` | Percent slower reactions. |
| `allies_morale_regen` | Added to the 24% chance an Allied soldier under 50 morale regains a point at each check. |
| `allies_morale_buff` | Added to the squad's morale at battle start. |
| `allies_max_health`, `axis_max_health` | Added to maximum health at battle start, and health is refilled to it. For the Allies, only the player's soldiers. |
| `allies_hp_bonus` | Added to the squad's health at battle start. |
| `axis_skill` | Added to German skill at battle start. |
| `axis_troop_bonus` | Added to how many Germans the battle starts with (30, or 45 in a full assault). |
| `allies_no_air`, `axis_no_air` | Percent chance that side's air call is cancelled (100: always). The strafing runs of a German counter-attack go by `allies_no_air`. |
| `axis_air_repeat` | Percent chance a German strafing run, Stuka or leaflet drop comes again. Above 0, a Luftwaffe squad also joins the battle. |
| `axis_no_gear` | Percent chance a new German soldier has no special gear. |
| `allies_traverse`, `axis_traverse` | Each second, a chance of 3 times this, less 1, in 1000 that a vehicle of that side crosses the field. |
| `arty` | Each second, a chance of this in 240 of a German barrage somewhere on the field. |
| `spawn_fj` | Percent chance a German death brings a paratrooper drop at the Allied front. Above 0, a drop zone may also be placed on the map. |
| `spawn_jagers` | Percent chance a German death brings 4 to 8 Jager behind the Allied front. In the Campaign, no more come than are left from earlier battles. |
| `spawn_haltrack_on_death` | Percent chance a German death brings a German halftrack. |
| `gravy` | Percent chance a German death brings an Allied Weasel. |
| `partisan` | Percent chance partisans join when an Allied soldier spots an enemy. |
| `replacement` | This many dead squad members are each replaced by a recruit at the start line. |
| `field_increase` | Percent longer map. |
| `team_cap` | Win with at least this many in the squad for double experience. With fewer, experience stays as it is. |
| `time_cap` | Win within this many seconds for double experience, else none. |
| `xp_gift` | Experience given to the commander at battle start. |
| `extra_item` | More items in supply crates, and one free supply drop within 12 minutes. |
| `voluntold` | This many of the first soldiers start with 5 less morale and a little experience. |
| `master_sniper` | This many Germans at the start become elite snipers. |
| `spear_tip` | This many more Germans, in one group. |
| `rear_gear` | This many fewer Germans at the start. |
| `pak88`, `pak36` | This many 88 or Pak 36 guns on the map. |
| `pak40` | This many Pak 38 guns (`pak38`); the game's text calls them Pak 38/40. |
| `jeep`, `stuart` | This many Allied jeeps or Stuarts. |
| `mine` | This many minefields. |
| `uxo` | This many unexploded shells, with craters. |
| `fort` | Above 0: this many sandbag walls added. Below 0, whatever the number: most of the map's sandbags and trenches removed. |
| `flag_all_enemies` | German vehicles marked for 30 seconds per point; spotter planes fly over. |

Above 0, `team_cap` also raises the cost of a loss: a squad member's death costs those near him at least twice the morale.

`extra_item` adds its number to each supply drop called before the first crate is opened. That first crate holds up to this many more again. Crates called in later get nothing extra.

The rest are flags, `1` (on) or `0` (off):

| Name | What it does |
|---|---|
| `night` | Dark, with half sight range (not with the IR StG 44). Muzzle flashes mark shooters only briefly. No German counter-attacks. |
| `rain` | Rain particles and sound. Small fires may go out. |
| `dark_clouds` | Clouds over the field, with thunder if it also rains. |
| `blind` | The briefing hides the battle conditions. Set here it usually comes too late for that: use `like = "no_brief"`. |
| `assault` | A full assault: 45 Germans near the end line, and Allied paratroopers alongside the squad. |
| `last_stand` | The Germans hold near the end line. |
| `brandies` | Six Brandenburg soldiers in place of the battle's other Germans. |
| `escort` | A new lieutenant to keep alive: double experience, else none. |
| `link` | Reach the middle of the map within 5 minutes: double experience, else none. |
| `supply` | Carry the supply crate: double experience, else none. |
| `titan` | A howitzer duel, two on each side. |
| `tiger_fight` | A Tiger, then a Sherman platoon. |
| `tank_hunter` | Each time an Allied vehicle fires, a 2% chance of a German tank-hunter crew. |
| `maverick` | Three free Allied planes. |
| `standard` | Allied soldiers with captured German weapons or training Springfields get the M1 (gunners the BAR). |
| `start_boys` | A Boys anti-tank rifle at the start. |
| `start_gun_crate` | A gun crate at the start. |
| `wire_cutter` | The player's soldiers carry wire cutters. |

**Darkness** draws the game's night at that strength, fire light included. It changes only the look: the night's rules need `bc_mods = { night = 1 }`. With both, `darkness` sets how dark the night looks, and 0 hides it. If two conditions set `darkness`, the darker wins.

**Blocks** refuse a call-in as the game refuses an air strike under its own conditions. It doesn't come, and the player gets a sound and the game's message ("Artillery cancelled due to battle conditions!!" or the like). A refused ability button keeps its charge and cooldown. What each kind covers:

| Kind | Allies | Axis |
|---|---|---|
| `artillery` | Mortar, artillery, smoke, white phosphorus and airburst barrages, from abilities and the radioman's calls. The howitzer and Land Mattress abilities. | German barrages: counter-attack shelling, the Barrage condition's, kill zones and flare calls |
| `airstrike` | Strafing runs, bombing, B-17s, P-38s, P-47s, airborne drops and air support | Strafing runs, Stukas, paratrooper drops, propaganda leaflets and the Me 262 |
| `spotter` | The spotter plane | The German spotter plane |
| `supply` | Supply drops | Nothing: the Germans have none |
| `armour` | Abilities that bring a fighting vehicle | The German radioman's calls for help: vehicles mostly, from motorbikes to tanks |

The white phosphorus of a German counter-attack counts as the Allies' `artillery`, so block it on that side.

A mod's [ordnance](#ordnance-ordnance-and-explosions) is refused by kind:

- `artillery` as `artillery`.
- `airstrike`, `loiter` and `lands` as `airstrike`.
- `drop` as `supply`.

Guided rounds are never refused. A mod ability that brings a vehicle counts as `armour`.

`bc_mods`, `darkness` and `blocks` each need `condition_keys` in `qm_features`, and work only in the Campaign.

Game files: `includes/bcChecks.lua` (`affectBc`, `affectMap`, `menu_goButton`, `bcDetectBonus`), `includes/urb_engine.lua` (`postMissionAdmin`, `resetEnemies`, `death`, `updateLight`), `includes/drawFiles.lua` (`drawState0`), `includes/localisation.lua` (`noAirTxt`).

### The game's conditions

Names for `[conditions]`, numbers for Lua:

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

Some do less than their briefing says, also as a `like`:

- `old_maps` and `new_maps` change nothing.
- `day_of_defeat` only gives the Germans the morale another condition gives the squad.
- `rear_echellon` takes Germans away only while the Campaign is ahead of schedule, and the game draws it only when it is behind.

Game files: `includes/bcChecks.lua` (`affectBc`), `includes/localisation.lua` (`conditionTitle_1` to `conditionTitle_74`).

## Battle conditions: `QM.Conditions`

The same [conditions](#battle-conditions-conditions) from Lua, plus `on_start = function()`, run as the battle starts:

```lua
QM.Conditions.define("example_mod:fog", { title = "FOG OF WAR",
  text = "Thick fog: nobody sees far.", like = { "heavy_clouds" }, weight = 2,
  bc_mods = { allies_detect = -30, axis_detect = -30 } })  -- condition_keys

QM.Events.on("condition_start", function(id)
  if id == "example_mod:fog" then print("[Example Mod] the fog rolls in") end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Conditions.define(id, keys)` | A new condition with `[conditions]` keys and `on_start`. Some keys take other values here (below the table). Returns its number. |
| `QM.Conditions.change(condition, keys)` | Changes a game condition, by name or number (1 to 74); `remove = true` stops it being drawn. |
| `QM.Conditions.get(condition)` | A copy of its keys as they stand, mods' and factions' changes included, or `nil` if unknown. |
| `QM.Conditions.drawn()` | The drawn conditions: a list of `{ id, number }`. |
| `QM.Conditions.holds(condition)` | Whether one is drawn now. `QM.Conditions.GAME` lists the game's by number. |
| `QM.Conditions.refuses(kind, side)` | The drawn condition that [blocks](#game-numbers-darkness-and-blocks) `kind` for `side` (`"allied"` unless given) now, or `false`. |
| `QM.Conditions.place(at, by)` | x and y of a random spot in an `at` area. `by` (`"allied"` or `"axis"`) says whose fire it is, for `squad`. |

In `define` and `change`:

- `icon` is an image's name.
- `sprites` names images (`{ image = img, scale = 2 }` for a size or placement).
- `buffs` names buffs already defined.
- `ordnance` ids are full ids.

To build on what is there, edit the copy from `get` and pass it to `change` (`define` for a mod's own), for instance to scale each sector's weight in its `where`.

At battle start, `condition_start` is sent once per drawn condition, with its id and number, and `on_start` runs. Both come again when the battle is resumed or fought again. `player.missionTime == 0` tells a battle that begins from one that is resumed.

Needs `conditions` in `qm_features`, and `events` for `QM.Events`.

### Other conditions while a battle runs: `QM.Conditions.set`

`QM.Conditions.set(list)` gives a running battle other conditions, in the Campaign and in a [mod's own mode](#making-a-game-mode). The battle has these from then on and no others:

```lua
QM.Events.on("battle_start", function()
  QM.Events.after(300, function()
    QM.Conditions.set({ "night_op", "rainy_day", "example_mod:fog" })
  end, "example_mod")
end, "example_mod")
```

- The list takes the game's conditions by name and a mod's as `<mod id>:<key>`, any number of them. `{}` ends them all. The briefing has room for the first three.
- It returns `true`, or `false` with a line in the log when a name is wrong or the battle has no conditions (Classic, Trench mode, Mazocore). Then nothing changes.
- Night, rain and dark clouds come and go at once, with their sounds. So do `darkness`, `sprites`, `buffs`, `vehicle_swap` and `blocks` of a mod's conditions, and the numbers that count all through a battle: speed, detection, jams, burst length, surprise, reinforcements, aircraft and artillery.
- What the game does only as a battle starts or ends neither comes nor goes: guns, mines, crates, bridges, extra health, the time limit, a rescue. A condition of the game's that is nothing else, such as `a_bridge_too_far`, does nothing here.
- A mod's condition that is new begins as it would with the battle: its `loot`, `ordnance`, `place` and `objective`, `on_start`, and the `condition_start` event. One that was there before goes on.
- One that goes sends `condition_end`, with its id and number. Its call-ins stop and an objective not yet met is dropped. What it put on the map stays.
- They are in the battle's save, and stay when the squad retreats and tries again.

Needs `change_conditions` in `qm_features`.

---

# Objectives

An objective is a task a [battle condition](#battle-conditions) sets for its battle: `objective` in `[conditions]`, or `QM.Objectives` from Lua. An area or object of a map type can carry one too ([Zones and spawns](#zones-and-spawns)).

**What they reach:** seven kinds of task (`kind`), each with its own target, time limit and reward. The battle's experience is multiplied by `reward` when the task is met, and by `fail` when it is not.

**What they don't reach:** rewards other than the battle's experience; handle [`objective_met`](#game-events-qmevents) for those.

**Modes.** A condition's objective comes only in the Campaign. `QM.Objectives.begin` works in any battle of every [game mode](#game-modes), but only a won Campaign battle changes the experience. Elsewhere an objective only shows its lines and sends its events. In Trench mode nobody meets `reach` or `hold`, since the player commands no soldiers there.

## Objectives: what the squad has to do

An `objective` works like the game's LINK UP, SECONDARY DUTIES and BUTTER BAR:

```toml
[conditions.destroy_the_workshop]
title = "DESTROY THE WORKSHOP"
text = "The enemy mends his tanks in a workshop in our sector. Blow it up: x2 XP, 0 XP if it still stands."
objective = { kind = "destroy", target = { object = "mediumGermanBuilding", at = "enemy" } }

[conditions.wounded_man]
title = "WOUNDED MAN"
text = "A wounded soldier has to reach the aid station at the start line alive."
objective = { kind = "escort", from = [3000, 360], target = "start", name = "the wounded", minutes = 10 }

[conditions.hold_the_corner]
title = "HOLD THE CORNER"
text = "Hold the crossing for three minutes with no enemy in it."
objective = { kind = "hold", target = { object = "sandBags", at = "anywhere" }, seconds = 180, radius = 200, reward = 1.5 }
```

| Key | Meaning |
|---|---|
| `kind` | What it asks (table below). |
| `target` | Where: a place (`front`, `enemy`, `anywhere`, `start` or `line`), `[x, y]`, or an object put down as the marker (below the table). Every kind but `timer` and `carry` needs one. |
| `radius` | How near counts: 150 unless set. |
| `minutes` | Time limit from when the objective begins (battle start, for a condition's). Running out fails it. `timer` needs it. |
| `seconds` | `hold`: total time held. `clear`: time clear without a break. Both need it. |
| `reward` | Multiplies the battle's experience when met: 2 unless set. |
| `fail` | Multiplies it when not met: 0 (no experience at all) unless set. 1 takes nothing away. |
| `text` | A line on screen when it begins. |
| `met_text`, `failed_text` | Lines on screen when met or failed. Unset: "Objective met: " or "Objective failed: " and the condition's title. |
| `from` | `carry`: where the crate lies. `escort`: where the escort starts. A place or `[x, y]`; `start` unless set. |
| `unit` | `escort`: a soldier of one of the player's side's units: `base` (unless set), `sarge`, `para`, `french` or `grunt`. |
| `name` | `escort`: the soldier's name. |
| `vehicle` | `escort`, in place of `unit`: an Allied vehicle the game spawns, by tag (`deuce`, `ambulance` ...). |

An object as the `target` is a [`place` entry](#objects-on-the-map-map-and-place) with one object (`object`, `image`, `at` and the rest). Its `at` is `front` unless set. It needs `placed_objects` in `qm_features`.

In Lua a missing `target` is a random spot in `enemy`, and missing `seconds` are 60 for `hold` and 10 for `clear`.

A condition's objective begins with the battle, when the squad is still at the start line, so `front` and `line` are there too. For ground to fight for, use `enemy`, `anywhere` or `[x, y]`.

| Kind | Met when | Failed when | Uses |
|---|---|---|---|
| `reach` | A squad soldier is within the radius of the target. | The minutes run out, or the battle ends first. | `target` |
| `hold` | The squad is at the target with no enemy there, for `seconds` in total. | As `reach`. | `target`, `seconds` |
| `destroy` | The target object is blown up, or its building brought down. | As `reach`. | `target`: a standing object, not a flat one |
| `timer` | The battle is won within the minutes. | The minutes run out. | `minutes` |
| `carry` | A soldier carrying the game's supply crate reaches the target. With no target: the battle is won with the crate carried. | As `reach`. | `from`, `target` |
| `escort` | The escort reaches the target. | It dies (or the vehicle is destroyed), or as `reach`. | `from`, `target` |
| `clear` | No enemy is within the radius of the target for `seconds` without a break. | As `reach`. | `target`, `seconds` |

The crate of `carry` lies for 999 seconds, and for 60 once its carrier goes down and drops it. After that it goes when no Allied soldier is within 500. A crate brought to its target is used up.

The escort moves by the game's own orders, never more than 100 ahead of the squad's front.

An objective still open when a Campaign battle is won is met or failed then. Its event is sent, with no line on screen. A battle lost or left by retreating drops its open objectives with no event, and they begin anew when it is fought again.

Outside the Campaign nothing is decided at the battle's end. There, `timer`, and `carry` with no target, can only fail.

Each objective in a battle multiplies the experience, and a battle loaded from a save carries on with them. The game's own objective conditions work as before.

Needs `objectives` in `qm_features`. QuarterMaster adds the experience hook only for a mod that lists it.

Game files: `includes/urb_engine.lua` (`postMissionAdmin`, `createLT`, `alliedFrontLine`), `includes/particlesSystem.lua` (`createLootByName`), `includes/bcChecks.lua` (`menu_goButton`).

Lua: [`QM.Objectives`](#objectives-qmobjectives), and the events `objective_met` and `objective_failed`. Template: [`objectives`](#starting-from-a-template).

## Objectives: `QM.Objectives`

Begin an [objective](#objectives-what-the-squad-has-to-do) from Lua at any point in a battle, or meet and fail tasks your mod checks itself. For a task of your own, begin a `reach` with its target off the map, which only `complete` can meet:

```lua
QM.Events.on("battle_start", function()
  QM.Objectives.begin({ kind = "reach", target = "enemy", minutes = 8, reward = 1.5, fail = 1,
    title = "THE DOWNED CREW", text = "Find the downed crew." }, "example_mod:crew")
  QM.Objectives.begin({ kind = "reach", target = { -5000, 0 }, reward = 1.5, fail = 1,
    title = "THE OFFICER", text = "Kill a German officer." }, "example_mod:officer")
end, "example_mod")

QM.Events.on("soldier_killed", function(victim)  -- combat_events
  if victim.tag == "officer" then QM.Objectives.complete("example_mod:officer") end
end, "example_mod")

QM.Events.on("objective_met", function(id, kind)
  print("[Example Mod] objective met: " .. id .. " (" .. kind .. ")")
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Objectives.begin(def, id)` | Begins an objective that lasts until the battle ends, and returns its state. The same id begun again in one battle carries on with the first. |
| `QM.Objectives.complete(id)`, `QM.Objectives.fail(id)` | Met or failed now, if still open. A condition's objective has the condition's id, such as `example_mod:hold_the_corner`. |
| `QM.Objectives.get(id)` | Its state: `kind`, `state` (`"active"`, `"met"` or `"failed"`), `x`, `y`, `r` and `held` (seconds held or clear). |
| `QM.Objectives.list()` | Every objective of the battle. |

`def` takes the keys of `objective`, plus two more: `title` for its lines, and `box = { x0, y0, x1, y1 }`, an area in place of the radius.

The states are kept in the save. Needs `objectives` in `qm_features`, `events` for `QM.Events` and `combat_events` for `soldier_killed`.

---

# Making a game mode

A game mode of the mod's own: a card on the main menu, a page, a save apart from the player's, and battles started from a table. `[[game_modes]]` in `qm.toml` makes a whole mode; `QM.Mode` in Lua decides what its battles are about and what follows them.

**What it reaches:**
- A battle on any [map type](#map-types) or map builder of the game's, with exactly the [battle conditions](#battle-conditions) named, with or without the game's enemy, its counter-attacks and its ways to win and lose.
- The squad: the game's six, a list of soldiers, or nobody.
- The end of a battle and what comes next: the mode's page, another battle at once, the main menu.
- What the mod keeps between battles, with [`QM.Save`](#mod-data-in-the-save-qmsave).

**What it doesn't reach:**
- Classic's and Trench mode's machinery. A mode stands on the Campaign's: class skills, promotions, perks, commander abilities and battle conditions work in it; tactical points, waves by the clock and Trench mode's cards do not. Send waves with [`QM.Waves.spawn`](#the-enemys-waves-qmwaves) and [`QM.Events.after`](#game-events-qmevents), as below.
- The landing at Omaha. The `beach` builder makes the beach; the squad starts ashore.

**The player's saves.** From the mode's card to the way back, `player` is a profile of the mode's own, in a file of its own. The Campaign's progress, statistics and ribbons are not touched, and the mode gives no ribbons. Options the player changes in a battle are his everywhere, as in Mazocore.

## A mode in `qm.toml`: `[[game_modes]]`

Five battles to win in eight days, without Lua:

```toml
[[game_modes]]
id = "holdout"                          # in Lua: "example_mod:holdout"
name = "Holdout"
text = "Hold the town until relief comes."
about = "Relief is five battles away. Each one takes a day, won or lost, and there are eight days."
length = 5                              # battles to win
days = 8                                # days to win them in

[game_modes.battle]
map = "ruined"                          # one of the game's map builders, or a map type
length = 6000
conditions = ["heavy_clouds"]           # this one and no other
far_edge = false                        # reaching the far edge wins nothing here
```

The card opens the mode's page, with a button for the next battle, what became of the last one, the squad, and the way back. A battle that was left waits there, also after the game was closed.

| Key | Meaning |
|---|---|
| `id` | Lowercase letters, digits, `_` and `-`. In Lua, in `QM.Mode.name()` and in a [`where`](#where-in-the-campaign-where) block's `modes` the mode is `<mod id>:<id>`. |
| `name`, `text`, `about` | Its name, the line on its card, and the text on its page (`text` unless set). |
| `image` | The picture of card and page: an image file in the mod, or an image's name in the game. The page shows it 552 by 290, the card upright, both cut at the edges. |
| `card` | `"main"` (the default): beside the game's four. `"campaign"`, `"classic"`, `"mazocore"` or `"trench"`: in place of that one. `"mods"`: only on the Mods page. |
| `length` | Battles that win a run. Without it a run goes on until the mod ends it. |
| `days` | Days a run has; every battle that ends takes one. Without it a run is never lost. |
| `settings` | `true`: a button to the mod's [options](#options) on the page. The id of a [submenu](#grouping-options-in-a-submenu): to that one. |
| `battle` | The keys of each of its battles, below. |

**Cards.** The main menu has room for six; more modes are only on the Mods page. Every mode has a card there under Operations too, and so has a game's card a mode stands in for. A battle that was left shows as BATTLE IN PROGRESS on the card. A mod that draws a main menu of its own shows its own cards; the Mods page has the modes then.

### A battle's keys

| Key | Meaning |
|---|---|
| `map` | A key of [`[map_types]`](#map-types-map_types) (another mod's as `<mod id>:<key>`), or a [map builder](#campaign-maps-campaign) of the game's. Unset: the builder of the battle's `step`. |
| `seed` | A whole number: the same map each time. |
| `step` | The Campaign battle it is like, 2 to 333: the enemy's soldiers and weapons, the ground, the season. Unset: the run's battle spread over the Campaign by `length`, so the last of five is like Berlin; without `length`, battle 1 is like step 2, and so on. |
| `length` | How far the far edge is, 2000 to 60000 pixels (12600, or the map type's). |
| `height` | For a map type: 720 to 4320 pixels. Needs [`tall_maps`](#taller-maps). |
| `conditions` | A list of [battle conditions](#the-games-conditions), as many as you like, and the battle has these and no others: the game's by name, this mod's by key, another mod's as `<mod id>:<key>`. `"draw"`: the game draws three. Unset: none. |
| `enemies` | `false`: no soldiers and guns of the game's. Those a map type brings still come, and [`[[waves]]`](#the-enemys-waves-waves) whose `where` names the mode. |
| `counter_attacks` | `false`: the enemy sends none when the squad stands still. |
| `far_edge` | `false`: the squad does not win by reaching the far edge. |
| `retreat` | `false`: the squad does not leave by going back behind the start line. |
| `squad_lost` | `false`: the battle goes on when nobody of the squad is standing. |
| `squad` | `"game"` (the default): six men who stay with the mode from battle to battle, the dead replaced, as in the Campaign. `"none"`: nobody. A list: these soldiers, each a class (`"medic"`) or a table of `class`, `name`, `weapon` (a tag), `xp`, `x` and `y`. A list or `"none"` lets go of the men before. |
| `experience` | `false`: no experience and no promotions, for soldiers and commander. |
| `data` | A table of the mod's own; it comes back in Lua with the battle and its result. |

Needs `game_modes` in `qm_features`, and the feature of each table a key names (`map_types`, `conditions`, `tall_maps`).

## A mode in Lua: `QM.Mode`

`QM.Mode.define` adds functions to a mode of `qm.toml`'s, or makes one by itself. Here the enemy attacks every 40 seconds and holding out for four minutes wins:

```lua
local MODE = "example_mod:holdout"
local HOLD, EVERY = 240, 40             -- seconds to hold, and between two attacks

-- The game's own assault on the front line, bigger from battle to battle.
local function attack()
  frontalAssault(alliedFrontLine(), 3 + QM.Mode.run().battle)
  QM.Events.after(EVERY, attack, "example_mod")
end

-- Also when a battle that was left goes on: missionTime is where it stood.
QM.Events.on("battle_start", function()
  if QM.Mode.name() ~= MODE then return end
  QM.Events.after(EVERY, attack, "example_mod")
  QM.Events.after(HOLD - player.missionTime, function() QM.Mode.finish("won") end, "example_mod")
end, "example_mod")

QM.Mode.define(MODE, {
  -- A battle has ended. What this gives back comes next; nothing: the mode's page.
  finished = function(result, run)
    local kills = (QM.Save.get("example_mod", "kills") or 0) + result.kills
    QM.Save.set("example_mod", "kills", kills)     -- in the mode's save, not the Campaign's
    QM.Mode.word(kills .. " KILLS")                -- on its card
    if result.outcome == "won" and #result.lived == 6 and not run.over then
      return { battle = { conditions = { "night_op" } } }
    end
  end,
})
```

`define(id, keys)` takes the keys of `[[game_modes]]` and these functions. It can be called again: a key it gives replaces the one before, and `false` takes Lua's back. A function that fails is logged with the mod's name, and the mode goes on without it.

| Function | Called |
|---|---|
| `battle(run)` | By the page's start button: returns the battle's table. In place of `[game_modes.battle]`, whose keys stay under it. |
| `place(battle)` | The field and the squad are there: put your own things and people down. Not again when a battle left is gone on with. |
| `finished(result, run)` | A battle ended. Returns what comes next. |
| `opened(run)` | The player came in by the card. Returns what comes next. |
| `new_run(kept)` | A new run has begun, with a new profile. `kept` is what the mod had in `QM.Save` before (`{}` if nothing): set again what lasts longer than a run. |
| `draw(page, run)`, `key(key, page)` | The mode's page, drawn by the mod ([below](#a-page-of-the-modes-own)). |

**What comes next** is one of these: nothing (the mode's page), `"menu"` (the main menu), `{ battle = { ... } }` (that battle at once, without a menu in between) or `{ page = "<name>" }`.

| Call | Does |
|---|---|
| `QM.Mode.start(battle)` | Starts a battle from the mode's page. Its keys go over those of `[game_modes.battle]`; with none, what the start button begins. False, with a line in the log and nothing changed, when a key is wrong or a battle is on. |
| `QM.Mode.finish(outcome, data)` | Ends the battle at the end of the frame: `"won"`, `"lost"`, `"left"` or `"ended"` (neither). `data` comes back as `result.data`. |
| `QM.Mode.battle()` | A copy of the table the battle was started with, or `nil`. `number` is its place in the run. |
| `QM.Mode.run(changes)` | The run: `battle` (the next one, from 1), `day`, `length`, `days`, `over` (`"won"`, `"lost"` or `nil`) and `last` (the last battle, with names). A table sets `battle`, `day` or `over` first. |
| `QM.Mode.soldier(keys)` | A soldier of the player's, now: the keys of a `squad` entry. For `place`. |
| `QM.Mode.open(id)`, `leave()` | Into the mode from the main menu, and back. `leave` saves. |
| `QM.Mode.resume()`, `give_up()`, `restart()` | Goes on with the battle that was left; ends it (`"left"`); begins a new run. |
| `QM.Mode.page(name)` | A page of the mode's own by name, or a mod's [own screen](#a-fully-custom-screen) as `<mod id>:<page id>`. |
| `QM.Mode.word(text)` | A word on the mode's card, kept in its save. |
| `QM.Mode.save()` | Writes the mode's save now. It is written as a battle starts, ends and is left, and on the way out. |
| `QM.Mode.name()` | [The mode the game is set to](#telling-the-modes-apart), this one by its id. |
| `QM.Mode.cards()` | Every mod's modes, for a mod that draws a main menu: `id`, `name`, `text`, `image`, `word` and `open()`. |
| `QM.Mode.remove(id)`, `list()` | Takes a mode away, unless its battle is on; the ids of all. |

| `result` | Holds |
|---|---|
| `outcome` | `"won"`, `"lost"`, `"left"` or `"ended"`. |
| `why` | `"advanced"` (the far edge), `"squad_lost"`, `"retreated"`, `"given_up"` (on the page) or `"mod"` (`finish`). |
| `lived`, `down`, `died` | The squad's soldiers: on their feet, wounded and down (10 health or less), dead. Their own tables, for a list `squad = result.lived`. One whose body is gone has only `id` and `name`. |
| `time`, `kills` | Seconds of battle, and enemies killed. |
| `battle`, `data` | The table it was started with, and what `finish` was given. |

`battle_won` and `battle_lost` ([events](#game-events-qmevents)) come as in the Campaign, with `why`; `"left"` counts as lost, and `"ended"` sends neither. `mode_opened` and `mode_closed` give the mode's id, `mode_result` the result. [`QM.Debrief`](#lines-after-a-battle-qmdebrief)'s lines show on the mode's page, three at most.

### Nobody on the field

With `squad = "none"` the game puts nobody down for the player. `place` can, and with `squad_lost = false` nobody has to be there at all, for a scene the player only watches or a mode that is scenes with battles between them:

```lua
QM.Mode.define("example_mod:field_hospital", {
  name = "Field Hospital",
  battle = {
    map = "rural_brest", step = 60, squad = "none", experience = false,
    enemies = false, counter_attacks = false, far_edge = false, retreat = false, squad_lost = false,
  },
  place = function(battle)
    if battle.data then return end                 -- the battle after the scene
    QM.Mode.soldier({ class = "medic", name = "Doc", x = 700, y = 360 })
    QM.Events.after(60, function() QM.Mode.finish("ended") end, "example_mod")
  end,
  finished = function(result)
    if not result.battle.data then                 -- the scene is over: Doc goes to the front
      return { battle = { squad = result.lived, enemies = true, far_edge = true, squad_lost = true, data = { at = "front" } } }
    end
  end,
})
```

A timer set in `place` is lost when the battle is left. One set at `battle_start`, as in the first example, comes back.

### A page of the mode's own

`draw` draws the page in place of QuarterMaster's, with [`QM.UI`'s drawing helpers](#drawing-helpers) (`ui` in `qm_features`). `page` is `"main"` or a name `QM.Mode.page` was given, so one function can hold several. Esc goes back to `"main"`, and from there to the main menu; `key` may take a key first by returning `true`.

```lua
QM.Mode.define("example_mod:field_hospital", {
  draw = function(page, run)
    local U = QM.UI
    U.frame("FIELD HOSPITAL", { run = QM.Mode.leave })
    if page == "main" then
      U.button("THE WARD", 60, 120, 300, 54, { run = function() QM.Mode.page("ward") end })
    elseif QM.Mode.battle() then
      U.button("GO ON", 60, 120, 300, 54, { run = QM.Mode.resume, state = "main" })
    else
      U.button("BEGIN", 60, 120, 300, 54, { run = function() QM.Mode.start() end, state = "main" })
    end
  end,
})
```

### The mode's save

The file is `saveMode_<mod id>.<mode id>.lua` in the game's save folder, written by the game's own save code with its `.pending`, `.bak` and `.bak2` copies. The launcher keeps it with the save slot it belongs to, in its backups too. A battle in progress is saved whole: every field a mod put on `player` or on a soldier is there when it goes on.

**Progress between battles** goes in [`QM.Save`](#mod-data-in-the-save-qmsave) (`mod_save` in `qm_features`): from `opened` to the way out it reads and writes the mode's save, and outside the mode the Campaign's. A new run starts without it, but for what `new_run` sets again.

Game files: `includes/bcChecks.lua` (`menu_goButton`), `includes/urb_engine.lua` (`newProfile`, `buttonUpdate`, `postMissionAdmin`, `mobilityCheck`), `includes/profileStore.lua`, `includes/mainMenu.lua`, `includes/mazocore.lua`.

Template: [`own-game-mode`](#starting-from-a-template).

---

# Scenes

Places between battles, or over one: a picture to pick from, or a map to walk on. A chart of the front with towns to zoom into, a camp with a shop and a sergeant to hire, a cellar where somebody talks, a menu over a battle. `[scenes]` in `qm.toml`, `QM.Scenes` from Lua.

**What they reach:**
- Drawn scenes: pictures in layers, a camera that pans and zooms, spots to click.
- Map scenes: a map type or a picture as the floor, people who stand, sit, lie, work, walk and talk, a character or a group the player walks with, things to use, doors, locked gates, and a fight when there is trouble.
- Talks with choices, panels with a list to buy from, music, and overlays on top of a scene or a battle.
- The way out to a battle, and its result back. What is open and what happened is in the save.

**What they don't reach:**
- A map scene can't open while a battle is on. Overlays and drawn scenes can.
- A fight in a scene isn't saved while it goes on: the scene comes back as it was before it.
- There are no goods, wages or prices that move by themselves. A price is a number of a [resource](#resources).

**Modes.** Scenes open from the menus in any profile, and overlays and drawn scenes also over a battle of every [mode](#game-modes). `before` and `battle = "campaign"` are the Campaign's.

## Scenes: `[scenes]`

A camp with one man in it, and a crate that sells:

```toml
[scenes.camp]
title = "The camp"
map = "camp"                                  # a map type of the mod's
you = { at = [700, 420] }                     # click to walk
people = [
  { name = "Cpl. Reed", at = [860, 330], does = "work", talk = "supply" },
]
spots = [
  { name = "Supplies", at = [930, 340], object = "ammoCrate", panel = "shop" },
  { name = "Truck to the front", box = [210, 400, 450, 700], battle = "campaign" },
]

[scenes.camp.talks.supply]
text = ["Morning. Everything is short, as ever.", "What will it be?"]
choices = [
  { text = "Show me what you have", panel = "shop" },
  { text = "Nothing, thanks" },
]

[scenes.camp.panels.shop]
title = "Stores"
show = "supplies"
items = [{ name = "Hot meal", price = { supplies = 5 }, set = "meal" }]
```

And a card on the [Operations tab](#mod-operations-cards-and-pages) that opens it, in `config.toml`:

```toml
[[modes]]
id = "example_camp"
title = "The Camp"
on_click = "scene:camp"
```

The card goes on where the player was when he last left, also after he quit the game. Left to itself, a mod can open a scene with [`QM.Scenes.start`](#from-lua-qmscenes).

A scene with `map` or `floor` is a map to walk on; any other is a drawn one.

| Key of every scene | Meaning |
|---|---|
| `title` | Shown at the top left; on a map for the first seconds. |
| `spots` | What can be clicked or used ([Spots](#spots)). |
| `talks`, `panels` | [Talks and panels](#talks-and-panels) that spots, people and choices open. |
| `music`, `sound` | Played round and round: a file of the mod's (`"music/camp.ogg"`), or the name of one of the game's sounds. A scene on top without its own keeps the one below's. |
| `overlay` | `true`: it lies over what is open, a scene or a battle. What is behind stands still unless `pause = false`, and is darkened by `dim` (0.6). |
| `back` | `false`: no word at the bottom left to go back with, and Esc doesn't leave. For a scene with its own way out. |
| `before` | `"briefing"`: it opens where the Campaign's briefing would, before each battle. With `when`, only while that holds. |

Needs `scenes` in `qm_features`, `map_types` for a `map`, and `resources` for prices.

Template: [`scenes`](#starting-from-a-template).

### Drawn scenes

```toml
[scenes.chart]
title = "The front"
layers = [
  { image = "art/table.png", depth = 0.3 },
  { image = "art/chart.png" },
]
size = [1600, 900]
spots = [
  { id = "river_town", name = "River town", at = [560, 330], r = 80, label = true, zoom = true },
  { name = "The wood", points = [[1120, 480], [1330, 400], [1560, 500], [1540, 660]], zoom = true },
]
```

| Key | Meaning |
|---|---|
| `layers` | Pictures, the first at the back. `image`: a file of the mod's or a game image's name. `depth`: how much of the camera's move and zoom it follows, 1 (all of it, the default) down to 0 (none: far away). Also `at` (its top left corner), `scale`, `alpha`, `drift` (`[x, y]` pixels a second, over and over) and `when`. |
| `size` | The whole picture's size, in which the spots are given. The first layer's unless set. |
| `camera` | `at` and `zoom` where it starts (the middle, the whole picture), `min` and `max` zoom, `wheel = false` and `pan = false` to hold it still. |

The player drags the picture or uses W, A, S and D, zooms with the wheel, plus and minus, and goes over the spots with Tab or the arrow keys and Enter.

**One picture out of another.** A spot with `open` and `into` says that a spot of the next scene is the same thing. The camera then goes from the one to the other with that thing in view, and the same way back:

```toml
[scenes.sky]
layers = [{ image = "art/sky.png" }]
spots = [{ name = "The town", at = [300, 300], r = 60, open = "town", into = "square" }]

[scenes.town]
layers = [{ image = "art/town.png" }]
spots = [{ id = "square", at = [640, 360], r = 300 }]
```

### Map scenes

The game runs a map scene as it runs a battle, without the battle: no waves, no win or loss, no TP, no bar and no experience. The map has a profile of its own, so the player's career, a battle he left half fought and his soldiers stay as they are. [`QM.Mode.name()`](#telling-the-modes-apart) is `"scene"` there, and mods' `battle_start` and `battle_end` handlers, `[map]` objects and civilians are left out.

| Key | Meaning |
|---|---|
| `map` | A [map type](#map-types): `length`, ground, buildings, `fixed` pieces and all. The same `seed` gives the same place; without one it is drawn once and kept. |
| `floor` | A picture to walk on, 1280 by 720 or larger, `scale` times its size. Alone, the map is as large as it is. With `map`, it lies on that map's ground. |
| `you` | The player's character, or a list for a group that follows the first: `at`, and any of the keys of people. Without it the player only looks round. |
| `people` | Who is there (below). |
| `rooms` | `{ id, box, dark }`: while the character is in the box `[x0, y0, x1, y1]`, the camera stays inside it. `dark = true` hides what is outside (a number from 0 to 1 says how much). |
| `walls` | Boxes `[x0, y0, x1, y1]` nobody walks through. Everybody finds the way round them. |
| `allow` | What of a battle is on: `"shooting"`, and `"orders"` (the game's own selecting and ordering, in place of walking by a click). |
| `fights` | What the scene can turn into ([Trouble](#trouble)). |

The character walks where the player clicks, and the camera follows. A click on a person or a thing walks up and uses it, as E does for the one he stands by. A and D look along the map until he walks again. Esc opens the game's pause menu, with its options and the way out.

| Key of people | Meaning |
|---|---|
| `at`, `face` | Where he is, and the way he faces in degrees: 0 down, 90 left, 180 up, 270 right. |
| `id`, `name`, `text` | A name for `with` and Lua; the words shown with the pointer on him. |
| `does` | `"stand"` (default), `"sit"`, `"lie"`, `"work"`, `"walk"` or `"talk"`. `pose` takes one of the game's poses instead, such as `"observe"` or `"brief"`. |
| `route`, `loop`, `pause` | Spots he walks to, one after another; from the last to the first (`"round"`, the default) or the way back (`"back"`); the seconds at each (2). |
| `with` | He faces this person, by id, or `"you"`. |
| `says` | Words over his head now and then, one of a list by chance. |
| `side`, `unit`, `class`, `weapon` | Whose soldier he is drawn as (`"allied"` or `"axis"`), one of the game's units (`sarge`, `para`, `officer` ...), his class and his weapon. `armed = false` hides the weapon. |
| `look` | A look of that unit's from [`QM.Art.variant`](#unit-art-qmart), by its id. |
| `squad` | One of the player's own Campaign soldiers, by his place in the squad (1 is the first), with his own look and name. Nobody when the squad is smaller. He is a copy: nothing here happens to the real one. |
| `health`, `speed` | His health, and the pixels a second he walks (the player's character 120, others their own pace). |

A person also takes `when`, `needs` and everything a spot can do.

### Spots

A spot is a place on the picture or the map. It has a shape, `at` with `r` (a circle, 40), `box` (`[x0, y0, x1, y1]`) or `points` (corners), and these:

| Key | Meaning |
|---|---|
| `id` | A name for `move`, `into` and Lua. |
| `name`, `text` | The words shown with the pointer on it. `label = true` shows the name always. |
| `when` | It is only there while this holds. |
| `needs`, `locked` | It is locked until this holds, and says `locked`. |
| `zoom` | On a picture: `true` brings the camera to it. |
| `object` | On a map: one of the game's [map objects](#the-games-map-objects), put there. Also `size`, `rotation`, `cover` and `image`, as for [`place`](#objects-on-the-map-map-and-place). |
| `stand`, `reach` | On a map: where the character stands to use it, or how near he has to be (60). |
| `blocks` | On a map: `true` keeps everybody out while it is locked, as a shut gate. |

**What it does.** Spots, people, choices, a panel's items and a fight's end take the same keys, any number of them together:

| Key | Does |
|---|---|
| `talk`, `panel` | Opens one of the scene's. |
| `open`, `go`, `back` | Opens another scene on top, goes to one in place of this, or goes back to the one below. |
| `move` | The character stands there at once: a spot's or a room's id, or `[x, y]`. |
| `say`, `play` | Words over a head; a sound. |
| `set`, `clear` | Sets or takes away flags, one or a list. |
| `price`, `give` | Takes or hands out the commander's [resources](#resources): `{ supplies = 5 }`. Short of it, nothing happens. |
| `fight` | Turns the scene into one of its fights. |
| `battle` | Leaves for a battle ([below](#out-to-a-battle-and-back)). |
| `run` | A Lua function by its name, `"ExampleMod.hire"`: `fn(scene, what)`. Returning `false` refuses, and nothing is paid. |

**Conditions.** `when` and `needs` take a flag's name, `"!name"` for one that isn't set, a Lua function as `"ExampleMod.is_night()"`, or a list, all of which must hold. Flags belong to the mod, not to one scene, and are kept in the save: what is set in the camp opens a door in the village.

### Talks and panels

A talk is what somebody says, one line after another when `text` is a list, and then `choices`. A choice has `text`, `to` (the talk it leads to), `tip`, and any key of a spot's. One whose `when` doesn't hold isn't shown; one whose `needs` or `price` isn't there is shown gray, with `locked` beside it. A talk without choices ends, and then does its own keys. The number keys pick a choice.

```toml
[scenes.camp.talks.doyle]
text = "I hear you are short of a sergeant. I go where the pay is."
choices = [
  { text = "You're hired", price = { supplies = 30 }, set = "doyle_hired", locked = "Not enough supplies" },
  { text = "Another day" },
]
```

With `when = "!doyle_hired"` on the man, he is gone from the camp once he is hired.

A panel has a `title`, a `text`, `show` (a resource shown at the top) and `items`. An item has `name`, `text`, and any key of a spot's; `left` is how many there are (kept in the save), `sold` what the row says when none is left, and `done = true` closes the panel once it is picked. `x`, `y`, `w` and `h` place it elsewhere on the 1280 by 720 screen.

A resource with `keep = true` goes on from battle to battle, so it can be saved up and spent:

```toml
[resources.supplies]
label = "supplies"
scope = "commander"
max = 500
start = 40
keep = true
shown = "none"
```

### Trouble

`fight = "raid"` turns a map scene into a fight, and back into the scene when it is over:

```toml
[scenes.camp.fights.raid]
foes = [{ at = [2200, 360], count = 6, unit = "officer" }]
won = { set = "camp_held", give = { supplies = 20 } }
lost = { go = "field_hospital" }
```

`foes` take the keys of people, with `count` and `spread` (how far round `at` they come in), on the Axis side unless `side` says otherwise. They come for the nearest of the player's. Everybody in the scene takes up his weapon and fights; the player walks his character by clicks, and he fires by himself. It is won when no foe is left standing and lost when the character (and his group) are down. Then those who live go back to what they did, and who fell is gone from the scene for good. After a lost one the character stands where he first came in, unless `lost` takes him elsewhere.

### Out to a battle, and back

| `battle` | Leaves for |
|---|---|
| `"campaign"` | The Campaign's next battle. |
| `"briefing"` | The Campaign's briefing page. |
| a table, or the name of a Lua function that returns one | A battle of the mod's own game mode, while one is open. |

The scenes open again where they were once the battle is over and the player has left its report. `enter` in Lua, and the event `scene_opened`, then get the result.

## From Lua: `QM.Scenes`

What was bought and who was hired in the camp comes along to the next battle:

```lua
local function flag(name, ...) return QM.Scenes.flag("example_mod", name, ...) end

QM.Events.on("battle_start", function()
  if QM.Mode.name() ~= "campaign" then return end
  for _, soldier in ipairs(player.deployedTroops) do
    if soldier.playerControlled == 1 then
      if flag("grenades") then soldier.lootFrag = soldier.lootFrag + 2 end
      if flag("meal") then soldier.morale = soldier.maxMorale end
    end
  end
  flag("grenades", nil)
  flag("meal", nil)
  if flag("doyle_hired") and not flag("doyle_out") then
    flag("doyle_out", true)
    createGrunt(300, 640)
    local doyle = player.deployedTroops[#player.deployedTroops]
    doyle.name, doyle.tag = "Sgt. Doyle", "sarge"
  end
end, "example_mod")

-- Twenty supplies for a battle won.
QM.Events.on("scene_opened", function(id, how)
  if how.kind == "battle" and how.result.outcome == "won" then QM.Resources.give(nil, "supplies", 20) end
end, "example_mod")
```

`QM.Scenes.define(id, t)` makes a scene with the keys above and functions of its own. An action or a condition may be a function in place of a name, and `people`, `you`, a person's `soldier`, a talk's or panel's `text` and a panel's `items` may be functions that return one:

```lua
QM.Scenes.define("example_mod:ward", {
  title = "The ward",
  floor = "art/ward.png",
  you = { at = { 200, 360 } },
  people = function(scene)
    local list = {}
    for i, soldier in ipairs(QM.Scenes.career().deployedTroops) do
      if soldier.playerControlled == 1 and soldier.health < 40 then
        list[#list + 1] = { id = "bed" .. i, soldier = soldier, at = { 300 + 90 * i, 200 }, does = "lie" }
      end
    end
    return list
  end,
  enter = function(scene, how) scene.data.visits = (scene.data.visits or 0) + 1 end,
})
```

| Function of a scene | Called |
|---|---|
| `enter(scene, how)` | When it comes on the screen. `how.kind` is `"open"`, `"back"` (from the one that was on top, with `how.given`), `"load"` (where the player left) or `"battle"` (with `how.result`: `outcome`, `"won"` or `"lost"`, and `how`); `how.from` is the scene before. |
| `leave(scene, how)` | When it goes. |
| `update(scene, dt)` | Each frame it is on top, or below an overlay that lets it run. |
| `draw(scene, 1280, 720)` | Each frame, over its picture or map. [`QM.UI`'s helpers](#drawing-helpers) work in it, on a map too. |
| `input(scene, what, ...)` | `"press"` and `"release"` (x, y, button), `"key"` (key) and `"wheel"` (steps). Returning `true` keeps it from the scene. |

`scene` has `id`, `data` (a table of its own, kept in the save: numbers, strings, booleans and tables of them) and `given` (what `open` handed it). A function that fails is left out from then on, with a line in the log.

| Function | Does |
|---|---|
| `QM.Scenes.start(id, given)` | Goes on where the player left this mod's scenes, or opens this one. For a card or a menu button. |
| `QM.Scenes.open(id, given)`, `go(id, given)` | Opens a scene on top; goes to one in place of the open one. |
| `QM.Scenes.back(given)` | One back, handing `given` to the scene below. |
| `QM.Scenes.leave()`, `close()` | Out to the menus. After `leave`, `start` goes on where he was; after `close` it begins anew. |
| `QM.Scenes.current()`, `stack()`, `is_open(id)`, `on_map()` | The scene on top; the ids of the open ones; whether one is open; whether the game is on a scene's map. |
| `QM.Scenes.flag(mod_id, name, value)` | Sets a flag, or with no value returns it. |
| `QM.Scenes.act(action, mod_id)`, `holds(condition, mod_id)` | Does what a table of the keys above says; whether a condition holds. |
| `QM.Scenes.can_pay(price)`, `price_text(price)` | Whether the commander has it; the price in words. |
| `QM.Scenes.spot(id)`, `use(what)`, `bounds(spot)` | A spot of the open scene, `{ id, def, shown, locked }`; uses a spot or a person as a click does; the box round one. |
| `QM.Scenes.talk(t)`, `panel(t)`, `hush()` | Opens a talk or panel, by name or as a table; closes it. A panel's `draw(x, y, w, h, scene)` draws what a list can't. |
| `QM.Scenes.say(who, text, seconds)` | Words over a head: `"you"`, a person's id or a spot's. |
| `QM.Scenes.look(x, y, zoom, seconds)`, `zoom_to(spot, seconds)` | The camera to a spot; to a spot by its id or a box, so that it fills most of the screen. |
| `QM.Scenes.you()`, `person(id)`, `people()` | Who is on the map: `{ id, def, s }`, `s` the soldier. |
| `QM.Scenes.add_person(t)`, `remove_person(id)` | One more, or one less, until the scene is left. |
| `QM.Scenes.walk(who, x, y)`, `put(place)` | Sends somebody somewhere, round the walls; puts the player's character there at once. |
| `QM.Scenes.fight(t)`, `calm()` | A fight, by name or as a table; its end without winner. |
| `QM.Scenes.restock(id, panel, item)` | Sold items of a panel are there again. |
| `QM.Scenes.battle(spec)`, `battle_over(result)` | Leaves for a battle, as `battle`; brings the scenes back with a result of your own. |
| `QM.Scenes.career()` | The profile the scenes were opened from. On a scene's map `player` is the map's own. |
| `QM.Scenes.define(id, t)`, `remove(id)` | Makes a scene, or takes it away. `id` is `<mod id>:<key>`. |

**With a game mode of your own.** Open the scenes from the mode's page, and hand its battles' results on:

```lua
function ExampleMod.opened() QM.Scenes.start("example_mod:camp") end
function ExampleMod.finished(result) QM.Scenes.battle_over(result) end
```

**Events** ([`QM.Events`](#game-events-qmevents)): `scene_opened(id, how)`, `scene_closed(id)`, `scene_fight(id)` and `scene_calm(id)`.

Game files: `includes/drawFiles.lua` (`runTime0`, `drawState0`), `includes/urb_engine.lua` (`newProfile`, `mapReset`, `buttonUpdate`), `includes/pauseMenu.lua`, `includes/campaignBriefing.lua`.

---

<!-- group: The battle map -->

# Map types

Battle maps built from the game's own pieces, for Classic or a Campaign battle: `[map_types]` in `qm.toml`, `QM.Maps` from Lua.

**What they reach:**
- A map's length, ground, background, snow, roads, buildings in rows or city blocks, high-ground rooftops, trees and objects.
- Classic's map, drawn by weight from map types and the game's field (`[map] types`).
- A Campaign battle's map, through a [`[campaign]`](#campaign-maps-campaign) entry naming the type as its builder.

**What they don't reach:**
- New kinds of piece. An image of your own stands on one of the game's [map objects](#map-objects) and acts like it. Walls and cover inside a building are [structures](#structures).
- Changing the game's own builders (the beach, the hedgerows, the towns).
- The special events' maps.

**Modes.** All of Classic except the special events, and Campaign battles whose entry names one ([Game modes](#game-modes)). Trench mode digs its five trenches into the map type. The map is at least 12600 long there (from QuarterMaster 3.1.0), so the last trench can be reached. Mazocore builds its own ground and never uses a map type.

## Map types: `[map_types]`

Classic can fight on a map type in place of its open field, and a [Campaign entry](#campaign-maps-campaign) can name one as its builder:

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

Needs `map_types` in `qm_features`; the `[campaign]` part also needs `campaign_maps` and `campaign_where`.

A key is letters, digits and `_`. A type with an error is left out, with a warning in the log. An unknown key, or a value of the wrong kind, leaves out all of the mod's map types.

A map type lays only what its keys ask for, plus 50 ground patches unless `ground` sets `spots`. For comparison, the game's own field has about 50 ground patches, 500 leaves, 100 trees, 10 rocks, 100 flowers and 100 plants. It can also have gun crates and supply crates to open. No key lays those, but most `start` builders lay one now and then.

| Key | Meaning |
|---|---|
| `name` | Shown in QM Engine and messages; the key unless set. |
| `length` | 3000 to 65535 (the game's maps are 12600); the battle's own unless set. In the Campaign, battle conditions that lengthen or shorten the field still apply. |
| `height` | 720 (the game's) to 65535. The type's pieces fill the whole height, but a battle uses more than the top 720 only with `tall_maps` (below). |
| `start` | One of the game's Campaign [builders](#campaign-maps-campaign), run first for what only it lays, such as the `roer` river or the `beach` bunker and wire (below). Unless set, the map starts empty. |
| `background` | `bg`, `mudBg`, `bgSnow`, `bgCologne`, `bgMagdeburg`, `bgBrest` or `bgBrestActual`; the battle's own unless set. For a picture of your own, use `sprites = { bg = "art/ground.png" }`, which is drawn instead of `background`. |
| `snow` | `true`, `"patchy"` or `false`, as in [`[campaign]`](#campaign-maps-campaign); the battle's own unless set. A Campaign entry's `snow` wins. |
| `sprites` | Images shown while it is the map, as in a [condition's `sprites`](#battle-conditions-conditions): `cobbleRoad = "art/stone_road.png"` restyles its streets. |
| `ground` | `{ spots, mud, leaves, flowers, plants }`: how many ground patches, mud pools, leaves, flowers and plants. `spots` is 50 unless set, the others none. |
| `roads` | Roads down the map, each `{ kind, count, from, to }` (below). `along = true` runs them along the map ([Roads and streets](#roads-and-streets)). |
| `buildings` | One kind of building, or a mix, per entry (below). |
| `rooftops` | Roof spots that hold the high ground (below). |
| `trees`, `rocks` | How many to scatter around the buildings. |
| `hedges` | How many hedges. A hedge only moves trees and rocks into a line, so it needs `trees` or `rocks` (below). |
| `objects` | [`place`](#objects-on-the-map-map-and-place) entries without `at`, `spread`, `line` or `where`. They can also have `on_roads` (below). |
| `groups`, `fixed`, `areas` | Pieces by rules or at exact spots ([groups](#groups-objects-trees-and-rocks-by-rules)), and [areas](#areas-on-a-map-type) with effects. They need `map_groups` too. |

**`height`.** The type's roads, buildings, ground, objects and groups fill the whole height, and `QM.Maps.size()` reports it. With `tall_maps` in `qm_features` the battle uses all of it ([Taller maps](#taller-maps)). Without it, the camera, the interface and the soldiers' moves stay in the top 720. Counts per length (`density`, and the most trees, rocks and the rest a map holds) are for a strip 720 high, so a taller map gets more in proportion.

**`start`.** The builder lays its whole map, houses and trees included, and the type's pieces go on top. The type's buildings keep off the builder's, but can land on its water, and the type's roads can land on both. Its objects keep clear of the buildings but can stand in the water, and its trees and rocks keep clear of both. In the Campaign `roer` also brings its river's sound, and `new_brest` its barking dogs. The landing is played only on the game's own `beach`, never on a map type.

**`roads`.** The keys of each entry:

- `kind`: `dirt` (default), `cobble` or `rail`. A `rail` road is a railway, which brings no vehicles.
- `count`: 1 unless set, at most 20.
- `from`, `to`: the stretch they go in. For roads down the map it is 700 to 300 short of the end unless set.

Roads down the map are at least 300 apart. One with no room is left out.

**`hedges`.** A hedge lays nothing itself. It pulls the trees and rocks within 800 of it, to the left and right, into one line from the top of the map to the bottom. One that would end up in a building stays where it was.

Game files: `includes/urb_engine.lua` (`mapReset`), `includes/mapBuild.lua` (`createMNB2Map`, `generateBiome`, `createMud`), `includes/bcChecks.lua` (`affectBc`).

### Buildings on a map type

| `buildings` key | Meaning |
|---|---|
| `object` | A building from the table below, or a list to pick from for each place. A name listed twice comes up twice as often. |
| `count` | 1 unless set. In `rows` and `blocks` it is shared among all the rows. |
| `layout` | `scatter` (default), `rows` or `blocks` (below). |
| `from`, `to` | The stretch: 700 to 300 short of the end unless set. |
| `gap` | Room between buildings: 60 unless set. What else it keeps clear goes by the layout (below). |
| `rows` | The y of each row's middle (the map is 720 high). In `rows`, a quarter and three quarters of the height unless set (180 and 540). In `blocks`, as many as fit, centered. |
| `street` | `blocks`: the road between columns, `cobble` (default), `dirt` or `none`. |
| `street_width` | `blocks`: room between columns, 160 unless set (80 with no street). With a street it is at least 120. |
| `cross_streets` | `blocks`: `true` adds streets along the map between rows of blocks, so the streets cross. It needs two rows or more. If you set `rows`, leave 160 between the buildings for the street. |
| `section` | `blocks`: how many columns stand side by side, `gap` apart, before the next street: 1 unless set. |
| `vacant` | The chance in 100 that a place is left an empty lot of bare ground, dirt and pebbles: 0 unless set. Works in every layout. |

**Layouts.**

- `scatter`: anywhere in the stretch, `gap` apart. Buildings also keep `gap` from roads, up to 60.
- `rows`: side by side along the `rows` heights, `gap` plus 0 to 40 apart. Buildings keep 10 from roads and from other entries' buildings.
- `blocks`: columns of city blocks at the `rows` heights, with a street between columns. `gap` is the room between a section's columns, and other buildings keep at most 10 clear. `gap = 0` with `rows` one building's length apart builds them wall to wall.

**A list in `blocks`.** The largest building sets the grid, and each building is centered across its place. The top row's and the bottom row's are set toward the middle of the map.

All buildings have a roof, so they can have a rooftop, except `ruins` and `ruinedTower`.

The room each building takes, in pixels. One turned at random keeps a square that fits it either way.

| Building | Width by length |
|---|---|
| `smallHouse`, `workshop` | 260 by 180 |
| `tinyHouse` | 140 by 140 |
| `bigHouse` | 280 by 260 |
| `farmHouse` | 440 by 440 (floors 180 by 440, turned at random) |
| `barn` | 330 by 330 (floors 180 by 330, turned at random) |
| `manor` | 440 by 660 |
| `church` | 870 by 300 |
| `tent` | 130 by 130 |
| `woodBunker` | 70 by 180 |
| `concreteBunker` | 100 by 180 |
| `germanBuilding` | 320 by 490 |
| `mediumGermanBuilding` | 430 by 430 (floors 430 by 310, turned at random) |
| `cityBlock` | 585 by 585, turned at random |
| `boxCar` | 90 by 300 |
| `magdeburgHouse` | 240 by 200 |
| `ruins` | 240 by 240 |
| `ruinedTower` | 200 by 200 |

**Where they go.** Roads go first, then each entry in turn, clear of roads and earlier buildings. A building with no room is left out and counted in the log. `qm lint` tries five seeds and warns when some don't fit. The same battle seed gives the same roads, buildings and rooftops. QM Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) draws the map for any seed.

**Doors onto the street.** A building whose [structure profile](#structures-structurestoml) has `door`, `closed_door` or `opening` zones turns half round (or a quarter, when square) so a door faces a street, which is a road within 400 straight out. With no street there, the door faces an alley, where the next building is within 200. The building stays put when no turn does better. Its cover, rooftop and zones turn with it.

Game files: `includes/mapBuild.lua` (`createSmallHouse`, `createChurch`, `createBarn`, `createCityBlock`).

### Roads and streets

A road with `along = true` runs left to right from `from` to `to` (the whole map unless set). It lies at the `rows` heights, which are 80 or more from the top and bottom edges. Without `rows`, the heights are random and at least 200 apart. `count` is one per `rows` height (else 1) unless set.

The road is the game's road image turned, laid end to end, and at least 1186 long. Buildings keep off it, and it crosses the roads down the map.

A cross street runs on to meet a road along the map, so a high street and the blocks' streets make one road. The road must be at exactly the street's height and end or start within 600 of it, with nothing built between.

To end a street before the map's end, put a road down the map where it stops (`from` and `to` both 80 short of its end), so it turns off the map. A town center with a high street:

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

With `cross_streets`, `section = 1` gives a crossing at every block, and a larger `section` gives longer blocks. Scattered `ruins` with `vacant` make the edge of town. `QM.Maps.crossings()` and `QM.Maps.lots()` list the crossings and empty lots.

**Vehicles from roads.** In the Campaign, vehicles drive across the map on its dirt and cobbled roads. The game rolls each road once a second, with 2 chances in 10,000 of a vehicle. Behind the squad's front line it is an Allied one, ahead of it a German one (up to a Tiger from step 6).

Streets between blocks count as roads. A road along the map counts about once per 1100 of its length. A town with 20 streets gets about 2 vehicles in ten minutes.

Game files: `includes/urb_engine.lua` (`roadClear`), `includes/drawFiles.lua` (`drawState0`).

### Objects on a map type

Each object needs its whole image 15 clear of buildings and other objects. Objects with no room are left out and counted in the log.

Unless `on_roads` is set, things a street has go on a road about one time in three, and the rest keep off roads:

- Along the road, vehicles and carts: `car`, `civilianTruck`, `tanker`, `cart`, `bigCart`.
- Across it, roadblocks: `sandBags`, `barricade`, `barrelWall`, `barbWire`, `entanglement`.
- As they fall: `crate`, `barrel`, `ammoCrate`, `wheelBarrow`, `obstacle`, `dragonTooth`, `rubble` and `prop`.

`on_roads = true` puts the whole entry on roads, turned along them, with roadblocks across. The streets of `blocks` are roads too. On a map without roads none are placed. `on_roads = false` keeps the entry off roads.

```toml
[map_types.market_town]                                # the town above; add objects to its keys
objects = [
  { object = "car", count = 8 },                       # some parked on the street
  { object = "car", count = 3, on_roads = true },      # left where they stopped
  { object = "crate", count = 10, on_roads = false },  # stacked in the yards
]
```

The game retries its scatter until it finds room, so counts are capped. The most per 1000 of length, on a map 720 high:

| Piece | Most per 1000 |
|---|---|
| Trees | 40 |
| Rocks | 10 |
| Hedges | 2 |
| Leaves | 150 |
| Flowers | 60 |
| Plants | 60 |
| Mud pools | 4 |
| Ground patches | 20 |
| Objects | 40 |

The check warns of a count past its cap, and only as many as the cap are put down.

Game files: `includes/mapBuild.lua` (`createTree`, `createRock`, `createHedge`), `includes/urb_engine.lua` (`mapSanity`).

### Rooftops

| `rooftops` key | Meaning |
|---|---|
| `chance` | The chance in 100 that a building with a roof gets one: 50 unless set. |
| `on` | Only on these buildings. |
| `object`, `image`, `size`, `rotation`, `cover` | What stands there, as in a `place` entry: sandbags unless set, and never a building. An `image` alone stands on a crate and is drawn at a crate's size. For a larger one, give the `object` it is drawn like. |
| `buff` | The [buff](#buffs-buffs) held there, or `false` for none. Unless set, it is the game's `highGround` (10 more damage, damage resistance and detection), shown as `High ground`. |
| `radius` | How near the spot a soldier holds the buff: 80 unless set. |

The rooftop is drawn over its roof and fades with it when soldiers go inside. One too big for its roof turns a quarter if that fits better (unless `rotation` is set), then shrinks to fit inside the walls.

Soldiers of either side hold the buff, until a blast destroys what stands there. `QM.Maps.rooftops()` lists the spots.

Game files: `includes/urb_engine.lua` (`buffer`), `includes/drawFiles.lua` (`drawState0`).

### Groups: objects, trees and rocks by rules

A group puts down a set of members by rules: how many, how far apart, how large, and where they gather or keep away. Groups come after the map type's own keys (roads, buildings, trees, objects).

```toml
[map_types.example_woods]
length = 9000
roads = [{ kind = "dirt", count = 2 }]

[map_types.example_woods.groups.trees]
members = [{ id = "oak", tree = 2, weight = 3 }, { id = "pine", tree = 9 }]
count = 120
spacing = { min = 70, max = 160 }                 # no two closer than 70
scale = { average = 1, min = 0.8, max = 1.3 }
near = [{ group = "roads", weight = -10, range = 120 }]   # never within 120 of a road
noise = { size = 900, threshold = 0.35 }          # in patches, with clearings between
buffs = ["example_mod:woods"]                     # held by every tree it puts down

[map_types.example_woods.groups.trees.children.undergrowth]
members = [{ rock = 2, parents = ["oak"] }, { image = "map/bush.png", as = "decal" }]
per_parent = { min = 1, max = 3 }
parent_distance = { min = 20, max = 90 }

[map_types.example_woods.groups.verges]
members = [{ object = "hayBale" }, { object = "fence1" }]
density = 4                                       # 4 for each 1000 of length
edge_weight = 8                                   # hugging the top and bottom
centre_weight = -8
edge_distance = { min = 40 }
```

**Members.** Each place takes one member, picked by `weight` (1 unless set). A member is one of these:

- `object`: one of the game's map objects.
- `tree` (1 to 10) or `rock` (1 to 5): one of the game's.
- `image`: a file in the mod, drawn `as` a standing object (the default), a `tree` (over the soldiers, blocking sight within its radius) or a `decal` (flat on the ground).

Every member takes `rotation` (over the group's), `where` and `buffs` (held by its pieces only). An object also takes `cover`, `destroyed`, `side` and `size` (over the group's `scale`), and a tree takes `radius`. A member's `id` names it for `parents` and for buffs (`held_by.objects = ["<mod id>:<id>"]`).

| Key | What it does |
|---|---|
| `count`, `density` | How many, or how many for each 1000 pixels of length of a strip 720 high. `count` wins when both are set. With neither, as many as the spacing allows. |
| `chance` | The chance in 100 that the group is on a map at all, rolled for each seed (100). |
| `vacant` | The chance in 100 that each of its places is left empty (0): a gap among its pieces, an empty lot along a street. Spans and `line` groups don't use it. |
| `rooftops` | A rooftop on the group's buildings that have a roof, as the map type's [`rooftops`](#map-types-map_types): what stands there, its chance (50) and the buildings it goes on. |
| `area` | `{ from, to, top, bottom }`: a box given by its four sides, in game pixels. A side left out is the map's own edge. |
| `spacing` | A number or `{ average, min, max }`: no two members of the group closer than `min`. A number n, or an `average` alone, means a `min` of 0.8 n. |
| `scale` | A number (every piece that size) or `{ average, min, max }`, most near the average. 1 is the piece's usual size. |
| `rotation`, `rotation_jitter` | `"random"` (the default, but for a building, which keeps the turn its builder gives it), degrees, or `{ face = "<group>" }`, toward that group's nearest member. Jitter adds up to that many degrees either way. |
| `edge_distance`, `end_distance` | `{ min, max }` from the nearer of the top and bottom edges, or of the map's start and far end. Both are hard limits: `edge_distance = { min = 100 }` keeps a strip 100 pixels deep clear along both edges. |
| `edge_weight`, `centre_weight` | -10 to 10: toward (above 0) or away from (below 0) the top and bottom edges, or the middle of the height. Together they make bands. |
| `start_weight`, `end_weight`, `middle_weight` | The same along the length: the player's start, the far end, the middle. |
| `falloff` | How the weights fade: `"smooth"` (the default) or `"linear"`. |
| `keep_start_clear` | Nothing nearer the start than this (600), where the squad deploys. Children, spans along the map, lines round a group and `fixed` pieces don't keep to it. |
| `near` | A list of `{ group, weight, range }` (`weight` 0, `range` 150 unless set): toward or away from another group of the map type, or the map's `roads`, `buildings`, `objects`, `trees` or `rocks`. |
| `noise` | `{ size, threshold, weight }`: patches about `size` across (400) from smooth noise. There is nothing where the noise is below `threshold` (0 to 1; 0 unless set), and members are likelier where it is high, by `weight` (10). |
| `clumps` | `{ count, radius }`: `count` centers (3) at random in the area, with members only within `radius` (200) of one, thicker toward its middle. `clumps = {}` turns them on with those defaults. |
| `overlap` | What members may stand on: `true` for anything, or a list of `road`, `building`, `object`, `tree`, `rock` and `water` (a river span's). They keep clear of the rest, `pad` apart (6; roads need none). |
| `priority` | Groups with more go first (50; 90 for a span, 10 for `shelling`), ties by name. A group that another names in `near`, `along`, `line`, `span_start` or `span_end` goes before it, whatever the priorities. |
| `where` | Only where this holds, as a [`where`](#where-in-the-campaign-where) block. |
| `buffs` | [Buffs held](#buffs-held-by-map-objects) by everything the group puts down. |

More on some of these keys:

- `density` goes by the whole map's length, whatever the group's `area`. A `density` of 4 on a map 9000 long is 36 members, even in an area 1000 long.
- `count = 0` puts none down by the group's rules, for a group that only [hand placements](#map-types-map_types) fill.
- `vacant` rolls once for each place. An empty place counts toward `count` and is not reported as a shortfall.
- `area`: `from` and `to` are the box's left and right sides, counted along the map from the squad's start (0) to the far end. `top` and `bottom` are counted down from the top edge (0) to the bottom edge (720). `{ top = 0, bottom = 100 }` is the strip along the top edge, `{ top = 620 }` the strip along the bottom.
- `spacing` with neither `count` nor `density`: members fill the area about this far apart (40 to 120 unless set).
- `scale` 1 for a game tree, rock or object is the size the game draws it. An image drawn as an object takes the size of the game object it stands on, as a [place entry's](#objects-on-the-map-map-and-place) does. An image drawn as a tree or decal has its own size.
- `rotation` turns only the picture. An object's cover and a building's floors stay as laid. Leave `rotation` out for a building to keep it in line with its floors; `rotation_jitter` alone doesn't turn it.
- `near` has its full effect within `range` and fades to none at twice that. A `weight` of 10 is a hard rule (always within range), and so is -10 (never within it).
- `clumps` hold only so many members. With a larger `count` or `density`, the rest find no room.
- `overlap` left out keeps objects, trees and rocks clear of all six. A decal or an `over` piece then keeps clear of buildings only, and a ground patch of nothing.

A weight multiplies how likely a spot is: 10 makes it ten times as likely where its rule holds fully, and -10 rules it out there. Edge, center and end weights are curves, so even at -10 a few members can fall where the curve has not yet reached zero. For a hard limit use `edge_distance` or `end_distance`.

**Children.** `children` are groups put down round each member of their group. `per_parent` is how many (a number or `{ min, max }`; 1 unless set), and `parent_distance` how far from the parent (`{ min, max }`, 0 to 80 unless set). `on_parent = true` puts them on its spot instead. A child's member with `parents` goes only round parents of those member ids. A child keeps its own spacing and rules, and may stand on its own parent. `count`, `density` and `pattern` do nothing on it.

**Lines across and along the map.** A group with `span = "across"` lays a line of its members from the top edge to the bottom one, and `span = "along"` from the start to the far end. `count` is the number of lines (1). They go at places the group's rules pick (`area`, weights, `near`), at least `spacing` apart (a number, or its `min`; 300 unless set). Spans go before other groups unless `priority` says otherwise (a span's is 90).

- `span_by`: `"repeat"` (the default) lays pieces end to end. `"scale"` stretches one piece to the whole line.
- `span_from`: where the pieces start from, `"top"`, `"bottom"`, `"start"`, `"end"` or `"centre"` (out from the middle).
- `span_bounds = "overflow"`: whole pieces may run past the map's edges.
- `span_fit`: how pieces fit inside the map. `"edges"` (the default) lays the end piece whole, moved back over its neighbor to end at the edge. `"scale"` scales every piece to fit. The game scales an image both ways at once, so a piece is never cut or squeezed.
- `pieces = { start, middle, ending }`: the members for the first piece, those between and the last.
- `width`: the line's width in pixels, for its floor, its water and the room kept off it (its piece's image width unless set).

`span_by`, `span_from`, `span_bounds` and `span_fit` are for a straight line over the whole map. A line that bends or is cut short lays whole pieces end to end.

`road = true` (dirt), `"dirt"`, `"cobble"` or `"rail"` makes a span one of the game's roads. It has a road's floor, trees are cleared from it as the game clears its roads, and buildings and other groups keep off it. Vehicles coming in drive along a road that runs along the map, but not along a railway.

With no members, a road's pieces are the game's road image. Pieces of the game's road images are drawn in the roads' layer. The game draws roads by name, so a piece with an image of the mod's own needs `as = "decal"` to lie flat in its place.

`junction` names a member put where the road meets another road span (see Bending lines below). A road from the map type's own `roads` gets no junction piece or bridge. [`QM.Maps.crossings()`](#map-types-qmmaps) lists the crossings.

```toml
[map_types.example_village.groups.lane]
span = "across"
road = "dirt"
count = 2
spacing = 1500
area = { from = 1500, to = 7000 }

[map_types.example_village.groups.high_street]
span = "along"
road = "cobble"
area = { top = 330, bottom = 390 }

[map_types.example_village.groups.houses]
members = [{ object = "smallHouse", weight = 2 }, { object = "tinyHouse" }, { object = "workshop" }]
along = { group = "high_street", side = "both", setback = { min = 20, max = 60 }, gap = 50 }
area = { from = 1200 }
count = 14
```

**Along a line.** A group with `along = { group, side, setback, gap }` sets its members beside a span group's lines, one after another. They never stand on the line or on anything else. Buildings are turned so a door faces the line, as a map type's streets turn theirs. Its members are objects, or images that stand as one; `qm lint` reports a tree, a rock, a decal or a prefab there.

| `along` key | What it does |
|---|---|
| `group` | The span group. |
| `side` | `"both"` (the default), `"left"` (above a line along the map, left of one across it) or `"right"`. |
| `setback` | How far from the line's edge: `{ min, max }`, 20 to 40 unless set. |
| `gap` | The room between one member and the next (40). |
| `fill` | More members behind each one, away from the line, `gap` apart: `"one"` (the default, none behind), `"fill"` (as many as fit, up to 10 deep) or a number. |
| `align` | Where another line runs beside it on that side: against this line (`"near"`, the default), centered between the two (`"centre"`), or against the other (`"far"`). |
| `no_room` | What to do where a member doesn't fit, one of the values below or a list of them. |
| `shift_max` | The farthest `"shift"` moves a member; no limit unless set. |

`no_room` first tries `"smaller"` (the group's smallest member) and `"widen"` (set right at the line's edge) on the spot, in the order given. Then `"shift"` (the default) moves the member along a little, or `"skip"` leaves an empty lot.

The members are map objects, or images standing as one. A tree, a rock, a decal or a `prefab` can't be set along a line. Members keep their own size, and of their other keys only `id`, `weight`, `cover`, `side`, `where`, `buffs` and `state` are read. Of the group's `area`, only `from` and `to` count, and only beside a line along the map. Weights only rule out places where they come to nothing.

`river = true` makes a span a river. Its pieces are the game's river image unless the group gives members. Water lies along it and slows soldiers in it, as the game's rivers do. Trees and rocks the map type's own keys left beside it are cleared. A river and a road can't be the same span.

Where a road span crosses the river, the water under the road becomes a wooden floor that slows no one, and the river group's `bridge` member goes down on the crossing, its deck along the road. Unturned, the deck runs down the map, as a road piece does. With no `bridge` named, the floor is there with nothing drawn on it. `ford_chance` (0 to 100) is the chance that a crossing is a ford instead: no bridge, and the water stays. `QM.Maps.crossings()` gives a crossing's `shape` as `"bridge"` or `"ford"`.

```toml
[map_types.example_valley.groups.stream]
span = "across"
river = true
ford_chance = 25
bridge = "planks"
members = [{ id = "planks", image = "map/bridge.png", as = "decal" }]
```

**Shapes, patterns and masks.** `shape = { kind, ... }` holds a group to a shape, as `area` holds it to a box:

| `kind` | Its keys |
|---|---|
| `"rect"` | `x0`, `y0`, `x1`, `y1` |
| `"ellipse"` | `x`, `y`, `rx`, `ry` |
| `"polygon"` | `points = [[x, y], ...]` |
| `"blob"` | `x`, `y`, `radius` (200) and `roughness` from 0 to 1 (0.3): a circle with a ragged edge |
| `"band"` | `group`, `width` (200): within half the width of that span group's lines |

`pattern = { kind, spacing, jitter, angle }` takes the group's spots from a pattern instead of scattering them, then checks each as usual. `kind` is `"grid"`, `"rows"` or `"staggered"` (every other row moved half a step). `spacing` is a number or `[across, down]` (80). Each spot is moved by up to `jitter`, and the whole pattern is turned by `angle` degrees.

On a span, a pattern lays the lines at regular places, one every `spacing` across its area, like the streets of a grid of blocks. `count` caps them; without it there is a line at each place.

`mask = "<picture>"` stretches a grayscale picture in the mod over the group's area. Its brightness is the density: none where it is black, the most where it is white. The picture covers only the ground past `keep_start_clear`, so on a group with no `area` its left edge is at 600.

```toml
[map_types.example_farmland.groups.orchard]
members = [{ tree = 3 }]
area = { from = 3000, to = 4200, top = 80, bottom = 300 }
pattern = { kind = "staggered", spacing = [90, 70], jitter = 8 }

[map_types.example_farmland.groups.pond_reeds]
members = [{ image = "map/reeds.png", as = "decal" }]
count = 30
shape = { kind = "ellipse", x = 6000, y = 500, rx = 260, ry = 120 }

[map_types.example_farmland.groups.woods]
members = [{ tree = 9 }]
density = 30
mask = "map/woods_mask.png"   # painted: white where the woods are
```

**Bending lines, and where they end.** `curve` (0 to 10) makes a line wander; 0, the default, keeps it straight. A bending line stays on the map, drifts back toward where its rules put it, and lays its pieces turned along each bend. `pieces.bend` names a member laid over each bend of 4 degrees or more. A line turns that sharply with a `curve` above 2.5, or where it turns back from the map's edge.

`span_start` and `span_end` cut a line short. Each is a distance along the line's run (down from the top for a line across, from the start for one along), or the name of a span group. With a name, the line starts or ends where it first meets one of that group's lines, and that group goes down first. A line that meets none of them is not laid and counts as no room. A line shorter than one piece gets one piece, which ends at the junction and runs past the map's edge.

`junction` names the member put where a road span meets another road span, or `junction = { cross, t, l }` names one for each shape:

- `cross`: the two roads cross.
- `t`: one ends at the other. Unturned, the piece's stem points down.
- `l`: both end there. Unturned, the piece's arms point right and down.

Each piece is turned to the roads it joins. A shape with no piece of its own takes the other road's. Crossings closer than `junction_spacing` (200) are one junction, and `junction_clear` keeps a square that wide clear round each one.

Buildings set `along` a bending line follow it without turning with it. Vehicles drive along a bending road that runs along the map.

```toml
[map_types.example_farmland.groups.track]
span = "along"
road = "dirt"
curve = 6
area = { top = 300, bottom = 420 }

[map_types.example_farmland.groups.farm_lanes]
span = "across"
road = "dirt"
count = 2
spacing = 2000
span_end = "track"   # each lane ends at the track, in a T
```

**Lines round a group.** A group with `line = { around = "<group>" }` lays a line of its members round each member of that group, such as a fence round a farmyard. The line runs `pad` outside the member's box (30), and the group goes down after the one it goes round. With `line = { shape = { ... } }` it follows the edge of a `"rect"`, `"ellipse"` or `"polygon"` shape instead, such as a hedge round a field. Its pieces then lie on the edge, with no `pad`.

Straight pieces go end to end. A piece's length is its image's height (or `piece_length`), and unturned it runs down, as a span's does. `pieces` names members by id:

- `straight`: the first member unless set.
- `corner`: at each corner. Unturned, its arms go right and down.
- `tower`: in place of every `tower_every`-th straight piece.
- `gate`: where a road span crosses the line, turned along it. Without one there is an opening as wide as the road, and `gap` more.
- `ending`: where the line meets a group named in `joins = ["<group>"]`, for the walls of two compounds side by side.

A straight piece or tower that meets anything else but a decal is left out. Corners and gates always go down. Nothing goes off the map.

```toml
[map_types.example_farmland.groups.farmyard_fence]   # round the farmyards under Prefabs
line = { around = "farmyards", pad = 40, tower_every = 8, pieces = { straight = "rail", gate = "gate" } }
members = [{ id = "rail", object = "fence1" }, { id = "gate", image = "map/gate.png", as = "decal" }]
```

**Marked areas.** `mark = { kind, radius, effects, obstacle, margin }` leaves an area round each member the group puts down: its box, or a circle of `radius`. A `line` group leaves one for each line, the whole box it encloses. A span leaves the strip it covers. The areas are listed for Lua ([`QM.Maps.areas(kind)`](#map-types-qmmaps)).

- `kind` is `"impassable"` unless set, or a name of your own (`"water"`). The name alone stops no one.
- `obstacle = true` also puts each area on [`QM.Obstacles`](#obstacles), tagged with its `kind`, so the game's steering walks soldiers round it, `margin` pixels clear (0). It needs `obstacles` in `qm_features`.
- `effects` are buffs held by every soldier while he is inside an area, for when nothing routes round it.

```toml
[map_types.example_marsh.groups.deep_water]
members = [{ image = "map/pool.png", as = "decal" }]
count = 6
spacing = 400
overlap = true
mark = { kind = "water", radius = 60, effects = ["example_mod:wading"] }   # slowed while in it

[map_types.example_marsh.groups.boulders]
members = [{ rock = 3 }]
scale = 2
count = 10
mark = { kind = "impassable", obstacle = true, margin = 10 }   # walked round
```

**Where it draws, and other looks.** A member's `layer` says where its pieces draw. Unless given, it is its kind's layer.

- `"ground"`: among the game's ground patches, under the roads, drawn at the group's `scale`.
- `"flat"`: as a decal.
- `"standing"`: as an object.
- `"over"`: over the soldiers, as a tree's crown is, for awnings and canopies. It hides no one and casts no shadow. A blast leaves its `destroyed` image, or nothing.

An `image` with no extension is one of the game's by name (`"crater"`).

`looks = [{ image, destroyed, where, snow, factions, weight }]` gives a member other looks. As each piece goes down, one is picked by `weight` (1) among those that hold:

- `where`: a [where block](#where-in-the-campaign-where).
- `snow`: `true` only on a battle with snow, `false` only without.
- `factions`: only when either side is one of these faction replacements.

When none holds, the piece has the member's own look.

A ground member (`layer = "ground"`, or `as = "ground"`) with the mod's own picture can be made as the mod loads. `tile = { width, height }` repeats the picture over that size. `blend` fades its edges over that many pixels, or with `"round"` from 70% of the way out to an oval's edge. Full snow takes away the game's ground patches. A mod's own stay, and their `looks` can give them snow.

```toml
[map_types.example_woods.groups.pines]
members = [{ tree = 9, looks = [
  { image = "map/pine_snow.png", snow = true },
  { image = "map/pine_dry.png", factions = ["example_army"], weight = 2 },
] }]
density = 4

[map_types.example_woods.groups.awnings]
members = [{ image = "map/awning.png", layer = "over" }]
count = 3
```

**Hills.** A group with `hill = { radius, crest, buff }` makes a hill round each of its pieces, which are patches of the game's ground unless it gives members. Give the group a `count`: with none, the spacing alone fills the map with hills.

- The hill is a [marked area](#groups-objects-trees-and-rocks-by-rules) of kind `"hill"`, a circle of `radius` (200). Soldiers in it hold high ground, a buff like the game's own: 10 more damage resistance, detection and damage. `buff` names another.
- Two slopes slow soldiers walking up them, as the game's slopes do: one from the west going east, one from the east going west. They start `crest` from the middle (a third of the radius).
- With `ridge = true` in `hill`, the crest also blocks sight across it, unless whoever looks or is looked at stands on the hill.

**Ruins and old shelling.** `state = { destroyed, burnt }` puts each piece down as a blast left it, by chances in 100. It goes on a group or a member; a member's replaces its group's whole.

- `destroyed` is the game's own destruction on that piece alone. It leaves the wreck a blast leaves (or a mod's destroyed image), with no flying debris, sound or later blasts. It is for objects, trees and buildings: a house leaves its ruin, a concrete bunker too. Rocks and ground pictures stay as they are.
- `burnt` is rolled for a piece that isn't destroyed, and lays a burnt patch under it.
- `rubble = { group, radius }` names a group put round each destroyed piece, as children go round a parent (`per_parent`, `parent_distance`). `radius` is the farthest (80) when `parent_distance` has no `max`. A member's own goes round that member's pieces, the group's round the rest.

A group with `shelling = { radius, destroyed, scorch }` is old shelling. Its members are the holes (the game's crater unless it gives its own), placed by its rules after the other groups (its `priority` is 10 unless set). Give the group a `count` or `density`: with neither, holes fill the map.

Round each hole, within `radius` (80), every object and tree is destroyed by the `destroyed` chance (50). The ground is scorched by the `scorch` chance (30). Buildings stay as they are.

```toml
[map_types.example_front.groups.farms]
members = [{ object = "farmHouse" }, { object = "hayStack", state = { destroyed = 60 } }]
count = 6
state = { burnt = 40, rubble = { group = "debris" } }

[map_types.example_front.groups.debris]
members = [{ object = "rubble" }, { object = "plankPile" }]
per_parent = { min = 1, max = 3 }

[map_types.example_front.groups.old_barrage]
count = 25
area = { from = 4000, to = 9000 }
shelling = { radius = 100, destroyed = 70, scorch = 40 }
```

**In battle.** A member's `on_destroyed = { explosion, fire, spawn, buff }` happens when one of its pieces is destroyed, after the game's own destruction:

- `explosion`: an explosion at its spot: one of the game's by its [short name or tag](#ordnance-ordnance-and-explosions), or one from `[[explosions]]` as `<mod id>:<id>`.
- `fire`: a fire of the game's of that size.
- `spawn`: pieces of that group round the spot, `per_parent` of them within `parent_distance`. It must be a group of the map type itself, not a child, and it isn't put down when the map is built.
- `buff`: a buff held by what the piece left (its wreck).

When one blast sets off another, the chain stops five deep.

`light = { size }` makes a piece light the night as a fire of that size near the screen does, with no flames, harm or spreading. Sizes are the game's fire sizes: a fire of 4 is a small one.

`zone`, `spawns`, `garrison` and `objective` on a member start with the battle at its pieces: ground to hold, enemy groups that come out of it, soldiers there at the start, something for the squad to do. See [Zones and spawns](#zones-and-spawns), which also covers areas drawn on the map. [`QM.Maps.with(key)`](#map-types-qmmaps) lists the pieces carrying one.

```toml
[map_types.example_depot.groups.fuel]
members = [{ object = "tanker", on_destroyed = { fire = 8, spawn = "wreckage", buff = "example_mod:smoke" } }]
count = 2

[map_types.example_depot.groups.wreckage]
members = [{ object = "rubble" }, { object = "crate" }]
per_parent = { min = 2, max = 4 }
parent_distance = { min = 40, max = 150 }

[map_types.example_depot.groups.lamps]
members = [{ object = "barrel", light = { size = 6 } }]
count = 4
```

**Rules per parent.** A child group's `by_parent = { "<member id>" = { ... } }` gives its own rules round parents of that member. `on_parent`, `parent_distance` and `per_parent` go over the group's, and `members` lists the child's member ids that go there. `pattern` sets how they stand:

- `"ring"`: evenly round the radius.
- `"cluster"`: close in, within a third of it.
- `"scatter"`: anywhere within it.
- `"line"`: across it, through the parent.

The radius is `pattern_radius` (the farthest `parent_distance` unless set), and the number of pieces `pattern_count` (`per_parent` unless set).

```toml
[map_types.example_woods.groups.trees.children.undergrowth]
members = [{ id = "bush", image = "map/bush.png", as = "decal" }, { id = "stone", rock = 2 }]
by_parent = { oak = { on_parent = true, members = ["bush"] }, pine = { pattern = "ring", pattern_count = 5, pattern_radius = 70, members = ["stone"] } }
```

**Prefabs.** A member with `prefab` puts down several pieces together. Each piece is an `object`, a `tree`, a `rock`, or an `image` with `as`, at `dx` across and `dy` down from the spot. It takes its own `rotation`, `size`, `cover`, `destroyed` and `side`. Every piece must fit, or none of the prefab goes down.

The whole prefab turns with the group's `rotation` (random or degrees; `face` leaves it unturned) and grows with its `scale`, offsets and all. `mark` and spacing go by the prefab's spot. Children and `state` go by its first piece, so leave that one at the middle, with no `dx` or `dy`. `light`, `on_destroyed` and the keys of [zones and spawns](#zones-and-spawns) aren't read on a prefab.

```toml
[map_types.example_farmland.groups.farmyards]
members = [{ id = "yard", prefab = [
  { object = "barn" },
  { object = "hayBale", dx = 220, dy = -60 },
  { object = "hayBale", dx = 220, dy = 20 },
  { object = "cart", dx = -200, dy = 40, rotation = 90 },
] }]
count = 3
spacing = 1500
```

**Random numbers.** Each group draws random numbers of its own, from the battle's seed and the group's name, never from the game's. The same seed gives the same map. A change to one group leaves the others' spots as they were unless they meet it.

**Fixed placements.** `fixed = [...]` on a map type puts pieces exactly where given, whatever they stand on. They go down before any group, and the groups keep off them. Each entry is what a group member is, with `x`, `y`, `rotation` (0) and `scale` (1): `object`, `tree`, `rock`, `image` with `as` or `layer`, a `prefab`, `cover`, `light`, `on_destroyed`, `where`, `state`, `buffs` and the keys of [zones and spawns](#zones-and-spawns). A prefab turns and grows as one, and its `state` goes by its first piece. A building with no `rotation` keeps the turn its builder gives it.

QM Engine's Maps view writes these entries when a piece is dropped, moved or pinned there. It calls them pieces placed by hand.

An entry can vary by seed. Each entry draws random numbers of its own, so one with none of these keys goes down exactly where it is written.

- `group = "<group>"` makes it a slot that one of that group's members fills, picked by their weights for each seed. Give the group `count = 0` to have it put down only here. The group's children go round a slot's piece, and its `rooftops`, `mark` and `state` apply to it. Its `buffs`, and the near-rules that name the group, don't.
- `chance` is the chance in 100 that it goes down at all.
- `spread` moves it up to that many pixels.
- `rotation_jitter` turns it up to that many degrees either way.
- `set` files it under a name in the Maps view. Nothing in the game reads it.
- `name` names it for another entry's `link`.

`link = { to, side, gap, offset, rotation, pick }` puts an entry beside the piece of the entry named in `to`, as that piece went down, whatever its size. When the other is not put down, the entry goes at its own `x`, `y`.

| `link` key | What it does |
|---|---|
| `to` | The other entry's `name`. |
| `side` | The side of the other piece: `"right"` (the default), `"left"`, `"above"` or `"below"`. |
| `gap` | Pixels between the two boxes (0). |
| `offset` | Pixels moved along that side (0): down for `right` and `left`, to the right for `above` and `below`. |
| `rotation` | Degrees turned from the other piece. Unless set, the entry keeps its own `rotation`. |
| `pick` | For a slot: `"any"` member of its group (the default), the `"same"` one as the other, or a `"different"` one. |

```toml
[map_types.example_village]
fixed = [
  { object = "church", x = 4200, y = 360 },
  { id = "well", image = "map/well.png", x = 4500, y = 420, layer = "flat" },
  # Two houses side by side: whichever goes first, the second 40 pixels on, never the same one.
  { group = "houses", x = 5200, y = 200, name = "first_house", chance = 80 },
  { group = "houses", x = 5600, y = 200, link = { to = "first_house", side = "right", gap = 40, pick = "different" } },
]

[map_types.example_village.groups.houses]
count = 0
members = [{ object = "smallHouse", weight = 3 }, { object = "tinyHouse" }]
```

**When they don't fit.** A group that can't put down its count puts down what fits. It logs how many found no room, and the main reason:

- its edges and area left too few spots
- its rules did (weights, near-rules, noise)
- most spots were too near its others
- there was no room for the piece
- the map's time ran out

[`QM.Maps.Groups.report()`](#map-types-qmmaps) says the same for each group, and QM Engine's Maps view lists it.

The check notes rules nothing can meet: spacing wider than the area for a count, edge distances that meet in the middle, children of a group that puts down none, `on_parent` children on a tree's trunk. An `area` whose `from` is past its `to`, or `top` below its `bottom`, is an error, and the map type is left out. The check also notes a map type that lays more than about 4000 pieces, since every piece is kept in the save.

Needs `map_groups` in `qm_features`, besides `map_types`, for `groups` and `fixed`. A `zone`, `spawns` or `objective` also needs `zones`, `spawn_zones` or `objectives`.

Templates: [`map-groups`](#starting-from-a-template) and [`map-prefabs`](#starting-from-a-template).

### Where map types are used

**Classic.** `[map] types` lists `{ type, weight }`. `type` is a map type's key (another mod's as `<mod id>:<key>`), or `"game"` for the game's own field. Each new field draws one by weight (1 unless set) from all mods' lists together. With no list, it is the game's field.

**The Campaign.** A [`[campaign]`](#campaign-maps-campaign) entry's `builder` can be a map type's key, and its battles are fought on that type. In `qm.toml`, a builder that is neither the game's nor a map type is an error. In `faction.toml`, a name that is none of the same mod's map types only warns, as it may be another mod's.

**Saves.** The map is saved, and the type's images come back on load. Without the mod, the save keeps the map's pieces but not the type's images or the rooftops' buff. A piece with an image of the mod's own then shows as the game's piece it stands on (a crate, a tree, a patch of dirt).

Needs `map_types` in `qm_features`, and `campaign_maps` for a `[campaign]` builder.

Game files: `includes/urb_engine.lua` (`mapReset`), `includes/mapBuild.lua` (`createMNB2Map`, `generateBiome`).

Lua: [`QM.Maps`](#map-types-qmmaps). Template: [`map-types`](#starting-from-a-template).

## Map types: `QM.Maps`

[Map types](#map-types-map_types) from Lua:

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
| `QM.Maps.define(id, t)` | Adds a map type, with the keys of `[map_types.<key>]`; `id` is `<mod id>:<key>`. A type already there under that id is replaced. |
| `QM.Maps.classic(owner, list)` | Sets Classic's maps for a mod, as `[map] types`. It replaces the mod's list, the one in its `qm.toml` too. |
| `QM.Maps.find(name)` | A map type by its id or its key. |
| `QM.Maps.plan(t, seed, length)` | Where a seed puts the roads, buildings and rooftops, without building: `{ roads, buildings, rooftops, crossings, lots, dropped }`. |
| `QM.Maps.type()` | The id of the battle's map type, or `nil`. |
| `QM.Maps.rooftops()` | The battle's rooftops: `{ x, y, object }` each. |
| `QM.Maps.crossings()` | Where the battle's streets cross: `{ x, y }` each, some with a `shape`. |
| `QM.Maps.lots()` | The battle's empty lots: `{ x, y, w, l }` each, its middle and size. |
| `QM.Maps.snow(player, value)` | The map's [snow](#campaign-maps-campaign): `true`, `"patchy"` or `false`. Call it once the map is built. |
| `QM.Maps.with(key)` | The battle's pieces whose group member gave `key` (`"zone"`, `"spawns"`, `"garrison"` or `"objective"`): `{ entry, list, value }` each, `value` as the member gave it. |
| `QM.Maps.areas(kind)` | The battle's [marked areas](#groups-objects-trees-and-rocks-by-rules) of a kind (all with none), and the [areas](#areas-on-a-map-type) drawn on it. |
| `QM.Maps.size()` | The map's size: `{ height, length, start }`. `height` is 720 unless the type sets one, `length` the battle's, and `start` the ground kept clear, 600. |
| `QM.Maps.Groups.report()` | How the last map's [groups](#groups-objects-trees-and-rocks-by-rules) went down: `{ group, wanted, placed, short, ms, why, vacant, skipped }` each. |

What some of them take and return:

- `plan`: `t` is the type's table (from `find`), and `length` its own unless given. A road is `{ kind, x, y, length, along }` (its middle), a building `{ object, x, y, w, l }`, and a rooftop its building's index. `dropped` counts the buildings left out. Groups and `fixed` pieces are not in the plan.
- `crossings`: `shape` is `"cross"`, `"T"` or `"L"` where a map type's road spans meet, and `"bridge"` or `"ford"` where one crosses a river span.
- `areas`: each is `{ kind, name, x, y, r, box, group, effects, obstacle, margin }`, a circle `r` round `x, y` or a `box` `{ x0, y0, x1, y1 }`.
- `report`: `short` is how many found no room (`nil` when all fit), and `why` the main reason (`"edge"`, `"rules"`, `"spacing"`, `"room"` or `"time"`). `vacant` counts the places left empty. `skipped` is `"where"` or `"chance"` for a group not on this map.

In `define`, give a file of the mod's own by its full path, as `image_file`, `destroyed_file` or `mask_file` in place of `image`, `destroyed` or `mask`: `image_file = QM.Files.path("example_mod", "map/bush.png")` ([`QM.Files`](#files-of-a-mod-qmfiles)). A `sprites` file is a full path too. A type from Lua isn't checked as one in `qm.toml` is.

Needs `map_types` in `qm_features`.

---

# Map objects

These are the game's map objects: sandbags, wire, cars, crates and the rest. A mod puts them down where it wants, in its own images or other looks, with `[map]` and `place` in `qm.toml` or with `QM.Map` from Lua.

**What they reach:**
- The game's objects at a place or spot (`at`), alone, scattered or in a line (`count`, `spread`, `line`).
- Each one's images, standing and destroyed, cover and [aura](#auras-unit-and-rank-buffs) (`image`, `destroyed`, `cover`, `aura`).
- Other looks, by weight, for the objects the game puts down itself ([variants](#variants-other-looks-for-map-objects)).
- From `[map]`, a battle condition, a commander ability or Lua (`place`, `QM.Map.place`).

**What they don't reach:**
- Walls, windows and doors that block sight: [structures](#structures).
- New kinds of object: each stands on one of the game's (`object`) and acts like it.
- Whole maps: [map types](#map-types).

**Modes.** `[map] place` entries go down in every battle; one whose `where` gives steps or sectors, only in the Campaign. Variants work in every [game mode](#game-modes). Outside the Campaign the steps and sectors in their `where` are ignored.

## Objects on the map: `[map]` and `place`

`place` puts the game's map objects down as the game builds them, cover included. An entry can give an object the mod's own image and wreck, other cover and a [buff](#buffs-buffs) for soldiers nearby. A list goes in one of three places:

- `[map]`: put down as every battle starts.
- A [battle condition](#battle-conditions-conditions): put down as its battle starts.
- A [commander ability](#commander-abilities-abilities): put down where the player clicks.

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
| `image` | A file in the mod or a game image's name (in `faction.toml`, a file only). It is drawn at the size of the game image it replaces, so any resolution works. |
| `destroyed` | Its image after a blast, given as for `image`. Standing objects only. |
| `count` | 1 unless set. |
| `at` | `front` (default), `start`, `middle`, `enemy`, `anywhere`, `squad` or `line`, as in a [condition's call-ins](#battle-conditions-conditions), or `[x, y]`. An ability defaults to `click`, the clicked spot. |
| `spread` | How far from that spot they scatter: 150 for more than one, 0 for one. |
| `line`, `gap` | `line = true`: one under another, the middle of the line on the spot, `gap` apart. |
| `cover` | 0 to 100, laid as the object's own cover (a 60 by 60 box when it has none); `false` for none; or a table ([below](#cover-shapes)). The game's unless set. |
| `aura` | `{ buff, radius, targets }`: a [buff](#buffs-buffs) (its name or a table of numbers) held by soldiers within `radius` (150) while the object stands. `targets`: `allies` (default, its own side), `enemies` or `all`. |
| `side` | Whose it is, for its aura and for a buff's `held_by.objects`: `allied` (default) or `axis`. |
| `size`, `rotation` | Its size (10 is the game image's own) and turn in degrees. The game's unless set. |
| `time`, `spreads` | For [`fire`](#fire-qmfire): the seconds it burns, or `"lasting"` (the default), and whether it spreads. |
| `where` | `[map]` only: a [`where` block](#where-in-the-campaign-where). An entry whose block gives steps or sectors goes down only in the Campaign; one with `modes` alone, in those modes. |

**Images.** `image` changes only the picture: the object stays the game's in cover, size and what destroys it. A `decal`'s image is fitted to the patch of dirt it stands for, 12 by 12 pixels at `size = 10`, so a picture 60 pixels wide needs `size = 50` to be shown at its own width. A building takes no `image`; [`[sprites]`](#image-resolution-and-size) changes its floor and roof.

**Spots.** All of an entry's objects share the spot `at` picks.

- `front` and `line` are by the foremost Allied soldier. As a battle starts, that is at the start line.
- `squad` is near a random enemy soldier.
- An ability with no `click` entry places its objects at once when used, unless another of its effects needs a click.
- A scattered object whose image would cover a building or another object is tried again, up to 12 times. The last try stays where it falls.
- A scattered object can land off the map: heights run from 0 to 720 on the game's maps.
- The spot's height is random. A `line` is moved up or down so all of it stands on the map, or as much as fits, unless `at` is `[x, y]` or `click`.

**Gap.** Unset, `gap` is 100. For `car` and the objects below it in [the table](#the-games-map-objects) it is the length of the cover or wire they lay, if they lay any (110 for a car).

**Cover.** Objects the game's builder makes take [only the value](#the-games-map-objects) of `cover`, and some not even that. `size` and `rotation` change only the picture: the cover stays as laid.

**Destroyed.** Blasts destroy standing objects, buildings and a few flat ones, cover and all. A standing object with `destroyed` leaves that image where the game leaves its wreck. Where the game leaves only flying debris (sandbags, piles, barrel walls), a wreck is laid for it, drawn as a crate's debris without the mod.

`destroyed` is for blasts only. The game leaves its own wreck or debris when a crate, ammo crate, barrel, bench, cart, wheelbarrow, wood pile, hay or `fence1` burns in a fire, and when soldiers cut wire.

**Saves.** Placed objects are saved with the map, each under its game image's name, with its own image named from the mod and the file. Without the mod, the game's sandbags, car or crate is drawn instead until the mod is back.

`[map]` places its objects once a battle. A loaded battle, or a map the game keeps for the next battle, keeps the ones it has. It gets new ones only when none of them is left.

**Fortified floors.** The game centers a fortified building's floor picture by its plain floor's size, so a picture of another size lands off the building. The box car's (232 by 425 pixels over a 109 by 348 floor) sits 61.5 pixels right and 38.5 down. For a picture of your own, use the plain floor's size or [line it up](#lining-an-image-up) with an `offset` of half the difference, here `[-61.5, -38.5]`. The game has no fortified picture for a barn, a workshop or a Magdeburg house, so once fortified it shows no floor.

Needs `placed_objects` in `qm_features`: QuarterMaster draws placed objects' own images only when a loaded mod lists it, and a QuarterMaster older than 2.4.0 ignores `place` and `[map]`. A condition or ability with `place` also needs its own feature.

Some objects need a newer QuarterMaster: `river`, `bridge`, `crater`, `bigWater`, `tomb` and `minefield` need 2.6.0, `magdeburgHouse` 3.0.0 and `fire` 3.1.0.

Game files: `includes/urb_engine.lua` (`createSandBagWall2`), `includes/particlesSystem.lua` (`destruction`), `includes/drawFiles.lua` (`drawState0`).

Lua: [`QM.Map`](#map-objects-qmmap). Template: [`placed-objects`](#starting-from-a-template).

### Cover shapes

| `shape` | Laid as | Keys |
|---|---|---|
| `sides` | The default: two boxes either side of the object, as the game lays a car's or a fence's. A soldier behind either, seen from the shooter, is covered. | `value` (50), `length` (100), `width` (30), `gap` (10, from its middle to each box) |
| `box` | One box around it, covering from every side. | `value` (50), `width` (60), `length` (60) |
| `round` | A circle around it; the default when `radius` is given. | `value` (50), `radius` (50) |

`value` is the chance in 100, less the weapon's penetration, that the cover stops a shot. Covers don't add up. A sniper's shots pass `sides` and `round` cover.

Game files: `includes/mapBuild.lua` (`createCar`, `createTrench`).

### The game's map objects

Standing objects cast a shadow; flat ones lie under the soldiers. The objects from `sandBags` to `bigWater` in the table are built by the game's builder, with all it lays (the dirt under sandbags, a bunker's floor and roof). Only `magdeburgHouse` among them is built by QuarterMaster, as the game does it. Size and turn are the builder's unless set.

**Moved buildings.** `church`, `bigHouse`, `barn`, `farmHouse`, `smallHouse`, `tinyHouse`, `manor`, `workshop`, `tent`, `woodBunker`, `concreteBunker`, `ruins` and `ruinedTower` are built aside, then moved, floors and all, so the middle of their floors stands at the spot.

**Cover.** On the objects from `sandBags` to `bigWater` and on `tomb`, `cover` sets the value of the cover they lay. A table gives its `value` only, and an object that lays no cover gets none. On the moved buildings and `bridge` it changes nothing.

**Size and turn.** No building takes a `size`, nor do `ruins`, `ruinedTower`, `river`, `bridge` and `crater`. The moved buildings take no `rotation` either, except `ruins` and `ruinedTower`, which are roofless walls drawn on the ground. The game turns a `barn`, a `farmHouse`, a `mediumGermanBuilding` and a `cityBlock` at random.

**What they clear.** Some objects remove what is in their way, a mod's objects too. Put buildings first in a `place` list.

- The moved buildings remove the objects, trees and rocks under their floors, and a `bridge` those under its deck.
- The other buildings except `bunker`, and `defensivePosition`, `reinforcedWagon`, `flatBed` and `cisternWagon`, remove standing objects, trees and rocks within 200 of the spot.
- A `river` removes trees, rocks, leaves and other objects up to 200 either side of it, the whole height of the map, as the game's own does.

**Taken spots.** Where a building, a trench or pit, cover or water is in the way, the game's builder puts some objects at a random spot elsewhere on the map:

- `mortarPit` in every mode. Mortar pits also need 180 between them.
- `entanglement` in every mode but a running Classic battle.
- `barricade`, `radar` and `defensivePosition` in the Campaign and Mazocore.

At step 1 of the Campaign `germanBuilding` and `mediumGermanBuilding` always go to a random spot. On the Roer (steps 216 to 231) `defensivePosition` goes to the top or the bottom of the map, at height 90 or 625.

| Object | Kind | The game's image | Cover | A blast leaves |
|---|---|---|---|---|
| `sandBags` | standing | `sandBags` | 51, either side | debris only |
| `barrelWall` | standing | `barrelWall1`, `barrelWall2` | 40, either side | debris only |
| `barricade` | standing | `barricade` | 45, either side | `barricade_destroyed` |
| `civilianTruck` | standing | `civilianTruck1` | 45 either side of one end, 30 on the other | `civilianTruckDestroyed` and 1 to 5 fires |
| `tanker` | standing | `tanker` | none; blocks sight | `tankerDestroyed`, one time in four with fires |
| `entanglement` | standing | `entanglement` | none; slows and can pin those crossing | `entanglementDestroyed` |
| `cisternWagon` | standing | `cisternWagon` | none; blocks sight | `boxCar_destroyed` and 6 to 10 fires |
| `radar` | standing | `radarBase2` | none | debris only; its dish stays |
| `defensivePosition` | flat | the same name | 60, a box | `defensivePosition_destroyed` |
| `mortarPit` | flat | the same name | 60, round |  |
| `shellScrape`, `improvisedTrench` | flat | the same name | 40 and 45, a box |  |
| `rubble` | flat | `achRubbles` | 30, round; slows those crossing |  |
| `reinforcedWagon` | flat | `trainReinforcedWagon` | 50, a box | `boxCar_destroyed` |
| `flatBed` | flat, with six crates on it | `flatBed` | none | `boxCar_destroyed` |
| `germanBuilding`, `mediumGermanBuilding`, `cityBlock`, `boxCar`, `church`, `bigHouse`, `barn`, `farmHouse`, `smallHouse`, `tinyHouse`, `manor`, `workshop`, `tent`, `magdeburgHouse` | building | the same name | 50 inside; `boxCar` 40, `smallHouse` and `magdeburgHouse` 55, `manor` 65, `tent` 15 | its ruin, `<name>_destroyed` |
| `bunker` | building | `bunker2b` | 75 inside | the damaged `bunker2c`, then `bunker2_destroyed` |
| `woodBunker` | building | `bunker1` | 65 inside | `bunker1_destroyed` |
| `concreteBunker` | building | `bunker2a` | 75 inside | `bunker2b`, then as `bunker` |
| `ruins` | ruin | `ruins1`, `ruins2` | 41, a box |  |
| `ruinedTower` | ruin | `fortRuined` | 50, round |  |
| `rock` | rock | `rock1` to `rock5` | none; blocks sight |  |
| `river` | flat | `river` | none; its water slows those in it |  |
| `bridge` | flat | `bridge` | 5 on its deck; its water slows, its deck doesn't | `bridgeDestroyed`, all water, from bombs, shells, mortars and TNT |
| `crater` | flat | `crater` | none |  |
| `bigWater` | flat | `bigWater` | none; its water (a circle of radius 250) slows those in it |  |
| `tomb` | standing | `tomb1` to `tomb3` | 30, either side | `tombDestroyed` |
| `minefield` | mines | none | none |  |
| `fire` | a fire | none | none; burns whoever stands in it |  |
| `car` | standing | `car` | 50, either side | `car_destroyed` |
| `cart`, `bigCart` | standing | the same name | 50, either side | `crate2_destroyed` |
| `hayStack` | standing | `hayStack` | 35, either side | `hayStack_destroyed` |
| `hayBale` | standing | `hayBale` | none | `hayBale_destroyed` |
| `brickStack` | standing | `brickStack` | 40, either side | `crate2_destroyed` |
| `woodPile`, `plankPile` | standing | `woodPile1`, `plankPile` | 50, either side | debris only |
| `obstacle` | standing | `obstacle` | 40, either side; stops a vehicle that hits it for 60 seconds | debris only |
| `fence1`, `fence2`, `fence3` | standing | the same name | 50, either side | `fence1_destroyed`, `fence2_destroyed`, `fence3_destroyed` |
| `achWall` | standing | `achWall` | 50, either side | `achWallDestroyed` |
| `barbWire` | standing | `barbWire` | none; slows and hurts those crossing | `barbWireDestroyed` |
| `dragonTooth` | standing | `dragonTooth` | 30, either side; stops a vehicle that hits it for 30 seconds | `dragonTooth_destroyed` |
| `crate` | standing | `crate1` to `crate6` | none | `crate1_destroyed` or `crate2_destroyed` |
| `barrel` | standing | `barrel1`, `barrel2` | none | `crate2_destroyed` |
| `wheelBarrow` | standing | `wheelBarrow` | none | `crate2_destroyed` |
| `ammoCrate` | standing | `ammoCrateLargeClosed`, `ammoCrateMedClosed`, `ammoCrateSmallClosed` | none | `crate1_destroyed` and 1 to 4 small explosions |
| `bench` | standing | `bench` | none | `bench_destroyed` |
| `trench` | flat | `trench` | 76, a box |  |
| `prop` | standing | `crate1` | none | `crate1_destroyed` |
| `decal` | flat | `dirt1` | none |  |

**Water and craters.** `bridge` is the game's river crossing. `river`, `bridge` and `crater` are built where the game's builder chooses and moved to the spot, with all they lay. `bigWater` is built at the spot. A crater's size is the builder's (6 to 15). On the Roer the game builds another kind of bridge, and `bridge` puts nothing down.

`river`, `bridge` and `tomb` are never turned, because their ground doesn't turn with them. `bigWater` turns in quarters only.

**Tombs and mines.** `tomb` and `minefield` are QuarterMaster's. `tomb` is one tomb with the cover the game gives its tombs; the game's Halloween zombies rise from it. `minefield` is 1 to 10 of the game's Axis mines, within 200 across and 150 up or down of the spot. They are bouncing, anti-personnel and anti-tank mines, by the odds of the game's own minefields.

Game files: `includes/mapBuild.lua` (`createCar`, `createChurch`, `createRuins1`, `createRiver`, `createBridge`, `createCraters`, `createBigWater`, `createTombs`, `createMineField`), `includes/urb_engine.lua` (`createSandBagWall2`), `includes/particlesSystem.lua` (`destruction`).

### Variants: other looks for map objects

A `[sprites]` entry's `variants` give every object drawn with that image another look: cars, buildings, trees, the game's own and placed ones. Each object's look is picked by weight when it first appears and kept in the save:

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
| `file` | An image file in the mod, drawn at the size of the game image it replaces. |
| `floor`, `roof` | A building's, in place of `file`, for an entry named after the building (`church`, `cityBlock`). The game images are `<name>_floor` and `<name>_roof`. One left out stays the game's. |
| `destroyed` | The image left on the game's wreck after a blast: for standing objects, trees and buildings. |
| `weight` | On a variant: its chance against the others (1). On the entry: the chance of the game's own image against them (0 unless set, so every object gets a variant). |
| `where` | A [`where` block](#where-in-the-campaign-where): the Campaign steps and sectors where it can be picked. A sector weight there is its weight, and `"always"` picks it. |

Outside the Campaign the steps and sectors of a variant's `where` are ignored; `modes` and `not_modes` count everywhere.

The entry's name is the game image the object is drawn with: `car`, `cart`, `hayStack`, `crate3`, `barrel1`, `rock2`, `tree1` to `tree10`, a wreck such as `car_destroyed`, or a building (`barn`, `bigHouse`, `church`, `cityBlock`, `farmHouse`, `manor`, `smallHouse`, `tinyHouse` and the rest). Numbered sets keep the game's own roll, so `crate1` to `crate6` each take their own list. A fortified building's floor stays the game's.

Without the mod a save draws the game's images, and the picks come back with the mod.

The entry's `size` or `scale` still sizes the game's own image. Its place (`offset`, `rotate`, `flip`, `draw_size`) applies to the variants too, so art drawn another way round turns as the game's image does. It does not apply to a building's floor and roof, or to images from a [`place` list](#objects-on-the-map-map-and-place), which keep their own.

A faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds) takes the same keys while the faction is active. A missing file is an error there and keeps the whole faction from loading, while `qm.toml` leaves out only that variant.

Needs `map_variants` in `qm_features`: a QuarterMaster older than 2.4.0 ignores variants in `qm.toml` and leaves a faction with them out.

Game files: `main.lua`, `includes/drawFiles.lua` (`drawState0`).

Lua: [`QM.Map.set_variants`](#map-objects-qmmap). Template: [`placed-objects`](#starting-from-a-template).

## Map objects: `QM.Map`

Put down, find and take away [objects on the map](#objects-on-the-map-map-and-place) from Lua:

```lua
local logs

QM.Events.on("battle_start", function()
  logs = logs or QM.Files.image("example_mod", "props/log_wall.png")   -- mod_files
  QM.Map.image_name(logs, "example_mod:log_wall", "sandBags")          -- for a wall that comes from a save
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
| `QM.Map.place(object, x, y, opts)` | Puts one of the game's map objects (`QM.Map.OBJECTS`) at x, y. Returns its entry in the game's list, or `nil` when nothing was put down. `opts` is below. |
| `QM.Map.place_list(list, ctx)` | Puts down a `place` list, as a condition's or `[map]`'s. Returns how many were put down. |
| `QM.Map.objects(filter)` | The objects on the map, or those the filter picks. A list whose items have `entry` and `list`. |
| `QM.Map.remove(entry)` | Takes an object away with its cover and the loose pieces its builder laid (dirt, a flat bed's crates, a radar's dish). A bunker's gun stays. Returns whether it was there. |
| `QM.Map.image_name(image, key, like)` | Names an image `key` for saves: an object saved with it draws it again once the mod names it so again. `like`: the game image whose size it is shown at. |
| `QM.Map.img(entry)` | What draws an object: its own image while loaded, else the game's. |
| `QM.Map.footprint(entry, list)` | The box `{ x0, y0, x1, y1 }` an object's image covers as drawn (size and turn); a building's floors. |
| `QM.Map.turn(entry, quarters)` | Turns an object QuarterMaster put down 1 to 3 quarters clockwise about the middle of its footprint, with its cover and what its builder laid with it. Odd quarters only for a square one. Returns whether it turned. |
| `QM.Map.occupied()` | What stands on the map now: a list of `{ box, kind, entry }`, read as `o[1]`, `o[2]` and `o[3]`. `kind` is `"building"` (ruins too), `"road"` or `"object"`. |
| `QM.Map.in_building(x, y)` | Whether a point lies inside a building's footprint, ruins too. |
| `QM.Map.fits(box, opts)` | Whether a box is clear of what stands on the map. `opts`: `pad`, the room to keep (10); `roads = true` lets it lie on a road; `objects = false` minds only buildings and roads; `skip`, an entry to ignore. |
| `QM.Map.set_variants(name, list, weight)` | Adds [variants](#variants-other-looks-for-map-objects) for objects drawn with the game image `name`. `weight` is the chance of the game's own image (0). Returns how many were added. |

**`place` options.** `opts` takes a `place` entry's `image` and `destroyed` (an image or a game image's name), `cover`, `aura`, `side`, `size`, `rotation`, `time` and `spreads`. It also takes:

- `image_key` and `destroyed_key`: the images' names in saves. An image is drawn while its name is loaded, so give a mod's images the same key every time it runs, also in a battle that comes from a save.
- `id`: what `QM.Map.objects` finds it by.

An `aura`'s `buff` is a name here, from [`QM.Buffs.define`](#buffs-qmbuffs). A table of numbers is a warning, and the object stands without its aura.

**`place_list` context.** `ctx` gives `x` and `y` for `click`, `side`, `id` and `by`, a side: `squad` picks a soldier of the other. If the list has images of the mod's own or an aura's buff as a table, pass it through `QM.Map.prepare(list, "example_mod")` once first, which returns it. Its images are loaded ones (from `QM.Files.image`) or game images' names; a file's name does not work here.

**`objects` filter.** Keys, together or alone:

- `object`: a name.
- `placed`: `true` for anything QuarterMaster put down, or the id it was put down with: `"map:<mod id>"`, `"condition:<id>"` or `"ability:<id>"`. A mod's own condition or ability has the id `<mod id>:<key>`.
- `near = { x, y, radius }`.
- `list`: `"placeables"`, `"deco"`, `"buildings"`, `"rocks"`, `"mineField"` or `"fire"`.

**`set_variants` list.** Each item is `{ image, destroyed, weight, where }`, or `{ floor, roof, ... }` for a building, with images as for `place`. Their names in saves are `image_key`, `destroyed_key`, `floor_key` and `roof_key`. A later call adds to the list.

Needs `placed_objects` in `qm_features`, and the example `combat_events` and `mod_files` too.

## Fire: `QM.Fire`

A fire can be put on the map as an [object](#objects-on-the-map-map-and-place), here a farm burning since before the battle:

```toml
[conditions.scorched_earth]
title = "SCORCHED EARTH"
text = "The farms ahead were set alight."
place = [
  { object = "ruins", at = "enemy" },
  { object = "fire", count = 4, at = "enemy", spread = 200, size = 8 },             # until rain puts them out
  { object = "fire", count = 3, at = "front", spread = 250, size = 4, time = 90 },  # a minute and a half
]
```

`size` is as the game's fires: 10 for the flame's image at its own size, 4 unless set. With `time = "lasting"`, the default here, it burns all battle; with a number, that many seconds. Either way it keeps its size, and does not spread unless `spreads = true`.

What a fire does goes by its size:

- Within 7.5 times its size, soldiers are hurt every second, by up to about its size in health. They may catch fire, as in the game's fires, the bigger the likelier. A fire of size 2 or less hardly hurts anyone.
- Within 10 times its size, it burns crates, barrels, carts, hay and wood, and blows up cars and ammo crates. These can start fires of the game's.
- Within 15 times its size, it sets off mines.

Rain puts out fires smaller than 30, and water any. Soldiers with extinguishers can put fires out too.

Fires are saved with the battle. Without the mod they burn out as the game's do, a lasting one after about 17 minutes.

From Lua:

```lua
QM.Events.on("vehicle_destroyed", function(v)               -- combat_events
  QM.Fire.start(v.x + 60, v.y, { size = 6, time = 45 })     -- burning fuel beside every wreck
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Fire.start(x, y, opts)` | Starts a fire and returns it. `opts`: `size` (4), `time` (seconds or `"lasting"`) and `spreads`. Without `time` it is one of the game's: it burns 6 to 35 seconds, longer when it grows, and may spread. |
| `QM.Fire.out(x, y, radius)` | Puts out the fires within `radius` (50). Returns how many. |
| `QM.Fire.light(soldier, by)` | Sets a soldier on fire, as the game's flamethrower does. `by`: who did it. `false` when he burns already or is dead. |
| `QM.Fire.spray(from, opts)` | One puff of flame. `from`: `{ x, y, rotation, faction, by }`, facing `rotation` as a soldier does. Returns the soldiers it set alight. |
| `QM.Fire.flash(x, y, rotation, seconds)` | Only the flame's picture. |

`QM.Fire.spray` takes these `opts`: `range` (300), `cone` (30 degrees either side), `width` (0), `chance` (100), `friendly` (`false` spares `faction`'s own) and `flash` (`false`: no picture).

A flamethrower on a vehicle needs no Lua: a turret gun's [`flame`](#a-flamethrower-flame).

Needs `fire` in `qm_features`, and `placed_objects` for the object. The battle condition above also needs `conditions`, and the Lua example `combat_events`.

Game files: `includes/urb_engine.lua` (`fireUpdate`), `includes/particlesSystem.lua` (`createFire`).

---

# Structures

Walls, windows, doors and cover on buildings, map objects and a mod's own images, so that sight and cover follow the picture. They are written in `structures.toml`, or set from Lua with `QM.Structures`.

**What they reach:** zones (`line`, `box`, `circle`, `poly`) that block sight or movement by `kind` and give cover. A zone holds while the structure stands, is fortified or is destroyed (`when`).

**What they don't reach:** where buildings stand ([map types](#map-types), [map objects](#map-objects)), and their pictures ([Replacing art and sound](#replacing-art-and-sound-assets)).

**Modes.** Every [game mode](#game-modes).

## Structures: `structures.toml`

In the game a building is only its floors: cover areas over its footprint. A line of sight that enters and leaves a wood or concrete floor is blocked, windows or not. A soldier inside sees and is seen on every side.

A profile splits a structure into zones: walls, windows, doors, obstacles and the cover beside them. Profiles go in `structures.toml` at the mod's root:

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

# The game's ruins: cover on either side of a broken wall. The wall gets no zone of its own.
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

Points are the game's pixels at size 10. 0, 0 is the picture's middle, and y goes down. A building's picture is its floor image (`church_floor`). Zones turn and scale with the object. [QM Engine's Structures view](#structures-drawing-walls-and-cover) draws them for you.

| Key | Meaning |
|---|---|
| `[<key>]` | The image the structure is drawn with (below). |
| `floor_cover` | Floor cover where no zone decides: a number, or `{ standing = 40, fortified = 80 }`. The game's unless set. Buildings only. |
| `[[<key>.zones]]` | The [zones](#zones-walls-windows-doors-and-cover), in order, at most 200. |

**`[<key>]`** is one of these:

- a building's name (`church`, `smallHouse`)
- a map object's image (`sandBags`, `ruins1`)
- a file of the mod's own, quoted, as `place` and [variants](#variants-other-looks-for-map-objects) draw it (`"props/hut.png"`)
- another mod's file (`"other_mod:props/hut.png"`)

**`floor_cover`.** Once the building is [fortified](#sight-cover-and-wrecks), its floors give at least 75 unless `fortified` is given. Ruins (`ruins1`, `ruins2`, `bigRuin`) are map objects and keep the game's floor cover.

The game tells by a floor's cover whether a soldier is indoors: 40, 50 or 55 on wood, 75 on concrete, 65 on the dirt floor of the wooden bunker (`bunker1`). Indoors he fires no mortar, and bounding mines don't hurt him. With any other `floor_cover` he no longer counts as indoors.

When several mods have a profile for the same key, the last loaded mod's is used whole.

The game's soldiers ignore movement blocking. A mod that moves soldiers itself asks `QM.Structures.crosses` with `"move"`.

QuarterMaster hooks only what the loaded profiles need. Zones that block sight, and windows, doors and openings, need the sight checks. `cover` and `floor_cover` need the cover areas and the cover roll. Where no zone blocks the sight, the game's own check decides, with its trees, rocks and vehicles.

Needs `structures` in `qm_features`. A mistake leaves out only that profile, with the reason in the log. A file that is not valid TOML is left out whole. A mod can be just `mod.json` and `structures.toml`.

Game files: `includes/urb_engine.lua` (`los`, `insideBuilding2`, `savedByCover`, `fortify`).

Lua: [`QM.Structures`](#structures-qmstructures), and the event `structures_changed`. Template: [`structures`](#starting-from-a-template).

### Zones: walls, windows, doors and cover

A zone has one shape:

| Shape | Written |
|---|---|
| `line` | `[[x1, y1], [x2, y2]]`, `thickness` wide (8 unless set, at most 200). |
| `box` | `[x1, y1, x2, y2]`, two corners. |
| `circle` | `[x, y, radius]`. |
| `poly` | 3 to 64 points: `[[x, y], [x, y], [x, y]]`. |

And these keys:

| Key | Meaning |
|---|---|
| `kind` | What the zone is, from the table below. `cover` unless set. |
| `sight`, `move` | `true` lets it pass, `false` blocks it, whatever the kind says. A door with `sight = false` is shut. Not on `cover` zones. |
| `cover` | 0 to 100, for a soldier standing in the zone. Only on zones that movement passes: `cover`, `door`, `closed_door`, `opening`, or any with `move = true`. |
| `facing` | Which shooters the cover holds against: `all` (the default), `out`, `in`, `left` or `right`. |
| `resist` | 0 to 100, taken off the shooter's penetration (down to 0) for a soldier in the zone, as for a stone wall that rifle rounds don't go through. Does nothing without the zone's own `cover`. |
| `when` | `"standing"`, `"fortified"`, `"destroyed"`, or a list. Standing and fortified unless set. |
| `name` | Shown in QM Engine and in Lua. |

| `kind` | Sight | Movement |
|---|---|---|
| `wall` | blocked | blocked |
| `window` | passes | blocked |
| `door`, `opening` | passes | passes |
| `closed_door` | blocked | passes |
| `obstacle`, a low object such as a pew or sandbags | passes | blocked |
| `cover`, ground a soldier stands on | passes | passes |

**`cover`.** As with the game's cover areas, a hit is stopped when a roll of 1 to 100 is below the cover less the shooter's penetration. On a `circle` zone, snipers ignore the cover and armor-piercing rounds add 10 penetration.

**`facing`.** `out` holds against shooters on the far side of the zone from the object's middle, and `in` against those on the same side as the middle. For a line, that is measured across it. `left` and `right` are for a line only: its sides, looking from its first point to its second.

**`when`.** A zone for both standing and fortified gives at least 75 [once fortified](#sight-cover-and-wrecks).

Game files: `includes/urb_engine.lua` (`savedByCover`, `applyLoot`).

### Sight, cover and wrecks

**Sight.** A zone that blocks sight blocks any line crossing it, unless the soldier at either end stands in it. A soldier at a wall therefore sees past it.

A window, door, closed door or opening over a wall of the same profile is a gap in that wall for what it lets through. Draw the whole wall, then the gaps over it. A building whose profile has a window, door, opening or any sight-blocking zone is no longer blocked by its floors.

A [map type](#map-types-map_types) turns a building with doors so one faces a street or an alley.

**Cover.** Draw cover on the ground beside what gives it: a strip on each side of a pew, facing it (`left` or `right`), or one inside a window facing `out`.

As in the game, a soldier's cover comes from the first area holding him. The profiles' zones come first, in written order, then the game's own areas (floors, sandbags). A zone holds only its own shape, and one facing away from the shooter is skipped for that shot.

Three things in the game look past the shape and `facing`:

- **Infantry in the same place.** Cover does not stop a soldier's shot when he and his target stand on the same building's or object's ground, or when both stand in `circle` areas, even two different ones.
- **Explosions** go by the upright box round the zone. When one goes off outside the building, a pinned soldier in that box is safe. Any other soldier in it is safe when a roll of 1 to 100 is below the cover. Classic has rules of its own for the player's side.
- **Soldiers looking for cover** run to a zone as they do to the game's own cover, to any spot in that upright box. Draw slanted cover as several short zones.

**Fortified.** When a sapper fortifies a building or ruin, the game sets all its cover to 75, and yours follows. A zone that also holds while standing, and a `floor_cover` with no `fortified` value, then give 75, or their own cover when that is higher.

For any other value, give the fortified building cover of its own, which counts as written:

```toml
[[church.zones]]
name = "behind the altar"
line = [[-274, -24], [-274, 77]]
thickness = 30
cover = 65
when = "standing"

[[church.zones]]
name = "behind the altar, fortified"
line = [[-274, -24], [-274, 77]]
thickness = 30
cover = 70
when = "fortified"
```

**Wrecks.** A destroyed building's or map object's `when = "destroyed"` zones hold over its wreck, unless the wreck has its own profile (`church_destroyed`).

Objects that leave the same wreck share its zones. Carts, barrels and brick stacks all leave `crate2_destroyed`, so `destroyed` zones on one hold over the wrecks of all. An object drawn with a mod's file has its own: the `destroyed` zones of that file's profile hold over its wreck.

**Ruins.** For a ruin's wall that blocks nothing, draw only `cover` on either side, as `ruins1` above. The ruin's floor still blocks sight through it, whatever its profile says.

Game files: `includes/urb_engine.lua` (`los`, `los2`, `savedByCover`), `includes/particlesSystem.lua` (`destruction`).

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
| `QM.Structures.define(key, profile, owner)` | Sets a profile, or removes it with `nil`. `owner` is the mod's id. |
| `QM.Structures.profile(key)` | The profile in force for a key, or `nil`. |
| `QM.Structures.keys(owner)` | The keys of the profiles in force, sorted. With `owner` (a mod's id), only that mod's, `structures.toml` included. Needs QuarterMaster 2.4.1 (`min_qm`). |
| `QM.Structures.zones(filter)` | The zones on the map now, in world coordinates. Filters: `key`, `blocks = "sight"` or `"move"`, `cover = true`, `near = { x, y, radius }`. |
| `QM.Structures.crosses(x1, y1, x2, y2, what)` | The first zone on the line that blocks `what`, `"sight"` (unless set) or `"move"`, and where the line meets it (x, y). `nil` when clear. Zones holding either end don't count. |
| `QM.Structures.at(x, y)` | A list of the zones holding a point. |
| `QM.Structures.doors(entry, list)` | An object's `door`, `closed_door` and `opening` zones: a list of `{ x, y, nx, ny, name }`, with `nx`, `ny` pointing out. `list` is `"buildings"` unless set. |
| `QM.Structures.changed()` | A count that rises each time the zones are matched to the map. |
| `QM.Structures.rebuild()` | Matches the profiles to the map now, after a mod moved objects or changed their images itself. |

`define` takes a profile in `structures.toml`'s form, with the zones as a list and the shapes as tables. The key of a mod's own file is `"<mod id>:<file>"` here. A zone with an unknown `kind` or a wrong shape is left out with a line in the log, and the rest of the profile stays.

With `keys`, `profile` and `define`, a mod can switch its own profiles off and on.

A zone on the map has these fields:

| Field | Holds |
|---|---|
| `key`, `object`, `state` | The profile's key, the game's entry for the object, and the state it is in. |
| `name`, `kind`, `cover`, `resist`, `facing` | As in the profile. Once fortified, `cover` is the raised value. |
| `sight`, `move` | `true` where they pass, `false` where the zone blocks them. |
| `shape` | `"circle"` or `"poly"`: lines and boxes are given as their corners. |
| `pts` | The outline of a `"poly"`. A line also has `line`. |
| `cx`, `cy`, `r` | The outline of a circle. |
| `minx`, `miny`, `maxx`, `maxy` | The bounding box. |

Zones are matched when a battle starts or is resumed, and again when objects are added, removed, fortified or destroyed. QuarterMaster looks for such a change up to five times a second, when the game checks sight or cover or your code asks for zones. After a structure is fortified or destroyed, the next such check always matches again. An object your code moved goes unnoticed until you call `rebuild`. `structures_changed` fires on each match.

Needs `structures` in `qm_features`, and `events` for `QM.Events`.

---

# Camera and taller maps

Zoom, battles on maps taller than the screen, and an interface that keeps its place whatever the camera does.

Two names in `qm_features` turn it on, and each works without the other:

| Feature | Gives |
|---|---|
| `camera` | `QM.Camera`: zoom, positions on the screen and the map, and drawing and buttons for your interface. |
| `tall_maps` | Battles that use a map type's whole `height`. |

Until a mod lists one of them the camera is the game's own. Listing `camera` alone changes nothing a player sees: there is no zoom until a mod sets it up.

**Modes.** Classic and its modes, Trench mode, special events and the Campaign. The landing and Mazocore keep the game's own view: 720 high, no zoom. Your drawing and buttons work there too.

## Zoom

```lua
QM.Camera.configure({ zoom = { min = 0.5, max = 2 } })
```

Call it when your Lua loads or at any time in a battle. The mouse wheel then zooms towards the pointer. Clicks, orders, the selection box and hover texts land where they should at any zoom, and the battle's bar keeps its size.

| Key of `zoom` | Does |
|---|---|
| `min`, `max` | The widest and the closest view (0.5 and 2), from 0.1 to 8. 1 is the game's view, 2 is twice as close, and 0.5 shows twice as much each way. |
| `start` | The zoom a battle starts at (1). It has to lie between `min` and `max`. |
| `step` | How much one notch of the wheel changes it (1.2). Above 1. |
| `wheel` | `false` keeps the wheel for your own code, which then zooms with `set_zoom` (true). |
| `beyond` | `true` lets the view go wider than the map (false). |

Without `beyond` the view stops at the map's edges, so on a map 720 high it goes no wider than the game's.

Each call sets all of `zoom`: a key you leave out is back at its default. With a wrong value nothing of `zoom` changes, the log says why, and `configure` returns `false`.

While zoomed in, W, S and the up and down keys also move the camera up and down. `zoom = false` takes the zoom away again. `scroll = false` beside `zoom` leaves W, S and the up and down keys to your code. When two mods configure the camera, the last one counts.

To let the player decide, call `configure` with the value of one of your [options](#settings-keybinds-and-menus-configtoml).

## Where things are

The screen is 1280 by 720, whatever the size of the player's window. Distances on the map and on the screen are the same only at zoom 1, so ask for the position you need:

| Function | Does |
|---|---|
| `QM.Camera.mouse()` | The pointer: `sx, sy, mx, my`, on the screen and on the map. |
| `QM.Camera.to_map(sx, sy)`, `to_screen(mx, my)` | From one to the other. |
| `QM.Camera.view()` | What the screen shows of the map: `x0, y0, x1, y1`. |
| `QM.Camera.at()` | The map position of the screen's top left corner. |
| `QM.Camera.look(x, y)` | Moves the camera to a spot, as near the middle of the screen as the map lets it. |
| `QM.Camera.zoom()` | The zoom now. |
| `QM.Camera.set_zoom(z, sx, sy)` | Zooms at once, within `min` and `max`. The map under the spot `sx`, `sy` of the screen (the middle unless given) stays put. Returns `false` where there is no zoom. |
| `QM.Camera.height()` | The battle's map height: 720 unless `tall_maps` is listed and the map is taller. |

## An interface that keeps its place

The usual way to put something on the battle screen is to add `player.screenx` and `player.screeny` to its position. If you leave one out, it drifts as soon as the camera leaves the top of the map. These functions take plain screen positions, or map positions, and do the rest:

```lua
-- A panel at the bottom right of the screen.
QM.Camera.on_screen(function(width, height)
  love.graphics.setColor(0, 0, 0, 0.7)
  love.graphics.rectangle("fill", width - 210, height - 220, 180, 40)
  love.graphics.setColor(1, 1, 1)
  love.graphics.print("Reserves: 3", width - 200, height - 210)
end, "example_mod")

-- A ring on the ground. x0, y0, x1, y1 is what the screen shows of the map.
QM.Camera.on_map(function(x0, y0, x1, y1)
  love.graphics.circle("line", 900, 360, 150)
end, "example_mod")

-- A button over the panel. It draws nothing itself.
QM.Camera.button({
  id = "example_mod_reserves", x = 1070, y = 500, w = 180, h = 40,
  tip = "Call the reserves",
  on_click = function() print("called") end,
}, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Camera.on_screen(fn, owner)` | Calls `fn(1280, 720)` each frame of a battle, over the game's bar. The pause menu goes on top. |
| `QM.Camera.on_map(fn, owner)` | Calls `fn(x0, y0, x1, y1)` each frame with map positions, over the map and soldiers and under the bar. |
| `QM.Camera.button(t, owner)` | Adds a button with an `id`, its top left corner `x`, `y`, and its size `w`, `h`. The other keys are below. |
| `QM.Camera.remove_button(id)` | Takes one away. |
| `QM.Camera.draw(where, fn, ...)` | Calls `fn(...)` at once with `where` `"screen"` or `"map"`, from code of yours that already runs while the battle is drawn. |
| `QM.Camera.off(owner)` | Takes away an owner's drawing and buttons. |

A button also takes these keys:

| Key | Does |
|---|---|
| `tip` | The hover text. |
| `on_click` | The function a click calls. Without it, a click calls the global function `<id>Button`, which must exist. |
| `when` | A function. The button is there while it returns true. |
| `map` | `true` for a button that stands on the map. |

- A button has no picture. Draw it yourself.
- Start a button's `id` with your mod id. The words to keep out of it are the ones for [any battle button](#a-button-in-the-battle).
- With `on_click`, a click on the button does not also move the squad. An error in `on_click` is not caught.
- An `on_screen` or `on_map` function starts with the color white, and colors and fonts are put back after it. One that fails is dropped with a line in the log.
- `draw` also starts with white, and puts back the colors, fonts and transforms you set. It returns `true` and what `fn` returned, or `false` and the error. It logs nothing.

## Taller maps

With `tall_maps` in `qm_features`, a battle on a [map type](#map-types-map_types) with a `height` over 720 uses all of it. Without the feature the generator still fills the whole height, but the battle stays in the top 720 unless your own code does otherwise.

```toml
[map_types.example_valley]
length = 6000
height = 2400
```

- **The camera** goes up and down with W and S or the arrow keys.
- **Orders, steering and guns** reach the whole height: the game's limits at the top and bottom of its own map move to this one's edges.
- **The enemy** of a new battle stands all over the map. Waves, flank attacks, call-ins and shells that the game sends at a random height come within a screen above or below the squad.
- **Aircraft** fly over the squad's part of the map, or over the spot they were called to. What they drop falls under them.
- **Rain, clouds and the sounds of the front** follow the camera and the squad.
- **Trench mode** digs its five trenches down the whole map, each of one kind. Both sides' soldiers come in along all of it. The commander divides the whole height into his three flanks.

On a map 720 high nothing changes. Code of yours that keeps something inside a battle's ground should use `QM.Camera.height()` in place of 720.

---

# Battle screen

Your own interface in a battle: hide pieces of the game's, and put buttons, portraits, panels and things to click on the map in their place. `[hud]` in `qm.toml` hides pieces and adds buttons without any Lua; `QM.Hud` does the rest.

**What it reaches:**
- The Campaign's faces, the columns over a face, the commander's abilities, the minimap, and the texts and cards around them.
- Buttons with a picture, a label, hover text, a count, a price, a cooldown, a number of uses, a key, menus in menus, and a target to click.
- Portraits, windows over the battle, and clicks on soldiers, vehicles, objects or the ground.
- The game's lines over soldiers, such as "Obstructed by" and "jam".

**What it doesn't reach:**
- The buttons of Classic and Trench mode, their prices and the TP counter. They stay, and your own stand above them.
- Mazocore's tray of commands and its banner.
- The game's menu pages: those are [`QM.UI`](#the-games-menu-pages-qmui)'s.

**Modes.** Every [game mode](#game-modes). The faces, columns and abilities are the Campaign's and Mazocore's, so hiding them changes nothing in Classic. Nothing of yours shows on the landing craft, while the screen fades in or out, or under the pause menu.

Needs `hud` in `qm_features`. It brings what `ui` and `camera` give as well, apart from the zoom, which still needs `camera`. Several mods can use it at once: hidden is what any of them hides, and their buttons share a row.

## The battle's screen: `[hud]`

```toml
[hud]
hide = ["faces", "version"]

[hud.lines]
hide = ["obstructed", "jam"]
except = "selected"                     # whose lines still show

[[hud.buttons]]
id = "patch_up"
ability = "patch_up"                    # its name, text, icon, cooldown and uses are the ability's
key = "b"
cost = { supplies = 1 }

[[hud.buttons]]
id = "radio"
icon = "radioProceeduresIcon"
name = "Radio"
text = "What headquarters can send."
opens = "radio"                         # the buttons with menu = "radio", and Back

[[hud.buttons]]
id = "ask_supplies"
menu = "radio"
icon = "supplyIcon"
name = "Supplies"
text = "Three more, once a minute."
cooldown = 60
event = "example_mod:supplies_asked"    # screen.lua answers it
```

| Key of `[hud]` | Meaning |
|---|---|
| `hide` | The game's pieces that are not shown (below). |
| `lines` | The game's lines over soldiers that are not shown (below). |
| `rows` | Places for buttons (below). |
| `buttons` | The buttons. |
| `where` | A [`where` block](#where-in-the-campaign-where) for all of this `[hud]`. For another set of pieces and buttons in another mode, write a second file in the mod's `qm/` folder with a `[hud]` of its own. |

### Pieces of the game's screen

A hidden piece is not drawn, can't be clicked, and leaves its keys to others.

| Piece | What it is |
|---|---|
| `faces` | The squad's row at the bottom left, with its bars, and keys 1 to 7, which pick its soldiers. |
| `columns` | A soldier's class, upgrades and skills, over his face. |
| `abilities` | The commander's abilities at the bottom right. |
| `minimap` | The line at the top with the squad on it. |
| `progress` | The sector and the attempt at the top right. |
| `difficulty` | The signs in the top left and bottom right corners. |
| `version` | The game's version at the bottom right. |
| `soldier_card`, `vehicle_card` | What pointing at a soldier or a vehicle shows. |

The Tab key still hides the faces, the abilities and the minimap, and your buttons and portraits with them. Panels stay.

### Lines over soldiers

`hide` in `[hud.lines]` takes `obstructed`, `jam`, `bleeding`, `all`, or words the line has in it, in English. Lines of other mods made with `floatyText` count too. `except = "selected"` keeps the lines of selected soldiers, `except = "squad"` those of all the player's own.

### Buttons

| Key | Meaning |
|---|---|
| `id` | Its name; `<mod id>:<id>` in Lua. |
| `icon` | Its picture: an image's name in the game, or a file in the mod. |
| `label` | Words on the button. With a picture they stand under it, or beside it on a wide button. |
| `name`, `text`, `rows` | The hover text: its title (the label unless set), its words, and lines of `["name", "value"]`. The price, the time left and the uses left are added. |
| `ability` | What a click does: the effects of an [`[abilities]`](#commander-abilities) entry of your file, or of another mod's as `<mod id>:<id>`. What the button leaves out (`name`, `text`, `icon`, `cost`, `cooldown`, `uses`) is the ability's, and one that needs a spot asks for the click. Give the ability `weight = 0` and it is never offered as a card. The game's own abilities only work from their cards. |
| `event` | What a click does: it sends this event, which [`QM.Events.on`](#game-events-qmevents) hears with the target and the button's id. Start its name with your mod id. |
| `opens` | What a click does: it shows a menu in the button's row, with Back at the end. |
| `menu` | The menu the button is in. A menu's button can open another menu. |
| `row`, `order` | The row it is in (`main` unless set), and its place there: lower numbers first (0). |
| `key` | A key that presses it while it is on the screen, as a [keybind's `default`](#keybinds). It is listed under Controls, where the player can change it. |
| `cost` | The price from the commander's [resources](#resources): `{ <resource> = amount }`. `tp` is Classic's tactical points. A resource the commander doesn't keep costs nothing, nor does `tp` outside Classic. |
| `cooldown`, `uses` | Seconds of battle before it works again, and how many times it works in a battle. Both are in the save, and a new battle starts without them. |
| `target` | The click asks for another one on the map (below). |
| `sound` | A game sound played when it is used. |
| `where` | A `where` block of its own. |

A refused button says why, in the game's lines in the middle of the screen, and costs nothing.

### Rows

Buttons stand in `main` at the bottom right, and move up when the game's own bar is there. `[hud.rows.main]` moves it, and any other name makes a row of your own:

```toml
[hud.rows.support]
x = 40                                  # its left end
y = 110
align = "left"
size = [120, 30]                        # wide buttons, for words
```

| Key | Meaning |
|---|---|
| `x`, `y` | Where it starts on the screen, which is 1280 by 720: its right end, its left end with `align = "left"`, or its middle with `"center"`; and the top of its first line. |
| `align` | `"right"` (it fills from the right, as the game's bar), `"left"` or `"center"`. |
| `width` | The room before it wraps to another line (560). Lines go up from a row in the lower half of the screen, and down from one in the upper half. |
| `size`, `gap` | A button's side, or `[width, height]` (44), and the room between two (6). |

They keep their place whatever the camera does.

### Targets

`target = "spot"`, `"soldier"` or `"vehicle"`, or a table:

| Key | Meaning |
|---|---|
| `kind` | One of the three. |
| `side` | `"allied"`, `"axis"` or `"any"` (the default). An enemy counts once he is spotted. |
| `reach` | No further than this from one of the selected soldiers, or of the squad when none is selected. The circle round the nearest one is drawn. |
| `radius` | A circle this big is drawn round the pointer. |

The circle at the pointer is green where a click will do. A click that won't do says why and asks on. The right mouse button or Backspace calls it off, and nothing is paid until the target is picked.

## The battle's screen from Lua: `QM.Hud`

Ids are `<mod id>:<name>`. Calling a function again with the same id changes the keys you give, and `false` takes a key away. Call them when your Lua loads or at any time later.

A click on anything of yours never reaches the game: nobody moves and nobody is selected. Your functions are asked about 20 times a second, so they can use `if` freely but should not search the whole map. One that fails is taken out with a line in the log, and the battle goes on.

| Function | Does |
|---|---|
| `hide(owner, pieces, where)`, `show(owner, pieces)` | Hides pieces (a name or a list), and takes that back, for all of the owner's without a list. `where` is a `where` block or a function. |
| `hidden(piece)` | Whether a piece is hidden now. |
| `lines(owner, filter)` | `{ hide = { ... }, except = ... }`, or a function that gets each line and its soldier or vehicle: `false` drops it, and a string takes its place. Without a filter the owner's is gone. |
| `row(id, t)` | A row, with the keys of `[hud.rows]`. |
| `button(id, t)` | A button (below). |
| `press(id)` | As a click on it. |
| `state(id)` | Its `cooldown` (seconds left) and `used`, in a table to read or change. |
| `menu(row, name)` | Opens a menu in a row; without a name, closes them. |
| `portraits(id, t)`, `clickable(id, t)`, `ground(owner, t)`, `panel(id, t)` | Below. |
| `aim(owner, target, fn)`, `cancel()` | Asks for a target without a button. `fn` gets the target, or `nil` when it is called off. |
| `remove(id)`, `off(owner)` | Takes one thing away, or everything of an owner's. |

### Buttons: `QM.Hud.button`

```lua
-- A button that waits for a click on an enemy in sight, and keeps him in sight for a minute.
QM.Hud.button("example_mod:mark", {
  icon = "sniper_skill_1", name = "Mark", text = "Keeps an enemy in sight for a minute.",
  order = 1, cooldown = 45,
  target = { kind = "soldier", side = "axis", reach = 900 },
  enabled_if = function() return player.bcModNight ~= 1, "Too dark" end,
  on_click = function(target) target.soldier.flagged = 60 end,
})
```

It takes the keys of `[[hud.buttons]]`, for a button of your `qm.toml` too, and:

| Key | Meaning |
|---|---|
| `on_click(target, id)` | What a click does. `target` has `x`, `y` and `soldier` or `vehicle`; without a `target` key it is `nil`. Return `false` and the click is refused: nothing is paid or counted. |
| `shown_if()` | The button is there while it returns true. |
| `enabled_if()` | Gray and refused while it returns false. A second value is the reason, shown in the hover text and when it is clicked. |
| `count` | A number in its corner, or a function that returns one. |
| `icon` | An image (`love.graphics.newImage`) works as well as a name. |
| `rows` | A function that returns the list works too. |
| `target` | Also `from`, whom the reach is measured from: a soldier, a list, or a function that returns either. And `valid(target)`, which returns whether it will do, and why not. |

### Portraits: `QM.Hud.portraits`

A row you fill yourself. A portrait can stand for one soldier, a group of thirty, a player or a patient:

```lua
QM.Hud.portraits("example_mod:teams", {
  keys = true,                                    -- 1 to 9 click them
  items = function()
    for _, team in ipairs(teams) do
      local health, up = 0, 0
      for _, s in ipairs(team.men) do
        if alive(s) then health, up = health + s.health / s.maxHealth, up + 1 end
      end
      team.soldier = team.men[1]                  -- whose face it shows
      team.health, team.number = health / #team.men, up
      team.warning = up > 0 and team.health < 0.4
      team.selected = team.men[1].selected or team.men[#team.men].selected
    end
    return teams
  end,
  on_click = select_team,
  on_double_click = function(team) QM.Camera.look(team.men[1].x, team.men[1].y) end,
  on_reorder = function(team, from, to) table.insert(teams, to, table.remove(teams, from)) end,
})
```

`items` is a list, or a function that returns one. Every item is a table of yours, and these fields of it are drawn:

| Field | Meaning |
|---|---|
| `image` or `soldier` | A picture (an image or its name), or the soldier whose face it shows. |
| `name`, `text`, `rows` | The hover text. Without a picture, the name stands on the portrait. |
| `health` | The bar over it, from 0 to 1; the soldier's own unless set. |
| `number` | A number in its corner. |
| `selected`, `warning` | A bright border, and one that blinks red. |

| Key | Meaning |
|---|---|
| `on_click(item, place)`, `on_right_click(item, place)` | A click with the left or the right button. |
| `on_double_click(item, place)` | A second click within a third of a second. The first has already called `on_click`. |
| `on_reorder(item, from, to)` | With it, portraits can be dragged. Your list is yours to change. |
| `keys` | `true`: keys 1 to 9 click them in their order. The player can change them under Controls. While the faces are not hidden, a portrait's key comes before the game's. |
| `x`, `y`, `width`, `align`, `size`, `gap`, `where` | As a row's, from the left and with room for 460 unless set. Without `x` and `y` they stand where the faces are, or above them. |

### Things to click on the map: `QM.Hud.clickable`

```lua
QM.Hud.clickable("example_mod:crate", {
  at = function()
    local found = {}
    for _, o in ipairs(QM.Map.objects({ object = "crate", placed = true })) do found[#found + 1] = o.entry end
    return found
  end,
  text = "Field radio", radius = 30,
  on_click = function(crate) QM.Hud.open("example_mod:radio", crate) end,
})
```

| Key | Meaning |
|---|---|
| `at` | A soldier, a vehicle, a [map object's entry](#map-objects-qmmap), a spot `{ x, y }`, a list of these, or a function that returns any of them. Use a function for what a battle makes anew: a battle resumed from its save has new tables. |
| `radius` | How near the pointer has to be: 20 unless set, 45 for a vehicle. |
| `text` | A word over it while the pointer is there. A ring is drawn round it as well. |
| `on_click(thing)` | A left click on it, with what was clicked. |
| `enabled_if()`, `where` | It can be clicked while this holds. |

### Panels: `QM.Hud.panel`

A window over the battle, drawn with the same helpers as a [menu page](#drawing-helpers): text, buttons, links, rows, bars, pictures and tips.

```lua
QM.Hud.panel("example_mod:radio", {
  title = "Field radio", w = 380, h = 210, pause = true,
  draw = function(x, y, w, h, crate)
    local U = QM.UI
    local y2 = U.paragraph("Headquarters trades supplies for a look at the enemy.", x, y, w, 17)
    U.row("Supplies", QM.Resources.get(nil, "supplies"), x, y2 + 8, w)
    U.button("SPOT THE ENEMY (2)", x, y + h - 44, 200, 40, {
      state = QM.Resources.can(nil, { supplies = 2 }) and "main" or "off",
      run = function()
        QM.Resources.spend(nil, { supplies = 2 })
        QM.Abilities.reveal(20)
        QM.Hud.close("example_mod:radio")
      end,
    })
  end,
})
```

| Function | Does |
|---|---|
| `QM.Hud.open(id, data)` | Opens it, over the others. `data` is anything of yours. |
| `QM.Hud.close(id)`, `QM.Hud.is_open(id)` | Closes it; whether it is open. |

| Key | Meaning |
|---|---|
| `draw(x, y, w, h, data)` | Draws what is in it, each frame, in the room it is given. |
| `w`, `h` | Its size (420 by 260). |
| `x`, `y` | Its top left corner; in the middle of the screen unless set. |
| `at` | In place of `x` and `y`: a soldier, a vehicle, an object or a spot `{ x, y }` it stays above. |
| `title`, `close` | Its title, and `close = false` for no CLOSE button. With the button, Escape closes it too. |
| `pause` | `true`: the battle stands still while it is open, and clicks beside it do nothing. |
| `frame` | `false`: no box, title or button. Only its own buttons take clicks, so it suits a gauge that is always there. With `pause` it covers what is under it, as one with a frame does. |
| `wheel(dy)`, `key(key)` | The mouse wheel over it, and a key while it is on top; `key` returns true to keep it from the game. |
| `on_close(data)` | It was closed. A panel open at the battle's end closes without it. |

### Clicks and drags on the ground: `QM.Hud.ground`

Your mod sees each click and drag on the battlefield first, with either button, and keeps those it returns `true` for:

```lua
QM.Hud.ground("example_mod", {
  dragging = function(g)
    if g.button ~= 2 then return end
    love.graphics.setColor(0.9, 0.8, 0.4)
    love.graphics.line(g.x0, g.y0, g.x, g.y)
    return true                                   -- no selection box
  end,
  on_drag = function(g)
    if g.button ~= 2 then return end
    local men = {}
    for _, s in ipairs(player.deployedTroops) do if s.selected and alive(s) then men[#men + 1] = s end end
    for i, s in ipairs(men) do
      local part = #men > 1 and (i - 1) / (#men - 1) or 0.5
      s.targetx, s.targety = g.x0 + (g.x - g.x0) * part, g.y0 + (g.y - g.y0) * part
    end
    return true                                   -- not the game's any more
  end,
})
```

| Function | When |
|---|---|
| `on_click(g)` | The button was let go where it was pressed, or less than 25 pixels away, which is a click for the game too. |
| `on_drag(g)` | It was let go further away. |
| `dragging(g)` | Each frame of a drag. Draw in map positions here; return true for no selection box. |

`g` has `button` (1 left, 2 right), `x0`, `y0` (where it began), `x`, `y` (where it is or ended), and the `soldier` or `vehicle` it began on. Clicks on a button, a panel or something of `clickable` don't come here, nor those the game waits for, such as a grenade's.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/urb_engine.lua` (`buttonEngine`, `iconClick`, `displayMiniMap`), `includes/mnb2.lua` (`floatyText`), `main.lua` (`love.mousepressed`, `love.mousereleased`, `love.keypressed`).

Template: [`battle-screen`](#starting-from-a-template).

---

# Obstacles

Things soldiers walk round, on a list the game's own steering reads. Mods add to it with `QM.Obstacles` from Lua or with a map type's marked areas.

**What they reach:** the infantry's steering in every mode. The game steers a soldier round fires and wire on the way to his order. It looks 260 pixels along his way, finds the nearest fire or wire across it, and walks him along the side of it, 12 pixels clear. Whether he avoids wire is a roll on his skill, and engineers, sappers and soldiers with a wire cutter or tool box walk into it.

The steering finds an obstacle in the same way, and always walks him round it, as it does with a fire.

**What they don't reach:** vehicles, which the game drives round buildings and each other, and a path across the map. The game's steering only goes round what lies in a soldier's way, one thing at a time. A mod that needs real routes uses the list for its own (`QM.Obstacles.crossing`).

**Modes.** Every [game mode](#game-modes). In the Campaign and Mazocore the game leaves the player's own soldiers to walk where they were sent; `player_soldiers` below changes that.

The list starts empty, and only mods and map types add to it. It belongs to the battle: it is saved with it, emptied when a new map is made, and moves with Mazocore's map as the squad advances. Needs `obstacles` in `qm_features`.

## Obstacles: `QM.Obstacles`

```lua
QM.Events.on("battle_start", function()
  -- A resumed battle still has the saved ones.
  QM.Obstacles.clear("example_mod")

  -- A crate the soldiers walk round, 8 pixels further off.
  QM.Obstacles.add({ x = 900, y = 360, w = 60, h = 40, margin = 8, tag = "crate" }, "example_mod")

  -- A round one, and one given by its corners.
  QM.Obstacles.add({ x = 1400, y = 200, r = 50 }, "example_mod")
  QM.Obstacles.add({ box = { 2000, 100, 2080, 300 } }, "example_mod")
end, "example_mod")
```

Add them in a battle, as here. When your Lua loads there is no list yet, and `add` returns `nil`. `QM.Events` needs `events` in `qm_features`.

| Function | Does |
|---|---|
| `QM.Obstacles.add(spec, owner)` | Puts one on the list and returns it. The keys of `spec` are below. `owner` names who added it, for `clear`. |
| `QM.Obstacles.remove(entry)` | Takes one off (the entry, or its `id`). |
| `QM.Obstacles.move(entry, x, y)` | Gives it a new center. Takes the entry itself, not its `id`. |
| `QM.Obstacles.changed()` | Call it after changing an entry's fields yourself. |
| `QM.Obstacles.clear(owner)` | Takes off those `owner` added, or all of them with no owner. |
| `QM.Obstacles.list(tag)` | The entries with that tag, or the whole list. |
| `QM.Obstacles.at(x, y)` | The entries holding a point, margins included. |
| `QM.Obstacles.crossing(x1, y1, x2, y2, soldier)` | The nearest entry across a line, and how far its center is from the start. Nothing when the way is clear. One holding the start does not count. With `soldier`, only those he goes round. |
| `QM.Obstacles.ignore(soldier, who)` | He goes round none of them (`true`), or none that `who` added (an owner's name). `false` ends it. Not saved. |
| `QM.Obstacles.configure(t)` | Changes the settings below. |
| `QM.Obstacles.config()` | The settings now. |

| Key of `spec` | Meaning |
|---|---|
| `x`, `y` | The center. |
| `r` | The radius of a circle. |
| `w`, `h` | The full width and height of a box. |
| `box` | `{ x0, y0, x1, y1 }`, in place of `x`, `y`, `w` and `h`. |
| `margin` | Keeps soldiers that many pixels further off (0). |
| `side` | `"allied"` or `"axis"`: only that side's soldiers go round it, such as a minefield they know of. |
| `tag` | Any name of yours. |

Other plain fields are kept on the entry. A box is never turned: for a turned object, give the box round it.

| Key of `configure` | Meaning |
|---|---|
| `lookahead` | How far along his way a soldier looks: pixels, or a share of the way he has left (below). `false` for the game's 260 pixels. |
| `chain` | How many touching obstacles he may walk along to find a way round (8). |
| `player_soldiers` | `true`: the player's soldiers in the Campaign and Mazocore are steered too, round fires and wire as well, as the game steers everyone in Classic. |

`lookahead = { share = 0.5, min = 260, max = 1200 }` looks along that share of the way he has left, no less than `min` (260) and no more than `max` (no limit). A soldier on a long walk then turns off early. `share` is above 0 and at most 1.

The settings are one set for all mods and are not saved with the battle: call `configure` when your Lua loads.

A soldier standing inside an obstacle is not held by it, so one put down over soldiers never traps them. An order to a spot inside one stops him at its edge, as with a fire.

With no way round, a soldier stands still and keeps his order until there is one. Leave a gap: the map's top and bottom 10 pixels don't count as room to pass. In Trench mode, a soldier near a trench who has less than 150 pixels to go left or right gives up the walk when an obstacle is in his way.

The list is kept in cells of 128 pixels, and a soldier's check looks only at the cells his way crosses. A long map with thousands of obstacles therefore costs no more than a short one. A longer `lookahead` makes each check longer.

Map types put their marked areas on the same list with `obstacle = true`. Their owner is `"map"` (for `clear` and `ignore`), and their `tag` is the area's `kind`: see [marked areas](#groups-objects-trees-and-rocks-by-rules).

---

# Zones and spawns

Ground a side holds and the other can take, places enemy groups come out of while a battle goes on, garrisons and objectives on the map. They go on a [map type](#map-types)'s areas and pieces, in `[[spawn_zones]]` in `qm.toml` for any map, or in `QM.Zones` and `QM.Spawns` from Lua.

**What they reach:**
- Zones: who holds a stretch of ground, how it changes hands, how it shows on the map, and an event when it does.
- Spawn zones: enemy soldiers and vehicles that come out of an area, how often, how many, and where they may come in (away from the squad, out of its sight, off the screen).
- Garrisons and objectives where the map has them.

**What they don't reach:** winning the battle. A zone that changes hands stops or starts the spawns tied to it and does nothing else by itself.

**Modes.** `QM.Zones`, `QM.Spawns` and `[[spawn_zones]]` work in every [game mode](#game-modes). Zones and spawns on a map type work wherever it is the map, which is never in Mazocore.

- **Mazocore:** an area keeps to its own ground as the squad advances past it. A spawn zone whose ground is all behind the squad sends nothing more. One without an `area` covers the ground that is the map now.
- **Trench mode:** the player has no soldiers of his own there. `clear` and `unseen` keep nothing away, and `orders = "attack"` leaves the enemy to the game's AI.

## Areas on a map type

`[[map_types.<key>.areas]]` draws an area on the map: a box by its sides, or a circle.

```toml
[map_types.example_valley]
length = 9000

# A village the enemy holds: taken by standing in it alone for 20 seconds.
[[map_types.example_valley.areas]]
name = "village"
from = 5000
to = 5800
top = 150
bottom = 520
zone = { name = "Oak Farm", owner = "axis", take = 20 }
garrison = { units = [{ unit = "base", count = [4, 6] }, { unit = "ss", count = 1, class = "gunner" }] }
spawns = { units = [{ unit = "base", count = 3 }], every = 40, max_alive = 6 }
objective = { kind = "hold", seconds = 60, title = "Hold Oak Farm" }

# A bog soldiers walk round.
[[map_types.example_valley.areas]]
kind = "bog"
x = 3000
y = 420
radius = 90
obstacle = true
margin = 10
```

| Key | What it does |
|---|---|
| `from`, `to`, `top`, `bottom` | A box's sides, in game pixels: `from` and `to` along the map from the squad's start, `top` and `bottom` down from the top edge. A side left out is the map's own edge. |
| `x`, `y`, `radius` | A circle instead: its middle and its radius. |
| `name` | Its name, and the id of its zone, spawns and objective in Lua. No two areas of a map type can share one. Without it the id is made up (`map:1`). |
| `kind` | What it is, for [`QM.Maps.areas(kind)`](#map-types-qmmaps): `"impassable"`, `"water"` or a name of your own (`"area"` unless set). |
| `effects` | [Buffs](#buffs-buffs) held by the soldiers inside. |
| `obstacle`, `margin` | `true`: the game's steering walks soldiers round it, `margin` pixels clear (0), as with a group's [marked areas](#groups-objects-trees-and-rocks-by-rules). Needs `obstacles` in `qm_features`. |
| `chance` | The chance in 100 that it is on a map at all, rolled for each seed (100). |
| `where` | [Where](#where-in-the-campaign-where) it holds. |
| `zone`, `spawns`, `garrison`, `objective` | What it starts with the battle, each described below. |

A [group's member](#groups-objects-trees-and-rocks-by-rules) and a fixed placement take the same four keys: a bunker with its garrison, or a tent soldiers come out of until it is destroyed. On a piece they work within `radius` of it (150). Each piece has its own `zone`, `spawns` and `garrison`, but an `objective` on a member is at only one of its pieces.

```toml
[map_types.example_valley.groups.camps]
members = [{ object = "tent", garrison = { units = [{ unit = "base", count = 2 }], radius = 80 }, spawns = { units = [{ unit = "base" }], every = 30 } }]
count = 3
spacing = 900
area = { from = 4000 }
```

QM Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) draws, moves and sizes areas on the map itself.

Areas need `map_groups` in `qm_features`. Template: [`zones`](#starting-from-a-template).

### Zones: `zone`

| Key | What it does |
|---|---|
| `name` | What it is called on the map and on screen: the area's name unless set. Give a zone on a piece a name, or it shows its made-up id (`map:1`). |
| `owner` | Who holds it at the start: `"axis"` or `"allied"` (nobody unless set). |
| `take` | Seconds a side has to be alone in it to take it (15). |
| `need` | How many of its soldiers that takes (1). |
| `radius` | On a piece: how far its ground reaches (150). |
| `show` | `true` (the default): it is drawn on the map, and a line comes on screen when the player's side takes or loses it. |
| `taken_text`, `lost_text` | That line, when the player's side takes it and when it loses it. Unset, the zone's name with "taken" or "lost". |
| `retake` | Soldiers go to win it back: `true`, how many go (4), or `{ count = 4, delay = 20, within = 2500 }`. Needs `ai_orders` in `qm_features`. |

Every soldier of a side counts, led by the player or not, also while he is down. Vehicles don't count.

With soldiers of both sides in it, nobody gains on it. What a side had taken of it goes back while that side has nobody there, or fewer soldiers than `need`. A zone on a piece is gone when the piece is.

**Drawing.** The zone's edge and name are drawn in its owner's color: blue for the player's side, red for the enemy, gray for nobody. A bar under the name shows how far it is taken.

**`retake`.** The side that had the zone at the start tries to win it back whenever it doesn't hold it. When nobody had it, that side is the enemy. It sends AI-led soldiers already on the map; those ordered to hold, as a garrison is, stay where they are.

- `count`: how many are on their way at once (4).
- `delay`: seconds after the zone is lost before they go, and between tries (20).
- `within`: only soldiers within this many pixels of its middle go (2500).

Zones need `zones` in `qm_features`.

### Enemy groups: `spawns`

| Key | What it does |
|---|---|
| `units`, `vehicles` | What comes each time, as in [`[[waves]]`](#the-enemys-waves-waves): `{ unit, count, class, weapon }` and `{ tag, count }`. |
| `every`, `first` | Seconds between groups (45), and before the first (the same). |
| `max_alive` | The most of its soldiers and vehicles alive at once (8). A group is cut to what fits. |
| `total` | The most soldiers and vehicles it sends in a battle (no limit). |
| `chance` | The chance in 100 that a group comes when it is due (100). If it doesn't, the next is due after another `every`. |
| `clear` | Groups come in only where no soldier of the squad is within this many pixels (600). |
| `unseen` | `true`: only where no soldier of the squad within 1500 pixels can see the spot. |
| `off_screen` | `true`: only outside what the player has on screen. |
| `orders` | `hold`, `attack`, `patrol`, or a table with the patrol in full ([below](#patrols-orders)). Left out, the game's own AI has them. |
| `side` | `axis` (the enemy, the default) or `allied`, soldiers of the player's side led by the AI. Needs `ai_orders` in `qm_features`. |
| `zone` | The id of a zone: groups come only while their side holds it. Beside a `zone` of its own, that one unless set. |
| `radius` | On a piece: how far from it they come in (150). |

A group that is due where no spot fits the rules tries again a few seconds later. A piece's groups stop when it is destroyed.

**`orders`.**

- `hold`: they stay where they came in and fight from there.
- `attack`: they go to the nearest enemy.
- `patrol`: they walk together between four spots of their own area.

**`side`.** With `allied`, `units` are that side's units, with any class. A vehicle's side goes by its `tag`, whatever `side` says.

**`zone`.** For a zone on a map type the id is the area's `name` (`"village"`), not the zone's own `name`. For one made in Lua it is the id given to `QM.Zones.define`.

Spawns need `spawn_zones` in `qm_features`.

### Patrols: `orders`

```toml
[[spawn_zones]]
id = "road_patrol"
area = { from = 6000, to = 7000 }
units = [{ unit = "base", count = 4 }]
total = 4
orders = { patrol = [[6200, 150], [6800, 150], [6800, 560], [6200, 560]], pause = 5, hear = 700, retreat = 25 }
```

| Key | Meaning |
|---|---|
| `patrol` | The spots, two or more, each `[x, y]` in pixels along and down the map. Or a number: how many spots of their own area, 2 to 12 (4). |
| `loop` | `round` (from the last spot on to the first, the default) or `back` (there and back). |
| `pause` | Seconds they stop at each (3). |
| `contact` | What they do on meeting an enemy: `engage` (the default), `hold`, `fall_back` or `ignore`. |
| `calm` | Seconds without an enemy before they go on (6). |
| `fire` | When they fire: `free` (the default), `return` or `hold` ([Holding fire](#holding-fire)). Needs `hold_fire`. |
| `hear` | They go and look at the enemy's shots, and at any explosion, within this many pixels. Unset, they don't. |
| `retreat` | A soldier with less health than this, in 100, goes back to where he came in and stays there. |
| `morale` | The same for a soldier whose morale falls below this. |
| `sight` | The soldiers see only what is ahead of them: `true`, an angle in degrees, or `{ angle, near, alert, hear }` ([Sight and tracks](#sight-and-tracks)). Unset, all round, as in the game. |
| `track` | They follow the enemy's prints they come across: `true` (within 60 pixels) or how near. Prints come from [`QM.AI.tracks`](#sight-and-tracks). |

**`contact`.**

- `engage`: the game's own AI has them until the fight is over.
- `hold`: they stand and fight.
- `fall_back`: they go back 260 pixels first.
- `ignore`: they go on with the patrol.

**`hear`.** They hear the shots of soldiers. A vehicle's machine guns make no noise for them. A weapon with a [`noise`](#weapon-behaviour-weapon_kinds) is heard only within that distance, a suppressed one without it within 150.

The soldiers of a group go together: the first leads and the rest follow in a loose shape. When the leader falls, one of them takes over. Each vehicle goes round by itself.

A garrison takes `orders` too. From Lua: [Plans and patrols](#plans-and-patrols). Needs `ai_orders` in `qm_features`.

### Soldiers there at the start: `garrison`

`{ units, vehicles, radius, hold, orders, side }`: soldiers and vehicles put in the area, or within `radius` of the piece (150), as the battle starts.

They stay where they are and fight from there. `hold = false` leaves them to the game's AI, and `orders` gives them something else to do. A battle fought again tops them up to their counts.

### An objective there: `objective`

It takes the keys of a battle condition's [`objective`](#objectives-what-the-squad-has-to-do) without `target`. The target is the piece, or the area, where anywhere inside counts. `destroy` works on a piece only.

`id` names it for Lua and `title` in its lines on screen; both are the area's `name` unless set. Needs `objectives` in `qm_features`.

## Spawn zones: `[[spawn_zones]]`

In `qm.toml`, for whatever map the battle is on:

```toml
# Stragglers from the far end, where nobody is looking.
[[spawn_zones]]
id = "stragglers"
area = { from = 9000 }
units = [{ unit = "volks", count = [1, 3] }]
every = 60
unseen = true
where = { modes = ["campaign"] }
```

The keys are those of `spawns` (above, without `radius`), and:

| Key | What it does |
|---|---|
| `area` | A box's sides or a circle, as for an area. The whole map unless set. |
| [`where`](#where-in-the-campaign-where) | The modes and Campaign battles it holds in. |
| `id` | Lua knows it as `<mod id>:<id>`. Unset, its place in the list is used: `<mod id>:1`. |

Needs `spawn_zones` in `qm_features`.

## Zones and spawns: `QM.Zones` and `QM.Spawns`

```lua
QM.Zones.define("example_mod:crossroads", {
  area = { x = 6000, y = 360, radius = 200 }, name = "The crossroads", owner = "axis", take = 10,
})

QM.Events.on("zone_taken", function(id, side, was)
  if id == "example_mod:crossroads" and side == "allied" then
    QM.Spawns.add("example_mod:counterattack", {
      area = { from = 8000, to = 9000 }, units = { { unit = "ss", count = 4 } },
      first = 20, total = 12, orders = "attack",
    })
  end
end, "example_mod")

-- Added in a battle, it would also be in every battle after.
QM.Events.on("battle_end", function()
  QM.Spawns.remove("example_mod:counterattack")
end, "example_mod")
```

| Function | What it does |
|---|---|
| `QM.Zones.define(id, t)` | Adds a zone, with the keys of `zone`, `area` and `where`. |
| `QM.Zones.get(id)`, `QM.Zones.list()`, `QM.Zones.at(x, y)` | One of the battle's zones, all of them, or those at a spot. |
| `QM.Zones.owner(id)` | `"axis"`, `"allied"` or `nil`. |
| `QM.Zones.set(id, side)` | Gives it to a side (`nil` for nobody), with its line on screen and its event. |
| `QM.Zones.remove(id)` | Removes it, for later battles too. |
| `QM.Spawns.add(id, t)` | Adds a spawn zone, with the keys of `[[spawn_zones]]`. |
| `QM.Spawns.run(id)` | Sends one group now, whatever its rules. It counts toward `total`. Returns the soldiers and the vehicles. |
| `QM.Spawns.list()` | The battle's spawn zones: `{ id, made, alive, next, zone }` each. `next` is the seconds until the next group is due. |
| `QM.Spawns.remove(id)` | Stops one, for later battles too. |

A zone or spawn zone added before a battle is in every battle after. One added in a battle works from then on, and also in every battle after. Both last until they are removed or the game closes. A map type's own zones and spawns can be removed only for the battle: the next one on that map type has them again.

Each zone comes as `{ id, name, owner, by, held, take, x, y, r, box }`. `by` is the side taking it, and `held` the seconds it has.

Soldiers and vehicles from a spawn zone carry its id as `qmSpawnZone`. The [events](#game-events-qmevents) are `zone_taken`, `zone_retake` and `zone_spawned`. The battle's save keeps who holds what and what has come.

`QM.Zones` needs `zones` in `qm_features`, `QM.Spawns` needs `spawn_zones`, and the events need `events`.

---

# Particles and decals

`QM.Particles` and `QM.Decals` give a mod its own particle and decal types, run by QuarterMaster beside the game's. With `QM.Draw` a mod can draw the game's own layers faster, in another order or twice, without replacing the game's code. All three are for Lua.

**What they reach:** the three layers the game draws particles and decals in: decals on the ground, particles under the soldiers, top particles over them. `QM.Draw` also hands over the soldiers, the animals, the vehicles and the planes.

A type you register lives on QuarterMaster's own list for its layer. QuarterMaster moves it, and draws it right after the game's own of that layer. A type you don't register stays on the game's lists, run by the game's code as before.

**What they don't reach:**
- The look and movement of the game's own particle types. They are in the game's `addParticle` and particle update; change them with [patches](#changing-game-code-qmtoml).
- What sits on other lists: fires, explosions, buildings.

**Modes.** Every [game mode](#game-modes).

QuarterMaster's lists belong to the battle. They are saved with it, emptied when a new map is made, and moved with Mazocore's map as the squad advances. The game's broom, which sweeps only in Classic, sweeps them too.

Needs in `qm_features`: `particles` for particles, `decals` for decals, and `draw_layers` for soldiers, animals, vehicles, planes and `QM.Draw.at`.

## Particles: `QM.Particles`

```lua
-- Sparks thrown off a hit, fading as they slow.
QM.Particles.register("example_mod_spark", {
  setup = function(p, x, y, rotation)
    p.sprite = "muzzleSpark"       -- any global image
    p.velocity = 220
    p.drag = 6
    p.fade = 8
    p.lifeSpan = 0.6
  end,
})

QM.Particles.spawn("example_mod_spark", soldier.x, soldier.y, math.rad(90))
```

| Function | Does |
|---|---|
| `QM.Particles.register(typez, def)` | Adds a type. `def.setup(p, x, y, rotation)` fills a new particle and is the one function it needs. |
| `QM.Particles.spawn(typez, x, y, rotation, top)` | Makes one and returns it. `top` puts it on the top layer (unset: the type's `top`). A type that isn't registered goes through the game's `addParticle` onto the game's list. |
| `QM.Particles.list(top)` | QuarterMaster's list (the top one with `top`). |
| `QM.Particles.isRegistered(typez)` | Whether the type is registered. |
| `QM.Particles.live(typez)`, `isLive(p)` | `live` marks a type, the game's too, as never baked. `isLive` asks it of one particle. |

What `def` can have besides `setup`:

| Key | Does |
|---|---|
| `update(p, dt)` | Runs each frame. |
| `draw(p, image)` | Draws the particle in place of QuarterMaster. |
| `on_death(p)` | Runs once when it ends. |
| `top` | `true`: the top layer. |
| `live` | `true`: a mod that bakes settled particles leaves it alone. A type with its own `update`, `draw` or `on_death` counts as live without it. |
| `broom` | `false`: the broom leaves it. |

Before `setup` runs, every field has a neutral value: no speed, full alpha, scale 1, a second to live, and the type's name as `sprite`.

A registered particle moves by its fields, much as the game's top particles do. It ends when `lifeSpan` or `alpha` runs out.

| Field | Unit |
|---|---|
| `velocity` | Pixels a second, along `rotationz`. |
| `rotationz` | The way it moves, in radians: 0 is down the screen, `math.rad(90)` to the left. Starts at the `rotation` given. |
| `targetRotation` | Set it to turn `rotationz` that way, by 0.1 radians a frame. Until then the particle keeps its direction. |
| `innerRotation` | How its image is turned, in radians. Starts at the `rotation` given. |
| `drag` | Taken from `velocity` 60 times a second. When it has stopped the particle, `spin` stops too. |
| `fade` | Taken from `alpha` 60 times a second: `fade = 8` uses up a full `alpha` of 255 in about half a second. |
| `spin` | Radians the image turns, 60 times a second. |
| `drift` | Pixels it slides to the right each frame, whatever the frame rate. |
| `expand`, `shrink` | Added to or taken from `scale` over a second. |
| `lifeSpan` | Seconds. |
| `xoffset`, `yoffset` | The point of the image that sits at `x`, `y` and that it turns about. |

`xoffset` and `yoffset` are the middle of the image, by the `sprite` that `setup` gives, unless `setup` sets them. When `update` changes `sprite` to an image of another size, set them there.

When code calls the game's `addParticle(p, typez, x, y, rotation)` with a registered type, your `setup` runs too. The particle is then on whatever list that code puts it on.

A registered particle is drawn above every game particle of its layer.

When a type's own `setup`, `update`, `draw` or `on_death` fails, the type is dropped with a line in the log. Its particles go, and spawning more does nothing. Other types go on. A decal type whose `draw` fails is dropped the same way.

## Decals: `QM.Decals`

```lua
QM.Decals.register("example_mod_scorch", { image = "burnedSpot" })
QM.Decals.add("example_mod_scorch", x, y, math.rad(30), 12)
```

| Function | Does |
|---|---|
| `QM.Decals.register(name, def)` | Adds a decal type. A global image's name can be put down without registering it. |
| `QM.Decals.add(name, x, y, rotation, size, fields)` | Puts one down and returns it. `size` 10 is the image's own size (10 unless given). Numbers, texts and booleans in `fields` are kept on it. |
| `QM.Decals.remove(d)`, `list()` | `remove` takes one off. `list` returns QuarterMaster's list. |
| `QM.Decals.live(name)`, `isLive(d)` | `live` marks a name, the game's too, as never baked. `isLive` asks it of one decal. |
| `QM.Decals.image(d)` | The image a decal on QuarterMaster's list is drawn with, or `nil` for a type with its own `draw`. |
| `QM.Decals.changed()` | Call it when a decal looks different, because you changed its fields or what your draw code shows. A mod that baked it then draws it again. |

What `def` can have, all optional:

| Key | Does |
|---|---|
| `image` | An image, or a global image's name. Unset, the global image named `name`. |
| `draw(d)` | Draws the decal in place of QuarterMaster. |
| `live` | `true`: never baked. |
| `broom` | `false`: the broom leaves it. |

The game's limit on decals neither counts nor clears those from `QM.Decals.add`. Take old ones off if you add many.

## Drawing the game's layers: `QM.Draw`

The game draws each layer in a loop over its list, every item every frame. QuarterMaster wraps each loop as it stands, with other mods' patches inside it, and hands it to `QM.Draw`.

A mod can take a layer over and run that loop over any list it likes: only what is on screen, for example, or the settled part once onto a canvas of its own. What another mod changed inside the loop is drawn either way.

```lua
-- Draw only the decals near the screen.
QM.Draw.take("decals", function(list, draw, layer, pass)
  local near = {}
  local left = player.screenx - 200
  for i = 1, #list do
    local d = list[i]
    if d.x > left and d.x < left + 1680 then near[#near + 1] = d end
  end
  pass(near)
end, "example_mod")
```

The player's soldiers drawn over the enemy's, and a mark that no roof hides:

```lua
-- The player's side last, so it is on top.
QM.Draw.take("soldiers", function(list, draw, layer, pass)
  local ordered = {}
  for _, soldier in ipairs(list) do
    if soldier.faction ~= "allied" then ordered[#ordered + 1] = soldier end
  end
  for _, soldier in ipairs(list) do
    if soldier.faction == "allied" then ordered[#ordered + 1] = soldier end
  end
  pass(ordered)
end, "example_mod")

-- A small arrow over each selected soldier, above the roofs and trees.
QM.Draw.at("sky", function()
  for _, soldier in ipairs(player.deployedTroops) do
    if soldier.selected and soldier.dead == 0 then
      local x, y = soldier.x, soldier.y - 30
      love.graphics.polygon("fill", x - 6, y - 8, x + 6, y - 8, x, y)
    end
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Draw.take(layer, fn, owner, opts)` | From now on `fn(list, draw, layer, pass)` draws the layer. If `fn` fails it is dropped and the layer is drawn as before. |
| `QM.Draw.run(layer, list)` | Runs the game's loop of `"soldiers"`, `"animals"`, `"vehicles"` or `"planes"` over `list` once more, later in the same frame. |
| `QM.Draw.at(place, fn, owner)` | `fn()` draws at that place, `"sky"` or `"lights"`, in each frame of a battle. An owner has one function per place. One that fails is dropped, with a line in the log. |
| `QM.Draw.off(owner)` | Removes an owner's functions from both places. |
| `QM.Draw.release(layer, owner)` | Gives the layer back. Without `owner` it takes the layer from every mod. |
| `QM.Draw.taken(layer, owner)` | Who has the layer: the first in turn, or `owner` if it has it. |
| `QM.Draw.hooked(layer)` | Whether the game's loop has come through QuarterMaster since the game was started. |
| `QM.Draw.reach(layer, px)` | Says that something in the layer is drawn up to `px` pixels past its image, as by a patch that draws more round a decal. A mod that culls or bakes leaves that much room: `QM.Draw.pad[layer]`. |
| `QM.Draw.version.decals` | A number that goes up with `QM.Decals.changed()` and when QuarterMaster's decals are removed, swept, moved or loaded. Adding one does not raise it, so watch the length of `QM.Decals.list()` too. |

**`QM.Draw.take`.** The layers are:

- the game's: `"decals"`, `"particles"` and `"top_particles"`
- QuarterMaster's: `"mod_decals"`, `"mod_particles"` and `"mod_top_particles"`. `fn` runs for them with an empty list too.
- the game's, with `draw_layers` in `qm_features`: `"soldiers"`, `"animals"`, `"vehicles"` and `"planes"`

`draw(some_list)` runs the layer's loop over `some_list`: the game's, or QuarterMaster's for its own layers. `pass(some_list)` hands it to the next mod that took the layer, or to the loop when there is none. Anything `fn` hands to neither is not drawn unless `fn` draws it itself.

**`QM.Draw.run`.** Call it from a place (`QM.Draw.at`), or from the function that took this or another layer. The planes come after both places, so only a function that took them can draw them again. It leaves the color white. It returns `false` outside the battle's drawing, and when the game has not reached that layer yet in this frame.

**`QM.Draw.at`.** `fn` draws in map positions (`soldier.x`, `soldier.y`), and the color starts white.

- `"sky"`: over the roofs, the trees and the names of [zones](#zones-and-spawns), under the top particles, the rain and the night.
- `"lights"`: over all of those, under the game's texts.

**`QM.Draw.hooked`.** It is `false` before the first battle is drawn, and when no mod lists the layer's feature. It also stays `false` when another mod rewrote the loop's first line, because QuarterMaster cannot wrap the loop then. The log says so, the loop runs as that mod made it, and QuarterMaster's own layer is not drawn there.

**Several mods on one layer.** The last mod to take a layer goes first, and the next one gets what it hands to `pass`. Use `pass` for the items you leave for others to draw. Use `draw` for those you want drawn exactly here, such as onto a canvas of your own.

A mod that needs the whole list each frame, as one that bakes does, takes the layer with `{ whole = true }` as `opts`. It then goes before the ones that thin the list out.

While `draw` runs the loop over your list, that list stands in for the game's own (`player.deco`, `player.particles`, `player.topParticles`, `player.deployedTroops`, `player.neutrals`, `player.deployedVehicles`, `player.planes`). The game's list is put back afterwards, also when the loop fails. Code inside the loop that reads the whole list sees only the part being drawn.

**The order.** The game draws decals, particles, soldiers, animals, vehicles, explosions and fire, roofs, trees, top particles, weather, night, texts and planes, in that order. Within a layer it goes from the first of the list to the last, so a later one covers an earlier one.

- A soldier your function hands to neither `draw` nor `pass` can still be drawn later in the frame with `QM.Draw.run`: over the roofs from `"sky"`, or over the night from `"lights"`.
- A vehicle left out shows none of its [overlays and turrets](#vehicle-turrets-overlays-and-guns). One drawn by `QM.Draw.run` has them all.
- [Aircraft that land](#aircraft-that-land-lands) are not in the planes' layer, and [civilians](#civilians) are not in the animals'.

**Baking.** A baked decal or particle no longer changes on screen. Leave out those marked live (`isLive`), and draw again after `QM.Decals.changed()`.

Template: [`draw-layers`](#starting-from-a-template).

---

# Civilians

People of neither side on the battle map: `[[civilians]]` in `qm.toml`, and `QM.Civilians` from Lua.

**What they reach:** groups of bystanders, their looks and behavior, hidden enemy fighters, and what killing one costs (`count`, `chance`, `looks`, `stray`, `hidden`, `penalty`).

**What they don't reach:** a side. Civilians don't fight. A revealed fighter is an enemy soldier, and [buffs](#buffs-and-perks) and [weapon pools](#loot-and-weapon-pools) reach him as one.

**Modes.** Every battle in every [game mode](#game-modes). An entry whose `where` gives `steps`, `sectors` or `not_in` comes only in the Campaign. In Mazocore civilians come once, as a run starts, on its first 12600 pixels.

## Civilians: `[[civilians]]`

The game has no civilians, only a few animals. Each entry is a group with its own count, battles and looks:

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
| `count` | How many: a number, or `[min, max]` drawn each battle. 8 unless set. |
| `chance` | The chance in 100 that the group comes in a battle it may: 100 unless set. |
| `where` | The modes and Campaign battles they are in, a [`where` block](#where-in-the-campaign-where). Unset, every battle. |
| `spawn` | `houses` (the default): in and around the map's buildings. `anywhere`: over the map ahead of your front line. |
| `looks` | What they look like. Each civilian takes one look, picked by `weight`. |
| `scale` | Size against the game's soldiers: 1 unless set (0.8 for children, say). |
| `speed` | Game pixels a second: 30 unless set (the game's horses go at 35). Scared, they run three times as fast. |
| `health` | 100 unless set. A stray bullet takes 26 to 60. |
| `stray` | The chance in 100 that a missed shot hits a civilian in its path: 30 unless set. |
| `penalty` | `{ xp }`: experience taken from the soldier who kills one. |
| `hidden` | `{ unit, class, chance, range }`: enemy fighters among them, described below. |

**`spawn`.** With `houses`, most start inside a building and the rest close around one. Houses, churches, city blocks, workshops and ruins count as buildings. On a map without any, they start as with `anywhere`.

**`looks`.** Each look has:

- `id`: its name, unique in the entry.
- `folder`: a folder of `.png` frames.
- `frames`: single frames from anywhere in the mod (`frames = { idle = "art/man.png" }`). They win over the folder's.
- `weight`: how often it is picked against the others (1 unless set).

**Frames.** Frames are named like the game's soldier frames, and are seen from above, facing the bottom of the image. Each is shown at the size of the game's frame of that name, so soldier art fits, 2x too ([Unit art](#unit-art-unitsunit)).

| Frame | When | Without it |
|---|---|---|
| `idle` | Standing and walking | needed |
| `scared` | Fleeing; shown at `idle`'s size | runs in `idle` |
| `pinned` | Down for 3 to 5 seconds when gunfire or a blast comes within 100 pixels | does not drop |
| `dead` | Dead | lies down in `idle` |
| `deadBBQ` | Burnt to death | the soldiers' own |
| `buringMan1` to `buringMan4` | Burning (the game's own spelling) | the soldiers' own |

The living cast the same shadow as soldiers. `qm lint` warns of a missing `scared` or `dead` frame.

**What they do.** Distances are in pixels.

- **Wander and flee.** Each wanders near where it started. It runs away for 6 to 10 seconds from a shot at a soldier within 150 of it, a shot fired from within 75, or a blast within 300. Soldiers never aim at civilians.
- **Stray shots.** A missed shot from a soldier or a vehicle's machine gun flies on up to 150 past its target. The first civilian near its line is hit by the `stray` chance.
- **Explosions** do the damage they do to the game's animals, when there is a line of sight to the blast. Buildings give no extra shelter.
  - Within half the blast radius: killed.
  - Within fragment reach: up to the fragment damage.
  - Out to twice that reach: up to a third of it.
- **Artillery air bursts** do up to 35 within 300, in sight or not.
- **Fire** works as on soldiers. Each second a fire hurts those in reach and may set them alight, and a flamethrower lights those in its cone within 300. The burning run about until they die and leave the soldiers' burnt body. Bodies in a fire burn too. The living flee fires.
- **The dead** stay until the next map. A soldier who kills a civilian by shot, explosion or flame loses `penalty` experience, shown over his head. A mine, or another blast or fire with no soldier behind it, costs no one.

**Hidden fighters.** With `hidden`, each civilian of the entry is a fighter by `chance` in 100 (0 unless set). Within `range` (250 unless set) of an Allied soldier, he has one chance in four each second to become an enemy soldier. `unit` says which (`base` unless set; the units of [`[[waves]]`](#the-enemys-waves-waves)), and `class` can be `gunner` or `sniper`. Killing one before that costs no `penalty`.

**Battles and saves.** The groups come as a battle starts on a new map. A battle fought again on the same map has those left from the last try, the dead too. The save keeps them where they were. Without QuarterMaster it still loads, with no civilians.

**Factions.** A `faction.toml` of either side can have `[[civilians]]` with its own frames. They come while the faction is played, alongside any mod's.

**Events.** [`civilian_hit`, `civilian_killed` and `civilian_revealed`](#game-events-qmevents) report a hit, a death or a reveal, and who did it. [`QM.Civilians`](#civilians-qmcivilians) adds, hurts, scares and lists them. Needs `civilians` in `qm_features`.

Game files: `includes/ai.lua` (`createNeutral`, `neutralsUpdate`), `includes/urb_engine.lua` (`neutralDamageCheck`, `fireUpdate`).

Template: [`civilians`](#starting-from-a-template).

## Civilians: `QM.Civilians`

The [civilians](#civilians-civilians) on the map, and every mod's and faction's groups:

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
| `QM.Civilians.list()` | Those on the map, the dead too. |
| `QM.Civilians.spawn(x, y[, owner[, look]])` | Adds one at x, y from the first group of `owner` (a mod or faction id; any group if not given). It gets the look with that id, or one picked by weight. Returns it, or `nil`. |
| `QM.Civilians.hurt(c, amount[, by])` | Takes `amount` health from one, as a hit from `by` (a soldier or vehicle). |
| `QM.Civilians.scare(x, y[, radius])` | Sends those within `radius` (300 unless given) running from x, y. Those within 100 with a `pinned` frame drop first. |
| `QM.Civilians.burn(c[, by])` | Sets one alight, as a flame from `by` (a soldier). |
| `QM.Civilians.reveal(c)` | Makes a hidden fighter show himself now. Returns the enemy soldier, or `nil`. An ordinary civilian turns into an enemy soldier too, so check `c.hidden` first. |
| `QM.Civilians.add(owner, list)` | Adds groups written as `[[civilians]]` entries. |
| `QM.Civilians.groups` | Every group. |

Each civilian has `x`, `y`, `health`, `look` (its id), `dead`, `burn` (on fire), `bbq` (burnt), `hidden` (an unrevealed fighter) and `gone` (a revealed one).

**`QM.Civilians.add`.**

- Each look needs `frames`, with images or game image names. A `folder` is read only from `qm.toml` and `faction.toml`.
- Add groups as the mod loads. Added in a battle, they come from the next new map on.
- A second call with the same `owner` replaces that owner's groups from the first one on. The mod's id is the owner of its `[[civilians]]` in `qm.toml`, so give groups added from Lua another `owner`, such as `example_mod:lua`.

Needs `civilians` in `qm_features`, and `events` for the events.

---

<!-- group: Faction mods -->

# Faction mods (`faction.toml`)

A faction mod puts a different army on one side of the game. It is one data file, `faction.toml`, plus art and sound, and needs no code. Faction support is built into QuarterMaster, so players need nothing else.

The next pages cover [art and sound](#faction-art-and-sound) and [vehicles and weapons](#faction-vehicles-and-weapons). [Weapon behaviour](#weapon-behaviour) and [classes and skills](#classes-and-skills) are open to any mod, so they have their own pages.

## The idea

The game checks a unit's side (`allied` or `axis`) in hundreds of places, so a faction **takes over** a side instead of adding a third. Your soldiers are still "allied" to the game. Your file sets what changes, such as their frames, weapons, classes, names, voices, text and vehicle skins.

Every game rule still works, and anything you leave out stays vanilla. Turning the mod off gives the vanilla game back, and its saves still load ([what they keep](#players-profiles-and-saves)).

Game files: `includes/urb_engine.lua` (`createAlliedSoldier`), `includes/ai.lua` (`spawnAxisTroops`).

## Starting one

```bash
qm new example_army "Example Army" --template faction
```

This makes a `faction.toml` that takes over the Allied side under a new name. Every other part has its own template, which QM Engine's **Add example** adds ([Starting from a template](#starting-from-a-template)). To check your work:

```bash
qm faction check ExampleArmy
```

It lists errors (the faction won't load until they are fixed), warnings, and frames still showing vanilla art. `qm lint ExampleArmy` includes these checks. In the game, the log shows a line like `[QM][Faction] Example Army replaces the Allies: 64 frames, 3 weapons, 2 classes`.

## The smallest faction

```toml
schema = 1
id = "example_army"          # lowercase letters, digits, underscores; stored in saves
name = "Example Army"
replaces = "allied"          # or "axis"
side_name = "Example"        # optional: a short name for other mods to read; not shown in the game
```

That is a complete faction that changes nothing in the game. Each section you add changes one thing. Paths are relative to the mod folder.

The other pages write a side's keys at the top level, as here. A file for both sides uses blocks instead ([Both sides in one file](#both-sides-in-one-file)).

Template: [`faction-minimal`](#starting-from-a-template).

## Both sides in one file

Each side is a `[[faction]]` block with its own `id`, `name` and `replaces`. What the sides share goes at the top level, above the blocks:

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

[[faction.vehicles]]
reskin = "panzer4"
name = "Example Tank"
```

- **In a block:** who the side is (`id`, `name`, `replaces`, `side_name`, `description`) and its own keys: `units`, `spawn_swap`, `names`, `voices`, `vehicles`, `vehicle_variants`, `ranks` and `[intro]`, and on the Allied side `classes` and `[[skills]]`. Its tables take `faction.` in front (`[faction.units.base]`) and belong to the block above them. A side's own key at the top level is an error.
- **Shared, at the top level:** `[[weapons]]`, `[weapon_kinds]`, `[buffs]`, `[perks]`, `[abilities]`, `[conditions]`, `[resources]`, `[bodies]`, `[soldiers]`, `[pools]`, `[[explosions]]`, `[[ordnance]]` (with its reskins), `[launchers]`, `[sprites]`, `[sounds]`, `[sound_lines]`, `[text]`, `[strings]` and `[hooks]`. Any of these in a block is an error. A weapon reaches one side through that side's [`spawn_swap`](#swapping-a-weapon-everywhere-spawn_swap).
- **Once per file:** `[campaign]`, `[[waves]]`, `[[civilians]]` and [`[standard_issue]`](#standard-issue-standard_issue), at the top level or in one block. Wherever written, the Campaign's maps and the standard issue go to the Allied side and the waves to the German side.
- **Say the side** in shared entries that belong to one, with `side = "allied"` or `"axis"`:
  - On a soldier resource. Without it, both sides' soldiers keep the resource while both sides are played.
  - In a buff's `held_by`. Without it, the Allies hold the buff while both sides are played.
  - On a `[bodies]` or `[soldiers]` entry. Without it, the entry changes that unit on both sides.
- **Ids:** a save stores a side by its `id`, and a profile picks it by that `id`. The first block's `id` also names the shared entries (a new perk is `<that id>:<key>`), so don't reorder the blocks once the mod is out.
- **Ordnance:** `replaces` stands in on every side the file holds. `sides` narrows it.
- **Picking:** each side is picked separately, so this mod's Germans can run with another mod's Allies. The shared part then leaves some entries out (below).
- **Hooks:** the hooks file loads once, and `on_enable` is called once per side in play.
- **Messages** from `qm faction check` prefix the second block's keys with its side, such as `axis.ranks.sarge`.

When only one side of the file is picked, the shared part drops what belongs to the other:

- **Either side out:** that side's weapon pools, including weapons put there by `loot_side`, and its voices in `[sound_lines]`. The Allies' pools are `allied`, `allied_sniper`, `grunt`, `para`, `resistance` and `smg`; the Germans' are `axis` and `axis_crew`.
- **The Allies out:** `[[ordnance]]` entries lose their class `skill` but stay. Perks, abilities, conditions and Campaign maps aren't used.
- **The Germans out:** the waves aren't used.

The log names the pools, voices and skills dropped.

A one-sided file can be one `[[faction]]` block or the short form above. Blocks need `faction_blocks` in `qm_features`; the example also needs `ordnance`, `ordnance_speed` and `ordnance_replaces`.

**The older form** still loads. The top level is the side the file `replaces`, and an `[allied]` or `[axis]` table is the other side. That table takes a block's keys except `replaces` and the once-per-file ones, which stay at the top level. Without an `id` of its own, that side shares the file's `id`; an `id` in the table needs `faction_blocks`. This form needs `faction_sides` in `qm_features` and cannot be mixed with blocks.

Template: [`faction-both-sides`](#starting-from-a-template).

## Names: `[names]`

A list of surnames:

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
vehicles = ["Old Faithful", "Lucky Seven"]     # call signs, for three vehicles (below)
french = { last = ["Martin", "Bernard"] }      # names for the french unit
units = { grunt = { last = ["Hill", "Ward"] } }  # a unit's own: the soldiers a truck drops
```

- **Lists or files:** lists (`first`, `last`, `vehicles`) suit a few names, files (`first_file`, `last_file`, `vehicles_file`) many. Giving a list and its file together is an error.
- **First names** show only with `format = "full"`, which needs them.
- **`units`** takes the same keys for three units: `grunt`, `para`, and `french` (same as `french` above). `grunt` covers soldiers a truck drops and others the game sends to fight on their own. A crew bailing out is named after its vehicle.
- **Other units** use `[names]` itself, except the Sarge, who goes by [his title](#ranks-ranks).
- **`vehicles`** names only the M5 gun, the M10 and the German howitzer. The game names its other Allied vehicles from lists of their own. Give those their names with `call_signs` in [`[[vehicles]]`](#vehicles-vehicles).

A soldier is named when he is made, so those already in a save keep their names.

On the Axis side `[names]` shows nowhere: German soldiers have no names of their own, and Trench mode names its German commander from its own list. `qm faction check` warns of it there.

Game files: `includes/urb_engine.lua` (`batiseur`, `firstNamer`, `batiseurAirborne`, `frenchNamer`, `vehicleNamer`), `includes/trenchDeck.lua`.

Template: [`faction-names-text`](#starting-from-a-template).

## Text: `[text]`

Any game string, by its name in `includes/localisation.lua`:

```toml
[text]
mouseOverRifleSpec = "Rifleman, the backbone of the Example Army"
```

A name the game doesn't have changes nothing, and `qm faction check` doesn't report it.

Text written into the game's code (sector names, "DDAY +") needs [`[strings]`](#text-written-into-the-code-strings), which a faction also takes. A weapon's title on the squad screen is its [`name`](#weapons-weapons).

Game files: `includes/localisation.lua`.

## The opening: `[intro]`

The date and unit of the opening, your own lines under the game's opening logo, and the war's years. The date and unit are on the landing's opening card, or on black when the first battle is on [another map](#campaign-maps-campaign).

```toml
[intro]
date = "March 3, 1945"                    # on the landing's card
unit = "1st Platoon, Example Army"        # under the date
lines = ["Example Army loaded!"]          # under the opening logo
years = [1945]                            # on the fallen and the memorial, for the game's 1944 and 1945
```

| Key | Meaning |
|---|---|
| `date` | On the landing's opening card, under its title; the game's is "June 6, 1944". Allies only. |
| `unit` | Under the date; the game's is "Company C, 116th Regiment, 29th Division". Allies only. |
| `lines` | Under the game's logo as it starts, centered, fading with the logo. About four fit. Either side; the Allied faction's come first. |
| `years` | One year or two, in place of the game's 1944 and 1945 in a fallen soldier's years. Allies only. |

`years` changes text such as "A. Smith, 1922 - 1944", shown over the fallen soldier and in the memorial. His age is kept. With two years, such as `[1944, 1945]`, the second stands for the game's 1945: a soldier who falls from Campaign step 208 (in the Ardennes) on has it in both places. One who burns to death has the first year over him.

Needs `faction_intro` in `qm_features`.

Game files: `includes/landingSequence.lua` (`Landing.briefing`), `includes/menuIntro.lua` (`Intro.draw`), `includes/campaignMemorial.lua` (`Memorial.record`), `includes/memorialView.lua` (`View.epitaph`), `includes/urb_engine.lua` (`death`).

## Ranks: `[ranks]`

The Allied soldiers' rank names, and what a promotion gives. The names show on the squad page, on the memorial and for the best soldiers named when the war is won. The game shows no rank for a German, so on the Axis side `[ranks]` changes nothing, and `qm faction check` warns of it.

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
| `soldier` | Ranks 0 to 3; the game's are Private, Private First Class, Corporal and Sergeant. New soldiers start at 0, and each promotion is one up. |
| `officer` | Ranks 0 to 3; the game's are Second Lieutenant, First Lieutenant, Captain and Major. |
| `recruit`, `cadet` | No rank yet (the game's Recruit and Cadet). Defaults to the list's first name. The game gives every new soldier rank 0, so these hardly ever show. |
| `sarge` | The Sarge's title: his name, and the word in the game's lines about him. Allies only. |
| `promotion_skill` | Combat skill gained at promotion to ranks 1, 2 and 3, each 0 to 100; the game's are 5, 10 and 15. For the Campaign and Mazocore. Allies only. |

A list holds up to four names; a shorter one keeps the game's for the rest.

The lines `sarge` changes include "HEADS UP, SARGE IN THE AO!!", the Call Sarge button and the Mentor perk. A Sarge from an earlier save still counts as the Sarge.

`promotion_skill` leaves Classic alone, where a promotion gives a random 1 to 10. What becoming a class changes (the Sniper's 15 more, the Medic's 15 less) stays too.

The promote buttons' texts name the game's ranks and gains. Change them in `[text]` (`rankText_1` to `rankText_3`). The badges are `[sprites]` (`rank_0` to `rank_3` soldiers, `rank_4` to `rank_7` officers).

Needs `ranks` in `qm_features`, and `promotion_skill` for that key.

Game files: `includes/urb_engine.lua` (`soldierRankTell`, `promoSelectButton`, `giveXp`, `deploySarge`, `bestSoldier`), `includes/squadMenu.lua`, `includes/memorialView.lua`, `includes/localisation.lua`, `main.lua` (`love.load`).

Template: [`faction-names-text`](#starting-from-a-template).

## Game data in a faction

A `faction.toml` takes `qm.toml`'s [game-data tables](#game-data-qmtoml), with the same keys and feature names: [`[buffs]`](#buffs-buffs), [`[perks]`](#perks-perks), [`[abilities]`](#commander-abilities-abilities), [`[conditions]`](#battle-conditions-conditions), [`[campaign]`](#campaign-maps-campaign), [`[[waves]]`](#the-enemys-waves-waves), [`[[civilians]]`](#civilians-civilians), [`[[ordnance]]` and `[[explosions]]`](#ordnance-ordnance-and-explosions), [`[pools]`](#random-pools) and [vehicles' numbers](#numbers-glancing-blows-and-swaps). The differences:

- **Active only with the faction** picked for its side.
- **Names:** a new buff, perk, ability, condition, ordnance or resource is `<faction id>:<key>` in Lua, not `<mod id>:<key>`. The faction's own tables name them by key.
- **Icons and images** are files relative to the mod folder; no `icon_files` needed.
- **Side:** what a table reaches depends on the side the faction holds.
  - Perks, abilities, conditions, Campaign maps and class skills are the Allied player's, so an Axis faction's are never used.
  - `[[waves]]` are the enemy's. An Axis faction's come ahead of other mods' (its soldiers by Classic wave and Campaign sector, in its art). An Allied faction's are never used.
  - [`[[civilians]]`](#civilians-civilians) work on either side, in the faction's frames.
  - [`[resources]`](#resources-resources) are kept by the faction's own side unless an entry sets `side`. [`[bodies]`](#a-soldiers-size-bodies-and-qmbodies) and [`[soldiers]`](#a-soldiers-numbers-soldiers-and-qmsoldiers) change its own side's soldiers in the same way. In a file with both sides, these tables [reach both sides](#both-sides-in-one-file).
- **Ordnance:** `replaces` without `sides` covers the sides the faction holds (both, in a [two-sided file](#both-sides-in-one-file)). On its own side, a faction's stand-in for a game grenade or fire support beats another mod's `qm.toml` whatever the load order. On a side it doesn't hold (say, the Germans' contact grenade from an Allied faction), it applies only while no other mod's faction holds that side.
- **Buffs** also come from the faction's weapons, kinds, classes and skills ([below](#buffs-from-classes-and-skills)). They can use [QuarterMaster's numbers](#quartermasters-buff-numbers) (`plates` for body armor) or be [held by a unit or rank, or given as an aura](#auras-unit-and-rank-buffs).
- **Abilities and conditions** work as in `qm.toml`, drawn with the faction's images: [reveal, heal, reinforce, limited uses](#reveal-heal-reinforcements-and-uses); [game numbers, darkness, blocked call-ins](#game-numbers-darkness-and-blocks); [objects on the map](#objects-on-the-map-map-and-place); [objectives](#objectives-what-the-squad-has-to-do).
- **`[map]` and [`[[spawn_zones]]`](#spawn-zones-spawn_zones)** are `qm.toml`'s alone.
- **`[sprites]`** can give the map's cars, buildings and trees [other looks](#variants-other-looks-for-map-objects) with `variants`.
- **[Map types](#map-types-map_types)** are `qm.toml`'s alone; a faction's `[campaign]` entry can name one as its `builder`.
- **[Grenade reskins](#reskinning-the-games-grenades)** are a faction's alone.

Feature names: `ordnance` for `[[ordnance]]` (not `ordnance_tables`), and `ordnance_replaces` for `replaces`.

QuarterMaster 2.2.0's keys still work, each read as `replaces` with one name. `replaces_mortar = true` is `replaces = "mortar"`, and likewise `replaces_frag`, `replaces_rifle_grenade`, `replaces_artillery`, `replaces_bombing` and `replaces_strafing`. `replaces_drop = true` is `replaces = "supply_drop"`.

### Buffs from classes and skills

A weapon or kind, a class and a skill can each carry a `buff`: a `[buffs]` name, one of the game's or a table. Needs `buffs` in `qm_features`, and `skills` for `[[skills]]`:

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

| On | Held by |
|---|---|
| A weapon or kind | The soldier while the weapon is in his hands. A behaviour key, so `QM.Weapons` sets it too. |
| A class (`[classes.<slot>]`) | Every soldier of the class on the faction's side, in Classic too. |
| A skill (`[[skills]]`) | The soldier, when clicked. With `buff_radius`, everyone within that distance, himself included. |

On a weapon, `buff = { penetration = 35 }` takes 35 off the chance the target's cover stops the shot.

`buff_targets` picks whom `buff_radius` reaches: `"allies"` (default), `"squad"` (the player's soldiers), `"enemies"` (a debuff: numbers below 0) or `"all"`.

Game files: `includes/urb_engine.lua` (`buffer`, `savedByCover`).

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

function H.on_soldier_created(dude, unit, side)  -- each new soldier of a side any faction holds, once the
                                                  -- game has finished him; unit "base", "para", "officer" ...
  if side == "allied" then dude.speed = dude.speed + 5 end
end

function H.on_weapon_created(weapon, tag)        -- after every weapon is built
end

function H.on_vehicle_created(vehicle, tag, side) -- each vehicle of a side any faction holds (check
                                                  -- side), once its numbers are set
  if tag == "sherman" then vehicle.smoke = vehicle.smoke + 2 end
end

return H
```

- `on_soldier_created` and `on_vehicle_created` also run for a side another mod's faction holds, so check `side`.
- `on_weapon_created` runs for both sides' weapons. It also runs before `on_enable`, for a save's weapons that are brought up to date.
- `on_soldier_created` comes once for each new soldier, on the frame after the game made him, when his unit, name, health and weapon are set. The soldiers a battle starts with are included, those of a save read in are not. `unit` is his unit as [`[units.<unit>]`](#unit-art-unitsunit) names it, `tank_crew` too when crews are marked. [`soldier_spawned`](#game-events-qmevents) is the same moment for a mod without a faction.

For more than these hooks, add an ordinary `qm.toml` beside `faction.toml` ([Changing game code](#changing-game-code-qmtoml)). For kills, deaths, promotions and battle results, use [`QM.Events.on`](#kills-promotions-and-battle-results).

Template: [`faction-hooks`](#starting-from-a-template).

## Reading the active faction from another mod

While a faction is active, the global `QMFactions` describes it. It is set up as the game finishes loading, after mods' files have run. Read it later, in an event or a function the game calls:

```lua
QM.Events.on("battle_start", function()
  local army = QMFactions and QMFactions.get("allied")
  if army then
    print(army.name)           -- "Example Army"; also army.id, army.side_name, army.replaces, army.mod_id
  end

  local w = QMFactions and QMFactions.weapon("example_smg")   -- { tag, mode, based_on, faction } or nil
  local n = QMFactions and QMFactions.vehicle_name("sherman") -- "Example Tank" or nil
end, "example_mod")
```

`QMFactions` exists only while a faction is active, so test for it first. `mode` is `"new"` or `"reskin"`. `QM.Events` needs `events` in `qm_features`.

Template: [`faction-reader`](#starting-from-a-template).

## Players, profiles and saves

- **One faction per side.** When a profile enables two for one side, the player picks one in the launcher's Assets view. Without a pick, the higher `load_priority` wins and the log names the other. A pick survives load-order changes. An Allied and an Axis faction together are fine.
- **Players can override files.** In the Assets view a player can put another mod's file, or the game's, over any one of the game images, sounds or voice lines the faction replaces.
- **Faction art survives a reload:** when the game loads a file again, it gets the faction's version.
- **Save data:** a faction's [`[hooks]`](#code-hooks) code can keep its own values with [`QM.Save`](#mod-data-in-the-save-qmsave).
- **Saves follow the faction.** On load, a weapon of its side whose tag `spawn_swap` maps becomes the swapped weapon. A faction weapon takes its current numbers, so updates reach a Campaign in progress.
- **Saves stay loadable.** Without its faction, a save gets the vanilla class unlocks back, and weapons the game doesn't know become their base weapon (`based_on = "m3"` becomes an M3). Swapped-in weapons don't turn back into what they replaced, and soldiers keep their names. Weapons from other loaded mods are left alone.
- The launcher's mod list shows a faction mod as "Replaces the Allies", "Replaces the Germans" or "Replaces the Allies and the Germans".

## What a faction can't do

A third side, new class slots, new vehicle types (a vehicle with behavior of its own), and the German side's spawn roles. Later schema versions may add some; `schema = 1` files will keep working.

**Modes.** A faction applies in every [game mode](#game-modes): the Campaign's squad, Classic's soldiers and reinforcements and the enemy's waves all come from the game's soldier makers (`createAlliedSoldier`, `spawnAxisTroops`). The limits:

- Its skills and a class's start weapon, unlocks and bonus are for the Campaign and Mazocore.
- Its battle conditions are for the Campaign only.
- A [`where`](#where-in-the-campaign-where) with steps or sectors keeps civilians, and waves without `wave`, to the Campaign. One with `modes` alone holds in those modes.
- Outside the Campaign, only the modes in its `where` count for a look, an object variant or a wave entry with `wave`.

Game files: `includes/urb_engine.lua` (`createAlliedSoldier`), `includes/ai.lua` (`spawnAxisTroops`).

---

# Faction art and sound

A faction's soldiers, other images and sounds, kept in its folder and named in `faction.toml`. `QM.Art` gives any mod the same unit looks from Lua.

**Modes.** Every [game mode](#game-modes), on the side's soldiers, reinforcements and waves alike. The steps and sectors in a look's `where` count only in the Campaign; its `modes` and `not_modes` count everywhere.

## Unit art: `[units.<unit>]`

One folder per unit. It holds one image (PNG, JPG or BMP) per animation frame, named after the frame in any letter case (`idle.png`, `aim.png`, `reload1.png` ...).

| Unit | Side | Who they are |
|---|---|---|
| `base` | Allied | Riflemen |
| `sarge` | Allied | The sergeant |
| `para` | Allied | Paratroopers |
| `french` | Allied | The French Resistance |
| `grunt` | Allied | First Div: the AI's riflemen (troops off a truck, reinforcements in some modes). Drawn with the sergeant's images, so replacing his in `assets/` changes theirs. |
| `tank_crew` | Allied | A tank's crew who abandon it, in the Campaign and Mazocore (below). Needs `crews` in `qm_features`. |
| `base` | Axis | Soldiers (Pioniers: below) |
| `officer` | Axis | Officers |
| `volks` | Axis | Volkssturm |
| `ss` | Axis | Waffen-SS |
| `fj` | Axis | Fallschirmjäger |
| `feld` | Axis | Feldgendarmerie |
| `luft` | Axis | Luftwaffe troops |
| `jager` | Axis | Jäger |
| `vg` | Axis | Volksgrenadiers |
| `crew` | Axis | A German tank's crew who abandon it (other crews: below) |
| `frie` | Axis | Brandenburgers |

**`tank_crew`.** The game makes these men First Div riflemen. QuarterMaster marks them so they can be dressed apart ([crews](#crews-who-leave-their-vehicles-qmcrews)). Each frame the unit lacks is First Div's. In Classic and Trench mode Allied crews never abandon a tank.

**Other crews.** Crews who leave a gun or another vehicle are riflemen of their side (`base`). The Allied ones have the class `crew`. `[classes]` does not take that class, so dress them from Lua with [`QM.Art.class_look("crew", ...)`](#unit-art-qmart). Only some of the German ones have it, and so do some ordinary German soldiers.

**Pioniers.** The game draws its Pioniers (riflemen with engineer gear) with frames of their own in most poses, and their corpse too. The Axis `base` frames do not show on them there.

```toml
[units.base]
folder = "units/base"

[units.sarge]
folder = "units/sarge"
copy_from = "base"                                # frames the sergeant lacks use your base frames
frames = { idle = "units/shared/idle_cap.png" }   # point single frames anywhere
own_size = true                                   # each frame at its file's own size, centred
```

`copy_from` fills missing frames from another unit, which needs a `[units.<unit>]` section of its own. The frames that unit copies come too: `copy_from = "sarge"` gives your sergeant's frames, then the base frames he copies.

An image file that matches no frame name is reported and skipped. A wrong name in `frames` is an error, and the faction is not loaded.

A frame of any resolution is shown at the size of the vanilla frame it replaces ([Image resolution and size](#image-resolution-and-size)). Keep its proportions, or it stretches.

**Frames of another size.** `own_size = true` shows the unit's frames at their files' pixel size (one file pixel per game pixel), centered where the game draws them. Use it for a longer rifle or a wider pose. Units wearing an `own_size` `base` ([below](#unit-art-unitsunit)) show it that way too. The unit's variants do not. A frame with its own `[sprites]` rule follows the rule, and `qm faction check` names it. Needs `unit_own_size` in `qm_features`.

**Units you leave out wear your `base` art**, First Div (`grunt`) included, so elite troops, crews and reinforcements match your army. `tank_crew` wears First Div's. A unit with a section of its own, even one with only variants, no longer wears `base`: without `copy_from`, a frame it lacks is the game's. `copy_from = "sarge"` on `grunt` draws First Div as your sergeant, as the game does.

A frame `base` lacks keeps the game's image, such as the Jäger's run (`jagerMove`). To dress it, give `[units.jager]` that frame and `copy_from = "base"`.

Some game frames differ in size from unit to unit: the Jäger's and Volkssturm's parry is 49x57, the Axis riflemen's 100x100. A frame worn from another unit (left out, or through `copy_from`) keeps the size of the game frame it was made for, centered where this unit's is drawn.

`keep_game` keeps a unit as the game draws it:

```toml
[units.french]
keep_game = true                                  # the game's French Resistance, not your base art

[units.grunt]
copy_from = "sarge"                               # First Div drawn as your sergeant, as the game does
```

`qm faction check` lists the units that take your base art. Without a faction, replace a unit's images in `assets/` by file name (`sprites/ss_idle.png`, [Replacing art and sound](#replacing-art-and-sound-assets)).

`grunt` and the Axis units from `ss` on were added in QuarterMaster 2.4.0. A section for one of them, a `copy_from` that names one, or `keep_game` needs `faction_unit_tags` in `qm_features`.

Game files: `main.lua` (`allied_idle`, `grunt_idle`, `jager_parry`), `includes/drawFiles.lua` (`drawState0`).

Template: [`faction-art`](#starting-from-a-template).

### Art variants and class looks

Variants are other looks for a unit. Each soldier gets one by weight when first drawn and keeps it, in the save too. A soldier who comes through one part of the Campaign takes its look into the next. A class look is drawn on every soldier of that class:

```toml
[units.base]
folder = "units/base"
weight = 1                                # the unit as itself, among its variants

[[units.base.variants]]
id = "desert"
weight = 3                                # three times as often as the plain one
folder = "units/desert"                   # idle.png, aim.png, deadBBQ.png ... as the unit's folder

[[units.base.variants]]
id = "winter"
folder = "units/winter"
where = { sectors = ["ardenne"] }         # only in that part of the Campaign

[classes.medic]
folder = "units/medic"                    # every medic, whatever his unit

[classes.gunner]
folder = "units/gunner"
units = ["base", "sarge"]                 # the base and sergeant units' gunners, and those of units wearing base
own_size = true                           # each frame at its file's own size, centred
```

| Key | Meaning |
|---|---|
| `id` | The variant's name: letters, digits and `_`. Kept in the save. |
| `weight` | How often it comes among the unit's variants: 1 unless set. |
| `folder`, `frames` | Its frames, given as the unit's are. Frames it leaves out are the unit's. |
| `hold` | Its [hold points](#held-launchers-launchers), the unit's unless set. |
| `where` | Where it comes ([`where` block](#where-in-the-campaign-where)). Unset, anywhere. |

In `where`, a sector's weight overrides `weight`, and `"always"` makes the variant the only one there. Outside the Campaign its steps and sectors are ignored.

The unit itself comes among its variants only with a `weight` on its `[units.<unit>]`. Without one, every soldier wears a variant, except where `where` allows none of them. Units left out, which wear `base` ([above](#unit-art-unitsunit)), wear its variants too. A unit with `copy_from` copies frames only.

A variant's frames take the size of the unit's frame of that name. On units left out, which wear `base`, its variants are drawn as large as on `base`. A class look's take that of the first unit in `units` (`base` unless set). Art at twice the scale therefore fits.

`own_size = true` on a class look shows its frames at their files' pixel size instead, as on a [unit](#unit-art-unitsunit): one file pixel per game pixel, centered where the game draws them. A frame of another shape than the game's, such as a longer launcher, then isn't stretched. Needs `class_own_size` in `qm_features`.

A class look's frames come ahead of the soldier's unit and variant; frames it leaves out are theirs. It follows his class, so a rifleman made a medic is drawn as a medic. Class looks in `faction.toml` are Allied only, as classes are; from Lua, German soldiers can have them too.

`units` limits a class look to those units. With `base` in the list, units left out that wear `base` have it too. This keeps a medic look for your army off your allies' medics. `tank_crew` in the list is an Allied tank's crew who left it, and needs `crews` in `qm_features`.

A corpse keeps the soldier's look. Blasts clear it and fire chars it wherever they would do so to the unit's plain corpse. With the mod gone, a save's soldiers are drawn as the game's.

`qm faction check` lists the frames a variant leaves to its unit. In Lua: [`QM.Art`](#unit-art-qmart). Needs `unit_art` in `qm_features`.

### Frame names

All units have: `idle`, `aim`, `fire`, `parry`, `pinned`, `pinCover`, `call`, `observe`, `dead`, `proneAim`, `proneFire`, `unjam1`-`unjam2`, `attack1`-`attack4`, `fragThrow1`-`fragThrow3`, `faustToss`, `reload1`-`reload10`, `buringMan1`-`buringMan4` (the game's spelling).

| Unit | Also has |
|---|---|
| Allied `base`, `para`, `french` | `deadBBQ`, `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Allied `sarge`, `grunt`, `tank_crew` | `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `smoking1`-`smoking2` |
| Axis `base`, `ss`, `fj`, `feld`, `luft`, `frie` | `deadBBQ`, `bazooka1`-`bazooka3`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Axis `officer`, `volks`, `jager`, `vg`, `crew` | The same as Axis `base`, plus `jagerMove` |

**`bailout`.** Any unit, variant or class look can also have this frame, which the game has none of. A crewman is drawn with it for a moment (0.6 seconds) as he climbs out of his vehicle. Without one he is drawn in his frame of the moment. A unit's `bailout` is shown at the size of its `idle` frame. A variant's or class look's takes the size of the unit's `bailout`, or its file's pixel size if the unit has none. Needs `crews` in `qm_features`.

**`deadBBQ`.** The burnt body, for a soldier who burns to death and for a corpse that fire reaches. The game chars only the corpses of plain Allied and Axis soldiers (`allied_dead` and `axis_dead`), and it draws one picture for every unit (`sprites/deadBBQ.png`).

- A variant or class look with a `deadBBQ` frame leaves its own.
- A unit's own frame needs `unit_art` in `qm_features`, and shows for a soldier of that unit who burns to death. Without `unit_art`, the Allied `base` frame is the burnt body of every soldier, German ones too, and other units' frames are not used.
- A plain corpse that fire reaches always becomes the Allied `base` picture.
- In `faction.toml` the Allied `sarge`, `grunt` and `tank_crew` units and their variants have no such frame. A class look they wear may have one, and so may a look from [`QM.Art`](#unit-art-qmart).

**Pose frames.** A launcher round's [`pose`](#launchers) adds `<pose>_bazooka` and `<pose>_bazookaFired` to every Allied unit. A weapon's named [`pose`](#how-a-soldier-holds-it-pose) adds `<pose>_<frame>` for any frame the unit has.

A unit that wears `base`, or copies another unit with `copy_from`, does not get that unit's `bailout` or pose frames. Give it a section with those frames of its own, and `copy_from` for the rest.

A frame with a held launcher can have a `<frame>_over` frame ([Held launchers](#held-launchers-launchers)).

Game files: `main.lua` (`allied_idle`, `sarge_smoking1`, `jager_jagerMove`).

### Held launchers: `[launchers]`

The game's launcher frames have the launcher drawn in: the bazooka in `bazooka` and `bazookaFired`, the Panzerfaust in `bazooka1` and `faustFired` (Allied) or `bazooka1` and `bazooka2` (Axis). Draw them empty-handed and QuarterMaster draws the held launcher over them, so one set of frames fits every launcher. Only frames with a hold point get one.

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
| `[launchers.<id>]` | A launcher as held: the game's `faust` (looted ones too), `improved_faust`, `fliegerfaust`, `shrek` or `bazooka`, or a `kind = "launcher"` round's id ([Launchers](#launchers)). |
| `image`, `fired` | The launcher as he aims it, and after the shot (`image` unless set). |
| `grip` | `[x, y]`: the pixel of the image put on the hold point. Its center unless set. |
| `hold` | The hold points of a `[units.<unit>]`, a variant or a `[classes.<class>]`: frame name to a point, as below. |

A hold point is one of:

- `[x, y]`: the pixel of the frame's file where the grip goes
- `[x, y, turn]`: the same, with the launcher turned `turn` degrees clockwise
- `false`: no launcher on this frame

The launcher he holds:

| Frames | Launcher |
|---|---|
| `bazooka`, `bazookaFired` | The launcher round he fires, else `bazooka` |
| `bazooka1`, `bazooka2` (the AI aims, then fires) | By what he carries: `fliegerfaust`, `shrek`, `improved_faust`, else `faust` |
| `faustFired` (the player's shot) | The one he fired. The game has no frame for the player's Panzerschreck shot. |
| `<pose>_bazooka`, `<pose>_bazookaFired` | The round with that [`pose`](#launchers) |

Without a `[launchers]` entry for it, a launcher in the Panzerfaust frames is drawn as `faust`, one in the bazooka frames as `bazooka`. `bazooka3` and `faustToss` (the throw) are drawn as they are.

A soldier with a Panzerschreck is a special case: over `bazooka1` and `bazooka2` the game draws the launcher itself, with the image `pack_shrek2`. With a `shrek` or `faust` launcher and a hold point on those frames, both would show. To avoid that, replace `pack_shrek2` with an empty image under [`[sprites]`](#other-images-and-sounds-sprites-sounds).

The launcher takes the scale and place of its frame (`own_size` and a `[sprites]` rule included), so one drawn at the frames' resolution fits, at twice the size too. It turns with the soldier and shows in his shadow. A `<frame>_over` frame from the same look (`bazooka1_over.png`) is drawn over it, for fingers round the grip or a helmet rim.

Variants and units wearing a unit's art use its hold points unless they have their own. A faction's launchers show only in its own soldiers' frames.

`qm faction check` reports unknown ids, hold points on frames that hold no launcher or have no file, and hold points with no `[launchers]`. In Lua: [`QM.Art.launcher` and `QM.Art.hold`](#unit-art-qmart). Needs `held_launchers` in `qm_features`.

Game files: `main.lua` (`allied_bazooka1`, `allied_faustFired`), `includes/ai.lua` (`infantryUpdate`, `infantryVsVehicle`), `includes/urb_engine.lua` (`zooking2`, `zooking4`).

Template: [`faction-art`](#starting-from-a-template).

## Unit art: `QM.Art`

A faction's [unit variants and class looks](#art-variants-and-class-looks), set from Lua by any mod.

```lua
-- desert_idle.png, desert_aim.png and medic_idle.png are in the mod's assets/sprites/.
QM.Events.on("battle_start", function()
  QM.Art.variant("sarge", "desert", { weight = 3, images = { idle = desert_idle, aim = "desert_aim" } })
  QM.Art.base("sarge", 1)                                -- the sergeant as himself, now and then
  QM.Art.class_look("medic", { images = { idle = medic_idle } })
end, "example_mod")
```

Give images once the game has loaded its own, as here. At the top of a file a name finds no image yet, and an image is shown at its file's pixel size. Setting the same look again at each battle replaces it.

| Function | Does |
|---|---|
| `QM.Art.variant(tag, id, keys)` | Another look for a unit, by game tag (`allied`, `sarge`, `para`, `french`, `grunt`, `axis`, `officer` ...). Keys: `weight` (1 unless set), `where`, `hold`, `images` (frame name to an image or an image's name). Returns the look's name. |
| `QM.Art.base(tag, weight)` | How often the unit comes as itself among its variants (0 unless set). |
| `QM.Art.class_look(class, keys)` | The look of a class, by the soldier's `spec` (`rifle`, `medic`, `gunner`, `crew` ...). Keys: `images`, `hold`, `side`, `tags`, `own_size`. |
| `QM.Art.launcher(id, keys)` | A [held launcher](#held-launchers-launchers). Keys: `image`, `fired` (an image or its name) and `grip` (`{ x, y }`). |
| `QM.Art.hold(tag, frames)` | A unit's hold points: frame name to `{ x, y }`, `{ x, y, turn }` or `false`. |
| `QM.Art.pick(soldier)` | His look's name, picked now if not yet, and kept as `soldier.qmArt`. `false` is the unit's own, `nil` when his unit has no variants. |
| `QM.Art.image(instance, suffix, soldier)`, `QM.Art.name(instance, suffix, soldier)` | The image a soldier or vehicle is drawn with for a frame or part (`"_idle"`, `"Body"`), and its global name. |

**`class_look`.** `side` is `"allied"` unless set, or `"axis"`. `tags` lists the unit tags the look is drawn on; all unless set. The last look set that fits a soldier is drawn. One set again for the same tags replaces the old.

**`launcher`.** `id` is one of the game's five or a launcher round's full id (`example_mod:rocket`). A faction's own launchers come first in its soldiers' frames.

**`image` and `name`.** With `soldier` true, the class look comes first, then the variant (picked now if not yet), then the game's. Without it, only an already picked variant counts, as for a vehicle.

Frames a look leaves out are the unit's. Images take the size of the unit's frame they stand in for. For a class look that is the frame of the first of its `tags`, else the riflemen's; with `own_size = true` its images are shown at their files' pixel size. An image given by name keeps its own size.

A launcher's [`pose`](#launchers) frames go in `images` by name (`rocket_bazooka`, `rocket_bazookaFired`). A unit's own are the globals `<tag>_<pose>_bazooka` and `<tag>_<pose>_bazookaFired` (`allied_rocket_bazooka`).

Needs `unit_art` in `qm_features`; `QM.Art.launcher` and `QM.Art.hold` need `held_launchers`.

## Crews who leave their vehicles: `QM.Crews`

The game makes a crewman on foot wherever one leaves a vehicle:

- a tank abandoned
- a gun's or light vehicle's crew knocked out, stunned or burnt out
- a gun out of shells or with the enemy close
- a car's driver

With `crews` in `qm_features`, or a faction that dresses `tank_crew` or draws a `bailout` frame, QuarterMaster marks each one as he is made:

- `soldier.qmCrew = 1`: a crewman. [`soldier_spawned`](#game-events-qmevents) gives his kind as `"crew"`.
- `soldier.qmUnit = "tank_crew"`: an Allied tank's crew. The game makes them First Div riflemen (tag `grunt`). The mark draws them with [`[units.tank_crew]`](#unit-art-unitsunit) and its variants, and `held_by = { units = ["tank_crew"] }` gives them a [buff](#buffs-and-perks).
- For a moment he is drawn with his `bailout` frame ([Frame names](#frame-names)).

The marks are kept in the save. The `crew_bailed_out` [event](#game-events-qmevents) comes for each crewman on the frame after he left, once the game has finished making him.

```lua
-- A tank crew who abandon their tank start out shaken: half their morale.
QM.Events.on("crew_bailed_out", function(soldier, vehicle)
  if QM.Crews.tankCrew(soldier) then
    soldier.morale = math.floor(soldier.morale / 2)
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Crews.tankCrew(soldier)` | Whether he is an Allied tank's crew. |
| `QM.Crews.bailing(soldier)` | Whether he is climbing out now (his `bailout` frame shows). |
| `QM.Crews.bail_out(vehicle)` | Marks the last soldier in `player.deployedTroops` as a crewman who left `vehicle`, with the `bailout` frame and the event. For a mod that makes crewmen itself. |
| `QM.Crews.TIME` | How long the `bailout` frame shows, in seconds: 0.6. |

`QM.Art.variant("tank_crew", id, keys)` gives the tank crew looks from Lua, for a mod that isn't a faction.

Game files: `includes/vehicleEngine.lua` (`abandonDecision`), `includes/urb_engine.lua` (`createExplosion`, `blendkorperEffect`, `massDecrew`, `fireUpdate`).

## Voices: `[voices]`

The voice lines of the side the faction replaces, as [sound lines](#sound-lines-sound_lines) made from a folder of recordings. There is one for each game voice line or set you have recordings for. Effects and music go in [`[sounds]`](#other-images-and-sounds-sprites-sounds) or sound lines.

```toml
[voices]
folder = "voices"                   # replaces lines in sounds/vo/allied (or vo/axis)
map = { hurt = "alliedHurt" }       # lets you ship hurt1.wav instead of alliedHurt1.wav
dirs = { frenchies = "voices_fr" }  # the french unit's own folder
fill_missing = true                 # the default
```

- Name files like the game's, in any letter case, as `.wav`, `.ogg` or `.mp3`: `contact1.wav`, `alliedHurt1.wav`. A line of a set needs its number: `contact.wav` matches nothing.
- The originals are in `sounds/vo/allied/`, `sounds/vo/axis/` and, for the French Resistance, `sounds/vo/frenchies/`. A few lines have another name in the code (`bestOfUs.wav` plays as `newGuy`, `fs_1.wav` to `fs_9.wav` as the set `enemyFJ`); the file name is enough.
- `fill_missing = true` (the default): whenever the game plays a line of a set you have recordings for, one of yours plays at random. Five `contact` recordings cover all 35 of the game's.
- `fill_missing = false`: each recording replaces only its own number (`contact3.wav` is `contact3`); the other numbers keep the game's.
- A line with no recording keeps the game's. A file matching no game line in its folder is left out with a warning listing similar game file names.
- Your own [sound lines](#sound-lines-sound_lines) for the same sounds win over the voices. With them a set can come up by weight, or one recording cover several sets.

In the launcher's asset list, a player can give one line of a set back to the game or another mod.

Game files: `main.lua` (`love.load`, `newGuy`, `enemyFJ`), `includes/ai.lua` (`soldierAI`).

Template: [`faction-art`](#starting-from-a-template).

## Other images and sounds: `[sprites]`, `[sounds]`

Any other image or sound (effects, music, single voice lines, icons, map objects, the interface), by its variable name in the game's code. That is usually the file's name (`rainSound` is `sounds/rainSound.mp3`), but not always (`b17Flyby` is `sounds/b17.wav`):

```toml
[sprites]
parachuteAllied = "misc/parachute.png"
rank_1 = { file = "misc/rank_1.png", size = [18, 22] }   # the game's is 32 by 20
allied_fire = { offset = [2, -1] }                       # the soldier firing, 2 pixels right and 1 up

[sounds]
b17Flyby = "misc/plane.wav"
```

Unlike `assets/`, these apply only while the faction is active. `qm faction check` checks that each file is there.

A numbered sound is named with its number (`contact3`). `qm faction check` warns of a name the game doesn't have, which changes nothing in the game, unless a weapon or turret of the faction plays it by `sound`.

An image is shown at the size of the one it replaces ([Image resolution and size](#image-resolution-and-size)). For another shape, like the rank stripe above, write a table:

| Key | Meaning |
|---|---|
| `file` | The image. Leave it out to size or place the game's own. |
| `size` | `[width, height]` in game pixels. |
| `scale` | A fraction of the file's pixel size: `0.5` for a file drawn at twice the game's resolution. |
| `like` | Another image's global name: shown at that image's size. |
| `offset`, `draw_size`, `rotate`, `flip` | Where the picture sits in its box, as in [Lining an image up](#lining-an-image-up). |
| `new` | `true` for an image the game lacks, shown by the faction's own code. |
| `variants`, `weight` | Other looks for map objects drawn with the image, one picked per object ([Variants](#variants-other-looks-for-map-objects)). Needs `map_variants`. |

The battle's ground goes by file name, since the game loads one of several files as a battle starts ([The battle's ground](#a-replacement-takes-the-originals-size)): `bg = "ground/dust.png"` for the open field; `bgBrest`, `bgBrestActual`, `bgCologne`, `bgMagdeburg`, `mudBg` and `bgSnow` for the others.

Give at most one of `size`, `scale` and `like`; the other keys combine with any. An entry with only `offset`, `draw_size`, `rotate` or `flip` places the image whether it is the game's or the faction's (`allied_fire` above is the base unit's `fire` frame). The table form needs `faction_sprite_sizes` in `qm_features`.

`qm faction check` warns about a name the game has no image for and suggests the nearest. `new = true` marks the faction's own name and needs `new_images` in `qm_features`.

Game files: `main.lua` (`love.load`, `rainSound`, `b17Flyby`), `includes/urb_engine.lua` (`preGameAdmin`), `includes/mnb2.lua` (`preMNB2Admin`), `includes/bcChecks.lua` (`menu_goButton`).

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
| `reskin` | The game's grenade: `frag` (Allied), `stick_frag` (German), `contact_frag`, `at_grenade`, `molotov`, `blendkorper` (gas), `smoke` or `rifle_grenade`. One entry each. |
| `sprite` | The image it flies as. |
| `pack_sprite` | Drawn over a soldier who carries it, as the game's is (100 by 100, the grenade in a corner). Not for `frag` or `rifle_grenade`, which no soldier shows. |
| `loot_sprite` | Its loot on the ground. Not for `frag` or `rifle_grenade`, which are never loot. |
| `description` | The text over its loot, so not for `frag` or `rifle_grenade`. The game shows no other name there, so include it. |

`at_grenade`, `molotov` and `blendkorper` fly as their loot image, so `sprite` and `loot_sprite` are one image (`sprite` wins).

Each image is shown at the game's size. A [`[sprites]`](#other-images-and-sounds-sprites-sounds) entry for the same image sizes or places yours (`pack_contactFrag = { draw_size = [24, 30] }`); one with a `file` replaces the reskin's.

The reskin applies to both sides while the faction is active. Other ordnance keys are left out with a warning. To change what a grenade does, add an entry with an `id` and `replaces = "contact_frag"`.

Without a faction, replace the images in `assets/` ([Replacing art and sound](#replacing-art-and-sound-assets)) and the text with [`[strings]`](#text-written-into-the-code-strings). Needs `grenade_reskins` in `qm_features`.

Game files: `main.lua` (`pack_contactFrag`, `loot_contactFrag`), `includes/drawFiles.lua` (`drawState0`), `includes/localisation.lua` (`lootText_contactFrag`).

Template: [`faction-grenades`](#starting-from-a-template).

---

# Faction vehicles and weapons

Reskinned, renamed and retuned vehicles and weapons, and new weapons copied from the game's.

**Modes.** Every [game mode](#game-modes), for the vehicles the game sends and the weapons it gives. A faction's classes and skills come only in the Campaign and Mazocore, the modes with class skills ([Classes and skills](#classes-and-skills)).

## Vehicles: `[[vehicles]]`

Reskin, rename and retune a vehicle of your side. New vehicle types aren't supported: the game codes each vehicle's behavior separately.

Write one `[[vehicles]]` entry per vehicle, with all its keys. A second entry for the same tag is an error, and so is a vehicle of the other side.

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

`husk` is the wreck, also on vehicles that leave another's wreck in the game (`churchill`, `howitzer`, `germHowitzer`, `landMattress`; see [A vehicle's own wreck](#a-vehicles-own-wreck)). QM Engine's [Make wreck](#making-a-wreck) draws a first one from your body image.

`driver`, `gunner` and `icon` take images too. Keep the game's proportions (twice the size is fine), or the image stretches and the log says so.

**Debris.** Each vehicle has a set number of debris pieces: 13 for the Sherman, 17 for the StuG, 2 for the bike. Fewer images are spread over them. Your images also replace other vehicles' pieces that this wreck throws, and images past the set number are used only for those. They are the game's piece images, so they also show wherever the game throws that vehicle's pieces ([Debris](#debris)). QM Engine's [Make debris](#making-debris) cuts a first set from your body or wreck image.

**Other parts.** `parts` sets any other sprite by the game's `<tag><part>` name: `parts = { SecondTurret1 = "vehicles/halftrack/second.png" }` on the `halfTrack` replaces `halfTrackSecondTurret1`. A name with no game image is never drawn, and lint suggests the nearest. The `priest` has two bodies: `body` while it fires indirectly, and `parts = { Body2 = "..." }` while it fires directly.

**Body and turret to one scale.** Each image is fitted to the box of the game's image for it, whatever the size of the file. For the Sherman's body and its turret that box is 250 by 250. A turret drawn on a larger canvas than the body, for a long barrel say, comes out smaller than you drew it. Draw both on canvases of one size, with the turret's pivot in the middle of its canvas, or even it out in the faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds). For a 300x300 body and a 350x350 turret:

```toml
[sprites]
shermanTurret = { offset = [-20.8, -20.8], draw_size = [291.7, 291.7] }   # 350 at the body's 250/300
```

The offset is half of what the turret is over the box, to both sides. The rule also places the turrets of the vehicle's [variants](#variants-vehicle_variants). QM Engine's [Vehicles](#vehicles-putting-a-vehicle-together) view says when the two are apart and gives you the line.

**Vehicles with no turret.** The game never draws a turret on the `opel`, `deuce`, `clownCar`, `m5`, `howitzer`, `germHowitzer`, `pak36`, `pak38`, `nebel`, `landMattress`, `flak30`, `goliath`, `sdkfz2`, `weasel`, `bike`, `horseCart`, `ambulance`, `stug`, `wespe` and `priest`; their guns are part of the body. A `turret` image or `[sprites]` rule for their `<tag>Turret` never shows, and `qm lint` warns. Draw the gun into `body`, or add it as one of the vehicle's [`turrets`](#turrets-on-a-vehicle) (here a turret with `parent = "turret"` turns with the body).

`overlays` draws the faction's images over the vehicle, such as hatches or a machine gun that turns to its target, with the keys of [Overlays](#overlays-images-on-a-vehicle). Needs `vehicle_overlays` in `qm_features`.

`fires` and `muzzle` make the main gun fire an ordnance ([Fires](#fires-ordnance-from-a-vehicles-gun)): the faction's own `[[ordnance]]` by id, or a mod's as `"<mod id>:<id>"`. Needs `vehicle_shots` in `qm_features`.

`turrets` adds [turrets](#turrets-on-a-vehicle), their files in the faction's folder; a gun's `fires` names ordnance as above. Needs `vehicle_turrets` in `qm_features`.

`fixed_gun = true` [fixes the main gun in the hull](#a-gun-fixed-in-the-hull-fixed_gun). Needs `vehicle_guns` in `qm_features`.

`call_signs` works for the vehicles of both sides. `call_signs_file = "names.txt"` reads them from a text file instead, one to a line; lines starting with `#` are skipped. Give the list or the file, not both.

The vehicles' tags, by side, are under [Vehicle numbers](#vehicle-numbers-vehicles).

Game files: `main.lua` (`shermanBody`, `sherman_husk`, `sherman_debris`), `includes/drawFiles.lua` (`drawState0`), `includes/urb_engine.lua` (`spawnSherman`, `shermanExplo`).

Template: [`faction-art`](#starting-from-a-template).

### Numbers, glancing blows and swaps

The same entry sets how the vehicle fights and what the game sends in its place:

```toml
[[vehicles]]
reskin = "sherman"
stats = { health = 220, reload_time = 8, smoke = [1, 3] }   # [min, max] is rolled as it spawns
scale = { speed = 1.2 }                 # 20% faster than the game's
deflect = 30                            # 30% of anti-tank explosions glance off
deflect_behind = 0                      # but none from behind

[[vehicles]]
reskin = "jeep"
swap = { weasel = 2, none = 1 }         # wherever the game sends a jeep: a Weasel, or nothing

[[vehicles]]
reskin = "deuce"
stats = { small_arms_kill = 2, crew_hit = 40 }   # rifle fire wrecks 2 in 100, hits the crew 40 in 100
```

The keys and numbers are those of [`[vehicles]`](#vehicle-numbers-vehicles) in `qm.toml`: `stats`, `scale`, `deflect`, `deflect_behind`, `damage_from`, `swap`, `call_signs`, `fixed_gun` and [`dismounts`](#soldiers-who-ride-in-it-dismounts). They apply while the faction is active, on top of any mod's `[vehicles]`. Needs `vehicles` in `qm_features`.

For anything else, use the [`[hooks]`](#code-hooks) function `on_vehicle_created`. It gets each vehicle once these keys are set, for every side a faction holds, so check `side`.

Game files: `includes/urb_engine.lua` (`spawnSherman`, `spawnJeep`, `spawnDeuce`), `includes/ai.lua` (`vehicleUpdate`).

### Variants: `[[vehicle_variants]]`

Another look and set of numbers for one of your side's vehicles. Each time the game sends it, one of its variants comes, by weight:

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
| `weight` | How often it comes among the vehicle's variants; default 1. The vehicle itself comes only with a `weight` on its `[[vehicles]]` entry. |
| `name` | Shown in the vehicle tooltip; the vehicle's if unset. |
| `body`, `turret`, `driver`, `gunner`, `icon`, `husk`, `debris`, `parts` | Its images, as a [reskin's](#vehicles-vehicles). Any left out are the vehicle's (or its reskin's). |
| `call_signs`, `stats`, `scale`, `deflect`, `deflect_behind`, `damage_from` | As the vehicle's, on top of them. A variant of a German vehicle can have `call_signs` too. |
| `overlays` | Its own [overlays](#overlays-images-on-a-vehicle), in place of the vehicle's; `[]` for none. |
| `fires`, `muzzle` | Its own [round](#fires-ordnance-from-a-vehicles-gun), in place of the vehicle's; `fires = ""` for the game's gun. |
| `turrets` | Its own [turrets](#turrets-on-a-vehicle), in place of the vehicle's; `[]` for none. |
| `dismounts` | Its own [riders](#soldiers-who-ride-in-it-dismounts), in place of the vehicle's. |
| `fixed_gun` | `true` or `false`, in place of the vehicle's. |

Each image takes the size and place of the vehicle's own, `[sprites]` rule included, so draw on the same canvas.

A variant behaves as its vehicle (guns, AI, side). A weapon's [`vehicle_damage`](#weapon-behaviour-weapon_kinds) can name a variant by id. Needs `vehicle_variants` in `qm_features`.

A save keeps each vehicle's variant; with the mod gone, they are drawn as the game's. In the Campaign and some Classic modes, the game replaces a tank repaired to full with a newly spawned one, so it can come back as another variant.

## Weapons: `[[weapons]]`

A **reskin** changes a vanilla weapon in place, keeping its tag, so everything in the game that looks for it still works. Use it for most weapons.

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
| `tag`, `based_on` | A new weapon's tag (letters, digits and `_`), and the vanilla weapon it copies. It takes that weapon's stats, sound and magazine, and its images where you give none. |
| `name` | Its title on the squad screen, and its name in the letters home and loot messages. Also the `description` when that is unset. |
| `description` | The text under the weapon on the squad screen, and over it when it lies on the ground as loot. The `name` if unset. |
| `top_sprite`, `side_sprite` | The weapon from above and from the side. Draw a new weapon's at 100 by 100. |
| `mag_sprite` | The magazine dropped on reload: one of the game's, an image file, or a `[sprites]` name for an image several weapons share. |
| `sound` | The firing sound: a game sound's name, a file, or a path that takes a numbered set. |
| `sound_most` | How many of its shots are heard at once: a nearer one takes the place of the one farthest off. It counts this weapon's `sound`, so set that too. No limit unless set. Needs `sound_limits` in `qm_features`. |
| `stats` | The weapon's numbers. Any left out keep the base weapon's values. |
| `loot_side` | `"allied"` or `"axis"`: a new weapon also joins that side's [pool](#pools-pools), as `pools` would. |
| `pools` | Random [weapon pools](#pools-pools) a new weapon joins. |
| `kind` and the behaviour keys | How the weapon behaves: [Weapon behaviour](#weapon-behaviour-weapon_kinds). |

**Images.** `top_sprite` is the weapon in a soldier's hands. `side_sprite` shows in menus, on the ground, and in his hands as he reloads, takes cover or fights hand to hand. Nearly all of the game's are 100 by 100, the gun from above with its muzzle down, from the side with its muzzle left. A reskin's images take the size of the game's. A new weapon's are shown at their own pixel size.

**`mag_sprite`.** The game's magazines are `genericMag`, `m3Mag`, `g43Mag`, `mg15Mag`, `ammoBox`, `ammoPan`, `barMag`, `brenMag`, `tommyMag`, `m1CarbineMag`, `mp40Mag`, `stgMag` and `ppshMag`. The `m1` drops none, reskinned or not.

**`sound`.** It takes one of these:

- A game sound's name, no slash or dot: `"springfieldSound"`. A set goes by its numbers (`"garand1"`). For a name the game doesn't have, `qm lint` warns and the weapon keeps its base weapon's sound.
- A file: `"weapons/example_rifle.wav"`.
- A path with no number or extension: `"weapons/example_smg"` takes `example_smg.wav`, `example_smg1.wav`, `example_smg2.wav` ... for the game to vary between.

**`stats`.** It takes any of these ([A weapon](#a-weapon)):

| Stat | Value |
|---|---|
| `action` | `"semi"`, `"bolt"` or `"auto"`. |
| `class` | `""`, `"smg"`, `"lmg"` or `"atRifle"`. |
| `ammo`, `maxAmmo`, `range`, `damage`, `recoil`, `bulk` | Numbers. |
| `rof` | The length of an `auto` weapon's burst. |
| `rofTime` | The seconds between the rounds of a burst. |
| `jam` | The chance of a jam, in 1000. |
| `rgCapable` | 0 or 1: fires rifle grenades. |

**The title.** Without a `name`, a reskin keeps the old weapon's title and a new weapon shows its tag. A title your [`[hooks]`](#code-hooks) file sets in `require("includes/weaponNames")` from `on_enable` wins over `name`.

Game files: `includes/urb_engine.lua` (`weaponCreator`), `includes/particlesSystem.lua` (`addParticle`), `includes/localisation.lua` (`weaponText_m1`), `includes/weapons.lua` (each weapon's stats), `includes/weaponNames.lua`.

Template: [`faction-weapons`](#starting-from-a-template).

### Random pools

A faction's [`[pools]`](#pools-pools) tables apply while it is active; a new weapon joins pools with its `pools` key. A weapon pool with `only` or `weights` draws from its own list alone.

In other pools, weapons that another mod's Lua adds to a pool's function stay in. Each draw first decides whether one of the faction's added weapons comes. If none does, the pool's function is called, and called again when it returns a weapon the faction removed.

Game files: `includes/urb_engine.lua` (`getRandomGruntGun`, `getRandomGermGun`, `getRandomSMG`).

### Swapping a weapon everywhere: `[spawn_swap]`

The game hands out weapons by tag in about 350 places. `spawn_swap` replaces one weapon with another wherever your side receives it, including from the ground. Guns carried in a save are swapped as it loads.

```toml
[spawn_swap]
tommy = "example_smg"
```

The tag really changes, so the game's checks for the old tag stop matching. `qm faction check` says how many checks each swap affects (`k98` has 18, `shotgun` 9, `m1` 3; most have none). Prefer a reskin when it does the job.

Game files: `includes/urb_engine.lua` (`weaponCreator`), `includes/ai.lua` (`createFJs`, `createFelds`).

### Standard issue: `[standard_issue]`

The game's Standardization battle condition (`standardization`) takes foreign guns away as the battle starts: each soldier with one gets an M1, a gunner a BAR. A training Springfield becomes an M1 for every class.

What counts as foreign is a list of tags in the game's code: `k98`, `scopedK98`, `g98`, `g33`, `g43`, `scopedG43`, `svt40`, `vg15`, `mg34`, `mg42`, `zb26`, `mp40`, `m38`, `ppsh41`, `stg44`, `irstg44` and `fg42`. A faction that hands those out, reskinned or not, loses them. A new weapon's tag is never on the list.

With this table the faction decides:

```toml
[standard_issue]
keep = ["ppsh41"]                          # anyone may keep these
default = "m1"                             # handed to a class not named below
classes = { gunner = "bar", scout = "m3" } # and to these
```

A soldier keeps the weapons in `keep` and his [class's](#classes-classesslot-allied-side) own: its `start_weapon`, its `unlocks` and what it is issued here. Any other weapon on the game's list, or the training Springfield, becomes his class's issue, or `default` (without one, the game's M1 or BAR).

- As in the game, soldiers with the Golden Boy perk keep their weapons. So do intel soldiers, except for a training Springfield, which becomes an M1 unless it is one he may keep.
- The table is for the Allied side: battle conditions are the player's. In a file with `[[faction]]` blocks it goes at the top level or in the Allied block.

Needs `standard_issue` in `qm_features`.

Game files: `includes/bcChecks.lua` (`menu_goButton`), `includes/urb_engine.lua` (`nonStandard`).

---

<!-- group: Code and Lua -->

# Changing game code (`qm.toml`)

A patch finds a line in a game file and puts your code before it, after it, or in its place.

In [debug mode](#debug-mode), Ctrl+Shift+D writes every game Lua file to `Mods/qm/game-dump/`. Without debug mode, the folder holds only the files that your mods or QuarterMaster change, in the game's original form. With the launcher, the game folder has `Mods/qm/` only while the game runs; afterwards it is in the profile's folder.

## Choosing a tool

Take the first row that does the job; higher rows cope better with game updates and other mods.

| Tool | Use it when | Works with other mods |
|---|---|---|
| A data table in `qm.toml` (the pages before this group) | A table covers the change: weapons, buffs, waves, vehicles, maps. | Best: every mod's entries merge, with a warning on clashes. |
| A `QM` function from Lua ([The `QM` modules](#the-qm-modules)) | You need a condition or computed value, or a change during the battle. | As a data table. |
| [`QM.Events`](#game-events-qmevents) | You react to an event: a battle start, a wave, a kill, a save. | Good: every handler runs, shielded from the others' errors. |
| [Wrapping a game function](#wrapping-a-game-function) | You act around a whole game function, or change its arguments or result. | Good, if every wrapper calls the original. |
| A [pattern patch](#pattern-patches) | You change lines inside a function: a number, a condition, a call. | Fair: mods changing the same line need [anchors or a compatibility patch](#working-with-other-mods). |
| A [regex patch](#regex-patches) | A pattern can't pick out the line, or you change part of a line. | As a pattern patch; harder to read when it fails. |
| [Replacing a whole game file](#replacing-a-whole-game-file) | Nothing else does it. | Poor: one mod per file, and other mods' patches to it are lost. |

[Code recipes](#code-recipes) uses several of them.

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

- A patch file starts with `[manifest]` and a `version`.
- `[[patches]]` starts each patch; the next table names its type, here `pattern`.
- `target` is the game file, `pattern` the line to find, `position` where the `payload` goes.

Start the game and the line appears in `Mods/qm/log/latest.log`.

Template: [`first-patch`](#starting-from-a-template).

## Two ways to write a patch

A patch's type is `pattern`, `regex`, `copy` or `module`. The long form, above, names it in a second header after `[[patches]]`. The short form (`[[pattern]]`, `[[regex]]`, `[[copy]]`, `[[module]]`) needs one header and takes the same keys:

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

- One file may mix both forms; patches are read top to bottom.
- Each header starts a new patch. Leave one out and that patch's keys merge into the one before, failing the file with a "duplicate key" error.
- Give every patch an `id`; otherwise it is numbered by its place in the file and renumbered when patches move ([Name your patches](#name-your-patches-and-declare-what-you-need)).
- The short form needs `short_patches` in `qm_features`; QuarterMaster before 2.0.0 leaves those patches out. This wiki uses the long form, which works on every version.

### Sorting patches into groups: `group`

Any patch takes an optional `group` label:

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

The launcher's **Patches** tab lists patches under their groups, in order of first appearance, with ungrouped ones last under "Other patches". `group` changes neither what patches do nor their order. It needs no feature name: older versions only warn about it. A patch with no `name` takes the first comment line right above its header (`# Draws the clock`).

Template: [`pattern-patches`](#starting-from-a-template).

## Pattern patches

A pattern patch matches whole lines.

| Key | Meaning |
|---|---|
| `target` | The game file with its folder, such as `"main.lua"` or `"includes/urb_engine.lua"`. A list patches several: `["includes/ai.lua", "includes/urb_engine.lua"]`. |
| `pattern` | The line to find, ignoring leading and trailing spaces. `*` matches any run of characters, `?` one character. |
| `position` | `"before"` or `"after"` inserts the payload next to the match; `"at"` replaces the matched lines. |
| `payload` | The code to insert, as whole lines. |
| `match_indent` | `true` indents the payload like the matched line. |
| `times` | How many matches to patch in each target file, from the top; default every match. Any other count warns, and extra matches are left alone. Alias: `expect`. |

A `pattern` of several lines matches consecutive lines, blank ones included. `*` and `?` can't be escaped. Lines that QuarterMaster itself adds to a game file are never matched.

Write patterns and payloads as TOML literal strings, which need no escaping: `'single quotes'` for one line, `'''triple quotes'''` for several.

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

Replace a line (`at`), repeating in the payload anything you want to keep:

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

Match several lines to pin down a line that appears more than once:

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

- Pick a line that appears once, match several lines, or set `times = 1` for the first match.
- Prefer `before` and `after` to `at`: inserted code stacks with other mods' code, but a replaced line is gone for every mod looking for it.
- If you must use `at` and keep some original lines, add `apply_as = "edits"` so other mods still find them ([Keeping lines other mods need](#keeping-lines-other-mods-need-apply_as)).

## Regex patches

A regex patch can change part of a line, such as a number:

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

The pattern finds the light infantry's frag cooldown. `root_capture` limits the change to the `seconds` group, which `position = "at"` replaces with `60`.

| Key | Meaning |
|---|---|
| `pattern` | A regular expression in Rust `regex` syntax, which has no look-around or backreferences. `^` and `$` match at line starts and ends. |
| `root_capture` | The group, by name or number, that `position` applies to; default the whole match. If the group took no part in a match, the patch is left out. |
| `position` | `"at"` replaces the match or group; `"before"` and `"after"` insert beside it in the line. |
| `payload` | Text to insert. `$1`, `$name` or `${name}` insert a group's match, and `$$` is a plain `$`. |
| `line_prepend` | Text put at the start of each payload line, usually a captured indent: `line_prepend = "$indent"`. |
| `verbose` | `true` ignores spaces and line breaks in the pattern, so a long one can span several lines. `#` then starts a comment. Write `\ ` for a space and `\#` for a `#`. |
| `times` | As for pattern patches. |

In a `payload`, use `${name}` when a letter, digit or `_` follows the group's name.

Capture whole numbers and names. Where the payload starts or ends with a letter, digit or `_` and would touch another in the file, QuarterMaster puts a space between them.

Reusing a captured indent:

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

Game files: `includes/urb_engine.lua` (`performFragToss`), `includes/mnb2.lua` (`spawnMNB2Wave`).

Template: [`regex-patch`](#starting-from-a-template).

### Pattern or regex?

| Use a pattern patch when | Use a regex patch when |
|---|---|
| You insert whole lines. | You change part of a line: a number, a name, an argument. |
| The line is plain text from the game file. | The line varies (alternatives, groups). |
| You want the simplest tool. | One change fits many similar lines. |

## Keys every patch type shares

| Key | Meaning |
|---|---|
| `id` | The patch's name, `mod_id:something`, used by other mods, launcher fixes and crash reports. It stays fixed when patches are added above. |
| `name`, `description` | Shown on the launcher's Patches page. A module's `name` is the one `require` takes. Only pattern and regex patches have a `description`. |
| `priority` | Overrides the mod's priority for this patch. Lower runs first. |
| `before`, `after` | Patches to run before or after: ids, `mod_id:patch_id`, or `mod_id:*` for all of a mod's. A module has no `after`, and its `before` names a game file. |
| `requires` | Pattern and regex patches only. Patches this one needs. If one didn't apply in the same game file, this one is skipped ([A patch that needs another patch](#a-patch-that-needs-another-patch)). |
| `on_failure` | Pattern and regex patches only. What to do when the patch finds no match, or a count other than `times`; default `"warn"`. |

`on_failure` takes one of these:

| Value | What happens |
|---|---|
| `"warn"` | Logs it and patches what was found. |
| `"skip_patch"` | Changes nothing. |
| `"skip_mod"` | Changes nothing, and skips this mod's remaining patches on that game file. |
| `"abort"` | Stops the game with an error. |

### Order

Patches on one file run by priority, lowest first. At the same priority they run in the order of their mods' folder names (the ids, in the launcher), then as written in the file. The patches of a mod that `requires` or loads after another run after that mod's, unless one of the two patches has a `priority` of its own. A patch's `before`, `after` and `requires` win over all of this.

[Copy patches](#copy-patches) run before the file's pattern and regex patches. A copy patch's own `after` moves it behind the pattern and regex patches it names, `other_mod:*` included. Another patch's `before` moves a copy patch only when it names the copy by id, not with `mod_id:*`.

A mod's priority comes from the player's profile, else from `load_priority` in `mod.json` (default 50). `priority` under `[manifest]` counts only for a mod without `mod.json` (default 0 there); `qm lint` warns when one beside a `mod.json` differs from its `load_priority`.

Order matters when one patch changes a line another looks for. Two mods inserting at the same line both apply; [Working with other mods](#working-with-other-mods) covers whose goes on top.

## Variables: `[vars]`

Text in `[vars]` fills in wherever a payload or a [copy patch's](#copy-patches) file has `{{qm:name}}`, so a tunable number stays in one place:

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

- All mods share one set of variables, so start names with your mod id. A later mod's value wins, and the launcher warns when two differ.
- Names take letters, digits and `_`.
- Values are text in quotes, numbers too (`"60"`). A bare number is an error, and the mod does not load.
- The table counts only in a file that also has a patch or a data table.
- A module's own file is not filled in.
- An unknown name stays as written, with a warning.
- `{{quartermaster:name}}` also works.

`{{qm_hack:patch_dir}}` works anywhere in a patch file and becomes the full path of your mod's folder (or zip), for code that reads the mod's own files. Its backslashes come doubled, so put it in a quoted Lua string inside a TOML literal string. In Lua, [`QM.Files`](#files-of-a-mod-qmfiles) reads the files, from a zipped mod too.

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
| `source` | Your file, inside the mod folder. A path with `..`, an absolute path or a missing file fails the mod. |
| `name` | The name to `require`. Game files are `includes/<file>`; name yours after your mod (`includes/example_mod`). |
| `before` | The game file the module runs just before. Used only with `load_now`, which requires it. The templates set `"main.lua"`. |
| `load_now` | `true` runs the module just before the `before` file runs, not on `require`. An error in it stops the game from starting. |

Write `source` with `/` and the file's exact upper and lower case. In a zip nothing else is found.

All mods share one list of names. When two mods register the same `name`, the game loads the last one's file for both, and the log warns.

A module's file keeps `{{qm:name}}` as written. Values from `[vars]` go only into payloads and the files of a [copy patch](#copy-patches).

Load your module after `main.lua`'s `require "includes/directives"` line. The game's other scripts come before that line, except libraries and a few menu and service files, so their functions exist. `love.load` has not run yet.

`main.lua` defines `love.load`, `love.update`, `love.draw` and the mouse and key functions further down, so reach those with a patch. The `player` table and the game's images and sounds come with `love.load`, so code that needs them goes in a function you call later.

Game files: `main.lua` (`love.load`, `love.update`).

Template: [`module`](#starting-from-a-template).

### Ways to run your code

| Way | When it runs | Use it for |
|---|---|---|
| Payload of a pattern patch | Wherever you put it | A line or two. |
| Module + `require` patch | When the `require` line runs | Most mods. Errors name your file and line. |
| Module with `load_now = true` | Just before the `before` file. With `"main.lua"`, no game function and no `QM` module exists yet. | Setting up something the game's top-level code reads. |
| [Copy patch](#copy-patches) | As part of the game file | A block of functions in a game file's scope. |
| [Event handler](#game-events-qmevents) | When a battle starts or ends, a wave starts, a soldier is killed, the game saves or loads, and more | Reacting to the game without patching its lines. |

## Files of a mod: `QM.Files`

Your Lua can read the files of your own mod and of the other mods in the game: lists, tables, pictures. The calls are the same for a mod in a folder and one in a zip. Needs `mod_files` in [`qm_features`](#feature-gates-min_qm-and-qm_features).

`names.txt` in the mod's folder holds one name per line:

```lua
-- Names from a text file in this mod, one per line.
ExampleMod.names = {}
for name in string.gmatch(QM.Files.read("example_mod", "names.txt") or "", "[^\r\n]+") do
  table.insert(ExampleMod.names, name)
end
```

| Call | Gives |
|---|---|
| `QM.Files.mods()` | The mods in the game, in load order: `{ { id, name, version, needs = { ids } }, ... }`. `needs` lists the ids a mod requires. |
| `QM.Files.list(mod_id, folder)` | The names in a folder of that mod, sorted, folders with `/` at the end. Without `folder`, the names in the mod's own folder. |
| `QM.Files.read(mod_id, path)` | The file's bytes as text, up to 64 MB. |
| `QM.Files.image(mod_id, path)` | The picture, ready for `love.graphics.draw`. Each call loads it again, so keep the result. |
| `QM.Files.image_data(mod_id, path)` | The picture's pixels (LÖVE's `ImageData`), to make another picture from. |
| `QM.Files.path(mod_id, path)` | The file's full path on disk. Without `path`, the mod's own folder, or `nil` for a zip. |

A path starts in the mod's folder: `"packs/names.txt"`. `QM.Files` only reads.

A file that isn't there, or a mod that isn't in the game, gives `nil`. These give `nil` too, with a line in the log that says who asked:

- a path that leads out of the mod's folder (`..`, a drive, a link to elsewhere)
- a folder in place of a file
- a file over 64 MB, for `read`, `image` and `image_data`
- a picture that can't be read

`list` gives an empty list when there is no such folder or mod, or when the path leads out of the mod's folder.

All the calls work from the first line of a file loaded as in [Module patches](#module-patches). `list` looks into the folder at each call, so a file added while the game runs is in the next list. A zip is read once, and what is changed in it counts from the next start.

A file of a zipped mod is unpacked to `Mods/qm/zip_files/` when it is first asked for, so its `path` is a real file too.

On Windows, Lua's own `io.open` fails when a path has letters outside the system's code page, such as a player's name in another script. `QM.Files.read` opens those too.

To find what each mod brings in a folder, go through the list of mods:

```lua
for _, m in ipairs(QM.Files.mods()) do
  for _, name in ipairs(QM.Files.list(m.id, "example_packs")) do
    print(m.name .. " brings " .. name)
  end
end
```

A Lua file read this way runs with `loadstring(text, "@" .. mod_id .. "/" .. path)`, which keeps its name in error messages.

Template: [`module`](#starting-from-a-template).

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

Other mods' patches for the original no longer apply. Neither do the patches QuarterMaster makes in some game files for its own features. Your copy also misses game updates. Use this only to rewrite most of a file, starting from the game's version.

## Copy patches

A copy patch adds your files or an inline payload to the start or end of a game file.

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
| `sources` | Your files, inside the mod folder. |
| `payload` | Inline text, with or instead of `sources`. |

`"append"` keeps the order of `sources` and puts `payload` after them. `"prepend"` keeps the same order at the start of the file.

Copied code is part of the game file, so pattern and regex patches on it can match it. Appended code can't follow a top-level `return` at the file's end. Most of the game's smaller files end in one (`return Pause`).

Template: [`module`](#starting-from-a-template).

## Wrapping a game function

Wrapping a game function from your module is often cleaner than patching its lines: keep the original and call it.

```lua
local original = floatyText            -- a game function: floatyText(dude, text)
function floatyText(dude, text)
  print("[Example Mod] " .. tostring(text))
  return original(dude, text)          -- always call the original
end
```

A module loaded after `require "includes/directives"` can do this at its top level.

This works for global functions. Many of the game's files keep their functions in a table. Wrap the field of that table, such as `ClassicRepairs.update`. When the table has no global name, get it with `require`: `require("includes/trenchUI").button`. A function a file declares `local` can only be patched.

| Patch the lines when | Wrap the function when |
|---|---|
| The change is inside a long function. | You act before or after the whole function, or change its arguments or result. |
| You need the function's local variables. | You only need its arguments and globals. |

A wrapper that skips the original silently disables every wrapper other mods set before it, and the launcher flags it ([Code checks](#code-checks)).

QuarterMaster wraps some game functions itself:

- With any mod: `updateProfile` (the save check), `drawState1` (its menu page), and `weaponFiring` and `infantryVsInfantry` (a fix for machine gunners without a target).
- With a faction active: those its file needs of `weaponCreator`, `specClick`, `newProfile`, the name functions and the spawners.
- For its tables, modules and events: the functions they work through, such as a weapon pool's function once `[pools]` edits it, or the ones buffs, ordnance and skills use.

If you replace one, QuarterMaster wraps your version again when `love.load` ends, or within a second if you replace it later. Its features keep working whether or not you call the original, and its part runs once per call.

Game files: `includes/mnb2.lua` (`floatyText`).

Template: [`module`](#starting-from-a-template).

## Code recipes

Each recipe runs as is from a file loaded as in [Module patches](#module-patches), and the template [`code-recipes`](#starting-from-a-template) holds them all. Related code elsewhere:

| You want to | See |
|---|---|
| Run code every frame | [Module patches](#module-patches), step 3 |
| Change a game function in one mode only | [Game modes](#changing-one-mode-only) (template `game-modes`) |
| Keep a mod's values in the save | [`QM.Save`](#mod-data-in-the-save-qmsave) (template `mod-save`) |
| React to kills, waves and the battle's end | [`QM.Events`](#game-events-qmevents) (template `events`) |
| Work with another mod's code | [Working with other mods](#working-with-other-mods) (template `other-mods`) |

### Change a number in a game line

In Classic, `player.deployTimer` rises by one a second (three in Rush). A wave comes when it passes 60 plus one per German still fighting. After each wave the timer resets to 50 before wave 5, 40 before wave 10, 30 before wave 20, a random 1 to 30 before wave 30, and 0 from then on. Without Germans left on the field, the waits grow from about 10 seconds to 60.

This patch makes each wait 5 seconds shorter (about 2 in Rush). The same line runs Trench mode's clock, so 55 applies only outside Trench mode:

```toml
# Each of Classic's waits between waves 5 seconds shorter; Trench mode's clock,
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

Find the line in the [game dump](#debug-mode) first and count its matches: `times` warns if the count changes in a later game version. Then check what else the line controls and what feeds it. Here that is:

- Trench mode's clock.
- The tactical point each wave brings. Shorter waits also pay faster.
- The reset. A limit of 50 or less could send a wave every second until wave 5.

Game files: `includes/urb_engine.lua` (`buttonUpdate`, `totalAxis`).

### Code on a timer

[`QM.Events.after`](#game-events-qmevents) runs a function after some seconds of battle. Its clock stops while the game is paused, and timers still waiting at the battle's end are dropped. To repeat, the function sets its timer again. Needs `events` in [`qm_features`](#feature-gates-min_qm-and-qm_features).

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

`anounceStuff(text)` is the game's fading message in the middle of the battle screen.

Game files: `includes/mnb2.lua` (`anounceStuff`).

### Draw on the battle screen

The game draws a battle in `drawState0` (`includes/drawFiles.lua`), shifted by the camera. Draw a map point at its own `x`, `y`, and a screen point at `x + player.screenx`, `y + player.screeny`. The screen is 1280 by 720.

Wrap `drawState0` to draw over everything there, bars and battle menus included. The pause menu and Mazocore's sector bar and command tray are drawn later, on top:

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

- To draw over the map and soldiers but under the bars and menus, call your code from a pattern patch on `displayMousePromptIcons()` in `includes/drawFiles.lua` (`position = "before"`, `times = 1`). That call comes after the map, soldiers, explosions and weather, and before the faces, bottom bar and hover text.
- Reset the color to white (`setColor(1, 1, 1, 1)`) afterwards, or what is drawn next is tinted.
- `QM.Camera.on_screen` and `on_map` do this without the wrapper or the offsets, and `QM.Camera.button` does the button of the next recipe ([An interface that keeps its place](#an-interface-that-keeps-its-place)).

Game files: `main.lua` (`love.draw`), `includes/drawFiles.lua` (`drawState0`, `displayMousePromptIcons`), `conf.lua`.

### A button in the battle

[`QM.Hud.button`](#buttons-qmhudbutton) does all of this for you, with the picture, a price and a key. By hand, a button is a box the game watches for clicks: `Button.new(x, y, width, height, label, status, hoverable, tooltip)` ([Game reference](#game-reference)). In a battle `buttonEngine` rebuilds the list of buttons every 0.05 seconds. Add yours back each time, at the box you draw:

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

- A click calls the global function named after the label plus `Button`, here `example_mod_sandbagsButton()` ([A click on the map after a button](#a-click-on-the-map-after-a-button)).
- With `hoverable` `true`, the tooltip shows by the mouse over the button.
- Start labels with your mod id. A label containing `troop_`, `veh_`, `icon_`, `skill_` or another word in [Game reference](#game-reference) goes to the game's own code. One containing `mnb2` shows other hover text.
- Draw the button's picture yourself, as in the previous recipe.

Game files: `includes/urb_engine.lua` (`Button.new`, `buttonEngine`).

### Charge for a button

Classic's buttons cost tactical points (`player.tp`). Yours can check and take them, or refuse with the game's own line and sound. The Campaign and Mazocore have no tactical points, so there the button is free:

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

The next recipe calls it as the sandbags go down. In the Campaign, a [commander resource](#resources) such as command points does this job: `QM.Resources.can`, `spend` and `give`.

Game files: `includes/mnb2.lua` (`noTp`).

### A click on the map after a button

A button that needs a spot sets `mousePrompt` to a number. The next click then goes to that number's code instead of moving the squad. The game uses 1 to 109 and QuarterMaster 9001 and up, so pick a number between them:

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
  if button == 2 or player.gameState ~= 0 then
    mousePrompt = 0                       -- a right click, or one in the menus, puts the button away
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

`main.lua` defines `love.mousereleased` after the modules load, so a wrapper set when yours loads would be overwritten. A patch calls the module instead:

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

- `mousePromptLock = 1` keeps the button's own click from counting as the spot. Set again on the spot's click, it keeps the game from also moving the squad there. The game resets it to 0 after every click.
- `x`, `y` are screen coordinates: add `player.screenx` and `player.screeny` for the map.
- A release within 25 pixels of the press (`selectionX`, `selectionY`) is a click; farther away, it ends a selection drag.
- The number stays set when the player leaves the battle, so check `player.gameState`. Without the check, the first click in the menus would count as the spot. Backspace sets it back to 0.
- `QM.Map.place` needs `placed_objects` in `qm_features` ([Map objects](#map-objects)).

Game files: `main.lua` (`love.mousepressed`, `love.mousereleased`), `includes/urb_engine.lua` (`distanceCheck`).

### Spawn soldiers and vehicles

Spawn through QuarterMaster's modules so factions and other mods' settings apply. `wave_start` needs `events` in `qm_features`:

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
| [`QM.Vehicles.spawn(tag, x, y)`](#vehicles-qmvehicles) | A vehicle of either side, by tag. Needs `vehicles`. |
| [`QM.Waves.spawn(entry, x, y)`](#the-enemys-waves-qmwaves) | Enemy soldiers and vehicles as a `[[waves]]` entry lists them. Needs `wave_tables`. |
| [`QM.Abilities.reinforce(reinforce, x, y)`](#commander-abilities-qmabilities) | Player-side soldiers led by the AI, as an ability's `reinforce` lists them. Needs `abilities`. |
| [`QM.Civilians.spawn(x, y)`](#civilians-qmcivilians) | A civilian from a mod's civilian group. Needs `civilians`. |

Without `x`, `y`, the soldiers of `QM.Waves.spawn` are spread over the map in the Campaign. In the other modes they come where the enemy enters. Its vehicles come where the game puts them.

`QM.Abilities.reinforce` uses `x`, `y` only when its table has `at = "click"`.

### Go through the soldiers

`player.deployedTroops` holds every soldier on the field, both sides. The player's have `playerControlled` at 1. Trench mode has none of those: its Allied soldiers have 0. Men who are down or dead stay in the list for a while, with 10 health or less. `player.deployedVehicles` holds the vehicles.

When you change a field, the game uses the new value from then on. [Game reference](#game-reference) lists the fields. The example needs `events` in `qm_features`:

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

`floatyText(soldier, text)` puts a line over a soldier when the game's Floating text option is on.

Game files: `includes/urb_engine.lua` (`player.deployedTroops`, `player.deployedVehicles`), `includes/mnb2.lua` (`floatyText`).

Template: [`code-recipes`](#starting-from-a-template).

## The `QM` modules

Each module is described on the page for what it changes:

| Module | Page |
|---|---|
| [`QM.Language`](#other-languages-languages) | [Replacing art and sound](#replacing-art-and-sound-assets) (the language in use) |
| [`QM.Sprites`](#qmsprites), `QM.Strings` | [Replacing art and sound](#replacing-art-and-sound-assets) (image sizes and places), [The `qm` Lua module](#the-qm-lua-module) (text written into the code) |
| [`QM.Sounds`](#qmsounds) | [Replacing art and sound](#replacing-art-and-sound-assets): sound lines, and playing a line or a game sound |
| `QM.Where` | [Game data](#game-data-qmtoml): where in the Campaign |
| [`QM.Mode`](#a-mode-in-lua-qmmode) | [Making a game mode](#making-a-game-mode); [Game modes](#telling-the-modes-apart): the mode by name |
| [`QM.Buffs`](#buffs-qmbuffs), [`QM.Perks`](#perks-qmperks) | [Buffs and perks](#buffs-and-perks) |
| [`QM.Skills`](#class-skills-qmskills) | [Classes and skills](#classes-and-skills) |
| [`QM.Abilities`](#commander-abilities-qmabilities) | [Commander abilities](#commander-abilities) |
| [`QM.Resources`](#resources-qmresources) | [Resources](#resources): batteries, stamina, command points |
| [`QM.TP`](#classics-tp-qmtp) | [Resources](#resources): Classic's TP and its cap |
| [`QM.Weapons`](#weapon-behaviour-qmweapons) | [Weapon behaviour](#weapon-behaviour) |
| [`QM.Pools`](#pools-qmpools) | [Loot and weapon pools](#loot-and-weapon-pools) |
| [`QM.Ordnance`](#ordnance-qmordnance), `QM.Explosions`, `QM.Air` | [Ordnance](#ordnance), [Fire support](#fire-support), [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) |
| [`QM.Vehicles`](#vehicles-qmvehicles) | [Vehicle numbers](#vehicle-numbers), [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), [Vehicle wrecks and debris](#vehicle-wrecks-and-debris) |
| [`QM.Waves`](#the-enemys-waves-qmwaves), `QM.Campaign` | [Campaign maps and waves](#campaign-maps-and-waves): the enemy's soldiers; the Campaign's maps and [length](#the-wars-length-length-and-days) |
| [`QM.Conditions`](#battle-conditions-qmconditions) | [Battle conditions](#battle-conditions) |
| [`QM.Objectives`](#objectives-qmobjectives) | [Objectives](#objectives) |
| [`QM.Scenes`](#from-lua-qmscenes) | [Scenes](#scenes): places between battles, talks, panels |
| [`QM.Maps`](#map-types-qmmaps) | [Map types](#map-types) |
| [`QM.Map`](#map-objects-qmmap), [`QM.Fire`](#fire-qmfire) | [Map objects](#map-objects), and fires and flame |
| [`QM.Structures`](#structures-qmstructures) | [Structures](#structures): walls, windows and cover |
| [`QM.Camera`](#camera-and-taller-maps) | [Camera and taller maps](#camera-and-taller-maps): zoom, screen and map positions, drawing and buttons |
| [`QM.Obstacles`](#obstacles-qmobstacles) | [Obstacles](#obstacles): things soldiers walk round |
| [`QM.Hud`](#the-battles-screen-from-lua-qmhud) | [Battle screen](#battle-screen): the game's interface hidden, and buttons, portraits, panels and clicks of your own |
| [`QM.Particles`](#particles-qmparticles), [`QM.Decals`](#decals-qmdecals), [`QM.Draw`](#drawing-the-games-layers-qmdraw) | [Particles and decals](#particles-and-decals): your own, and the game's drawing layers |
| [`QM.Zones`, `QM.Spawns`](#zones-and-spawns-qmzones-and-qmspawns) | [Zones and spawns](#zones-and-spawns): ground to hold, where the enemy comes from |
| [`QM.Civilians`](#civilians-qmcivilians) | [Civilians](#civilians) |
| [`QM.Art`](#unit-art-qmart) | [Faction art and sound](#faction-art-and-sound): unit looks and held launchers |
| [`QM.Crews`](#crews-who-leave-their-vehicles-qmcrews) | [Faction art and sound](#faction-art-and-sound): crews who leave their vehicles |
| [`QM.Events`](#game-events-qmevents), [`QM.Save`](#mod-data-in-the-save-qmsave), [`QM.Debrief`](#lines-after-a-battle-qmdebrief), [`QM.Ribbons`](#ribbons-qmribbons), [`QM.AI`](#the-ai-hook-qmai), [`QM.Damage`](#wounds-qmdamage) | [Events, saves and the AI](#events-saves-and-the-ai), with lines after a battle, ribbons and wounds |
| [`QM.Menu`](#qmmenu-functions), [`QM.Input`](#qminput-functions), [`QM.Page`](#qmmenu-functions) | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml); `QM.Page` opens QuarterMaster's own page |
| [`QM.UI`](#the-games-menu-pages-qmui) | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml): the game's menu pages, and drawing helpers |
| [`QM.Bodies`](#a-soldiers-size-bodies-and-qmbodies) | [Events, saves and the AI](#events-saves-and-the-ai): a soldier's size for shots, blasts, cover and clicks |
| [`QM.Soldiers`](#a-soldiers-numbers-soldiers-and-qmsoldiers) | [Events, saves and the AI](#events-saves-and-the-ai): what a unit's soldiers are made with |
| [`QM.Files`](#files-of-a-mod-qmfiles) | [Adding your own Lua files](#adding-your-own-lua-files): the mods in the game and their files |
| [`QM.Log`, `QM.Check`](#qmlog-and-qmcheck) | [The `qm` Lua module](#the-qm-lua-module): warnings for the log, and a check of the names your mod uses |

Every module exists when your module loads, before `love.load`. The one exception is a `load_now` module with `before = "main.lua"`, which runs too early for them.

- Calls that define or change something can run at the top of your file, and hold for every later battle: `define`, `register`, `edit`, `on`, and most `set` and `add`.
- Calls that act on a battle need one running: `give`, `spawn`, `place`, `near`, a soldier's or vehicle's table, `QM.Obstacles.add`, `QM.Decals.add`, `QM.Zones.set` and `QM.Resources.set`. Make them from battle events (`battle_start`, `wave_start`, a kill) or a battle button. Elsewhere, keybinds and `game_loaded` handlers included, check `player.gameState == 0` first.
- `QM.Save.set` needs only a loaded game.

---

# Events, saves and the AI

The `QM` modules on this page work from a [module](#module-patches)'s Lua, with no patch.

## Game events: `QM.Events`

QuarterMaster calls a module's handlers when their events happen:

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

Every event needs `events` in `qm_features`. Some need a second feature, which is named with them.

**Battles and saves**

| Event | Happens when | The handler gets |
|---|---|---|
| `battle_start` | A battle or mission begins, or one left earlier goes on. `player.missionTime` is 0 only for a new one. A [scene's](#map-scenes) map doesn't count as one. | nothing |
| `map_built` | A Campaign battle's map is built, before its `battle_start`. Needs `campaign_maps` in `qm_features`. | the builder or [map type](#map-types-map_types) (`nil` when the game chose), and the step |
| `map_type_built` | A [map type](#map-types-map_types) is built, in Classic, Trench mode or the Campaign. Needs `map_types` in `qm_features`. | its id (`<mod id>:<key>`) and the seed |
| `wave_start` | A new wave starts. | the wave number |
| `condition_start` | A Campaign battle starts or goes on: once for each of its battle conditions. Needs `conditions` in `qm_features`. | the condition (a game condition's name or a new one's id) and its number |
| `condition_end` | A battle condition ends while its battle goes on, by [`QM.Conditions.set`](#other-conditions-while-a-battle-runs-qmconditionsset). Needs `change_conditions` in `qm_features`. | the same |
| `zone_taken` | A [zone](#zones-and-spawns) changes hands. Needs `zones` in `qm_features`. | its id, the side that has it now (`"axis"`, `"allied"` or `nil`) and the one that had it |
| `zone_retake` | Soldiers set off to win back a [zone](#zones-and-spawns) with `retake`. Needs `ai_orders` in `qm_features`. | its id, their side, and how many |
| `zone_spawned` | A [spawn zone](#zones-and-spawns) sent a group. Needs `spawn_zones` in `qm_features`. | its id, the soldiers and the vehicles |
| `objective_met`, `objective_failed` | An [objective](#objectives-qmobjectives) is met or failed. Needs `objectives` in `qm_features`. | its id (the condition's) and its kind |
| `battle_won` | A battle ends in a win, before `battle_end`. | how: `"advanced"` (the Campaign: the squad reached the map's end) or `"held"` (Trench mode: 10 soldiers reached the victory line). In a [mod's own mode](#a-mode-in-lua-qmmode), the result's `why` |
| `battle_lost` | A battle ends in a loss, before `battle_end`. | how: `"retreated"` (the Campaign and Mazocore), `"overrun"` (Classic: 10 enemies crossed your line, or you withdrew from a Trench battle) or `"squad_lost"` (any other loss). In a [mod's own mode](#a-mode-in-lua-qmmode), the result's `why` |
| `battle_end` | The game is back in its menus after a battle. | nothing |
| `mode_opened`, `mode_closed` | A [mod's own mode](#making-a-game-mode) is opened, and left for the main menu. Needs `game_modes` in `qm_features`. | its id |
| `mode_result` | A battle of a mod's own mode ended, after `battle_end` and before what follows it. | [the result](#a-mode-in-lua-qmmode) |
| `scene_opened` | A [scene](#scenes) comes on the screen. Needs `scenes` in `qm_features`. | its id (`<mod id>:<key>`) and how: `kind` (`"open"`, `"back"`, `"load"` or `"battle"`), `from`, `given`, `result` |
| `scene_closed`, `scene_fight`, `scene_calm` | A scene is gone; it turns into a fight; the fight is over. Needs `scenes` in `qm_features`. | its id |
| `world_moved` | Mazocore moved its world back, as it does each time the squad has come far enough. Every `x` is this much less than a frame ago. | how many pixels |
| `game_saved` | The game wrote a save file. | its name: `saveMNB3.lua` (the Campaign), `saveMNB2.lua` (Classic and Trench mode), `saveMazocore.lua`, or `saveMode_<mod id>.<mode id>.lua` for a [mod's own mode](#the-modes-save) |
| `game_loaded` | The game read a save into play. | its name, as for `game_saved` |

`battle_won` and `battle_lost` need `combat_events` in `qm_features`.

**When a map is built.** After a win `map_built` comes twice: as the battle ends, and again as the next one starts. The second map is the one that is played.

**Open objectives.** An objective still open is decided when a Campaign battle is won. A battle lost or left sends neither `objective_met` nor `objective_failed` for it.

**When the world moves.** On `world_moved`, take the pixels off the positions your mod keeps. The game moves what stands on its own lists, and QuarterMaster moves what is its own.

**When a save is loaded.** `game_loaded` comes:

- when the game starts
- on going into Classic, Trench mode or a saved Mazocore run
- on the way back to the menus from Classic or Trench mode
- when a Campaign battle is left

Every soldier and vehicle is a new table then, so look up again those your mod keeps. A new profile sends no `game_loaded`. Nor does a save the game reads only to show, as for the records or the Trench menu's look at the Campaign.

**Soldiers**

| Event | Happens when | The handler gets |
|---|---|---|
| `soldier_killed` | A soldier of either side dies. | the soldier, the killer and the weapon ([below](#kills-promotions-and-battle-results)) |
| `promoted` | The player spends a soldier's promotion on his next rank (not on a skill or a perk). | the soldier and the new rank |
| `skill_level` | The player gives a soldier his next skill level, past the game's third too. | the soldier and his new level |
| `perk_gained` | A soldier gains a perk, at a promotion or from `QM.Perks.give`. Needs `perks` in `qm_features`. | the soldier, the perk (a game perk's name or a new perk's id) and its number |
| `soldier_fired` | A soldier fires at a soldier or a vehicle, once per shot, a volley's included. Needs `combat_events` or `era_weapons` in `qm_features`. | the soldier, his target, whether it hit (`nil` when that is not known, see below), and the target's x and y |
| `ai_mood` | A soldier or vehicle with a [plan](#plans-and-patrols) meets the enemy, goes to look, falls back or calms down. Needs `ai_orders` in `qm_features`. | the soldier or vehicle, its mood now and the one before: `"calm"`, `"searching"`, `"fighting"` or `"falling_back"` |
| `ai_step`, `ai_plan_done` | A plan comes to an `event` step; a plan is done. Needs `ai_orders` in `qm_features`. | the soldier or vehicle; for `ai_step`, the step's name |
| `crew_bailed_out` | A crewman has left his vehicle ([crews](#crews-who-leave-their-vehicles-qmcrews)), on the next frame. Needs `crews` in `qm_features`. | the soldier and the vehicle he left |
| `soldier_spawned` | A soldier of either side is made, once the code that made him has finished with him. Needs `soldier_events` in `qm_features`. | the soldier and his kind: `"soldier"`, `"crew"` or `"corpse"` |

`soldier_killed`, `promoted` and `skill_level` need `combat_events` in `qm_features`.

**Whether a shot hit.** `soldier_fired` gives `nil` for a shot at a vehicle, where the game rolls the hit later. It also gives `nil` for a shot that leaves as [ordnance](#weapon-behaviour-weapon_kinds) (`fires`).

**A new soldier.** `soldier_spawned` comes once for each soldier, from the game or from a mod. His unit, class and weapon are set by then, so a handler can change his numbers, add more soldiers beside him or take him off the map. A soldier a handler adds gets his own event in the next frame.

- `"crew"` is a man out of a vehicle that was hit, one of a gun's crew, or a reinforcement of the crew class. `"corpse"` is a body the game lays down.
- The soldiers a battle begins with come just before its `battle_start`. A new career's squad comes while the game is in its menus.
- The soldiers of a save that is read in are not new, nor are those already there when the first handler starts listening.
- Each soldier is marked `qmSpawned`, which the save keeps.

```lua
-- Every Axis soldier made from now on is a little tougher; bodies and crews stay as they are.
QM.Events.on("soldier_spawned", function(soldier, kind)
  if soldier.faction == "axis" and kind == "soldier" then
    soldier.health = soldier.health + 10
    soldier.maxHealth = soldier.maxHealth + 10
  end
end, "example_mod")
```

**Vehicles**

| Event | Happens when | The handler gets |
|---|---|---|
| `vehicle_spawned` | A vehicle of either side spawns, once [`QM.Vehicles`](#vehicles-qmvehicles) has set its numbers. Needs `vehicles` in `qm_features`. | the vehicle's table (`tag`, `faction`, `health`, `x`, `y` ...) |
| `vehicle_fired` | A vehicle fires its main gun, hit or miss. Needs `vehicle_shots` (or `vehicle_overlays`) in `qm_features`. | the vehicle and its target (a soldier or vehicle) |
| `turret_fired` | A gun on one of a vehicle's [turrets](#turrets-on-a-vehicle) fires. Needs `vehicle_turrets` in `qm_features`. | the vehicle, the turret's `id`, and its target |
| `vehicle_destroyed` | A vehicle of either side is destroyed. | the vehicle, the killer and the weapon |

`vehicle_destroyed` needs `combat_events` in `qm_features`.

**Ordnance**

| Event | Happens when | The handler gets |
|---|---|---|
| `ordnance_fired` | [Ordnance](#ordnance-qmordnance) is thrown, fired or called in: once for each mortar round, once for a whole call-in. | its id and the soldier (`nil` for a call-in nobody made); for a call-in, also `"allied"` or `"axis"` |
| `ordnance_blast` | A thrown or rifle grenade, a launcher round, a drone, or a drone's dropped grenade goes off. | its id, x and y |
| `explosion` | An explosion from `[[explosions]]` or `QM.Explosions` goes off, an ordnance's included. | its id, x and y |
| `ordnance_downed` | A [drone](#drones-loiter) or an [aircraft](#aircraft-that-land-lands) is shot down. | its id, x, y, and whose it was (`"allied"` or `"axis"`) |
| `ordnance_delivered` | An [aircraft](#aircraft-that-land-lands) delivers its soldiers, crates and healing at its spot. Needs `aircraft_ordnance` in `qm_features`. | its id, x, y, and whose it is |

Ordnance that a vehicle fires sends no `ordnance_fired`: it sends `vehicle_fired` or `turret_fired`.

**Civilians and the map**

| Event | Happens when | The handler gets |
|---|---|---|
| `civilian_hit` | A [civilian](#civilians-civilians) is hit. | the civilian, the soldier or vehicle that hit it (`nil` if none), and the damage |
| `civilian_killed` | A civilian dies. | the civilian, the killer (`nil` if none), and how: `"shot"`, `"explosion"` or `"fire"` |
| `civilian_revealed` | A hidden fighter shows himself. | the civilian and the enemy soldier he became |
| `structures_changed` | The [structures' zones](#structures-qmstructures) were matched to the map: as a battle starts or goes on, and again after a building is put down, fortified or destroyed. Needs `structures` in `qm_features`. | the count `QM.Structures.changed()` returns |

The civilian events need `civilians` in `qm_features`.

**[Modes](#game-modes).**

- The Campaign, Mazocore and Trench mode have no waves, so no `wave_start`.
- `promoted`, `skill_level` and a promotion's `perk_gained` come in the Campaign and Mazocore only.
- Mazocore sends `"squad_lost"` when the squad dies and `"retreated"` when it walks back to the left end of the ground. Reaching the end of its map sends `battle_end` alone.
- In Classic only Trench mode can be won. The other modes end in `"squad_lost"` when the squad dies, or `"overrun"` when 10 enemies cross your line. Withdrawing from a Trench battle is `"overrun"` too.
- Leaving a battle to resume it later sends no result. `battle_end` comes as it is left and `battle_start` as it goes on. Abandoning a Trench battle from its menu sends nothing more.

**After a battle in Classic.** Outside Trench mode the game goes back to the Campaign's save right after `battle_lost` and `battle_end`. In both, `player` is still the battle's. When you leave a battle to resume it later, `battle_end` comes with the Campaign's `player`.

| Function | Does |
|---|---|
| `QM.Events.on(name, handler, owner)` | Calls `handler` with the values above each time the event happens. `owner` (usually your mod id) names it in the log. Without one, its file and line do. Returns an id. |
| `QM.Events.off(id)` | Stops a handler or cancels an `after`. True when there was one. |
| `QM.Events.emit(name, ...)` | Sends an event to every handler of `name`. Name your own events `<mod_id>:<event>`, such as `example_mod:supply_drop`, so other mods can answer them. |
| `QM.Events.after(seconds, fn, owner)` | Calls `fn` once, when the battle has gone on `seconds` more, or `seconds` into the next battle when called between battles. Returns an id. |

**Later in the battle.** `QM.Events.after` counts the battle's clock (`player.missionTime`) in whole seconds. The clock stops while the game is paused. `fn` runs protected, as handlers do.

A timer still waiting when the battle ends or is left is dropped and never saved. Set it up from `battle_start`, which comes again when the battle goes on. A timer set between battles counts from the next battle's start.

This brings a half-track two minutes into each battle, and only once when the battle is left and resumed:

```lua
QM.Events.on("battle_start", function()
  local left = 120 - player.missionTime   -- a resumed battle has seconds behind it
  if left > 0 then
    QM.Events.after(left, function()
      spawnHalfTrack()
    end, "example_mod")
  end
end, "example_mod")
```

Handlers run protected: an error is logged with its owner and the rest carries on. Three failures in a row remove the handler. QuarterMaster checks for battles, waves, loads and new soldiers once a frame, so those handlers run on the next frame, before the game's update. Needs `events` in `qm_features`.

Game files: `main.lua` (`love.update`), `includes/mnb2.lua` (`spawnMNB2Wave`), `includes/urb_engine.lua` (`buttonUpdate`, `postMissionAdmin`).

Template: [`events`](#starting-from-a-template).

### Ordnance, civilians and the map

The ordnance events report QuarterMaster's [ordnance](#ordnance-qmordnance) only. Mortars, artillery, air strikes and supply drops send no `ordnance_blast`. When their explosion is one of your own, listen for `explosion`. The civilian events need [civilians](#civilians) on the map.

Here each blast is logged, and a civilian killed by your side is announced:

```lua
-- Ordnance and civilians: where a mod's grenades, launcher rounds and drones go off (mortars,
-- artillery, air strikes and supply drops send no ordnance_blast), and a line on the screen
-- when an Allied soldier or vehicle kills a civilian.
QM.Events.on("ordnance_blast", function(id, x, y)
  print("[Example Mod] " .. id .. " went off at " .. math.floor(x) .. ", " .. math.floor(y))
end, "example_mod")

QM.Events.on("civilian_killed", function(civilian, killer, how)
  if killer and killer.faction == "allied" then
    anounceStuff("A CIVILIAN WAS KILLED (" .. how .. ")")
  end
end, "example_mod")
```

Game files: `includes/particlesSystem.lua` (`particleUpdate`, `updateParticle`), `includes/urb_engine.lua` (`createExplosion`), `includes/mnb2.lua` (`anounceStuff`).

### Kills, promotions and battle results

This tallies the battle's kills by weapon and prints them when the battle is won:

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

The killer is the soldier or vehicle that did the last damage, or `nil` when none did (a mine, fire on the ground). The weapon is one of these:

| Weapon | Meaning |
|---|---|
| a weapon tag, such as `"m1"` | The killer's gun. |
| an ordnance id, such as `"example_mod:shell"` | [Ordnance](#ordnance-qmordnance) that QuarterMaster set off. |
| `"explosion"` | Any other explosion (grenade, shell, mine, a vehicle blowing up). The killer is whoever set it off, when the game knows. |
| `"vehicle_gun"` | A vehicle's machine gun, or a vehicle's or gun's solid shot on a vehicle. The killer is the vehicle or gun. |
| `"melee"` | Hand to hand. |
| `"bleed"` | A wound bled out; the killer made the wound. |
| `"fire"` | Burned, or stood in fire. |
| what a mod gave | The `weapon` or `kind` of [`QM.Damage.deal` or `kill`](#wounds-qmdamage); `"aura"` is a buff's `damage_per_second`. |
| `nil` | Any other cause in the game's code. |

Each death is reported once, with the last hit's killer and weapon.

A soldier who goes down (10 health or less) is not dead yet: the event comes if he dies. A soldier who boards a vehicle or leaves at the map's edge is not reported. A crew member killed inside a vehicle is reported, as is the body the game puts down for crew it has no soldier for.

QuarterMaster wraps the game's damage functions only once a mod listens for `soldier_killed`, `vehicle_destroyed`, `promoted`, `skill_level`, `battle_won` or `battle_lost`, or uses [`QM.Damage`](#wounds-qmdamage). Needs `combat_events` in `qm_features`.

Game files: `includes/urb_engine.lua` (`death`, `soldierHit`, `cqc`, `postMissionAdmin`).

## Mod data in the save: `QM.Save`

`QM.Save` keeps a mod's own values in the save being played, across battles and loads. This counts the Axis soldiers your side kills and records the wins:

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
  print("[Example Mod] kills in this save so far: " .. (QM.Save.get("example_mod", "kills") or 0))
end, "example_mod")

return ExampleMod
```

| Function | Does |
|---|---|
| `QM.Save.get(mod_id, key)` | The value, or `nil`. A table comes back as a copy: change it, then `set` it again. |
| `QM.Save.set(mod_id, key, value)` | Keeps the value; `nil` removes the key. Returns false, with a line in the log, when no save is loaded yet. That is so while the mod's file first runs. |
| `QM.Save.all(mod_id)` | A copy of all the mod's keys and values. |
| `QM.Save.clear(mod_id)` | Removes all of them. |

- The first value is your mod.json `id` (lowercase letters, digits, `_`, `-`), which the launcher shows as the values' owner.
- Values are numbers, strings, booleans, and tables of them with string or number keys, up to 16 deep. Anything else (a function, a table holding itself, another key type) is an error naming the key.
- A value enters the game's save table at once and reaches the disk at the next save. What a `battle_won` or `battle_lost` handler sets goes in the save after the one the battle's end made. After a Classic battle outside Trench mode, what `battle_lost` and `battle_end` set is in that save already.
- Each slot has three saves with values of their own: the Campaign's, one for Classic and Trench mode, and Mazocore's. `QM.Save` works on the one in `player`. A [mod's own mode](#the-modes-save) has a save of its own too, and with it values of its own.
- Resetting the Campaign in the game removes its values, and resetting both profiles removes the Campaign's and Classic's. So does the quick reset with R. Resetting Classic alone removes Classic's values. A new Mazocore run starts without any.
- A turned-off mod's values stay in the save, ignored by the game. The launcher's Saves screen lists those in the slot's Campaign, Classic and Mazocore saves together, in the slot's dossier under Mod data. A player can remove them there, after a backup. Once no profile on the slot loads the mod, Clean up offers them too.

Needs `mod_save` in `qm_features`. The example also needs `events` and `combat_events`.

Game files: `main.lua` (`love.load`, `love.quit`), `includes/profileStore.lua` (`Store.load`, `Store.save`), `includes/mnb2.lua` (`postMNB2Mission`).

Template: [`mod-save`](#starting-from-a-template).

### One store for a whole slot: `QM.Save.shared`

`QM.Save` belongs to the profile being played. What should be the same everywhere on a save slot, such as medals, records, unlocks or a mod's own settings, goes in the mod's shared store:

```lua
-- The wins of every mode and profile on this save slot, counted together.
QM.Events.on("battle_won", function()
  local slot = QM.Save.shared("example_mod")
  slot.set("wins", (slot.get("wins") or 0) + 1)
end, "example_mod")
```

`QM.Save.shared(mod_id)` returns the store. Its functions are those of `QM.Save` without the mod's id:

| Function | Does |
|---|---|
| `get(key)` | The value, or `nil`; a table as a copy. |
| `set(key, value)` | Keeps the value and writes the store at once; `nil` removes the key. `false`, with a line in the log, when it could not be written: the value stays for this session and goes along with the next change. |
| `all()`, `clear()` | A copy of everything; removes everything. |

- The Campaign, Classic, Trench mode, Mazocore and every mod's mode see the same store, and so does the main menu. Resetting a career leaves it alone.
- It takes the same values as `QM.Save`. Each change writes the file, so `set` a result once, not every frame. Setting what is there already writes nothing.
- The file is `saveMode_<mod id>.qm.shared.lua` beside the saves. The launcher keeps it with the slot and in its backups. The copy before the last write stays beside it (`.prev`) and is read when the file is damaged or missing.
- Two games open on one slot keep each other's keys; for the same key, the later write counts.
- It isn't listed under Mod data on the launcher's Saves screen.

Needs `shared_save` and `mod_save` in `qm_features`.

## Lines after a battle: `QM.Debrief`

A mod's own lines on the screens after a battle in the Campaign, Classic and Trench mode. Mazocore's end screen shows none. This shows the slot's kill count from [`QM.Save`](#mod-data-in-the-save-qmsave):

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
| `QM.Debrief.add(owner, fn)` | Calls `fn(result)` as each screen opens; `fn` returns a line, a list of lines, or `nil`. Returns an id. |
| `QM.Debrief.remove(id)` | Stops one. |
| `QM.Debrief.lines(result)` | Returns every handler's lines in the order added, so you can check them yourself. |

What `fn` gets in `result`:

- `result.won` is true or false.
- `result.how` is the [`battle_won` or `battle_lost`](#kills-promotions-and-battle-results) reason, such as `"advanced"`, or `nil`.
- `result.screen` is `"won"`, `"lost"`, `"classic"`, `"trench"` or `"mode"`, the page of a [mod's own mode](#making-a-game-mode).
- `result.mode` is [`QM.Mode.name()`](#telling-the-modes-apart) as the battle began.

A Classic game always ends lost, with `"squad_lost"` or `"overrun"`. In Trench mode, ten men across the enemy's line win (`"held"`). Ten enemies across yours, or withdrawing, lose (`"overrun"`).

| `result.screen` | Where the lines show | Lines at most |
|---|---|---|
| `"won"` | The Campaign, under MISSION SUCCESSFUL | 3 |
| `"lost"` | The Campaign, under the tip when the squad is lost or retreats | 4 |
| `"classic"` | Classic's end screen, between the stats and the rule, in a smaller font | 2 |
| `"trench"` | Trench mode's after-action screen, in the summary, under its Return to Trench button | 3 |

All mods share this room in the order their handlers were added. Lines past it are left off.

- `fn` is called once per screen, as it opens (for Classic, as the battle ends). The battle's events come before it, so it can read the save or the mod's own counts.
- After a Classic battle the lines are asked for just after `battle_end`, while the battle's save is still in play. `QM.Save` reads that one, in `fn` as in `battle_lost` and `battle_end`. After a Trench mode battle it is the save Classic and Trench mode share.
- Lines are white with a black outline. They are centered in 900 pixels and fade with the screen. Trench mode's are centered in the summary's 500-pixel column and don't fade.
- A longer line wraps over the next, so keep lines short.
- An error in `fn` is logged as a warning, and that handler's lines are left out.

Needs `debrief_lines` in `qm_features`.

On Trench mode's after-action screen the lines come with the summary: at once after a loss, and once the reward card is chosen after a win. They don't show while cards are being chosen or compared.

Game files: `includes/drawFiles.lua` (`drawState1`), `includes/trenchDebrief.lua` (`summary`), `includes/urb_engine.lua` (`buttonUpdate`, `postMissionAdmin`).

## Ribbons: `QM.Ribbons`

A mod's own ribbons for the profile. They stand beside the game's on the career panel, and giving one brings the game's announcement:

```lua
-- A ribbon of the mod's own, given once the squad on this slot has killed 500 Axis soldiers.
QM.Ribbons.define("example_mod:five_hundred", {
  name = "Five Hundred",
  text = "500 Axis soldiers killed on one save slot.",
  image = "example_mod_five_hundred",   -- assets/sprites/example_mod_five_hundred.png, 75 by 28
})

QM.Events.on("battle_end", function()
  if (QM.Save.get("example_mod", "kills") or 0) >= 500 then
    QM.Ribbons.give("example_mod:five_hundred")   -- false, and nothing shown, once it's had
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Ribbons.define(id, t)` | Defines a ribbon: `t.name`, `t.text` (its line when the pointer is over it) and `t.image`. Make the id `<mod id>:<key>`. |
| `QM.Ribbons.give(id)` | Gives it to the profile and announces it. False when the profile has it already or no such ribbon is defined. |
| `QM.Ribbons.has(id)` | Whether the profile has it. |
| `QM.Ribbons.take(id)` | Takes it away. False when the profile didn't have it. |

- `t.image` is a game image's name, a file's path, or an image. An image in `assets/sprites/` is named after its file. Without an image the ribbon is plain gray.
- An image's name is looked up when the ribbon is shown. A mod can therefore define its ribbons in its first lines, before the game has loaded its images.
- The game's ribbons are 75 by 28 pixels. On the career panel an image of another size is scaled to fit that box and keeps its proportions. The announcement draws it at 0.7 of its own size, so a large picture shows large there.
- Ribbons stay with the profile until taken away, through a reset of the Campaign too. A reset of Classic deletes the ribbons of its own profile.
- The game passes the Classic profile's ribbons to the Campaign's after each battle and when you leave Classic, never the other way. A mod's ribbons go along.
- A Mazocore run has a save of its own that starts without any ribbons. A ribbon given during it stays there.
- `give`, `has` and `take` work on the profile in play. In `battle_lost` and `battle_end` that is the battle's, and a ribbon given there after a Classic battle passes on to the Campaign with the others.
- The save keeps each ribbon by its id, name and text, apart from the game's list of ribbons, so the save loads without QuarterMaster or the mod. A ribbon whose mod is gone shows as a plain gray one under its saved name until the mod is back.

Needs `ribbons` in `qm_features`.

Game files: `includes/urb_engine.lua` (`announceRibbon`, `hasRib`), `includes/careerMenu.lua`, `includes/profileStore.lua`, `includes/ser.lua`.

Template: [`mod-save`](#starting-from-a-template).

## The AI hook: `QM.AI`

A hook is called for each soldier or vehicle a few times a second. It can give orders that the game's AI keeps to. Here Axis snipers pick out officers and radiomen, and tanks go for the nearest Allied vehicle:

```lua
local function alive(e, least) return e.dead ~= 1 and e.health > (least or 0) end

-- Snipers: once a second, an officer or a radioman in sight, held for 20 s.
QM.AI.on({ side = "axis", class = "sniper" }, function(s)
  local now = QM.AI.order(s)
  if now and now.target then return end
  for _, e in ipairs(player.deployedTroops) do
    if e.faction == "allied" and (e.spec == "officer" or e.spec == "comms") and alive(e, 10) and los3(s, e) then   -- at 10 health he is down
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
| `QM.AI.on(filter, fn[, rate])` | Calls `fn(soldier, dt)` for each living soldier the filter picks, `rate` times a second (2). Returns a handle. |
| `QM.AI.vehicle(filter, fn[, rate])` | The same for vehicles: `fn(vehicle, dt)`. |
| `QM.AI.off(handle)` | Stops a hook. True when there was one. |
| `QM.AI.target(who, enemy)` | `who` (soldier or vehicle) fires at `enemy` (soldier or vehicle) whenever he can. `nil` clears it. Returns false when it refuses the target. |
| `QM.AI.worth(vehicle)` | True when the game's soldiers fire at the vehicle. |
| `QM.AI.move(who, x, y[, force])` | `who` goes to `x`, `y` as on the player's move order. With `force` he doesn't stop on the way. The order ends on arrival. |
| `QM.AI.on_route(fn, owner)` | Adds a route hook for moves: `fn(who, x, y)` returns the spots a `QM.AI.move` goes through first, `{ { x, y }, ... }`, or `nil`. |
| `QM.AI.hold(who[, seconds])` | `who` stays where he is and goes on fighting. Without `seconds` he stays for good. |
| `QM.AI.state(soldier, pose[, seconds])` | A soldier holds one of the game's poses. `nil` clears it. Not for vehicles. |
| `QM.AI.clear(who)` | Clears every order on `who`. |
| `QM.AI.order(who)` | The orders on `who` now: `{ target, move = { x, y, force }, hold, state }`, or `nil`. |
| `QM.AI.is_vehicle(e)` | True for a deployed vehicle. |

- **The filter** is a table, and `{}` picks everyone. Each key takes a name or a list:
  - `side`: `"allied"` or `"axis"`.
  - `unit`, for soldiers: a unit tag (`sarge`, `officer`, `jager`, `ss` ...), or `base` for plain soldiers, whose game tag is their side.
  - `class`, for soldiers: `sniper`, `gunner`, `medic`, `comms`, `officer`, `rifle` ..., or `""` before he has one.
  - `tag`, for vehicles: `sherman`, `tiger` ...
- **An unknown key** in a hook's filter is dropped, with a line in the log. `QM.AI.sight`, `QM.AI.tracks` and `QM.Bodies.set` take the soldiers' filter too, and refuse one with an unknown key.
- **Who is called:** soldiers who are down (10 health or less) are still living, so `fn` gets them too.
- **`rate` and `dt`:** a `rate` outside 0.1 to 30 is brought to the nearer limit, with a warning. `dt` is the time since the last call for that soldier or vehicle.
- **Calls are spread** over the period in 16 groups. 200 soldiers at 2 calls a second make about 13 calls every other frame at 60 fps. A failing hook is logged and called again next time.
- **Vehicles worth firing at:** `worth` is true when someone is aboard or the vehicle is an armed kind (`m10`, `greyHound`, `m20`, `halfTrack`, `flakPanzer`, `sdkfz222`). A horse cart counts only while its gunner is aboard.
- **Routes:** the first route hook that gives a route wins. When none does, `who` goes straight there. A mod that finds paths, for example around [marked areas](#groups-objects-trees-and-rocks-by-rules), adds its hook here. `QM.AI.order(who).move.route` holds the spots.
- **Moving and holding:** a move ends a hold, and a hold ends a move.
- **Poses:** a soldier fights in `idle`, `aim` and `proneAim`. He doesn't in `observe`, `call`, `analyze` and `brief`. `QM.AI.state` returns false, with a line in the log, for a pose he has no picture for: the game's Germans have none for `analyze` and `brief`.
- **A target** goes through the game's own targeting. `QM.AI.target` refuses anyone who is dead or on `who`'s own side. It also refuses a soldier who is down (10 health or less), as the game fires at none. For a soldier it also refuses a vehicle that is not `worth` firing at. A target that dies ends the order. While one is down the order waits: `who` fires at others, and at him again once he is up.
  - **A soldier on a soldier:** he prefers the target as one the player marked, and fires with his own weapon. The target has to be in his line of sight. It also has to be within his seeing distance, or spotted within 1280 px (any distance for a sniper). Until then he fights the game's pick.
  - **When he holds fire:** he doesn't fire at an enemy with one of his own side within 30 px of it, unless he is that close himself. He doesn't fire at one pinned in cover 200 px away or more. Both are the game's rules.
  - **A machine gunner** ignores marks. Once the ordered enemy is among those he finds, he fires at it alone.
  - **A soldier on a vehicle:** he aims once he stands still with it in sight. The order ends when it is no longer `worth` firing at.
  - **A vehicle** fires at an ordered target in sight on its turns, with the game's own shot, in place of its own pick. Its [overlays](#overlays-images-on-a-vehicle) that follow the target turn to it, and its [turrets](#turrets-on-a-vehicle) take it when they can.
- **Orders hold:** after each of the game's updates, a moving or holding soldier's destination and a held pose are put back. A pinned soldier still takes cover.
- **Not saved:** loading a save clears the orders, and the hooks give them again.

Needs `ai_hook` in `qm_features`.

### Plans and patrols

A plan gives orders one after another, and says what the soldier does when he meets the enemy.

```lua
-- Four men walk a triangle, look into noises, and break off when badly hurt.
QM.AI.patrol(men, { { 5000, 200 }, { 5600, 200 }, { 5300, 560 } }, { pause = 4, hear = 700, retreat = 25 })

-- A runner: there, a wait, a word to your code, and home.
QM.AI.plan(runner, {
  { move = { 6000, 300 } }, { hold = 5 }, { event = "delivered" }, { move = { 3000, 300 } },
}, { contact = "ignore" })

QM.Events.on("ai_step", function(who, name)
  if name == "delivered" then print("[Example Mod] the message is there") end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.AI.plan(who, steps[, opts])` | A soldier or vehicle does the steps in turn, once unless `loop` is set. A new plan takes the place of the old one and of every order on him. |
| `QM.AI.patrol(who, points[, opts])` | He goes from spot to spot, round and round. `who` may be a list: the first leads, the others follow, and one of them takes over when he falls. |
| `QM.AI.follow(who, leader[, opts])` | He goes where the leader goes. `opts` may set his place: `dx` pixels along the leader's way (less than 0: behind him) and `dy` pixels down the map from him. Unset, it is a place in a loose shape. `who` may be a list. With `turns = true`, `dx` is ahead of him and `dy` to his right, whichever way he goes. For a whole group use a [formation](#formations-formations-and-qmformations). |
| `QM.AI.noise(x, y, side[, reach])` | Makes a noise by `side`, heard by the other side's soldiers who listen. Without `reach` it is heard as far as each one's `hear` reaches. |
| `QM.AI.mood(who)` | `"calm"`, `"searching"`, `"fighting"`, `"falling_back"`, or `nil` with no plan. |
| `QM.AI.plan_of(who)` | The plan's table, or `nil`. |
| `QM.AI.stop(who)` | Ends the plan. |

| Step | Does |
|---|---|
| `{ move = { x, y }, force = true }` | Goes there; `force` as in `QM.AI.move`. A spot he can't get nearer to for 12 seconds is passed over. |
| `{ hold = seconds }` | Stays where he is. |
| `{ face = degrees }` | Turns: 0 is down the map, 90 left, 180 up, 270 right. Put a `hold` after it to have him stay so. |
| `{ pose = name, seconds = n }` | Holds one of the poses of `QM.AI.state`, for 3 seconds unless set. |
| `{ event = name }` | Sends `ai_step` with the name. |
| `{ fire = "hold" }` | When he fires from then on ([Holding fire](#holding-fire)). Needs `hold_fire`. |

`opts` are a [patrol's keys](#patrols-orders): `loop`, `pause`, `contact`, `calm`, `hear`, `retreat`, `morale`, `sight`, `track` and `fire`. From Lua they differ in three ways:

- `QM.AI.patrol` stops at a spot only when `pause` is set.
- `QM.AI.plan` takes no `pause`, and goes round only with `loop = "round"` or `"back"`.
- With `retreat` or `morale` he goes back to where he stood when he got the plan.

**Noises.** Explosions and soldiers' shots are noises without `QM.AI.noise`. A vehicle's machine guns are not. A shot is heard as far as the listener's `hear` reaches. A suppressed weapon's shot is heard within 150 pixels at most. A weapon with its own [`noise`](#weapon-behaviour-weapon_kinds) is heard within that distance at most.

A plan is kept in the battle's save. The events are `ai_mood`, `ai_step` and `ai_plan_done` ([their arguments](#game-events-qmevents)). Needs `ai_orders` in `qm_features`, beside `ai_hook`.

Game files: `includes/ai.lua` (`infantryUpdate`, `vehicleUpdate`, `soldierAI`), `includes/urb_engine.lua` (`los3`).

### Who sees whom: `QM.AI.on_sight`

The game asks for each pair, again and again, whether one can see the other: soldiers and vehicles, of both sides, to spot and to shoot. A sight hook answers first:

```lua
-- Smoke doesn't stop the eyes of Axis snipers.
QM.AI.on_sight(function(from, to)
  if from.faction == "axis" and from.spec == "sniper" then return "through_smoke" end
end, "example_mod")
```

| `fn(from, to)` returns | Means |
|---|---|
| `false` | `from` doesn't see `to`, whatever is between them. For a truce between two groups, return it for both ways. |
| `"through_smoke"` | Smoke doesn't hinder him. Walls, woods and hulls do. |
| `nil` | As the game has it. |

- `QM.AI.on_sight(fn, owner)` adds a hook, in place of the owner's earlier one. `QM.AI.on_sight(nil, owner)` takes it away. With several, one `false` is enough.
- `to` can be a bare spot with only `x` and `y`, when a mod asks [`QM.AI.sees`](#sight-and-tracks) about one.
- It is asked many times a second, so keep it short. One that fails is taken away, with a line in the log.
- Somebody already spotted stays marked for a moment, and he who is already aiming may still fire a last burst. Blasts and mines don't ask.
- Nothing of it is saved: add the hook when your file loads, and decide in it.

Needs `on_sight` and `ai_hook` in `qm_features`.

### Sight and tracks

In the game a soldier sees all round him. With a sight cone he sees only what is ahead, so others can pass behind him or attack from the back.

```lua
-- The enemy sees 100 degrees ahead of him. Allied soldiers leave prints for a minute.
QM.AI.sight({ side = "axis" }, { angle = 100, near = 70 })
QM.AI.tracks({ side = "allied" }, { life = 60, image = "stepBlood0" })

-- A patrol that follows them.
QM.AI.patrol(men, { { 5000, 200 }, { 5600, 500 } }, { track = true, hear = 600 })
```

| Function | Does |
|---|---|
| `QM.AI.sight(who, how)` | Sets the sight of `who`: a soldier, a list of them, or `{ side, unit, class }` for everyone like that, now and later. `how` is `true`, an angle, a table (below), or `false` for the game's own sight. |
| `QM.AI.sees(who, target)` | Whether a soldier or a vehicle can see the target, a soldier, a vehicle or a spot `{ x, y }`: inside his cone, with nothing in between, at any distance. A cone doesn't count for a target of his own side. |
| `QM.AI.sight_of(who)` | His cone, for drawing it, or `nil` when he has the game's own sight: `angle`, `near`, `alert`, `hear`, `facing` (radians on the map: 0 is right, a quarter turn is down) and `alerted`. |
| `QM.AI.tracks(who, how)` | Soldiers that `{ side, unit, class }` picks leave prints as they walk. `how` is a table (below), or `false` to end it. |
| `QM.AI.tracks_at(x, y, reach, side)` | The prints `side` left within `reach`, the freshest first. Without `side`, both sides' prints. |

Each print has `x`, `y`, `who` (the soldier's `id`), `side`, `n` (rising with each print) and `left` (seconds).

| Key of a cone | Does |
|---|---|
| `angle` | How wide he sees, in degrees, from 10 to 360 (110). |
| `near` | Pixels within which he notices anyone, behind him too (60). |
| `alert` | Seconds he looks all round after a fight, a wound, an enemy's shot nearby or any explosion nearby (8). |
| `hear` | How near that shot or explosion has to be, in pixels (500). `false`: neither rouses him. |

| Key of prints | Does |
|---|---|
| `every` | Pixels between two prints (40; 15 at least). |
| `life` | Seconds a print lasts (90). |
| `image` | An image's name. Unset, nothing is drawn. |
| `size` | The size the image is drawn at: 10, the default, is its own size. |

At most 1200 prints are kept.

- A soldier's own sight comes before a rule. Of the rules, the last one that fits him counts.
- A shot from a suppressed weapon, or one with a [`noise`](#weapon-behaviour-weapon_kinds), rouses nobody beyond its own distance, however far `hear` reaches.
- Range, cover, camouflage, night and walls count as before. A cone works for soldiers of both sides, but not for vehicles.
- A patrol with `track` that comes on the enemy's prints is `searching`. It goes from print to print the way the man went, and back to its route when they end. It fights an enemy it sees on the way as its `contact` says. In a group the leader follows the prints and the others follow him.
- Sight set on a soldier and the prints are kept in the battle's save. A new map has no prints.
- `image` needs `decals` in `qm_features`. The rest needs `ai_orders` and `ai_hook`.

Game files: `includes/urb_engine.lua` (`los2`, `los3`), `includes/ai.lua` (`infantryUpdate`).

### Holding fire

```lua
QM.AI.fire({ side = "allied" }, "hold")     -- nobody on the player's side fires
QM.AI.shoot(marksman, target)               -- but he does, once
QM.AI.fire(squad, "free")                   -- a list: as the game has them
```

| Function | Does |
|---|---|
| `QM.AI.fire(who, how)` | `who` is a soldier, a list of them, or `{ side, unit, class }` for everyone like that, now and later in this battle. `how` is `"hold"`: no shots, grenades, launchers, mortars or calls of his own accord; `"return"`: the same until he or one of his side within 200 pixels is shot at or hurt, then free until 10 seconds after the last time; `"free"`: the game's way. |
| `QM.AI.fire_of(who)` | What holds for him now. |
| `QM.AI.shoot(who[, enemy])` | One shot each now, also from those who hold their fire, at `enemy` or the nearest each can see. `who` as in a [volley](#weapon-behaviour-qmweapons). Returns how many fire. |

- It holds for the player's soldiers and the AI's, of both sides. What the player clicks (a grenade, a launcher) still goes, and so does hand-to-hand. Vehicles take no such order.
- A soldier's own word beats his plan's `fire`, and that beats a filter's; a filter told later takes away the words of those it means.
- It is kept in the battle's save and ends with the battle.

Needs `hold_fire` in `qm_features`, with `ai_orders`.

Game files: `includes/ai.lua` (`combatDecision`, `infantryVsVehicle`, `weaponFiring2`), `includes/urb_engine.lua` (`weaponFiring`).

### Formations: `[formations]` and `QM.Formations`

A pattern of places that soldiers take, turn with their leader and keep as they go. In `qm.toml`:

```toml
[formations.example_section]
spacing = 45
slots = [
  "..P..",                         # the front
  ".R.R.",
  "G.M.G",
]
roles = { P = "leader", G = "gunner", M = "medic" }   # R: anybody
```

And in Lua:

```lua
-- A section: at each wave, up to seven soldiers go on together in formation, and hold their
-- fire until they are shot at.
QM.Events.on("wave_start", function()
  local men = {}
  for _, s in ipairs(player.deployedTroops) do
    if #men < 7 and s.faction == "axis" and s.spec ~= "sniper" and alive(s) and not QM.Formations.of(s) then
      men[#men + 1] = s
    end
  end
  if #men > 2 then
    QM.Formations.form(men, "example_section", { x = men[1].x - 1200, y = men[1].y, fire = "return" })
  end
end, "example_mod")
```

| Key | Meaning |
|---|---|
| `slots` | The pattern in rows of text, the front first. A letter is a place, `.` or a space none. From Lua also a list of `{ forward, right, role }` in spacings, or a `function(n)` that returns one for `n` men. |
| `shape` | In place of `slots`, a shape for as many men as there are: `line`, `file`, `column`, `wedge`, `vee`, `echelon_left`, `echelon_right`. These are formations by those names already. |
| `roles` | A letter of `slots` to who stands there: `any` (a letter without a role), `leader`, a class, a unit, or a list of them. |
| `spacing` | Pixels between two places, or `[across, deep]` (40). |
| `overflow` | More men than places: `last_row` (further rows as the last one, the default) or `whole` (the whole pattern again, behind). |
| `obstruction` | Times what men this close take off each other's aim (1); 0 is nothing. For spacings under 20. |

With fewer men than places the leader's place is filled, then those whose role somebody has, then the rest from the front.

| Function | Does |
|---|---|
| `QM.Formations.form(men, name[, opts])` | `men` (a list) take it up, `men[1]` leading. Whatever moves him moves them: `QM.AI.move`, a plan, a patrol, the player's click. `opts`: `x`, `y` (he goes there), `facing` (degrees on the map: 0 is right, 90 down), `spacing`, `now = true` (they stand there at once), and a plan's `contact`, `calm`, `hear`, `retreat`, `morale`, `sight`, `fire`. Returns the leader. |
| `QM.Formations.places(name, who, x, y, facing[, opts])` | The spots only, `{ x, y, man }` each, for a number of men or a list. |
| `QM.Formations.of(soldier)`, `QM.Formations.leave(soldier)` | His formation (`name`, `leader`, `men`, `facing`) or `nil`; he goes his own way. |
| `QM.Formations.player(name)` | A click that sends several of the player's soldiers puts them in this formation; `nil` ends it. Kept in the save. |
| `QM.Formations.define(name, keys)` | The keys above, from Lua. |

- `formation = "wedge"` on a [`[[waves]]`](#the-enemys-waves-waves) entry, a [spawn zone](#spawn-zones-spawn_zones), or a map area's `spawns` or `garrison` has the soldiers come in it and keep it.
- The slowest sets the pace, and the leader waits for those who fall behind, 12 seconds for one who gets no nearer. A place in a fire, wire, a vehicle or an [obstacle](#obstacles-qmobstacles) is shifted to the nearest clear spot.
- When somebody falls the others close up. When the leader falls the nearest man takes over his place and his way.
- In a fight each man does what `contact` says, by himself: `hold` keeps them in place. They go back to their places after it.
- It is for soldiers, not vehicles, and kept in the battle's save.

Needs `formations` in `qm_features`, with `ai_orders`.

Game files: `includes/ai.lua` (`infantryUpdate`), `main.lua` (`love.mousereleased`).

Template: [`ai-hook`](#starting-from-a-template).

---

## Wounds: `QM.Damage`

Every wound the game is about to give a soldier on the field goes through your function first, which can lessen it, stop it or make it worse. A shot or blast can reach a soldier who is dead already, so check `soldier.dead == 1` where that matters.

```lua
-- A vest: half the damage of shots and fragments.
QM.Damage.on(function(soldier, amount, source)
  if soldier.exampleVest and (source.kind == "shot" or source.kind == "blast") then return amount / 2 end
end, "example_mod")
```

Damage of your own, given over time:

```lua
-- Poison: whoever a sniper hits loses 5 health a second for ten seconds. If he dies of it, the
-- sniper is the killer and the poison is the weapon.
local function poison(soldier, by, seconds)
  QM.Events.after(1, function()
    if soldier.dead == 1 then return end
    QM.Damage.deal(soldier, 5, { kind = "example_mod_poison", by = by })
    if seconds > 1 then poison(soldier, by, seconds - 1) end
  end, "example_mod")
end

QM.Damage.on(function(soldier, amount, source)
  if source.kind == "shot" and source.by and source.by.spec == "sniper" then poison(soldier, source.by, 10) end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Damage.on(fn, owner)` | Calls `fn(soldier, amount, source)` for each wound. The amount it returns is taken instead (`0` or `false`: nothing). Returning nothing leaves it. |
| `QM.Damage.on_vehicle(fn, owner)` | The same for [hits on vehicles](#hits-on-vehicles-qmdamageon_vehicle). |
| `QM.Damage.off(owner)` | Takes away the functions added with that `owner`, of both kinds. |
| `QM.Damage.deal(soldier, amount[, source])` | Gives a wound of your own, which goes through the same functions. Returns what he took. |
| `QM.Damage.kill(soldier[, source])` | Kills him, whatever his health. Returns `true` when he dies of it, and `false` when he lives or was dead already. |

- Several functions run in the order they were added, each with the amount the one before left. A function that fails is taken away, with a line in the log.
- After `deal`, a soldier at 10 health or less is down or dead, as after one of the game's wounds.
- `kill` asks the functions added with `QM.Damage.on` first, as for any `lethal` wound. If they let through less than his health, he loses that much and lives.
- After `deal` or `kill`, the `soldier_killed` event names `source.by` as the killer. The weapon it names is `source.weapon`, or `source.kind` without one.
- `kill` is there since 4.0.0. A mod that needs it sets [`min_qm`](#feature-gates-min_qm-and-qm_features).

| In `source` | Is |
|---|---|
| `kind` | `shot`, `vehicle_gun`, `melee`, `blast`, `mine`, `fire`, `bleed`, `wire`, `gas`, `fall`, `backblast`, `aura` (a buff's `damage_per_second`), or your own. `deal` and `kill` without one give `other`. |
| `by` | The soldier or vehicle that did it, when the game knows. In `deal` and `kill`, what you give. |
| `weapon` | The tag of its weapon, or of the explosion. In `deal` and `kill`, what you give. |
| `explosion` | A blast's entry in `player.explosions`, with its `x` and `y`. `nil` for an air burst. |
| `lethal` | `true` for a wound that kills outright, whatever his health: the middle of an explosion, an anti-tank rifle, now and then a vehicle's gun. |
| `buff` | With `aura`: the buff's name. |

**Lethal wounds.** `amount` is 200, or twice his health if that is more, so half of it still kills. Return less than his health and he lives with what is left. A hit from an anti-tank rifle or a vehicle's gun is also asked about as a plain wound, so your function can be called twice for one hit.

**What it doesn't reach:**

- a crew killed inside its vehicle, since there is no soldier on the field;
- damage to vehicles, which has [a function of its own](#hits-on-vehicles-qmdamageon_vehicle);
- soldiers the game takes off the map;
- the middle of an explosion for an Allied soldier in Classic with training mode on, which halves his health.

Needs `damage_hook` in `qm_features`.

Game files: `includes/urb_engine.lua` (`soldierHit`, `exploDamageCheck`, `cqc`, `fireUpdate`), `includes/ai.lua` (`infantryUpdate`).

Template: [`wounds`](#starting-from-a-template).

## Hits on vehicles: `QM.Damage.on_vehicle`

Every hit on a vehicle goes through your function before it lands: bullets, tank rounds, blasts and damage from mods.

```lua
-- Each vehicle can take 100 damage on a shield first. What the shield stops does nothing else either.
QM.Damage.on_vehicle(function(vehicle, amount, source)
  local left = vehicle.exampleShield or 100
  if left <= 0 then return end
  vehicle.exampleShield = left - amount
  if amount <= left then return false end
  return amount - left
end, "example_mod")
```

What `fn(vehicle, amount, source)` returns is the health the vehicle loses. Nothing leaves the hit as it is. `false`, or 0 for a hit that would have cost health, refuses it: no health is lost, nobody in the crew is hit and nothing breaks.

`amount` can be 0. The game takes no health for a soldier's bullets, except an anti-tank rifle's, nor for those of most vehicles' machine guns. They can still kill a crewman or damage a part, so your function is asked about them too. Return a number to have such a bullet cost health.

A blast that goes off against the end of a long hull comes with 0 as well: the game measures a blast from the middle of a vehicle, and takes nothing when that is too far away. `source.explosion` has the blast's numbers (`atDamage`, `fragDamage`) to work out one of your own.

`source` has `kind`, `by`, `weapon`, `explosion` and `lethal` as [for soldiers](#wounds-qmdamage), and:

| In `source` | Is |
|---|---|
| `kind` | `shot` (a soldier's), `vehicle_gun` (a vehicle's machine gun or main gun), `blast`, or your own. |
| `side` | The side that was hit: `"front"`, `"side"` or `"rear"`. `nil` from right above or below, such as a mine. |
| `x`, `y` | Where it came from: whoever fired it, or the spot of a blast beside the vehicle. `nil` when nobody knows. |
| `direct` | `true` for an anti-tank round, and for a blast that struck the vehicle rather than went off beside it. |
| `crew` | `true` for a bullet about to hit one of the crew in place of the hull. |

`QM.Damage.deal` and `kill` take a vehicle as they take a soldier. At 0 health it blows up at once, as one the game destroys, and the `vehicle_destroyed` event names `source.by` and `source.weapon` (or `kind`). Give `x` and `y` for a hit from somewhere else than `source.by`.

```lua
-- A mine of your own under it: 80 damage, by the soldier who laid it.
QM.Damage.deal(vehicle, 80, { kind = "example_mod_mine", by = soldier, x = vehicle.x, y = vehicle.y })
```

- A vehicle's [`damage_from`](#vehicle-numbers-vehicles) is counted before your function gets the amount.
- `QM.Damage.side(vehicle, x, y)` gives the side that faces a spot.
- To keep a wrecked vehicle on the field, return less than `vehicle.health` and mark it as disabled in your own code.

**What it doesn't reach:**

- an anti-tank hit that glances off, which is over before your function is asked;
- the Goliath setting itself off;
- a vehicle that leaves the map.

The game's fires don't hurt vehicles, and neither does driving into each other.

Needs `vehicle_hits` in `qm_features`. For `vehicle_destroyed`, also `combat_events`.

Game files: `includes/vehicleEngine.lua` (`ATdirectHit`, `bulletDirectHit`), `includes/urb_engine.lua` (`createExplosion`, `vehicleHitBySmallArms`, `bulletHitMetal`, `pak36Hit`).

Template: [`wounds`](#starting-from-a-template).

## A soldier's numbers: `[soldiers]` and `QM.Soldiers`

`[soldiers]` in `qm.toml` changes what a unit's soldiers are made with:

```toml
[soldiers.sarge]
stats = { health = 200 }  # the number itself; the game's is 125
scale = { speed = 0.9 }   # times the game's
add = { skill = 10 }      # on top of the game's
```

The unit is named as in [`QM.AI.on`](#the-ai-hook-qmai): `base` for a side's plain soldiers, `sarge`, `para`, `officer`, `ss` and so on. `side` (`"allied"`, `"axis"`) narrows it, and `weapon` is the tag of the gun he arrives with.

| Number | Is | A plain Allied soldier | A plain Axis soldier |
|---|---|---|---|
| `health` | His health and the most he can have | 100 | 50 and up |
| `skill` | His skill | 30 | 6 and up |
| `speed` | How fast he moves | 85 | 85, in Classic 50 |
| `morale` | His morale as he arrives. Above the most he can have, that goes up with it | 30 | 50 and up |
| `detect_range` | How far he sees the enemy, in pixels | 1000 | 1000 |
| `mine_detect_range` | How far he sees mines, in pixels | 200 | 300 |
| `hth_damage` | What he does in hand-to-hand | 100 | 100 |

- **"And up":** the game makes the Axis tougher with your squad, the days and the difficulty. A number in `stats` stops that for the unit. `scale` and `add` keep it.
- With more than one, `stats` comes first, then `scale`, then `add`. When several mods change a unit, each works on what the one before it left.
- **When:** once, as he arrives. Soldiers already on the map and those in a save keep what they have. A class adds its own bonus and brings its own gun when he takes it later.
- A tank's crew who bail out hurt stay as hurt as they were.

In `qm.toml` a wrong key or value is left out, with a line in the log. `faction.toml` takes the same table. There `side` is the faction's own unless you set it, and a wrong key or value stops the whole faction from loading.

In Lua, `QM.Soldiers.set(filter, numbers)` takes a filter with `side`, `unit` and `class`, and a table with the same keys. Setting the same filter again replaces its numbers. `QM.Soldiers.clear(filter)` stops it for soldiers still to come. For anything these numbers don't have, use [`soldier_spawned`](#game-events-qmevents).

Needs `soldiers` in `qm_features`.

Template: [`wounds`](#starting-from-a-template).

---

## A soldier's size: `[bodies]` and `QM.Bodies`

The game has no size for a soldier. It measures a blast to his middle, and a big man is as easy to hit and to click as a small one. `[bodies]` in `qm.toml` changes that for a unit:

```toml
[bodies.sarge]
hit_chance = 1.3          # 1.3 times the chance that a shot at him hits
cover_scale = 0.8         # cover does a fifth less for him
radius = 6                # blasts reach him 6 pixels further out
```

The unit is named as in [`QM.AI.on`](#the-ai-hook-qmai): `base` for a side's plain soldiers, `sarge`, `para`, `officer`, `ss` and so on. `side` (`"allied"`, `"axis"`) and `class` (one, or a list) narrow it.

| Key | Is | Unset | Limits |
|---|---|---|---|
| `hit_chance` | Multiplies the chance that a shot aimed at him hits, from soldiers and from a vehicle's machine guns. `0`: never. | `1` | 0 to 10 |
| `cover_scale` | Multiplies what cover does for him against shots and blasts. `0.1` is a tenth, `1.5` half again. | `1` | 0 to 5 |
| `radius` | Blasts and their stun, mines, fire and gas are measured from this many pixels round his middle. | `0` | 0 to 300 |
| `click` | The side of the square he is hovered and clicked in, in pixels. `0`: he can't be clicked or boxed. | `25` | 0, or 10 to 400 |
| `ring` | Multiplies the size of his selection and panic circles. | `1` | 0.2 to 10 |
| `obstruction` | Multiplies what soldiers of his side within 20 pixels take off his aim (25 points each in the game). | `1` | 0 to 5 |

- `cover_scale`: where the game gives him no cover, he still has none.
- `click`: with a size of your own, a box drawn over the square's edge selects him too.

In `qm.toml` a wrong key or value is left out, with a line in the log. `faction.toml` takes the same table. There `side` is the faction's own unless you set it, and a wrong key or value stops the whole faction from loading.

In Lua you can set the keys for one soldier, or for every soldier a filter matches, including those who come later:

```lua
QM.Bodies.set({ side = "axis", class = "gunner" }, { hit_chance = 0.8 })

-- As each of Classic's waves comes in.
QM.Events.on("wave_start", function()
  for _, soldier in ipairs(player.deployedTroops) do
    if soldier.faction == "axis" and soldier.health > 150 then QM.Bodies.set(soldier, { radius = 10, ring = 1.5 }) end
  end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Bodies.set(who, keys)` | `who` is a soldier, or `{ side, unit, class }` (`{}`: everyone). Keys set before stay. A soldier's own are kept in the save, as `soldier.qmBody`. |
| `QM.Bodies.get(soldier)` | The five numbers that hold for him. Each is his own if he has one, else that of the last rule with that key, else the game's. |
| `QM.Bodies.clear(who)` | Takes a soldier's own keys away, or the rule set with that filter. |
| `QM.Bodies.shape(fn, owner)` | For a body that isn't round, or isn't on the ground. `fn(soldier, x, y)` returns the point of his body nearest to `x, y`. |
| `QM.Bodies.distance(soldier, x, y)` | How far a spot is from his body: `0` inside it, `math.huge` out of reach. |

What else the `fn` of `QM.Bodies.shape` can return:

- A third value is the distance to count, if that differs from the distance on the map.
- `false`: nothing there reaches him.
- `nil`: his `radius` counts.

When several are added, the last one added that answers counts. One that fails is taken away, with a line in the log.

A long body, 40 pixels to either side of its middle:

```lua
QM.Bodies.shape(function(soldier, x, y)
  if soldier.exampleLong then return math.max(soldier.x - 40, math.min(soldier.x + 40, x)), soldier.y end
end, "example_mod")
```

**What it doesn't reach:** how big he is drawn, how he walks and what he can walk through. Vehicles and civilians have no body.

- A vehicle's cannon aims at a spot on the ground, so `hit_chance` does nothing against it. `radius` and `cover_scale` count for its blast.
- The game still works out cover against a blast by the distance to his middle, so a small blast at the edge of a big body meets no cover.
- A click inside two squares selects both soldiers, as in the game.

Needs `bodies` in `qm_features`.

Template: [`wounds`](#starting-from-a-template).

Game files: `includes/urb_engine.lua` (`exploDamageCheck`, `confuseTroops`, `mineCheck`, `fireUpdate`, `blendkorperEffect`, `savedByCover`, `blastSave`, `doUnitSelection`), `includes/ai.lua`, `includes/drawFiles.lua`.

---

# Settings, keybinds and menus (`config.toml`)

The game's **Mods** button opens QuarterMaster's page while QuarterMaster runs. Without QuarterMaster, the game's own page shows how to get it. The tabs are filled from every mod's `config.toml`:

- **Settings** (when a mod has options): the mods are listed down the left. The options of the mod you pick are in two columns, 14 to a page; the page buttons or the mouse wheel turn the page.
- **Operations** (when a mod has cards): cards that open a mod's page or start its mode, four to a page.
- **Controls**: every mod's keybinds and the game's controls, all rebindable.
- **Mod pages** (when a mod has pages or screens of its own): each one, to open.
- **About**: QuarterMaster's version, the mods running, and the game's own guide to mods.

Settings, Operations, Controls and Mod pages exist only while an enabled mod has a config. The same goes for `QM.Menu` and `QM.Input` in Lua, so test first (`if QM and QM.Menu then`). A mod that registers everything from Lua still needs a `config.toml` with its `name`.

Escape goes back a step (up from a submenu, back from a page) and then to the main menu. The arrow keys and Tab move between the page's buttons, and Enter presses one.

`config.toml` starts with the mod's name as the Settings list shows it: `name = "Example Mod"`, above the first table. Settings are stored under the mod's `id` from `mod.json`.

When `config.toml` has a mistake that keeps it from loading, such as a missing key that is needed, all of the mod's options, keybinds, cards and pages are left out. The game's log, the launcher's Health card and `qm lint` name the line, and QM Engine marks the mistake as you type.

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
| `id` | Name in code. Needed. |
| `label` | Row text. Needed. |
| `type` | `"checkbox"` (the default), `"cycle"` (steps through a list), `"slider"` (a number, a step at a time), `"button"`, `"separator"` (a heading), `"submenu"` ([below](#grouping-options-in-a-submenu)) or `"text"` ([below](#locked-rows-and-text-options)). |
| `default` | Starting value: `true` or `false` for a checkbox, one of `options` for a cycle, a number for a slider, text for a text option. |
| `description` | Tooltip; the label unless set. |
| `options`, `labels` | For `cycle`: the values (numbers or text), and optional text shown for each. |
| `min`, `max`, `step` | For `slider`: its ends and how far a click moves it (1 unless set). Without `min` or `max` that end is open. Works in the game from 4.0.0. |
| `button_text`, `on_click` | For `button`: its text (`RUN` unless set), and the global function to call, by name ([below](#acting-when-an-option-changes)). |
| `show_if` | Shows the option only while another has a given value ([below](#showing-an-option-only-when-it-applies)). |
| `submenu` | The `id` of the `"submenu"` option it sits in. |
| `aliases` | More names the value is stored under ([below](#reading-an-option-in-lua)). |
| `locked`, `locked_if` | Shown but not changed by the player: always, or while another option has a value ([below](#locked-rows-and-text-options)). |
| `max_length`, `placeholder` | For `text`: the most characters (32 unless set), and gray text shown while it is empty. |

Without a `default`, an option has no value until the player sets it in the game, and the launcher can't change it. When an update changes a `default`, every player who left the option alone gets the new one.

Players can also change the options on the mod's Options tab in the launcher. Buttons work in the game only.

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

`show_if` names another option of the same mod, with `value`, or `values = ["Hard", "Custom"]` for several. A checkbox's `true` also matches a saved `1`, and `false` a `0`. A hidden option keeps its value.

### Locked rows and text options

```toml
[[options]]
id = "enemy_health"
label = "Enemy Health"
type = "cycle"
options = [100, 150, 200]
labels = ["100%", "150%", "200%"]
default = 100
locked_if = { id = "difficulty", values = ["Normal", "Hard"] }

[[options]]
id = "squad_name"
label = "Squad Name"
type = "text"
default = ""
max_length = 20
placeholder = "Your squad's name"
```

- `locked_if` is written as `show_if`. While it holds, the row shows its value grayed with LOCKED; `locked = true` locks it always. The launcher's Options tab locks it too.
- In Lua, `locked` can also be a function that returns whether the option is locked now. Lua can still change a locked option with `QM.Menu.setOptionValue`.
- A `text` row takes typing in the game after a click. Enter keeps the text, and so does a click on another row or leaving the page. Escape drops it, and Ctrl+V pastes. In the launcher it is a text box.
- Needs `config_text` in `qm_features` for a `text` option: a QuarterMaster older than 2.5.0 cannot read the mod's options with one. An older one also ignores `locked` and `locked_if` and lets the player change the row.

### Grouping options in a submenu

A `"submenu"` option is a row that opens a page of the options whose `submenu` key names it:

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

- In the game the Advanced row opens a page with Medics Earn XP and XP Cap under its name. **Up** (or Escape) goes up a level. In the launcher it is a group that opens in place.
- A submenu holds no value and takes no `default`. Options in it are read as usual: `QM.settings.example_mod.xp_cap`.
- Submenus can nest. They and their options take `show_if`. An option whose `submenu` names no submenu of the mod goes on the first page.
- Needs `config_submenus` in `qm_features`: without it, a QuarterMaster before 2.0.2 loads the mod with no options.

### Reading an option in Lua

The value is in three places; pick one.

| Where | Example | Value of a checkbox | Notes |
|---|---|---|---|
| `QM.settings.<mod_id>.<option_id>` | `QM.settings.example_mod.double_xp` | `true` / `false` | The clearest: per mod, so names can't clash. |
| `modSettings.<name>` | `modSettings.double_xp` | `1` / `0` | Shared by all mods. |
| `player.option_<name>` | `player.option_double_xp` | `1` / `0` | On the save table, like the game's options. |

In `QM.settings`, a checkbox whose `default` is 1 or 0, or that has none, holds `1` / `0` instead of `true` / `false`.

```lua
if QM and QM.settings.example_mod and QM.settings.example_mod.double_xp then
  xpGain = xpGain * 2
end
```

Double XP acts where the game gives experience, wrapping `giveXp` so the original still runs:

```lua
-- Double XP at work: the game gives a soldier experience through giveXp(soldier, xp).
local give_xp = giveXp
function giveXp(dude, xp, ...)
  return give_xp(dude, ExampleMod.xpFor(xp), ...)
end
```

`ExampleMod.xpFor` is the check above as a function. It reads the option on every call, so a menu change applies at once.

In `modSettings` and `player` a checkbox is 1 or 0. Lua treats 0 as true, so `if modSettings.double_xp then` always passes: compare with `== 1`.

For older code, both also store each option under more names: its camelCase name (`doubleXp`), either name plus `Enabled` (`doubleXpEnabled`), and each name in `aliases`. Some of these change the value:

- Under names that end in `Enabled`, any number is 1 and `"OFF"` is 0.
- Under names that end in `Limit` or `Threshold`, `"OFF"` is 0.

The game keeps settings of its own under `player.option_`: `volume`, `music`, `fps`, `fullScreen`, `floatyText`, `textCues`, `maxDecals` and `maxParticles`. Your option overwrites the player's setting when its `id`, its camelCase name (`max_decals` becomes `maxDecals`) or an alias is one of these; `qm lint` warns of it.

Settings live in `saveModSettings.lua` in the game's save folder, one copy per launcher profile. The game's menu writes to the profile that ran it, the launcher's Options tab to the active one. They load during `love.load`, after the save, so code at the top of your file finds no value yet.

The file holds only what the player changed. An option that is not in it has its `default`, so read options through `QM.settings`, never from the file. An option set back to its default follows it again. QuarterMaster before 4.0.0 stored every option's value. From 4.0.0 on, values that are the default are taken out when the game starts and before the launcher updates the mod.

Game files: `includes/urb_engine.lua` (`giveXp`), `main.lua` (`love.load`).

### Acting when an option changes

To run code when an option changes, register it from Lua with a `set` function. `set` also gets the starting value when the option is registered. If you register before the settings load (at the top of your file), it runs again when they load, so it can get the same value more than once.

An option registered only from Lua is not on the launcher's Options tab. To have it there, put it in `config.toml` too, with the same `id`, and register it at the top of your file. The row then comes from `config.toml`, and your `set` is kept (QuarterMaster 2.5.0 on).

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

A `button` option's `on_click` names a global function, or one a level into a global table. `"page:<page id>"` opens one of your [pages](#mod-operations-cards-and-pages) instead:

```toml
[[options]]
id = "reset_stats"
label = "Reset Statistics"
type = "button"
button_text = "RESET"
on_click = "ExampleMod.resetStats"
```

From Lua it can be the function itself:

```lua
QM.Menu.registerOption("example_mod", "Example Mod", {
  id = "reset_stats",
  label = "Reset Statistics",
  type = "button",
  button_text = "RESET",
  on_click = function() ExampleMod.resetStats() end,   -- or a name: "ExampleMod.resetStats"
})
```

Register options at startup, in your module's setup code.

### Other places to declare a config

| Where | Notes |
|---|---|
| `config.toml` | The usual place. |
| A `[config]` table in `qm.toml` | Same keys, nested (`[[config.options]]`, `[[config.keybinds]]`): a small mod in one file. |
| `config.lua` | The older format: `return { name = ..., options = { ... } }`, with no keybinds, cards or pages. |
| `QM.Menu.registerOption` / `QM.Input.registerAction` in Lua | Options with a callback, or built at run time. |

QuarterMaster takes the first file it finds: `config.toml`, then `[config]`, then `config.lua`.

`config.lua` is read as text and never run, so it can hold plain tables only, with text in double quotes. Its options take the same keys, but `show_if` is written `showIf`.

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
| `id` | The action's name, shared across mods: start it with your mod id. |
| `name` | Text in the Controls list. Needed. |
| `category` | A word beside the name in the list; default "General". |
| `tab` | The group of keys it is listed in, one of the buttons along the top of Controls; default "Uncategorized". |
| `default` | A LÖVE key name (`"t"`, `"f6"`, `"space"`, `"kp1"`) or `"mouse2"` to `"mouse8"`. Needed; `""` starts it with no key. |
| `modifiers` | Any of `"ctrl"`, `"shift"`, `"alt"`, held with the key. Or put the combination in `default`: `"ctrl+shift+t"`. |
| `secondary` | A second key. `modifiers` don't apply to it: write `"ctrl+y"`. |
| `description` | What it does, shown under the name in the Controls list. Keep it short: what doesn't fit shows only while the mouse is on the row. |
| `on_trigger` | The function, by its name from the global table: `"ExampleMod.onPing"`. |

- A left click (`"mouse1"`) never triggers an action.
- An action doesn't trigger while a `"ctrl"`, `"shift"` or `"alt"` that isn't in its combination is held.
- A key press that runs a mod action is not passed to the game, so an action on `h` takes the game's Halt key away.
- The Controls list warns of a key used twice only within one group, and only when the player sets it.

Rebound keys are saved in `saveKeybinds.lua` in the game's save folder, one file for all launcher profiles. Those of a mod that is off stay in it.

Template: [`keybind`](#starting-from-a-template).

### A keybind that gives an order

Keybind functions run in the menus too, even while the player types a soldier's name. An order therefore checks that a battle is on (`player.gameState == 0`) and not paused, as the game's move order does. The one below sends the selected soldiers to the cursor by setting the game's move-order fields. It also waits for the squad to land; the game's own order works in the boat.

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

`selected`, `playerControlled`, `onFire`, `pinned`, `targetx` and `targety` are the game's soldier fields ([Game reference](#game-reference)).

Game files: `main.lua` (`love.mousereleased`), `includes/urb_engine.lua` (`sanityCheck`, `randNbr`).

### Other ways to use a keybind

Attach the function from Lua, for a local function or a closure:

```lua
if QM and QM.Input then
  QM.Input.onTrigger("example_mod_ping", function() ExampleMod.onPing() end)
end
```

Check whether the key is held, for something every frame while it is down:

```lua
function ExampleMod.update(dt)
  if QM and QM.Input and QM.Input.isDown("example_mod_ping") then
    -- held this frame
  end
end
```

Register the whole action from Lua, for keybinds made at run time; `on_trigger` may be a function:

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

The game's controls are on the Vanilla Controls tab, also rebindable. Their ids for `QM.Input.isDown`: `camera_left`, `camera_right`, `squad_halt`, `grouping`, `alt_move`, `selection_mod`, `deselect`, `pause`, `toggle_faces`, `fade_roofs`, `tactical_view`, `windowed`, `fullscreen`, `inspect_soldier`, `field_drills`, and `group_0` to `group_9`.

The number keys do this in the game:

- 1 to 6 select a control group in Classic, set with Ctrl and the number (or the key the player gave the group). In the Campaign and Mazocore they select a soldier by his place in the squad.
- 7 selects all your soldiers.
- 8, 9 and 0 do nothing.

Game files: `main.lua` (`love.keypressed`).

### QM.Input functions

| Function | Does |
|---|---|
| `isDown(actionId)` | True while either of the action's bindings is held, even with other modifiers held too. |
| `onTrigger(actionId, fn)` | Sets the action's function, before or after the action is registered. |
| `trigger(actionId)` | Runs the function as if the key were pressed; true if it ran without error. |
| `registerAction(def)` | Adds an action, or updates the one with that id. With `when`, a function, the key is the action's only while it returns true, and otherwise the game's. |
| `isBindingDown("ctrl+t")` | True while that combination is held. |
| `setBindingSlot(actionId, slot, combo)` | Sets the primary (`1`) or secondary (`2`) binding and saves it, as the clear and reset functions do. |
| `clearBinding(actionId)`, `clearBindingSlot(actionId, slot)` | Unbinds. |
| `resetAction(actionId)`, `resetTab(tab)` | Restores defaults. The game's tab is `"vanilla"`, the one for actions without a `tab` `"uncategorized"`. |
| `findConflict(actionId, combo, slot)` | `{ act = <action>, conflictingSlot = 1 or 2 }` for another action on the same tab using that combination, or `nil`. Write `combo` in lower case, with modifiers first in the order ctrl, shift, alt. |
| `formatKey("ctrl+t")` | Display form: `"CTRL+T"`. |
| `saveCurrentKeybinds()`, `loadSavedKeybinds()` | Write and read `saveKeybinds.lua`. |

## Mod Operations: cards and pages

These cards open a page or call a function. For a mode with battles and a save of its own, see [Making a game mode](#making-a-game-mode).

A **mode** is a card on the Operations tab. A **page** has a title, text and one action button, and is listed under Mod pages. A page opened from a card stays under Operations, and its back button leads to the cards.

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
| `id`, `title` | Required. The `id` is shared across mods: a second card with the same `id` replaces the first. |
| `subtitle`, `description` | Text on the card; its tooltip. |
| `icon` | Card image, by its path from the mod's folder: `card.png`. It is scaled to fill a box of 262 by 256 and cut at the edges. Without one the card shows the mod's name. |
| `priority` | Higher comes first. Default 50. |
| `on_click` | `"page:<page id>"` opens one of your pages, `"scene:<key>"` one of your [scenes](#scenes); other text names a function. |

| Page key | Meaning |
|---|---|
| `id`, `title` | Required. |
| `content` | The text. It wraps. There is no scrolling, so what doesn't fit the page is cut. |
| `action_label` | Button text; without it, no button. |
| `action_on_click` | The function the button calls, or a page it opens, as for `on_click`. Without it the button is grayed out. |

A function name in `on_click` or `action_on_click` is a global (`exampleStartOperation`) or one a level into a global table (`ExampleMod.start`, QuarterMaster 2.1.0 on). It is looked up at the click, so the function may be defined later.

From Lua, `QM.Menu.registerMenuButton(def)` and `QM.Menu.registerPage(def)` take the same keys, and `on_click` and `action_on_click` may be functions. Give them your `modId` so `page:<page id>` finds your page.

Template: [`mod-operations`](#starting-from-a-template).

## A fully custom screen

For a screen you draw yourself, get a page number for a draw function and a buttons function. The screen is listed under Mod pages by its page id. It is drawn over the game's menu backdrop, under the MODS header, in white and the game's font unless you set others.

This one counts battles and has a reset button and a button back to QuarterMaster's page. `QM.Events` needs `events` in `qm_features`.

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
  QM.Page.open("pages")            -- back to Mod pages; menuPage = 1 is the main menu
end

function example_mod_resetButton()
  battles = 0
end

local pageNumber = QM.Menu.allocatePage("example_mod", "stats", draw, registerButtons)
-- Open it from any menu with: menuPage = pageNumber
```

To make it look like the game's menus, draw it with the [helpers of `QM.UI`](#drawing-helpers).

- Outside a battle, the game shows the screen `menuPage` holds.
- `allocatePage` hands out numbers from 100 up, and gives the same number for the same mod id and page id. `QM.Menu.getPage("example_mod", "stats")` looks one up.
- A button's click calls the global `<label>Button`. Every mod shares these names, so start labels with your mod id.
- Escape does nothing on your own screen, so give it a button back.

The game takes a label for its own button when one of these is anywhere in it, and your function is not called: `troop_`, `veh_`, `icon_`, `skill_`, `playerSkill_`, `specking_`, `headStone_`, `conditionSelect_`, `trenchAbility_`, `trenchShopAbility_`, `directiveOffer_`, `myDirectives_` and `tipCuez`.

Game files: `includes/urb_engine.lua` (`Button`, `buttonUpdateMenu`), `includes/drawFiles.lua` (`drawState1`), `includes/mainMenu.lua`, `includes/modsMenu.lua`.

Template: [`mod-operations`](#starting-from-a-template).

### QM.Menu functions

| Function | Does |
|---|---|
| `registerOption(modId, modName, def)` | Adds or replaces an option. |
| `getOptionValue(modId, def)`, `setOptionValue(modId, def, value)` | Read or set an option by its definition table. `{ id = "double_xp" }` is enough to read. Set with the full definition so its aliases and `set` follow; setting saves at once. |
| `getVisibleOptions(modId[, submenuId])` | Options on one page (default: the open one) whose `show_if` passes. |
| `isOptionShown(modId, def)`, `isOptionLocked(modId, def)` | Whether one option's `show_if` passes now, and whether it is locked now. Give the full definition. |
| `openSubmenuPage(modId, submenuId)`, `closeSubmenuPage(modId)`, `currentSubmenu(modId)` | Open a submenu; go up a level (false at the top); the open submenu, or `nil` for the top page. |
| `registerMenuButton(def)`, `registerPage(def)` | Add a card, or a page (returns its number: setting `menuPage` to it opens the page). |
| `allocatePage(modId, pageId, drawFn, buttonsFn)`, `getPage(modId, pageId)` | Custom screens. |
| `saveCurrentSettings()`, `loadSavedSettings()` | Write and read `saveModSettings.lua`. |
| `PAGE_MOD_MODES`, `PAGE_MOD_OPTIONS` | 85 and 86: setting `menuPage` to one opens Operations or Settings. `QM.Input.PAGE_CONTROLS`, 87, opens Controls. |

QuarterMaster's page is `QM.Page`. It is there with or without a config:

| Function | Does |
|---|---|
| `QM.Page.open(tab[, page])` | Opens it on a tab: `"settings"`, `"operations"`, `"controls"`, `"pages"` or `"about"`. With a page definition as `page`, opens that page. |
| `QM.Page.shown(tab)` | Whether that tab is on screen now. False while a mod's page is open on it. |

`QM.Page.open` shows a page definition under the tab you give. With `nil` as the tab, it goes under the tab on screen, or under Mod pages when QuarterMaster's page isn't open. Opening a tab with nothing in it opens Settings; if that is empty too, Operations, and then About.

## The game's menu pages: `QM.UI`

`QM.UI` draws in the game's own menus: on top of a page, in place of one, or a piece of one. Mods that wrap the game's drawing by hand take each other's clicks. Through `QM.UI` any number of mods work together. Needs `ui` in `qm_features` and Mud and Blood 1.0.

```lua
local U = QM.UI

-- A word on the main menu, whichever mod draws that page.
U.over("example_mod", "main", function()
  U.link("EXAMPLE MOD", 478, 16, "center", { run = function() QM.Page.open("about") end }, 16)
end)

-- The credits, in place of the game's.
U.replace("example_mod", "credits", function()
  U.frame("CREDITS", { id = "menu_back" })        -- BACK is the game's own button, by its label
  U.panel(40, 92, 1200, 548)
  U.row("Example Mod", "Your Name", 64, 116, 500)
  if U.button("THANK YOU", 64, 170, 220, 44, { run = function() print("[Example Mod] thanked") end }) then
    U.tip("Thank you", "Writes a line in the log.")
  end
end)
```

**Who draws a page.** Each page has a stack in [load order](#where-your-block-goes-at-a-shared-line). The mod loaded last draws it, and clicks, keys and the mouse wheel go only to what is on the screen. The page passes to the mod before it in the stack, and in the end to the game, in two cases:

- The function returns `false` before drawing.
- The function fails. It is then left out from then on, with a warning in the log.

A page is drawn every frame, so what it shows can depend on an `if`.

The function gets `below`, which draws the page as it would be without this mod. Use it to change only a part:

```lua
QM.UI.replace("example_mod", "squad", function(below)
  below()                                          -- the page as it would be without this mod
  QM.UI.link("ROLL CALL", 640, 673, "center", { run = function() print("[Example Mod] roll call") end }, 20)
end)
```

| Function | Does |
|---|---|
| `replace(modId, page, draw[, input])` | Draws a page, or each of a list of them. `draw(below, ...)`. `input` is described below. |
| `over(modId, page, draw)` | Draws on top of a page, whoever draws it; `"*"` is every page. `draw(page)`. |
| `part(modId, name, draw)`, `draw_part(name, ...)` | A piece of a page: one mod draws it, and any page asks for it with `draw_part`, which returns `false` when no mod did. Name your own pieces `example_mod:name`. |
| `theme(modId, look)` | How the helpers below look, in every mod's pages: [A look of its own](#a-look-of-its-own). |
| `screen()` | The page on the screen, by name; `nil` in a battle that isn't paused. |
| `drawn_by(page)` | The id of the mod asked first for a page, or `nil` for the game. |
| `letter()` | The soldier whose letter home is open, or `nil`. |

`input` of `replace` is a table of functions for what no button covers:

- `press(x, y, button)` and `release(x, y, button)` return `true` when they dealt with it, or the `x, y` the game is to see.
- `wheel(dx, dy)` and `key(key)` return `true` to keep it from the game.

The game's page for a letter home asks for the part `"letter"`: `draw(soldier, x, y, w, h)` draws in place of the letter's paper.

**Pages**: `main`, `first_visit`, `career`, `squad`, `options`, `difficulty`, `reset`, `credits`, `mods` (QuarterMaster's), `briefing`, `ability` (choosing a command ability), `won`, `lost`, `war_won`, `war_lost`, `demo`, `memorial`, `letter`, `classic`, `classic_debrief`, `records` (Classic's stats), `mazocore`, `trench`, `trench_deck`, `trench_book`, `trench_supply`, `trench_debrief`, `pause`, `pause_options` and `keyboard` (the pause menu's keyboard map, since 4.0.0). `mode` is the page of a [mod's own game mode](#making-a-game-mode). A mod's [own screen](#a-fully-custom-screen) is `<mod id>:<page id>`.

### Drawing helpers

The helpers draw as the game's menus do, or in the look of a mod that sets a [theme](#a-look-of-its-own). In a battle they work inside a [panel](#panels-qmhudpanel). The screen is 1280 by 720. The space for a page's content is `QM.UI.L`, `TOP` to `R`, `BOTTOM` (40, 92 to 1240, 640).

| Function | Draws |
|---|---|
| `frame(title[, back, note])` | The background and the page's name. `back` adds BACK: what its click does, as for `hit`. |
| `panel(x, y, w, h[, hot])` | A box. |
| `button(label, x, y, w, h, more)` | A button in a box; returns whether the mouse is on it. `more` as for `hit`, and `state`: `"main"`, `"danger"` or `"off"` (grayed, no clicks). |
| `link(label, x, y, align, more[, size])` | A word that is a button. It starts at `x`, ends there (`"right"`) or is centered on it (`"center"`). `state` `"on"` marks the chosen one, `"off"` grays it and takes no clicks. |
| `text(text, x, y, w[, size, color, align])` | One line, smaller where it would not fit. |
| `paragraph(text, x, y, w[, size, color, align])` | Several lines; returns the `y` below them. |
| `row(name, value, x, y, w[, size])`, `bar(x, y, w, h, part)` | A name and its value; a bar filled from 0 to 1. |
| `picture(image, x, y, w, h)` | An image that fills a box, cut at its edges. |
| `tip(title, text[, rows, at])` | Words beside the button the mouse is on, or beside the box `at` (`{ x, y, w, h }`), with `{ name, value }` rows. |
| `ask(title, text, no, yes)` | A question over the page; each answer is `{ label, more }`. Draw the page first with `behind(draw)`, so nothing in it lights up. |
| `hit(x, y, w, h, more)` | Nothing: it makes a place clickable and returns whether the mouse is on it. |
| `inside(x, y, w, h)`, `at(x, y)` | Nothing. `inside` returns whether the mouse is on a place, `at` the `more` of the button drawn at one. |
| `cover([alpha])` | Darkens what is drawn (by 0.72 unless set) and takes its buttons away, for a dialog of your own. |
| `place(button, x, y, w, h)` | Nothing: moves one of the game's own button places (a table with `x`, `y`, `w` and `h`) while your page is on the screen. |
| `shown(text)` | Nothing: returns the text as the player will see it, replaced and translated, for text you cut up or measure. |
| `colors` | The look's colors: `text`, `label`, `dim`, `link`, `accent`, `bad`, `panel`, `back` and `line`, each `{ r, g, b }` up to 255. |
| `font(size[, plain])` | The menus' typeface. With `plain` true, the plain one of their longer texts. |

What a click does goes in `more`:

- `run`: a function.
- `id`: the label of one of the game's buttons (`"menu_back"`, `"menu_go"`). The click calls the game's own `<id>Button`. On `letter` and the `trench` pages an `id` does nothing; use `run` or `at` there.
- `at = { x, y }`: a place on the game's own page that the click is passed on to.
- `inert = true`: the button only lights up.

A page that names no buttons keeps the game's, where the game has them.

### A look of its own

A mod that redraws the menus can give the helpers its look, so other mods' pages match it. Every key is optional, and what the theme leaves out is drawn as the game does:

```lua
QM.UI.theme("example_mod", {
  colors = { panel = { 60, 70, 60 }, text = { 255, 255, 255 }, link = { 220, 190, 110 } },
  panel = function(x, y, w, h, hot)
    love.graphics.setColor(hot and 0.4 or 0.24, 0.28, 0.24)
    love.graphics.rectangle("fill", x, y, w, h)
  end,
})
```

| Key | Meaning |
|---|---|
| `colors` | Any of `QM.UI.colors`, and `tip_text` and `tip_body` for the words of a tip or question (`text` and `label` unless set). |
| `panel(x, y, w, h, hot)`, `tip(x, y, w, h)` | Draw a box, and the box behind a tip or question. |
| `button(label, x, y, w, h, hot, state)`, `link(label, x, y, w, h, hot, state, size)` | Draw one; the places are QuarterMaster's. |
| `frame(title, note)` | Draws a page's background and name. |
| `dress(draw, page)` | For pages no mod replaced: calls `draw()`, the game's drawing, with whatever changed around it. Needs `pages`. |
| `pages` | Where `dress` is called: a list of page names. `"screens"` in it stands for mods' own screens, `"*"` for every page. Without it `dress` is never called. |

The theme of the mod loaded last counts. When one of its functions fails, all of them are left out from then on, with a warning in the log. Its `colors` stay.

Game files: `includes/drawFiles.lua` (`drawState1`), `includes/urb_engine.lua` (`buttonUpdateMenu`), `includes/mainMenu.lua`, `includes/memorialView.lua`, `includes/trenchMenu.lua`, `includes/pauseMenu.lua`, `includes/trenchUI.lua`.

Template: [`menu-pages`](#starting-from-a-template).

---

<!-- group: Working with other mods -->

# Working with other mods

When two mods insert code at one line, QuarterMaster stacks both blocks. Trouble starts when one mod rewrites a line another hooks: the second mod's code lands in the wrong place or is lost. The fixes are below, lightest first, and in [Compatibility patches](#compatibility-patches-and-adjusted-copies). The launcher's Patches page applies patches with the same code as the game, so it shows what the game gets.

Terms used on both pages:

- **A**: the patch being placed or changed (yours, or the one a compatibility patch changes).
- **B**: the other patch A is placed on.
- **Site**: one place where A's own `pattern` matches the unchanged game file. A patch with `times = 3` can have three.
- **Block**: the code one patch inserted at a line.

Examples use `example_mod` (yours) and `other_mod`.

Template: [`other-mods`](#starting-from-a-template).

## Name your patches and declare what you need

- Give every patch an `id`. Patches are named `mod_id:patch_id`, with the id from `mod.json`, not the folder name. An `id` that already starts with its mod id (`example_mod:require`) is used as it is. A patch without an `id` is numbered by its place in the file, so adding a patch above renames it.
- If your mod builds on another, list it in `mod.json` under `requires`, which also counts as `load_after`. Both make your patches run after that mod's, and decide whose code stands first at a shared line.
- For a single patch, use `after` or an anchor.

A `.zip` mod reads these from its own `mod.json`. A mod whose `mod.json` can't be read loads under its folder or zip name in lowercase, with a warning.

## Where your block goes at a shared line

Where a new block goes among those at its line depends on the profile's stacking mode (**Code at shared lines** on the launcher's Patches page, under **Order**):

| Mode | A new block goes |
|---|---|
| Dependency order (**Dependencies first**, the default for new profiles) | Below mods it `requires` or loads after (directly or not), above mods that need it. Otherwise as in the older order. |
| Older order (older profiles, until switched) | After a line: on top, so the patch applied last runs first. Before a line: right above it. |
| Load order | At the bottom. |

In dependency order, `load_after` alone often does it. For the top or bottom of the stack, add `stack` to a pattern or regex patch. Needs `stack_hint` in `qm_features`.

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

- `"first"` puts the block on top, so it runs first. `"last"` puts it at the bottom. Both work in every mode.
- In dependency order, dependencies still hold: a `"first"` block goes right below the last mod it needs.
- Later code at that line never goes above a `"first"` block or below a `"last"` one, unless dependency order or a [stack rule](#stack-rules) says so.
- Of two mods' `"first"` blocks, the one that ran first stays on top. Of two `"last"` blocks, the one that ran first stays at the bottom.
- One mod's blocks keep their usual order.
- Other values of `stack` are ignored with a warning.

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

- Each entry is a patch name, or `mod_id:*` for all of a mod's patches. With `mod_id:*`, every pattern, regex and copy patch of that mod in the file has to apply.
- A needed patch in the same file runs first. If it did not apply, this patch and any patch needing it are skipped with the warning `needs_patch`. A patch counts as not applied when it found no match, was left out by its `on_failure`, or is off. One that found a count other than its `times` and was applied all the same counts as applied.
- A needed patch in another file is not checked for applying. If it is off, this patch still runs, with a warning.
- A name that matches no loaded patch only warns.
- Of two patches that need each other, the one that runs first is not checked, with a warning.

`requires` in `mod.json` is about whole mods. Patch-level `requires` has no name in `qm_features`.

## Anchors: placing your code on another mod's code

An anchor puts your code next to code another patch added. Your own `pattern` is the fallback when that patch isn't there. Needs `anchors` in `qm_features`.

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

With `other_mod` on, your line goes right after its block's last line. With it off, your line goes after `require "includes/directives"`.

An anchor on another mod's patch is used only when your `mod.json` `requires` that mod itself. A mod required only by a mod you require doesn't count.

### The three kinds of anchor

**B's first or last line.** `within` with `edge = "start"` (before B's first line) or `"end"` (after its last). It is used only when B's lines there close every block they open, so never on a patch that ends inside an open `if`.

**A line inside B's code.** `within` with `pattern`:

```toml
[[patches.pattern.anchors]]
within = "other_mod:halt_fix"
pattern = "OtherMod.clearPath(soldier)"
exact = true
```

The text must be in the lines B wrote or kept there. Lines a third mod added in between don't count. `*` and `?` work as in a normal `pattern`. With `exact = true` they don't, and the trimmed line must match exactly. The match must be unique unless you set `nth`.

**A line anywhere in the file.** `pattern` without `within` searches the whole file as it is at that point, so it can find a line another mod added. It does not make that mod's patch run first; add `after` for that. It works only for a patch with at most one site, or one picked with `sites`.

### Anchor keys

On a regex patch, the entries are `[[patches.regex.anchors]]`. A misspelled key in an anchor is ignored, with a warning in the log and from `qm lint`.

| Key | Meaning |
|---|---|
| `within` | B, as `mod_id:patch_id`. One patch; not `mod_id:*`. On a `before` or `after` pattern patch it needs `edge` or `pattern` beside it. |
| `edge` | `"start"` or `"end"`. Needs `within`; not with `pattern`. |
| `pattern` | The text to find: in B's code with `within`, else in the whole file. |
| `exact` | `true`: whole-line match, no wildcards. Default `false`. |
| `nth` | Which match to use (1 is the first). With `within`, matches are counted inside one of B's places. |
| `position` | `"before"` or `"after"` the line `pattern` finds. Default: the patch's. No effect with `edge`. |
| `b_site` | Which of B's places to use (0 is the first) when A's site is at none of them. Only for a patch with one site, or one picked with `sites`. |
| `check`, `b_fp` | Hashes of B's edge line and of B's content, written by the launcher. Leave them out. |

### How an anchor is chosen

At each of A's sites, QuarterMaster uses the first anchor that works, else A's own `pattern`.

- An anchor on B works only at sites where B inserts on that line, rewrites it, or keeps it while rewriting lines around it. `b_site` lifts this limit.
- A is never inserted more times than it has sites.
- A patch whose `pattern` is nowhere in the unchanged game file can still be placed by an anchor, once. If B has several places, `b_site` picks one.
- An anchor on B also makes B run before A. This overrides any priority or `before`/`after`, and is reported.

An anchor is skipped, and the site uses A's own `pattern` with the reason in the patch report, when:

- B or its mod is off, B did not apply, or B patches another file.
- The text is not in B's lines, or is there more than once without `nth`.
- B changed since the launcher made the edge anchor.
- It would make a loop of ordering rules with other anchors or with patch-level `requires`.

To move only some of A's sites, add a `sites` list (`[[patches.pattern.sites]]`). Each entry is `{ context = "<32 hex>", ordinal = 1 }`:

- `context` is a hash of the lines around the site in the unchanged game file.
- `ordinal` is read only when several sites have the same surroundings. It says which of all A's matches in the unchanged file is meant (1 is the first).

The launcher's anchor picker and **Save as compatibility patch...** write these.

### What can take anchors

Pattern patches with `position = "before"` or `"after"`, and regex patches. An anchor on a copy or module patch, or with `position = "at"`, is skipped and reported. B can't be a module patch.

An `at` pattern patch takes anchors only when it runs as separate edits ([next section](#keeping-lines-other-mods-need-apply_as)) that only keep and add lines. Its anchors say where to find its own lines:

- `within` alone looks in B's code. `nth` picks among several matches.
- A `pattern` names a line its lines must contain exactly once.
- `edge` and anchor `position` are skipped and reported.

A regex patch's sites are its matches in the unchanged game file. The anchor says where to search; the regex then works as usual:

- `within` alone searches only B's lines.
- A `pattern` finds a line the regex must match exactly once.
- `edge` inserts the payload as whole lines before B's first line or after its last. It works only for a regex that inserts (not `"at"`) and has no capture group in `payload` or `line_prepend`. Otherwise it is skipped as `needs_capture`.

Leave `position` off a regex's anchor: one that differs from the patch's gets the anchor skipped. Anchors on regex patches need `regex_anchors` in `qm_features`.

## Keeping lines other mods need: `apply_as`

An `at` patch replaces its matched lines. Code other mods attached to them is lost, even if the payload repeats the lines, and later patches no longer find them. `apply_as = "edits"` on an `at` pattern patch runs it as separate edits. Needs `apply_as` in `qm_features`.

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

QuarterMaster compares pattern and payload lines, ignoring indentation:

- A line both have is **kept** as the game wrote it. Other mods can still attach code to it.
- Payload lines between kept lines are **inserted** after the kept line above, or before the first kept line when they come at the top. They stack like a `before` or `after` patch.
- Other lines are changed or removed in place.

An `after` patch could do the example above. `apply_as` matters when new lines sit between kept ones.

- A pattern line with `*` or `?` is never kept.
- All pattern lines must still match in order. Lines another mod inserted between them are skipped over; lines another mod changed are not.
- A place where another mod's lines sit inside lines you change or remove is skipped (`edits_refused:split_change`), so no mod's code is removed.
- On a `before` or `after` patch with several pattern lines, `apply_as = "edits"` only does the skipping-over.

The patch runs as one replacement instead, with the warning `edits_refused:<reason>`, when:

| Reason | Cause |
|---|---|
| `ambiguous` | The lines pair up in more than one way, often from repeated `end` lines. |
| `scope` | Inserted lines leave a block open or close one that was open. |
| `long_string` | A kept or new line is inside a long string or comment. |
| `too_large` | The pattern and payload are too long to compare (about 1,000 lines each). |

For `scope`, the lines inserted at one place are checked together. A new line right below or above a kept line is also checked alone, and may not open or close a block by itself. An `if` block over several lines there is therefore refused too: write it on one line.

For `long_string`, when only one match in the file is inside a long string or comment, only that match runs as one replacement.

### Two mods changing the same line

When two mods' `at` patches change one game line, the second no longer finds it. The launcher reports "both change line N" and offers to keep either change, when the patch that gives way can run as separate edits. That patch then runs as separate edits and skips only that edit (warning `hunk_skipped:<n>`). A compatibility patch records the choice with [`skip_hunks`](#skipping-one-edit-of-an-at-patch). QuarterMaster never merges two changes to one line.

## Order and failures within one file

- `on_failure = "skip_mod"` skips the rest of that mod's patches **in that file only**, as the game patches each file when it loads it.
- `on_failure = "abort"`, when the patch fails, stops the game with a Lua error as it loads that file. The launcher shows it as an error before launch.
- Copy patches run before the file's pattern and regex patches, which can then patch copied code. There are two exceptions:
  - A copy whose `after` names a pattern or regex patch of the file, or a mod's patches as `other_mod:*`, runs after it.
  - A copy that such a patch's `before` names by id runs after that patch. A `before = ["mod_id:*"]` never moves that mod's copies.
- QuarterMaster adds a block at the top of `main.lua` (the Steam safety code) and one at the end. A `prepend` copy goes below the first, an `append` above the second. An append ending in a top-level `return` stays last (`copy_after_footer:return`).
- No patch can match lines QuarterMaster adds to `main.lua`.
- QuarterMaster changes two lines in place: the save folder line in `conf.lua` and the score upload in `includes/external.lua`. They work as `before` or `after` lines. A patch that would remove or rewrite one is not applied there (`matched_qm_startup_code: skipped`).

## Code checks

The launcher reads the patched code in the order the game runs it and flags combinations that probably don't do what their authors meant. These are warnings and notes, and none blocks a launch. A file that no longer compiles is a separate error.

To silence a finding you have checked, list `<check>:<name>` (or `<check>:*`) in `mod.json`, with the name from the last column:

| Check | Raised when | `<name>` |
|---|---|---|
| `redefined_global` | Two mods define one global function and the later never calls the other. | The global |
| `double_hook` | Two mods wrap one global function and the later wrapper drops the earlier: it copied the function too early, or never calls its copy. | The global |
| `capture_before_define` | A patch copies a global (`local orig = someFunction`) before another mod defines it, so it holds the old value or nil. | The global |
| `table_literal_reset` | A patch sets a shared global table to a new one (`modSettings = { ... }`) after another mod added fields. Write `modSettings = modSettings or {}`. | The table |
| `shared_file_writer` | Two mods write one file and one doesn't read it first in that function, dropping the other's data. A note when both read first. | The file name as in the code (`example_settings.lua`) |
| `key_collision` | Two mods' key handlers act on the same key and modifiers. `config.toml` keybinds (Controls screen) are not flagged. | Modifiers (order alt, ctrl, gui, shift) and key (`ctrl+f9`) |
| `name_collision` | Two mods add a button with one label (a click calls the global `<label>Button`), or use one `menuPage` number the game doesn't. | `<label>Button` or `menuPage=<n>` |
| `shared_field` | Two mods set one field the game never sets, on a soldier, the player or another game table. A note. | The field (`pathQueue`) |
| `dead_code` | A patch adds code in a branch that never runs (`if false then`, `if(1 == 0) then`). A note when a patch puts the game's own code in one. | The function, or the file outside named functions |
| `early_return_shadow` | A patch adds code after another patch's unconditional `return` in one function (a `return` inside an `if` doesn't count). | The function, or the file outside named functions |
| `bypassed_hook` | A mod's `at` patches took a call or test out of every game line that had it, and another mod still calls or tests it the old way. | The function or the test as shown (`calcDamage`) |
| `block_balance` | One mod's pattern patches on a file open more blocks than they close, or the reverse. | The file (`main.lua`) |
| `moved_scope` | Previewing a fix: it moves a patch's code into another function, which runs at another time with other locals. | The function it moves into |
| `free_name_changed` | Previewing a fix: a name the moved code uses means something else at the new place. | The name |

`block_balance` also catches a pair of patches where one opens a block and the other closes it: the file breaks when one is off or fails.

Silenced findings in `mod.json`:

```json
{ "overrides": ["redefined_global:loadModSettings", "key_collision:ctrl+f9", "early_return_shadow:*"] }
```

Either of the two mods a finding names can silence it. This `mod.json` list is unrelated to `[[overrides]]` in `qm.toml`.

The checks read tokens and blocks, not full Lua, so unusual code can fool them. They miss names built at run time.

### Checking in the running game: a diagnostic test run

In the launcher, **Diagnostics > Trace globals...** starts the game once with tracing on. Each field takes up to 50 names, separated by commas:

- **Globals to watch.** Plain names only, no `Table.name`. Until the end of the first frame, each new value one of these gets is listed in order, with the file, line, mod and patch that set it (or the game's code). Two mods setting one name is the usual reason a mod's function disappears.
- **Functions whose callers to count.** Names as `name` or `Table.name`. After loading, each counts its callers for the rest of the run. This shows whether your hook runs once per event or more often.

The first field starts with the plain names from `redefined_global`, `capture_before_define`, `double_hook` and `name_collision` findings. The second starts with those from `double_hook`.

The run uses the whole profile, backs up the save first and loads more slowly. The result stays in the profile's run log. Normal launches are never traced.

## What isn't supported

- Anchors on copy, module and one-replacement `at` patches ([what can take anchors](#what-can-take-anchors)).
- Stacking a one-replacement `at` patch, which has no block. As separate edits, its new lines stack.
- Stacking a regex that replaces text or inserts inside a line.
- Merging two mods' changes to one line, and `on_failure = "skip_mod"` across files.
- Moving an appended copy above a `return` at the end of a file. The launcher's compile check reports the file before a launch and names the patch.
- Gating a single entry on a QuarterMaster version.

---

# Compatibility patches and adjusted copies

**A**, **B**, **site** and **block** are defined in [Working with other mods](#working-with-other-mods).

## Compatibility patches

A compatibility patch is an ordinary mod that changes *other* mods' patches so they work together. It has a `mod.json`, a `qm.toml` with `[[overrides]]` entries, and patches of its own if needed.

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

The easy way to make one is from fixes in the launcher ([next](#making-one-from-fixes-in-the-launcher)), which also writes the hashes.

Template: [`compat-patch`](#starting-from-a-template).

### Making one from fixes in the launcher

This is also the only practical way to get fingerprints and site hashes.

1. Fix the conflict in the launcher. These fixes can be saved: turning off or ordering patches, anchoring a patch on another mod's code, running an `at` patch as edits, keeping one of two changes to a line, ordering blocks at a shared line, and picking whose files load in the Assets view.
2. Choose **Save as compatibility patch...** on the fix in **Mods > Patches > Fixes**.

Each save makes a mod from one fix. To ship several, copy their entries, `requires`, `load_after` and `qm_features` into one mod.

- The id is `compat_<mod>_<mod>`, with a number behind it when that is taken. You choose the name.
- `requires` and `load_after` list every mod the fix touches, at your version or newer. `qm_features` lists what its `qm.toml` uses.
- The fix becomes one `[[overrides]]` entry with its fingerprint, explained in a `README.txt`. An Assets view choice becomes one `[[asset_choices]]` entry per file it decides, if it leaves any file out.
- The launcher saves only when the profile with the new mod instead of the fix gives the same game code in every file.
- Saving installs the mod, turns it on and removes the fix it replaces. **Undo** brings the fix back and turns the mod off; the mod stays in the library.

Load order changes and [adjusted copies](#adjusted-copies) can't be saved. Resume a paused fix, and turn on the mod a fix applies to, first. The result is an ordinary, shareable mod folder.

### Override keys

`[[overrides]]` needs `overrides` in `qm_features`. Some keys need a name of their own as well:

| Keys | Also need in `qm_features` |
|---|---|
| `anchors`, `sites`, `replace_anchors` | `anchors`; on a regex patch also `regex_anchors` |
| `apply_as` | `apply_as` |
| `skip_hunks` | `skip_hunks` |
| `stack_below`, `stack_above` | `stack_rules` |

An entry can have these keys:

| Key | Meaning |
|---|---|
| `patch` | The patch to change, `mod_id:patch_id`; not `mod_id:*`. Required. |
| `disable` | `true` turns it off. |
| `priority` | A new priority. |
| `before`, `after` | Patches it runs before or after; `mod_id:*` works here. |
| `anchors` | Anchors, tried before the author's. |
| `replace_anchors` | `true` drops the author's anchors. |
| `sites` | Which sites the anchors apply to. |
| `apply_as` | `"edits"` or `"literal"`, for an `at` patch. |
| `skip_hunks` | Edits of an `at` patch that don't run, so another patch's change stays. |
| `stack_below`, `stack_above` | At a shared line, put its block below or above another patch's. |
| `stack_site`, `stack_side` | The line and side of a stack rule. Optional. |
| `fingerprint` | The patch's content when the entry was written. Optional, recommended. |

An entry must make a change; `fingerprint`, `stack_site` and `stack_side` alone don't. An unknown key (a typo such as `disabled`) makes the whole entry invalid, so a half-read entry never applies. The rest of the mod still loads. Inside `anchors` an unknown key is only ignored, and an anchor with an unreadable value is skipped by itself.

An entry applies only when the compatibility mod itself `requires` every mod it names, so a mod only changes mods it was built for. An entry that fails this is ignored and reported.

- Names count in `patch`, `within`, `before`, `after`, `stack_below`, `stack_above` and the `keep` of `skip_hunks`.
- Mods match by id (any case) or `provides`.
- `load_after`, `recommends` and `suggests` don't count, nor does a mod that only a required mod requires.

### Fingerprints

```toml
[[overrides]]
patch = "other_mod:old_halt"
fingerprint = { anchor = "<32 hex>", payload = "<32 hex>" }
disable = true
```

- `anchor` hashes where the patch goes: target, pattern, position and `times`.
- `payload` hashes its code.
- `source` and `ordinal`, which the launcher also writes, are the patch's file and its number there. They tell equal patches apart and are not hashed.

Ids, names, priorities and `before`/`after` are not hashed either.

If the other mod changes that patch, the entry switches off. If the patch only got a new id, the entry finds it by content. Without a fingerprint, the entry applies to any patch with that name.

### Stack rules

A stack rule keeps one patch's block below or above another's at a shared line. Blocks of other patches can stand between them. It beats a `stack` hint and works in every stacking mode.

```toml
[[overrides]]
patch = "example_mod:require"
stack_below = "other_mod:load_module"
stack_side = "after"
```

- `stack_below` or `stack_above` names the other patch.
- `stack_site` limits the rule to one game line. It is `{ context = "<32 hex>", ordinal = 1 }`, written by the launcher's stack view. Without it, the rule acts wherever both blocks meet.
- `stack_side` is `"before"` or `"after"` the line. Without it, the rule acts on both sides.

Where placements disagree, the strongest wins: the player's own rule, then a compatibility patch's, then dependency order, then the author's `stack` hint.

### Skipping one edit of an `at` patch

`skip_hunks` records the choice from [Two mods changing the same line](#two-mods-changing-the-same-line):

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

- `ordinal` counts the patch's edits from 0. Kept lines don't count.
- `vanilla` is that edit's pattern lines, trimmed. It is empty for an edit that only adds lines.
- `fp` is the patch's content.
- `keep` (optional) names the patch whose change stays. Its mod must be in `requires`.

If the patch changed or the edit is gone, nothing is skipped and the entry is reported.

### Choosing whose file loads

When two mods you require replace the same sound, image or font, the one loaded last wins. An `[[asset_choices]]` entry picks the winner for one file. Needs `asset_choices` in `qm_features`.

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
| `key` | The file as the launcher's Assets view names it: folder and name in lowercase, no extension. |
| `group` | Its group in the Assets view: its numbered set (`sounds/garand#`) or folder. Optional. |
| `winner` | A mod id, `faction:<faction id>`, or `vanilla` for the game's file. |
| `leaves_out` | Per other source, the files it doesn't load. Write a mod id exactly as its `mod.json` has it. |

`leaves_out` does the work: the game skips the files listed there. List every other source's file, or the one loaded last still wins. For a mod, list its `assets/...` files. For a `faction:` source, list the game names it leaves alone.

The winner's mod and every mod under `leaves_out` must be in `requires` (a faction counts as its mod). The entry does nothing while the winner's mod is off.

The player's own choice for the file or its group beats the entry. Without `group`, a player's choice for the whole group does not beat it. Of two compatibility patches naming one file, the [later one](#who-wins-and-what-the-player-sees) wins. The Assets view shows the file as chosen by your mod.

### Who wins, and what the player sees

The player's own fixes win, then compatibility patches, then the author's keys.

When two compatibility patches change the same thing, the later one wins. That is the later in the load order. `priority`, `apply_as` and the anchors have one winner. `disable`, order rules, stack rules and skipped edits from several compatibility patches add up; of two order or stack rules that contradict each other, the later one holds.

A compatibility patch's `disable` beats every player fix except an [adjusted copy](#adjusted-copies) of that patch, which runs in its place.

Each entry's status shows in the game log, `patch-report.json` and on the launcher's Patches page:

| Status | Meaning |
|---|---|
| `applied` | In effect. |
| `rejected_not_required` | Names a mod this mod doesn't require. Ignored. |
| `waiting` | The target mod, or an asset choice's winner, is off. |
| `target_missing` | The target mod has no such patch. |
| `suspended_drift` | The patch changed since the entry was made, or several patches could be meant. Off. |
| `superseded` | A later compatibility patch, or a later entry of this one, changes the same thing. |
| `superseded_by_profile` | The player's own fix on that patch wins. |
| `invalid` | Unreadable (unknown key, bad name, no change). Skipped. |

## Adjusted copies

A player can replace one of your patches with an adjusted copy on a line they pick in the launcher. Copies live in the profile; `qm.toml` has no key for them.

- A copy runs as the original's mod, in the original's place. That mod's `on_failure = "skip_mod"` covers it. `mod_id:*` rules match it, except a compatibility patch's. A crash in it names the mod, the copy and its fix.
- A copy's lines match only their exact text: `*` and `?` are not wildcards.
- A copy applies as many times as the original.
- Copy and module patches can't be copied.
- A copy of a regex patch is a pattern patch inserting the regex's text. Only a regex that inserts whole lines (its payload ends in a line break, its position is not `at`) and reads no part of its match (no capture group or `root_capture`) can be copied. Any other regex is moved with an anchor instead.
- A copy doesn't run while its mod is off, failed to load or is missing.
- No compatibility patch can change a copy.

---

<!-- group: Testing and publishing -->

# Testing and debugging

## A working loop

1. Keep your mods in a workspace folder, one subfolder each, and set it in **Settings > Paths** (a missing folder is created). Then pick a side (below).
2. After each change, run `qm lint <mod>`, or save in [QM Engine](#qm-engine), which runs the same check. It catches a pattern that no longer matches without starting the game.
3. Launch from the launcher or with `qm launch`.
4. Read the log, or watch it live in [debug mode](#debug-mode)'s console window.

`qm watch` runs `qm validate` on the workspace mods after each save. On the Library side it copies them into the library first; on the Workspace side the library links to them. It watches `.lua`, `.toml` and `.json` files, and the images, sounds, fonts and `.txt` files in `assets` folders. With `--relaunch` it then starts the game too. A game it started itself is closed and started again, by force if it does not close within ten seconds. Any other running game is left alone.

Test a change kept to one [game mode](#game-modes) in that mode, and in one other to see it stays out. Classic's standard start reaches a battle fastest; [The modes](#the-modes) says how the others start.

### Library or Workspace

A workspace folder adds a second set of mods to the launcher, with profiles of its own. The left pane lists the profiles in use and, folded below them, **Workspace** (or **Library**, when the workspace is in use). Pick a profile there to change sides: it sets which mods the launcher shows and the game runs, and restarts the launcher.

| Side | Mods | Profiles |
|---|---|---|
| Library | Your installed mods. | Your normal ones. |
| Workspace | Only the workspace mods, run from their folders, so an edit is in the next launch. | Its own. |

**Sync now** (Settings > Paths) does different things on the two sides:

- On the Library side it copies the workspace mods into the library. For an empty library this happens once by itself. Mods you uninstall stay out until you sync.
- On the Workspace side it rereads the folder after you add or remove a mod. To remove a mod, delete its folder.

The workspace folder can't be changed or cleared on the Workspace side. Both sides share the save slots.

Subfolders starting with `_` or `.` aren't mods. **Write the game's files here** (Settings > Paths) fills `_game_dump` in the workspace folder with every file in the game's archive (code, images, sounds, fonts).

`qm sync-workspace [<folder>]` copies a folder's mods into the library. Without a folder it takes the one set in Settings. On the Workspace side that one is linked, not copied.

## Debug mode

Turn debug mode on with the **Debug mode** switch (Settings > Launch), `-debug` or `--debug` on the game's command line, or the environment variable `QM_DEBUG=1`.

Where the command line goes depends on how the game starts:

- When the launcher starts `mnb.exe` directly, use **Launch arguments** in **Manage profiles**.
- When it starts the game through Steam, use Steam's launch options.
- A shortcut to `mnb.exe` works only for a [hand install](#old-mods-folders-and-manual-installs). The launcher keeps QuarterMaster in the game folder only while the game runs.

In debug mode a console window shows the log live, including everything the game and mods `print`. Every Lua file the game loads is dumped, patched or not. Without debug mode there is no console window, and only the game files your mods or QuarterMaster change are dumped.

Debug mode also turns on the dump functions (`qm.dump_game_files`, `qm.dump_patched`; see [the `qm` Lua module](#the-qm-lua-module)) and these keys:

| Key | Writes | To |
|---|---|---|
| Ctrl+Shift+D | Every original Lua file of the game | `Mods/qm/game-dump/` |
| Ctrl+Shift+Alt+D | Every game file: scripts, images, audio, fonts | `Mods/qm/game-dump-full/` |
| Ctrl+Shift+P | Every Lua file with all patches applied | `Mods/qm/dump/` |

The keys cover the whole game, files not loaded yet included. When an enabled mod has a `config.toml`, they can be rebound under a **QuarterMaster** tab on the Controls screen.

`require("qm").debug` is `true` in debug mode, so you can keep noisy logging out of players' games:

```lua
local qm = require "qm"
if qm.debug then
  print("[ExampleMod] squad size is " .. tostring(squadSize()))
end
```

Template: [`debug-page`](#starting-from-a-template).

## Developer commands

The game's AI overlay is off in the released game, and its F5 sets off an artillery shell at the pointer in a battle. For testing, QuarterMaster can unlock the overlay and put an air strike switch on F5. A player would call these cheats. Turn them on with the **Developer commands** switch (Settings > Launch), `-dev` on the command line, or `QM_DEV=1`.

| Key | Does |
|---|---|
| F1 | Shows or hides the AI overlay: each soldier's decisions as text above him, also printed to the log. |
| F5 | Turns the dev blast on or off. While it is on, a right-click in a battle calls an air strike on that spot. |

The overlay's text needs the game's Floating text option. While the overlay is on, the tactical view (F9) also puts labels over spotted enemies and over Allied soldiers you don't control. Those labels don't need the option.

The dev blast does nothing while a battle condition grounds Allied aircraft.

When an enabled mod has a `config.toml`, both keys are also under the Controls screen's **QuarterMaster** tab. `require("qm").dev` is `true` while they are unlocked. Debug mode and developer commands are independent.

Game files: `main.lua` (`love.keypressed`, `love.mousereleased`), `includes/urb_engine.lua` (`aiDebug`, `p38Strike`), `includes/mnb2.lua` (`floatyText`), `includes/tacticalIntent.lua`.

## Files QuarterMaster writes

These files are in `Mods/qm/`. With the launcher, the game folder has a `Mods` folder only while the game runs. After that, look in `Mods/qm/` inside the active profile's folder (**Settings > Folders** opens it). The launcher makes that folder anew at each launch and when the profile changes, so copy out what you want to keep.

| Path | Holds |
|---|---|
| `log/latest.log` | This run's log: mods loaded, patches applied or missed, and everything `print`ed. |
| `log/err.log` | Errors, and printed lines with "error", "traceback" or "attempt to" in them. |
| `log/prev.log`, `log/prev_err.log` | The same two files from the run before. Only on a hand install. |
| `log/crashes/` | Two files per [crash](#crashes): the report (`.json`), and a `.log` with the error and the whole log so far. |
| `patch-report.json` | Every patch, override and anchor's outcome as data, and the run's warnings from QuarterMaster's Lua. |
| `game-dump/` | Game files before patching: those your mods or QuarterMaster change. In debug mode, every Lua file loaded, or all of them after Ctrl+Shift+D. |
| `dump/` | The same files after patching, to read your patch in place. Beside each file your mods patch, a `.json` says which patch wrote which lines. |
| `game-dump-full/` | The whole game archive, after Ctrl+Shift+Alt+D in debug mode. |
| `load-order.json` | The active profile's mods, order and fixes, written by the launcher. |
| `blacklist.txt` | Names in `Mods` to skip, one per line. You write this file yourself. |

The launcher keeps a copy of each crash report (the `.json`) in its own logs folder.

With the launcher, put `blacklist.txt` in the profile's folder; it is copied into `Mods/qm/` at each launch. One in the profile's `overwrite/qm/` counts too, but goes when the overwrite folder is cleared. The launcher names each mod's folder by its id, so list ids.

## Common problems

| What you see | Likely cause | Fix |
|---|---|---|
| "resulted in no matches" (log), "had 0 matches" (lint) | The `pattern` isn't in the target file, or another mod changed the line first. | Recopy the line from `game-dump/`; check `target`. `dump/` shows what other mods made of it. |
| "resulted in N matches, wanted M" (log only) | `times = M` is set and the pattern is found another number of times. Matches past M are ignored. | If it is found too often, lengthen the pattern. If too seldom, check it against `game-dump/` or correct `times`. |
| A syntax error in a game file stops the game | A payload left the file unbalanced: a missing `end`, or an `at` patch that removed one. | Open the file in `dump/` at that line. |
| "attempt to call a nil value" for your function | It ran before your module was required, or isn't global. | Check patch order; make the module global (`_G.ExampleMod = ExampleMod`). |
| "attempt to index global 'player'" | Code at a file's top ran before `love.load` made `player`. | Move it into a function called later. |
| A setting is always on | `modSettings.x` or `player.option_x` tested for truth: they hold 1 or 0, and 0 is true in Lua. | Compare with `== 1`, or use `QM.settings`. |
| A keybind does nothing | `on_trigger` names something the global table can't reach. | Make the module global; check the spelling. |
| The mod doesn't load | A missing `requires`, a failed feature gate, or a `mod.json` or `qm.toml` that can't be read. | The log and the launcher say which. |
| "expected, got nil" in a crash, such as `bad argument #1 to 'draw' (Drawable expected, got nil)` | A name in your data or code is misspelt or never loaded. | The report's values show the name. For an item pool entry, a `[QM][Check]` log line also names the key. |
| `[QM][Check] ... is not a loaded image` | An item pool entry names an image the game hasn't loaded, so it is left out. | Fix the name; the line suggests a close one when there is one. |
| "duplicate key" with a line of `qm.toml`, mod skipped | The next patch's `[[patches]]` and `[patches.<type>]` lines are missing, so its keys fell into the patch above. | Add the two header lines above the line named. |
| A replacement image looks stretched | Its proportions differ from the original's, whose box it is fitted to. | Match the proportions, or size it under `[sprites]`. |
| A new image is far too large | With no original to size it by, it shows at its pixel size. | Add a `[sprites]` rule: `scale`, `like` or `size`. |

Game files: `main.lua` (`love.load`).

## Crashes

When Lua code crashes, QuarterMaster saves a report in `Mods/qm/log/crashes/`. It holds:

- what the error usually means
- the mods it points at, and how sure that is
- the values on the failing line
- the call stack, with each step's owner
- the log's last lines

For a crash at startup (a module that doesn't compile or fails when required) or in a faction's `hooks.lua`, the report quotes the failing line of your file. The game's crash screen adds a summary under "QuarterMaster Crash Attribution" that names the report. Both are always in English, so any player can send one to a mod author.

The failing line is often only where bad content surfaced: a misspelt name in a mod's data can crash the game's drawing code. The report therefore also looks at where the values came from and what ran before:

| Finding | Means |
|---|---|
| A patch wrote the failing line | That patch's code failed (high confidence). |
| A mod's code was running | A mod's module, or a line its patch wrote, is on the call stack: at the failing line (high) or further up (medium). |
| A value came from a mod | A value on the failing line is in a mod's `qm.toml` or `faction.toml` data, or a mod passed it to a `QM` function such as `QM.Pools.edit`. High for a name looked up and not found, else medium. |
| QuarterMaster's own code failed | The report names the QuarterMaster file and line, and the mod that called it (medium). If it names no mod, please report it as a QuarterMaster bug. |
| A warning shortly before | The log named a loaded mod in a warning just before the crash (low). |

A report with no finding says so and blames no patch. It also lists what mods gave besides patches (Lua modules, data tables, a `faction.toml`, `assets/` files), none of which shows on a game file's line.

The launcher's crash list shows the findings, with values, call stack and earlier log lines under Details. It offers to turn the suspect off when a patch on the line or a high or medium finding names it.

**Find the cause** is on the Health card after a run that crashed or didn't load everything. It runs test launches, each leaving out about half of what is left to test, and backs up the save before each one. It tests, in this order:

1. the crash's suspect
2. the mods the findings name
3. fixes changed since the last clean run
4. the crashing file's patches

If all of those are ruled out, start it again and it goes through every mod in the profile. It does so at once when the crash points at none of them.

Give patches ids and keep code in modules: errors then carry your own file name and line.

The Health card's "Last run" also lists problems that didn't crash:

- Errors in mods' files at load. Any `faction.toml` left out comes first: the game ran without that faction.
- Warnings, counted by mod, such as a failed `QM.Events` handler, a `hooks.lua` that doesn't compile, or a faction or `[pools]` name the game lacks. [`QM.Log`](#qmlog-and-qmcheck) adds your own.

---

# Packaging and publishing

## Saves, Steam and safety

QuarterMaster does these for every modded game:

- **Steam stats.** Leaderboard uploads, new leaderboards, achievements, stats and stat resets are off while mods are loaded, so the player's Steam record stays clean. Don't turn them back on.
- **Steam must be running.** Without it, QuarterMaster shows "Steam is not running, or this Steam account does not own the game", closes the game when the box is dismissed, and logs `[QM] Steam did not start`.
- **Save slots.** A new profile starts on the main save slot unless another is picked for it. With **New slot on first launch** it gets one of its own. A slot holds the Campaign, Classic and Mazocore saves with all their copies. The Vanilla profile's slot is never used with mods. A slot used with mods is marked modded for good. One locked as vanilla can't launch with mods.
- **Damaged saves.** The game reads its saves itself and takes the newest copy that reads: the save, `<name>.pending` (written first), `<name>.bak`, `<name>.bak2`, and `backUp.lua` for the Campaign. Copies that can't be read are kept as `<name>.unreadable-<date>` before the next save.
- **Save files a mod loads.** A file loaded with `love.filesystem.load` whose name has `save` in it and ends in `.lua` must return a table. One that doesn't is kept as `<name>.damaged`, and the mod gets an empty table. For the game's own saves it gets an older copy, else a new profile. `[QM] Save guard:` log lines say which.
- **Previous copies.** Before the game overwrites `saveMNB3.lua`, `saveMNB2.lua` or `saveMazocore.lua`, the old file becomes `<name>.prev`, a spare beside the game's own `.bak` copies. QuarterMaster hands it to the game when the save itself is gone. When the game deletes one of these saves, as resetting the Classic career does, its `.prev` goes too.
- **Slots and backups.** A save's `.prev` and the game's own copies move with their slot. Restoring a backup makes the slot's saves the backup's and clears the game's own copies. A backup without a Mazocore run leaves the slot's run alone.
- **Faction saves.** A save made with a faction loads without it ([Players, profiles and saves](#players-profiles-and-saves)).

Fields you add to `player` are saved with the game. Name them after your mod (`player.example_mod_kills`) and expect them missing from saves made before it was installed. They hold plain values only: numbers, strings, booleans and tables of these. With a LÖVE object (an image, a sound) in such a field, every save fails, and the game then refuses to close.

Game files: `includes/external.lua` (`uploadScoresHelper`, `steam_increaseClassicWins`), `main.lua` (`love.quit`), `includes/profileStore.lua`, `includes/urb_engine.lua` (`op_resetClassicButton`).

## Building a release

```bash
qm lint ExampleMod
qm pack ExampleMod --out dist
```

`qm pack` writes `ExampleMod.zip`, named after the mod's folder, and prints its release index entry with the SHA-256. It refuses an `id` the site can't list. It doesn't check the mod, so lint first.

The zip takes every file in the folder except `.bak` files, `.qm-integrity.json`, and files and folders at the top whose names start with `.git`. Keep drafts and source art elsewhere. Inside is one folder named after the mod (`ExampleMod/mod.json`, `ExampleMod/qm.toml` ...), so unpacking into Mods gives `Mods/ExampleMod/`.

Players install the zip from the launcher, or on a hand install drop it into Mods as it is. Don't leave it beside the folder it was packed from: only one of the two loads ([The files in a mod](#the-files-in-a-mod)).

QM Engine's [Release](#releasing) view does all this, and packs only a mod that passes the check.

Before packing, raise `version` in `mod.json`, add a `README.md` (the mod's page), list needs under `relationships`, and set `min_qm` / `qm_features` for newer features.

## Updates

`update_keys` in `mod.json` tells the launcher where new versions appear:

```json
{ "update_keys": ["GitHub:your-name/your-repo#ExampleMod.zip"] }
```

After `#` comes the file attached to your GitHub release, under the same name in every release. Without `#`, the launcher downloads the repository's source at the release's tag. The launcher reads the first `GitHub:` key. Other keys (a `"Nexus:1234"` page id) aren't checked.

For a mod the site doesn't list, the tag is the version, so tag releases `v1.2.0`. A tag that isn't a version offers no update.

For players:

- The launcher checks at startup and every 6 hours. Settings > Updates turns this off, and **Check now** there checks at once.
- Mods listed on the site are checked through its mod list, others through their key's repository. A mod whose key names another repository than the list does counts as not listed.
- A listed mod's repository is asked too, so a release is offered before the site lists it. Its version comes from the release's `qm-release-index.json`. Without that file it comes from a version tag such as `v1.2.0`, which works only when the site lists one mod from the repository.
- A mod with no update key is matched to the list by its id. Its updates are installed automatically only when the player chooses that for this mod.
- Updates show in a note and on the Mods screen (**Updates** filter, **Update all**). **Install mod updates automatically** installs them while the game is closed. A mod's Overview can set this per mod.
- Browse shows the version each install gives, and asks first when it is older than yours.
- The new version replaces the old in every profile, except another profile the player set to a certain version. With **Keep the old version when a mod updates** on, the profile in use moves to the new version and the others keep the old.
- A mod linked to the workspace folder updates from that folder only.

QuarterMaster looks for its own updates in the same checks, and installs one only when asked. **Update and restart** in Settings > Updates downloads the newer release, replaces the launcher and loader together and restarts. The game folder's loader is replaced at the next launch. **Go back to the previous version** restores the replaced ones.

## Listing a mod in the launcher's Browse tab

Published mods appear on the QuarterMaster site and on the launcher's **Browse** page for one-click installs and updates. The site looks for new releases every 15 minutes, though GitHub can delay a run by an hour or two. Players who have the mod hear sooner, as their launcher asks the repository.

Listing takes three steps. If you register the repository in step 1, open the pull request last: it is refused until steps 2 and 3 are done.

Template: [`publish-ready`](#starting-from-a-template).

### 1. Make the repository findable

Either:

- **A topic.** Add the topic `quartermaster-mod` to your GitHub repository (the gear next to "About"). Mods found this way are marked **Discovered**.
- **A registration.** Open a pull request on [gamiseus.github.io](https://github.com/Gamiseus/gamiseus.github.io) adding one file, `registry/<owner>.toml`, named after your GitHub account:

  ```toml
  repository = "your-name/your-repo"
  ```

  It is checked automatically ([What the site checks](#what-the-site-checks)). If every check passes, it is merged for you and the mod is listed, marked **Registered**. One file lists up to ten repositories. To add one later, open a pull request adding it to your file.

  ```toml
  repositories = ["your-name/your-repo", "your-name/another-repo"]
  contact = "optional: how to reach you"
  ```

### 2. Add a `[publish]` table

It goes in the `qm.toml` beside the mod's `mod.json`, on the repository's default branch. The game ignores it. A value that breaks a rule below keeps the mod off the list.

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
| `repository` | Your repository's exact `owner/name` (letter case doesn't matter). Required. A fork is listed only once its own `[publish]` names the fork. |
| `asset` | The release file to install, a `.zip` or `.qmpack` by its exact name. Default: the release's first `.zip` or `.qmpack`. |
| `summary` | One line for the list, at most 200 characters. Default: the first line of the mod's description, cut at a word with "…" when longer. |
| `image` | The card's picture: a `.png`, `.jpg`, `.jpeg`, `.webp` or `.gif`, at most 1 MB, cropped to 16:9. Default: the first letter of the mod's name. |
| `channel` | Only `"stable"` for now. |

The `image` file is in the mod's folder in the repository. Subfolders are fine: `"art/preview.png"`. When the file is missing there or over 1 MB, the mod is still listed, with the default in its place.

The site finds `qm.toml` files up to three folders deep: at the repository's root, `mods/<id>/qm.toml` and `<Mod name>/<version>/qm.toml` all work. The mod's id comes from the `mod.json` beside it.

### 3. Publish a release

Create a GitHub release and attach the archive, one of these:

- A `.zip` holding the mod folder with its `mod.json`, as `qm pack` builds.
- A launcher `.qmpack`, which can hold several mods. Export it with **Put every mod's files in the modpack** on. Without that, a modpack only names mods Browse already lists.

The **latest** release is the mod's listing. The site checks that the archive holds a `mod.json` with the id of the folder that published it, and records the archive's SHA-256. The version listed is the one in the archive's `mod.json`, whatever the tag says. An archive over 256 MB can't be listed.

The launcher refuses a download whose hash differs, so never replace a release's files. Publish a new release instead.

**Older releases.** Of your last ten releases, the others that hold the mod are offered too, checked and hashed the same way. When you set `asset`, they must hold it in a file of that name. Players pick one from the card's **Versions**. A picked version installs beside the one they have, for their active profile only. Each version's `min_qm` and `qm_features` show on it, so players see what it needs.

**Betas.** A beta is a release marked **Set as a pre-release** on GitHub, or one whose version says so (`1.2.0-beta.1`, `1.2.0-rc.1`). Always set the mark. GitHub never makes a pre-release the latest, so the listing stays on your finished release. A beta published as a normal release becomes the latest and is offered to everyone. A player on a beta is offered the next beta or the finished release as updates, and everyone else gets the latest release.

### What the site checks

Every release the site offers is checked, however the mod was found. A registration pull request gets the same checks and a comment with the result.

**The pull request** adds or extends exactly one file, `registry/<owner>.toml` (or `registry/<owner>-<name>.toml`), listing only that owner's repositories, each public, not archived and not already registered.

**The mod's id** is 1 to 64 lowercase letters, digits, `_` or `-` (`example_mod`, not `ExampleMod`). Other ids aren't listed. An id belongs to the first repository that lists it, so pick one nobody uses.

**The archive** is read, never run. Lines that are only a comment don't count, but text in quotes does. These are refused, and the comment says where each was found:

| Refused | Why |
|---|---|
| Programs and native libraries (`.exe`, `.dll`, `.so` and the like, however named) | Their contents can't be checked. |
| Compiled Lua | It can't be read. Ship the source. |
| Paths that leave the mod's folder, links, zip bombs, over 10,000 files or 1 GB unpacked | Nothing honest needs them. |
| Code that is downloaded and then run | |
| Code hidden by encoding (long character-code lists, escaped text, decoded text passed to `loadstring`) | |
| Names of Windows command-line tools (`powershell`, `cmd /c`), of places where passwords, keys or browser data are kept, and of Discord or Telegram message hooks | |

These are held for the site's owner to decide on:

| Held | |
|---|---|
| Running programs, deleting or renaming files (`os.remove`, `os.rename`), native code | QuarterMaster rates these High ([the security scan](#the-security-scan)). Say in the pull request what the mod uses them for. |
| System functions reached indirectly (`getfenv`, `setfenv`, `os[...]`, `io[...]`, `package.loaded[...]`, `debug.getupvalue`, `debug.sethook`) | The capability scan can't follow them. |
| Reading where the user's files are (`os.getenv("APPDATA")` and the like) | |
| Network use and run-time code loading in the same file | Code could arrive over the network. |
| Packed code (a line over 4,000 characters, long encoded blocks), a source file over 4 MB or not in UTF-8, scripts the game doesn't run (`.bat`, `.py`), nested archives | |
| A pull request from an account under a week old, or not from the repositories' owner | A public member of the owning organization counts as the owner. |
| A pull request that claims a mod id another repository lists, or takes a repository out of your file | |

Network access, raw file access and run-time code loading alone aren't held. The mod's page lists them under "Can do".

A refused or held release isn't listed. The previous one stays until it is cleared, and its page says a newer release is being checked. A refused or held older release or beta is left out of **Versions**.

Before you publish, `qm lint` shows what the [security scan](#the-security-scan) finds. It doesn't run the site's other checks.

### Several mods in one repository

Give each mod its own folder with a `mod.json` and a `qm.toml` holding `[publish]`. They can share one archive (a `.qmpack`, or a `.zip` with each mod in its own folder) or have one each, chosen with `asset`.

**Helper mods that aren't listed.** A mod can bring the mods it needs without a card in Browse for each:

- Give only the main mod a `[publish]` table.
- Put every mod in the one zip, each in its own folder with its own `mod.json`.
- Name the helpers under `requires` in the main mod's [`relationships`](#relationships).

**Install** in Browse adds every mod in the zip, and the player turns them on. Raise a helper's `version` whenever you change it: an update of the main mod brings the helpers it requires when the zip has a newer version of them. Before QuarterMaster 4.0.0 an update brought the main mod alone; **Reinstall** in Browse brings the rest.

For launchers to offer a new release before the site lists it, also attach a `qm-release-index.json` naming each mod's version and file. `qm pack` prints each mod's entry:

```json
{
  "schema_version": 1,
  "generated_at": "2026-01-31T12:00:00Z",
  "repository": "your-name/your-repo",
  "release_tag": "v1.2.0",
  "mods": {
    "example_mod": {
      "id": "example_mod",
      "name": "Example Mod",
      "version": "1.2.0",
      "asset_name": "ExampleMod.zip",
      "sha256": "<the 64 characters qm pack prints>",
      "size_bytes": 48213
    }
  }
}
```

Every key shown is required.

### The mod's page, and removal

Each listed mod gets a card in the site's list and a page. The page shows its `image`, its README (the mod folder's `README.md`, else the repository root's), the latest release notes as changelog, and `requires` and `conflicts` from `mod.json`. Scripts, frames, styles and plain `http` links are taken out of the README. Its relative links and images point at your repository, from the folder that README is in.

The launcher shows an installed mod's README from its folder, with its `https` images and relative images inside the mod's folder (png, jpg, gif or webp, up to 2 MiB). It shows HTML tags as text, so write pictures and links in Markdown. Ship your README's pictures in the mod's folder so both places show them.

A mod that breaks the rules or harms players goes on the site's denylist.

To unlist your own mod, remove its `[publish]` table. For a repository that isn't registered, removing the topic works too. For a registered one, you can open a pull request removing it from your file, which the site's owner confirms. A file must keep at least one repository, so for the last one remove the `[publish]` table. Installed copies stay on players' machines.

---

# QM Engine

QM Engine is the program for making mods. It comes with the launcher and has a window of its own: open **QM Engine** at the bottom of the launcher's left pane or in the Start menu. Until 4.0.0 it was a page of the launcher's called the Mod Engine. Both windows can be open at once.

It edits the mods in your workspace folder (**Settings > Paths**, see [A working loop](#a-working-loop)), whichever set of mods the launcher shows. With **Workspace** picked there, a saved file is in the next launch. With the library, **Sync now** copies the workspace into it.

The page it starts with lists your workspace mods, each with its kind (patches, faction, assets, or no mod files yet), version and the last full check's result. It leaves out folders starting with `_` or `.`, a folder named `qm`, and links to folders elsewhere. **Library**, under it, opens installed mods read-only. **Copy to workspace** copies one into a new workspace folder named after it (`-2` and so on if taken) and opens the copy. A mod opens as you left it: its tabs, the thing you had picked and edits you hadn't saved, also after a crash. In the launcher, a mod's **Overview** tab has **Edit in QM Engine** for a workspace mod, and **Open in QM Engine** for a library mod.

## The three columns

| Place | Shows |
|---|---|
| Left: **Outline** | What the mod has, by kind: soldiers, weapons, vehicles, patches, sounds and so on, whichever file each is in. |
| Left: **Files** | The mod's files and folders. |
| Middle | The open files and views as tabs. A `*` marks one that isn't saved. |
| Right: **Inspector** | The values of what is picked in the Outline, ready to change. |
| Below | **Problems**, **Search** and **Test run**, opened from the bar at the bottom. While something isn't saved, the bar also has a button for [what changed](#changes-not-saved). |

Drag the lines between the parts to size them. The **View** menu hides or shows each part, and **Reset the panes** puts them back. In a narrow window the Inspector becomes a third tab of the left column. A right click on a tab closes it or all the others, and when the tabs don't fit, a button at their end lists them all. **Help > Keys** (F1) lists every key.

**Outline.** **In this mod** lists only what the mod has. **The game's too** adds everything of the game's that a mod can change; pick one, and the first value you type makes the entry for it. What Lua code makes while the game runs is listed with the file that makes it, and is changed there. A right click on a thing has **Go to its lines**, **Show in Files**, **Rename its id** (F2), **New one like it**, **Duplicate** and **Delete**. **New one like it** makes a new thing based on this one, also on one of the game's. **Copy its values** and **Paste values** (Ctrl+C, Ctrl+V) carry what one thing sets over to another of its kind. Renaming follows the id through the mod's TOML files. Lua files are not changed: the ones that name the old id are listed for you to look at.

**Inspector.** Every property of the thing has a row, with the game's value and yours side by side. For something new, the first column has the values of what it is based on.

- Type a number to set it. `x1.2` multiplies the game's number, and `+25` adds to it, where the key can do that. `+10%` raises the number that stands there now. `-5` takes 5 off, except where a number below 0 makes sense: there it sets it. The Up and Down keys change it by one (Shift: ten). An empty field takes your change out.
- Pictures, sounds, weapons and other names are picked from a list, with pictures where there are any. A picture from elsewhere on your computer is copied into the mod when you pick it or drop it on the window. An arrow beside a name goes to the thing it names.
- Point at a property to read what it does and how its key is written.
- When a file has a mistake, its values stay as they were before it until the mistake is put right.
- **Changed only** leaves out the rows you haven't touched.
- **Compare** shows another thing of the same kind in place of the game's column: your rifle beside the BAR, say. A right click on a row takes its value over.
- Each change is written into the file it belongs to and leaves the rest of it as it is, comments included. The feature it needs goes into `mod.json`.
- **Ctrl+Z** and **Ctrl+Y** take changes back and make them again, in the text and in the Inspector alike. A change to several files is one step.

**New** (Ctrl+N) asks what to make and how:

| How | Does |
|---|---|
| **Change one of the game's** | Opens it in the Inspector with the game's values. |
| **A new one** | Writes an entry with the least it needs. |
| **From an example** | Adds a [template](#starting-from-a-template) to the mod. |
| **With your own code** | Makes a Lua file with a first call in it, and the patches that load it. |

**Files.** Buttons for **New file** and **New folder** stand over the list. A right click on a file has **Duplicate**, **Earlier versions**, **Rename or move** (F2) and **Move to the Recycle Bin** (Del). Files dropped on the window are copied into the mod. Names starting with `.` are hidden. A new file or folder goes in the picked folder, or in the folder of a picked file. A `/` in the name makes the folders on the way. **Rename or move** starts from the whole path, so changing its folders moves the file. Entries in the mod's TOML files that name a renamed file follow it. **Move to the Recycle Bin** can be undone from the Bin.

**Earlier versions.** Each time QM Engine writes a text file, it keeps what the file held before: the last 50 versions, for up to 90 days. **Earlier versions**, also on a right click on a file's tab, lists them. Each shows the whole file as it was, or only what changed since then. **Put this version back** puts one into the editor, to be saved or undone. They are kept in the launcher's data (`engine-history`), not in the mod, and go along when QM Engine renames the file.

## Finding things

- **Go to anything** (Ctrl+P) finds a thing of the mod's or the game's, a file, a view or a menu command by its name. With nothing typed it lists where you were last.
- **Search** (Ctrl+Shift+F) looks through all files of the mod, unsaved edits included, or through the game's code. A line of the game's code opens in the [Patch Studio](#the-patch-studio). In the mod's files, **Replace all** changes every place at once, and one Undo takes it back. **Replace** beside a line changes only that line. With **Pattern** the text is a regular expression, and `$1` in **Replace with** is what its first brackets found: `hp = (\d+)`.
- **Alt+Left** and **Alt+Right**, or the arrows beside **Go to anything**, go back to where you were and forward again.
- In a file, **F12** or a Ctrl+click goes to the thing the name under the cursor stands for. The Inspector shows the thing whose lines the cursor is in.

## Many things at once

A right click on a kind in the Outline, such as Weapons, has **Show as a table**: a row for each thing and a column for each value.

- Type into a cell as in the Inspector: `150`, `x1.2`, `+25` or `+10%`. With several rows picked (Shift+Up and Down, or Ctrl+A for all), it goes into all of them.
- A click on a column's head sorts by it. **Columns** picks which are shown, and **Filter** which rows.
- Copy and paste work with a spreadsheet. **Copy the table** copies all of it.
- **Fill down** (Ctrl+D) puts the first picked row's value into the other picked rows.
- **Changed only** shows the things and columns your mod sets something in.

## Starting from a template

A template is a small, commented working mod for one part of the modding kit. A comment at the top of one of its files, most often `qm.toml` or `faction.toml`, says what it does, what to change first and which wiki section explains it.

Its made-up names (`example_mod`, Example Mod, `ExampleMod`, `example_army`) become yours, in file contents and file names. Names of single things, such as `example_grenade`, stay for you to change.

Ways to use a template:

- **New mod** makes a mod from a template. The button is on the page QM Engine starts with; the **File** and **New** menus have it as **New mod from a template**.
- **Add example**, in the **New** menu, adds a template to the open mod.
- `qm new` makes the same mods as **New mod** from the command line ([Templates](#templates)).

**Add example** asks about unsaved changes first, since it writes into the same files. Both dialogs list the templates by this wiki's groups and pages, with a search box. Each template shows its files and what to try next, and **Read it** opens its wiki section.

**New mod.** The id follows the mod's name until you type your own. The folder is the name with everything but the letters a to z, digits, `_` and `-` taken out. **Create mod** makes the mod, with a `README.md`, and opens the template's main file. Put your name in `authors` in `mod.json`, which says "Your Name".

**Add example.** The template takes the open mod's names, and its parts go in like this:

- Files are copied in. Your own `README.md` and `CHANGELOG.md` stay.
- Patches, config entries and faction sections go into your `qm.toml`, `config.toml` and `faction.toml`, most of them under a comment naming the template. Your faction's id, name and side stay.
- Lists such as `[map]` `types` are joined.
- Needed features go into `mod.json`.

The dialog lists every change first and overwrites nothing. If something clashes, it says so and adds nothing. These clash:

- a file of the same name with other content
- a patch, option or module of the same name
- a table key that both your mod and the example set, unless it is a `faction.toml` key with the same value

**Empty mod** and **A compatibility patch** are whole mods, so only **New mod** offers them.

| Page | Template | Shows |
|---|---|---|
| [What a mod is](#what-a-mod-is) | `empty` | A mod.json and a qm.toml with no patches: the start of any mod. |
| [Replacing art and sound](#replacing-art-and-sound-assets) | `replace-sounds` | Sounds and music replaced by same-named files; larger sound pools. No code. |
| | `sound-lines` | Sound lines: two files for all 35 of the game's contact calls, one file for two of its sets (a soldier down, one bleeding), and the crate jokes silenced. No code. |
| | `replace-images` | A game image at four times its resolution, new images given a size, a replacement lined up with the game's. No code. |
| | `replace-text` | The M1's description from a .txt file, text in the game's code replaced where drawn, and the mod's text in German. A comment says how to replace a font; none is included. No code. |
| [Game modes](#game-modes) | `game-modes` | Changes kept to one mode: enemy waves for Classic and for the Campaign, a weapon changed in Trench mode only, more tactical points in Special operation. |
| [Buffs and perks](#buffs-and-perks) | `object-auras` | Buffs held by map objects, without Lua: woods that slow and hide those among the trees, more where they are thicker; sandbags that hold better and shrug off blasts; barbed wire that cuts; a church that gives morale back. An engineer strengthens the cover round him. |
| [Classes and skills](#classes-and-skills) | `class-skills` | Class skills changed, removed, unlocked earlier, and given your code or another class's skill. New skills: a fourth for riflemen, two past level 3 for medics. Also buffs and a perk. |
| | `faction-classes` | An Allied class renamed with its own weapons, bonus and badge. Class skills changed, borrowed, removed, unlocked earlier and added, one of them plated body armor for gunners. Buffs on a unit, rank and vehicle, two as auras. Perks added, changed and removed. |
| [Resources](#resources) | `resources` | A sniperscope battery for scouts and snipers, sprint stamina, a gunner's rounds spent one a shot, command points for an air recon. |
| [Weapon behaviour](#weapon-behaviour) | `faction-weapon-kinds` | Weapons that behave like others: a reloading AT rifle fired prone, a quiet SMG, a rocket launcher, Boys rifle loot replaced, a rifle firing the odd grenade, a bayonet, a guided missile. |
| | `weapon-behaviour` | QM.Weapons on game weapons: a quiet night-sight kind on the M1 Carbine and Sten, the PzB 39 bursting like the Boys rifle, an M1 bayonet, an M1919 that hurts armored cars, and a rifle of the mod's own that fires a beam. |
| | `faction-era-weapons` | Weapons of another era: a sabre that charges, a bow whose arrows hurt only the soldier they land on, a musket that is slow to load, smokes and fires in volleys, a cannon ball that hits everyone along its line, and an ability that fires every musket at once. The Allied riflemen draw the three weapons. No gun fires the cannon ball until you add that. |
| [Ordnance](#ordnance) | `ordnance-tables` | Grenades, mortars, barrages, air strikes and supply drops without Lua: a frag replacement also on a class skill, a rifle grenade, heavier fire support, commander abilities (barrage, heal, reveal, rifle platoon), battle conditions. |
| | `custom-grenade` | A grenade and a rifle grenade with their own sprites and explosions, each on a class skill; the Axis fire the rifle grenade in place of theirs. |
| [Fire support](#fire-support) | `fire-support` | A heavy mortar for riflemen and the Axis; a barrage, bomber run and supply drop as fourth skills; a rocket barrage, a Lua radio check and the spotter plane offered more often as commander abilities. |
| [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | `drones` | Drones without Lua: one circling a clicked spot that dives on the nearest vehicle, a grenade dropper on the radio operators' fourth skill, a battle condition with enemy diving drones all battle. |
| | `aircraft` | Landing aircraft without Lua: a medical one that heals around a clicked spot and leaves a medic, a transport with six paratroopers, and a battle condition whose supply aircraft bring two crates each. |
| [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns) | `vehicle-overlays` | Images on game vehicles without Lua: an open hatch on the Sherman's turret, a back-deck machine gun that tracks targets and flashes, dust while moving, a sweeping half-track searchlight. |
| | `vehicle-guns` | Vehicle guns firing the mod's rounds, without Lua: a top-attack guided missile from the Allied M5 anti-tank gun, an unguided rocket from the German Pak 38. |
| | `vehicle-turrets` | Turrets without Lua. The Sherman gets a bow machine gun, and a cupola on its turret with its own targets, machine gun and commander. The Puma gets a rocket launcher paired with its cannon, the Churchill a flamethrower in its hull, and the M10's gun is fixed in its hull. |
| [Campaign maps and waves](#campaign-maps-and-waves) | `campaign-maps` | Which game map builder makes each Campaign battle, without Lua: a ruined-town first battle with no landing, towns and ruins for some sectors, no snow, sand patches on the Hurtgen Forest's ground, and a shorter war (commented out). |
| | `waves` | Enemies by Classic wave and Campaign sector, without Lua: SS and Fallschirmjäger mid-game, a late Tiger, a forest of Jäger and snipers, Volkssturm everywhere, more soldiers and vehicles in the Ardennes. |
| [Objectives](#objectives) | `objectives` | Battle conditions that set tasks, like the game's LINK UP and SECONDARY DUTIES, without Lua: demolition, a wounded soldier to bring back alive, a crossing to hold, a time limit, a crate to carry; most for double experience or none. |
| [Making a game mode](#making-a-game-mode) | `own-game-mode` | Holdout, a game mode with a card on the main menu and a save of its own: five battles to hold a ruined town in eight days, with the attacks, the end of a battle and what follows it in Lua. |
| [Scenes](#scenes) | `scenes` | A camp to walk about in between battles: a shop, a sergeant to hire, a door to the command post, a chart to zoom into, and a truck to the next Campaign battle. |
| [Map types](#map-types) | `map-types` | Map types without Lua. One is an old town, then cobbled city blocks with high-ground rooftops, then ruins; it comes in one Classic battle in two and in the Campaign's Aachen battles. The other is a market town with streets both ways, which no battle uses until you list it. |
| | `map-groups` | Groups without Lua: woods of oaks and pines in patches, kept off the roads, with rocks and bushes round the oaks, and hay bales and fences along the edges; a village of lanes and a cobbled high street with houses along it. |
| | `map-prefabs` | Prefabs and lines without Lua: farmyards of a barn, bales and a cart put down together, fenced round with gates where the farm lanes cross; a bending farm track the lanes end at; walled compounds with barrel towers. |
| [Map objects](#map-objects) | `placed-objects` | Map objects placed without Lua: log walls in the mod's image, tank traps, a farm truck with its own wreck. One battle condition wires the front and leaves a steadying ammo crate, another sets farms alight. A commander ability builds a wall where clicked. Cars, churches and trees get new looks. |
| [Structures](#structures) | `structures` | Window, door and broken walls in the game's church and ruins, without Lua: sight only through openings, cover under the window, beside altar and pew, either side of the ruined wall. |
| [Battle screen](#battle-screen) | `battle-screen` | Teams of two in place of the squad's faces, buttons with a price, a menu and a target, a crate that opens a panel when clicked, and a line drawn with the right mouse button that the selected soldiers take up. |
| [Zones and spawns](#zones-and-spawns) | `zones` | Ground to hold, without Lua: a village the enemy holds, with soldiers in it and more coming until it is taken; camps that send out soldiers until their tents are destroyed; a bog walked round; stragglers from the far end on any Campaign map. |
| [Particles and decals](#particles-and-decals) | `draw-layers` | The player's soldiers drawn over the enemy's, an arrow over each selected soldier that no roof hides, and sparks of the mod's own where a soldier falls. |
| [Civilians](#civilians) | `civilians` | Civilians without Lua: townspeople who flee gunfire and can be hit by strays, a penalty for killing one, hidden fighters among them at Aachen. |
| [Faction mods](#faction-mods-factiontoml) | `faction-minimal` | A faction that takes over the Allied side with a new name. No art, no code. |
| | `faction-names-text` | Soldier names from text files, vehicle call signs, a game text, the opening's words, rank names with each promotion's skill. |
| | `faction-grenades` | A grenade with its own explosion replacing the frag and on a class skill, a rifle grenade replacing the game's, a heavier rocket for the engineer's bazooka, a satchel charge that can go in through doors and windows, a reskinned contact frag. |
| | `faction-fire-support` | Heavier mortars and barrages, a bomber run skill, lighter strafing, the faction's own supply crates. Commander abilities: barrage, tank, squad buff, aid station, recon flight, rifle platoon. Battle conditions that change numbers, darken the battle or ground planes. |
| | `faction-hooks` | A faction's Lua for what the file can't express: run once, and on every soldier, weapon and vehicle made. |
| | `faction-reader` | A code mod that asks which faction holds each side and what its weapons and vehicles are called. |
| | `faction-both-sides` | One faction for both sides: a German side with its own rifle and tank name, an Allied M20 with its own wreck, a shared grenade. |
| [Faction art and sound](#faction-art-and-sound) | `faction-art` | Soldiers drawn with the faction's own frames, variants and class looks; a reskinned Sherman; its own voice lines; game images and sounds replaced while it is active. |
| [Faction vehicles and weapons](#faction-vehicles-and-weapons) | `faction-weapons` | A game weapon reskinned with new art, sound and stats, a new weapon based on another, weapon and loot pools, a weapon swapped in everywhere, and the weapons the Standardization condition hands out. |
| [Changing game code](#changing-game-code-qmtoml) | `first-patch` | One pattern patch: a game line found and your code put after it. |
| | `pattern-patches` | Pattern patches in the three positions, a two-line pattern, and short-form patches grouped for the Patches page. |
| | `regex-patch` | Regex patches: a number in game code set from a variable, and a line added inside a function. |
| [Adding your own Lua files](#adding-your-own-lua-files) | `module` | Your own Lua file, loaded with the game and run every frame, that wraps a game function and reads names from a text file, plus functions added to a game file. |
| | `code-recipes` | Battle code: shorter waits between Classic waves, a timed message, an on-screen button costing tactical points, sandbags where you click next, reinforcements, the wounded patched up each wave. |
| [Events, saves and the AI](#events-saves-and-the-ai) | `events` | Lua answering the game's events: battle start, waves, save, load, soldiers and vehicles arriving, kills, promotions, battle result. Also changes to the vehicles the game sends (one with its own wreck), and a fog condition. |
| | `mod-save` | Values kept in the save with QM.Save: the squad's kills across the slot, shown after each battle with QM.Debrief, a record of battles won and how, and a ribbon at 500 kills. |
| | `ai-hook` | The Axis steered with QM.AI: snipers that pick out officers and radiomen and stay put, officers stopping to watch the enemy, a rush each wave, a section in formation that holds its fire, tanks hunting Allied vehicles. |
| | `wounds` | A vest that halves shots and fragments, and a sniper's poison that takes health for ten seconds, with QM.Damage. A shield on vehicles, and a Tiger with a weak rear. A big sergeant who is easier to hit, with `[bodies]`. |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | `options` | Options under Settings on QuarterMaster's page and in the launcher, read from Lua: a checkbox, a choice, a button, a submenu, an option shown only when it applies, a locked row, a text row. |
| | `keybind` | Two keys that run your code, one of them an order to the selected soldiers; players can rebind them in game. |
| | `mod-operations` | Operations cards: one opens a page with a button, the other a screen the mod draws. |
| | `menu-pages` | Draws on the main menu and in place of the credits, beside any other mod that changes the menus. |
| [Working with other mods](#working-with-other-mods) | `other-mods` | Patches sharing lines with other mods: above or below their code, needing another patch, anchored on another mod's code, keeping lines others need. |
| [Compatibility patches and adjusted copies](#compatibility-patches-and-adjusted-copies) | `compat-patch` | A small mod making two others work together: it turns one patch off, orders another and anchors a third. |
| [Testing and debugging](#testing-and-debugging) | `debug-page` | An Operations card and page for the mod's author, shown only in debug mode. |
| [Packaging and publishing](#packaging-and-publishing) | `publish-ready` | A mod with a README, changelog, update source and [publish] table, ready for the Release view. |

## Editing

The editor colors Lua, TOML, JSON and Markdown. **Ctrl+S** saves, and **Ctrl+F** finds and replaces. A mark beside the number shows a line that isn't saved yet. **Save all** (Ctrl+Shift+S) saves every open file and what is unsaved in the other views. Suggestions come as you type, or with **Ctrl+Space**:

| In | Suggests |
|---|---|
| `qm.toml`, `qm/*.toml` | The file's top-level keys, and the keys of its tables, also of those you name (`[buffs.woods]`) and of lists (`[[ordnance]]`). In a key's value: the words it takes, and the weapons, buffs, sounds, files and other things it can name. |
| `faction.toml` | The file's top-level keys, the keys of its tables and what goes in them, as for `qm.toml`. |
| `structures.toml` | A profile's and a zone's keys, with the kinds and facings beside them. |
| `sounds.toml` | `sound_lines`, and a line's keys (`files`, `replaces`). |
| `mod.json` | The manifest's keys, after the opening quote. |
| Lua files | QuarterMaster's functions with their arguments and what they do (`QM.Sounds.play`), the game's global functions and tables with their file and line, and Lua's keywords. |

Rest the pointer on a key to read what it does and the game's value there, or on a function's name for its arguments. A tab opens again at the place you left it.

Keys and descriptions come from the site's [editor schemas](#editor-schemas). Files keep their line endings and UTF-8 byte order mark.

### Changes not saved

**N not saved** in the bar at the bottom opens a list of what changed since the last save: each place with its lines before and after. **Put back** takes one place back, and **Put the file back** a whole file. Undo makes them again.

Sounds, files over 2 MB and text that isn't UTF-8 don't open. Clicking a PNG, JPG or BMP image opens it in [Sprites](#sprites-lining-up-images).

## Checks

A pause in typing checks the open file:

| File | Checked like |
|---|---|
| `qm.toml`, `quartermaster.toml`, `qm/*.toml` | As the loader reads it: TOML mistakes with their place, and keys it ignores. |
| `config.toml` | The option rules of [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml). |
| `faction.toml` | As `qm faction check`. |
| `structures.toml` | As the loader reads it: each profile's mistakes at its table, and keys naming no game image. The full check also finds keys naming a file the mod lacks. |
| `mod.json` | The rules of [mod.json](#modjson). |
| Other TOML and JSON | Syntax only. The rules of `sounds.toml` are in the full check. |
| Lua | Compiled with the game's Lua, so a syntax error shows its line. Without the game folder set, the problems list says Lua wasn't checked. |

Saving also runs `qm lint`'s full check, and so does opening a mod. **Check mod** (F7) runs it without saving. It covers the manifest, the patches and other tables, `config.toml`, `faction.toml`, `structures.toml`, `sounds.toml` and the files in `languages/`, whether your Lua files compile, and whether each patch finds its place in the game's code.

Lua is compiled only when the launcher knows the game's folder.

- Click a problem to open its line. **F8** goes from one to the next. Four or more of the same kind are one row that opens.
- Where the check knows what was meant, such as a misspelt key or a name close to one of the game's, a button beside the problem changes it: **Change to folder**. In the editor, rest the pointer on the underlined place for the same button.
- The mod's workspace row shows the result.
- A patch that finds no place is marked on its line, in `qm.toml` or a file in `qm/`. One without an `id` or `name` is named without its line. A summary counts the patches that did find their place.
- A patch that finds a different number of places than its `times` gets a warning. The Patch Studio's **Result** shows it too.
- [Feature names](#feature-gates-min_qm-and-qm_features) the check finds in use but not listed are added to `mod.json`'s `qm_features`, and the check says which. It misses `min_qm` and `tall_maps`: list those yourself.

## Files changed elsewhere

You can also use another editor. An open file changed on disk reloads if it has no unsaved changes. Otherwise the editor offers **Reload** (take the disk's) or **Keep mine** (save yours over it), and won't save until you choose. **Show what differs** lists each place that isn't as on disk; **Put back** takes the disk's there. The Structures, Vehicles and Maps views ask the same when what they show changed in its file. The tab of a file that was deleted elsewhere closes, unless it has unsaved changes.

Leaving QM Engine, opening another mod or closing the launcher with unsaved changes asks first: **Save all**, **Don't save** or **Cancel**. Closing one view's tab asks about that view only.

## The Patch Studio

**Patch Studio** (workspace mods only) builds patches against the game's code without typing the lines to find. The Outline lists the mod's patches under **Patches**; a click opens one, with its lines in the game file. **New patch** starts a pattern, regex, module or copy patch. **Edit** on a workspace mod's **Patches** tab opens the patch here too.

1. **Pick a game file**, or find the line with [Search](#finding-things) and open it from there. Each game Lua file shows how many of the active profile's patches change it. The list fills once the game folder is set.
2. **Choose the lines to find.** Click a line or drag over several; **Extend up**, **Extend down** and **Shrink** adjust by a line. The studio counts the places where the lines are found. When there are several, it lists the first 20; click a line number to go there. A pattern patch changes every place it finds, or the first **Times to apply** of them, so extend the choice until it is found once.
3. **New patch here** (Enter on the line) or **New patch > Pattern patch** takes the lines without their shared indentation (matching ignores indentation). **Match the game's indentation**, on for a new patch, indents your code like the lines found. The id starts as `<mod_id>:` and follows the name until you type your own.
4. **Write the code to add.** The payload editor shows the game's lines around it, dimmed.
5. **Result** shows the file as the game would load it, with the mod's patches and this one applied by the same patch engine. New lines are marked. A note says whether the patch applies, finds nothing or finds a different number of places than **Times to apply**. Another says whether the result compiles (with the game's Lua, when the game folder is set).
6. **Save** (Ctrl+S) writes it into `qm.toml`, keeping the file's comments and layout. A new patch uses the short form (`[[pattern]]`) and adds `short_patches` to `qm_features`, unless `qm.toml` already uses the long form or the mod has no `mod.json`. An opened patch keeps its own form and file (`qm.toml` or a `qm/*.toml`), and any keys the studio doesn't show. **Remove from mod** takes a patch out.

**Other mods' changes** marks the lines the active profile's mods add, with the patch behind each. The result then starts from the file as those mods leave it, as if your mod loaded last, so a line another mod changed may no longer match. If the profile already loads your mod, its saved patches are in that file, and the result says so.

**Requires**, **Run before** and **Run after** are picked from existing patches (your mod's and the active profile's): a mod, then one of its patches. Pattern and regex patches have all three. Copy patches have no **Requires**, and module patches have none of them.

Module and copy patches get smaller forms. A copy patch's form has its files and where they go.

A module patch's form has these fields, and no result to preview:

- **Name** is the name the file is [required](#module-patches) by, such as `includes/example_mod`. It must be filled in.
- **Lua file of the mod** is the file to load. It must be filled in too. It runs once a patch or another file requires it, unless **Load before** is set.
- **Load before** runs the file at once, just before that game file. It writes `before` and `load_now = true`. On a patch that has `before` without `load_now`, clear the field and type it again.

## Sprites: lining up images

**Sprites** draws one of your mod's images over the game's, as the game would, so you can line it up and save its placement. The image file itself never changes.

1. **Pick your sprite**, or click an image in Files. The view finds where the game shows it and lays the game's image half see-through over it.
   - An `assets/` image replaces the game's image of that name, or is a new image when the game has none. A faction's image goes where `faction.toml` puts it.
   - An image shown in several places has a list, **Shown in game as**.
   - An image the game doesn't load can be compared but not saved. A faction's vehicle debris isn't lined up here.
   - The dashed outline is the **game's box**, the space the game gives the image.
   - **Drawn at** is your file's resolution as a multiple of the game's, guessed from the sizes. It only sets what **Actual size** gives.
2. **Compare with** any other image: the game's, this mod's or another mod's. In a numbered set (`allied_attack1`, `allied_attack2`, ...) the arrows step through its frames. Each frame of yours has its own placement to save.
3. **Line it up.** **Match the drawing** fits your sprite's drawn part over the other image's. Then adjust it:
   - Drag to move, drag a corner to resize, or drag the round handle to turn. The arrow keys move it too (Shift: ten pixels).
   - The **X**, **Y**, **W**, **H** and **Turn** fields take exact numbers, and the **Mirror** buttons flip it.
   - **Keep shape** ties the width to the height.
   - **Fit to it** takes the other image's size and spot, **Centre on it** only its middle. **Reset** refills the game's box.
   - **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.
4. **See it clearly** with **Opacity** (each image's), **On top** (the other image over yours), **Blink** (alternates the two) and zoom (wheel, **Fit**, **Game size**). **View** has the ground behind it.
5. **Save** (Ctrl+S) writes the placement: `[sprites.<name>]` in `qm.toml`, or the image's entry in `faction.toml`'s `[sprites]`. It writes only what differs from the game's box, leaves other entries as they are, and adds the needed feature to `mod.json`. It saves your open files too. **Revert** returns to the saved placement.

Your image reloads when its file changes, so what you save in your art program shows here. With an unsaved placement, the view asks before you pick another image of yours or leave the mod or QM Engine.

### Making debris

**Make debris** cuts jagged pieces from your sprite (a vehicle's body or wreck) as a start for its debris images. They are sized like the game's debris for a vehicle you pick, at your image's scale to that vehicle's body. Set the piece count (up to 40) and jaggedness; **Cut again** recuts.

The file name goes before the number: `vehicles/example_tank/debris` writes `debris1.png`, `debris2.png` ..., replacing files of those names. If older pieces of that name have higher numbers than the new ones, they stay and are used too; the save message names them. A [vehicle reskin or variant](#vehicles-vehicles) takes the pieces with `debris = "vehicles/example_tank/debris"`.

The name it offers follows the body:

- A body under `assets/` that replaces the game's gets the game's names (`assets/sprites/sherman_debris`). The pieces replace the game's while the mod is on, each at its game piece's size.
- Any other body gets its own folder, or `vehicles/<tag>/` when that folder is under `assets/`. Any other name under `assets/` would also be loaded as a new image of that name.

Pieces come finished like the game's debris. **Burnt** darkens them and scorches them brown toward the middle. **Ink** outlines each in near-black, 1 to 3 pixels wide, inside the edge so the size holds. For clean pieces, turn **Burnt** off and set **Ink** to **None**.

### Making a wreck

**Make wreck** draws a burnt wreck from your sprite (a vehicle's body) as a start for its wreck image. It is sized like the game's wreck for a vehicle you pick, at the same scale. The dialog gives the game wreck's size, and says when the game uses another vehicle's wreck for it.

- **Turret**: none, the game's turret for that vehicle, or a mod image (a turret beside your body image comes first). It lies **On the hull**, turned by the slider, or **Blown off** to one side and turned further, or is **Gone**.
- **Scorch marks** adds dark marks. **Burnt** and **Ink** then darken and outline the wreck like [debris](#making-debris).
- **Again** redraws the scorch marks and the turret's fall.

**Save wreck** writes one PNG, replacing a file of that name. A [vehicle reskin or variant](#vehicles-vehicles) takes it with `husk = "vehicles/example_tank/wreck.png"`. Any mod can take it with `wreck` on [`[vehicles.<tag>]`](#a-vehicles-own-wreck), which needs `vehicle_wrecks` in `qm_features`.

The name it offers follows the body, as for [debris](#making-debris):

- A body under `assets/` that replaces the game's gets the game's wreck file for that vehicle (`assets/sprites/sherman_husk.png`), and the wreck replaces the game's.
- A vehicle that leaves another's wreck, and a body `faction.toml` names, get `wreck.png` in the body's folder, or in `vehicles/<tag>/` when that folder is under `assets/`.
- Check this name too when the body is a new image under `assets/`.

### Making a crater

**Make crater** draws a crater in the game's style: a dark, half-clear splash of spikes, a lighter floor and scattered stones. It is drawn at twice the game's size and shown at the game's. Pick which of the game's craters it is for:

- `crater`: left by most explosions outside a roofed building, drawn larger for bigger blasts. The battle condition with unexploded bombs also puts some on the map.
- `deepCrater`: left by the heavy bomber's bombs and the V-1.
- `uxoCrater`: under an unexploded bomb.

The settings:

- **Spikes**, **Spike reach**, **Floor**, **Stones** and **Darkness** shape it. **Ink** outlines the floor, its holes and the stones.
- **Again** redraws spikes and stones with the same settings.
- The game's crater sits under yours on open-field ground for comparison.

**Save crater** writes one PNG. Saved as `assets/sprites/crater.png` (the default), it [replaces](#replacing-art-and-sound-assets) the game's while the mod is on. The game turns each `crater` and `uxoCrater` at random, so one that points one way looks wrong. A `deepCrater` always lies as drawn.

Game files: `main.lua` (`love.load`), `includes/urb_engine.lua` (`createCrater`, `createExplosion`), `includes/bcChecks.lua` (`affectMap`).

## Vehicles: putting a vehicle together

**Vehicles** shows a game vehicle as the game draws it with your mod on. Its images are in the game's order (body, driver, turret, passengers, gunner), yours or the game's, sized and placed by your `[sprites]` rules. Your [turrets](#turrets-on-a-vehicle) and [overlays](#overlays-images-on-a-vehicle) are at their offsets.

1. **Pick the vehicle** and any [variant](#variants-vehicle_variants) your mod gives it. A vehicle is marked when the mod changes its images, names it in `faction.toml`, or sets turrets or overlays under its own tag.
2. **Turn** the hull and the game's turret with the sliders; your turrets turn with what they sit on. A vehicle starts facing as the game spawns it: Allied to the right, German to the left.
3. **Set the crew and state.** Only options that matter here appear:
   - driver and gunner: their images, whether the game's turret aims, whether guns fire;
   - passengers, if the vehicle has their picture;
   - moving or firing, if one of your overlays shows only then.
4. **Pick a turret** in the list or by its pivot.
   - Its fields hold every turret key. Empty ones show the default or the parent's value in gray.
   - On the drawing, with **Pivots and links** shown, drag the pivot to move it, its arc's end dots to set how far it turns, and the red dot to place the muzzle.
   - A turret that aims gets a slider to turn it by hand within its arc.
5. **Arrange the drawing.** **Drawn** puts a turret above the body, above the turret or on top. **Move up** and **Move down** order it there; within a layer, a turret draws after the one it sits on. **Add turret** and **Remove** do as named. Overlays are listed the same way, but you place them by their fields only. They are drawn at rest: `spin` and turning to a target don't show.
6. **Save** writes only the turrets and keys you changed to the file named under **Turrets** and **Overlays**, leaving comments and the rest intact.
   - A change the game would refuse (an id with a space, an arc the wrong way round) isn't saved, and the view says why.
   - Saving adds `vehicle_turrets` or `vehicle_overlays` to `mod.json` if missing, and `vehicles` when it writes to `qm.toml`.
   - It saves your open files too.
   - **Revert** goes back to what was saved. Switching vehicle, variant or mod, or leaving QM Engine, asks first.
7. **Show** the arcs, the ranges, and the pivots with lines to their parents. Arcs are measured from each turret's rest. A gun that points with its parent shows its cone when picked.
8. **Targets** sets the turrets working. They run on a clock until **Pause**.
   - **One per turret** gives each turret that turns to a target its own marker, as `QM.Vehicles.aim` would, plus one for the game's turret. A turret that can't take its own marker turns to one it can.
   - **One for all** places one marker that each turret takes or ignores as in a battle.
   - Drag a marker, or nudge it with the arrow keys (Shift: farther), and the turrets turn at their own speeds and fire. Dashed lines join each to its marker, and shots show as lines from the muzzle.
   - The list counts each gun's rounds (and what is left, with `ammo`) through bursts and reloads.
   - **Targets are vehicles** makes the markers vehicles. It is offered when a turret takes only one kind or the vehicle has the game's turret.

The images come from the game's files and the targets run on its Lua, so set the game in Settings. Your turrets run QuarterMaster's turret code (range, kinds, arc, a parent-pointing gun's cone).

The game's turret runs the game's code. It turns at the vehicle's speed, only while manned, the short way round, and settles on its aim within a degree. In a battle it aims at a vehicle only with the gunner in (a driver is enough on `bofor` and `m10`), and its main gun never locks on a vehicle to its right. It stops about 4 degrees counterclockwise of its target, because the code adds 1.5 radians where a quarter turn is 1.571, so its barrel passes beside the marker. A line shows where it points. The line is solid once the main gun has locked on, which is where the game fires when loaded.

The list says:

- when the target is in the sights of the game turret's machine gun (15 degrees either side for a soldier, 5 for a vehicle);
- why a turret ignores its marker (range, arc, wrong kind) or holds fire (gunner out);
- QuarterMaster's warnings about your turrets.

**Where turrets and overlays come from.** The most specific entry that sets `turrets` gives the vehicle all of them: a variant's, then the faction's vehicle, then in `qm.toml` `[vehicles.<tag>]`, the side's, and `all`. Overlays go the same way, and the lists name the entry. A vehicle with none yet gets them in the variant shown, else the faction's vehicle, else `[vehicles.<tag>]`. Turrets from `[vehicles.all]` or a side's entry are shared, so a change there reaches every vehicle that takes them.

**Images** names each game image's file, its place in the game's box and how much of the file's size it shows. A note says when body and turret are [not to one scale](#vehicles-vehicles). A turret the game would drop (missing parent, an error) is flagged, as is an image the mod lacks. The half-track's second gun isn't shown.

Game files: `includes/urb_engine.lua` (`vehicleVsInfantry`, `vehicleVsVehicle`, `turretConeOfVision`), `includes/ai.lua` (`vehicleUpdate`).

## Structures: drawing walls and cover

**Structures** draws a [structure's profile](#structures-structurestoml) over its picture: the zones in color and, for a building, the floors the game lays under it with their cover.

1. **Open** one of the mod's profiles, a game building, an image from the game, this mod or another, or a typed name.
2. **Draw** with **Line**, **Box**, **Circle** and **Polygon** (click each corner; double-click, Enter or the first corner closes it). Points snap to the picture's edges and other zones' corners. Hold Alt to place freely.
3. **Select** a zone to drag or reshape it. The arrow keys move it (Shift: ten), and Delete removes it.
   - Its card sets name, kind, what passes, cover, resist, facing, the states it holds in, the shape and each point.
   - **Floor cover** sets a building's own, standing and fortified.
   - **Cover beside** lays a cover strip along each long side of the selected object, facing it, and turns a `cover` zone over an object into an `obstacle`. Drag a strip's ends for length, and set **Width** for depth.
   - **Earlier** and **Later** reorder zones. The order decides a soldier's cover when two zones hold him.
4. **Test**: drag from a shooter to a soldier. The line shows where sight is blocked. The card names the blocking zone, the soldier's cover and from where, and the share of hits stopped at the set **Penetration**. Only the profile's zones block the line. In a battle a building's wood or concrete floors block sight too, until the profile has a gap or a sight-blocking zone.
5. **Look at it** standing, fortified or destroyed (the wreck's picture). **View** has the ground behind it (checks, dark or light), and hides the **Floors** (a building's) and the **Picture**. You can turn it and, for anything but a building, resize it as the map may draw it.
6. **Save** writes the profile into `structures.toml`, keeping comments and other profiles, and adds `structures` to `mod.json`. **Revert** returns to the saved profile, and **Remove from mod** deletes it. **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.

With an unsaved profile, the view asks before you open another structure or leave the mod or QM Engine. When `structures.toml` changes on disk the list follows, and an open profile without unsaved changes reloads.

## Maps: a battle map as the game draws it

**Maps** builds a whole battle map with the game's own code and your mod's map types, `[campaign]` and `[map]` entries and images. It then draws the map with the game's drawing code: the ground with its patches and roads, buildings with floors and roofs, objects and shadows, trees, rocks and clutter, each at the game's size and place. It needs the game set in Settings.

- **Map** picks what builds it:
  - one of your [map types](#map-types-map_types);
  - a Campaign sector by the game's name and [steps](#where-in-the-campaign-where) ("Hedgerows (Campaign, steps 5 to 24)"), built as a battle at its last step starts ([How the game makes a Campaign map](#campaign-maps-campaign));
  - a Classic or Trench mode battle, built as one starts: its ground, the first Germans and, in Classic, the squad on the left;
  - a special event (Brest, Heart of Germany, Aachen, Christmas around Bastogne, Cologne, Hill 103 in the outskirts of Brest, Moongrave, the Remembrance Day Offensive), each built as its battle is.

  When your `[campaign]` or `[map]` puts one of your map types there instead, it is used, and the line under the map says so. A `[campaign]` entry shows only when its `where` holds at the sector's last step.

  The first steps of a sector can differ in a battle. Vire has the ordinary ground until step 50. The Pak 36 guns the game adds once a map is built come only from step 6.
- **Seed** or **New seed** builds another map. Your map type's roads, buildings, rooftops and groups match a battle with that seed. The scatter around them, and the game's own maps, differ, since battles draw from the game's own random generator. The lock beside the seed keeps it while you edit.
- **Rebuild** builds the map again from your mod's files. **Edit** keeps the map type as it was when the view opened. After changing `qm.toml` in another program, go to another view and back before editing here, or **Save** writes the older version over your change.
- **View** turns the map's marks on and off:
  - **Screens** marks each 1280-pixel screen and the battle's end.
  - **Starts** shows the first 600 pixels, where your squad starts (kept clear of groups by default), and the side the enemy comes in from.
  - **Footprints** outlines each piece your map type's groups and its roads, buildings and objects entries put down, in a color for each group or entry (fixed placements dashed). It also marks where roads meet, with their shape.
  - **Areas** outlines the areas drawn on the map or marked by its groups. An area that soldiers are walked round is hatched, with its margin dashed. Labels name what a piece starts with the battle (a zone, spawns, a garrison, an objective).
  - **Aura reach** shows how far each aura held by an object reaches.
  - **Faded roofs** draws the roofs as when soldiers are inside.
  - **Night**, on a night battle (Moongrave), lays the game's night over each screen, with the fires and lamps glowing. Off, the map is lit.
  - **Show hidden** draws what a battle hides until spotted (enemy soldiers, guns and vehicles, mines, unfound crates). Off, the map is as a battle starts.
  - **Two seeds** builds a second map under the first.
- **Zoom** fits the map's height, or shows 10% up to game size. Ctrl and the wheel zoom about the pointer, up to four times game size. The wheel or a drag in any direction moves the view. The strip above the map shows all of it and where the view is; click the strip to go there.
- **New map type** adds one to your mod's `qm.toml` by its key, with the name players read if you give one. Tick the box to list it in `[map] types` as well, so Classic battles are fought on it. Classic draws from every mod's list together, so once one exists, the game's own field comes up only if a list has a `"game"` entry.

The line under the map counts what it holds (buildings, roads, trees, rocks, objects, clutter), the hidden enemies, mines and crates, and your mod's images. When the obstacles on a map leave soldiers no way through, it says how far along they get. Battle conditions (rolled as a Campaign battle starts), the interface and weather aren't drawn.

The right column has two tabs beside the map: **Edit** with one of your map types, and **Report** when the last build has something to report.

**Edit**, on one of your map types, is the map editor. The map builds what the editor holds a moment after each change, before anything is saved. When the map type changes in `qm.toml` outside the editor, it is read again if nothing is unsaved. Otherwise the editor offers **Reload** or **Keep mine**, and won't save until you choose.

- At the top, **Save** (Ctrl+S) writes the map type into `qm.toml` after the check, keeping the comments and layout of what didn't change. It adds the features the map type needs to `mod.json` (`map_types`, `map_groups`, and `obstacles`, `zones`, `spawn_zones` or `objectives` when it uses them).
- **Undo** and **Redo** (Ctrl+Z, Ctrl+Y) go back and forth through the edits. A slider dragged or a number typed is one step.
- Under **More**, **Revert** goes back to the file, and **Delete the map type** takes it out of `qm.toml` and `[map] types`. A `[campaign]` entry or Lua that names it is left as it is.
- The outline lists:
  - the map type's own roads, buildings and objects entries (under **Roads**, **Buildings** and **Objects**);
  - its groups in the order they go down, with their children and members (each member's share of the picks beside it);
  - its [areas](#areas-on-a-map-type);
  - the pieces placed by hand, filed under their sets.

  **Add a group**, **Add a child**, **Add more** (an area, roads, buildings or objects) and **Remove** work on what is picked. The up and down arrows, Home and End move through the outline. Drag the bar under it to give it more or less of the panel.
- **Duplicate** copies the picked group with its members and children. F2 renames a group or an area, and Delete takes out what is picked. Rules and pieces that name a renamed group follow it.
- Drag a piece from **Pieces**, or a group from the outline, onto the map to place it there by hand. It goes into the set named under **Pieces** (none unless given). A placement's **What goes here** makes it a piece of its own or a slot that one of a group's pieces fills for each seed. Under **By hand** are its chance, spread, rotation jitter, name and link.
- **Area**, under **Add more**, waits for you to draw one: drag on the map, or click for one of a usual size (Enter puts one in the middle of the view, Esc leaves it). Drag inside the picked area to move it, or drag its handles to size it. **Shape** makes it a circle or a box again. Under **In battle** are its zone, objective, garrison and spawns.
- With a group picked, the box it stays inside has handles too. Dragging one writes that side of its `area`.
- On the map type itself, **Height** sits under **Length**. It is locked until you open its lock, since a taller map needs a mod that shows it.
- **Properties** shows the keys of what is picked: the map type, or a group, member, area, entry or fixed placement. How each kind of key is edited is under this list.
- A group's properties start with its name and priority (**Earlier** and **Later** change it by 5) and what it put down in the last build, with why the rest found no room. Then come curves of how likely a spot is across the map's height and along its length, as the generator weighs it, and its near-rules with the groups put down before it. On the map, the group's pieces are outlined. Everything outside where it may go (its area, the start kept clear, its edge and end distances) is dimmed.
- **Pieces** are the game's map objects, trees and rocks with their pictures, and your mod's images. Search them or pick a kind, then click one to add it to the group picked, or drag it onto a group in the outline. With a buildings entry picked, a click on one of the game's objects adds it to the entry's list. With an objects entry picked, it takes the place of the entry's object.
- **My groups** keeps groups you save in the launcher's data, with copies of their images, to add to any mod. Adding one copies its images into the mod's `map/` folder. Nothing in a mod refers to **My groups**.
- Click a piece on the map to pick its group and member, the roads, buildings or objects entry that put it down, or an area. Lines join each placement to the one it is linked to.
- Drag a fixed placement to move it. **Pin it here** makes a group's piece a fixed placement where it fell, and takes one off its group's `count` (a group with a `density` keeps it). The place is kept; a rotation or scale the generator picked is not.

How **Properties** shows keys:

- Keys are under headings (placing, where, weights, paths and the rest). **Find a setting** narrows the list. In a narrow panel each label sits over its key's box.
- You never write code. Lists of tables are cards to open, add, move, copy and remove. Tables of names have a row each, and lists of numbers or points a box each. A value left open (kept for Lua) is picked as text, a number, yes or no, a list or a table.
- Each key has its help (**More** shows the rest of a long one) and a slider where it has a range. Its default is grayed in the empty box or named in its list ("(default: smooth)"). A key marked * is needed by its table.
- × takes a key out again. A key's table goes too once its last key is out, so `clumps = {}` is never left behind.
- Keys measured on the map (`area`, `edge_distance`, `end_distance`, `keep_start_clear`, a fixed piece's `x` and `y`) are in pixels. They slide over the map's length or height, or half of it for the two distances.
- Two keys that are the ends of one span share a row with a slider for each end: an area's `from` and `to` (along the map) and `top` and `bottom` (down it), a rect's sides, a range's `min` and `max`. A span whose ends are the wrong way round says that nothing fits.
- An area also shows where its box lies on the whole map. Setting its bottom or right side alone writes its top or left side too, so `qm.toml` reads `{ top = 0, bottom = 100 }`.
- A key written more than one way, such as `scale` (a number or a range) or `road` (yes, dirt or cobble), has a list of its ways. A key that names a group picks from the map type's groups.

Edits not saved yet stay while you look at another view. Picking another map or another mod asks first whether to save them. **Test in game** saves them. An edit the check can't read (a `pattern` with no `kind`, say) leaves your mod's map types out of the build, and the map says so above it until the edit is put right.

**Report** lists each group of your map type with how many it wanted and put down, how many found no room and mostly why, and its time. It also lists messages from the game's code or QuarterMaster while building. For your map types it adds the length and the check's results, both from the file as it was when the view opened.

Game files: `includes/urb_engine.lua` (`mapReset`), `includes/mapBuild.lua` (`generateBiome`), `includes/mapGeneration.lua` (`generateMap`), `includes/drawFiles.lua` (`drawState0`).

## The battle screen

**Mod > Battle screen** shows the 1280 by 720 screen of a battle with your mod's [`[hud]`](#the-battles-screen-hud) on it.

- Drag a row of buttons, or move it with the arrow keys (Shift: ten pixels). It snaps to 4 pixels, to the edges of other rows and to the middle of the screen, unless Alt is held. The cross marks the row's `x` and `y`.
- **Layout** on the right has the row's numbers, the order of its buttons, **New row**, **New button**, the picture of a button, and a box for each of the game's pieces that can be hidden.
- The bar over the screen switches between the Campaign's screen and Classic's, and shows the buttons of a menu.
- What a button does (its price, target or ability) is in the **Inspector**. Portraits, panels and buttons made in Lua aren't shown.

The game's own pieces are drawn as boxes at about the place they take.

## Sounds

**Mod > Sounds** lists every sound of the game's: a button to hear it, how many files it has, the game's functions that play it, and what your mod plays in its place.

- Pick a group, such as the Allied voices, and **Still the game's** to see what is left to record. **Used in most places first** puts the sounds the game plays from the most functions on top.
- **Replace** asks for one or more sound files, copies them into the mod and makes a [sound line](#sound-lines-sound_lines) that plays them in the sound's place.
- It counts sound lines, a faction's `[sounds]` and `[voices]`, and files in `assets/`.

## Testing your mod

**Test in game** (F5) saves what isn't saved, backs up the active profile's save slot, and runs the game with only the open mod and the mods it requires (`requires` in `mod.json`, followed through theirs). The other mods are off for that run only; the profile is unchanged.

The mod needs an id and must be on in the active profile, which can't be Vanilla. On the Library side the library also needs a copy with the same id (**Sync now**). On the Workspace side every workspace mod can run. When a test can't run, the **Test run** panel says why, and **Make it ready** does all that is missing: it copies the mod to the library and turns on the mod and those it requires. A required mod that isn't installed must be installed first.

The panel follows the log live: errors and warnings, or every line with **Show every log line**. **Find in the log** looks through all of it, and **Copy the log** copies what is shown. A line naming one of your mod's files (`Mods/example_mod/includes/hud.lua:12`) links to that line. A module patch's line (`[string "includes/example_mod"]:12`) links too. The panel also shows whether [debug mode](#debug-mode) is on, for a console window and the patched files.

**Start in** begins the test in a Classic battle, the Campaign or Trench mode, past the menus. A new Campaign still opens with its landing. **With a career for tests** plays saves kept apart from yours, in `%APPDATA%\mnb_qm_test`. That career goes on with the next test, and its settings, such as the window's size, are its own.

While a test runs, **Test again** (F5) saves, ends it and starts it with what you changed, and **End the test** (Shift+F5) closes the game as its player would, so it saves first.

**Send changes** (Ctrl+F5) puts what changed in the mod's tables into the running game, without starting it again. With **Send changes as they are saved** this happens each time a TOML file is saved, in another editor too.

- It covers the tables of `qm.toml` and `qm/*.toml` that the game reads while it runs, such as `[[weapons]]`, `[[explosions]]`, `[vehicles]`, `[buffs]`, `[hud]`, `[[waves]]` and `[map_types]`, and `structures.toml` and `sounds.toml`.
- What is made from now on has the new values: weapons and vehicles already on the map keep theirs, and a map type shows on the next map.
- Something taken out of the files can stay until the next test. The console names it.
- `faction.toml`, `config.toml`, patches, pictures under `assets/` and Lua files come with the next test.

**Run when a battle begins** holds Lua that runs by itself in each test of this mod once a battle has started, such as `give("example_rifle")` or `vehicle("tiger")`.

**Console.** Lua typed in the **Test run** panel runs in the game between two frames, and what it returns or prints is shown. Up and Down bring back earlier lines, and Shift+Enter starts a new one. The button beside a line keeps it under **Kept lines** for later tests. In a Lua file, **Ctrl+Enter** runs the picked lines, or the one with the cursor. All of the game's names are in reach, and these beside them:

| Name | Does |
|---|---|
| `me()` | The first soldier you have picked, else the first of the squad. |
| `spot()` | Where the pointer is on the map: x, y. |
| `enemy(unit, x, y)`, `ally(unit, x, y)` | A soldier of a unit (`"ss"`, `"base"`), on the enemy's side or on yours, led by the AI. |
| `vehicle(tag, x, y)` | A vehicle. |
| `explode(tag, x, y)`, `fire(ordnance, x, y)` | An explosion; an ordnance, called in or shot by `me()`. |
| `give(weapon)`, `buff(name)`, `perk(name)` | To each soldier you have picked. |
| `ability(id, x, y)`, `wave(n)`, `condition(id, ...)` | A mod's commander ability, the mod's nth of `[[waves]]`, other battle conditions (Campaign only). |

Without `x` and `y` things come near the pointer. The mod's own names work without the mod's id. **Try it in the running game**, on a right click in the Outline or with Ctrl+Enter, writes such a line for a weapon, vehicle, soldier, explosion, ordnance, buff, perk, ability, wave, condition, sound or scene. The game has the mod as it was when the test started, with what you sent since.

After the game closes, **Put the save back** restores the slot as it was before the test, dropping progress made in it. It is offered until the profile is launched again. The run is listed in Diagnostics like any test run.

## Plugins: a view of your own

A plugin adds a view to QM Engine, for making things QM Engine doesn't know: a sheet to paint, a path to draw, a table to fill in. It is a small [LÖVE](https://love2d.org/wiki/Main_Page) program in Lua. It draws the middle of the window, and QM Engine shows the lists and values beside it with its own controls.

### Adding and turning on plugins

**Mod > Plugins** lists every plugin found:

- those that come with a mod in your workspace or your library
- folders in the plugins folder, `_plugins` in your workspace folder
- a folder anywhere else, added with **Add a folder...**. It stays where it is, which suits a plugin you keep in a repository.
- a zip, added with **Add a zip...** and unpacked into the plugins folder. You can also drop a folder or a zip onto the Plugins window.

A plugin is off until you turn it on, for the open mod or for every mod. When two have the same id, the one in your workspace is used, then the plugins folder, an added folder and the library.

A plugin runs in a process of its own on the game's LÖVE. One that stops or hangs takes nothing with it, and **Start it again** brings it back. What it prints is shown in the Plugins window.

### Making a plugin

**Make a plugin...** in the Plugins window writes a small one that works, a painter of two-colored flags, into your mod or into the plugins folder. Change it into your own: each time you save one of its files, QM Engine starts it again with the thing you had open.

`plugin.toml` says what the plugin is. In a mod it is `editor/plugin.toml`; a plugin without a mod has it at the top of its folder.

```toml
editor_api = 1
name = "Banner painter"
main = "editor/main.lua"          # the Lua file it starts with, from the top of the folder
about = "Flags in two colors."    # shown in the Plugins window

[[kinds]]                         # one for each kind of thing it works on
id = "banner"
name = "Banners"                  # its heading in the Outline
files = "banners/*.lua"           # the files that are one
new = true                        # New offers it
about = "A banner your squad carries."
```

A plugin without a mod also has an `id` and a `version`. One in a mod has the mod's.

`files` is a path in the mod with `*` where the thing's name is. `**/banner.lua` finds that file in every folder, and the folder is the name. When a file of that name can also belong to something else, `unless = ["flag.lua"]` leaves out the folders that have a `flag.lua`.

**`main`** is run once. It finds the table `qm`, and LÖVE's callbacks (`love.draw`, `love.update`, `love.mousepressed`, `love.keypressed`, ...) work as in any LÖVE program.

```lua
local banner = nil

function qm.on.open(kind, id, path)          -- picked in the Outline
  banner = { id = id, path = path, width = 40, saved = 40 }
end

function qm.on.set(panel, id, value)         -- a value typed in a panel
  if id == "width" then banner.width = tonumber(value) or banner.width end
end

function qm.on.save()
  local file = io.open(qm.project .. "/" .. banner.path, "w")
  if not file then return false, "The file can't be written." end
  file:write("return { width = ", banner.width, " }\n")
  file:close()
  banner.saved = banner.width
end

function love.update()
  if not banner then return end
  qm.panel("inspector", {
    { kind = "title", text = banner.id },
    { kind = "number", id = "width", label = "Width", value = tostring(banner.width), unit = "px" },
  })
  qm.state({ title = banner.id, open = { kind = "banner", id = banner.id }, dirty = banner.width ~= banner.saved })
end

function love.draw()
  if banner then love.graphics.rectangle("fill", 20, 20, banner.width, 60) end
end
```

| In `qm` | Is |
|---|---|
| `own`, `project`, `game` | The folders of the plugin's mod, the open mod and the game. |
| `theme`, `scale`, `language` | The window's colors (`canvas`, `panel`, `raised`, `border`, `text`, `dim`, `ok`, `warn`, `danger`, each as red, green and blue from 0 to 1), its text scale and its language. `qm.on.theme()` is called when they change. |
| `mount(folder, name)`, `unmount(folder)` | Shows one of the three folders, or the game's `mnb.exe` with its sprites, in `love.filesystem` under a name. |
| `write_to(folder)` | Where `love.filesystem` writes: a folder of the open mod. Without one, the plugin's own settings. |
| `panel(name, rows)` | Fills `"side"`, the list left of the view, `"top"`, the bar above it, or `"inspector"`. Call it as often as you like; only changes are sent. |
| `state(state)` | What is open: `title`, `open`, `dirty` (not saved), `undo` and `redo` (there is a step), `hint` (the line under the view). |
| `problems(list)` | Adds to **Problems**: `{ severity = "error", text = "...", path = "banners/red.lua", line = 3 }`. |
| `say(text)`, `show(path, line)` | A message; a file of the open mod in the editor. |
| `mkdir(path)` | Makes a folder in the open mod, with the ones above it. |
| `open_outside(path)` | Opens a file of the open mod: a picture or an `.svg` drawing in the program the user picked for it, a sound or text in the one Windows has. The first picture and the first drawing ask for the program. |
| `choose_painter(path)` | Lets the user pick another program for files such as `path`. Without a path, for pictures. |
| `painter`, `drawer` | The names of the picked programs for pictures and for drawings, or `nil`. |
| `renew_pictures(folder, new)` | Makes each `name.png` in a folder of the open mod anew when `name.kra`, `.ora`, `.psd` or `.aseprite` beside it was saved since the last call. Call it about every second. `new` names a picture to make even when there is none yet. Returns a list: `{ png, from, size, was, note }` for each new picture, `{ from, wrong }` for a file that can't be used. |
| `layers_of(png)` | The file with the layers of a picture, or `nil`. |
| `need(id, range)` | Writes into `mod.json` that the open mod requires another: `qm.need("other_mod", ">=1.2.0")`. A lower version already there is raised. |
| `feature(name)` | Adds a name to the open mod's [`qm_features`](#feature-gates-min_qm-and-qm_features). |
| `json` | `encode` and `decode`. |

| Row `kind` | Has |
|---|---|
| `title`, `head`, `text`, `line` | `text`; a `title` also a `note` |
| `item` | A line to click: `id`, `text`, `right`, `on`, `dim`, `deep` |
| `buttons` | `items`, each with `id`, `label`, `on`, `off` |
| `number`, `field` | `id`, `label`, `value` as text; a `number` also `unit`, `note`, `changed`, `clear` |
| `choice` | `id`, `label`, `value`, `options` of `value` and `label` |
| `check` | A box to tick: `id`, `label`, `on`. `set` gets `"on"` or `""` |
| `color` | `id`, `label`, `value` as `"#8c2f2f"` |

Any row with an `id` can have a `tip`.

| `qm.on.` | Is called when |
|---|---|
| `open(kind, id, path)`, `new(kind)` | A thing is picked in the Outline; New is asked for one. |
| `press(panel, id, button)` | An item or a button is clicked. `button` is 2 for a right click. |
| `set(panel, id, value)`, `step(panel, id, steps)` | A value is typed, or changed by dragging its label or with the arrow keys. |
| `save()`, `drop()`, `undo()`, `redo()`, `check()` | QM Engine's own commands. `save` returns `false` and a reason when it can't. After any other answer the work counts as saved until the next `qm.state`. |

A plugin reads only its own mod, the open mod and the game, and writes only into the open mod. It can't start other programs. This stops mistakes and is no protection against a harmful plugin, which is why QM Engine asks before it turns one on.

## Releasing

**Release** walks through [Building a release](#building-a-release) in four steps:

1. **Version.** Pick the next fix, feature or major version, or type one newer than the current, as three numbers (`1.2.0`).
2. **Changelog.** One line per change. **Add what changed** starts them for you: a line for each thing that is not as it was in the last zip the view made, such as "Example rifle: damage 105 to 99". Keep the ones players should know. **Write version and changelog** sets the version in `mod.json` and under `[manifest]` in `qm.toml` (nothing else changes). It adds the lines under a new `## <version>` at the top of `CHANGELOG.md`, creating the file if needed.
3. **Check and pack.** The full check runs first. The zip is made only if it passes and the site's mod list accepts the `id`; otherwise the problems are listed.
   - The zip goes to `_releases\<folder>` in the workspace folder, never beside the mod's folder. The view shows its size and SHA-256, and **Open the folder** shows it in Explorer.
   - It holds everything in the mod's folder, source art included, except `.bak` files, `.qm-integrity.json` and files and folders whose name starts with `.`.
   - **Look for unused files** lists the pictures, sounds and fonts no file of the mod names. Look at each before you delete it: Lua can put a name together (`"smoke_" .. i`).
4. **Publish.** Once there is a zip, **Open new release page** opens GitHub's new release page for the mod's repository (`repository` in `[publish]`, else `github` in `mod.json`) with tag `v<version>`, title and changelog lines filled in. Attach the zip and publish; QuarterMaster uploads nothing. If `qm.toml` has no `[publish]` table, fill in the repository and a line for the mod list, and **Write it into qm.toml** adds one. The view also shows the site's registry line ([Listing a mod in the launcher's Browse tab](#listing-a-mod-in-the-launchers-browse-tab)).

---

<!-- group: Reference -->

# Game reference

The game (1.0) is about 127,000 lines of Lua. The parts mods use most are below. For the rest, extract the files with Ctrl+Shift+D in [debug mode](#debug-mode) and search them.

## Files

| File | Holds |
|---|---|
| `conf.lua` | Window and engine settings. |
| `main.lua` | Start-up, asset loading (`love.load`), input. |
| `includes/urb_engine.lua` | Most of the game: soldiers, classes, vehicles, the battle's buttons. |
| `includes/ai.lua` | AI of both sides, vehicles (`vehicleUpdate`), enemy spawning. |
| `includes/drawFiles.lua` | Drawing: map, units, HUD, the battle screens. |
| `includes/mnb2.lua` | Classic and its waves. |
| `includes/trench.lua` | Trench mode. |
| `includes/bcChecks.lua` | Battle conditions. |
| `includes/directives.lua` | Directive cards. |
| `includes/vehicleEngine.lua` | Vehicle damage. |
| `includes/mapBuild.lua`, `includes/mapGeneration.lua` | Map building. |
| `includes/particlesSystem.lua` | Particles, fire, destruction, loot drops. |
| `includes/localisation.lua` | Most of the game's text, as global variables. |
| `includes/external.lua` | Steam status text and achievements. |
| `includes/ser.lua` | The save serializer. |
| `includes/weapons.lua` | Every gun's numbers (`Weapons.definitions`), which `weaponCreator` copies onto a soldier's weapon. |
| `includes/profileStore.lua`, `includes/profileMigrations.lua` | Saving and loading profiles, with their backups; updating an older profile. |
| `includes/mainMenu.lua`, `includes/menuChrome.lua`, `includes/trenchUI.lua` | The menus and the pieces they are drawn with. |
| `careerMenu`, `squadMenu`, `optionsMenu`, `modsMenu`, `classicMenu`, `campaignBriefing`, `recordsUI` (in `includes/`) | One menu page each. The debriefs, credits, resets, memorial and the training or war choice are drawn in `drawFiles.lua`. |
| `includes/menuIntro.lua`, `includes/pauseMenu.lua`, `includes/gameSettings.lua` | The opening logo; the pause menu; the options kept with the profile. |
| `includes/mazocore.lua` and `includes/mazocore*.lua` | Mazocore: one squad on one long map. |
| `includes/landing*.lua` | The Omaha landing's sea, boats, crew and opening titles. |
| `includes/trench*.lua`, `includes/classic*.lua` | Trench mode's and Classic's rules, menus and screens. |
| `includes/pionier*.lua` | The German combat engineers. |
| `includes/campaignTactics.lua` | Where Campaign and Mazocore infantry take position. |
| `includes/infantryHazards.lua` | How soldiers steer around fire and wire. The player's own soldiers in the Campaign and Mazocore do not. |
| `includes/vehicleTraffic.lua` | How vehicles drive around obstacles and each other. |
| `includes/vehicleTraits.lua` | Which vehicles have an engine, radio and fuel to hit. |
| `includes/campaignMemorial.lua`, `includes/memorialView.lua`, `includes/condolence.lua`, `includes/battleRecords.lua` | The memorial, its letters and the records. |
| `includes/soldierStats.lua`, `includes/weaponNames.lua` | A soldier's service record; short weapon names for letters and ground loot. |
| `includes/decalLimit.lua`, `includes/corpseCleanup.lua`, `includes/particlePersistence.lua` | What the game clears away: old decals, dead soldiers in Classic, particles left out of a save. |
| `includes/sessionServices.lua` | Installs the game's own wrappers of its functions as `love.load` ends. |

`main.lua` loads them with `require` lines at its top, in this order:

1. The newer modules, into globals (`ProfileStore`, `Weapons`, `Mazocore`, `MainMenu` and others).
2. The older files, `includes/directives` last.
3. Libraries, menus and `includes/sessionServices`.

Game files: `main.lua`, `conf.lua`.

## When things run

| Function in `main.lua` | Runs |
|---|---|
| `love.load()` | Once at start (order below). |
| `love.update(dt)` | Every frame, before drawing. |
| `love.draw()` | Every frame. |
| `love.keypressed(key, scancode, isrepeat)`, `love.keyreleased(key)`, `love.textinput(t)` | On keys and typed text. |
| `love.mousepressed(x, y, button, istouch)`, `love.mousereleased(x, y, button)` | On mouse clicks. Most buttons fire on release, if the mouse moved less than 25 pixels since the press. |
| `love.wheelmoved(dx, dy)` | On the mouse wheel. |
| `love.quit()` | On exit. |

`love.load()` loads images and sounds, then the save, and calls `setOptionVolume()`. After that it installs the game's own wrappers (`SessionServices.install()`) and starts the opening logo. Asset mods load just before `setOptionVolume()`. Factions and mod configs load just after it.

To run code in one of these functions, patch `after` its `function` line ([Module patches](#module-patches)).

Game files: `main.lua` (`love.load`, `love.update`, `love.draw`, `love.mousereleased`).

## The `player` table

`player` is the global table holding the game state. The game saves it, with anything you add. Add only numbers, strings, booleans and tables of them: an image or a sound anywhere in it makes the save fail.

The Campaign, Classic (with Trench mode) and Mazocore each have a save and a `player` of their own. The game puts another table in `player` when you switch, so read the global each time.

| Field | Holds |
|---|---|
| `player.deployedTroops` | Every soldier on the map, both sides. |
| `player.deployedVehicles` | Every vehicle and gun on the map. |
| `player.screenx`, `player.screeny` | The camera offset: map position = mouse position + this. When a mod zooms, use [`QM.Camera.mouse`](#where-things-are). |
| `player.tp` | Tactical points. |
| `player.command` | Seconds left of the commander's take-command skill. Until it runs out, the player orders every Allied soldier. |
| `player.gameType` | `0` the Campaign and Mazocore (with `player.mazocore` set), `1` Classic, its variants, the Airborne challenge and Trench mode. |
| `player.mnb2SubGame` | The Classic mode, while `gameType` is `1` (values below). |
| `specialEvent` | The date's special event (values below). A global, not a `player` field. |
| `player.currentWave` | Classic's wave number. |
| `player.currentKills` | Kills this battle in Classic and Trench mode. The Campaign counts in `player.kills`, over the whole campaign. |
| `player.mnb2Miss` | Classic and Trench mode: enemies that got behind your start line, up to 10. At 10 the battle is lost. |
| `player.mnb2Rank` | Classic's commander rank, which unlocks its modes. |
| `player.gameState` | `0` in battle, `1` in menus. |
| `player.diff` | Campaign difficulty: 0 at first, 1 more per war won, up to 4. |
| `player.unlock` | The weapon tag each class gets at upgrade 1, 2 and 3: `player.unlock.rifle[1]` is `"matchGarand"`. |
| `player.buildings` | Buildings. |
| `player.placeables` | Objects that can be destroyed (wire, sandbags, crates). |
| `player.deco` | Decals, bodies and dropped weapons. |
| `player.groundType`, `player.forest`, `player.fire` | Terrain patches, trees, active fires. |
| `player.lootables` | Items on the ground. |
| `player.particles` | Active particles. |

The Classic modes:

| `player.mnb2SubGame` | Mode |
|---|---|
| `0` | The standard start |
| `2` | Hasty |
| `3` | Close protection |
| `4` | Special operation |
| `5` | Proper planning |
| `6` | Last stand |
| `7` | Airborne challenge |
| `8` | Trench mode |
| `9` | Rush (also sets `player.mnb2Hardcore` to 1) |
| `99` | A special event |

`specialEvent` goes by the computer's clock:

| `specialEvent` | Dates |
|---|---|
| `"Halloween"` | 5 October to 5 November |
| `"Remembrance"` | 11 to 13 November |
| `"Xmas"` | 12 December to 12 January |
| `"Brest"`, `"HoG"`, `"Aachen"`, `"Cologne"` | In turn over the rest of the year |

The event's battle is `mnb2SubGame` `99`. Some map code reads `specialEvent` in other battles too: `"Xmas"` puts gifts on Ardennes maps and lights on trenches.

Game files: `includes/urb_engine.lua` (`newProfile`), `includes/profileMigrations.lua` (an older profile brought up to date), `main.lua` (`specialEventForDate`), `includes/mnb2.lua`.

## A soldier

An entry of `player.deployedTroops`, called `dude` or `soldier` in the game's code.

| Field | Holds |
|---|---|
| `id` | A unique number. `convertedId(id)` gives his index in `player.deployedTroops`, or -1 when he is not in it. |
| `faction` | `"allied"` or `"axis"`. |
| `tag` | The unit art, such as `"allied"`, `"sarge"`, `"para"`, `"french"`, `"grunt"`, `"crew"`, `"axis"`, `"officer"`, `"volks"`, `"vg"`, `"ss"`, `"fj"`, `"jager"`, `"luft"`, `"feld"`, `"frie"` (a Brandenburger), `"zombie"`. |
| `playerControlled` | `1` the player's, `0` AI. |
| `name` | Display name. |
| `x`, `y`, `rotation` | Position and facing. |
| `targetx`, `targety` | Where he is walking to. |
| `health`, `maxHealth` | Health. At 10 or less he is out of action. |
| `dead` | `0` alive, `1` dead. |
| `state` | The animation frame (`"idle"`, `"aim"`, `"fire"` ...), drawn as the image `<tag>_<state>`. |
| `spec` | Class: `""` for a recruit, or `"rifle"`, `"light"`, `"gunner"`, `"medic"`, `"comms"`, `"officer"`, `"engy"`, `"scout"`, `"sniper"`, `"commando"`, `"sapper"`, `"intel"`. AI soldiers also use `"crew"`, `"mortarMan"`, `"sarge"` and `"AT"`. |
| `weapon` | The weapon table (below). |
| `skill`, `speed`, `detectRange`, `mineDetectRange`, `hthDamage`, `armor` | Combat stats. |
| `rank`, `xp`, `kills`, `patrols` | Progress. |
| `morale`, `pinned`, `stress` | Morale state. |
| `onFire` | Above `0` while burning. A burning soldier takes no move orders. |
| `selected` | `true` while selected by the player. |
| `flagged` | Seconds he stays revealed to the other side. |
| `save`, `maxSave` | Veterancy saves left and earned. |
| `skill1Timer`, `skill2Timer`, `skill3Timer` | Class skill cooldowns, in seconds. They count down only for the player's soldiers. |

```lua
for i = 1, #player.deployedTroops do
  local dude = player.deployedTroops[i]
  if dude.faction == "allied" and dude.health > 10 then
    -- an Allied soldier who is still fighting
  end
end
```

Game files: `includes/urb_engine.lua` (`createAlliedSoldier`, `convertedId`), `includes/ai.lua` (`spawnAxisTroops`), `includes/drawFiles.lua`.

## A weapon

`weaponCreator(weapon, tag)` fills in `dude.weapon` with the numbers in `Weapons.definitions[tag]` (`includes/weapons.lua`).

| Field | Holds |
|---|---|
| `tag` | The weapon's name, such as `"m1"`. Images `top_<tag>` and `side_<tag>`, text `weaponText_<tag>`. |
| `action` | `"semi"`, `"bolt"` or `"auto"`. |
| `class` | `""`, `"smg"`, `"lmg"` or `"atRifle"`. |
| `ammo`, `maxAmmo` | Rounds in the magazine; its size. |
| `range`, `damage`, `recoil`, `bulk` | Stats. |
| `rof` | For `"auto"` weapons, the burst length: a burst is 2 to `rof` + 1 rounds, before bonuses. |
| `rofTime` | For `"auto"` weapons, the seconds between the shots of a burst. The squad panel shows it as rounds per minute. |
| `jam` | Jam chance per thousand shots, before ammunition and battle conditions. |
| `jammed` | `1` while jammed. |
| `sound`, `magSprite` | Fire sound and magazine image names. |
| `rgCapable` | `1` if it fires rifle grenades. |

To add a weapon without a faction, [wrap](#wrapping-a-game-function) `weaponCreator`: build yours for your tag and call the original for the rest. An unknown tag gets the numbers of a `k98`.

Game files: `includes/urb_engine.lua` (`weaponCreator`), `includes/weapons.lua` (`Weapons.create`), `includes/ai.lua`, `includes/drawFiles.lua`, `includes/localisation.lua`.

## A vehicle

Entries of `player.deployedVehicles` have `tag` (`"sherman"`, `"tiger"` ...), `faction`, `callSign`, `x`, `y`, `rotation`, `health` and `operationalTimer`.

`operationalTimer` is the seconds before the vehicle leaves, in the Campaign and Mazocore. At `999` it stays. In Classic and Trench mode a vehicle does not leave when the timer runs out.

A vehicle's images are mostly `<tag>Body`, `<tag>Turret`, `<tag>_husk` and `<tag>_debris1` onward.

Game files: `includes/ai.lua` (`vehicleUpdate`), `includes/vehicleEngine.lua`, `includes/drawFiles.lua`, `main.lua` (`love.load`).

## Menus and buttons

| | |
|---|---|
| `menuPage` | The number of the screen shown (list below). Mods' own screens are 100 and up. |
| `buttons` | The current screen's buttons. The game rebuilds them every frame in the menus, and every 0.05 seconds in a battle that is not paused. |
| `Button.new(x, y, width, height, label, status, hoverable, tooltip)` | Creates a button. Add it to `buttons` yourself. `status` `"active"` accepts clicks. |
| `<label>Button()` | The global function a click calls, without arguments, in a battle and on most screens. It must exist: a click on a button without one is an error. |
| `uiFade` | The menu's opacity: 0 during the opening logo, 255 after it. |
| `bigFont`, `cardFont` | The game's font (Impact) at 25 and 18 pixels. Other sizes: `daFont` (12), `nonoFont` (15), `tpFont` (20), `gunFont` (22), `biggerFont` (35), `largeFont` (50) and `hugeFont` (100). |
| `mousePrompt` | The click the game awaits after a button such as a gear buy or radio call. While it is set, the next click on a soldier or the map goes to that number's code. The game uses 1 to 109, QuarterMaster 9001 up. |

**Position.** In a battle, a button's `x` and `y` are map positions: add `player.screenx` and `player.screeny` to a place on the screen. In the menus `player.screenx` and `player.screeny` are 0.

**Tooltip.** `tooltip` shows on hover when `hoverable` is `true`, in a battle and on the Career panel (2), the debriefs (4, 5, 10) and the other pages `drawState1` draws itself. The main menu (1) and the other pages from `mainMenu.lua` (3, 6, 7, 8, 11, 13, 16, 21, 22, 28) do not draw it.

These screens handle only their own buttons, so a click on yours calls no `<label>Button()`: the squad panel (3), the briefing (6), the card pick (7), Trench mode's result (20), the records (21), Mazocore's briefing (22), Trench mode's screens (24 to 27) and the Mods page (28).

Screens by `menuPage`:

| `menuPage` | Screen |
|---|---|
| 0 | Opening logo, and every battle |
| 1 | Main menu |
| 2 | Career panel |
| 3 | Squad panel |
| 4 | "Mission successful" (Campaign) |
| 5 | Squad lost or retreat |
| 6 | Briefing before a Campaign battle |
| 7 | Ability card pick |
| 8 | Options |
| 9 | Demo screen |
| 10 | Classic's debrief |
| 11 | First-time warning |
| 12 | Credits |
| 13 | Classic's menu |
| 14 | War won |
| 15 | War lost |
| 16 | The same options as 8 (nothing in the game opens it) |
| 17 | Reset profiles |
| 18 | Memorial |
| 19 | Training or war |
| 20 | Trench mode's result |
| 21 | Records |
| 22 | Mazocore's briefing |
| 24 | Trench headquarters |
| 25 | Battle deck |
| 26 | Card book |
| 27 | Supply |
| 28 | Mods (QuarterMaster's page takes its place) |
| 85 to 87 | Tabs of QuarterMaster's page |

The game has no 23.

**Buttons in a battle.** `buttonEngine` rebuilds the battle's buttons and draws none of them: add yours on each rebuild and draw them yourself.

A click calls `<label>Button()`, with exceptions. A label containing any of these goes to the game's handler: `troop_`, `veh_`, `icon_`, `tipCuez`, `specking_`, `skill_`, `playerSkill_`, `headStone_`, `trenchAbility_`, `trenchShopAbility_`, `directiveOffer_`, `myDirectives_`. The label `buildingz` and labels containing `conditionSelect_` call nothing. A label containing `mnb2` shows, on hover, the global of that name above Classic's bar.

Start your labels with your mod id and keep these words out.

Game files: `includes/urb_engine.lua` (`Button.new`, `buttonUpdateMenu`, `buttonEngine`), `includes/mainMenu.lua` (`Menu.activate`), `includes/drawFiles.lua` (`drawState1`), `main.lua` (`love.mousereleased`).

## Useful functions

| Function | Does |
|---|---|
| `randNbr(max)` | A random whole number from 1 to `max`. |
| `distanceCheck(x1, y1, x2, y2)` | Distance between two points; 99999 when an `x` is nil. |
| `distanceCheck2(a, b)` | Distance between two units; 99999 when one is nil. |
| `los(x1, x2, y1, y2)`, `los2(shooter, target)` | Line of sight between points or units. `los` takes both x values, then both y values. |
| `underCover(dude)` | Whether a soldier is in cover. |
| `floatyText(dude, text)` | Text floating above a soldier, if the floating text option is on. |
| `anounceStuff(text, key)` | An announcement. With a `key`, it takes the place of any announcement still showing with the same key. |
| `createGrunt(x, y, spec)` | Spawns an AI-controlled Allied soldier (tag `"grunt"`) with a random weapon. The game ignores `spec`. |
| `spawnAxisTroops(x, y, spec)` | Spawns a German soldier. The game picks his class and weapon. `spec` is one of its own cases (below), or `""` for none. |
| `createAlliedSoldier(dude)` | Fills an empty table with a new Allied soldier's fields (below). Put the table in `player.deployedTroops` yourself. |
| `weaponCreator(weapon, tag)` | Fills a weapon table for a tag. |
| `death(dude, killerId, outcome)` | Carries out a death. Does nothing unless `health` is 0 or less. `killerId` (the killer's id, for Classic's rescues) and `outcome` (how he fell, such as `"bleed"`, for the memorial) may be left out. |
| `moraleHit(dude, amount)` | Takes `amount` off an Allied soldier's `morale`. A German has a 10% chance to lose that much `momentum`. A soldier made a Ranger (`ranger` is `1`) loses morale only with another Allied soldier ahead of him. |
| `buffer(dude, buffType)`, `hasBuffByTag(tag, dude)` | Gives a timed buff; tests for one. |
| `giveAward(dude, award, icon)`, `hasAward(dude, name)` | Medals. `icon` is the number of the image `award<icon>`. |
| `revealAllEnemies()` | Reveals every German vehicle and soldier for 30 seconds, except soldiers with a stealth or camo buff. |
| `spawnMNB2Wave()` | Spawns a Classic wave and raises `player.currentWave` by 1. |
| `offerDirective(amount)` | Offers `amount` random directives to pick from. Only Classic has the buttons to pick one. |
| `createFire(x, y, size)` | Starts a fire. The fire's own `size` is a tenth of the `size` you give. |
| `createExplosion(tag, x, y, dad)` | An explosion. `tag` is the kind (`"mortarExplosion"`, `"mineExplosion"`, others in the function). An unknown one gives a small standard explosion. `dad` is the soldier responsible, or nil. |
| `p38Strike(x, y, shots)` | An air strike of `shots` rockets near a point, starting 11 to 30 seconds later. Battle conditions that ground the Allied planes can stop it. |
| `destruction(x, y, radius, foo)` | Destroys the trees, placed objects and buildings in an area, and some decals. A `pillBox` stays standing 95 times in 100. Leave `foo` out. |
| `createLootByName(name, x, y)` | Drops an item (`"loot_medPack"`, or `"side_<weapon tag>"` for a weapon). It lies there for 60 seconds. |
| `addParticle(particle, type, x, y, rotation)` | Fills a particle table; then `table.insert(player.particles, particle)`. |
| `newProfile()` | Sets the game's fields in `player` to a fresh profile's. Fields you added stay. |
| `updateProfile(player)` | Upgrades a loaded profile. |
| `setOptionVolume()` | Applies the volume options. |

`spawnAxisTroops` takes these `spec` values:

| `spec` | Soldier |
|---|---|
| `"frontal"` | Walks up to the Allied front line. |
| `"beachGunner"` | Has an MG34. |
| `"beachSoldier"` | Has a K98. |
| `"dead"` | A body. |

The two beach soldiers get a `skill` of 1 while `player.hardcoreDDay` is `0`.

`createAlliedSoldier` makes a recruit at 300, 500 with a Springfield. Some ribbons give a chance of an M1. The player controls him, except in Trench mode, where the AI does.

The game passes more arguments to two of these functions, for its own use. Leave them out: `createFire` takes a fourth (where a molotov's fire came from), and `createExplosion` three more (for its ribbons, memorial and smoke-only shells).

Game text is global variables in `includes/localisation.lua`: `weaponText_<tag>`, `<spec>_skillText_1` to `_3`, `mouseOver<Class>Spec`, `conditionTitle_<n>` and `conditionText_<n>`, `lootText_<item>` ... Change one by assignment in a patch, a `.txt` file in `assets/text/`, or a faction's `[text]`.

Game files: `includes/urb_engine.lua`, `includes/mnb2.lua`, `includes/ai.lua`, `includes/particlesSystem.lua`, `includes/directives.lua`, `includes/localisation.lua`.

---

# Tools

The editor that comes with the launcher is [QM Engine](#qm-engine).

## The `qm` command line

`qm.exe` sits beside `qm-launcher.exe` (the installer makes it optional and can add it to PATH). It shares the launcher's library, profiles and saves.

| Command | Does |
|---|---|
| `qm new <id> "<name>" [--template <t>] [--author <name>] [--dir <folder>]` | Creates a mod folder from a template (below). |
| `qm lint <mod_dir> [--fix]` | Checks one mod against the game's files. Run it before each release. |
| `qm validate [--mod-dir <dir>] [--json]` | Runs a folder of mods together, without the game, and reports failed patches and conflicts. |
| `qm test-patches [--target <file.lua>] [--mod-dir <dir>]` | For each game file, the patches run on it in order, with result and lines written. Uses the same folder as `validate`. |
| `qm faction check <mod_dir> [--json]` | Checks a faction and lists what it changes. |
| `qm language check <folder-or-zip>` | Checks a language pack and counts the texts it still lacks. |
| `qm watch [--relaunch]` | Copies your workspace mods folder into the library and runs `validate` each time you save a file there. `--relaunch` also starts the game, and starts it again when `qm watch` started it. |
| `qm pack <mod_dir> [--out <dir>]` | Builds the release `.zip` and prints its checksum entry. It does not run `lint`. |
| `qm schema [--out <dir>]` | Writes `mod.schema.json`, `qm.schema.json`, `faction.schema.json`, `structures.schema.json` and `sounds.schema.json` into `schemas` (or `--out`). |
| `qm sync-workspace [<dir>]` | Copies the mods of a folder (your workspace mods folder unless given) into the library, or on the Workspace side links your workspace folder's. Folders whose names start with `_` are left out. |
| `qm import <path> [--unmanaged]` | Imports a mod or a pack of them (folder or zip). `--unmanaged` takes a folder with no mod files. |
| `qm launch [--profile <id>] [--vanilla] [--steam \| --direct]` | Starts the game with a profile (default: active), and waits until it closes. `--vanilla` starts it without mods: the save is backed up first, and you are asked afterwards whether to put it back. |
| `qm status` | Game path and version, installed mods, profiles with their ids, recent crashes. |

`qm profile ...` and `qm save ...` manage profiles and save slots; `qm verify-library` checks that no installed mod's files changed. `qm --help` lists everything.

`qm lint` checks:

- `mod.json`, `qm.toml`, the files in `qm/` and the mod's other data files: `config.toml`, `faction.toml`, `structures.toml`, `sounds.toml` and `languages/`.
- Every patch, by running it on the game's files. A pattern matching nothing is an error, a count other than `times` a warning.
- Every Lua file, by compiling it with the game's Lua. This needs the game's folder, set in the launcher.
- `qm_features`. It names features the mod uses but does not list, and `--fix` adds them.
- What the code can do ([The security scan](#the-security-scan)).

It ends with an error code when the mod fails. It never asks for `min_qm` or `tall_maps`, so list those yourself.

`qm validate` checks the folder given with `--mod-dir`. Without it, that is your workspace mods folder when one is set, else the active profile's mods. Its exit code does not tell of conflicts; read the report.

`qm watch` reacts to `.lua`, `.toml` and `.json` files, and to sounds, images, fonts and `.txt` files in `assets/`. `--relaunch` starts the game with the active profile. A game that `qm watch` started is closed first; any other is left as it is.

### Templates

`qm new <id> "<name>" --template <template>` copies one of the [templates](#starting-from-a-template) (default `first-patch`) into a new folder, with your id and name in place of the template's. The folder is named after the mod and keeps only the name's letters, digits, `_` and `-`. If the template has no `README.md`, the mod gets one with next steps.

The command refuses a folder that exists, and an id that does not start with a letter. `--author "<name>"` fills in `authors` (`Unknown` without it). `--dir <folder>` makes the mod elsewhere. Every template passes `qm lint` as it is. `qm --help` lists them.

Older names still give the template that took them in:

| Template | Older names |
|---|---|
| `first-patch` | `patch`, `single_anchor_patch` |
| `module` | `multi_file_engine_hook`, `gameplay_patch` |
| `options` | `settings`, `gmenu_settings`, `gmenu_config` |
| `replace-sounds` | `assets`, `sound_replacer`, `asset_file_injection`, `custom_battle_music` |
| `replace-images` | `sprite_replacer` |
| `faction-minimal` | `faction`, `faction_mod` |

So does every template id from before 2.2.2 that was merged into another.

## Editor schemas

The schemas give completion and error checking as you type:

- `mod.json`: add `"$schema": "<path>/mod.schema.json"`.
- `qm.toml`, `faction.toml`, `structures.toml`, `sounds.toml`: make the first line `#:schema <path>/qm.schema.json` (or `faction.schema.json`, `structures.schema.json`, `sounds.schema.json`). This needs a TOML extension that reads schemas, such as Even Better TOML for VS Code.

A mod made with `qm new` has these lines already. `<path>` is your own copy (`qm schema --out <folder>`) or the site, which has the current ones:

```
https://gamiseus.github.io/schemas/mod.schema.json
https://gamiseus.github.io/schemas/qm.schema.json
https://gamiseus.github.io/schemas/faction.schema.json
https://gamiseus.github.io/schemas/structures.schema.json
https://gamiseus.github.io/schemas/sounds.schema.json
```

## The `qm` Lua module

In the game, `require "qm"` (or `"quartermaster"`) returns QuarterMaster's information and helpers.

```lua
local qm = require "qm"
print(qm.name, qm.version)       -- "QuarterMaster" and the running version
print(qm.mod_dir)                -- the Mods folder
```

| Member | Is |
|---|---|
| `name`, `short_name`, `version` | `"QuarterMaster"`, `"QM"`, the version. |
| `mod_dir` | The Mods folder's path. |
| `log_path` | The current log file's path. |
| `debug`, `dev` | `true` in [debug mode](#debug-mode), or with [developer commands](#developer-commands). |
| `dump_game_files(target, filter)` | Debug mode only. Extracts the game's original files (below). Also called `dump_vanilla`. |
| `dump_patched()` | Debug mode only. Writes every game Lua file, patched, to `Mods/qm/dump/`, whether the game has loaded it or not. Returns the same as `dump_game_files`. |
| `get_var(name)`, `set_var(name, value)`, `remove_var(name)` | Read and change the mods' [`[vars]`](#variables-vars) values, as text (below). |
| `reload_patches()` | Re-reads every mod's patch files (below). Returns `true` or `false, message`. |
| `set_dump_all(on)`, `is_dump_all()` | Whether every loaded file goes to the dump folders, not only patched ones. Off by default, on in debug mode. |

`dump_game_files` writes to `target`, a full path or one relative to the Mods folder (default `qm/game-dump`). `filter` is a file ending such as `"lua"` (default) or `"png"`, or `"*"` for all files. It returns `true, count, path` or `false, message`.

A value from `set_var` lasts until the game closes and goes into the payloads of game files loaded after it. `remove_var` takes it away and returns it; payloads then get the value from the files again. `get_var` and `remove_var` return nothing for an unknown name.

`reload_patches` affects game files loaded from then on. Those already loaded stay as patched. `get_var` then gives the files' new values, except for names set with `set_var`.

### `QM.Sprites`

`QM.Sprites` sets an image's shown size ([Image resolution and size](#image-resolution-and-size)) and its place in its box ([Lining an image up](#lining-an-image-up)) in every modded game.

```lua
local badge = QM.Files.image("example_mod", "art/example_badge.png")   -- a 400x400 file
QM.Sprites.setScale(badge, 0.25)
print(badge:getWidth())                                                -- 100
```

`QM.Sprites` needs `sprite_sizes` in `qm_features`, and `sprite_transforms` too for `setTransform` and `transformOf`. [`QM.Files`](#files-of-a-mod-qmfiles) loads the image from your mod's folder and needs `mod_files`. `love.graphics.newImage` with a path looks only in the game's files and its save folder.

| Function | Does |
|---|---|
| `setSize(image, w, h)` | Shows the image at an exact size. |
| `setScale(image, k)` | Shows it at `k` times its pixel size. |
| `matchSize(image, other)` | Shows it at `other`'s shown size. |
| `setTransform(image, t)` | Moves, sizes, turns and mirrors the picture in its box (below). `nil` removes the place. |
| `transformOf(image)` | Its place as `setTransform` takes it, or `nil`. |
| `reset(image)` | Back to its pixel size, with no place. |
| `rawSize(image)` | The file's real width and height. |
| `scaleOf(image)` | Shown size over pixel size, as width and height; `1, 1` at pixel size. |

`setTransform` takes any of the `[sprites]` keys: `{ offset = { x, y }, draw_size = { w, h }, rotate = degrees, flip = "x" }`. `flip` is `"x"`, `"y"` or `"xy"`. Each call sets the whole place, so a key left out goes back to none.

`setSize`, `setScale`, `matchSize` and `setTransform` return `true`. They return `false` when they are given something other than an image, or a size that is not above 0.

`love.graphics.draw` draws a sized image at its shown size and place. A draw with a Quad or a Transform is the exception: it draws the file's own pixels. To copy an image's own pixels (onto a Canvas, into an atlas), draw it at one over `scaleOf`. This works for an image without a place:

```lua
local kx, ky = QM.Sprites.scaleOf(badge)
love.graphics.draw(badge, 0, 0, 0, 1 / kx, 1 / ky)          -- 400x400 pixels
```

### `QM.Log` and `QM.Check`

`QM.Log` writes warnings to the log and keeps them for the launcher's Health card, which lists the last run's by mod. `QM.Check` checks your mod's names once the game has loaded.

```lua
QM.Log.warn("ExampleMod", "no spawn point on this map, using the edge")
QM.Check.ref("image", "example_badge", "example_mod", "[example.badge]")
```

| Function | Does |
|---|---|
| `QM.Log.warn(area, text[, mod_id])`, `QM.Log.error(...)` | Logs `[QM][area] text`, an error on an `ERROR` line, and keeps it with its mod: `mod_id`, else the calling mod. A run keeps the first 300 and counts the rest. |
| `QM.Check.ref(kind, name[, mod_id[, where]])` | Checks that a global named `name` exists, after `love.load` (at once if called later). |
| `QM.Check.bad[name]` | `true` for a name found missing. |

The `kind` of `QM.Check.ref` is `"image"` for a loaded image or `"global"` for any value. Another `kind` checks nothing. A missing name is a `[QM][Check]` warning with the nearest match and `where`, your label for it.

QuarterMaster checks item pool entries (`[pools]`, `QM.Pools.edit`) this way and leaves missing ones out, so the game never draws them.

## The launcher

A mod's page:

| Tab | Shows |
|---|---|
| Overview | Description, authors, links and README. Also the mod's color in the patch views. |
| Options | The mod's `config.toml` options, editable outside the game. Only a mod with a config has this tab. |
| Patches | Every patch and whether it applied, conflicts with other mods, and their fixes. |
| Load order | Where the mod sits and what it depends on. |
| Files | The mod's files with sizes (click one to view it). |
| Security | What the [code scan](#the-security-scan) found, and whether the files still match the installed ones. |

The **Patches** page has all enabled mods together: each changed file with its patches, their order, your fixes and the replaced files. Each patch has a check box that turns it off for the profile, in every list; Ctrl+Z takes that back. When other patches need the one you turn off, the launcher asks first. In a line that was replaced, the words that differ are marked. Ctrl+F searches the code. Long lines scroll sideways, and **Wrap** wraps them. **Assets** lists every sound, image and font a mod or faction replaces; **View** shows the game's file beside each mod's.

Some conflicts have no line, such as a module replacing a whole game file or two mods setting one `[vars]` name. The page lists them apart from the files, with **View** for the game file they name and **Dismiss**. A dismissed conflict moves to a list of its own for that profile and stops counting until **Show again**. Errors can't be dismissed.

**Versions.** With several versions installed, a mod's version in the mod list is a picker, and the Overview tab lists the versions and removes them. Each profile uses the newest until you pick another. A profile on a removed version goes back to the newest.

Adding another version of an installed mod from a file asks what to do:

- **Upgrade** replaces the installed one. An older version that a profile is set to stays.
- **Install alongside** keeps them all, and profiles with the mod on stay on the version they use.

Updates upgrade, unless **Settings > Updates > Keep the old version when a mod updates** is on.

**Sharing a profile.** Copy or export it in **Manage profiles**, and import it in the profile menu:

- **Copy share code** copies a `QM2-` code: mods and versions, load order, mod options. Mods not in Browse can't travel in a code; the launcher names them when it copies.
- **Import share code** shows each mod as installed, to download or missing. It downloads from Browse, checks the downloads against the published files, and makes the profile.
- **Export as modpack...** saves a `.qmpack` file. A mod whose installed version is a release in Browse is only listed, and is downloaded on import. Other mods' files go inside, and so do those of every mod from your workspace folder. **Put every mod's files in the modpack** includes them all, for players offline. A modpack holds at most 512 MB of mod files.
- **Import modpack...** imports a `.qmpack` file. Dropping the file on the launcher does the same.

A launcher older than the one that made a code or modpack refuses it. A mod version no longer downloadable is replaced by the version you have installed, else by Browse's current one, and the import says so. Mods needing a newer QuarterMaster (`min_qm` or `qm_features`) are named first.

**Starting a profile from a shortcut.** `qm-launcher.exe --launch <profile id>` starts the game with that profile's mods without opening the launcher's window, and stays in the background until the game closes and the game folder is put back. When the launcher is already open, it starts the game instead. `qm status` lists the profiles with their ids.

A share code also works as a link, `qm://import-profile?code=QM2-...`, and Windows opens `.qmpack` files. Both open the import in the launcher; nothing is made until you press **Import**. The installer registers both; with the zip, run `qm register-protocols` once with the `qm.exe` beside the launcher.

A mod's version comes from `mod.json` or its `qm.toml` `[manifest]`. A mod with neither (only `assets/`, or only a `faction.toml`) installs as `0.0.0`; any later version counts as newer.

The Diagnostics screen has the crash list ([Crashes](#crashes)), the live log and a health report. **Settings > Launch** has the switches for [debug mode](#debug-mode) and the game's [developer commands](#developer-commands), for every profile.

**Language.** **Settings > Appearance > Language** sets the language of the launcher and the game, for every profile. The installer asks for it. If it did not, the first-start setup does. Both start on Windows' language when there is a translation. QuarterMaster downloads a language when you pick it and keeps it up to date. **Add from a file** installs a language pack you have as a zip. What has no translation shows in English, and logs, crash reports and the crash screen are always in English.

A language does not count as a mod: without mods, Steam achievements stay on. They are off if debug mode or developer commands are on, or if a file in the game's save folder takes the place of one of the game's. The Diagnostics screen says which it is and can move such files to a backup.

[TRANSLATING.md](https://github.com/Gamiseus/QuarterMaster/blob/main/TRANSLATING.md) explains how to make a translation, and [Other languages](#other-languages-languages) how to translate your mod.

### Game window settings

**Settings > Game window** sets Sharp picture, window size, resizable, VSync and monitor. Each stays the game's own until you change it and press **Apply**.

The launcher writes your values into its own mod, **Game window settings** (id `qm_game_window`), and turns it on in the active profile the first time. Turn it on in other profiles from the mod list. The Vanilla profile never uses it. Don't use its id for your mod.

The mod appends to `conf.lua`, runs the game's `love.conf`, then sets your values, so they win over a mod editing the same lines. As the game loads, it sets its window again: 1280 by 720, not resizable, with VSync, on the first monitor. The mod's code at the top of `main.lua` keeps the VSync and monitor you picked.

The window size and resizable count only with [Sharp picture](#sharp-picture) on, since the game alone would draw its 1280 by 720 in the corner of a larger window. To drag the window's edges, also turn off Borderless window in the game's options. Full screen and the window's border are in the game's own options.

#### Sharp picture

The game draws for 1280 by 720, and full screen only enlarges that. With **Sharp picture** on (3.2.0), it is drawn with as many pixels as the window has. Text gains the most. An image gains only where its file is larger than the size it is drawn at, such as a mod's image with a [size of its own](#image-resolution-and-size). Full screen uses the monitor's own mode, and a window of another shape gets black bars. It counts from the next start of the game.

Nothing changes in how a mod draws: the screen stays 1280 by 720, and `love.graphics.getDimensions()`, `love.window.getMode()` and the mouse answer in those units. When your Lua calls LÖVE itself:

- One unit can be more than one pixel. `love.graphics.getDPIScale()` says how many, `getPixelDimensions()` the size in pixels.
- `love.graphics.newCanvas()` without a size, or with 1280 by 720, gets the window's pixels, so the image data read from it is larger than 1280 by 720. A canvas of any other size, or with a `dpiscale` of its own, is made as you ask.
- In a pixel shader, the screen position and `love_ScreenSize` are in pixels. Divide one by the other rather than by 1280 or 720.
- A font is made for the monitor's resolution at the same size on the screen. A line can come out a pixel or two longer or shorter, so measure it with `getWidth` when it has to fit.
- `love.window.setMode` with a size other than 1280 by 720 turns Sharp picture off until the game closes, for a mod that scales the game itself.

### Old Mods folders and manual installs

A real `Mods` folder in the game folder that the launcher did not make is copied into its `backups` folder before the launcher links its own. **Settings > Backups** opens that folder. While there are such copies, its **Copies of old Mods folders** row lists and deletes them.

A hand install is `winmm.dll` and a `Mods` folder in the game folder. When the launcher finds one, it offers to take it over. **Import** does this:

1. It copies each mod the library does not have yet into it.
2. It turns those mods on in the active profile, except in Vanilla, which runs no mods.
3. It moves the folder into `backups` and deletes the old `winmm.dll`. The launcher adds its own at each launch.

A folder that isn't a readable mod is listed with the reason. **Not now** changes nothing; the offer returns next start.

### Where the launcher keeps its data

| How it was installed | Data folder |
|---|---|
| With the installer | `qm-data` in the install folder, by default `C:\Program Files\QuarterMaster\qm-data` |
| The zip, unpacked anywhere | `qm-data` beside `qm-launcher.exe` (the zip's `portable.txt` asks for this) |
| `qm-launcher.exe` alone, with no `portable.txt` beside it | `%APPDATA%\QuarterMaster` |

The data folder holds the library, profiles, save slots, backups and settings; **Settings > Folders** opens it. A launcher keeping its data beside itself offers once to move earlier data from `%APPDATA%\QuarterMaster`.

First start also asks for the game, the save folder, a workspace mods folder, and whether to start the game through Steam or directly. The workspace mods folder is only for making mods. The suggested one is `mod-workspace` beside `qm-data`, or inside `%APPDATA%\QuarterMaster` when the data is there.

Uninstalling takes QuarterMaster's files out of the game folder; a checkbox decides whether `qm-data` goes too. A workspace mods folder is never deleted.

### Reporting a problem

**Report a problem** (Diagnostics, and Settings > About) asks the topic, a title and what happened, then opens a QuarterMaster GitHub issue with that text; the launcher sends nothing.

**Make a report file to attach** also writes a zip for the issue. It holds the description, mod list and load order, launcher settings, the ends of the launcher and game logs, and recent crash reports, without your Windows user name or Steam id. Ask players reporting a problem with your mod for it.

## The security scan

QuarterMaster lists what each mod's code can do, so players can decide what to trust. Nothing is blocked. A mod with no findings shows "No risky capabilities found."

The scan reads `.lua` and `.toml` files, other files a patch names as a `source`, and any mod file its Lua names in quotes (`dofile("extra.dat")`). Images, sounds and fonts named in Lua are not read as code. It does not see a file name built at run time, nor a file over 2 MB that is not `.lua` or `.toml`.

It looks for the calls below as they are written, line by line, and skips comment lines. A function called under another name (`local run = os.execute`) is missed.

| Capability | Found by | Rated |
|---|---|---|
| Running programs, deleting or renaming files | `os.execute`, `io.popen`, `os.remove`, `os.rename` | High |
| Native code | `require "ffi"`, `ffi.load`, `ffi.cdef`, `ffi.C`, `package.loadlib` | High |
| Network access | `require` of `"socket"`, `"socket.http"`, `"ssl.https"` or `"enet"` | Medium |
| Reading or writing any file | `io.open` | Low |
| Loading code at run time | `loadstring`, `loadfile`, `dofile` | Low |

Prefer `love.filesystem`: it stays in the game's save folder and isn't flagged. `qm lint` shows the same findings before you publish.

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
| `priority` | yes | yes | yes | yes |
| `on_failure` | yes | yes | | |
| `before`, `after` (patch order) | yes | yes | yes | |
| `requires`, `anchors`, `sites`, `stack` | yes | yes | | |
| `apply_as` | yes | | | |

Some need a name in `qm_features`:

- `anchors` and `sites` need `anchors`, and on a regex patch `regex_anchors` too.
- `stack` needs `stack_hint`.
- `apply_as` needs `apply_as`.
- The `[[<type>]]` form needs `short_patches`.

## Positions

| Patch type | Values |
|---|---|
| Pattern, regex | `"before"`, `"after"`, `"at"` |
| Copy | `"prepend"`, `"append"` |

## qm.toml data tables

Which game modes each reaches: [Game modes](#what-reaches-which-mode).

| Table | In `qm_features` | Section |
|---|---|---|
| `[sound_lines.<name>]` | `sound_lines` | [Sound lines](#sound-lines-sound_lines) |
| `[strings]` | `strings` | [Text written into the code](#text-written-into-the-code-strings) |
| `[sprites]` | `sprite_sizes`; also `sprite_transforms` for `offset`, `rotate`, `flip`, `draw_size` | [Image resolution and size](#image-resolution-and-size) |
| `[buffs.<name>]` | `buffs` | [Buffs](#buffs-buffs) |
| `[perks.<name>]` | `perks` | [Perks](#perks-perks) |
| `[abilities.<name>]` | `abilities` | [Commander abilities](#commander-abilities-abilities) |
| `[resources.<name>]` | `resources` | [Resources](#resources-resources) |
| `[pools.<pool>]` | `item_pools` | [Loot and weapon pools](#pools-pools) |
| `[[ordnance]]`, `[[explosions]]` | `ordnance_tables` | [Ordnance](#ordnance-ordnance-and-explosions) |
| `[vehicles.<tag>]` | `vehicles` | [Vehicle numbers](#vehicle-numbers-vehicles) |
| `[[vehicle_variants]]` | `variant_tables` | [Variants from any mod](#variants-from-any-mod-vehicle_variants) |
| `[campaign]` | `campaign_maps` | [Campaign maps](#campaign-maps-campaign) |
| `[[waves]]` | `wave_tables` | [The enemy's waves](#the-enemys-waves-waves) |
| `[conditions.<name>]` | `conditions` | [Battle conditions](#battle-conditions-conditions) |
| `[conditions.<name>] objective` | `objectives` | [Objectives](#objectives-what-the-squad-has-to-do) |
| `[[game_modes]]` | `game_modes` | [A mode in `qm.toml`](#a-mode-in-qmtoml-game_modes) |
| `[scenes.<key>]` | `scenes` | [Scenes](#scenes-scenes) |
| `[map_types.<key>]`, `[map] types` | `map_types` | [Map types](#map-types-map_types) |
| `[[spawn_zones]]` | `spawn_zones` | [Zones and spawns](#spawn-zones-spawn_zones) |
| `[map]` | `placed_objects` | [Objects on the map](#objects-on-the-map-map-and-place) |
| `[sprites.<image>] variants` | `map_variants` | [Variants](#variants-other-looks-for-map-objects) |
| `[[civilians]]` | `civilians` | [Civilians](#civilians-civilians) |
| `[bodies.<unit>]` | `bodies` | [A soldier's size](#a-soldiers-size-bodies-and-qmbodies) |
| `[soldiers.<unit>]` | `soldiers` | [A soldier's numbers](#a-soldiers-numbers-soldiers-and-qmsoldiers) |
| `[[overrides]]` | `overrides` | [Compatibility patches](#compatibility-patches) |
| `[[asset_choices]]` | `asset_choices` | [Choosing whose file loads](#choosing-whose-file-loads) |
| `[hud]` | `hud` | [Battle screen](#battle-screen) |

An `icon` from a file also needs `icon_files`. Structures have their own file, `structures.toml` (`structures`): [Structures](#structures-structurestoml).

## config.toml tables

| Table | Required keys | Optional keys |
|---|---|---|
| top level | | `name` |
| `[[options]]` | `id`, `label` | `type`, `default`, `description`, `options`, `labels`, `min`, `max`, `step`, `button_text`, `on_click`, `show_if`, `submenu`, `locked`, `locked_if`, `max_length`, `placeholder`, `aliases` |
| `[[keybinds]]` | `id`, `name`, `default` | `category`, `tab`, `modifiers`, `secondary`, `description`, `on_trigger` |
| `[[modes]]` | `id`, `title` | `subtitle`, `description`, `icon`, `priority`, `on_click` |
| `[[pages]]` | `id`, `title` | `content`, `action_label`, `action_on_click` |

## Where things are stored

| What | Where |
|---|---|
| Mod settings | `saveModSettings.lua` in the game's save folder; in Lua, `QM.settings.<mod_id>.<option_id>` |
| Keybinds | `saveKeybinds.lua` in the game's save folder |
| The game save | `saveMNB3.lua` for the Campaign, `saveMNB2.lua` for Classic and Trench mode, `saveMazocore.lua` for Mazocore, `saveMode_<mod id>.<mode id>.lua` for a [mod's own mode](#the-modes-save). The one in use is loaded into `player`. |
| Logs, dumps, crash reports | `Mods/qm/`. With the launcher, the game folder has it only while the game runs (below). |

Each game save has the game's `.pending`, `.bak` and `.bak2` copies. For the Campaign, an older version's `backUp.lua` is still read, never written.

The launcher's `Mods` folder is the profile's, `profiles/<profile id>/Mods/` in the [data folder](#where-the-launcher-keeps-its-data). Look for `qm/` there once the game has closed. In a hand install, `Mods/qm/` stays in the game folder.

Game files: `main.lua` (`love.load`), `includes/urb_engine.lua` (`menu_classicButton`, `newProfile`).

## Ids to keep unique

Every mod shares these names, so start each with your mod id:

- patch ids (`example_mod:name`)
- keybind ids (`example_mod_ping`)
- `[vars]` names
- module names (`name` of a module patch)
- your own images in `assets/`, whose file names become global variables, and a faction's new weapon tags
- button labels, and so their `<label>Button` functions
- global variables and fields you add to `player` or to soldiers
- files you write with `love.filesystem`
