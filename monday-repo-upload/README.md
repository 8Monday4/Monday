# Hyrum's Smash Ultimate Mod Project

Public working repo for building Hyrum's 69-fighter roster vision as an
Ultimate mod: his kit tweaks (not vanilla moves), 8 skins per fighter with
echoes as skins, only stages for characters/series that stayed, and smarter
CPU AI (true combos, mixups, no platform camping, habit-reading, callouts).

## How we work together
1. Hyrum says what to change.
2. Meta builds/edits the files here, in the exact folder structure the SD card needs.
3. Hyrum downloads the folder/zip and drags it onto the SD card.
4. Boot Smash, test, report what broke or felt wrong.
5. Repeat. One fighter / one change at a time.

## Layout
- `mods/` — ARCropolis mods, one folder per mod, mirroring `sd:/ultimate/mods/`
- `plugins/` — notes + version pins for Skyline plugins (ARCropolis, Smashline 2,
  CSK Collection, One Slot Effects, Training Modpack). Binaries are downloaded
  from their official releases, matched to the Smash version — see `docs/versions.md`.
- `docs/` — inventory, workflow, and version records
- `tools/` — scripts/config generators we write
- `notes/` — design decisions, kit-panel references, test results

## Golden rules
- **Never commit keys, NAND backups, game dumps, or prodinfo.** The `.gitignore`
  blocks the usual filenames, but check before every commit anyway.
- **Version-locked:** plugins must match the Smash version (13.0.4 vs 13.0.5
  builds differ). Do not update Switch firmware or Smash until compatibility
  is checked against `docs/versions.md`.
- Back up the whole SD card before changing anything on it.
- Test vanilla boot after core-stack changes, before adding tweaks.

## Status (Dec 14, 2026)
- RCM jig ordered; borrowing Jordan's SD card (some files present, updates missing).
- Next step: fill in `docs/sd-inventory.md` from Jordan's card before updating anything.
- CPU AI overhaul does not exist as a download — that part is custom Smashline
  work, starting with Ness/Hero/Diddy/Shulk.
- `docs/mod-downloads.md` — official download links for the core stack,
  install order, and SD paths. Other authors' binaries are linked, not
  redistributed in this repo.
