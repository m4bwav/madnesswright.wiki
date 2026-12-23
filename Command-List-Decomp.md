<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `decomp.py` 1.0.20, printed from the tool's own help.

| command | what it does |
|---|---|
| [`decompile`](#decompile) | decompile an assembly with ilspycmd into a folder |
| [`keys`](#keys) | every key the game reads: literals, rebindable defaults, button names |
| [`find`](#find) | where a type or member is declared |
| [`callers`](#callers) | where a member is called |
| [`text`](#text) | string literals that hold a text, each with its method |

## decompile

Decompile an assembly with ilspycmd into a folder

<details><summary>Usage and options</summary>

```text
usage: decomp.py decompile [-h] --out OUT dll

positional arguments:
  dll

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## keys

Every key the game reads: literals, rebindable defaults, button names

<details><summary>Usage and options</summary>

```text
usage: decomp.py keys [-h] [--keys KEYS] dir

positional arguments:
  dir

options:
  -h, --help   show this help message and exit
  --keys KEYS  comma-separated KeyCode names to check, e.g. F1,F2,U,Delete,CapsLock
```

</details>

## find

Where a type or member is declared

<details><summary>Usage and options</summary>

```text
usage: decomp.py find [-h] [--max MAX] dir name

positional arguments:
  dir
  name

options:
  -h, --help  show this help message and exit
  --max MAX
```

</details>

## callers

Where a member is called

<details><summary>Usage and options</summary>

```text
usage: decomp.py callers [-h] [--max MAX] dir name

positional arguments:
  dir
  name

options:
  -h, --help  show this help message and exit
  --max MAX
```

</details>

## text

String literals that hold a text, each with its method

<details><summary>Usage and options</summary>

```text
usage: decomp.py text [-h] [--max MAX] dir text

positional arguments:
  dir
  text

options:
  -h, --help  show this help message and exit
  --max MAX
```

</details>
