# Ultimate Mod Stack — for Hyrum's roster vision
Dec 14 2026. RCM jig ordered, borrowing Jordan's SD card, some files present, updates missing. Do NOT update Switch firmware / Smash version until compatibility checked — ARCropolis is version-locked (13.0.4 vs 13.0.5 builds differ).

## Core (required)
- Atmosphere + Hekate (CFW/bootloader)
- Skyline (plugin loader, subsdk + main.npdm in Smash title dir 01006A800016E000)
- ARCropolis (mod framework/manager, sd:/ultimate/mods/)
- Smashline 2 (moveset scripting — kit tweaks)
- nro-hook-plugin, param_config, arc-network
- CSK Collection, One Slot Effects, Extra Slot FX Fix (extra skins/slots — his 8 skins, echoes as skins)

## Base overhaul options (pick one, don't stack)
- HewDraw Remix (HDR): massive gameplay overhaul, menus, stages, music — closest to Project M for Ultimate. Study its kit changes vs Hyrum's panels; use as base or reference.
- WuBor Patch: balance/gameplay collection, lighter touch.

## For his specific vision
- Kit tweaks: Smashline 2 scripts per fighter (Ness PSI Rockin etc.)
- Skins/echoes-as-skins: CSK + One Slot Effects, extra costume slots
- Roster cuts: hide/remove CSS slots via param/UI mods; new fighters = replace existing slots (true new slots limited)
- Stages: only stages for series/characters that stayed (pending Hyrum confirm), stage mods via ARCropolis
- Rulesets/menus: HDR custom menus as reference
- ZSS hidden start: Smashline/param research needed

## When SD card arrives
1. Inventory files/versions, Smash version, firmware
2. Backup SD + NAND/keys if not done
3. Update Atmosphere/Hekate/Skyline/ARCropolis matched to Smash version
4. Install core stack, test vanilla boot, then HDR or WuBor, then his tweaks one fighter at a time

## CPU AI (Hyrum Dec 14)
- Want CPU to actually know combos beyond bread-and-butters: true combo routes per fighter, DI mixups, recovery, punish game.
- Look for: HDR CPU improvements, dedicated CPU AI / amiibo-style training mods, per-fighter AI scripts in Smashline.
- For his tweaked kits, AI must learn new moves (e.g. Ness PSI Rockin routes) — custom AI per reworked fighter.
- CPU flaws to fix: no mixups (predictable approaches/recovery/ledge), camps on platforms instead of engaging. Want varied options, platform pressure, anti-camp behavior.
- CPU bad at predicting/reading player habits; want adaptation: track repeated options and punish them.
- CPU callouts to keep opponent honest: punish unsafe habits, respect options, condition then exploit.

## Skins & new mechanics to research
- Skins: exactly 8 per fighter, real official art where possible, echoes as skins, extra slots via CSK/One Slot, UI portraits/stock icons/victory themes per slot.
- New mechanics (last 5-10 years, from fighters' own games): Shulk Arts, Hero Tension/Command, Ness PSI, ZSS hidden start, plus roster panel mechanics per fighter.
- Also: stage list (only stayed series?), music, announcer, CSS order = roster order, balance patch process, training mode tools, replay fixes, online/parsec-style play, amiibo AI training.
- Sources: GameBanana main; also GitHub (ARCropolis/HDR/Skyline), HDR site, Smashboards/Discord modding servers.

## Researched Dec 14, 2026 (verified vs gap)
Current game version is 13.0.5 (Sept 1, 2026). Plugins are version-locked: e.g. Smashline plugin builds state "ONLY runs on SSBU 13.0.5", ARCropolis 4.0.9+ added 13.0.5 support (4.1.1 current in bundles), and the updated CSK Collection plugin for 13.0.5 was circulating via the Smash Ultimate Modding Discord (per GameBanana Mega Man X page, Nov 19 2026). So first job on Jordan's card: read Smash version + firmware, then match every plugin to that version. Do not mix 13.0.4 and 13.0.5 plugins.

### Already out there, useful for his vision
- **Clone Engine (PropaSmike, released Aug 15, 2026; repo ssbu_dionysus)** — adds slotted fighters copied from a base fighter instead of replacing alt costumes. This is the big one for his 21 newcomers: de facto new CSS fighters are now possible, not just costume-slot tricks. Still young/buggy (Dec 12, 2026 issue: Villager/Isabelle pocketing another fighter's projectile crashes with a clone in player slot 1 on 13.0.5).
- **ARCropolis slot addition** — costume count past 8, theoretically up to 255 per fighter (since ARC 3.6.0, stabilized 3.8.0). GameBanana Slot Addition Guide: https://gamebanana.com/tuts/15461 — edit ui_chara_db color_num + config.json; CSK website generates config.jsons. Note Inkling caps at c10.
- **CSK Collection + One Slot Effects** — "unshare" costume slots: unique UI, names, SFX/voice, animations, Classic routes per slot; Smashline 2 gives per-slot custom code/frame data. As of late 2025 CSK also supports **stage cloning** (add stages like Melee/Brawl) — relevant to his "only stages of characters that stayed" list.
- **Ultimate Training Modpack (jugeeya)** — v7.1.1, updated Sept 14, 2026. Hitbox/grabbox visualization, frame advantage display, save states, input recording/display, CPU mash + defensive settings (what CPU does out of hitstun/shieldstun, ledge options, throw/pummel delay). This is how we test his kit tweaks' hitboxes/frame data for real.
- **Base overhauls to study, pick at most one:** HDR (Melee/Project M feel: wavedash, ledge hogging, parry, stage striking, redone CSS/SSS/menus); WuBor Patch (half overhaul/half balance, buffs weak fighters; replaces Lucina with Yu Narukami — GameBanana mods/38893); Ultimate S (v5.1.0 Nov 17, 2026, updated to 13.0.5 + Smashline 2 v2.0; declones echoes, edge cancel/DACUS/wavedash, added Toad/Rayman/Bomberman/Masked Man/Sandbag/Peppy/Funky Kong/Bandana Waddle Dee as new fighters in 5.0). All three are Smashline-powered and open source — reference code for his mechanics.

### The gap: CPU AI
No dedicated CPU-AI overhaul found on GameBanana/GitHub as of Dec 14, 2026 — nothing that gives CPUs true combo routes, mixups, anti-platform-camp behavior, habit-reading, or callouts. Training Modpack controls CPU reactions in training only; it does not make a Vs CPU smarter. HDR/Ultimate S change movesets/physics, not CPU brains. So his CPU wishlist (combos beyond bread-and-butters, mixups, no platform camping, prediction/habit punishment, callouts to keep opponent honest, AI that uses his tweaked kits) is custom work: per-fighter AI scripts via Smashline, starting with his mains. That's a build-it-ourselves item, not a download.

### Inventory checklist for Jordan's SD card
1. Smash version (13.0.4 or 13.0.5?) + Switch firmware + Atmosphere/Hekate versions — before changing anything.
2. Which plugins are in atmosphere/contents/01006A800016E000/romfs/skyline/plugins (ARCropolis, Smashline, CSK, One Slot, Training Modpack) and their versions.
3. What's in sd:/ultimate/mods/ already; back the whole card up before updating.
4. Then update in order: Atmosphere/Hekate → Skyline → ARCropolis → Smashline/CSK matched to game version → test vanilla boot → add Training Modpack → test → then overhaul or his tweaks, one fighter at a time.
