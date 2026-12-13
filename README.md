<div align="center">

<img src="docs/icon.svg" alt="Witcher 3 Remastered Mod List" width="76" height="76">

# Witcher 3 Remastered Mod List

**Curated PC mod list for The Witcher 3: Wild Hunt — Remastered (Patch 5.01): bug fixes, restored scenes, new quests, character details, and lighting.**

[![Patch](https://img.shields.io/badge/Patch-5.01%20GOG%20DX12-b45309)](#start-here)
[![Mods](https://img.shields.io/badge/Installed%20Mods-33%20(27%20Manual%20%2B%206%20In--Game)-1f2937)](#manual-installations)
[![Status](https://img.shields.io/badge/Status-Files%20Verified%20%2F%20Playtest%20Draft-ca8a04)](#fixes-and-checks)

[Start Here](#start-here) · [Manual Mods](#manual-installations) · [In-Game Mods](#in-game-installations) · [Removed Mods](#removed-mods) · [Fixes & Checks](#fixes-and-checks) · [Setup Docs](docs/setup.md)

*Exact archive versions, SHA-256 verified file trees, `mods.settings` priorities, and compatibility fixes.*

</div>

---

<details>
<summary><strong>Snapshot &amp; Update History (October 4–24, 2026)</strong></summary>

**Snapshot: October 4, 2026.** GOG installation; DirectX 12 executable version `5.0.0.1044392`.
**Addition: October 6, 2026.** VAXIS's ULTRA Plus Blood Physics standard 1.2 was verified against the installed files.
**Removal: October 7, 2026.** Complete Animations Redux was removed after its item handling was found to corrupt the inventory; see [Removed mods](#removed-mods).
**Update: October 7, 2026.** Dynamic Appearances Project was upgraded from BiA-compatible 2.1.1 to 3.0b Remastered; see the [upgrade note](docs/setup.md#upgrading-dynamic-appearances-project-to-30b).
**Fix: October 7, 2026.** Dynamic Appearances Project needs priority over Brothers In Arms in `mods.settings`; otherwise Keira Metz stays nude after her bath in Wandering in the Dark. See the [priority note](docs/setup.md#brothers-in-arms-priority).
**Game patch: October 8, 2026.** GOG updated the DirectX 12 executable to `5.0.0.1048522` and changed 19 base scripts, including `inventoryComponent.ws`.
**Update: October 10, 2026.** Four mods were updated: Brothers In Arms 4.0.4, Sharedutils 4.1, Light Rewrite 0.19.1, and VAXIS's Blood Physics 1.4. Every installation matches its archive file for file. Brothers In Arms 4.0.4 fixed a crash when reading the *Lands of North Velen* book on the patched executable; see the [Brothers In Arms update note](docs/setup.md#updating-brothers-in-arms-to-404). PT Optimization stays on 2.0; its 2.1 release is a BETA. See [available updates](docs/setup.md#available-updates).
**Addition: October 11, 2026.** Fixed and Slimmer Griffin Armor 1.5 was added and verified file for file against its archive. It slims the Griffin breastplate. It has not been launched in game yet; see the [setup note](docs/setup.md#fixed-and-slimmer-griffin-armor).
**Addition: October 11, 2026 (evening).** Griffin Armour (On The Path) Final and its SGA T5 for On The Path patch 1.5 were added next to Fixed and Slimmer Griffin Armor and verified file for file against their archives. The three Griffin mods have explicit `mods.settings` priorities 41-43; see the [Griffin armor note](docs/setup.md#griffin-armor-retexture-slim-mesh-and-t5-patch). Not yet checked in game.
**Addition: October 11, 2026 (night).** Three mods were added and verified file for file against their archives: The Living Continent 1.4 (seasons, sky, and weather; **requires ReShade 6.8+ with full add-on support**), Deaths Reworked 2.70, and Blood And Steel 3.02. ReShade 6.8.0 with add-on support is installed as a requirement. The Living Continent was confirmed working in game; the two combat mods have not been tested yet. See the [notes for these mods](docs/setup.md#the-living-continent-and-reshade).
**Addition: October 15, 2026.** Three manual mods were added: Gwent Redux (Remastered port) release 20 in its BiA edition, its optional Animated Gwent Cards add-on release 4, and ModjiggleRR MED release 1. Every installation matches its archive file for file. Animated Gwent Cards must load above Gwent Redux, so `mods.settings` now gives it `Priority=97`. See the [Gwent Redux notes](docs/setup.md#gwent-redux-and-animated-gwent-cards) and the [ModjiggleRR notes](docs/setup.md#modjigglerr).
**Update: October 15, 2026.** Four mods were updated: Light Rewrite 0.23.0, VAXIS's Blood Physics 1.5, The Living Continent 1.5, and PT Optimization 2.1 FINAL (Nexus release 7), which moves its settings to Options → Mods. Every installation matches its archive file for file, with no leftovers. The record had missed that the PT Optimization 2.1 BETA was installed on October 11; see the [PT Optimization notes](docs/setup.md#path-tracing-and-ray-tracing-optimization). A file check also found overlaps between The Living Continent and Brothers In Arms, and between Deaths Reworked and VAXIS's Blood Physics; see the [notes for these mods](docs/setup.md#the-living-continent-and-reshade).
**Addition: October 15, 2026.** Map Remastered 2.4.1 was added and verified file for file against its archive. Restored High Quality Weather Icons and Moon Phases was installed the same day and removed again, because Map Remastered replaces the same minimap file; see [Removed mods](#removed-mods).
**Priorities: October 15, 2026.** `mods.settings` was renumbered so Dynamic Appearances Project (95) and Brothers In Arms (96) keep their character files against the nude mods below them; see [Recorded priorities](docs/setup.md#recorded-priorities).
**Addition: October 15, 2026.** PaulR0013's [Nudes Collection](https://www.nexusmods.com/witcher3/mods/5436) Ultimate Edition 4.2.1.F (adult) replaced two older nude mods, `modShouldBeNude` and `modAllNudeBushy`. It loads below Dynamic Appearances Project and Brothers In Arms (`Priority=98`), so the main characters they define keep their looks; see the [Nudes Collection note](docs/setup.md#nudes-collection-ultimate-edition).
**Checked at launch: October 15, 2026.** PT Optimization 2.1 FINAL and The Living Continent 1.5 both loaded without errors.
**Addition: October 15, 2026.** Two body texture mods recommended by the Nudes Collection were added and verified file for file against their archives: [The Elder Bush](https://www.nexusmods.com/witcher3/mods/3433) (`modACiriPube`, Ciri) and [Humans of the Continent](https://www.nexusmods.com/witcher3/mods/5710) B3. Females of the Continent – Bushy Option. See the [body texture note](docs/setup.md#body-textures-the-elder-bush-and-females-of-the-continent).
**Addition: October 15, 2026.** [New Hairstyles and Beards For Geralt](https://www.nexusmods.com/witcher3/mods/4400) 4.0 was added and verified file for file against its archive. It loads above Brothers In Arms (`Priority=94`) so its Skellige barber scenes win; see the [hairstyles note](docs/setup.md#new-hairstyles-and-beards-for-geralt).
**Swap: October 15, 2026.** The Nudes Collection Ultimate Edition was replaced by its "Should Be Nude" file (`modShouldBeNude`, same `Priority=98`). The Ultimate Edition also undresses about 47 everyday community women, such as `novigrad_citizen_woman`, so ordinary townswomen walked the streets of Novigrad nude. Should Be Nude only covers characters who are nude in their scene: brothels, bathhouses, succubi, quest NPCs, and Ciri in the sauna. The installed files match the Nexus archive **B01. Should Be Nude 3.8.F** (`B01. Should Be Nude-5436-3-8-F-1642435997.7z`) file for file by SHA-256. See [Removed mods](#removed-mods).
**Addition: October 17, 2026.** Two script mods were added and verified file for file against their Nexus archives: [Better Torches Next-Gen (and Remastered)](https://www.nexusmods.com/witcher3/mods/7186) 5.1.0 (ride, cast signs, block, parry, heavy attack, sail, and climb ladders while holding a torch) and [No Indignant NPCs](https://www.nexusmods.com/witcher3/mods/3190) 2.4 (bumped villagers no longer scream, stumble, or complain). No other installed mod replaces their scripts, and both copies are based on the patched game scripts. Not yet tested in game; see the [notes for these mods](docs/setup.md#better-torches-and-no-indignant-npcs).
**Crashes: October 17-18, 2026.** The game crashed three times in Novigrad on a worker thread that updates the objects attached to characters. PT Optimization's **CPU: fast bone reads** option looked like the cause after the first two crashes, but the third happened with it off. The cause is not found yet; see the [crash analysis and next tests](docs/novigrad-worker-thread-crashes.md).
**Update: October 20, 2026.** Eight mods were updated, and every installation matches its archive file for file: Brothers In Arms 4.1.1, Dynamic Appearances Project 3.0.2, Light Rewrite 0.25.1, PT Optimization 2.2, The Living Continent 1.6 (*The Hunt*, now with two DLC folders), Deaths Reworked 2.73, Map Remastered 2.4.2, and No Indignant NPCs 3.2 (reworked with a settings menu). Map Remastered and No Indignant NPCs had been extracted over their old releases; three leftover scripts were moved to the Recycle Bin, so replace those folders instead of extracting over them. PT Optimization 2.2 loaded at the next launch. The game also updated Hoods to 3.7, Corvo Bianco to 5.01, and The Spider and The Wolf to 1.2.3 through mod.io, and renumbered the mod.io priorities. See [available updates](docs/setup.md#available-updates).
**Incident: October 20, 2026.** With drive C: full, those three mod.io updates could not be unpacked, and the game switched the three mods off. A save loaded in that state lost most of Geralt's inventory and his body. Nothing was saved; after space was freed, the updates installed, the three mods were enabled again, and the October 19 save loaded with its full inventory. Keep at least 5 GB free on C:, and after an in-game update restart the game and check the **Mods** menu before loading a save. See [mod.io updates on a full drive](docs/modio-update-missing-items.md).
**Update: October 24, 2026.** Light Rewrite 0.26.2, Deaths Reworked 2.75, and The Living Continent 1.7 were updated, and [The Living Continent - The Hunt](https://www.nexusmods.com/witcher3/mods/14718) 1.0 was added: since 1.7 the hunting is a mod of its own. Every installation matches its archive file for file; a leftover 2.73 `en.w3strings` of Deaths Reworked was moved to the Recycle Bin. Installed alone over 1.6, The Living Continent 1.7 failed to compile its compendium shader against 1.6's leftover codex files; The Hunt replaces them, and the next launch was clean. See the [notes for both](docs/setup.md#the-living-continent-and-reshade). The mod menus now have more options than the game can show in total, so some mod pages may not open.
**Text repair confirmed: October 24, 2026.** A Witcher Can Hide Another's English text conversion from version `163` to `164` fixes the unreadable noticeboard text. The player's follow-up screenshot shows the title and body correctly. All 755 strings were preserved, and the converted file is installed. The mod remains enabled with its earlier script repairs. Full quest compatibility with Remastered remains unverified. See the [diagnosis and conversion](docs/a-witcher-can-hide-another.md#3-convert-the-english-text-for-remastered).

**Addition: October 24, 2026.** [No Loading Screen Narrations](https://www.nexusmods.com/witcher3/mods/13280) (release 2, `modMuteLoadingNarrations`) was added and verified file for file against its archive. It replaces the narrated storybook recap videos shown while loading a save with a silent clip. Not yet tested in game; see the [note](docs/setup.md#no-loading-screen-narrations).

**Addition: October 24, 2026.** [W3LoadFix](https://www.nexusmods.com/witcher3/mods/13881) 1.0.8 was added and verified file for file against its archive. Its log shows every feature active on game build `0x6AC555A3`; the first save load took 10.3 s and a world change 7.2 s. See the [note](docs/setup.md#w3loadfix).

</details>

---

There are **33 installed mods: twenty-seven manual installations and six enabled in-game installations**, including Sharedutils as a dependency. ReShade is installed as a requirement of The Living Continent and is not counted as a mod.

**Review status:** the installed files and settings have been checked.
The A Witcher Can Hide Another repair is documented below, but the complete combination has not passed an end-to-end gameplay test.
The list remains a recommendation draft while those checks are pending.

## Start here

1. Read the [installation and compatibility notes](docs/setup.md).
2. Install the correct **Remastered** releases and their dependencies.
3. Use the recorded installation channel for each mod.
4. Apply the [A Witcher Can Hide Another repair](docs/a-witcher-can-hide-another.md) if its scripts still contain the old code.
5. Check the result on a separate save before continuing a playthrough.

The repository contains links, instructions, and small local patches. Download each mod from its author.

## Manual installations

The version column identifies the locally matched download where available.
Some internal `info.json` labels differ from the release number; see [version evidence](docs/setup.md#versions-and-inventory-evidence).

| Mod / Nexus link | Installed release | What it adds | Setup note |
| --- | --- | --- | --- |
| [Brothers In Arms — Ultimate Edition](https://www.nexusmods.com/witcher3/mods/11260) | Remastered 4.1.1 | Bug fixes and restored dialogue, quests, and other content. | Install Sharedutils; retain the mod, DLC, and menu files. Read the author's new installation instructions. Use 4.0.4 or later with the October 8 game patch; see the [update note](docs/setup.md#updating-brothers-in-arms-to-404). |
| [Sharedutils — All In One](https://www.nexusmods.com/witcher3/mods/12997) | 4.1 | Shared functions required by other mods, including Brothers In Arms. | Keep `modzzz_sharedutils` and `dlcsharedutils`. |
| [Dynamic Appearances Project](https://www.nexusmods.com/witcher3/mods/9219) | BiA-compatible 3.0.2 | Character appearances that change with story progress. | Use the BiA-compatible Remastered main file. When upgrading from 2.x, delete the old mod folder first. Give it priority over Brothers In Arms in `mods.settings`; see the [priority note](docs/setup.md#brothers-in-arms-priority). |
| [Light Rewrite](https://www.nexusmods.com/witcher3/mods/12144) | 0.26.2 | Changes to local lights, including candles and torches. | Install all supplied folders; inspect the in-game mod settings. |
| [A Proper Send-off](https://www.nexusmods.com/witcher3/mods/10881) | PL Remaster 1.21 | A voiced quest with Dandelion and Zoltan during Final Preparations. | Polish Remaster variant; installed as `moddandelionsballad`. Mind its quest window. |
| [A Witcher Can Hide Another](https://www.nexusmods.com/witcher3/mods/9453) | 1.1.1 script baseline + local fixes | A voiced questline with a new location and playable character. | **Noticeboard text fix confirmed in game.** The converted English file is installed. See the [script repairs and English text conversion](docs/a-witcher-can-hide-another.md). Full quest compatibility with Remastered remains unverified. |
| [Path Tracing and Ray Tracing Optimization](https://www.nexusmods.com/witcher3/mods/13025) | Nexus release 8 / PT Optimization 2.2 | Rendering controls for light bounces, shadows, and caustics. | Installs under `bin` plus a strings-only `mods/modPTOptimization`; settings are in Options → Mods. Replace all files when updating. 2.2 fixes a stutter after full-screen menus with DLSS Frame Generation. Another `xinput9_1_0.dll` mod can conflict. |
| [VAXIS's ULTRA Plus Blood Physics](https://www.nexusmods.com/witcher3/mods/13506) | 1.5 | Physics-based blood spray and wall drips, according to the author. | Keep `mods/modULTRAplussVaxisBlood` and its menu file; tagged Remastered Compatible on Nexus. Gameplay compatibility remains unverified. |
| [Fixed and Slimmer Griffin Armor](https://www.nexusmods.com/witcher3/mods/5631) | 1.5 (main file) | Slims the Griffin breastplate by reducing its curvature, plus smaller fixes. | Priority 42. Part of the three-mod Griffin setup; see the [Griffin armor note](docs/setup.md#griffin-armor-retexture-slim-mesh-and-t5-patch). Not yet checked in game. |
| [Griffin Armour (On The Path) Update](https://www.nexusmods.com/witcher3/mods/3251) | Final (June 2020 file) | Retextures the Griffin armor tiers up to the Grandmaster tier. | Priority 41. Retexture only; it does not change the shape. |
| [SGA T5 for On The Path](https://www.nexusmods.com/witcher3/mods/5631?tab=files) | 1.5 (optional file of Slimmer Griffin Armor) | Matches the slim Grandmaster Griffin chainmail to OTP's textures. | Priority 43, the highest of the three, as the author requires. |
| [The Living Continent - Seasons - Sky - Weather](https://www.nexusmods.com/witcher3/mods/13650) | 1.7 | Four seasons with snow and icicles, a real night sky with a detailed moon, daytime halos, and living weather. | **Requires [ReShade](https://reshade.me) 6.8+ with full add-on support** for `bin/x64_dx12/witcher3.exe`; no effects needed. Copy `bin` and `Mods`; the W3 Mod Manager copies only `Mods`. When updating from 1.6, also install The Hunt or delete 1.6's hunting files; see the [update note](docs/setup.md#the-living-continent-and-reshade). 1.7 loaded at launch without errors. Brothers In Arms overrides 14 of its NPC files. |
| [The Living Continent - The Hunt](https://www.nexusmods.com/witcher3/mods/14718) | 1.0 | Hunting with a bow, wounds and blood trails, skinning, 21 new and 10 legendary animals, and the Huntsman's Compendium. Split off from The Living Continent in 1.7. | Copy `bin`, `dlc`, and `Mods`; no ReShade needed. The bow is given once per save; smiths and quartermasters sell more. See the [notes](docs/setup.md#the-living-continent---the-hunt). |
| [Deaths Reworked - Wounds and Brutality](https://www.nexusmods.com/witcher3/mods/11964) | 2.75 (Next Gen main file) | 60+ human death animations, wounds, dismemberment, heavier ragdolls, and new monster deaths. | Remove older versions first; 2.75 dropped a file that older releases had. The author expects conflicts with other death, ragdoll, finisher, wound, or damage mods. Shares four ragdoll files with VAXIS's Blood Physics. Not yet tested in game. |
| [Blood And Steel](https://www.nexusmods.com/witcher3/mods/9674) | 3.02 (Remastered file) | Combat animations, targeting, and new dodges while holding block. | Copy `mods` and `dlc`; `bin` adds an optional settings menu. Conflicts with mods that change attack animations. Not yet tested in game. |
| [Gwent Redux BiA Compatible (Remastered)](https://www.nexusmods.com/witcher3/mods/13403) | Gwent Redux (Remastered 5.X Port) release 20, BiA edition | Remastered port of Gwent Redux: new cards, leaders, decks, and Gwent options in the Mods menu. | Use the BiA main file only with Brothers In Arms installed; take exactly one of the four main files. Keep `modGwentReduxConfig.xml`. |
| [Gwent Redux Animated Gwent Cards](https://www.nexusmods.com/witcher3/mods/13403?tab=files) | Optional file, release 4 | Animated cards for Geralt, Ciri, Triss, Yennefer, and the base leaders Emhyr, Eredin, Foltest, and Francesca. | Optional file on the Gwent Redux page; original animations by EthanBlackBT. **Load order above Gwent Redux** (`Priority=97` against 99); see the [load-order note](docs/setup.md#animated-gwent-cards-load-order). Remove the old Animated Gwent Cards mod first. |
| [ModjiggleRR](https://www.nexusmods.com/witcher3/mods/13695) | MED variant, release 1 | Stronger breast physics on characters that already have physics (`info.json`: Jiggle Physics Adjustments Medium 1.1). | Adult content. Install one variant only. Brothers In Arms and Dynamic Appearances Project override some of its body files; see the [ModjiggleRR notes](docs/setup.md#modjigglerr). |
| [Nudes Collection – Should Be Nude](https://www.nexusmods.com/witcher3/mods/5436) | B01. Should Be Nude 3.8.F (January 17, 2022) | Nudity for about 50 characters who are nude in their scenes: brothel workers, bathhouse women, succubi, quest NPCs, and Ciri in the Skellige sauna. Everyday townsfolk keep their clothes. | Adult content. Installed as `mods/modShouldBeNude`; all 3 files match the Nexus archive by SHA-256. `Priority=98`, below Dynamic Appearances Project and Brothers In Arms. |
| [The Elder Bush](https://www.nexusmods.com/witcher3/mods/3433) (Ciri Pube) | 1 (files dated October 2018) | White pubic hair on Ciri's body texture. | Adult content. Installed as `mods/modACiriPube`, `Priority=8`, so it wins Ciri's body texture over Females of the Continent. Pre-Next-Gen texture. |
| [Humans of the Continent](https://www.nexusmods.com/witcher3/mods/5710) – B3. Females of the Continent, Bushy Option | 1.0 (files dated May 2021) | 4K female body textures with pubic hair for generic and named women. | Adult content. Installed as `mods/modHC4K02FemalesVanillaBushy` (1.3 GB), `Priority=99`, below the Nudes Collection. Pre-Next-Gen texture. |
| [New Hairstyles and Beards For Geralt](https://www.nexusmods.com/witcher3/mods/4400) | 4.0 (main file, October 14, 2026) | New hairstyles and beards for Geralt at barbers, some with HairWorks versions. | Installed as `mods/modNewHairstylesAndBeards`. `Priority=94`, above Brothers In Arms, which replaces the same Skellige barber scenes. 4.0 replaces the separate BiA edition of earlier releases. |
| [Map Remastered](https://www.nexusmods.com/witcher3/mods/13347) | Map and Icons Remastered 2.4.2 | Redrawn regional and world maps and region emblems, with the game's original map and minimap icons. | Installed as `mods/modmapredraw`. Replace the whole folder when updating. Replaces the world map and minimap Flash files; no other installed mod replaces them. See the [Map Remastered note](docs/setup.md#map-remastered). |
| [Better Torches Next-Gen (and Remastered)](https://www.nexusmods.com/witcher3/mods/7186) | 5.1.0 (main file for W3 Remastered 5.01) | Keep the torch out while riding, sailing, casting signs, blocking, parrying, heavy attacking, and climbing ladders. Based on Syynx's Better Torches. | Installed as `mods/modBetterTorchesNextGen`. Replaces six base player scripts, including `r4Player.ws`; use Script Merger if another script mod replaces them. Put the torch away before Igni's alternate mode. See the [torch note](docs/setup.md#better-torches-and-no-indignant-npcs). |
| [No Indignant NPCs](https://www.nexusmods.com/witcher3/mods/3190) | 3.2 (Reworked and Customizable main file) | NPCs no longer scream, scatter, or complain when Geralt bumps into them or they walk into him, and ignore non-hostile signs such as Igni lighting a fire. | Installed as `mods/modNoIndignantNPCs` with the menu file `NoIndignantNPCs.xml`. One annotated script with its own settings menu; it no longer replaces a base script. When upgrading from 2.4, delete the old folder first. See the [notes](docs/setup.md#better-torches-and-no-indignant-npcs). |
| [No Loading Screen Narrations](https://www.nexusmods.com/witcher3/mods/13280) | Release 2 (`info.json`: Mute Loading Narrations - Remastered 1.0.1) | Skips the narrated storybook recap videos on loading by replacing 19 of them with a short silent clip. | Installed as `mods/modMuteLoadingNarrations` (3 files, a cooked bundle). No `mods.settings` entry and no menu. Not yet tested in game; see the [note](docs/setup.md#no-loading-screen-narrations). |
| [W3LoadFix](https://www.nexusmods.com/witcher3/mods/13881) | 1.0.8 | Faster loading after death, quick load, and fast travel: parallel terrain-tile prefetch and decompression, faster interior and tag lookups, and optional shorter loading-screen fades. In memory only; no game file is changed. | Copy `bin` (`dsound.dll` loader, `w3loadfix.dll`, `w3loadfix.ini`, menu `w3loadfix.xml`). Its loader is `dsound.dll`, so it coexists with PT Optimization's `xinput9_1_0.dll`. Made for game build 5.01 on Steam; it loaded and activated all features on this GOG install. See the [note](docs/setup.md#w3loadfix). |

## In-game installations

These six mods are installed through the game's **Mods** menu and are enabled in the recorded configuration.
The versions below come from the installed mod.io packages.
Nexus links identify the corresponding projects; their downloads can have different versions and contents.

| Mod / Nexus link | Installed mod.io version | What it adds | In-game source |
| --- | --- | --- | --- |
| [Hoods](https://www.nexusmods.com/witcher3/mods/4242) | 3.7 | Hoods, capes, scarves, hats, and masks. | [mod.io](https://mod.io/g/the-witcher-3/m/hoods) |
| [Corvo Bianco Enhanced Collection](https://www.nexusmods.com/witcher3/mods/12982) | 5.01 | Gardening, harvests, honey, wine-cellar interactions, and meals. | [mod.io](https://mod.io/g/the-witcher-3/m/corvo-bianco-enhanced-collection) |
| [The Last Wish Final Scene Restoration](https://www.nexusmods.com/witcher3/mods/10653) | 0.1 | Cut dialogue from the quest's final scene. | [mod.io](https://mod.io/g/the-witcher-3/m/the-last-wish-final-scene-restoration) |
| [Ciri Witcher Ending Restoration](https://www.nexusmods.com/witcher3/mods/9651) | 0.2 | Cut scenes and dialogue for Ciri's witcher ending. | [mod.io](https://mod.io/g/the-witcher-3/m/ciri-witcher-ending-restoration) |
| [Fast Travel Pack](https://www.nexusmods.com/witcher3/mods/7202) | 2.1.0 | Additional signposts at useful locations. | [mod.io](https://mod.io/g/the-witcher-3/m/fast-travel-pack) |
| [The Spider and The Wolf](https://www.nexusmods.com/witcher3/mods/9803) | 1.2.3 | A new questline in Velen. | [mod.io](https://mod.io/g/the-witcher-3/m/new-questline-the-spider-and-the-wolf) |

## Removed mods

| Mod / Nexus link | Last installed release | Removed | Reason |
| --- | --- | --- | --- |
| [Complete Animations Redux](https://www.nexusmods.com/witcher3/mods/5012) | Remastered 3.2.0 | October 7, 2026 | Adds a hidden prop item to Geralt's inventory for every animation and never removes it. The props pile up in the save, likely caused inventory crashes, and removing the mod left saves with missing items and no body. See [the full analysis](docs/complete-animations-redux.md). |
| [Nudes Collection – Ultimate Edition](https://www.nexusmods.com/witcher3/mods/5436) (`modNudesCollectionUltimate`) | A01. All Together Ultimate Edition 4.2.1.F | October 15, 2026 | Installed and removed the same day. Besides the scene characters, it undresses about 47 everyday community women (Novigrad, Velen, Skellige, Toussaint, prologue), so ordinary townswomen walked around nude. Its files bundle B01 Should Be Nude with the always-nude single characters (B02–B32) and the crowd packs (B33–B49); **B48. Community NPCs Nude Pack** is the one behind the street nudity. Replaced by B01 Should Be Nude alone. The installed folder is gone; the original archive remains in Downloads. |
| [All Nudes Bushy](https://www.nexusmods.com/witcher3/mods/1127) (`modAllNudeBushy`) | 1.1; files dated January 2016 | October 15, 2026 | Reinstalled from an earlier setup for a test and removed the same day. A 2016 texture mod (17 body textures) that predates Next-Gen. |
| [Restored High Quality Weather Icons and Moon Phases - Remastered](https://www.nexusmods.com/witcher3/mods/14389) | 1 | October 15, 2026 | Its icons and moon phases are in its copy of the minimap Flash file `hud_minimap2.redswf`, which Map Remastered also replaces. Map Remastered was given that file, so this mod had almost no effect; The Living Continent's calendar also hides the weather box. See the [Map Remastered note](docs/setup.md#map-remastered). |

Do not reinstall Complete Animations Redux on this setup.
If a save was already played with it, follow the [safe removal steps](docs/complete-animations-redux.md#removing-the-mod-safely) before deleting it.

## Fixes and checks

- [Installation, dependencies, quest requirements, and recorded priorities](docs/setup.md)
- [A Witcher Can Hide Another: exact script repair and rollback](docs/a-witcher-can-hide-another.md)
- [Complete Animations Redux: why it was removed, with a fix and safe removal steps](docs/complete-animations-redux.md)
- [Graphics and lighting settings: RT shadows and the mods' picture options](docs/graphics-settings.md)
- [Worker-thread crashes in Novigrad: crash analysis, suspects, and next tests](docs/novigrad-worker-thread-crashes.md)
- [mod.io updates on a full drive: why a save lost its items and Geralt's body, and how to recover](docs/modio-update-missing-items.md)
- [Total Immersion Mod List review: which mods of the old 1.32 setup still make sense on Remastered](docs/total-immersion-review.md)
- [Manual installation inventory](inventory/manual.json)
- [In-game installation inventory](inventory/ingame.json)

The inventories count installed files, rather than old entries in `mods.settings` or downloaded archives alone.
An archive on disk does not mean that its mod is installed.

All mod credits belong to the authors linked above.
