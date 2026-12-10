# Teleport without Error Spell for oBG2, BGEE (with or without SoD), BG2EE, and EET
This mod includes an arcane level 7 Alteration (or Conjuration via an install option) *Teleport without Error Spell* for oBG2, BGEE (with or without SoD), BG2EE, and EET by Razfallow and updated by others.  (As of version 22 on the EE games, there's an install option to make it level 5 instead.)  The latest version uses OlvynChuru's Class Spell Tool to aid with intermod compatibility.

# Install Order
If you use [Endless BG1](https://github.com/Gibberlings3/EndlessBG1), [Reflections of Destiny](https://github.com/subtledoctor/Reflections-of-Destiny), or/and [Transitions](https://github.com/Gibberlings3/transitions), install those before Teleport without Error because of how BG1 & SoD area programming works!

# FROM ORIGINAL ENGLISH README (v16)

				TELEPORT SPELL (Level 7 Arcane Spell - Alteration)

				Author: Razfallow (razfallow@sigil.cz)
			Forum: http://forum.sigil.cz/viewtopic.php?f=20&t=740

INSTALLATION: 

If you have installed previous version of this mod, uninstall it at first and delete Teleport directory and files Setup-Teleport.exe and Setup-Teleport.tp2.
Otherwise extract RAR in game directory and run Setup-Teleport.exe.

CONTENTS:

1) Teleport spell for SoA 

This part of mod adds a 7th level spell to the game, that allows the entire party teleport to the areas you´ve already visited. You can´t teleport to all previous places, just some of the most important areas are picked up. Furthermore, you can´t teleport form some other areas as well. You can buy scroll with this spell in Adventurer´s Mart (..lady Yuth have it...) and in Ust Natha.

This part of mod is intended for SoA only, and allows you to teleport between areas from original game BGII-SoA.

2) Teleport spell for ToB 

Same as first part of this mod, this part adds a 7th level spell to the game, that allows the entire party teleport to the areas you´ve already visited. You can´t teleport to all previous places, just some of the most important areas are picked up. Furthermore, you can´t teleport form some other areas as well. You can buy scroll with this spell at Pen and Parchment (Lazarus).

This part of mod is intended for ToB only, and can be installed without first part of this mod; this part allows you to teleport between areas from datadisk BGII-ToB.

	* If you have both previous parts of this mod installed, you can teleport back from ToB to some SoA areas, but you 		can move only in this area. It means you can´t leave it by traditional way (....via normal exits...)

3) Modification of NPC`s and stronghold quests, so they can take place in chapter 4., 5. and 7., when you teleport e.g. from Brynlaw back to Athkatla.

v2
- removed choice to teleport from/in Saradush
- added english translation(thanks Andyr for correction)

v3
- new bams by MCZ, thanks :-)

v4
- minor fixes

v5
- added second part of mod

v6
- installation separately for BG2:SoA and BG2:ToB, that means mod does not require BG2:ToB

v7
- fixed mistake in dialog
- modified bams from MCZ
- fixed bug, where dialog with invisible creature sometimes starts again after teleporting to new area (I hope so)

v8
- added Russian translation (thanks to Badgert from www.aerie.ru)

v9
- added Italian translation (thanks to Ilot)

v10
- fixed bug in invisible creature's script
- update to WeiDU 191

v11
- update to WeiDU 195
- added Polish translation (thanks to yarpen)
- fixed bug, that prevent 6. chapter from starting

v12
- update to WeiDU206
- fixed typos in english version (thanks Daulmakan)
- added German translation (thanks to Drogan Di'Umptu)

v13
- update to WeiDU211
- added Spanish translation (thanks to Ethelien and Memnoch, special thanks to Ancalagon) 

v14
- added French translation (thanks to SkipCool)

v15
- added BG2EE compatibility (thanks to Deratiseur) 

v16
- added Olvyn Class Spell tool compatibility for EE games which helps intermod compatibility and prevents the spell from taking a spell slot in Spell.ids.

v17
- fixed: on BG2:EE and EET the spell is now RZTELEP instead of SPWI730, which The Darkest Day / TDDz also used (GitHub issue #1
- fixed: the Temple of Rillifane (AR2803) was never offered as a destination
- fixed: teleporting to the Maze (AR1202) sent Player 5 to AR1102
- fixed: "Something is disturbing your attempt to teleport" could stay on everywhere after a visit to the beholder lair (AR2400)
- fixed: on EET the graveyard and Bodhi's lair destinations used the wrong chapter numbers
- fixed: installation failed on classic BG2 / BGT (Olvyn's Class Spell Tool now runs on the Enhanced Editions only)
- removed doubled area-script blocks and empty scripts for areas that don't exist
- English text: apostrophes, typos and the spell description corrected; this readme corrected (shop names, grammar)
- updated Olvyn's Class Spell Tool to its January 2025 version
- new optional components: unlimited scrolls at the scroll sellers, vendor list, vendor map markers, remastered-style icons, ESC-skippable cutscenes, ITEM/SPELL SOURCE tags
- WeiDU updated to the Windows build of 1 March 2026

v18
- Removed component 9011 (green map markers on the scroll sellers). Green markers are kept for vendors a mod adds; Lady Yuth, Sister Garlena, the Arcana Archives and the Ust Natha drow merchant already exist. The vendor list (9010) and the vendor spoiler in the readme still name them.
- Spell icon options renamed to the standard names: **9020** Normal Icons (Vanilla Style), **9021** Remastered BG Style (Red: Offense/Summons, Blue: Defensive/Restorative, White: Utility), **9022** Remastered IWD Style (Green: Summons, Red: Offense, Blue: Defensive/Restorative, White: Utility). Same files as before.
- `es_maint/es_maint.tpa`: when finding the files this mod added, it read only components 0-199, so files from components numbered 200 or higher (such as the 90xx options) got no SOURCE line or summon statistics. It now reads 0-9999 (spread by the Hubelpot session, with the user's OK).
- Classic-size scroll icon `icons/*/classic/RZTW01A.bam`: 2 animation cycles of 1 frame changed to the game's layout for scroll icons, 1 cycle of 2 frames (as `ISCRL70.BAM` and `SPWI112A.BAM`).
- `es_maint/es_maint.tpa` (component 9000): the check for an existing ITEM SOURCE / SPELL SOURCE line missed tags after a line break, so a reinstall could tag a multi-line description twice. Now two plain text searches (applied by the Check the Bodies session, with the user's OK).
- English readme: "Forest of Mir: The Temple" had a broken character (a Windows-1252 dash).
- Czech install (language 0) stopped on the Enhanced Editions with "charset could not be inferred for language cesky". The tp2 named the language `cesky`, but its texts are in `languages/czech` and WeiDU's charset handling looks the name up there. The language is now `czech` (install-tested on BG2:EE; Czech letters show correctly). The same one-line fix was put into the v17 zip.
- Checked, no change: GitHub (Endarire/Teleport-without-Error-Spell-for-BG2-BG2EE-and-EET): issues #1-#3 were handled in v17; no pull requests; only the `main` branch. Issue #2 (placeholder priest spells SPPR149-749 from Olvyn's Class Spell Tool in priests' spellbooks): they are unnamed priest spells that are not hidden (the tool's own IS_REMOVED column in `HIDESPL.2DA` is read by nothing), which fits the report. Noted under known issues; the fix belongs in the shared tool.
- Checked, no change: English spelling and grammar of `languages/english/setup.tra`.
- Documentation: New `CHANGELOG.md` and `TESTING.txt`.

v19
- No teleporting from the Throne of Bhaal (AR6200, where the Mana Forge movie plays; it was already blocked, now refused first with "You can't teleport from this area") or from Crucible's Gehenna areas (MOBHA0-MOBHA9, MOBHAA): new block at the top of `fix/RZtelep.baf`, which works in any install order. `lib/twe-extra-areas.txt` also has `MOBHA* BLOCK`, so those areas are never offered as destinations when Crucible is installed before Teleport. (2026-11-27)
- The same block now also covers the Black Pits I (OH9310, OH9350, OH9360; also reached through the mod BP in BG), the Black Pits II (OH8000-OH8400 and its hub and arena areas OH9000 and OH9100) and the tutorial dungeon (Shadows of Amn's AR0015-AR0018 and EET's Tutorial campaign TU0015-TU0018): 30 areas in all. `lib/twe-extra-areas.txt` gets `BLOCK` lines for OH9000, OH9100 and TU0015-TU0018 (the other Black Pits areas were already there, and AR0015-AR0018 are in the original lists). The list is shared with More Style for Mages' stones and Dimension Gate. Install-tested on the EET v15 test copy (installs, uninstalls cleanly); not tested in game. (2026-11-27)
- More no-teleport places (2026-11-27), same list as above: The Longer Road's Abyss (ARHELL, the trip from the Pocket Plane in Rielev's quest) and Elysium (LR6603), also `BLOCK` lines in `lib/twe-extra-areas.txt`; ToB's Forest of Tethyr (AR4000) until the party has been in the Pocket Plane (new global `NTPocketPlaneSeen`, set by a block added once to the top of `AR4500.BCS`, `fix/RZppflag.baf`); Saradush (AR5000-AR5016) while `MelissanJob` is not 1, that is before the siege that destroys it; and the Pocket Plane while `BeginChallenge1`-`BeginChallenge5` is between 1 and its final value (12, 3, 3, 6, 4). The Pocket Plane was already always refused. Checked against Throne of Bhaal Revisited: it needs nothing more (its Gromnir talk sets `MelissanJob` 2, and then the city is not sacked, so Saradush stays blocked).
- New option 9041 (2026-11-27), "Teleport at once": every teleport cutscene (`RZcut*`, the extra destinations' `RZX*`, and the ESC option's `RZF*`) loses its waits and visual effects, and its fades last one tick. Install it after 9040.
- Documentation (2026-11-27): the readme's crossmod section names More Style for Mages' option that makes its Stones of Teleportation use this mod's destination list. No code changed.
- Documentation: `README.md` (Markdown copy of the English readme with real section headings); this change log has one block per version, and the separate release-notes file was merged into it.
- More destinations: places in Baldur's Gate (BG1) and Siege of Dragonspear and places added by other mods, offered once the party has been there. Cast Teleport and pick **Other places**; the places are grouped into The Sword Coast (BG1 areas, `BG` codes), Dragonspear and the north (SoD areas, `BD` codes, EET only), Amn and the south (BG2 areas the original list leaves out) and Places added by mods.
- The list is built when component 0 or 1 is installed (`lib/rz_extra.tpa`), so install Teleport **after** the mods whose areas it should offer. It reads the world maps of the Baldur's Gate campaigns (`WORLDMAP`, `WORLDM25`, `BGMAP`; other campaigns such as Classic Adventures are left out) and keeps their master areas (`MASTAREA.2DA`). Method learned from Revisit the Old Haunt by shohysie (github.com/shohysie/RevisitOldHaunt).
- Mod areas the World Map mod (BP-BGT-Worldmap) or the "Mod-Added World Map Locations for EET" sheet (2025-05-02) know about are added even when the mod that adds them did not put them on the world map: `lib/twe-mod-areas.txt`, 475 areas (291 from 23 World Map mod tables, 184 more from the sheet; built by `_tools/twe/wm_mod_areas.py`).
- Other campaigns' world maps (for example Classic Adventures' `TCMAP`) are read too: their places form the group **Other lands (other campaigns)** and appear only in a game where the party has been there. Teleport can be cast in those areas.
- Never offered: Candlekeep, Wyrm's Crossing, Boareskyr Bridge and Dragonspear Castle, any area marked teleport-blocked with area type bit 0x800 (set by OlvynSpells and some mods), areas flagged no-travel, tutorial or dream, and the hand-made list `lib/twe-extra-areas.txt`.
- `lib/twe-extra-areas.txt` now has three kinds of entries: EXCLUDE (not offered), BLOCK (not offered, and Teleport can't be cast there) and NOFROM (can't be cast there). From the planning document and the sheet: no teleporting to or from the Black Pits I and II, Ice Island, Balduran's Isle, Avernus, the Tree of Life fight maps, Rasaad's clanhold and Plane of Shadow, Dorn's Lunia, Neera's Red Wizard enclave, Black Pits arena and Thayan estate, Region of Terror's Realm of the Gragha, Spirit Soaring and Seventh Plane, The Darkest Day's planar maps (ARPO*) and Castle Maluradek (ID97*); no teleporting out of Candlekeep; not offered: Cloakwood Falls, Bloodbark Grove, Easthaven's start map, Spellhold's grounds, SoD's prologue/ending interiors and the other EE NPC quest maps. The original destination list is unchanged.
- Planar Sphere quest: from the moment the sphere is powered (`PowerObsidianSphere`) until Lavok is dealt with (`TriggerAstralPlane` or `LavokOutside` set), Teleport can't be cast in the sphere or the places it travels to (AR0410-AR0420), and the sphere's destinations (Entrance floor, Navigator's Room, Ice and Fire Room, Engine Room) are not offered.
- Watcher's Keep: no teleporting to or from the Demogorgon chamber (AR3020, the Imprisoned One). Its entry in the original destination list is removed, and Teleport can't be cast there at any time (the original only refused while the Demogorgon was loose).
- Test Your Mettle (Argent77): no teleporting to or from the Modron Maze or any of its areas (`A7#1*`, including the generated maze grid). The hand-made list now accepts prefixes (`PREFIX* BLOCK`), expanded at install time to the areas that exist.
- Siege of Dragonspear: follows the sheet. Offered once visited (EET): see the readme's list; the Ducal Palace exterior, the keep's first floor and the escape sewers are allowed again (an earlier v19 draft left them out).
- No teleporting to or from: Afaaq's lamp interior (A77006), Foundling's portal and ToB maps (L#FOU2, L#FOU3; about 70% sure these are its Plane of Shadow), Saerileth's Sigil and Baator maps (NS016*), the whole Tower of Deception (VA#*) and all of Trials of the Luremaster's areas (ID97*, ID98*). Not covered: The Longer Road (not available). Sandrah Saga is not supported.
- Names: the world-map caption, then the World Map mod's English name, then the game's English area list (`BGEE.LUA`), then the area code. Arrival: the area's first entrance (or a hand-set point).
- Component 9040 also makes the new destinations' cutscenes skippable with ESC.
- Olvyn's Class Spell Tool: its placeholder priest spells SPPR149-SPPR749 are now hidden (`HIDESPL.2DA` IS_HIDDEN 1), so priests no longer get "Nothin'. Not a thing." spells (GitHub issue #2). This also fixes rows an older copy of the tool wrote. Change made with `_tools/cst_hide_placeholders.py` (Classic Adventures session); see `C:\a\2.7\cst-placeholder-fix-2026-11-26.md`.
- Tested: Install-tested on EET (2026-11-26) with components 0, 1 and 9040 after many other mods: 182 extra destinations (49 BG1, 18 SoD, 1 BG2 mod area with an AR code, 114 from mods and other campaigns such as Classic Adventures), 7 no-teleport-from blocks; dialog, helper script, cutscenes, ESC-skip scripts and visit flags checked in the installed files; placeholder priest spells hidden; uninstalled cleanly. Not tried in a running game.
- Tested: Prefix entries were checked with a temporary `BG01* NOFROM` line (expanded to the 69 existing BG01xx areas) and with prefixes that match nothing (no error).
- Note: A place visited before v19 was installed has to be visited once more before it is offered.
- Note: Placing the party in BG1 or SoD areas during BG2 was not designed for by those campaigns; quests there may not expect a BG2-era party.
- Install test of the 2026-11-27 changes (private EET copy, with More Style for Mages 14 33 34, Dimension Gate 0 31, Sub-Zero 20 50): components 0, 1, 9040 and 9041 installed; RZTELEP.BCS has the conditional blocks; RZCUT131 has no waits or visual effects left; removed cleanly.

v20
- Fixed: Candlekeep (BG26*), Wyrm's Crossing (BG0900), Boareskyr Bridge (BD2000) and Dragonspear Castle (BD4000, BD4300) could be offered as destinations in EET games without OlvynSpells. The scan left out areas with area type bit 0x800 on the belief that the game sets it there; the unmodded games don't, OlvynSpells' component 1000 does. These areas are now listed in `lib/twe-extra-areas.txt` (EXCLUDE), so the result no longer depends on OlvynSpells.
- Test Your Mettle's Modron Maze is now treated as its own plane (user decision 2026-11-28): Teleport still can't take the party into or out of it, but cast inside the maze it offers the maze rooms the party has already visited (the Foyer, the Engine Room and the 64 grid rooms, named "Modron Maze, row R, column C") and nothing else. The boss room (A7#1WZ) and the disintegrated room (A7#1FD) stay fully blocked, so the boss and its gate can't be skipped.
- New entry kinds in `lib/twe-extra-areas.txt`: `PREFIX* PLANE n` (the areas form separate plane n: never offered outside it; inside it, Teleport shows only that plane's menu) and `AREA NAME text` (the name shown for a plane area). `lib/rz_extra.tpa` builds one dialog state per plane, weighted ahead of the normal menu, and the helper script sets the new global `RZPlane` to the plane the caster is in.
- Heart of Winter in Icewind Dale in EET (IWD1_EET 1.2, areas ID91xx-ID96xx: Lonelywood, the Barbarian Camp, Burial Isle, Gloomfrost, the Sea of Moving Ice and their inner maps): no teleporting into or out of it (`ID91* BLOCK` to `ID96* BLOCK`).
- Trials of the Luremaster (ID97*, ID98*) was already blocked in v19. Its castle stands in Anauroch, the desert (Hobart says so in IWD1_EET's `DHOBART.d`), so that covers the user's Anauroch note too.
- More no-teleport places from the 2026-11-28 rules pass over the other mods (39 lines in `lib/twe-extra-areas.txt`, each with its reason): Shadows over Soubar's scene and battle maps (AR4219, AR4232, AR4298, AR4365 BLOCK; AR4202, AR4299, AR4350, AR4360 not offered), Shadow Magic's forge in Thultanthar (C0SAS1, not offered), The Bigg Quest Pack's Lord of Murder battlefield (TB#001), The Darkest Day's cutscene copies of its maps (15 areas ending CT, C1, X or X1) and MM5102/MM5103 beyond its plane ARPO10, the whole Vecna campaign (AAR*), and Zelink's eleven realms and dream maps (AR000Z-AR010Z). Install-tested the same way as above (installed, blocks present in the helper script, uninstalled cleanly). Then 62 more from the G-R group: Heroes, Thieves and Moneylenders' dream, altar and troll-cave maps (AN0012, AN1204, AN0715 BLOCK; the collectors' ambush AN0060 not offered), Juniper's Har'Akir demiplane (L#JN04-L#JN12 BLOCK; the Black Pyramid rooms L#JN01-L#JN03 not offered), Made in Heaven's unfinished Magnificent Mansion (MHMANS, its exit leads nowhere), and 45 of Region of Terror's maps (Emanath's pocket plane RA3010-RA3015, cutscene and ending maps, lairs with no exits; the cheat-only mod maker's house RA4400-RA4402 not offered). Then 77 from the A-F group, with six more separate planes: Balduran's Seatower's Hall of Future Memories (plane 2; its three side rooms, the dream BS015* and the Chapter 7 arrest room stay BLOCK) and Old Temple Island (plane 3), Black Hearts' Red Wizards' hideout (plane 4; the sanctum WI0010 stays BLOCK), Drizzt Saga's Nine Hells (plane 6, F_6666 and F_6661; user decision), Fishing for Trouble's Imradim (plane 7, YS041*, YS042*, YS044*; user decision), and Bone Hill's Lendore Isle (BH*, plane 5: its twelve outdoor maps, which `lib/twe-mod-areas.txt` offered to the whole world, are now offered only on the island). The rest are BLOCK or EXCLUDE: BG1 NPCs' auction hall, scene map and Tiax/Quayle maps, BP in BG's ambush map, Check the Bodies' Candlekeep Chores (AR3500-AR3513), Classic Adventures' cutscene stages, Myth Drannor, the Sea Ghost, Huron's place, the Ghost Tower, the Westgate voyage and Suderham (TC20*, TC21*, TC2200), the Detectives' Guild ship, the Barbarian Companion's Ancients' maps and tomb, Dimension Gate's parallel-reality maps, and Fishing for Trouble's Porthpentyrch before its restoration (YS1000) and both versions of Eldath's Enclave top floor (YS0408, YS0409), which the mod swaps by quest state (EXCLUDE; user decision). The plane names are generic where the mods give none (for example "Hall of Future Memories, room 3"). Install-tested on a private EET copy with stand-in area files: each plane has its own menu, its places are left out of the general lists, and the uninstall was clean.
- Install test (2026-11-28, private EET copy without Test Your Mettle): component 0 installed with a stand-in `AR13* PLANE 2` line; the helper script had the `RZPlane` blocks, the dialog had the plane state (decompiled weight 0, ahead of the normal menu's states) listing only the named stand-in areas, and those areas did not appear in the general lists; uninstalled cleanly (WeiDU.log and override list matched the backup; dialog.tlk restored from the backup). Not played; Test Your Mettle and IWD1_EET were not installed.

v21
- Component 9003 is now a group of five stock choices for the Teleport scroll at the scroll sellers: 9003 Infinite Stock (as before, so an installed 9003 stays valid), 9200 Mod Default (1 each), 9201 Mod Default, Minimum 1, 9202 Small Number (10 each) and 9203 Enter a number (asks for 1-9999). It uses the shared es_maint library of 2026-11-28, now copied in.
- The Teleport scroll is not counted as a unique consumable: five shops sell one copy each (the three on the invisible cutscene helper can't be taken), so it has no separate unique-stock question.
- New component 9210: also sell the Teleport scroll where other level 7 wizard scrolls are sold (install after the stock choice; skipped with Infinite Stock). On BG2:EE and EET it adds the scroll to seven more stores; the readme's vendor spoiler lists them.
- New component 9215: add the Teleport scroll to the random treasure tables where level 7 wizard scrolls can appear. On unmodded BG2:EE and EET the matching RNDSCROL rows (2nd and 3rd) have no free or repeated cell, so nothing is added; the install says so. It adds the scroll only when another mod has left such a cell.
- New component 9023: the remastered icons without the grey background, for the spell (book and quick slot) and the scroll alike (`icons/flat`, built by `_tools/twe/twe_flat_icons.py` from the same art). Install it after 9021 or 9022. With Remastered Spell Icons installed it uses the HD spell icons, which have no background already.
- Install-tested on private BG2:EE and EET copies: 0, 1, 9200, 9210, 9215, 9021 and 9023 together, then 9003 with 9210, then 9203 (answer 7) with 9210. The stores got 1, unlimited and 7 copies as chosen, and every uninstall left WeiDU.log and the override folder as before (dialog.tlk restored from the backup).

v22
- New component 5 (BG2:EE and EET): Teleport is a level 5 wizard spell instead of level 7. It changes the spell (RZTELEP.SPL), the "Level" line of the spell's and the scroll's descriptions in every language, and the spell's level in Olvyn's Class Spell Tool list (M_MEEXSP.lua), which sorcerers and bards pick from. Classic BG2 and BGT can't have it: there the spell is SPWI730 with spell.ids number 2730, and that number itself says level 7.
- Component 5 also sells the scroll where level 5 wizard scrolls are sold (es_maint esm_shop_place; 27 shops on BG2:EE instead of 5) and adds it to the random treasure rows that hold level 5 wizard scrolls (esm_treasure_tables; RNDSCROL on BG2:EE). The amount is the stock choice if one is installed, else 1.
- Component 5 is installed before the stock choices (9003, 9200-9203), which then also follow level 5. 9210 and 9215 do nothing after it (they say so), since it has done their work; their names now say "its level (7, or 5 with component 5)".
- The scroll keeps its price of 3000 gold.
- New component 6 (any game): Teleport is a Conjuration spell instead of Alteration. The spell's school becomes Conjuration; the specialist ban moves from the Abjurer to the Diviner, in the spell and in Olvyn's Class Spell Tool list on the Enhanced Editions; the school word in the spell's and the scroll's descriptions changes in every language (new strings @68-@70 in each setup.tra).
- Component 6: the Conjuration words of the Czech (Vyvolávání), Polish (Przywołania), Russian (Вызывания) and Italian (Evocazione) texts were not checked by a speaker; the French (Invocation), German (Beschwörung) and Spanish (Conjuración) ones follow the usual translations of the D&D school.
- Teleport is now blocked in and out of The Vault's store room (VT0001, The Vault v8.5): it has no exits and is entered and left only through the Vault sentry, so teleporting into it could strand the party (`lib/twe-extra-areas.txt`, BLOCK). (Listed as v21.1 before; never released on its own.)

v23
- New component 3: Teleport spell for Baldur's Gate: Enhanced Edition, with or without Siege of Dragonspear. It offers the places the party has visited, read from the game's own world maps (BGEE's WORLDMAP, and SoD's SODMAP, whose areas aren't in BGEE's MASTAREA.2DA). The BG2 destination list, BG2 cutscenes and BG2 area-script changes are left out, since BG1 reuses the same area codes (AR0700 is the city of Baldur's Gate there).
- Component 3 uses its own helper script (fix/RZtelep-bgee.baf) and dialog (invisiblecre/RZtelep-bgee.d): the region choices (Sword Coast, Dragonspear and the north, places added by mods) are on the first menu. The places where Teleport can't be cast come from lib/twe-extra-areas.txt, read with its BG2 lines left out and its BG1 lines, written with EET's BG.... codes, turned back into AR.... codes; lib/twe-mod-areas.txt is read the same way.
- Teleport scrolls are now sold by Thalantyr (High Hedge, HIGHHEDG), Sorcerous Sundries (Baldur's Gate, STO0703; Siege of Dragonspear's copy of the shop, BDSORCSC) and Siege of Dragonspear's quartermaster Belegarm (BDBELEG3, his scroll and potion store), on BGEE and EET. Infinite stock by default; the stock options 9003 and 9200-9203 change it like the other shops' stock. The price stays at 3000 gold.
- Components 5 (level 5), 9040 and 9041 (cutscene skip and instant teleport) now also install on BGEE; component 2 (BG2 NPC and stronghold quests) now needs a BG2 game. Every component that needs the spell also accepts component 3.
- The vendor list (9010) names Thalantyr, both Sorcerous Sundries shops and the SoD quartermaster, and its journal note is also given at the Friendly Arm Inn and Coast Way Crossing (BGEE, EET).
- Siege of Dragonspear's chapter 13 ending is now blocked (never offered, no casting there) on BGEE and EET: the Flaming Fist jail (BD0104), the Abandoned Sewers (BD6000), the Ambush (BD6100) and the Sewers Exit (BD6200). Teleporting out would skip or stall the ending, and teleporting back in later could rerun the jail and ambush scripts. Found by reading the area scripts of every SoD place Teleport offers (sod_softlock_scan.py in the work folder); the other SoD places have normal exits and quest scripts that wait for the party.
- Siege of Dragonspear's chapter 13 (bd_plot 600, after the party leaves Avernus, to 690, the ambush that ends SoD): Teleport can't be cast anywhere, on BGEE and EET, since the story moves the party itself.
- BGEE: Siege of Dragonspear replaces the Sword Coast map with its own (SetWorldmap("SODMAP"), bd_plot 60, when the army leaves Baldur's Gate), so from then on Teleport no longer offers places that are not on SoD's map. The test is bd_plot below 60, not SoD's start: Endless BG1, Transitions and Reflections of Destiny move Korlasz's tomb into BG1, where bd_plot reaches 40-51 while the Sword Coast map is still in use (checked in each mod's code).
- BGEE: Teleport can't be cast in SoD's Baldur's Gate (BD00xx, BD01xx: the prologue city, the palace, Korlasz's tomb). No map Teleport can reach on BGEE leads back there, so leaving by Teleport could strand the party outside SoD. New "//BGEE " lines in lib/twe-extra-areas.txt are read on BGEE only.
- EET is left as it is on purpose: its world map keeps every place, so places are never taken out of the menu as the story moves on.
- The stock options' names now list Thalantyr, Sorcerous Sundries and the SoD quartermaster; the English texts @59 and @60 mention component 3 and BGEE.
- Install-tested on private BGEE (with SoD), BGEE (without SoD), EET and BG2:EE copies; every uninstall left WeiDU.log and the override folder as before.

## Version v24 (maintenance update, 2026-12-09)
- New component 7 (needs EEex component 1 or IEX; BGEE, BG2:EE, EET): the Teleport dialogue gets the reply "A place on the world map". It opens the world map with a "Warp here" button next to Travel. The button works only for places the party could walk to from where it is, over the world map's own routes, and not for places this mod blocks. The party arrives at the entrance it would use if it had walked there (the entrance the last leg of the shortest route leads to), at once: no travel time passes and there are no random encounters. The dialogue's lists of destinations stay as they were.
- Component 7 also works from inside houses and dungeons: each area is matched to the world-map place that leads to it (read from the area exits when the component is installed).
- Component 7 reads the world maps when it is installed, so install it after mods that add places to the world map.
- Area list (lib/twe-extra-areas.txt) updated for the mods checked on 2026-12-08/09: The Darkest Day's 13 cutscene and jail maps are now blocked under the names they get when TDD installs (ARCT11, DDCT03, DDC105, DDCT10, DDC110, DDX110, DDC160, DDC133, DDCT33, DDC119, DDCT19, DDCT80, DDC19X; the older 8-character lines matched nothing); Yoshimo's Remorse's meeting place YYAR01 and Edwin Romance's Banco lair ARBASE are blocked; Check the Bodies' Ruathym Island AR3588 is never offered (no road off the island). Zakrion, Lichdom, Beaurin, Ascension, Sarevok Romance/Friendship and Nalia at Last add no areas; the new areas of Hidden Adventures, ToBR, HTaM and BG1 NPCs have normal exits.
- Test script twe24_test.py (TWE folder): install 0 and 7 on an EET copy with EEex, uninstall identical; the Lua was checked with stand-ins for the engine (routes, arrival points, the button's checks). Not tested in a running game.

Thanks to Claude AI for the coding help! Alleluia!

This mod was created using the following utilities:

Claude AI: [Claude](https://claude.ai/new)

DLTCEP - http://www.dragonlancetc.com/forums/index.php?board=9

Olvyn's Class Spell Tool - https://forums.beamdog.com/discussion/80718/tool-adding-class-or-kit-specific-spells#latest

Near Infinity - http://www.idi.ntnu.no/~joh/ni/

WeiDU - http://weidu.org/main.html#weidu
