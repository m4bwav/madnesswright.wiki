You need **Unity 2019.2.6f1, exactly**, to build levels with the developer's SceneTools project or new models with ModTools. That is the Unity version the game was built with. Another version upgrades the project when it opens, and the bundles it builds will not load in the game. Mods made of cards alone (MadCards) and code mods do not need Unity.

## Do you already have it?

Unity Hub keeps each editor in its own folder. On Windows, look for:

```text
C:\Program Files\Unity\Hub\Editor\2019.2.6f1\Editor\Unity.exe
```

That file exists on the PC that checked this page (2026-12-06). In Unity Hub, the **Installs** tab lists it as `2019.2.6f1`.

## Windows

The editor on the checking PC was installed earlier through these steps; they were not rerun for this page. Written from <https://unity.com/releases/editor/archive>, read 2026-12-06.

1. Install Unity Hub from Unity's official page, <https://unity.com/download>, or with winget:

   ```sh
   winget install --id Unity.UnityHub --exact
   ```

2. Open Unity Hub and sign in with a Unity account (free; create one when asked). A Personal licence is enough.
3. 2019.2.6f1 is too old to appear in the Hub's own list. Go to the download archive, <https://unity.com/releases/editor/archive>, choose **Unity 2019.x**, find **2019.2.6**, and click its **Unity Hub** button (or **Install** on newer archive pages). The Hub opens and starts the install.
4. In the Hub's module list you can leave everything unticked; the Windows build support that comes with the editor is all SceneTools and ModTools use.
5. Wait for the install to finish (several gigabytes).

## macOS and Linux

Not tested. The game runs only on Windows (Proton on Linux and Steam Deck), and the SceneTools steps on this wiki were run on Windows. Unity Hub exists for both (<https://unity.com/download>, read 2026-12-06), and the same archive install works there, but the bundles have only been built and tested on Windows.

## Get SceneTools or ModTools

Both are the developer's Unity projects at <https://github.com/MPN-Modders>. Download the one you need (a zip from its GitHub page, or `git clone`), then in Unity Hub click **Add**, pick the project folder, and check the Hub shows `2019.2.6f1` beside it before you open it. If the Hub offers to change the version, cancel. `python mpn.py where` lists the newest SceneTools and ModTools builds it finds. [Levels with SceneTools](Levels-with-SceneTools) continues from there.

## If something goes wrong

- The Hub offers to upgrade the project: cancel, and pick 2019.2.6f1 as the editor version for that project in the Hub. An upgraded project builds bundles the game cannot load.
- A model or scene does not load in the game: check it was built with 2019.2.6f1 (`mods.log`, see [Troubleshooting](Troubleshooting)).
