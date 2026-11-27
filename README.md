# Game N' Seed Retro

Windows releases of Game N' Seed Retro, an all-in-one launcher for retro and console games with the emulators built in.

## Install

Download `GameNSeed-Retro-Setup-<version>.exe` from the newest release under **Releases** and run it.

## Updates

The app checks this repository's newest release about a minute after it starts and every 6 hours after that. When a
newer version is out, a notice appears and **Settings → App updates** offers **Download** and **Restart and install**.
The download is checked against the SHA-256 in the release's `latest.json` before anything runs.

Installing over an existing copy (by hand or through the app) replaces only the program. Games, saves, settings,
BIOS files and the license stay in `%APPDATA%\Game N' Seed` and `Documents\Game N' Seed Games`.

## What the installer contains

The app and its emulators (open source; their licences are listed in `THIRD-PARTY-NOTICES.txt` in the install
folder). It contains no BIOS files, console keys, firmware or games: add your own from your consoles in
**Settings → Consoles**.

## Publishing a release (maintainers)

1. Raise `version` in `package.json`.
2. `node tools/build-installer.js --public --build`
3. `node tools/release.js --public "What's new"` (writes `latest.json` and prints the command below)
4. `gh release create v<version> dist/public-installer/GameNSeed-Retro-Setup-<version>.exe dist/public-installer/latest.json --repo axsid0810/GameNSeed-Retro --title "Game N' Seed Retro <version>" --notes "What's new"`

Only the public installer goes here: the offline installer carries console files and must not be published.
