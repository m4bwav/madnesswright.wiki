<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `mpn.py` 1.0.20, printed from the tool's own help.

| command | what it does |
|---|---|
| [`where`](#where) | install, branch, build id, data, Mods and save folders, tool build outputs |
| [`backup`](#backup) | zip the game's data folder (saves, Mods, settings) |
| [`check-mod`](#check-mod) | lint a mod folder: info.txt, MadCards, bundles, assembly |
| [`deploy`](#deploy) | check a mod folder, then copy it into the game's Mods folder |
| [`log`](#log) | game version, enabled list, and the problem lines of mods.log and Player.log |
| [`scene-lint`](#scene-lint) | check a SceneTools scene against the official stage rules |

## Options for every command

```text
usage: mpn.py [-h] [--strict] [--data-dir DATA_DIR] [--steam STEAM]
              {where,backup,check-mod,deploy,log,scene-lint} ...

MADNESS: Project Nexus modding helper (one JSON object out)

positional arguments:
  {where,backup,check-mod,deploy,log,scene-lint}
    where               install, branch, build id, data, Mods and save folders, tool build outputs
    backup              zip the game's data folder (saves, Mods, settings)
    check-mod           lint a mod folder: info.txt, MadCards, bundles, assembly
    deploy              check a mod folder, then copy it into the game's Mods folder
    log                 game version, enabled list, and the problem lines of mods.log and
                        Player.log
    scene-lint          check a SceneTools scene against the official stage rules

options:
  -h, --help            show this help message and exit
  --strict              exit 1 when the result has errors
  --data-dir DATA_DIR   the game's LocalLow data folder (holds Mods/)
  --steam STEAM         Steam root folder
```

## where

Install, branch, build id, data, Mods and save folders, tool build outputs

<details><summary>Usage and options</summary>

```text
usage: mpn.py where [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## backup

Zip the game's data folder (saves, Mods, settings)

<details><summary>Usage and options</summary>

```text
usage: mpn.py backup [-h] [--out OUT]

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## check-mod

Lint a mod folder: info.txt, MadCards, bundles, assembly

<details><summary>Usage and options</summary>

```text
usage: mpn.py check-mod [-h] mod

positional arguments:
  mod

options:
  -h, --help  show this help message and exit
```

</details>

## deploy

Check a mod folder, then copy it into the game's Mods folder

<details><summary>Usage and options</summary>

```text
usage: mpn.py deploy [-h] [--force] mod

positional arguments:
  mod

options:
  -h, --help  show this help message and exit
  --force
```

</details>

## log

Game version, enabled list, and the problem lines of mods.log and Player.log

<details><summary>Usage and options</summary>

```text
usage: mpn.py log [-h] [--lines LINES]

options:
  -h, --help     show this help message and exit
  --lines LINES
```

</details>

## scene-lint

Check a SceneTools scene against the official stage rules

<details><summary>Usage and options</summary>

```text
usage: mpn.py scene-lint [-h] [--project PROJECT] [--coplanar-eps COPLANAR_EPS]
                         [--player-width PLAYER_WIDTH] [--expect-spawn EXPECT_SPAWN]
                         scene

positional arguments:
  scene

options:
  -h, --help            show this help message and exit
  --project PROJECT
  --coplanar-eps COPLANAR_EPS
                        S26: faces this close (units) count as one plane
  --player-width PLAYER_WIDTH
                        S27: narrowest gap a character passes (units)
  --expect-spawn EXPECT_SPAWN
                        S29: a spawner door type the map must have and use (e.g. Rapel, VentSide);
                        repeat
```

</details>
