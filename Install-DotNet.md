Code mods (Harmony assemblies) need two things: the **.NET SDK**, to build a `net48` assembly, and a **decompiler** such as `ilspycmd`, to read the game's own code so a patch targets the right method. Card mods and levels need neither.

## Do you already have them?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter) and run:

```sh
dotnet --version
ilspycmd --version
```

On the PC that checked this page, on 2026-12-06:

```text
10.0.401
ilspycmd: 11.1.0.9782
```

A current SDK builds `net48` projects against the game's own files, as the [Director](https://github.com/m4bwav/mpn-director) project does (its `GameManaged` property points at the game's `Managed` folder). `'dotnet' is not recognized` or `command not found` means install it below.

## Windows

1. Install the .NET SDK from Microsoft's page, <https://dotnet.microsoft.com/download>: click the newest **.NET SDK** for Windows x64 and run the installer. Or with winget:

   ```sh
   winget install --id Microsoft.DotNet.SDK.10 --exact
   ```

2. Open a new terminal, then install the decompiler as a .NET tool:

   ```sh
   dotnet tool install --global ilspycmd
   ```

3. Open a new terminal again and run the two check commands above.

## macOS and Linux

Not tested; written from <https://learn.microsoft.com/dotnet/core/install/>, read 2026-12-06. The game's code is Windows-only, but the SDK and `ilspycmd` run on both: install the SDK from the same download page (or your package manager), then run step 2.

## Point it at the game

The game's code is in `Assembly-CSharp.dll` under the game's `Madness Project Nexus_Data/Managed` folder; `python mpn.py where` prints the install path. [Assets and Harmony](Assets-and-Harmony) shows the decompile and build steps.

## If something goes wrong

- `ilspycmd` not found right after installing: .NET tools live in `~/.dotnet/tools`; open a new terminal so it is on the PATH.
- A build error about missing references: the project cannot find the game's `Managed` folder. Director's project reads it from `MPN_MANAGED` or `-p:GameManaged=...`.
