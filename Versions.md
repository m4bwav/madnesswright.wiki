madnesswright ships as GitHub releases, one zip per tag, and as the repository itself for the Claude Code marketplace. There is no package registry. Release details read with `gh release view` on 2026-10-17.

| Version | Released | Notes |
|---|---|---|
| 0.1.2 | 2026-10-18 02:14 UTC | tag `v0.1.2`, `madnesswright-0.1.2.zip` (88,282 bytes) |
| 0.1.1 | 2026-10-18 01:54 UTC | the first release: tag `v0.1.1`, `madnesswright-0.1.1.zip` (87,898 bytes), 0 downloads when read |
| 0.1.0 | never released | written and tested on 2026-10-17, then replaced by 0.1.1 the same day without a tag |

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
