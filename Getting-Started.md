New to this? Get what you need below, skipping any you already have, then install the skills.

## What you need

- An agent that reads Agent Skills: Claude Code, Codex, Cursor or GitHub Copilot.
- Python 3.9 or newer for `mpn.py` ([Install Python](Install-Python)); skip if `python --version` prints 3.9 or later. It uses the standard library only. CI runs it on Python 3.9 and 3.14 on Linux, macOS and Windows.
- MADNESS: Project Nexus from Steam. The game is Windows only; on Linux and Steam Deck it runs through Proton.
- For levels and new art: Unity 2019.2.6f1 exactly, and the developer's SceneTools or ModTools project from [github.com/MPN-Modders](https://github.com/MPN-Modders) ([Install Unity](Install-Unity)). Another Unity version upgrades the project, and its bundles will not load in the game.
- For code mods: a .NET decompiler such as `ilspycmd`, and the .NET SDK to build a `net48` assembly ([Install .NET and ILSpy](Install-DotNet)).
- For sharing: a community Workshop uploader (the Modding Resources Master Doc lists two).

The skills install none of these. The agent asks before anything is installed, and it never handles your Steam login. Stuck? See [Troubleshooting](Troubleshooting).

## Install as a plugin

The repository is its own marketplace. In Claude Code:

<!-- outputs: skip (commands typed into Claude Code, not output) -->
```text
/plugin marketplace add m4bwav/madnesswright
/plugin install madnesswright@madnesswright
```

Not tested for these pages: this install from GitHub. The maintainer's trigger tests ran with the plugin installed from a local marketplace.

## Install from the release zip

Each release carries a zip of the three skill folders plus README, LICENSE and SECURITY.md. It holds no `.claude-plugin` folder, so it cannot be added as a marketplace; link its folders instead. With the GitHub CLI:

```sh
gh release download v0.1.12 -R m4bwav/madnesswright
```

That gives `madnesswright-0.1.12.zip` (121,552 bytes, SHA-256 `f4132004cf25568de281713bbe580714d4ee456674b5a8b6091febbbde453bbc`). Unzip it somewhere stable and link or copy each folder under `skills/` into your agent's skills folder: `~/.claude/skills`, `~/.agents/skills`, `~/.copilot/skills` or `.cursor/skills`. Keep the three folders side by side. `madnesswright-scenes` and `madnesswright-modtools` call the helper by the relative path `../madnesswright/scripts/mpn.py`.

Not tested for these pages: linking the folders into each agent. The zip's contents and its `mpn.py` were checked; every output on this wiki comes from that copy.

## Get onto the branch where mods load

Official modding runs only on the `releasebeta` Steam branch (checked 2026-10-17). The release build carries the mod loader but switches it off unless the build reports itself as Beta. On the public branch nothing in the Mods folder is read and no mod log is written (release v1.11.a, build 25615280; `madnesswright` RESEARCH.md R-20261017-9).

1. Back up your saves first. The developer says to before switching, and removing a mod that added items once wiped modded weapon inventories (fixed in beta 2.13.l, 2024-12-19).
2. In Steam: Library, right-click the game, Properties, Betas, choose `releasebeta`. It needs no password.
3. Launch the game once. Player.log then reads `GAME INITIALIZED: Beta v...`, and `mpn.py where` reports `"mods_allowed": true`.

The backup, here run against a stand-in data folder holding one save file:

```sh
python mpn.py --data-dir game-data backup --out backups
```

```text
{
  "ok": true,
  "zip": "backups\\mpn-data-<stamp>.zip",
  "files": 1,
  "bytes": 156,
  "source": "game-data",
  "errors": []
}
```

Exit code 0.

Without `--out` the zip goes to `mpn-backups` in your home folder, named `mpn-data-<date>-<time>.zip`. It holds every file in the game's data folder (careers, Mods, settings) except `Player.log` and `Player-prev.log`. `--data-dir` is needed here only because the run used a stand-in folder; on your machine `mpn.py` finds the data folder itself (see [The helper](The-Helper#where)).

## First things to ask the agent

- "Give Hank more health" or "make a green blood mod" (`madnesswright`).
- "Why isn't my mod loading?" (`madnesswright`).
- "Make a Playground map with two rooms" (`madnesswright-scenes`).
- "Write a Harmony patch for Project Nexus" (`madnesswright-modtools`).

Each skill reads its `evergreen.json` first and says in one line when its research is due for a refresh.
