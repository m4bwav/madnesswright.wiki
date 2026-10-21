madnesswright ships as GitHub releases, one zip per tag, and as the repository itself for the Claude Code marketplace. There is no package registry. Release details read with `gh release view` on 2026-10-17 and 2026-10-21.

| Version | Released | Notes |
|---|---|---|
| 0.1.5 | 2026-10-21 23:47 UTC | tag `v0.1.5`, `madnesswright-0.1.5.zip` (102,176 bytes); includes 0.1.3 and 0.1.4, which were merged but never tagged |
| 0.1.2 | 2026-10-18 02:14 UTC | tag `v0.1.2`, `madnesswright-0.1.2.zip` (88,282 bytes) |
| 0.1.1 | 2026-10-18 01:54 UTC | the first release: tag `v0.1.1`, `madnesswright-0.1.1.zip` (87,898 bytes), 0 downloads when read |
| 0.1.0 | never released | written and tested on 2026-10-17, then replaced by 0.1.1 the same day without a tag |

## 0.1.5

Upgrade: download the new zip and replace the three skill folders (or `claude plugin update madnesswright@<marketplace>`). Nothing to migrate.

- 0.1.3: tested on the real game for the first time (beta v2.20.a, build 25615196). `mpn.py log` now lists the `at ...` frames of an exception under `stack` and OVERRIDE and FAILED card lines under `mods_log.cards`, so its output is longer than the 0.1.1 samples on [The Helper](The-Helper). No gear icon on the main menu means the game is not on `releasebeta`.
- 0.1.4: the Workshop uploader's new home (placenamehereig/MPN-Workshop-Uploader) and a no-prompt uploader example; the worked example mod; release AI target claims through the game before moving a controller.
- 0.1.5: `madnesswright-modtools/scripts/decomp.py` (decompile, `keys`, `find`, `callers`) with its own tests, `references/game-recipes.md` (freezing, removing, AI states, idle poses, walking to a point, blocking the attack click, saving a Playground scene), and the worked example grown into Playground Director.

## 0.1.2

- A root `plugin.json` in the Agent Plugins 1.0 shape, for Copilot CLI installs.
- Doc corrections found while writing this wiki: `--strict`, `--data-dir` and `--steam` go before the command name; `mpn.py` runs on Windows, macOS and Linux; the modtools research names net48; the troubleshooting list no longer says `check-mod` detects a nested folder; `madnesswright-modtools` names the `Madness Project Nexus 2` install folder.
- `mpn.py` changed only in one docstring line, so every output on these pages, printed by the 0.1.1 zip, is also what 0.1.2 prints.

## 0.1.1

The [CHANGELOG](https://github.com/m4bwav/madnesswright/blob/main/CHANGELOG.md) lists what 0.1.1 changed from 0.1.0:

- The skills were checked against the real game (release v1.11.a, build 25615280) and its mod loader. The mod log is `Mods/mods.log`, the enabled list is `Mods/enabled.txt`, info can be `info.txt` or `info.json` with Name and Description required, `.json` cards are read only as a container, `.txt` Types are case-sensitive, `IModEntrypoint` is in the global namespace, Harmony 2.4.2 ships with the game, and mods target net48.
- `mpn.py`: `where` and `log` report the build from Player.log, the enabled list, loaded mods and applied Harmony patches; `check-mod` follows the loader's rules and flags near-miss Roots.
- Harder eval fixtures, trigger routing between the three skills, the release workflow, Dependabot for the workflow actions, and the README banner.

Each skill's own `CHANGELOG.md` gives the reason for every change to it.

## Upgrading

There is no earlier release to upgrade from. Because 0.1.0 was never published, nothing on these pages compares the two versions' output.
