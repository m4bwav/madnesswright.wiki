madnesswright works on its own. These are the plugins it hands work to or takes work from, and why each pair is worth installing together.

## polywright

Repository: https://github.com/m4bwav/polywright

madnesswright-modtools fits models into Project Nexus slots but does not make them. polywright makes the model (it finds, captures, generates or codes one) and hands back FBX. Flow: polywright models a sword, then madnesswright-modtools bundles it. Use both for custom 3D content.

## musicwright

Repository: https://github.com/m4bwav/musicwright

madnesswright-scenes writes a campaign beat chart with a music row; musicwright-game reads that row and builds the cues and loops. Use both when a mod campaign needs its own music.

## fetchwright

Repository: https://github.com/m4bwav/fetchwright

Checking Workshop pages and Steam posts is part of modding work, and fetchwright reads them at a polite pace. Use both when a claim depends on what a Steam page says.

## game-juice

Repository: https://github.com/m4bwav/game-juice

A SceneTools level has no game code for shake or hit-stop. game-juice's juice-apply juices it through the engine's own data objects instead: destructibles, togglables, built-in sound names and a flash on hit, kept cosmetic so fights play the same, with the toggle and counts as named constants in the level generator. Nexus Prominence got shootable glass, lamps and screens this way and shipped to the Workshop on 2026-11-11. Use both when a level looks right but shooting it feels dead.

## ludowright

Repository: https://github.com/m4bwav/ludowright

ludowright finds the wave spike or the dead card; madnesswright edits the MadCard or wave table, and its playtest template checks the fix. Use both when you want design reasons behind mod changes.
