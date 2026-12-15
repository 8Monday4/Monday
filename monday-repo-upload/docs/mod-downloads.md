# Mod downloads — official links, install order, SD paths

Checked Dec 14, 2026. **Why links instead of files in this repo:** these are
other authors' work. Downloading from their official page gets you the current
build matched to your Smash version, their install notes, and updates — and it
keeps this public repo from redistributing binaries we don't own. Our own
scripts, configs, and docs live here; big binaries stay on the SD card / PC.

## ⚠️ Version-lock first
Smash Ultimate is now **13.0.5**. Plugins are version-locked: e.g. ARCropolis
4.0.9+ and Smashline 1.6.7+/2.0 only run on 13.0.5, older builds only on
13.0.4. **Before downloading anything:** inventory Jordan's SD card
(`docs/sd-inventory.md`) — Smash version, Switch firmware, Atmosphere/Hekate
versions, existing plugins. Do not mix 13.0.4 and 13.0.5 plugins. Do not update
firmware/Smash until compatibility is checked. Back up the whole card first.
Record every version you install in `docs/versions.md`.

Smash title ID: `01006A800016E000`
Plugins folder: `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/`
ARCropolis mods folder: `sd:/ultimate/mods/<one folder per mod>/`

## Install order
1. Back up SD card. Fill in `docs/sd-inventory.md`.
2. Hekate → Atmosphere (matched to firmware). Test CFW boot.
3. Skyline (exefs) → ARCropolis. Test vanilla Smash boot, ARCropolis version
   text on title screen.
4. Smashline 2 → CSK Collection → One Slot Effects. Test boot again.
5. Training Modpack. Test in Training Mode.
6. ONE base overhaul at most (HDR *or* WuBor *or* Ultimate S — never stack),
   or skip overhaul and go straight to Hyrum's tweaks. Test.
7. Skins / mechanics mods, one at a time. Log results in `notes/test-log.md`.
8. Clone Engine last (youngest, buggiest) when adding newcomers.

## Core stack

| Piece | What it does | Official download | SD path |
|---|---|---|---|
| Hekate | Bootloader (RCM payload + Nyx GUI) | https://github.com/CTCaer/Hekate/releases | `bootloader/` folder → SD root; payload `.bin` for injector |
| Atmosphere | Custom firmware | https://github.com/Atmosphere-NX/Atmosphere/releases | zip contents → SD root (`atmosphere/`, etc.) |
| Skyline | Plugin loader for Smash | https://github.com/skyline-dev/skyline/releases | `exefs/` → `sd:/atmosphere/contents/01006A800016E000/` (next to `romfs/`) |
| ARCropolis | Mod framework/manager; costume slots past 8 (up to 255) | https://github.com/Raytwo/ARCropolis/releases | release zip → SD root; mods go in `sd:/ultimate/mods/` |
| Smashline 2 | Moveset scripting — Hyrum's kit tweaks | https://github.com/HDR-Development/smashline/releases | plugin `.nro` → plugins folder above |
| CSK Collection | Unshare slots (unique UI/voice/animations per slot), stage cloning, flags | https://gamebanana.com/mods/499008 (docs: https://coolsonickirby.github.io/Smash-Ultimate-Documentation/The%20CSK%20Collection/What%20is%20the%20CSK%20Collection/) | per its GameBanana page (plugin + mod folders) |
| One Slot Effects | Per-costume effects (echoes-as-skins look right) | https://gamebanana.com/mods/549058 | plugin `.nro` → plugins folder above |
| Ultimate Training Modpack | Hitbox/frame display, save states, CPU mash/defensive settings — how we test tweaks | https://github.com/jugeeya/UltimateTrainingModpack/releases | release zip per its README (Skyline plugin) |
| Clone Engine | Real slotted newcomers copied from a base fighter (21 newcomers!) | https://github.com/PropaSmike/ssbu_dionysus/releases | per its release notes; `Clone Engine Modes` folder → `sd:/ultimate/mods/` |

Notes:
- CSK docs list latest as 6.0.0 (13.0.5) at check time; GameBanana page is the
  download source — grab the build matching your Smash version.
- One Slot Effects GameBanana page was the 13.0.4-era build in sources
  checked; verify a 13.0.5 build on the page before installing on 13.0.5.
- Clone Engine is young (released Aug 15, 2026) with known crash bugs
  (e.g. Villager/Isabelle pocket vs clone). Install last, test hard.
- Watch for old bundled `exefs/` folders inside other mods — copying one
  downgrades Skyline. Skip it.

## Base overhauls — pick at most ONE, mainly as reference
| Overhaul | Flavor | Official download |
|---|---|---|
| HewDraw Remix (HDR) | Melee/Project M feel, menus, stage striking | Stable: https://github.com/HDR-Development/HDR-Releases/releases — dev/pre-releases: https://github.com/HDR-Development/HewDraw-Remix/releases |
| WuBor Patch | Half overhaul / half balance, buffs weak fighters, Yu Narukami over Lucina | https://gamebanana.com/mods/38893 |
| Ultimate S | Decloned echoes, wavedash/DACUS, added fighters; v5.1.0 updated for 13.0.5 + Smashline 2.0 | https://github.com/chrispo-git/ult-s/releases |

These change kits/physics — Hyrum's panels win where they conflict. Study
their open-source Smashline code for mechanics instead of stacking them.

## Easy skins / mechanics for Hyrum's mains
Skins are version-safe (no plugin code) unless noted. Install: unzip into
`sd:/ultimate/mods/<mod folder>/`, check slot (c00–c07, or added slots via
ARCropolis/CSK for his 8-skins plan). Verify UI/portraits included.

- **Pajama Ness** (Project M style, Cracked Bat, c04–c07): https://gamebanana.com/mods/430603
- **Ness/Lucas SMAAAASH Effects** (EarthBound SMAAAASH on charged FSmash; has a plugin — version-check it): https://gamebanana.com/mods/556583
- **EarthBound SFX for Ness** (sound mod): https://gamebanana.com/sounds/62505
- **SSBU Ness Collection** (browse for his 8 Ness skins in one place): https://gamebanana.com/collections/5478
- **XC3 Shulk** (Xenoblade 3 look, c06; young variant included): https://gamebanana.com/mods/475349
- **Crimson Striker Shulk** (recolor + Monado II, c02, UI included): https://gamebanana.com/mods/175116
- **Slot Addition Guide** (how extra costume slots work — core to 8 skins/echoes-as-skins): https://gamebanana.com/tuts/15461

Hero/Diddy: no single verified pick yet — browse GameBanana SSBU Skins filtered
to Hero / Diddy Kong together and log chosen links here before downloading.
Rule for every skin: official-art look preferred, full UI, one-slot effects
where effects change, credit the author in `notes/test-log.md`.

## CPU AI gap (honest)
No download gives CPUs true combos, mixups, anti-platform-camping,
habit-reading, or callouts. Training Modpack only controls CPU reactions in
Training. That part is custom Smashline work, starting with
Ness/Hero/Diddy/Shulk — see `docs/mod-stack.md`.
