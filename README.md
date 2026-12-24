# Obtainium app backup

`obtainium-export.json` is an Obtainium v2 export. Import it from Obtainium's app import/restore action. The app IDs are temporary placeholders; Obtainium can replace them after resolving the APK package IDs.

## Included sources

Android release sources: 3comp, Peanuts Native, PokeDaisy, PULSE, Mimir, Pokebonk, PKForge, fulldex, Brave, NeoStation, Argosy Launcher, DroidDeck, Moonlight Android, Artemis (the Apollo/Moonlight Noir Android client), and [Recompa](https://recompa.app/) (its Android launcher APK).

## Not importable as Android APK sources

- [Emerald 3DS installation](https://emerald-3ds.com/installation) is Nintendo 3DS homebrew built/downloaded as 3DS files, not an Android APK. The builder also requires your own supported Pokémon Emerald ROM; it is not included here.
- [Apollo](https://github.com/ClassicOldSong/Apollo) is a desktop streaming host/server, not an Android client APK. Its compatible Android client, Artemis, is included above. Standard Moonlight Android is also included.

The repository links let Obtainium look for APKs in each project's GitHub releases. Some projects may have no APK in every release or may require project-specific filtering; adjust those source settings in Obtainium if needed. No APK binaries are copied into this backup.
