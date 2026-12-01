# QuarterMaster Modding Wiki

Everything a mod author can use in QuarterMaster (QM) for *Mud and Blood* v0.5.3b: swapping art and sound, building a faction, patching game code, adding settings, keybinds and menu pages, working alongside other mods, and publishing.

The parts run from the simplest kind of mod to the hardest, and each builds on the ones before. The examples share one made-up mod, **Example Mod** (`example_mod`).

## Where to start

| You want to... | You need | Read |
|---|---|---|
| Replace sounds, music, sprites or fonts | Files in a folder. No code. | [Part 1](#part-1-what-a-mod-is), [Part 2](#part-2-replacing-art-and-sound-assets) |
| Put a different army on one side | One data file plus art and sound. No code. | [Part 3](#part-3-faction-mods-factiontoml) |
| Change a number or a line in the game | A few lines of TOML. | [Part 4](#part-4-changing-game-code-qmtoml) |
| Add your own Lua code | TOML plus Lua. | [Part 5](#part-5-adding-your-own-lua-files) |
| Give players settings, keybinds or a menu page | A `config.toml`, plus Lua to act on it. | [Part 6](#part-6-settings-keybinds-and-menus-configtoml) |
| Make your mod work with another mod | Anchors and compatibility patches. | [Part 7](#part-7-working-with-other-mods) |
| Look up a game table or function | | [Part 8](#part-8-game-reference) |
| Test, debug, package, publish | | [Part 9](#part-9-tools), [Part 10](#part-10-testing-and-debugging), [Part 11](#part-11-packaging-and-publishing) |
| Make mods inside the launcher, with checks as you type | A workspace folder. | [Part 12](#part-12-the-mod-engine) |

This wiki describes the newest version of QuarterMaster, the one at the top of the [changelog](../Quartermaster/CHANGELOG.md).

---

# Part 1: What a mod is

## How QuarterMaster loads mods

QuarterMaster never changes the game's files on disk. A small library (`winmm.dll`) sits next to `mnb.exe` and loads with the game. Each time the game loads one of its own Lua files, QuarterMaster edits the text in memory first, using the patches from every enabled mod. Remove the mods and the game is vanilla again.

The launcher keeps your mods in a library and builds a `Mods` folder for the active profile, which the game reads. While you develop, the launcher can run the mods of a workspace folder as they are instead (see [Part 10](#part-10-testing-and-debugging)).

## The files in a mod

A mod is a folder (or a `.zip` of one). Every file is optional, but the mod must contain something QuarterMaster can load.

```
ExampleMod/
  mod.json          who the mod is: id, name, version, what it needs
  qm.toml           changes to game code (patches)
  config.toml       settings, keybinds and menu entries
  faction.toml      a faction that replaces the Allies or the Germans
  assets/           sounds, music, sprites and fonts that replace the game's
  example.lua       your own Lua files, loaded through qm.toml
  README.md         shown on the mod's page when published
```

| File | Read by | Needed when |
|---|---|---|
| `mod.json` | Launcher and game | Always recommended. Without it the mod is named after its folder. |
| `qm.toml` | Game | You change or add game code. |
| `config.toml` | Game and launcher | You offer settings, keybinds or menu entries. |
| `faction.toml` | Game | You make a faction. |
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
| `id` | The mod's permanent identifier: lowercase letters, digits, `_` and `-`. Other mods, saves and settings refer to it, so don't change it after release. |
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

**Values.** A value your code sets as `player.<name> = ...`, which the game's own code never sets, is recorded as your mod's (`player._qm_meta` lists the profile, the enabled mods and the values each writes). When no profile on that save slot loads your mod any more, the launcher's Saves screen says the save holds values from it and offers **Clean up**. Clean up runs only when the player asks, makes a backup first, and removes only values that one mod alone wrote. Use a name of your own (`player.example_mod_points`, not `player.points`) so the value is yours alone.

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

`min_qm` is a version (`"1.8.0"` means that version or newer) or a range (`">=1.8 <2"`); a value that is not a version also skips the mod. `qm_features` lists features by name. List the ones the mod uses, and only those: `qm lint` warns when a file uses a feature its `mod.json` doesn't list. The gates cover a whole mod; a single patch or entry can't be gated.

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
| `ordnance_replaces` | `replaces` or `sides` on an `[[ordnance]]` entry in `faction.toml`, or in `QM.Ordnance.register` | 2.2.2 |
| `ordnance_effects` | An `[[ordnance]]` `explosion` in `faction.toml` that is one of the game's grenade effects (`smoke`, `molotov`, ...) | 2.2.2 |
| `ordnance_speed` | `speed` on an `[[ordnance]]` entry in `faction.toml` | 2.2.2 |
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

For `faction.toml` this matters most: an older QuarterMaster can't read a table it doesn't know and leaves the whole faction out. `ordnance`, `skills` and `weapon_kinds` also tell QuarterMaster to add the hooks in the game's code that those features work through; a faction gets them from the keys it sets. Patch-level `requires` has no feature name; if your mod depends on it being checked, set `min_qm`.

---

# Part 2: Replacing art and sound (`assets/`)

The simplest kind of mod has no code and no patch file: files in an `assets/` folder, which QuarterMaster loads over the game's own. A mod can be nothing but an `assets/` folder.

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

## Folders

| Put the file in | It is loaded as | File types |
|---|---|---|
| `assets/sounds/` | A sound effect | `.wav`, `.ogg`, `.mp3` |
| `assets/sounds/vo/` or `assets/vo/` | A voice line (streamed) | `.wav`, `.ogg`, `.mp3` |
| `assets/music/` | Music (streamed, so long files are fine) | `.wav`, `.ogg`, `.mp3` |
| `assets/sprites/` | An image | `.png`, `.jpg`, `.jpeg`, `.bmp` |
| `assets/ui/`, `assets/cheevos/`, `assets/splash/` | An image from that game folder | same |
| `assets/fonts/` | A font: the game's are `impact.ttf` (most of its text) and `korean.ttf` | `.ttf`, `.otf` |
| `assets/text/` | A game text string | `.txt` |

Folder names are forgiving: `sfx` and `audio` work like `sounds`, `voice` and `voices` like `vo`, `bgm` like `music`, `gfx` and `images` like `sprites`, and `descriptions` like `text`. A file placed directly in `assets/` is sorted by its type. Subfolders are only for your own tidiness, except `ui`, `cheevos` and `splash`, which exist because the game has files of the same name in different folders.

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

Many sounds come in numbered sets (`garand1.wav` to `garand4.wav`), and the game picks one at random.

- Replace any of them by number.
- Add more than the game has (`garand5.wav`, `garand6.wav`): the game picks from the larger set. No code needed.
- Where the game has a single sound, add numbered versions of it (`mg42Sound1.wav`, `mg42Sound2.wav`) and each play picks one.

Template: [`replace-sounds`](#starting-from-a-template).

## Text files

A `.txt` file in `assets/text/` sets the game text variable named after the file: `assets/text/weaponText_m1.txt` replaces the M1's description on the squad screen. The names are the variables in the game's `includes/localisation.lua`.

Template: [`replace-text`](#starting-from-a-template).

## Text written into the code: `[strings]`

Much of what the game shows is not a text variable but text written into its code: the campaign's sector names ("OMAHA BEACH", "ST-LO"), the "DDAY +" day count, announcements, floating texts over soldiers. `[strings]` in `qm.toml` replaces it where it is drawn:

```toml
[strings]
"OMAHA BEACH" = "DNIEPER CROSSING"      # wherever it appears in a text
"DDAY + " = "DAY "
"Berlin" = { to = "Moscow", whole = true }   # only a text that is exactly "Berlin"
```

QuarterMaster makes the replacements as the game draws text (`love.graphics.print` and `printf`, and a font's width and wrap, so centred and wrapped text still fits), so they reach every text on screen and never change what the code does: a name the game compares stays as it is in the code. A key is plain text, matched with its letter case; longer keys are replaced first. A short key replaced inside every text gets a warning from `qm lint`: use `whole` for it.

A faction has the same `[strings]` table, applied while it is active. From Lua: `QM.Strings.set(from, to, { whole = true })`, `QM.Strings.remove(from)` and `QM.Strings.apply(text)`, which gives a text with the replacements made. Needs `strings` in `qm_features`.

Template: [`replace-text`](#starting-from-a-template).

## Image resolution and size

The game draws an image at its pixel size: a 100x40 sprite covers 100x40 pixels of the game's 1280x720 screen. QuarterMaster separates the two, so your file can have any resolution.

**A replacement needs nothing.** It is shown at the size of the image it replaces: a 400x160 `top_m1.png` in place of the game's 100x40 one looks sharper and takes up the same space. The same holds for images a faction replaces. A file of another shape (another ratio of width to height) is stretched to the original's box, and the log says so; give it a size rule, or [line it up](#lining-an-image-up) with a `draw_size`. Within a pixel of the original's shape at its size, as when a scaled copy rounds each side, counts as the same shape.

**A new image is shown at its pixel size**, since there is no original to copy. To show it at another size, or to overrule the size of a replacement, add a `[sprites]` table to `qm.toml`. Each entry is named after the image's global name in the game, which for a file in `assets/` is its file name without the extension:

```toml
[sprites.example_badge]
scale = 0.25               # a quarter of its own pixels: a 400x400 file shows at 100x100

[sprites.top_example_smg]
like = "top_m3"            # the size another image is shown at

[sprites.side_example_smg]
size = [150, 100]          # an exact size, in the game's pixels
```

| Key | Meaning |
|---|---|
| `scale` | A fraction of the file's own pixel size: `0.5` for a file drawn at twice the game's resolution. |
| `like` | Another image's global name: shown at the size that one is shown at. |
| `size` | `[width, height]` in the game's pixels. |

Use one of these per entry, with any of the keys that [line an image up](#lining-an-image-up). The rules apply once the game has loaded, so they see every mod's images; a later mod's rule for the same image wins, and a rule for a name with no image is reported in the log. A faction sizes its images in its own [`[sprites]`](#other-images-and-sounds-sprites-sounds) table.

In code, `image:getWidth()`, `getHeight()` and `getDimensions()` return the shown size, and `love.graphics.draw(image, x, y, r, sx, sy, ox, oy)` scales the image to it (the origin `ox, oy` in shown pixels), so code written for the original size keeps working. A draw with a Quad is left as it is, since a Quad addresses the file's real pixels. From Lua the same controls are on [`QM.Sprites`](#qmsprites).

Needs `sprite_sizes` in `qm_features` ([Feature gates](#feature-gates-min_qm-and-qm_features)).

Template: [`replace-images`](#starting-from-a-template).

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

The box itself stays the same: `getWidth()` and `getHeight()` still give the original's size (or the one `size`, `scale` or `like` sets), so the game places, centres and turns the image as before and your picture follows. When the game turns a soldier or mirrors him to face left, your fix turns and mirrors with him. A later mod's rule for the same image wins as a whole.

The Mod Engine's [Sprites](#sprites-lining-up-images) view shows your image over the game's, lets you drag it into place, and writes these lines for you. A faction lines up its images in its own `[sprites]` table, and Lua with `QM.Sprites.setTransform`. Needs `sprite_transforms` in `qm_features`.

Template: [`replace-images`](#starting-from-a-template).

## When two mods replace the same file

The mod that loads later wins, so players see the one with the higher `load_priority` number. The launcher's mod page lists which files an asset mod replaces and which are new.

Players can overrule that in the **Assets** view of the launcher's Patches tab. It lists every sound, image and font that two sources replace (two mods, or a mod and a faction), grouped by folder or by numbered set, and for a group or one file the player picks the winner: a mod, the faction, or the game's own file. The others' files are then not loaded; where the picked mod has no file, it stays with whoever had it. The choice is stored in the profile as a fix and can be undone.

The view marks a mod that replaces only part of a numbered set (29 of the game's 30 lines), and an image whose size differs from the game's, since the game draws most images at fixed places. A font file changes every size of that font, because the game makes all sizes from one file. Numbers above the game's count are additions; nothing is renumbered.

## Other ways to replace assets

| Way | Use it when |
|---|---|
| `assets/` folder | The swap should apply whenever the mod is on. The usual choice. |
| `[sprites]`, `[sounds]`, `[voices]` in `faction.toml` | The swap belongs to a faction and should apply only while it is active. See [Part 3](#part-3-faction-mods-factiontoml). |
| A patch that sets the game variable | You need logic: a random pick, a setting that turns it on, a seasonal swap. See [Part 4](#part-4-changing-game-code-qmtoml). |

---

# Part 3: Faction mods (`faction.toml`)

A faction mod puts a different army on one side of the game: one data file, `faction.toml`, plus art and sound, and no code. Faction support is built into QuarterMaster, so players need nothing else installed.

## The idea

The game marks every unit `allied` or `axis` and checks that in hundreds of places, so a faction **takes over** a side instead of adding a third one. Your soldiers are still "allied" to the game; what changes is what is attached to them: frames, weapons, classes, names, voices, text and vehicle skins. So every rule in the game keeps working for your army, anything you leave out stays vanilla (you can build a faction a piece at a time), and turning the mod off gives the vanilla game back, saves included.

## Starting one

```bash
qm new example_army "Example Army" --template faction
```

This makes the smallest faction: a `faction.toml` that takes over the Allied side with a new name. Each other part of a faction has a template of its own, and the Mod Engine's **Add example** adds one to your faction (see [Starting from a template](#starting-from-a-template)). Check your work at any time:

```bash
qm faction check ExampleArmy
```

It reports errors (the faction won't load until they are fixed), warnings, and which frames still show vanilla art; `qm lint ExampleArmy` runs the same checks with the rest. In the game, the log has a line like `[QM][Faction] Example Army replaces the Allies: 64 frames, 3 weapons, 2 classes`.

## The smallest faction

```toml
schema = 1
id = "example_army"          # lowercase letters, digits, underscores; stored in saves
name = "Example Army"
replaces = "allied"          # or "axis"
side_name = "Example"        # optional: the word the game uses for the side
```

That is a complete, valid faction that changes nothing. Each section you add changes one thing. All paths are relative to the mod folder.

Template: [`faction-minimal`](#starting-from-a-template).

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
```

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

The words of the game's opening: the date and unit over the landing, and lines of your own on the first screen.

```toml
[intro]
date = "March 3, 1945"                    # over the landing
unit = "1st Platoon, Example Army"        # under the date
lines = ["Example Army loaded!"]          # on the first screen
```

| Key | Meaning |
|---|---|
| `date` | The date over the landing; the game's is "June 6, 1944". The Allies' only. |
| `unit` | The line under the date; the game's is "Company C, 116th Regiment, 29th div". The Allies' only. |
| `lines` | Lines on the first screen, under "URB and the MNB community presents", fading in with it. About four fit. Either side; with two factions, the Allied faction's lines come first. |

Needs `faction_intro` in `qm_features`.

## Ranks: `[ranks]`

The rank names the game writes before a soldier's name, on the memorial and among the best soldiers of a battle, and what a promotion gives:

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

A shorter list changes the first ranks or promotions and leaves the rest as the game's. The promote buttons are game text (`rankText_1` to `rankText_3` in `[text]`), and the rank badges images (`rank_0` to `rank_3` for soldiers, `rank_4` to `rank_7` for officers, in `[sprites]`).

Needs `ranks` in `qm_features`, and `promotion_skill` for that key.

Template: [`faction-names-text`](#starting-from-a-template).

## Unit art: `[units.<unit>]`

Each unit is a folder with one image per animation frame, named after the frame (`idle.png`, `aim.png`, `reload1.png` ...).

| Side | Units |
|---|---|
| Allied | `base` (rifleman), `sarge`, `para`, `french` |
| Axis | `base` (soldier), `officer`, `volks` |

```toml
[units.base]
folder = "units/base"

[units.sarge]
folder = "units/sarge"
copy_from = "base"                                # frames the sergeant lacks use your base frames
frames = { idle = "units/shared/idle_cap.png" }   # point single frames anywhere
```

Files that match no frame name are reported and skipped. A frame can have any resolution: it is shown at the size of the vanilla frame it replaces ([Part 2](#image-resolution-and-size)), so keep the vanilla frame's proportions or it is stretched.

Template: [`faction-art`](#starting-from-a-template).

### Frame names

All units have: `idle`, `aim`, `fire`, `parry`, `pinned`, `pinCover`, `call`, `observe`, `dead`, `proneAim`, `proneFire`, `unjam1`-`unjam2`, `attack1`-`attack4`, `fragThrow1`-`fragThrow3`, `faustToss`, `reload1`-`reload10`, `buringMan1`-`buringMan4` (the game's own spelling).

| Unit | Also has |
|---|---|
| Allied `base`, `para`, `french` | `deadBBQ`, `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Allied `sarge` | `analyze`, `brief`, `bazooka`, `bazooka1`-`bazooka3`, `bazookaFired`, `faustFired`, `smoking1`-`smoking2` |
| Axis `base` | `deadBBQ`, `bazooka1`-`bazooka3`, `flare1`-`flare7`, `mortar1`-`mortar4` |
| Axis `officer`, `volks` | The same as Axis `base`, plus `jagerMove` |

## Voices: `[voices]`

Name your files like the game's voice lines (`contact1.wav`, `pinned3.wav`, `alliedHurt1.wav`); the originals are in the game's `sounds/vo/allied/` and `sounds/vo/axis/`.

```toml
[voices]
folder = "voices"                   # replaces lines in sounds/vo/allied (or vo/axis)
map = { hurt = "alliedHurt" }       # lets you ship hurt1.wav instead of alliedHurt1.wav
dirs = { frenchies = "voices_fr" }  # the french unit's own folder
fill_missing = true                 # the default
```

You need fewer recordings than the game has. With `fill_missing`, 5 `contact` lines for the game's 35 are reused across all 35, so no original line slips through.

Template: [`faction-art`](#starting-from-a-template).

## Other images and sounds: `[sprites]`, `[sounds]`

Any other image or sound, by its global name:

```toml
[sprites]
parachuteAllied = "misc/parachute.png"
rank_1 = { file = "misc/rank_1.png", size = [18, 22] }   # the game's is 32 by 20
allied_fire = { offset = [2, -1] }                       # the soldier firing, 2 pixels right and 1 up

[sounds]
airStrike1 = "misc/plane.wav"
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

At most one of `size`, `scale` and `like`, with any of the others. An entry with only `offset`, `draw_size`, `rotate` or `flip` places the image whatever sets it: the game, or the faction's own frames, weapons and vehicles (`allied_fire` above is the frame `fire` of the base unit). The table form needs `faction_sprite_sizes` in `qm_features`.

Template: [`faction-art`](#starting-from-a-template).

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

`driver`, `gunner` and `icon` take images as well. The game has 13 debris pieces; fewer images are spread over them. The Mod Engine's [Make debris](#making-debris) cuts a first set out of your body or wreck image. `parts` sets any other sprite of the vehicle, named after the game's `<tag><part>` sprite: `parts = { SecondTurret = "vehicles/halftrack/second.png" }` on the `halfTrack` replaces `halfTrackSecondTurret`. Keep each image in the proportions of the game's (twice the size is fine), or it is stretched and the log says so.

| Side | Vehicles and guns |
|---|---|
| Allied | `sherman`, `stuart`, `churchill`, `m10`, `m20`, `m5`, `greyHound`, `jeep`, `deuce`, `weasel`, `weaselBoxed`, `halfTrack`, `ambulance`, `howitzer`, `landMattress`, `bofor`, `m2hb`, `clownCar` |
| Axis | `panzer4`, `panther`, `tiger`, `stug`, `flakPanzer`, `wespe`, `puma`, `sdkfz`, `sdkfz2`, `sdkfz2Boxed`, `sdkfz222`, `opel`, `kubel`, `benz`, `bike`, `horseCart`, `goliath`, `r35`, `nebel`, `flak30`, `flak38`, `germHowitzer`, `pak36`, `pak38`, `pak88`, `zb60`, `armoredCannon`, `brestCannon` |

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
```

| Key | Meaning |
|---|---|
| `stats` | The vehicle's numbers as it spawns, from the table below: a number, or `[min, max]` rolled each time (a whole number between whole numbers). `health` sets `max_health` too, unless that is set. |
| `scale` | Multipliers on the game's numbers (or on `stats`): `{ health = 1.5 }` is half as tough again. A whole number stays whole. |
| `deflect` | Percent of direct anti-tank hits from the front and sides that glance off ("glancing blow"). The game gives the Tiger and Churchill 50, every other vehicle 0. Artillery, AT mines and precision strikes always go in. |
| `deflect_behind` | The same for hits from behind: the soldier who fired faces the way the vehicle does, as the game decides it. A hit with no one who fired, such as a barrage's, counts as from the front. 0 unless set. |
| `swap` | What the game sends in place of this vehicle, wherever it sends one (reinforcements, battle conditions, the Feldgendarmerie): another vehicle's tag, `"none"`, or weights, `{ kubel = 2, none = 1 }`. A vehicle of the other side fights for its own side. `bofor`, `m2hb`, `r35`, `armoredCannon` and `brestCannon` are placed at a spot when they spawn, so they only swap among themselves. |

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
| `reload_time` | Seconds between main gun shots. |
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
| `no_fire_timer` | Seconds after it arrives before it may fire. |
| `max_passengers` | Soldiers it carries. |
| `smoke` | Smoke grenades it can pop. |
| `extinguisher` | Fire extinguishers. |

A Lua function in [`[hooks]`](#code-hooks), `on_vehicle_created`, gets every vehicle of your side once these are set, for anything else. Needs `vehicles` in `qm_features`.

### Every vehicle, from any mod

A mod's `qm.toml` takes the same keys in `[vehicles.<tag>]`, for any vehicle of either side, and `[vehicles.all]`, `[vehicles.allied]` and `[vehicles.axis]` for every vehicle or a side's. A vehicle's own entry wins over its side's, and its side's over `all`; scales multiply together. `call_signs` gives any vehicle names to spawn with.

```toml
[vehicles.all]
scale = { health = 1.1 }                # every vehicle 10% tougher

[vehicles.axis]
deflect = 10

[vehicles.horseCart]
swap = "opel"                           # every horse cart becomes an Opel truck
```

Lua: [`QM.Vehicles`](#vehicles-qmvehicles). Template: [`events`](#starting-from-a-template).

### Variants: `[[vehicle_variants]]`

A variant is another look and set of numbers for one of your side's vehicles. Each time the game sends that vehicle, it comes as one of its variants, by weight:

```toml
[[vehicles]]
reskin = "sherman"
weight = 1                              # the vehicle as itself, among its variants

[[vehicle_variants]]
of = "sherman"                          # behaves as a Sherman
id = "late_tank"
weight = 2                              # twice as often as the plain one (weight 1 below)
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
| `body`, `turret`, `driver`, `gunner`, `icon`, `husk`, `debris`, `parts` | Its images, as a [reskin's](#vehicles-vehicles). Each one left out is the vehicle's own (or its reskin's). |
| `call_signs`, `stats`, `scale`, `deflect`, `deflect_behind` | As the vehicle's, on top of them. |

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

### Random pools: `[pools.<pool>]`

Loot and reinforcement weapons are drawn from these pools: `allied`, `allied_sniper`, `grunt`, `para`, `resistance`, `smg`, `axis`, `axis_crew`. Add and remove weapons by tag:

```toml
[pools.grunt]
add = ["stenMKVI"]
remove = ["springfield"]
```

An added weapon comes up as often as any other in the pool. Weapons another mod added to the same pool stay in it: the faction asks that mod's function for the rest of the draw and only redraws a weapon it removed.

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

A faction's pools apply while it is active. Any mod can edit the same pools in its `qm.toml`, with the same `[pools.<pool>]` tables, or from Lua with [`QM.Pools`](#pools-qmpools). An item pool, or `weights` or `only` on any pool, needs `item_pools` in `qm_features`, and so does `[pools]` in `qm.toml`.

### Swapping a weapon everywhere: `[spawn_swap]`

The game hands out weapons by name in about 300 places. `spawn_swap` replaces one with another wherever your side receives it:

```toml
[spawn_swap]
tommy = "example_smg"
```

Unlike a reskin, the weapon's tag really changes, so the game's own checks for the old tag stop matching for those soldiers. `qm faction check` says how many such checks each swap affects (`k98` has 14, `shotgun` 9, `m1` 3; most have none). Prefer a reskin when it does the job.

## Weapon behaviour: `[weapon_kinds]`

The game decides some of a weapon's behaviour by its class or tag: an AT rifle fires a set number of shots and is dropped when they run out, only the Boys rifle smashes cover, only the Sten Mk VI fires quietly. A copy made with `based_on` gets a new tag and so loses that behaviour. Behaviour keys set it on any weapon, reskin or new, and a **kind** is a named set of them that weapons share:

```toml
[weapon_kinds.at_rifle]
like = "boysRifle"                 # start from the Boys rifle: charges, heavy hits
ammo = "magazine"                  # but fire from its own magazine, and reload
prone = true                       # lie down to fire it
vehicle_damage = { armor_1 = [20, 50], armor_2 = [1, 10], puma = [8, 18] }

[[weapons]]
tag = "example_at_rifle"
based_on = "boysRifle"
name = "Example AT Rifle"
stats = { ammo = 5, maxAmmo = 5 }
kind = "at_rifle"

[[weapons]]
tag = "example_quiet_smg"
based_on = "stenMKVI"
name = "Example Quiet SMG"
suppressed = true                  # firing does not always break stealth or camo
reveal_chance = 3                  # percent per enemy who sees the shooter
```

A kind is `[weapon_kinds.<name>]` (letters, digits and underscores), and a weapon takes it with `kind = "<name>"`. Kinds are the mod's own: the game has none, so `at_rifle` above is only the example's name, and the game's AT rifles keep their own behaviour. The keys go on a kind, on a weapon, or both; a weapon's own keys win over its kind's, and a key nobody sets keeps the game's behaviour. `like` (kinds only) names a game weapon to start from, with every key as that weapon has it: `"boysRifle"` brings everything the Boys rifle does, `"stenMKVI"` the quiet shots, `"shotgun"` the spread and close range. An AT rifle is a weapon based on `boysRifle` or `pz39`, or with `class = "atRifle"`; the game's are loot with a set number of shots, and the example above reloads and stays in the soldier's hands when empty instead.

The last column is what the game does when the key is left unset; no game weapon sets these keys.

| Key | Values | Meaning | Unset (the game's behaviour) |
|---|---|---|---|
| `ammo` | `"magazine"`, `"charges"` | Where shots come from: the weapon's own `ammo` and `maxAmmo`, refilled by reloading, or the set shots of an AT rifle picked up as loot ("N shots left" over the soldier, no reloading; AT rifles only). | charges for AT rifles |
| `when_empty` | `"reload"`, `"switch_back"` | Reload, or go back to the gun the soldier had before he picked up an AT rifle (with none, he reloads). With only `ammo` set it follows: a magazine reloads, charges switch back. | switch back for AT rifles |
| `casing` | `"shell"`, `"small_shell"`, `"big_shell"`, `"shotgun_shell"`, `"none"` | The casing each shot drops. | small for SMGs, big for AT rifles, the shotgun's own |
| `pellets` | `true`, `false` | A shotgun's spread: a miss leaves four tracers and no dirt splash. | on for the shotgun |
| `close_range` | `true`, `false` | A shotgun's range: much more accurate and twice the damage up close, weaker far off. | on for the shotgun |
| `tracer` | `"normal"`, `"red"`, `"armor_piercing"`, `"incendiary"`, `"heavy"` | The tracer a miss leaves. A soldier's special rounds keep their own. | heavy for AT rifles |
| `miss_morale` | `true`, `false` | A miss shakes the target's morale. | on for AT rifles |
| `breaks_trees` | `true`, `false` | A miss that hits a tree breaks it. | on for AT rifles |
| `heavy_hits` | `true`, `false` | A shot that strikes light cover smashes it, and a hit on a vehicle bursts (`flakExplosion` unless `vehicle_burst` says otherwise). | on for the Boys rifle |
| `vehicle_burst` | an explosion, or `"none"` | The explosion a hit on a vehicle sets off: one of the game's (as in [`[[explosions]]`](#ordnance-ordnance-and-explosions), or a game name such as `flakExplosion` or `pzExplosion`), or one of your `[[explosions]]`. | `flakExplosion` for the Boys rifle, `pzExplosion` for the PzB 39 |
| `gibs` | `true`, `false` | A kill can blow the target apart. | on for AT rifles |
| `armor_hit` | `true`, `false` | A hit on armour plays the AT rifle's hit sound and sparks. | on for AT rifles |
| `suppressed` | `true`, `false` | Firing does not always break the stealth or camo buff: each shot rolls to give the shooter away. | on for the Sten Mk VI |
| `reveal_chance` | 0 to 100 | With `suppressed`: the chance in percent, per enemy who can see the shooter, that a shot gives him away. | 5 |
| `counts_as` | `"smg"`, `"lmg"`, `"rifle"` | The role the game's SMG and LMG checks see: an SMG's accuracy up close, an LMG's drop at long range, the gunner's assistant, the AI's squad role. | the weapon's class |
| `night_sight` | `true`, `false` | The IR StG 44's sight: sees through smoke, spots as well at night, finds hidden enemies and vehicles, and spots ambushes while standing still. | on for the IR StG 44 |
| `fires` | an `[[ordnance]]` id | Each shot leaves as that ordnance, towards the target and spread by the shooter's skill. A thrown ordnance is lobbed (`impact = true` makes it go off where it lands, like a rocket); a rifle one (`kind = "rifle"`) flies flat. | bullets |
| `fires_chance` | 0 to 100 | With `fires`: the share of shots, in percent, that leave as the ordnance; the rest are bullets. | every shot |
| `fires_ammo` | 1 or more | With `fires`: the ordnance's own rounds, apart from the magazine, full again each battle. A shot as the ordnance uses one and shows the rounds left; with none left the weapon fires bullets. | the magazine is the ordnance |
| `prone` | `true`, `false` | The soldier lies down to fire it, as with a bipod set up. `false` keeps an AT rifle picked up as loot standing. | on for a picked-up AT rifle |
| `vehicle_damage` | `{ armor_1 = [20, 50], puma = [8, 18] }` | What a hit does to a vehicle, by armour level (`armor_0`, `armor_1`, `armor_2`) and by vehicle tag; a tag wins over its armour level. An AT rifle (`armor_hit`) rolls it in place of the game's; any other weapon with it damages vehicles too (a heavy machine gun, an autocannon), with the metal chunks of an AT rifle's hit. A shot that leaves as ordnance (`fires`) hurts a vehicle by its explosion instead. | AT rifles: 1 to 50 against armour 1, else 1 to 10; other weapons none |
| `melee_damage` | a number, or `[min, max]` | Added to the soldier's hand-to-hand damage roll: a bayonet, a knife, a shovel. A number below 0 is a penalty. | 0 |
| `melee_skill` | a number | Added to his hand-to-hand attack roll, which is out of 100 (the commando's is +10). | 0 |
| `melee_defense` | a number | Added to his roll to fend off a hand-to-hand attack: a shield, a long weapon. | 0 |
| `buff` | a buff's name, or a table | A [buff](#buffs-buffs) he holds while the weapon is in his hands: cover penetration, accuracy, slower movement for a heavy gun. | none |

Where a table takes `[min, max]`, each roll is a whole number between the two; a single number is always that number. The keys work on both sides. They need `weapon_kinds` in `qm_features`, except `heavy_hits`, `suppressed` and `reveal_chance` (`weapon_traits`), `prone` (`weapon_prone`), the three melee keys (`weapon_melee`) and `vehicle_damage` (`vehicle_damage`); `fires` also needs `ordnance`, for the `[[ordnance]]` it fires. A mod's Lua sets the same keys with [`QM.Weapons`](#weapon-behaviour-qmweapons).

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

`replaces_pickup` is `"boysRifle"` or `"pz39"`. A soldier of the faction's side who picks up that AT rifle gets this weapon instead, with the loot's shots. The loot itself, the rifle on his back and its text stay the game's; change them in `[sprites]` and `[text]` (`loot_boysRifle`, `pack_boysRifle`, `lootText_boysRifle`). A weapon based on an AT rifle needs a kind `like` it to keep its behaviour, since its new tag drops the tag's.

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

The melee keys change hand to hand, which the game rolls in two steps: the attacker's skill roll to land a blow (out of 100), then his damage roll, against the defender's skill roll to fend it off.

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

## Classes: `[classes.<slot>]` (Allied side)

The game has 12 class slots: `rifle`, `light`, `gunner`, `medic`, `comms`, `officer`, `engy`, `scout`, `sniper`, `commando`, `sapper`, `intel`. You can rename and rebalance them, but not add new ones.

```toml
[classes.rifle]
name = "Rifleman"
description = "Medium to long range with the M1."
start_weapon = "m1"                        # given on promotion to this class
unlocks = ["m1", "m3", "bar"]              # weapon upgrade tiers 1 to 3
bonus = { speed = 0, skill = 5 }           # replaces the vanilla bonus for this class
icon = "icons/rifle.png"                   # class badge
```

- `unlocks` and `start_weapon` take any weapon tag, the faction's own new weapons too.
- `bonus` keys: `speed`, `skill`, `max_health` (also heals by the same amount) and `hth_damage` are added to the soldier; `detect_range` and `mine_detect_range` are multiplied.
- `skills = ["Smoke, ...", "Frag, ...", "Charge, ..."]` renames the class's three skills (name, then text). To change what they do, their icons and levels, or how many there are, use [`[[skills]]`](#skills-skills).
- With only a `name`, the vanilla description is kept, and the other way round.
- `buff` gives every soldier of the class a [buff](#buffs-buffs) he holds.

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

A faction changes its classes' skills as [Class skills](#class-skills-qmskills) does from Lua: a game skill changed, given another class's skill or the faction's ordnance, given another skill level, removed, or new ones added.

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
| `icon` | An image file, 46 by 46 as the game's. A new skill without one shows the game's blank skill button. |
| `backdrop` | `true`: the icon is drawn on the game's blank skill button, fitted inside its circle, as the game's skill icons look. Leave it out for an icon with its own button drawn in. |
| `sprite_icon` | `true`, with `ordnance`: its sprite on the game's blank skill button is the icon (on a game slot, which otherwise keeps its own). |
| `cooldown` | Seconds before it can be used again (the game's own unless set). |
| `unlock` | The skill level it comes with: its slot, or 3 for a new skill, unless set. Past 3, promotions offer more skill levels. |
| `buff`, `buff_radius`, `buff_targets` | What the skill does: gives a [buff](#buffs-buffs) to the soldier, or with `buff_radius` to every soldier within that distance (`buff_targets`: `"allies"`, `"enemies"` or `"all"`). |

One entry per class and slot, and none on a slot the faction's ordnance takes. Class skills are the player's, so on the Axis side they are never used. Needs `skills` in `qm_features`, and `skill_backdrops` for `backdrop` and `sprite_icon` (here and on an `[[ordnance]]` entry's `skill`).

Template: [`faction-classes`](#starting-from-a-template).

## Buffs: `[buffs]`

The game keeps a soldier's combat modifiers on buffs: the charge skill's pin resistance, the AP rounds' penetration, the overwatch's detection. Each buff runs for a time and the game adds up the numbers of every buff a soldier has, every second. `[buffs]` names buffs of your own, which weapons, kinds, skills and classes give:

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
| `penetration` | Percent of a target's cover his shots ignore. |
| `soft_skin_bonus` | Adds a tenth of itself to the 25% chance that a hit on a soft-skinned vehicle hits its crew. |
| `burst_bonus` | Percent more rounds in an automatic weapon's burst. |
| `detect_bonus` | Percent more detection range. |
| `damage_bonus` | Percent more damage his shots do. |
| `skill_bonus` | Percent more chance to hit. |
| `reaction_bonus` | Percent quicker reactions. |
| `bulk_bonus` | Percent less time handling his weapon (aiming, readying it). |
| `move_bonus` | Percent faster movement. |
| `heal_bonus` | Percent faster healing he gives. |
| `extinguish_bonus` | Percent faster at putting out fire on himself. |
| `incineration` | Above 0: incendiary rounds. |
| `stealth` | 100: unseen, as with the stealth and camo buffs. |
| `hawk_eye`, `head_shot`, `flamer`, `observing` | 1: the sniper's hawk eye or head shots, the flamethrower's mode, the observer's observing. |

Where buffs come from:

- **A weapon or kind**, `buff`: held while the weapon is in his hands, gone when he changes guns (`buff = { penetration = 35 }` makes a mod's AT rifle ignore 35% of its target's cover). A behaviour key, so `QM.Weapons` sets it too.
- **A class**, `buff` in `[classes.<slot>]`: held by every soldier of the class.
- **A skill**, `buff` on a `[[skills]]` entry: what the skill does, given when it is clicked. With `buff_radius`, every soldier within that distance gets it, the soldier too; `buff_targets` picks whose: `"allies"` (the default), `"enemies"` (a debuff: give them a buff with numbers below 0) or `"all"`.

A buff can be named as one of this faction's `[buffs]`, one of the game's (`"charge"`), one a mod's Lua defines, or written in place as a table. A faction's buffs are named `<faction id>:<name>` in Lua. Any mod can define buffs in its `qm.toml` with the same `[buffs]` table, named `<mod id>:<name>` and by their plain name. Needs `buffs` in `qm_features`.

Lua: [`QM.Buffs`](#buffs-qmbuffs).

Template: [`faction-classes`](#starting-from-a-template).

## Perks: `[perks]`

A promoted soldier draws his next perk at random from the game's 21. `[perks]` adds perks to that draw, and changes or takes out the game's, by their names:

```toml
[perks.party_member]
name = "Party Member"
text = "Holds the line under fire."
icon = "icons/party.png"                # 46 by 46, as the game's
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
| `name`, `text` | Shown on the perk's icon as "name: text". Required for a new perk; on a game perk, either one keeps the other. |
| `icon` | Its icon, an image file (the game's are 46 by 46). A new perk without one shows a blank icon. |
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

A new perk is the faction's (`<faction id>:<key>` in Lua) and keeps its number in saves. With the mod gone, the soldiers who had it lose it, and draw again if it was their next. Perks are the Allied soldiers': an Axis faction's are never used. Any mod's `qm.toml` takes the same `[perks]`, with `icon` as an image's name in the game (an image in `assets/sprites/`), and new perks named `<mod id>:<key>`. Needs `perks` in `qm_features`.

Lua: [`QM.Perks`](#perks-qmperks). Template: [`faction-classes`](#starting-from-a-template).

## Commander abilities: `[abilities]`

After a battle the player picks one of three ability cards, each with a rarity from bronze (1) to 5, from the game's 34. `[abilities]` adds abilities to that offer and changes or takes out the game's, by their names:

```toml
[abilities.heavy_barrage]
name = "Heavy barrage"
text = "Heavy shells on the spot you click: 5, and 2 more for each tier."
icon = "icons/barrage.png"              # 46 by 46, as the game's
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
| `name`, `text` | Shown on the card. Required for a new ability; on a game ability, either one keeps the other. |
| `icon` | Its icon, an image file (the game's are 46 by 46). A new ability without one shows a blank icon. |
| `weight` | How often it is offered next to a game ability, whose weight is 1. 0: never. |
| `remove` | A game ability, `true`: never offered. One already picked stays. |
| `cooldown` | Seconds before it can be used again: 1800 unless set. |
| `ordnance` | What it calls in on the spot the player clicks: an `[[ordnance]]` of this faction of kind `artillery`, `airstrike` or `drop` (or one a mod's Lua registers, by its full id). |
| `vehicle`, `minutes` | A vehicle sent in from the start line, and how many minutes it stays (3). |
| `buff`, `time` | A [buff](#buffs-buffs) every soldier of the squad gets, and its seconds (the buff's own unless set). |
| `sound`, `announce` | A game sound played when it is used (`buffSound` unless set), and a line shown. |
| `per_rarity` | What grows with each tier above the first: `shots` (the ordnance's), `minutes`, `cooldown` and `time`. Below 0 shrinks it. |

An ability has one of `ordnance`, `vehicle` or `buff`; on a game ability, one of them replaces what the game's does. The game's abilities: `reinforcements` (1, Reinforcements), `spirit_of_the_29th` (2, Spirit of the 29th), `strategic_bombing` (3, Strategic Bombing), `sherman` (4, Sherman), `mortars` (5, 81mm Mortars), `greyhound` (6, GreyHound), `supply_drop` (7, Supply Drop), `spotter_plane` (8, Spotter Plane), `precision_strike` (9, Precision strike), `tactical_advantage` (10, Tactical advantage), `flanking` (11, Flanking), `westpointer` (12, Westpointer), `informant` (13, Informant), `smoke_screen` (14, Smoke Screen), `wp_barrage` (15, WP Barrage), `lets_go` (16, 29th Lets Go!!), `anti_tank_support` (17, Anti Tank support), `airburst` (18, AirBurst), `ranger_training` (19, Ranger Training), `dismiss` (20, Dismiss), `ambulance` (21, Ambulance), `m10` (22, M10), `p38` (23, P38), `p47` (24, P47), `meat_grinder` (25, Meat Grinder), `ht105` (26, 105 HT), `french_resistance` (27, French Resistance), `para_drop` (28, Para Drop), `take_charge` (29, Take Charge), `land_mattress` (30, Land Mattress), `howitzer` (31, Howitzer), `big_red_one` (32, Big Red One), `churchill` (33, Churchill), `scrounger` (34, Scrounger).

A new ability is the faction's (`<faction id>:<key>` in Lua) and keeps its number in saves. With the mod gone, a slot that held it is emptied. Abilities are the player's, on the Allied side: an Axis faction's are never used. Any mod's `qm.toml` takes the same `[abilities]`, with `icon` as an image's name in the game, `ordnance` as a full ordnance id (and `ordnance` in `qm_features`), and new abilities named `<mod id>:<key>`. Needs `abilities` in `qm_features`.

Lua: [`QM.Abilities`](#commander-abilities-qmabilities). Template: [`faction-fire-support`](#starting-from-a-template).

## Battle conditions: `[conditions]`

Each Campaign battle draws three battle conditions from the game's 74 and shows them in the briefing. `[conditions]` adds conditions to that draw and changes or takes out the game's, by their names:

```toml
[conditions.preliminary_bombardment]
title = "PRELIMINARY BOMBARDMENT"
text = "The corps artillery shells the enemy lines as you move up."
icon = "icons/bombardment.png"          # 76 by 76, as the game's
ordnance = [{ id = "heavy_barrage", count = 2, at = "enemy" }]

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

[conditions.replacements]
remove = true                           # the game's Replacements is never drawn
```

| Key | Meaning |
|---|---|
| `title`, `text` | Shown in the briefing. A new condition needs a title. |
| `icon` | Its image in the briefing, an image file (the game's are 76 by 76). A new condition without one shows the game's first condition's. |
| `weight` | How often it is drawn next to a game condition, whose weight is 1. 0: never. |
| `remove` | A game condition, `true`: never drawn. |
| `like` | Game conditions whose effects it has too, by name or number: `"rainy_day"`, or `["rainy_day", 5]`. The game's code asks for those conditions all through the battle, and gets yes. |
| `buffs` | `allied`, `axis` or `both`: a [buff](#buffs-buffs) every soldier of that side holds while the condition holds, its name or a table of numbers. |
| `vehicle_swap` | Vehicle tag: what the game sends in its place while the condition holds, as a [vehicle's `swap`](#numbers-glancing-blows-and-swaps) (another tag, `"none"`, or weights). |
| `loot` | `[{ item, count, at }]`: loot on the ground as the battle starts, a loot name such as `loot_panzerFaust` (it stays until picked up). |
| `ordnance` | `[{ id, count, at }]`: ordnance called in as the battle starts: an `[[ordnance]]` of this faction of kind `artillery`, `airstrike` or `drop` (or a mod's, by its full id). |

`at` is where: `start` (the start line; the default for loot), `front` (around the front line), `enemy` (the far half of the map; the default for ordnance) or `anywhere`, somewhere random each time. A Lua handler for the `condition_start` [event](#game-events-qmevents) does anything else.

The game's conditions, by name and number: `violence_of_action` (1), `uphill_battle` (2), `highground` (3), `rainy_day` (4), `open_warfare` (5), `barrage` (6), `replacements` (7), `dug_in` (8), `pinch_maneuver` (9), `warm_meal` (10), `k_rations` (11), `cold_day` (12), `heavy_clouds` (13), `surprise_attack` (14), `stray_cat` (15), `day_of_defeat` (16), `hail_mary` (17), `tactical_opportunity` (18), `eastern_front_veterans` (19), `failing_industry` (20), `new_gear` (21), `well_rested` (22), `known_ground` (23), `hasty_prep` (24), `reinforced_positions` (25), `scattered_positions` (26), `air_superiority` (27), `last_of_the_luftwaffe` (28), `on_site_acquisition` (29), `pin_up` (30), `deadly_overwatch` (31), `motorized_infantry` (32), `eyes_in_the_sky` (33), `iron_wall` (34), `rough_times` (35), `fresh_run` (36), `industrialism` (37), `voluntold` (38), `standardization` (39), `wirecutters` (40), `good_coffee` (41), `forced_march` (42), `no_mans_land` (43), `achtung_minen` (44), `old_maps` (45), `new_maps` (46), `sickness` (47), `panzer_grenadier` (48), `gerhardts_pressure` (49), `earned_trust` (50), `hard_case` (51), `master_sniper` (52), `drop_zone` (53), `compromised_lines` (54), `night_op` (55), `the_crucible` (56), `h_hour` (57), `fight_of_the_titans` (58), `tank_hunters` (59), `gravy_train` (60), `secondary_duties` (61), `no_brief` (62), `butter_bar` (63), `rat_nest` (64), `partisan` (65), `link_up` (66), `maverick` (67), `tiger_hunt` (68), `tip_of_the_spear` (69), `rear_echellon` (70), `boys_club` (71), `killzones` (72), `a_bridge_too_far` (73), `vultures_nest` (74).

A new condition is the faction's (`<faction id>:<key>` in Lua) and keeps its number in saves; with the mod gone, a save's drawn condition is drawn again. Conditions are the Allied player's Campaign: an Axis faction's are never used. Any mod's `qm.toml` takes the same `[conditions]`, with `icon` as an image's name in the game, `ordnance` ids in full (and `ordnance` in `qm_features`), and new conditions named `<mod id>:<key>`. Needs `conditions` in `qm_features`.

Lua: [`QM.Conditions`](#battle-conditions-qmconditions). Template: [`faction-fire-support`](#starting-from-a-template).

## Ordnance: `[[ordnance]]` and `[[explosions]]`

A faction's own grenades and rifle grenades, mortars and artillery, air strikes and supply drops, each with its explosion and who throws, fires or calls it in:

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
replaces = "frag"                       # and the faction's soldiers throw it for frags

[[ordnance]]
id = "example_rifle_grenade"
kind = "rifle"                          # fired from a rifle, as the game's rifle grenade
sprite = "grenades/example_rifle_grenade.png"
replaces = "rifle_grenade"              # the faction's soldiers fire it for rifle grenades
```

| Key | Meaning |
|---|---|
| `id` | The entry's name in this faction. Required, except on a [reskin](#reskinning-the-games-grenades). |
| `kind` | `"thrown"` (the default): a hand grenade, as the frag. `"rifle"`: a [rifle grenade](#rifle-grenades), fired from a rifle that takes them. `"mortar"`, `"artillery"`, `"airstrike"` and `"drop"`: see [Mortars, artillery and air support](#mortars-artillery-and-air-support). |
| `sprite` | The image it flies as; required for a thrown or rifle grenade. A mortar round, a shell or a bomb shows only its blast, and a drop's sprite is its parachute (the game's unless set). |
| `explosion` | An `[[explosions]]` id of this faction, one of the game's explosions (below), or one of the game's grenade effects: `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `molotov` (fire) or `blendkorper` (these need `ordnance_effects`). The game's own for the kind when left out: `frag`, `rifle_grenade`, `mortar`, `artillery` or `bomb`. A drop has none. |
| `range` | The farthest it is thrown or fired: 1000, or no limit for what is called in. |
| `cooldown` | The seconds before its skill is ready again: 120; 180 for a rifle grenade or a mortar, 240 for an air strike, 300 for artillery or a drop. |
| `tension` | The battle's tension after the blast: 40 for a thrown grenade; the others leave it unless set. |
| `spin` | A thrown grenade: how fast it turns in the air (the frag's is 0.1 to 1, at random). `0` keeps it pointing the way it was thrown, the top of its image forward, as a stick grenade flies. |
| `speed` | A thrown or rifle grenade: how fast it flies. The game's frag flies at 500, its contact grenade at 600. Needs `ordnance_speed`. |
| `impact` | A thrown grenade, `true`: it goes off where it lands or hits a wall, as an impact fuse, instead of bouncing until its fuse runs out. |
| `shots`, `spread` | A mortar, artillery or an air strike: the rounds, shells or hits each time its skill fires it (6, 5 or 1), and how far each lands (150, 250 or 100). A drop: the items in its crate (3). |
| `plane`, `contents` | An air strike's or a drop's plane (an image file; the game's unless set), and the game's loot names a drop's crate holds, such as `"loot_medPack"` (the game's own mix unless set). |
| `skill` | `{ class = "<class>", slot = <n> }`: that class's skill `n` uses it. 1 to 3 are the class's own, which keep their icon and text unless set; 4 and up are new skills above them, which show the game's matching icon for a mortar, artillery, air strike or drop, and otherwise the blank skill button, unless set (`sprite_icon = true` puts the grenade's sprite on it). It takes `unlock`, `icon`, `backdrop` and `sprite_icon` as in [Skills](#skills-skills). A class skill is the player's, so on the Axis side it is never used. |
| `name`, `description` | Its skill's mouse-over text. |
| `replaces`, `sides` | What of the game's it stands in for, and on which sides: [below](#standing-in-for-the-games-replaces). |

`[[explosions]]` start from one of the game's explosions (`based_on`: `frag`, `contact`, `at_grenade`, `rifle_grenade`, `mortar`, `faust`, `artillery`, `heavy_mortar`, `bomb` or `strafe`; `frag` when left out) and change any of its numbers: `at_radius` and `at_damage` (against vehicles), `blast_radius`, `blast_damage`, `frag_radius`, `frag_damage`, `demo_radius` (buildings), `morale_hit`, `stun_range`, `stun_time`, `size` and `crater` (0 for none).

Needs `ordnance` in `qm_features`. Lua makes the same ordnance with [`QM.Ordnance`](#ordnance-qmordnance).

Template: [`faction-grenades`](#starting-from-a-template).

### Standing in for the game's: `replaces`

`replaces` names what of the game's an entry stands in for: one name below, a list (`["frag", "loot_frag"]`), or a table of name and side (`{ frag = "allied", contact_frag = "both" }`). The soldiers then use it wherever they would use the game's own. A thrown grenade flies in place of the game's (the game still counts it and plays the throw), no farther than its `range`. `sides` (`"allied"`, `"axis"` or `"both"`) says whose, for a name or a list; without it, the sides the faction holds: its own, and the other one too when the file has [both sides](#both-sides-in-one-file).

| Name | The game's | Kinds that fit |
|---|---|---|
| `frag` | Each side's frag, thrown by the AI. | thrown |
| `loot_frag`, `contact_frag`, `at_grenade`, `molotov`, `blendkorper`, `smoke`, `red_smoke`, `pink_smoke`, `grey_smoke`, `purple_smoke`, `yellow_smoke`, `blue_smoke`, `flare`, `kitchen_sink` | Every other grenade the game throws: the AI's, and the player's from loot. | thrown (lobbed), or rifle (flies flat) |
| `rifle_grenade` | The rifle grenade, and on the Allied side the rifle class's second skill. | rifle |
| `mortar` | The mortar men's rounds, and on the Allied side the rifle class's third skill. | mortar |
| `artillery` | The side's barrages. | artillery |
| `bombing`, `strafing` | The side's bombing runs, and every hit of its strafing runs. | airstrike |
| `supply_drop` | The Allies' supply crates, which hold its `contents`. | drop |

One entry per name and side. A side the faction doesn't replace, such as the Germans' contact grenade from an Allied faction, takes the stand-in only while no other mod's faction holds it. Needs `ordnance_replaces` in `qm_features`. The keys from QuarterMaster 2.2.0 (`replaces_frag`, `replaces_rifle_grenade`, `replaces_mortar`, `replaces_artillery`, `replaces_bombing`, `replaces_strafing` and `replaces_drop` = `true`) still work, as `replaces` with that one name.

### Mortars, artillery and air support

These need no image: only the blast shows. This Allied faction's riflemen fire heavy mortar rounds with their mortar (their third skill), its barrages land as heavier shells, its radio operators call in a bomber run as their fourth skill, its strafing hits are lighter, and its supply crates hold med packs, rations and ammunition:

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
replaces = "artillery"                  # the faction's barrages land as heavy shells

[[ordnance]]
id = "bombers"
kind = "airstrike"                      # a plane's run, as the game's
explosion = "bomb"                      # the game's bomb
shots = 2                               # bombs when the radio operators call it
skill = { class = "comms", slot = 4 }
replaces = "bombing"                    # and the faction's own bombing runs drop it

[[ordnance]]
id = "fighters"
kind = "airstrike"
explosion = "light_strafe"
replaces = "strafing"                   # every hit of the faction's strafing runs

[[ordnance]]
id = "supplies"
kind = "drop"                           # a supply crate by parachute
contents = ["loot_medPack", "loot_ration", "loot_ammo"]
replaces = "supply_drop"                # the faction's supply crates hold these
```

What each kind does, and its defaults, is under [Mortars and artillery](#mortars-and-artillery) and [Air strikes and supply drops](#air-strikes-and-supply-drops) in Part 5.

Template: [`faction-fire-support`](#starting-from-a-template).

### Reskinning the game's grenades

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

Each image is shown at the size of the game's; a [`[sprites]`](#other-images-and-sounds-sprites-sounds) entry for the same image (`pack_contactFrag = { draw_size = [24, 30] }`) sizes or places yours. The reskin applies wherever the game uses the grenade, on both sides, while the faction is active. Other ordnance keys are left out with a warning: to change what a grenade does, add an entry with an `id` and `replaces = "contact_frag"`. Needs `grenade_reskins` in `qm_features`.

Template: [`faction-grenades`](#starting-from-a-template).

### Walls and scatter

A thrown or rifle grenade that meets a bunker, a house or a pillbox bounces off it, unless it was thrown from inside. Where a throw lands is up to 1/8 of its distance off the clicked spot for a skill's throw, and exactly on the mark for the AI's. These keys change both, for a grenade of your own or a stand-in for one of the game's:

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
replaces = "at_grenade"                 # the faction's soldiers throw it for AT grenades
```

| Key | Meaning |
|---|---|
| `wall_immune` | Seconds after the throw it flies through walls (the game's, thrown from inside a building: 0.3). Needs `ordnance_walls`. |
| `wall_pass` | Percent chance to go into a building through its wall instead of bouncing off. Once in, it bounces back in off the walls on the way out. Needs `ordnance_walls`. |
| `wall_pass_range` | `[near, far]` from the thrower: the full `wall_pass` up to `near`, falling to none at `far`. |
| `scatter` | How far off every throw of it lands, the AI's too, as a share of the throw's distance on each axis: `0.125` is the game's skill throw, `0` on the mark. `[a, b]` goes from `a` for a soldier with no experience to `b` for one with 100. A rifle grenade's scatter takes the place of the game's aim by experience. Needs `ordnance_scatter`. |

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

function H.on_soldier_created(dude, unit, side)  -- unit is "base", "sarge", ...
  if unit == "base" then dude.speed = dude.speed + 5 end
end

function H.on_weapon_created(weapon, tag)        -- after every weapon is built
end

function H.on_vehicle_created(vehicle, tag, side) -- every vehicle of its side, once its numbers are set
  if tag == "sherman" then vehicle.smoke = vehicle.smoke + 2 end
end

return H
```

A faction mod can also carry an ordinary `qm.toml` beside its `faction.toml` for changes beyond these hooks ([Part 4](#part-4-changing-game-code-qmtoml)).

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

## Both sides in one file

One `faction.toml` can hold both sides of the game. The top level is the side it `replaces`, as always, and an `[allied]` or `[axis]` table is the other side:

```toml
schema = 1
id = "example_war"
name = "Example War"
replaces = "allied"                     # the top level is the Allied side
side_name = "Example"

[[weapons]]                             # shared: weapons, ordnance, images, text ...
tag = "example_axis_rifle"
based_on = "g43"
name = "Example Axis Rifle"

[[ordnance]]
id = "example_grenade"
sprite = "grenades/example_grenade.png"
explosion = "faust"
impact = true
speed = 450                             # slower than the game's contact grenade (600)
replaces = "contact_frag"               # every side the file holds throws it

[axis]                                  # the German side: its own keys only
side_name = "Axis"
spawn_swap = { g43 = "example_axis_rifle" }

[axis.names]
last = ["Brandt", "Vogel", "Keller"]

[[axis.vehicles]]
reskin = "panzer4"
name = "Example Tank"
```

- **The other side's table** holds that side's own keys: `name`, `side_name`, `description`, `units`, `spawn_swap`, `names`, `voices`, `vehicles` and `ranks`, and on the Allied side also `classes`, `[[skills]]` and `[intro]`. Its `name` is the faction's unless set.
- **Shared, at the top level:** `[[weapons]]`, `[weapon_kinds]`, `[pools]`, `[[explosions]]`, `[[ordnance]]` (with its reskins), `[sprites]`, `[sounds]`, `[text]` and `[hooks]`. In the side's table `qm faction check` says to move them. Weapon tags, ordnance and images belong to the whole game, so a weapon goes to one side through that side's `spawn_swap`, as above.
- **Ordnance:** `replaces` stands in for the game's on every side the file holds, both here; `sides` picks.
- **Picking:** the two sides are picked apart, so a player can run this mod's Germans with another mod's Allies. The shared part comes along with whichever side, or sides, run. Both share the faction's `id`, which a save stores per side.
- **Hooks:** the hooks file loads once, and `on_enable` is called for each side that runs.
- **Messages:** `qm faction check` names the other side's keys with their table, such as `axis.ranks.sarge`.

A file can't have a table for the side it replaces. Needs `faction_sides` in `qm_features`.

Template: [`faction-both-sides`](#starting-from-a-template).

## Players, profiles and saves

- **One faction per side.** When a profile enables two factions for one side, the launcher's Assets view lets the player pick which runs; without a pick, the higher `load_priority` wins and the log names the other. A pick stays put when the load order changes. One Allied and one Axis faction together is fine, and the two sides of a [two-sided file](#both-sides-in-one-file) are picked apart.
- **A player can give a file back.** In the Assets view a player can choose another mod's file, or the game's own, over a faction's image, sound or voice line. The faction leaves that one alone and the rest of it still applies.
- **Faction art survives a reload.** The game gets the faction's version when it loads the same file again later.
- **Saves stay loadable.** A save remembers its faction. Loaded without it, it gets the vanilla class unlocks back, and weapons the game doesn't know become their base weapon (a weapon `based_on = "m3"` becomes an M3). A weapon another loaded mod adds is left alone.
- The launcher's mod list shows a faction mod as "Replaces the Allies", "Replaces the Germans", or "Replaces the Allies and the Germans".

## What a faction can't do

A third side, new class slots, new vehicle types (a vehicle with behaviour of its own), and the German side's spawn roles. Later schema versions may add some; `schema = 1` files will keep working.

---

# Part 4: Changing game code (`qm.toml`)

A patch is an instruction: find this line in a game file, then put this code before it, after it, or in its place. Patches go in `qm.toml`.

To see the code you are patching, start the game once in [debug mode](#debug-mode) and press Ctrl+Shift+D: every Lua file of the game is written to `Mods/qm/game-dump/`. Without debug mode, that folder still holds the files your mods patch, as the game loaded them.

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
- **Give every patch an `id`.** A patch without one is numbered by its place in the file, so moving patches renumbers it ([Part 7](#name-your-patches-and-declare-what-you-need)).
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

The launcher's **Patches** tab lists a mod's patches under their groups, in the order the groups first appear in the file, with ungrouped patches last under "Other patches". The game ignores `group`: it changes neither the order patches run in nor what they do (`priority`, `before` and `after` do that), and an older QuarterMaster only warns about the key, so it needs no feature name. A comment line right above a patch's header (`# Draws the clock`) names a patch that has no `name` of its own.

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
- If you must use `at` and the payload keeps some of the original lines, add `apply_as = "edits"` so those lines stay in place for other mods ([Part 7](#keeping-lines-other-mods-need-apply_as)).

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
| `requires` | Patches this one needs; if a needed patch in the same file didn't apply, this one is skipped ([Part 7](#a-patch-that-needs-another-patch)). |
| `on_failure` | What to do when the patch finds no match: `"warn"` (the default: log it and carry on), `"skip_patch"`, `"skip_mod"` (skip the rest of this mod's patches in that file), or `"abort"` (stop the game with an error). |

### Order

Patches on the same file run in priority order, lowest number first. A mod's priority comes from the player's profile, then `load_priority` in `mod.json`, then `priority` under `[manifest]` in `qm.toml`; a patch's own `priority` overrides it. Order matters when one patch changes a line another looks for. When two mods only insert code at the same line, both apply, and [Part 7](#part-7-working-with-other-mods) covers whose goes on top.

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

# Part 5: Adding your own Lua files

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
| `name` | The name to `require`. The game's own files are named `includes/<file>`; name yours after your mod, as `includes/example_mod` is, because all mods share one list of names and when two register the same one, the game loads only the last one's file for both (the log warns). |
| `before` | The game file the module must be ready before. Use `"main.lua"`. |
| `load_now` | `true` runs the module just before the `before` file loads, instead of waiting for a `require`. |

`require "includes/directives"` is the last of the game's own files loaded at the top of `main.lua`, which makes "after it" the usual place to load a module: every game function exists by then, but `love.load` has not run. The `player` table and the game's images and sounds exist only after `love.load`, so code that needs them belongs in a function you call later, not at the top of your file.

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

Always call the original. A wrapper that doesn't silently turns off every other mod that wrapped the same function, and the launcher flags it ([Code checks](#code-checks)).

QuarterMaster wraps a few game functions itself: `updateProfile` (the save check), and for an active faction `weaponCreator`, `specClick`, `newProfile`, the weapon pool functions, the name functions and the soldier and vehicle spawners. If your mod replaces one of these, QuarterMaster puts its part back around your version when `love.load` ends, so the save check and the faction keep working whether or not you call the original, and its part runs once per call.

Template: [`module`](#starting-from-a-template).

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

| Event | Happens when | The handler gets |
|---|---|---|
| `battle_start` | A battle or mission begins. | nothing |
| `battle_end` | The battle is over and the game is back in its menus. | nothing |
| `wave_start` | A new wave starts in a wave mode, such as classic. A wave ends when the next one starts or the battle ends. | the wave number |
| `game_saved` | The game wrote a save file. | its name, such as `saveMNB3.lua` |
| `game_loaded` | The game read a save file into play (at start, and when it switches between saves). | its name |
| `condition_start` | A Campaign battle starts, once for each of its three battle conditions. Needs `conditions` in `qm_features`. | the condition (a game condition's name or a new one's id) and its number |
| `perk_gained` | A soldier gains a perk (at a promotion, or from `QM.Perks.give`). Needs `perks` in `qm_features`. | the soldier, the perk (a game perk's name or a new perk's id) and its number |
| `vehicle_spawned` | A vehicle of either side spawns, once [`QM.Vehicles`](#vehicles-qmvehicles) has set its numbers. Needs `vehicles` in `qm_features`. | the vehicle's table (`tag`, `faction`, `health`, `x`, `y` ...) |
| `ordnance_fired`, `ordnance_blast` | [Ordnance](#ordnance-qmordnance) is thrown, fired or called in, or a thrown or rifle grenade goes off. | its id, and the soldier, or x and y |
| `explosion` | An explosion registered with `QM.Explosions` goes off. | its id, x and y |

| Function | Does |
|---|---|
| `QM.Events.on(name, handler, owner)` | Calls `handler` each time the event happens, with the values above. `owner`, usually your mod id, names the handler in the log. Returns an id. |
| `QM.Events.off(id)` | Stops a handler. |
| `QM.Events.emit(name, ...)` | Sends an event to every handler of `name`. Name your mod's own events `<mod_id>:<event>`, such as `example_mod:supply_drop`, so other mods can answer them too. |

Every handler runs protected: an error is written to the log with its owner, and the game and the other handlers go on. A handler that fails three times in a row is removed. QuarterMaster finds battles and waves by watching the game once a frame, so a handler runs on the frame after the change, before the game's own update. Needs `events` in `qm_features`.

Template: [`events`](#starting-from-a-template).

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

`QM.Ordnance.register` takes the keys of a faction's [`[[ordnance]]`](#ordnance-ordnance-and-explosions) (`kind`, `range`, `cooldown`, `tension`, `spin`, `speed`, `impact`, `shots`, `spread`, `skill`, `name`, `description`, `replaces`, `sides`, and the [wall and scatter keys](#walls-and-scatter) ...), with these differences:

| Key | In Lua |
|---|---|
| `id` | Required. Start it with your mod id. |
| `sprite`, `icon`, `plane` | An image's name in the game, not a file: a new image in `assets/sprites/` is named after its file. Without that image a grenade flies as the game's, and the log says so. |
| `explosion` | An explosion you registered, or one of the game's by its tag (`"mineExplosion"` is the frag's). |
| `on_blast` | Instead of `explosion`: `function(x, y, particle)`, your own code where a thrown or rifle grenade lands. |
| `uses` | What a throw uses up on the soldier: `"frags"` unless set; `false` for nothing. |
| `sound`, `sounds` | The sound of the throw or the call, by the game's name; with `sounds = 3`, one of `sound1` to `sound3`. Each kind has its own (below). |
| `delay`, `interval`, `on_open` | For [barrages](#mortars-and-artillery), [air strikes and drops](#air-strikes-and-supply-drops). |
| `sides` | `"both"` unless set. |

`register` returns the entry: its `id`, `type` and `prompt` (the numbers the game uses). `QM.Ordnance.giveSkill(class, slot, ordnance)` and `QM.Ordnance.replace(name, side, ordnance)` do what `skill` and `replaces` do, later, for instance from a faction's hooks; `replace` returns false, with a line in the log, for a name the game doesn't have or a kind that doesn't fit. `QM.Ordnance.REPLACES` has the names as its keys. The keys and calls from QuarterMaster 2.2.0 (`replaces_frag = "axis"` ..., `swapFrag`, `swapRifle`, `swapMortar`, `swapArtillery`, `swapBombing`, `swapStrafing`, `swapDrop`) still work.

`QM.Explosions.register` takes an `id`, `based_on` (a preset), and any numbers to change: `atRadius`, `atDamage` (against vehicles), `blastRadius`, `blastDamage`, `fragRadius`, `fragDamage`, `demoRadius` (buildings), `moraleHit`, `stunRange`, `stunTime`, `size`, `crater` (its size, 0 for none), and `sound` (with `sounds = 3`, one of `sound1` to `sound3`). The presets are the game's explosions, as for a faction, or a game tag such as `"mineExplosion"`. A registered explosion goes off wherever the game's own do: `createExplosion("example_mod:blast", x, y)` works from any of your code, and sends the [event](#game-events-qmevents) `explosion`.

Needs `ordnance` in `qm_features`, which also has QuarterMaster add the hooks, `ordnance_replaces` for `replaces`, and `ordnance_walls` for `wall_pass` (its own hook in the game's wall check).

Template: [`custom-grenade`](#starting-from-a-template).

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

### Mortars and artillery

Two kinds go off without flying across the screen, as the game's own do: only the explosion shows, so they need no sprite.

- `kind = "mortar"`: a soldier sets up a mortar and fires `shots` rounds at the spot clicked, each landing up to `spread` from it, as the game's mortar (the rifle class's third skill); as in the game, not indoors, under a camouflage net or under a tree.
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

`range` limits how far from the soldier the spot can be (no limit unless set). A stand-in keeps the game's own rounds, shells and timing and changes what goes off; `shots`, `spread`, `delay` and `interval` are for its skill. `QM.Ordnance.callIn(ordnance, x, y)` calls a barrage on a spot of the map from any of your code.

Template: [`fire-support`](#starting-from-a-template).

### Air strikes and supply drops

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

A strafing run is some 50 hits, so give a stand-in for `strafing` a light explosion, such as one based on `strafe`; `replaces = ["bombing", "strafing"]` takes both runs. A stand-in keeps the game's planes and timing. `QM.Ordnance.callIn(ordnance, x, y)` calls an air strike or a drop from any of your code.

Template: [`fire-support`](#starting-from-a-template).

## Class skills: `QM.Skills`

Each class has three skills, one per skill level, shown above the soldier's portrait in a Campaign battle (classic mode has no class skills). A mod can change any of them, give one its own code, ordnance or another class's skill, give it another skill level, remove it, and add new skills, with skill levels past 3.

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

`QM.Skills.remove(class, slot)` is `set` with `remove = true`, and `QM.Skills.get(class, slot)` returns what is set. The blank skill button (46 by 47) is the image `qm_skill_blank` once the game has loaded, and `QM.Skills.onButton(image)` returns an image drawn on it, for a mod that draws its own buttons. A skill level whose skills have all moved or gone is still a step in promotions, with no text. Several mods can change the same class; for one slot, the last one loaded holds, with a line in the log.

Needs `skills` in `qm_features` (or `ordnance` when a skill uses ordnance), which also has QuarterMaster add the hooks skills work through. `backdrop`, `sprite_icon` and the blank skill button need QuarterMaster 2.2.2 (`min_qm`).

Template: [`class-skills`](#starting-from-a-template).

## Vehicles: `QM.Vehicles`

The [vehicle keys](#numbers-glancing-blows-and-swaps) of a faction and of `qm.toml`, from Lua:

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
| `QM.Vehicles.set(tag, keys)` | Sets `stats`, `scale`, `deflect`, `deflect_behind`, `swap` and `call_signs` for a vehicle, or for `"all"`, `"allied"` or `"axis"`. Keys already set stay unless given again. |
| `QM.Vehicles.swap(tag, to)` | What the game sends in place of a vehicle: a tag, `"none"`, `{ tag = weight }`, or `nil` to stop. |
| `QM.Vehicles.spawn(tag, x, y)` | Spawns one now with the game's own function and every mod's settings, at `x`, `y` if given. Returns the vehicle. |
| `QM.Vehicles.get(tag)`, `QM.Vehicles.deflect(vehicle)` | What is set for a tag; a vehicle's glancing-blow percents from the front and from behind. |
| `QM.Vehicles.variant(tag, id, keys)` | A [variant](#variants-vehicle_variants): `weight`, `name`, `images` (part to an image or an image's name: `{ Body = "my_body", _husk = "my_husk" }`), `debris` (a list), `stats`, `scale`, `deflect`, `deflect_behind`, `call_signs`. Needs `vehicle_variants` in `qm_features`. |
| `QM.Vehicles.base(tag, weight)`, `QM.Vehicles.label(vehicle)` | How often the vehicle comes as itself among its variants (0 unless set); a vehicle's variant name. |
| `QM.Vehicles.roll(value)` | A number, or `{ min, max }` rolled. `QM.Vehicles.STATS` holds the numbers and their game fields, `QM.Vehicles.SPAWN` each vehicle's spawn function. |

Every new vehicle is also sent as the `vehicle_spawned` [event](#game-events-qmevents). Needs `vehicles` in `qm_features`.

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
| `QM.Buffs.near(soldier, name, radius, who)` | Gives it to every soldier within `radius` of him: `"allies"` (his side, him too), `"enemies"` or `"all"`. Returns how many got it. |
| `QM.Buffs.class(class, name, side)` | A buff every soldier of a class holds (on `side` only, when given); `nil` takes it away. |
| `QM.Buffs.get(name)` | A buff's definition. `QM.Buffs.GAME` holds the game's buffs and `QM.Buffs.STATS` the numbers. |

`QM.Skills.set` and `add` take `buff`, `buff_radius` and `buff_targets` as a faction's `[[skills]]` do, and `QM.Weapons` takes `buff` (a held buff). Needs `buffs` in `qm_features`.

Template: [`class-skills`](#starting-from-a-template).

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
| `QM.Abilities.number(ability)`, `QM.Abilities.GAME` | Its number (`player.skill[slot].id`); the game's abilities by number. |

An ability that calls in ordnance needs `ordnance` in `qm_features` as well. Needs `abilities` in `qm_features`.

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
| `QM.Conditions.define(id, keys)` | A new condition, with the keys of `[conditions]` (`icon` is an image's name, `ordnance` ids in full) and `on_start`. Returns its number. |
| `QM.Conditions.change(condition, keys)` | One of the game's, by name or number (1 to 74), changed or, with `remove = true`, never drawn. |
| `QM.Conditions.drawn()` | The conditions drawn now: a list of `{ id, number }`. |
| `QM.Conditions.holds(condition)` | Whether one is drawn now. `QM.Conditions.GAME` lists the game's by number. |

The battle's start sends `condition_start` once for each of its three conditions. Needs `conditions` in `qm_features`.

## Weapon behaviour: `QM.Weapons`

What the game decides by a weapon's class or tag (AT rifle shots, the Boys rifle's hits, the Sten Mk VI's quiet shots, the shotgun's spread, the IR StG 44's sight) can be set for any weapon tag from Lua, with the keys of a faction's [weapon behaviour](#weapon-behaviour-weapon_kinds):

```lua
-- A kind: the IR StG 44's sight and the Sten Mk VI's quiet shots.
QM.Weapons.kind("night_raider", { night_sight = true, suppressed = true, reveal_chance = 2 })

-- The game's M1 Carbine and Sten get it.
QM.Weapons.set("m1Carbine", { kind = "night_raider" })
QM.Weapons.set("sten", { kind = "night_raider", tracer = "red" })

-- The PzB 39 smashes cover, and its hits on vehicles burst like the Boys rifle's.
QM.Weapons.set("pz39", { heavy_hits = true, vehicle_burst = "flakExplosion" })
```

| Function | Does |
|---|---|
| `QM.Weapons.kind(name, keys)` | Names a set of keys. `like = "<game weapon>"` starts it from that weapon's behaviour. Returns the kind's keys. |
| `QM.Weapons.set(tag, keys)` | The behaviour of every weapon with that tag. `kind` and `like` work here too, with its own keys on top. Setting a tag again replaces what it had. Returns the keys it ended up with. |
| `QM.Weapons.get(tag)` | A copy of a tag's keys, or nil. |
| `QM.Weapons.clear(tag)` | The tag goes back to the game's behaviour. |
| `QM.Weapons.game(tag)` | A game weapon's own behaviour, every key set: what `like` copies. |
| `QM.Weapons.rounds(weapon)` | The ordnance rounds a weapon (a soldier's `weapon` table) has left this battle, with `fires_ammo`; nil without. |
| `QM.Weapons.roll(dice)` | A roll of a number or `{ min, max }`, as the keys roll them. |

Behaviour belongs to the tag, and the game's checks read it as they run, so a soldier who changes guns or comes back from a save is read by the gun in his hands. A key not on the list, or a value it doesn't take, is left out with a line in the log. `fires` names a `QM.Ordnance` id. Needs `weapon_kinds` in `qm_features`, which also has QuarterMaster add the hooks that read the behaviour.

Template: [`weapon-behaviour`](#starting-from-a-template).

## Pools: `QM.Pools`

The random weapon and item pools of [`[pools]`](#random-pools-poolspool), from Lua:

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

# Part 6: Settings, keybinds and menus (`config.toml`)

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

In `modSettings` and `player` a checkbox is the number 1 or 0, as the game's own options are. Lua treats 0 as true, so compare with `== 1`: `if modSettings.double_xp then` is always true. Those two tables store each option under several names: its `id`, the id in camelCase (`doubleXp`), both with `Enabled` added (`doubleXpEnabled`), and anything in `aliases`, which keeps older code that reads a particular name working.

Settings are saved in `saveModSettings.lua` in the game's save folder and loaded before your module's code at `love.load` runs. Each launcher profile keeps its own copy: a change in the game's menu goes into the profile that ran it, and one in the launcher's Options tab into the active profile.

### Acting when an option changes

Options declared in `config.toml` are read when you need them. To run code the moment the player changes one, register it from Lua instead, with a `set` function:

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

QuarterMaster uses the first it finds of `config.toml`, the `[config]` table and `config.lua`.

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

The game's own controls are on the "Vanilla Controls" tab and can be rebound too. Their ids, for `QM.Input.isDown`: `camera_left`, `camera_right`, `squad_halt`, `grouping`, `alt_move`, `selection_mod`, `deselect`, `pause`, `toggle_faces`, `fade_roofs`, `tactical_view`, `windowed`, `fullscreen`, and `group_0` to `group_9`.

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

A function name in `on_click` or `action_on_click` is a global function (`exampleStartOperation`) or one a level into a global table (`ExampleMod.start`), looked up when the click happens, so the function may be defined after the card (a dotted name in a card or page needs QuarterMaster 2.1.0). From Lua the same things are `QM.Menu.registerMenuButton(def)` and `QM.Menu.registerPage(def)`, where `on_click` and `action_on_click` may also be functions; give a card or page registered from Lua its `modId`, so `page:<page id>` finds your page.

Template: [`mod-operations`](#starting-from-a-template).

## A fully custom screen

For a screen you draw yourself, ask for a page number and give two functions: one draws, one makes the buttons.

```lua
local function draw()
  love.graphics.printf("Example Mod statistics", 50, 200, 800, "left")
  love.graphics.printf("Back", 35, 690, 100, "left")   -- the label of the Back button below
end

local function registerButtons()
  -- Button.new(x, y, width, height, label, status, hoverable, tooltip)
  buttons[#buttons + 1] = Button.new(32, 686, 60, 30, "example_mod_back", "active", true, "Back")
end

function example_mod_backButton()  -- clicking a button calls the global <label>Button
  menuPage = 1                     -- 1 is the main menu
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
| `registerMenuButton(def)`, `registerPage(def)` | Adds a Mod Operations card or a simple page. |
| `allocatePage(modId, pageId, drawFn, buttonsFn)`, `getPage(modId, pageId)` | Custom screens. |
| `saveCurrentSettings()`, `loadSavedSettings()` | Writes and reads `saveModSettings.lua`. |
| `PAGE_MOD_MODES`, `PAGE_MOD_OPTIONS` | The screen numbers 85 and 86. `QM.Input.PAGE_CONTROLS` is 87. |

---

# Part 7: Working with other mods

Two mods often patch near the same line, and most of the time both simply apply: each inserts its code and QuarterMaster stacks the blocks. Trouble starts when one mod rewrites the very line another hooks, so the second mod's code lands in the wrong place or is lost. This part covers the tools for that, lightest first. The launcher's Patches tab runs the same patch code as the game, so what it shows is what the game gets.

Words used throughout this part:

- **A** is the patch being placed or changed: yours, or the one a compatibility patch changes.
- **B** is the other patch that A is placed on.
- A **site** is one place where A's own `pattern` matches the unchanged game file. A patch with `times = 3` can have three sites.
- A **block** is the code one patch inserted at a line.

The examples use three made-up mods: `example_mod` (yours), `other_mod` and `third_mod`.

Template: [`other-mods`](#starting-from-a-template).

## Name your patches and declare what you need

Two habits prevent most trouble:

- Give every patch an `id`. Everything in this part refers to patches by name, `mod_id:patch_id`, with the mod id from `mod.json`, not the folder name; an `id` that already starts with its mod id (`example_mod:require`) is used as it is. Without an `id`, QuarterMaster numbers the patch by its place in the file, and the number changes as soon as you add a patch above it.
- If your mod builds on another, list it in `mod.json` under `requires` (it must be present) and `load_after` (your changes come after its changes).

A mod delivered as a `.zip` has its id, version and relationships read from the `mod.json` inside it, so all of this works for it too. If that `mod.json` can't be read, the zip loads under its file name, with a warning.

## Where your block goes at a shared line

When several mods insert at the same line, their blocks stack. In a profile set to dependency order (the default for new profiles), a mod that `requires` or loads after another has its block placed below that mod's blocks; mods with no relationship, and profiles still on the older order, keep the load order. If "below the other mod's block" is all you need, `load_after` is enough.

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

An anchor is not used when B is off, its mod is off, or B patches another file; when the text is not in B's lines, or is there more than once without `nth`; when B changed since a launcher-made edge anchor was created; or when using it would make a loop of ordering rules with other anchors. The patch then uses its own `pattern` at that site, and the patch report says why.

To move only some of A's sites, add a `sites` list next to `anchors` (`[[patches.pattern.sites]]`); the others keep A's own line. Each entry is `{ context = "<32 hex>", ordinal = 1 }`: a hash of the lines around the site in the unchanged game file, and which match it is among those with the same surroundings. The launcher's anchor picker and **Save as compatibility patch...** write them; they are not practical by hand.

### What can take anchors

`pattern` patches with `position = "before"` or `"after"`, and `regex` patches. An anchor on a `copy` or `module` patch, or with `position = "at"`, is skipped and reported, and B can never be a module patch.

An `at` pattern patch can take anchors only when it runs as separate edits ([next section](#keeping-lines-other-mods-need-apply_as)) and only keeps lines and adds new ones. Its anchors then say where to find its own lines: `within` alone looks for them inside B's code at that place (`nth` picks among several); `within` with `pattern`, or `pattern` alone, finds a line its own lines must contain exactly once. `edge` and an anchor `position` are skipped and reported.

A regex patch takes `anchors` and `sites` too, its sites being its matches in the unchanged game file. The anchor says where to search, and the regex changes or inserts at its match as usual: `within` alone searches only B's lines; `within` with `pattern`, or `pattern` alone, finds a line the regex must match exactly once; `edge` puts the payload in as whole lines before B's first line or after its last, only for a regex that inserts (not `"at"`) and uses no capture group in `payload` or `line_prepend` (otherwise skipped with the reason `needs_capture`). Leave `position` off a regex's anchor. Anchors on regex patches need `regex_anchors` in `qm_features`.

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

When two mods' `at` patches change the same game line, only the first change can stay: the second patch no longer finds the line. The launcher reports this as "both change line N" and offers to keep one mod's change or the other's. The patch whose change is dropped skips that one edit and runs as separate edits, so its other edits still apply, with the warning `hunk_skipped:<n>`. A compatibility patch makes the same choice with [`skip_hunks`](#skipping-one-edit-of-an-at-patch). QuarterMaster does not merge two mods' changes to one line.

## Order and failures within one file

- `on_failure = "skip_mod"` skips the rest of that mod's patches **in that file only**, since the game patches each file when it loads it.
- `on_failure = "abort"` stops the game with a Lua error when it loads that file; the launcher reports it as an error before launch.
- Copy patches run before the pattern and regex patches of the same file, so those can patch the copied code. A copy that names a pattern or regex patch of the file in its `after` runs right after it instead; a `mod_id:*` rule never moves a copy.
- QuarterMaster adds a block of its own at the top of `main.lua` (the Steam safety code) and one at the end. A `prepend` copy goes below the top block and an `append` above the end block; an append that ends in a top-level `return` stays at the very end, with the warning `copy_after_footer:return`.
- No patch can match the lines QuarterMaster adds to `main.lua`. The lines it changes in place (the save folder line in `conf.lua`, the score upload in `includes/external.lua`) work as a `before` or `after` line, but a patch that would remove or rewrite one is not applied there (`matched_qm_startup_code: skipped`).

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

The easy way to make one is from fixes in the launcher ([below](#making-one-from-fixes-in-the-launcher)), which also writes the hashes.

Template: [`compat-patch`](#starting-from-a-template).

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

An override applies only when the compatibility mod `requires` every mod the entry refers to: the mod of `patch`, of each `within`, of each name in `before` and `after`, and of `stack_below` and `stack_above`, matched by id (ignoring case) and through `provides`. `load_after`, `recommends` and `suggests` don't count. An override changes when another mod's patch runs, so a mod may only change mods it was built for; an entry naming one you don't require is ignored and reported.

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

`stack_below` or `stack_above` names the other patch. `stack_site` (`{ context = "<32 hex>", ordinal = 1 }`) limits the rule to one game line, as the launcher's stack view writes it; without it, the rule acts at every line where both blocks meet. `stack_side` is `"before"` or `"after"` the line; without it, both. The rule does nothing where the other block is absent. From strongest: the player's own rule, a compatibility patch's rule, dependency order, the author's `stack` hint.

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

### Making one from fixes in the launcher

This is the easy way, and the only practical way to get fingerprints and site hashes. Fix the conflict in the launcher first: turn a patch off, order two patches, move a patch next to another mod's code, run an `at` patch as separate edits, keep one of two changes to a line, order two blocks at a shared line, or pick whose files load in the Assets view. Then, in **Mods > Patches > Fixes**, choose **Save as compatibility patch...** on the fix.

- The mod's id is `compat_<mod>_<mod>`; you choose the name. `requires` and `load_after` list every mod the fixes touch, at the version you have or newer, and `qm_features` exactly the features its `qm.toml` uses.
- Each fix becomes one `[[overrides]]` entry with its fingerprint, and a `README.txt` says what it does. A choice from the Assets view becomes one `[[asset_choices]]` entry per file it decides; a choice that leaves no file out has nothing to save.
- Before saving, the launcher runs the profile with the new mod in place of the fixes and compares every file, and saves only when the game code comes out the same.
- Saving installs the mod, turns it on in the profile and removes the fixes it replaces; **Undo** reverses all of that.

Load order changes and adjusted copies (next section) can't be saved this way, and a paused fix, or a fix on a mod that is off, has to be resumed or turned on first. The saved mod is an ordinary folder, to share like any other mod.

## Adjusted copies

A player can replace one of your patches with an adjusted copy: the launcher copies the patch, the player edits the lines it looks for, and the profile runs the copy instead. Copies live in the player's profile, not in a mod, so `qm.toml` has no key for them. How they behave:

- A copy runs as the mod it was copied from, at the original's place in the order. That mod's `on_failure = "skip_mod"` covers it, `mod_id:*` ordering rules match it, and a crash in it names the mod, the copy and its fix.
- A copy's lines match only their exact text: `*` and `?` in them are not wildcards.
- A copy keeps the original's number of places, and a copy of a regex stays a regex. A regex with capture groups or `root_capture` is not offered as a copy.
- A copy does not run while its mod is off, failed to load or is missing, and a compatibility patch cannot change it.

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

# Part 8: Game reference

The game is about 130,000 lines of Lua. This part lists what mods use most, checked against the v0.5.3b sources; for anything else, extract the files (Ctrl+Shift+D in [debug mode](#debug-mode)) and search them.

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
| `includes/localisation.lua` | Every text string, as plain global variables. |
| `includes/ser.lua` | The save serializer. |

`main.lua` loads the others with `require` lines at its top; `require "includes/directives"` is the last of them.

## When things run

| Function in `main.lua` | Runs |
|---|---|
| `love.load()` | Once at start. Loads every image and sound, then the save, then calls `setOptionVolume()`. Asset mods load just before that call; factions and mod configs just after. |
| `love.update(dt)` | Every frame, before drawing. |
| `love.draw()` | Every frame. |
| `love.keypressed(key)`, `love.keyreleased(key)` | On key presses. |
| `love.mousepressed(x, y, button)`, `love.mousereleased(x, y, button)` | On mouse clicks. |
| `love.quit()` | On exit. |

To run code in one of these, add a pattern patch `after` its `function` line, as in [Part 5](#module-patches).

## The `player` table

`player` is one global table holding the whole game state. It is also what gets saved, so anything you add to it is written to the save file.

| Field | Holds |
|---|---|
| `player.deployedTroops` | Every soldier on the map, both sides. |
| `player.deployedVehicles` | Every vehicle and gun on the map. |
| `player.screenx`, `player.screeny` | The camera offset. Map position = mouse position + this. |
| `player.tp`, `player.command` | Tactical points and command points. |
| `player.gameType` | `0` campaign, `1` classic. |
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
| `tag` | Which unit art to draw: `"allied"`, `"sarge"`, `"para"`, `"french"`, `"axis"`, `"officer"`, `"volks"`. |
| `playerControlled` | `1` for the player's soldiers, `0` for AI. |
| `name` | Display name. |
| `x`, `y`, `rotation` | Position and facing. |
| `targetx`, `targety` | Where the soldier is walking to. |
| `health`, `maxHealth` | Health. A soldier with 10 or less is out of action. |
| `dead` | `0` alive, `1` dead. |
| `state` | The animation frame, such as `"idle"`, `"aim"`, `"fire"`, drawn as the image `<tag>_<state>`. |
| `spec` | Class: `""` for a recruit, or `"rifle"`, `"light"`, `"gunner"`, `"medic"`, `"comms"`, `"officer"`, `"engy"`, `"scout"`, `"sniper"`, `"commando"`, `"sapper"`, `"intel"`. |
| `weapon` | The weapon table (below). |
| `skill`, `speed`, `detectRange`, `mineDetectRange`, `hthDamage`, `armor` | Combat stats. |
| `rank`, `xp`, `kills`, `patrols` | Progress. |
| `morale`, `pinned`, `stress` | Morale state. |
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

To add a weapon without a faction, wrap `weaponCreator` ([Part 5](#wrapping-a-game-function)): build your weapon when your tag is asked for, and call the original for every other tag. The game falls back to a `k98` for tags it doesn't know.

## A vehicle

Entries of `player.deployedVehicles` have `tag` (`"sherman"`, `"tiger"` ...), `faction`, `callSign`, `x`, `y`, `rotation`, `health`, and `operationalTimer` (seconds before it leaves). A vehicle's images are named `<tag>Body`, `<tag>Turret`, `<tag>_husk` and `<tag>_debris1` onward.

## Menus and buttons

| | |
|---|---|
| `menuPage` | The screen shown. `1` is the main menu; the game uses 0 to 20, QuarterMaster 85 to 87, and mods 100 and up. |
| `buttons` | The buttons on the current screen, rebuilt each time the screen changes. |
| `Button.new(x, y, width, height, label, status, hoverable, tooltip)` | Creates a button. `status` is `"active"` to accept clicks. |
| `<label>Button()` | The global function a click calls. |
| `uiFade` | The menu's current opacity (0 to 255), for fading your drawing with it. |
| `bigFont`, `cardFont` | The menu fonts. |

## Useful functions

| Function | Does |
|---|---|
| `randNbr(max)` | A random whole number from 1 to `max`. |
| `distanceCheck(x1, y1, x2, y2)` | The distance between two points. |
| `distanceCheck2(a, b)` | The distance between two units. |
| `los(x1, x2, y1, y2)`, `los2(shooter, target)` | Line of sight between points or units. Note the argument order of `los`. |
| `underCover(dude)` | Whether a soldier is in cover. |
| `floatyText(dude, text)` | Shows text floating above a soldier. |
| `anounceStuff(text)` | Shows an announcement. |
| `createGrunt(x, y, spec)` | Spawns an Allied soldier. |
| `spawnAxisTroops(x, y, spec)` | Spawns a German soldier. |
| `createAlliedSoldier(dude)` | Fills an empty table with a new Allied soldier's fields. |
| `weaponCreator(weapon, tag)` | Fills a weapon table for a tag. |
| `death(dude)` | Kills a soldier. |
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

# Part 9: Tools

The launcher also has its own editor for mods, the [Mod Engine](#part-12-the-mod-engine).

## The `qm` command line

`qm.exe` comes with QuarterMaster: the installer puts it beside the launcher and can add it to PATH, and the zip has it next to `qm-launcher.exe`. It works on the same library, profiles and saves as the launcher. The commands a mod author uses:

| Command | Does |
|---|---|
| `qm new <id> "<name>" [--template <t>]` | Creates a new mod folder from a template (below). |
| `qm lint <mod_dir>` | Checks `mod.json`, runs every patch against the game's files to find patterns that don't match, checks a `faction.toml`, warns about features used without their name in `qm_features`, and lists what the code can do. Run it before every release. |
| `qm validate [--mod-dir <dir>] [--json]` | Runs all enabled mods together offline and reports conflicts between them. |
| `qm test-patches [--target <file.lua>] [--mod-dir <dir>]` | Lists, for each game file, the patches that ran on it in order, with their result and the lines they wrote. |
| `qm faction check <mod_dir> [--json]` | Checks a faction and lists what it changes. |
| `qm watch [--relaunch]` | Watches your workspace folder and re-checks mods as you save. With `--relaunch`, restarts the game. |
| `qm pack <mod_dir> [--out <dir>]` | Builds the release `.zip` and prints its checksum entry. |
| `qm schema [--out <dir>]` | Writes the editor schemas `mod.schema.json`, `qm.schema.json` and `faction.schema.json` into `schemas` (or `--out`). |
| `qm sync-workspace [<dir>]` | Imports every mod in a workspace folder into the launcher's library. |
| `qm import <path>` | Imports one mod (folder or zip). |
| `qm launch [--profile <id>] [--vanilla]` | Starts the game with a profile, or without mods. |
| `qm status` | Shows the game path, version, library and profiles. |

`qm profile ...` and `qm save ...` manage profiles and save slots; `qm --help` lists everything.

### Templates

`qm new <id> "<name>" --template <template>` makes a folder named after the mod from one of the [templates](#starting-from-a-template), with your id and name in place of the template's, and a `README.md` (with what to try next) when the template has none. Without `--template` you get `first-patch`. `--author "<name>"` fills in `authors`, and `--dir <folder>` makes the mod somewhere other than the current folder. Every template passes `qm lint` as it is, so you start from a mod that loads; `qm --help` lists them.

Older template names still work and give the template that took them in: `patch` and `single_anchor_patch` (`first-patch`), `multi_file_engine_hook` and `gameplay_patch` (`module`), `settings`, `gmenu_settings` and `gmenu_config` (`options`), `assets`, `sound_replacer`, `asset_file_injection` and `custom_battle_music` (`replace-sounds`), `sprite_replacer` (`replace-images`), `faction` and `faction_mod` (`faction-minimal`), and every template id from before 2.2.2 that was merged into another.

## Editor schemas

The three schema files give completion and error checking as you type:

- `mod.json`: add `"$schema": "<path>/mod.schema.json"`.
- `qm.toml` and `faction.toml`: make the first line `#:schema <path>/qm.schema.json` (or `faction.schema.json`), in editors with a TOML extension that reads schemas, such as Even Better TOML for VS Code.

`<path>` is a folder with your own copy (`qm schema --out <folder>` writes one) or the QuarterMaster site, which always has the current ones:

```
https://gamiseus.github.io/schemas/mod.schema.json
https://gamiseus.github.io/schemas/qm.schema.json
https://gamiseus.github.io/schemas/faction.schema.json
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

`QM.Sprites` controls the size an image is shown at ([Part 2](#image-resolution-and-size)) and where it sits in its box ([Lining an image up](#lining-an-image-up)). It exists in every modded game.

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

## The launcher

What the launcher shows on a mod's page:

| Tab | Shows |
|---|---|
| Overview | The description, authors, links, README, and every file the mod comes with, by folder and with sizes; click a file's name to view it. It also sets the mod's colour in the patch views (the launcher picks one until you do). |
| Options | The mod's `config.toml` options, editable outside the game. |
| Patches | Every patch and whether it applied, conflicts with other mods, and the fixes for them. |
| Load Order | Where the mod sits and what it depends on. |
| Security | What the [code scan](#the-security-scan) found. |

On the Patches tab, a file's changes scroll sideways for long lines (**Wrap** wraps them). **Assets** lists every sound, image and font a mod or faction replaces, and **View** on a file shows the game's version and each mod's side by side: images shown, sounds played, text as text. Conflicts that belong to no line (a module that replaces a whole game file, two mods setting one `[vars]` name) are listed above the files, each with **View** for the game file it names and **Dismiss**; a dismissed conflict stays under "Dismissed" for that profile and stops counting until **Show again**. Errors can't be dismissed.

**Versions.** With more than one version of a mod installed, its version in the mod list is a picker: each profile chooses its version, the newest until you pick another. Installing a version of a mod that is already there asks: **Upgrade** puts it in place of the installed one (a version another profile uses stays), **Install alongside** keeps the installed versions too. An update from the Mods screen works like Upgrade. The Overview tab lists the versions, each removable there; a profile set to a removed version goes back to the newest.

A mod states its version in `mod.json` or in the `[manifest]` of its `qm.toml`. One with neither (a folder of `assets/`, or only a `faction.toml`) is installed as `0.0.0`, and the launcher says so; any version the author gives it later counts as newer.

The Diagnostics screen has the crash list, the live log, and a health report. Two switches under **Settings > Launch** matter to mod authors, in every profile: **Debug mode** starts the game in [debug mode](#debug-mode), and **Developer commands** unlocks the game's own [developer commands](#developer-commands).

### Game window settings

**Settings > Game window** sets the game's window size, fullscreen and its type, borderless, resizable, VSync and monitor, each starting on "Game default". The launcher writes your values into a small mod of its own, **Game window settings** (id `qm_game_window`), turned on in the active profile: it appends to `conf.lua`, runs the game's own `love.conf` and then sets your values, so they apply over a mod that edits the same lines, and it shows on the Patches tab like any other patch. Turn it on in other profiles from the mod list, and don't use `qm_game_window` as your own mod's id.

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

# Part 10: Testing and debugging

## A working loop

1. Keep your mods in one workspace folder, one subfolder per mod, and point the launcher at it (**Settings > Paths**; a folder that doesn't exist yet is made). Then pick how the launcher uses it (below).
2. After each change, run `qm lint <mod>`, or edit in the launcher's [Mod Engine](#part-12-the-mod-engine), which runs the same check when you save. It catches a pattern that no longer matches without starting the game.
3. Launch from the launcher or with `qm launch`.
4. Read the log, or turn on [debug mode](#debug-mode) to watch it in a console window as the game runs.

`qm watch` automates steps 2 and 3.

### Library or Workspace

With a workspace folder set, a **Library | Workspace** switch appears beside the profile picker. It chooses which set of mods the launcher shows and the game runs, and switching restarts the launcher.

| Side | Mods | Profiles |
|---|---|---|
| Library | The mods you installed. **Sync now** in Settings copies the workspace folder's mods into the library (the launcher does it once for an empty library). Mods you uninstall stay uninstalled until you sync. | Your normal profiles. |
| Workspace | Only the workspace folder's mods, run from the folders themselves, so an edit is in the next launch with no copy step. **Sync now** reads the folder again after you add or remove a mod folder. | Its own profiles, kept apart from the library's. |

On the Workspace side a mod is removed by deleting its folder, and the workspace folder can't be changed or cleared until you switch back to Library. Both sides share the save slots.

A subfolder whose name starts with `_` or `.` is never read as a mod. **Write the game's files here** (Settings > Paths) fills `_game_dump` in the workspace folder with every file in the game's archive (code, images, sounds, fonts), to read while you work. `qm sync-workspace <folder>` copies a folder's mods into the library from the command line.

## Debug mode

Players never see a console window or a folder of dumped files: QuarterMaster writes its log quietly and saves only the files your mods patch. Debug mode turns on the tools a mod author wants. Any one of these starts it:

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
| `log/crashes/` | One report per crash, naming the mod and patch whose code was running. |
| `patch-report.json` | The outcome of every patch, override and anchor, as data. |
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
| "duplicate key `id` in table `patches.pattern`", and the mod is skipped | One patch has the same key twice: the `[[patches]]` and `[patches.<type>]` lines that start the next patch are usually missing, so its keys fell into the patch above. | Add the two header lines above the line the error names. |
| A replacement image looks stretched | Its shape (width to height) differs from the original's, and it is fitted to the original's box. | Keep the original's proportions, or set its size under `[sprites]`. |
| A new image is far too large | With no original to take a size from, it is shown at its pixel size. | Add a `[sprites]` rule: `scale`, `like` or `size`. |

## Crashes

When Lua code crashes, QuarterMaster works out which mod's patch wrote the line that failed and saves a report, and the launcher's crash list shows it and offers to turn that mod off. Reports are most useful when your patches have ids and your code is in modules, where error messages carry your own file name and line number.

---

# Part 11: Packaging and publishing

## Saves, Steam and safety

QuarterMaster does these for every modded game, so you don't have to:

- **Steam stats.** Leaderboard uploads and new leaderboards, achievements, stats and resetting stats are off while mods are loaded, so a modded game never changes the player's Steam record. Don't try to turn them back on.
- **Steam must be running.** The game needs Steam to start. Without it, QuarterMaster shows a message box ("Steam is not running, or this Steam account does not own the game") and closes the game when it is dismissed; the log has a `[QM] Steam did not start` line.
- **Save slots.** Each profile has its own save slot, so a modded game never touches a vanilla save. A slot used with mods is marked as modded for good, and a slot locked as vanilla can't be launched with mods.
- **Damaged saves.** A save that fails to load does not stop the game. The damaged file is kept as `<name>.damaged`, and the game gets the newest copy that loads: `backUp.lua` (for `saveMNB3.lua`), then `<name>.prev`, then a fresh profile. The log says which, in lines starting `[QM] Save guard:`.
- **Previous copies.** Before the game overwrites `saveMNB3.lua`, `saveMNB2.lua` or `saveMNBclassic.lua`, the copy on disk becomes `<name>.prev`, so one lost write costs one save point and not the save. When a write never reached the disk, the game loads the `.prev` copy. The `.prev` files belong to the save slot and move with it; restoring a backup makes the slot's save files exactly the backup's.
- **Faction saves.** A save made with a faction loads without it ([Part 3](#players-profiles-and-saves)).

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

- It checks at startup and every 6 hours while open (Settings > Updates turns this off; **Check now** checks at once). Listed mods are checked through the site's mod list, others through the latest release of the repository in their update key.
- An update is offered in a note and on the Mods screen (the **Updates** filter and **Update all**). With **Install mod updates automatically** on, it installs while the game is closed; a mod's Overview can set this for that mod alone.
- By default the new version takes the old one's place in every profile. With **Keep the old version when a mod updates** on, both stay installed: the profile in use moves to the new version and the other profiles stay on the old.
- A mod in the workspace mods folder is never updated this way; it updates from its folder.

QuarterMaster updates itself the same way: Settings > Updates shows the installed version and, when a newer release is out, **Update and restart**, which downloads it, replaces the launcher and the loader together, and starts the launcher again (the loader in the game folder is replaced at the next launch). The replaced launcher is kept beside it, and **Go back to the previous version** puts it and its loader back.

## Listing a mod in the launcher's Browse tab

Published mods appear on the QuarterMaster site and in the launcher's **Mods > Browse** tab, where players install them with one click and get updates automatically. The site checks for new releases every 15 minutes; GitHub sometimes delays a check, so allow an hour or two. A mod needs three things to be listed.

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
| `summary` | One line of at most 140 characters for the list. Without it, the first line of the mod's description. |
| `image` | A picture for the mod's card: a `.png`, `.jpg`, `.webp` or `.gif` in the mod's folder (a subfolder is fine: `"art/preview.png"`), at most 1 MB, cropped to 16:9 on the card. Without it, the card shows the first letter of the mod's name. |
| `channel` | Only `"stable"` for now. |

The index looks for `qm.toml` files up to three folders deep, so `qm.toml` at the repository's root, `mods/<id>/qm.toml` and `<Mod name>/<version>/qm.toml` all work. The mod's id comes from the `mod.json` in the same folder.

### 3. Publish a release

Create a GitHub release and attach the mod archive: a `.zip` holding the mod folder with its `mod.json` (what `qm pack` builds), or a `.qmpack` exported from the launcher, which can hold several mods.

Only the **latest** release is listed. The index checks that the archive holds a `mod.json` with the same id as the folder that published it, and records the archive's SHA-256. The launcher refuses a download whose hash doesn't match, so never replace a release's files after publishing; make a new release instead.

### What the site checks

Every release of every listed mod is checked, registered or found by its topic. A registration pull request gets the same checks, and a comment saying which it failed.

**The pull request** changes exactly one file, `registry/<owner>.toml` (or `registry/<owner>-<name>.toml`), which lists only repositories of that owner. It may add the file or add repositories to it. The repositories must be public, not archived, and not registered already.

**The mod's id** belongs to the first repository that lists it and stays there, so nobody else can publish a mod under your id. Choose one nobody uses.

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

A mod that breaks the rules or harms players is removed by adding its repository to the site's denylist. To take your own mod off the list, remove its `[publish]` table or the topic; for a registered repository, open a pull request that removes it from your file. Copies already installed stay on players' machines.

---

# Part 12: The Mod Engine

The Mod Engine is the launcher's own place to make mods: a file list, an editor that knows QuarterMaster's files, the checks `qm lint` runs while you type, the [Patch Studio](#the-patch-studio) for writing patches against the game's code, the [Sprites](#sprites-lining-up-images) view for lining images up with the game's, a [test run](#testing-your-mod) of the mod alone, and the steps of a [release](#releasing). Open it with the **Mod Engine** switch at the bottom of the sidebar; the switch takes you back.

It works on the mods in your workspace folder, so set one first (**Settings > Paths**, see [A working loop](#a-working-loop)), on either the Library or the Workspace side. It doesn't change what the game runs: on the Workspace side a saved file is in the next launch, and on the Library side **Sync now** copies the workspace into the library.

## The three columns

| Column | Shows |
|---|---|
| Workspace | Each mod folder in the workspace: its name, what kind of mod it is (patches, faction, assets, or no mod files yet), its version, and the result of its last full check. Folders whose names start with `_` or `.`, and the `qm` folder, are not listed. |
| Files | The open mod's files and folders. **New file** and **New folder** make them in the folder you picked (a picked file stands for its folder), and a name with `/` makes folders on the way. **Rename** renames, and moves with a `/` in the new name. **Move to the Recycle Bin** puts a file or folder there, to be restored. Names starting with `.` are not listed. |
| Editor | The open files as tabs, with a `*` on each with unsaved changes, and the problems found below them. |

**Library** under the workspace list shows the installed mods, which open read-only: the launcher keeps them as installed. **Copy to workspace** copies one into a new workspace folder named after the mod (with `-2` and so on when the name is taken) and opens the copy to change. On a mod's **Overview** tab, **Edit in Mod Engine** opens a workspace mod, and **Open in Mod Engine** a library mod read-only.

## Starting from a template

A template is a small mod that works as it is, made for one area of the modding kit, with comments on the lines that matter. Its first lines say what it does, what to change first and where this wiki explains it. Templates use this wiki's made-up names (`example_mod`, Example Mod, `ExampleMod`); a mod made from one gets your names in their place, in its files and their names.

- **New mod** above the workspace list (and on the page shown before a mod is picked) opens the catalog, sorted by the parts of this wiki, with a search box. Pick a template to read its files and what to try next; **Read it** opens its section of this wiki. Then name the mod: the id is made from the name until you type one of your own, and the folder is the name without spaces or punctuation. **Create mod** makes the folder in the workspace and opens the template's first file.
- **Add example** in the Mod Engine's header adds a template to the open mod, with your mod's names: its files are copied in, and its patches, config entries and faction sections go into your `qm.toml`, `config.toml` and `faction.toml` (your faction's id, name and side stay yours) under a comment naming the template, with any feature it needs added to `mod.json`. The dialog lists every change first, and nothing of yours is overwritten: when a file, an id, a module name or a faction key is already in the mod with something else, it says so and adds nothing. **Empty mod** and **A compatibility patch** are mods of their own, so only New mod offers them.
- On the command line, `qm new` makes the same mods ([Templates](#templates)).

Unsaved changes are asked about before either dialog opens.

| Part | Template | Shows |
|---|---|---|
| 1 | `empty` | A mod.json and a qm.toml with no patches yet: the start of any mod. |
| 2 | `replace-sounds` | Game sounds and music replaced by files of the same name, and sound pools made larger. No code. |
| 2 | `replace-images` | A game image replaced at four times its resolution, new images given a size, and a replacement lined up with the game's. No code. |
| 2 | `replace-text` | A game text (the M1's description) replaced by a .txt file, text written into the game's code replaced where it is drawn, and how to replace a font. No code. |
| 3 | `faction-minimal` | A faction that takes over the Allied side with a new name. No art, no code. |
| 3 | `faction-names-text` | A faction's soldier names from text files, vehicle call signs, a game text, the opening's words, and rank names with the skill each promotion gives. |
| 3 | `faction-art` | A faction's soldiers drawn with frames of its own, the Sherman reskinned, its own voice lines, and other game images and sounds replaced while it is active. |
| 3 | `faction-weapons` | A game weapon reskinned with new art, sound and stats, a new weapon based on another, weapon and loot pools, and a weapon swapped in everywhere. |
| 3 | `faction-weapon-kinds` | New weapons that behave like others: an AT rifle that reloads and is fired lying down, a quiet SMG, a rocket launcher, a weapon in place of the Boys rifle loot, a rifle that fires the odd grenade, and a bayonet. |
| 3 | `faction-classes` | An Allied class renamed, with its own weapons, bonus and badge, and class skills changed, taken from another class, removed, moved and added. |
| 3 | `faction-grenades` | A grenade with its own explosion, thrown by a class skill and in place of the frag, a rifle grenade in place of the game's, a satchel charge that goes through doors, and the contact frag reskinned. |
| 3 | `faction-fire-support` | Heavier mortar rounds and barrages, a bomber run as a radio operator's skill, lighter strafing hits, supply crates of the faction's own, commander abilities (a barrage, a tank, a squad buff) and battle conditions. |
| 3 | `faction-hooks` | A faction's Lua for what the file can't express: run once, and on every soldier, weapon and vehicle made. |
| 3 | `faction-reader` | A code mod that asks which faction holds each side, and what a faction's weapons and vehicles are called. |
| 3 | `faction-both-sides` | One faction for both sides: a German side with its own rifle, names and tank name, and a grenade both sides throw. |
| 4 | `first-patch` | One pattern patch: a line of the game's code found, and your code put after it. |
| 4 | `pattern-patches` | Pattern patches in the three positions, a pattern of two lines, and patches in the short form sorted into groups for the Patches tab. |
| 4 | `regex-patch` | Regex patches: a number in the game's code set from a variable, and a line added inside a function. |
| 5 | `module` | Your own Lua file, loaded with the game, called every frame and wrapping a game function, and a file of functions added to a game file. |
| 5 | `events` | Code that answers a battle starting, a new wave, a save, a load and a vehicle arriving, without patching the game's lines, and the vehicles the game sends changed. |
| 5 | `custom-grenade` | A grenade and a rifle grenade with their own sprites and explosions, on class skills, the rifle grenade also in place of the Axis's. |
| 5 | `fire-support` | A heavy mortar for the riflemen and the Axis, and a barrage, a bomber run and a supply drop called in as fourth skills. |
| 5 | `class-skills` | A fourth skill for the riflemen, and class skills changed, given code or another class's skill, removed, moved and added past level 3. |
| 5 | `weapon-behaviour` | Game weapons given other behaviour with QM.Weapons: a quiet night-sight kind on the M1 Carbine and the Sten, the PzB 39 hitting like the Boys rifle, a bayonet on the M1, and an M1919 that damages armoured cars. |
| 6 | `options` | Options in the game's Mod Settings and the launcher: a checkbox, a choice, a button, a submenu and an option shown only when it applies, read from Lua. |
| 6 | `keybind` | A key of your choosing that runs your code; players can rebind it in the game. |
| 6 | `mod-operations` | Cards on the game's Mod Operations screen: one opens a page with a button, the other a screen the mod draws itself. |
| 7 | `other-mods` | Patches that share lines with other mods: on top of or below their code, needing another patch, anchored on another mod's code, and keeping lines others need. |
| 7 | `compat-patch` | A small mod that makes two other mods work together: it turns a patch off, orders another and anchors a third. |
| 10 | `debug-page` | A Mod Operations card and page for the mod's author, shown only in debug mode. |
| 11 | `publish-ready` | A mod with a README, a changelog, an update source and a [publish] table, ready for the Release view. |

## Editing

The editor colours Lua, TOML, JSON and Markdown. **Ctrl+S** saves the file, **Save all** every open file, **Ctrl+F** finds and replaces, and **Ctrl+Space** shows suggestions:

| In | Suggests |
|---|---|
| `qm.toml` and `qm/*.toml` | The keys of the table you are in, such as those of `[patches.pattern]`. |
| `faction.toml` | The keys of the table you are in. |
| `mod.json` | The manifest's keys. |
| Lua files | QuarterMaster's Lua API (`QM.settings`, `QM.Menu`, ...), the game's own global functions and tables with the file and line they are in, and Lua's keywords. |

The keys and their descriptions come from the [editor schemas](#editor-schemas) the site publishes. A file keeps its line endings and a UTF-8 byte order mark as it had them. Sounds and files over 2 MB are not opened in the editor; a click on an image opens it in the [Sprites](#sprites-lining-up-images) view.

## Checks

A short pause in typing checks the open file:

| File | Checked like |
|---|---|
| `qm.toml`, `quartermaster.toml`, `qm/*.toml` | The loader reads it: TOML mistakes with their place, and keys the loader ignores. |
| `config.toml` | The options rules of [Part 6](#part-6-settings-keybinds-and-menus-configtoml). |
| `faction.toml` | `qm faction check`. |
| `mod.json` | The manifest rules of [mod.json](#modjson). |
| Other TOML and JSON | Syntax only. |
| Lua | Compiled with the game's own Lua, so a syntax error shows with its line. This needs the game folder set; without it the problems list says Lua was not checked. |

Saving also runs the full check of the mod, the one `qm lint` runs: every file, and whether each patch finds its place in the game's code. A patch that finds none is listed on its line in `qm.toml`, the summary under the problems says how many patches found their place, and the mod's row in the workspace list shows the result. **Check mod** runs it without saving. Click a problem to open its file at its line.

## Files changed elsewhere

You can keep using another editor. A file open in the Mod Engine that changes on disk is read again when it has no unsaved changes. When it has some, the editor offers **Reload** (take the file from disk) or **Keep mine** (save yours over it), and refuses to save until you choose. Leaving the Mod Engine, opening another mod, or closing the launcher with unsaved changes asks first: **Save all**, **Don't save**, or **Cancel**.

## The Patch Studio

**Patch Studio** at the top of the Mod Engine (beside **Files**, for a workspace mod) writes patches against the game's code without typing the lines to find by hand. Its right side lists the mod's patches: **Edit** opens one in the form, and **New patch** starts a pattern, regex, module or copy patch. On a workspace mod's **Patches** tab, **Edit** opens that patch here.

1. **Pick a game file.** The list has every Lua file of the game, each saying how many of the active profile's patches change it. The game's files are read once the game folder is set.
2. **Choose the lines to find.** Click a line, or drag over several; **Extend up**, **Extend down** and **Shrink** change the choice a line at a time. Above the file the studio says where the lines are found. A pattern patch usually wants one place; with several, the patch changes each of them (or as many as **Times** says), so extend the choice until it is found once. A click on a listed line number scrolls to that place.
3. **New patch > Pattern patch** takes the chosen lines, without the indentation they share (the loader matches lines whatever their indentation). The id starts as `<mod_id>:` and follows the name until you type one of your own.
4. **Write the code to add.** The payload editor shows the game's lines around where the code goes, dimmed above and below it.
5. **Result** shows the file as the game would load it, the mod's patches (the one being written too) run by the engine the game uses. The new lines are marked, and above them the studio says whether the patch applies, finds nothing, or finds another number of places than **Times** asks, and whether the result compiles (with the game's own Lua, when the game folder is set).
6. **Add to qm.toml** (or **Save** for a patch you opened) writes it into `qm.toml`, keeping the file's comments and layout. A new patch is written in the short form (`[[pattern]]`), with `short_patches` added to `qm_features`, unless `qm.toml` already uses the long form or the mod has no `mod.json`. A patch you opened is saved back in its own form and file (`qm.toml` or one of the mod's `qm/*.toml`), and keys the form doesn't show stay as they were. **Remove** takes a patch out.

**Other mods' changes** marks the lines the active profile's mods add to the file, with the patch that wrote each. With it on, the result starts from the file as those mods leave it, as if your mod loaded last, since a line another mod already changed may no longer be found. When the active profile loads your mod too, its saved patches are already in that file, and the result says so.

**Requires**, **Run before** and **Run after** are picked from patches that exist (your mod's and the active profile's): a mod, then one of its patches. Module and copy patches get short forms of their own: the mod's Lua file and the game file it loads before, or the files copied and where they go.

## Sprites: lining up images

**Sprites** at the top of the Mod Engine shows one of your mod's images over the game's, as the game draws them, so you can line yours up and save where it sits. Your file is never changed, only the lines that place it.

1. **Pick your sprite**, an image of the mod (a click on an image in the Files view opens it here too). The view finds where the game shows it (an image under `assets/` replaces the game's image of that name; a faction's image goes where `faction.toml` puts it) and draws the game's image under it. The dashed outline is the **game's box**, the space the game gives the image. **Drawn at** says how many times the game's resolution your file is drawn at.
2. **Compare with** any other image instead: the game's, this mod's or another mod's. In a numbered set (`allied_walk1`, `allied_walk2`, ...) the arrows step through the set, for frames that should line up with each other.
3. **Line it up.** **Match the drawing** sizes and moves your sprite so its drawn part covers the drawn part of the image you compare with. Then drag it to move it, a corner to size it, and the round handle to turn it, or use the arrow keys (Shift for ten pixels) and the **X**, **Y**, **W**, **H**, **Turn** and **Mirror** fields. **Reset** fills the game's box again; **Undo** and **Redo** are Ctrl+Z and Ctrl+Y.
4. **See it clearly** with **See-through**, **On top**, **Blink** (one image, then the other) and the zoom (mouse wheel, **Fit**, **Game size**).
5. **Save to mod** (Ctrl+S) writes the place into the mod: `[sprites.<name>]` in `qm.toml`, or the image's entry in the `[sprites]` table of `faction.toml`. Only what differs from the game's box is written, the rest of the file stays as it was, and the feature the place needs is added to `mod.json`. **Revert** goes back to the place saved in the mod.

Your image is read again when its file changes on disk, so you can keep it open in your art program, save there and see it here. A place not saved yet is asked about before you pick another image or leave the mod.

### Making debris

**Make debris** cuts jagged pieces out of your sprite, a vehicle's body or wreck, sized like the game's debris pieces for a vehicle you pick (scaled as your image is to that vehicle's body): a start for its debris images, to draw over in your art program. Set how many pieces and how jagged their edges are, **Cut again** for other pieces, and the file name before the number (`vehicles/t34/debris` writes `debris1.png`, `debris2.png` ...). Files of those names are replaced. A [vehicle reskin or variant](#vehicles-vehicles) takes them with `debris = "vehicles/t34/debris"`.

## Testing your mod

**Test in game** in the Mod Engine's header runs the game with the open mod, the mods it requires (its `requires` in `mod.json`, followed through theirs), and nothing else. It is a test run of the active profile: the other mods are off for that run only, the profile itself is unchanged, and the profile's save slot is backed up before the game starts. Unsaved changes are asked about first, so the game runs what the editor shows.

The mod must be one the launcher runs and on in the active profile: on the Workspace side a workspace mod is; on the Library side the library needs a copy with the same id (**Sync now**). When a test can't run, the **Test run** panel says why and offers the fix: turn on the mod or a mod it requires, or sync. A required mod that isn't installed has to be installed first.

The **Test run** panel follows the game's log while it runs: errors and warnings, or every line with **Every line**. A line that names a file of your mod (`Mods/example_mod/includes/hud.lua:12`, or a module patch's `[string "includes/example_mod"]:12`) is a link that opens the file at that line. The panel also says whether [debug mode](#debug-mode) is on, which gives the run a console window and writes the patched files. When the game has closed, **Put the save back** returns the save slot to how it was before the test. The run is listed in Diagnostics like any other test run.

## Releasing

**Release** at the top of the Mod Engine (beside **Files**, **Patch Studio** and **Sprites**) goes through [Building a release](#building-a-release) in four steps:

1. **Version.** Pick the next fix, feature or major version, or type one newer than the mod's version now.
2. **Changelog.** One line per change. **Write version and changelog** puts the version in `mod.json` and under `[manifest]` in `qm.toml` (each file otherwise as it was), and the lines under a new `## <version>` at the top of `CHANGELOG.md`, made when the mod has none.
3. **Check and pack.** The full check runs first; the zip is made only when it passes, and the problems are listed when it does not. The zip goes to `_releases\<folder>` in the workspace folder, never next to the mod's own folder, with its size and SHA-256 shown. **Open the folder** shows it in Explorer.
4. **Publish.** **Open new release page** opens GitHub's new release page for the mod's repository (`repository` in `[publish]`, else `github` in `mod.json`) with the tag `v<version>`, the title and the changelog lines filled in. Attach the zip there and publish; QuarterMaster uploads nothing. When `qm.toml` has no `[publish]` table yet, the view shows one to copy, and the registry line for the site ([Listing a mod in the launcher's Browse tab](#listing-a-mod-in-the-launchers-browse-tab)).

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
