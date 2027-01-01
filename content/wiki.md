# QuarterMaster Modding Wiki

Everything a mod author can use in QuarterMaster (QM) for *Mud and Blood* 1.0, from swapping a sound to patching the game's code and publishing the mod.

After **Getting started**, five groups cover one part of the game each, from soldiers to the battle map. Their pages take a few lines of TOML and no code, and each ends with the `QM` Lua module that does the same; tables only a faction takes say so. Faction mods, code and Lua, working with other mods, testing and publishing, and reference pages follow.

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
| Build battle maps, place objects, give buildings walls and cover, or add civilians | TOML only | [Map types](#map-types), [Map objects](#map-objects), [Structures](#structures), [Civilians](#civilians) |
| Put a different army on one side | One data file plus art and sound | [Faction mods](#faction-mods-factiontoml) |
| Change a number or a line in the game's code | TOML patches | [Changing game code](#changing-game-code-qmtoml) |
| Add your own Lua code | TOML plus Lua | [Adding your own Lua files](#adding-your-own-lua-files), [Events, saves and the AI](#events-saves-and-the-ai) |
| Give players settings, keybinds or a menu page | A `config.toml`, plus Lua to act on it | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) |
| Make your mod work with another mod | Anchors and compatibility patches | [Working with other mods](#working-with-other-mods), [Compatibility patches](#compatibility-patches-and-adjusted-copies) |
| Look up a game table, function or key | | [Game reference](#game-reference), [Quick reference](#quick-reference) |
| Test, debug, package and publish | | [Testing and debugging](#testing-and-debugging), [Packaging and publishing](#packaging-and-publishing), [Tools](#tools) |
| Make mods inside the launcher, checked as you type | A workspace folder | [The Mod Engine](#the-mod-engine) |

The wiki describes the newest QuarterMaster, the top entry of the [changelog](../Quartermaster/CHANGELOG.md).

---

<!-- group: Getting started -->

# What a mod is

## How QuarterMaster loads mods

QuarterMaster never changes the game's files on disk. Its `winmm.dll`, next to `mnb.exe`, loads with the game and patches each of the game's Lua files in memory as it loads, with the changes of every enabled mod. Remove the mods and the game is vanilla again.

The launcher keeps mods in a library and builds the active profile's `Mods` folder, which the game reads. While you develop, it can run a workspace folder's mods directly ([Testing and debugging](#testing-and-debugging)).

## The files in a mod

A mod is a folder or a `.zip` of one. Every file is optional, but there must be something QuarterMaster can load.

```
ExampleMod/
  mod.json          who the mod is: id, name, version, what it needs
  qm.toml           changes to game data and game code (patches)
  config.toml       settings, keybinds and menu entries
  faction.toml      a faction that replaces the Allies or the Germans
  structures.toml   walls, windows and cover on buildings and map objects
  assets/           sounds, music, sprites and fonts that replace the game's
  languages/        the mod's texts in other languages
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
| `languages/` | Game | You [translate your mod](#other-languages-languages). |

Other layouts QuarterMaster accepts:

- Version folders (`ExampleMod/1.0.0/mod.json`): when the top folder has no mod files, the newest is used. The launcher's library stores mods this way.
- A zip works like a folder, its files in one folder inside (`ExampleMod/mod.json`, as `qm pack` builds it) or loose at the top. The launcher unpacks zips on import, so this matters only for zips placed by hand.
- Every `.toml` under the mod's `qm/` folder loads as a patch file too, after `qm.toml`, in file-name order.
- `quartermaster.toml` is another name for `qm.toml` (`qm.toml` wins if both exist).

One copy loads per mod id: of two folders or zips with the same id, a folder wins over a zip, otherwise the first by name, and `qm validate` warns about the other. A mod folder holding a `.qmignore` file is skipped.

Template: [`empty`](#starting-from-a-template).

## mod.json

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

Only `id`, `name` and `version` are required. `$schema` gives completion and error checks in editors that support JSON Schema; `qm schema --out <folder>` writes a copy to point it at.

| Key | Meaning |
|---|---|
| `id` | Permanent identifier: 1 to 64 lowercase letters, digits, `_` and `-` (`example_mod`). The site's mod list takes no other: `qm lint` and the Mod Engine warn, and packing a release refuses it. Other mods, saves and settings refer to it, so never change it after release. |
| `name` | The name players see. |
| `version` | Such as `1.0.0`. Raise it with every release. |
| `authors` | A list of names; `"author": "Your Name"` also works. |
| `description` | A short summary. |
| `category` | One of `Core`, `UI`, `Gameplay`, `Content`, `Audio`, `Visuals`, `Tools`, `Dev`, `Modpack`, `Other`; `qm lint` warns about any other. |
| `tags` | Free-form labels for searching. |
| `load_priority` | When the mod's changes run; lower first. Default 50. Mods others build on use 5 or 10, tools that should run last 90. |
| `game_version` | Supported game versions, as a range (`">=0.5.3"`). |
| `entry_patch` | Not used: the game loads `qm.toml` (or `quartermaster.toml`) and `qm/*.toml`. `qm lint` warns when it names another file. |
| `homepage`, `github`, `nexus` | Links shown on the mod's page. |
| `update_keys` | Where the launcher looks for updates: `"GitHub:owner/repo#ExampleMod.zip"`. Other keys, such as a Nexus Mods page id, are kept but not checked, and `qm lint` warns about them. |
| `relationships` | How the mod relates to other mods (below). |
| `min_qm`, `qm_features` | The QuarterMaster version or features the mod needs ([Feature gates](#feature-gates-min_qm-and-qm_features)). |
| `overrides` | Launcher code-check findings you have reviewed and want silenced ([Code checks](#code-checks)). |
| `save_content` | Weapons the mod adds, with the game weapon each becomes while the mod is off ([Saves and your mod](#saves-and-your-mod)). |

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
| `requires` | Mods this mod can't run without, each with a version range. If one is missing or fails to load, this mod is skipped too. Each also counts as `load_after`, so its changes run first. |
| `recommends`, `suggests` | Mods that go well with this one. Shown to the player, not enforced. |
| `conflicts` | Mods (and versions) that can't run together with this one. |
| `load_after`, `load_before` | Ordering only: load after or before these mods when present; no error if they are missing. |
| `provides` | Other ids this mod answers to: providing `"other_mod"` satisfies another mod's `requires` on it. |

Version ranges use `>=`, `<=`, `>`, `<`, `=`, `^` and `~`, combined with spaces (`">=1.2 <2"`). A bare version means exactly that version; `"*"` means any.

### Saves and your mod

The game saves the whole `player` table, so anything your mod puts there stays after the mod is turned off.

**Values.** A `player.<name>` your code sets that the game's own code never sets is recorded as your mod's (`player._qm_meta` lists the profile, the enabled mods and each mod's values). Once no profile on that save slot loads your mod, the launcher's Saves screen offers **Clean up**: only when the player asks, after a backup, and only for values one mod alone wrote. Use a name of your own (`player.example_mod_points`, not `player.points`).

**Weapons.** A saved soldier carrying your mod's weapon breaks the save once the mod is off, because the game no longer knows the weapon. Declare each one in `mod.json` with the game weapon it becomes:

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

Keys are your weapon tags, values game weapon tags (anything else becomes the K98, and so does a game weapon the game has no picture for). While your mod is off, these weapons are rebuilt as their base weapon when a save loads, in squads, class unlocks and swapped weapons; while it is on, or in a test launch without mods, they are left alone. Factions need no entry ([Players, profiles and saves](#players-profiles-and-saves)).

An undeclared weapon is replaced only when the game could not draw it: a soldier's weapon the game neither knows nor has a `top_<tag>` image for becomes the K98 on load, and the log names it. So does a game weapon the game has no `top_<tag>` picture for. Before a launch, the launcher also warns when the profile's save slot was last played with mods the profile does not load.

Game files: `includes/urb_engine.lua` (`updateProfile`, `postMissionAdmin`, `weaponCreator`), `includes/profileMigrations.lua`, `includes/ser.lua`, `includes/drawFiles.lua` (`drawState0`).

## Feature gates: `min_qm` and `qm_features`

A QuarterMaster older than a mod's `min_qm`, or without a feature in its `qm_features`, skips the mod and every mod that requires it, and tells the player why ("needs QuarterMaster 1.8.0 or newer (this is 1.7.0)").

```json
{
  "min_qm": "1.8.0",
  "qm_features": ["anchors", "apply_as"]
}
```

`min_qm` is a version (that version or newer) or a range (`">=1.8 <2"`); anything else also skips the mod. `qm_features` lists the features the mod uses, and only those. The [Mod Engine](#the-mod-engine) and `qm lint <mod> --fix` fill it in; plain `qm lint` names the missing ones in one warning. Gates cover a whole mod, never a single patch or entry. Patch-level [`requires`](#a-patch-that-needs-another-patch) has no feature name: set `min_qm` if your mod relies on it.

Many feature names also make QuarterMaster add the game-code hooks their features run through, so an unlisted feature can do nothing. A faction gets its hooks from its keys, but an older QuarterMaster leaves out a whole faction that has a table it can't read.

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
| `ordnance` | `QM.Ordnance`, `QM.Explosions`, or `[[ordnance]]` in `faction.toml` | 2.2.0 |
| `skills` | `QM.Skills`, or `[[skills]]` in `faction.toml` | 2.2.0 |
| `ranks` | `[ranks]` in `faction.toml` | 2.2.0 |
| `faction_sprite_sizes` | `[sprites]` entries with a size or a place in `faction.toml` | 2.2.0 |
| `sprite_transforms` | `offset`, `draw_size`, `rotate` or `flip` in a `[sprites]` rule of `qm.toml` | 2.2.0 |
| `grenade_reskins` | An `[[ordnance]]` entry with `reskin` in `faction.toml` | 2.2.2 |
| `skill_backdrops` | `backdrop` or `sprite_icon` on a skill in `faction.toml` | 2.2.2 |
| `faction_intro` | `[intro]` in `faction.toml` | 2.2.2 |
| `promotion_skill` | `promotion_skill` in `faction.toml`'s `[ranks]` | 2.2.2 |
| `weapon_traits` | `heavy_hits`, `suppressed` or `reveal_chance` on a weapon or kind in `faction.toml` | 2.2.2 |
| `weapon_kinds` | `[weapon_kinds]`, or `kind`, `replaces_pickup` or another behaviour key on a weapon in `faction.toml`; `QM.Weapons` | 2.2.2 |
| `faction_sides` | An `[allied]` or `[axis]` table in `faction.toml` (both sides in one file) | 2.2.2 |
| `ordnance_replaces` | `replaces` or `sides` on an `[[ordnance]]` entry in `faction.toml`, or in `QM.Ordnance.register` | 2.2.2 |
| `ordnance_effects` | An `[[ordnance]]` `explosion` that is one of the game's grenade effects (`smoke`, `molotov`, ...) | 2.2.2 |
| `ordnance_speed` | `speed` on an `[[ordnance]]` entry | 2.2.2 |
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
| `campaign_where` | A [`where`](#where-in-the-campaign-where) block on a battle condition, in `qm.toml` or `faction.toml` | 2.4.0 |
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
| `objectives` | A battle condition's [`objective`](#objectives-what-the-squad-has-to-do) in `qm.toml` or `faction.toml`; `QM.Objectives` and the `objective_met` and `objective_failed` events | 2.4.0 |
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
| `soldier_events` | The [`soldier_spawned`](#game-events-qmevents) event | 2.5.0 |
| `config_text` | [`type = "text"` options](#locked-rows-and-text-options) | 2.5.0 |
| `ribbons` | [Ribbons](#ribbons-qmribbons): `QM.Ribbons` | 2.5.0 |
| `tp_cap` | [`QM.TP.cap`](#classics-tp-qmtp) | 2.6.0 |
| `campaign_length` | [`[campaign]` `length` and `days`](#the-wars-length-length-and-days), `QM.Campaign.setLength` | 2.6.0 |
| `crews` | [Crews who leave their vehicles](#crews-who-leave-their-vehicles-qmcrews): `[units.tank_crew]`, a `bailout` frame, `QM.Crews`, `crew_bailed_out` | 2.6.0 |
| `era_weapons` | [Weapons of another era](#weapons-of-another-era): `ranged`, `charge`, `reload_time`, `muzzle_smoke`, `volley_stagger`, an ability's `volley`, `[[explosions]]` `impact` and `solid_shot`, `soldier_fired` | 2.6.0 |
| `object_buffs` | [Buffs held by map objects](#buffs-held-by-map-objects): `held_by` `objects` and `trees`, an aura's `scale`, `max` and `targets = "objects"`, and the numbers `cover`, `sight`, `blast_resist`, `burns` and `damage_per_second` | 2.6.0 |
| `map_groups` | [Groups](#groups-objects-trees-and-rocks-by-rules) in a map type: `[map_types.<key>.groups]` | 2.6.0 |
| `obstacles` | [Obstacles](#obstacles): `QM.Obstacles`, and `obstacle` on a map type's marks and areas | 3.0.0 |
| `zones` | [Zones](#zones-and-spawns): `QM.Zones` and the `zone_taken` event, and `zone` in a map type | 3.0.0 |
| `spawn_zones` | [Spawn zones](#zones-and-spawns): `[[spawn_zones]]`, `QM.Spawns` and the `zone_spawned` event, and `spawns` in a map type | 3.0.0 |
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
| `particles` | [Particles](#particles-qmparticles): `QM.Particles`, and `QM.Draw`'s particle layers | 3.0.0 |
| `decals` | [Decals](#decals-qmdecals): `QM.Decals`, and `QM.Draw`'s decal layers | 3.0.0 |
| `resources` | [Resources](#resources-resources): `[resources]` in `qm.toml` and a faction, `cost` on skills, weapons and abilities, a buff's `drain`; `QM.Resources` | 2.4.0 |

---

# Replacing art and sound (`assets/`)

The simplest mod is an `assets/` folder and nothing else: each file replaces the game's file of the same name.

**Modes.** Every [game mode](#game-modes).

```
ExampleSounds/
  assets/
    sounds/
      garand1.wav
      garand2.wav
    sprites/
      allied_idle.png
```

The game's files are packed inside `mnb.exe`; to get them, start the game in [debug mode](#debug-mode) and press Ctrl+Shift+Alt+D, which extracts them all to `Mods/qm/game-dump-full/`.

## What it can replace

Any sound, image, font or text the game loads from a file, at startup or later:

- **Sound effects** (about 1,300 in `sounds/`), such as `garand1`, `boltOpen1`, `airBurst1`, `pantherIdle`, `bodyFalls1`, `rainSound` and `mapClick`.
- **Voice lines** (about 2,000 in `sounds/vo/allied`, `vo/axis` and `vo/frenchies`): everything soldiers say.
- **Music** (`music/`): the menu, landing, victory and defeat tracks (`MudAndBloodFull`, `beachTrack`, `victorySong`, `squadLost`).
- **Images** (about 3,000 in `sprites/`, plus `ui/`, `cheevos/` and `splash/`), from soldiers to achievements and splash screens.
- **The window's icon**: `assets/ui/mnb.png`, or `icone = "icons/window.png"` under a faction's `[sprites]` (3.1.0).
- **Fonts and text**: the game's font and the strings in its `localisation.lua`.
- **Files of your own**, as new assets for your patches and factions.

What an asset can't do:

- It can't change when, how often or how loud a sound plays, or where an image is drawn: `[sprites]` rules move and resize images, and a [patch](#changing-game-code-qmtoml) or Lua changes behaviour.
- Shapes, text the game writes with the font (use [`[strings]`](#text-written-into-the-code-strings)) and shader effects such as film grain and fog have no file to replace.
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
| `assets/fonts/` | A font: the game's are `impact.ttf` (nearly all of its text; small print in the menus and the letters home use LÖVE's own font, which has no file) and `korean.ttf` (shipped, not used) | `.ttf`, `.otf` |
| `assets/text/` | A game text string | `.txt` |

Folder names are forgiving: `sfx` and `audio` work as `sounds`, `voice` and `voices` as `vo`, `bgm` as `music`, `gfx` and `images` as `sprites`, `descriptions` as `text`. A file directly in `assets/` is sorted by type. Other subfolders are only for your tidiness, except `ui`, `cheevos` and `splash`, which are the game's folders (`ui` shares some file names with `sprites`).

Templates: [`replace-sounds`](#starting-from-a-template) (music), [`replace-text`](#starting-from-a-template) (fonts).

## How a file finds what it replaces

QuarterMaster tries, in order:

1. A game file with the same folder and name (`assets/sounds/garand1.wav` replaces `sounds/garand1.wav`), even when the game keeps it under a variable of another name.
2. For audio, a game variable named after the file plus `Sound` or `Music`.
3. A game file with the same name in any folder.
4. A game variable with exactly the file's name, unless the game loads that variable from a file of another name. The game loads `supplyCrate` from `sprites/lootCrate.png` and `m5_debris1` from `sprites/m5_debris_1.png`, so `assets/sprites/m5_debris1.png` replaces nothing; the log names the file to use instead.

A replacement sound keeps the original's volume, looping and streaming. Any other file is a **new** asset under its own name: `top_example.png` becomes the game variable `top_example`.

Template: [`replace-sounds`](#starting-from-a-template).

## Numbered sound pools

Many sounds come in numbered sets the game picks from at random (`garand1.wav` to `garand4.wav`, `contact1.wav` to `contact35.wav`), for sound effects, voice lines and music alike:

- Replace any of them by number; the rest keep the game's recording. To have only yours play, use a [sound line](#sound-lines-sound_lines), or a faction's [`[voices]`](#voices-voices) for a folder of voice lines.
- Add numbers beyond the game's (`garand5.wav`, `contact36.wav`) and the game picks from the larger set.
- Add numbered versions of a single sound (`mg42Sound1.wav`, `mg42Sound2.wav`) and each play picks one.

Game files: `main.lua` (`love.load`), `includes/ai.lua`, `includes/urb_engine.lua` (`randNbr`).

Template: [`replace-sounds`](#starting-from-a-template).

## Sound lines: `[sound_lines]`

A sound line is one or more of your files, played in place of game sounds: a single sound (`rainSound`), a whole set (`contact`, all of `contact1` to `contact35`) or one number of a set (`contact7`). Two recordings can stand in for 35, or 50 for 4.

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

| Key | Meaning |
|---|---|
| `files` | Your files (`.wav`, `.ogg` or `.mp3`, anywhere in the mod); each play picks one. `weight = 3` makes a file three times as likely as one without (1). An empty list silences the sounds it replaces. |
| `replaces` | The game's sounds by the names its code uses, usually the file name without its number (`contact1.wav` to `contact35.wav` are `contact`), as in the [game dump](#replacing-art-and-sound-assets). One line can replace several. |

- A line plays where and as often as each sound it replaces, at its volume, looping and streaming. A sound the game loops and later stops (rain, the menu music) takes the line's first file, so the game can stop it.
- Lines go in `qm.toml`, in a `sounds.toml` beside it, or in a `faction.toml`, applied while the faction is active. In a faction file for both sides, a line's Allied voices stay out while only its German side is picked, and the other way round.
- When two mods replace the same sound, the one loaded later holds, with a warning naming both; within one mod, the line later in name order.
- A line with a missing file is left out whole, so a mistake never silences a sound.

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

`QM.Sounds` (in every modded game) makes sound lines from Lua, points more game sounds at them, and plays lines and game sounds. Lines given before the game loads its sounds apply once it has; later ones at once.

```lua
-- example_mod's qm.toml has [sound_lines.spotted]: its line is "example_mod:spotted".
QM.Sounds.replace("pinned", "example_mod:spotted")   -- pinned plays the same recordings
QM.Sounds.play("example_mod:spotted", 0.8)          -- now, at 80% volume
QM.Sounds.play("rainSound")                         -- a game sound, by its name
```

| Function | Does |
|---|---|
| `line(id, { files, replaces, except })` | A sound line, as `[sound_lines]` writes one. `files` are `{ path, weight }` with full paths (in a patch, `{{qm_hack:patch_dir}}` is your mod's folder: [Variables](#variables-vars)); `except` lists numbers of a set left to the game (`"contact3"`). Giving the same id again replaces the line. |
| `replace(name, id)` | The game's sound `name` also plays line `id`: `<mod id>:<key>` for a line from `qm.toml` or `sounds.toml`, `<faction id>:<key>` for a faction's. |
| `play(what, volume)` | Plays a line (one file, by weight) or a game sound by name (one number of a set). Returns the playing sound, a copy, so it can overlap itself. |
| `find(name)` | The game's sound as `{ set, count, slot }` (`slot` is its game file, as the launcher's asset list names it), or `nil`. |
| `catalogue()` | Every loaded game sound, sets grouped, in name order: `find`'s result plus `name`. |
| `lines` | The lines given, by id. |

Needs `sound_lines` in `qm_features`.

## Text files

A `.txt` file in `assets/text/` sets the game text variable of the same name, one of those in `includes/localisation.lua`: `assets/text/weaponText_m1.txt` replaces the M1's description on the squad screen.

Game files: `includes/localisation.lua`.

Template: [`replace-text`](#starting-from-a-template).

## Text written into the code: `[strings]`

Much of the game's text is written into its code: the Campaign's sector names ("OMAHA BEACH", "ST-LO"), the "D-DAY +" day count, floating texts over soldiers. `[strings]` in `qm.toml` replaces it as it is drawn:

```toml
[strings]
"OMAHA BEACH" = "EXAMPLE BEACH"         # wherever it appears in a text
"D-DAY +" = "DAY "
"Berlin" = { to = "Example Town", whole = true }   # only a text that is exactly "Berlin"
```

QuarterMaster replaces text in `love.graphics.print` and `printf`, and in a font's width and wrap, so centred and wrapped text still fits. Only the shown text changes, never a name the code compares. Keys are plain text, case-sensitive, longer keys first. `qm lint` warns about a short key that would be replaced inside every text: use `whole` for it.

A faction has the same `[strings]` table, applied while it is active. From Lua:

- `QM.Strings.set(from, to, { whole = true })` and `QM.Strings.remove(from)` add and remove a replacement.
- `QM.Strings.apply(text)` returns a text with the replacements made.
- `QM.Strings.setYears(year, late_year)` moves a fallen soldier's years and the memorial's to another war: `year` stands for 1944 and `late_year` (default `year`) for 1945, keeping the soldier's age. It changes only a text ending in a birth year and 1944 or 1945; `QM.Strings.setYears(nil)` restores the game's years.

Needs `strings` in `qm_features`.

Game files: `includes/urb_engine.lua` (`sectorTell2`), `includes/drawFiles.lua`.

Template: [`replace-text`](#starting-from-a-template).

## Other languages: `languages/`

Players pick a language in the launcher, and the game shows in it. Your mod's own texts follow when the mod brings a translation: `languages/<code>.json`, named after the language (`de`, `pt-BR`, `zh-Hans`), with each English text and its translation:

```json
{
 "EXAMPLE BEACH": "BEISPIELSTRAND",
 "Example Town": "Beispielstadt",
 "{1#} crates found": "{1} Kisten gefunden",
 "{1} joins {2}": "{1} schließt sich {2} an"
}
```

- A text is found where it is drawn, and only whole. Write your mod in English and draw it as usual: no code, no feature name.
- `{1}`, `{2}` stand for what your code puts into the text, `{1#}` for a number. Use the same ones in the translation, in any order.
- What has no translation shows in English. The game's own texts can't be changed here: use [`[strings]`](#text-written-into-the-code-strings) or [text files](#text-files), whose new text is then translated like any other.
- A mod with a translation is still a mod: Steam achievements are off while it is loaded.

`qm lint` names every entry that can't be used. A translator can also put your mod's texts into a language pack; yours count first. How to translate the game and the launcher: [TRANSLATING.md](https://github.com/Gamiseus/QuarterMaster/blob/main/TRANSLATING.md).

From Lua:

- `QM.Language.code`: the language in use, `"en"` when it is English.
- `QM.Language.translate(text)`: what is shown for a text. The drawing functions do this themselves; you need it only to work with the text shown, such as its length.

Needs `language` in `qm_features` when your Lua uses `QM.Language`.

Template: [`replace-text`](#starting-from-a-template).

## Image resolution and size

The game draws an image at its pixel size on the 1280x720 screen. QuarterMaster separates a file's pixels from its shown size, so your file can have any resolution. A new image, or a size you choose, needs a `[sprites]` line.

### A replacement takes the original's size

A replacement, in `assets/` or a faction, is shown at the size of the image it replaces: a 400x400 `top_m1.png` in place of the game's 100x100 one looks sharper in the same space. A file of another shape (more than a pixel off) is stretched to the original's box, and the log says so; give it a size rule, or [line it up](#lining-an-image-up) with `draw_size`.

**Icons.** A perk, ability, battle condition, class or class skill icon (a skill's own or an ordnance's) shows at the size of the game's icon in that place; a new perk, ability or condition uses the first game icon of its kind. Another shape is drawn whole and centred in that box: a square icon in place of a 52 by 46 ability icon shows at 46 by 46. Class skill icons always use the 46 by 46 class icon box, where the game centres every skill button's picture.

**The battle's ground.** The image under the map is loaded when a battle starts, from one of seven files: `bg` (the open field), `mudBg`, `bgSnow`, `bgCologne`, `bgMagdeburg`, `bgBrest` or `bgBrestActual`. A replacement under that name (`assets/sprites/bgBrest.png`, or `bgBrest` in a faction's `[sprites]`) is used at the game file's size: a 2564x1440 `bg.png` shows at 1282x720.

Game files: `main.lua` (`love.load`), `includes/bcChecks.lua` (`menu_goButton`).

### New images and sizes of your own: `[sprites]`

A new image is shown at its pixel size. For another size, or to overrule a replacement's, add a `[sprites]` table to `qm.toml` with one entry per image, by its global name (for a file in `assets/`, the file name without extension):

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
| `new` | `true` for an image the game does not have. |

Use one of `scale`, `like` and `size` per entry, plus any of the keys that [line an image up](#lining-an-image-up). `variants` gives the map objects drawn with the image [other looks](#variants-other-looks-for-map-objects).

**Names are checked.** `qm lint` warns about an entry named after no game image and suggests the nearest names (`jeep` gets jeepBody, jeepTurret and others); `new = true` entries are not checked. The rules apply once the game has loaded, so they see every mod's images. A later mod's rule for the same image wins; a rule for a name with no image is logged. A faction uses its own [`[sprites]`](#other-images-and-sounds-sprites-sounds) table.

**Ordnance images.** An [`[[ordnance]]`](#ordnance-ordnance-and-explosions) entry's images are named `qmf_` plus its full id (`<mod or faction id>:<id>`), with every character other than a letter, digit or `_` turned into `_`: `qmf_example_mod_grenade` for `grenade` in `example_mod`. Add `_plane` for an air strike's or drop's plane and `_wreck` for an aircraft's wreck. Size them with `new = true` entries, such as `qmf_example_mod_grenade = { new = true, scale = 0.5 }`. A skill's icon needs no entry.

**In code**, `image:getWidth()`, `getHeight()` and `getDimensions()` return the shown size, and `love.graphics.draw(image, x, y, r, sx, sy, ox, oy)` scales the image to it (`ox, oy` in shown pixels), so code written for the original size keeps working. A draw with a Quad is not scaled, since a Quad addresses the file's real pixels. From Lua, use [`QM.Sprites`](#qmsprites).

Needs `sprite_sizes` in `qm_features` ([Feature gates](#feature-gates-min_qm-and-qm_features)).

Template: [`replace-images`](#starting-from-a-template).

### Pictures in menus: `menu_<name>`

Some menus reuse class skill and ability icons: Classic's Vehicles button and its Stuart use the officer's third skill icon, its jeep the commando's, its partisan the French resistance ability's (`playerSkillIcon27`); so do Trench mode's card pools and the vehicles' mouse-over cards. A new class skill icon doesn't reach these menus. To show another picture there, or one for an ability whose new icon would not fit, add an image named `menu_<name>`: `assets/menu_officer_skill_3.png`, or in a faction's `[sprites]`, `menu_officer_skill_3 = { file = "icons/tank.png", size = [46, 46], new = true }`. Only those menus show it, and only while a faction is active or a mod uses class skills or ordnance.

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

The box doesn't change (`getWidth()` and `getHeight()` still give the size the game or your rule sets), so the game places, centres, turns and mirrors the image as before and your fix follows. A later mod's rule for the same image wins whole.

The Mod Engine's [Sprites](#sprites-lining-up-images) view shows your image over the game's, lets you drag it into place and writes these lines. Factions use their own `[sprites]` table; Lua uses `QM.Sprites.setTransform`. Needs `sprite_transforms` in `qm_features`.

Template: [`replace-images`](#starting-from-a-template).

## When two mods replace the same file

The mod with the higher `load_priority` loads later and wins. The launcher's mod page lists which files an asset mod replaces and which are new.

In the **Assets** view of the launcher's Patches tab, players see every sound, image and font replaced by two sources (two mods, or a mod and a faction), grouped by folder or numbered set, and pick a mod, the faction or the game's own file for a group or a file. The others' files are not loaded; a file the picked mod lacks stays with whoever had it. The choice is stored in the profile as a fix and can be undone.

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

Most pages up to [Faction mods](#faction-mods-factiontoml) are `qm.toml` tables that need no code. Some change what the game has (buffs, perks, commander abilities, the [loot and weapon pools](#loot-and-weapon-pools), vehicles, battle conditions, the Campaign's maps, the enemy's waves); others add to it ([ordnance](#ordnance), [fire support](#fire-support), [map objects](#map-objects), [map types](#map-types), [civilians](#civilians), [objectives](#objectives), [resources](#resources)).

The tables sit beside the [patches](#changing-game-code-qmtoml) and `[manifest]`, and each needs its feature name (given on its page) in `qm_features`. File paths in a table are relative to the mod folder: `icons/party.png`, never `./icons/party.png`, a drive letter or `..`. Any other form is skipped with the missing-file warning.

A faction's `faction.toml` takes the same tables, applied while the faction is active ([Game data in a faction](#game-data-in-a-faction) lists the differences). Each page ends with the `QM` module for the same data in Lua ([Adding your own Lua files](#adding-your-own-lua-files) says how a mod's Lua loads). [Game modes](#game-modes) lists which tables hold in which mode.

## Where in the Campaign: `where`

A `where` block limits an entry to some game modes, or to part of the Campaign by step or sector. The step (`player.gainz`) is 1 on the beach and rises by one per battle won, two if won at the first try; each step belongs to a sector (table below). [Battle conditions](#battle-conditions-conditions), [Campaign maps](#campaign-maps-campaign), the [enemy's waves](#the-enemys-waves-waves), [civilians](#civilians) and [map objects](#map-objects) take it:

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
| `modes` | The [game modes](#telling-the-modes-apart) it holds in, by the names `QM.Mode.name()` gives: `["classic", "trench"]`. `"event"` stands for every special event. Without it, every mode. |
| `not_modes` | Game modes it never holds in. |
| `steps` | `[from, to]`, both included. |
| `sectors` | By number or name (table below): a list, `[3, "st_lo"]`, or a table of sector to `"always"` or a weight there. Without it, every sector. |
| `not_in` | Sectors it never holds in. |

Every key a block gives must hold. `modes` and `not_modes` count in every mode. `steps`, `sectors` and `not_in` are the Campaign's: outside it, a block that gives one of them doesn't hold for civilians, map objects put down by `[map] place`, and wave entries without `wave`. For battle conditions, art and map variants, and wave entries with `wave`, only the modes count there. Needs `campaign_where` in `qm_features`.

```toml
# Classic and Rush only, never in the Campaign or Trench mode.
[[civilians]]
count = [2, 4]
looks = [{ id = "farmer", folder = "civilians/farmer" }]
where = { modes = ["classic", "rush"] }
```

- Days (`player.dayz`) go up by one per battle, plus one to four for a missed link-up. The war is won at step 333 and lost at day 333. After each battle the step is held to at most eleven ahead of the day. A mod can change both ([the war's length](#the-wars-length-length-and-days)); `steps` are then that war's own, and `sectors` the sectors its steps stand for.
- The sector, and the briefing's name for it, follow the step even when the Campaign's maps are shuffled.
- A battle's conditions are drawn when the battle before it ends, with the step already moved on.
- When more than three conditions are `"always"` in one sector, the check warns and only the first three are drawn: game conditions a mod changed, then new ones in mod load order.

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

Game files: `includes/urb_engine.lua` (`postMissionAdmin`, `sectorTell2`, `zoneNbrTell`), `includes/mnb2.lua` (`sectorTell`, which gives Heart of Germany up to step 329, so for the Magdeburg Corridor and the first Elbe River steps too), `includes/bcChecks.lua` (`setNewBc`).

Lua: `QM.Where.check(where)` says whether a block holds now (`nil`, `true`, `"always"` or the weight there), and `QM.Where.sector()` gives the sector's number and name.

Template: [`ordnance-tables`](#starting-from-a-template).

---

# Game modes

## The modes

The main menu has the Campaign, Classic, Mazocore and Trench mode. Mazocore shares the Campaign's `player.gameType` (0) and is told apart by `player.mazocore`. Trench mode has a button in Classic's menu too, the Airborne challenge starts from the Career page, and the others from Classic's menu: all of them are Classic (`player.gameType` 1), told apart by `player.mnb2SubGame`.

| Mode | `player.gameType` | `player.mnb2SubGame` | What differs | Unlocks at (`player.mnb2Rank`) |
|---|---|---|---|---|
| The Campaign | `0` | not used | | |
| Mazocore | `0` | not used | One squad on one long map (`player.mazocore` is a table). | always |
| Classic | `1` | `0` | The standard start: four soldiers. | always |
| Rush | `1` | `9` | Four soldiers; the wave timer runs three times as fast (`player.mnb2Hardcore` is `1`). | 2 |
| Trench mode | `1` | `8` | No waves: five trenches, ability cards, a German commander with his own TP, its own end screen. | always |
| Hasty | `1` | `2` | A random squad. | 4 |
| Close protection | `1` | `3` | 20 TP and no soldiers. | 5 |
| Special operation | `1` | `4` | Six commandos and TP at -10. | 6 |
| Proper planning | `1` | `5` | Four soldiers and the TP left from the last game. | 7 |
| Last stand | `1` | `6` | 50 TP plus 10 per rank above Division Commander; kills and waves give no more. | 8 |
| Airborne challenge | `1` | `7` | Paratroopers only, para drops as reinforcements, no vehicles or upgrades to buy. | credits |
| Special event | `1` | `99` | Four soldiers on the event's own map. | the date |

The Airborne challenge costs a credit per try until the player earns his wings; each Classic promotion gives one. The special event follows the date: Halloween (5 October to 5 November), Christmas (12 December to 12 January), Remembrance Day (11 to 13 November), and Brest, Heart of Germany, Aachen and Cologne each for one quarter of the remaining days, in that order.

Game files: `main.lua` (`specialEventForDate`), `includes/urb_engine.lua` (`mnb2SubDeploy1Button`, `paraChallengeButton`), `includes/mnb2.lua` (`preMNB2Admin`), `includes/localisation.lua`.

## Telling the modes apart

`QM.Mode.name()` gives the mode the game is set to, so in a battle the battle's, by the names on Classic's buttons:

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
| `"event:<name>"` | A special event, by `specialEvent` in lower case: `"event:xmas"`, `"event:hog"` |

It is `nil` before any game is set up. As a Classic game ends, the game goes back to the Campaign's profile, so after the battle it says `"campaign"`; [`QM.Debrief`](#lines-after-a-battle-qmdebrief) hands its handlers the mode the battle began in. The same names go in a [`where`](#where-in-the-campaign-where) block's `modes`.

```lua
if QM.Mode.name() == "trench" then
  -- Trench mode only
end
```

Without QuarterMaster's helper, read the mode from `player`:

- `player.gameType` is `0` in the Campaign and Mazocore (where `player.mazocore` is a table) and `1` in every other mode; read `player.mnb2SubGame` only while it is `1`.
- `specialEvent` is a global: `"Halloween"`, `"Xmas"`, `"Remembrance"`, `"Brest"`, `"HoG"` (Heart of Germany), `"Aachen"` or `"Cologne"`. The game sets it from the date at startup, whatever is played, so check `mnb2SubGame == 99` first.
- In the Campaign, [`where`](#where-in-the-campaign-where) and [`QM.Where`](#where-in-the-campaign-where) give the sector and battle.

[Game reference](#game-reference) lists the other mode fields: waves, kills, misses and Classic's rank.

Game files: `main.lua` (`specialEventForDate`), `includes/mnb2.lua` (`preMNB2Admin`).

## What reaches which mode

Each table and module works through the game's own functions, so it reaches the modes where the game calls them. Here "Classic" means every Classic mode except Trench mode and the special events.

Mazocore, the game's one squad on one long map, is a mode of its own (`"mazocore"`), apart from the Campaign though it shares the Campaign's game type. What the table gives the Campaign alone (battle conditions drawn before each battle, Campaign maps, the war's length, a `where` block's steps and sectors) doesn't apply there.

| Page | Campaign | Classic | Trench mode | Special events |
|---|---|---|---|---|
| [Replacing art and sound](#replacing-art-and-sound-assets), `[sounds]`, `[strings]` | yes | yes | yes | yes |
| [Buffs](#buffs-and-perks) | yes | yes | yes | yes |
| [Perks](#perks-perks) | yes | no: promotions there give no perks | no | no |
| [Classes and skills](#classes-and-skills) | yes | no: Classic has no class skills | no | no |
| [Commander abilities](#commander-abilities) | yes, on the career panel | no: its bottom bar has its own calls | no | no |
| [Resources](#resources) | yes | yes, except bars in the row of faces, which Classic doesn't draw | the same | the same |
| [Weapon behaviour](#weapon-behaviour) | yes | yes | yes | yes |
| [Loot and weapon pools](#loot-and-weapon-pools) | yes | yes | the item lists and `getRandomSMG` only; not its soldiers' rifles, LMGs and carbines | yes |
| [Ordnance](#ordnance), [fire support](#fire-support), [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | yes | yes | yes | yes |
| [Vehicles](#vehicle-numbers): numbers, turrets, overlays, wrecks, riders | yes | yes | yes; Axis riders from `dismounts` head for the nearest trench | yes |
| [Crews who leave their vehicles](#crews-who-leave-their-vehicles-qmcrews) | yes | yes | yes | yes, wherever a crew leaves a vehicle or gun |
| [`[[waves]]`](#the-enemys-waves-waves) | entries with `where`, or with neither `where` nor `wave` | entries with `wave`, with neither, or with a `where` of `modes` alone | no: Trench mode sends no waves | the same as Classic |
| [Battle conditions](#battle-conditions) | yes, drawn before each battle | no | no | no |
| [Objectives](#objectives) | yes | from Lua only (`QM.Objectives.begin`), as a task with its events; Campaign experience reward | the same | the same |
| [Campaign maps](#campaign-maps-campaign), [the war's length](#the-wars-length-length-and-days) | yes | no | no | no |
| [Map types](#map-types) | through a `[campaign]` entry naming one | yes, by `[map] types` | yes, under the five trenches | no: each event has its own map |
| [Map objects](#map-objects) (`[map] place`, variants), [structures](#structures) | yes | yes | yes | yes |
| [Civilians](#civilians) | yes, and entries with `where` | entries without `where`, or with a `where` of `modes` alone | the same | the same |
| [Faction mods](#faction-mods-factiontoml) | yes | yes: squad, reinforcements, waves | yes | yes |
| [`QM.Events`](#game-events-qmevents) | yes | yes; `wave_start` for each wave | yes; `battle_won` says `"held"`, `battle_lost` says `"overrun"` | yes |
| [`QM.Debrief`](#lines-after-a-battle-qmdebrief) | yes: after a win, a lost squad or a retreat | yes, on Classic's end screen | yes, on Trench mode's screen after a battle | yes, on Classic's end screen |
| [`QM.Save`](#mod-data-in-the-save-qmsave) | yes, in `saveMNB3.lua` | yes, in Classic's `saveMNB2.lua`, separate from the Campaign's | yes, Classic's save | yes, Classic's save |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | yes | yes | yes | yes |

Game files: `includes/mnb2.lua` (`preMNB2Admin`, `postMNB2Mission`), `includes/trench.lua`, `includes/urb_engine.lua` (`postMissionAdmin`).

## Changing one mode only

A [`[[waves]]`](#the-enemys-waves-waves) entry with only `wave` is Classic's, and one with only `where` the Campaign's. A `where` block's `modes` limits [civilians](#civilians), waves, map objects and the other tables that take `where` to some modes ([`where`](#where-in-the-campaign-where)).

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

`battle_start` comes after the mode is set. `QM.Weapons.clear` restores the game's behaviour, not another mod's, so use it only for a weapon your mod alone changes; other modules undo the same way (`QM.Pools.clear`, `QM.Buffs.class` with `nil`). Setting weapons from Lua needs `weapon_kinds` and `weapon_traits` in `qm_features`, as for any [weapon behaviour](#weapon-behaviour-qmweapons).

To change a game function in one mode, [wrap it](#wrapping-a-game-function) and call the original unchanged in every other mode. Classic gives tactical points through `giveTp`:

```lua
-- In Special operation, each tactical point the game gives counts twice.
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

- Perks, class skills, commander abilities, battle conditions and Campaign maps belong to the Campaign; nothing in QuarterMaster brings them to Classic.
- Map types don't reach the special events.

Template: [`game-modes`](#starting-from-a-template).

---

<!-- group: Soldiers and the commander -->

# Buffs and perks

Buffs are timed combat modifiers on a soldier. `[buffs]` and `[perks]` in `qm.toml`, or `QM.Buffs` and `QM.Perks` in Lua, add your own and change the game's.

**What they reach:**
- Any soldier's combat numbers on either side, the game's and [QuarterMaster's own](#quartermasters-buff-numbers), for a time from a [perk](#perks-perks), [class skill](#skills-skills), [commander ability](#commander-abilities-abilities), [battle condition](#battle-conditions-conditions), [weapon's behaviour](#weapon-behaviour-weapon_kinds) or Lua.
- Every soldier of a class, unit, rank or side, or near a holder or vehicle ([`held_by` and `aura`](#auras-unit-and-rank-buffs)).
- The [perk draw](#perks-perks).

**What they don't reach:** a vehicle's own numbers (use [`[vehicles]`](#vehicle-numbers-vehicles)), a weapon's own numbers (use a faction's [`[[weapons]]`](#weapons-weapons) or [weapon behaviour](#weapon-behaviour)) and civilians ([`[[civilians]]`](#civilians-civilians)).

**Modes.** Buffs work in every [game mode](#game-modes); `move_bonus` and `burst_bonus` need `buffs` in `qm_features` for that (otherwise the game's rule: `move_bonus` in Trench mode only, both only above 0). Perks come only with Campaign promotions; Classic promotions give none.

## Buffs: `[buffs]`

Game buffs (the charge skill's pin resistance, the AP rounds' penetration) run for a time; once a second the game adds up each soldier's buff numbers. `[buffs]` defines your own:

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
| `like` | A game buff to copy time and numbers from: `charge`, `AP rounds`, `hold fast`, `bipod`, `overwatch`, `incendiary`, `care`, `hawk eye`, `head shot`, `flamer`, `observe`, `highGround`, `stealth`, `camo`, `rally`, `tactical`, `lone wolf`, `valor`, `courage`, `bacon`, `iron cross`. |
| `name` | Shown over the soldier when it runs out ("<name> elapsed"); the key unless set. |
| `time` | Seconds, or `"lasting"` (until the battle ends). 30 unless set, or `like`'s. |
| `stack` | `false`: given again while on, it restarts rather than adding a second copy. |
| the numbers | Any from the table below. Most can go below 0 as a penalty. |

| Number | Effect on the soldier who has the buff |
|---|---|
| `pin_resist` | Chance in 100 to shrug off pinning; 100: never pinned. |
| `damage_resist` | Percent less damage from bullets, explosions and fire. |
| `penetration` | Points off the chance that ground cover stops his shots (cover 50, penetration 10: 40); above 0, armour-piercing tracers. |
| `soft_skin_bonus` | Adds a tenth of itself to the 25% chance that his hit on a soft-skinned vehicle hits the crew. |
| `burst_bonus` | Percent more rounds in an automatic weapon's burst; below 0, fewer (never none) with `buffs` in `qm_features` (otherwise above 0 only). |
| `detect_bonus` | Percent more detection range. |
| `damage_bonus` | Percent more damage from his shots. |
| `skill_bonus` | Percent more chance to hit. |
| `reaction_bonus` | Percent quicker reactions. |
| `bulk_bonus` | Percent less time handling his weapon before he fires. |
| `move_bonus` | Percent faster movement; below 0, slower (-100 or less: he stands still). With `buffs` in `qm_features`, in every mode; otherwise Trench mode only and above 0 only. |
| `heal_bonus` | Percent more healing he gives as a medic. |
| `extinguish_bonus` | No effect: the game never reads it (its bacon buff sets 50). |
| `incineration` | Chance in 100 that his hit sets the target alight or his miss starts a small fire; above 0, incendiary tracers. |
| `stealth` | Chance in 100 that an enemy fails to spot him; scouts, soldiers who are observing, anyone with the infrared StG 44, the Sd.Kfz. 222 and, in Classic, German snipers still see him. Only the game's `stealth` and `camo` buffs (which set 100) end when he fires or is spotted, and draw him faded. |
| `hawk_eye`, `head_shot`, `flamer`, `observing` | 1: the sniper's hawk eye or head shot, the flamethrower's mode, the scout's Observe. |

Where a table takes a buff, give one of the mod's `[buffs]` (in Lua, `<mod id>:<name>`), a game buff (`"charge"`), one defined in Lua, or a table of numbers. A weapon's [`buff`](#weapon-behaviour-weapon_kinds) is held while it is in his hands; classes and skills give buffs too ([Buffs from classes and skills](#buffs-from-classes-and-skills)).

A held buff (a weapon's, class's or aura's) can be a game buff. Held copies of those the game adds and removes by name (`highGround` outside its circle, `bipod` when he moves, `overwatch`, `observe`, `flamer`, `head shot`, `stealth`, `camo`) are capitalised (`High ground`, `Bipod`), so the game leaves them on. Needs `buffs` in `qm_features`.

Game files: `includes/urb_engine.lua` (`buffer`, `buffUpdate`, `removeBuffByTag`, `hasBuffByTag`), `includes/ai.lua`.

Lua: [`QM.Buffs`](#buffs-qmbuffs). Template: [`faction-classes`](#starting-from-a-template).

### QuarterMaster's buff numbers

QuarterMaster adds nine numbers the game's code doesn't have:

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

| Number | Effect on the soldier who has the buff |
|---|---|
| `plates` | Bullets stopped before their damage, a whole number from 0 to 20, used after cover and the game's own saves ("plate stopped it, 1 left" shows over him); not explosions, fire, close combat or vehicle guns. Plates fill when the buff starts, at each battle's start and when he picks up an item. |
| `morale_resist` | 0 to 1: the share of each morale loss (a German's momentum loss) he doesn't take. |
| `bleed_resist` | 0 to 1: cuts his chance to bleed while down by this share; 1 never bleeds. |
| `wall_pass_bonus` | -100 to 100: added to the ordnance's [`wall_pass`](#walls-and-scatter) (0 without it), the chance in 100 that his grenades pass through a building's wall. Only grenades thrown through QuarterMaster: a mod's own and those standing in for the game's. |
| `block_front` | 0 to 1: the share of bullets from his front 120 degrees he stops, like a shield; "blocked" shows over him. Checked before plates, so a blocked bullet uses none. |
| `morale_damage` | -1 to 2: the morale his shots take, scaled up by this share (0.5: half as much again) or down (-1: none), for bullets that hit, land close or are fired. |
| `ammo_bonus` | -100 to 100: added to his `penetration` in the ground cover roll (woods, ruins, a field's cover), as the game's armour-piercing ammo adds 10, without changing his tracers. |
| `max_ammo_bonus` | -1 to 3: his gun's magazine, scaled by this share (0.5: half as many again), at least 1 round. It follows the gun he holds, checked once a second; the game's size returns when the buff ends. |
| `morale_per_second` | -100 to 100: morale he gets each second, up to his most, or loses below 0. What he loses goes as the game takes morale, so `morale_resist` and a Ranger at the front hold against it. On a German it is his momentum. With an [aura](#auras-unit-and-rank-buffs), a soldier who steadies or unsettles those near him. |

Several buffs add up, and a faction's buffs take these numbers too. Needs `buff_numbers` in `qm_features`, which also adds QuarterMaster's plate hook to the game's code; `morale_per_second` needs `steady_morale`.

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
| `classes` | his class is one of these: `rifle`, `light`, `gunner`, `medic`, `comms`, `officer`, `engy`, `scout`, `sniper`, `commando`, `sapper`, `intel`. |
| `units` | his unit is one of these, as [`[units.<unit>]`](#unit-art-unitsunit) names them: `base`, `sarge`, `para`, `french`, `grunt`, `officer`, `volks`, `ss`, `fj`, `feld`, `luft`, `jager`, `vg`, `crew`, `frie`. |
| `ranks` | his rank is one of 0 to 3 (Private to Sergeant; Second Lieutenant to Major for an officer), or `"recruit"` for no rank yet (a Recruit or Cadet). Every soldier starts at 0 and the Germans stay there, so `ranks = [0]` matches them; `"recruit"` needs an unset rank. |
| `side` | he is on this side, `"allied"` or `"axis"`; alone, it gives the buff to every soldier of that side. |
| `vehicles` | Vehicles with these tags hold it until destroyed; they wear no buffs, so this needs an `aura`. |

A soldier must match every list given: `{ classes = ["medic"], ranks = [2, 3] }` is a medic of rank 2 or 3.

| `aura` key | Meaning |
|---|---|
| `radius` | Reach from the holder, in the game's distance units (the officer's Tactical Movement reaches 200 or more). |
| `targets` | `"allies"`, the holder's side (the default); `"squad"`, the player's soldiers; `"enemies"`; `"all"`. |
| `self` | `false`: the holder doesn't get it, unless another holder stands near him. |

Every holder gives the aura, however he holds the buff, vehicles included. Only living soldiers give and get it; one who leaves the radius loses it within a second, and two holders in range still give it once.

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
| `objects` | Map objects of these names while they stand: a [map object's](#objects-on-the-map-map-and-place) name (`"car"`, `"sandBags"`, `"hayStack"`) or the name of the game image it is drawn with. |
| `trees` | `true` for every tree, or a list of the game's tree types (1 to 10). |

An object has no side of its own: it holds a buff for the buff's side (in a faction, the faction's), and an object [placed](#objects-on-the-map-map-and-place) with a `side` holds only that side's buffs. `"allies"` then means that side's soldiers.

| `aura` key | Meaning |
|---|---|
| `scale` | Each further holder in reach adds this share of the buff's numbers: with `scale = 0.5`, a soldier among three trees gets the numbers twice over. Unset, several holders give the buff once. |
| `max` | The most holders counted with `scale`, 5 unless set. |
| `targets = "objects"` | The buff's object numbers go on every object within `radius` of a holder, soldier or vehicle; no soldier gets it from the aura. |

The object numbers, added up over every buff an object holds or that reaches it:

| Number | Effect on the object |
|---|---|
| `cover` | -100 to 100: added to the cover the game lays with the object (sandbags, a wall, a building's floors), kept from 0 to 100. A tree or a decoration has no cover to add to. |
| `sight` | 0 to 1000: the object blocks sight within this radius, as a smoke cloud does. |
| `blast_resist` | 0 to 100: the chance in 100 that an explosion that would take the object (a tree, a standing object, a decoration or a building) leaves it standing. |
| `burns` | 0 to 100: each second, the chance in 100 that a fire near the object catches it and starts a fire of the game's on it, as big as the object (its width / 25, 3 to 20). When that fire is out, the object has burnt down: destroyed as a blast leaves it, and it never catches again. At most 20 objects burn at once. |

`damage_per_second` (0 to 1000) is for soldiers: the health taken each second from whoever has the buff, through an aura or any other way. He dies at 10 health or less, as with the game's other damage.

The holders are found again when the map's objects change (an object put down, destroyed or removed), not every second; object numbers come off when the buff stops reaching the object. Needs `object_buffs` in `qm_features`.

Template: [`object-auras`](#starting-from-a-template).

Game files: `includes/urb_engine.lua` (`los`, `removeSmokeLos`, `buffUpdate`), `includes/particlesSystem.lua` (`destruction`, `createFire`), `includes/mapBuild.lua` (`createTree`).

### Drain: a buff that costs a resource

`drain = { battery = 1 }` takes that much a second from the soldier's [resources](#resources-resources) while he has the buff (a scope's battery, a sprint's stamina). When he can't pay, the buff comes off; a buff he holds (through `held_by`, class, weapon, perk or aura) stays off until he has 5 seconds' worth again. A soldier without that resource holds it for free. Needs `resources` in `qm_features`.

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
| `QM.Buffs.give(soldier, name, { time = n })` | Gives a buff (game names too), with another time if set; false for a name with no buff. |
| `QM.Buffs.remove(soldier, name)`, `QM.Buffs.has(soldier, name)` | Takes it off; whether he has it. |
| `QM.Buffs.near(soldier, name, radius, who)` | Gives it once to every soldier within `radius`: `"allies"` (his side, him too), `"squad"`, `"enemies"` or `"all"`. Returns how many. For a lasting one, use an [`aura`](#auras-unit-and-rank-buffs). |
| `QM.Buffs.in_front(soldier, other)` | Whether `other` is in the soldier's front 120 degrees, for a one-way buff. |
| `QM.Buffs.class(class, name, side)` | A buff every soldier of a class holds (only on `side`, if given); `nil` takes it away. |
| `QM.Buffs.get(name)` | A buff's definition. `QM.Buffs.GAME` holds the game's buffs, `QM.Buffs.STATS` the game's numbers, `QM.Buffs.NUMBERS` [QuarterMaster's](#quartermasters-buff-numbers) and `QM.Buffs.OBJECT_NUMBERS` [the object numbers](#buffs-held-by-map-objects). |
| `QM.Buffs.total(soldier, number)` | One number summed over his buffs, such as `"damage_resist"` or `"plates"`. |
| `QM.Buffs.plates(soldier)`, `QM.Buffs.refill(soldier)` | His plates left and the most he can carry; fills them. Needs `buff_numbers`. |

[`QM.Skills`](#class-skills-qmskills) and `QM.Weapons` take buffs too. Needs `buffs` in `qm_features`.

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
| `name`, `text` | Shown on the icon as "name: text". Required for a new perk; on a game perk, set one and the other stays the game's. |
| `icon` | An image file (shown at 46 by 46) or a game image's name. A new perk without one shows a blank icon. |
| `buff` | A [buff](#buffs-buffs) held with the perk: a name or a table of numbers. A game perk keeps its own effect too. |
| `weight` | Draw weight next to a game perk's 1; 0 keeps it out. |
| `classes` | Only these classes draw it. |
| `remove` | On a game perk, `true`: never drawn. A soldier who has it keeps it. |

| Name | Number | The game's perk |
|---|---|---|
| `slugger` | 1 | Throws grenades 15% farther and faster. |
| `collector` | 2 | Enemies he kills may drop a collector item. |
| `recon` | 3 | Reveals more when reading intel. |
| `inglorious_basterd` | 4 | Double experience for killing officers. |
| `avenger` | 5 | Four paratroopers drop when he dies. |
| `mentor` | 6 | A kill may call a sergeant. |
| `supply_enthusiast` | 7 | A chance of another lootable when using one. |
| `golden_boy` | 8 | Immune to standardisation. |
| `mud_for_blood` | 9 | May stop his own bleeding. |
| `liaison_officer` | 10 | His kills keep nearby vehicles longer. |
| `combat_pioneer` | 11 | Picks up and lays HE mines. |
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

A new perk is `<mod id>:<key>` in Lua and keeps its number in saves. If the mod is removed, soldiers who had the perk lose it, and draw again if it was their next. Only Allied soldiers get perks. Needs `perks` in `qm_features`; an icon from a file also needs `icon_files`.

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
| `QM.Perks.has(soldier, perk)`, `give`, `take` | Whether he has a perk (a game perk's name or number, or a new perk's id); give it; take it away. |
| `QM.Perks.number(perk)` | Its number, for the game's own `hasPerk(soldier, n)`. `QM.Perks.GAME` lists the game's perks by number. |

A gained perk fires the `perk_gained` [event](#game-events-qmevents) with the soldier, the perk's id and its number. Needs `perks` in `qm_features`.

Game files: `includes/urb_engine.lua` (`hasPerk`, `assignNextPerk`).

---

# Classes and skills

The Allied classes and their skills: `[classes]` and `[[skills]]` in a faction, and `QM.Skills` from Lua for any mod.

**What they reach:** the three skills of each of the twelve Allied classes, from any mod ([`QM.Skills`](#class-skills-qmskills)): changed, given your own code, a [buff](#buffs-and-perks), [ordnance](#ordnance) or another class's skill, a cooldown or a [resource](#resources) cost, removed, moved to another skill level, or added past the third. A faction that replaces the Allies also sets each class's name, weapons, bonus and badge ([`[classes.<slot>]`](#classes-classesslot-allied-side)).

**What they don't reach:** new classes, and the Germans' classes, which have no skills. Give those [buffs by class](#auras-unit-and-rank-buffs) instead (`held_by = { classes = ["sniper"], side = "axis" }`).

**Modes.** The Campaign and Mazocore: Classic has no class skills ([Game modes](#game-modes)).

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
- `bonus` replaces the game's bonus for the class: `speed`, `skill`, `max_health` (which also heals that much) and `hth_damage` add; `detect_range` and `mine_detect_range` multiply, so the game's gunner +200 detection range can only be approximated.
- `skills = ["Smoke, ...", "Frag, ...", "Charge, ..."]` renames the class's three skills (name, then text). For anything else about skills, use [`[[skills]]`](#skills-skills).
- Setting only `name` or only `description` keeps the game's other.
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
| `class`, `slot` | Required: the class ([class slots](#classes-classesslot-allied-side)) and skill, 1 to 3 the class's own, 4 and up new ones. |
| `game` | A game skill: `2` (the class's skill 2) or `"light:3"` (any class's). The radio operator's calls work only for radio operators. |
| `ordnance` | An `[[ordnance]]` id of this faction, used where the player clicks next, as its `skill` key does. |
| `buff`, `buff_radius`, `buff_targets` | A [buff](#buffs-buffs) for the soldier, or with `buff_radius` for every soldier within that distance (`buff_targets`: `"allies"` by default, `"squad"` (the player's soldiers), `"enemies"` or `"all"`). |
| `remove` | `true`: no skill in this slot. |
| none of these | On slots 1 to 3, the game's skill stays, with the other keys' changes. A new slot needs `game`, `ordnance` or `buff`; those three and `remove` are one or the other. |
| `name`, `description` | The mouse-over text and the promotion text for its level; they win over the class's `skills` names. |
| `icon` | An image file, shown at 46 by 46 like the game's skill icons. Without one, a new skill shows its ordnance's icon, the game's icon for a fire-support or launcher ordnance, or the blank skill button. |
| `backdrop` | `true`: the icon is drawn inside the circle of the game's blank skill button, like the game's icons; leave it out for an icon with its own button. |
| `sprite_icon` | `true`, with `ordnance`: the icon is the ordnance's sprite on the blank skill button, on a game slot too. |
| `cooldown` | Seconds until ready again; the game's own unless set. |
| `unlock` | The skill level it comes with: its slot number unless set, or 3 for a new skill. Past 3, promotions offer more skill levels. |
| `cost` | `{ stamina = 40 }`, paid from his [resources](#resources-resources) on use; if he is short, the click is refused with "<label> too low". A skill that waits for a throw or a click pays when its cooldown starts. Game skills take it too. Needs `resources`. |

One entry per class and slot, none on a slot the faction's ordnance takes. Class skills are the player's, so the Axis side never uses them. Needs `skills` in `qm_features`, and `skill_backdrops` for `backdrop` and `sprite_icon` (here and on an `[[ordnance]]` entry's `skill`).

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
| `slot` | Required for `set`; `add` takes the next free one. New skills go above the third, seven to a column counting the game's three, then in columns to the right. |
| `use` | `function(soldier, index)`: what the skill does when clicked. Given both `use` and `buff`, `use` wins. |
| `ordnance` | An entry or its id from [`QM.Ordnance`](#ordnance-qmordnance). |
| `icon` | A game image's name (an image in `assets/sprites/`). |
| `name`, `description` | Shown as "name: description". |
| `cooldown` | The game's own, the ordnance's, or 60 for `use` and `buff`, unless set. The button shows the time left. |
| `unlock` | Any level from 1. The class's highest skill level rises to the highest `unlock` its skills have. |

`QM.Skills.remove(class, slot)` is `set` with `remove = true`, `QM.Skills.get(class, slot)` returns what is set, and `QM.Skills.maxLevel(class)` gives the class's highest skill level. For a mod that draws its own buttons, the blank skill button (46 by 47) is the image `qm_skill_blank` once the game has loaded, and `QM.Skills.onButton(image)` returns that image drawn on it. A skill level whose skills have all moved or gone is still a promotion step, with no text. When several mods set one slot, the last loaded wins, with a line in the log.

Needs `skills` in `qm_features` (or `ordnance` when a skill uses ordnance), which also adds the hooks skills work through. `backdrop`, `sprite_icon` and the blank skill button need QuarterMaster 2.2.2 (`min_qm`).

Game files: `includes/urb_engine.lua` (`skillClick`, `displayAbilityMenuz`, `displaySkillMenu`, `skillTimerUpdate`), `main.lua` (`rifle_skill_1` and the rest).

Template: [`class-skills`](#starting-from-a-template).

---

# Commander abilities

The ability cards the player picks after a promotion: `[abilities]` in `qm.toml`, and `QM.Abilities` from Lua.

**What they reach:**
- The game's abilities: offer weight, cooldown, effect, icon and text, or removal ([`[abilities]`](#commander-abilities-abilities)).
- New abilities that reveal the enemy, heal, send reinforcements, call in [ordnance](#ordnance), give a [buff](#buffs-and-perks), or run your own code (`use`).
- A cost in [command points](#resources) or another commander resource.

**What they don't reach:**
- Classic's bottom bar (radio calls, reinforcements, gear): those are the game's own menus. [Ordnance](#ordnance) with `replaces` changes what a call fires; the [code recipes](#a-button-in-the-battle) add a button.
- The number of cards dealt: always three.
- Trench mode's cards, which belong to that mode.

**Modes.** The Campaign, where cards are picked from the career screen ([Game modes](#game-modes)). Mazocore has no cards: the squad finds most of the game's abilities on the ground, each good for one use at tier 1.

## Commander abilities: `[abilities]`

Each promotion lets the player pick one of three cards drawn from the game's 35 abilities, each with a tier from bronze (1) to 5 (each step up is a 1 in 6 roll). `[abilities]` adds to the draw and changes or removes the game's, by name:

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
| `icon` | An image file, or an image name in the game. A file is drawn at the game's icon size (46 by 46) whatever its resolution. Without one, a new ability shows a blank icon. |
| `weight` | Offer weight; each game ability has 1. 0: never. |
| `remove` | Game ability, `true`: never offered. One already picked stays. |
| `cooldown` | Seconds between uses (1800). |
| `ordnance` | Called in on the clicked spot: an [`[[ordnance]]`](#ordnance-ordnance-and-explosions) of kind `artillery`, `airstrike` or `drop`, a [drone](#drones-loiter) (`loiter`), an [aircraft that lands](#aircraft-that-land-lands) (`lands`), or a [guided](#guided-rounds-guided) round fired in from the player's screen edge. Your own by id, another mod's by full id. |
| `vehicle`, `minutes` | A vehicle sent in from the start line, and its minutes on the field (3). |
| `buff`, `time` | A [buff](#buffs-buffs) for every Allied soldier on the map who is not down, and its seconds (the buff's own unless set). |
| `sound`, `announce` | A game sound played on use (`buffSound` by default), and a line announced. |
| `place` | A [`place` list](#objects-on-the-map-map-and-place) put down at the clicked spot unless an entry's `at` says otherwise, such as a sandbag wall. |
| `per_rarity` | Added per tier above bronze: `shots` (the ordnance's), `minutes`, `cooldown`, `time`, and [more below](#reveal-heal-reinforcements-and-uses). Below 0 shrinks it. |

An ability's effects are its `ordnance`, `vehicle`, `buff`, `place` and the [kinds below](#reveal-heal-reinforcements-and-uses); all of them happen on use. On a game ability, any effect replaces the game's.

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

A new ability is `<mod id>:<key>` in Lua and keeps its number in saves; without the mod, its slot is emptied. Abilities are the Allied player's. Needs `abilities` in `qm_features`, plus `ordnance` for `ordnance`, `icon_files` for an icon file, `ability_kinds` for `reveal`, `heal`, `reinforce` and `uses`, and `placed_objects` for `place`.

Game files: `includes/urb_engine.lua` (`shuffleAbilities`, `abilityClick`, `performPlayerSkill1`), `includes/localisation.lua` (`skillText_1`, `playerSkillText_1`), `main.lua` (`playerSkillIcon1`).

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
| `reveal` | Seconds every enemy soldier and vehicle is marked and stealth or camo lifted, as the spotter plane does (30 to 50 by tier). |
| `heal` | `{ amount, radius, at }`: Allied soldiers within `radius` (150) of a spot healed to full, or by `amount` points (`"full"`). `at` is `click` (default), `all` (the whole side), or a place: `start`, `front`, `squad`, `line`. |
| `reinforce` | `{ soldiers = [{ unit, class, count }], at }`: AI-led soldiers of the player's side. `unit`: `base` (default), `sarge`, `para`, `french`, `grunt`. `class` sets class and weapon (none: a random rifleman's gun). `count` 1 to 20 (1), 40 in all at most. `at`: `start` (default; they walk to the front), `front`, `squad`, `line`, `click`. |
| `uses` | Uses per battle, 1 to 99. Game abilities take it too. |
| `volley` | `true`, or `{ weapons = [...], stagger = s }`: the player's volley weapons fire at once ([Weapons of another era](#weapons-of-another-era)). Needs `era_weapons`. |
| `cost` | `{ command = 3 }`: paid on use from the commander's [resources](#resources-resources) (`scope = "commander"`). Short, it is refused with "<ability>: <label> too low" and the timer does not start. A game ability takes it too and pays when its timer starts. Needs `resources`. |

A heal that lifts a downed soldier above 10 health gets him up; one left at 10 or below stops bleeding. It also clears a frangible round's bleeding. A heal that finds no one hurt is not used. Reinforcements are not the player's squad; a [faction](#faction-mods-factiontoml)'s units and classes dress and arm them. Uses reset each battle; the player is told how many are left after each, and refused after the last. A game ability's use counts when its timer starts, so one that waits for a click counts at the click.

`per_rarity` also takes `reveal` (seconds), `heal` (a numeric `amount`) and, since 3.1.0, `soldiers` (more of the first entry in `reinforce`: `per_rarity = { soldiers = 1 }` sends one more each tier).

Game files: `includes/urb_engine.lua` (`spotAllEnemies`, `performPlayerSkill8`, `unstealth`).

## Commander abilities: `QM.Abilities`

The same [abilities](#commander-abilities-abilities) from Lua, plus `use` for your own code:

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
| `QM.Abilities.define(id, keys)` | A new ability with the keys of `[abilities]` (`icon` an image name, `ordnance` a full id), and optionally `use = function(slot, rarity)`, returning `false` when not used. With `use`, only `use` runs. Returns its number. |
| `QM.Abilities.change(ability, keys)` | A game ability, by name or number (1 to 35): renamed, given a new effect, weighted, or `remove = true`. |
| `QM.Abilities.uses_left(ability)` | [Uses](#reveal-heal-reinforcements-and-uses) left this battle, or `nil` with no limit. |
| `QM.Abilities.reveal(seconds)`, `QM.Abilities.heal(heal, x, y, amount)`, `QM.Abilities.reinforce(reinforce, x, y)` | The `reveal`, `heal` and `reinforce` effects, for your own `use`. Each returns how many it reached (`reveal` counts vehicles). `x`, `y` are a map spot; `amount` is `"full"` or points. |
| `QM.Abilities.number(ability)`, `QM.Abilities.GAME` | Its number (`player.skill[slot].id`); the game's abilities by number. |

Needs `abilities` in `qm_features`, plus `ordnance` for an ability that calls in ordnance.

Game files: `includes/urb_engine.lua` (`player.skill`, `performPlayerSkill1`), `includes/mnb2.lua` (`anounceStuff`).

---

# Resources

Amounts kept per soldier or for the commander, such as a battery or command points, that skills, weapons and abilities cost and buffs drain: `[resources]` in `qm.toml`, and `QM.Resources` from Lua.

**What they reach:**
- Soldiers of a given side, class or unit, on either side (`scope = "soldier"`), or the commander (`scope = "commander"`), whose amount [commander abilities](#commander-abilities) cost.
- A `cost` on a [class skill](#classes-and-skills) or [weapon](#weapon-behaviour), and a `drain` on a [buff](#buffs-and-perks) while held.
- Bars for the player's soldiers and the commander. Enemy amounts are kept and spent but not drawn.

**What they don't reach:**
- The game's own counts: Classic's tactical points (`player.tp`), health, ammunition. Code reads and sets those directly ([Game reference](#game-reference)).
- Vehicles.
- A cost in a resource the payer doesn't keep, such as a skill's cost in a commander resource: it is free.

**Modes.** Every [game mode](#game-modes). Of the tables, only an ability's `cost` spends a commander resource, so only in the Campaign; `QM.Resources` spends and gives it in any mode.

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
| `side` | Soldier resources: `"allied"` or `"axis"` only. In a faction, the faction's side unless set. |
| `classes` | Soldier resources: these classes only (`rifle` for Heavy Infantry, `light` for Light Infantry, `gunner`, `medic`, `scout`, `sniper` ...; no class yet is `""`). |
| `units` | Soldier resources: these units only (`base` for a side's own, `para`, `ss` ...). |

A soldier keeps a resource when he matches every one of `side`, `classes` and `units` that is set.

**Bars.** Each `"bar"` resource draws a line under each of the player's soldiers, and one above his health in the row of faces while it is shown (Tab toggles it; Classic never draws it). The commander's are at the bottom right above the abilities, with labels.

**Each battle** starts at `start`. Amounts are saved, so a loaded battle goes on with what each soldier had. A save opened without the mod loses nothing of the game's.

**In Lua**, a `qm.toml` resource is `<mod id>:<key>`, or its key alone when no other resource has that key; costs and drains accept either. [`QM.Resources`](#resources-qmresources) reads and changes the amounts.

Needs `resources` in `qm_features`, and the features of what costs them (`skills`, `weapon_kinds`, `abilities`, `buffs`).

Game files: `includes/drawFiles.lua` (`drawState0`, `displayMousePromptIcons`), `main.lua` (`showFaces`), `includes/localisation.lua` (`mouseOverRifleSpec`, `mouseOverLightSpec`).

Template: [`resources`](#starting-from-a-template).

### What costs them

A cost is a table of resources and amounts, `{ stamina = 40 }`, paid in full or not at all:

| Where | Key | Paid |
|---|---|---|
| A class skill ([`[[skills]]`](#skills-skills), `QM.Skills`) | `cost` | On use. Short: the click is refused. |
| A weapon ([behaviour](#weapon-behaviour-weapon_kinds), `QM.Weapons`) | `cost` | Per round fired. Short: he doesn't fire. |
| A commander ability ([`[abilities]`](#commander-abilities-abilities)) | `cost` | From the commander's resources, on use. Short: refused. |
| A buff ([`[buffs]`](#buffs-buffs)) | `drain` | Each second while held. Short: it comes off. |

A refusal shows "<label> too low" over the soldier. For an ability, the game announces "<ability>: <label> too low".

## Resources: `QM.Resources`

[Resources](#resources-resources) come from `qm.toml`, a faction, or `QM.Resources.define`. Lua reads and changes amounts and sets costs where the tables do. Here a skill and a weapon get costs, and gunners' rounds refill each wave:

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
| `QM.Resources.can(who, cost)` | True when he has all of `cost` (`{ [name] = n }`); else `false` and the first one he is short of. |
| `QM.Resources.spend(who, cost)` | Pays all of `cost` or nothing; true when paid. |
| `QM.Resources.find(name)` | A resource's definition: `id`, `label`, `max`, `start`, `regen`, `scope` ... |

`QM.Skills.set` and `add`, `QM.Weapons.set` and `kind`, `QM.Abilities.define` and `change`, and `QM.Buffs.define` take `cost` (a buff `drain`) as the tables do. Amounts live in `soldier.qmRes` and `player.qmRes`, so saves keep them.

Needs `resources` in `qm_features`.

Template: [`resources`](#starting-from-a-template).

## Classic's TP: `QM.TP`

The commander's tactical points in Classic, what its bottom bar's calls cost. The game gives most of them through `giveTp`, which caps them at 20 (five ribbons add one to three each), gives none in Last stand and has no cap in Trench mode. A few bonuses are added directly, such as a situation report's 5 TP.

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
| `QM.TP.give(n)` | Gives `n` through the game's `giveTp`, so its cap and Last stand's rule apply, and so do other mods that [wrap](#wrapping-a-game-function) `giveTp`. Returns the TP now. |
| `QM.TP.cap(n)` | The cap before ribbons add to it, the game's 20 by default; `nil` puts the game's back. Takes effect at the next TP given. Returns the cap. |

TP for each kill works the same way with [`soldier_killed`](#kills-promotions-and-battle-results), which needs `combat_events` in `qm_features`. `QM.TP.cap` needs `tp_cap` in `qm_features`.

Game files: `includes/mnb2.lua` (`giveTp`, `mnb2LootTP`).

---

<!-- group: Weapons and fire support -->

# Weapon behaviour

What a weapon does beyond its numbers: `[weapon_kinds]` in a faction, and `QM.Weapons` from Lua. New weapons and reskins belong to a faction's [Weapons](#weapons-weapons).

**What it reaches**, for any weapon tag of either side, or a kind several tags share:
- Ammunition, running dry and casings (`ammo`, `when_empty`, `casing`).
- Shots: pellets, close range, tracers, cover-smashing hits, bursts, gibs, armour hits (`pellets`, `heavy_hits`).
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

The game ties some behaviour to a weapon's class or tag: AT rifles fire a set number of shots and are dropped when empty, only the Boys rifle smashes cover, only the Sten Mk VI fires quietly. A `based_on` copy has a new tag and loses that behaviour. Behaviour keys set it on any weapon; a **kind** is a named set of keys that weapons share:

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

A kind is `[weapon_kinds.<name>]` (letters, digits and underscores), taken with `kind = "<name>"`; the game has none of its own. Keys go on a kind, a weapon or both; the weapon's own win. `like` (kinds only) copies a game weapon's behaviour: `"boysRifle"` all of the Boys rifle's, `"stenMKVI"` the quiet shots, `"shotgun"` the spread and close range. An AT rifle is a weapon based on `boysRifle` or `pz39`, or with `class = "atRifle"`.

| Key | Values | Meaning | Unset (the game's behaviour) |
|---|---|---|---|
| `ammo` | `"magazine"`, `"charges"` | Where shots come from: the magazine (`ammo`, `maxAmmo`, reloads), or an AT rifle's loot shots ("N shots left", no reloading; AT rifles only). | charges for AT rifles |
| `when_empty` | `"reload"`, `"switch_back"` | Reload, or switch back to the gun he had before readying an AT rifle (reload if none). With only `ammo` set, a magazine reloads and charges switch back. | switch back for AT rifles |
| `casing` | `"shell"`, `"small_shell"`, `"big_shell"`, `"shotgun_shell"`, `"none"` | The casing each shot drops. | small for SMGs, big for AT rifles, the shotgun's own |
| `pellets` | `true`, `false` | Shotgun spread: a miss leaves four tracers and no dirt splash. | on for the shotgun |
| `close_range` | `true`, `false` | Shotgun range: +50 accuracy under 200, +25 under 300, halved from 500; damage doubled under 200, halved from 400, quartered from 600. | on for the shotgun |
| `tracer` | `"normal"`, `"red"`, `"armor_piercing"`, `"incendiary"`, `"heavy"` | The tracer a miss leaves; a soldier's special rounds keep theirs. | heavy for AT rifles |
| `miss_morale` | `true`, `false` | Three misses in four shake the target's morale again. The game's own code for this does nothing; with `weapon_kinds` it works. | on for AT rifles |
| `breaks_trees` | `true`, `false` | A miss that hits a tree breaks it. | on for AT rifles |
| `heavy_hits` | `true`, `false` | A shot stopped by light cover smashes it, and one miss in four bursts by the target (`flakExplosion` unless `vehicle_burst` is set). | on for the Boys rifle |
| `vehicle_burst` | an explosion, or `"none"` | That burst's explosion: a game one (an [`[[explosions]]`](#ordnance-ordnance-and-explosions) preset, or a tag such as `flakExplosion` or `pzExplosion`) or one of your `[[explosions]]`. | `flakExplosion` for the Boys rifle, `pzExplosion` for the PzB 39 |
| `gibs` | `true`, `false` | A hit that cover doesn't stop kills and gibs an Axis soldier; an Allied one, (difficulty + 1) times in 10. | on for AT rifles |
| `armor_hit` | `true`, `false` | A hit on armour plays the AT rifle's hit sound and sparks. | on for AT rifles |
| `suppressed` | `true`, `false` | Firing may keep the stealth or camo buff: each shot rolls to give the shooter away. | on for the Sten Mk VI |
| `reveal_chance` | 0 to 100 | With `suppressed`: the percent chance, per enemy who can see the shooter, that a shot gives him away. | 5 |
| `noise` | 0 to 20000 | How far in pixels its shots are heard by soldiers who [listen](#plans-and-patrols). Needs `ai_orders`. | as far as they hear; 150 with `suppressed` |
| `counts_as` | `"smg"`, `"lmg"`, `"rifle"` | The role the game's checks see: SMG accuracy up close, LMG accuracy loss at long range, the assistant gunner, the AI's squad role. | the weapon's class |
| `night_sight` | `true`, `false` | The IR StG 44's sight: sees through smoke and at night, finds hidden enemies and vehicles, spots ambushes while standing still. | on for the IR StG 44 |
| `fires` | an `[[ordnance]]` id | Each shot leaves as that ordnance, aimed at the target with spread by the shooter's skill. Thrown ordnance is lobbed (with `impact = true` it goes off where it lands); `kind = "rifle"` or `"launcher"` flies flat. | bullets |
| `fires_chance` | 0 to 100 | With `fires`: the percent of shots that leave as the ordnance; the rest are bullets. | every shot |
| `fires_ammo` | 1 or more | With `fires`: the ordnance's own rounds, apart from the magazine, refilled each battle. Each ordnance shot uses one and shows the count; at none it fires bullets. | the magazine is the ordnance |
| `prone` | `true`, `false` | He lies down to fire it, as with a bipod. `false` keeps him standing with an AT rifle he readies. | on for an AT rifle the player's soldier readies |
| `vehicle_damage` | `{ armor_1 = [10, 40], puma = [5, 15] }` | A hit's damage to a vehicle by armour level (`armor_0` to `armor_2`), tag or [variant](#variants-vehicle_variants) id; the most specific wins. Replaces an AT rifle's (`armor_hit`) roll; any other weapon with it hurts vehicles too (a heavy machine gun, an autocannon), with metal chunks. A `fires` shot uses its explosion instead. | AT rifles: 1 to 50 against armour 1, else 1 to 10; other weapons none |
| `melee_damage` | a number, or `[min, max]` | Added to his hand-to-hand damage roll (a bayonet, a knife, a shovel); below 0 is a penalty. | 0 |
| `melee_skill` | a number | Added to his hand-to-hand attack roll, out of 100 (the commando gets +10). | 0 |
| `melee_defense` | a number | Added to his roll to fend off a hand-to-hand attack (a shield, a long weapon). | 0 |
| `pose` | a table | How a soldier with the weapon is drawn, state by state ([below](#how-a-soldier-holds-it-pose)). | the game's |
| `ranged` | `true`, `false` | `false`: a hand-to-hand weapon, never aimed or fired ([below](#weapons-of-another-era)). | `true` |
| `charge` | `true`, `false` | With `ranged = false`: he runs at the enemy he would have fired at. | off |
| `reload_time` | 0.1 to 120 | Seconds a reload takes. | 5.7 for every gun |
| `muzzle_smoke` | 0 to 30 | Seconds each shot's smoke hangs in front of the muzzle, blocking sight. | none |
| `volley_stagger` | 0 to 10 | Makes it a volley weapon: the seconds an ability's `volley` spreads its shots over. | not a volley weapon |
| `buff` | a buff's name, or a table | A [buff](#buffs-buffs) he has while holding it: cover penetration, accuracy, slower movement. | none |
| `cost` | `{ rounds = 1 }` | Paid from his [resources](#resources-resources) per round fired. Short of it, he doesn't fire, as when his gun isn't ready; a soldier without the resource fires free. | none |

`[min, max]` rolls a whole number in that range. The keys work on both sides. They need `weapon_kinds` in `qm_features`, except `heavy_hits`, `suppressed` and `reveal_chance` (`weapon_traits`), `prone` (`weapon_prone`), the melee keys (`weapon_melee`), `vehicle_damage` (`vehicle_damage`), `buff` (`buffs`), `cost` (`resources`) and `ranged`, `charge`, `reload_time`, `muzzle_smoke` and `volley_stagger` (`era_weapons`), and `pose` (`weapon_poses`); `fires` also needs `ordnance`. Lua sets the same keys with [`QM.Weapons`](#weapon-behaviour-qmweapons).

Game files: `includes/urb_engine.lua` (`weaponFiring`, `smallArmMiss`, `stenStealth`, `soldierHit`), `includes/ai.lua` (`weaponFiring2`).

Template: [`faction-weapon-kinds`](#starting-from-a-template).

### Launchers and pick-ups

A weapon that `fires` ordnance is a launcher; `replaces_pickup` puts a new weapon in place of the game's AT rifle loot:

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

`replaces_pickup` is `"boysRifle"` or `"pz39"`: a soldier of the faction's side who picks up that AT rifle gets this weapon, with the loot's shots. The loot item, the rifle on his back and its text stay the game's; change them in `[sprites]` and `[text]` (`loot_boysRifle`, `pack_boysRifle`, `lootText_boysRifle`). A weapon based on an AT rifle needs a kind `like` it to keep the AT rifle's behaviour.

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

The game rolls hand-to-hand combat in two steps: the attacker's skill roll (out of 100) against the defender's roll to fend it off, then the attacker's damage roll. The melee keys add to these rolls.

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

A heavy weapon can take a penalty (`melee_damage = -5`), and `melee_defense` makes its holder harder to hit (a shield, a pike). They stack with the game's own bonuses (the class's `hth_damage`, the commando's +10).

Game files: `includes/urb_engine.lua` (`cqc`).

### How a soldier holds it: `pose`

The game draws every weapon the same way in a given state: in hand-to-hand combat, a rifle butt swung from the side. `pose` changes the picture for one weapon or kind, here to a stab straight ahead:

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
| `name` | One word. While he holds the weapon, frames named `<name>_<frame>` (`thrust_attack1.png`) in his [unit's](#unit-art-unitsunit), [variant's or class look's](#art-variants-and-class-looks) art are drawn in place of his usual ones. Any frame can have one, and a unit without them keeps its own. The pose's `attack2` also serves for `attack3`, and its `attack1` for `attack4`, so a stab takes two pictures. |
| a state | How the weapon is held in that state; one left out is the game's. |

| In a state | Meaning |
|---|---|
| `view` | `top` (the weapon's image from above), `side` (the one in menus) or `none`. The game's for that state unless set; a weapon with only one of the images shows that one. |
| `angle` | Degrees clockwise from straight ahead (0). |
| `forward`, `side` | Pixels ahead of him and to his right (0, below 0 the other way). |
| `scale` | Its size, times the game's for that view (1). |

The states are `idle`, `aim`, `fire`, `proneAim`, `proneFire`, `pinned`, `pinCover`, `reload1` to `reload10`, `unjam1`, `unjam2`, `attack1` to `attack4`, `parry`, `fragThrow1` to `fragThrow3`, `flare1` to `flare3`, `call`, `observe`, `smoking`, `analyze`, `brief` and `jagerMove`. A pose is only a picture: how long each state lasts and what a hit does stay the game's and the weapon's. In Lua, `pose` goes in [`QM.Weapons`](#weapon-behaviour-qmweapons) like the other keys. Needs `weapon_poses` in `qm_features`, with `weapon_kinds`.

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

**Hand-to-hand weapons.** A soldier with a `ranged = false` weapon never aims or fires it. Within 30 pixels of his target the game's hand-to-hand runs as for any soldier, with the [melee keys](#close-combat-bayonets-knives-shields). Beyond that he still throws grenades and uses launchers. The game stops a German soldier for three seconds as he takes aim; one with a hand-to-hand weapon doesn't stop, and walks his path on, while an Allied one holds his place. With `charge = true` he runs at the enemy he would have fired at, as the game's zombies do, and he looks again as he goes.

**Reloads.** The game's reload is ten steps that take 5.7 seconds for every gun, after the last round in the magazine. `reload_time` scales all ten.

**Muzzle smoke.** Each shot puts a small cloud 24 pixels in front of the muzzle, which blocks sight as a smoke grenade's does, for `muzzle_smoke` seconds. A shot by a cloud still hanging there thickens it, so a line of muskets keeps one bank of smoke, and there are never more than 48 clouds at once.

**Volleys.** An [ability](#commander-abilities-abilities) with `volley` has every soldier of the player's with a volley weapon (one with `volley_stagger`) fire at the nearest enemy he can see within four times his weapon's range. `volley = { weapons = ["example_musket"] }` takes those weapons instead, and its `stagger` spreads the shots where the weapons have no `volley_stagger`. The first shot goes at once and the last after the stagger. Each is the game's own shot, so it can miss, costs a round, and starts a reload. A soldier reloading or with nobody in sight doesn't fire; when no one can, the ability isn't used. `QM.Weapons.volley` fires one from Lua.

**Bows and cannon.** A bow is a weapon whose [`fires`](#weapon-behaviour-weapon_kinds) is an arrow: a thrown [`[[ordnance]]`](#ordnance-ordnance-and-explosions) with `impact = true` and an impact explosion. A cannon fires a flat (`kind = "launcher"`) round whose explosion has `solid_shot`.

The keys work on both sides and need `era_weapons` in `qm_features`. A mod that only sets them from Lua lists it too, for the hooks.

Game files: `includes/ai.lua` (`combatDecision`, `infantryUpdate`), `includes/urb_engine.lua` (`infantryVsInfantry`, `weaponFiring`, `removeSmokeLos`).

Template: [`faction-era-weapons`](#starting-from-a-template).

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
| `QM.Weapons.kind(name, keys)` | Names a set of keys; `like = "<game weapon>"` starts from that weapon's behaviour. Kind names are shared by all mods, so prefix yours (`example_mod_heavy`). Returns the kind's keys. |
| `QM.Weapons.set(tag, keys)` | Sets the behaviour of every weapon with that tag; `kind` and `like` work too, with its own keys on top. Setting a tag again replaces it, with a warning naming both mods if another mod set it. Returns the resulting keys. |
| `QM.Weapons.get(tag)` | A copy of a tag's keys, or nil. |
| `QM.Weapons.clear(tag)` | Back to the game's behaviour. |
| `QM.Weapons.game(tag)` | What `like` copies: the keys the game decides for that weapon (not `fires`, `prone`, melee, `vehicle_damage`, `buff` or `cost`). |
| `QM.Weapons.rounds(weapon)` | The `fires_ammo` rounds a soldier's `weapon` table has left this battle, or nil. |
| `QM.Weapons.roll(dice)` | Rolls a number or `{ min, max }` as the keys do. |
| `QM.Weapons.volley(opts)` | Fires a [volley](#weapons-of-another-era) now. `opts`: `weapons` (tags; every volley weapon unless set), `stagger` (seconds, where a weapon has no `volley_stagger`), `side` (`"allied"` unless set). Returns how many soldiers fire. Needs `era_weapons`. |

Behaviour belongs to the tag and is read at each check, so it follows the gun in a soldier's hands, after a swap or a load. An unknown key or value is left out with a log line. `fires` names a `QM.Ordnance` id. Needs `weapon_kinds` in `qm_features`, which also adds the hooks that read the behaviour.

Template: [`weapon-behaviour`](#starting-from-a-template).

---

# Loot and weapon pools

What the game draws at random: `[pools]` in `qm.toml` or a faction, and `QM.Pools` from Lua. A faction's new weapons can also join pools with their own [`pools`](#weapons-weapons) key.

**What they reach:**
- Eight weapon lists, one game function each: `getRandomAlliedGun`, `getRandomAlliedSniper`, `getRandomGruntGun`, `getRandomParaGun`, `getRandomResistanceGun`, `getRandomSMG`, `getRandomGermGun` and `getRandomGermCrewGun`. They arm randomly equipped soldiers and reinforcements, and loot.
- Three item lists: the random loot of supply depots, wrecked supply vehicles and the loot ribbons (`lootTable`; a dead enemy drops what he carried), the special ammunition an ammo drop becomes (`ammoLoot`), and what a supply crate holds (`supplyLoot`).

**What they don't reach:**
- A weapon the game's code names outright, such as a class's own: a faction's [classes](#classes-classesslot-allied-side), or [`[spawn_swap]`](#swapping-a-weapon-everywhere-spawn_swap) to replace it everywhere.
- Your own supply drop's contents: its ordnance's `contents` ([fire support](#fire-support)).
- The game's other lists (`getRandomRifle`, `getRandomLMG`, `getRandomCarbine`, `getRandomTier1` to `3`, `getRandomAll`), used by Trench mode's random-weapon units.

**Modes.** Every [game mode](#game-modes), wherever the game draws from the eight lists: in Trench mode, its random-SMG units, snipers and supply crate guns.

## Pools: `[pools]`

Loot and reinforcement weapons come from these pools: `allied`, `allied_sniper`, `grunt`, `para`, `resistance`, `smg`, `axis`, `axis_crew` (the game never draws from this one). Add and remove weapons by tag:

```toml
[pools.grunt]
add = ["stenMKVI"]
remove = ["springfield"]
```

An added weapon comes up as often as any other in the pool.

Three pools hold items: `loot` (`lootTable`), `ammo_loot` (`ammoLoot`, what a `loot_ammo` drop becomes) and `supply` (`supplyLoot`). Their entries are the game's item names (`loot_medPack`, `loot_contactFrag`, `side_<gun tag>` for a gun). Every pool also takes `weights` and `only`:

```toml
[pools.loot]
remove = ["loot_contactFrag"]          # no contact grenades in random loot
weights = { loot_medPack = 3 }         # med packs three times as often as one entry

[pools.supply]
only = ["loot_medPack", "loot_ration", "loot_ammo"]   # the whole list, in place of the game's
```

| Key | Meaning |
|---|---|
| `add` | Entries that join the pool. One listed twice comes up twice as often. |
| `remove` | The game's entries taken out. |
| `weights` | `entry = n`: the entry is in the pool `n` times; `0` takes it out. |
| `only` | The whole pool, replacing the game's; `add` and `weights` still apply. A weapon pool with `only` or `weights` draws from its own list alone. |

Edits from every mod add up in load order; a later `only` replaces an earlier one. Needs `item_pools` in `qm_features`.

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
| `QM.Pools.clear(name)` | Back to the game's. |

Weapon pools are the game's draw functions (`getRandomGruntGun` ...), wrapped at their first edit, so edit them after the game's files load. Needs `item_pools` in `qm_features`.

---

# Ordnance

Grenades and their explosions: `[[ordnance]]` and `[[explosions]]` in `qm.toml`, and `QM.Ordnance` from Lua. The same entries with another `kind` are [fire support](#fire-support) and [guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft).

**What it reaches:**
- Your own hand grenades, rifle grenades and launcher rounds, with their explosions (`kind = "thrown"`, `"rifle"`, `"launcher"`).
- Stand-ins for the game's (`replaces`): every grenade it throws, the rifle grenade, mortar round, artillery shell, bomb, strafing run and supply drop.
- An explosion's blast, walls, vehicle damage, scatter, and your own code when it goes off (`frag_radius`, `wall_pass`, `scatter`, `vehicle_damage`, `on_blast`).
- Either side (`sides`), and a [class skill](#skills-skills) or [commander ability](#commander-abilities) that uses it.

**What it doesn't reach:**
- The game's other explosions: tank shells, mines, exploding vehicles, and the Wespe's, Priest's, howitzers' and heavy mortar's shells. `replaces` takes only the names in its table.
- Bullets: [weapon behaviour](#weapon-behaviour).
- When a soldier throws: the game's AI decides that.

**Modes.** What soldiers throw and fire on their own, and `replaces`: every [game mode](#game-modes). Ordnance on class skills: the Campaign and Mazocore. On commander abilities and battle conditions: the Campaign.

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
| `id` | The entry's name in this mod. Required, except on a faction's [reskin](#reskinning-the-games-grenades). |
| `kind` | `"thrown"` (default): a hand grenade. `"rifle"`: a [rifle grenade](#rifle-grenades). `"launcher"`: a [launcher round](#launchers), fired by a class skill like the bazooka. `"mortar"`, `"artillery"`, `"airstrike"`, `"drop"`: [Mortars, artillery and air support](#mortars-artillery-and-air-support). |
| `sprite` | The image it flies as; required for thrown, rifle and launcher rounds. A mortar round, shell or bomb shows only its blast; a drop's sprite is its parachute (the game's unless set). |
| `explosion` | An `[[explosions]]` id of this mod, a game explosion (below), or a game grenade effect (needs `ordnance_effects`): `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `molotov` (fire) or `blendkorper`. Unset, the kind's own: `frag`, `rifle_grenade`, `faust` (the bazooka rocket), `mortar`, `artillery` or `bomb`. A drop has none. |
| `range` | The farthest it is thrown or fired: 1000 for thrown, rifle and launcher rounds; no limit for other kinds. |
| `cooldown` | Seconds until its skill is ready again: 120; 180 for a rifle grenade or mortar, 240 for an air strike, 300 for artillery, a drop or a launcher round. |
| `tension` | The battle's tension after the blast: 40 for a thrown grenade; other kinds leave it unless set. |
| `spin` | Thrown: how fast it turns in flight (the frag: 0.1 to 1, at random). `0` keeps it pointing where thrown, like a stick grenade; draw the head at the bottom (+Y leads, as in soldier and `top_` weapon images). |
| `speed` | Thrown, rifle or launcher round: flight speed. The frag flies at 500, the contact grenade at 600. Needs `ordnance_speed`. |
| `pose` | Launcher round: the soldier's frames as he shoulders and fires it, in place of the bazooka's: [Its own pose](#launchers). |
| `impact` | Thrown, `true`: an impact fuse; it goes off where it lands or hits a wall instead of bouncing. |
| `guided` | Thrown, rifle or launcher round that steers itself onto the enemy: [Guided rounds](#guided-rounds-guided). |
| `shots`, `spread` | Mortar, artillery or air strike: rounds, shells or hits per firing (6, 5 or 1), and how far each lands from the spot (150, 250 or 100). Drop: items in its crate (3). |
| `delay`, `interval` | Artillery, air strike or drop: seconds from the call to the first shell, hit or plane (6 to 15 at random; air strike 6 to 25). Artillery or air strike: seconds between shells (1 to 10 at random) or hits (1/15). An off-map mortar mission for an [ability](#commander-abilities-abilities) or [condition](#battle-conditions-conditions) is `kind = "artillery"` with a mortar `explosion` and short `delay` and `interval`. |
| `plane`, `contents` | `plane`: the plane image of an air strike or drop (the game's unless set). `contents`: the game's loot names a drop's crate holds, such as `"loot_medPack"` (the game's mix unless set). |
| `skill` | `{ class = "<class>", slot = <n> }`: that class's skill `n` uses it. Slots 1 to 3 are the class's own skills (their icon and text stay unless set); 4 and up are new ones, showing the game's matching icon for a mortar, artillery, air strike or drop, else the blank button (`sprite_icon = true` shows the grenade's sprite). Takes `unlock`, `icon`, `backdrop` and `sprite_icon` as in [Skills](#skills-skills). Class skills belong to the player's Allied soldiers. |
| `name`, `description` | Its skill's mouse-over text. |
| `replaces`, `sides` | What of the game's it stands in for, and for which sides: [below](#standing-in-for-the-games-replaces). |
| `vehicle_damage` | Its explosion's effect on each vehicle: [Against vehicles](#against-vehicles). |

`[[explosions]]` start from a game explosion (`based_on`: `frag`, `contact`, `at_grenade`, `rifle_grenade`, `mortar`, `faust`, `artillery`, `heavy_mortar`, `bomb` or `strafe`; default `frag`) and change any of its numbers: `at_radius` and `at_damage` (against vehicles), `blast_radius`, `blast_damage`, `frag_radius`, `frag_damage`, `demo_radius` (buildings), `morale_hit`, `stun_range`, `stun_time`, `size` and `crater` (0 for none).

In Lua an entry is `<mod id>:<id>`; the mod's own abilities, conditions and ordnance use the plain id. The launcher's checks and `qm lint` report an entry with an error, and the game then loads neither table. Needs `ordnance_tables` in `qm_features`. Lua makes the same ordnance with [`QM.Ordnance`](#ordnance-qmordnance).

Game files: `includes/urb_engine.lua` (`createExplosion`, `throwFrag`, `rifling`), `includes/particlesSystem.lua` (`particleUpdate`, `updateParticle`).

### Rifle grenades

`kind = "rifle"` makes a rifle grenade. A soldier fires it from a rifle that takes them (`rgCapable = 1`, see [Weapons](#weapons-weapons)), like the game's: it flies straight to the aimed spot, goes off where it lands or at the first wall, and uses one of his rifle grenades.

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
| `tension` when unset | 40 | unchanged |
| Uses up | `uses` (`"frags"`) | one of the soldier's rifle grenades |
| `sound` | the throw (`"tossFrag"`) | when its skill is armed (`"rifleGrenadeEquip"`); the shot is the game's own |

`replaces = "rifle_grenade"` makes it [stand in](#standing-in-for-the-games-replaces) for the game's. `skill` puts it on any class skill or a [fourth skill](#class-skills-qmskills); the soldier still needs a rifle that takes rifle grenades.

Game files: `includes/urb_engine.lua` (`rifling`), `main.lua` (`love.mousereleased`).

### Launchers

`kind = "launcher"` is a launcher round (bazooka, recoilless rifle, disposable rocket). A class skill fires it as the engineer fires his bazooka: he shoulders it (`bazooka` frame), and the click fires it with the game's sound, flash and back-blast (`bazookaFired`). The round flies flat with its own sprite, like a rifle grenade, and needs no rifle grenades or particular weapon. Without its own `scatter` it strays like the game's rocket, more with distance.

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

He is then drawn in `<pose>_bazooka` and `<pose>_bazookaFired` (`rocket_bazooka.png` and `rocket_bazookaFired.png` in a unit's `folder`, or keys of its `frames`), from his class look, variant or unit, whichever has them first, else with the bazooka. The pose ends with the shot's frame or any other frame. A faction gives the frames in [`[units.<unit>]`](#unit-art-unitsunit) and its variants, or draws them empty-handed with the launcher on top ([Held launchers](#held-launchers-launchers)); any mod can give them in [`QM.Art`](#unit-art-qmart). `pose` on another kind is left out with a warning.

To count rounds, give the skill a `cost` in a [resource](#resources-resources) the class keeps (`[[skills]]` with `ordnance` and `cost = { rockets = 1 }`), refilled from Lua or each battle. A weapon's [`fires`](#weapon-behaviour-weapon_kinds) can fire a launcher round too.

Game files: `includes/urb_engine.lua` (`zooking`, `backBlasting`), `includes/drawFiles.lua` (`drawState0`).

### Standing in for the game's: `replaces`

`replaces` takes a name below, a list (`["frag", "loot_frag"]`), or a table of name and side (`{ frag = "allied", contact_frag = "both" }`); `sides` (`"allied"`, `"axis"` or `"both"`, the default) says whose, for a name or a list. Those soldiers then use the entry wherever they would use the game's. A thrown stand-in flies no farther than its `range`; the game still counts the throw and plays its sound.

| Name | The game's | Kinds that fit |
|---|---|---|
| `frag` | Each side's frag, thrown by the AI. | thrown |
| `loot_frag`, `contact_frag`, `at_grenade`, `molotov`, `blendkorper`, `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `flare`, `kitchen_sink` | Every other grenade the game throws: the AI's, and the player's from loot. | thrown (lobbed), or rifle (flies flat) |
| `rifle_grenade` | The rifle grenade, and on the Allied side the rifle class's second skill. | rifle |
| `mortar` | The mortar men's rounds, and on the Allied side the rifle class's third skill. | mortar |
| `artillery` | The side's barrages. | artillery |
| `bombing`, `strafing` | The side's bombing runs, and every hit of its strafing runs. | airstrike |
| `supply_drop` | The Allies' supply crates, which hold its `contents`. | drop |

One entry per name and side. A faction's own stand-in wins on its side whatever the load order; between two mods' `qm.toml`, the later one wins.

Game files: `includes/urb_engine.lua` (`throwFrag`, `throwLootFrag`, `alliedArtyIncoming`, `alliedBomb`), `includes/ai.lua`.

### Walls and scatter

A thrown grenade or launcher round that meets a bunker, house or pillbox bounces off, unless thrown from inside; the game's rifle grenade goes off against it. A skill's throw lands up to 1/8 of its distance off the clicked spot. The AI's frags, contact grenades and Molotovs are aimed at the mark; its AT grenades, Blendkorper and smoke land up to 1/8 of the distance off (1/10 against a vehicle). These keys change both:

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
| `wall_pass` | Percent chance to enter a building through its wall instead of bouncing; inside, the walls bounce it back in. Needs `ordnance_walls`. |
| `wall_pass_range` | `[near, far]` from the thrower: full `wall_pass` up to `near`, falling to none at `far`. |
| `scatter` | How far off every throw lands, the AI's too, as a share of the distance on each axis: `0.125` is the game's skill throw, `0` on the mark. `[a, b]` runs from `a` at no experience to `b` at 100. On a rifle grenade it replaces the game's aim by experience. Needs `ordnance_scatter`. |

Game files: `includes/particlesSystem.lua` (`particleUpdate`, `updateParticle`), `includes/urb_engine.lua` (`throwFrag`, `performFragToss`, `rifling`).

### Against vehicles

Inside an explosion's `at_radius`, a vehicle takes a roll up to its `at_damage`; the Tiger and the Churchill turn half of these hits aside, unless a gun or a rocket hits them from behind or a [top-attack round](#guided-rounds-guided) does, though howitzer shells, AT mines and precision strikes always get through. Outside `at_radius` but inside `frag_radius`, it takes up to half the `frag_damage`. `vehicle_damage` multiplies both rolls per vehicle:

```toml
[[ordnance]]
id = "example_rifle_grenade"
kind = "rifle"                          # fired from a rifle, as the game's rifle grenade
sprite = "grenades/example_rifle_grenade.png"
replaces = "rifle_grenade"              # soldiers fire it for rifle grenades
vehicle_damage = { armor_1 = 2, tiger = 0.5, default = 1.5 }   # twice against soft-skinned vehicles, half against the Tiger
```

A key is a vehicle tag (`sherman`, `tiger`, `puma` ...), a [vehicle variant](#variants-vehicle_variants) id, an armour level (`armor_1` soft-skinned, `armor_2` armoured) or `default` for every other vehicle. A variant wins over its tag, a tag over its armour level. With no entry and no `default` the roll is unchanged; `0` leaves the vehicle unhurt (the hit still shows). Each roll is rounded to a whole number.

It applies however the ordnance goes off: thrown, fired by a weapon's [`fires`](#weapon-behaviour-weapon_kinds), called in, or standing in with `replaces`. A drop has no explosion. Every explosion of an ordnance carries its id (`qmOrdnance`). Needs `ordnance_vehicle_damage`.

Game files: `includes/urb_engine.lua` (`createExplosion`), `includes/vehicleEngine.lua` (`ATdirectHit`).

### Impact explosions: arrows and round shot

`impact = true` makes an explosion that only hurts what it hits: no blast, smoke, sparks, fire or crater.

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
| `impact` | Only the soldier nearest where it lands, within `frag_radius` (8 unless set), takes `frag_damage`. |
| `solid_shot` | With `impact`: every soldier within `frag_radius` of the line from the soldier who fired it to where it lands takes it. |

A hit is rolled as the game's fragments are: up to `frag_damage`, less his damage resistance; a soldier left at 10 health or less dies. `morale_hit` shakes the ones hit (none unless set), and the explosion's sound plays only if it has one of its own. A soldier hit has to be in sight of the spot, or for solid shot of the gun, past walls and buildings, as the game's fragments ask; one on a rock is always in reach. Solid shot passes the men within 30 pixels of the gun. The other numbers do nothing on an impact explosion; `qm lint` warns. The [`explosion` event](#game-events-qmevents) still comes. Needs `era_weapons` in `qm_features`; Lua's `QM.Explosions.register` takes both keys.

Templates: [`ordnance-tables`](#starting-from-a-template), [`faction-grenades`](#starting-from-a-template).

## Ordnance: `QM.Ordnance`

Register ordnance from a module: QuarterMaster gives it numbers of its own, so mods never clash, and adds the hooks it needs. The simplest is a grenade that flies like the frag, with its own sprite:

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
| `sprite`, `icon`, `plane`, `wreck` | An image's name in the game, not a file (an aircraft's `overlays` take one as `image`); a new image in `assets/sprites/` is named after its file. Without that image a grenade flies as the game's, and the log says so. |
| `explosion` | An explosion you registered, or a game one by tag (`"mineExplosion"` is the frag's). |
| `on_blast` | Instead of `explosion`: `function(x, y, particle)`, run where a thrown, rifle or launcher round lands. |
| `uses` | What a throw uses up: `"frags"` unless set; `false` for nothing. |
| `sound`, `sounds` | The sound of the throw or call, by the game's name; with `sounds = 3`, one of `sound1` to `sound3`. Each kind has its own default. |
| `on_open` | A drop's `function(x, y, soldier)`, run when its crate is opened ([Air strikes and supply drops](#air-strikes-and-supply-drops)). |
| `sides` | `"both"` unless set. |

`register` returns the entry, with its `id`, `type` and `prompt` (the game's numbers for it). `QM.Ordnance.giveSkill(class, slot, ordnance)` and `QM.Ordnance.replace(name, side, ordnance)` do what `skill` and `replaces` do, at any time (from a faction's hooks, say). `replace` returns false, with a log line, for an unknown name or a kind that doesn't fit; `QM.Ordnance.REPLACES` has the names as keys. The QuarterMaster 2.2.0 keys and calls (`replaces_frag = "axis"` ..., `swapFrag`, `swapRifle`, `swapMortar`, `swapArtillery`, `swapBombing`, `swapStrafing`, `swapDrop`) still work.

`QM.Explosions.register` takes an `id`, `based_on` (a preset: a game explosion as in `[[explosions]]`, or a game tag such as `"mineExplosion"`), the `[[explosions]]` numbers in camel case (`atRadius`, `atDamage`, `blastRadius`, `blastDamage`, `fragRadius`, `fragDamage`, `demoRadius`, `moraleHit`, `stunRange`, `stunTime`, `size`, `crater`), and `sound` (with `sounds = 3`, one of `sound1` to `sound3`). `createExplosion("example_mod:blast", x, y)` sets one off from any of your code, like the game's own, and sends the `explosion` [event](#game-events-qmevents).

Needs `ordnance` in `qm_features`, which also adds the hooks. Some keys need their own feature, most of them for a hook of their own: `ordnance_replaces` for `replaces`, `ordnance_walls` for `wall_pass`, `ordnance_vehicle_damage` for `vehicle_damage`, `guided_ordnance` for `guided`, `loiter_ordnance` for a drone and `aircraft_ordnance` for an aircraft.

Your code can steer too. `QM.Ordnance.seek(x, y, radius, targets, side)` returns the nearest enemy soldier or vehicle (`targets` as in `guided`) within `radius` of a spot, for a soldier of `side`, or nil. `QM.Ordnance.home(particle, x, y, turn_rate, dt)`, called each frame, turns a flying grenade towards a spot by at most `turn_rate` degrees a second. `QM.Ordnance.drones()` lists drones in the air; `QM.Ordnance.down(particle)` brings one down (a diver goes off where it falls). For aircraft, `QM.Air.call(ordnance or id, x, y, side)` sends one to a spot (`side` defaults to `"allied"`) and returns it, `QM.Air.list()` lists those in the air (tables with `x`, `y`, `side`, `state` and `g`, the ordnance), and `QM.Air.down(aircraft)` brings one down.

Template: [`custom-grenade`](#starting-from-a-template).

---

# Fire support

Mortars, artillery, air strikes and supply drops: [ordnance](#ordnance) with a `kind`, fired or called in on a spot, from `qm.toml` or Lua.

**What it reaches:** how many shots, their spread, delay and sound, and the plane (`shots`, `spread`, `delay`, `plane`); stand-ins for the game's mortar rounds, barrages, bombing, strafing and supply drops (`replaces`), where an artillery stand-in also changes the 105 half-track's shells (a commander ability); a class skill, commander ability or battle condition that calls one in.

**What it doesn't reach:** Classic's radio menu and its tactical point prices (`replaces` changes what those calls fire); drones, guided rounds and landing aircraft ([their page](#guided-rounds-drones-and-aircraft)).

**Modes.** `replaces` holds in every [game mode](#game-modes); class skills work in the Campaign and Mazocore, commander abilities and battle conditions in the Campaign only.

## Mortars, artillery and air support

None of these needs an image: only the blast shows. Here the riflemen's mortar (third skill) fires heavy rounds, barrages land heavier shells, radio operators get a bomber run as a fourth skill, strafing hits are lighter, and supply crates hold med packs, rations and ammunition:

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

Game files: `includes/ai.lua` (`infantryUpdate`), `includes/urb_engine.lua` (`alliedArtyIncoming`, `alliedBomb`, `alliedStrafe`, `cargoCratezButton`).

Templates: [`ordnance-tables`](#starting-from-a-template), [`faction-fire-support`](#starting-from-a-template).

## Mortars and artillery

- `kind = "mortar"`: a soldier sets up and fires `shots` rounds at the clicked spot, as the rifle class's Light mortar skill does. It can't be set up indoors, under a camouflage net or under a tree.
- `kind = "artillery"`: a barrage on the clicked spot, as the radio operator's Artillery call, each shell with its far shot, whistle and blast.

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
| `shots` | rounds per use (6) | shells per barrage (5) |
| `spread` | how far a round lands from the spot (150) | how far each shell lands from the last (250) |
| `cooldown` when left out | 180, as the game's mortar skill | 300, as the game's Artillery call |
| `delay`, `interval` | | seconds before the first shell (6 to 15 at random), and between shells (1 to 10) |
| `sound` | on setting up (`"deployMortar"`) | the radio call (`"barrage"`, with `sounds = 5`) |
| `replaces` | `"mortar"`: that side's mortar men, including the Allied rifle class's third skill | `"artillery"`: that side's barrages land with its explosion |

`range` caps the distance from soldier to spot (none unless set). A stand-in keeps the game's rounds, shells and timing and changes only what goes off; `shots`, `delay` and `interval` apply to its own skill only, but a mortar stand-in's `spread` other than 150 also moves the rounds it replaces. `QM.Ordnance.callIn(ordnance, x, y)` calls a barrage from any code; `QM.Ordnance.callIn(ordnance, x, y, nil, "axis")` calls it as the enemy's.

Game files: `main.lua` (`love.mousereleased`), `includes/ai.lua` (`infantryUpdate`), `includes/urb_engine.lua` (`alliedArtyIncoming`, `germanArtyIncoming`, `performPlayerSkill26`, `vehicleMainGunExplo`), `includes/localisation.lua`.

Template: [`fire-support`](#starting-from-a-template).

## Air strikes and supply drops

- `kind = "airstrike"`: a plane flies over the clicked spot and drops its hits, one bomb unless set, as the radio operator's Bomb Drop.
- `kind = "drop"`: a cargo plane flies over and a supply crate comes down by parachute, holding items from `contents` or the game's own mix.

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
| `spread`, `interval` | how far each hit lands from the spot (100), and seconds between hits (1/15) | |
| `contents`, `on_open` | | loot names the crate holds, such as `"loot_medPack"`, `"loot_ration"`, `"loot_ammo"` (a random special ammo kind) or `"side_<gun>"`; `function(x, y, soldier)`, run on opening |
| `delay` | seconds before the plane comes (6 to 25 at random) | seconds before the cargo plane comes (6 to 15 at random) |
| `plane`, `sprite` | the plane (the game's fighter unless set) | the cargo plane, and the parachute (the game's unless set) |
| `cooldown` when left out | 240, as the game's Bomb Drop call | 300 |
| `sound` | the radio call (`"airStrike"`, with `sounds = 5`) | when the call is accepted (`"callAccepted"`) |
| `replaces` | `"bombing"`: that side's bombing runs (Allied bomber, Axis Stukas) drop its explosion; `"strafing"`: each of that side's strafing hits is its explosion | `"supply_drop"`: Allied supply crates hold its `contents` (the game's item count) and run its `on_open` |

A strafing run is about 50 hits (up to 60 with the Ground controller ribbon), so give a `strafing` stand-in a light explosion, such as one based on `strafe`; `replaces = ["bombing", "strafing"]` takes both. A stand-in keeps the game's planes and timing. `QM.Ordnance.callIn` works here too; as the enemy's, the plane is a Stuka, or a Ju 52 for a drop.

Game files: `includes/urb_engine.lua` (`alliedBomb`, `stukaStrafe`, `alliedStrafe`, `cargoCratezButton`), `includes/trench.lua` (`cargoCrateOpening`).

Template: [`fire-support`](#starting-from-a-template).

---

# Guided rounds, drones and aircraft

Three more kinds of [ordnance](#ordnance): rounds that steer onto the enemy, drones that circle before they strike, and aircraft that land.

**What they reach:** a round's steering (`turn_rate`, `seek`, `targets`, `top_attack`); a drone's circling, then its strike or drop (`loiter`, `radius`, `drops`); an aircraft's soldiers, crates and healing (`lands`, `soldiers`, `contents`, `heal`); shooting drones and aircraft down (`health`, `shot_chance`).

**What they don't reach:** the game's own planes (`replaces` on [fire support](#fire-support) changes what they drop); a drone or aircraft the player steers.

**Modes.** As for [ordnance](#ordnance): soldiers' own fire in every [game mode](#game-modes); class skills in the Campaign and Mazocore; abilities and battle conditions in the Campaign.

## Guided rounds: `guided`

A thrown grenade, rifle grenade or launcher round with `guided` picks the nearest enemy within `seek` of its aim point, turns towards it in flight, follows it and goes off where it meets it. From a launcher (a weapon's [`fires`](#launchers-and-pick-ups)) or a vehicle's gun ([`fires`](#fires-ordnance-from-a-vehicles-gun)) it first goes for what was shot at; from a skill or as a grenade stand-in, for whatever is near the spot:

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
| `turn_rate` | Most degrees it turns a second (120). Fast with a low rate, it can circle its target until its fuse runs out (twice its flight time to the mark, plus a second). |
| `seek` | How far from the aim point it looks (250). With nothing in reach it flies to the spot; if its target dies, it looks again from there. |
| `targets` | `"vehicles"` (default), `"soldiers"` or `"both"`, always the enemy's. |
| `top_attack` | `true`: it climbs, then dives, so a vehicle's [glancing blows](#numbers-glancing-blows-and-swaps) never turn it aside. |

`guided = true` takes all four defaults. A guided round goes off where it meets its target or a wall, as with `impact`. Needs `guided_ordnance` in `qm_features`.

An [ability](#commander-abilities-abilities) or [battle condition](#battle-conditions-conditions) can fire one where it would call in artillery. It comes in from its side's half of the map (left for the Allies, right for the Axis), from up to 720 pixels to that side of the spot and above it, and goes for what is near the spot; `shots` fires that many, one above the other:

```toml
[abilities.example_overwatch]
name = "Overwatch"
text = "A missile on the enemy nearest the spot you click."
ordnance = "example_guided_rocket"
```

Game files: `includes/particlesSystem.lua`, `includes/urb_engine.lua` (`createExplosion`, `shooterBehind`).

Template: [`faction-weapon-kinds`](#starting-from-a-template).

## Drones: `loiter`

`kind = "loiter"` is a drone, called in wherever an ability, battle condition or class skill calls in artillery. It flies in from its side's half of the map and circles the spot, drawn larger while up, then dives onto the nearest target or drops grenades and flies home:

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
| `loiter` | Seconds it circles before diving (20). |
| `radius` | Circling distance from the spot, 20 to 1000 (150). |
| `speed` | Flying speed (150). |
| `guided` | How it dives: [`guided`](#guided-rounds-guided)'s `seek` and `targets` pick the target near the spot (nearest enemy vehicle within 250 by default), `turn_rate` how fast it follows. With nothing in reach it dives on the spot. It always hits from above, so [glancing blows](#numbers-glancing-blows-and-swaps) never turn it aside. |
| `drops` | `{ id, count, every }`: instead of diving, it drops `count` (1) of that thrown or rifle grenade, `every` (2) seconds apart, then flies home; `loiter` is ignored. The grenade goes off as its own entry says. |
| `health` | Hits that bring it down (1). |
| `shot_chance` | Each second, the chance in 100 that each enemy soldier in weapon range hits it (2; 0 is never). Shot down, it falls: a diver goes off, a dropper only crashes. |
| `shots` | How many come, one behind the other (1). |

A drone counts as an air strike: a battle condition that blocks a side's air strikes blocks its drones, and a new class skill with no icon shows the radio operator's Bomb Drop icon. From Lua, `QM.Ordnance.drones()` lists drones in the air (their particles), `QM.Ordnance.down(particle)` brings one down, and the [`ordnance_downed`](#game-events-qmevents) event fires when one falls. Needs `loiter_ordnance` in `qm_features`.

Template: [`drones`](#starting-from-a-template).

## Aircraft that land: `lands`

`kind = "lands"` is an aircraft, such as a helicopter, called in wherever an ability, battle condition or class skill calls in artillery. It flies in from its side's half of the map, comes down over the spot, hovers (or sets down, with `land = true`), delivers its load, then climbs and leaves the way it came. It is drawn over its shadow, larger while high:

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
| `overlays` | Images that turn and grow with it, such as rotors: `{ file, size, offset, pivot, spin }` as on a [vehicle](#overlays-images-on-a-vehicle), `offset` from the image's middle as it lies in its file. `spin`: degrees a second (negative: the other way). |
| `speed` | Flying speed in and out (150). |
| `hover` | Seconds over the spot before it leaves, 0 to 600 (8). |
| `land` | `true`: it sets down for its `hover` seconds and can't be shot at there. |
| `soldiers` | `[{ unit, class, count }]`: AI-led soldiers of the calling side, as [`reinforce`](#reveal-heal-reinforcements-and-uses) sends them. `unit` is that side's (`base` unless set), `class` sets class and weapon, `count` 1 to 20 (1); 40 in all at most. |
| `contents`, `cargo`, `shots` | `cargo` (1 to 10) of the game's supply crates, each holding `shots` (3) items from `contents` (so `shots` is not a count of aircraft), as a [drop's](#air-strikes-and-supply-drops) crate does. `contents` alone gives one crate; `cargo` alone, the game's own mix. |
| `heal` | `{ amount, radius }`: heals the player's soldiers within `radius` (150) of the spot by `amount` health points or to `"full"` (the default), as an [ability's `heal`](#reveal-heal-reinforcements-and-uses). An Axis aircraft heals no one. |
| `health` | Hits that bring it down (6). |
| `shot_chance` | Each second in the air, the chance in 100 that each enemy soldier in weapon range hits it (2; 0 is never). Enemy anti-aircraft guns (the Allies' Bofors; the Axis Flak 30, Flak 38 and Flakpanzer) get five times that, from up to 900 away. |
| `explosion` | What goes off where it crashes (`bomb` unless set). |
| `wreck` | An image file laid on the map where it crashes. |

It delivers once, on reaching the spot. Shot down before that, it crashes, goes off as its `explosion`, leaves its `wreck`, and its load is lost. It counts as an air strike for battle conditions, as a drone does, and a new class skill with no icon shows the radio operator's strafing-call icon. The events [`ordnance_delivered`](#game-events-qmevents) and `ordnance_downed` fire on delivery and when it is shot down. From Lua, `QM.Air.call(id, x, y, side)` sends one, `QM.Air.list()` lists those in the air and `QM.Air.down(aircraft)` brings one down. Aircraft are not saved: one in the air at saving is gone after loading. Needs `aircraft_ordnance` in `qm_features`.

Template: [`aircraft`](#starting-from-a-template).

---

<!-- group: Vehicles -->

# Vehicle numbers

How the game's vehicles fight, what the game sends in their place and who rides in them: `[vehicles]` in `qm.toml` or a faction, and `QM.Vehicles` from Lua. See also [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns), [Vehicle wrecks and debris](#vehicle-wrecks-and-debris), and, for a faction's reskins and variants, [Faction vehicles and weapons](#faction-vehicles-and-weapons).

**What they reach**, for one vehicle by tag, every vehicle (`all`) or one side's (`allied`, `axis`): health, armour, speed, turning, sight, crew skill and morale, gun damage, reload, bursts, rockets and smoke (`stats`, `scale`); glancing blows from the front and behind (`deflect`, `deflect_behind`); what the game sends instead (`swap`), call signs and riders (`dismounts`); spawning one from Lua (`QM.Vehicles.spawn`).

**What they don't reach:** new kinds of vehicle (a faction's [variants](#variants-vehicle_variants) build on the game's); where a vehicle drives and what it shoots (the game's AI; [`QM.AI`](#the-ai-hook-qmai) hooks a vehicle's update); when the game sends vehicles ([`[[waves]]`](#the-enemys-waves-waves) adds them to the enemy's waves); buffs (a vehicle wears none and can only give an [aura](#auras-unit-and-rank-buffs)).

**Modes.** Every [game mode](#game-modes). In Trench mode, Axis riders added by `dismounts` head for the nearest trench.

## Vehicle numbers: `[vehicles]`

`[vehicles.<tag>]` sets one vehicle of either side:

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
| `scale` | Multipliers on the game's numbers (or on `stats`): `{ health = 1.5 }` is half as tough again. Whole numbers stay whole. |
| `deflect` | Percent of direct anti-tank hits from the front and sides that glance off ("glancing blow"). The game gives the Tiger and Churchill 50, every other vehicle 0. Howitzer shells, AT mines and precision strikes always go in. |
| `deflect_behind` | The same from behind (0 unless set): the round comes at the vehicle within 90 degrees of the way it faces, a vehicle's shell by its path and a soldier's rocket by the way he faces. Of the game's blasts only guns and rockets can hit from behind: a grenade's or a barrage's counts as from the front. A mod's own explosion hits from behind whenever a soldier or vehicle fired it from there. |
| `swap` | What the game sends instead, wherever it sends this vehicle (reinforcements, battle conditions, the Feldgendarmerie): another tag, `"none"`, or weights, `{ kubel = 2, none = 1 }`. An other-side vehicle fights for its own side. `bofor`, `m2hb`, `r35`, `armoredCannon` and `brestCannon` spawn at a set spot, so swap only among themselves. |
| `call_signs` | Names it spawns with, one at random. |
| `wreck` | An image file: the [wreck](#a-vehicles-own-wreck) it leaves. One tag only. |
| `overlays` | [Images drawn on it](#overlays-images-on-a-vehicle): hatches, a machine gun that turns to its target, a rotor. |
| `fires`, `muzzle` | An ordnance the main gun's shots [leave as](#fires-ordnance-from-a-vehicles-gun), and where it leaves the gun. |
| `turrets` | [Turrets](#turrets-on-a-vehicle) on its body, turret or each other, that turn and fire on their own. |
| `fixed_gun` | `true`: its main gun is [fixed in the hull](#a-gun-fixed-in-the-hull-fixed_gun). |
| `dismounts` | [Riders](#soldiers-who-ride-in-it-dismounts) who get out. |

| Number | What it is |
|---|---|
| `health`, `max_health` | Hit points, and hit points when repaired to full (`max_health` follows `health` unless set). |
| `armor` | 1: soft-skinned (rifle fire can kill the crew); 2: armoured (only anti-tank weapons hurt it). |
| `speed`, `pivot_speed`, `turret_speed` | Top speed; how fast the hull turns; how fast the turret turns. |
| `turret_fov`, `vehicle_fov` | How wide the turret and the hull look for targets, in degrees. |
| `detect_range` | How far it sees. |
| `skill`, `morale`, `max_morale` | The crew's aim, morale and highest morale. |
| `reload_time` | Least seconds between main gun shots; the game adds up to as much again at random, then doubles the total for the Priest and adds 10 seconds to an M5's for each M5 in action. |
| `at_dam` | Main gun damage against vehicles (game: 75; 125 Sherman and Churchill; 150 Tiger and Panther; 175 M10, M5 and Pak 88). |
| `cannon_ammo` | Main gun rounds. |
| `coax_damage`, `coax_max_burst`, `coax_max_burst_timer` | Machine-gun damage, rounds per burst, seconds between rounds. |
| `coax_current_ammo`, `coax_max_ammo` | Machine-gun rounds loaded and carried. |
| `second_turret_damage`, `second_turret_max_burst` | Second gun damage and rounds per burst, where there is one. |
| `rockets`, `max_rockets`, `rockets_rof` | Rocket launchers: rockets loaded, a full load, seconds between rockets. |
| `operational_timer` | Seconds it stays before it leaves (999: it stays). |
| `no_fire_timer` | How many of its decisions (one to two seconds apart) pass after it arrives before it may fire. |
| `max_passengers` | Soldiers it carries. |
| `smoke`, `extinguisher` | Smoke grenades it can pop; fire extinguishers. |
| `small_arms_kill` | Chance in 100 that a rifle or machine-gun hit destroys it outright (game: 25 for the Goliath, 0 for the rest; 100: every hit). |
| `crew_hit` | Chance in 100 that a rifle or machine-gun hit on a soft-skinned vehicle (armor 1) hits its crew, plus the shooter's soft-skin bonus (game: 25; 100: every hit). |

The game's vehicles and guns, by tag:

| Side | Vehicles and guns |
|---|---|
| Allied | `sherman`, `stuart`, `churchill`, `m10`, `m20`, `m5`, `greyHound`, `jeep`, `deuce`, `weasel`, `weaselBoxed`, `halfTrack`, `ambulance`, `howitzer`, `landMattress`, `bofor`, `m2hb`, `clownCar`, `priest` |
| Axis | `panzer4`, `panther`, `tiger`, `stug`, `flakPanzer`, `wespe`, `puma`, `sdkfz`, `sdkfz2`, `sdkfz2Boxed`, `sdkfz222`, `opel`, `kubel`, `benz`, `bike`, `horseCart`, `goliath`, `r35`, `nebel`, `flak30`, `flak38`, `germHowitzer`, `pak36`, `pak38`, `pak88`, `zb60`, `armoredCannon`, `brestCannon` |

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
| `unit` | Allied vehicle: `base`, `grunt`, `para` or `french`, the soldiers the game makes for its AI. Axis vehicle: any Axis [unit](#unit-art-unitsunit), made as the enemy's [waves](#the-enemys-waves-waves) make it. In `[vehicles.all]`, `base` fits both sides; another unit fits its own side, and the other side's vehicles keep the game's riders. |
| `count` | Riders as it arrives: a number, or `[min, max]` rolled each time. Unset, the game's count, which is none for a vehicle the game sends empty, such as a tank. The deuce and French Resistance car the player calls in are filled after arriving and keep the game's count. |
| `gibs` | Riders still aboard when the vehicle is destroyed die with it: this many in 100 are blown apart, the rest leave a body of their unit (25, as in the game's trucks). Needs `vehicle_guns`. |

Riders get out one at a time while the crew has an enemy soldier in sight; in Trench mode an Axis rider heads for the nearest trench. `count` never takes a seat from a player's soldier already riding. A vehicle that stops for infantry never drops riders: the Panzer IV, StuG and Tiger, and the Sd.Kfz. 222, Flakpanzer and Kubelwagen while their gun is manned. A faction's [vehicles](#numbers-glancing-blows-and-swaps) and [variants](#variants-vehicle_variants) take `dismounts` too. Needs `vehicles` in `qm_features`.

Game files: `includes/ai.lua` (`vehicleUpdate`, `spawnAxisTroops`), `includes/urb_engine.lua` (`createGrunt`, `createFrenchy`), `includes/trench.lua` (`getAxisDismountHomeTrench`).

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
| `QM.Vehicles.set(tag, keys)` | Sets `stats`, `scale`, `deflect`, `deflect_behind`, `swap` and `call_signs` for a vehicle, or for `"all"`, `"allied"` or `"axis"`; keys not given again stay. For one vehicle only: `wreck`, an image or image name, its [own wreck](#a-vehicles-own-wreck) (needs `vehicle_wrecks` in `qm_features`); `debris`, a list of images or names, its [own debris](#debris). `dismounts`: `{ unit = "grunt", count = { 4, 6 } }`, its [riders](#soldiers-who-ride-in-it-dismounts). `fixed_gun`: [a gun in the hull](#a-gun-fixed-in-the-hull-fixed_gun). `overlays`, `fires`, `muzzle`, `turrets`: [their Lua](#turrets-overlays-and-guns-qmvehicles). |
| `QM.Vehicles.swap(tag, to)` | What the game sends instead: a tag, `"none"`, `{ tag = weight }`, or `nil` to stop. |
| `QM.Vehicles.spawn(tag, x, y)` | Spawns one now through the game's function, with every mod's settings, at `x`, `y` if given. Returns the vehicle. |
| `QM.Vehicles.settle(vehicle)` | Moves a vehicle off buildings and other vehicles and, on a [map type](#map-types-map_types), onto a nearby road along the map, nearest spot first, back the way it came. Every vehicle the game brings in is settled, except the guns it puts on a spot of their own, which stay there: the naval gun in its bunker, the R35 turret on its Tobruk, the armoured train's cannon, and the Bofors and .50 the player puts down (`QM.Vehicles.fixed(vehicle)` is true for these). Returns whether it moved. |
| `QM.Vehicles.get(tag)`, `QM.Vehicles.deflect(vehicle)` | What is set for a tag; a vehicle's glancing-blow percents from the front and from behind. |
| `QM.Vehicles.variant(tag, id, keys)` | A [variant](#variants-vehicle_variants): `weight`, `name`, `images` (part to image or image name: `{ Body = "my_body", _husk = "my_husk" }`), `debris` (a list), `stats`, `scale`, `deflect`, `deflect_behind`, `call_signs`, `overlays`, `fires`, `muzzle`, `turrets`, `dismounts`, `fixed_gun`. Needs `vehicle_variants` in `qm_features`. |
| `QM.Vehicles.base(tag, weight)`, `QM.Vehicles.label(vehicle)` | How often the vehicle comes as itself among its variants (0 unless set); a vehicle's variant name. |
| `QM.Vehicles.roll(value)` | A number, or `{ min, max }` rolled. `QM.Vehicles.STATS` maps the numbers to game fields, `QM.Vehicles.SPAWN` holds each vehicle's spawn function. |

Every new vehicle also fires the `vehicle_spawned` [event](#game-events-qmevents). Needs `vehicles` in `qm_features`.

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

| Key | Meaning |
|---|---|
| `id` | Its name on this vehicle: letters, digits, `_` and `-`, not `body` or `turret`. |
| `parent` | `body` (the default), `turret`, or another turret's `id`. `turret` is the game's turret, or the second gun where there is one; on a [vehicle with no turret](#vehicles-vehicles), the body. List order does not matter. |
| `file` | An image file in the mod. Without one the turret has no picture: a hull gun, or a mount for other turrets. |
| `size` | `[width, height]` in game pixels. The file's size unless set. |
| `offset` | `[x, y]` game pixels from the parent's pivot to this turret's pivot, right and down as the parent's image lies in its file. The body's and the game turret's pivot is the vehicle's middle. `[0, 0]` unless set. |
| `pivot` | `[x, y]` game pixels from the middle of its image to the point it turns about. |
| `facing` | Degrees clockwise from the parent's front where it rests: `180` faces back. 0 unless set. |
| `aims` | `parent` (the default): points where its parent points. `target`: turns to its own target, and back to rest with none. |
| `arc` | `aims = "target"`: `[from, to]` degrees clockwise from rest it may turn within (`[-25, 25]` for a bow gun). A full circle unless set. |
| `turn_rate` | `aims = "target"`: degrees per second (120). |
| `range` | How near an enemy must be to be a target, in game pixels. The parent turret's unless set; 600 on the body or the game's turret. |
| `targets` | `any`, `soldiers` or `vehicles`. The parent turret's unless set; `any` on the body or the game's turret. |
| `layer` | `above_body`, `above_turret` or `top`, as for [overlays](#overlays-images-on-a-vehicle). The parent's unless set (`above_body` on the body, `above_turret` on the game's turret). A turret draws after its parent. |
| `when` | When its image shows: `always` (the default), `manned` (the vehicle's gunner is in) or `unmanned` (he is out), for a crewman in a hatch or a closed lid. When its gun fires is up to the gun's `crew`. |
| `gun` | A gun on it, with the keys below. |

The front of a turret's image is its bottom edge, as on the game's images. A turret that aims or has a gun takes the first target it can of: one given by [`QM.Vehicles.aim`](#turrets-overlays-and-guns-qmvehicles); its parent turret's, if it points with its parent; the vehicle's [`QM.AI`](#the-ai-hook-qmai) order; the vehicle's machine-gun target; the nearest enemy. A target must be within `range`, match `targets` and be inside `arc` (for a turret that points with its parent, inside its gun's `cone`).

| `gun` key | Meaning |
|---|---|
| `fires` | An `[[ordnance]]` id from the mod (a `thrown`, `rifle` or `launcher` one), or another mod's as `"<mod id>:<id>"`: each shot leaves as that round, as with a vehicle's [`fires`](#fires-ordnance-from-a-vehicles-gun). An unregistered id holds its fire. Without `fires`, a machine gun. |
| `damage` | A machine-gun hit on a soldier, in percent of the game's (100). |
| `burst` | `[min, max]` rounds per burst (`[3, 6]`; with `fires`, `[1, 1]`). |
| `interval` | Seconds between rounds in a burst (0.12). |
| `reload` | Seconds between bursts (1.5; with `fires`, 4). |
| `ammo` | Rounds for the battle. Unlimited unless set. |
| `muzzle` | `[x, y]` game pixels from the turret's pivot, as `offset`: where rounds leave. `[0, 0]` unless set. |
| `cone` | Degrees off its target it may point and still fire (10). |
| `sound` | A game sound's name, such as `fifty` or `mg34Sound`, or one the mod adds in [`assets/`](#replacing-art-and-sound-assets). The game's machine-gun sounds unless set. |
| `crew` | Whose place has to be manned for it to fire: `gunner` (the default), `driver`, `any` (either) or `none`. The game's Weasel and trucks have no gunner, so a gun on one needs another. Needs `vehicle_guns`. |
| `flame` | A [flamethrower](#a-flamethrower-flame) in place of a machine gun. Needs `vehicle_guns`. |

A gun fires while its vehicle is intact, its `crew` is in, and its `no_fire_timer` has run out. Machine-gun rounds work like the game's: sound by distance, a muzzle flash and spent case, the vehicle gets spotted, and the game's hit roll against the vehicle's `skill`, likelier up close. A hit on a soldier lands after the round's flight as the game's machine-gun hit, cover included, scaled by `damage`; a hit on a vehicle is the game's small-arms hit. Each round or shot sends the [event](#game-events-qmevents) `turret_fired(vehicle, turret_id, target)`.

`turrets` also goes on `[vehicles.all]`, `allied` and `axis`. The most specific entry that sets it gives a vehicle its whole list (a [variant's](#variants-vehicle_variants) over its vehicle's); `turrets = []` removes them. An enemy's turrets show once it is spotted, and fire either way. Aim and remaining ammo are not saved; without the mod, a save has the vehicle without them. `qm lint` reports a missing parent, turrets that sit on each other, and a repeated id. Needs `vehicle_turrets` in `qm_features`, with `vehicles` (and the ordnance's features for a gun with `fires`). The [`vehicle-turrets`](#starting-from-a-template) template has both examples.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/urb_engine.lua` (`delayUpdate`, `soldierHit2`, `vehicleHitBySmallArms`).

### A flamethrower: `flame`

```toml
# A flamethrower in the Churchill's hull, straight ahead, worked by the driver. ammo is its fuel.
[vehicles.churchill]
turrets = [
  { id = "flamer", offset = [0, 75], targets = "soldiers", gun = { crew = "driver", ammo = 250, flame = { range = 250 } } },
]
```

Each round is a puff of flame that sets soldiers in it alight, as the game's flamethrower does; a burst is 8 to 16 of them unless `burst` is set. It fires only when its target is within the flame. `flame = {}` takes every number as it is:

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

The vehicle fights as the game's StuG does: it stops, turns all of itself to its target and fires, as fast as its `pivot_speed` lets it. The turret's image is drawn pointing as the hull does; when the gun is drawn on the body, give the vehicle an empty turret image. It works on vehicles with a main gun in a turret: `sherman`, `stuart`, `churchill`, `m10`, `greyHound`, `panzer4`, `panther`, `tiger` and `puma`. [Turrets](#turrets-on-a-vehicle) of the mod's own still turn. A [variant](#variants-vehicle_variants) can set it, or put the gun back in the turret with `false`. Needs `vehicle_guns` in `qm_features`, with `vehicles`.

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
| `follows` | `body` (the default), `turret` (or the second gun where there is one), or `target`: it turns towards a target [`QM.AI`](#the-ai-hook-qmai) ordered within `range`, else what the vehicle last fired at, else the nearest enemy within `range`, and back to the front with none. |
| `range` | `target`: how near an enemy must be, in game pixels (600). |
| `turn_rate` | `target`: degrees per second (180). |
| `spin` | Degrees per second it spins, clockwise; negative the other way. |
| `layer` | `above_body` (the default: under the crew and turret), `above_turret` (under the gunner) or `top` (over every vehicle). |
| `when` | `always` (the default), `moving`, `stopped`, `firing`, `manned` (the gunner is in) or `unmanned`. |
| `gun` | `firing`: whose shots: `any` (the default), `main` or `coax` (the machine gun). |
| `flash` | `firing`: seconds it shows after each shot (0.15). |

The game draws vehicle images facing down the screen before turning them, so an overlay's front is its bottom edge. `overlays` also goes on `[vehicles.all]`, `allied` and `axis`; the most specific entry that sets it gives a vehicle its whole list (tag over side, [variant](#variants-vehicle_variants) over tag), and `overlays = []` removes them. An enemy's overlays show once it is spotted. A save opened without the mod draws the vehicle without them.

Each main-gun shot, hit or miss, sends the [event](#game-events-qmevents) `vehicle_fired(vehicle, target)`. Needs `vehicle_overlays` in `qm_features`, with `vehicles`; a mod that only listens for `vehicle_fired` lists `vehicle_shots`. The [`vehicle-overlays`](#starting-from-a-template) template has a working set.

Game files: `includes/drawFiles.lua` (`drawState0`), `includes/urb_engine.lua` (`vehicleMainGunExplo`, `vehicleTracer`).

## Fires: ordnance from a vehicle's gun

`fires` makes the main gun fire an ordnance instead of the game's shell, at the gun's target. The round's `scatter` and [guidance](#guided-rounds-guided) decide the hit, not the game's roll, and it does the ordnance's damage, [`vehicle_damage`](#against-vehicles) included. Placed guns such as the M5 and the Pak 38 are vehicles too:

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
| `muzzle` | `[x, y]` game pixels from the middle of the vehicle's image, right and down as it lies in its file: where the round leaves. It turns with the turret (the body on a vehicle without one). `[0, 0]` unless set. |

`fires` also goes on `[vehicles.all]`, `allied` and `axis`; the most specific entry wins (a [variant's](#variants-vehicle_variants) over its vehicle's). The machine guns stay the game's. Each shot still sends `vehicle_fired`. An id not registered when the gun fires leaves the shot to the game. Needs `vehicle_shots` in `qm_features`, with `vehicles` and the ordnance's features (`ordnance_tables`; `guided_ordnance` for a guided round). The [`vehicle-guns`](#starting-from-a-template) template has a guided missile and a rocket.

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
| `QM.Vehicles.overlays(vehicle)` | The overlays it is drawn with. |
| `QM.Vehicles.fires(vehicle)` | What its main gun fires: `{ id, mod, muzzle }`, or `nil` for the game's gun. |

Needs `vehicle_turrets`, `vehicle_overlays` or `vehicle_shots` in `qm_features` for what it uses, with `vehicles`.

---

# Vehicle wrecks and debris

A destroyed vehicle's wreck and the pieces it throws: `wreck` in `[vehicles]`, a faction vehicle's `husk` and `debris`, and `QM.Vehicles.set`. The Mod Engine draws first versions from a body image: [Make wreck](#making-a-wreck) and [Make debris](#making-debris).

**What they reach:** one vehicle's wreck (`wreck`, a faction's `husk`) and pieces (`debris`). A faction's pieces are the game's piece images, so they also fly wherever the game throws that vehicle's pieces ([Debris](#debris)).

**What they don't reach:** the explosion, which stays the game's.

**Modes.** Every [game mode](#game-modes).

## A vehicle's own wreck

A destroyed vehicle leaves the image `<tag>_husk`, with exceptions: the `churchill` leaves the `sherman_husk`, and the `howitzer`, `germHowitzer` and `landMattress` the `m5_husk`. The `goliath` leaves only debris. So replacing `sprites/churchill_husk.png` changes nothing in a battle.

`wreck` gives a vehicle its own wreck wherever the game leaves one:

```toml
[vehicles.m20]
wreck = "vehicles/m20/wreck.png"        # an image file in the mod
```

The image fills the box of the game's wreck for that vehicle. It takes one vehicle's tag, not `all`, `allied` or `axis`. A save keeps it; without the mod, the game's wreck is drawn. Needs `vehicle_wrecks` in `qm_features`, with `vehicles`. A faction's [`husk`](#vehicles-vehicles), and a [variant's](#variants-vehicle_variants), works the same way, the vehicles above included.

Game files: `main.lua` (`churchill_husk`, `sherman_husk`, `m5_husk`), `includes/urb_engine.lua` (`churchillExplo`, `landMattressExplo`, `goliathExplo`).

Template: [`events`](#starting-from-a-template).

## Debris

A wreck throws the images `<tag>_debris1` onward, and many vehicles throw other vehicles' pieces as well or instead: the `landMattress` the `m5`'s, the `germHowitzer` the `howitzer`'s, the `m20` the `greyHound`'s and `kubel`'s, the `nebel`, `zb60`, `flak38` and `m2hb` the `pak38`'s, and many a piece of the `opel`, `panzer4` or `sdkfz`. A faction's [`debris`](#vehicles-vehicles) replaces all of them for its vehicle, in turn, each sized like the first piece it replaces; a [variant's](#variants-vehicle_variants) does the same for the variant. From Lua, `debris` in `QM.Vehicles.set` (images or image names) replaces only the other vehicles' pieces, and an empty list restores the game's:

```lua
QM.Vehicles.set("m20", { debris = { "my_bit1", "my_bit2" } })
```

Name your own images there, not the game's: a game image is resized to the piece it stands in for, wherever the game shows it.

A faction's pieces are the game's `<tag>_debrisN` images, so they also fly wherever the game throws that vehicle's pieces: other vehicles' wrecks (many throw the `panzer4`'s), a destroyed radar base (the `jeep`'s) and an armoured train (the `stug`'s).

Game files: `includes/urb_engine.lua` (`landMattressExplo`, `nebelExplo`, `shermanExplo`), `includes/particlesSystem.lua` (`addParticle`, `radarBase`, `trainArmored`).

Lua: [`QM.Vehicles`](#vehicles-qmvehicles).

---

<!-- group: Battles and the Campaign -->

# Campaign maps and waves

Each Campaign battle's map (`[campaign]`), and the enemy sent at the squad (`[[waves]]`, `QM.Waves`). Both can be limited to part of the Campaign with [`where`](#where-in-the-campaign-where).

**What they reach:**
- Which builder or [map type](#map-types) makes each Campaign map, by step, sector and weight, with its own snow and images (`[campaign]`).
- Enemy soldiers and vehicles added to Classic waves by number or to Campaign battles by step and sector, or replacing the game's own, with a chance each time (`[[waves]]`).
- Soldiers and vehicles spawned from Lua in any battle (`QM.Waves.spawn`).

**What they don't reach:**
- Classic's map: [map types](#map-types) (`[map] types`).
- Special events' maps: each event builds its own.
- The time between Classic waves: a pattern patch ([Change a number in a game line](#change-a-number-in-a-game-line)).
- The player's reinforcements: [commander abilities](#commander-abilities) (`reinforce`) and `QM.Abilities.reinforce`.

**Modes.** `[campaign]` and entries with `where`: the Campaign. Entries with `wave`: every Classic mode but Trench mode, which has no waves ([Game modes](#game-modes)). Entries with neither: every Classic wave and Campaign battle. An entry with both goes by `wave` in Classic and `where` in the Campaign.

## Campaign maps: `[campaign]`

One of the game's 16 map builders makes each Campaign map, picked by step: the beach for the first battle, the swamp for steps 2 to 4, and so on (table below). `[campaign]` picks the builder for any steps or sectors, sets snow, and shows the mod's images while a map holds:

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
| `snow` | Every map's snow: `true`, `"patchy"` or `false` (below). Unset: the game's chance (about 1 in 7 `forest` maps, half the `ardenne` maps). |
| `maps` | The entries, with the keys below. |

| Entry key | Meaning |
|---|---|
| `where` | Where it holds: a [`where` block](#where-in-the-campaign-where). Every step without one. |
| `builder` | A builder (table below), or a [map type](#map-types-map_types)'s key (another mod's as `<mod id>:<key>`). |
| `weight` | How often it is picked against the other builders that hold at the step; 1 unless set. A sector's weight in `where` replaces it there, and `"always"` beats the others. |
| `snow` | Its map's snow: `true`, `"patchy"` or `false` (below). |
| `sprites` | A game image name and the image file shown in its place while the map holds, sized and placed as a [condition's `sprites`](#battle-conditions-conditions). The ground patches are `bg1` to `bg6`. |

**Snow.** The game lets snow fall only at steps 185 to 215 and under the `cold_day` [condition](#the-games-conditions), and draws snowy ground (`bgSnow`) at those steps, whatever the map. `snow` sets both, for the map it is given to:

- `true`: snowy ground and snow falling, at any step and in any mode, with no grass patches or mud (and so no mud to slow soldiers).
- `"patchy"`: the same, with the map's grass patches and mud left on the snow.
- `false`: no snow falling, and the plain ground (`bg`) where the step's would be snowy.

A map type's `background`, or a `sprites` entry for `bg`, is drawn over the snow's ground. From Lua: `QM.Maps.snow(player, value)` as a map is built.

**Which entry.** An Allied faction's entries come first, then each mod's in load order. Of the entries with a builder that hold at a step, one that is `"always"` there is taken (the last if several; `qm lint` warns), else one is drawn by weight. An entry without a builder adds its snow and images to whatever map the step gets. Snow comes from the taken entry, then a map type's own `snow`, then the last builder-less entry that sets it, then `[campaign]`, then the game's chance. With Shuffle Maps on, the game picks every map after the first; snow and builder-less images still apply.

**The first battle.** On another builder the first battle plays like any other: no landing, the squad at the start line, the Germans and replacements arriving as elsewhere, no Hardcore D-Day. A faction's [`[intro]`](#the-opening-intro) date and unit show on black for three seconds, then fade. The map is chosen before either side deploys. A new profile's first field, built before mods load, is rebuilt by the entry's builder. The beach at a later step has no landing either. The rest still follows the step: the sector's name, the Germans' gear, which conditions can be drawn. Only the `roer` builder has the Roer's river, bridges and wading, wherever it is taken.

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

**How the game builds it.** As a battle starts, the game runs the sector's builder, then rolls for anti-tank guns: Pak 38s, Pak 88s and ZB-60s, and Pak 36s from step 6. Builders read the step only to spot the first battle (the landing) and the Roer's steps, so every step of a sector builds the same way, and so do two sectors sharing a builder. The battle's [conditions](#battle-conditions-conditions) may first lengthen the map or make it night. Enemy soldiers, guns and vehicles, mines and unfound crates stay hidden until spotted. The Mod Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) builds any sector this way, with your entries.

Game files: `includes/mapBuild.lua` (`generateBiome`, `createForest`, `createArdenne`), `includes/urb_engine.lua` (`mapReset`), `includes/bcChecks.lua` (`menu_goButton`, `affectMap`).

Lua: `QM.Campaign.builder()` gives the battle's builder or map type (`nil` when the game chose), `QM.Campaign.beach()` whether it starts with the landing, and the `map_built` [event](#game-events-qmevents) comes as a Campaign map is built.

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

The game checks the step against fixed numbers in about 380 places: which sector it is, the Germans' gear and vehicles, events, ribbons, snow, the map built. On a war of another length each of those checks reads the step of the game's war that this step stands for, spread evenly from step 1 to the last. In a 200-step war, step 100 stands for step 166, so the squad meets the game's content at the same points of the war, only sooner. Details:

- A check for one exact step, such as leaving the beach at step 2, holds once: at the first step that stands for it.
- Each sector's ribbon comes as the war reaches the sector. The game gives it for the battle that brings the war to the sector's first step or past it (the last one at step 300). A battle won gives one ribbon at most: where a shorter war passes two sectors at once, the second comes at the next battle won.
- A war under 19 steps never reaches some sectors; `qm lint` warns.
- The top bar's count through the sector, the debrief's sector, `sectors` in a [`where` block](#where-in-the-campaign-where) and the snowy ground go by the step it stands for. `steps` in a `where` block are this war's own.
- What compares steps with days stays this war's own: how many days ahead the squad is, and the step held to at most eleven ahead of the day. A war whose `days` is more than ten under its `length` can't be won; `qm lint` warns.

An Allied faction's `[campaign]` comes first, then each mod's in load order; the last that sets a key wins. Nothing changes outside the Campaign. Needs `campaign_length` in `qm_features`, as well as `campaign_maps` for `[campaign]`.

Lua: `QM.Campaign.length()` and `QM.Campaign.days()` give the war's end. `QM.Campaign.setLength(mod_id, length, days)` sets them from a mod's own code, for an option say, after the tables; `QM.Campaign.setLength(mod_id)` takes them back. A save keeps its step, not the length: a war that changes length halfway moves what its steps stand for, so offer the choice for a new war. `QM.Campaign.vanillaStep(step)` gives the step of the game's war that a step stands for (the step now if left out), and `QM.Campaign.stepOf(vanilla_step)` the first step that stands for one.

```lua
-- A short war as the player's option (a checkbox short_war in config.toml).
local s = QM.settings and QM.settings.example_mod
if s and s.short_war then
  QM.Campaign.setLength("example_mod", 120)
end
```

Template: [`campaign-maps`](#starting-from-a-template).

## The enemy's waves: `[[waves]]`

In Classic the game sends a wave about every minute, bigger and with more vehicles as waves go on. A Campaign battle starts with 30 soldiers spread over the map (45 in an assault), topped up when it is fought again; in the Magdeburg Corridor more may join them in the houses. `[[waves]]` adds soldiers of any enemy unit, and enemy vehicles, by wave in Classic and by [`where`](#where-in-the-campaign-where) in the Campaign, or replaces the game's own:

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
| `where` | The Campaign: a [`where` block](#where-in-the-campaign-where). For entries with both or neither, see Modes above. |
| `units` | Soldiers: `unit` (table below), `count` (a number, or `[min, max]` drawn each time; 1 unless set), `class` (`gunner` with the game's machine gun, `sniper` with its scoped rifle) and `weapon` (a weapon tag, in place of the game's). |
| `vehicles` | Vehicles: `tag` (an enemy vehicle, as in [`[vehicles]`](#vehicle-numbers-vehicles)) and `count` (1 unless set). They arrive as the game's do, from the far end. |
| `mode` | `add` (the default), or `replace`: the game's soldiers are left out when the entry has `units`, its vehicles when it has `vehicles` (limits below). |
| `chance` | The chance in 100 that it comes, each wave or battle it holds in (100). |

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

Each soldier starts as a plain one with the step's or wave's skill, health and gear, then the game's own function makes him the unit, so an SS soldier has the SS's health, morale and guns. In the Magdeburg Corridor (steps 300 to 319) the game then makes every German on the map Volkssturm as the battle starts, with half the health and morale, whatever his unit (not under the `hard_case` condition). A faction's art for the unit applies.

**Classic.** Every entry that holds at a wave comes, by its `chance`, where the game sends that wave. `replace` drops the wave's regular soldiers and its main vehicle roll; the game's rarer extras still come (special squads, placed guns, the combined force sent against a big squad).

**The Campaign.** The entries that hold come as a battle starts. When it is fought again after a retreat, each entry that came is topped up to its count; a loaded save knows which came. `replace` with `units` drops the game's 30 (or 45) soldiers. Its vehicles there come from the map (anti-tank guns) and the battle's conditions (tanks), and `replace` removes neither, nor the other enemies conditions send (Brandenburgers, a Luftwaffe squad), nor those who join in the Magdeburg Corridor's houses. An entry with only `vehicles` leaves nothing out there.

**Factions.** An Axis faction can have `[[waves]]`, as can a two-sided file (at its top level or in the German side's block); its entries come before the mods'. Needs `wave_tables` in `qm_features`: QuarterMaster adds the hooks that leave the game's own out only for a mod that lists it.

Game files: `includes/mnb2.lua` (`spawnMNB2Wave`), `includes/urb_engine.lua` (`resetEnemies`, `replenishEnemies`), `includes/ai.lua` (`spawnAxisTroops`, `officify`, `createSS`).

Lua: [`QM.Waves`](#the-enemys-waves-qmwaves).

Template: [`waves`](#starting-from-a-template).

## The enemy's waves: `QM.Waves`

Enemy soldiers of any unit, made the game's way, and [`[[waves]]`](#the-enemys-waves-waves) entries, sent at any time:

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
| `QM.Waves.spawn(entry[, x, y])` | An entry's `units` and `vehicles`, counts drawn as in `[[waves]]`: within 60 pixels of x, y if given, else where the game sends the enemy (the next Classic wave's place, or across a Campaign map). Returns the soldiers and the vehicles. |
| `QM.Waves.spawn_at(entry, spot[, top[, most]])` | The same, each soldier and vehicle at the `x, y` that `spot()` returns. With `top`, only up to the entry's counts, less those of it still alive; `most` caps the lot. |
| `QM.Waves.matching([wave])` | Every mod's and faction's entries that hold at a Classic wave, or, with none, in the Campaign battle now. |
| `QM.Waves.list()` | Every entry. |
| `QM.Waves.UNITS` | Each unit and the tag the game gives its soldiers. |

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
| `icon` | Briefing image: an image file or a game image's name. A file is drawn at the game's icon size (76 by 76) whatever its resolution. Without one, a new condition shows the game's first condition's icon. |
| `weight` | Draw weight; a game condition's is 1. 0: never drawn. |
| `remove` | `true` on a game condition: never drawn. |
| `like` | Game conditions whose effects it also has, by name or number (`"rainy_day"` or `["rainy_day", 5]`): wherever the game checks for one, the answer is yes. |
| `buffs` | `allied`, `axis` or `both`: a [buff](#buffs-buffs) (a name or a table of numbers) every soldier of that side holds while the condition holds. |
| `vehicle_swap` | Vehicle tag: what the game sends instead while the condition holds, as a [vehicle's `swap`](#vehicle-numbers-vehicles) (a tag, `"none"` or weights). |
| `loot` | `[{ item, count, at }]`: loot laid at battle start, by loot name (`loot_panzerFaust`), until picked up. Laid once per draw: a mission retried after a retreat gets no new loot. |
| `ordnance` | `[{ id, count, at }]`: called in at battle start. An [`[[ordnance]]`](#ordnance-ordnance-and-explosions) of kind `artillery`, `airstrike` or `drop`, a [drone](#drones-loiter) (`loiter`), an [aircraft that lands](#aircraft-that-land-lands) (`lands`) or a [guided](#guided-rounds-guided) round (fired in from its side's screen edge). Your mod's by id, another's by full id. Repeats and sides: [below](#call-ins-through-the-battle). |
| `place` | Objects put on the map at battle start, as a [`place` list](#objects-on-the-map-map-and-place), such as wire at the front. Needs `placed_objects`. |
| `objective` | A task for double experience or none ([Objectives](#objectives-what-the-squad-has-to-do)). Needs `objectives`. |
| `not_with` | Conditions never drawn with this one: the game's by name (`["rainy_day"]`), this file's by key, another mod's as `"<mod id>:<key>"`. Either naming the other is enough. An `"always"` condition is drawn anyway. |
| `sprites` | Game images, each replaced by a file while the condition holds ([below](#images-while-it-holds-sprites)). |
| `where` | Where in the Campaign it is drawn, by step and sector ([`where` block](#where-in-the-campaign-where)). A sector's weight there replaces `weight`; `"always"` draws it in every battle there, ahead of the rest. |

`at` is an area, with a random spot in it each time: `start` (the start line; loot's default), `front` (around the front line), `enemy` (the far half of the map; ordnance's default), `anywhere`, `squad` (around a living soldier of the side fired on, else `front`) or `line` (along the front line). For anything else, handle the `condition_start` [event](#game-events-qmevents) in Lua.

In Lua a new condition is `<mod id>:<key>`. Its number is fixed, so saves keep it; with the mod gone, a save's drawn condition is replaced by a random game condition. Needs `conditions` in `qm_features`. Some keys need more: `ordnance` needs `ordnance`; an icon file, `icon_files`; `sprites`, `condition_sprites`; `where`, `campaign_where`; `every`, `first`, `times`, `by`, `squad` or `line`, `condition_call_ins`; `bc_mods`, `darkness` or `blocks`, `condition_keys`.

Game files: `includes/bcChecks.lua` (`setNewBc`, `affectBc`, `checkBc`, `bcReset`), `includes/drawFiles.lua` (`drawState1`), `includes/localisation.lua` (`conditionTitle_1`, `conditionText_1`), `main.lua` (`cond1`).

Lua: [`QM.Conditions`](#battle-conditions-qmconditions). Template: [`faction-fire-support`](#starting-from-a-template).

### Call-ins through the battle

An `ordnance` entry also takes:

| Key | Meaning |
|---|---|
| `every` | Seconds between call-ins (5 or more), or `[min, max]` for a random wait. Unset: once, at battle start. |
| `first` | Seconds before the first. Unset: one `every` wait; 0: at battle start. |
| `times` | The most times it comes. Unset: all battle. |
| `by` | `"allied"` (the default) or `"axis"`. Axis air strikes fly as the game's Stuka, with its sound and the soldiers' warning, and Axis drops as its Ju 52; `squad` then means around an Allied soldier. |

Each call-in brings `count`, each on its own spot; they stop when the battle ends. Its explosions carry the ordnance id (`qmOrdnance`); a barrage's, an air strike's and a downed landing aircraft's also carry the side (`qmSide`). [`ordnance_fired`](#game-events-qmevents) gets the side as a third argument. Needs `condition_call_ins` in `qm_features`.

Game files: `includes/urb_engine.lua` (`stukaStrafe`, `addPlane`).

### Images while it holds: `sprites`

`sprites` maps game images, by global name, to files drawn in their place while the condition holds, at the replaced image's size whatever their resolution. A table sets a size (`size`, `scale` or `like`, see [Image resolution and size](#image-resolution-and-size)) or placement (`offset`, `draw_size`, `rotate`, `flip`, see [Lining an image up](#lining-an-image-up)):

```toml
[conditions.moonlight]
title = "MOONLIGHT"
text = "A full moon over the field."
like = "night_op"                       # the game's night...
sprites = { nightSky = { file = "art/moonlight.png", offset = [0, -4] } }   # ...lit by the moon
```

The images show from the draw until the next, and come back with a loaded save. If two drawn conditions set one image, the later wins. A game condition changed by name takes `sprites` too, as well as `vehicle_swap`, `loot` and `ordnance`.

The game draws weather only while it is on: clouds (`cloud1` to `cloud4`) under Heavy Clouds, rain (`rain1` to `rain16`) under Rainy Day, `nightSky` at night. To replace them, make the condition `like` one of those or turn the weather on with [`bc_mods`](#game-numbers-darkness-and-blocks) (`dark_clouds`, `rain`, `night`). `qm lint` warns about an image name the game lacks and lists the nearest. Needs `condition_sprites` in `qm_features`.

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
| `blocks` | Call-ins refused: `artillery`, `airstrike`, `spotter`, `supply` or `armour`. A list is the Allies'; a table gives `allied`, `axis` and `both` lists. |

**Numbers.** When the conditions are drawn, the game adds up its three conditions' numbers and each `bc_mods` is added on top, once: restarting the battle or loading a save adds nothing. Most are read at battle start, and some are used up then (a morale gift, guns on the map); the rest work all battle. A flag is set, not added, so `night = 0` turns off another condition's night. "Germans" means the Axis side, whatever faction holds it. `supply`, `titan` and `tiger_fight` do nothing in the Campaign's first battle.

| Name | What it does |
|---|---|
| `allies_speed`, `axis_speed` | Added to move speed (85 for most soldiers, less weapon bulk). For the Allies, only the player's soldiers. |
| `allies_detect`, `axis_detect` | Percent more sight range. |
| `allies_jam`, `axis_jam` | Percent more jam chance. |
| `allies_burst_length`, `axis_burst_length` | Percent more rounds per burst, for weapons with a burst bonus. |
| `allies_surprised`, `axis_surprised` | Percent slower reactions. |
| `allies_morale_regen` | Added to the 24% chance an Allied soldier under 50 morale regains a point at each check. |
| `allies_morale_buff` | Added to Allied morale at battle start. |
| `allies_max_health`, `axis_max_health` | Added to maximum health at battle start, and health is refilled to it. |
| `allies_hp_bonus` | Added to Allied health at battle start. |
| `axis_skill` | Added to German skill at battle start. |
| `axis_troop_bonus` | Added to how many Germans the battle keeps on the field (30, or 45 in a full assault). |
| `allies_no_air`, `axis_no_air` | Percent chance that side's air call is cancelled (100: always). |
| `axis_air_repeat` | Percent chance a German air attack comes again. Above 0, a Luftwaffe squad also joins. |
| `axis_no_gear` | Percent chance a new German soldier has no special gear. |
| `allies_traverse`, `axis_traverse` | Each second, a chance of this times 3 in 1000 that a vehicle of that side crosses the field. |
| `arty` | Each second, a chance of this in 240 of a German barrage somewhere on the field. |
| `spawn_fj` | Percent chance a German death brings a paratrooper drop at the Allied front. Above 0, a drop zone may also be placed on the map. |
| `spawn_jagers` | Percent chance a German death brings 4 to 8 Jager behind the Allied front (in the Campaign, no more than are left from earlier battles). |
| `spawn_haltrack_on_death` | Percent chance a German death brings a German halftrack. |
| `gravy` | Percent chance a German death brings an Allied Weasel. |
| `partisan` | Percent chance partisans join when an Allied soldier spots an enemy. |
| `replacement` | Dead squad members replaced by a recruit at the start line. |
| `field_increase` | Percent longer map. |
| `team_cap` | Win with at least this many in the squad for double experience. Above 0, morale losses are doubled. |
| `time_cap` | Win within this many seconds for double experience, else none. |
| `xp_gift` | Experience given at battle start. |
| `extra_item` | More items in supply drops and crates, plus one free supply drop. |
| `voluntold` | This many of the first soldiers start with 5 less morale and a little experience. |
| `master_sniper` | This many Germans at the start become elite snipers. |
| `spear_tip` | This many more Germans, in one group. |
| `rear_gear` | This many fewer Germans at the start. |
| `pak88`, `pak36` | This many 88 or Pak 36 guns on the map. |
| `pak40` | This many Pak 38 guns (`pak38`); the game's text calls them Pak 38/40. |
| `jeep`, `stuart` | This many Allied jeeps or Stuarts. |
| `mine` | This many minefields. |
| `uxo` | This many unexploded shells, with craters. |
| `fort` | Sandbag walls added (above 0) or removed (below 0). |
| `flag_all_enemies` | German vehicles marked for 30 seconds per point; spotter planes fly over. |

The rest are flags, `1` (on) or `0` (off):

| Name | What it does |
|---|---|
| `night` | Dark; half sight range (not with the IR StG 44); muzzle flashes mark shooters only briefly; no German counter-attacks. |
| `rain` | Rain particles and sound; small fires may go out. |
| `dark_clouds` | Clouds over the field; thunder if it also rains. |
| `blind` | The briefing hides the battle conditions. |
| `assault` | A full assault: 45 Germans near the end line, Allied paratroopers alongside. |
| `last_stand` | The Germans hold near the end line. |
| `brandies` | Six Brandenburg soldiers in place of the battle's other Germans. |
| `escort` | A new lieutenant to keep alive: double experience, else none. |
| `link` | Link up within 5 minutes: double experience, else none. |
| `supply` | Carry the supply crate: double experience, else none. |
| `titan` | A howitzer duel, two on each side. |
| `tiger_fight` | A Tiger, then a Sherman platoon. |
| `tank_hunter` | Each time an Allied vehicle fires, a 2% chance of a German tank-hunter crew. |
| `maverick` | Three free Allied planes. |
| `standard` | Allied soldiers with captured German weapons or training Springfields get the M1 (gunners the BAR). |
| `start_boys` | A Boys anti-tank rifle at the start. |
| `start_gun_crate` | A gun crate at the start. |
| `wire_cutter` | Allied soldiers carry wire cutters. |

**Darkness** draws the game's night at that strength, fire light included, and nothing more; the night's rules need `bc_mods = { night = 1 }`. With both, `darkness` sets how dark the night looks, and 0 hides it. If two conditions set it, the darker wins.

**Blocks** refuse a call-in as the game refuses an air strike under its own conditions: it doesn't come, and the player gets the game's message ("Artillery cancelled due to battle conditions!!" or the like) and sound. A refused ability button keeps its charge and cooldown. What each kind covers:

| Kind | Allies | Axis |
|---|---|---|
| `artillery` | Mortar, artillery, smoke, white phosphorus and airburst barrages, from abilities and the radioman's calls | German barrages: counter-attack shelling, the Barrage condition's, kill zones and flare calls |
| `airstrike` | Strafing runs, bombing, B-17s, P-38s, P-47s, airborne drops and air support | Strafing runs, Stukas, paratrooper drops, propaganda leaflets and the Me 262 |
| `spotter` | The spotter plane | The German spotter plane |
| `supply` | Supply drops | (nothing: the Germans have none) |
| `armour` | Abilities that bring a fighting vehicle | The German radioman's calls for help: vehicles mostly, from motorbikes to tanks |

A mod's [ordnance](#ordnance-ordnance-and-explosions) is refused by kind: `artillery` and `mortar` as `artillery`; `airstrike`, `loiter` and `lands` as `airstrike`; `drop` as `supply`. Guided rounds are never refused. A mod ability that brings a vehicle counts as `armour`.

Each needs `condition_keys` in `qm_features`, and works only in the Campaign.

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

Game files: `includes/bcChecks.lua` (`affectBc`), `includes/localisation.lua` (`conditionTitle_1` to `conditionTitle_74`).

## Battle conditions: `QM.Conditions`

The same [conditions](#battle-conditions-conditions) from Lua, plus `on_start = function()`, run as the battle starts:

```lua
QM.Conditions.define("example_mod:fog", { title = "FOG OF WAR",
  text = "Thick fog: nobody sees far.", like = { "heavy_clouds" }, weight = 2 })

QM.Events.on("condition_start", function(id)
  if id == "example_mod:fog" then print("[Example Mod] the fog rolls in") end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Conditions.define(id, keys)` | A new condition with `[conditions]` keys and `on_start`. Here `icon` is an image's name, `sprites` names images (`{ image = img, scale = 2 }` for a size or placement), and `ordnance` ids are full ids. Returns its number. |
| `QM.Conditions.change(condition, keys)` | Changes a game condition, by name or number (1 to 74); `remove = true` stops it being drawn. |
| `QM.Conditions.get(condition)` | A copy of its keys as they stand, mods' and factions' changes included, or `nil` if unknown. Edit the copy and pass it to `change` (`define` for a mod's own), for instance to scale each sector's weight in its `where`. |
| `QM.Conditions.drawn()` | The drawn conditions: a list of `{ id, number }`. |
| `QM.Conditions.holds(condition)` | Whether one is drawn now. `QM.Conditions.GAME` lists the game's by number. |
| `QM.Conditions.refuses(kind, side)` | The drawn condition that [blocks](#game-numbers-darkness-and-blocks) `kind` for `side` (`"allied"` unless given) now, or `false`. |
| `QM.Conditions.place(at, by)` | x and y of a random spot in an `at` area; `by` (`"allied"` or `"axis"`) says whose fire it is, for `squad`. |

At battle start, `condition_start` is sent once per drawn condition, with its id and number. Needs `conditions` in `qm_features`.

---

# Objectives

A task a [battle condition](#battle-conditions) sets for its battle: `objective` in `[conditions]`, or `QM.Objectives` from Lua.

**What they reach:** seven kinds of task (`kind`), each with its own target, time limit and reward: the battle's experience times `reward` when met, times `fail` when not.

**What they don't reach:** rewards other than the battle's experience; handle [`objective_met`](#game-events-qmevents) for those.

**Modes.** A condition's objective comes only in the Campaign. `QM.Objectives.begin` works in any battle of every [game mode](#game-modes), but only a won Campaign battle changes the experience; elsewhere an objective just shows its lines and sends its events.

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
objective = { kind = "escort", from = "front", target = "start", name = "the wounded", minutes = 10 }

[conditions.hold_the_corner]
title = "HOLD THE CORNER"
text = "Hold the crossing for three minutes with no enemy in it."
objective = { kind = "hold", target = { object = "sandBags", at = "front" }, seconds = 180, radius = 200, reward = 1.5 }
```

| Key | Meaning |
|---|---|
| `kind` | What it asks (table below). |
| `target` | Where: a place (`front`, `enemy`, `anywhere`, `start` or `line`), `[x, y]`, or an object put down as the marker: a [`place` entry](#objects-on-the-map-map-and-place) with one object (`object`, `image`, `at` and the rest; `at` is `front` unless set). Unset: a random spot in `enemy`, except for `timer` and `carry`. |
| `radius` | How near counts: 150 unless set. |
| `minutes` | Time limit from when the objective begins (battle start, for a condition's). Running out fails it. |
| `seconds` | `hold`: total time held (60 unless set). `clear`: time clear without a break (10 unless set). |
| `reward` | Multiplies the battle's experience when met: 2 unless set. |
| `fail` | Multiplies it when not met: 0 (no experience at all) unless set. |
| `text` | A line on screen when it begins. |
| `met_text`, `failed_text` | Lines on screen when met or failed. Unset: "Objective met: " or "Objective failed: " and the condition's title. |
| `from` | `carry`: where the crate lies. `escort`: where the escort starts. A place or `[x, y]`; `start` unless set. |
| `unit`, `vehicle`, `name` | `escort`: a soldier of one of the player's side's units (`base` unless set), named `name`, or a vehicle the game spawns, by tag (`deuce`, `ambulance` ...). |

| Kind | Met when | Failed when | Uses |
|---|---|---|---|
| `reach` | A squad soldier is within the radius of the target. | The minutes run out, or the battle ends first. | `target` |
| `hold` | The squad is at the target with no enemy there, for `seconds` in total. | As `reach`. | `target`, `seconds` |
| `destroy` | The target object is blown up, or its building brought down. | As `reach`. | `target`: a standing object, not a flat one |
| `timer` | The battle is won within the minutes. | The minutes run out. | `minutes` |
| `carry` | A soldier carrying the game's supply crate reaches the target; with no target, the battle is won with the crate carried. The crate drops when its carrier goes down. | As `reach`. | `from`, `target` |
| `escort` | The escort reaches the target, moved by the game's own orders and never more than 100 ahead of the squad's front. | It dies (or the vehicle is destroyed), or as `reach`. | `from`, `target` |
| `clear` | No enemy is within the radius of the target for `seconds` without a break. | As `reach`. | `target`, `seconds` |

Each objective in a battle multiplies the experience, and a battle loaded from a save carries on with them. The game's own objective conditions work as before.

Needs `objectives` in `qm_features`: QuarterMaster adds the experience hook only for a mod that lists it.

Game files: `includes/urb_engine.lua` (`postMissionAdmin`, `createLT`, `alliedFrontLine`), `includes/particlesSystem.lua` (`createLootByName`), `includes/bcChecks.lua` (`menu_goButton`).

Lua: [`QM.Objectives`](#objectives-qmobjectives), and the events `objective_met` and `objective_failed`. Template: [`objectives`](#starting-from-a-template).

## Objectives: `QM.Objectives`

Begin an [objective](#objectives-what-the-squad-has-to-do) from Lua at any point in a battle, or meet and fail kinds your mod checks itself:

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
| `QM.Objectives.begin(def, id)` | An objective until the battle ends: `def` takes the keys of `objective`, plus `title` for its lines. The same id begun again in one battle carries on with the first. Returns its state. |
| `QM.Objectives.complete(id)`, `QM.Objectives.fail(id)` | Met or failed now. |
| `QM.Objectives.get(id)` | Its state: `kind`, `state` (`"active"`, `"met"` or `"failed"`), `x`, `y`, `r` and `held` (seconds held or clear). |
| `QM.Objectives.list()` | Every objective of the battle. |

The states are kept in the save. Needs `objectives` in `qm_features`.

---

<!-- group: The battle map -->

# Map types

Battle maps built from the game's own pieces, for Classic or a Campaign battle: `[map_types]` in `qm.toml`, `QM.Maps` from Lua.

**What they reach:**
- A map's length, ground, background, snow, roads, buildings in rows or city blocks, high-ground rooftops, trees and objects.
- Classic's map, drawn by weight from map types and the game's field (`[map] types`).
- A Campaign battle's map, through a [`[campaign]`](#campaign-maps-campaign) entry naming the type as its builder.

**What they don't reach:**
- Pieces the game doesn't have: new images go on [map objects](#map-objects), walls and cover on [structures](#structures).
- Changing the game's own builders (the beach, the hedgerows, the towns).
- The special events' maps.

**Modes.** All of Classic except the special events, and Campaign battles whose entry names one ([Game modes](#game-modes)). Trench mode, and the trench event that plays as it, digs its five trenches into the map type, which is at least 12600 long there (from QuarterMaster 3.1.0), so the last trench can be reached.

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

| Key | Meaning |
|---|---|
| `name` | Shown in the Mod Engine and messages; the key unless set. |
| `length` | 3000 to 65535 (the game's maps are 12600); the battle's own unless set. In the Campaign, battle conditions that lengthen or shorten the field still apply. |
| `height` | 720 (the game's) to 65535. The type's roads, buildings, ground, objects and groups fill the whole height, and `QM.Maps.size()` reports it. With `tall_maps` in `qm_features` the battle uses all of it ([Taller maps](#taller-maps)); without, the camera, the interface and the soldiers' moves stay in the top 720. Counts per length (`density`, and the most trees, rocks and the rest a map holds) are for a strip 720 high, so a taller map gets more in proportion. |
| `start` | One of the game's Campaign [builders](#campaign-maps-campaign), run first for what only it lays (the `roer` river and its bridges, the `beach` landing); the type's pieces go on top. In the Campaign it also sets the map sounds (`ruined`'s without it). Unless set, the map starts empty. |
| `background` | `bg`, `mudBg`, `bgSnow`, `bgCologne`, `bgMagdeburg`, `bgBrest` or `bgBrestActual`; the battle's own unless set. |
| `snow` | `true`, `"patchy"` or `false`, as in [`[campaign]`](#campaign-maps-campaign); the battle's own unless set. A Campaign entry's `snow` wins. |
| `sprites` | Images shown while it is the map, as in a [condition's `sprites`](#battle-conditions-conditions): `cobbleRoad = "art/stone_road.png"` restyles its streets. |
| `ground` | `{ spots, mud, leaves, flowers, plants }`: how many ground patches (50 unless set), mud pools, leaves, flowers and plants. |
| `roads` | Roads down the map, each `{ kind, count, from, to }`: `dirt` (default), `cobble` or `rail` (a railway, which vehicles keep off), how many (1), and the stretch they go in (700 to 300 short of the end unless set), at least 300 apart. `along = true` runs them along the map (below). |
| `buildings` | One kind of building, or a mix, per entry (below). |
| `rooftops` | Roof spots that hold the high ground (below). |
| `trees`, `rocks`, `hedges` | How many to scatter around the buildings. |
| `objects` | [`place`](#objects-on-the-map-map-and-place) entries without `at`, `spread`, `line` or `where`, plus `on_roads` (below). |

Game files: `includes/urb_engine.lua` (`mapReset`), `includes/mapBuild.lua` (`createMNB2Map`, `generateBiome`, `createMud`), `includes/bcChecks.lua` (`affectBc`).

### Buildings on a map type

| `buildings` key | Meaning |
|---|---|
| `object` | A building below, or a list to pick from for each place (a name listed twice comes up twice as often). In `blocks` the largest sets the grid, and each building is centred in its place, set toward the street. |
| `count` | 1 unless set. |
| `layout` | `scatter` (default): anywhere in the stretch, `gap` apart. `rows`: side by side along the `rows` heights, `gap` plus 0 to 40 apart. `blocks`: columns of city blocks at the `rows` heights, with a street between columns. |
| `from`, `to` | The stretch: 700 to 300 short of the end unless set. |
| `gap` | Room between buildings: 60 unless set. Roads keep at most 60 clear, so buildings can still line a road. In `blocks` it is the room between a section's columns, and other buildings keep at most 10 clear: `gap = 0` with `rows` one building's length apart builds them wall to wall. |
| `rows` | Row heights (the map is 720 high). `rows`: 180 and 540. `blocks`: as many as fit, centred. |
| `street` | `blocks`: the road between columns, `cobble` (default), `dirt` or `none`. |
| `street_width` | `blocks`: room between columns, 160 unless set (80 with no street); at least 120 with a street. |
| `cross_streets` | `blocks`: `true` adds streets along the map between rows of blocks, so the streets cross. |
| `section` | `blocks`: how many columns stand side by side, `gap` apart, before the next street: 1 unless set. |
| `vacant` | The chance in 100 that a place is left an empty lot of bare ground, dirt and pebbles: 0 unless set. |

All have a roof, so a rooftop, except `ruins` and `ruinedTower`.

| Building | Floors, width by length |
|---|---|
| `smallHouse`, `workshop` | 260 by 180 |
| `tinyHouse` | 140 by 140 |
| `bigHouse` | 280 by 260 |
| `farmHouse` | 440 by 440, turned at random |
| `barn` | 330 by 330, turned at random |
| `manor` | 440 by 660 |
| `church` | 870 by 300 |
| `tent` | 130 by 130 |
| `woodBunker` | 70 by 180 |
| `concreteBunker` | 100 by 180 |
| `germanBuilding` | 320 by 490 |
| `mediumGermanBuilding` | 430 by 430, turned at random |
| `cityBlock` | 585 by 585, turned at random |
| `boxCar` | 90 by 300 |
| `magdeburgHouse` | 240 by 200 |
| `ruins` | 240 by 240 |
| `ruinedTower` | 200 by 200 |

**Where they go.** Roads first, then each entry in turn, clear of roads and earlier buildings. A building with no room is left out; the check warns of it. The same battle seed gives the same roads, buildings and rooftops; the Mod Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) draws the map for any seed.

**Doors onto the street.** A building whose [structure profile](#structures-structurestoml) has `door`, `closed_door` or `opening` zones turns half round (or a quarter, when square) so a door faces a street (a road within 400 straight out), else an alley (the next building within 200); it stays put when no turn does better. Its cover, rooftop and zones turn with it.

Game files: `includes/mapBuild.lua` (`createSmallHouse`, `createChurch`, `createBarn`, `createCityBlock`).

### Roads and streets

A road with `along = true` runs left to right from `from` to `to` (the whole map unless set), at the `rows` heights or at random heights at least 200 apart; `count` is one per `rows` height (else 1) unless set. It is the game's road image turned, end to end, at least 1186 long. Buildings keep off it, and it crosses the roads down the map.

A street between blocks runs on to meet a road along the map at its height that ends or starts within 600 of it, when nothing is built between, so a high street and the blocks' streets make one road. To end a street before the map's end, put a road down the map where it stops (`from` and `to` both 80 short of its end), so it turns off the map. A town centre with a high street:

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

`section = 1` with `cross_streets` gives a crossing at every block, a larger `section` longer blocks, and scattered `ruins` with `vacant` the edge of town. `QM.Maps.crossings()` and `QM.Maps.lots()` list the crossings and empty lots.

Game files: `includes/urb_engine.lua` (`roadClear`), `includes/drawFiles.lua` (`drawState0`).

### Objects on a map type

Each object needs its whole image clear of buildings and other objects. Street things go on a road about one time in three: vehicles and carts (`car`, `civilianTruck`, `tanker`, `cart`, `bigCart`) along it, roadblocks (`sandBags`, `barricade`, `barrelWall`, `barbWire`, `entanglement`) across it, and `crate`, `barrel`, `ammoCrate`, `wheelBarrow`, `obstacle`, `dragonTooth`, `rubble` and `prop` as they fall. The rest keep off roads. `on_roads = true` puts the whole entry on roads (along them, roadblocks across; none on a map without roads), and `on_roads = false` keeps it off. Objects with no room are left out and counted in the log.

```toml
[map_types.market_town]
objects = [
  { object = "car", count = 8 },                       # some parked on the street
  { object = "car", count = 3, on_roads = true },      # left where they stopped
  { object = "crate", count = 10, on_roads = false },  # stacked in the yards
]
```

The game retries its scatter until it finds room, so counts are capped per 1000 of length: 40 trees, 10 rocks, 2 hedges, 150 leaves, 60 flowers, 60 plants, 4 mud pools, 20 ground patches and 40 objects. The check warns of a count past its cap, and the cap is put down.

Game files: `includes/mapBuild.lua` (`createTree`, `createRock`, `createHedge`), `includes/urb_engine.lua` (`mapSanity`).

### Rooftops

| `rooftops` key | Meaning |
|---|---|
| `chance` | The chance in 100 that a building with a roof gets one: 50 unless set. |
| `on` | Only on these buildings. |
| `object`, `image`, `size`, `rotation`, `cover` | What stands there, as in a `place` entry: sandbags unless set. An `image` alone stands on a crate, at its size; for larger, give the `object` it is drawn like. |
| `buff` | The [buff](#buffs-buffs) held there, or `false` for none. Unless set, the game's `highGround` (10 more damage, damage resistance and detection), shown as `High ground`. |
| `radius` | How near the spot a soldier holds the buff: 80 unless set. |

The rooftop is drawn over its roof and fades with it when soldiers go inside. One longer than its roof turns a quarter if that fits better (unless `rotation` is set), then shrinks to fit inside the walls. Soldiers of either side hold the buff. `QM.Maps.rooftops()` lists the spots.

Game files: `includes/urb_engine.lua` (`buffer`), `includes/drawFiles.lua` (`drawState0`).

### Groups: objects, trees and rocks by rules

A group puts down a set of members by rules: how many, how far apart, how large, and where they gather or keep away. Groups come after the map type's own keys (roads, buildings, trees, objects), so a map type that has none builds as before.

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

**Members.** Each place takes one member, picked by `weight` (1 unless set): one of the game's map `object`s, a `tree` (1 to 10) or `rock` (1 to 5) of the game's, or an `image`, a file in the mod drawn `as` a standing object (the default), a `tree` (over the soldiers, blocking sight within its radius) or a `decal` (flat on the ground). A member also takes `cover`, `destroyed`, `rotation`, `size`, `side`, a tree's `radius`, `where` and `buffs` (held by its pieces only). Its `id` names it for `parents` and for buffs (`held_by.objects = ["<mod id>:<id>"]`).

| Key | What it does |
|---|---|
| `count`, `density` | How many, or how many for each 1000 pixels of length of a strip 720 high (`count` wins when both are set). With neither, as many as the spacing allows. `count = 0` puts none down by the group's rules: a group only [hand placements](#map-types-map_types) fill. |
| `chance` | The chance in 100 that the group is on a map at all, rolled for each seed (100). |
| `vacant` | The chance in 100 that each of its places is left empty: a gap among its pieces, an empty lot along a street (0). Each place rolls once; an empty one counts toward `count` and is no shortfall. |
| `rooftops` | A rooftop on the group's buildings that have a roof, as the map type's [`rooftops`](#map-types-map_types): what stands there, its chance (50) and the buildings it goes on. |
| `area` | `{ from, to, top, bottom }`, a box given by where its four sides are, in game pixels. `from` and `to` are its left and right sides, counted along the map from the squad's start (0) to the far end; `top` and `bottom` are its top and bottom sides, counted down from the top edge (0) to the bottom edge (720). A side left out is the map's own edge: `{ top = 0, bottom = 100 }` is the strip along the top edge, `{ top = 620 }` the strip along the bottom. |
| `spacing` | A number or `{ average, min, max }`: no two members of the group closer than `min`; a number n means a `min` of 0.8 n. With neither `count` nor `density`, members fill the area about this far apart (40 to 120 unless set). |
| `scale` | A number or `{ average, min, max }`, most near the average: 1 is the piece's usual size: a game tree's or rock's as the game draws them, an object's as the game's; an image drawn as an object takes the size of the game object it stands on (as a [place entry's](#objects-on-the-map-map-and-place) does), an image drawn as a tree or decal its own. |
| `rotation`, `rotation_jitter` | `"random"` (the default), degrees, or `{ face = "<group>" }`, toward that group's nearest member; jitter adds up to that many degrees either way. |
| `edge_distance`, `end_distance` | `{ min, max }` from the nearer of the top and bottom edges, or of the map's start and far end: hard limits. `edge_distance = { min = 100 }` keeps a strip 100 pixels deep clear along both edges. |
| `edge_weight`, `centre_weight` | -10 to 10: toward (above 0) or away from (below 0) the top and bottom edges, or the middle of the height. Together they make bands. |
| `start_weight`, `end_weight`, `middle_weight` | The same along the length: the player's start, the far end, the middle. |
| `falloff` | How the weights fade: `"smooth"` (the default) or `"linear"`. |
| `keep_start_clear` | Nothing nearer the start than this (600), where the squad deploys. |
| `near` | `{ group, weight, range }`: toward or away from another group of the map type, or the map's `roads`, `buildings`, `objects`, `trees` or `rocks`; full within `range`, fading to none at twice it. 10 is a hard rule (always within range), -10 too (never within it). |
| `noise` | `{ size, threshold, weight }`: patches about `size` across (400) from smooth noise, none where it is below `threshold` (0 to 1; 0 unless set), members likelier where it is high by `weight` (10). |
| `clumps` | `{ count, radius }`: `count` centres (3) put at random in the area, members only within `radius` (200) of one, thicker toward its middle. Clumps hold only so many: a larger `count` or `density` leaves the rest finding no room. `clumps = {}` turns them on with those defaults. |
| `overlap` | What members may stand on: `true` for anything, or a list of `road`, `building`, `object`, `tree`, `rock`. Otherwise they keep clear of all five (a decal of buildings only), `pad` apart (6). |
| `priority` | Groups with more go first (50). A group a near-rule names goes before the group naming it. |
| `where` | Only where this holds, as a [`where`](#where-in-the-campaign-where) block. |
| `buffs` | [Buffs held](#buffs-held-by-map-objects) by everything the group puts down. |

A weight multiplies how likely a spot is: 10 makes it ten times as likely where its rule holds fully, -10 never. Edge, centre and end weights are curves, so even at -10 a few members can fall where the curve has not yet reached zero; `edge_distance` and `end_distance` are hard.

**Children.** `children` are groups put down round each member of their group: `per_parent` of them (a number or `{ min, max }`), `parent_distance` from it (`{ min, max }`, 0 to 80 unless set), or `on_parent = true` on its spot. A child's member with `parents` goes only round parents of those member ids. A child keeps its own spacing and rules, and may stand on its own parent.

**Lines across and along the map.** A group with `span = "across"` lays a line of its members from the top edge to the bottom one, `"along"` from the start to the far end: `count` of them (1), at places its rules pick (`area`, weights, `near`), at least `spacing` apart (a number, or its `min`; 300 unless set). Spans go before other groups unless `priority` says otherwise (a span's is 90). Pieces go end to end (`span_by = "repeat"`) or one is stretched to the whole line (`"scale"`); `span_from` sets which end the pieces start from (`"top"`, `"bottom"`, `"start"`, `"end"` or `"centre"`, from both ends), `span_bounds = "overflow"` lets whole pieces run past the edges, and inside the map `span_fit = "scale"` scales every piece to fit where `"edges"` (the default) lays the end piece whole, moved back over its neighbour to end at the edge (the game scales an image both ways at once, so a piece is never cut or squeezed). `pieces = { start, middle, ending }` names the members for the first piece, those between and the last.

`road = true` (dirt), `"dirt"`, `"cobble"` or `"rail"` makes a span one of the game's roads: its pieces of the game's road images drawn in the roads' layer (pieces of the mod's own images as decals over it, since the game draws roads by name), with its floor, cleared of trees as the game clears its roads, kept off by buildings and other groups, and, along the map, driven along by vehicles coming in (but for a railway). With no members its pieces are the game's road image. `junction` names a member put where it crosses a road span the other way, and [`QM.Maps.crossings()`](#map-types-qmmaps) lists the crossings.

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

**Along a line.** A group with `along = { group, side, setback, gap }` sets its members beside a span group's lines, one after another `gap` apart (40), each `setback` from the line's edge (`{ min, max }`, 20 to 40), on `side` `"both"` (the default), `"left"` (above a line along the map, left of one across it) or `"right"`. Buildings are turned so a door faces the line, as a map type's streets turn theirs. Never on the line, nor on anything else. `fill` sets more behind each one, away from the line, `gap` apart: `"one"` (the default), `"fill"` (as many as fit, up to 10) or a number. Where another line runs beside it on that side, `align` sets each member against this line (`"near"`, the default), centred between the two (`"centre"`), or against the other (`"far"`). `no_room` says what to do where a member doesn't fit: `"smaller"` (the group's smallest member) and `"widen"` (set right at the line's edge) are tried there first, in the order given; then `"shift"` (along a little, the default, at most `shift_max`) or `"skip"` (leave an empty lot).

`river = true` makes a span a river: its pieces are the game's river image unless the group gives members, water lies along it (soldiers in it are slowed, as in the game's rivers), and trees and rocks the map type's own keys left beside it are cleared. Where a road span crosses it, the river group's `bridge` member goes down on the crossing, its deck along the road (unturned, it runs down the map, as a road piece does), and the water under the road becomes a wooden floor that slows no one. `ford_chance` (0 to 100) is the chance that a crossing is a ford instead: no bridge, and the water stays. `QM.Maps.crossings()` gives a crossing's `shape` as `"bridge"` or `"ford"`. A river and a road can't be the same span.

```toml
[map_types.example_valley.groups.stream]
span = "across"
river = true
ford_chance = 25
bridge = "planks"
members = [{ id = "planks", image = "map/bridge.png", as = "decal" }]
```

**Shapes, patterns and masks.** `shape = { kind, ... }` holds a group to a shape, as `area` holds it to a box: `"rect"` (`x0`, `y0`, `x1`, `y1`), `"ellipse"` (`x`, `y`, `rx`, `ry`), `"polygon"` (`points = [[x, y], ...]`), `"blob"` (`x`, `y`, `radius`, and `roughness` from 0 to 1: a circle with a ragged edge) or `"band"` (`group`, `width`: within half the width of that span group's lines). `pattern = { kind, spacing, jitter, angle }` takes the group's spots from a pattern instead of scattering them, then checks each as usual: `"grid"`, `"rows"` or `"staggered"` (every other row moved half a step), `spacing` a number or `[across, down]`, each spot moved by up to `jitter`, the whole turned by `angle` degrees. On a span, a pattern lays its lines at regular places, one every `spacing` across its area, as a grid of blocks has a street every block; `count` caps them, else there is one at each place. `mask = "<picture>"` stretches a greyscale picture in the mod over the group's area, and its brightness is the density: black, none; white, the most.

```toml
[map_types.example_farmland.groups.orchard]
members = [{ tree = 3 }]
area = { from = 3000, to = 4200, top = 80, bottom = 300 }
pattern = { kind = "staggered", spacing = [90, 70], jitter = 8 }

[map_types.example_farmland.groups.pond_reeds]
members = [{ image = "map/reeds.png", as = "decal" }]
count = 40
shape = { kind = "ellipse", x = 6000, y = 500, rx = 260, ry = 120 }

[map_types.example_farmland.groups.woods]
members = [{ tree = 9 }]
density = 30
mask = "map/woods_mask.png"   # painted: white where the woods are
```

**Bending lines, and where they end.** `curve` (0 to 10) makes a line wander; 0, the default, keeps it straight. A bending line stays on the map, drifts back toward where its rules put it, and lays its pieces turned along each bend; `pieces.bend` names a member laid over each bend. `span_start` and `span_end` cut a line short: a distance along its run (down from the top for a line across, from the start for one along), or the name of a span group, so the line starts or ends where it first meets one of that group's lines. That group goes down first. A line that meets none of its lines is not laid and counts as no room. A line shorter than one piece gets one piece, ending at the junction and running past the map's edge.

`junction` names the member put where a road span meets another road, or `junction = { cross, t, l }` names one for each shape: `cross` where two roads cross, `t` where one ends at the other, `l` where both end. Unturned, a T piece's stem points down and an L piece's arms point right and down; each is turned to the roads it joins. A shape with no piece of its own takes the other road's. Crossings closer than `junction_spacing` (200) are one junction, and `junction_clear` keeps a square that wide clear round each one. Buildings set `along` a bending line follow it without turning with it, and vehicles drive along a bending road along the map.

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

**Lines round a group.** A group with `line = { around = "<group>" }` lays a line of its members round each member of that group (a fence round a farmyard), `pad` outside its box (30); with `line = { shape = { ... } }` it follows the edge of a `"rect"`, `"ellipse"` or `"polygon"` shape instead (a hedge round a field). Straight pieces go end to end; a piece's length is its image's height (or `piece_length`), and unturned it runs down, as a span's does. `pieces` names members by id: `straight` (the first member unless set), `corner` at each corner (unturned, its arms go right and down), `tower` in place of every `tower_every`-th straight piece, `gate` where a road crosses the line (turned along it; a gap without one, `gap` wider), and `ending` where the line meets a group it `joins` (walls of two compounds side by side). A piece that meets anything else is left out, and nothing goes off the map. The group goes down after the one it goes round.

```toml
[map_types.example_farmland.groups.farmyard_fence]
line = { around = "farmyards", pad = 40, tower_every = 8, pieces = { straight = "rail", gate = "gate" } }
members = [{ id = "rail", object = "fence1" }, { id = "gate", image = "map/gate.png", as = "decal" }]
```

**Marked areas.** `mark = { kind, radius, effects, obstacle, margin }` leaves an area round each member the group puts down: its box, or a circle of `radius`. `kind` is `"impassable"` unless set, or a name of your own (`"water"`). The areas are listed for Lua ([`QM.Maps.areas(kind)`](#map-types-qmmaps)). With `obstacle = true` each one also goes on [`QM.Obstacles`](#obstacles), tagged with its `kind`, so the game's steering walks soldiers round it, `margin` pixels clear (0); needs `obstacles` in `qm_features`. Without it, soldiers walk on as the game has them. `effects` are buffs held by every soldier while he is inside one, for when nothing routes round it:

```toml
[map_types.example_marsh.groups.deep_water]
members = [{ image = "map/pool.png", as = "decal" }]
count = 6
spacing = 400
overlap = true
mark = { kind = "water", radius = 60, effects = ["example_mod:wading"] }   # slowed while in it

[map_types.example_marsh.groups.boulders]
members = [{ rock = 3, scale = 2 }]
count = 10
mark = { kind = "impassable", obstacle = true, margin = 10 }   # walked round
```

**Where it draws, and other looks.** A member's `layer` says where its pieces draw: `"ground"` (among the game's ground patches, under the roads, drawn at the group's `scale`), `"flat"` (a decal), `"standing"` (an object) or `"over"` (over the soldiers, as a tree's crown is, but hiding no one and casting no shadow, for awnings and canopies; a blast leaves its `destroyed` image, or nothing). Its kind's layer unless given. `looks = [{ image, destroyed, where, snow, factions, weight }]` gives a member other looks: as each piece goes down, one is picked by `weight` (1) among those that hold: `where` (a [where block](#where-in-the-campaign-where)), `snow` (`true` only on a battle with snow, `false` only without) and `factions` (only when either side is one of these faction replacements). When none holds, the piece has the member's own look.

A ground member (`layer = "ground"`, or `as = "ground"`) of the mod's own picture can be made as the mod loads: `tile = { width, height }` repeats it over that size, and `blend` fades its edges, over that many pixels or `"round"` (from 70% of the way out to an oval's edge). Full snow takes away the game's ground patches; a mod's own stay, and their `looks` can give them snow.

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

**Hills.** A group with `hill = { radius, crest, buff }` makes a hill round each of its pieces (a patch of the game's ground unless it gives members): a [marked area](#groups-objects-trees-and-rocks-by-rules) of kind `"hill"`, `radius` across (200), whose soldiers hold high ground, a buff like the game's own (10 more damage resistance, detection and damage; `buff` names another), and two slopes either side of a flat `crest` (a third of the radius) that slow soldiers walking up them, as the game's slopes do: from the west going east, from the east going west. With `ridge = true` its crest also blocks sight across it, unless whoever looks or is looked at stands on the hill.

**Ruins and old shelling.** `state = { destroyed, burnt }` on a group or a member (a member's over its group's) puts each piece down as a blast left it, by chances in 100: the game's own destruction on that piece alone, so it leaves the wreck a blast leaves (or a mod's destroyed image), with no flying debris, sound or later blasts. The game's blasts destroy objects, trees and concrete bunkers; houses stay standing. A piece that isn't destroyed is burnt by the `burnt` chance: a burnt patch under it. `rubble = { group, radius }` names a group put round each destroyed piece as children go round a parent (`per_parent`, `parent_distance`; `radius` the farthest, 80).

A group with `shelling = { radius, destroyed, scorch }` is old shelling: its members are the holes (the game's crater unless it gives its own), placed by its rules after the other groups (its `priority` is 10 unless set). Round each hole, within `radius` (80), every object and tree is destroyed by the `destroyed` chance (50), and the ground is scorched by the `scorch` chance (30).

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

**In battle.** A member's `on_destroyed = { explosion, fire, spawn, buff }` happens when one of its pieces is destroyed, after the game's own destruction: an explosion of that tag at its spot (one of the game's, or one a mod registers under `[[explosions]]`), a fire of the game's of that size, pieces of the map type's `spawn` group round the spot (`per_parent` of them, within `parent_distance`; that group isn't put down when the map is built), and a buff held by what the piece left (its wreck). A blast setting off a blast that sets off another stops five deep. `light = { size }` makes a piece light the night as a fire of that size near the screen does, with no flames, harm or spreading. Sizes are the game's fire sizes: a fire of 4 is a small one.

`zone`, `spawns`, `garrison` and `objective` on a member start with the battle at its pieces: ground to hold, enemy groups that come out of it, soldiers there at the start, something for the squad to do. See [Zones and spawns](#zones-and-spawns), which has areas drawn on the map as well. [`QM.Maps.with(key)`](#map-types-qmmaps) lists the pieces carrying one.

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

**Rules per parent.** A child group's `by_parent = { "<member id>" = { ... } }` gives its own rules round parents of that member: `on_parent`, `parent_distance` and `per_parent` over the group's, `members` (the child's member ids that go there), and `pattern` with `pattern_radius` and `pattern_count`: `"ring"` (evenly round the radius), `"cluster"` (close in, within a third of it), `"scatter"` (anywhere within it) or `"line"` (across it, through the parent).

```toml
[map_types.example_woods.groups.trees.children.undergrowth]
members = [{ id = "bush", image = "map/bush.png", as = "decal" }, { id = "stone", rock = 2 }]
by_parent = { oak = { on_parent = true, members = ["bush"] }, pine = { pattern = "ring", pattern_count = 5, pattern_radius = 70, members = ["stone"] } }
```

**Prefabs.** A member with `prefab` puts down several pieces together: each piece is what a member is (`object`, `tree`, `rock`, or `image` with `as`), at `dx` across and `dy` down from the spot, with its own `rotation`, `size`, `cover`, `destroyed` and `side`. The whole prefab turns with the group's `rotation` and grows with its `scale`, offsets and all. Every piece must fit, or none of it goes down. Children, `mark` and spacing go by the prefab's spot.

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

**Random numbers.** Each group draws from random numbers of its own, from the battle's seed and the group's name, never from the game's. The same seed gives the same map, and a change to one group leaves the others' spots as they were unless they meet it.

**Fixed placements.** `fixed = [...]` on a map type puts pieces exactly where given, before any group, and the groups keep off them: each entry is what a group member is (`object`, `tree`, `rock`, `image` with `as` or `layer`, a `prefab`, `cover`, `buffs`, `on_destroyed` and the rest) with `x`, `y`, `rotation` and `scale`. A prefab turns and grows as one. The Mod Engine's Maps view writes them when a piece is dropped, moved or pinned there; it calls them pieces placed by hand.

An entry can vary by seed and follow another. `group = "<group>"` makes it a slot one of that group's members fills, picked by their weights for each seed (give the group `count = 0` to have it put down only here). `chance` is the chance in 100 that it goes down at all, `spread` moves it up to that many pixels, `rotation_jitter` turns it up to that many degrees either way. `set` files it under a name in the Maps view; nothing in the game reads it. `name` names it for another's `link = { to, side, gap, offset, rotation, pick }`: that one goes beside the named one's piece as it went down, whatever its size, on its `side` (`"right"`, the default, `"left"`, `"above"` or `"below"`), `gap` pixels between the two boxes, moved `offset` pixels along that side, turned `rotation` degrees from it (its own rotation unless set), and filled by `pick`: `"any"` member of its group (the default), the `"same"` one as the other, or a `"different"` one. A slot's piece is one of its group's in every way: the group's children go round it, and its `rooftops` and `mark` apply to it. With the other not put down, it goes at its own `x`, `y`. Each entry draws random numbers of its own, so one with none of these keys goes down exactly where it is written.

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

**When they don't fit.** A group that can't put down its count puts down what fits and logs how many found no room, and mostly why: its edges and area left too few spots, its rules did (weights, near-rules, noise), most spots were too near its others, there was no room for the piece, or the map's time ran out. [`QM.Maps.Groups.report()`](#map-types-qmmaps) says the same for each group, and the Mod Engine's Maps view lists it. The check notes rules nothing can meet (an area of no room, spacing wider than the area for a count, edge distances that meet in the middle, children of a group that puts down none, `on_parent` children on a tree's trunk) and a map type that lays more than about 4000 pieces, since every piece is kept in the save.

Needs `map_groups` in `qm_features`, besides `map_types`.

Templates: [`map-groups`](#starting-from-a-template) and [`map-prefabs`](#starting-from-a-template).

### Where map types are used

**Classic.** `[map] types` lists `{ type, weight }`: a map type's key (another mod's as `<mod id>:<key>`), or `"game"` for the game's own field. Each new field draws one by weight (1 unless set) from all mods' lists together; with none, the game's field.

**The Campaign.** A [`[campaign]`](#campaign-maps-campaign) entry's `builder` can be a map type's key, and its battles are fought on that type. In `qm.toml`, a builder that is neither the game's nor a map type is an error. In `faction.toml`, a name that is none of the same mod's map types only warns, as it may be another mod's.

**Saves.** The map is saved, and the type's images come back on load. Without the mod, the save keeps the map's pieces (all the game's) but not the type's images or the rooftops' buff.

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
| `QM.Maps.define(id, t)` | A map type, with the keys of `[map_types.<key>]`; `id` is `<mod id>:<key>`. |
| `QM.Maps.classic(owner, list)` | Classic's maps for a mod, as `[map] types`. |
| `QM.Maps.find(name)` | A map type by its id or its key. |
| `QM.Maps.plan(t, seed, length)` | Where a seed puts the roads, buildings and rooftops, without building: `{ roads, buildings, rooftops, crossings, lots, dropped }`. A road is `{ kind, x, y, length, along }` (its middle), a building `{ object, x, y, w, l }`, a rooftop its building's index; `dropped` counts the buildings left out. |
| `QM.Maps.type()` | The id of the battle's map type, or `nil`. |
| `QM.Maps.rooftops()` | The battle's rooftops: `{ x, y, object }` each. |
| `QM.Maps.crossings()` | Where the battle's streets cross: `{ x, y }` each, with `shape` (`"cross"`, `"T"` or `"L"`) where a map type's road spans meet, `"bridge"` or `"ford"` where one crosses a river span. |
| `QM.Maps.lots()` | The battle's empty lots: `{ x, y, w, l }` each, its middle and size. |
| `QM.Maps.snow(player, value)` | The map's [snow](#campaign-maps-campaign): `true`, `"patchy"` or `false`. Call it once the map is built. |
| `QM.Maps.with(key)` | The battle's pieces whose group member gave `key` (`"zone"`, `"spawns"`, `"garrison"` or `"objective"`): `{ entry, list, value }` each, `value` as the member gave it. |
| `QM.Maps.areas(kind)` | The battle's [marked areas](#groups-objects-trees-and-rocks-by-rules) of a kind (all with none), and the [areas](#areas-on-a-map-type) drawn on it: `{ kind, name, x, y, r, box, group, effects, obstacle, margin }` each, a circle `r` round `x, y` or a `box` `{ x0, y0, x1, y1 }`. |
| `QM.Maps.size()` | The map's size: `{ height, length, start }` (720 high, the battle's length, the start kept clear to 600). |
| `QM.Maps.Groups.report()` | The last map's [groups](#groups-objects-trees-and-rocks-by-rules): `{ group, wanted, placed, short, ms, why }` each, `short` how many found no room, `why` mostly why (`"edge"`, `"rules"`, `"spacing"`, `"room"` or `"time"`). |

Needs `map_types` in `qm_features`.

---

# Map objects

The game's map objects (sandbags, wire, cars, crates and the rest), put down where a mod wants, in its own images or other looks: `[map]` and `place` in `qm.toml`, `QM.Map` from Lua.

**What they reach:**
- The game's objects at a place or spot (`at`), alone, scattered or in a line (`count`, `spread`, `line`).
- Each one's images, standing and destroyed, cover and [aura](#auras-unit-and-rank-buffs) (`image`, `destroyed`, `cover`, `aura`).
- Other looks, by weight, for the objects the game puts down itself ([variants](#variants-other-looks-for-map-objects)).
- From `[map]`, a battle condition, a commander ability or Lua (`place`, `QM.Map.place`).

**What they don't reach:**
- Walls, windows and doors that block sight: [structures](#structures).
- New kinds of object: each stands on one of the game's (`object`) and acts like it.
- Whole maps: [map types](#map-types).

**Modes.** `[map] place` entries go down in every battle; one with `where`, only in the Campaign. Variants work in every [game mode](#game-modes); their `where` limits them in the Campaign only.

## Objects on the map: `[map]` and `place`

`place` puts the game's map objects down as the game builds them, cover included, optionally with the mod's own image and wreck, other cover and a [buff](#buffs-buffs) for soldiers nearby. A list goes on `[map]` (as every battle starts), a [battle condition](#battle-conditions-conditions) (as its battle starts) or a [commander ability](#commander-abilities-abilities) (where the player clicks):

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
| `image` | A file in the mod or a game image's name, drawn at the size of the game image it replaces, so any resolution works. The object stays the game's in cover, size and what destroys it. Not for buildings: [`[sprites]`](#image-resolution-and-size) changes their floor and roof. |
| `destroyed` | Its image after a blast, given as for `image`. Standing objects only. |
| `count` | 1 unless set. |
| `at` | `front` (default), `start`, `enemy`, `anywhere`, `squad` or `line`, as in a [condition's call-ins](#battle-conditions-conditions), or `[x, y]`. An ability defaults to `click`, the clicked spot; with any other place it places at once when used. |
| `spread` | How far from that spot they scatter: 150 for more than one, 0 for one. A spot where the image would cover a building or another object is retried up to 12 times; the last try stays where it falls. |
| `line`, `gap` | `line = true`: one under another through the spot, `gap` apart (the object's length unless set). |
| `cover` | 0 to 100, laid as the object's own cover (a 60 by 60 box when it has none); `false` for none; or a table ([below](#cover-shapes)). The game's unless set. |
| `aura` | `{ buff, radius, targets }`: a [buff](#buffs-buffs) (its name or a table of numbers) held by soldiers within `radius` (150) while the object stands. `targets`: `allies` (default, its own side), `enemies` or `all`. |
| `side` | Whose it is, for its aura: `allied` (default) or `axis`. |
| `size`, `rotation` | Its size (10 is the game image's own) and turn in degrees; the game's unless set. |
| `time`, `spreads` | For [`fire`](#fire-qmfire): the seconds it burns, or `"lasting"` (the default), and whether it spreads. |
| `where` | `[map]` only: a [`where` block](#where-in-the-campaign-where). An entry with one goes down only in the Campaign, where the block allows. |

**Destroyed.** Blasts destroy standing objects, cover and all. One with `destroyed` leaves that image where the game leaves its wreck. Where the game leaves only flying debris (sandbags, piles, barrel walls), a wreck is laid for it, drawn as a crate's debris without the mod.

**Saves.** Placed objects are saved with the map, each under its game image's name, with its own image named from the mod and the file. Without the mod, the game's sandbags, car or crate is drawn instead until the mod is back. `[map]` places its objects once a battle: a loaded battle, or a map the game keeps for the next battle, keeps the ones it has.

**Fortified floors.** The game centres a fortified building's floor picture by its plain floor's size, so a picture of another size lands off the building: the box car's (232 by 425 pixels over a 109 by 348 floor) sat 61.5 pixels right and 38.5 down. QuarterMaster centres it, unless a mod [lines it up](#lining-an-image-up) itself.

Needs `placed_objects` in `qm_features`: QuarterMaster draws placed objects' own images only when a loaded mod lists it, and a QuarterMaster older than 2.4.0 ignores `place` and `[map]`. A condition or ability with `place` also needs its own feature.

Game files: `includes/urb_engine.lua` (`createSandBagWall2`), `includes/particlesSystem.lua` (`destruction`), `includes/drawFiles.lua` (`drawState0`).

Lua: [`QM.Map`](#map-objects-qmmap). Template: [`placed-objects`](#starting-from-a-template).

### Cover shapes

| `shape` | Laid as | Keys |
|---|---|---|
| `sides` | The default: two boxes either side of the object, as the game lays a car's or a fence's. A soldier behind either, seen from the shooter, is covered. | `value` (50), `length` (100), `width` (30), `gap` (10, from its middle to each box) |
| `box` | One box around it, covering from every side. | `value` (50), `width` (60), `length` (60) |
| `round` | A circle around it; the default when `radius` is given. | `value` (50), `radius` (50) |

Game files: `includes/mapBuild.lua` (`createCar`, `createTrench`).

### The game's map objects

Standing objects cast a shadow and blasts destroy them; flat ones lie under the soldiers. `sandBags` to `rock` are built by the game's builder, with all it lays (the dirt under sandbags, a bunker's floor and roof); size and turn are the builder's unless set, and `cover` sets the value of the cover it lays. Houses, the church, barn, tent, `woodBunker`, `concreteBunker` and the ruins are built aside, then moved, floors and all, so their floors' middle stands at the spot, and the map's own objects under them are removed. These take no `size`, and the buildings among them no `rotation`. A ruin is roofless walls drawn on the ground. The game turns a barn, a farmhouse, a `mediumGermanBuilding` and a `cityBlock` at random.

| Object | Kind | The game's image | Cover | A blast leaves |
|---|---|---|---|---|
| `sandBags` | standing | `sandBags` | the game's | debris only |
| `barrelWall` | standing | `barrelWall1`, `barrelWall2` | the game's | debris only |
| `barricade` | standing | `barricade` | the game's | `barricade_destroyed` |
| `civilianTruck` | standing | `civilianTruck1` | the game's | `civilianTruckDestroyed` |
| `tanker` | standing | `tanker` | none | `tankerDestroyed` |
| `entanglement` | standing | `entanglement` | none; slows those crossing | `entanglementDestroyed` |
| `cisternWagon` | standing | `cisternWagon` | none | `boxCar_destroyed` |
| `radar` | standing | `radarBase2` | none | debris only |
| `defensivePosition` | flat | the same name | the game's | `defensivePosition_destroyed` |
| `mortarPit`, `shellScrape`, `improvisedTrench` | flat | the same name | the game's |  |
| `rubble` | flat | `achRubbles` | the game's |  |
| `reinforcedWagon` | flat | `trainReinforcedWagon` | the game's |  |
| `flatBed` | flat | `flatBed` | none |  |
| `germanBuilding`, `mediumGermanBuilding`, `cityBlock`, `boxCar`, `church`, `bigHouse`, `barn`, `farmHouse`, `smallHouse`, `tinyHouse`, `manor`, `workshop`, `tent`, `magdeburgHouse` | building | the same name | its walls |  |
| `bunker` | building | `bunker2b` | its walls |  |
| `woodBunker` | building | `bunker1` | its walls |  |
| `concreteBunker` | building | `bunker2a` | its walls |  |
| `ruins` | ruin | `ruins1`, `ruins2` | its walls |  |
| `ruinedTower` | ruin | `fortRuined` | its walls |  |
| `rock` | rock | `rock1` to `rock5` | none |  |
| `river` | flat | `river` | none; its water slows those in it |  |
| `bridge` | flat | `bridge` | none; the game's river crossing, its water slows and its deck doesn't |  |
| `crater` | flat | `crater` | none |  |
| `bigWater` | flat | `bigWater` | none; its water (250 round) slows those in it |  |
| `tomb` | standing | `tomb1` to `tomb3` | 30, either side | `tombDestroyed` |
| `minefield` | mines | none | none |  |
| `fire` | a fire | none | none; burns whoever stands in it |  |
| `car` | standing | `car` | 50, either side | `car_destroyed` |
| `cart`, `bigCart` | standing | the same name | 50, either side | `crate2_destroyed` |
| `hayStack` | standing | `hayStack` | 35, either side | `hayStack_destroyed` |
| `hayBale` | standing | `hayBale` | none | `hayBale_destroyed` |
| `brickStack` | standing | `brickStack` | 40, either side | `crate2_destroyed` |
| `woodPile`, `plankPile` | standing | `woodPile1`, `plankPile` | 50, either side | debris only |
| `obstacle` | standing | `obstacle` | 40, either side | debris only |
| `fence1`, `fence2`, `fence3` | standing | the same name | 50, either side | `fence1_destroyed`, `fence2_destroyed`, `fence3_destroyed` |
| `achWall` | standing | `achWall` | 50, either side | `achWallDestroyed` |
| `barbWire` | standing | `barbWire` | none; slows those crossing | `barbWireDestroyed` |
| `dragonTooth` | standing | `dragonTooth` | 30, either side | `dragonTooth_destroyed` |
| `crate` | standing | `crate1` to `crate6` | none | `crate1_destroyed` or `crate2_destroyed` |
| `barrel` | standing | `barrel1`, `barrel2` | none | `crate2_destroyed` |
| `wheelBarrow` | standing | `wheelBarrow` | none | `crate2_destroyed` |
| `ammoCrate` | standing | `ammoCrateLargeClosed`, `ammoCrateMedClosed`, `ammoCrateSmallClosed` | none | `crate1_destroyed` |
| `bench` | standing | `bench` | none | `bench_destroyed` |
| `trench` | flat | `trench` | 76, a box |  |
| `prop` | standing | `crate1` | none | `crate1_destroyed` |
| `decal` | flat | `dirt1` | none |  |

`river`, `bridge` and `crater` are built where the game's builder chooses and moved to the spot, with all they lay; trees, rocks and leaves within 200 across of a river are cleared, as the game clears round its own. A crater's size is the builder's (6 to 15). `bigWater` is built at the spot. `river`, `bridge` and `tomb` are never turned (their ground doesn't turn with them), and `bigWater` turns in quarters only. `tomb` and `minefield` are QuarterMaster's: one tomb with the cover the game gives its tombs, and 1 to 10 of the game's Axis mines (bouncing, anti-personnel and anti-tank, by the odds of its own minefields) within 200 across and 150 up or down of the spot. The game's Halloween zombies rise from tombs.

Game files: `includes/mapBuild.lua` (`createCar`, `createChurch`, `createRuins1`, `createRiver`, `createBridge`, `createCraters`, `createBigWater`, `createTombs`, `createMineField`), `includes/urb_engine.lua` (`createSandBagWall2`), `includes/particlesSystem.lua` (`destruction`).

### Variants: other looks for map objects

A `[sprites]` entry's `variants` give every object drawn with that image (cars, buildings, trees, the game's own and placed ones) another look, picked by weight when it first appears and kept in the save:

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
| `floor`, `roof` | A building's, in place of `file`, for an entry named after the building (`church`, `cityBlock`; game images `<name>_floor`, `<name>_roof`). One left out stays the game's. |
| `destroyed` | The image left on the game's wreck after a blast: for standing objects, trees and buildings. |
| `weight` | On a variant: its chance against the others (1). On the entry: the game's own image's chance against them (0 unless set: every object gets a variant). |
| `where` | A [`where` block](#where-in-the-campaign-where): the Campaign steps and sectors where it can be picked (a sector weight there is its weight; `"always"` picks it). Outside the Campaign it can be picked anywhere. |

The entry's name is the game image the object is drawn with: `car`, `cart`, `hayStack`, `crate3`, `barrel1`, `rock2`, `tree1` to `tree10`, a wreck such as `car_destroyed`, or a building (`barn`, `bigHouse`, `church`, `cityBlock`, `farmHouse`, `manor`, `smallHouse`, `tinyHouse` and the rest). Numbered sets keep the game's own roll, so `crate1` to `crate6` each take their own list. A fortified building's floor stays the game's.

Without the mod a save draws the game's images, and the picks come back with the mod. The entry's `size` or `scale` still sizes the game's own image; its place (`offset`, `rotate`, `flip`, `draw_size`) applies to the variants too, so art drawn another way round turns as the game's image does. Images from a [`place` list](#objects-on-the-map-map-and-place) keep their own. A faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds) takes the same keys while the faction is active; a missing file is an error there, while `qm.toml` leaves out only that variant.

Needs `map_variants` in `qm_features`: an older QuarterMaster ignores variants in `qm.toml` and leaves a faction with them out.

Game files: `main.lua`, `includes/drawFiles.lua` (`drawState0`).

Lua: [`QM.Map.set_variants`](#map-objects-qmmap). Template: [`placed-objects`](#starting-from-a-template).

## Map objects: `QM.Map`

Put down, find and take away [objects on the map](#objects-on-the-map-map-and-place) from Lua:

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
| `QM.Map.place(object, x, y, opts)` | One of the game's map objects (`QM.Map.OBJECTS`) at x, y. `opts`: a `place` entry's `image` and `destroyed` (an image or a game image's name), `cover`, `aura`, `side`, `size` and `rotation`, plus `image_key` and `destroyed_key` (names in saves) and `id` (for `objects`). Returns its entry in the game's list. |
| `QM.Map.place_list(list, ctx)` | A `place` list, as a condition's or `[map]`'s: `ctx` gives `x`, `y` for `click`, `by` (whose fire `squad` follows), `side` and `id`. Returns how many were put down. |
| `QM.Map.objects(filter)` | The objects on the map, or those picked by `object` (a name), `placed` (`true` for anything QuarterMaster put down, or the id it was put down with: `"map:<mod id>"`, `"condition:<id>"`, `"ability:<id>"`), `near = { x, y, radius }` or `list`. A list of `{ entry, list }`. |
| `QM.Map.remove(entry)` | Takes an object away, with its cover and everything its builder laid with it. |
| `QM.Map.image_name(image, key)` | Names an image `key` for saves: an object saved with it draws it again once the mod names it so again. |
| `QM.Map.img(entry)` | What draws an object: its own image while loaded, else the game's. |
| `QM.Map.footprint(entry, list)` | The box `{ x0, y0, x1, y1 }` an object's image covers as drawn (size and turn); a building's floors. |
| `QM.Map.turn(entry, quarters)` | Turns an object 1 to 3 quarters clockwise about the middle of its footprint, with its cover and what its builder laid with it. Odd quarters only for a square one. Returns whether it turned. |
| `QM.Map.occupied()` | What stands on the map now: a list of `{ box, kind, entry }`, `kind` being `"building"` (ruins too), `"road"` or `"object"`. |
| `QM.Map.in_building(x, y)` | Whether a point lies inside a building's footprint, ruins too. |
| `QM.Map.fits(box, opts)` | Whether a box is clear of what stands on the map, `pad` apart (10 unless set). `roads = true` lets it lie on a road; `objects = false` minds only buildings and roads. |
| `QM.Map.set_variants(name, list, weight)` | [Variants](#variants-other-looks-for-map-objects) for objects drawn with the game image `name`: each `{ image, destroyed, weight, where }` (a building's `{ floor, roof, ... }`), images as for `place`, with `image_key`, `destroyed_key`, `floor_key`, `roof_key`; `weight` is the game's own image's chance (0). A later call adds to the list. Returns how many were added. |

An image given to `place` is drawn while its name is loaded, so give a mod's images the same `image_key` every time it runs. Needs `placed_objects` in `qm_features`.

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

`size` is as the game's fires (10 for the flame's image at its own size, 4 unless set). With `time = "lasting"`, the default here, it burns all battle; with a number, that many seconds. Either way it keeps its size and does not spread unless `spreads = true`. Whoever stands in it is hurt and may catch fire, as in the game's fires, the bigger the likelier. Rain puts out fires smaller than 30, water any, and soldiers with extinguishers can too. Fires are saved with the battle; without the mod they burn out as the game's do.

From Lua:

```lua
QM.Events.on("vehicle_destroyed", function(v)
  QM.Fire.start(v.x + 60, v.y, { size = 6, time = 45 })     -- burning fuel beside every wreck
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Fire.start(x, y, opts)` | A fire: `size`, `time` (seconds or `"lasting"`) and `spreads`. Without `time` it is one of the game's: 5 to 34 seconds, it may grow and spread. Returns it. |
| `QM.Fire.out(x, y, radius)` | Puts out the fires there. Returns how many. |
| `QM.Fire.light(soldier, by)` | Sets a soldier on fire, as the game's flamethrower does. `by`: who did it. `false` when he burns already or is dead. |
| `QM.Fire.spray(from, opts)` | One puff of flame. `from`: `{ x, y, rotation, faction, by }`, facing `rotation` as a soldier does. `opts`: `range` (300), `cone` (30 degrees either side), `width` (0), `chance` (100), `friendly` (`false` spares `faction`'s own) and `flash` (`false`: no picture). Returns the soldiers it set alight. |
| `QM.Fire.flash(x, y, rotation, seconds)` | Only the flame's picture. |

A flamethrower on a vehicle needs no Lua: a turret gun's [`flame`](#a-flamethrower-flame). Needs `fire` in `qm_features`, and `placed_objects` for the object.

Game files: `includes/urb_engine.lua` (`fireUpdate`), `includes/particlesSystem.lua` (`createFire`).

---

# Structures

Walls, windows, doors and cover on buildings, map objects and a mod's own images, so sight and cover follow the picture: `structures.toml`, and `QM.Structures` from Lua.

**What they reach:** zones (`line`, `box`, `circle`, `poly`) that block sight or movement by `kind`, give cover, and hold while the structure stands, is fortified or is destroyed (`when`).

**What they don't reach:** where buildings stand ([map types](#map-types), [map objects](#map-objects)), and their pictures ([Replacing art and sound](#replacing-art-and-sound-assets)).

**Modes.** Every [game mode](#game-modes).

## Structures: `structures.toml`

In the game a building is only its floors: cover areas over its whole footprint, and a line of sight that enters and leaves one is blocked, windows or not. A profile splits a structure into zones: walls, windows, doors, obstacles and the cover beside them. Profiles go in `structures.toml` at the mod's root:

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

Points are the game's pixels at size 10, with 0, 0 the picture's middle and y going down; a building's picture is its floor image (`church_floor`). Zones turn and scale with the object. The [Mod Engine's Structures view](#structures-drawing-walls-and-cover) draws them for you.

| Key | Meaning |
|---|---|
| `[<key>]` | The image the structure is drawn with: a building's name (`church`, `smallHouse`), a map object's image (`sandBags`, `ruins1`), a file of the mod's own (`"props/hut.png"`, quoted, as `place` and [variants](#variants-other-looks-for-map-objects) draw it), or another mod's (`"other_mod:props/hut.png"`). |
| `floor_cover` | Floor cover where no zone decides: a number, or `{ standing = 40, fortified = 80 }`. Unset, the game's. [Fortified](#sight-cover-and-wrecks), at least 75 unless `fortified` is given. |
| `[[<key>.zones]]` | The [zones](#zones-walls-windows-doors-and-cover), in order. |

The last loaded mod's profile for a key wins. The game's soldiers ignore movement blocking; a mod that moves soldiers itself asks `QM.Structures.crosses` with `"move"`.

QuarterMaster hooks only what the loaded profiles need: the sight checks for zones that block sight or are windows, doors or openings, and the cover areas and roll for `cover`, `resist` or `floor_cover`. The game's own functions always run.

Needs `structures` in `qm_features`. A mistake leaves out only that profile, with the reason in the log. A mod can be just `mod.json` and `structures.toml`.

Game files: `includes/urb_engine.lua` (`los`, `insideBuilding2`, `savedByCover`, `fortify`).

Lua: [`QM.Structures`](#structures-qmstructures), and the event `structures_changed`. Template: [`structures`](#starting-from-a-template).

### Zones: walls, windows, doors and cover

A zone has one shape:

| Shape | Written |
|---|---|
| `line` | `[[x1, y1], [x2, y2]]`, `thickness` wide (8 unless set). |
| `box` | `[x1, y1, x2, y2]`, two corners. |
| `circle` | `[x, y, radius]`. |
| `poly` | Three or more points: `[[x, y], [x, y], [x, y]]`. |

And these keys:

| Key | Meaning |
|---|---|
| `kind` | `wall` (blocks sight and movement), `window` (blocks movement), `door` or `opening` (block nothing), `closed_door` (blocks sight), `obstacle` (a low object such as a pew or sandbags: blocks movement) or `cover` (ground a soldier stands on, the default: blocks nothing). |
| `sight`, `move` | `true` or `false`, overriding the kind; a door with `sight = false` is shut. Not on `cover` zones. |
| `cover` | 0 to 100, for a soldier standing in the zone. As with the game's cover areas, a hit is stopped when a roll of 1 to 100 is below the cover less the shooter's penetration; on a `circle` zone, snipers ignore it and armour-piercing rounds add 10 penetration. Only on zones movement passes (`cover`, `door`, `closed_door`, `opening`, or `move = true`). |
| `facing` | Which shooters the cover holds against: `all` (the default); `out` or `in`, those outside or inside it, seen from the object's middle (a line: across it); for a line, `left` or `right`, looking from its first point to its second. |
| `resist` | 0 to 100, taken off the shooter's penetration (down to 0) for a soldier in the zone: a stone wall rifle rounds don't go through. Allowed where `cover` is. |
| `when` | `"standing"`, `"fortified"`, `"destroyed"`, or a list. Standing and fortified unless set. A zone for both gives at least 75 [once fortified](#sight-cover-and-wrecks). |
| `name` | Shown in the Mod Engine and in Lua. |

Game files: `includes/urb_engine.lua` (`savedByCover`, `applyLoot`).

### Sight, cover and wrecks

**Sight.** A zone that blocks sight blocks any line crossing it, unless it holds the soldier at either end, so a soldier at a wall sees past it. A window, door, closed door or opening over a wall of the same profile is a gap in it for what it lets through: draw the whole wall, then the gaps over it. A building whose profile has gaps or any sight-blocking zone is no longer blocked by its floors. A [map type](#map-types-map_types) turns a building with doors so one faces a street or an alley.

**Cover.** Draw cover on the ground beside what gives it: a strip each side of a pew facing it (`left` or `right`), or one inside a window facing `out`. As in the game, a soldier's cover comes from the first area holding him: the profiles' zones in written order, then the game's own areas (floors, sandbags). A zone holds only its own shape, and one facing away from the shooter is skipped for that shot.

**Fortified.** As a sapper fortifies a building or ruin, the game raises all its cover to 75. Your cover follows: once fortified, a zone that also holds while standing, and a `floor_cover` with no `fortified` value, give 75, or their own cover when that is higher. To say otherwise, give the fortified building cover of its own, which counts as written:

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

**Wrecks.** A destroyed building's or map object's `when = "destroyed"` zones hold over its wreck, unless the wreck has its own profile (`church_destroyed`). For a ruin's wall that blocks nothing, draw only `cover` either side, as `ruins1` above.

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
| `QM.Structures.define(key, profile, owner)` | Sets a profile in `structures.toml`'s form (the zones a list, the shapes as tables), or removes it with `nil`. `owner` is the mod's id. |
| `QM.Structures.profile(key)` | The profile in force for a key, or `nil`. |
| `QM.Structures.keys(owner)` | The keys of the profiles in force, sorted; with `owner` (a mod's id), only that mod's, `structures.toml` included. With `profile` and `define`, a mod can then switch its own off and on. Needs QuarterMaster 2.4.1 (`min_qm`). |
| `QM.Structures.zones(filter)` | The zones on the map now, in world coordinates, filtered by `key`, `blocks = "sight"` or `"move"`, `cover = true`, `near = { x, y, radius }`. |
| `QM.Structures.crosses(x1, y1, x2, y2, what)` | The first zone on the line that blocks `"sight"` or `"move"`, and where the line meets it (x, y); `nil` when clear. Zones holding either end don't count. |
| `QM.Structures.at(x, y)` | The zones holding a point. |
| `QM.Structures.doors(entry, list)` | An object's `door`, `closed_door` and `opening` zones on the map: a list of `{ x, y, nx, ny, name }`, `nx`, `ny` pointing out. `list` is `"buildings"` unless set. |
| `QM.Structures.changed()` | A count that rises each time the zones are matched to the map. |
| `QM.Structures.rebuild()` | Matches the profiles to the map now, after a mod moved or added objects itself. |

A zone on the map has `key`, `object` (the game's entry), `state`, `name`, `kind`, `sight`, `move`, `cover`, `resist`, `facing`, `shape`, its outline (`pts`, or `cx`, `cy` and `r` for a circle; a line also has `line`), and its bounding box (`minx`, `miny`, `maxx`, `maxy`).

Zones are matched again when the map changes, checked up to five times a second and right after a building is fortified or destroyed; `structures_changed` fires on each match. Needs `structures` in `qm_features`.

---

# Camera and taller maps

Zoom, battles on maps taller than the screen, and an interface that keeps its place whatever the camera does.

Two names in `qm_features` turn it on, and each works without the other:

| Feature | Gives |
|---|---|
| `camera` | `QM.Camera`: zoom, positions on the screen and the map, and drawing and buttons for your interface. |
| `tall_maps` | Battles that use a map type's whole `height`. |

Until a mod lists one of them the camera is the game's own. Listing `camera` alone changes nothing a player sees: there is no zoom until a mod sets it up.

**Modes.** Classic and its modes, Trench mode and special events, and the Campaign. The landing and Mazocore keep the game's own view: 720 high, no zoom. Your drawing and buttons work there too.

## Zoom

```lua
QM.Camera.configure({ zoom = { min = 0.5, max = 2 } })
```

Call it when your Lua loads or at any time in a battle. The mouse wheel then zooms towards the pointer. Clicks, orders, the selection box and hover texts land where they should at any zoom, and the battle's bar keeps its size.

| Key of `zoom` | Does |
|---|---|
| `min`, `max` | The widest and the closest view (0.5 and 2). 1 is the game's view, 2 is twice as close, 0.5 shows twice as much each way. From 0.1 to 8. |
| `start` | The zoom a battle starts at (1). It has to lie between `min` and `max`. |
| `step` | How much one notch of the wheel changes it (1.2). |
| `wheel` | `false` keeps the wheel for your own code; zoom with `set_zoom` (true). |
| `beyond` | `true` lets the view go wider than the map. Without it the view stops at the map's edges, so on a map 720 high it goes no wider than the game's (false). |

`zoom = false` takes it away again, and `scroll = false` beside `zoom` leaves W, S and the up and down keys to your code. When two mods configure the camera, the last one counts.

To let the player decide, call `configure` with the value of one of your [options](#settings-keybinds-and-menus-configtoml).

## Where things are

The screen is 1280 by 720, whatever the player's window. A spot on the map and a spot on the screen are only the same distance apart at zoom 1, so ask for the one you need:

| Function | Does |
|---|---|
| `QM.Camera.mouse()` | The pointer: `sx, sy, mx, my`, on the screen and on the map. |
| `QM.Camera.to_map(sx, sy)`, `to_screen(mx, my)` | From one to the other. |
| `QM.Camera.view()` | What the screen shows of the map: `x0, y0, x1, y1`. |
| `QM.Camera.at()` | The map position of the screen's top left corner. |
| `QM.Camera.look(x, y)` | The camera to a spot, as near the middle of the screen as the map lets it. |
| `QM.Camera.zoom()` | The zoom now. |
| `QM.Camera.set_zoom(z, sx, sy)` | To a zoom at once, within `min` and `max`. The map under that spot of the screen (the middle unless given) stays put. Returns `false` where there is no zoom. |
| `QM.Camera.height()` | The battle's map height. |

## An interface that keeps its place

The usual way to put something on the battle screen is to add `player.screenx` and `player.screeny` to its position. Leave one out and it drifts as soon as the camera leaves the top of the map. These take plain screen positions and do the rest:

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

-- A button over the panel.
QM.Camera.button({
  id = "example_mod_reserves", x = 1070, y = 500, w = 180, h = 40,
  tip = "Call the reserves",
  on_click = function() print("called") end,
}, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Camera.on_screen(fn, owner)` | Calls `fn(1280, 720)` each frame of a battle, over everything the game draws there. The pause menu goes on top. |
| `QM.Camera.on_map(fn, owner)` | Calls `fn(x0, y0, x1, y1)` each frame with map positions, over the map and soldiers and under the bar. |
| `QM.Camera.button(t, owner)` | A button: `id`, `x`, `y`, `w` and `h`. Also `tip` (hover text), `on_click`, `when` (a function; the button is there while it returns true) and `map = true` for one that stands on the map. Draw its picture yourself. |
| `QM.Camera.remove_button(id)` | Takes one away. |
| `QM.Camera.draw(where, fn, ...)` | Calls `fn(...)` at once with `where` `"screen"` or `"map"`, from code of yours that already runs while the battle is drawn. Colours, fonts and transforms you set are put back after it. |
| `QM.Camera.off(owner)` | Takes away an owner's drawing and buttons. |

- Each function starts with the colour white, and colours and fonts are put back after it. One that fails is dropped with a line in the log.
- Start a button's `id` with your mod id. The words to keep out of it are the ones for [any battle button](#a-button-in-the-battle).
- With `on_click`, a click on the button does not also move the squad.

## Taller maps

With `tall_maps` in `qm_features`, a battle on a [map type](#map-types-map_types) with a `height` over 720 uses all of it. Without it the generator still fills the whole height, and the battle stays in the top 720 unless your own code does otherwise.

```toml
[map_types.example_valley]
length = 6000
height = 2400
```

- **The camera** goes up and down with W and S or the arrow keys.
- **Orders, steering and guns** reach the whole height: the game's limits at the top and bottom of its own map move to this one's edges.
- **The enemy** of a new battle stands all over the map. Waves, flank attacks, call-ins and shells that the game sends at a random height come within a screen above or below the squad.
- **Aircraft** fly over the squad's part of the map, or over the spot they were called to, and what they drop falls under them.
- **Rain, clouds and the sounds of the front** follow the camera and the squad.
- **Trench mode** digs its five trenches down the whole map, each of one kind. Both sides' soldiers come in along all of it, and its commander divides the whole height into his three flanks.

On a map 720 high nothing changes. Code of yours that keeps something inside a battle's ground should use `QM.Camera.height()` in place of 720.

---

# Obstacles

Things soldiers walk round, on a list the game's own steering reads: `QM.Obstacles` from Lua, and a map type's marked areas.

**What they reach:** the infantry's steering in every mode. The game steers a soldier round fires and wire on the way to his order: it looks 260 pixels along his way, finds the nearest fire or wire across it, and walks him along the side of it, 12 pixels clear. An obstacle is one more thing it finds, and it is always walked round, as a fire is.

**What they don't reach:** vehicles (the game drives its own round buildings and each other), and a path across the map: the game's steering only goes round what lies in its way, one thing at a time. A mod that needs real routes uses the list for its own (`QM.Obstacles.crossing`).

**Modes.** Every [game mode](#game-modes). In the Campaign and Mazocore the game leaves the player's own soldiers to walk where they were sent; `player_soldiers` below changes that.

The list starts empty, and QuarterMaster puts nothing on it: a mod or a map type does. It belongs to the battle: it is saved with it, emptied when a new map is made, and moves with Mazocore's map as the squad advances. Needs `obstacles` in `qm_features`.

## Obstacles: `QM.Obstacles`

```lua
-- A crate the soldiers walk round, 8 pixels clear.
QM.Obstacles.add({ x = 900, y = 360, w = 60, h = 40, margin = 8, tag = "crate" }, "example_mod")

-- A round one, and one given by its corners.
QM.Obstacles.add({ x = 1400, y = 200, r = 50 }, "example_mod")
QM.Obstacles.add({ box = { 2000, 100, 2080, 300 } }, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Obstacles.add(spec, owner)` | Puts one on the list and returns it. `spec`: `x`, `y` (the centre) and `r` (a circle) or `w`, `h` (a box, full width and height); or `box = { x0, y0, x1, y1 }`. `margin` keeps soldiers that many pixels further off (0). `side = "allied"` or `"axis"`: only that side's soldiers go round it, such as a minefield they know of. `tag` is any name of yours; other plain fields are kept on the entry. `owner` names who added it, for `clear`. A box is never turned: give the box round a turned object. |
| `QM.Obstacles.remove(entry)` | Takes one off (the entry, or its `id`). |
| `QM.Obstacles.move(entry, x, y)` | A new centre. |
| `QM.Obstacles.changed()` | Call it after changing an entry's fields yourself. |
| `QM.Obstacles.clear(owner)` | Takes off those `owner` added, or all of them with no owner. |
| `QM.Obstacles.list(tag)` | The entries with that tag, or the whole list. |
| `QM.Obstacles.at(x, y)` | The entries holding a point, margins included. |
| `QM.Obstacles.crossing(x1, y1, x2, y2, soldier)` | The nearest entry across a line, and how far its centre is from the start; nothing when the way is clear. One holding the start does not count. With `soldier`, only those he goes round. |
| `QM.Obstacles.ignore(soldier, who)` | He goes round none of them (`true`), or none that `who` added (an owner's name); `false` ends it. Not saved. |
| `QM.Obstacles.configure(t)` | `lookahead`: how far along his way a soldier looks: pixels, or `{ share = 0.5, min = 260, max = 1200 }` for that share of the way he has left, no less than `min` (260) and no more than `max` (no limit), so a long walk turns off early (`false` for the game's 260 pixels). `chain`: how many touching obstacles he may walk along to find a way round (8). `player_soldiers = true`: the player's soldiers in the Campaign and Mazocore are steered too, round fires and wire as well, as the game steers everyone in Classic. |
| `QM.Obstacles.config()` | The settings now. |

A soldier standing inside an obstacle is not held by it, so one put down over soldiers never traps them. An order to a spot inside one stops him at its edge, as the game does for a spot inside a fire.

The list is kept in cells of 128 pixels; a soldier's check looks only at the cells his way crosses, so a long map with thousands of obstacles costs no more than a short one. A longer `lookahead` makes each check longer.

Map types put their marked areas on the same list with `obstacle = true`: see [marked areas](#groups-objects-trees-and-rocks-by-rules).

---

# Zones and spawns

Ground a side holds and the other can take, places enemy groups come out of while a battle goes on, garrisons and objectives on the map: on a [map type](#map-types)'s areas and pieces, as `[[spawn_zones]]` in `qm.toml` for any map, and as `QM.Zones` and `QM.Spawns` from Lua.

**What they reach:**
- Zones: who holds a stretch of ground, how it changes hands, how it shows on the map, an event as it does.
- Spawn zones: the enemy's soldiers and vehicles that come out of an area, how often, how many, and where they may come (away from the squad, out of its sight, off the screen).
- Garrisons and objectives where the map has them.

**What they don't reach:** winning the battle. A zone taken changes nothing else by itself.

**Modes.** Zones and `[[spawn_zones]]` in every [game mode](#game-modes); those on a map type wherever it is the map. In Mazocore they move with its map as the squad advances.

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
| `x`, `y`, `radius` | A circle instead: its middle and how far it reaches. |
| `name` | Its name, and its zone's, spawns' and objective's id in Lua. |
| `kind` | What it is, for [`QM.Maps.areas(kind)`](#map-types-qmmaps): `"impassable"`, `"water"` or a name of your own (`"area"` unless set). |
| `effects` | [Buffs](#buffs-buffs) held by the soldiers inside. |
| `obstacle`, `margin` | `true`: the game's steering walks soldiers round it, `margin` pixels clear (0), as for a group's [marked areas](#groups-objects-trees-and-rocks-by-rules). Needs `obstacles` in `qm_features`. |
| `chance`, `where` | The chance in 100 that it is on a map at all, rolled for each seed (100), and [where](#where-in-the-campaign-where) it holds. |
| `zone`, `spawns`, `garrison`, `objective` | What it starts with the battle (below). |

A [group's member](#groups-objects-trees-and-rocks-by-rules) and a fixed placement take the same four keys: a bunker with its garrison, a tent soldiers come out of until it is destroyed. There they work within `radius` of the piece (150), and `zone`, `spawns` and `garrison` are each piece's own; an `objective` on a member is at one of its pieces.

```toml
[map_types.example_valley.groups.camps]
members = [{ object = "tent", garrison = { units = [{ unit = "base", count = 2 }], radius = 80 }, spawns = { units = [{ unit = "base" }], every = 30 } }]
count = 3
spacing = 900
area = { from = 4000 }
```

The Mod Engine's [Maps view](#maps-a-battle-map-as-the-game-draws-it) draws, moves and sizes areas on the map itself.

Areas need `map_groups` in `qm_features`. Template: [`zones`](#starting-from-a-template).

### Zones: `zone`

| Key | What it does |
|---|---|
| `name` | What it is called on the map and on screen; the area's name unless set. |
| `owner` | `"axis"` or `"allied"`: who holds it at the start (nobody unless set). |
| `take` | Seconds a side has to be alone in it to take it (15). |
| `need` | How many of its soldiers that takes (1). |
| `radius` | On a piece: how far its ground reaches (150). |
| `show` | Its edge and name drawn on the map in its owner's colour (blue for the player's side, red for the enemy, grey for nobody), how far it is taken under the name, and a line on screen as it changes hands: `true` unless set. |
| `taken_text`, `lost_text` | That line, when the player's side takes it and when it loses it. |
| `retake` | The side that had it at the start (the enemy when nobody did) sends soldiers to win it back once it is lost: `true`, how many go, or `{ count = 4, delay = 20, within = 2500 }`: so many on their way at once, so many seconds after it is lost and between tries, and only those within so many pixels. Garrisons that hold their ground stay. Needs `ai_orders` in `qm_features`. |

With soldiers of both sides in it, nobody gains on it. With nobody there, what the other side had taken of it goes back. A zone on a piece is gone when the piece is. Needs `zones` in `qm_features`.

### Enemy groups: `spawns`

| Key | What it does |
|---|---|
| `units`, `vehicles` | What comes each time, as in [`[[waves]]`](#the-enemys-waves-waves): `{ unit, count, class, weapon }` and `{ tag, count }`. |
| `every`, `first` | Seconds between groups (45), and before the first (the same). |
| `max_alive` | The most of its soldiers and vehicles alive at once (8). A group is cut to what fits. |
| `total` | The most it sends in a battle (no limit). |
| `chance` | The chance in 100 that a group comes when it is due (100). |
| `clear` | No soldier of the squad within this many pixels of where they come in (600). |
| `unseen` | `true`: nor any who can see the spot from within 1500 pixels. |
| `off_screen` | `true`: only off the screen as the player has it. |
| `orders` | `hold` (they stay where they came in, fighting), `attack` (they go to the nearest enemy), `patrol` (they walk together between four spots of their own area), or a table with the patrol in full ([below](#patrols-orders)). Left out, the game's own AI has them. |
| `side` | `axis` (the enemy, the default) or `allied`: soldiers of the player's side led by the AI, with that side's units and any class. Beside a `zone`, they come while their side holds it. Needs `ai_orders` in `qm_features`. |
| `zone` | Only while the enemy holds the zone of that name. Beside a `zone` of its own, that one. |
| `radius` | On a piece: how far from it they come in (150). |

A group due where no spot fits the rules tries again a few seconds later. A piece's groups stop when it is destroyed. Needs `spawn_zones` in `qm_features`.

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
| `patrol` | The spots, each `[x, y]` in pixels along and down the map, or how many spots of their own area (4). |
| `loop` | `round` (from the last spot on to the first, the default) or `back` (there and back). |
| `pause` | Seconds they stop at each (3). |
| `contact` | On meeting an enemy: `engage` (the game's own AI has them until it is over, the default), `hold` (they stand and fight), `fall_back` (they make room first) or `ignore`. |
| `calm` | Seconds without an enemy before they go on (6). |
| `hear` | They go and look at the enemy's shots, and at any explosion, within this many pixels. Unset, they don't. |
| `retreat` | A soldier with less health than this, in 100, goes back to where he came in and stays. |
| `morale` | The same for one whose morale falls below this. |
| `sight` | They see only what is ahead of them: `true`, an angle in degrees, or `{ angle, near, alert, hear }` ([Sight and tracks](#sight-and-tracks)). Unset, all round, as in the game. |
| `track` | They follow the enemy's prints they come on: `true` (within 60 pixels) or how near. Prints come from [`QM.AI.tracks`](#sight-and-tracks). |

The soldiers of a group go together: the first leads, the rest follow in a loose shape, and one of them takes over when he falls. Each vehicle goes round by itself. A garrison takes `orders` too. From Lua: [Plans and patrols](#plans-and-patrols). Needs `ai_orders` in `qm_features`.

### Soldiers there at the start: `garrison`

`{ units, vehicles, radius, hold, orders, side }`: soldiers and vehicles put in the area, or within `radius` of the piece (150), as the battle starts. They stay where they are and fight from there unless `hold = false`, which leaves them to the game's AI, or `orders` says what they do. A battle fought again tops them up to their counts.

### An objective there: `objective`

A battle condition's [`objective`](#objectives-what-the-squad-has-to-do) without its `target`, which is the area (anywhere inside it counts) or the piece; `destroy` is for a piece only. `id` names it for Lua and `title` in its lines, the area's `name` unless set. Needs `objectives` in `qm_features`.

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

The keys are `spawns`' (above, without `radius`), with `area` (a box's sides or a circle, as an area's; the whole map unless set), [`where`](#where-in-the-campaign-where) and `id`, by which Lua knows it as `<mod id>:<id>`. Needs `spawn_zones` in `qm_features`.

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
```

| Function | What it does |
|---|---|
| `QM.Zones.define(id, t)` | A zone, with `zone`'s keys, `area` and `where`. Defined before a battle it is in every battle after; in one, from then on. |
| `QM.Zones.get(id)`, `QM.Zones.list()`, `QM.Zones.at(x, y)` | One, all, or those holding a spot: `{ id, name, owner, by, held, take, x, y, r, box }` each, `by` and `held` the side taking it and the seconds it has. |
| `QM.Zones.owner(id)` | `"axis"`, `"allied"` or `nil`. |
| `QM.Zones.set(id, side)` | Gives it to a side (`nil` for nobody), with its line and event. |
| `QM.Zones.remove(id)` | Takes it away. |
| `QM.Spawns.add(id, t)` | A spawn zone, with the keys of `[[spawn_zones]]`. |
| `QM.Spawns.run(id)` | One group now, whatever its rules; returns the soldiers and the vehicles. |
| `QM.Spawns.list()` | The battle's: `{ id, made, alive, next, zone }` each, `next` the seconds until the next is due. |
| `QM.Spawns.remove(id)` | Stops one. |

Soldiers and vehicles from a spawn zone carry its id as `qmSpawnZone`. The [events](#game-events-qmevents) are `zone_taken` and `zone_spawned`. What a battle has come to (who holds what, what has come) is kept in its save.

---

# Particles and decals

A mod's own particle and decal types, run by QuarterMaster beside the game's, and a way for a mod to draw the game's own particles and decals faster without replacing the game's code: `QM.Particles`, `QM.Decals` and `QM.Draw` from Lua.

**What they reach:** the three layers the game draws them in: decals on the ground, particles under the soldiers, top particles over them. A type you register lives on QuarterMaster's own list for its layer, moved and drawn by QuarterMaster right after the game's own of that layer. Every type you don't register stays on the game's lists, run by the game's code as before.

**What they don't reach:** the game's own particle types (their look and movement are in the game's `addParticle` and particle update; change those with [patches](#changing-game-code-qmtoml)), and what sits on other lists (fires, explosions, buildings).

**Modes.** Every [game mode](#game-modes).

QuarterMaster's lists belong to the battle: they are saved with it, emptied when a new map is made, swept by Classic's broom (the game's broom sweeps only in Classic) and moved with Mazocore's map as the squad advances. Needs `particles` in `qm_features` for particles, `decals` for decals.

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
| `QM.Particles.register(typez, def)` | Adds a type. `def.setup(p, x, y, rotation)` fills a new one; every field starts at a neutral value (no speed, full alpha, scale 1, a second to live, `sprite` the type's name). Optional: `def.update(p, dt)` each frame, `def.draw(p, image)` to draw it yourself, `def.on_death(p)` once when it ends, `def.top = true` for the top layer, `def.live = true` so a mod that bakes settled particles leaves it alone, `def.broom = false` so the broom leaves it. |
| `QM.Particles.spawn(typez, x, y, rotation, top)` | Makes one. A registered type goes on QuarterMaster's list, any other through the game's `addParticle` onto the game's. `top` puts it on the top layer (unset: the type's `top`). Returns it. |
| `QM.Particles.list(top)` | QuarterMaster's list (the top one with `top`). |
| `QM.Particles.isRegistered(typez)` | Whether it is a registered type. |
| `QM.Particles.live(typez)`, `isLive(p)` | Marks a type, the game's too, as never baked; asks it of one particle. |

A registered particle moves as the game's top particles do: `velocity` along `rotationz`, slowed by `drag`; `spin` turns its image, `drift` slides it sideways, `fade` takes from `alpha`, `expand` and `shrink` change `scale`. It ends when `lifeSpan` or `alpha` runs out. Code that calls the game's `addParticle(p, typez, x, y, rotation)` with a registered type gets your `setup` too, but the particle is then on whatever list that code puts it on.

A registered particle is drawn above every game particle of its layer, not mixed in among them.

A type whose own `setup`, `update`, `draw` or `on_death` fails is dropped with a line in the log: its particles go, and spawning more does nothing. The rest go on. A decal's failing `draw` is treated the same.

## Decals: `QM.Decals`

```lua
QM.Decals.register("example_mod_scorch", { image = "burnedSpot" })
QM.Decals.add("example_mod_scorch", x, y, math.rad(30), 12)
```

| Function | Does |
|---|---|
| `QM.Decals.register(name, def)` | Adds a decal type. `def.image`: an image, or a global image's name (unset: the global image named `name`). Optional: `def.draw(d)` to draw it yourself, `def.live = true` (never baked), `def.broom = false`. |
| `QM.Decals.add(name, x, y, rotation, size, fields)` | Puts one down. `size` 10 is the image's own size. Plain values in `fields` are kept on it. Returns it. |
| `QM.Decals.remove(d)`, `list()` | Takes one off; QuarterMaster's list. |
| `QM.Decals.live(name)`, `isLive(d)` | Marks a name, the game's too, as never baked; asks it of one decal. |
| `QM.Decals.image(d)` | The picture a decal on QuarterMaster's list is drawn with; nothing for a type with its own `draw`. |
| `QM.Decals.changed()` | A decal now looks different (you changed its fields, or what your draw code shows): a mod that baked it draws it again. |

## Drawing the game's layers: `QM.Draw`

The game draws each layer in a loop over its list, every item every frame. QuarterMaster wraps each loop as it stands, other mods' patches inside it kept, and hands it to `QM.Draw`. A mod may take a layer over and run that loop over any list it likes: only what is on screen, or the settled part onto a canvas of its own once. Everything another mod changed inside the loop is drawn either way.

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

| Function | Does |
|---|---|
| `QM.Draw.take(layer, fn, owner, opts)` | `fn(list, draw, layer, pass)` draws the layer from now on. `draw(some_list)` runs the game's loop (or QuarterMaster's, for its own layers) over `some_list`; `pass(some_list)` hands it to the next mod that took the layer, or to the loop when there is none. What `fn` hands to neither it must draw itself or it is not drawn. Layers: `"decals"`, `"particles"` and `"top_particles"` (the game's), `"mod_decals"`, `"mod_particles"` and `"mod_top_particles"` (QuarterMaster's). A `fn` that fails is dropped and the layer is drawn as before. |
| `QM.Draw.release(layer, owner)` | Gives it back. |
| `QM.Draw.taken(layer, owner)` | Who has it: the first in turn, or `owner` if it does. |
| `QM.Draw.hooked(layer)` | Whether the game's loop came through QuarterMaster this battle. When another mod rewrote the loop's first line, QuarterMaster cannot wrap it: the log says so, the loop runs as that mod made it, and QuarterMaster's own layer is not drawn there. |
| `QM.Draw.reach(layer, px)` | Something drawn in the layer reaches up to `px` pixels past its image (a patch that draws more round a decal). A mod that culls or bakes leaves that much room: `QM.Draw.pad[layer]`. |
| `QM.Draw.version.decals` | Goes up whenever QuarterMaster's decals change and with `QM.Decals.changed()`. |

**Several mods on one layer.** The last mod to take a layer goes first, and what it hands to `pass` the next one gets. So use `pass` for the items you only leave for others to draw, and `draw` for those you want drawn exactly here, onto a canvas of your own say. A mod that needs the whole list each frame, as one that bakes does, takes the layer with `{ whole = true }`: it goes before the ones that thin the list out.

While `draw` runs the loop over your list, that list stands in for the game's own (`player.deco`, `player.particles`, `player.topParticles`), and the game's is put back after, also when the loop fails. Code inside the loop that reads the whole list sees only the part being drawn.

A baked decal or particle no longer changes on screen. Leave out those marked live (`isLive`), and draw again after `QM.Decals.changed()`.

---

# Civilians

People of neither side on the battle map: `[[civilians]]` in `qm.toml`, and `QM.Civilians` from Lua.

**What they reach:** groups of bystanders, their looks and behaviour, hidden enemy fighters, and what killing one costs (`count`, `chance`, `looks`, `stray`, `hidden`, `penalty`).

**What they don't reach:** a side. Civilians don't fight; a revealed fighter is an enemy soldier, which [buffs](#buffs-and-perks) and [weapon pools](#loot-and-weapon-pools) then reach.

**Modes.** Every battle in every [game mode](#game-modes). An entry with `where` comes only in the Campaign.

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
| `where` | The Campaign battles they are in, a [`where` block](#where-in-the-campaign-where). Unset, every battle, Classic's too. |
| `spawn` | `houses` (the default): most inside the map's buildings (houses, churches, city blocks, workshops, ruins), the rest close around them; anywhere on a map without buildings. `anywhere`: over the map ahead of your front line. |
| `looks` | Each civilian takes one, picked by `weight` (1 unless set). A look has an `id` (unique in the entry), a `folder` of frames, and `frames`: single frames from anywhere in the mod, which win over the folder's. |
| `scale` | Size against the game's soldiers: 1 unless set (0.8 for children, say). |
| `speed` | Game pixels a second: 30 unless set (the game's horses go at 35). Scared, they run three times as fast. |
| `health` | 100 unless set. A stray bullet takes 26 to 60. |
| `stray` | The chance in 100 that a missed shot hits a civilian in its path: 30 unless set. |
| `penalty` | `{ xp }`: experience taken from the soldier who kills one. |
| `hidden` | `{ unit, class, chance, range }`: fighters among them, below. |

**Frames.** A look's folder holds frames named like the game's soldier frames. Each is shown at the size of the game's frame of that name, so soldier art fits, 2x too ([Unit art](#unit-art-unitsunit)).

| Frame | When | Without it |
|---|---|---|
| `idle` | Standing and walking | needed |
| `scared` | Fleeing; shown at `idle`'s size | runs in `idle` |
| `pinned` | Down for 3 to 5 seconds when gunfire or a blast comes within 100 | does not drop |
| `dead` | Dead | lies down in `idle` |
| `deadBBQ` | Burnt to death | the soldiers' own |
| `buringMan1` to `buringMan4` | Burning (the game's own spelling) | the soldiers' own |

The living cast the soldiers' shadow. `qm lint` warns of a missing `scared` or `dead` frame.

**What they do.**

- **Wander and flee.** Each wanders near where it started. A shot at a soldier within 150 of it, one fired from within 75 or a blast within 300 sends it running away for 6 to 10 seconds. Soldiers never aim at them.
- **Stray shots.** A missed shot from a soldier or a vehicle's machine gun flies on up to 150 past its target; the first civilian near its line is hit by the `stray` chance.
- **Explosions** do the game's damage to animals, given line of sight to the blast (buildings give no extra shelter): killed within half the blast radius, up to the fragment damage within fragment reach, and up to a third of it out to twice that reach. An artillery air burst does up to 35 within 300.
- **Fire** works as on soldiers: each second a fire hurts those in reach and may set them alight; a flamethrower lights those in its cone within 300. The burning run about until they die, leaving the soldiers' burnt body. Bodies in a fire burn too; the living flee fires.
- **The dead** stay until the next map. A soldier who kills one by shot, explosion or flame loses `penalty` experience, shown over his head; a mine or other blast or fire with no soldier behind it costs no one.

**Hidden fighters.** With `hidden`, each civilian of the entry is a fighter by `chance` in 100 (0 unless set). Within `range` (250 unless set) of one of your soldiers, he has one chance in four each second to become an enemy soldier of `unit` (`base` unless set; the units of [`[[waves]]`](#the-enemys-waves-waves)) and `class` (`gunner` or `sniper`). Killing one before that costs no `penalty`.

**Battles and saves.** The groups come as each battle starts. The save keeps them where they were; without QuarterMaster it still loads, with no civilians.

**Factions.** A `faction.toml` of either side can have `[[civilians]]` with its own frames, present while the faction is played, alongside any mod's.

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
| `QM.Civilians.list()` | Those on the map, the dead too, each with `x`, `y`, `health`, `look` (its id), `dead`, `burn` (on fire), `bbq` (burnt), `hidden` (an unrevealed fighter) and `gone` (a revealed one). |
| `QM.Civilians.spawn(x, y[, owner[, look]])` | Adds one at x, y from the first group of `owner` (a mod or faction id; any group if not given), with the look of that id or one picked by weight. Returns it, or `nil`. |
| `QM.Civilians.hurt(c, amount[, by])` | Takes `amount` health from one, as a hit from `by` (a soldier or vehicle). |
| `QM.Civilians.scare(x, y[, radius])` | Sends those within `radius` (300 unless given) running from x, y; those within 100 with a `pinned` frame drop first. |
| `QM.Civilians.burn(c[, by])` | Sets one alight, as a flame from `by` (a soldier). |
| `QM.Civilians.reveal(c)` | Makes a hidden fighter show himself now. Returns the enemy soldier, or `nil`. |
| `QM.Civilians.add(owner, list)` | Adds groups written as `[[civilians]]` entries; each look's `frames` are images or game image names. |
| `QM.Civilians.groups` | Every group. |

Needs `civilians` in `qm_features`.

---

<!-- group: Faction mods -->

# Faction mods (`faction.toml`)

A faction mod puts a different army on one side of the game: one data file, `faction.toml`, plus art and sound, and no code. Faction support is built into QuarterMaster, so players need nothing else.

The next pages cover [art and sound](#faction-art-and-sound) and [vehicles and weapons](#faction-vehicles-and-weapons); [weapon behaviour](#weapon-behaviour) and [classes and skills](#classes-and-skills) are open to any mod, so they have their own pages.

## The idea

The game checks a unit's side (`allied` or `axis`) in hundreds of places, so a faction **takes over** a side instead of adding a third. Your soldiers are still "allied" to the game; only their frames, weapons, classes, names, voices, text and vehicle skins change. Every game rule still works, anything you leave out stays vanilla, and turning the mod off restores the vanilla game, saves included.

Game files: `includes/urb_engine.lua` (`createAlliedSoldier`), `includes/ai.lua` (`spawnAxisTroops`).

## Starting one

```bash
qm new example_army "Example Army" --template faction
```

This makes a `faction.toml` that takes over the Allied side under a new name. Every other part has its own template, which the Mod Engine's **Add example** adds ([Starting from a template](#starting-from-a-template)). To check your work:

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
side_name = "Example"        # optional: the word the game uses for the side
```

That is a complete faction that changes nothing; each section you add changes one thing. Paths are relative to the mod folder.

The other pages write a side's keys at the top level, as here; a file for both sides uses blocks instead ([Both sides in one file](#both-sides-in-one-file)).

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

[faction.names]
last = ["Brandt", "Vogel", "Keller"]

[[faction.vehicles]]
reskin = "panzer4"
name = "Example Tank"
```

- **In a block:** who the side is (`id`, `name`, `replaces`, `side_name`, `description`) and its own keys: `units`, `spawn_swap`, `names`, `voices`, `vehicles`, `vehicle_variants`, `ranks`, and on the Allied side `classes`, `[[skills]]` and `[intro]`. Its tables take `faction.` in front (`[faction.units.base]`) and belong to the block above them.
- **Shared, at the top level:** `[[weapons]]`, `[weapon_kinds]`, `[buffs]`, `[perks]`, `[abilities]`, `[conditions]`, `[resources]`, `[pools]`, `[[explosions]]`, `[[ordnance]]` (with its reskins), `[launchers]`, `[sprites]`, `[sounds]`, `[sound_lines]`, `[text]`, `[strings]` and `[hooks]`. `qm faction check` flags any of these in a block. A weapon reaches one side through that side's [`spawn_swap`](#swapping-a-weapon-everywhere-spawn_swap).
- **Once per file:** `[campaign]`, `[[waves]]` and `[[civilians]]`, at the top level or in one block. Wherever written, the Campaign's maps go to the Allied side and the waves to the German side.
- **Ids:** a save stores and a profile picks a side by its `id`. The first block's `id` also names the shared entries (a new perk is `<that id>:<key>`), so don't reorder the blocks once the mod is out.
- **Ordnance:** `replaces` stands in on every side the file holds; `sides` narrows it.
- **Picking:** each side is picked separately, so this mod's Germans can run with another mod's Allies. The shared part then drops the other side's weapon pools (the Allies' `allied`, `allied_sniper`, `grunt`, `para`, `resistance` and `smg`; the Germans' `axis` and `axis_crew`), including weapons put there by `loot_side`, and that side's voices in `[sound_lines]`. With the Allies out, `[[ordnance]]` entries lose their class `skill` but stay. The log names what was dropped.
- **Hooks:** the hooks file loads once; `on_enable` is called once per side in play.
- **Messages** from `qm faction check` prefix the second block's keys with its side, such as `axis.ranks.sarge`.

A one-sided file can be one `[[faction]]` block or the short form above. Blocks need `faction_blocks` in `qm_features`.

**The older form** still loads: the top level is the side the file `replaces`, and an `[allied]` or `[axis]` table is the other side. That table takes a block's keys except `replaces`; an `id` in it needs `faction_blocks`, and without one the side shares the file's `id`. This form needs `faction_sides` in `qm_features` and cannot be mixed with blocks.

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
vehicles = ["Old Faithful", "Lucky Seven"]     # vehicle call signs
french = { last = ["Martin", "Bernard"] }      # names for the french unit
units = { grunt = { last = ["Hill", "Ward"] } }  # a unit's own: the soldiers a truck drops
```

Lists suit a few names, `first_file` and `last_file` many (`vehicles_file` for call signs). `units` takes the same keys for three units: `grunt` (soldiers a truck drops, and others the game sends to fight on their own; a crew bailing out is named after its vehicle), `para`, and `french` (same as `french` above). Other units use `[names]` itself.

On the Axis side the names go to the German commander, as vanilla German soldiers have none; `french`, `units` and `vehicles` are ignored.

Game files: `includes/urb_engine.lua` (`batiseur`, `firstNamer`, `batiseurAirborne`, `frenchNamer`).

Template: [`faction-names-text`](#starting-from-a-template).

## Text: `[text]`

Any game string, by its name in `includes/localisation.lua`:

```toml
[text]
mouseOverRifleSpec = "Rifleman, the backbone of the Example Army"
```

Text written into the game's code (sector names, "DDAY +") needs [`[strings]`](#text-written-into-the-code-strings), which a faction also takes.

Game files: `includes/localisation.lua`.

## The opening: `[intro]`

The opening's date and unit (on the landing's opening card, or on black when the first battle is on [another map](#campaign-maps-campaign)), your own lines under the game's opening logo, and the war's years.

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
| `lines` | Under the game's logo as it starts, centred, fading with the logo; about four fit. Either side; the Allied faction's come first. |
| `years` | Replaces the game's 1944 and 1945 in a fallen soldier's years ("A. Smith, 1922 - 1944", over him and in the memorial); his age is kept. One year, or two such as `[1944, 1945]`: the second stands for the game's 1945, which a soldier who falls from Campaign step 208 (in the Ardennes) on has, over him and in the memorial (one who burns to death has the first year over him). Allies only. |

Needs `faction_intro` in `qm_features`.

Game files: `includes/landingSequence.lua` (`Landing.briefing`), `includes/menuIntro.lua` (`Intro.draw`), `includes/campaignMemorial.lua` (`Memorial.record`), `includes/memorialView.lua` (`View.epitaph`), `includes/urb_engine.lua` (`death`).

## Ranks: `[ranks]`

Rank names shown before a soldier's name (also on the memorial and among a battle's best soldiers), and what a promotion gives:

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
| `soldier` | Ranks 0 to 3; the game's are Private, Private First Class, Corporal and Sergeant. New soldiers start at 0; each promotion is one up. |
| `officer` | Ranks 0 to 3; the game's are Second Lieutenant, First Lieutenant, Captain and Major. |
| `recruit`, `cadet` | No rank yet (the game's Recruit and Cadet). Defaults to the list's first name. |
| `sarge` | The Sarge's title: his name, and the word in the game's lines about him ("HEADS UP, SARGE IN THE AO!!", the Call Sarge button, the Mentor perk). A Sarge from an earlier save still counts as the Sarge. Allies only. |
| `promotion_skill` | Combat skill gained at promotion to ranks 1, 2 and 3, each 0 to 100; the game's are 5, 10 and 15. A class's own promotion bonus (the Sniper's) is unchanged. Allies only. |

A list holds up to four names; a shorter one keeps the game's for the rest. The promote buttons are `[text]` (`rankText_1` to `rankText_3`); the badges are `[sprites]` (`rank_0` to `rank_3` soldiers, `rank_4` to `rank_7` officers).

Needs `ranks` in `qm_features`, and `promotion_skill` for that key.

Game files: `includes/urb_engine.lua` (`soldierRankTell`, `promoSelectButton`, `deploySarge`), `includes/localisation.lua`, `main.lua` (`love.load`).

Template: [`faction-names-text`](#starting-from-a-template).

## Game data in a faction

A `faction.toml` takes `qm.toml`'s [game-data tables](#game-data-qmtoml), with the same keys and feature names: [`[buffs]`](#buffs-buffs), [`[perks]`](#perks-perks), [`[abilities]`](#commander-abilities-abilities), [`[conditions]`](#battle-conditions-conditions), [`[campaign]`](#campaign-maps-campaign), [`[[waves]]`](#the-enemys-waves-waves), [`[[civilians]]`](#civilians-civilians), [`[[ordnance]]` and `[[explosions]]`](#ordnance-ordnance-and-explosions), [`[pools]`](#random-pools) and [vehicles' numbers](#numbers-glancing-blows-and-swaps). The differences:

- **Active only with the faction** picked for its side.
- **Names:** a new buff, perk, ability, condition, ordnance or resource is `<faction id>:<key>` in Lua, not `<mod id>:<key>`. The faction's own tables name them by key.
- **Icons and images** are files relative to the mod folder; no `icon_files` needed.
- **Side:** perks, abilities, conditions, Campaign maps and class skills are the Allied player's, so an Axis faction's are never used. `[[waves]]` are the enemy's: an Axis faction's come ahead of other mods' (its soldiers by Classic wave and Campaign sector, in its art); an Allied faction's are never used. [`[[civilians]]`](#civilians-civilians) work on either side, in the faction's frames. [`[resources]`](#resources-resources) are kept by the faction's own side unless an entry sets `side`.
- **Ordnance:** `replaces` without `sides` covers the sides the faction holds (both, in a [two-sided file](#both-sides-in-one-file)). On its own side, a faction's stand-in for a game grenade or fire support beats another mod's `qm.toml` whatever the load order. On a side it doesn't hold (say, the Germans' contact grenade from an Allied faction), it applies only while no other mod's faction holds that side.
- **Buffs** also come from the faction's weapons, kinds, classes and skills ([below](#buffs-from-classes-and-skills)), and can use [QuarterMaster's numbers](#quartermasters-buff-numbers) (`plates` for body armour) or be [held by a unit or rank, or given as an aura](#auras-unit-and-rank-buffs).
- **Abilities and conditions** work as in `qm.toml` ([reveal, heal, reinforce, limited uses](#reveal-heal-reinforcements-and-uses); [game numbers, darkness, blocked call-ins](#game-numbers-darkness-and-blocks); [objects on the map](#objects-on-the-map-map-and-place); [objectives](#objectives-what-the-squad-has-to-do)), drawn with the faction's images. `[map]` stays `qm.toml`'s alone.
- **`[sprites]`** can give the map's cars, buildings and trees [other looks](#variants-other-looks-for-map-objects) with `variants`.
- **[Map types](#map-types-map_types)** are `qm.toml`'s alone; a faction's `[campaign]` entry can name one as its `builder`.
- **[Grenade reskins](#reskinning-the-games-grenades)** are a faction's alone.

Feature names: `ordnance` for `[[ordnance]]` (not `ordnance_tables`), and `ordnance_replaces` for `replaces`. QuarterMaster 2.2.0's keys still work, each read as `replaces` with one name: `replaces_mortar = true` is `replaces = "mortar"`, and likewise `replaces_frag`, `replaces_rifle_grenade`, `replaces_artillery`, `replaces_bombing` and `replaces_strafing`; `replaces_drop = true` is `replaces = "supply_drop"`.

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

| On | Held by |
|---|---|
| A weapon or kind | The soldier while the weapon is in his hands. `buff = { penetration = 35 }` takes 35 off the chance the target's cover stops the shot. A behaviour key, so `QM.Weapons` sets it too. |
| A class (`[classes.<slot>]`) | Every soldier of the class. |
| A skill (`[[skills]]`) | The soldier, when clicked. With `buff_radius`, everyone within that distance, himself included; `buff_targets` picks `"allies"` (default), `"squad"` (the player's soldiers), `"enemies"` (a debuff: numbers below 0) or `"all"`. |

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

function H.on_soldier_created(dude, unit, side)  -- unit is "base", "sarge", ... (the units table of Unit art)
  if unit == "base" then dude.speed = dude.speed + 5 end
end

function H.on_weapon_created(weapon, tag)        -- after every weapon is built
end

function H.on_vehicle_created(vehicle, tag, side) -- each vehicle of a side any faction holds (check
                                                  -- side), once its numbers are set
  if tag == "sherman" then vehicle.smoke = vehicle.smoke + 2 end
end

return H
```

`on_soldier_created` and `on_vehicle_created` also run for a side another mod's faction holds, so check `side`. For more than these hooks, add an ordinary `qm.toml` beside `faction.toml` ([Changing game code](#changing-game-code-qmtoml)). For kills, deaths, promotions and battle results, use [`QM.Events.on`](#kills-promotions-and-battle-results).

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

`QMFactions` exists only while a faction is active, so test for it first.

Template: [`faction-reader`](#starting-from-a-template).

## Players, profiles and saves

- **One faction per side.** When a profile enables two for one side, the player picks one in the launcher's Assets view; without a pick, the higher `load_priority` wins and the log names the other. A pick survives load-order changes. An Allied and an Axis faction together are fine.
- **Players can override files.** In the Assets view a player can put another mod's file, or the game's, over any one of the faction's images, sounds or voice lines.
- **Faction art survives a reload:** when the game loads a file again, it gets the faction's version.
- **Save data:** a faction's [`[hooks]`](#code-hooks) code can keep its own values with [`QM.Save`](#mod-data-in-the-save-qmsave).
- **Saves follow the faction.** On load, a weapon of its side whose tag `spawn_swap` maps becomes the swapped weapon, and a faction weapon takes its current numbers, so updates reach a Campaign in progress.
- **Saves stay loadable.** Without its faction, a save gets the vanilla class unlocks back, and weapons the game doesn't know become their base weapon (`based_on = "m3"` becomes an M3). Weapons from other loaded mods are left alone.
- The launcher's mod list shows a faction mod as "Replaces the Allies", "Replaces the Germans" or "Replaces the Allies and the Germans".

## What a faction can't do

A third side, new class slots, new vehicle types (a vehicle with behaviour of its own), and the German side's spawn roles. Later schema versions may add some; `schema = 1` files will keep working.

**Modes.** A faction applies in every [game mode](#game-modes): the Campaign's squad, Classic's soldiers and reinforcements and the enemy's waves all come from the game's soldier makers (`createAlliedSoldier`, `spawnAxisTroops`). Its classes and skills are for the Campaign and Mazocore, its battle conditions for the Campaign only. A condition, `place` entry, wave or civilians entry with `where` comes only in the Campaign; outside it, a look or object variant ignores its `where`.

Game files: `includes/urb_engine.lua` (`createAlliedSoldier`), `includes/ai.lua` (`spawnAxisTroops`).

---

# Faction art and sound

A faction's soldiers, other images and sounds, kept in its folder and named in `faction.toml`. `QM.Art` gives any mod the same unit looks from Lua.

**Modes.** Every [game mode](#game-modes), on the side's soldiers, reinforcements and waves alike. A unit look with `where` follows it in the Campaign and can come anywhere outside it.

## Unit art: `[units.<unit>]`

One folder per unit, one image per animation frame, named after the frame (`idle.png`, `aim.png`, `reload1.png` ...).

| Unit | Side | Who they are |
|---|---|---|
| `base` | Allied | Riflemen |
| `sarge` | Allied | The sergeant |
| `para` | Allied | Paratroopers |
| `french` | Allied | The French Resistance |
| `grunt` | Allied | First Div: the AI's riflemen (troops off a truck, reinforcements in some modes). Drawn with the sergeant's images, so replacing his in `assets/` changes theirs. |
| `tank_crew` | Allied | A tank's crew who abandon it. The game makes them First Div riflemen; QuarterMaster marks them so they can be dressed apart ([crews](#crews-who-leave-their-vehicles-qmcrews)). Each frame it lacks is First Div's. Needs `crews` in `qm_features`. |
| `base` | Axis | Soldiers. The game draws its Pioniers (riflemen with engineer gear) with frames of their own in most poses, so yours do not show on them there. |
| `officer` | Axis | Officers |
| `volks` | Axis | Volkssturm |
| `ss` | Axis | Waffen-SS |
| `fj` | Axis | Fallschirmjäger |
| `feld` | Axis | Feldgendarmerie |
| `luft` | Axis | Luftwaffe troops |
| `jager` | Axis | Jäger |
| `vg` | Axis | Volksgrenadiers |
| `crew` | Axis | A German tank's crew who abandon it. The other crews who leave a gun or vehicle are riflemen of their side (`base`). Allied ones have the crew class: dress them with `[classes.crew]`. German ones have it only in some cases. |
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

`copy_from` fills missing frames from another unit as that unit is drawn, its copies included: `copy_from = "sarge"` gives your sergeant's frames, then the base frames he copies.

Files that match no frame name are reported and skipped. A frame of any resolution is shown at the size of the vanilla frame it replaces ([Image resolution and size](#image-resolution-and-size)), so keep its proportions or it stretches.

**Frames of another size.** `own_size = true` shows the unit's frames at their files' pixel size (one file pixel per game pixel), centred where the game draws them: a longer rifle, a wider pose. Units wearing an `own_size` `base` ([below](#unit-art-unitsunit)) show it that way too. A frame with its own `[sprites]` rule follows the rule, and `qm faction check` names it. Needs `unit_own_size` in `qm_features`.

**Units you leave out wear your `base` art**, First Div (`grunt`) included (`tank_crew` wears First Div's), so elite troops, crews and reinforcements match your army. `copy_from = "sarge"` on `grunt` draws them as your sergeant, as the game does. A frame `base` lacks keeps the game's image, such as the Jäger's run (`jagerMove`); to dress it, give `[units.jager]` that frame and `copy_from = "base"`.

A frame worn from another unit (left out, or through `copy_from`) keeps the size of the game frame it was made for, centred where this unit's is drawn, since some game frames differ (the Jäger's and Volkssturm's parry is 49x57, the Axis riflemen's 100x100). `keep_game` keeps a unit as the game draws it:

```toml
[units.french]
keep_game = true                                  # the game's French Resistance, not your base art

[units.grunt]
copy_from = "sarge"                               # First Div drawn as your sergeant, as the game does
```

`qm faction check` lists the units that take your base art. Without a faction, replace a unit's images in `assets/` by file name (`sprites/ss_idle.png`, [Replacing art and sound](#replacing-art-and-sound-assets)). `keep_game`, or a section or `copy_from` naming a unit added in QuarterMaster 2.4.0 (`grunt` and the Axis units from `ss` on), needs `faction_unit_tags` in `qm_features`.

Game files: `main.lua` (`allied_idle`, `grunt_idle`, `jager_parry`), `includes/drawFiles.lua` (`drawState0`).

Template: [`faction-art`](#starting-from-a-template).

### Art variants and class looks

Variants are other looks for a unit. Each soldier gets one by weight when first drawn and keeps it, in the save too. A class look is drawn on every soldier of that class:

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
| `id` | The variant's name: letters, digits and `_`. Kept in the save. |
| `weight` | How often it comes among the unit's variants: 1 unless set. |
| `folder`, `frames` | Its frames, as the unit's. Frames it leaves out are the unit's. |
| `where` | Where in the Campaign it comes ([`where` block](#where-in-the-campaign-where)); anywhere outside one. A sector's weight in `where` overrides `weight`; `"always"` makes it the only variant there. |

The unit itself comes among its variants only with a `weight` on its `[units.<unit>]`; otherwise every soldier wears a variant. Units wearing a unit's art ([above](#unit-art-unitsunit)) wear its variants too. Variant and class look frames take the size of the unit's frame of that name, so art at twice the scale fits.

A class look's frames come ahead of the soldier's unit and variant; frames it leaves out are theirs. It follows his class, so a rifleman made a medic is drawn as a medic. `units` limits it to those units and the units wearing their art, so a medic look for your army stays off your allies' medics. Class looks are Allied only, as classes are.

A corpse keeps the soldier's look. With the mod gone, a save's soldiers are drawn as the game's. `qm faction check` lists the frames a variant leaves to its unit. In Lua: [`QM.Art`](#unit-art-qmart). Needs `unit_art` in `qm_features`.

### Frame names

All units have: `idle`, `aim`, `fire`, `parry`, `pinned`, `pinCover`, `call`, `observe`, `dead`, `proneAim`, `proneFire`, `unjam1`-`unjam2`, `attack1`-`attack4`, `fragThrow1`-`fragThrow3`, `faustToss`, `reload1`-`reload10`, `buringMan1`-`buringMan4` (the game's spelling).

| Unit | Also has |
|---|---|
| Allied `base`, `para`, `french` | `deadBBQ`, `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Allied `sarge`, `grunt` | `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `smoking1`-`smoking2` |
| Axis `base`, `ss`, `fj`, `feld`, `luft`, `frie` | `deadBBQ`, `bazooka1`-`bazooka3`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Axis `officer`, `volks`, `jager`, `vg`, `crew` | The same as Axis `base`, plus `jagerMove` |

Any unit, variant or class look can also have `bailout`, a frame the game has none of: a crewman is drawn with it for a moment (0.6 seconds) as he climbs out of his vehicle, at the size of his unit's `idle` frame. Without one he is drawn in his frame of the moment. Needs `crews` in `qm_features`.

A launcher round's [`pose`](#launchers) adds `<pose>_bazooka` and `<pose>_bazookaFired` to every unit. A frame with a held launcher can have a `<frame>_over` frame ([Held launchers](#held-launchers-launchers)).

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
| `grip` | `[x, y]`: the pixel of the image put on the hold point. Its centre unless set. |
| `hold` | In `[units.<unit>]`, a variant or `[classes.<class>]`: frame name to `[x, y]`, the frame file's pixel where the grip goes; `[x, y, turn]` also turns the launcher `turn` degrees clockwise; `false` for none. |

The launcher he holds:

| Frames | Launcher |
|---|---|
| `bazooka`, `bazookaFired` | The launcher round he fires, else `bazooka` |
| `bazooka1`, `bazooka2` (the AI aims, then fires) | By what he carries: `fliegerfaust`, `shrek`, `improved_faust`, else `faust` |
| `faustFired` (the player's shot) | The one he fired |
| `<pose>_bazooka`, `<pose>_bazookaFired` | The round with that [`pose`](#launchers) |

Without a `[launchers]` entry for it, a launcher in the Panzerfaust frames is drawn as `faust`, one in the bazooka frames as `bazooka`. `bazooka3` and `faustToss` (the throw) are drawn as they are.

The launcher takes the scale of its frame, so one drawn at the frames' resolution fits, at twice the size too. It turns with the soldier and shows in his shadow. A `<frame>_over` frame from the same look (`bazooka1_over.png`) is drawn over it: fingers round the grip, a helmet rim.

Variants and units wearing a unit's art use its hold points unless they have their own. A faction's launchers show only in its own soldiers' frames. `qm faction check` reports unknown ids, hold points on frames that hold no launcher or have no file, and hold points with no `[launchers]`. In Lua: [`QM.Art.launcher` and `QM.Art.hold`](#unit-art-qmart). Needs `held_launchers` in `qm_features`.

Game files: `main.lua` (`allied_bazooka1`, `allied_faustFired`), `includes/ai.lua` (`infantryUpdate`, `infantryVsVehicle`), `includes/urb_engine.lua` (`zooking2`, `zooking4`).

Template: [`faction-art`](#starting-from-a-template).

## Unit art: `QM.Art`

A faction's [unit variants and class looks](#art-variants-and-class-looks), set from Lua by any mod.

```lua
QM.Art.variant("sarge", "desert", { weight = 3, images = { idle = desertIdle, aim = "desert_aim" } })
QM.Art.base("sarge", 1)                                  -- the sergeant as himself, now and then
QM.Art.class_look("medic", { images = { idle = medicIdle } })
```

| Function | Does |
|---|---|
| `QM.Art.variant(tag, id, keys)` | Another look for a unit, by game tag (`allied`, `sarge`, `para`, `french`, `grunt`, `axis`, `officer` ...). Keys: `weight`, `where`, `images` (frame name to an image or an image's name). Returns the look's name. |
| `QM.Art.base(tag, weight)` | How often the unit comes as itself among its variants (0 unless set). |
| `QM.Art.class_look(class, keys)` | A class's look (`rifle`, `medic`, `gunner` ...). Keys: `images`, `side` (`"allied"` unless set), `tags` (unit tags it is drawn on; all unless set). The last set that fits a soldier is drawn; one set again for the same tags replaces the old. |
| `QM.Art.launcher(id, keys)` | A [held launcher](#held-launchers-launchers): `image`, `fired` (an image or its name) and `grip` (`{ x, y }`). A faction's own come first in its soldiers' frames. |
| `QM.Art.hold(tag, frames)` | A unit's hold points: frame name to `{ x, y }`, `{ x, y, turn }` or `false`. `QM.Art.variant` and `QM.Art.class_look` take a `hold` table too. |
| `QM.Art.pick(soldier)` | His look's name, picked now if not yet (`soldier.qmArt`; `false` is the unit's own). |
| `QM.Art.image(instance, suffix, soldier)`, `QM.Art.name(instance, suffix, soldier)` | The image a soldier or vehicle is drawn with for a frame or part (`"_idle"`, `"Body"`), and its global name. With `soldier` true: class look, then variant (picked now if not yet), then the game's. Without it, only an already picked variant counts, as for a vehicle. |

Frames a look leaves out are the unit's. Images take the size of the unit's frame they stand in for; one given by name keeps its own. A launcher's [`pose`](#launchers) frames go in `images` by name (`rocket_bazooka`, `rocket_bazookaFired`); a unit's own are the globals `<tag>_<pose>_bazooka` and `<tag>_<pose>_bazookaFired` (`allied_rocket_bazooka`). Needs `unit_art` in `qm_features`; `QM.Art.launcher` and `QM.Art.hold` need `held_launchers`.

## Crews who leave their vehicles: `QM.Crews`

The game makes a crewman on foot wherever one leaves a vehicle: a tank abandoned; a gun's or light vehicle's crew knocked out, stunned or burnt out; a gun out of shells or with the enemy close; a car's driver. With `crews` in `qm_features`, or a faction that dresses `tank_crew` or draws a `bailout` frame, QuarterMaster marks each one as he is made:

- `soldier.qmCrew = 1`: a crewman. [`soldier_spawned`](#game-events-qmevents) gives his kind as `"crew"`.
- `soldier.qmUnit = "tank_crew"`: an Allied tank's crew. The game makes them First Div riflemen (tag `grunt`); the mark draws them with [`[units.tank_crew]`](#unit-art-unitsunit) and its variants, and `held_by = { units = ["tank_crew"] }` gives them a [buff](#buffs-and-perks).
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
| `QM.Crews.TIME` | How long the `bailout` frame shows, in seconds: 0.6. |

`QM.Art.variant("tank_crew", id, keys)` gives the tank crew looks from Lua; a mod that isn't a faction dresses them that way.

Game files: `includes/vehicleEngine.lua` (`abandonDecision`), `includes/urb_engine.lua` (`createExplosion`, `blendkorperEffect`, `massDecrew`, `fireUpdate`).

## Voices: `[voices]`

The voice lines of the side the faction replaces, as [sound lines](#sound-lines-sound_lines) made from a folder of recordings: one for each game voice line or set you have recordings for. Effects and music go in [`[sounds]`](#other-images-and-sounds-sprites-sounds) or sound lines.

```toml
[voices]
folder = "voices"                   # replaces lines in sounds/vo/allied (or vo/axis)
map = { hurt = "alliedHurt" }       # lets you ship hurt1.wav instead of alliedHurt1.wav
dirs = { frenchies = "voices_fr" }  # the french unit's own folder
fill_missing = true                 # the default
```

- Name files like the game's, in any letter case: `contact1.wav`, `alliedHurt1.wav`. The originals are in `sounds/vo/allied/`, `sounds/vo/axis/` and, for the French Resistance, `sounds/vo/frenchies/`. A few lines have another name in the code (`bestOfUs.wav` plays as `newGuy`, `fs_1.wav` to `fs_9.wav` as the set `enemyFJ`); the file name is enough.
- `fill_missing = true` (the default): whenever the game plays a line of a set you have recordings for, one of yours plays at random. Five `contact` recordings cover all 35 of the game's.
- `fill_missing = false`: each recording replaces only its own number (`contact3.wav` is `contact3`); the other numbers keep the game's.
- A line with no recording keeps the game's. A file matching no game line in its folder is left out with a warning listing similar game file names.
- Your own [sound lines](#sound-lines-sound_lines) for the same sounds win over the voices: a set can come up by weight, or one recording cover several sets.

In the launcher's asset list, a player can give one line of a set back to the game or another mod.

Game files: `main.lua` (`love.load`, `newGuy`, `enemyFJ`), `includes/ai.lua` (`soldierAI`).

Template: [`faction-art`](#starting-from-a-template).

## Other images and sounds: `[sprites]`, `[sounds]`

Any other image or sound (effects, music, single voice lines, icons, map objects, the interface), by its variable name in the game's code: usually the file's name (`rainSound` is `sounds/rainSound.mp3`), not always (`b17Flyby` is `sounds/b17.wav`):

```toml
[sprites]
parachuteAllied = "misc/parachute.png"
rank_1 = { file = "misc/rank_1.png", size = [18, 22] }   # the game's is 32 by 20
allied_fire = { offset = [2, -1] }                       # the soldier firing, 2 pixels right and 1 up

[sounds]
b17Flyby = "misc/plane.wav"
```

Unlike `assets/`, these apply only while the faction is active, and `qm faction check` checks them. An image is shown at the size of the one it replaces ([Image resolution and size](#image-resolution-and-size)); for another shape, like the rank stripe above, write a table:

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

Give at most one of `size`, `scale` and `like`; the other keys combine with any. `qm faction check` warns about a name the game has no image for and suggests the nearest. `new = true` marks the faction's own name and needs `new_images` in `qm_features`. An entry with only `offset`, `draw_size`, `rotate` or `flip` places the image whether it is the game's or the faction's (`allied_fire` above is the base unit's `fire` frame). The table form needs `faction_sprite_sizes` in `qm_features`.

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
| `loot_sprite` | Its loot on the ground. `at_grenade`, `molotov` and `blendkorper` fly as their loot image, so `sprite` and `loot_sprite` are one image (`sprite` wins). Not for `frag` or `rifle_grenade`, which are never loot. |
| `description` | The text over its loot. The game shows no other name over the loot, so include it. |

Each image is shown at the game's size. A [`[sprites]`](#other-images-and-sounds-sprites-sounds) entry for the same image sizes or places yours (`pack_contactFrag = { draw_size = [24, 30] }`); one with a `file` replaces the reskin's. The reskin applies to both sides while the faction is active. Other ordnance keys are left out with a warning; to change what a grenade does, add an entry with an `id` and `replaces = "contact_frag"`. Without a faction, replace the images in `assets/` ([Replacing art and sound](#replacing-art-and-sound-assets)) and the text with [`[strings]`](#text-written-into-the-code-strings). Needs `grenade_reskins` in `qm_features`.

Game files: `main.lua` (`pack_contactFrag`, `loot_contactFrag`), `includes/drawFiles.lua` (`drawState0`), `includes/localisation.lua` (`lootText_contactFrag`).

Template: [`faction-grenades`](#starting-from-a-template).

---

# Faction vehicles and weapons

Reskinned, renamed and retuned vehicles and weapons, and new weapons copied from the game's.

**Modes.** Every [game mode](#game-modes), for the vehicles the game sends and the weapons it gives. A faction's classes and skills come only where class skills do, in the Campaign ([Classes and skills](#classes-and-skills)).

## Vehicles: `[[vehicles]]`

Reskin, rename and retune a vehicle of your side. New vehicle types aren't supported: the game codes each vehicle's behaviour separately.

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

`husk` is the wreck, also on vehicles that leave another's wreck in the game (`churchill`, `howitzer`, `germHowitzer`, `landMattress`; see [A vehicle's own wreck](#a-vehicles-own-wreck)). The Mod Engine's [Make wreck](#making-a-wreck) draws a first one from your body image.

`driver`, `gunner` and `icon` take images too. Each vehicle has a set number of debris pieces (13 for the Sherman, 17 for the StuG, 2 for the bike); fewer images are spread over them, and also replace other vehicles' pieces this wreck throws; images past that number only stand in for those. Being the game's piece images, they also show wherever the game throws that vehicle's pieces ([Debris](#debris)). The Mod Engine's [Make debris](#making-debris) cuts a first set from your body or wreck image. `parts` sets any other sprite by the game's `<tag><part>` name: `parts = { SecondTurret1 = "vehicles/halftrack/second.png" }` on the `halfTrack` replaces `halfTrackSecondTurret1`. A name with no game image is never drawn, and lint suggests the nearest. Keep the game's proportions (twice the size is fine), or the image stretches and the log says so.

**Body and turret to one scale.** Each image is fitted to the box of the game's image for it, 250 by 250 for the Sherman's body and its turret, whatever the size of the file. A turret drawn on a larger canvas than the body, for a long barrel say, so comes out smaller than you drew it. Draw both on canvases of one size, the turret's pivot in the middle of its canvas, or even it out in the faction's [`[sprites]`](#other-images-and-sounds-sprites-sounds). For a 300x300 body and a 350x350 turret:

```toml
[sprites]
shermanTurret = { offset = [-20.8, -20.8], draw_size = [291.7, 291.7] }   # 350 at the body's 250/300
```

The offset is half of what the turret is over the box, to both sides. The rule also places the turrets of the vehicle's [variants](#variants-vehicle_variants). The Mod Engine's [Vehicles](#vehicles-putting-a-vehicle-together) view says when the two are apart and gives you the line.

**Vehicles with no turret.** The game never draws a turret on the `opel`, `deuce`, `clownCar`, `m5`, `howitzer`, `germHowitzer`, `pak36`, `pak38`, `nebel`, `landMattress`, `flak30`, `goliath`, `sdkfz2`, `weasel`, `bike`, `horseCart`, `ambulance`, `stug`, `wespe` and `priest`; their guns are part of the body. A `turret` image or `[sprites]` rule for their `<tag>Turret` never shows, and `qm lint` warns. Draw the gun into `body`, or add it as one of the vehicle's [`turrets`](#turrets-on-a-vehicle) (here a turret with `parent = "turret"` turns with the body).

`overlays` draws the faction's images over the vehicle, such as hatches or a machine gun that turns to its target, with the keys of [Overlays](#overlays-images-on-a-vehicle). Needs `vehicle_overlays` in `qm_features`.

`fires` and `muzzle` make the main gun fire an ordnance ([Fires](#fires-ordnance-from-a-vehicles-gun)): the faction's own `[[ordnance]]` by id, or a mod's as `"<mod id>:<id>"`. Needs `vehicle_shots` in `qm_features`.

`turrets` adds [turrets](#turrets-on-a-vehicle), their files in the faction's folder; a gun's `fires` names ordnance as above. Needs `vehicle_turrets` in `qm_features`.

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
deflect = 30                            # 30% of direct anti-tank hits glance off
deflect_behind = 0                      # but none from behind

[[vehicles]]
reskin = "jeep"
swap = { weasel = 2, none = 1 }         # wherever the game sends a jeep: a Weasel, or nothing

[[vehicles]]
reskin = "deuce"
stats = { small_arms_kill = 2, crew_hit = 40 }   # rifle fire wrecks 2 in 100, hits the crew 40 in 100
```

The keys and numbers are those of [`[vehicles]`](#vehicle-numbers-vehicles) in `qm.toml`: `stats`, `scale`, `deflect`, `deflect_behind`, `swap`, `call_signs` and [`dismounts`](#soldiers-who-ride-in-it-dismounts). They apply while the faction is active, on top of any mod's `[vehicles]`. For anything else, the [`[hooks]`](#code-hooks) function `on_vehicle_created` gets each vehicle of a side any faction holds (check `side`) once these are set. Needs `vehicles` in `qm_features`.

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
| `weight` | How often it comes among the vehicle's variants: 1 unless set. The vehicle itself comes only with a `weight` on its `[[vehicles]]` entry. |
| `name` | Shown in the vehicle tooltip. |
| `body`, `turret`, `driver`, `gunner`, `icon`, `husk`, `debris`, `parts` | Its images, as a [reskin's](#vehicles-vehicles); each left out is the vehicle's (or its reskin's). Each takes the size and place of the vehicle's own, `[sprites]` rule included: draw on the same canvas. |
| `call_signs`, `stats`, `scale`, `deflect`, `deflect_behind` | As the vehicle's, on top of them. |
| `overlays` | Its own [overlays](#overlays-images-on-a-vehicle), in place of the vehicle's; `[]` for none. |
| `fires`, `muzzle` | Its own [round](#fires-ordnance-from-a-vehicles-gun), in place of the vehicle's; `fires = ""` for the game's gun. |
| `turrets` | Its own [turrets](#turrets-on-a-vehicle), in place of the vehicle's; `[]` for none. |
| `dismounts` | Its own [riders](#soldiers-who-ride-in-it-dismounts), in place of the vehicle's. |

A variant behaves as its vehicle (guns, AI, side). A weapon's [`vehicle_damage`](#weapon-behaviour-weapon_kinds) can name a variant by id. A save keeps each vehicle's variant; with the mod gone, they are drawn as the game's. Needs `vehicle_variants` in `qm_features`.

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
| `tag`, `based_on` | A new weapon's tag, and the vanilla weapon it copies stats from. |
| `name` | The weapon's name. |
| `description` | The squad screen text; the `name` if unset. |
| `top_sprite`, `side_sprite` | The weapon from above (in a soldier's hands) and from the side (in menus). The game's are 100 by 100, the gun from above with its muzzle down, from the side with its muzzle left. A reskin's take the size of the game's; a new weapon's are shown at their own pixel size, so draw them at 100 by 100. |
| `mag_sprite` | The magazine dropped on reload: one of the game's (`genericMag`, `m3Mag`, `g43Mag`, `mg15Mag`, `ammoBox`, `ammoPan`, `barMag`, `brenMag`, `tommyMag`, `m1CarbineMag`, `mp40Mag`, `stgMag`, `ppshMag`), an image file, or a `[sprites]` name for an image several weapons share. |
| `sound` | The firing sound: a game sound's name, no slash or dot (`"springfieldSound"`); a file (`"weapons/example_rifle.wav"`); or a path with no number or extension (`"weapons/example_smg"`), which takes `example_smg1.wav`, `example_smg2.wav` ... for the game to vary between. |
| `stats` | Any of `action` (`"semi"`, `"bolt"`, `"auto"`), `class` (`""`, `"smg"`, `"lmg"`, `"atRifle"`), `ammo`, `maxAmmo`, `range`, `damage`, `recoil`, `bulk`, `rof`, `rofTime`, `jam`, `rgCapable` (0 or 1: fires rifle grenades). The rest keep the base weapon's values. |
| `loot_side` | `"allied"` or `"axis"`: a new weapon also drops as that side's loot. |
| `pools` | Random pools a new weapon joins. |
| `kind` and the behaviour keys | How the weapon behaves: [Weapon behaviour](#weapon-behaviour-weapon_kinds). |

Game files: `includes/urb_engine.lua` (`weaponCreator`), `includes/particlesSystem.lua` (`addParticle`), `includes/localisation.lua` (`weaponText_m1`).

Template: [`faction-weapons`](#starting-from-a-template).

### Random pools

A faction's [`[pools]`](#pools-pools) tables apply while it is active; a new weapon joins pools with its `pools` key. Weapons another mod's Lua adds to a pool's function stay in: the faction still calls that function and draws again only when it returns a weapon the faction removed. A weapon pool with `only` or `weights` draws from its own list alone.

Game files: `includes/urb_engine.lua` (`getRandomGruntGun`, `getRandomGermGun`, `getRandomSMG`).

### Swapping a weapon everywhere: `[spawn_swap]`

The game hands out weapons by tag in about 300 places. `spawn_swap` replaces one with another wherever your side receives it:

```toml
[spawn_swap]
tommy = "example_smg"
```

The tag really changes, so the game's checks for the old tag stop matching. `qm faction check` says how many checks each swap affects (`k98` has 18, `shotgun` 9, `m1` 3; most have none). Prefer a reskin when it does the job.

Game files: `includes/urb_engine.lua` (`weaponCreator`), `includes/ai.lua` (`createFJs`, `createFelds`).

### Standard issue: `[standard_issue]`

The game's Standardization battle condition (`standardization`) takes foreign guns away as the battle starts: each soldier with one gets an M1, a gunner a BAR. What counts as foreign is a list in the game's code (German weapons, the SVT-40, the PPSh-41 and a few more), so a faction that hands those out loses them. With this table the faction decides:

```toml
[standard_issue]
keep = ["ppsh41"]                          # anyone may keep these
default = "m1"                             # handed to a class not named below
classes = { gunner = "bar", scout = "m3" } # and to these
```

A soldier keeps the weapons in `keep` and his [class's](#classes-classesslot-allied-side) own: its `start_weapon`, its `unlocks` and what it is issued here. Any other weapon on the game's list, or the training Springfield, becomes his class's issue, or `default` (without one, the game's M1 or BAR). Intel soldiers and those with the Golden Boy perk keep theirs, as in the game. It is for the Allied side: battle conditions are the player's. In a file with `[[faction]]` blocks it goes at the top level or in the Allied block. Needs `standard_issue` in `qm_features`.

Game files: `includes/bcChecks.lua` (`menu_goButton`), `includes/urb_engine.lua` (`nonStandard`).

---

<!-- group: Code and Lua -->

# Changing game code (`qm.toml`)

A patch finds a line in a game file and puts your code before it, after it, or in its place.

In [debug mode](#debug-mode), Ctrl+Shift+D writes every game Lua file to `Mods/qm/game-dump/`. Without debug mode, the folder holds only the files your mods patch, unpatched.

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
| `target` | The game file, such as `"main.lua"` or `"includes/urb_engine.lua"`. A list patches several: `["includes/ai.lua", "includes/urb_engine.lua"]`. |
| `pattern` | The line to find, ignoring leading and trailing spaces. `*` matches any run of characters, `?` one character. Several lines match consecutive lines. |
| `position` | `"before"` or `"after"` inserts the payload next to the match; `"at"` replaces the matched lines. |
| `payload` | The code to insert. |
| `match_indent` | `true` indents the payload like the matched line. |
| `times` | How many matches to patch, from the top; default every match. Any other count warns, and extra matches are left alone. Alias: `expect`. |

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
| `pattern` | A regular expression in Rust `regex` syntax. `^` and `$` match at line starts and ends. |
| `root_capture` | The group, by name or number, that `position` applies to; default the whole match. |
| `position` | `"at"` replaces the match or group; `"before"` and `"after"` insert beside it in the line. |
| `payload` | Text to insert. `$1`, `$name` or `${name}` insert a group's match. |
| `line_prepend` | Text put at the start of each payload line, usually a captured indent: `line_prepend = "$indent"`. |
| `verbose` | `true` ignores spaces and line breaks in the pattern, so a long one can span several lines. |
| `times` | As for pattern patches. |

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
| `name`, `description` | Shown in the launcher's Patches tab. |
| `priority` | Overrides the mod's priority for this patch. Lower runs first. |
| `before`, `after` | Patches to run before or after: ids, `mod_id:patch_id`, or `mod_id:*` for all of a mod's. |
| `requires` | Patches this one needs; if one didn't apply in the same game file, this one is skipped ([A patch that needs another patch](#a-patch-that-needs-another-patch)). |
| `on_failure` | When the patch finds no match, or a count other than `times`: `"warn"` (default: log and carry on), `"skip_patch"`, `"skip_mod"` (skip this mod's remaining patches on that game file) or `"abort"` (stop the game with an error). |

### Order

Patches on one file run by priority, lowest first. A mod's priority comes from the player's profile, else `load_priority` in `mod.json` (default 50); `priority` under `[manifest]` counts only for a mod without `mod.json` (default 0 there), and `qm lint` warns about one set beside a `mod.json`. Order matters when one patch changes a line another looks for. Two mods inserting at the same line both apply; [Working with other mods](#working-with-other-mods) covers whose goes on top.

## Variables: `[vars]`

Text in `[vars]` fills in wherever a payload has `{{qm:name}}`, keeping a tunable number in one place:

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

All mods share one set of variables: a later mod's value wins, and the launcher warns when two differ, so start names with your mod id. Names take letters, digits and `_`; values are text. An unknown name stays as written, with a warning. `{{quartermaster:name}}` also works.

`{{qm_hack:patch_dir}}` works anywhere in a patch file and becomes the full path of your mod's folder (or zip), for code that reads the mod's own files.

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
| `source` | Your file, inside the mod folder. A path with `..` or an absolute path fails the mod. |
| `name` | The name to `require`. Game files are `includes/<file>`; name yours after your mod (`includes/example_mod`). All mods share one list of names: when two register one name, the game loads the last one's file for both, and the log warns. |
| `before` | Used only with `load_now`, which requires it: the game file the module runs just before. The templates set `"main.lua"`. |
| `load_now` | `true` runs the module just before the `before` file loads, not on `require`. |

`main.lua` requires `includes/directives` after the game's other scripts (only libraries and a few menu and service files load later), so load your module after that line: every game function exists, and `love.load` has not run. The `player` table and the game's images and sounds come with `love.load`, so code that needs them goes in a function you call later.

Game files: `main.lua` (`love.load`, `love.update`).

Template: [`module`](#starting-from-a-template).

### Ways to run your code

| Way | When it runs | Use it for |
|---|---|---|
| Payload of a pattern patch | Wherever you put it | A line or two. |
| Module + `require` patch | When the `require` line runs | Most mods. Errors name your file and line. |
| Module with `load_now = true` | Before `main.lua` starts; no game function exists yet | Setting up something the game's top-level code reads. |
| [Copy patch](#copy-patches) | As part of the game file | A block of functions in a game file's scope. |
| [Event handler](#game-events-qmevents) | When a battle or wave starts or ends, or the game saves or loads | Reacting to the game without patching its lines. |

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

Other mods' patches for the original no longer apply, and your copy misses game updates. Use it only to rewrite most of a file, starting from the game's version.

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
| `sources` | Your files, in order, inside the mod folder. |
| `payload` | Inline text, with or instead of `sources`. |

Copied code is part of the game file, so pattern and regex patches on it can match it. Appended code can't follow a top-level `return` at the file's end.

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

| Patch the lines when | Wrap the function when |
|---|---|
| The change is inside a long function. | You act before or after the whole function, or change its arguments or result. |
| You need the function's local variables. | You only need its arguments and globals. |

A wrapper that skips the original silently disables every other mod's wrapper of that function, and the launcher flags it ([Code checks](#code-checks)).

QuarterMaster wraps some game functions itself: `updateProfile` (the save check); with a faction active, `weaponCreator`, `specClick`, `newProfile`, the name functions and the soldier and vehicle spawners; and those its tables work through, such as a weapon pool's function once `[pools]` edits it, or the ones buffs, ordnance and skills use. If you replace one, QuarterMaster wraps your version again when `love.load` ends, or within a second if you replace it later. Its features keep working whether or not you call the original, and its part runs once per call.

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

In Classic, a wave comes when `player.deployTimer`, which rises one a second (three in Rush), passes 60 plus one per German still fighting. After each wave the timer resets to 50 before wave 5, 40 before 10, 30 before 20, a random 1 to 30 before 30, then 0, so waits grow from about 10 seconds to 60. The same line runs Trench mode's clock, so this patch puts 55 only outside Trench mode: each wait is 5 seconds shorter (about 2 in Rush):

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

Find the line in the [game dump](#debug-mode) first and count its matches: `times` warns if the count changes in a later game version. Check what else the line controls and what feeds it: here the Trench mode clock and the reset (50 or less could send a wave every second until wave 5).

Game files: `includes/urb_engine.lua` (`buttonUpdate`, `totalAxis`).

### Code on a timer

[`QM.Events.after`](#game-events-qmevents) runs a function after some seconds of battle; its clock stops while paused, and timers still waiting at the battle's end are dropped. A function that sets its timer again repeats:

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

The game draws a battle in `drawState0` (`includes/drawFiles.lua`), shifted by the camera: map points at their own `x`, `y`, screen points at `x + player.screenx`, `y + player.screeny`. The screen is 1280 by 720. Wrap `drawState0` to draw over everything there, bars and battle menus included (the pause menu is drawn later, on top):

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

- To draw over the map and soldiers but under the bars and menus, call your code from a pattern patch on `displayMousePromptIcons()` in `includes/drawFiles.lua` (`position = "before"`, `times = 1`). That call follows the map, soldiers, explosions and weather, and precedes the faces, bottom bar and hover text.
- Reset the colour to white (`setColor(1, 1, 1, 1)`) afterwards, or what is drawn next is tinted.
- `QM.Camera.on_screen` and `on_map` do this without the wrapper or the offsets, and `QM.Camera.button` does the button of the next recipe ([An interface that keeps its place](#an-interface-that-keeps-its-place)).

Game files: `main.lua` (`love.draw`), `includes/drawFiles.lua` (`drawState0`, `displayMousePromptIcons`), `conf.lua`.

### A button in the battle

A button is a box the game watches for clicks: `Button.new(x, y, width, height, label, status, hoverable, tooltip)` ([Game reference](#game-reference)). In a battle `buttonEngine` rebuilds the list every 0.05 seconds, so add yours back each time, at the box you draw:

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
- Start labels with your mod id. A label containing `troop_`, `veh_`, `icon_`, `skill_` or another word in [Game reference](#game-reference) goes to the game's own code, and one containing `mnb2` shows other hover text.
- Draw the button's picture yourself, as in the previous recipe.

Game files: `includes/urb_engine.lua` (`Button.new`, `buttonEngine`).

### Charge for a button

Classic's buttons cost tactical points (`player.tp`). Yours can check and take them, or refuse with the game's own line and sound. The Campaign has no tactical points, so there the button is free:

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

A button that needs a spot sets `mousePrompt`: the next click goes to that number's code instead of moving the squad. The game uses 1 to 109 and QuarterMaster 9001 up, so pick a number between:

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

- `mousePromptLock = 1` keeps the button's own click from counting as the spot, and on the spot's click keeps the game from also moving the squad there. The game resets it to 0 after every click.
- `x`, `y` are screen coordinates: add `player.screenx` and `player.screeny` for the map.
- A release within 25 pixels of the press (`selectionX`, `selectionY`) is a click; further away it ends a selection drag.
- `QM.Map.place` needs `placed_objects` in `qm_features` ([Map objects](#map-objects)).

Game files: `main.lua` (`love.mousepressed`, `love.mousereleased`), `includes/urb_engine.lua` (`distanceCheck`).

### Spawn soldiers and vehicles

Spawn through QuarterMaster's modules so factions and other mods' settings apply:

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
| [`QM.Waves.spawn(entry, x, y)`](#the-enemys-waves-qmwaves) | Enemy soldiers and vehicles as a `[[waves]]` entry lists them, where the enemy enters unless `x`, `y` are given. Needs `wave_tables`. |
| [`QM.Abilities.reinforce(reinforce, x, y)`](#commander-abilities-qmabilities) | Player-side soldiers led by the AI, as an ability's `reinforce` lists them. Needs `abilities`. |
| [`QM.Civilians.spawn(x, y)`](#civilians-qmcivilians) | A civilian from a mod's civilian group. Needs `civilians`. |

### Go through the soldiers

`player.deployedTroops` holds every soldier on the field, both sides; the player's have `playerControlled` at 1. `player.deployedVehicles` holds the vehicles. The game uses a changed field from then on ([Game reference](#game-reference) lists them):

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
| [`QM.Mode`](#telling-the-modes-apart) | [Game modes](#game-modes): the mode by name |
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
| [`QM.Maps`](#map-types-qmmaps) | [Map types](#map-types) |
| [`QM.Map`](#map-objects-qmmap) | [Map objects](#map-objects) |
| [`QM.Structures`](#structures-qmstructures) | [Structures](#structures): walls, windows and cover |
| [`QM.Camera`](#camera-and-taller-maps) | [Camera and taller maps](#camera-and-taller-maps): zoom, screen and map positions, drawing and buttons |
| [`QM.Zones`, `QM.Spawns`](#zones-and-spawns-qmzones-and-qmspawns) | [Zones and spawns](#zones-and-spawns): ground to hold, where the enemy comes from |
| [`QM.Civilians`](#civilians-qmcivilians) | [Civilians](#civilians) |
| [`QM.Art`](#unit-art-qmart) | [Faction art and sound](#faction-art-and-sound): unit looks and held launchers |
| [`QM.Crews`](#crews-who-leave-their-vehicles-qmcrews) | [Faction art and sound](#faction-art-and-sound): crews who leave their vehicles |
| [`QM.Events`](#game-events-qmevents), [`QM.Save`](#mod-data-in-the-save-qmsave), [`QM.Debrief`](#lines-after-a-battle-qmdebrief), [`QM.AI`](#the-ai-hook-qmai) | [Events, saves and the AI](#events-saves-and-the-ai), with lines after a battle |
| [`QM.Menu`](#qmmenu-functions), [`QM.Input`](#qminput-functions) | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) |
| [`QM.UI`](#the-games-menu-pages-qmui) | [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml): the game's menu pages, and drawing helpers |

Every module exists when your module loads, before `love.load`. Calls that define or change something (`define`, `set`, `register`, `add`, `edit`, `on`) can run at the top of your file and hold for every later battle. Calls that act on a battle (`give`, `spawn`, `place`, `near`, a soldier's or vehicle's table) need one running: make them from battle events (`battle_start`, `wave_start`, a kill) or a battle button. Elsewhere, keybinds and `game_loaded` handlers included, check `player.gameState == 0` first.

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

Every event needs `events` in `qm_features`, and some a second feature, named with them.

**Battles and saves**

| Event | Happens when | The handler gets |
|---|---|---|
| `battle_start` | A battle or mission begins. | nothing |
| `map_built` | A Campaign battle's map is built. | the builder or [map type](#map-types-map_types) (`nil` when the game chose), and the step |
| `map_type_built` | A [map type](#map-types-map_types) is built, in Classic or the Campaign. Needs `map_types` in `qm_features`. | its id (`<mod id>:<key>`) and the seed |
| `wave_start` | A new wave starts. | the wave number |
| `condition_start` | A Campaign battle starts, once per battle condition. Needs `conditions` in `qm_features`. | the condition (a game condition's name or a new one's id) and its number |
| `zone_taken` | A [zone](#zones-and-spawns) changes hands. Needs `zones` in `qm_features`. | its id, the side that has it now (`"axis"`, `"allied"` or `nil`) and the one that had it |
| `zone_retake` | Soldiers set off to win back a [zone](#zones-and-spawns) with `retake`. Needs `ai_orders` in `qm_features`. | its id, their side, and how many |
| `zone_spawned` | A [spawn zone](#zones-and-spawns) sent a group. Needs `spawn_zones` in `qm_features`. | its id, the soldiers and the vehicles |
| `objective_met`, `objective_failed` | An [objective](#objectives-qmobjectives) is met or failed; one still open fails at the battle's end. Needs `objectives` in `qm_features`. | its id (the condition's) and its kind |
| `battle_won` | A battle ends in a win, before `battle_end`. | how: `"advanced"` (the Campaign: the squad reached the map's end) or `"held"` (Trench mode: 10 soldiers reached the victory line) |
| `battle_lost` | A battle ends in a loss, before `battle_end`. | how: `"retreated"` (the Campaign), `"overrun"` (Classic: 10 enemies crossed your line, or you withdrew from a Trench battle) or `"squad_lost"` (any other loss) |
| `battle_end` | The game is back in its menus after a battle. | nothing |
| `world_moved` | Mazocore moved its world back, as it does each time the squad has come far enough: every `x` is this much less than a frame ago. The game moves what stands on its own lists and QuarterMaster what is its own; take it off the positions your mod keeps. | how many pixels |
| `game_saved` | The game wrote a save file. | its name, such as `saveMNB3.lua` |
| `game_loaded` | The game read a save into play, at start or on a save switch. A save it only reads to show (the records, the Trench menu's look at the Campaign) is not loaded. | its name |

`battle_won` and `battle_lost` need `combat_events` in `qm_features`.

**Soldiers**

| Event | Happens when | The handler gets |
|---|---|---|
| `soldier_killed` | A soldier of either side dies. | the soldier, the killer and the weapon ([below](#kills-promotions-and-battle-results)) |
| `promoted` | The player promotes a soldier. | the soldier and the new rank |
| `skill_level` | The player gives a soldier his next skill level, past the game's third too. | the soldier and his new level |
| `perk_gained` | A soldier gains a perk, at a promotion or from `QM.Perks.give`. Needs `perks` in `qm_features`. | the soldier, the perk (a game perk's name or a new perk's id) and its number |
| `soldier_fired` | A soldier fires at a soldier or a vehicle, once per shot, a volley's included. Needs `combat_events` or `era_weapons` in `qm_features`. | the soldier, his target, whether it hit (`nil` at a vehicle, where the game rolls it later, or for a shot that leaves as [ordnance](#weapon-behaviour-weapon_kinds) (`fires`)), and the target's x and y |
| `ai_mood` | A soldier with a [plan](#plans-and-patrols) meets the enemy, goes to look, falls back or calms down. Needs `ai_orders` in `qm_features`. | the soldier, his mood now and the one before |
| `ai_step`, `ai_plan_done` | A plan comes to an `event` step; a plan is done. Needs `ai_orders` in `qm_features`. | the soldier; for `ai_step`, the step's name |
| `crew_bailed_out` | A crewman has left his vehicle ([crews](#crews-who-leave-their-vehicles-qmcrews)), on the next frame. Needs `crews` in `qm_features`. | the soldier and the vehicle he left |
| `soldier_spawned` | A soldier of either side is made, once the code that made him has finished with him. Needs `soldier_events` in `qm_features`. | the soldier and his kind: `"soldier"`, `"crew"` (out of a vehicle that was hit, or a gun's crew) or `"corpse"` (a body the game lays down) |

`soldier_killed`, `promoted` and `skill_level` need `combat_events` in `qm_features`.

**A new soldier.** `soldier_spawned` comes once for each soldier, from the game or from a mod, after everything that made him has set him up (his unit, class and weapon), so a handler can change his numbers, add more beside him or take him off the map. One a handler adds comes in the next frame. The soldiers of a save that is read in, and those already there when the first handler starts listening, are not new. Each is marked `qmSpawned`, which the save keeps.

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
| `ordnance_fired` | [Ordnance](#ordnance-qmordnance) is thrown, fired or called in. | its id and the soldier; for a call-in, also `"allied"` or `"axis"` |
| `ordnance_blast` | A thrown or rifle grenade, a launcher round, a drone, or a drone's dropped grenade goes off. | its id, x and y |
| `explosion` | An explosion registered with `QM.Explosions` goes off. | its id, x and y |
| `ordnance_downed` | A [drone](#drones-loiter) or an [aircraft](#aircraft-that-land-lands) is shot down. | its id, x, y, and whose it was (`"allied"` or `"axis"`) |
| `ordnance_delivered` | An [aircraft](#aircraft-that-land-lands) delivers its soldiers, crates and healing at its spot. Needs `aircraft_ordnance` in `qm_features`. | its id, x, y, and whose it is |

**Civilians and the map**

| Event | Happens when | The handler gets |
|---|---|---|
| `civilian_hit` | A [civilian](#civilians-civilians) is hit. | the civilian, the soldier or vehicle that hit it (`nil` if none), and the damage |
| `civilian_killed` | A civilian dies. | the civilian, the killer, and how: `"shot"`, `"explosion"` or `"fire"` |
| `civilian_revealed` | A hidden fighter shows himself. | the civilian and the enemy soldier he became |
| `structures_changed` | A building was put down, fortified or destroyed, and the [structures' zones](#structures-qmstructures) were matched to the map again. Needs `structures` in `qm_features`. | the count `QM.Structures.changed()` returns |

The civilian events need `civilians` in `qm_features`.

**[Modes](#game-modes).** The Campaign, Mazocore and Trench mode have no waves, so no `wave_start`. `promoted`, `skill_level` and a promotion's `perk_gained` come in the Campaign and Mazocore only. Mazocore sends `"squad_lost"` when the squad dies; reaching the end of its map sends `battle_end` alone. In Classic only Trench mode can be won; the other modes end in `"squad_lost"` when the squad dies, or `"overrun"` when 10 enemies cross your line. Withdrawing from a Trench battle is `"overrun"` too. Leaving a battle to resume it later sends no result, but `battle_end` as it is left and `battle_start` as it goes on.

| Function | Does |
|---|---|
| `QM.Events.on(name, handler, owner)` | Calls `handler` with the values above each time the event happens. `owner` (usually your mod id) names it in the log; without one, its file and line do. Returns an id. |
| `QM.Events.off(id)` | Stops a handler or cancels an `after`. True when there was one. |
| `QM.Events.emit(name, ...)` | Sends an event to every handler of `name`. Name your own events `<mod_id>:<event>`, such as `example_mod:supply_drop`, so other mods can answer them. |
| `QM.Events.after(seconds, fn, owner)` | Calls `fn` once, when the battle has gone on `seconds` more, or `seconds` into the next battle when called between battles. Returns an id. |

**Later in the battle.** `QM.Events.after` counts the battle's clock (`player.missionTime`), which stops while the game is paused, and runs `fn` protected. Anything still waiting at the battle's end is dropped and never saved, so set it up from `battle_start`. A timer set between battles counts from the next battle's start. A half-track two minutes into each battle:

```lua
QM.Events.on("battle_start", function()
  QM.Events.after(120, function()
    spawnHalfTrack()
  end, "example_mod")
end, "example_mod")
```

Handlers run protected: an error is logged with its owner and the rest carries on; three failures in a row remove the handler. QuarterMaster checks for battles, waves and loads once a frame, so those handlers run on the next frame, before the game's update. Needs `events` in `qm_features`.

Game files: `main.lua` (`love.update`), `includes/mnb2.lua` (`spawnMNB2Wave`), `includes/urb_engine.lua` (`buttonUpdate`, `postMissionAdmin`).

Template: [`events`](#starting-from-a-template).

### Ordnance, civilians and the map

The ordnance events report QuarterMaster's [ordnance](#ordnance-qmordnance) only. Mortars, artillery, air strikes and supply drops send only `ordnance_fired`. The civilian events need [civilians](#civilians) on the map. Here each blast is logged, and a civilian the squad kills is announced:

```lua
-- Ordnance and civilians: where a mod's grenades, launcher rounds and drones go off (mortars,
-- artillery, air strikes and supply drops send ordnance_fired only), and a line on the screen
-- when the squad kills a civilian.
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
| `"explosion"` | Any other explosion (grenade, shell, mine, a vehicle blowing up); the killer is whoever set it off, when the game knows. |
| `"vehicle_gun"` | A vehicle's machine gun; the killer is the vehicle. |
| `"melee"` | Hand to hand. |
| `"bleed"` | A wound bled out; the killer made the wound. |
| `"fire"` | Burned, or stood in fire. |
| `nil` | Any other cause in the game's code. |

Each death is reported once, with the last hit's killer and weapon. A soldier who boards a vehicle or leaves at the map's edge counts as no death. A crew member killed inside a vehicle is reported, as is the body the game puts down for crew it has no soldier for.

QuarterMaster wraps the game's damage functions only once a mod listens for one of these six events. Needs `combat_events` in `qm_features`.

Game files: `includes/urb_engine.lua` (`death`, `soldierHit`, `cqc`, `postMissionAdmin`).

## Mod data in the save: `QM.Save`

A mod's own values, kept in the save being played: they last across battles and loads. This counts the Axis soldiers the squad kills on the slot and records its wins:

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
| `QM.Save.set(mod_id, key, value)` | Keeps the value; `nil` removes the key. Returns false, with a line in the log, when no save is loaded yet. |
| `QM.Save.all(mod_id)` | A copy of all the mod's keys and values. |
| `QM.Save.clear(mod_id)` | Removes all of them. |

- The first value is your mod.json `id` (lowercase letters, digits, `_`, `-`), which the launcher shows as the values' owner.
- Values are numbers, strings, booleans, and tables of them with string or number keys, up to 16 deep. Anything else (a function, a table holding itself, another key type) is an error naming the key.
- A value enters the game's save table at once and reaches the disk at the next save. Each save keeps its own; another slot starts without them.
- A turned-off mod's values stay in the save, ignored by the game. The launcher's Saves screen lists them in the slot's dossier under Mod data, where a player can remove them (after a backup); once no profile on the slot loads the mod, Clean up offers them too.

Needs `mod_save` in `qm_features`.

Game files: `main.lua` (`love.load`, `love.quit`), `includes/mnb2.lua` (`postMNB2Mission`).

Template: [`mod-save`](#starting-from-a-template).

## Lines after a battle: `QM.Debrief`

A mod's lines on the screens after a battle: in the Campaign under MISSION SUCCESSFUL on a win and under the tip when the squad is lost or retreats; under the stats of Classic's end screen; and on Trench mode's after-action screen, under its summary. This shows the slot's kill count from [`QM.Save`](#mod-data-in-the-save-qmsave):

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
| `QM.Debrief.lines(result)` | Every handler's lines in the order added, to check them yourself. |

- `result.won` is true or false; `result.how` is the [`battle_won` or `battle_lost`](#kills-promotions-and-battle-results) reason, such as `"advanced"`, or `nil`. A Classic game always ends lost (`"squad_lost"` or `"overrun"`); in Trench mode, holding the line (`"held"`) is a win.
- `result.screen` is `"won"` or `"lost"` (the Campaign's), `"classic"` or `"trench"`; `result.mode` is [`QM.Mode.name()`](#telling-the-modes-apart) as the battle began.
- `fn` is asked once per screen, as it opens and after the battle's events, so it can read the save or the mod's own counts.
- Room: three lines on the Campaign's won screen, four on its lost screen, two in a smaller font between the stats and the rule of Classic's, three on Trench mode's, shared by all mods in the order added; the rest are left off. Lines are white with a black outline, centred in 900 pixels and fading with the screen, except on Trench mode's, where they are centred in the summary's 500-pixel column under its Return to Trench button and don't fade. A longer line wraps over the next, so keep lines short.
- An error in `fn` is logged as a warning and drops that handler's lines.

Needs `debrief_lines` in `qm_features`.

On Trench mode's after-action screen the lines show once the battle's reward is settled (the summary), not while a card is being chosen or compared.

Game files: `includes/drawFiles.lua` (`drawState1`), `includes/trenchDebrief.lua` (`summary`), `includes/urb_engine.lua` (`buttonUpdate`, `postMissionAdmin`).

## Ribbons: `QM.Ribbons`

The profile's ribbons, beside the game's own on the career panel, with the game's announcement when one is given:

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
| `QM.Ribbons.define(id, t)` | A ribbon: `t.name`, `t.text` (its line when the pointer is over it) and `t.image`: a game image's name (one in `assets/sprites/` is named after its file), a file's path, or an image. A name is looked up when the ribbon is shown, so a mod can define its ribbons in its first lines, before the game has loaded its images. Without an image it is a plain grey one. Name it `<mod id>:<key>`. |
| `QM.Ribbons.give(id)` | Gives it to the profile and announces it. False when the profile has it or no such ribbon is defined. |
| `QM.Ribbons.has(id)` | Whether the profile has it. |
| `QM.Ribbons.take(id)` | Takes it away. False when the profile didn't have it. |

- The game's ribbons are 75 by 28 pixels; an image of another size is scaled to fit that box on the career panel, keeping its proportions.
- The game passes the Classic profile's ribbons to the Campaign's when you leave Classic, never the other way, and a mod's ribbons go along. They stay with the profile until taken away, through a reset of the Campaign too.
- The save keeps each ribbon by its id, name and text, apart from the game's list of ribbons, so the save loads without QuarterMaster or the mod. A ribbon whose mod is gone shows as a plain grey one under its saved name until the mod is back.

Needs `ribbons` in `qm_features`.

Game files: `includes/urb_engine.lua` (`announceRibbon`, `hasRib`), `includes/careerMenu.lua`, `includes/profileStore.lua`, `includes/ser.lua`.

Template: [`mod-save`](#starting-from-a-template).

## The AI hook: `QM.AI`

A hook looks at each soldier or vehicle a few times a second and can give orders the game's AI keeps to. Here Axis snipers pick out officers and radiomen, and tanks go for the nearest Allied vehicle:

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
| `QM.AI.on(filter, fn[, rate])` | Calls `fn(soldier, dt)` for each living soldier the filter picks, `rate` times a second (default 2; clamped to 0.1 to 30, with a warning); `dt` is the time since his last call. Returns a handle. |
| `QM.AI.vehicle(filter, fn[, rate])` | The same for vehicles: `fn(vehicle, dt)`. |
| `QM.AI.off(handle)` | Stops a hook. True when there was one. |
| `QM.AI.target(who, enemy)` | `who` (soldier or vehicle) fires at `enemy` (soldier or vehicle) whenever he can; `nil` clears it. False when `enemy` is dead, on his side, or, for a soldier, a vehicle not `worth` firing at. |
| `QM.AI.worth(vehicle)` | True when the game's soldiers fire at the vehicle: someone is aboard, or it is an armed kind (`m10`, `greyHound`, `m20`, `halfTrack`, `flakPanzer`, `sdkfz222`). A horse cart counts only while its gunner is aboard. |
| `QM.AI.move(who, x, y[, force])` | `who` goes to `x`, `y` as on the player's move order, without stopping on the way if `force`. Ends on arrival. |
| `QM.AI.on_route(fn, owner)` | Routes for moves: `fn(who, x, y)` returns the spots a `QM.AI.move` goes through first, `{ { x, y }, ... }`, or `nil` to go straight there (as without a hook). The first hook giving a route wins; a mod that finds paths, round [marked areas](#groups-objects-trees-and-rocks-by-rules) say, drops in here. `QM.AI.order(who).move.route` holds the spots. |
| `QM.AI.hold(who[, seconds])` | `who` stays where he is, still fighting; for good without `seconds`. |
| `QM.AI.state(soldier, pose[, seconds])` | A soldier holds one of the game's poses: `idle`, `aim` and `proneAim`, in which he fights, or `observe`, `point`, `call`, `analyze` and `brief`, in which he doesn't. `nil` clears it. Not for vehicles. |
| `QM.AI.clear(who)` | Clears every order on `who`. |
| `QM.AI.order(who)` | The orders on `who` now: `{ target, move = { x, y, force }, hold, state }`, or `nil`. |
| `QM.AI.is_vehicle(e)` | True for a deployed vehicle. |

- **The filter** takes `side` (`"allied"` or `"axis"`); for soldiers, `unit` (`base` for plain soldiers, whose game tag is their side, or a unit tag: `sarge`, `officer`, `jager`, `ss` ...) and `class` (`sniper`, `gunner`, `medic`, `comms`, `officer`, `rifle` ...; `""` before he has one); for vehicles, `tag` (`sherman`, `tiger` ...). Each is a name or a list; `{}` picks everyone. An unknown key is dropped, with a line in the log.
- **Calls are spread** over the period in 16 groups: 200 soldiers at 2 a second make about 13 calls every other frame at 60 fps. A failing hook is logged and called again next time.
- **A target** goes through the game's own targeting. A soldier prefers it as one the player marked, and fires at it with his own weapon once it is in his line of sight and seeing distance, or spotted within 1280 px (any distance for a sniper); until then he fights the game's pick. A machine gunner ignores marks, but once the ordered enemy is among those he finds, he fires at it alone. Against a vehicle, a soldier aims once he stands still with it in sight, and the order ends when it is no longer `worth` firing at. A vehicle fires at an ordered target in sight on its turns, with the game's own shot, in place of its own pick; its [overlays](#overlays-images-on-a-vehicle) that follow the target turn to it, and its [turrets](#turrets-on-a-vehicle) take it when they can. A target that dies ends the order.
- **Orders hold:** each frame, after the game's update, a moving or holding soldier's destination and a held pose are put back. A pinned soldier still takes cover.
- **Not saved:** a load clears orders; the hooks give them again.

Needs `ai_hook` in `qm_features`.

### Plans and patrols

Orders one after another, and what a soldier who has them does when he meets the enemy.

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
| `QM.AI.plan(who, steps[, opts])` | A soldier or vehicle does the steps in turn: `{ move = { x, y }, force = true }`, `{ hold = seconds }`, `{ face = degrees }`, `{ pose = name, seconds = n }` (the poses of `QM.AI.state`), `{ event = name }`. A spot he can't get nearer to for 12 seconds is passed over. |
| `QM.AI.patrol(who, points[, opts])` | From spot to spot, round and round. `who` may be a list: the first leads, the others follow. |
| `QM.AI.follow(who, leader[, opts])` | Goes where the leader goes, `dx`, `dy` from him (a place in a loose shape unless set). |
| `QM.AI.noise(x, y, side[, reach])` | A noise `side` made, heard within `reach` by the other side's soldiers who listen. Shots and explosions are noises without this. A shot is heard as far as the listener's `hear` reaches, 150 pixels for a suppressed weapon, or the weapon's own [`noise`](#weapon-behaviour-weapon_kinds). |
| `QM.AI.mood(who)` | `"calm"`, `"searching"`, `"fighting"`, `"falling_back"`, or `nil` with no plan. |
| `QM.AI.plan_of(who)`, `QM.AI.stop(who)` | The plan's table; ends it. |

`opts` are a [patrol's keys](#patrols-orders) (`loop`, `pause`, `contact`, `calm`, `hear`, `retreat`, `morale`, `sight`, `track`). A plan is kept in the battle's save. The events are `ai_mood`, `ai_step` and `ai_plan_done`. Needs `ai_orders` in `qm_features`.

Game files: `includes/ai.lua` (`infantryUpdate`, `vehicleUpdate`, `soldierAI`), `includes/urb_engine.lua` (`los3`).

### Sight and tracks

In the game a soldier sees all round him. A sight cone leaves him what is ahead, so he can be passed behind or taken from the back.

```lua
-- The enemy sees 100 degrees ahead of him. The player's soldiers leave prints for a minute.
QM.AI.sight({ side = "axis" }, { angle = 100, near = 70 })
QM.AI.tracks({ side = "allied" }, { life = 60, image = "stepBlood0" })

-- A patrol that follows them.
QM.AI.patrol(men, { { 5000, 200 }, { 5600, 500 } }, { track = true, hear = 600 })
```

| Function | Does |
|---|---|
| `QM.AI.sight(who, how)` | `who` is a soldier, a list of them, or `{ side, unit, class }` for everyone like that, now and later. `how` is `true`, an angle, a table (below), or `false` for the game's own sight. A soldier's own beats a rule; of the rules the last one counts. |
| `QM.AI.sees(who, target)` | Whether he can see him: inside his cone, with nothing in between. |
| `QM.AI.sight_of(who)` | His cone, or `nil`: `angle`, `near`, `alert`, `hear`, `facing` (radians on the map: 0 is right, a quarter turn is down) and `alerted`. For drawing it. |
| `QM.AI.tracks(who, how)` | Soldiers `{ side, unit, class }` means leave prints as they walk: `every` (pixels between two, 40), `life` (seconds, 90), `image` (an image's name; unset, nothing is drawn) and `size`. `false` ends it. At most 1200 are kept. |
| `QM.AI.tracks_at(x, y, reach, side)` | The prints `side` left within `reach`, the freshest first: `x`, `y`, `who` (the soldier's `id`), `side`, `n` (rising with each print) and `left` (seconds). |

| Key of a cone | Does |
|---|---|
| `angle` | How wide he sees, in degrees, from 10 to 360 (110). |
| `near` | Pixels within which he notices anyone, behind him too (60). |
| `alert` | Seconds he looks all round after a fight, a wound or a shot near by (8). |
| `hear` | How near a shot has to be for that, in pixels (500). `false`: shots don't rouse him. |

- A cone takes the place of nothing else: range, cover, camouflage, night and walls count as before. It holds for soldiers of both sides, not for vehicles.
- A patrol that comes on prints is `searching`: it goes from print to print the way the man went, and back to its route when they end. An enemy it sees on the way is fought as its `contact` says. In a group the leader follows them and the others follow him.
- Sight set on a soldier and the prints are kept in the battle's save. A new map has no prints.
- `image` needs `decals` in `qm_features`, the rest `ai_orders`.

Game files: `includes/urb_engine.lua` (`los2`, `los3`), `includes/ai.lua` (`infantryUpdate`).

Template: [`ai-hook`](#starting-from-a-template).

---

## Wounds: `QM.Damage`

Every wound the game is about to give a soldier on the field goes through your function first, which can lessen it, stop it or make it worse.

```lua
-- A vest: half the damage of shots and fragments.
QM.Damage.on(function(soldier, amount, source)
  if soldier.exampleVest and (source.kind == "shot" or source.kind == "blast") then return amount / 2 end
end, "example_mod")
```

| Function | Does |
|---|---|
| `QM.Damage.on(fn, owner)` | `fn(soldier, amount, source)` for each wound. What it returns is taken instead (`0` or `false`: nothing); returning nothing leaves it. Several run in the order they were added, each with what the last one left. |
| `QM.Damage.off(owner)` | Takes an owner's away. |
| `QM.Damage.deal(soldier, amount[, source])` | A wound of your own through the same functions. At 10 health or less he is down or dead, as from the game's. Returns what he took. |

| In `source` | Is |
|---|---|
| `kind` | `shot`, `vehicle_gun`, `melee`, `blast`, `mine`, `fire`, `bleed`, `wire`, `gas`, `fall`, `backblast`, `aura` (a buff's `damage_per_second`), or your own. |
| `by`, `weapon` | The soldier or vehicle that did it, when the game knows; its weapon's tag, or the explosion's. |
| `explosion` | A blast's entry in `player.explosions`, with its `x` and `y`. |
| `lethal` | `true` for one that kills outright, whatever his health: the middle of an explosion, an anti-tank rifle. Return less than his health and he lives with what is left. |
| `buff` | With `aura`: the buff's name. |

**What it doesn't reach:** a crew killed inside its vehicle (there is no soldier on the field), damage to vehicles, and soldiers the game takes off the map. A function that fails is taken away, with a line in the log. Needs `damage_hook` in `qm_features`.

Game files: `includes/urb_engine.lua` (`soldierHit`, `exploDamageCheck`, `cqc`, `fireUpdate`), `includes/ai.lua` (`infantryUpdate`).

---

# Settings, keybinds and menus (`config.toml`)

The game's **Mods** button opens QuarterMaster's page while QuarterMaster runs (without QuarterMaster, the game's page shows how to get it). Its tabs are filled from every mod's `config.toml`:

- **Settings** (when a mod has options): the mods down the left, the one picked's options in two columns, 14 to a page, turned with the page buttons or the mouse wheel.
- **Operations** (when a mod has cards): cards that open a mod's page or start its mode, four to a page.
- **Controls**: every mod's keybinds and the game's controls, all rebindable.
- **Mod pages** (when a mod has pages or screens of its own): each one, to open.
- **About**: QuarterMaster's version, the mods running, and the game's own guide to mods.

Settings, Operations, Controls and Mod pages exist only while an enabled mod has a config, as do `QM.Menu` and `QM.Input` in Lua, so test first (`if QM and QM.Menu then`). A mod that registers everything from Lua still needs a `config.toml` with its `name`. Escape goes back a step (up from a submenu, back from a page) and then to the main menu; the arrow keys and Tab move between the page's buttons and Enter presses one.

`config.toml` starts with the tab's name: `name = "Example Mod"`. Settings are stored under the mod's `id` from `mod.json`.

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
| `id` | Name in code. |
| `label` | Row text. |
| `type` | `"checkbox"` (the default), `"cycle"` (steps through a list), `"button"`, `"submenu"` ([below](#grouping-options-in-a-submenu)) or `"text"` ([below](#locked-rows-and-text-options)). |
| `default` | Starting value. |
| `description` | Tooltip. |
| `options`, `labels` | For `cycle`: the values (numbers or text), and optional text shown for each. |
| `button_text`, `on_click` | For `button`: its text, and the global function to call, by name ([below](#acting-when-an-option-changes)). |
| `show_if` | Shows the option only while another has a given value (below). |
| `submenu` | The `id` of the `"submenu"` option it sits in. |
| `aliases` | More names the value is stored under ([below](#reading-an-option-in-lua)). |
| `locked`, `locked_if` | Shown but not changed by the player: always, or while another option has a value ([below](#locked-rows-and-text-options)). |
| `max_length`, `placeholder` | For `text`: the most characters (32 unless set), and grey text shown while it is empty. |

The launcher edits them on the mod's Options tab.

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

- `locked_if` is written as `show_if`, and the row shows its value greyed with LOCKED while it holds; `locked = true` locks it always. In Lua, `locked` can also be a function that returns whether it is locked now. Lua can still change a locked option with `QM.Menu.setOptionValue`. The launcher's Options tab shows it the same way.
- A `text` row takes typing in the game after a click: Enter keeps it, Escape drops it, Ctrl+V pastes, and a click on another row keeps it. In the launcher it is a text box.
- Needs `config_text` in `qm_features` for a `text` option: a QuarterMaster older than 2.5.0 cannot read the mod's options with one. An older one ignores `locked` and `locked_if` and lets the player change the row.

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

- In the game the Advanced row opens a page with Medics Earn XP and XP Cap, its name over them; **Up** (or Escape) goes up a level. In the launcher it is a group that opens in place.
- A submenu holds no value and takes no `default`. Options in it are read as usual: `QM.settings.example_mod.xp_cap`.
- Submenus can nest; they and their options take `show_if`. An option whose `submenu` names no submenu of the mod goes on the first page.
- Needs `config_submenus` in `qm_features`: without it, a QuarterMaster before 2.0.2 loads the mod with no options.

### Reading an option in Lua

The value is in three places; pick one.

| Where | Example | Value of a checkbox | Notes |
|---|---|---|---|
| `QM.settings.<mod_id>.<option_id>` | `QM.settings.example_mod.double_xp` | `true` / `false` | Clearest: per mod, so names can't clash. |
| `modSettings.<name>` | `modSettings.double_xp` | `1` / `0` | Shared by all mods. |
| `player.option_<name>` | `player.option_double_xp` | `1` / `0` | On the save table, like the game's options. |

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

In `modSettings` and `player` a checkbox is 1 or 0. Lua treats 0 as true, so `if modSettings.double_xp then` always passes: compare with `== 1`. Both also store each option under its camelCase name (`doubleXp`), either name plus `Enabled` (`doubleXpEnabled`) and each `aliases` name, for older code. Under `Enabled` names a number is 1 and `"OFF"` is 0.

Settings live in `saveModSettings.lua` in the game's save folder, one copy per launcher profile: the game's menu writes to the profile that ran it, the launcher's Options tab to the active one. They load during `love.load`, after the save, so code at the top of your file finds no value yet.

Game files: `includes/urb_engine.lua` (`giveXp`), `main.lua` (`love.load`).

### Acting when an option changes

To run code when an option changes, register it from Lua instead of `config.toml`, with a `set` function. It also gets the starting value: at registration, and again with the saved value if you register before the settings load (at the top of your file).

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

A `button` option's `on_click` names a global function, or one a level into a global table:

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
| `config.lua` | The older format (`return { name = ..., options = { ... } }`), read as text, never run: plain tables only. Its options take `aliases` too. |
| `QM.Menu.registerOption` / `QM.Input.registerAction` in Lua | Options with a callback, or built at run time. |

QuarterMaster takes the first it finds: `config.toml`, then `[config]`, then `config.lua`.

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
| `name` | Text in the Controls list. |
| `category` | Heading inside the tab; default "General". |
| `tab` | The tab; default "Uncategorized". |
| `default` | A LÖVE key name (`"t"`, `"f6"`, `"space"`, `"kp1"`) or `"mouse2"` to `"mouse8"`; a left click (`"mouse1"`) never triggers. |
| `modifiers` | Any of `"ctrl"`, `"shift"`, `"alt"`, held with the key, and no others. Or put the combination in `default`: `"ctrl+shift+t"`. |
| `secondary` | A second key. |
| `description` | Tooltip. |
| `on_trigger` | The function, by its name from the global table: `"ExampleMod.onPing"`. |

Rebound keys are saved in `saveKeybinds.lua`. A key that runs a mod action is not passed to the game.

Template: [`keybind`](#starting-from-a-template).

### A keybind that gives an order

Keybind functions run in the menus too, so an order checks for a battle (`player.gameState == 0`) and no pause, as the game's move order does. This one also waits for the squad to land; the game's order works in the boat. It sends the selected soldiers to the cursor, setting the game's move-order fields:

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

The game's controls are on the Vanilla Controls tab, also rebindable. Their ids for `QM.Input.isDown`: `camera_left`, `camera_right`, `squad_halt`, `grouping`, `alt_move`, `selection_mod`, `deselect`, `pause`, `toggle_faces`, `fade_roofs`, `tactical_view`, `windowed`, `fullscreen`, `inspect_soldier`, `field_drills`, and `group_0` to `group_9` (the game uses 1 to 6 for control groups, 7 to select every soldier; 8, 9 and 0 do nothing).

Game files: `main.lua` (`love.keypressed`).

### QM.Input functions

| Function | Does |
|---|---|
| `isDown(actionId)` | True while the action's binding is held. |
| `onTrigger(actionId, fn)` | Sets the action's function, before or after the action is registered. |
| `trigger(actionId)` | Runs the function as if the key were pressed; true if it ran without error. |
| `registerAction(def)` | Adds an action, or updates the one with that id. |
| `isBindingDown("ctrl+t")` | True while that combination is held. |
| `setBindingSlot(actionId, slot, combo)` | Sets the primary (`1`) or secondary (`2`) binding. |
| `clearBinding(actionId)`, `clearBindingSlot(actionId, slot)` | Unbinds. |
| `resetAction(actionId)`, `resetTab(tab)` | Restores defaults. |
| `findConflict(actionId, combo, slot)` | `{ act = <action>, conflictingSlot = 1 or 2 }` for another action on the same tab using that combination, or `nil`. |
| `formatKey("ctrl+t")` | Display form: `"CTRL+T"`. |
| `saveCurrentKeybinds()`, `loadSavedKeybinds()` | Write and read `saveKeybinds.lua`. |

## Mod Operations: cards and pages

A **mode** is a card on the Operations tab; a **page** is shown under Mod pages, with a title, text and one action button. A page a card opens stays under Operations, and its way back leads to the cards.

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
| `subtitle`, `description` | Text on the card; its tooltip. |
| `icon` | Card image, 262 by 256: scaled to fill that box and cut at its edges. A path the game can open, such as `Mods/ExampleMod/card.png`. |
| `priority` | Higher comes first. Default 50. |
| `on_click` | `"page:<page id>"` opens one of your pages; other text names a function. |

| Page key | Meaning |
|---|---|
| `id`, `title` | Required. |
| `content` | The text. |
| `action_label` | Button text; without it or `action_on_click`, no button. |
| `action_on_click` | The function the button calls, as for `on_click`. |

A function name there is a global (`exampleStartOperation`) or one a level into a global table (`ExampleMod.start`, QuarterMaster 2.1.0 on), looked up at the click, so it may be defined later. From Lua, `QM.Menu.registerMenuButton(def)` and `QM.Menu.registerPage(def)` take the same keys, with functions allowed in `on_click` and `action_on_click`; give them your `modId` so `page:<page id>` finds your page.

Template: [`mod-operations`](#starting-from-a-template).

## A fully custom screen

For a screen you draw yourself, get a page number for a draw function and a buttons function. It is listed under Mod pages and drawn over the game's menu backdrop, under its MODS header, in white and the game's font unless you set others. This one counts battles, with a reset button and one back to QuarterMaster's page:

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
-- Open it from anywhere with: menuPage = pageNumber
```

To make it look like the game's menus, draw it with the [helpers of `QM.UI`](#drawing-helpers).

The game shows the screen `menuPage` holds. `allocatePage` hands out numbers from 100 up, the same number for the same mod id and page id; `QM.Menu.getPage("example_mod", "stats")` looks one up. A button's click calls the global `<label>Button`, a name every mod shares, so start labels with your mod id.

Game files: `includes/urb_engine.lua` (`Button`, `buttonUpdateMenu`), `includes/drawFiles.lua` (`drawState1`), `includes/mainMenu.lua`, `includes/modsMenu.lua`.

Template: [`mod-operations`](#starting-from-a-template).

### QM.Menu functions

| Function | Does |
|---|---|
| `registerOption(modId, modName, def)` | Adds or replaces an option. |
| `getOptionValue(modId, def)`, `setOptionValue(modId, def, value)` | Read or set by definition table. `{ id = "double_xp" }` reads; set with the full definition so its aliases and `set` follow. Setting saves at once. |
| `getVisibleOptions(modId[, submenuId])` | Options on one page (default: the open one) whose `show_if` passes. |
| `isOptionShown(modId, def)` | Whether one option's `show_if` passes now. |
| `openSubmenuPage(modId, submenuId)`, `closeSubmenuPage(modId)`, `currentSubmenu(modId)` | Open a submenu; go up a level (false at the top); the open submenu, or `nil` for the top page. |
| `registerMenuButton(def)`, `registerPage(def)` | Add a card, or a page (returns its number: setting `menuPage` to it opens the page). |
| `allocatePage(modId, pageId, drawFn, buttonsFn)`, `getPage(modId, pageId)` | Custom screens. |
| `saveCurrentSettings()`, `loadSavedSettings()` | Write and read `saveModSettings.lua`. |
| `PAGE_MOD_MODES`, `PAGE_MOD_OPTIONS` | 85 and 86, and `QM.Input.PAGE_CONTROLS` 87: setting `menuPage` to one opens Operations, Settings or Controls. |

QuarterMaster's page is `QM.Page`, there with or without a config:

| Function | Does |
|---|---|
| `QM.Page.open(tab[, page])` | Opens it on a tab (`"settings"`, `"operations"`, `"controls"`, `"pages"`, `"about"`), or with a page definition, on that page: under the tab given, or with `nil`, under the tab on screen (Mod pages when the page isn't open). A tab with nothing in it opens About. |
| `QM.Page.shown(tab)` | Whether that tab is on screen now. |

## The game's menu pages: `QM.UI`

`QM.UI` draws in the game's own menus: on top of a page, in place of one, or a piece of one. Mods that wrap the game's drawing by hand take each other's clicks; through `QM.UI` any number of them work together. Needs `ui` in `qm_features` and Mud and Blood 1.0.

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

**Who draws a page.** Each page has a stack in [load order](#where-your-block-goes-at-a-shared-line). The mod loaded last draws it, and clicks, keys and the mouse wheel go only to what is on the screen. A function that returns `false` before drawing passes the page on, and one that fails is left out from then on with a warning in the log. Then the next mod's page is shown, and at last the game's. A page is drawn every frame, so its functions can use `if` freely.

Its function gets `below`, which draws the page as it would be without this mod, for a mod that changes only a part:

```lua
QM.UI.replace("example_mod", "squad", function(below)
  below()                                          -- the page as it would be without this mod
  QM.UI.link("ROLL CALL", 640, 673, "center", { run = exampleRollCall }, 20)
end)
```

| Function | Does |
|---|---|
| `replace(modId, page, draw[, input])` | Draws a page, or each of a list of them. `draw(below, ...)`. `input` holds functions for what no button covers: `press(x, y, button)` and `release(x, y, button)` return `true` when they dealt with it, or the `x, y` the game is to see; `wheel(dx, dy)` and `key(key)` return `true` to keep it from the game. |
| `over(modId, page, draw)` | Draws on top of a page, whoever draws it; `"*"` is every page. `draw(page)`. |
| `part(modId, name, draw)`, `draw_part(name, ...)` | A piece of a page: one mod draws it, and any page asks for it with `draw_part`, which returns `false` when no mod did. The game's page for a letter home asks for `"letter"`: `draw(soldier, x, y, w, h)` in place of the letter's paper. Name your own pieces `example_mod:name`. |
| `theme(modId, look)` | How the helpers below look, in every mod's pages: [A look of its own](#a-look-of-its-own). |
| `screen()` | The page on the screen, by name; `nil` in a battle. |
| `drawn_by(page)` | The id of the mod asked first for a page, or `nil` for the game. |
| `letter()` | The soldier whose letter home is open. |

**Pages**: `main`, `first_visit`, `career`, `squad`, `options`, `difficulty`, `reset`, `credits`, `mods` (QuarterMaster's), `briefing`, `ability` (choosing a command ability), `won`, `lost`, `war_won`, `war_lost`, `demo`, `memorial`, `letter`, `classic`, `classic_debrief`, `records` (Classic's stats), `mazocore`, `trench`, `trench_deck`, `trench_book`, `trench_supply`, `trench_debrief`, `pause` and `pause_options`. A mod's [own screen](#a-fully-custom-screen) is `<mod id>:<page id>`.

### Drawing helpers

They draw as the game's menus do, or in the look of a UI mod that sets a [theme](#a-look-of-its-own), so a page made with them fits either. The screen is 1280 by 720; the space for a page's content is `QM.UI.L`, `TOP` to `R`, `BOTTOM` (40, 92 to 1240, 640).

| Function | Draws |
|---|---|
| `frame(title[, back, note])` | The background and the page's name. `back` adds BACK: what its click does, as for `hit`. |
| `panel(x, y, w, h[, hot])` | A box. |
| `button(label, x, y, w, h, more)` | A button in a box; returns whether the mouse is on it. `more` as for `hit`, and `state`: `"main"`, `"danger"` or `"off"`. |
| `link(label, x, y, align, more[, size])` | A word that is a button, starting, ending (`"right"`) or centred (`"center"`) at `x`. `state` `"on"` marks the chosen one. |
| `text(text, x, y, w[, size, color, align])` | One line, smaller where it would not fit. |
| `paragraph(text, x, y, w[, size, color, align])` | Several lines; returns the `y` below them. |
| `row(name, value, x, y, w[, size])`, `bar(x, y, w, h, part)` | A name and its value; a bar filled from 0 to 1. |
| `picture(image, x, y, w, h)` | An image that fills a box, cut at its edges. |
| `tip(title, text[, rows])` | Words beside the button the mouse is on, with `{ name, value }` rows. |
| `ask(title, text, no, yes)` | A question over the page; each answer is `{ label, more }`. Draw the page first with `behind(draw)`, so nothing in it lights up. |
| `hit(x, y, w, h, more)` | Nothing: it makes a place clickable and returns whether the mouse is on it. |
| `inside(x, y, w, h)`, `at(x, y)` | Nothing: whether the mouse is on a place; the `more` of the button drawn at one. |
| `cover([alpha])` | Darkens what is drawn and takes its buttons away, for a dialog of your own. |
| `place(button, x, y, w, h)` | Nothing: moves one of the game's own button places (a table with `x`, `y`, `w` and `h`) while your page is on the screen. |
| `shown(text)` | Nothing: returns the text as the player will see it, replaced and translated, for text you cut up or measure. |
| `colors`, `font(size)` | The look's colours (`text`, `label`, `dim`, `link`, `accent`, `bad`, `panel`, `back`, `line`, each `{ r, g, b }` up to 255) and its typeface. |

What a click does goes in `more`: `run`, a function; or `id`, the label of one of the game's buttons (`"menu_back"`, `"menu_go"`), which calls the game's own `<id>Button`. A page that names no buttons keeps the game's, where the game has them.

### A look of its own

A mod that redraws the menus gives the helpers its look, so other mods' pages match it. Everything in it is optional, and what it leaves out is drawn as the game does:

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
| `colors` | Any of `QM.UI.colors`. |
| `panel(x, y, w, h, hot)`, `tip(x, y, w, h)` | Draw a box, and the box behind a tip or question. |
| `button(label, x, y, w, h, hot, state)`, `link(label, x, y, w, h, hot, state, size)` | Draw one; the places are QuarterMaster's. |
| `frame(title, note)` | Draws a page's background and name. |
| `dress(draw, page)`, `pages` | For pages no mod replaced: calls `draw()`, the game's drawing, with whatever changed around it. `pages` lists where: names, `"screens"` for mods' own screens, or `"*"`. |

The theme of the mod loaded last counts.

Game files: `includes/drawFiles.lua` (`drawState1`), `includes/urb_engine.lua` (`buttonUpdateMenu`), `includes/mainMenu.lua`, `includes/memorialView.lua`, `includes/trenchMenu.lua`, `includes/pauseMenu.lua`, `includes/trenchUI.lua`.

Template: [`menu-pages`](#starting-from-a-template).

---

<!-- group: Working with other mods -->

# Working with other mods

When two mods insert code at one line, QuarterMaster stacks both blocks. Trouble starts when one mod rewrites a line another hooks: the second mod's code lands in the wrong place or is lost. This page and [Compatibility patches](#compatibility-patches-and-adjusted-copies) cover the fixes, lightest first. The launcher's Patches tab runs the game's own patch code, so it shows what the game gets.

Terms used on both pages:

- **A**: the patch being placed or changed (yours, or the one a compatibility patch changes).
- **B**: the other patch A is placed on.
- **Site**: one place where A's own `pattern` matches the unchanged game file. A patch with `times = 3` can have three.
- **Block**: the code one patch inserted at a line.

Examples use `example_mod` (yours) and `other_mod`.

Template: [`other-mods`](#starting-from-a-template).

## Name your patches and declare what you need

- Give every patch an `id`. Patches are named `mod_id:patch_id`, with the id from `mod.json`, not the folder name; an `id` already starting with its mod id (`example_mod:require`) is used as it is. A patch without one is numbered by its place in the file, so adding a patch above renames it.
- If your mod builds on another, list it in `mod.json` under `requires` (it must be present) and `load_after` (your changes come after its).

A `.zip` mod reads these from its own `mod.json`; if that can't be read, the zip loads under its file name, with a warning.

## Where your block goes at a shared line

Where a new block goes among those at its line depends on the profile's stacking mode:

| Mode | A new block goes |
|---|---|
| Dependency order (default for new profiles) | Below mods it `requires` or loads after (directly or not), above mods that need it. Otherwise as in the older order. |
| Older order (older profiles, until switched) | After a line: on top, so the last-loaded mod runs first. Before a line: right above it. |
| Load order | At the bottom. |

In dependency order, `load_after` alone often does it. For the top or bottom of the stack, add `stack` to a pattern or regex patch:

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

- `"first"` puts the block on top, so it runs first; `"last"` at the bottom. Both work in every mode.
- Dependency order still holds: a `"first"` block goes right below the last mod it needs.
- Later code at that line never goes above a `"first"` block or below a `"last"` one, unless dependency order or a [stack rule](#stack-rules) says so.
- One mod's blocks keep their usual order. Other values are ignored with a warning.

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
- A needed patch in the same file runs first. If it did not apply (no match, or off), this patch and any patch needing it are skipped with the warning `needs_patch`.
- A needed patch in another file is only checked for being loaded and on.
- A name that matches no loaded patch only warns.
- Of two patches that need each other, the one that runs first is not checked, with a warning.

`requires` in `mod.json` is about whole mods.

## Anchors: placing your code on another mod's code

An anchor puts your code next to code another patch added, with your own `pattern` as the fallback when that patch isn't there:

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

With `other_mod` on, your line goes right after its block's last line; with it off, after `require "includes/directives"`. An anchor on another mod's patch is used only when your `mod.json` `requires` that mod.

### The three kinds of anchor

**B's first or last line.** `within` with `edge = "start"` (before B's first line) or `"end"` (after its last). Used only when B's lines there close every block they open, so never on a patch that ends inside an open `if`.

**A line inside B's code.** `within` with `pattern`:

```toml
[[patches.pattern.anchors]]
within = "other_mod:halt_fix"
pattern = "OtherMod.clearPath(soldier)"
exact = true
```

The text must be in the lines B wrote or kept there; lines a third mod added in between don't count. `*` and `?` work as in a normal `pattern` unless `exact = true`, which needs the trimmed line to match exactly. The match must be unique unless you set `nth`.

**A line anywhere in the file.** `pattern` without `within` searches the whole file as it is at that point, so it can find a line another mod added.

### Anchor keys

| Key | Meaning |
|---|---|
| `within` | B, as `mod_id:patch_id`. One patch; not `mod_id:*`. |
| `edge` | `"start"` or `"end"`. Needs `within`; not with `pattern`. |
| `pattern` | The text to find: in B's code with `within`, else in the whole file. |
| `exact` | `true`: whole-line match, no wildcards. Default `false`. |
| `nth` | Which match to use (1 is the first). |
| `position` | `"before"` or `"after"` the anchor line. Default: the patch's. |
| `b_site` | Which of B's places to use (0 is the first), when A is at none. |
| `check` | Hash of B's edge line, written by the launcher. Leave it out. |

### How an anchor is chosen

At each of A's sites, QuarterMaster uses the first anchor that works, else A's own `pattern`. An anchor on B works only at sites where B inserts on that line, rewrites it, or keeps it while rewriting lines around it, and A is never inserted more times than it has sites. An anchor also makes B run before A, overriding any priority or `before`/`after` (reported).

An anchor is skipped, and the site uses A's own `pattern` with the reason in the patch report, when:

- B or its mod is off, or B patches another file.
- The text is not in B's lines, or is there more than once without `nth`.
- B changed since the launcher made the edge anchor.
- It would make a loop of ordering rules with other anchors.

To move only some of A's sites, add a `sites` list (`[[patches.pattern.sites]]`). Each entry is `{ context = "<32 hex>", ordinal = 1 }`: a hash of the lines around the site in the unchanged game file, and which of the matches with those surroundings it is. The launcher's anchor picker and **Save as compatibility patch...** write these.

### What can take anchors

Pattern patches with `position = "before"` or `"after"`, and regex patches. An anchor on a copy or module patch, or with `position = "at"`, is skipped and reported. B can't be a module patch.

An `at` pattern patch takes anchors only when it runs as separate edits ([next section](#keeping-lines-other-mods-need-apply_as)) that only keep and add lines. Its anchors say where to find its own lines: `within` alone looks in B's code (`nth` picks among several); a `pattern` names a line its lines must contain exactly once. `edge` and anchor `position` are skipped and reported.

A regex patch's sites are its matches in the unchanged game file. The anchor says where to search; the regex then works as usual:

- `within` alone searches only B's lines.
- A `pattern` finds a line the regex must match exactly once.
- `edge` inserts the payload as whole lines before B's first line or after its last. Only for a regex that inserts (not `"at"`) with no capture group in `payload` or `line_prepend`; otherwise it is skipped as `needs_capture`.

Leave `position` off a regex's anchor. Anchors on regex patches need `regex_anchors` in `qm_features`.

## Keeping lines other mods need: `apply_as`

An `at` patch replaces its matched lines, so code other mods attached to them is lost (even if the payload repeats them) and later patches no longer find them. `apply_as = "edits"` on an `at` pattern patch runs it as separate edits instead:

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

- A line both have is **kept** as the game wrote it; other mods can still attach code to it.
- Payload lines between kept lines are **inserted** after the kept line above (or before the first kept line, at the top) and stack like a `before` or `after` patch.
- Other lines are changed or removed in place.

(An `after` patch could do this one; `apply_as` matters when new lines sit between kept ones.)

- A pattern line with `*` or `?` is never kept.
- All pattern lines must still match in order. Lines another mod inserted between them are skipped over; lines another mod changed are not.
- A place where another mod's lines sit inside lines you change or remove is skipped (`edits_refused:split_change`), so no mod's code is removed.
- On a `before` or `after` patch with several pattern lines, `apply_as = "edits"` only does the skipping-over.

The patch runs as one replacement instead, with the warning `edits_refused:<reason>`, when:

| Reason | Cause |
|---|---|
| `ambiguous` | The lines pair up in more than one way, often from repeated `end` lines. |
| `scope` | A new line next to a kept line opens or closes a block, as when wrapping a kept `function` line in a new function. |
| `long_string` | A kept or new line is inside a long string or comment. |
| `too_large` | The pattern and payload are too long to compare. |

### Two mods changing the same line

When two mods' `at` patches change one game line, the second no longer finds it. The launcher reports "both change line N" and offers to keep either change; the other patch then runs as separate edits and skips only that edit (warning `hunk_skipped:<n>`). A compatibility patch records the choice with [`skip_hunks`](#skipping-one-edit-of-an-at-patch). QuarterMaster never merges two changes to one line.

## Order and failures within one file

- `on_failure = "skip_mod"` skips the rest of that mod's patches **in that file only**, as the game patches each file when it loads it.
- `on_failure = "abort"` stops the game with a Lua error when it loads that file; the launcher shows it as an error before launch.
- Copy patches run before the file's pattern and regex patches, which can then patch copied code. A copy whose `after` names a pattern or regex patch of the file runs right after it; `mod_id:*` rules never move copies.
- QuarterMaster adds a block at the top of `main.lua` (the Steam safety code) and one at the end. A `prepend` copy goes below the first, an `append` above the second; an append ending in a top-level `return` stays last (`copy_after_footer:return`).
- No patch can match lines QuarterMaster adds to `main.lua`. Lines it changes in place (the save folder line in `conf.lua`, the score upload in `includes/external.lua`) work as `before` or `after` lines; a patch that would remove or rewrite one is not applied there (`matched_qm_startup_code: skipped`).

## Code checks

The launcher reads the patched code in the order the game runs it and flags combinations that probably don't do what their authors meant. These are warnings and notes; none blocks a launch. To silence a finding you have checked, list `<check>:<name>` (or `<check>:*`) in `mod.json`, with the name from the last column:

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
| `dead_code` | A patch adds code in a branch that never runs (`if false then`, `if(1 == 0) then`). | The function, or the file outside functions |
| `early_return_shadow` | A patch adds code after another patch's unconditional `return` in one function (a `return` inside an `if` doesn't count). | The function, or the file outside functions |
| `bypassed_hook` | A mod's `at` patches took a call or test out of every game line that had it, and another mod still calls or tests it the old way. | The function or the test as shown (`calcDamage`) |
| `block_balance` | One mod's patches on a file open more blocks than they close, or the reverse: a pair that opens and closes one block breaks the file when one is off or fails. | The file (`main.lua`) |
| `moved_scope` | Previewing a fix: it moves a patch's code into another function, which runs at another time with other locals. | |
| `free_name_changed` | Previewing a fix: a name the moved code uses means something else at the new place. | |

```json
{ "overrides": ["redefined_global:loadModSettings", "key_collision:ctrl+f9", "early_return_shadow:*"] }
```

Either of the two mods a finding names can silence it. This `mod.json` list is unrelated to `[[overrides]]` in `qm.toml`. The checks read tokens and blocks, not full Lua, so unusual code can fool them, and they miss names built at run time.

### Checking in the running game: a diagnostic test run

In the launcher, **Diagnostics > Trace globals...** starts the game once with tracing on, watching up to 50 names per field:

- **Globals to watch.** Until the end of the first frame, each new value one of these gets is listed in order, with the file, line, mod and patch that set it (or the game's code). Two mods setting one name is the usual reason a mod's function disappears.
- **Functions whose callers to count.** After loading, each of these (`name` or `Table.name`) counts its callers for the rest of the run: does your hook run once per event, or more?

The fields start with the names from `redefined_global`, `capture_before_define`, `double_hook` and `name_collision` findings. The run uses the whole profile, backs up the save first and loads more slowly; the result stays in the profile's run log. Normal launches are never traced.

## What isn't supported

- Anchors on copy, module and one-replacement `at` patches ([what can take anchors](#what-can-take-anchors)).
- Stacking a one-replacement `at` patch (it has no block; as separate edits, its new lines stack), or a regex that replaces text or inserts inside a line.
- Merging two mods' changes to one line, and `on_failure = "skip_mod"` across files.
- Moving an appended copy above a `return` at the end of a file; the launcher's compile check stops the launch and names the patch.
- Gating a single entry on a QuarterMaster version.

---

# Compatibility patches and adjusted copies

**A**, **B**, **site** and **block** are defined in [Working with other mods](#working-with-other-mods).

## Compatibility patches

A compatibility patch is an ordinary mod that changes *other* mods' patches so they work together: a `mod.json`, a `qm.toml` with `[[overrides]]` entries, and patches of its own if needed.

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

This is also the only practical way to get fingerprints and site hashes. Fix the conflict in the launcher first (turn off or order patches, anchor a patch on another mod's code, run an `at` patch as edits, keep one of two changes to a line, order blocks at a shared line, or pick whose files load in the Assets view), then choose **Save as compatibility patch...** on the fix in **Mods > Patches > Fixes**.

- The id is `compat_<mod>_<mod>`; you choose the name. `requires` and `load_after` list every mod the fixes touch, at your version or newer; `qm_features` lists what its `qm.toml` uses.
- Each fix becomes one `[[overrides]]` entry with its fingerprint, explained in a `README.txt`. An Assets view choice becomes one `[[asset_choices]]` entry per file it decides, if it leaves any file out.
- The launcher saves only when the profile with the new mod instead of the fixes gives the same game code in every file.
- Saving installs the mod, turns it on and removes the fixes it replaces; **Undo** reverses all of it.

Load order changes and [adjusted copies](#adjusted-copies) can't be saved. Resume a paused fix, and turn on the mod a fix applies to, first. The result is an ordinary, shareable mod folder.

### Override keys

| Key | Meaning |
|---|---|
| `patch` | The patch to change, `mod_id:patch_id`. Required. |
| `disable` | `true` turns it off. |
| `priority` | A new priority. |
| `before`, `after` | Patches it runs before or after. |
| `anchors` | Anchors, tried before the author's. |
| `replace_anchors` | `true` drops the author's anchors. |
| `sites` | Which sites the anchors apply to. |
| `apply_as` | `"edits"` or `"literal"`, for an `at` patch. |
| `skip_hunks` | Edits of an `at` patch that don't run, so another patch's change stays. |
| `stack_below`, `stack_above` | At a shared line, put its block below or above another patch's. |
| `stack_site`, `stack_side` | The line and side of a stack rule. Optional. |
| `fingerprint` | The patch's content when the entry was written. Optional, recommended. |

An entry must make a change (`fingerprint`, `stack_site` and `stack_side` alone don't). An unknown key (a typo such as `disabled`) makes the whole entry invalid, so a half-read entry never applies; the rest of the mod still loads.

An entry applies only when the compatibility mod `requires` every mod it names (in `patch`, `within`, `before`, `after`, `stack_below`, `stack_above` and `skip_hunks` `keep`), so a mod only changes mods it was built for. Mods match by id (any case) or `provides`; `load_after`, `recommends` and `suggests` don't count. An entry that fails this is ignored and reported.

### Fingerprints

```toml
[[overrides]]
patch = "other_mod:old_halt"
fingerprint = { anchor = "<32 hex>", payload = "<32 hex>" }
disable = true
```

`anchor` hashes where the patch goes (target, pattern, position), `payload` its code; ids, names, priorities and `before`/`after` are not hashed. If the other mod changes that patch, the entry switches off; if the patch only got a new id, the entry finds it by content. Without a fingerprint, the entry applies to any patch with that name.

### Stack rules

A stack rule puts one patch's block directly below or above another's at a shared line. It beats a `stack` hint and works in every stacking mode.

```toml
[[overrides]]
patch = "example_mod:require"
stack_below = "other_mod:load_module"
stack_side = "after"
```

`stack_below` or `stack_above` names the other patch. `stack_site` (`{ context = "<32 hex>", ordinal = 1 }`, written by the launcher's stack view) limits the rule to one game line, else it acts wherever both blocks meet. `stack_side` is `"before"` or `"after"` the line, else both. Where placements disagree, the strongest wins: the player's own rule, then a compatibility patch's, then dependency order, then the author's `stack` hint.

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

`ordinal` counts the patch's edits from 0 (kept lines don't count), `vanilla` is that edit's pattern lines, trimmed, and `fp` is the patch's content. `keep` (optional) names the patch whose change stays; its mod must be in `requires`. If the patch changed or the edit is gone, nothing is skipped and the entry is reported.

### Choosing whose file loads

When two mods you require replace the same sound, image or font, the one loaded last wins. An `[[asset_choices]]` entry picks the winner for one file:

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
| `leaves_out` | Per other source, what it doesn't load: a mod's `assets/...` files, or for a `faction:` source, the game names it leaves alone. |

The winner's mod and every mod under `leaves_out` must be in `requires` (a faction counts as its mod). The entry does nothing while the winner's mod is off, and the player's own choice for the file or its group beats it. Of two compatibility patches naming one file, the later in load order wins. The Assets view shows the file as chosen by your mod.

### Who wins, and what the player sees

The player's own fixes win, then compatibility patches (the later in load order, when two change the same thing), then the author's keys. A compatibility patch's `disable` always applies: no player fix turns a patch back on.

Each entry's status shows in the game log, `patch-report.json` and the launcher's Patches tab:

| Status | Meaning |
|---|---|
| `applied` | In effect. |
| `rejected_not_required` | Names a mod this mod doesn't require. Ignored. |
| `waiting` | The target mod is off. |
| `target_missing` | The target mod has no such patch. |
| `suspended_drift` | The patch changed since the entry was made, or several patches could be meant. Off. |
| `superseded` | A later compatibility patch changes the same thing. |
| `superseded_by_profile` | The player's own fix on that patch wins. |
| `invalid` | Unreadable (unknown key, bad name, no change). Skipped. |

## Adjusted copies

A player can replace one of your patches with an adjusted copy on a line they pick in the launcher. Copies live in the profile; `qm.toml` has no key for them.

- A copy runs as the original's mod, in the original's place. That mod's `on_failure = "skip_mod"` covers it, `mod_id:*` rules match it, and a crash in it names the mod, the copy and its fix.
- A copy's lines match only their exact text: `*` and `?` are not wildcards.
- A copy applies as many times as the original. A copy of a regex patch is a pattern patch inserting the regex's text, so only a regex that inserts whole lines (its payload ends in a line break, its position is not `at`) and reads no part of its match (no capture group or `root_capture`) is copied; any other regex is moved with an anchor instead.
- A copy doesn't run while its mod is off, failed to load or is missing, and no compatibility patch can change it.

---

<!-- group: Testing and publishing -->

# Testing and debugging

## A working loop

1. Keep your mods in a workspace folder, one subfolder each, and set it in **Settings > Paths** (a missing folder is created). Then pick a side (below).
2. After each change, run `qm lint <mod>`, or save in the [Mod Engine](#the-mod-engine), which runs the same check. It catches a pattern that no longer matches without starting the game.
3. Launch from the launcher or with `qm launch`.
4. Read the log, or watch it live in [debug mode](#debug-mode)'s console window.

`qm watch` copies the workspace mods into the library and runs `qm validate` on every save; `--relaunch` also restarts the game.

Test a change kept to one [game mode](#game-modes) in that mode, and in one other to see it stays out. Classic's standard start reaches a battle fastest; [The modes](#the-modes) says how the others start.

### Library or Workspace

A workspace folder adds a **Library | Workspace** switch beside the profile picker: which mods the launcher shows and the game runs. Switching restarts the launcher.

| Side | Mods | Profiles |
|---|---|---|
| Library | Your installed mods. **Sync now** (Settings > Paths) copies the workspace mods in, once by itself for an empty library. Mods you uninstall stay out until you sync. | Your normal ones. |
| Workspace | Only the workspace mods, run from their folders, so an edit is in the next launch. **Sync now** rereads the folder after you add or remove a mod; delete a mod's folder to remove it. | Its own. |

The workspace folder can't be changed or cleared on the Workspace side. Both sides share the save slots.

Subfolders starting with `_` or `.` aren't mods. **Write the game's files here** (Settings > Paths) fills `_game_dump` in the workspace folder with every file in the game's archive (code, images, sounds, fonts). `qm sync-workspace <folder>` copies a folder's mods into the library.

## Debug mode

Turn debug mode on with the **Debug mode** switch (Settings > Launch), `-debug` or `--debug` on the game's command line (a shortcut to `mnb.exe`, or Steam's launch options), or the environment variable `QM_DEBUG=1`. Without it there is no console window, and only the game files your mods patch are dumped.

In debug mode a console window shows the log live, including everything the game and mods `print`. Every Lua file the game loads is dumped, patched or not, and the dump functions (`qm.dump_game_files`, `qm.dump_patched`; see [the `qm` Lua module](#the-qm-lua-module)) and keys work:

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

The game's AI overlay is off in the released game, and its F5 sets off an artillery shell at the pointer in a battle. For testing, QuarterMaster can unlock the overlay and put an air strike switch on F5 (a player would call them cheats): use the **Developer commands** switch (Settings > Launch), `-dev` on the command line, or `QM_DEV=1`.

| Key | Does |
|---|---|
| F1 | Shows or hides the AI overlay: each soldier's decisions as text above him (needs the game's Floating text option). |
| F5 | Turns the dev blast on or off. While on, a right-click calls an air strike on that spot. |

They also appear under the Controls screen's **QuarterMaster** tab. `require("qm").dev` is `true` while they are unlocked. Debug mode and developer commands are independent.

Game files: `main.lua` (`love.keypressed`, `love.mousereleased`), `includes/urb_engine.lua` (`aiDebug`, `p38Strike`), `includes/mnb2.lua` (`floatyText`).

## Files QuarterMaster writes

All in the game's `Mods/qm/`:

| Path | Holds |
|---|---|
| `log/latest.log` | This run's log: mods loaded, patches applied or missed, and everything `print`ed. `prev.log` is the run before. |
| `log/err.log` | Errors only (`prev_err.log`: the run before). |
| `log/crashes/` | One report per [crash](#crashes). |
| `patch-report.json` | Every patch, override and anchor's outcome as data, and the run's warnings from QuarterMaster's Lua. |
| `game-dump/` | Game files before patching: those your mods patch, or in debug mode every file loaded (all after Ctrl+Shift+D). |
| `dump/` | The same files after patching, to read your patch in place. A `.json` beside each says which patch wrote which lines. |
| `game-dump-full/` | The whole game archive, after Ctrl+Shift+Alt+D in debug mode. |
| `load-order.json` | The active profile's mods, order and fixes, written by the launcher. |
| `blacklist.txt` | Mod folder names to skip, one per line. You write it; QuarterMaster reads it. |

## Common problems

| What you see | Likely cause | Fix |
|---|---|---|
| "resulted in no matches" (log or lint) | The `pattern` isn't in the target file, or another mod changed the line first. | Recopy the line from `game-dump/`; check `target`. `dump/` shows what other mods made of it. |
| "resulted in N matches, wanted M" | `times = M` is set and the pattern is found another number of times. Matches past M are ignored. | Lengthen the pattern until it is found M times. |
| A syntax error in a game file stops the game | A payload left the file unbalanced: a missing `end`, or an `at` patch that removed one. | Open the file in `dump/` at that line. |
| "attempt to call a nil value" for your function | It ran before your module was required, or isn't global. | Check patch order; make the module global (`_G.ExampleMod = ExampleMod`). |
| "attempt to index global 'player'" | Code at a file's top ran before `love.load` made `player`. | Move it into a function called later. |
| A setting is always on | `modSettings.x` or `player.option_x` tested for truth: they hold 1 or 0, and 0 is true in Lua. | Compare with `== 1`, or use `QM.settings`. |
| A keybind does nothing | `on_trigger` names something the global table can't reach. | Make the module global; check the spelling. |
| The mod doesn't load | A missing `requires`, a failed feature gate, or an unreadable `mod.json`. | The log and the launcher say which. |
| "expected, got nil" in a crash, such as `bad argument #1 to 'draw' (Drawable expected, got nil)` | A name in your data or code is misspelt or never loaded. | The report's values show it; for `qm.toml` data, a `[QM][Check]` log line names the key and the nearest real name. |
| `[QM][Check] ... is not a loaded image` | An item pool entry names an image the game hasn't loaded, so it is left out. | Fix the name; the line suggests the nearest one. |
| "duplicate key `id` in table `patches.pattern`", mod skipped | The next patch's `[[patches]]` and `[patches.<type>]` lines are missing, so its keys fell into the patch above. | Add the two header lines above the line named. |
| A replacement image looks stretched | Its proportions differ from the original's, whose box it is fitted to. | Match the proportions, or size it under `[sprites]`. |
| A new image is far too large | With no original to size it by, it shows at its pixel size. | Add a `[sprites]` rule: `scale`, `like` or `size`. |

Game files: `main.lua` (`love.load`).

## Crashes

When Lua code crashes, QuarterMaster saves a report in `Mods/qm/log/crashes/`. A crash at startup (a module that doesn't compile or fails when required) or in a faction's `hooks.lua` is placed at the failing line of your file, quoted. A report holds what the error usually means, the mods it points at and how sure that is, the values on the failing line, the call stack with each step's owner, and the log's last lines. The game's crash screen adds a summary under "QuarterMaster Crash Attribution" naming the report. Both are always in English, so any player can send one to a mod author.

The failing line is often just where bad content surfaced (a misspelt name in a mod's data can crash the game's drawing code), so the report looks further:

| Finding | Means |
|---|---|
| A patch wrote the failing line | That patch's code failed (high confidence). |
| A mod's code was running | A mod's module, or a line its patch wrote, is on the call stack: at the failing line (high) or further up (medium). |
| A value came from a mod | A value on the failing line is in a mod's `qm.toml` or `faction.toml` data, or a mod passed it to a `QM` function such as `QM.Pools.edit`: high for a name looked up and not found, else medium. |
| QuarterMaster's own code failed | The report names the QuarterMaster file and line, and the mod that called it (medium). With no mod named, please report it as a QuarterMaster bug. |
| A warning shortly before | The log named a loaded mod in a warning just before the crash (low). |

A report with no finding says so and blames no patch. It also lists what mods gave besides patches (Lua modules, data tables, a `faction.toml`, `assets/` files), none of which shows on a game file's line.

The launcher's crash list shows the findings (values, call stack and earlier log lines under Details) and offers to turn the suspect off when a patch on the line or a high or medium finding names it. **Find the cause** on the Health card runs test launches, each leaving out half of what is left: the crash's suspect, fixes changed since the last clean run, the crashing file's patches, the mods the findings name, then every mod in the profile.

Patch ids and code in modules make errors carry your own file name and line.

The Health card's "Last run" also lists problems that didn't crash: errors in mods' files at load (first any `faction.toml` left out, so the game ran without that faction), and warnings counted by mod, such as a failed `QM.Events` handler, a `hooks.lua` that doesn't compile, or a faction or `[pools]` name the game lacks. [`QM.Log`](#qmlog-and-qmcheck) adds your own.

---

# Packaging and publishing

## Saves, Steam and safety

QuarterMaster does these for every modded game:

- **Steam stats.** Leaderboard uploads, new leaderboards, achievements, stats and stat resets are off while mods are loaded, keeping the player's Steam record clean. Don't turn them back on.
- **Steam must be running.** Without it, QuarterMaster shows "Steam is not running, or this Steam account does not own the game", closes the game when the box is dismissed, and logs `[QM] Steam did not start`.
- **Save slots.** Each profile has its own slot, so vanilla saves are never touched. A slot holds the Campaign, Classic and Mazocore saves with all their copies. A slot used with mods is marked modded for good; one locked as vanilla can't launch with mods.
- **Damaged saves.** The game reads its saves itself and takes the newest copy that reads: the save, `<name>.pending` (written first), `<name>.bak`, `<name>.bak2`, and `backUp.lua` for the Campaign; an unreadable set is kept as `<name>.unreadable-<date>` before the next save. A save file a mod loads with `love.filesystem.load` (one named `save...lua`) that fails is kept as `<name>.damaged`, and the mod gets `<name>.prev` or an empty table. `[QM] Save guard:` log lines say which.
- **Previous copies.** Before the game overwrites `saveMNB3.lua`, `saveMNB2.lua` or `saveMazocore.lua`, the old file becomes `<name>.prev`, so a lost write costs one save point, and if a write never reached the disk the game loads the `.prev`. These files move with their slot, restoring a backup makes the slot's saves the backup's and clears the game's own copies (a backup without a Mazocore run leaves the slot's run alone), and when the game deletes one of these saves (resetting the Classic career does), its `.prev` goes too.
- **Faction saves.** A save made with a faction loads without it ([Players, profiles and saves](#players-profiles-and-saves)).

Fields you add to `player` are saved with the game: name them after your mod (`player.example_mod_kills`) and expect them missing from saves made before it was installed.

Game files: `includes/external.lua` (`uploadScoresHelper`, `steam_increaseClassicWins`), `main.lua` (`love.quit`), `includes/urb_engine.lua` (`op_resetClassicButton`).

## Building a release

```bash
qm lint ExampleMod
qm pack ExampleMod --out dist
```

`qm pack` writes `ExampleMod.zip` (named after the mod's folder) and prints its release index entry with the SHA-256; it refuses an `id` the site can't list. Inside is one folder named after the mod (`ExampleMod/mod.json`, `ExampleMod/qm.toml` ...), so unpacking into Mods gives `Mods/ExampleMod/`. Players install the zip from the launcher or drop it into Mods as it is. Don't leave it beside the folder it was packed from: only one of the two loads ([The files in a mod](#the-files-in-a-mod)). The Mod Engine's [Release](#releasing) view does all this.

Before packing, raise `version` in `mod.json`, add a `README.md` (the mod's page), list needs under `relationships`, and set `min_qm` / `qm_features` for newer features.

## Updates

`update_keys` in `mod.json` tells the launcher where new versions appear:

```json
{ "update_keys": ["GitHub:your-name/your-repo#ExampleMod.zip"] }
```

After `#` comes the file attached to your GitHub release. The launcher reads the first `GitHub:` key; other keys (a `"Nexus:1234"` page id) aren't checked.

For players:

- The launcher checks at startup and every 6 hours (Settings > Updates turns this off; **Check now** checks at once). Mods listed on the site are checked through its mod list, others through their key's repository. A listed mod's repository is asked too, so a release is offered before the site lists it, versioned by the release's `qm-release-index.json` (several mods) or a version tag such as `v1.2.0` (one mod).
- Updates show in a note and on the Mods screen (**Updates** filter, **Update all**). **Install mod updates automatically** installs them while the game is closed; a mod's Overview can set this per mod.
- Browse shows the version each install gives, and asks first when it is older than yours.
- The new version replaces the old in every profile, unless **Keep the old version when a mod updates** is on: then the profile in use moves to the new one and the others keep the old.
- A mod linked to the workspace folder updates from that folder only.

QuarterMaster updates itself the same way. When a newer release is out, **Update and restart** in Settings > Updates downloads it, replaces the launcher and loader together and restarts (the game folder's loader is replaced at the next launch); **Go back to the previous version** restores the replaced ones.

## Listing a mod in the launcher's Browse tab

Published mods appear on the QuarterMaster site and in the launcher's **Mods > Browse** tab for one-click installs and updates. The site looks for new releases every 15 minutes, though GitHub can delay a run by an hour or two; players who have the mod hear sooner, as their launcher asks the repository. Listing takes three steps.

Template: [`publish-ready`](#starting-from-a-template).

### 1. Make the repository findable

Either:

- **A topic.** Add the topic `quartermaster-mod` to your GitHub repository (the gear next to "About"). Mods found this way are marked **Discovered**.
- **A registration.** Open a pull request on [gamiseus.github.io](https://github.com/Gamiseus/gamiseus.github.io) adding one file, `registry/<owner>.toml`, named after your GitHub account:

  ```toml
  repository = "your-name/your-repo"
  ```

  It is checked automatically ([What the site checks](#what-the-site-checks)); if every check passes, it is merged for you and the mod is listed, marked **Registered**. One file lists up to ten repositories; to add one later, open a pull request adding it to your file.

  ```toml
  repositories = ["your-name/your-repo", "your-name/another-repo"]
  contact = "optional: how to reach you"
  ```

### 2. Add a `[publish]` table

It goes in the `qm.toml` beside the mod's `mod.json`; the game ignores it.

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
| `repository` | Your repository's exact `owner/name` (letter case doesn't matter). Required. It stops forks and copies being listed by accident: a fork is listed only once its own `[publish]` names the fork. |
| `asset` | The release file to install. Default: the release's first `.zip` or `.qmpack`. |
| `summary` | One line for the list, at most 200 characters. Default: the first line of the mod's description, cut at a word with "…" when longer. |
| `image` | The card's picture: a `.png`, `.jpg`, `.webp` or `.gif` in the mod's folder (subfolders are fine: `"art/preview.png"`), at most 1 MB, cropped to 16:9. Default: the first letter of the mod's name. |
| `channel` | Only `"stable"` for now. |

The site finds `qm.toml` files up to three folders deep: at the repository's root, `mods/<id>/qm.toml` and `<Mod name>/<version>/qm.toml` all work. The mod's id comes from the `mod.json` beside it.

### 3. Publish a release

Create a GitHub release and attach the archive: a `.zip` holding the mod folder with its `mod.json` (as `qm pack` builds), or a launcher `.qmpack`, which can hold several mods, exported with **Put every mod's files in the modpack** on (without it, a modpack only names mods Browse already lists).

The **latest** release is the mod's listing. The site checks that the archive holds a `mod.json` with the id of the folder that published it, and records the archive's SHA-256. The launcher refuses a download whose hash differs, so never replace a release's files; publish a new release instead.

**Older releases and betas.** Of your last ten releases, the others that hold the mod are offered too, checked and hashed the same way: players pick one from the card's **Versions**. A picked version installs beside the one they have, for their active profile only. A beta is a release marked **Set as a pre-release** on GitHub, or one whose version says so (`1.2.0-beta.1`, `1.2.0-rc.1`); GitHub never makes a pre-release the latest, so the listing stays on your finished release. A player on a beta is offered the next beta or the finished release as updates; everyone else gets finished releases only. Each version's `min_qm` and `qm_features` show on it, so players see what it needs.

### What the site checks

Every release of every listed mod is checked, however it was found. A registration pull request gets the same checks and a comment naming any it failed.

**The pull request** adds or extends exactly one file, `registry/<owner>.toml` (or `registry/<owner>-<name>.toml`), listing only that owner's repositories, each public, not archived and not already registered.

**The mod's id** is 1 to 64 lowercase letters, digits, `_` or `-` (`example_mod`, not `ExampleMod`); other ids aren't listed. An id belongs to the first repository that lists it, so pick one nobody uses.

**The archive** is read, never run. These are refused, and the comment says where each was found:

| Refused | Why |
|---|---|
| Programs and native libraries (`.exe`, `.dll`, `.so` and the like, however named) | Their contents can't be checked. |
| Compiled Lua | It can't be read. Ship the source. |
| Paths that leave the mod's folder, links, zip bombs | Nothing honest needs them. |
| Code that is downloaded and then run | |
| Code hidden by encoding (long character-code lists, escaped text, decoded text passed to `loadstring`) | |
| Windows command-line tools, and where passwords, keys or browser data are kept | |

These are held for the site's owner to decide on:

| Held | |
|---|---|
| Running programs, native code | QuarterMaster rates both High ([the security scan](#the-security-scan)). Say in the pull request what the mod uses them for. |
| System functions reached indirectly (`getfenv`, `os[...]`, `debug.sethook`) | The capability scan can't follow them. |
| Reading where the user's files are (`os.getenv("APPDATA")` and the like) | |
| Network use and run-time code loading in the same file | Code could arrive over the network. |
| Packed code (a line over 4,000 characters, long encoded blocks), scripts the game doesn't run (`.bat`, `.py`), nested archives | |
| A pull request from an account under a week old, or not from the repositories' owner | A public member of the owning organization counts as the owner. |

Network access, raw file access and run-time code loading alone aren't held; the mod's page lists them under "Can do". A refused or held release isn't listed: the previous one stays until it is cleared, and its page says a newer release is being checked. A held older release or beta is left out of **Versions**. `qm lint` shows these capability findings before you publish.

### Several mods in one repository

Give each mod its own folder with a `mod.json` and a `qm.toml` holding `[publish]`. They can share one archive (a `.qmpack`, or a `.zip` with each mod in its own folder) or have one each, chosen with `asset`.

### The mod's page, and removal

Each listed mod gets a card in the site's list and a page with its `image`, README (the mod folder's `README.md`, else the repository root's), latest release notes as changelog, and `requires` and `conflicts` from `mod.json`. The README loses scripts, frames, styles and plain `http` links; relative links and images point at your repository.

The launcher shows an installed mod's README from its folder, with its `https` images and relative images inside the mod's folder (png, jpg, gif or webp, up to 2 MiB). Ship your README's pictures in the mod's folder so both places show them.

A mod that breaks the rules or harms players goes on the site's denylist. To unlist your own, remove its `[publish]` table or the topic, or for a registered repository open a pull request removing it from your file. Installed copies stay on players' machines.

---

# The Mod Engine

The Mod Engine is the launcher's screen for making mods: a file list and an editor that runs `qm lint`'s checks as you type, with **Patch Studio**, **Sprites**, **Vehicles**, **Structures**, **Maps** and **Release** views beside **Files** at the top. The **Mod Engine** switch at the bottom of the sidebar opens and closes it.

It edits the mods in your workspace folder (**Settings > Paths**, see [A working loop](#a-working-loop)), on either side: on the Workspace side a saved file is in the next launch; on the Library side, **Sync now** copies the workspace into the library.

## The three columns

| Column | Shows |
|---|---|
| Workspace | Each workspace mod: name, kind (patches, faction, assets, or no mod files yet), version and last full check result. Folders starting with `_` or `.`, and `qm`, are left out. |
| Files | The open mod's files. **New file** and **New folder** create in the picked folder (or a picked file's folder); a `/` in the name makes folders on the way. **Rename** also moves, with a `/`. **Move to the Recycle Bin** can be undone from the Bin. Names starting with `.` are hidden. |
| Editor | The open files as tabs, a `*` marking unsaved ones, with their problems below. |

**Library**, under the workspace list, opens installed mods read-only, since the launcher keeps them as installed. **Copy to workspace** copies one into a new workspace folder named after it (`-2` and so on if taken) and opens the copy. On a mod's **Overview** tab, **Edit in Mod Engine** opens a workspace mod and **Open in Mod Engine** a library mod, read-only.

## Starting from a template

A template is a small working mod for one part of the modding kit, commented where it matters; its first lines say what it does, what to change first and which wiki section explains it. Its made-up names (`example_mod`, Example Mod, `ExampleMod`) become yours, in file contents and file names.

- **New mod** (above the workspace list, and on the page before a mod is picked) opens the catalog, sorted by this wiki's groups and pages, with a search box. Each template shows its files and what to try next; **Read it** opens its wiki section. The id follows the mod's name until you type your own; the folder is the name without spaces or punctuation. **Create mod** makes it and opens the template's first file.
- **Add example** (Mod Engine header) adds a template to the open mod under its names: files are copied in; patches, config entries and faction sections go into your `qm.toml`, `config.toml` and `faction.toml` under a comment naming the template (your faction's id, name and side stay); needed features go into `mod.json`. The dialog lists every change first and overwrites nothing: if a file, id, module name or faction key exists with other content, it says so and adds nothing. **Empty mod** and **A compatibility patch** are whole mods, so only New mod offers them.
- `qm new` makes the same mods from the command line ([Templates](#templates)).

Both dialogs ask about unsaved changes first.

| Page | Template | Shows |
|---|---|---|
| [What a mod is](#what-a-mod-is) | `empty` | A mod.json and a qm.toml with no patches: the start of any mod. |
| [Replacing art and sound](#replacing-art-and-sound-assets) | `replace-sounds` | Sounds and music replaced by same-named files; larger sound pools. No code. |
| | `sound-lines` | Two files for all 35 contact calls, one call for two of its sets, the crate jokes silenced, with sound lines. No code. |
| | `replace-images` | A game image at four times its resolution, new images given a size, a replacement lined up with the game's. No code. |
| | `replace-text` | The M1's description from a .txt file, text in the game's code replaced where drawn, a font replaced. No code. |
| [Game modes](#game-modes) | `game-modes` | Changes kept to one mode: enemy waves for Classic or the Campaign, a weapon changed in Trench mode only, more tactical points in Special operation. |
| [Buffs and perks](#buffs-and-perks) | `object-auras` | Buffs held by map objects, without Lua: woods that slow and hide those among the trees, more where they are thicker, sandbags that hold better and shrug off blasts, an engineer who strengthens the cover round him, barbed wire that cuts. |
| [Classes and skills](#classes-and-skills) | `class-skills` | Class skills changed, given your code or another class's skill, removed, moved and added (a fourth for riflemen, two past level 3 for medics), with buffs and a perk. |
| | `faction-classes` | An Allied class renamed with its own weapons, bonus and badge; its skills changed, borrowed, removed, moved and added; plated body armour as a gunner's skill; buffs on a unit, rank and vehicle, two as auras. |
| [Resources](#resources) | `resources` | A sniperscope battery for scouts and snipers, sprint stamina, a gunner's rounds spent one a shot, command points for an air recon. |
| [Weapon behaviour](#weapon-behaviour) | `faction-weapon-kinds` | Weapons that behave like others: a reloading AT rifle fired prone, a quiet SMG, a rocket launcher, Boys rifle loot replaced, a rifle firing the odd grenade, a bayonet, a guided missile. |
| | `weapon-behaviour` | QM.Weapons on game weapons: a quiet night-sight kind on the M1 Carbine and Sten, the PzB 39 bursting like the Boys rifle, an M1 bayonet, an M1919 that hurts armoured cars. |
| | `faction-era-weapons` | Weapons of another era: a sabre that charges, a bow whose arrows hurt only the soldier they land on, a musket that is slow to load, smokes and fires in volleys, a cannon ball along its line, and an ability that fires every musket at once. |
| [Ordnance](#ordnance) | `ordnance-tables` | Grenades, mortars, barrages, air strikes and supply drops without Lua: a frag replacement also on a class skill, a rifle grenade, heavier fire support, commander abilities (barrage, heal, reveal, rifle platoon), battle conditions. |
| | `custom-grenade` | A grenade and a rifle grenade with their own sprites and explosions, each on a class skill; the Axis fire the rifle grenade in place of theirs. |
| [Fire support](#fire-support) | `fire-support` | A heavy mortar for riflemen and the Axis; a barrage, bomber run and supply drop as fourth skills; a rocket barrage, a Lua radio check and the spotter plane offered more often as commander abilities. |
| [Guided rounds, drones and aircraft](#guided-rounds-drones-and-aircraft) | `drones` | Drones without Lua: one circling a clicked spot that dives on the nearest vehicle, a grenade dropper on the radio operators' fourth skill, enemy diving drones all battle. |
| | `aircraft` | Landing aircraft without Lua: a medical one that heals around a clicked spot and leaves a medic, a transport with six paratroopers, a supply one with two crates. |
| [Vehicle turrets, overlays and guns](#vehicle-turrets-overlays-and-guns) | `vehicle-overlays` | Images on game vehicles without Lua: an open hatch on the Sherman's turret, a back-deck machine gun that tracks targets and flashes, dust while moving, a sweeping half-track searchlight. |
| | `vehicle-guns` | Vehicle guns firing the mod's rounds, without Lua: a top-attack guided missile from the Allied M5 anti-tank gun, an unguided rocket from the German Pak 38. |
| | `vehicle-turrets` | Turrets without Lua: a cupola on the Sherman's turret with its own targets, machine gun and commander, a bow machine gun, a rocket launcher paired with the Puma's cannon. |
| [Campaign maps and waves](#campaign-maps-and-waves) | `campaign-maps` | Which game map builder makes each Campaign battle, without Lua: a ruined-town first battle with no landing, towns and ruins for some sectors, no snow, sand ground, and a shorter war (commented out). |
| | `waves` | Enemies by Classic wave and Campaign sector, without Lua: SS and Fallschirmjäger mid-game, a late Tiger, a forest of Jäger and snipers, Volkssturm everywhere. |
| [Objectives](#objectives) | `objectives` | Battle conditions that set tasks, like the game's LINK UP and SECONDARY DUTIES, without Lua: demolition, a wounded soldier to bring back alive, a crossing to hold, a time limit, a crate to carry; most for double experience or none. |
| [Map types](#map-types) | `map-types` | Map types without Lua: an old town, cobbled city blocks with high-ground rooftops, then ruins; in one Classic battle in two and the Campaign's Aachen battles. |
| | `map-groups` | Groups without Lua: woods of oaks and pines in patches, kept off the roads, with rocks and bushes round the oaks, and hay bales and fences along the edges; a village of lanes and a cobbled high street with houses along it. |
| | `map-prefabs` | Prefabs and lines without Lua: farmyards of a barn, bales and a cart put down together, fenced round with gates where the farm lanes cross; a bending farm track the lanes end at; walled compounds with barrel towers. |
| [Map objects](#map-objects) | `placed-objects` | Map objects placed without Lua: log walls in the mod's image, tank traps, a farm truck with its own wreck, a battle condition that wires the front and leaves a steadying ammo crate, a commander ability that builds a wall where clicked, new looks for cars, churches and trees. |
| [Structures](#structures) | `structures` | Window, door and broken walls in the game's church and ruins, without Lua: sight only through openings, cover under the window, beside altar and pew, either side of the ruined wall. |
| [Zones and spawns](#zones-and-spawns) | `zones` | Ground to hold, without Lua: a village the enemy holds, with soldiers in it and more coming until it is taken; camps that send out soldiers until their tents are destroyed; a bog walked round; stragglers from the far end on any Campaign map. |
| [Civilians](#civilians) | `civilians` | Civilians without Lua: townspeople who flee gunfire and can be hit by strays, a penalty for killing one, hidden fighters among them at Aachen. |
| [Faction mods](#faction-mods-factiontoml) | `faction-minimal` | A faction that takes over the Allied side with a new name. No art, no code. |
| | `faction-names-text` | Soldier names from text files, vehicle call signs, a game text, the opening's words, rank names with each promotion's skill. |
| | `faction-grenades` | A grenade with its own explosion replacing the frag and on a class skill, a rifle grenade replacing the game's, a heavier rocket for the engineer's bazooka, a satchel charge that breaches doors, a reskinned contact frag. |
| | `faction-fire-support` | Heavier mortars and barrages, a bomber run skill, lighter strafing, the faction's own supply crates, commander abilities (barrage, tank, squad buff, aid station, recon flight, rifle platoon), battle conditions that change numbers, darken the battle or ground planes. |
| | `faction-hooks` | A faction's Lua for what the file can't express: run once, and on every soldier, weapon and vehicle made. |
| | `faction-reader` | A code mod that asks which faction holds each side and what its weapons and vehicles are called. |
| | `faction-both-sides` | One faction for both sides: a German side with its own rifle, names and tank name, an Allied M20 with its own wreck, a shared grenade. |
| [Faction art and sound](#faction-art-and-sound) | `faction-art` | Soldiers drawn with the faction's own frames, variants and class looks; a reskinned Sherman; its own voice lines; game images and sounds replaced while it is active. |
| [Faction vehicles and weapons](#faction-vehicles-and-weapons) | `faction-weapons` | A game weapon reskinned with new art, sound and stats, a new weapon based on another, weapon and loot pools, a weapon swapped in everywhere. |
| [Changing game code](#changing-game-code-qmtoml) | `first-patch` | One pattern patch: a game line found and your code put after it. |
| | `pattern-patches` | Pattern patches in the three positions, a two-line pattern, and short-form patches grouped for the Patches tab. |
| | `regex-patch` | Regex patches: a number in game code set from a variable, and a line added inside a function. |
| [Adding your own Lua files](#adding-your-own-lua-files) | `module` | Your own Lua file loaded with the game, run every frame and wrapping a game function, plus functions added to a game file. |
| | `code-recipes` | Battle code: shorter waits between Classic waves, a timed message, an on-screen button costing tactical points, sandbags where you click next, reinforcements, the wounded patched up each wave. |
| [Events, saves and the AI](#events-saves-and-the-ai) | `events` | Lua answering the game's events: battle start, waves, save, load, vehicle arrival, kills, promotions, battle result; also the vehicles the game sends, changed (one with its own wreck), and a fog condition. |
| | `mod-save` | Values kept in the save with QM.Save: the squad's kills across the slot, shown after each battle with QM.Debrief, and a record of battles won and how. |
| | `ai-hook` | The Axis steered with QM.AI: snipers that pick out officers and radiomen and stay put, officers pointing out the enemy, a rush each wave, tanks hunting Allied vehicles. |
| [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml) | `options` | Options under Settings on QuarterMaster's page and in the launcher, read from Lua: a checkbox, a choice, a button, a submenu, an option shown only when it applies. |
| | `keybind` | A key of your choosing that runs your code; players can rebind it in game. |
| | `mod-operations` | Operations cards: one opens a page with a button, the other a screen the mod draws. |
| | `menu-pages` | Draws on the main menu and in place of the credits, beside any other mod that changes the menus. |
| [Working with other mods](#working-with-other-mods) | `other-mods` | Patches sharing lines with other mods: above or below their code, needing another patch, anchored on another mod's code, keeping lines others need. |
| [Compatibility patches and adjusted copies](#compatibility-patches-and-adjusted-copies) | `compat-patch` | A small mod making two others work together: it turns one patch off, orders another and anchors a third. |
| [Testing and debugging](#testing-and-debugging) | `debug-page` | An Operations card and page for the mod's author, shown only in debug mode. |
| [Packaging and publishing](#packaging-and-publishing) | `publish-ready` | A mod with a README, changelog, update source and [publish] table, ready for the Release view. |

## Editing

The editor colours Lua, TOML, JSON and Markdown. **Ctrl+S** saves, **Save all** saves every open file, **Ctrl+F** finds and replaces, and **Ctrl+Space** suggests:

| In | Suggests |
|---|---|
| `qm.toml`, `qm/*.toml` and `faction.toml` | The keys of the table you are in, such as `[patches.pattern]`'s. |
| `structures.toml` | A zone's keys, and the kinds and facings. |
| `mod.json` | The manifest's keys. |
| Lua files | QuarterMaster's Lua API (`QM.settings`, `QM.Menu`, ...), the game's global functions and tables with their file and line, and Lua's keywords. |

Keys and descriptions come from the site's [editor schemas](#editor-schemas). Files keep their line endings and UTF-8 byte order mark. Sounds and files over 2 MB don't open; clicking an image opens it in [Sprites](#sprites-lining-up-images).

## Checks

A pause in typing checks the open file:

| File | Checked like |
|---|---|
| `qm.toml`, `quartermaster.toml`, `qm/*.toml` | As the loader reads it: TOML mistakes with their place, and keys it ignores. |
| `config.toml` | The option rules of [Settings, keybinds and menus](#settings-keybinds-and-menus-configtoml). |
| `faction.toml` | As `qm faction check`. |
| `structures.toml` | As the loader reads it: each profile's mistakes at its table, and keys naming no game image or mod file. |
| `mod.json` | The rules of [mod.json](#modjson). |
| Other TOML and JSON | Syntax only. |
| Lua | Compiled with the game's Lua, so a syntax error shows its line. Needs the game folder set, or the problems list says Lua wasn't checked. |

Saving also runs `qm lint`'s full check: every file, and whether each patch finds its place in the game's code. A patch that finds none is marked on its `qm.toml` line, a summary counts those that did, and the mod's workspace row shows the result. **Check mod** runs it without saving. Click a problem to open its line. [Feature names](#feature-gates-min_qm-and-qm_features) the mod uses but doesn't list are added to `mod.json`'s `qm_features`, and the check says which.

## Files changed elsewhere

You can also use another editor. An open file changed on disk reloads if it has no unsaved changes; otherwise the editor offers **Reload** (take the disk's) or **Keep mine** (save yours over it) and won't save until you choose. Leaving the Mod Engine, opening another mod or closing the launcher with unsaved changes asks first: **Save all**, **Don't save** or **Cancel**.

## The Patch Studio

**Patch Studio** (workspace mods only) builds patches against the game's code without typing the lines to find. Its right side lists the mod's patches: **Edit** opens one, **New patch** starts a pattern, regex, module or copy patch. **Edit** on a workspace mod's **Patches** tab opens the patch here too.

1. **Pick a game file.** Each game Lua file shows how many of the active profile's patches change it. The list fills once the game folder is set.
2. **Choose the lines to find.** Click a line or drag over several; **Extend up**, **Extend down** and **Shrink** adjust by a line. The studio lists where the lines are found (click a line number to go there). A pattern patch changes every place it finds (or **Times** of them), so extend the choice until it is found once.
3. **New patch > Pattern patch** takes the lines without their shared indentation (matching ignores indentation). The id starts as `<mod_id>:` and follows the name until you type your own.
4. **Write the code to add.** The payload editor shows the game's lines around it, dimmed.
5. **Result** shows the file as the game would load it, with the mod's patches and this one applied by the same patch engine. New lines are marked, with a note on whether the patch applies, finds nothing or finds a different number of places than **Times**, and whether the result compiles (with the game's Lua, when the game folder is set).
6. **Add to qm.toml** (or **Save** for an opened patch) writes it, keeping the file's comments and layout. A new patch uses the short form (`[[pattern]]`) and adds `short_patches` to `qm_features`, unless `qm.toml` already uses the long form or the mod has no `mod.json`. An opened patch keeps its own form and file (`qm.toml` or a `qm/*.toml`), and keys the form doesn't show. **Remove** takes a patch out.

**Other mods' changes** marks the lines the active profile's mods add, with the patch behind each, and starts the result from the file as they leave it, as if your mod loaded last: a line another mod changed may no longer match. If the profile already loads your mod, its saved patches are in that file, and the result says so.

**Requires**, **Run before** and **Run after** are picked from existing patches (your mod's and the active profile's): a mod, then one of its patches. Module and copy patches get smaller forms: a module's Lua file and the game file it loads before; a copy's files and where they go.

## Sprites: lining up images

**Sprites** draws one of your mod's images over the game's, as the game would, so you can line it up and save its placement; the image file itself never changes.

1. **Pick your sprite**, or click an image in Files. The view finds where the game shows it (an `assets/` image replaces the game's image of that name; a faction's goes where `faction.toml` puts it) and draws the game's image under it. The dashed outline is the **game's box**, the space the game gives the image. **Drawn at** gives your file's resolution as a multiple of the game's.
2. **Compare with** any other image: the game's, this mod's or another mod's. In a numbered set (`allied_attack1`, `allied_attack2`, ...) the arrows step through frames that should line up.
3. **Line it up.** **Match the drawing** fits your sprite's drawn part over the other image's. Then drag to move, drag a corner to resize, drag the round handle to turn, or use the arrow keys (Shift: ten pixels) and the **X**, **Y**, **W**, **H**, **Turn** and **Mirror** fields. **Reset** refills the game's box; **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.
4. **See it clearly** with **See-through**, **On top**, **Blink** (alternating the two) and zoom (wheel, **Fit**, **Game size**).
5. **Save to mod** (Ctrl+S) writes the placement: `[sprites.<name>]` in `qm.toml`, or the image's entry in `faction.toml`'s `[sprites]`. Only what differs from the game's box is written, nothing else in the file changes, and the needed feature is added to `mod.json`. **Revert** returns to the saved placement.

Your image reloads when its file changes, so your art program's saves show here. Picking another image or leaving the mod with an unsaved placement asks first.

### Making debris

**Make debris** cuts jagged pieces from your sprite (a vehicle's body or wreck), sized like the game's debris for a vehicle you pick, at your image's scale to that vehicle's body: a start for its debris images. Set the piece count and jaggedness; **Cut again** recuts. The file name goes before the number (`vehicles/example_tank/debris` writes `debris1.png`, `debris2.png` ...), replacing files of those names. Older pieces of that name past the new ones stay and are taken too; the save names them. A [vehicle reskin or variant](#vehicles-vehicles) takes them with `debris = "vehicles/example_tank/debris"`.

The name it offers follows the body. A body under `assets/` that replaces the game's gets the game's names (`assets/sprites/sherman_debris`): the pieces replace the game's while the mod is on, each at its game piece's size. Any other name under `assets/` is also loaded as a new image of that name, so any other body gets its own folder, or `vehicles/<tag>/` when that is under `assets/`.

Pieces come finished like the game's debris: **Burnt** darkens them and scorches them brown toward the middle; **Ink** outlines each in near-black, 1 to 3 pixels wide, inside the edge so the size holds. Turn **Burnt** off and set **Ink** to **None** for clean pieces.

### Making a wreck

**Make wreck** draws a burnt wreck from your sprite (a vehicle's body), sized like the game's wreck for a vehicle you pick, at the same scale: a start for its wreck image. The dialog gives the game wreck's size, and says when the game uses another vehicle's wreck for it.

- **Turret**: none, the game's turret for that vehicle, or a mod image (a turret beside your body image comes first). It lies **On the hull**, turned by the slider, **Blown off** to one side, or is **Gone**.
- **Scorch marks**, **Burnt** and **Ink**: dark marks, then darkened and outlined like [debris](#making-debris).
- **Again** redraws the scorch marks and the turret's fall.

**Save wreck** writes one PNG, replacing a file of that name. A [vehicle reskin or variant](#vehicles-vehicles) takes it with `husk = "vehicles/example_tank/wreck.png"`, and any mod with `wreck` on [`[vehicles.<tag>]`](#a-vehicles-own-wreck).

The name it offers follows the body, as for [debris](#making-debris): a body under `assets/` that replaces the game's gets the game's wreck file for that vehicle (`assets/sprites/sherman_husk.png`), which replaces it; a vehicle that leaves another's wreck, and any other body, gets `wreck.png` in the body's folder, or in `vehicles/<tag>/` when that is under `assets/`.

### Making a crater

**Make crater** draws a crater in the game's style (a dark, half-clear splash of spikes, a lighter floor, scattered stones) for one of the game's craters: `crater` (explosions outside a roofed building, drawn larger for bigger blasts), `deepCrater` (the heavy bomber's bombs and the V-1) or `uxoCrater` (under an unexploded bomb). It is drawn at twice the game's size and shown at the game's.

- **Spikes**, **Spike reach**, **Floor**, **Stones** and **Darkness** shape it; **Ink** outlines the floor and stones.
- **Again** redraws spikes and stones with the same settings.
- The game's crater sits under yours on open-field ground for comparison.

**Save crater** writes one PNG. Saved as `assets/sprites/crater.png` (the default), it [replaces](#replacing-art-and-sound-assets) the game's while the mod is on. The game turns each crater at random, so one that points one way looks wrong.

Game files: `main.lua` (`love.load`), `includes/urb_engine.lua` (`createCrater`, `createExplosion`), `includes/bcChecks.lua` (`affectMap`).

## Vehicles: putting a vehicle together

**Vehicles** shows a game vehicle as the game draws it with your mod on: its images in the game's order (body, driver, turret, passengers, gunner), yours or the game's, sized and placed by your `[sprites]` rules, with your [turrets](#turrets-on-a-vehicle) and [overlays](#overlays-images-on-a-vehicle) at their offsets.

1. **Pick the vehicle** (those your mod changes are marked) and any [variant](#variants-vehicle_variants) your mod gives it.
2. **Turn** the hull and the game's turret with the sliders; your turrets turn with what they sit on. A vehicle starts facing as the game spawns it: Allied to the right, German to the left.
3. **Set the crew and state.** Only options that matter here appear: driver and gunner (their images, whether the game's turret aims, whether guns fire), passengers if the vehicle has their picture, moving or firing if one of your overlays shows only then.
4. **Pick a turret** in the list or by its pivot. Its fields hold every turret key; empty ones use the default or the parent's value, in grey. On the drawing, drag the pivot to move it, its arc's end dots to set how far it turns, and the red dot to place the muzzle. A turret that aims gets a slider to turn it by hand within its arc.
5. **Arrange the drawing.** **Drawn** puts a turret above the body, above the turret or on top; **Move up** and **Move down** order it there (a turret always draws after the one it sits on). **Add turret** and **Remove** do as named. Overlays work the same way.
6. **Save** writes only the turrets and keys you changed to the file named under **Turrets** and **Overlays**, leaving comments and the rest intact. A change the game would refuse (an id with a space, an arc the wrong way round) isn't saved, and the view says why. **Discard** reverts. Switching vehicle or mod, or leaving, asks first. Saving adds `vehicle_turrets` or `vehicle_overlays` to `mod.json` if missing.
7. **Show** the arcs (from each turret's rest; a gun that points with its parent shows its cone when picked), the ranges, and the pivots with lines to their parents.
8. **Targets** sets the turrets working. **One per turret** gives each turret that turns to a target its own marker, as `QM.Vehicles.aim` would, plus one for the game's turret; **One for all** places one marker that each turret takes or ignores as in a battle. They run on a clock until **Pause**. Drag a marker, or nudge it with the arrow keys (Shift: farther), and the turrets turn at their own speeds and fire: dashed lines join each to its marker, shots show as lines from the muzzle, and the list counts each gun's rounds (and what is left, with `ammo`) through bursts and reloads. **Targets are vehicles**, offered when a turret takes only one kind or the vehicle has the game's turret, makes the markers vehicles.

The view runs on the game's Lua (set the game in Settings). Your turrets run QuarterMaster's turret code (range, kinds, arc, a parent-pointing gun's cone). The game's turret runs the game's code: it turns at the vehicle's speed, only while manned, the short way round, and settles on its aim within a degree. It stops about 4 degrees counterclockwise of its target (the code adds 1.5 radians where a quarter turn is 1.571), so its barrel passes beside the marker. A line shows where it points, solid once the main gun has locked on, which is where the game fires when loaded. The list says when the target is in its machine gun's sights (15 degrees either side for a soldier, 5 for a vehicle), why a turret ignores its marker (range, arc, wrong kind) or holds fire (gunner out), and QuarterMaster's warnings about your turrets. A turret that can't take its own marker turns to one it can.

The list also says where turrets come from: the most specific entry setting `turrets` (a variant's, the faction's vehicle, then in `qm.toml` `[vehicles.<tag>]`, the side's, `all`) gives the vehicle all of them. Turrets from `[vehicles.all]` or a side's entry are shared, so a change there reaches every vehicle that takes them. **Images** names each game image's file, its place in the game's box and how much of the file's size it shows; a note says when body and turret are [not to one scale](#vehicles-vehicles). A turret the game would drop (missing parent, an error) is flagged, as is an image the mod lacks.

Game files: `includes/urb_engine.lua` (`vehicleVsInfantry`, `vehicleVsVehicle`, `turretConeOfVision`), `includes/ai.lua` (`vehicleUpdate`).

## Structures: drawing walls and cover

**Structures** draws a [structure's profile](#structures-structurestoml) over its picture: the zones in colour and, for a building, the floors the game lays under it with their cover.

1. **Open** one of the mod's profiles, a game building, an image from the game, this mod or another, or a typed name.
2. **Draw** with **Line**, **Box**, **Circle** and **Polygon** (click each corner; double-click, Enter or the first corner closes it). Points snap to the picture's edges and other zones' corners; Alt places freely.
3. **Select** a zone to drag or reshape it; arrow keys move it (Shift: ten), Delete removes it. Its card sets kind, what passes, cover, resist, facing, the states it holds in, the shape and each point. **Cover beside** lays a cover strip along each long side of the selected object, facing it, and turns a `cover` zone over an object into an `obstacle`; drag a strip's ends for length, set **Width** for depth. **Earlier** and **Later** reorder zones, which decides a soldier's cover when two zones hold him.
4. **Test**: drag from a shooter to a soldier. The line shows where sight is blocked; the card names the blocking zone, the soldier's cover and from where, and the share of hits stopped at the set **Penetration**.
5. **Look at it** standing, fortified or destroyed (the wreck's picture), turned and resized as the map may draw it, on a checkerboard, dark or light ground. **Floors** and **Picture** hide those layers.
6. **Save to mod** writes the profile into `structures.toml`, keeping comments and other profiles, and adds `structures` to `mod.json`. **Revert** returns to the saved profile; **Remove from mod** deletes it. **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.

Leaving the mod with an unsaved profile asks first. When `structures.toml` changes on disk the list follows, and an open profile without unsaved changes reloads.

## Maps: a battle map as the game draws it

**Maps** builds a whole battle map with the game's own code and your mod's map types, `[campaign]` and `[map]` entries and images, then draws it with the game's drawing code: the ground with its patches and roads, buildings with floors and roofs, objects and shadows, trees, rocks and clutter, each at the game's size and place. It needs the game set in Settings.

- **Map** picks what builds it:
  - one of your [map types](#map-types-map_types);
  - a Campaign sector by the game's name and [steps](#where-in-the-campaign-where) ("Hedgerows (Campaign, steps 5 to 24)"), built as a battle there starts ([How the game makes a Campaign map](#campaign-maps-campaign)); every step of a sector builds the same;
  - a Classic or Trench mode battle, built as one starts: its ground, the first Germans and, in Classic, the squad on the left;
  - a special event (Brest, Heart of Germany, Aachen, Christmas around Bastogne, Cologne, Hill 103 in the outskirts of Brest, Moongrave, the Remembrance Day Offensive), each with its own map and ground.

  When your `[campaign]` or `[map]` puts one of your map types there instead, it is used, and the line above the map says so.
- **Seed** or **New seed** builds another map. Your map type's roads, buildings and rooftops match a battle with that seed, and so do its groups; the scatter around them, and the game's own maps, differ, since battles draw from the game's own random generator. The lock beside the seed keeps it while you edit.
- **Rebuild** rereads your mod's files.
- **View** turns the map's marks on and off. **Screens** marks each 1280-pixel screen and the battle's end. **Starts** shows where your squad starts (kept clear of groups) and the side the enemy comes in from. **Footprints** outlines each piece your map type's groups put down in its group's colour (fixed placements dashed), and marks where roads meet with their shape. **Areas** outlines the areas drawn on the map or marked by its groups, those soldiers are walked round hatched with their margin dashed, and names what a piece starts with the battle (a zone, spawns, a garrison, an objective); **Aura reach** how far each aura held by an object reaches, and **Faded roofs** draws the roofs as when soldiers are inside. **Night**, on a night battle (Moongrave), lays the game's night over each screen, with the fires and lamps glowing; off, the map is lit. **Show hidden** draws what a battle hides until spotted (enemy soldiers, guns and vehicles, mines, unfound crates); off, the map is as a battle starts. **Two seeds** builds a second map under the first.
- **Zoom** fits the map's height, or shows 10% up to game size; Ctrl and the wheel zoom about the pointer. The wheel or a drag in any direction moves the view, and the strip above the map shows all of it, with where the view is; a click on the strip goes there.
- **New map type** adds one to your mod's `qm.toml` by its key, with the name players read if you give one. Tick the box to list it in `[map] types` as well, so Classic battles are fought on it. Classic draws from every mod's list together, so once one exists, the game's own field comes up only if a list has a `"game"` entry.

When the obstacles on a map leave soldiers no way through, the line under the map says how far along they get.

The line under the map counts what it holds (buildings, roads, trees, rocks, objects, clutter), the hidden enemies, mines and crates, and your mod's images. Battle conditions (rolled as a Campaign battle starts), the interface and weather aren't drawn.

The panel beside the map has two tabs. The button at the end of the toolbar hides it, and its edge drags to make it wider.

**Edit**, on one of your map types, is the map editor. The map builds what the editor holds a moment after each change, before anything is saved.

- At the top: **Save** (Ctrl+S) writes the map type into `qm.toml` after the check, keeping the comments and layout of what didn't change, and adds the features it needs to `mod.json` (`map_types`, `map_groups`, and `obstacles`, `zones`, `spawn_zones` or `objectives` when it uses them). **Undo** and **Redo** (Ctrl+Z, Ctrl+Y) go back through the edits; a slider dragged or a number typed is one step. Under **More**, **Revert** goes back to the file, and **Delete the map type** takes it out of `qm.toml` and `[map] types` (a `[campaign]` entry or Lua that names it is left as it is).
- The outline lists the map type's own roads, buildings and objects entries (under **Roads**, **Buildings** and **Objects**), its groups in the order they go down with their children and members (each member's share of the picks beside it), its [areas](#areas-on-a-map-type) and the pieces placed by hand, filed under their sets. **Add a group**, **Add a child**, **Add more** (an area, roads, buildings or objects) and **Remove** work on what is picked. The up and down arrows, Home and End move through it, and the bar under it drags to give it more or less of the panel.
- Drag a piece from **Pieces**, or a group from the outline, onto the map to place it there by hand; it goes into the set named under **Pieces** (none unless given). A placement's **What goes here** makes it a piece of its own or a slot one of a group's pieces fills for each seed; under **By hand** are its chance, spread, rotation jitter, name and link. With a buildings or objects entry picked, a click on a piece puts it in that entry.
- **Area**, under **Add more**, waits for you to draw one: drag on the map, or click for one of a usual size (Enter puts one in the middle of the view, Esc leaves it). The area picked moves by a drag inside it and sizes by its handles; **Shape** makes it a circle or a box again. Under **In battle** are its zone, objective, garrison and spawns. With a group picked, the box it stays inside has handles too, and a drag of one writes that side of its `area`.
- On the map type itself, **Height** sits under **Length**, locked until its lock is opened, since a taller map needs a mod that shows it.
- **Properties** shows the map type's own keys, or those of the group, member or fixed placement picked, under headings (placing, where, weights, paths and the rest). Nothing is written as code: lists of tables are cards to open, add, move, copy and remove, tables of names have a row each, lists of numbers or points a box each, and a value left open (kept for Lua) is picked as text, a number, yes or no, a list or a table. Each key has its help (**More** shows the rest of a long one), its default greyed in the empty box or named in its list ("(default: smooth)"), a slider where it has a range, and × to take it out again; a key's table goes too once its last key is out, so `clumps = {}` is never left behind. Keys measured on the map (`area`, `edge_distance`, `keep_start_clear`, a fixed piece's `x` and `y`) are in pixels and slide over the map's length or height. Two keys that are the ends of one span share a row with a slider for each end: an area's `from` and `to` (along the map) and `top` and `bottom` (down it), a rect's sides, a range's `min` and `max`. An area also shows where its box lies on the whole map, and a span whose ends are the wrong way round says that nothing fits. Setting an area's bottom or right side alone writes its top or left side too, so `qm.toml` reads `{ top = 0, bottom = 100 }`. A key written more than one way, such as `scale` (a number or a range) or `road` (yes, dirt or cobble), has a list of its ways; a key that names a group picks from the map type's groups; a key marked * is needed by its table. **Find a setting** narrows the list. In a narrow panel each label sits over its key's box.
- A group's properties start with its name and priority (**Earlier** and **Later** change it) and what it put down in the last build, with why the rest found no room. Then come curves of how likely a spot is across the map's height and along its length, as the generator weighs it, and its near-rules with the groups put down before it. On the map, the group's pieces are outlined and everything outside where it may go (its area, the start kept clear, its edge and end distances) is dimmed.
- **Pieces** are the game's map objects, trees and rocks with their pictures, and your mod's images: search them or pick a kind, then click one to add it to the group picked, or drag it onto a group in the outline.
- **My groups** keeps groups you save in the launcher's data, with copies of their images, to add to any mod (the images are copied into its `map/` folder). Nothing in a mod refers to them.
- Click a piece on the map to pick its group and member, the roads, buildings or objects entry that put it down, or an area. Lines join each placement to the one it is linked to. Drag a fixed placement to move it; **Pin it here** makes a group's piece a fixed placement where it fell, and its group puts down one fewer.

Edits not saved yet stay while you look at another view. Picking another map, another mod or another screen asks first whether to save them. An edit the check can't read (a `pattern` with no `kind`, say) leaves your mod's map types out of the build, and the map says so above it until the edit is put right.

**Report** lists each group of your map type with how many it wanted and put down, how many found no room and mostly why, and its time; messages from the game's code or QuarterMaster while building; and, for your map types, the length and the check's results.

Game files: `includes/urb_engine.lua` (`mapReset`), `includes/mapBuild.lua` (`generateBiome`), `includes/mapGeneration.lua` (`generateMap`), `includes/drawFiles.lua` (`drawState0`).

## Testing your mod

**Test in game** (Mod Engine header) asks about unsaved changes, backs up the active profile's save slot, and runs the game with only the open mod and the mods it requires (`requires` in `mod.json`, followed through theirs). The other mods are off for that run only; the profile is unchanged.

The mod must be on in the active profile. On the Library side the library also needs a copy with the same id (**Sync now**); on the Workspace side every workspace mod can run. When a test can't run, the **Test run** panel says why and offers the fix (turn on the mod or a required mod, or sync); a required mod that isn't installed must be installed first.

The panel follows the log live: errors and warnings, or every line with **Show every log line**. A line naming one of your mod's files (`Mods/example_mod/includes/hud.lua:12`, or a module patch's `[string "includes/example_mod"]:12`) links to that line. It also shows whether [debug mode](#debug-mode) is on, for a console window and the patched files. After the game closes, **Put the save back** restores the slot as it was before the test. The run is listed in Diagnostics like any test run.

## Releasing

**Release** walks through [Building a release](#building-a-release) in four steps:

1. **Version.** Pick the next fix, feature or major version, or type one newer than the current.
2. **Changelog.** One line per change. **Write version and changelog** sets the version in `mod.json` and under `[manifest]` in `qm.toml` (nothing else changes) and adds the lines under a new `## <version>` at the top of `CHANGELOG.md`, creating it if needed.
3. **Check and pack.** The full check runs first; the zip is made only if it passes and the site's mod list accepts the `id`, otherwise the problems are listed. It goes to `_releases\<folder>` in the workspace folder, never beside the mod's folder, with its size and SHA-256; **Open the folder** shows it in Explorer.
4. **Publish.** **Open new release page** opens GitHub's new release page for the mod's repository (`repository` in `[publish]`, else `github` in `mod.json`) with tag `v<version>`, title and changelog lines filled in. Attach the zip and publish; QuarterMaster uploads nothing. If `qm.toml` has no `[publish]` table, the view shows one to copy, and the site's registry line ([Listing a mod in the launcher's Browse tab](#listing-a-mod-in-the-launchers-browse-tab)).

---

<!-- group: Reference -->

# Game reference

The game (1.0) is about 127,000 lines of Lua. These are the parts mods use most. For the rest, extract the files with Ctrl+Shift+D in [debug mode](#debug-mode) and search them.

## Files

| File | Holds |
|---|---|
| `conf.lua` | Window and engine settings. |
| `main.lua` | Start-up, asset loading (`love.load`), input. |
| `includes/urb_engine.lua` | Most of the game: soldiers, classes, vehicles, the battle's buttons. |
| `includes/ai.lua` | AI of both sides, enemy spawning. |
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
| `includes/profileStore.lua`, `includes/profileMigrations.lua` | Saving and loading profiles, with their backups; bringing an older profile up to date. |
| `includes/mainMenu.lua`, `includes/menuChrome.lua`, `includes/trenchUI.lua` | The menus and the pieces they are drawn with; each menu page is a module of its own (`careerMenu`, `squadMenu`, `optionsMenu`, `modsMenu`, `classicMenu`, `campaignBriefing`, `recordsUI`). |
| `includes/mazocore.lua` and `includes/mazocore*.lua` | Mazocore: one squad on one long map. |
| `includes/landing*.lua` | The Omaha landing's sea, boat and briefing cards. |
| `includes/trench*.lua`, `includes/classic*.lua` | Trench mode's and Classic's rules, menus and screens. |
| `includes/campaignMemorial.lua`, `includes/memorialView.lua`, `includes/battleRecords.lua` | The memorial, its letters and the records. |
| `includes/sessionServices.lua` | Installs the game's own wrappers of its functions as `love.load` ends. |

`main.lua` loads them with `require` lines at its top: the newer modules into globals first (`ProfileStore`, `Weapons`, `Mazocore`, `MainMenu` and others), then the older files, `includes/directives` last; libraries, menus and `includes/sessionServices` after that.

Game files: `main.lua`, `conf.lua`.

## When things run

| Function in `main.lua` | Runs |
|---|---|
| `love.load()` | Once at start: images and sounds, the save, `setOptionVolume()`, then the game's own wrappers (`SessionServices.install()`) and the opening logo. Asset mods load just before that call; factions and mod configs just after. |
| `love.update(dt)` | Every frame, before drawing. |
| `love.draw()` | Every frame. |
| `love.keypressed(key)`, `love.keyreleased(key)`, `love.textinput(t)` | On keys and typed text. |
| `love.mousepressed(x, y, button, istouch)`, `love.mousereleased(x, y, button)` | On mouse clicks. Buttons fire on release. |
| `love.quit()` | On exit. |

To run code in one, patch `after` its `function` line ([Module patches](#module-patches)).

Game files: `main.lua` (`love.load`, `love.update`, `love.draw`, `love.mousereleased`).

## The `player` table

`player` is the global table holding the game state. The game saves it, with anything you add.

| Field | Holds |
|---|---|
| `player.deployedTroops` | Every soldier on the map, both sides. |
| `player.deployedVehicles` | Every vehicle and gun on the map. |
| `player.screenx`, `player.screeny` | The camera offset: map position = mouse position + this. When a mod zooms, use [`QM.Camera.mouse`](#where-things-are). |
| `player.tp`, `player.command` | Tactical points; seconds left of the commander's take-command skill (the player orders every Allied soldier meanwhile). |
| `player.gameType` | `0` the Campaign and Mazocore (with `player.mazocore` set), `1` Classic and every mode started from it. |
| `player.mnb2SubGame` | The Classic mode, while `gameType` is `1`: `0` the standard start, `2` Hasty, `3` Close protection, `4` Special operation, `5` Proper planning, `6` Last stand, `7` Airborne challenge, `8` Trench mode, `9` Rush (also sets `player.mnb2Hardcore` to 1), `99` a special event. |
| `specialEvent` | A global, not a `player` field: the date's special event, such as `"Xmas"`, `"Halloween"` or `"Brest"`. Its battle is `mnb2SubGame` `99`; some map code reads it elsewhere too (12 December to 12 January: gifts on Ardennes maps, lights on trenches). |
| `player.currentWave`, `player.currentKills` | Classic's wave number; kills this battle. |
| `player.mnb2Miss` | Classic: enemies that got behind your start line, up to 10. At 10 the battle is lost. |
| `player.mnb2Rank` | Classic's commander rank, which unlocks its modes. |
| `player.gameState` | `0` in battle, `1` in menus. |
| `player.diff` | Campaign difficulty: 0 at first, 1 more per war won, up to 4. |
| `player.unlock` | Weapon upgrade tiers per class: `player.unlock.rifle[1]` and so on. |
| `player.buildings`, `player.placeables`, `player.deco` | Buildings, placed objects (wire, sandbags), decals. |
| `player.groundType`, `player.forest`, `player.fire` | Terrain patches, trees, active fires. |
| `player.lootables` | Items on the ground. |
| `player.particles` | Active particles. |

Game files: `includes/urb_engine.lua` (`newProfile`), `includes/profileMigrations.lua` (an older profile brought up to date), `main.lua` (`specialEventForDate`), `includes/mnb2.lua`.

## A soldier

An entry of `player.deployedTroops`, called `dude` or `soldier` in the game's code.

| Field | Holds |
|---|---|
| `id` | A unique number. `convertedId(id)` gives his index in `player.deployedTroops`, or -1. |
| `faction` | `"allied"` or `"axis"`. |
| `tag` | The unit art, such as `"allied"`, `"sarge"`, `"para"`, `"french"`, `"grunt"`, `"crew"`, `"axis"`, `"officer"`, `"volks"`, `"vg"`, `"ss"`, `"fj"`, `"jager"`, `"luft"`, `"feld"`. |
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
| `onFire` | Above `0` while burning; he then takes no move orders. |
| `selected` | Selected by the player. |
| `flagged` | Seconds he stays revealed to the other side. |
| `save`, `maxSave` | Veterancy saves left and earned. |
| `skill1Timer`, `skill2Timer`, `skill3Timer` | Class skill cooldowns, in seconds. |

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
| `rof`, `rofTime` | Rate of fire as shown; the real delay between automatic shots. |
| `jam`, `jammed` | Jam chance per thousand shots; jammed now. |
| `sound`, `magSprite` | Fire sound and magazine image names. |
| `rgCapable` | `1` if it fires rifle grenades. |

To add a weapon without a faction, [wrap](#wrapping-a-game-function) `weaponCreator`: build yours for your tag, call the original for the rest. An unknown tag gets a `k98`.

Game files: `includes/urb_engine.lua` (`weaponCreator`), `includes/weapons.lua` (`Weapons.create`), `includes/ai.lua`, `includes/drawFiles.lua`, `includes/localisation.lua`.

## A vehicle

Entries of `player.deployedVehicles` have `tag` (`"sherman"`, `"tiger"` ...), `faction`, `callSign`, `x`, `y`, `rotation`, `health`, and `operationalTimer` (seconds before it leaves; `999` stays). Its images are mostly `<tag>Body`, `<tag>Turret`, `<tag>_husk` and `<tag>_debris1` onward.

Game files: `includes/ai.lua` (`vehicleUpdate`), `includes/vehicleEngine.lua`, `includes/drawFiles.lua`, `main.lua` (`love.load`).

## Menus and buttons

| | |
|---|---|
| `menuPage` | The screen shown. The game uses 0 to 28 (1 its main menu, 21 its records, 22 Mazocore's briefing, 28 its Mods page, which QuarterMaster's page takes); QuarterMaster's 85 to 87 open its page's tabs; mods' own screens are 100 and up. |
| `buttons` | The current screen's buttons, rebuilt every frame in the menus and every 0.05 seconds in a battle. |
| `Button.new(x, y, width, height, label, status, hoverable, tooltip)` | Creates a button. `status` `"active"` accepts clicks. |
| `<label>Button()` | The global function a click calls, in a battle and on most screens. The squad panel (3), the briefing (6), the card pick (7), the records (21), Mazocore's briefing (22), Trench mode's screens (24 to 27) and the Mods page (28) handle only their own buttons. |
| `uiFade` | The menu's opacity (0 to 255), to fade your drawing with. |
| `bigFont`, `cardFont` | The menu fonts. |
| `mousePrompt` | The click the game awaits after a button such as a gear buy or radio call: 1 to 109 for the game's, 9001 up for QuarterMaster's. While set, the next click on a soldier or the map goes to that number's code. |

Screens by `menuPage`: 1 main menu, 2 career panel, 3 squad panel, 4 "Mission successful" (Campaign), 5 squad lost or retreat, 6 briefing before a Campaign battle, 7 ability card pick, 8 options, 9 demo screen, 10 Classic's debrief, 11 first-time warning, 12 credits, 13 Classic's menu, 14 war won, 15 war lost, 16 advanced options, 17 reset profiles, 18 memorial, 19 training or war, 20 Trench mode's result.

**Buttons in a battle.** `buttonEngine` rebuilds the battle's buttons every 0.05 seconds and draws none of them: add yours on each rebuild and draw them yourself. A click calls `<label>Button()`, but a label containing any of these goes to the game's handler: `troop_`, `veh_`, `icon_`, `tipCuez`, `specking_`, `skill_`, `playerSkill_`, `headStone_`, `conditionSelect_`, `trenchAbility_`, `trenchShopAbility_`, `directiveOffer_`, `myDirectives_`. The label `buildingz` calls nothing. A label containing `mnb2` shows, on hover, the global of that name above Classic's bar. Start your labels with your mod id and keep these words out.

Game files: `includes/urb_engine.lua` (`Button.new`, `buttonUpdateMenu`, `buttonEngine`), `includes/drawFiles.lua` (`drawState1`), `main.lua` (`love.mousereleased`).

## Useful functions

| Function | Does |
|---|---|
| `randNbr(max)` | A random whole number from 1 to `max`. |
| `distanceCheck(x1, y1, x2, y2)` | Distance between two points. |
| `distanceCheck2(a, b)` | Distance between two units. |
| `los(x1, x2, y1, y2)`, `los2(shooter, target)` | Line of sight between points or units. `los` takes both x values, then both y values. |
| `underCover(dude)` | Whether a soldier is in cover. |
| `floatyText(dude, text)` | Text floating above a soldier, if the floating text option is on. |
| `anounceStuff(text, key)` | An announcement. With a `key`, it takes the place of any announcement still showing with the same key. |
| `createGrunt(x, y, spec)` | Spawns an AI-controlled Allied soldier (tag `"grunt"`). |
| `spawnAxisTroops(x, y, spec)` | Spawns a German soldier. |
| `createAlliedSoldier(dude)` | Fills an empty table with a new Allied soldier's fields. |
| `weaponCreator(weapon, tag)` | Fills a weapon table for a tag. |
| `death(dude, killerId, outcome)` | Carries out a death; does nothing unless `health` is 0 or less. The game passes the killer's id (for Classic's rescues) and how he fell (`"bleed"`, for the memorial); both may be left out. |
| `moraleHit(dude, amount)` | A morale hit. |
| `buffer(dude, buffType)`, `hasBuffByTag(tag, dude)` | Gives a timed buff; tests for one. |
| `giveAward(dude, award, icon)`, `hasAward(dude, name)` | Medals. |
| `revealAllEnemies()` | Reveals every German soldier for 30 seconds, except those with a stealth or camo buff. |
| `spawnMNB2Wave()` | Spawns a Classic wave. |
| `offerDirective(amount)` | Offers `amount` random directives to pick from. |
| `createFire(x, y, size)` | Starts a fire. (The game passes a fourth, where a molotov's fire came from, for its own records.) |
| `createExplosion(tag, x, y, dad)` | An explosion. `tag` is the kind (`"mortarExplosion"`, `"mineExplosion"`, others in the function); `dad` the soldier responsible, or nil. (The game passes three more for its ribbons, memorial and smoke-only shells; leave them out.) |
| `p38Strike(x, y, shots)` | An air strike on a point. |
| `destruction(x, y, radius, foo)` | Destroys cover and decals in an area. |
| `createLootByName(name, x, y)` | Drops an item. |
| `addParticle(particle, type, x, y, rotation)` | Fills a particle table; then `table.insert(player.particles, particle)`. |
| `newProfile()`, `updateProfile(player)` | Resets `player` to a fresh profile; upgrades a loaded one. |
| `setOptionVolume()` | Applies the volume options. |

Game text is global variables in `includes/localisation.lua`: `weaponText_<tag>`, `<spec>_skillText_1` to `_3`, `mouseOver<Class>Spec`, `conditionTitle_<n>` and `conditionText_<n>`, `lootText_<item>` ... Change one by assignment in a patch, a `.txt` file in `assets/text/`, or a faction's `[text]`.

Game files: `includes/urb_engine.lua`, `includes/mnb2.lua`, `includes/ai.lua`, `includes/particlesSystem.lua`, `includes/directives.lua`, `includes/localisation.lua`.

---

# Tools

The launcher's own mod editor is the [Mod Engine](#the-mod-engine).

## The `qm` command line

`qm.exe` sits beside `qm-launcher.exe` (the installer makes it optional and can add it to PATH). It shares the launcher's library, profiles and saves.

| Command | Does |
|---|---|
| `qm new <id> "<name>" [--template <t>]` | Creates a mod folder from a template (below). |
| `qm lint <mod_dir> [--fix]` | Checks `mod.json` and any `faction.toml`, runs every patch against the game's files (a pattern matching nothing is an error), names features used but missing from `qm_features` (`--fix` adds them), and lists what the code can do. Run it before each release. |
| `qm validate [--mod-dir <dir>] [--json]` | Runs the enabled mods together offline; reports conflicts. |
| `qm test-patches [--target <file.lua>] [--mod-dir <dir>]` | For each game file, the patches run on it in order, with result and lines written. |
| `qm faction check <mod_dir> [--json]` | Checks a faction and lists what it changes. |
| `qm watch [--relaunch]` | Runs `validate` each time a file in your workspace mods folder is saved. `--relaunch` also restarts the game. |
| `qm pack <mod_dir> [--out <dir>]` | Builds the release `.zip` and prints its checksum entry. |
| `qm schema [--out <dir>]` | Writes `mod.schema.json`, `qm.schema.json`, `faction.schema.json`, `structures.schema.json` and `sounds.schema.json` into `schemas` (or `--out`). |
| `qm sync-workspace [<dir>]` | Imports a workspace folder's mods into the library. |
| `qm import <path> [--unmanaged]` | Imports a mod or a pack of them (folder or zip). `--unmanaged` takes a folder with no mod files. |
| `qm launch [--profile <id>] [--vanilla] [--steam \| --direct]` | Starts the game with a profile (default: active) or without mods; waits until it closes. |
| `qm status` | Game path and version, installed mods, profiles, recent crashes. |

`qm profile ...` and `qm save ...` manage profiles and save slots; `qm verify-library` checks that no installed mod's files changed. `qm --help` lists everything.

### Templates

`qm new <id> "<name>" --template <template>` copies one of the [templates](#starting-from-a-template) (default `first-patch`) into a folder named after the mod, with your id and name in place of the template's, and adds a `README.md` with next steps if it has none. `--author "<name>"` fills in `authors`; `--dir <folder>` makes the mod elsewhere. Every template passes `qm lint` as it is. `qm --help` lists them.

Older names still give the template that took them in: `patch` and `single_anchor_patch` (`first-patch`), `multi_file_engine_hook` and `gameplay_patch` (`module`), `settings`, `gmenu_settings` and `gmenu_config` (`options`), `assets`, `sound_replacer`, `asset_file_injection` and `custom_battle_music` (`replace-sounds`), `sprite_replacer` (`replace-images`), `faction` and `faction_mod` (`faction-minimal`), and every template id from before 2.2.2 that was merged into another.

## Editor schemas

The schemas give completion and error checking as you type:

- `mod.json`: add `"$schema": "<path>/mod.schema.json"`.
- `qm.toml`, `faction.toml`, `structures.toml`, `sounds.toml`: make the first line `#:schema <path>/qm.schema.json` (or `faction.schema.json`, `structures.schema.json`, `sounds.schema.json`). This needs a TOML extension that reads schemas, such as Even Better TOML for VS Code.

`<path>` is your own copy (`qm schema --out <folder>`) or the site, which has the current ones:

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
| `dump_game_files(target, filter)` | Debug mode only. Extracts the game's original files to `target`, relative to the Mods folder (default `qm/game-dump`); `filter` `"lua"` (default) or `"*"` for all. Returns `true, count, path` or `false, message`. Also called `dump_vanilla`. |
| `dump_patched()` | Debug mode only. Writes every game Lua file, patched, to `Mods/qm/dump/`, loaded or not. Returns as above. |
| `get_var(name)`, `set_var(name, value)`, `remove_var(name)` | Read and change the [`[vars]`](#variables-vars) values, as text. `remove_var` returns the removed value. |
| `reload_patches()` | Re-reads every mod's patch files. Game files already loaded stay as patched. Returns `true` or `false, message`. |
| `set_dump_all(on)`, `is_dump_all()` | Whether every loaded file goes to the dump folders, not only patched ones. Off by default, on in debug mode. |

### `QM.Sprites`

`QM.Sprites` sets an image's shown size ([Image resolution and size](#image-resolution-and-size)) and its place in its box ([Lining an image up](#lining-an-image-up)) in every modded game.

```lua
local badge = love.graphics.newImage("example_badge.png")   -- a 400x400 file
QM.Sprites.setScale(badge, 0.25)
print(badge:getWidth())                                      -- 100
```

| Function | Does |
|---|---|
| `setSize(image, w, h)` | Shows the image at an exact size. |
| `setScale(image, k)` | Shows it at `k` times its pixel size. |
| `matchSize(image, other)` | Shows it at `other`'s shown size. |
| `setTransform(image, t)` | Moves, sizes, turns and mirrors the picture in its box. `t` takes any of the `[sprites]` keys: `{ offset = { x, y }, draw_size = { w, h }, rotate = degrees, flip = "x" }` (flip `"x"`, `"y"` or `"xy"`). `nil` removes it. |
| `transformOf(image)` | Its place as `setTransform` takes it, or `nil`. |
| `reset(image)` | Back to its pixel size, with no place. |
| `rawSize(image)` | The file's real width and height. |
| `scaleOf(image)` | Shown size over pixel size, as width and height; `1, 1` at pixel size. |

`love.graphics.draw` draws a sized image at its shown size. To copy its own pixels (onto a Canvas, into an atlas), draw at one over `scaleOf`:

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
| `QM.Log.warn(area, text[, mod_id])`, `QM.Log.error(...)` | Logs `[QM][area] text` and keeps it with its mod: `mod_id`, else the calling mod. A run keeps the first 300 and counts the rest. |
| `QM.Check.ref(kind, name[, mod_id[, where]])` | After `love.load` (at once if called later), checks that `name` exists: `kind` `"image"` for a loaded image, `"global"` for any value. A missing name is a `[QM][Check]` warning with the nearest match and `where`, your label for it. |
| `QM.Check.bad[name]` | `true` for a name found missing. |

QuarterMaster checks item pool entries (`[pools]`, `QM.Pools.edit`) this way and leaves missing ones out, so the game never draws them.

## The launcher

A mod's page:

| Tab | Shows |
|---|---|
| Overview | Description, authors, links, README, and the mod's files with sizes (click one to view it). Also the mod's colour in the patch views. |
| Options | The mod's `config.toml` options, editable outside the game. |
| Patches | Every patch and whether it applied, conflicts with other mods, and their fixes. |
| Load order | Where the mod sits and what it depends on. |
| Security | What the [code scan](#the-security-scan) found, and whether the files still match the installed ones. |

On the Patches tab, long lines scroll sideways (**Wrap** wraps them). **Assets** lists every sound, image and font a mod or faction replaces; **View** shows the game's file beside each mod's. Conflicts with no line (a module replacing a whole game file, two mods setting one `[vars]` name) sit above the files with **View** and **Dismiss**. A dismissed conflict moves under "Dismissed" for that profile and stops counting until **Show again**. Errors can't be dismissed.

**Versions.** With several versions installed, a mod's version in the mod list is a picker; each profile uses the newest until you pick another. Installing a version of a mod already there asks: **Upgrade** replaces the installed one (a version another profile uses stays), **Install alongside** keeps them all. Updates from the Mods screen upgrade. The Overview tab lists and removes versions; a profile on a removed one goes back to the newest.

**Sharing a profile.** In **Manage profiles**:

- **Copy share code** copies a `QM2-` code: mods and versions, load order, mod options. **Import share code** in the profile menu shows each mod as installed, to download or missing, downloads from Browse (checked against the published files), and makes the profile. Mods not in Browse can't travel in a code; the launcher names them when it copies.
- **Export as modpack...** saves a `.qmpack` file. Mods in Browse are listed by release and downloaded on import; other mods' files go inside. **Put every mod's files in the modpack** includes them all, for players offline. Import it with **Import modpack...** in the profile menu or by dropping it on the launcher. A modpack holds at most 512 MB of mods.

A launcher older than the one that made a code or modpack refuses it. A mod version no longer downloadable is replaced by Browse's current one, and the import says so. Mods needing a newer QuarterMaster (`min_qm` or `qm_features`) are named first.

**Starting a profile from a shortcut.** `qm-launcher.exe --launch <profile id>` starts the game with that profile's mods without opening the launcher's window, and stays in the background until the game closes and the game folder is put back. When the launcher is already open, it starts the game instead. `qm status` lists the profiles with their ids.

A share code also works as a link, `qm://import-profile?code=QM2-...`, and Windows opens `.qmpack` files. Both open the import in the launcher; nothing is made until you press **Import**. The installer registers both; with the zip, run `qm register-protocols` once with the `qm.exe` beside the launcher.

A mod's version comes from `mod.json` or its `qm.toml` `[manifest]`. A mod with neither (only `assets/`, or only a `faction.toml`) installs as `0.0.0`, and the launcher says so; any later version counts as newer.

The Diagnostics screen has the crash list ([Crashes](#crashes)), the live log and a health report. **Settings > Launch** has the switches for [debug mode](#debug-mode) and the game's [developer commands](#developer-commands), for every profile.

**Language.** **Settings > Appearance > Language** sets the language of the launcher and the game, for every profile. The installer and the first-start setup ask for it, starting on Windows' language when there is a translation. QuarterMaster downloads a language when you pick it and keeps it up to date; what has no translation shows in English. A language is no mod: without mods, Steam achievements stay on. They are off if debug mode or developer commands are on, or if a file in the game's save folder takes the place of one of the game's; the Diagnostics screen says which and can move such files to a backup. **Add from a file** installs a language pack you have as a zip. Logs, crash reports and the crash screen stay in English. [TRANSLATING.md](https://github.com/Gamiseus/QuarterMaster/blob/main/TRANSLATING.md) explains how to make a translation; [Other languages](#other-languages-languages) how to translate your mod.

### Game window settings

**Settings > Game window** sets Sharp picture, window size, resizable, VSync and monitor, each starting on "Game default". The launcher writes your values into its own mod, **Game window settings** (id `qm_game_window`), on in the active profile. It appends to `conf.lua`, runs the game's `love.conf`, then sets your values, so they win over a mod editing the same lines. Turn it on in other profiles from the mod list; don't use its id for your mod.

As the game loads, it sets its window again: 1280 by 720, not resizable, with VSync, on the first monitor. The mod's code at the top of `main.lua` keeps the VSync and monitor you picked. The window size and resizable count only with [Sharp picture](#sharp-picture) on, since the game alone would draw its 1280 by 720 in the corner of a larger window. Full screen and the window's border are in the game's own options.

#### Sharp picture

The game draws for 1280 by 720, and full screen only enlarges that. With **Sharp picture** on (3.2.0), it is drawn with as many pixels as the window has. Text gains the most. An image gains only where its file is larger than the size it is drawn at, such as a mod's image with a [size of its own](#image-resolution-and-size). Full screen uses the monitor's own mode, and a window of another shape gets black bars. It counts from the next start of the game.

Nothing changes in how a mod draws: the screen stays 1280 by 720, and `love.graphics.getDimensions()`, `love.window.getMode()` and the mouse answer in those units. A few things are good to know when your Lua calls LÖVE itself:

- One unit can be more than one pixel. `love.graphics.getDPIScale()` says how many, `getPixelDimensions()` the size in pixels.
- `love.graphics.newCanvas()` without a size, or with 1280 by 720, gets the window's pixels, so the image data read from it is larger than 1280 by 720. A canvas of any other size, or with a `dpiscale` of its own, is made as you ask.
- In a pixel shader, the screen position and `love_ScreenSize` are in pixels. Divide one by the other rather than by 1280 or 720.
- A font is made for the monitor's resolution at the same size on the screen. A line can come out a pixel or two longer or shorter, so measure it with `getWidth` when it has to fit.
- `love.window.setMode` with a size other than 1280 by 720 turns Sharp picture off until the game closes, for a mod that scales the game itself.

### Old Mods folders and manual installs

A real `Mods` folder in the game folder that the launcher did not make is copied into its `backups` folder before the launcher links its own. **Settings > Copies of old Mods folders** lists and deletes those copies.

A hand install is `winmm.dll` and a `Mods` folder in the game folder. When the launcher finds one, **Import** copies each mod into the library, turns it on in the active profile, moves the folder into `backups`, and deletes the old `winmm.dll` (the launcher adds its own at each launch). A folder that isn't a readable mod is listed with the reason. **Not now** changes nothing; the offer returns next start.

### Where the launcher keeps its data

| How it was installed | Data folder |
|---|---|
| With the installer | `qm-data` in the install folder, by default `C:\Program Files\QuarterMaster\qm-data` |
| The zip, unpacked anywhere | `qm-data` beside `qm-launcher.exe` (the zip's `portable.txt` asks for this) |
| `qm-launcher.exe` alone, with no `portable.txt` beside it | `%APPDATA%\QuarterMaster` |

The data folder holds the library, profiles, save slots, backups and settings; **Settings > Folders** opens it. A launcher keeping its data beside itself offers once to move earlier data from `%APPDATA%\QuarterMaster`. First start also asks for the game, the save folder and a workspace mods folder (only for making mods; `mod-workspace` beside the launcher is suggested).

Uninstalling takes QuarterMaster's files out of the game folder; a checkbox decides whether `qm-data` goes too. A workspace mods folder is never deleted.

### Reporting a problem

**Report a problem** (Diagnostics, and Settings > About) asks the topic, a title and what happened, then opens a QuarterMaster GitHub issue with that text; the launcher sends nothing. **Make a report file to attach** also writes a zip for the issue: the description, mod list and load order, launcher settings, the ends of the launcher and game logs, and recent crash reports, without your Windows user name or Steam id. Ask players reporting a problem with your mod for it.

## The security scan

QuarterMaster lists what each mod's code can do, so players can decide what to trust. It reads `.lua` and `.toml` files, other files a patch names as a `source`, and any mod file its Lua names in quotes (`dofile("extra.dat")`). Images, sounds and fonts are never read as code; a file name built at run time is not seen. Nothing is blocked. A mod with no findings shows "No risky capabilities found."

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

In the order of the wiki's pages. Which game modes each reaches: [Game modes](#what-reaches-which-mode).

| Table | In `qm_features` | Section |
|---|---|---|
| `[strings]` | `strings` | [Text written into the code](#text-written-into-the-code-strings) |
| `[sprites]` | `sprite_sizes`; also `sprite_transforms` for `offset`, `rotate`, `flip`, `draw_size` | [Image resolution and size](#image-resolution-and-size) |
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
| `[[spawn_zones]]` | `spawn_zones` | [Zones and spawns](#spawn-zones-spawn_zones) |
| `[map]` | `placed_objects` | [Objects on the map](#objects-on-the-map-map-and-place) |
| `[sprites.<image>] variants` | `map_variants` | [Variants](#variants-other-looks-for-map-objects) |
| `[[civilians]]` | `civilians` | [Civilians](#civilians-civilians) |

An `icon` from a file also needs `icon_files`. Structures have their own file, `structures.toml` (`structures`): [Structures](#structures-structurestoml).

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
| The game save | `saveMNB3.lua` for the Campaign (an older version's `backUp.lua` is still read, never written), `saveMNB2.lua` for Classic, `saveMazocore.lua` for Mazocore, each with the game's `.pending`, `.bak` and `.bak2` copies; the one in use is loaded into `player` |
| Logs, dumps, crash reports | `Mods/qm/` |

Game files: `main.lua` (`love.load`), `includes/urb_engine.lua` (`menu_classicButton`, `newProfile`).

## Ids to keep unique

Every mod shares these names, so start each with your mod id:

- patch ids (`example_mod:name`)
- keybind ids (`example_mod_ping`)
- `[vars]` names
- button labels, and so their `<label>Button` functions
- global variables and fields you add to `player` or to soldiers
- files you write with `love.filesystem`
