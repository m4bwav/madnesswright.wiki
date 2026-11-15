madnesswright ships as GitHub releases, one zip per tag, and as the repository itself for the Claude Code marketplace. There is no package registry. Release details read with `gh release view` on 2026-10-17, 2026-10-21, 2026-10-22, 2026-10-28, 2026-10-29 and 2026-10-30 (twice).

| Version | Released | Notes |
|---|---|---|
| 1.0.0 | 2026-11-15 03:37 UTC | tag `v1.0.0`, `madnesswright-1.0.0.zip` (170727 bytes); first stable release. 0.1.13 to 0.1.39 shipped as tags in between; their notes are in the repository's CHANGELOG.md. What is still unverified in game is listed in the README section "What 1.0 means" |
| 0.1.12 | 2026-10-31 02:52 UTC | tag `v0.1.12`, `madnesswright-0.1.12.zip` (121,552 bytes) |
| 0.1.11 | 2026-10-31 00:20 UTC | tag `v0.1.11`, `madnesswright-0.1.11.zip` (121,552 bytes) |
| 0.1.10 | 2026-10-29 | tag `v0.1.10`, `madnesswright-0.1.10.zip` (121,552 bytes) |
| 0.1.9 | 2026-10-28 22:51 UTC | tag `v0.1.9`, `madnesswright-0.1.9.zip` (121,552 bytes) |
| 0.1.8 | 2026-10-23 00:42 UTC | tag `v0.1.8`, `madnesswright-0.1.8.zip` (108,641 bytes) |
| 0.1.7 | 2026-10-22 15:58 UTC | tag `v0.1.7`, `madnesswright-0.1.7.zip` (104,458 bytes) |
| 0.1.6 | 2026-10-22 15:11 UTC | tag `v0.1.6`, `madnesswright-0.1.6.zip` (104,180 bytes) |
| 0.1.5 | 2026-10-21 23:47 UTC | tag `v0.1.5`, `madnesswright-0.1.5.zip` (102,176 bytes); includes 0.1.3 and 0.1.4, which were merged but never tagged |
| 0.1.2 | 2026-10-18 02:14 UTC | tag `v0.1.2`, `madnesswright-0.1.2.zip` (88,282 bytes) |
| 0.1.1 | 2026-10-18 01:54 UTC | the first release: tag `v0.1.1`, `madnesswright-0.1.1.zip` (87,898 bytes), 0 downloads when read |
| 0.1.0 | never released | written and tested on 2026-10-17, then replaced by 0.1.1 the same day without a tag |

## 0.1.12

No script or skill changed; the worked example did.

- Director 0.15.0 (`examples/SwapUnaware`): a filter box (caseless; `*` and `?` wildcards) on every list longer than 20 items, and one weapon search window from every weapon picker (ENTER takes the top match, ESC goes back, a Recent row of the last five picks). Typing in Director's text boxes no longer fires Director keys. Not yet played.

## 0.1.11

No script or skill changed; the worked example did.

- Director 0.13.0 (`examples/SwapUnaware`): each wave enemy gets a 2nd weapon (dual wielded when the game allows the pair, else carried as a backup) and a throwable the AI throws by itself.
- Director 0.14.0: Build a wave gains Max enemies alive at once (the next enemy comes in when one dies) and a Dual wielding off/on switch per enemy; wave files version 3. Played and passed on 2026-10-30.

## 0.1.10

No script or skill changed; the worked example did.

- Director 0.12.0 (`examples/SwapUnaware`): ] puts the game's own boss health bar on the character under the mouse, a Build a wave window in the INSERT menu spawns enemies with a set weapon, ammo and boss bar each, and [ turns a character from enemy to ally or back. The Workshop title is now plain "Director". Checked by the C# harness, not yet played.

## 0.1.9

No script changed; the skills' references and the worked example did.

- Director 0.7.5 to 0.11.0 (`examples/SwapUnaware`): teammates stay teammates after a scene load (0.7.5); two players with the game's local co-op (0.8.0); arena co-op for a pad player (0.9.0); a Keep my character and weapons box on the scene list (0.10.0); freeze fixes so a body a player drives is never frozen (0.10.1, 0.10.2); infinite ammo on a picked character with the backslash key and a Spawn a weapon list holding every weapon in the game (0.11.0). A C# harness checks the freeze, infinite ammo and weapon list logic in CI.
- `examples/WorkshopUpload`: an update writes real change notes from a file.
- `madnesswright-modtools`: game recipes for infinite ammo, the weapon catalog, spawning a weapon and two-step IMGUI lists; new lessons up to L-008.
- CI runs the Linux checks on Ubuntu 24.04 (Ubuntu 26.04 has no Python 3.9).

## 0.1.8

- Director 0.6.1 to 0.7.4: renamed from Playground Director; scene loads reset weapons, items, bodies and blood. Played and published to the Workshop.

## 0.1.7

- The worked example, Playground Director 0.6.0 (renamed Director in 0.6.1, after this release, because it works in every game mode) (`examples/SwapUnaware`): INSERT opens the Director menu, which lists every action with its key. Each feature registers its own lines, so a new one needs no new button code. Two new actions have no key: clear corpses (keeps squad, scripted, boss and essential bodies) and clear blood, bullet holes, casings and debris. It loads cleanly in the game; its playtest is pending.
- `madnesswright-modtools`: a game-recipes line on clearing corpses.

## 0.1.6

- Playground Director 0.5.0: F11 scenes in story levels, arenas, custom stages and hubs, not only the Playground. Loading puts the level's characters back, respawns the missing ones and removes only unscripted extras. Scene files are version 2; 0.4.0 files still load.
- Playground Director 0.5.1: scene files keep their rooms and characters. `JsonUtility` had dropped the mod's own nested classes, so 0.4.0 and 0.5.0 saved empty scenes. Playtested in a story level, where saves of 12 and 14 characters loaded back.
- `madnesswright-modtools`: `references/game-recipes.md` gains "Levels, rooms and the career save", and lesson L-005 records the `JsonUtility` trap.

## 0.1.5

- 0.1.3: tested on the real game for the first time (beta v2.20.a, build 25615196). `mpn.py log` now lists the `at ...` frames of an exception under `stack` and OVERRIDE and FAILED card lines under `mods_log.cards` (shown in [Troubleshooting](Troubleshooting#reading-the-logs)). No gear icon on the main menu means the game is not on `releasebeta`.
- 0.1.4: the Workshop uploader's new home (placenamehereig/MPN-Workshop-Uploader) and a no-prompt uploader example; the worked example mod; release AI target claims through the game before moving a controller.
- 0.1.5: `madnesswright-modtools/scripts/decomp.py` (decompile, `keys`, `find`, `callers`) with its own tests, `references/game-recipes.md` (freezing, removing, AI states, idle poses, walking to a point, blocking the attack click, saving a Playground scene), and the worked example grown into Playground Director.

## 0.1.2

- A root `plugin.json` in the Agent Plugins 1.0 shape, for Copilot CLI installs.
- Doc corrections found while writing this wiki: `--strict`, `--data-dir` and `--steam` go before the command name; `mpn.py` runs on Windows, macOS and Linux; the modtools research names net48; the troubleshooting list no longer says `check-mod` detects a nested folder; `madnesswright-modtools` names the `Madness Project Nexus 2` install folder.
- `mpn.py` changed only in one docstring line.

## 0.1.1

The [CHANGELOG](https://github.com/m4bwav/madnesswright/blob/main/CHANGELOG.md) lists what 0.1.1 changed from 0.1.0:

- The skills were checked against the real game (release v1.11.a, build 25615280) and its mod loader. The mod log is `Mods/mods.log`, the enabled list is `Mods/enabled.txt`, info can be `info.txt` or `info.json` with Name and Description required, `.json` cards are read only as a container, `.txt` Types are case-sensitive, `IModEntrypoint` is in the global namespace, Harmony 2.4.2 ships with the game, and mods target net48.
- `mpn.py`: `where` and `log` report the build from Player.log, the enabled list, loaded mods and applied Harmony patches; `check-mod` follows the loader's rules and flags near-miss Roots.
- Harder eval fixtures, trigger routing between the three skills, the release workflow, Dependabot for the workflow actions, and the README banner.

Each skill's own `CHANGELOG.md` gives the reason for every change to it.

## Upgrading

From any earlier release: download the new zip and replace the three skill folders (or `claude plugin update madnesswright@<marketplace>`). Nothing to migrate.

The program that prints this wiki's outputs was run against the 0.1.1 zip on 2026-10-17 and the 0.1.7 zip on 2026-10-22. Apart from the version line and the repository's size budget, one `mpn.py` output changed: `log` adds the `cards` list. 0.1.0 was never published, so nothing compares it.
