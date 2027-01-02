# Hidden arcade Easter eggs

Hidden credits, greetings, jokes and ownership screens in 1978–93 arcade games, triggered by player actions but not part of normal gameplay. One operator screen reached by a secret code and one hidden operator password are listed too. So are two start-up bugs that give a free game, a fault that leaves the title on the screen, and 27 hidden messages that need no trigger, three of them already known. [Williams' hidden screens](#williams-hidden-screens) are grouped together. Found by reading the original ROMs and confirmed in MAME; the individual sections say which triggers were replayed, which entries were read from the ROM table and where recordings exist.

The rows marked ★ in the [eggs table](#eggs-table) come to 67 finds: 37 new eggs, 3 new triggers, 3 new finds that are not eggs, and 24 new hidden messages.

[Watch the new finds on YouTube](https://www.youtube.com/playlist?list=PLLIbQ13-Vagg)

[Ten of the hidden high-score messages in one video](https://www.youtube.com/watch?v=C9G4X3httf8)

| [Bagman](#bagman--le-bagnard--super-bagman-valadon-automation-1982) | [Super Speed Race Junior](#super-speed-race-junior-taito-1985) |
|---|---|
| <img src="docs/img/bagman-valadon.gif" width="360" alt="Bagman showing the hidden Valadon ownership screen"> | <img src="docs/img/ssrj-staff-roll.gif" width="360" alt="Super Speed Race Junior showing the hidden development staff roll"> |

*Left: `bagman` in MAME, from a recording of real inputs; nothing poked. Right: Super Speed Race Junior in MAME, from a recording of legitimate inputs assembled by script; playback pokes nothing. Steps and controls are in each game's section.*

## Eggs table

This repo holds hidden features outside normal gameplay that are triggered by a player's actions: credits, greetings, jokes and ownership screens, whether or not they were put there to deal with copying. A trap is code that punishes a copy. An ownership mark is a hidden notice that proves whose code it is. The anti-piracy research stays in arcade-bootleg-traps; player-triggered ownership screens are documented in both repos. ROM text, a dat-file address or a driver comment is context, not an egg.

- **★ New egg (what was known before):** no earlier report of it appearing in play. A hidden signature counts even when it needs a switch inside the cabinet; the row says so.
- **★ New trigger (what was known before):** reported appearing in play before, but the steps were never published, or were wrong or incomplete.
- **Previously known (source):** the steps, or the hidden message, were already published.
- **★ New find (what it is) (limited search):** something that is not a planted egg: a player-triggered start-up bug, or a hidden operator password. Short web searches in December 2026 and January 2027 were the check.
- **★ New hidden message (no trigger) (limited search):** Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.
- **Trigger found in the code; one manual checked:** an operator screen, not an egg. The Mr. Do's Castle manual does not mention it; the other games' manuals have not been checked. A short web search (23 December 2026) found no earlier report.

| Game | Released | Egg | Egg status | Trigger found | Years since release | Evidence | Video |
|---|---|---|---|---|---|---|---|
| [Space Invaders (Taito)](#space-invaders-taito-1978) | 1978 | "TAITO COP" under the scores | Previously known (TCRF, arcade-history) | earlier | – | real inputs in MAME | – |
| [Fire One (Exidy)](#fire-one-exidy-1979) | 1979 | TMI production credits | ★ New egg (credits text known only from the ROM, listed on the Atari Compendium as possible credits) (limited search) | 2026 | 47 | real inputs, one input written by script | [watch](https://www.youtube.com/watch?v=zaYx_mRpm7s) |
| [Fire One (Exidy)](#greetings) | 1979 | DBR, TZM, SKO, SKT greetings | ★ New trigger (messages listed on the Atari Compendium, no Button 2 hold) (limited search) | 2026 | 47 | real inputs, paddle positions written by script | [watch](https://www.youtube.com/watch?v=TiyxrZ9verY) |
| [Fire One (Exidy)](#joke-initials) | 1979 | Joke initials (DOG, CAT, COW…) | Previously known (Atari Compendium) | earlier | – | DOG: real inputs, one input written by script; others: ROM table only | – |
| [Straight Flush (Taito)](#straight-flush-taito-1979) | 1979 | Hidden TAITO logo | ★ New egg (not found in the sources checked) (limited search) | 2026 | 47 | real inputs, one input written by script | [watch](https://www.youtube.com/watch?v=DdFIxu4L7Gk) |
| [Space Invaders Part II / Deluxe (Taito)](#space-invaders-part-ii--deluxe-taito-1979) | 1979 | "TAITO CORP." under the scores | Previously known (TCRF, Atari Compendium) | earlier | – | real inputs in MAME | – |
| [Hi-Lo Double-Up Joker Poker (Kramer)](#draw-poker-hi-lo--hi-lo-double-up-joker-poker-m-kramer-1980) | 1980 | "M. KRAMER INC. 9-24-80" notice (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/kramer-draw-poker.md)) | ★ New trigger (the court opinion and Atari Compendium describe the notice after an abnormal button sequence; buttons and hand not published) | 2026 | 46 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=ZOtipm9JttU) |
| [Space Panic (Universal)](#space-panic-universal-1980) | 1980 | Second "UNIVERSAL" line (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/universal-space-panic.md#the-hidden-second-line)) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 46 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=IC7eYiyvp_A) |
| [Space Dungeon (Taito America)](#space-dungeon-taito-america-1981) | 1981 | Programmer credit | Previously known (TCRF) | earlier | – | real inputs in MAME | – |
| [12 Universal games](#universals-operator-statistics-screen-198187) | 1981–87 | Operator statistics screen | Trigger found in the code; one manual checked (Mr. Do's Castle: no mention), the others not | – | – | real inputs in MAME | – |
| [Stargate (Williams)](#stargate-williams-1981) | 1981 | Ownership screen | Previously known (Sean Riddle, 1997) | earlier | – | real inputs in MAME | – |
| Eliminator (Gremlin) | 1981 | MLH AND MEX AND LBC AND SRH AND THE KID, in the default high-score initials | Previously known ([The History of How We Play](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/), which explains the initials and the ANDs): a hidden message, no trigger | – | – | shown by itself in MAME in two sets, no inputs; the other three by the ROM | – |
| [Royal Mahjong (Nichibutsu)](#royal-mahjong-nichibutsu-1981) | 1981 | Operator password spelling the maker's name, entered in the test screen: shows four pay-out control numbers | ★ New find: hidden operator password, not an egg (limited search) | 2027 | 46 | inputs given by script in MAME | – |
| [Bagman / Le Bagnard / Super Bagman (Valadon Automation)](#bagman--le-bagnard--super-bagman-valadon-automation-1982) | 1982 | Valadon credit screen (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/README.md#bagman-valadon-automation-1982)) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 44 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=kZjbU3XqnH0) |
| [Zoo Keeper (Taito America)](#zoo-keeper-taito-america-1982) | 1982 (see note) | Programmer credit | ★ New egg (not found in the sources checked) (limited search) | 2026 | 44 | real inputs, diagonal written by script | [watch](https://www.youtube.com/watch?v=GR7b_8pAd5A) |
| [The Pit (Zilec)](#the-pit-zilec-1982) | 1982 | Hidden free game at switch-on (a bug) | ★ New find: hidden free game (start-up bug, player-triggered) (limited search) | 2026 | 44 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=1NsLlGx7M1A) |
| [Robotron: 2084 (Williams)](#robotron-2084-williams-1982) | 1982 | Ownership screen | Previously known (Sean Riddle, 1997) | earlier | – | real inputs in MAME | – |
| [Joust (Williams)](#joust-williams-1982) | 1982 | Ownership screen | Previously known (Glen, nowhereman999, 2020; Joust source code) | earlier | – | real inputs in MAME; red label (`joustr`) needs only steps 1 and 2 | – |
| [Splat! (Williams)](#splat-williams-1982) | 1982 | Ownership screen | ★ New egg (not found in the sources checked) (limited search) | 2026 | 44 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=NePmuHs9fAg) |
| [Bubbles (Williams)](#bubbles-williams-1982) | 1982 | Ownership screen | Previously known (Dan Gibson, November 2026) | earlier | – | real inputs in MAME | – |
| [Sinistar (Williams)](#sinistar-williams-1982) | 1982 | Team names, or "Williams Electronics" | Previously known (Jeff Vavasour; Williams Arcade Classics CD) | earlier | – | real inputs in MAME | – |
| [Domino Man (Bally Midway)](#domino-man-bally-midway-1982) | 1982 | Staff page | Previously known (Atari Compendium, The Cutting Room Floor) | earlier | – | real inputs in MAME | – |
| [Zzyzzyxx / Brix (Cinematronics)](#zzyzzyxx--brix-cinematronics-1982) | 1982 | "MIKE K WAS HERE" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 44 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=eUjrbKqz_YQ) |
| [Time Pilot, Atari set (Konami / Atari)](#time-pilot-atari-set-konami--atari-1982) | 1982 | ATARI and ARIMA spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Track & Field / Hyper Olympic (Konami)](#track--field--hyper-olympic-konami-1983) | 1983 | ©KONAMI 1983 (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/konami-track-and-field.md#konamis-ownership-signature)) | Previously known (cmonkey, UKVAC, 2016) | earlier | – | real inputs in MAME | – |
| [Change Lanes (Taito America)](#change-lanes-taito-america-1983) | 1983 | Picture over the initials SHID | ★ New egg (not found in the sources checked) (limited search) | 2026 | 43 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=dX088VApuns) |
| [Blaster (Williams)](#blaster-williams-1983) | 1983 | Ownership screen | Previously known (SynaMax, May 2026) | earlier | – | real inputs in MAME | – |
| [Journey (Bally Midway)](#journey-bally-midway-1983) | 1983 | Staff page with digitised faces | Previously known (arcade-history, StrategyWiki, The Cutting Room Floor) | earlier | – | real inputs in MAME | – |
| [Discs of Tron (Bally Midway)](#discs-of-tron-bally-midway-1983) | 1983 | "BFC DINNERMAN" on the logo page | Previously known (Arcade Museum forum thread "Hidden messages in roms") | earlier | – | real inputs in MAME | – |
| [Q*bert's Qubes (Mylstar)](#qberts-qubes-mylstar-1983) | 1983 | Free credits for a score ending 5980 and the initials NAB | Previously known (jrok, Arcade Museum forum) | earlier | – | real inputs in MAME, played by script | – |
| [Rootin' Tootin' / La-Pa-Pa (Data East)](#rootin-tootin--la-pa-pa-data-east-1983) | 1983 | "DATA EAST CORPORATION" line | ★ New egg (not found in the sources checked) (limited search) | 2026 | 43 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=j0gnlo25FHI) |
| [Dragon's Lair (Cinematronics)](#dragons-lair-cinematronics-1983) | 1983 | Endless lives | Previously known (Dragon's Lair Project) | earlier | – | real inputs in MAME in three revisions; the others by the code | – |
| [Au (Tehkan)](#au-location-test-tehkan-1983) | 1983 (location test) | Three special names: "PROGRAM&CHARACTER by Michi.", "BUCHA NO BAKA !" and "COPYRIGHT 1983 TEHKAN LTD." | ★ New egg (not found in the sources checked) (limited search) | 2026 | – | real inputs in MAME | [watch](https://www.youtube.com/watch?v=nqmamq9a-S4) |
| [Gyrodine / Buzzard (Crux)](#gyrodine--buzzard-crux-1984) | 1984 | "PROGRAMED BY AIM" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 42 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=57pYAQ4zJvI) |
| [Gyrodine / Buzzard (Crux)](#gyrodine--buzzard-crux-1984) | 1984 | "UNLUCKY MATA KITENE!!" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 42 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=nMBue-K9q5A) |
| [Ben Bero Beh (Taito)](#ben-bero-beh-taito-1984) | 1984 | Kumagaya logo | Previously known (TCRF, arcade-history) | earlier | – | real inputs in MAME | – |
| [Inferno (Williams)](#inferno-williams-1984) | 1984 | Ownership screen | ★ New egg (not found in the sources checked) (limited search) | 2026 | 42 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=GRJ7QGn7-28) |
| [Demolition Derby (Bally Midway)](#demolition-derby-bally-midway-1984) | 1984 | Four pages of staff credits | Previously known (mills5, October 2026) | earlier | – | real inputs in MAME | – |
| [Crater Raider (Bally Midway)](#crater-raider-bally-midway-1984) | 1984 | Staff page | ★ New egg (credits text already known from the ROM, The Cutting Room Floor) (limited search) | 2026 | 42 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=5N8uPsI7a7s) |
| [Snake Pit (Bally Sente)](#snake-pit-bally-sente-1984) | 1984 | A sentence spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=2eiZ2OyoViU) |
| The Three Stooges (Mylstar) | 1984 | JOE DERITA, JOE BESSER, SHEMP HOWARD, EMIL SITKA AND THANK YOU TED HEALY, SAM LEE, in the default high-score initials | Previously known ([TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/VideoGame/TheThreeStooges)): a hidden message, no trigger. New here: the two sets, `3stooges` and `3stoogesa`, have the names in different orders | – | – | shown by itself in MAME, no inputs | – |
| [Space Ace (Cinematronics)](#space-ace-cinematronics-1984) | 1984 | Endless lives | Previously known (Dragon's Lair Project) | earlier | – | real inputs in MAME set the flag in three sets; the saved lives by the code | – |
| [Demolition Derby's score table (Bally Midway)](#demolition-derbys-score-table-bally-midway-1984) | 1984 | DEMOLITION DERBY spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=VgT9QHS_o-0) |
| [Zwackery (Bally Midway)](#zwackery-bally-midway-1984) | 1984 | BRIAN COLIN and EMILS GOLEN spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=UNZ773rsaNA) |
| [Wiz Warz (Mylstar)](#wiz-warz-prototype-mylstar-1984) | 1984 (unreleased prototype) | DESIGNED BY FRED A DARMSTADT spelled out backwards in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=KAPjYkJpHQ8) |
| [Bomb Jack (Tehkan)](#bomb-jack-tehkan-1984) | 1984 | TEHKAN LTD. spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=PV3pI4MbhFw) |
| [Field Day, The Fairyland Story, Halley's Comet, N.Y. Captor (Taito)](#sex-name-replies-taito-198486) | 1984–86 | SEX-name replies | Previously known (TCRF notes most Taito games replace SEX in the score table) | earlier | – | real inputs in MAME; N.Y. Captor gun positions written by script | – |
| [Return of the Invaders (Taito)](#return-of-the-invaders-taito-1985) | 1985 | Hidden staff credits | Previously known (Gaming Hell, TCRF): the credits trigger. New research: exactly which inputs are required and when, confirmed across all six MAME sets | earlier | – | real inputs in MAME | – |
| [Super Speed Race Junior (Taito)](#super-speed-race-junior-taito-1985) | 1985 | DEVELOPMENT STAFF roll | ★ New egg (history.dat gives only the text's address) (limited search) | 2026 | 41 | real inputs, several inputs written by script | [watch](https://www.youtube.com/watch?v=OD2G6WiZx4Q) |
| [Lady Master of Kung Fu / Nunchackun (Kaneko / Taito)](#lady-master-of-kung-fu--nunchackun-kaneko--taito-1985) | 1985 | Credit wipe | ★ New egg (not found in the sources checked) (limited search) | 2026 | 41 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=H-QVCD7vniI) |
| [The Fairyland Story (Taito)](#the-fairyland-story-taito-1985) | 1985 | Staff roll | Previously known (TCRF) | earlier | – | real inputs in MAME | – |
| [Typhoon Gal (Taito)](#typhoon-gal-taito-1985) | 1985 | Special names | Previously known (TCRF) | earlier | – | real inputs in MAME | – |
| [Turbo Tag (Bally Midway)](#turbo-tag-prototype-bally-midway-1985) | 1985 (unreleased prototype) | Staff page | ★ New egg (credits text already known from the ROM, The Cutting Room Floor) (limited search) | 2026 | – | real inputs in MAME | [watch](https://www.youtube.com/watch?v=_5tAetmxqnw) |
| [Combat (Exidy)](#combat-exidy-1985) | 1985 | A name in Morse code | Previously known (The Cutting Room Floor) | earlier | – | real inputs in MAME, gun positions written by script | – |
| [City Connection (Jaleco)](#city-connection-jaleco-1985) | 1985 | The title stays on the screen in stage 1 (a fault) | Previously known ([Kani Kani Club](https://kani.no.coocan.jp/others/others.htm)). New research: the cause, which set has it, and that the score table can be left behind too | earlier | – | real inputs in MAME | – |
| [Ping-Pong King (Taito America)](#ping-pong-king-taito-america-1985) | 1985 | PING.PONG spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=VooF7iK0Mlg) |
| [Halley's Comet (Taito America)](#halleys-comet-taito-america-1986) | 1986 | Staff list | Previously known (TCRF) | earlier | – | real inputs in MAME | – |
| [KiKi KaiKai / Knight Boy (Taito)](#kiki-kaikai--knight-boy-taito-1986) | 1986 | Bear and extra life | Previously known (TCRF, arcade-history) | earlier | – | real inputs in MAME | – |
| [Land Sea Air Squad / Storming Party (Taito)](#land-sea-air-squad--storming-party-taito-1986) | 1986 | Three stick codes | Previously known (TCRF) | earlier | – | real inputs in MAME | – |
| [Slap Fight / Alcon (Toaplan / Taito)](#slap-fight--alcon-toaplan--taito-1986) | 1986 | Zero-score power-up and warp, SPEED chord, 10,000 bonus | Previously known (Lost in Translation, arcade-history, shmups wiki) | earlier | – | real inputs in MAME | – |
| [Joust 2 (Williams)](#joust-2-williams-1986) | 1986 | Ownership screen | ★ New egg (not found in the sources checked) (limited search) | 2026 | 40 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=woG8qpqs-4g) |
| [XX Mission (UPL)](#xx-mission-upl-1986) | 1986 | Staff page | ★ New egg (credits known from the ROM and a MAME cheat, no button method published) (limited search) | 2026 | 40 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=qwMt9kW4qaM) |
| [The Return of Ishtar (Namco)](#the-return-of-ishtar-namco-1986) | 1986 | "PRG.BY KNIGHT" face (needs the cabinet's test switch) | Previously known (Wayder, June 2026) | earlier | – | real inputs in MAME | – |
| [The Return of Ishtar (Namco)](#the-return-of-ishtar-namco-1986) | 1986 | GAME STUDIO logo (needs the cabinet's test switch) | Previously known (Wayder, June 2026) | earlier | – | real inputs in MAME | – |
| [The Return of Ishtar (Namco)](#the-return-of-ishtar-namco-1986) | 1986 | "©1986 namco" screen (needs the cabinet's test switch) | Previously known (Japanese Wikipedia) | earlier | – | real inputs in MAME | – |
| [Danger Zone (Cinematronics)](#danger-zone-cinematronics-1986) | 1986 | "PROGRAM BY ROBERT LONEY" | Previously known (The Cutting Room Floor) | earlier | – | real inputs in MAME, trackball written by script | – |
| [Clay Pigeon (Exidy)](#clay-pigeon-exidy-1986) | 1986 | Rival makers' names censored as swear words | ★ New egg (not found in the sources checked) (limited search) | 2026 | 40 | real inputs in MAME, gun positions written by script | [watch](https://www.youtube.com/watch?v=37TNUFE7tuU) |
| [Valtric (NMK / Jaleco)](#valtric-nmk--jaleco-1986) | 1986 | "YAMAGUCHI,SAKAMOTO / NAKAMURA ,ORIGAMI" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 40 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=hUiJ1fZHloY) |
| [Valtric (NMK / Jaleco)](#valtric-nmk--jaleco-1986) | 1986 | "PROGRAMMED BY TOMMY NAKASATO" | ★ New egg (text already known from the ROM, The Cutting Room Floor; no trigger published) (limited search) | 2026 | 40 | real inputs in MAME, timed by script | [watch](https://www.youtube.com/watch?v=hUiJ1fZHloY) |
| [Solomon's Key (Tecmo)](#solomons-key-tecmo-1986) | 1986 | TEHKAN LTD spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=jrlrZjWwrks) |
| [Express Raider (Data East)](#express-raider-data-east-1986) | 1986 | SANOMINORU, KITAHARAHA and NOGUCHIMAS spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=ewKGJ_Wm5hQ) |
| [Break Thru (Data East)](#break-thru-data-east-1986) | 1986 | AKINA, MIHO and ETUKO spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=55x8BWI_exo) |
| [Lode Runner IV (Irem)](#lode-runner-iv-irem-1986) | 1986 | A greeting from Mikami, "I made this game", spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Mutant Night (UPL)](#mutant-night-upl-1987) | 1987 | Staff roll | Previously known (Kani Kani Club) | earlier | – | real inputs in MAME | – |
| [Ninja-Kid II (UPL)](#ninja-kid-ii-upl-1987) | 1987 | CREATE STAFF page | Previously known (Kani Kani Club) | earlier | – | real inputs in MAME | – |
| [Shadow Land / Youkai Douchuuki (Namco)](#shadow-land--youkai-douchuuki-namco-1987) | 1987 | "©1987 NAMCO" page (needs the cabinet's test switch) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 39 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=2VZnjjZMa08) |
| [Quester (Namco)](#quester-namco-1987) | 1987 | Copyright picture at switch-on | Previously known (The Cutting Room Floor, Kani Kani Club) | earlier | – | real inputs in MAME | – |
| [Quarterback (Leland)](#quarterback-leland-1987) | 1987 | A player entry that sets nine credits | ★ New egg (not found in the sources checked) (limited search) | 2026 | 39 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=n0guEA5fJ1A) |
| [Psychic 5 (NMK / Jaleco)](#psychic-5-nmk--jaleco-1987) | 1987 | Staff page | Previously known (The Cutting Room Floor, [Arcade History](https://www.arcade-history.com/game/2057/psychic-5)) | earlier | – | real inputs in MAME | – |
| [Tecmo Bowl (Tecmo)](#tecmo-bowl-tecmo-1987) | 1987 | Players turn into cheerleaders on the FINAL page (two codes) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 39 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=j72Sbq5tiaM) |
| [Exzisus (Taito)](#exzisus-taito-1987) | 1987 | "© TAITO CORPORATION 1987" at power-on (needs the Service button inside the cabinet) | ★ New egg (not found in the sources checked; text already listed from the ROM, The Cutting Room Floor) (limited search) | 2026 | 39 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=QUGOCoc1IVM) |
| [Gondomania (Data East)](#gondomania-data-east-1987) | 1987 | AKINA, MIHO, ETUKO, REIKO, ASAMI and MARIA spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Extermination, The Ninja Warriors, The NewZealand Story, Don Doko Don and Liquid Kids (Taito)](#kumagaya-bunsitu-in-five-taito-games-taito-198790) | 1987–90 | KUMAGAYA BUNSITU spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Heavy Barrel and Midnight Resistance (Data East)](#heavy-barrel-and-midnight-resistance-data-east-198789) | 1987–89 | A line with KARASHI and MENTAIKO (spicy cod roe) in it, spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Narc (Williams)](#narc-williams-1988) | 1988 | Design team credit | Previously known (TCRF) | earlier | – | real inputs in MAME; five logic chips missing from the ROM set, replaced with blanks | – |
| [Atomic Robo-Kid (UPL)](#atomic-robo-kid-upl-1988) | 1988 | Programmer's message; COMMAND ENTRY page | Previously known (arcade-history, The Cutting Room Floor) | earlier | – | real inputs in MAME | – |
| [Pro Yakyuu World Stadium (Namco)](#pro-yakyuu-world-stadium-namco-1988) | 1988 | "PROGRAMMED BY JUN AMANAI" | ★ New trigger (mills5 showed the message on screen on 6 November 2026 and reported that its button combination is broken) (limited search) | 2026 | 38 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=tUT7oxKnecw) |
| [Pro Yakyuu World Stadium (Namco)](#pro-yakyuu-world-stadium-namco-1988) | 1988 | Message in the end-of-game newspaper | Previously known (mills5, November 2026) | earlier | – | real inputs in MAME, played by script | – |
| [Cyberball (Atari Games)](#cyberball-atari-games-1988) | 1988 | 15 surnames spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=yVWokygJUH0) |
| [P-47 (NMK / Jaleco)](#p-47-nmk--jaleco-1988) | 1988 | Staff page | ★ New egg (not found in the sources checked) (limited search) | 2026 | 38 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=PMY_c26P83Y) |
| [P-47 (NMK / Jaleco)](#p-47-nmk--jaleco-1988) | 1988 | Refused initials swapped for staff names | Previously known (The Cutting Room Floor) | earlier | – | real inputs in MAME; the swapped name read from memory | – |
| [Legend of Makai / Makai Densetsu (NMK / Jaleco)](#legend-of-makai--makai-densetsu-nmk--jaleco-1988) | 1988 | Refused initials swapped for staff names | Previously known (The Cutting Room Floor) | earlier | – | real inputs in MAME | – |
| [Final Blow (Taito)](#final-blow-taito-1988) | 1988 | Four title-screen messages | ★ New egg (not found in the sources checked) (limited search) | 2026 | 38 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=UFjp75nsuL0) |
| [Kageki (Kaneko / Taito)](#kageki-kaneko--taito-1988) | 1988 | Two cats and a heart on the continue screen | ★ New egg (not found in the sources checked) (limited search) | 2026 | 38 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=PkddTXLfExs) |
| [Kuri Kinton (Taito)](#kuri-kinton-taito-1988) | 1988 | "© TAITO CORPORATION 1988" during play (needs the Service button inside the cabinet) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 38 | real inputs in MAME, played by script | [watch](https://www.youtube.com/watch?v=mur9IelQEy8) |
| [Silk Worm (Tecmo)](#silk-worm-tecmo-1988) | 1988 | TECMO, twice, and HARIMOTO.Y spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=VmoMdkQ1-84) |
| [Cyber Tank (Coreland)](#cyber-tank-coreland-1988) | 1988 | CORELAND TECHNOLO spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=iqyiel8zYN8) |
| [China Gate (Technos Japan)](#china-gate-technos-japan-1988) | 1988 | TULIP, MARCH and GONTA spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [All American Football (Leland)](#all-american-football-leland-1989) | 1989 | Free play at switch-on (a bug) | ★ New find: free play at switch-on (start-up bug, player-triggered) (limited search) | 2026 | 37 | real inputs in MAME | – |
| [Task Force Harrier (UPL)](#task-force-harrier-upl-1989) | 1989 | MASUOSAN, SAZAESAN, NORISUKE, TARACHAN and ANAGOKUN spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=Lu9qX79XMfQ) |
| [SAR - Search And Rescue (SNK)](#sar---search-and-rescue-snk-1989) | 1989 | Hidden names MEG, URI and AYA with a ten-press code: special demonstration, on a level we found no way to reach in ordinary play, and extra objects | ★ New egg (not found in the sources checked) (limited search) | 2026 | 37 | all inputs given by script, in MAME | [watch](https://www.youtube.com/watch?v=IIIUjCRsnUY) |
| [Pig Out (Leland)](#pig-out-leland-1990) | 1990 | A nursery rhyme spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | [watch](https://www.youtube.com/watch?v=4e0cBOgrzMg) |
| [Liquid Kids (Taito)](#liquid-kids-taito-1990) | 1990 | Two hidden pages after GAME OVER, "COPYRIGHT BY KUMAGAYA LABO" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 36 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=uCMU9nJhRu8) |
| [Super Burger Time (Data East)](#super-burger-time-data-east-1990) | 1990 | OMAEWASEKA RASIKAKENA TUTIEIKEYO spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Racing Beat (Taito)](#racing-beat-taito-1991) | 1991 | Three staff texts in the rear-view mirror | ★ New egg (not found in the sources checked) (limited search) | 2026 | 35 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=uXMqaNB65Eo) |
| [Double Axle (Taito)](#double-axle-taito-1991) | 1991 | A brick wall behind the Taito logo | ★ New egg (not found in the sources checked) (limited search) | 2026 | 35 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=9dBBZo6ZxLM) |
| [Thunder Dragon (NMK / Tecmo)](#thunder-dragon-nmk--tecmo-1991) | 1991 | MARUCHANDAYO, IKEZUKENCHAN and WAKAMEKATSUO spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Hacha Mecha Fighter (NMK)](#hacha-mecha-fighter-nmk-1991) | 1991 | ZOUMICHAAN, MONKICHIDA and HANATAROOU spelled out in the default high-score initials | Previously known ([Kani Kani Club, April 2026](https://kani.no.coocan.jp/hachamechafighter/hachamechafighter.htm)): a hidden message, no trigger. New research: the decoded words | – | – | shown by itself in MAME, no inputs | – |
| [RoboCop 2 (Data East)](#robocop-2-data-east-1991) | 1991 | NOMURA, ISHIKAW, INOUE.T and MICHIHO spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |
| [Arabian Magic (Taito)](#arabian-magic-taito-1992) | 1992 | A waving bear after the demo fights | ★ New egg (not found in the sources checked) (limited search) | 2026 | 34 | real inputs in MAME | [watch](https://www.youtube.com/watch?v=kb7sZiQQgE0) |
| [Dino Rex (Taito)](#dino-rex-taito-1992) | 1992 | "BYE-BYE TARABAR" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 34 | real inputs in MAME, played by script | [watch](https://www.youtube.com/watch?v=ajmCdJRLEss) |
| [Ring Rage (Taito)](#ring-rage-taito-1992) | 1992 | The demo ring shakes | ★ New egg (not found in the sources checked) (limited search) | 2026 | 34 | real inputs in MAME | – |
| [GunNail (NMK / Tecmo)](#gunnail-nmk--tecmo-1993) | 1993 | SANCHAN MORIODA KARASHI and BAIRITSU SYSTEM TOUSAICHUU spelled out in the default high-score initials | ★ New hidden message (no trigger) (limited search) | – | – | shown by itself in MAME, no inputs | – |

Trigger found means the earliest published trigger found in the sources checked. Years since release is the difference between the year of release and the year of the new finding, not a claim that nobody knew the egg in between. A dash is used for previously known findings, for the operator screen, for the 27 hidden messages, which have no trigger, for Turbo Tag, which was never released, and for Au, which MAME lists only as a location test.

Real inputs in MAME means the game was played with control inputs, whether scripted or recorded, without changing the game state to make the egg appear. The table notes inputs written into recordings by script and entries read from the ROM only. None has been confirmed on real hardware. See [Candidates](#candidates) for eggs seen only with a memory poke.

## Space Invaders (Taito, 1978)

**Previously known (TCRF, arcade-history):**

In the ROM since 1978; first trigger found in the sources checked: earlier.

**Steps**, during the attract demo: hold **2P Start + Fire + Left + Right**, then **1P Start + Fire + Left**. "TAITO COP" appears under the scores. Left and Right are needed together. Interpretation: that may not be possible on a cabinet with a joystick.

<img src="docs/img/invaders-taito-cop.gif" width="360" alt="Space Invaders attract demo with TAITO COP written under the scores">

*`invaders` in MAME; inputs set by script, nothing poked. Control: with no inputs nothing appears.*

## Fire One (Exidy, 1979)

**★ New egg (credits text known only from the ROM, listed on the Atari Compendium as possible credits) (limited search):**

In the ROM since 1979; first trigger found in the sources checked: 2026.

**The code.** The initials table starts at `$302E`: three letter codes and a little-endian routine pointer per entry. After a
high-score entry, the routine at `$2FF0-$302D` reads the ranked record, checks fifteen entries and calls the match, which
prints inline text. Five of them first call `$3079`: if bit 6 of `(IX+7)` is clear, `$307E-$3082` discards the return
address and leaves the message path. That bit is the **Button 2** level, kept by the input handler at `$080D-$081D`.

| Initials | Routine | What it shows | Button 2 |
|---|---|---|---|
| DBR | `$3083` | HI DAVE / I HOPE / YOU ARE WELL | needed |
| TZM | `$30B4` | HI TED / THE FORCE / IS WITH US! / VERSION OF 4 OCT 79 | needed |
| SKO | `$30EA` | HI SUSAN / HAVE A NICE DAY | needed |
| SKT | `$3113` | HI SUBODH | needed |
| TMI | `$31B4` | FIRE ONE! credits: Technical Magic, Ted Michon, David Rolfe, Susan Ogg, JJ Mallory, "VERSION OF 4 OCT 79" | needed |
| ASS, FUK, TIT | `$3126` | WASH YOUR MOUTH! | not needed |
| GOD | `$313D` | I AM HONORED | not needed |
| DOG | `$3150` | WOOF WOOF | not needed |
| CAT, COW | `$3160`, `$316C` | MEOW!, MOO! | not needed |
| SEX | `$3177` | UNAVAILABLE / AT THIS TIME | not needed |
| RAT | `$319B` | FINK | not needed |
| DEI | `$31A6` | F E I F | not needed |

**Steps** (TMI): start a one-player game, qualify for the high-score table and let the game end. On the initials screen,
select T, M and I with the handle, pressing and releasing Button 1 for each letter. **Hold Button 2 through the
post-entry music and message check.** The credits appear on the left of the game-over screen; their last line gives the
version date, 4 October 1979. DOG, which is not gated, can be used to check an entry: it shows with Button 2 released.

<img src="docs/img/fireone-tmi-pair.gif" width="720" alt="Fire One game-over screen, two copies side by side after the initials TMI: on the left, with Button 2 held, the FIRE ONE credits scroll (Produced by Technical Magic, Directed by Ted Michon, Written by David Rolfe, Animation by Susan Ogg, Music by JJ Mallory, Version of 4 Oct 79); on the right, with Button 2 released, the table of top players showing only TMI">

*Left: Button 2 held through the check. Right: the same entry with Button 2 released: the table, with no credits. Both in MAME,
from paired recordings of legitimate inputs assembled by script (coin, DIP, Start and the buttons recorded; the analogue
paddle positions written into the recording file); playback pokes nothing. Frame 8600. Not yet done by hand.*

Video: [Fire One on YouTube](https://www.youtube.com/watch?v=zaYx_mRpm7s)

**How it was proved.** The base run used the 75-second Game Time DIP, coin at frame 300 and Start at 700; rank 1 came at
frame 6751. The paddle positions that select T, M and I were encoded into the recording by script; on playback they are
written at frames 7256, 7355 and 7454. The table check at frame 8383 read `$827E` as `$40` with Button 2 held and the first
credits line was read at frame 8384; with Button 2 released the same entry read `$827E` as `$00` and the board went back to
attract by frame 9751. A first DOG attempt stored DAG, because the sharp move from D to O crossed the paddle-wrap clamp at
`$082C-$0843`; passing through M fixed it, and it showed WOOF WOOF with Button 2 released. The four
[greetings](#greetings) were replayed in the same way.

### Greetings

**★ New trigger (messages listed on the Atari Compendium, no Button 2 hold) (limited search):**

In the ROM since 1979; first trigger found in the sources checked: 2026.

Follow the TMI steps above with DBR, TZM, SKO or SKT instead. Button 2 must be held through the check, as for TMI.

All four were replayed in MAME, and each showed its message. In a control of each, the same recording with the Button 2 press taken out by script, only the table of top players appeared. As with TMI, the coin, Start and buttons were recorded and the paddle positions that select the letters were written into the recording by script. Playback pokes nothing. Not yet done by hand.

Video: [Fire One on YouTube](https://www.youtube.com/watch?v=TiyxrZ9verY)

### Joke initials

**Previously known (Atari Compendium):**

In the ROM since 1979; first trigger found in the sources checked: earlier.

Follow the initials-entry steps above with one of the jokes in the table; Button 2 is not needed. Only DOG was replayed here.

## Straight Flush (Taito, 1979)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1979; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

A small TAITO logo appears at the top right of the title page. It is built from three spare characters at the end of the game's font.

**Steps**, in attract mode:

1. Hold both Start buttons and press the serve button 16 times.
2. Then hold the serve button and press 2P Start 16 times.

MAME 0.285 maps no control to the serve button (also used to enter letters), which the game reads as bit `$08` of `$800B`. Interpretation: it is the cabinet's button beside the paddle knob. The Start presses were recorded normally; the button was written into the recording by script.

<img src="docs/img/sflush-taito-logo.gif" width="360" alt="Straight Flush title page with a small TAITO logo at the top right of the playfield">

*`sflush` in MAME, from a recording with the serve button written in by script; nothing poked. Control: the same Start presses without the serve button show no logo.*

Video: [Straight Flush on YouTube](https://www.youtube.com/watch?v=DdFIxu4L7Gk) (silent)

## Space Invaders Part II / Deluxe (Taito, 1979)

**Previously known (TCRF, Atari Compendium):**

In the ROM since 1979; first trigger found in the sources checked: earlier.

**Steps**, during the attract demo: hold **2P Start + Fire + Right**, then **1P Start + Fire + Left**. "TAITO CORP." appears under the scores (`invadpt2`, `invadpt2a`, `invadpt2br`, `invaddlx`, `moonbase`; `moonbasea` shows "NICHIBUTSU.").

<img src="docs/img/invadpt2-taito-corp.gif" width="360" alt="Space Invaders Part II attract demo with TAITO CORP. written under the scores">

*`invadpt2` in MAME; inputs set by script, nothing poked. The other sets named were run with the same inputs.*

## Draw Poker HI-LO / HI-LO Double Up Joker Poker (M. Kramer, 1980)

**★ New trigger (the court opinion and Atari Compendium describe the notice after an abnormal button sequence; buttons and hand not published):**

In the ROM since 1981; first trigger found in the sources checked: 2026.

The 1980 release year and the court's autumn 1981 date for encoding the notice describe different dates.

MAME sets `dphl`, `smshilo` and the bootleg `krampcb5`. Intel 8080 at 2 MHz. MAME 0.285, ROMs from 0.277 sets.

**Already published.** The 1986 Andrews opinion credits Robert Battaglia with encoding
the hidden notice in autumn 1981. It describes an abnormal button sequence and accepts
the notice's presence in the defendants' game as conclusive proof of copying. MAME's
`norautp.cpp` historical notes cite the case. Atari Compendium lists the legend and
Joker Poker 54 in its Easter egg contest.
[Court opinion](https://law.justia.com/cases/federal/appellate-courts/F2/783/421/41759/),
[MAME notes](https://github.com/mamedev/mame/blob/master/src/mame/misc/norautp.cpp#L78-L90),
Atari Compendium (Easter Egg Contest).

What the research adds is the exact trigger, read in code and run in MAME.
Hold Stand and Cancel together while a final hand of two pair or better is scored.
The screen reads `M. KRAMER INC.  9-24-80`, with two spaces before the date.
The same trigger works in all three sets, including `krampcb5`.
The link between that bootleg and the historical Joker Poker 54 is not established.

<img src="docs/img/dphl-kramer-legend-pair.gif" width="720" alt="Genuine dphl on both sides. Stand alone gives the ordinary win on the left. Stand plus Cancel shows the Kramer notice on the right. Both continue after release.">

*Left: the same input recording with Cancel blocked at the input port read (Stand only).
Right: Stand + Cancel. All other inputs match. All game state natural, nothing poked.
MAME 0.285, frames 300–702. Both sides continue to the Hi-Lo offer after release.
Made with `kramer/demo_kramer.sh` and `scripts/gif_pair.py`.*

Video: [Joker Poker on YouTube](https://www.youtube.com/watch?v=ZOtipm9JttU)

### Player instructions

1. Insert a coin and press **Deal**. One coin at the default switches suffices.
2. Aim to finish with **two pair or better**. In the recorded deal there were two jacks and two sevens. Press **Hold 3** to select the middle card for replacement, leaving both pairs intact.
3. Press **Draw**. As soon as the replacement starts, press and hold **Stand and Cancel together**. Have both down before the game finishes scoring the hand.
4. Keep both held to read the legend beneath the cards. Release either to let scoring continue. If the opportunity passes, play another qualifying hand.

**Read in code.** The choice of card is specific to this deal. The recurring condition is the final hand rank and the two switches held at the scoring check. There is no sequence counter or minimum hold timer in that check. In attract mode the program does not execute it. Waiting for the Hi-Lo offer is too late.

### Proof in MAME

**Ran in MAME.** Fresh NVRAM and configuration, default switches, single ROM folder, 60 Hz. All game state natural, nothing poked. The driver script changes only MAME button fields. The hand on all three replays was J♦ 7♣ A♥ 7♠ J♠. The INPs include release of the chord and the return to scoring.

**Ran in MAME.** Counting callbacks from one, [kramer_legend.lua](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/kramer/kramer_legend.lua) holds Coin 1 on frames 30 to 34, Deal on 45 to 55, Hold 3 on 260 to 270, Draw on 300 to 309, and Stand plus Cancel on 312 to 580, inclusive. The demo playback mode only takes a snapshot. On two further fresh runs of smshilo, omitting either switch preserved the winning hand and suppressed the legend. `proof/negative-Stand-0000.png` and `proof/negative-Cancel-0000.png`.

The original input recordings are retained privately. The historical Joker Poker 54 has not been positively identified with `krampcb5`.

For the anti-piracy side, see [the Kramer research in arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/kramer-draw-poker.md).

## Space Panic (Universal, 1980)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1980; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

A second "UNIVERSAL" line appears near the foot of the screen. It is stored in scrambled letters: the routine at `$1A13` draws "NATIONAL", writes "IVORS" over five of its letters, then adds a "U" and an "E". It is an ownership mark: see [the Space Panic page in arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/universal-space-panic.md#the-hidden-second-line).

**Steps:** insert a coin, then hold **Button 1 + Right + 1P Start**. To keep the line up, add **Button 2** and let go of Right and Start, holding Button 1 + Button 2. Shown on all six MAME sets: `panic`, `panic2`, `panic3`, `panic4`, `panich` and `panicger`.

| Coin, then the buttons | Control: coin only |
|---|---|
| <img src="docs/img/panic-universal.gif" width="360" alt="Space Panic after a coin, with scrambled letters changing into a second UNIVERSAL line near the foot of the screen"> | <img src="docs/img/panic-control.png" width="360" alt="Space Panic after a coin with no buttons held: PUSH START BUTTON and no second UNIVERSAL line"> |

*`panic` in MAME, from recordings of real inputs; nothing poked. Left: coin, then Button 1 + Right + 1P Start, then Button 1 + Button 2; the GIF is made of snapshots and its timing is not to scale. Right: the same moment with the coin only. The red UNIVERSAL at the top is in both and is not the hidden line.*

Video: [Space Panic on YouTube](https://www.youtube.com/watch?v=IC7eYiyvp_A) (silent)

## Space Dungeon (Taito America, 1981)

**Previously known (TCRF):**

In the ROM since 1981; first trigger found in the sources checked: earlier.

"DESIGNED AND PROGRAMMED BY / REXFORD AYERS BATTENBERG / FOR / TAITO AMERICA CORP" appears on the high-score page.

**Steps**, on the high-score page, each within 40 frames of the one before:

1. Hold both Starts, left stick Up-Left and right stick Down-Right.
2. Left stick Up.
3. 1P Start.
4. Right stick Down.

<img src="docs/img/sdungeon-credit.gif" width="360" alt="Space Dungeon high-score page with the credit DESIGNED AND PROGRAMMED BY REXFORD AYERS BATTENBERG FOR TAITO AMERICA CORP">

*`sdungeon` in MAME; inputs set by script, nothing poked. Also run on `sdungeona`.*

## Universal's operator statistics screen (1981–87)

**Trigger found in the code; one manual checked (Mr. Do's Castle), the others not**

In the ROM since 1981 (Snap Jack, the earliest of the twelve games).

This is an operator screen reached by a secret code, not a developer egg. It shows running hours, time in play, the number of games, and counts of games by play time and by score. The soccer games add income and extra-time figures. No person or company is named on it.

No DIP or service switch was found to open it. One manual has been checked: the [Mr. Do's Castle manual](https://archive.org/details/arcademanual_MrDosCastle_2), read as scanned text on 24 December 2026 and incomplete in places. It describes a self-test started by holding a player button at power-on, and mentions no statistics screen or code. The other games' manuals have not been checked, so the codes may be printed there. A short web search (23 December 2026) found no earlier report.

**Steps:** enter the game's code during the attract demo. There is no time limit between steps. Return the stick to the centre and release a tapped button after each step.

| Games and sets | Code | Works from | To leave |
|---|---|---|---|
| Snap Jack (`snapjack`), Space Raider (`sraider`), Mrs. Dynamite (`mrsdyna`), Mr. Do! prototype (`mrdoy`), Mr. Do's Castle, older sets (`docastleo`, `douni`) | Hold **1P Start + 2P Start** and tap **Right** seven times | attract only | press Left |
| Do! Run Run (`dorunrun`, `dorunrun2`, `dorunrunc`, `dorunrunca`, bootleg `runrun`), Super Pierrot (`spiero`) | **Button 1**, Right, Up, Left, Down; then, holding **Button 1**: Left, Right, Up, Down | attract and credit screen | hold Left |
| Mr. Do's Wild Ride (`dowild`) | **Button 1**, Right, Up, **Button 1**, Left, Down, **Button 1** | attract and credit screen | hold Left |
| Jumping Jack (`jjack`) | **Button 1**, Right, **Button 1**, Down, **Button 1**, Left, **Button 1**, Up, **Button 1** | attract and credit screen | hold Left |
| Kick Rider (`kickridr`) | Holding **Button 1**: Left, Right, Up, Down | attract and credit screen | hold Left |
| Indoor Soccer (`idsoccer`, `idsoccera`, `idsoccert`), American Soccer (`asoccer`) | Left stick: **Button 1**, Left three times, **Button 1**, Right three times, **Button 1** three times | attract and credit screen | hold Left |

The released Mr. Do! sets and the current `docastle` and `docastle2` do not have the screen.

**The counters.** They rise after real games, and are lost at reset or power-off: all were zero after a soft reset in MAME, and these drivers have no non-volatile memory. The running hours then count up again from zero. The screen did not time out within 25 seconds, and the code is not checked during play.

**What was tested.** All 19 sets showed the screen in MAME from real inputs, each with a control: the same inputs without Button 1, or without 2P Start for the codes that hold both Starts, do not bring it up. The counter, reset and leave tests were run on one set of each of the 12 games. The Mrs. Dynamite screen is drawn blue on blue and is barely legible.

<img src="docs/img/kickridr-statistics.gif" width="720" alt="Kick Rider attract demo, then the statistics screen listing operating hours, total plays and counts by play time and score">

*`kickridr` in MAME, from a recording of real inputs; nothing poked. The counts are zero because no game had been played. Control: the same stick moves without Button 1 show no screen.*

| Do! Run Run | Indoor Soccer |
|---|---|
| <img src="docs/img/dorunrun-statistics.png" width="360" alt="Do! Run Run statistics screen with operating hours, total plays and two columns of counts"> | <img src="docs/img/idsoccer-statistics.png" width="360" alt="Indoor Soccer statistics screen with income, extra-time and score counts for two players"> |

*`dorunrun` and `idsoccer` in MAME, from recordings of real inputs; nothing poked.*

## Royal Mahjong (Nichibutsu, 1981)

**★ New find: hidden operator password, not an egg (limited search):**

In the ROM since 1981; first trigger found in the sources checked: 2027.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

This is not a player's Easter egg. It is a password for the operator, entered in the test screen. It shows four numbers from the game's pay-out control. The Pay Out Rate switch is a normal operator setting and is no secret.

**Steps**, in the set `royalmj` (version 1.13), with MAME's control names:

1. Press **Service Mode** (it stays on). Wait about five seconds for the test screen to finish drawing. Keys pressed before that are lost.
2. Press the **P1 Mahjong** keys **N, I, C, H, I, B**, then **P1 Mahjong Double Up**, **P1 Mahjong Take Score**, **P1 Mahjong Double Up**.
3. Set the number to the right of BACK UP to **1981**. P1 Mahjong A, B, C and D each step one digit, first to last. C and B have already moved two digits while the password went in. Set D first and A last: D also means "on", so finishing on D might switch it on at once (read in the code, not tried). BACK UP changes to **PASS UP**.
4. Press **P1 Mahjong D** for on. Nothing on the screen says so, and the last digit moves on to 2. **P1 Mahjong E** switches it off.
5. Press **Service Mode** again to leave. Insert a coin and press **P1 Mahjong Bet**. Four numbers appear under the pay table, and change with each bet.

Interpretation: the first six keys and the last three spell NICHIBUTU, the maker's name, with the Double Up, Take Score and Double Up keys standing in for U, T and U.

**The four numbers**, left to right. Their meanings are read from the code.

| Number | What it is |
|---|---|
| 1st | Credits bet |
| 2nd | Credits paid out |
| 3rd | Credits the game still owes the players: the first number times the pay-out rate, less the second, never below 0. The Pay Out Rate switch sets the rate, from 16/32 to 31/32. The game adds up the rate's halves, quarters and so on down to thirty-seconds, rounding each part down, so the result can be lower than exact arithmetic gives |
| 4th | Where the game starts refusing hands, in han (the points that rank a winning hand). It is set again after each credit bet, to the value of the cheapest hand that, at the current bet, pays more than the third number. 255 means every hand can be paid, 0 that nothing is owed. After a win it says instead whether a double-up can be paid: 1 yes, 0 no |

**What they reveal: pay-out control.** If a tile would complete a winning hand for the player, and the hand is worth the fourth number or more, the game swaps the tile for a random one. It does this in two places: to the player's own draw, before it is shown, and to the computer's discard, as it is thrown. The limit rises as more is owed. No switch setting turns this off.

The idea behind this was already published. A [blog post of 15 March 2009](http://migzou.blog84.fc2.com/blog-entry-238.html), about strip mahjong conversions of Royal Mahjong, says that credit-bet mahjong games of this kind, at the highest pay-out setting, are programmed to swing the odds back to the player after taking a certain number of coins. What this page adds, not found in the sources checked, is the password, the four numbers and how the swap works.

Interpretation: it keeps the pay-out near the operator's setting, and the password lets an operator check on it.

**Proved in MAME**, with inputs given by script and no memory writes. Memory was read to follow what happened.

- The password gives PASS UP, and D switches the numbers on. With the last key wrong (P1 Mahjong Flip Flop), the screen stays at BACK UP and no numbers appear.
- The setting stays on after MAME is started again with its saved memory. E switches it off (seen in memory, not on the screen).
- After nine credits bet at 31/32, the numbers were 9, 0, 7 and 1: 7 owed, because the game rounds each part down separately (4 + 2 + 1, then nothing for the sixteenth and thirty-second).
- The tile swap was run separately, without the password: 105 hands at the lowest switch setting and 105 at the highest, 3 credits a hand, each setting starting from empty memory.

| | Lowest setting (16/32) | Highest setting (31/32) |
|---|---:|---:|
| Winning tiles tested against the limit | 39 | 28 |
| Swapped: player's draw | 10 | 5 |
| Swapped: computer's discard | 12 | 3 |
| Let through | 17 | 20 |

All 67 tests followed the rule. This is one small run, at one bet size and one way of playing, so the counts do not give the odds of anything.

**Read in the code only**, not seen running:

- The numbers after a winning hand, and a second number above 0.
- A limit of 0 (every winning tile refused), and limits of 11, 128 or 255.
- The swap on the extra tile that can be bought after a hand runs out.
- **The double-up.** After a win, if twice the win cannot be paid, the card always falls on the losing side.
- The power-on check clears the saved memory if it fails, which would switch the numbers off.

**Not known:** whether a real board keeps the setting in its battery memory, and what tiles a real board would deal. It was not tried on hardware.

**Other sets.** None of them was run.

- `openmj`, `royalmah`, `janoha`, `janohb`, `janyoup2`, `janyoup2a`, `janyoup2702`, `janputera`: code matches, not run. In the last four sets named, the sum for the fourth number runs extra code that was not read, so its meaning may differ.
- `janoh`, `janputer`: the password code matches, not run. The tile swap calls or uses different code, so the account of the swap may not hold for them.
- `rkjanoh2`: the same routine, but its key labels have moved, so the password cannot be typed.
- `tahjong`: the table and routine were not found. `janyou`: not checked.

<img src="docs/img/royalmj-password-pair.gif" width="720" alt="Royal Mahjong, two runs side by side: on the left, with the password, the test screen says PASS UP and four numbers appear on the betting screen; on the right, with the last key wrong, it stays at BACK UP and no numbers appear">

*Left: `royalmj` with the password. Right: the control, with the last key wrong. Both in MAME, played back from recordings of inputs given by script; nothing poked.*

| PASS UP | The four numbers |
|---|---|
| <img src="docs/img/royalmj-pass-up.png" width="360" alt="The test screen showing PASS UP and 1981"> | <img src="docs/img/royalmj-numbers.png" width="360" alt="The betting screen with the numbers 9, 0, 7 and 1 under the pay table"> |

*Left: the test screen once the password and 1981 are in. Right: the betting screen after nine credits bet, showing 9, 0, 7 and 1. `royalmj` in MAME, nothing poked.*

<img src="docs/img/royalmj-tile-swap.png" width="360" alt="A hand in play with a 4 of circles drawn at the far right, given in place of a winning 6 of bamboo">

*The tile given instead: the 4 of circles, at the far right (N). The tile refused was a 6 of bamboo, which the screen never shows; it was read from memory. With the 7 and 8 of bamboo in hand it would have won, for 4 han (15 credits at a bet of 3), with a limit of 3 and 6 credits owed. From a separate run at the lowest setting, without the password: inputs given by script, nothing poked.*

## Williams' hidden screens

[Dan Gibson's Bubbles find](https://www.youtube.com/watch?v=a0bOGybxpFY) led to this sweep of Williams' games. Ten of them have a hidden screen that the controls bring up. None was found in Defender, Mystic Marathon, Turkey Shoot or Lotto Fun. Nine show Williams' name; Narc's is a design team credit. Why Williams put them there is covered in [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/williams-ownership-screens.md).

Three of the ten are new eggs, with steps not found in the sources checked. Seven were already published. All were run in MAME with control inputs only, starting from [saved settings memory](#saved-settings-memory), with nothing poked. None has been tried on a cabinet.

**Red label Joust needs only two of the three steps.** This repo ran it in MAME. The branch that causes it can be read in revision 1 of the [published Joust source](https://github.com/historicalsource/joust). See [Joust](#joust-williams-1982).

**How to enter the steps.** Hold the listed controls together and nothing else, then move to the next step in one movement. P1 and P2 are the player 1 and player 2 controls. Joust, Joust 2, Splat! and Inferno need two sets of controls held at once, as Narc does, so two people will probably be needed on a real cabinet. Reports from owners are welcome.

### Saved settings memory

These games keep their settings in battery-backed memory, which MAME saves as a file called `nvram`. On a first start that memory is empty. The game writes its factory settings and stops on a page such as "FACTORY SETTINGS RESTORED". In Joust 2 a replay of the recorded inputs from empty memory stayed on that page, and no game began. So each game was started once to get past it.

**How it was made** (MAME 0.285). Joust 2 is the example; use the set name for the others.

1. Make an empty folder, with an empty `nv` and an empty `cfg` folder in it.
2. Start the game once, press nothing, and let it stop by itself after 20 emulated seconds:

   ```
   mame joust2 -rompath <your ROM folder> -nvram_directory nv -cfg_directory cfg -video none -sound none -skip_gameinfo -nothrottle -seconds_to_run 20
   ```

3. MAME writes `nv/joust2/nvram`. Keep a copy of `nv`.
4. Start the game again with a copy of that `nv` folder. It now goes on to its attract pages, and the steps can be entered. Use a fresh copy each time, so that every run starts the same.

**Which settings differ from the factory ones: none.** The file is what the game itself wrote on that first start. No operator menu was opened and nothing was edited.

**Checked on 24 December 2026.** The first start was repeated from empty memory for one set of each of the ten games. Every file was byte for byte the same as the one used for the recordings. The Joust 2 recording was then replayed from its new file, and THIS IS JOUST 2 appeared.

### Stargate (Williams, 1981)

**Previously known (Sean Riddle, 1997):**

Sean Riddle's ["Williams Easter Eggs" page](https://seanriddle.com/egg) gives these steps. They are also in `history.dat`, on arcade-history and in Williams' published source code.

**Steps**, during a game:

1. **Down + Reverse + Thrust + 1P Start**.
2. **Reverse + Fire + 2P Start**.
3. **Down + Thrust + Fire + 1P Start**, then keep **Down** held.

The screen reads "THIS IS STARGATE", "DESIGNED EXCLUSIVELY FOR WILLIAMS ELECTRONICS INC.", "BY EUGENE P. JARVIS AND LAWRENCE E. DEMAR" and a 1981 copyright. Let go of Down and the game reboots. Run on `stargate`.

<img src="docs/img/stargate-hidden-screen.png" width="360" alt="THIS IS STARGATE screen naming Eugene P. Jarvis and Lawrence E. DeMar">

*`stargate` in MAME, real inputs; nothing poked.*

### Robotron: 2084 (Williams, 1982)

**Previously known (Sean Riddle, 1997):**

[Sean Riddle's page](https://seanriddle.com/egg) gives these steps, as do Digital Press and Williams' published source code.

**Steps**, during a game. It does not work from game over, where 1P Start begins a new game. "Move" and "Fire" are the two joysticks.

1. **Fire Up + Move Right + 1P Start**.
2. **Fire Down + Move Up + 2P Start**.
3. **Fire Up + Move Down**, then keep **Fire Up** held.

The screen reads "THIS IS ROBOTRON: 2084", with the same credit to Jarvis and DeMar as Stargate and a 1982 copyright. Let go and the game restarts without the power-on test. Run on `robotron`; the same routine is in the other MAME sets.

<img src="docs/img/robotron-hidden-screen.png" width="360" alt="THIS IS ROBOTRON: 2084 screen naming Eugene P. Jarvis and Lawrence E. DeMar">

*`robotron` in MAME, real inputs; nothing poked.*

### Joust (Williams, 1982)

**Previously known (Glen, nowhereman999, 2020; Joust source code):**

Glen (nowhereman999) quoted all three checks, with the controls in comments, in ["Joust on a CoCo 3?"](https://nowhereman999.wordpress.com/2020/11/22/joust-on-a-coco-3/) (22 November 2020). The routine is in Williams' [published Joust source code](https://github.com/historicalsource/joust).

**Steps**, during a game:

1. **P1 Left + P1 Flap + 1P Start + P2 Right**, for about a second.
2. **P1 Right + 2P Start + P2 Flap**, for about a second.
3. **P1 Left + P1 Flap + P2 Right + P2 Flap**.

The screen reads "THIS IS JOUST.", "DESIGNED BY WILLIAMS ELECTRONICS INC." and a 1982 copyright. It stays while step 3 is held. Let go and the game reboots. Sets: `joust` (green label) and `jousty` (yellow label) need all three steps.

**Red label.** `joustr` needs only steps 1 and 2, then let go. What this repo adds is the run in MAME: the branch itself can be read in the published source. The screen shows briefly and the game reboots. Holding step 3 shows nothing. The source has both forms of the branch, the red label one in revision 1. Interpretation: a slip, corrected in revision 2.

<img src="docs/img/joust-ownership.gif" width="360" alt="Joust game, the three held combinations, then THIS IS JOUST with a Williams 1982 copyright, then the reboot">

*`joust` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held; B1 is Flap. Control: the same recording without P2 Flap in step 2 shows no screen. The control was run on `joust`.*

### Splat! (Williams, 1982)

**★ New egg (not found in the sources checked) (limited search):**

**Steps**, during a game. Each player has a left and a right joystick.

1. **P1 left stick Up + P1 right stick Down + 2P Start**, for about 5 seconds. The code waits about 3 seconds before it looks: in MAME, one 2-second hold did nothing and a 5-second hold worked.
2. **2P Start + P2 left stick Right + P2 right stick Up**, for about a second.
3. **P1 left and right sticks Up + P2 left and right sticks Down**.

The screen reads "THIS IS SPLAT.", "DESIGNED BY WILLIAMS ELECTRONICS INC." and a 1982 copyright. The game's font draws the full stops as "/" and the brackets as ">" and "'". It stays while step 3 is held. Let go and the game reboots. Run on `splat`, the only set. A wrong step sends the routine back, so you can try again in the same game.

<img src="docs/img/splat-ownership.gif" width="360" alt="Splat! character selection and first wave with the combinations held, then THIS IS SPLAT with a Williams 1982 copyright">

*`splat` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held. Here step 1 also starts the game and is kept held until the wave is under way; that part is sped up. Control: the same recording without P2 right stick Up in step 2 shows no screen.*

Video: [Splat! on YouTube](https://www.youtube.com/watch?v=NePmuHs9fAg)

### Bubbles (Williams, 1982)

**Previously known (Dan Gibson, November 2026):**

Dan Gibson gave these steps in the description of [a YouTube video](https://www.youtube.com/watch?v=a0bOGybxpFY) on 23 November 2026, and [Arcade Punks](https://www.arcadepunks.com/williams-bubbles-hides-a-secret-licence-screen-found-after-43-years/) published them on 28 November. They match what the code wants.

**Steps**, during a game. Hold each for at least a second.

1. **Up + Left + 2P Start**.
2. **Down + 1P Start + 2P Start**.
3. **Down + Left + 1P Start**.
4. **Right + 2P Start**.

The screen reads "THIS IS BUBBLES", "DESIGNED BY WILLIAMS ELECTRONICS INC." and a 1983 copyright. It stays while step 4 is held. Let go and the game reboots. Run on `bubbles`, `bubblesr` and `bubblesp`.

<img src="docs/img/bubbles-ownership.gif" width="360" alt="Bubbles game with four combinations held in turn, then THIS IS BUBBLES with a Williams 1983 copyright, then the reboot">

*`bubbles` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held.*

### Sinistar (Williams, 1982)

**Previously known (Jeff Vavasour; Williams Arcade Classics CD):**

[Tyler Schoenke's Sinistar page](http://www.schoenke.com/tyler/sinistar/tricks_n_rumors.html) says Jeff Vavasour put the steps together, Ken Bloch posted them to Usenet, and they are on the Williams Arcade Classics CD as `RETSAE.GGE`.

**Steps**, with one coin a credit:

1. Start a one-player game and fly into a planetoid.
2. Tap **Fire** exactly seven times. Do not fire again or touch another planetoid. Let the game end.
3. At game over, press **2P Start** three times.
4. Insert one coin and press **1P Start**.
5. In that game, with no credits left, press **Sinibomb** once.

Then choose a screen:

- **The team's names:** insert exactly three coins and press **Sinibomb**.
- **"Williams Electronics":** lose the game without firing or touching a planetoid, then press **1P Start** with no coin.

The names screen is a crossword of the team around "WILLIAMS ELECTRONICS". It was reached on `sinistar`, `sinistarc`, `sinistar2` and `sinistarc2`, and seen on screen in `sinistar`. The other screen was run on `sinistar` and, with a shorter sequence, on the prototype `sinistarp`.

| The team's names | "Williams Electronics" |
|---|---|
| <img src="docs/img/sinistar-names.png" width="360" alt="Sinistar crossword of team names around WILLIAMS ELECTRONICS"> | <img src="docs/img/sinistar-williams.png" width="360" alt="Sinistar initials entry page with WILLIAMS ELECTRONICS printed across it"> |

*`sinistar` in MAME, real inputs; nothing poked. A script read memory to time the presses and never wrote it. Control: with six shots in place of seven, no names screen appears.*

### Blaster (Williams, 1983)

**Previously known (SynaMax, May 2026):**

SynaMax posted the same four steps on 2 May 2026, in [an Arcade Museum forum thread](https://forums.arcade-museum.com/threads/new-documentary-coming-soon.562941/).

What this repo adds: which sets have the screen, the 1983 text on it, and what cancels it.

**Steps**, in flight. Button 1 is fire. All are player 1's controls, plus the two Start buttons.

1. **1P Start + Button 1 + Button 2**.
2. **2P Start + Button 2**.
3. **1P Start + Button 1**.
4. **2P Start + Button 1 + Button 2**. This takes about 9 to 15 seconds in MAME runs; hold until the screen appears.
5. Keep **2P Start** held.

The screen reads "THIS IS BLASTER", "DESIGNED EXCLUSIVELY FOR WILLIAMS ELECTRONICS INC.", "BY EUGENE P. JARVIS AND LAWRENCE E. DEMAR" and a 1983 copyright. The `blastero` set has no "designed" or "by" lines. Let go of 2P Start and the game returns to the title page. Run on `blaster`, `blastero` and `blasterkit`. Losing a ship during the long hold cancels it, so start early in a wave.

<img src="docs/img/blaster-ownership.gif" width="360" alt="Blaster in flight with combinations held, then THIS IS BLASTER naming Eugene P. Jarvis and Lawrence E. DeMar">

*`blaster` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held; the long hold is sped up. Control: the same recording without Button 2 in step 2 shows no screen.*

### Inferno (Williams, 1984)

**★ New egg (not found in the sources checked) (limited search):**

**Steps**, during a game. It works only in the first two waves. Hold each of the first three for about two thirds of a second.

1. **1P Start + 2P Start + P1 right stick Up + P2 right stick Up**.
2. **1P Start + 2P Start**.
3. **1P Start + P1 right stick Up**.
4. **P1 right stick Up + P2 right stick Up**.

The screen reads "THIS IS INFERNO", "DESIGNED BY WILLIAMS ELECTRONICS INC.", a 1984 copyright and "ALL RIGHTS RESERVERD", spelt that way in the ROM. It is drawn over the playfield. Let go and the game restarts. Run on `inferno`, the only set.

<img src="docs/img/inferno-ownership.gif" width="360" alt="Inferno first wave, then THIS IS INFERNO with a Williams 1984 copyright drawn over the playfield">

*`inferno` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held. Control: the same recording without 2P Start in step 2 shows no screen.*

Video: [Inferno on YouTube](https://www.youtube.com/watch?v=GRJ7QGn7-28)

### Joust 2 (Williams, 1986)

**★ New egg (not found in the sources checked) (limited search):**

Joust 2 uses the same three steps as [Joust](#joust-williams-1982), whose steps [Glen (nowhereman999) published in 2020](https://nowhereman999.wordpress.com/2020/11/22/joust-on-a-coco-3/). What is new is that they also work in Joust 2.

**Steps**, during a game. The Start buttons are also Joust 2's Transform buttons.

1. **P1 Left + P1 Flap + 1P Start + P2 Right**, for about a second.
2. **P1 Right + 2P Start + P2 Flap**, for about a second.
3. **P1 Left + P1 Flap + P2 Right + P2 Flap**.

The screen reads "THIS IS JOUST 2.", "DESIGNED BY WILLIAMS ELECTRONICS GAMES INC." and a 1986 copyright. It stays while step 3 is held. Let go and the game reboots. Run on `joust2`. Revision 1 (`joust2r1`) was matched by code only.

<img src="docs/img/joust2-ownership.gif" width="360" alt="Joust 2 first wave with the combinations held, then THIS IS JOUST 2 with a Williams 1986 copyright">

*`joust2` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held. Here step 1 also starts the game; part of it is sped up. Control: the same recording without P2 Flap in step 2 shows no screen.*

Video: [Joust 2 on YouTube](https://www.youtube.com/watch?v=woG8qpqs-4g)

### Narc (Williams, 1988)

**Previously known (TCRF):**

TCRF gives the same steps. It was seen in a search summary only; the page was not opened.

**Steps**, on the attract pages with no credits:

1. **P1 Up + Crouch + Fire**, with **P2 Right + Jump + Rocket Bomb**.
2. Keep both joysticks held. Change the buttons to **P1 Fire + Rocket Bomb**, with **P2 Crouch + Rocket Bomb**.

The screen reads "NARC DESIGN TEAM", "NARC REVISION 7.00" and twelve names. It stays up after the controls are released; how it ends was not followed.

Run on revision 7 (`narc`) only. Five small logic-chip dumps are missing from the set used, and blank placeholders let MAME start. No game ROM was changed.

<img src="docs/img/narc-designteam.gif" width="360" alt="Narc high-score page with the combinations held, then NARC DESIGN TEAM with twelve names">

*`narc` in MAME, from a replay of a recording of real inputs; nothing poked. The strip shows what is held. Control: the same recording without P2 Rocket Bomb in step 2 shows no screen.*

## Bagman / Le Bagnard / Super Bagman (Valadon Automation, 1982)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1982; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The screen reads "CE JEU LE BAGNARD A ETE CREE PAR VALADON AUTOMATION" (this game, Le Bagnard, was created by Valadon Automation), and the game freezes. It is an ownership screen: see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/README.md#bagman-valadon-automation-1982).

**Steps:** during play, hold **Up + Button 1 + 1P Start + Coin 1** together. On the Super Bagman sets MAME calls the start input "P1 Button 2". It does not work in attract mode. The colour of the text depends on what the game was doing when it froze, so on some sets it is dark blue on black and it can blink.

<img src="docs/img/bagman-valadon.gif" width="360" alt="Bagman during play, then the message CE JEU LE BAGNARD A ETE CREE PAR VALADON AUTOMATION across the top of the frozen screen">

*`bagman` in MAME, from a recording of real inputs; nothing poked. Control: the same recording without Start and Coin 1 shows no message.*

Video: [Bagman on YouTube](https://www.youtube.com/watch?v=kZjbU3XqnH0)

All 17 MAME sets tested carry the comparison and the text. 14 show it. Three bootlegs on Moon Cresta hardware keep the code but have the call to it replaced with three NOPs.

| Sets | Made by (from MAME) | Result in MAME |
|---|---|---|
| `bagman`, `bagnard`, `bagnarda`, `sbagman`, `sbagman2` | Valadon Automation | shown |
| `bagnardi`, `bagnardio`, `sbagmani` | Valadon Automation (Itisa licence) | shown |
| `bagmans`, `bagmans3`, `bagmans4`, `sbagmans` | Valadon Automation (Stern licence) | shown |
| `bagmanj` | Valadon Automation (Taito licence) | shown |
| `bagmanf` | bootleg on Crazy Kong hardware | shown |
| `bagmanmc`, `bagmanm2`, `bagmanm3` | bootlegs on Moon Cresta hardware | **not shown**: call blanked |

## Zoo Keeper (Taito America, 1982)

The title screen and MAME give 1982; some sources give May 1983 as the release date ([arcade-history.com](https://www.arcade-history.com/?id=3258&n=zoo-keeper&page=detail)). The table uses 1982 to match MAME.

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1982; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The attract demo shows "COPYRIGHT 1982 / TAITO AMERICA / PROGRAMMED BY / JOHN P. MORGAN" for about half a second. The text is stored XOR `$AA`, so a plain search of the ROM does not find it.

**Steps:** during the attract demo, press **Up + Left + Jump + both Starts** together.

It needs Up and Left closed in the same frame, so an 8-way stick, or a 4-way stick passing through a diagonal. MAME defines a 4-way stick. This was shown in MAME with the diagonal written into the recording. Confirmation on a real cabinet is welcome.

<img src="docs/img/zookeep-credit.gif" width="360" alt="Zoo Keeper attract demo with COPYRIGHT 1982, TAITO AMERICA, PROGRAMMED BY JOHN P. MORGAN written over the zoo">

*`zookeep` in MAME; inputs set by script, nothing poked. Control: a run without the chord shows no text. The same code is in `zookeep2` and `zookeep3`.*

Video: [Zoo Keeper on YouTube](https://www.youtube.com/watch?v=GR7b_8pAd5A)

## The Pit (Zilec, 1982)

**★ New find: hidden free game (start-up bug, player-triggered) (limited search):**

In the ROM since 1982; first trigger found in the sources checked: 2026.

Limited search: a short web search on 24 December 2026. See [the sources checked](#prior-art-and-sources-checked).

This is a bug, not a planted secret. The free game goes through the ordinary Start routine, with no special case or flag.

**Steps:** switch on, and press or hold **1P Start** or **2P Start** within the window, with no coin. A free game begins. 2P Start gives a two-player game: in `thepit` it was recorded up to player 2's turn; in the other five sets only the two-player mode was confirmed.

| Sets | Last frame on which Start can go down, in MAME | Window after switch-on |
|---|---|---|
| `thepit`, `thepitj`, `thepitu2`, `thepitu3`, `thehole` | frame 120 (121 fails) | about 1.98 seconds |
| `thepitm` | frame 55 (56 fails) | about 0.91 seconds |
| `thepitu1` | none: it reads the price at frame 3 | none |

Frame 1 is the first frame after switch-on, and the game runs at 60.606 frames a second. The window edges were measured with 1P Start.

**A short press is enough.** Start does not have to be held until the window ends. Pressed at frame 1, it needs three frames in the first five sets and one in `thepitm`. Pressed later, two frames were enough: tried at frame 60 in the first five sets and at frame 40 in `thepitm`.

**DIP switches do not move the window.** Each other setting was tried, one at a time, with the rest at factory settings. The last frame that works stayed the same every time.

- `thepit`: Coinage (all three other settings, Free Play among them), Game Speed, Time Limit, Flip Screen, Cabinet, Lives and Diagnostic Tests.
- `thepitm`: Coinage (all three), Game Speed, Time Limit, Flip Screen and Cabinet, which are all it has.
- `thepitu2`: 3 Coins/2 Credits, Free Play and Diagnostic Tests only.
- `thepitj`, `thepitu3` and `thehole` were run at factory settings only.

On Free Play every game is free, so a later press starts one too.

`thepitu1` looks like a different version of the code; the code does not show which came first.

**Cause.** The game takes the price off the credits before it has read the price from the DIP switches. Zero minus zero passes.

**Real boards.** This was shown in MAME, where the price byte starts at zero. The game never clears that byte, so a real board needs it to power up as exactly zero. Interpretation: it may work often on some boards and never on others. Reports from owners are welcome.

**What does not work.** A reset from the demo does not give a free game, because the price is still in memory. The watchdog tests were poked. With the Diagnostic Tests switch on, Start leads to the test loop instead of a game.

<img src="docs/img/thepit-free-game.gif" width="720" alt="The Pit, two runs side by side with no coin: on the left, with Start held from power-on, a game begins and PLAYER 1 is shown; on the right, with Start pressed at frame 300, no game begins and the demo shows CREDITS 0">

*Left: `thepit` with Start held from power-on, no coin. Right: the same presses with Start at frame 300: no game. Both in MAME, from recordings of real inputs; nothing poked.*

Video: [The Pit on YouTube](https://www.youtube.com/watch?v=1NsLlGx7M1A)

<img src="docs/img/thepit-free-game.png" width="720" alt="Still at frame 1000: on the left a game in progress for PLAYER 1; on the right GAME OVER and CREDITS 0">

*Frame 1000 of the same two runs. Left: the free game in progress. Right: the control, still showing CREDITS 0.*

## Domino Man (Bally Midway, 1982)

**Previously known (Atari Compendium, The Cutting Room Floor):**

In the ROM since 1982; first trigger found in the sources checked: earlier.

A staff page names Scott Morrison (artist), Richard Ditton and Steve Meyer (programmers) and Elaine Ditton (sounds).

**Steps**, with no credits: hold **1P Start + 2P Start** as the title page ends. The Starts are read once, about 17 seconds after switch-on in MAME (`$35BF` in `domino`, `$35D7` in `dominoa`).

<img src="docs/img/domino-staff.gif" width="360" alt="Domino Man title page, then a blue page naming Scott Morrison, Richard Ditton, Steve Meyer and Elaine Ditton">

*`domino` in MAME, from a recording of real inputs; nothing poked. Control: 1P Start alone shows no staff page. Also run on `dominoa`. In MAME only, not tried on a real board.*

## Zzyzzyxx / Brix (Cinematronics, 1982)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1982; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

On the title page, the line "ADVANCED MICROCOMPUTER" changes to **"MIKE K WAS HERE"**.

**Steps**, with no credits:

1. As the ZZYZZYXX logo flies in, hold **1P Start + 2P Start + Down + Button 1**. From switch-on is fine.
2. Keep holding until the Cinematronics badge appears.

The game looks at the controls once each time it draws the title page, just after the last X of the logo lands. In MAME that is one frame, about 5.8 seconds after switch-on, so all four must already be down. Miss it and the next chance comes about 100 seconds later. The first, second and third title pages were all tried, and all work.

**In the code.** `$0FF7` (`$0FCC` in `brix`) adds the three control bytes together. A total of 6 swaps the line. It works in all three sets: `zzyzzyxx`, `zzyzzyxx2` and `brix`.

**Who is Mike K?** The game's own TOP TEN page starts with the initials MJK in first place. The History of How We Play [lists MJK as programmer Mike Knauer](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/). Interpretation: MIKE K is probably him.

<img src="docs/img/zzyzzyxx-mike.gif" width="360" alt="Zzyzzyxx title page: the logo flies in, then MIKE K WAS HERE appears under the Cinematronics badge where ADVANCED MICROCOMPUTER normally stands">

*`zzyzzyxx` in MAME, from a recording of real inputs; nothing poked. Also run on `zzyzzyxx2` and `brix`. Controls: with any one of the four inputs missing, the normal line shows. In MAME only, not tried on a real board.*

Video: [Zzyzzyxx on YouTube](https://www.youtube.com/watch?v=eUjrbKqz_YQ)

## Time Pilot, Atari set (Konami / Atari, 1982)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The initials on the Atari version's SCORE RANKING TABLE spell this:

**ATARI, ARIMA**

**How to read it:** read the first letters from top to bottom, then the last letters. All 10 letters are used. The middle character of every row is a full stop.

All the rows, in order: `A.A`, `T.R`, `A.I`, `R.M`, `I.A`.

ATARI is the company that sold this version, and its name is also printed on the page. Interpretation: ARIMA is a Japanese surname, perhaps someone who worked on the game. Who that was is not known.

The Konami and Centuri versions have other initials, which read straight across: KONAMI, then OOYA, and CENTURI, then ASA. Those are in plain view, so they are not counted.

<img src="docs/img/timeplta-arima.gif" width="720" alt="The Atari version of Time Pilot's SCORE RANKING TABLE with two columns of initials lighting up one letter at a time, while ATARI and ARIMA are written out beside it">

*`timeplta` in MAME, its own SCORE RANKING TABLE; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/timeplta-arima.png" width="360" alt="The Atari version of Time Pilot's title page as the game shows it, with five scores from A.A with 10000 to I.A with 4300">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 9 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 5 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** `timeplta` only. `timeplt`, `timepltc` and the bootlegs `spaceplt` and `spaceplta` have other initials. Seen in MAME only, not on a real board.

## Track & Field / Hyper Olympic (Konami, 1983)

**Previously known (cmonkey, UKVAC, 2016):**

In the ROM since 1983; first trigger found in the sources checked: cmonkey, UKVAC, July 2016.

Track & Field and Hyper Olympic carry a hidden message, first published by cmonkey on the UKVAC forum in July 2016 ("TnF/Hyper
Sports initial entry Easter Eggs"). With every DIP switch On (which includes free play) and a 4-player game whose
players register as ISI, HAR, A·L and ABO, the name-entry screen shows "©KONAMI 1983" and the game stops
(`$F77D`–`$F78A` test the switches at each game start; `$FA2C`–`$FA8E` compare the names and write the message).
It changes nothing else, so it reads as an ownership signature: a way to show that a board runs Konami's code,
which would still work on a straight copy. I've confirmed it from the code and in MAME on `trackfld`, `trackfldc`, `trackfldu`, `hyprolym`, `hyprolyma`, `hyprolymb`, `hyprolymba` and `trackfldnz`.

### Player instructions

1. Set every DIP switch On, including free play.
2. Start a 4-player game.
3. Register the four players as ISI, HAR, A·L and ABO.
4. The name-entry screen shows "©KONAMI 1983" and the game stops.

The trigger is confirmed from code and in MAME; there is no GIF of this particular screen in the source repository. The existing Track & Field GIFs show the copy checks, not the ownership signature.

For the anti-piracy side, see [the Track & Field research in arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/konami-track-and-field.md#konamis-ownership-signature).

## Change Lanes (Taito America, 1983)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1983; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The game is credited to Software and Hardware Innovative Technologies.

**Steps:**

1. Make the high-score table (the default tenth place is 180,986) and enter **S, H, I**.
2. A fourth letter is then allowed. Make it **D**. It replaces the I on screen, so the table reads SHD.
3. Play another game that sets no high score. The table at the end of it draws a small brown picture over that name.

Interpretation: the picture looks like a toilet roll, which fits the initials.

<img src="docs/img/changela-shid.gif" width="360" alt="Change Lanes high-score table with a small brown picture drawn over the name in seventh place">

*`changela` in MAME, from a recording of real digital inputs; nothing poked. To reach the score, Controls was set to joystick and both collision switches were off; the check reads none of them. Control: entering S, H, D in three letters shows no picture.*

Video: [Change Lanes on YouTube](https://www.youtube.com/watch?v=dX088VApuns)

## Journey (Bally Midway, 1983)

**Previously known (arcade-history, StrategyWiki, The Cutting Room Floor):**

In the ROM since 1983; first trigger found in the sources checked: earlier.

A staff page with digitised faces names Richard Ditton, Elaine Ditton, Scott Morrison, Steve Meyer, Cary Mednick, Robert Ploussard and Ashok Charles.

**Steps**, with no credits: wait for the title page with the big face, hold **1P Start + 2P Start** for just over a second, and let go.

**The exact rule, measured here.** The game looks once a frame for the 120 frames (4 seconds) of the title page, and counts the frames with both Starts down. The total must be 30 to 44, which is 1.0 to 1.5 seconds. Totals of 28, 29, 45 and 46 fail; 30, 31, 43 and 44 work. Both Starts must be up when the staff page appears, or it closes at once. Otherwise it stays for 20 seconds. The count is at `$0E76` to `$0E85`, and the test at `$0EA7` to `$0EAC`.

The usual instructions also include Fire and Left. The code does not read them: it keeps only the two Start bits (`$0E78`, `$0E7A`), and holds with and without Fire and Left gave the same results.

<img src="docs/img/journey-staff.gif" width="360" alt="Journey title page with a big face, then a staff page with small digitised faces beside seven names">

*`journey` in MAME, from a recording of real inputs with both Starts down for 36 frames; nothing poked. Control: 1P Start alone shows no staff page. In MAME only, not tried on a real board.*

## Discs of Tron (Bally Midway, 1983)

**Previously known (Arcade Museum forum thread "Hidden messages in roms"):**

In the ROM since 1983; first trigger found in the sources checked: earlier.

The small "(C) 1983 BALLY MIDWAY" in the border of the logo page becomes "(A) BFC DINNERMAN".

**Steps:** have **Fire + Left + either Start** down before the logo page is drawn, about 4 to 5 seconds after switch-on. The published steps use both Starts; one is enough. The check is at `$9BCF` in `dotron`, `$9B8F` in `dotrona` and `$9B9E` in `dotrone`. The prototype `dotronep` does not have it.

<img src="docs/img/dotron-dinnerman.gif" width="360" alt="Discs of Tron logo page with (A) BFC DINNERMAN in the border in place of the copyright line">

*`dotron` in MAME, from a recording of real inputs; nothing poked. Control: Fire + Left with no Start shows the usual copyright line. Also run on `dotrona` and `dotrone`. In MAME only, not tried on a real board.*

## Q*bert's Qubes (Mylstar, 1983)

**Previously known (jrok, Arcade Museum forum):**

In the ROM since 1983; first trigger found in the sources checked: earlier.

A score ending in 5980 with the initials NAB gives 3 free credits, and 3 more if the score enters the second table too. jrok posted this in the thread "Hidden Stuff". What this repo adds: **the third letter is never really checked**, so any letter works after N and A.

**Steps**

1. Finish a game with a score whose **last four digits are 5980**, high enough to be asked for initials. On a fresh machine 5980 itself is enough (read from the code; the recordings used 165,980).
2. Enter **N**, then **A**, then any third letter. The joystick picks a letter and a Start button enters it.
3. The credits go up as the last letter goes in: 3 for each score table the game enters you in. On a fresh machine that is two tables, so 6. No message appears.

**In the code** (`qbertqub`, the only set): `$BD77` calls `$BE92` once the initials are stored. It compares eight bytes of the new table entry with the eight at `$BE8A`, which stand for 5980, a blank and N, A, B. A match adds 3 to the credits (the word at `$7F9`). The test after the comparison asks whether the count ran out, not whether the last byte matched, and the last byte is the third letter.

| Score | Initials | Credits before | Credits after |
|---|---|---|---|
| 165,980 | N A B | 0 | 6 |
| 165,980 | N A A | 0 | 6 |
| 165,980 | N B B (control) | 0 | 0 |

<img src="docs/img/qubes-credits-pair.gif" width="720" alt="Q*bert's Qubes initials entry and score table twice: with the initials NAB on the left the count reads CREDITS 6, with NBB on the right it reads CREDITS 0">

*`qbertqub` in MAME, from recordings of real inputs played by script; nothing poked. Left: N, A, B gives 6 credits. Right, the control: the same game and score with N, B, B gives none. In MAME only, not tried on a real board.*

## Rootin' Tootin' / La-Pa-Pa (Data East, 1983)

**★ New egg (not found in the sources checked) (limited search):**

In the program since 1983; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

With a credit in, a button code writes the maker's name on the screen: "©DECO" at the top and "DATA EAST CORPORATION" in the middle.

**Steps:**

1. Put a coin in. The screen says PUSH START BUTTON.
2. Hold **Up + Button 1**.
3. Still holding them, press **1P Start + 2P Start**, both in the same frame.

A frame is about 1/57 of a second here (57.44 frames a second in MAME), so this is very hard to do by hand. It was done here with recorded inputs, timed by script. If the two Starts are not in the same frame, an ordinary game starts and the credit is spent. When the code works, the credit is not used. On the title page the words stay until the page changes; on the score table that follows they were still there 1,000 frames (17 seconds) later.

The code is read all the time the game waits for a Start, at `$0FDE` to `$0FE9`. This is a DECO Cassette System game, loaded from tape, so the addresses are in memory after loading. The set is `clapapa`. The other set, `clapapa2`, has neither the check nor the text.

<img src="docs/img/clapapa-owner.gif" width="360" alt="Rootin' Tootin' title page with one credit, then (C)DECO at the top and DATA EAST CORPORATION under the title">

*`clapapa` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. Control: the same presses without Button 1 show nothing. In MAME only, not tried on a real board.*

Video: [Rootin' Tootin' on YouTube](https://www.youtube.com/watch?v=j0gnlo25FHI)

## Dragon's Lair (Cinematronics, 1983)

**Previously known (Dragon's Lair Project):**

In the ROM since 1983; first trigger found in the sources checked: earlier. Listed by the [Dragon's Lair Project](http://www.dragons-lair-project.com/games/related/eastereggs.asp).

**Steps**, with a credit in: during the attract scene hold **Up + Left + Sword** and press **Start**. The game then never takes a life. It is the same effect as the operator's own unlimited setting.

**What this repo adds** is which revisions have it.

| Sets | Endless lives |
|---|---|
| `dlaira`, `dlairb`, `dlairc` (revisions A to C) | yes, seen in MAME: no life lost in 13 or more scenes, where the controls lose all five |
| `dlaird`, `dlaire`, `dlairf`, `dlair` (revisions D to F2) | yes, by the code only: they do not start here without the disc |
| the two betas, the European and the Italian sets | no: the check is not in the code |

*In MAME, from recordings of real inputs; nothing poked. Controls: no inputs, and each of the three left out in turn. MAME has no disc picture here, so there is no image. Not tried on a real board.*

## Au (location test) (Tehkan, 1983)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1983; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Three names entered in the score table are replaced by something else:

| Enter | The table shows |
|---|---|
| MICHI and two spaces | PROGRAM&CHARACTER by Michi. |
| BUCHA | BUCHA NO BAKA ! |
| nothing | COPYRIGHT 1983 TEHKAN LTD. |

**Steps:**

1. Finish with a score good enough for the top five. The entries the game starts with are 30,000 each.
2. On the name page, do one of these:
   - enter **M I C H I**, then **two spaces**, then choose **END**
   - enter **B U C H A**, then choose **END**
   - choose **END** at once, with no name
3. When the TOP 5 PLAYERS page comes up, the new text is in place of the name. The first and third are in small yellow letters.

The two spaces after MICHI matter: without them it stays MICHI. The blank name was run with the cabinet switch at Upright, as MAME sets it. In the code it depends on that switch (`$8017`).

"BUCHA NO BAKA !" means roughly "Bucha is an idiot!" (our translation). The Cutting Room Floor identifies BUCHA as Ryuichi Nisizawa in its notes on another Tehkan-era game. It is not settled who Michi is.

**In the ROM.** The check runs when END is chosen (`$5406`).

| Name | Test | Compared with | New text |
|---|---|---|---|
| blank | `$5417` | nothing in the first place | `$546C` |
| MICHI and two spaces | `$5438` | `$549C` to `$54AB`, all 16 places | `$547C` |
| BUCHA | `$5456` | `$54AD` to `$54B1`, the second to sixth places | `$548C` |

BUCHA's first letter is not tested, so by the code any first letter followed by UCHA does the same. Only BUCHA was run. The set is `au`, the only one in MAME, which describes it as a location test.

<img src="docs/img/au-michi.gif" width="360" alt="Au's name page with MICHI entered in first place, then the TOP 5 PLAYERS page, where the name has become PROGRAM&CHARACTER by Michi. in small yellow letters">

*MICHI and two spaces: `au` in MAME, from a recording of real inputs; nothing poked. The GIF is made of three stills and its timing is not to scale.*

Video: [Au on YouTube](https://www.youtube.com/watch?v=nqmamq9a-S4)

| BUCHA | Blank name |
|---|---|
| <img src="docs/img/au-bucha.png" width="360" alt="Au's TOP 5 PLAYERS page with BUCHA NO BAKA ! in first place"> | <img src="docs/img/au-blank-name.png" width="360" alt="Au's TOP 5 PLAYERS page with COPYRIGHT 1983 TEHKAN LTD. in small yellow letters in first place"> |

*`au` in MAME, from recordings of real inputs; nothing poked. In all three runs the score was 34,590, first place, with five ships set by DIP switch. Controls: BUCHI stays BUCHI, and MICHI without the two spaces stays MICHI. In MAME only, not tried on a real board.*

## Ben Bero Beh (Taito, 1984)

**Previously known (TCRF, arcade-history):**

In the ROM since 1984; first trigger found in the sources checked: earlier.

"COPYRIGHT BY KUMAGAYA TSC" appears with a small red bear.

**Steps:** at GAME OVER, hold both Start buttons and press player 1's two buttons together **exactly twice**, within about 1.5 seconds.

<img src="docs/img/benberob-kumagaya.gif" width="360" alt="Ben Bero Beh screen reading COPYRIGHT BY KUMAGAYA TSC above a small red bear labelled TSC">

*`benberob` in MAME, from a recording of real inputs; nothing poked. Control: pressing the two buttons once shows no credit.*

## Gyrodine / Buzzard (Crux, 1984)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1984; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Two messages share one test: both fire buttons held.

**Steps:**

- **"PROGRAMED BY AIM":** in attract mode, hold **Button 1 + Button 2** as the title page draws its text. It replaces the score table.
- **"UNLUCKY MATA KITENE!!":** hold **Button 1 + Button 2** as your last life ends. It replaces "GAME OVER".

Player 1's Button 1 with player 2's Button 2 works too (tested on the `gyrodine` title page). The sets are `gyrodine`, `gyrodinet` (Taito licence) and `buzzard`.

| Title page | Game over |
|---|---|
| <img src="docs/img/gyrodine-title.gif" width="360" alt="Gyrodine title page with PROGRAMED BY AIM in place of the score table"> | <img src="docs/img/gyrodine-gameover.gif" width="360" alt="Gyrodine game over screen reading UNLUCKY MATA KITENE!!"> |

*`gyrodine` in MAME, from recordings of real inputs; nothing poked. Controls: with nothing held the title shows the score table; with Button 1 alone the game ends with GAME OVER.*

Video: [Gyrodine on YouTube](https://www.youtube.com/watch?v=57pYAQ4zJvI) (title message, silent)

Video: [Gyrodine on YouTube](https://www.youtube.com/watch?v=nMBue-K9q5A) (game-over message)

## Demolition Derby (Bally Midway, 1984)

**Previously known (mills5, October 2026):**

In the ROM since 1984; first trigger found in the sources checked: earlier.

mills5 [published the same steps for the main version](https://bsky.app/profile/mills5.bsky.social/post/3mxlzmya5fc2o) on 11 October 2026. The credits text was already known from the ROM, thanks to The Cutting Room Floor.

What this repo adds: the different steps for `demoderm` and `demoderbc`, the exact timing, the code addresses and the controls.

Four pages of credits appear, each with a small digitised picture of a woman, then a larger picture:

1. Artists: Sharon Perry, Brian Colin. Additional support: Marty Broeske, Susan Lohse.
2. Sounds: Bob Libbe, Neil Falconer.
3. Hardware and mechanical support: John Kubic, Silvija Vitrungs, John Boydston, Vito Caporosso.
4. Software and game designer: Jeffry L Nauman.

On `demoderbc` the artists are Sharon Perry, Steve Ulstad and Brian F Colin. Each page stays for 2.7 seconds and nothing holds it longer. The attract pages then carry on by themselves.

**Steps**, with no credits. The page that matters is the title with two cars crashing. The game looks at the controls once, as that title disappears, so hold until it has gone.

| | `demoderb` | `demoderm` | `demoderbc` (four-player table) |
|---|---|---|---|
| Start on | the first title after switch-on or after a game | the same | the **sixth** title: the one after the page "WHEN YOUR CARS DAMAGE GAUGE BECOMES ALL BLACK" |
| Step 1: hold until the title goes, then let go | P1 throttle in **reverse** + P2 throttle **forward** | the same | the same |
| Step 2: on the next crash title, hold until it goes | P1 throttle **forward** + **1P Start** | P1 throttle **forward** + **2P Start** | P1 throttle **forward** only |
| Shortest time from switch-on | about 45 to 63 seconds | about 45 to 53 seconds | about 4 minutes 50 seconds |

In MAME, Button 1 is forward and Button 2 is reverse. A demo derby runs between the two titles and cannot be skipped. If step 2 fails, start again from step 1. A credit cancels everything.

**In the ROM.** Step 1 is tested at `$5449` (`demoderb`), `$546D` (`demoderm`) and `$516B` (`demoderbc`), and step 2 at `$5460`, `$5484` and `$5141`. `$E400` remembers that step 1 was done.

<img src="docs/img/demoderb-credits.gif" width="360" alt="Demolition Derby title page, a demo derby, the title again, then four pages of staff credits with a small picture of a woman and a larger picture at the end">

*`demoderb` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. Control: the same inputs with 2P Start in place of 1P Start show no credits. Also run on `demoderm`, where the control has 1P Start in place of 2P Start, and on `demoderbc`, where the control leaves out Player 2 in step 1. In MAME only, not tried on a real board.*

## Crater Raider (Bally Midway, 1984)

**★ New egg (credits text already known from the ROM, The Cutting Room Floor) (limited search):**

In the ROM since 1984; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The credits text was already known from the ROM, thanks to The Cutting Room Floor. What this repo adds is how to bring it up in the game.

The page reads "PROGRAMMED BY: TOM DIDOMENICO", "GRAPHICS BY: SHARON PERRY", "SOUNDS BY: MIKE BARTLOW". It stays for about 4 seconds, then the title returns.

**Steps**, with no credits: wait for the attract page headed "FIRST BONUS TANK". While it is up, hold **Down + fire + shield + 1P Start + 2P Start** until the page changes.

The controls are read once in each attract loop, as that page ends: about 72 seconds after switch-on, then about every 67 seconds. Holding for the last second or two is enough. In MAME, fire is Button 1 and shield is Button 2. The set is `crater`, the only one in MAME.

**In the ROM.** The five controls are tested one after another at `$2770` to `$2788`. The first one that is up skips the page.

<img src="docs/img/crater-staff.gif" width="360" alt="Crater Raider attract pages ending with FIRST BONUS TANK, then the staff page naming Tom Didomenico, Sharon Perry and Mike Bartlow">

*`crater` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. Control: the same hold without the shield button shows no staff page. In MAME only, not tried on a real board.*

Video: [Crater Raider on YouTube](https://www.youtube.com/watch?v=5N8uPsI7a7s)

## Snake Pit (Bally Sente, 1984)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg. This one has been on the ordinary HIGH SCORES page all along.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The History of How We Play [listed the 16 sets of initials first](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/), in 2023, and said they may be pseudonyms. It does not mention a sentence.

The 16 sets of initials the game starts with spell this:

**PLEASE HELP ME IM A PRISONER IN A VIDEO GAME DESIGN COMPANY**

**How to read it:**

1. Take the third letter of every line, from the bottom of the table to the top: `PLEASEHELPMEIMAP`
2. Then the second letters, bottom to top: `RISONERINAVIDEOG`
3. Then the first letters, bottom to top: `AMEDESIGNCOMPANY`

All 48 letters are used, with none left over. The word spaces are ours.

<img src="docs/img/snakepit-message.gif" width="720" alt="Snake Pit's HIGH SCORES page with its three columns of initials lighting up one letter at a time from bottom to top, third letters first, while the sentence PLEASE HELP ME IM A PRISONER IN A VIDEO GAME DESIGN COMPANY is written out beside the table">

*`snakepit` in MAME, its own HIGH SCORES page; nothing pressed, nothing poked. The colours, the arrow and the words at the sides were added by us. The game does not highlight anything.*

Video: [Snake Pit on YouTube](https://www.youtube.com/watch?v=2eiZ2OyoViU)

**Where to see it:** switch on and wait. In MAME the page comes up about 20 seconds after switch-on and stays for about 10 seconds, with all 16 lines on screen at once. A new high score pushes a line out and breaks the sentence.

**In the ROM:** the table is at `$B48A` in program bank 2, eight bytes a line, and is the same in both sets, `snakepit` and `snakepita`. The third line is AEM; the 2023 article prints ARM. The scores beside the initials fall in even steps, and no pattern was found in them.

The ROM does not say who wrote the sentence. `snakepit` also holds the text "BY LEE ACTOR", which nothing in the game was found to show; `snakepita` does not have it.

Interpretation: 48 letters in order are no accident, so the sentence was put there on purpose.

## Space Ace (Cinematronics, 1984)

**Previously known (Dragon's Lair Project):**

In the ROM since 1984; first trigger found in the sources checked: earlier. Listed by the [Dragon's Lair Project](http://www.dragons-lair-project.com/games/related/eastereggs.asp).

**Steps**, with a credit in: during the attract scene hold **Down + Left + the button** and press **Start**. The game then never takes a life, as in [Dragon's Lair](#dragons-lair-cinematronics-1983).

**What this repo adds** is which sets have it. In `spaceace`, `spaceacea` and `spaceacea2` the inputs set the flag in MAME, and it stayed clear in the controls. That the flag saves lives is read from the code, because the game stalls in MAME before a life is lost. `spaceaceeuro` has the same check, by the code only.

*In MAME, from recordings of real inputs; nothing poked. MAME has no disc picture here, so there is no image. Not tried on a real board.*

## Demolition Derby's score table (Bally Midway, 1984)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The rows of this table, but not the message, were already published by [The History of How We Play](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/) on 14 May 2023. This is separate from the [hidden staff credits](#demolition-derby-bally-midway-1984), which need a trigger and were published by mills5.

The red half of the high-score page the game starts with spells its own title:

**DEMOLITION DERBY**

**How to read it:** in the RED table, read the first letters from top to bottom (DEMOL), then the second letters (ITION), then the third (DERBY). All 15 letters are used, with none left over. The word space is ours.

All the rows, in order. Red: `DID`, `ETE`, `MIR`, `OOB`, `LNY`. Blue: `JLN`, `TIN`, `DLN`, `MIN`, `XXX`. We found no message in the blue ones.

<img src="docs/img/demoderb-table.gif" width="720" alt="Demolition Derby's TODAYS TOP DRIVERS page with the red initials lighting up one letter at a time, down each column, while DEMOLITION DERBY is written out beside it">

*`demoderb` in MAME, its own TODAYS TOP DRIVERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Demolition Derby on YouTube](https://www.youtube.com/watch?v=VgT9QHS_o-0)

<img src="docs/img/demoderb-table.png" width="360" alt="Demolition Derby's TODAYS TOP DRIVERS page as the game shows it, with five blue and five red scores of 10000">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 9 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** `demoderb` shows this table. `demoderm` and `demoderbc` have the same blue rows but different red ones, which do not spell DEMOLITION DERBY. Seen in MAME only, not on a real board. The ROM was not read.

**The cocktail version** (`demoderbc`) has words of its own:

- Its red rows are `BDD`, `AEE`, `LMR`, `LOB`, `YSY`. Read down the same way, they give **BALLY, DEMOS, DERBY**.
- It also has a yellow and a green table, side by side and upside down, for the players on the other side of the cabinet. Two of their lines, read across from yellow to green, spell the designer's name, **JEFFRY NAUMAN**: `JEF` and `FRY`, then `NAU` and `MAN`. The [hidden staff credits](#demolition-derby-bally-midway-1984) give the name as Jeffry L Nauman, software and game designer.

Both `demoderbc` and `demoderm` also hold other first names, which are left out here.

## Zwackery (Bally Midway, 1984)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The rows, but not the message, were already published by [Arcade History](https://www.arcade-history.com/?n=zwackery-model-385&page=detail&id=3262), which also names Brian Colin and Emil S. Golen as designers.

The ten pairs of initials on the high-score page the game starts with spell two names:

**BRIAN COLIN** and **EMILS GOLEN**

**How to read it:** take places 1 to 5 and read the first letters from top to bottom (BRIAN), then the second letters (COLIN). Do the same with places 6 to 10: EMILS, then GOLEN. All 20 letters are used, with none left over.

All the rows, in order: `BC`, `RO`, `IL`, `AI`, `NN`, `EG`, `MO`, `IL`, `LE`, `SN`.

Interpretation: EMILS GOLEN is Emil S. Golen, with the middle initial run on to the first name.

<img src="docs/img/zwackery-names.gif" width="720" alt="Zwackery's high-score page with the pairs of initials lighting up one letter at a time, while BRIAN, COLIN, EMIL S and GOLEN are written out beside it">

*`zwackery` in MAME, its own high-score page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Zwackery on YouTube](https://www.youtube.com/watch?v=UNZ773rsaNA)

<img src="docs/img/zwackery-names.png" width="360" alt="Zwackery's high-score page as the game shows it, with ten pairs of initials, scores from 500000 to 10000 and ranks from ZWACKMASTER to AMATEUR">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 24 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** `zwackery`, the only set in MAME. Seen in MAME only, not on a real board. The ROM was not read.

## Wiz Warz (prototype) (Mylstar, 1984)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The rows, but not the message, were already published by [Arcade History](https://www.arcade-history.com/?n=wiz-wars&page=detail&id=3462), which names Fred Darmstadt as designer.

The last eight sets of initials on the high-score page the game starts with, read backwards, spell this:

**DESIGNED BY FRED A DARMSTADT**

**How to read it:** start at the last letter of place 21 and read backwards, right to left and upwards, to the first letter of place 14: DES, IGN, EDB, YFR, EDA, DAR, MST, ADT. The word spaces are ours.

All the rows, in order: `DAN`, `LEE`, `DUN`, `DIS`, `LUV`, `AL`, `BA`, `DRI`, `NKC`, `OKE`, `TAK`, `E A`, `WIZ`, `TDA`, `TSM`, `RAD`, `ADE`, `RFY`, `BDE`, `NGI`, `SED`.

Places 1 to 13 read forwards, straight down the rows. Interpretation: "DAN LEE DUN DIS, LUV ALBA, DRINK COKE, TAKE A WIZ".

<img src="docs/img/wizwarz-designer.gif" width="720" alt="Wiz Warz's HALL OF HONOR page with the initials from place 21 back to place 14 lighting up one letter at a time, while DESIGNED BY FRED A DARMSTADT is written out beside it">

*`wizwarz` in MAME, its own high-score page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Wiz Warz on YouTube](https://www.youtube.com/watch?v=KAPjYkJpHQ8)

<img src="docs/img/wizwarz-designer.png" width="360" alt="Wiz Warz's HALL OF HONOR page as the game shows it, with 21 places from DAN with 10000 to SED with 80">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page is up about 3 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** `wizwarz`, the only set in MAME. The game was never released. Seen in MAME only, not on a real board. The ROM was not read.

## Bomb Jack (Tehkan, 1984)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots of this table were already online. Only the reading is new.

The initials on the high-score page the game starts with spell the name of its maker:

**TEHKAN LTD.**

**How to read it:** read the first letters from top to bottom. The full stop is the first character of place 10. The second letters repeat the first. The word space is ours.

All the rows, in order: `T.T`, `E.E`, `H.H`, `K.K`, `A.A`, `N.N`, `L.L`, `T.T`, `D.D`, `...`.

Tehkan is the name Tecmo used before. The maker's name is also at the bottom of the same page, in plain sight. [Solomon's Key](#solomons-key-tecmo-1986) hides the same words.

<img src="docs/img/bombjack-tehkan.gif" width="720" alt="Bomb Jack's BEST PLAYERS page with the first letter of each line lighting up in turn, while TEHKAN LTD. is written out beside it">

*`bombjack` in MAME, its own BEST PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Bomb Jack on YouTube](https://www.youtube.com/watch?v=PV3pI4MbhFw)

<img src="docs/img/bombjack-tehkan.png" width="360" alt="Bomb Jack's BEST PLAYERS page as the game shows it: ten scores of 10000, with the initials T.T, E.E, H.H, K.K, A.A, N.N, L.L, T.T, D.D and three full stops">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 21 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** all four show the same table: `bombjack`, `bombjack2`, `bombjackt` and the bootleg `bombjackbl`. Seen in MAME only, not on a real board. The ROM was not read.

## SEX-name replies (Taito, 1984–86)

**Previously known (TCRF notes most Taito games replace SEX in the score table):**

In the ROM since 1984; first trigger found in the sources checked: earlier.

**Steps:** enter **SEX** as your name.

| Game and set | What it shows |
|---|---|
| Field Day (`fieldday`, `undoukai`, 1984), name screen at the start | XXX, with a sound and a pause |
| The Fairyland Story (`flstory`, `flstoryo`, 1985), high-score table | H ! |
| Halley's Comet (all five sets, 1986), BEST 5 table | H ! |
| N.Y. Captor (`nycaptor`, 1985), name board (shoot the letters) | three small round symbols, after a flash of colour |

| Field Day | The Fairyland Story |
|---|---|
| <img src="docs/img/fieldday-sex.gif" width="360" alt="Field Day scoreboard showing XXX as the player's name"> | <img src="docs/img/flstory-sex.gif" width="360" alt="The Fairyland Story best five with H ! in second place"> |
| **Halley's Comet** | **N.Y. Captor** |
| <img src="docs/img/halleysc-sex.gif" width="360" alt="Halley's Comet BEST 5 with H ! in first place"> | <img src="docs/img/nycaptor-sex.gif" width="360" alt="N.Y. Captor best five with three round symbols as the first name"> |

*All in MAME, from recordings, nothing poked. N.Y. Captor's gun positions were written into the recording by script. Operator switches were used in some games to reach the score (N.Y. Captor, Halley's Comet and The Fairyland Story); the name checks do not read them.*

## Return of the Invaders (Taito, 1985)

**Previously known (Gaming Hell, TCRF): the credits trigger. New research: exactly which inputs are required and when, confirmed across all six MAME sets.**

In the ROM since 1985. Gaming Hell published the two-stage trigger in November 2026, crediting TCRF.
Gaming Hell: https://www.gaminghell.co.uk/ReturnOfTheInvaders.html

The game's main ROM holds four lines that nothing in normal play shows: **NOBUO KODERA, AKIRA NAKAKUMA, HIKARU KASAHARA
and COMIX LTD. 1985**. Another block holds "Programed by NAKAKUMA AKIRA V 1.0
(85.3.15)": only the surname is read (the main code compares it with `$7B00` to hook in a diagnostic ROM, as MAME's
driver notes). The strings are identical in all six sets; the bootlegs kept the routine byte for byte.

**Steps.** The six-input press only arms the credits; 2P Start at the next screen change shows them.

1. In attract mode, press all six together once: **P1 Left, P1 Fire, 1P Start, P2 Left, P2 Fire and 2P Start**. The routine
   at `$04BA` needs all six at once, and stores the key `$9969-$996A = AA 55`.
2. Let go.
3. Have **2P Start** down, with Left, Right and Fire released on both players, when the attract screen next changes. It does
   not need to stay held in between. The routine at `$1DAE` then prints the four lines for the length of that screen's
   delay.

Holding all six right through does not work, because Left and Fire must be released at step 3. Leaving out any one of the
six never armed it (six runs on `retofinv`). The shortest form above was tested on `retofinv` and `retofinvb1`. The form
with 2P Start kept held after step 1 was run in all six sets.

In MAME no memory is poked. The inputs came from a Lua script held through MAME's own recording and replay; the
recording replays to the same read at frame 989 and a no-input control shows nothing. A tap on the tile RAM of both CPUs
caught a planted "KODERA" and the real combination, and caught nothing in three minutes of plain attract or of attract
with Service 1 and Tilt pulsed. The strings were read at frames 989 (`retofinv`), 986 (`retofinvb`, `retofinvb1`) and 951
(`retofinvb2`, `retofinvb3`, `retofinvbv`).

<img src="docs/img/retofinv-credits.gif" width="360" alt="Return of the Invaders attract mode, then the four staff lines NOBUO KODERA, AKIRA NAKAKUMA, HIKARU KASAHARA and COMIX LTD. 1985 on a black screen">

*Genuine `retofinv` in MAME, from a replayed recording of real inputs (six inputs held at frames 500 to 559, then 2P Start
kept held); nothing poked. The credits appear at frame 989. The captions follow the recorded schedule. The recording is not committed.*

## Super Speed Race Junior (Taito, 1985)

**★ New egg (history.dat gives only the text's address) (limited search):**

In the ROM since 1985; first trigger found in the sources checked: 2026.

**The code.** The roll is drawn by the routine at `$3A39`, whose only caller is the game-end screen code at `$1165`. It holds
12 records (screen address, attribute, text): "DEVELOPMENT STAFF", "<PRODUCE>", "JUNJI YARITA", "<HARD WARE>", "AKIRA IWAI",
"<SOFT WARE>", "HIROSHI TINA", "TAKASHI KURIYAMA", "JOHNNY ANKOBA", "<SOUND>", "NAOTO YAGISHITA" and "HISAYOSHI OGURA".
Nothing else loads the routine or its table. The game-end code scrolls it for about 512 frames.

**The gate** (`$10E8-$10F4`): the roll is drawn only if the credit counter `$E160` is 0 **and** `$E2E8` equals exactly 3.
Otherwise the code jumps on to the normal return to attract.

- `$E2E8` is written in one place, an `INC` at `$235E`, run when object slot 2 (another vehicle) leaves the screen and
  `$E2E9` is exactly 7. `$E2E9` is then cleared.
- `$E2E9` counts side contacts with that slot-2 vehicle, one per push. The push timer `$E2DE` pushes the other vehicle sideways
  for about 104 frames, so bumps cannot come faster than that.
- Which slots appear depends on the course. At default DIPs (Normal difficulty, control type 1, which gives course 3) slot 2
  never appears, so **the roll cannot be earned at the default settings**.

**Steps** (classification: shown by a real trigger, as a DIP setting plus game state):

1. Set the Difficulty DIP to Difficult with Controls Type 1 (course 4), or any other setting that gives course 1, 4 or 6.
2. In one game, side-bump the same slot-2 vehicle **exactly 7 times** before it leaves the screen (a green motorcycle in the
   recorded run). Do this for **3 separate vehicles, and no more**: a fourth makes the count 4 and the roll is lost. Eight
   bumps on one pass do not count.
3. Let the game end with **no credits left**. The roll scrolls up before the title screen.

**How it was proved.** The proof is a recording of legitimate inputs, assembled by script: the coin was recorded live
through MAME's recorder; the pedal, the DIP and the steering were written into the recording file by script (MAME 0.285's Lua
`set_value` on this analogue pedal writes into the coin and tilt bits instead, so the pedal had to be written into the file). The
steering values came from a bot that read RAM to decide where to steer. On playback the only script reads memory and watches
writes: it sets no input and pokes nothing. Playback: `$E2E8` is 1 at frame 1855, 2 at 3187 and 3 at 5142, stays 3, and the
roll's first letter is written to `$C130` at frame 8362. Controls: the same recording with no steering never moves `$E2E8`
and never draws the roll in 15,000 frames; with default DIPs and `$E2E8` **poked** to 3 at frame 2000 the roll does appear at
the game end (frame 9466), so the difficulty setting only matters because it decides whether slot 2 is used.

<img src="docs/img/ssrj-staff-roll.gif" width="360" alt="Super Speed Race Junior game-over screen with the DEVELOPMENT STAFF roll scrolling up: PRODUCE Junji Yarita, HARD WARE Akira Iwai, SOFT WARE Hiroshi Tina, Takashi Kuriyama, Johnny Ankoba, SOUND Naoto Yagishita, Hisayoshi Ogura">

*Super Speed Race Junior in MAME: the staff roll at the end of a game with no credits left, from a recording of
legitimate inputs assembled by script (coin recorded live; pedal, DIP and steering written into the file); playback pokes
nothing. Difficult DIP, Type 1 controls (course 4); three slot-2 vehicles bumped exactly seven times each. This is an
every-second-frame copy of the original capture, reduced to 64 colours. Not yet done by hand.*

Video: [Super Speed Race Junior on YouTube](https://www.youtube.com/watch?v=OD2G6WiZx4Q)

## The Fairyland Story (Taito, 1985)

**Previously known (TCRF):**

In the ROM since 1985; first trigger found in the sources checked: earlier.

**Steps:** insert a real coin, play, and leave no credits. Hold player 1's **Button 1** as the game ends, or after finishing your name on the high-score screen. The staff roll plays. A service credit does not count.

<img src="docs/img/flstory-staff.gif" width="360" alt="The Fairyland Story staff roll listing names beside a tower of blocks">

*`flstory` in MAME, from a recording of real inputs; nothing poked. Control: without the button the normal title shows. Also run on `flstoryo`.*

## Typhoon Gal (Taito, 1985)

**Previously known (TCRF):**

In the ROM since 1985; first trigger found in the sources checked: earlier.

Onna Sanshirou: rude words and six staff names get their own replies in the ranking table.

**Steps:** score more than the lowest entry (55,000) and enter the name. ♥ and ★ are the heart and star on the letter grid.

| Name entered | Table shows |
|---|---|
| H.ARASHI♥★ | DARUI ! |
| S.KATO♥★♥★ | SHUJI ! |
| K.YAMADA♥★ | BAKABON ! |
| T.NAKASE♥★ | TAKAFUMI.N |
| Y.TANAKA♥★ | FUJISHIRO. |
| ♥ KURANAGA | SATOSHI.K |

<img src="docs/img/onna34ro-arashi.gif" width="360" alt="Typhoon Gal best ten table with DARUI ! in first place">

*`onna34ro` in MAME, from a recording of real inputs; nothing poked. The Invulnerability switch was on while the score was built; the name check does not read it. Control: H.ARASHI without the symbols stays as typed.*

## Lady Master of Kung Fu / Nunchackun (Kaneko / Taito, 1985)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1985; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Every remaining credit is wiped, along with any part-paid coins.

**Steps:** with credits in, hold player 1 **Up + Button 1** while pressing Start. The game starts and no credits are left after it. Interpretation: possibly a developer shortcut; an operator function is another reading.

<img src="docs/img/ladymstr-credit-wipe.gif" width="360" alt="Lady Master of Kung Fu started with four coins in; after the game the title sequence returns with no credits">

*`ladymstr` in MAME, from a recording of real inputs; nothing poked: four coins, then the chord with Start; the count goes from 4 to 0. Control: holding Up only takes it from 4 to 3. Also run on `ladymstra` and `nunchaku`.*

Video: [Lady Master of Kung Fu on YouTube](https://www.youtube.com/watch?v=H-QVCD7vniI)

## Turbo Tag (prototype) (Bally Midway, 1985)

**★ New egg (credits text already known from the ROM, The Cutting Room Floor) (limited search):**

In the ROM since 1985; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The credits text was already known from the ROM, thanks to The Cutting Room Floor. What this repo adds is how to bring it up in the game.

Turbo Tag is an unreleased prototype. The title page carries a 1985 copyright.

The page reads: programming by Steve Meyer, graphics by Scott Morrison, sounds by Novak, design by Shannon Donnelly, Sam Palahnuk and Steve Radosh, support Robert Patton. It stays for about 4 seconds, then the demo carries on.

**Steps**, with no credits and the gear shift in forward: on the title page, hold all five buttons, **both triggers + both thumb buttons + the centre button**, until the page goes.

The thumb buttons are also 1P Start and 2P Start. The controls are read once, as the title page ends: about 10 seconds after switch-on, then about every 2 minutes 20 seconds. The set is `turbotag`, the only one in MAME.

**In the ROM.** The check is at `$710D` to `$7124`: no credits, all five buttons down, and the gear shift not in reverse.

<img src="docs/img/turbotag-staff.gif" width="360" alt="Turbo Tag title page, then a page of staff credits from Steve Meyer to Robert Patton, then the demo">

*`turbotag` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. Control: the same hold without the centre button shows no staff page. In MAME only, not tried on a real board.*

Video: [Turbo Tag on YouTube](https://www.youtube.com/watch?v=_5tAetmxqnw)

## Combat (Exidy, 1985)

**Previously known (The Cutting Room Floor):**

In the ROM since 1985; first trigger found in the sources checked: earlier.

Survive a mission without destroying anything you were sent to destroy, and the game beeps in Morse code: **KEN NICHOLSON**.

**Steps:**

1. Start a game and play the first mission. Shoot the enemies so that at least one of your allies gets through.
2. **Never press Action** (the Start button), so no objective is destroyed.
3. The game says YOU SURVIVED, COUNTRY NOT LIBERATED. The Morse code starts at once and runs on under the USE ACTION (START) BUTTON page.

What this repo adds:

- **It plays in full once a game.** The second time, it is cut off after about 2 seconds.
- **Destroying some of the objectives gives a cut-off start of it.** With one of three destroyed, only KEN NI was heard. Destroy them all and another sound plays instead.
- **Any mission with an objective should do.** That is from the code; two missions were played.
- **Combat's sister game Catch-22 holds the same Morse code**, but its allies attack by themselves. It was not heard there in any run.

**In the ROM.** The mission's end is at `$82BD`: it counts the objectives still standing and asks for sound `$04`. That sound plays two samples, a short tone and a long one. The set is `combat`; Catch-22 is `catch22`.

<img src="docs/img/combat-morse.png" width="720" alt="Combat's YOU SURVIVED screen with 3 objectives left, the USE ACTION (START) BUTTON page, and the recorded sound wave with KEN NICHOLSON in Morse code under it">

*`combat` in MAME, from a recording of real inputs; nothing poked. The gun was aimed by a script, and its positions were written into the recording. The letters were read from the recorded sound by a script. Control: the same mission with one city bombed. In MAME only, not tried on a real cabinet.*

## City Connection (Jaleco, 1985)

**Previously known (Kani Kani Club):**

In the ROM since 1985; first trigger found in the sources checked: earlier. Published by [Kani Kani Club](https://kani.no.coocan.jp/others/others.htm) (in Japanese), who also say that a corrected version exists.

**Steps**, on the title page with no credits: hold **1P Start** and put a coin in. Stage 1 begins with the title still on the screen, behind the road. This is a fault, not a hidden page.

What this repo adds:

- **The cause.** A coin normally brings up a PUSH 1 PLAYER BUTTON page, and drawing that page clears the title. With Start already held, the code credits the coin (`$F0D3`) and starts the game (`$F17E`) in the same pass, so the page is never drawn.
- **Which sets.** Only `citycona` does it. `citycon` and `cruisin` are corrected: at the start of a stage they clear most of the text screen (`$10A0` to `$151B`), where `citycona` clears only the last part (`$1504` to `$151B`).
- **The score table does it too.** With the TOP 10 page up, that page is left behind in the same way. During the demo the start is clean.

<img src="docs/img/citycona-title.gif" width="360" alt="City Connection stage 1 with the pink City Connection title, INSERT COIN and JALECO still showing behind the road">

*`citycona` in MAME, from a recording of real inputs; nothing poked. Control: the same coin with Start pressed afterwards gives a clean stage. The same inputs in `citycon` also give a clean stage. In MAME only, not tried on a real board.*

## Ping-Pong King (Taito America, 1985)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots of this table were already online. Only the reading is new.

The first letters on the high-score page the game starts with spell this:

**PING.PONG**

**How to read it:** read the first character of each line from top to bottom, places 1 to 9. The full stop is in place 5. Place 10, `BA`, is left over.

All the rows, in order: `PPM`, `ICE`, `NOT`, `GXY`, `.VH`, `PIA`, `OXY`, `NOA`, `GOT`, `BA`.

<img src="docs/img/ppking-title.gif" width="720" alt="Ping-Pong King's HI-SCORE RANK TABLE page with the first letter of places 1 to 9 lighting up in turn, while PING.PONG is written out beside it">

*`ppking` in MAME, its own HI-SCORE RANK TABLE page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Ping-Pong King on YouTube](https://www.youtube.com/watch?v=VooF7iK0Mlg)

<img src="docs/img/ppking-title.png" width="360" alt="Ping-Pong King's HI-SCORE RANK TABLE page as the game shows it, with ten places from PPM to BA">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 18 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** `ppking`, the only set in MAME. Seen in MAME only, not on a real board. The ROM was not read.

## Halley's Comet (Taito America, 1986)

**Previously known (TCRF):**

In the ROM since 1986; first trigger found in the sources checked: earlier.

A hidden ten-line staff list. **Steps:** when an area opens (RESCUE THE ... FROM THE COMETS !), fly to the top of the screen before the planet scrolls away: "DO NOT ERASE !" appears. Do the same with **player 2's fire button held** and the line changes with the area: areas 1, 4, 7 and so on up to 28.

| Animation | All ten lines |
|---|---|
| <img src="docs/img/halleysc-donot-erase.gif" width="360" alt="Halley's Comet opening message with DO NOT ERASE ! above it"> | <img src="docs/img/halleysc-staff-all.png" width="360" alt="The ten hidden lines of the Halley's Comet staff list, one per area"> |

*`halleysc` in MAME, from recordings of real inputs; nothing poked. Later areas were reached with the game's own Start Area, Invincibility and Infinite Lives switches, which the staff code does not read. The area 4 line also shows on `halleysc87`, `halleyscj` and `halleyscja`.*

## KiKi KaiKai / Knight Boy (Taito, 1986)

**Previously known (TCRF, arcade-history):**

In the ROM since 1986; first trigger found in the sources checked: earlier.

**Steps:** let a game end with no credits left and hold **Up and nothing else** as GAME OVER finishes. A small red bear appears on the title page. Put a coin in while it shows and start: the game gives one life more than the switch setting.

<img src="docs/img/kikikai-extra-life.gif" width="360" alt="KiKi KaiKai title page with a small red bear in a green field above the TAITO logo">

*`kikikai` in MAME, from a recording of real inputs; nothing poked. Control: letting go of Up just before the test shows no bear and no extra life. Also run on `knightb`.*

## Land Sea Air Squad / Storming Party (Taito, 1986)

**Previously known (TCRF):**

In the ROM since 1986; first trigger found in the sources checked: earlier.

**Steps:** after ROUND n CLEAR, with the stick centred as the round clears, enter one of these before the soldier walks on. U, D, L and R are the stick directions.

| Code (11 moves) | Result |
|---|---|
| U U R R R D D D D D D | Taito copyright line and 10 points |
| U D R L U D R L D D D | "KEY WORD 2.3.6" and 7,770 points |
| L U D R R U L U L D D | "POWER UP !!" and 30 points |

| Copyright line | KEY WORD |
|---|---|
| <img src="docs/img/lsasquad-original.gif" width="360" alt="Round clear screen with the Taito America copyright and ORIGINAL GAME"> | <img src="docs/img/lsasquad-keyword.gif" width="360" alt="Round clear screen with KEY WORD 2.3.6"> |
| <img src="docs/img/lsasquad-powerup.gif" width="360" alt="Round clear screen with POWER UP !!"> | |

*`lsasquad` in MAME, from recordings of real inputs; nothing poked. Round 1 was played with the Invulnerability switch on; the code check does not read it. Also run on `storming`.*

## Slap Fight / Alcon (Toaplan / Taito, 1986)

**Previously known (Lost in Translation, arcade-history, shmups wiki):**

In the ROM since 1986; first trigger found in the sources checked: earlier.

**Steps:**

- **Zero-score power-up:** score nothing at all, then lose the ship. The next one arrives with wings, side shots, shield and 1,000 points. In area 4 or later the game also jumps far ahead with a large bonus.
- **SPEED lit:** hold exactly **Up + Right + both buttons** as a ship appears.
- **10,000 points:** hold exactly **Down + Left + Button 2** as the first ship appears. The score on screen changes when you next score.

| Zero-score warp | SPEED lit |
|---|---|
| <img src="docs/img/slapfigh-warp.gif" width="360" alt="Slap Fight ship arriving fully equipped with the score at 180,000"> | <img src="docs/img/slapfigh-star.gif" width="360" alt="Slap Fight first ship with SPEED already lit in the power-up bar"> |
| <img src="docs/img/slapfigh-score.gif" width="360" alt="Slap Fight score reading 10,500 early in the first area"> | |

*Top left: zero-score warp. Top right: SPEED chord. Below: 10,000 bonus. `slapfigh` in MAME, from recordings made by a script that reads memory to steer and presses only the controls; nothing poked. The warp was also run on the other five sets and both chords on `alcon`.*

## XX Mission (UPL, 1986)

**★ New egg (credits known from the ROM and a MAME cheat, no button method published) (limited search):**

In the ROM since 1986; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The credits were already known from the ROM and from a MAME cheat. What this repo adds is how to open the page with the game's own buttons.

The page names Tsutomu Fuzisawa (game design), Satoru Kinjo (software design), Tsutomu Fuzisawa and Akemi Tsunoda (character design), Tsutomu Fuzisawa and Kiyoshi Yokoyama (sound) and Takashi Hayashi (data), and is dated 1986. 8. 28. It stays for 60 seconds, with music.

**Steps**, with no credits, in the first of the four attract demos (the logo stays over the moving landscape):

| Press | Seconds into the demo |
|---|---|
| **Button 1** | 1.6 to 2.1 |
| **1P Start + 2P Start + Button 1 + Up + Left**, all in the same frame | 8.0 to 8.5 |
| **1P Start + 2P Start + Button 2 + Down + Left**, all in the same frame | 16.6 to 17.1 |
| **Button 1** | within 2.1 seconds of the last press |

The demo starts 10.8 seconds after switch-on and comes round every 3 minutes 44 seconds. All five controls of a chord must go down in the same frame. A frame is 1/60 of a second (60 frames a second in MAME), so this is very hard to do by hand. It was done here with recorded inputs, timed by script. Any other press while a window is open cancels the try.

**In the ROM.** The steps are in a table at `$0DF9`, read by the code at `$0D7D`. The set is `xxmissio`, the only one in MAME.

<img src="docs/img/xxmissio-staff.gif" width="360" alt="XX Mission title, then its first demo, then a page of staff credits from Tsutomu Fuzisawa to Takashi Hayashi">

*`xxmissio` in MAME, from a recording of scripted real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. Controls: one frame too early, one frame too late, one of the five presses a frame late, the second demo, and the last press left out all show no page. In MAME only, not tried on a real board.*

Video: [XX Mission on YouTube](https://www.youtube.com/watch?v=qwMt9kW4qaM)

## The Return of Ishtar (Namco, 1986)

**The face and the logo: Previously known (Wayder, June 2026):**

**The "©1986 namco" screen: Previously known (Japanese Wikipedia):**

In the ROM since 1986; first trigger found in the sources checked: earlier.

**This needs the cabinet's test switch and its service button.** It cannot be done from the player controls alone.

The test mode hides three pictures built from letter As. The first, a big "©1986 namco", and its steps are on [Japanese Wikipedia](https://ja.wikipedia.org/wiki/%E3%82%A4%E3%82%B7%E3%82%BF%E3%83%BC%E3%81%AE%E5%BE%A9%E6%B4%BB). Two more open from it: a face signed "PRG.BY KNIGHT", and a logo with the words GAME STUDIO. Wayder gave the same steps for these two, by ordinary inputs, in [a note dated 27 June 2026](https://wayder.blog.fc2.com/blog-entry-3122.html).

What this repo adds: the code addresses, how long the face and the logo stay in MAME, and the control.

**Steps:**

1. Turn the **test switch on** and wait about 8 seconds for the page that begins RAM OK.
2. Tap the left stick **Up** until SOUND says 10, and the right stick **Up** until FM.SOUND says 2.
3. Hold the left stick **Up + Right** and the right stick **Up + Left**. The numbers go to 11 and 3. Still holding, press the **service button**. The "©1986 namco" screen appears, and stays.
4. For the face, hold **Button 1** and turn the **test switch off**. For the logo, hold **Button 2** instead.

The face and the logo each stay for 16 frames, about a quarter of a second, and then the game restarts. To see the other one, start again from step 1. If SOUND and FM.SOUND already say 11 and 3 before the sticks are held, they move on to 12 and 4 and the ordinary grid page opens.

**In the ROM.** The test is at `$8E3B`. The picture routine at `$9155` picks from a table of exactly three. The set is `roishtar`, the only one in MAME.

<img src="docs/img/roishtar-service.gif" width="360" alt="The Return of Ishtar's test page with SOUND 10 and FM.SOUND 2, then a big (C)1986 namco, then PRG.BY KNIGHT over a smiling face, then a square logo with the words GAME STUDIO">

*`roishtar` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale: the face and the logo are held here far longer than the game shows them. Control: without Left on the right stick, the namco screen does not open. In MAME only, not tried on a real board.*

## Danger Zone (Cinematronics, 1986)

**Previously known (The Cutting Room Floor):**

In the ROM since 1986; first trigger found in the sources checked: earlier.

**Steps:** hold **1P Start + 2P Start** from the end of wave 3 into wave 4. "PROGRAM BY ROBERT LONEY" shows in the sky for about a second.

**What this repo adds:** it works in both sets, `dangerz` and `dangerz0`.

<img src="docs/img/dangerz-loney.gif" width="360" alt="Danger Zone between waves: a blue sky with clouds and the words PROGRAM BY ROBERT LONEY">

*`dangerz` in MAME, from a recording: the game was played by a script, with real button inputs and trackball values written into the recording; nothing poked. Also run on `dangerz0`. Controls: only one Start held shows nothing. In MAME only, not tried on a real board.*

## Clay Pigeon (Exidy, 1986)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1986; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The best shooter is asked for a full name, which then stands on the title page as TOP GUN. The game censors swear words with cartoon symbols. Its list also holds **eleven rival arcade makers**. Exidy's own name is left alone.

**Steps:** come first, then enter a **rival maker's name** as your full name.

| Name entered | What the title page shows |
|---|---|
| SEGA | `$#&@` |
| ATARI, BALLY, NAMCO, SENTE, TAITO | `!$#&@` |
| KONAMI, MIDWAY | `%!$#&@` |
| WILLIAMS | `?*%!$#&@` |
| UNIVERSAL | `$?*%!$#&@` |
| CINEMATRONICS | `&*#!$?*%!$#&@` |
| EXIDY, NINTENDO, STERN | no change |

**In full:**

1. Insert a coin and press **Start**. Shoot the one-player half of the screen, then **SKEET** or **TRAP**.
2. Finish first in your own list, with at least the top score of both lists. On a freshly reset machine that means beating 40. In the recorded skeet game all 25 clays were hit, and the bonus duck shoot that followed took the score to 99, where it stops.
3. Shoot your three initials: a letter, then the **SHOOT HERE TO SET** box, each time.
4. The TOP GUN! screen asks for your full name. Shoot the maker's name the same way. Shoot the SET box alone for a space. The box at the bottom left steps back.
5. Press **Start** to finish. The title page follows.

The censored name stays there, even with the power off, until another player reaches the TOP GUN! screen or the scores are reset.

**In the ROM.** The makers are in bank 11, `$4581` to `$45B8`, in the middle of the swear word list. They only count as whole words, so ATARIS passes. The symbols are the last ones of a single row of 16, as many as the word has letters. The set is `claypign`, the only one in MAME.

Interpretation: a joke at the competition's expense. None of the names is rude, and they sit together in the list.

<img src="docs/img/claypign-maker-name.gif" width="360" alt="Clay Pigeon's TOP GUN! screen with ATARI entered as the full name, then the title page with !$#&amp;@ under TOP GUN">

*`claypign` in MAME, from a recording of a whole game, coin to title page; nothing poked. The gun was aimed by a script, and its positions were written into the recording. The first and last pictures are held longer than in the game. Control: NINTENDO STERN ATARIS EXIDY, entered the same way, came out unchanged. In MAME only, not tried on a real cabinet.*

Video: [Clay Pigeon on YouTube](https://www.youtube.com/watch?v=37TNUFE7tuU)

Clay Pigeon can also greet a "Beny" from a locked-up board. That is part of a trap, not an egg: see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/exidy-440.md#the-greetings).

## Valtric (NMK / Jaleco, 1986)

**★ New egg (not found in the sources checked) (limited search):** YAMAGUCHI,SAKAMOTO / NAKAMURA ,ORIGAMI.

**★ New egg (text already known from the ROM, The Cutting Room Floor; no trigger published) (limited search):** PROGRAMMED BY TOMMY NAKASATO.

In the ROM since 1986; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Two messages, one for each bottom corner of the screen. Each needs one credit and the first ship of a new game. Times count from the press of 1P Start.

**Steps for the four names**, easy by hand:

1. Start a game and hold **Right + Down + Button 1**. Any time in the first 5.7 seconds will do.
2. Keep all three held until the text appears, about 8.5 seconds after Start, as the word START goes. It stays for about 1.8 seconds.

**Steps for TOMMY NAKASATO**, very hard by hand:

1. Start a game and hold **Left + Down**. Any time in the first 6.5 seconds will do.
2. Between about 4.5 and 7.5 seconds, tap **Button 1** so that the ship fires **exactly one shot**. Fire nothing else.
3. Keep Left + Down held until the text appears, at the same moment as above, for the same time.

The game must have counted one shot (`$E130`). In MAME a press of one frame (1/54 of a second) always worked, and a press of two frames or more never did, in 28 tries. An ordinary press lasts several frames, so by hand it is luck.

The words on the screen match the ROM letter for letter, with the odd spaces around the commas. The set is `valtric`, the only one in MAME.

| The four names | The programmer |
|---|---|
| <img src="docs/img/valtric-names.gif" width="360" alt="Valtric's first stage with the ship in the bottom right corner and the words YAMAGUCHI,SAKAMOTO NAKAMURA ,ORIGAMI"> | <img src="docs/img/valtric-tommy.gif" width="360" alt="Valtric's first stage with the ship in the bottom left corner and the words PROGRAMMED BY TOMMY NAKASATO"> |

*`valtric` in MAME, from recordings of scripted real inputs; nothing poked. Controls: the same start without Button 1 shows no names, and Left + Down without the shot shows no programmer. In MAME only, not tried on a real board.*

Video: [Valtric on YouTube](https://www.youtube.com/watch?v=hUiJ1fZHloY)

## Solomon's Key (Tecmo, 1986)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The table is shown to anyone who waits about two minutes, so others will have seen it, but no mention of the words was found.

The last five sets of initials on the high-score page the game starts with spell this:

**TEHKAN LTD**

Tehkan is the name Tecmo used before.

**How to read it:** start at place 6 and read across, top to bottom: T.E, H.K, A.N, L.T, D. The word space is ours.

The first five are K.U, M.H, M.T, R.Y and T.F. Interpretation: they look like staff initials.

<img src="docs/img/solomon-tehkan.gif" width="720" alt="Solomon's Key's BEST PLAYERS page with the initials in places 6 to 10 lighting up one letter at a time, while TEHKAN LTD is written out beside it">

*`solomon` in MAME, its own BEST PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Solomon's Key on YouTube](https://www.youtube.com/watch?v=jrlrZjWwrks)

<img src="docs/img/solomon-tehkan.png" width="360" alt="Solomon's Key's BEST PLAYERS page as the game shows it: ten scores of 50000, with the initials K.U, M.H, M.T, R.Y, T.F, T.E, H.K, A.N, L.T and D">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 2 minutes 5 seconds after switch-on, after the demo games, and stays for about 7 seconds. A new high score pushes the lines down and breaks the name.

**In the ROM:** the table is set up at `$2900` and the initials are stored from `$295C`. The page is the same in both sets, `solomon` and `solomonj`. It has not been checked on a real board.

## Express Raider (Data East, 1986)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots of this table were already online. Only the reading is new.

The three columns of initials on the high-score page the game starts with spell this:

**SANOMINORU, KITAHARAHA, NOGUCHIMAS**

**How to read it:** read the first letters from top to bottom, then the second letters, then the third. All 30 letters are used.

All the rows, in order: `SKN`, `AIO`, `NTG`, `OAU`, `MHC`, `IAH`, `NRI`, `OAM`, `RHA`, `UAS`.

**What it says.** Interpretation: each column starts with a Japanese surname: SANO, KITAHARA and NOGUCHI. The first goes on to a given name, MINORU. KITAHARAHA and NOGUCHIMAS run on into letters we can't explain: HA and MAS.

A [Japanese staff list](https://w.atwiki.jp/gmclw/pages/21.html) links Yukihiko Kitahara to the game. Interpretation: SANO MINORU and NOGUCHI are staff too. Who they were on this game is our reading, not proved.

<img src="docs/img/exprraid-names.gif" width="720" alt="Express Raider's BEST 10 RAIDERS page with the three columns of initials lighting up one letter at a time, while SANOMINORU, KITAHARAHA and NOGUCHIMAS are written out beside it">

*`exprraid` in MAME, its own BEST 10 RAIDERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Express Raider on YouTube](https://www.youtube.com/watch?v=ewKGJ_Wm5hQ)

<img src="docs/img/exprraid-names.png" width="360" alt="Express Raider's BEST 10 RAIDERS page as the game shows it, with ten scores from SKN with 150000 to UAS with 7700">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page is up about 3 seconds after switch-on, and again at about 42 seconds. A new high score pushes the lines down and breaks the message.

**Sets checked:** all seven show the same table: `exprraid`, `exprraidu`, `exprraidi`, `wexpress` and the bootlegs `wexpressb1`, `wexpressb2` and `wexpressb3`. Seen in MAME only, not on a real board. The ROM was not read.

## Break Thru (Data East, 1986)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). [Hardcore Gaming 101](https://www.hardcoregaming101.net/breakthru/) had already noticed that the initials on this score screen might hint at who made the game, but it gives no names and no message.

The three columns of initials on the high-score page the game starts with spell this:

**AKINA, MIHO, ETUKO**

**How to read it:** read the first letters from top to bottom, then the second letters, then the third. The second letter of place 5 is a space. All 14 letters are used, with none left over.

All the rows, in order: `AME`, `KIT`, `IHU`, `NOK`, `A O`.

AKINA, MIHO and ETUKO are Japanese women's names. Who they were is not known. The same five rows are in the table of [Gondomania](#gondomania-data-east-1987), made by the same company a year later, with three more names.

<img src="docs/img/brkthru-names.gif" width="720" alt="Break Thru's BEST 5 PLAYERS page with the three columns of initials lighting up one letter at a time, while AKINA, MIHO and ETUKO are written out beside it">

*`brkthru` in MAME, its own BEST 5 PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Break Thru on YouTube](https://www.youtube.com/watch?v=55x8BWI_exo)

<img src="docs/img/brkthru-names.png" width="360" alt="Break Thru's BEST 5 PLAYERS page as the game shows it, with five scores from AME with 15000 to A O with 8000">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 6 seconds after switch-on (9 in `brkthruj` and `forcebrk`). A new high score pushes the lines down and breaks the message.

**Sets checked:** all five show the same table: `brkthru`, `brkthruu`, `brkthruj`, `brkthrut` and the bootleg `forcebrk`. Seen in MAME only, not on a real board. The ROM was not read.

## Lode Runner IV (Irem, 1986)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The initials on the PAIR GAME BEST 20 PLAYERS page spell a greeting in Japanese:

**WATASHI N NAMAE WA MIKAMI TO IIMASU. KONO GAME O TSUKURIMASHITA. YOROSHIK**

**How to read it:** take places 1 to 10 first. Read the first letters from top to bottom, then the second letters, then the third. Then do the same with places 11 to 20. All 60 letters are used. The word spaces and full stops are ours.

All the rows, in order. Places 1 to 10: `WMI`, `AAT`, `TEO`, `AWI`, `SAI`, `HMM`, `IIA`, `NKS`, `NAU`, `AMK`. Places 11 to 20: `OUT`, `NKA`, `OUY`, `GRO`, `AIR`, `MMO`, `EAS`, `OSH`, `THI`, `SIK`.

**What it says.** Our translation: "My name is Mikami. I made this game. Pleased to meet you." Interpretation: YOROSHIK is YOROSHIKU with the last letter cut off, because the table is full. Who Mikami is on this game is not proved.

**Only this table is new here.** The single-player table, BEST 20 PLAYERS, has another message, read the same way. [Kino](https://mycophobia.org/kino_irem/) published that one first, and it is not claimed here.

<img src="docs/img/ldrun4-mikami.gif" width="720" alt="Lode Runner IV's PAIR GAME BEST 20 PLAYERS page with the initials lighting up one letter at a time, while the Japanese greeting from Mikami is written out beside it">

*`ldrun4` in MAME, its own PAIR GAME page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/ldrun4-mikami.png" width="360" alt="Lode Runner IV's PAIR GAME BEST 20 PLAYERS page as the game shows it, with twenty scores from WMI with 89920 to SIK with 18680">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 2 minutes 15 seconds after switch-on, and only for a few seconds. The single-player page comes first. A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 20 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** `ldrun4`, the only one in MAME. Seen in MAME only, not on a real board.

## Mutant Night (UPL, 1987)

**Previously known (Kani Kani Club):**

In the ROM since 1987; first trigger found in the sources checked: earlier. Published by [Kani Kani Club](https://kani.no.coocan.jp/others/others.htm) (in Japanese).

**Steps**, in the demo with no credits: press **1P Start**. Then hold **1P Start** and press **Button 1, Button 2, Button 1, Button 2**. The staff roll from the ending plays, with music, for about 48 seconds. The code is at `$05CD` in `mnight`.

<img src="docs/img/mnight-staff.gif" width="360" alt="Mutant Night demo, then the MUTANT NIGHT MAKING STAFF roll">

*`mnight` in MAME, from a recording of real inputs; nothing poked. Control: the last press left out shows no roll. Also run on `mnightj`. In MAME only, not tried on a real board.*

## Ninja-Kid II (UPL, 1987)

**Previously known (Kani Kani Club):**

In the ROM since 1987; first trigger found in the sources checked: earlier. Published by [Kani Kani Club](https://kani.no.coocan.jp/ninjakid2/ninjakid2.htm) (in Japanese).

**Steps**, in the attract mode with no credits: hold **Button 1** and press **1P Start** twice, then hold **Button 2** and press **2P Start** twice. A CREATE STAFF page with bouncing balls stays for about 57 seconds.

What this repo adds is the exact rule, at `$1F81` in `ninjakd2`. The first 1P Start counts whatever else is held. For the other three presses the named button must be held and nothing else. All of it must fit in 20 seconds.

<img src="docs/img/ninjakd2-staff.gif" width="360" alt="Ninja-Kid II attract mode, then the CREATE STAFF page with coloured balls bouncing over it">

*`ninjakd2` in MAME, from a recording of real inputs; nothing poked. Control: Button 1 not held shows no page. Also run on `ninjakd2a`, `ninjakd2b`, `ninjakd2c`, `jt104` and `rdaction`. In MAME only, not tried on a real board.*

## Shadow Land / Youkai Douchuuki (Namco, 1987)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1987; first trigger found in the sources checked: 2026. Limited search: see [the sources checked](#prior-art-and-sources-checked).

**This needs the cabinet's test switch and its service button.** It cannot be done from the player controls alone.

The test mode hides a page of big red letters, each built from small letter Qs. It reads "©namco", and further down "©1987 NAMCO".

**Steps:**

1. Turn the **test switch on** and wait for the GAME OPTIONS page.
2. With Player 1's stick, set COIN1 to **9 coins 9 credits**. Leave COIN2 at **1 coin 1 credit**. Up and Down pick a line, Left and Right change it.
3. Press the **service button** for the SWITCH TEST page. Press **Button 1 + 1P Start** together, then let go.
4. Press the service button three times, past the sound test and the grid, back to GAME OPTIONS. Change COIN1 to **8 coins 9 credits**.
5. Press the service button for the SWITCH TEST page, and press **Button 1 + 1P Start** together again.

The page opens at once and stays. **Player 1's stick scrolls it** in all four directions, and it wraps round. "©1987 NAMCO" is below the part shown first, so hold Down. Afterwards, put the coin settings back.

Later System 1 games still have this page, but there the test program has switched its layer off and the screen stays black.

<img src="docs/img/shadowld-namco.gif" width="360" alt="Shadow Land's title page, then GAME OPTIONS with COIN1 at 9 coins 9 credits, the switch test, GAME OPTIONS with 8 coins, the switch test again, then big red letters made of small Qs scrolling: (C)namco and (C)1987 NAMCO">

*`shadowld` in MAME, from a recording of real inputs; nothing poked. The first pages in the GIF are stills; the scrolling is close to the real speed. Also run on `youkaidk1` and `youkaidk2`. Control, on all three: with COIN1 left at 9 coins in step 4, the page does not open. In MAME only, not tried on a real board.*

Video: [Shadow Land on YouTube](https://www.youtube.com/watch?v=2VZnjjZMa08)

## Quester (Namco, 1987)

**Previously known (The Cutting Room Floor, Kani Kani Club):**

In the ROM since 1987; first trigger found in the sources checked: earlier. Published by [Kani Kani Club](https://kani.no.coocan.jp/others/others.htm) (in Japanese) and The Cutting Room Floor.

**Steps**, which need the cabinet's test mode, its DIP switches and its power switch:

1. In the test mode's GAME OPTIONS, set COIN 1 to **7 coins 9 credits** and COIN 2 to **9 coins 2 credits**.
2. Switch the power off. Set DIP switches **2, 6, 7 and 8 on** and all the others off.
3. Switch on. While the NOTICE page is up, hold **Button 1 + 2P Start** until it ends, about 10 seconds.

A big picture built from letter Qs reads "©NAMCO LTD. 1987" with the game's name in Japanese. It stays for about 30 seconds. The code is on ROM page `$3FD`, from `$BE2A`.

<img src="docs/img/quester-copyright.gif" width="360" alt="Quester's NOTICE page, then (C)NAMCO LTD. 1987 and Japanese letters, all built from small letter Qs">

*`quester` in MAME, from recordings of real inputs with a power cycle between them; nothing poked. The GIF is made of stills and its timing is not to scale. Control: Button 1 not held shows no picture. Also run on `questers`. In MAME only, not tried on a real board.*

## Quarterback (Leland, 1987)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1987; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

One particular answer to the game's sign-in questions **sets the credits to nine**. Credits are playing time in this game, so nine of them buy a long match.

**Steps**, for one player. Move the box with the joystick and choose with the action button:

1. Insert a coin and press **1P Start**.
2. Initials: **M F H**
3. Month: **NOVEMBER**
4. Day: **26**
5. Year: **85**
6. Team colour: **purple**, one step to the right of where the box starts
7. City: **MINNESOTA**
8. Choose **START GAME**.

The helmet on the right should read MFH, NOV 26, 1985, MINNESOTA. A coin is needed first, unless the cabinet is on free play: without one the questions never open.

**Nine, not nine more.** The credits change as the match starts.

| Coins inserted | Credits left, ordinary entry | Credits left, with the code |
|---|---|---|
| 1 | 0 | 9 |
| 3 | 2 | 9 |
| 12 | 11 | 9 (two are lost) |

**What they buy.** At kick-off each credit left becomes 100 on the counter at the foot of the play-choosing page. 100 lasts about two and a half minutes. Left alone after kick-off, the match with the code ran for 26 minutes 31 seconds, and the control with two credits for 8 minutes 50 seconds. The football clock is the same either way: 15:00 a quarter. With free play on, the code works too.

**In the ROM.** The nine letters and numbers are compared with a list at `$4222`, in the code from `$3B92`. Every one matters: with any one of the nine changed, nothing happens. Only `quarterb` (revision 5) has the working code. `quarterba` (revision 2) does not have it. In `quarterbc` (revision 1, cocktail) it looks in the wrong place and cannot work.

It is not known who MFH is.

<img src="docs/img/quarterback-credits.gif" width="360" alt="Quarterback's sign-in questions filled in as MFH, NOV 26, 1985, MINNESOTA on a purple helmet, then the kick-off and the play page with 0989 on its counter">

*`quarterb` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. In MAME only, not tried on a real board.*

Video: [Quarterback on YouTube](https://www.youtube.com/watch?v=n0guEA5fJ1A)

<img src="docs/img/quarterback-credits.png" width="720" alt="The play page twice: on the left the counter reads 0989, on the right 0289">

*The same moment in two runs, three coins each. Left: MFH, nine credits, counter at 0989. Right: the control, MFG instead of MFH, two credits, counter at 0289.*

## Psychic 5 (NMK / Jaleco, 1987)

**Previously known (The Cutting Room Floor, [Arcade History](https://www.arcade-history.com/game/2057/psychic-5)):**

In the ROM since 1987; first trigger found in the sources checked: earlier.

**Steps**, with a coin in, on the page where you choose a character: press **Down, Down, Up, Right, Right, Right, Left, Left**. The five characters turn into five of the staff, with their ages and jobs.

What this repo adds is that the same steps work in both sets, `psychic5` and `psychic5j`.

<img src="docs/img/psychic5-staff.gif" width="360" alt="Psychic 5's character page, where Tommy, Linda, Poward, Steve and Richard turn into five staff members with ages and jobs">

*`psychic5` in MAME, from a recording of real inputs; nothing poked. Control: the last press left out shows no staff. In MAME only, not tried on a real board.*

## Tecmo Bowl (Tecmo, 1987)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1987; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). A separate credits code in this game is already on The Cutting Room Floor. It is not the subject of this section.

Two codes turn the players on the FINAL page into cheerleaders. There is no text. Both need all four players' controls. The game looks at them **once**, 64 frames (about one second) after the FINAL page opens. In the recordings they are held from 20 frames before that moment to 20 after.

**Code A:** all four players hold **Right**. The winning team become cheerleaders. After a tie both teams do.

**Code B:**

1. Earlier in the game, a ball carrier must be tackled with the stick exactly **Down**. The recording holds player 1's stick Down through the game.
2. At the check, hold these and nothing else:

| Player | Hold |
|---|---|
| 1 | Button 1 |
| 2 | Down + Right |
| 3 | nothing |
| 4 | Down + Button 1 + Button 2 |

Everyone on both teams becomes a cheerleader. This one shows cartoon nudity: they are drawn undressed, covering up with the pom-poms.

**In the ROM** (second program). Code A is at `$0BE5` and code B at `$0BFB`, with its table of controls at `$0C0F`. The tackle in code B's step 1 sets `$FBBB`.

**Sets.** Both codes were run in `tbowl`, `tbowla` and `tbowlj`. Code matches, not run: the prototype `tbowlp`, where they are at `$09FB` and `$0A0C`, with the table at `$0A20`. The FINAL page was not reached there.

<img src="docs/img/tbowl-code-a.gif" width="720" alt="Tecmo Bowl's two-screen FINAL page, WILDCATS 0 and BULLDOGS 36: the winning team in red turn into cheerleaders who jump with pom-poms, while the losing players fall on their backs">

*Code A: `tbowlj` in MAME, from a recording of real inputs; nothing poked. Control: the same game with player 4 left out shows ordinary players.*

Video: [Tecmo Bowl on YouTube](https://www.youtube.com/watch?v=j72Sbq5tiaM) (code A only)

Code B has no picture here, because it shows cartoon nudity. It was run in `tbowl` in MAME, from a recording of real inputs; nothing poked. The game ended WILDCATS 0, BULLDOGS 33. Control: the same game with player 4's Button 2 left out shows ordinary players. In MAME only, not tried on a real board.

## Exzisus (Taito, 1987)

**★ New egg (not found in the sources checked; text already listed from the ROM, The Cutting Room Floor) (limited search):**

In the ROM since 1987; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The Cutting Room Floor already lists copyright text in this ROM. The operator's manual has not been found, so it may describe this.

**It needs the Service button, which is inside the cabinet.** It still counts as an egg: a hidden signature does, even when it needs a cabinet switch, as in [Shadow Land](#shadow-land--youkai-douchuuki-namco-1987). Interpretation: it was meant for the maker, not for players.

**Steps:**

1. Hold **Service + 1P Start + Player 1 Up**.
2. Switch the machine on and keep holding.
3. "© TAITO CORPORATION 1987" appears along the bottom of the NOTICE screen. The rest of the screen fills with 0s behind the notice.

**In the ROM** (CPU A). `$0070` calls the check once at power-on. The check, at `$7EC0`, wants 1P Start and Service (port `$F806`, bits 0 and 2) and Up (port `$F804`, bit 0). `$7ED2` to `$7EF5` collects the line four letters at a time and draws it at `$D2FA`. The letters sit at `$000C` to `$0037`, in the gaps between the processor's restart entries, so a text search does not show them as one line.

**Sets.** It works only in `exzisus`. `exzisusa` and `exzisust` still hold the routine, at `$6A82`, but nothing calls it and the letters are overwritten with spaces. Both were tried and nothing shows.

<img src="docs/img/exzisus-copyright.gif" width="360" alt="Exzisus's NOTICE screen filled with 0s, with © TAITO CORPORATION 1987 along the bottom, then the ordinary title screen">

*`exzisus` in MAME, from a recording of real inputs; nothing poked. The GIF shows the notice with the line, then the ordinary title screen that follows. Control: the same power-on without Up shows the plain notice and no line. In MAME only, not tried on a real board.*

Video: [Exzisus on YouTube](https://www.youtube.com/watch?v=QUGOCoc1IVM) (silent)

## Gondomania (Data East, 1987)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The initials under the title spell six names:

**AKINA, MIHO, ETUKO, REIKO, ASAMI, MARIA**

**How to read it:** take places 1 to 5 first. Read the first letters from top to bottom, then the second letters, then the third. Then do the same with places 6 to 10. The second letter of place 5 is a space. All 29 letters are used.

All the rows, in order: `AME`, `KIT`, `IHU`, `NOK`, `A O`, `RAM`, `ESA`, `IAR`, `KMI`, `OIA`.

They are given names, all used for women in Japan. Who they were is not known.

The first three, AKINA, MIHO and ETUKO, are also in the table of [Break Thru](#break-thru-data-east-1986), made by the same company a year earlier. The five rows are the same in both games. Interpretation: the table was carried over and three more names were added.

<img src="docs/img/gondo-names.gif" width="720" alt="Gondomania's title page with the initials of its BEST 10 PLAYERS lighting up one letter at a time, while AKINA, MIHO, ETUKO, REIKO, ASAMI and MARIA are written out beside it">

*`gondo` in MAME, its own title page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/gondo-names.png" width="360" alt="Gondomania's title page as the game shows it, with ten scores from AME with 20000 to OIA with 4000">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 3 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 10 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** all three show the same names: `gondo`, `gondou` and `makyosen`. Seen in MAME only, not on a real board.

## KUMAGAYA BUNSITU in five Taito games (Taito, 1987–90)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

Extermination (1987), The NewZealand Story (1988), Don Doko Don (1989) and Liquid Kids (1990) all start with the same five names on the BEST 5 page. They spell the words below. The Ninja Warriors (1987) has them too, inside a longer list:

**KUMAGAYA BUNSITU**

**How to read it:** read the first letters from top to bottom, then the second letters, then the third. All 15 letters are used. In The Ninja Warriors, read the third letters of places 31 to 47 on the BEST 50 PLAYERS page. They spell KUMAGAYA BUNSHITSU, the same words in another spelling.

All the rows, in order: `KAN`, `UYS`, `MAI`, `ABT`, `GUU`. The scores and rounds can differ between the games.

The Ninja Warriors, places 31 to 47: `B.K`, `A.U`, `S.M`, `S.A`, `UMG`, `VIA`, `ARY`, `ORA`, `PIB`, `CAU`, `DON`, `CNS`, `COH`, `CHI`, `CRT`, `CRS`, `TUU`. We found no message in the other letters, or in the other 33 places.

**What it says.** Our translation: "Kumagaya branch office". BUNSITU and BUNSHITSU are two ways to write the same Japanese word in our letters. Kumagaya is a city north of Tokyo. Interpretation: it is the Taito office where these games were made.

**Not the same thing:** Liquid Kids also has two hidden pages after GAME OVER, one of them COPYRIGHT BY KUMAGAYA LABO. Those need buttons, so they are an egg, with [a section of their own](#liquid-kids-taito-1990). [Ben Bero Beh](#ben-bero-beh-taito-1984) names a KUMAGAYA TSC.

<img src="docs/img/kumagaya-bunsitu.gif" width="720" alt="Don Doko Don's BEST 5 page with the three columns of initials lighting up one letter at a time, while KUMAGAYA BUNSITU is written out beside it">

*`dondokod` in MAME, its own BEST 5 page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/kumagaya-bunsitu.png" width="720" alt="The BEST 5 pages of Extermination, The NewZealand Story, Don Doko Don and Liquid Kids, all with KAN, UYS, MAI, ABT and GUU">

*The page in the first four games with nothing added. Top: `extrmatn` and `tnzsuo`. Bottom: `dondokod` and `liquidk`. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up after about 9 seconds in Extermination (2 minutes 18 seconds in `extrmatnj`), 33 seconds in The NewZealand Story (42 in the Japanese sets, 60 in the prototype), 48 seconds in Don Doko Don (57 in `dondokodj`, 54 in `dondokodu`), 81 seconds in Liquid Kids (90 in `liquidku`), and 99 seconds in The Ninja Warriors (90 in `ninjawu`, 105 in `ninjawj`). A new high score pushes the lines down and breaks the message.

**The whole table:** in the first four games the list in memory has 5 places, and the page shows all of them. In The Ninja Warriors places 1 to 50 scroll past, but the list in memory has 102. Places 51 to 102 are in memory only: we did not see them on the page, and they are not part of the find. Places 91 to 102 are names of processor instructions, such as `ADD`, `JMP` and `NOP`. The memory was only read.

**Sets checked:** all 17 sets of the first four games show the same names: `extrmatn`, `extrmatnj`, `extrmatnu`, `extrmatnur`; `tnzs`, `tnzsj`, `tnzsjo`, `tnzso`, `tnzsoa`, `tnzsop`, `tnzsuo`; `dondokod`, `dondokodj`, `dondokodu`; `liquidk`, `liquidku`, `mizubaku`. The Ninja Warriors: every place was seen on the page of `ninjaw`. `ninjaw1`, `ninjawj` and `ninjawu` show the page too, and have the same list in memory. Seen in MAME only, not on a real board.

## Heavy Barrel and Midnight Resistance (Data East, 1987–89)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

Heavy Barrel (1987) and Midnight Resistance (1989) start with the same ten names on the BEST PLAYERS page. They spell this:

**KAKARASHIMENENTAIKO& BATUTENESU**

**How to read it:** read the second letters from top to bottom, then the third letters, then the first. That order is ours: it is the one that makes words. All 30 characters are used.

All the rows, in order: `BKE`, `AAN`, `TKE`, `UAN`, `TRT`, `EAA`, `NSI`, `EHK`, `SIO`, `UM&`.

**What it says.** Interpretation: KARASHI and MENTAIKO are in it. Karashi mentaiko is spicy cod roe, a speciality of Fukuoka in the south of Japan. The rest is not understood: the extra KA at the start, the extra EN in the middle, and BATUTENESU.

<img src="docs/img/hbarrel-mentaiko.gif" width="720" alt="Heavy Barrel's BEST PLAYERS page with the three columns of initials lighting up one letter at a time, while KAKARASHIM, ENENTAIKO& and BATUTENESU are written out beside it">

*`hbarrel` in MAME, its own BEST PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/hbarrel-mentaiko.png" width="720" alt="The BEST PLAYERS pages of Heavy Barrel and Midnight Resistance side by side, with the same ten names and scores from BKE with 100000 to UM& with 17800">

*The page in both games with nothing added. Left: `hbarrel`. Right: `midres`. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page is up about 3 seconds after switch-on in Heavy Barrel, and comes up after about 45 seconds in Midnight Resistance. A new high score pushes the lines down and breaks the message.

**The whole table:** in both games the list in the game's memory has 10 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** all nine show the same names: `hbarrel`, `hbarrelu`, `hbarrelua`; `midres`, `midres2`, `midresj`, `midresu` and the bootlegs `midresb` and `midresbj`. Seen in MAME only, not on a real board.

## Atomic Robo-Kid (UPL, 1988)

**Previously known (arcade-history, The Cutting Room Floor):**

In the ROM since 1988; first trigger found in the sources checked: earlier.

- **Programmer's message.** With no credits, press **1P Start** while the demo's TIME shows 99. Then hold **2P Start** and press **Button 1 and Button 2 in turn**, ten presses in all, the tenth while TIME shows 90. The message begins "MY NAME IS TOSHIO ARAI" and goes on to a postal address, which is left out here.
- **COMMAND ENTRY.** With a credit in, hold **Button 1** and press **1P Start**. A page opens for the seven-character codes that the game gives out from its fifth act on.

The message code is at `$0582` in `robokid` and the way in to COMMAND ENTRY at `$0AD3`.

<img src="docs/img/robokid-message.gif" width="360" alt="Atomic Robo-Kid demo fading out, then a message being typed: MY NAME IS TOSHIO ARAI. I AM A PROGRAMER OF THIS GAME. I WANT TO HEAR FROM YOU.">

*`robokid` in MAME, from a recording of real inputs; nothing poked. The GIF stops before the address. Controls: 2P Start not held shows no message, and Button 1 not held opens no page. Both also run on `robokidj`, `robokidj2` and `robokidj3`. In MAME only, not tried on a real board.*

## Pro Yakyuu World Stadium (Namco, 1988)

**The credit: ★ New trigger (mills5 showed the message on screen on 6 November 2026 and reported that its button combination is broken) (limited search):**

**The newspaper: Previously known (mills5, November 2026):**

In the ROM since 1988; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The words of the credit were already known from the ROM, from The Cutting Room Floor and Japanese Wikipedia. What this repo adds is steps for the credit that work with real inputs in all three versions. For the newspaper message, which mills5 published first, it adds the exact pair of directions, checked in the code of all three versions.

Both need two people, or at least both players' controls. Both work in all three versions: `ws`, `ws89` and `ws90`.

### "PROGRAMMED BY JUN AMANAI"

mills5 [showed the message on screen](https://bsky.app/profile/mills5.bsky.social/post/3mzmxvh52fk2n) on 6 November 2026 and reported that its button combination is broken. The steps below work with real inputs in MAME in all three versions.

**Steps**, with a credit in, on the page that says PUSH 1P OR 2P BUTTON:

1. Player 1 holds **Up + Button 1 + Button 2**, with no other direction, all the way through.
2. Player 2 presses **Right** once, **Up** 8 times, **Left** 4 times and **Down** 4 times.

A tune starts at once. The words appear at the top of the screen about 6 seconds later and stay for about 7. No two presses need to fall in the same frame, and the code sets no time limit between them. If Player 2 goes wrong, the count starts again, and Player 1 can keep holding. The check starts at `$88EE` on ROM page `$3FC` in `ws`.

<img src="docs/img/ws-credit.gif" width="360" alt="World Stadium demo, then the title page with one credit, then PROGRAMMED BY JUN AMANAI at the top of the title page">

*`ws` in MAME, from a recording of real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. The presses were scripted at the pace of a person, unevenly timed; also run that way on `ws89` and `ws90`. Controls: one Down short, Player 1 without Up, Player 1 without Button 1, and no credit all show nothing. In MAME only, not tried on a real board.*

Video: [World Stadium on YouTube](https://www.youtube.com/watch?v=tUT7oxKnecw)

### The newspaper message

mills5 [published this message first](https://bsky.app/profile/mills5.bsky.social/post/3mzmxsvqes22n) on 6 November 2026. His post gives the two players the other way round: Player 1 Up and Player 2 Left. The code in `ws`, `ws89` and `ws90` accepts only the pair below, and our runs in MAME refuse the other one.

**Steps:**

1. Play a two-player game to its end. The recorded nine innings took four credits. If the credits run out there is no newspaper.
2. When the last out is made, or as the newspaper starts to appear, Player 1 holds **Left + Buttons 1, 2 and 3** and Player 2 holds **Up + Buttons 1, 2 and 3**, with nothing else held.
3. Keep holding until the small text to the left of the photo has been typed.

The small text is usually one of the game's stock lines. With the buttons held it reads:

> やきゅうをしらないぼくに しようしょすらくれなかったナムコ だいすきだ!

Our translation: "Namco, who wouldn't even give me a spec sheet, though I knew nothing about baseball: I love you!"

The game looks at the controls once, as that text begins, about 4 seconds after the newspaper starts to appear. The text stays for about 6 seconds once typed. The check is at `$D3EF` on ROM page `$3FE` in `ws`. It needs Button 3, a normal game button here: it calls time out between pitches, and Button 2 then opens the list of pinch hitters or relief pitchers. A [Japanese page about the game](https://jimagame.xyz/2019/08/14/%e3%83%97%e3%83%ad%e9%87%8e%e7%90%83%e3%83%af%e3%83%bc%e3%83%ab%e3%83%89%e3%82%b9%e3%82%bf%e3%82%b8%e3%82%a2%e3%83%a0%ef%bc%88%e3%82%a2%e3%83%bc%e3%82%b1%e3%83%bc%e3%83%89%e3%82%b2%e3%83%bc%e3%83%a0/) says the arcade version added this C button for substitutions. Not tried on a real board.

<img src="docs/img/ws-newspaper.gif" width="360" alt="World Stadium's last out, the two captains in front of photographers, then a Japanese sports newspaper with the 0-0 score, and three short columns of text appearing to the left of the photo">

*`ws` in MAME, from a recording of a whole game played by script with real inputs; nothing poked. The GIF is made of stills and its timing is not to scale. Also run on `ws89` and `ws90`. Control: the same game without Player 2's hold prints an ordinary line. In MAME only, not tried on a real board.*

Video: [World Stadium on YouTube](https://www.youtube.com/watch?v=tUT7oxKnecw)

## Cyberball (Atari Games, 1988)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The initials on the team score page the game starts with spell 15 surnames.

**How to read it:** read each column of letters from top to bottom, starting at the left. All 85 letters are used, with none left over. The breaks between names are ours.

| Column of letters | 2-PLAYER TEAMS, left initials | 2-PLAYER TEAMS, right initials | 1-PLAYER TEAMS |
|---|---|---|---|
| first | SNYDER, WEST | DIEKNEITE | DROBNY, ROWE |
| second | FULLER, COOK | MOMODA, LOGG | VILJAMAA |
| third | CANON, NOBLE | SHORT, ARITA | MCCARTHY |

**Who they are.** Thirteen of the 15 are also on the credits page the game shows next, THE CYBERBALL TEAM. DROBNY, LOGG and MCCARTHY are among its special thanks; the other ten are listed with their jobs. ARITA and VILJAMAA are not on that page.

<img src="docs/img/cyberball-names.gif" width="720" alt="Cyberball's 2-PLAYER TEAMS and 1-PLAYER TEAMS score page with the columns of initials lighting up one surname at a time, from SNYDER to MCCARTHY, while the names are listed beside it">

*`cyberbal` in MAME, the left one of its two monitors; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Cyberball on YouTube](https://www.youtube.com/watch?v=yVWokygJUH0)

**Where to see it:** switch on and wait. In MAME the page comes up on both monitors about 5 seconds after switch-on and stays for about 8 seconds. A new high score pushes the lines down and breaks the names.

**In the ROM:** the three tables start at `$104AE` in `cyberbal`, `$10630` in `cyberbal1` and `$104AA` in `cyberbal2`, eight bytes a line, and hold the same initials in all three. `cyberbal2p`, Cyberball 2072, has a different table. So does the prototype, `cyberbalp`.

## P-47 (NMK / Jaleco, 1988)

### Staff page

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1988; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The page names Yousuke Maki (hardware), Tetsuro Kiyomoto and Youichi Koyama (software), Akira Shoji (planning), Taeko Suzuki (character design) and Seirio Okamura (sound and music composer).

**Steps**, with one credit in, on the title page. Both players' controls are needed:

1. **Player 2:** Up, Up, Down, Down, Left, Right, Left, Right, Button 2, Button 1.
2. **Player 1:** Button 2, Button 1.
3. Press **1P Start**.

- There is no hurry: the title page waits for Start for as long as you like, and any speed worked, from one frame a press to half a second.
- Let go of everything between presses. Rolling from one direction to the next did not work.
- You get one try for each credit. A wrong press cannot be taken back until a game has started.
- The page slides up in about 4 seconds, stays complete for about 5, and then the game begins as usual. Player 1's Button 1 ends it early.

It worked in all five sets: `p47`, `p47a`, `p47j`, `p47je` and the bootleg `p47bl`.

<img src="docs/img/p47-staff.gif" width="360" alt="P-47's title page with one credit, then a staff page sliding up from HARDWARE Yousuke Maki to SOUND&MUSIC COMPOSER Seirio Okamura">

*`p47` in MAME, from a recording of real inputs; nothing poked. Control: one press left out starts the game with no page. In MAME only, not tried on a real board.*

Video: [P-47 on YouTube](https://www.youtube.com/watch?v=PMY_c26P83Y)

### Swapped names

**Previously known (The Cutting Room Floor):**

In the ROM since 1988; first trigger found in the sources checked: earlier.

**Steps:** enter AAA, SEX, OME, OMA, NKO, AHO, MAN, three spaces or one symbol three times in the score table. The game says nothing, but stores a staff name in its place: K.O, YOU, AKI, TAE, Y.M, T.K, KIN or NMK.

There is no picture, because the page goes on showing what you typed. In `p47` in MAME, AHO was entered with real inputs, and the name in memory afterwards was KIN. The other words are from the code only. The same code and lists are in all five sets.

## Legend of Makai / Makai Densetsu (NMK / Jaleco, 1988)

**Previously known (The Cutting Room Floor):**

In the ROM since 1988; first trigger found in the sources checked: earlier.

**Steps:** enter one of the names that [P-47](#p-47-nmk--jaleco-1988) refuses. Here the staff names are K.O, YOU, AKI, DAY, NAO, TAM, OKA and NMK, and the new name shows the next time the score table comes round.

What this repo adds is that it works in both sets, `lomakai` and `makaiden`.

<img src="docs/img/lomakai-names.gif" width="360" alt="Legend of Makai's score table while AHO is entered in fourth place, then the attract mode, then the table again with TAM in fourth place">

*`lomakai` in MAME, from a recording of real inputs; nothing poked. AHO becomes TAM. Control: AHP is kept. The other words are from the code only. In MAME only, not tried on a real board.*

## Final Blow (Taito, 1988)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1988; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The game's hidden mouse and dog picture was already known ([Time Extension, November 2024](https://www.timeextension.com/news/2024/11/taitos-final-blow-brings-some-arcade-boxing-to-the-nintendo-switch-and-ps4-later-this-week)). Only the title messages are claimed here.

Four codes on the title screen each bring up a message at the bottom left.

**Steps:** no coin is needed. While the title is showing, make these eight presses, one at a time. 1 and 2 are Player 1's buttons, Right is Player 1's joystick and Start is 1P Start.

| Presses | Message | Colour |
|---|---|---|
| 1, 2, 1, 2, 1, 2, Right, Start | FIGHT !! | green |
| 2, 1, 2, 1, 2, 1, Right, Start | THANK YOU.. | yellow |
| Start, then 1 seven times | WELCOME | red |
| 2 seven times, then Start | FINAL BLOW | blue |

Let go of everything between presses. The first DIP switch of bank A must be in its factory position. In the recordings each press is 6 frames on and 6 off.

**In the ROM.** The reader at `$8230` takes a press only after everything has been let go, and keeps the last eight. `$8284` to `$82AE` compares them with four stored codes at `$8360`. `$82B2` jumps to the message: the four routines are at `$82D0`, `$82E8`, `$8300` and `$8318`, and the texts start at `$8330`.

**Sets.** All four messages were run in `finalb`, and the first in `finalbu` and `finalbj` as well. The other three match in the code of those two sets and were not run there.

| FIGHT !! | THANK YOU.. |
|---|---|
| <img src="docs/img/finalb-title1.gif" width="360" alt="Final Blow's title screen, then the same screen with FIGHT !! in green at the bottom left"> | <img src="docs/img/finalb-title2.gif" width="360" alt="Final Blow's title screen, then the same screen with THANK YOU.. in yellow at the bottom left"> |
| **WELCOME** | **FINAL BLOW** |
| <img src="docs/img/finalb-title3.gif" width="360" alt="Final Blow's title screen, then the same screen with WELCOME in red at the bottom left"> | <img src="docs/img/finalb-title4.gif" width="360" alt="Final Blow's title screen, then the same screen with FINAL BLOW in blue at the bottom left"> |

*`finalb` in MAME, from recordings of real inputs; nothing poked. Controls: each code with its first press left out shows no message. In MAME only, not tried on a real board.*

Video: [Final Blow on YouTube](https://www.youtube.com/watch?v=UFjp75nsuL0)

## Kageki (Kaneko / Taito, 1988)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1988; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Two cats walk towards each other on the continue screen, and a heart appears when they meet. There is no text.

**Steps:**

1. Start a one-player game and lose it.
2. On the CONTINUOUS PLAY AVAILABLE countdown, hold **Player 1 Button 1 + Button 2 + 1P Start** together, and nothing else. Two cats appear, one at each side.
3. Tap **Button 1** and **Button 2** in turn. Each change moves the cats closer.
4. When they meet, a heart appears above them.

Holding both buttons together after step 2 moves the cats apart again.

**In the ROM** (main CPU). The test is at `$4E7B` in `kageki` and `kagekih`, `$4EBF` in `kagekiu` and `$4E4E` in `kagekij`. In `kageki`, `$4E80` reads the controls at `$E039` and wants exactly `$B0`. `$4E89` to `$4EE8` makes the cats, `$4EEC` to `$4F46` moves them when the button changes, and `$4F66` draws the heart.

**Sets.** Run in all four: `kageki`, `kagekiu`, `kagekij` and `kagekih`.

<img src="docs/img/kageki-cats.gif" width="360" alt="Kageki's continue countdown with a pale cat on the left and an orange cat on the right walking towards each other until they meet and a red heart appears above them">

*`kageki` in MAME, from a recording of real inputs; nothing poked. Control: the same game and timing with Button 2 left out of the hold in step 2 shows no cats. In MAME only, not tried on a real board.*

Video: [Kageki on YouTube](https://www.youtube.com/watch?v=PkddTXLfExs)

## Kuri Kinton (Taito, 1988)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1988; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

**It needs the Service button, which is inside the cabinet.** It still counts as an egg: a hidden signature does, even when it needs a cabinet switch, as in [Shadow Land](#shadow-land--youkai-douchuuki-namco-1987). Interpretation: it was meant for the maker, not for players.

**Steps:**

1. Play to the scene with the red cave wall and the river, where the right-hand power bar reads WINNY.WINDY. It is scene 27 by the program's own table.
2. As that scene scrolls in, hold **Service + 2P Start + Player 1 Button 1**. Player 1 Up, Down and Button 2 must not be pressed.
3. "© TAITO CORPORATION 1988" appears near the top of the screen.

The recording gets to the scene quickly through the power-on stage select: hold Service from power-on until SERVICE SW ERROR, let go, press 1P Start three times, then Service, then 1P Start. The line does not depend on that.

**In the ROM** (main CPU, the same addresses in all four sets). The scene's set-up calls the check at `$3B79`. `$3C9F` to `$3CB0` reads `$8016` for Service and 2P Start, and `$8013` for Button 1. `$3CB5` to `$3CD2` takes `$55` from each stored byte and writes the line to the screen at `$C616`. The stored line is at `$3CD3`. Because of the `$55` it does not show in a text search of the ROM.

**Sets.** Run in `kurikint`, `kurikintj`, `kurikintu` and `kurikintw`. The prototype, `kurikinta`, does not have the routine.

<img src="docs/img/kurikint-taito.gif" width="360" alt="Kuri Kinton's red cave scene with a river, where © TAITO CORPORATION 1988 appears near the top of the screen as the fight with WINNY.WINDY begins">

*`kurikint` in MAME, from a recording of real inputs; nothing poked. The game was played by a script through the normal controls. Control: the same run without the Service button shows no line. In MAME only, not tried on a real board.*

Video: [Kuri Kinton on YouTube](https://www.youtube.com/watch?v=mur9IelQEy8)

## Silk Worm (Tecmo, 1988)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots of this table were already online. Only the reading is new.

The initials on the high-score page the game starts with, one table for the helicopter and one for the jeep, spell this:

**TECMO, TECMO, HARIMOTO.Y**

**How to read it:** read the first letters from top to bottom: TECMO in the HELI table and TECMO again in the JEEP table. Then read the last letters from the bottom of the page to the top: HARIMOTO.Y.

All the rows, in order. HELI: `T.Y`, `E..`, `C.O`, `M.T`, `O.O`. JEEP: `T.M`, `E.I`, `C.R`, `M.A`, `O.H`.

Interpretation: HARIMOTO is probably a person's name, with the initial Y. That is our reading.

<img src="docs/img/silkworm-tecmo.gif" width="720" alt="Silk Worm's BEST PLAYERS page with the first letters lighting up downwards and the last letters upwards, while TECMO, TECMO and HARIMOTO.Y are written out beside it">

*`silkworm` in MAME, its own BEST PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Silk Worm on YouTube](https://www.youtube.com/watch?v=VmoMdkQ1-84)

<img src="docs/img/silkworm-tecmo.png" width="360" alt="Silk Worm's BEST PLAYERS page as the game shows it, with five HELI and five JEEP scores of 30000">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 2 minutes after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** `silkworm`, `silkwormj` and the bootleg `silkwormb2` show the same table. The bootleg `silkwormb` and the prototype `silkwormp` are not checked: their table did not come up in ten minutes. Seen in MAME only, not on a real board. The ROM was not read.

## Cyber Tank (Coreland, 1988)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots of this table were already online. Only the reading is new.

Places 9 to 16 on the high-score page the game starts with spell most of its maker's name:

**CORELAND TECHNOLO**

**How to read it:** each player has two groups of letters, and in these places each group is one letter three times. Read the left groups from place 9 down to place 16, then the right groups the same way. The word space is ours.

All the rows, in order: `YAN SAN`, `UCH ASA`, `IKI SIM`, `SAK IGA`, `HIR TER`, `KIE OOK`, `TAK SAT`, `TAK DAA`, `CCC TTT`, `OOO EEE`, `RRR CCC`, `EEE HHH`, `LLL NNN`, `AAA OOO`, `NNN LLL`, `DDD OOO`, `YUT AN`, `XXX YYY`, `CCC QQQ`, `AHY ON`.

The message stops at TECHNOLO. The maker was Coreland Technology. Places 1 to 8 and 17 to 20 are not part of it.

<img src="docs/img/cybertnk-coreland.gif" width="720" alt="Cyber Tank's FAR OUT PLAYERS page across two screens, with the groups of letters in places 9 to 16 lighting up in turn, while CORELAND TECHNOLO is written out below">

*`cybertnk` in MAME, its own FAR OUT PLAYERS page, across two screens; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Cyber Tank on YouTube](https://www.youtube.com/watch?v=iqyiel8zYN8)

<img src="docs/img/cybertnk-coreland.png" width="360" alt="Cyber Tank's FAR OUT PLAYERS page as the game shows it, with places 1 to 10 on the left screen and 11 to 20 on the right">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 63 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** `cybertnk`, the only set in MAME. Seen in MAME only, not on a real board. The ROM was not read.

## China Gate (Technos Japan, 1988)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The initials on the BEST 5 PLAYERS page spell this:

**TULIP, MARCH, GONTA**

**How to read it:** read the first letters from top to bottom, then the second letters, then the third. All 15 letters are used.

All the rows, in order: `TMG`, `UAO`, `LRN`, `ICT`, `PHA`.

TULIP and MARCH are English words. GONTA is a Japanese nickname, and can also mean a naughty child. Interpretation: all three may be nicknames of the people who made the game. Nothing on the page says so.

<img src="docs/img/chinagat-tulip.gif" width="720" alt="China Gate's BEST 5 PLAYERS page with the three columns of initials lighting up one letter at a time, while TULIP, MARCH and GONTA are written out beside it">

*`chinagat` in MAME, its own BEST 5 PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/chinagat-tulip.png" width="360" alt="China Gate's BEST 5 PLAYERS page as the game shows it, with five scores from TMG with 30000 to PHA with 4000">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 60 seconds after switch-on (66 in the other three sets). A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 5 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** all four show the same names: `chinagat`, `saiyugou` and the bootlegs `saiyugoub1` and `saiyugoub2`. Seen in MAME only, not on a real board.

## All American Football (Leland, 1989)

**★ New find: free play at switch-on (start-up bug, player-triggered) (limited search):**

In the ROM since 1989; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

This looks like a slip in the program, not a planted secret (interpretation). Nothing in the code marks it out as special.

**Steps:** hold any player's **action button** and switch the machine on. Let go once the picture appears. The page says FREE PLAY instead of INSERT COINS, and **1P Start** begins a match with no coin.

**The window is under half a second.** The button must be down at some moment between about 0.06 and 0.47 seconds after switch-on, so hold it before the power goes on.

| Button down | What the game loads, in MAME |
|---|---|
| at any time in frames 4 to 31 | no price at all: free play |
| only from frame 32, 33 or 34 | part of the settings: a price of 3 coins and a garbled serial number |
| only from frame 35 or later | its normal settings |

The game runs at 65.96 frames a second.

**Cause.** The start-up code already watches for a button while it waits to read its settings chip. A press sends it on to the next page too early. The settings stay at zero, and a price of zero is free play. The chip itself is not changed, so the next ordinary switch-on is back to normal.

**Other ways in.** All four action buttons do it. So does a coin, or the service credit switch, in the same half second. The Start buttons and the joysticks do nothing.

**Revisions.** Only revision E, `aafb`. Revisions C and D (`aafbc`, `aafbd2p`) keep their price with the same inputs. Revision B does not run properly in MAME.

<img src="docs/img/aafb-free-play.gif" width="360" alt="All American Football's staff page with FREE PLAY in the corner, then the team page and a match under way">

*`aafb` in MAME, from a recording of real inputs, no coin; nothing poked. The GIF is made of stills and its timing is not to scale. In MAME only, not tried on a real board.*

<img src="docs/img/aafb-free-play.png" width="720" alt="Two stills: on the left the staff page says FREE PLAY with a garbled serial number, on the right the controls page says INSERT COINS with serial number 12345678E">

*Left: the action button held at switch-on. Right: the control, nothing held, still asking for coins. The same bug garbles the serial number on the left.*

## Task Force Harrier (UPL, 1989)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots of this table were already online ([MobyGames](https://www.mobygames.com/game/90340/task-force-harrier/screenshots/arcade/969601/), 21 April 2019). Only the reading is new here.

The five columns of names on the game's own high-score page spell this:

**MASUOSAN, SAZAESAN, NORISUKE, TARACHAN, ANAGOKUN**

**How to read it:** read the first letters from top to bottom, then the second letters, and so on to the fifth. All 40 letters are used, with none left over.

All the rows, in order: `MSNTA`, `AAOAN`, `SZRRA`, `UAIAG`, `OESCO`, `SSUHK`, `AAKAU`, `NNENN`.

The names are characters from Sazae-san, a long-running Japanese family comic and cartoon: Masuo, Sazae, Norisuke, Tara-chan and Anago. The -san, -chan and -kun on the end are Japanese forms of address. Two more names that may be from the same comic, WAKAME and KATSUO, are in the table of [Thunder Dragon](#thunder-dragon-nmk--tecmo-1991).

<img src="docs/img/tharrier-names.gif" width="720" alt="Task Force Harrier's high-score page with the five columns of names lighting up one letter at a time, while MASUOSAN, SAZAESAN, NORISUKE, TARACHAN and ANAGOKUN are written out beside it">

*`tharrier` in MAME, its own high-score page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Task Force Harrier on YouTube](https://www.youtube.com/watch?v=Lu9qX79XMfQ)

<img src="docs/img/tharrier-names.png" width="360" alt="Task Force Harrier's high-score page as the game shows it, with eight scores from MSNTA with 82400 to NNENN with 8900">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 56 seconds after switch-on. A new high score pushes the lines down and breaks the message.

**Sets checked:** all three show the same table: `tharrier`, `tharrieru` and the bootleg `tharrierb`. Seen in MAME only, not on a real board.

**Not the same thing:** the hidden staff list in this game's ending is separate. It needs a trigger, and mills5 published it in December 2026.

## SAR - Search And Rescue (SNK, 1989)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1989; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

With MEG, URI or AYA in the best-ten table, a button hold and a ten-press code bring up a special demonstration, played on a level that we found no way to reach in ordinary play, then extra objects on the title scene and one last object. Two players' controls are needed.

**Steps:**

1. Enter **MEG**, **URI** or **AYA** as your name in the best ten. The score must be over 5010. At name entry each letter starts at a dot: Up adds one, Push 1 confirms, and a fourth Push 1 ends it. Do not switch off, or the table is lost.
2. With no credit in, wait for attract mode to show the ranking page.
3. Before the colour sweep on that page ends, hold all of these together, and keep holding until the name turns yellow:
   - player 1: **Up, Left, Push 1, Push 2, Start**;
   - player 2: **Down, Right, Push 1, Push 2, Start**.
4. Let go of everything and at once enter **Up, Up, Down, Down, Left, Right, Left, Right, Push 1, Push 2**. Centre the controls after every press, the last one included. There are about 3 seconds for the whole code, counted from when the hold was accepted. Player 1 entered it here.
5. The next demonstration is the special one. Put a credit in during it.
6. At the title, small figures come in round the planet. Both players hold **Push 1 + Push 2**, and while they are held, press **1 player Start**. One last object then crosses the star map from right to left.

<img src="docs/img/searcharj-secret.gif" width="360" alt="The ranking page with MEG turning from white to yellow, then a demonstration on a green grated floor, on a level that we found no way to reach in ordinary play, a square ring of small figures closing in and opening out on the title, and a dark red shape crossing the bottom of a star map">

*`searcharj` in MAME, from playback of the MEG recording; all inputs given by script; nothing poked. The GIF is made of selected frames and its timing is not to scale.*

Video: [SAR - Search And Rescue on YouTube](https://www.youtube.com/watch?v=IIIUjCRsnUY)

<img src="docs/img/searcharj-demo-compare.png" width="720" alt="Left: the special demonstration, two armed figures on a green grated floor. Right: the normal demonstration on a grey tiled floor">

*Left: the special demonstration after the hold and code. Right: the control with no hold, showing the normal one. Each is 600 frames after its demonstration started. The labels on the picture were added.*

**The level.** The special demonstration starts at position `$7200`, the last entry with anything in it in the map table (`$3362DC`). We found no way to reach it in ordinary play. A new game starts at `$0200`. The doorway tables go no higher than `$7100`, and the doorway there leads elsewhere. Scrolling is locked at `$7100`, and no start, continue or fall that we read gives `$7200`. 48 of its 52 different map blocks are on no other screen. Interpretation (our reading, not proved): it looks unfinished, with no enemies, no exit and blank space past its top edge.

The game that follows plays the same as without the secret, in the two minutes compared (one player, first stage, sound not compared).

<img src="docs/img/searcharj-hidden-level.png" width="720" alt="Four screens side by side: the special demonstration, the same green floor in a game, a grey room with a large machine at the last position the doorways reach, and an ordinary green stage 3 floor">

*`searcharj` in MAME. Left to right: the special demonstration (natural); the same place in a game (start position POKED); `$7100`, the highest position the doorways reach (POKED); ordinary stage 3 at `$2A00`, the nearest in style (POKED). The labels on the picture were added.*

**Controls.** With MEG in the table, leaving the hold out gave none of the three effects. So did Right instead of Left as the fifth press.

**Not known:** who or what MEG, URI and AYA are, what the small figures and the dark red shape are, and whether SNK meant the level to be played.

**Limits.** Japanese set `searcharj` only, in MAME, not on real hardware. All inputs, name entry included, were given by script, with no memory write. There was one full run for each of the three names, each with the name in 10th place. By the code any of the ten places will do. `searchar` and `searcharu` were not run. The account of the level is one person's reading of the code, and runs in MAME: a route that we missed can't be ruled out.

**In the ROM** (main CPU): the names are at `$4CE2` and the code at `$4CEB`. The hold and names are tested at `$4B56` to `$4BD2`, and the code at `$4C04` to `$4CB6`.

## Pig Out (Leland, 1990)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Places 11 to 42 of the high-score table the game starts with spell this:

**THIS LITTLE PIGGY WENT TO MARKET SO THIS LITTLE PIGGY WENT WEE WEE WEE ALL THE WAY HOME AND THAT IS THE END OF MY STORY**

**How to read it:** start at place 11, THI, and read down each column to place 42, ORY. All 94 letters are used. The word spaces are ours.

<img src="docs/img/pigout-message.gif" width="720" alt="Pig Out's CALORIE GALLERY high-score page with the initials from place 11 to place 42 lighting up one word at a time, while THIS LITTLE PIGGY WENT TO MARKET and the rest of the rhyme is written out beside it">

*`pigout` in MAME, its own high-score page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

Video: [Pig Out on YouTube](https://www.youtube.com/watch?v=4e0cBOgrzMg)

**Where to see it:** switch on and wait. In MAME the page, called THE CALORIE GALLERY!, is complete about 11 seconds after switch-on and stays for about 8 seconds. A new high score pushes the lines down and breaks the rhyme.

**On a real machine:** [a photo posted on Instagram](https://www.instagram.com/p/DV2cyG3jcm4/) in March 2026 shows the same table with the rhyme two places lower, pushed down by new scores. The rhyme can be read in it from place 19 to place 44. The post is not known to mention the rhyme.

**In the ROM:** the table is at `$08EC` in `pigout` and `$08C8` in `pigouta`, seven bytes a line, and is the same in both. Places 1 to 10 and 43 to 48 hold ordinary sets of initials.

## Liquid Kids (Taito, 1990)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1990; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked). The code has the same shape as [Ben Bero Beh's](#ben-bero-beh-taito-1984), which was already published: both Starts held at GAME OVER, and two buttons pressed together exactly twice. That one shows "COPYRIGHT BY KUMAGAYA TSC".

Two hidden pages follow GAME OVER. The first reads:

> COPYRIGHT BY / KUMAGAYA LABO

The second reads:

> SPECIAL THANKS TO / GAMERS ASSOCIATION / AND / HIROSAKI SHUTOKEIKAKU

**Steps.** Both players' Start buttons are needed:

1. Put in two coins and start a two-player game.
2. Lose with both players and let both CONTINUE counts run out. One shared GAME OVER page comes up for about four seconds.
3. While it shows, hold **1P Start + 2P Start**.
4. Still holding them, press player 1's **Button 1 and Button 2 together exactly twice**. Let go of both between the presses. Once or three times does nothing.
5. When GAME OVER ends, the first page appears.
6. Within a second and a half of that, hold player 1 **Left + Button 1**. The second page appears.

**In the ROM** (main CPU, the same addresses in all three sets). `$1930` skips the page unless player 2 has joined. `$1970` to `$19AC` counts the presses for 225 frames, and `$19B0` wants exactly 2. `$19F0` to `$1A10` looks for Left and Button 1 for 91 frames. The first page's text is drawn at `$19CA` and `$19E2`, and the second's at `$1A2A`, `$1A46` and `$1A72`.

**Sets.** Run: `liquidk`. Code matches, not run: `liquidku` and `mizubaku`.

**Not the same thing:** the game's default score table spells KUMAGAYA BUNSITU, with no trigger. That is [a separate find](#kumagaya-bunsitu-in-five-taito-games-taito-198790).

<img src="docs/img/liquidk-gameover.gif" width="720" alt="Two runs of Liquid Kids side by side after GAME OVER: on the left COPYRIGHT BY KUMAGAYA LABO, then SPECIAL THANKS TO GAMERS ASSOCIATION AND HIROSAKI SHUTOKEIKAKU; on the right only the Taito logo">

*`liquidk` in MAME, from recordings of real inputs; nothing poked. Left: the two buttons pressed together twice. Right: the control, pressed once, which shows neither page. In MAME only, not tried on a real board.*

Video: [Liquid Kids on YouTube](https://www.youtube.com/watch?v=uCMU9nJhRu8)

## Super Burger Time (Data East, 1990)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The three columns of initials on the BEST PLAYERS page spell this:

**OMAEWASEKA, RASIKAKENA, TUTIEIKEYO**

**How to read it:** read the first letters from top to bottom, then the second letters, then the third. Run the three together. All 30 letters are used.

All the rows, in order: `ORT`, `MAU`, `AST`, `EII`, `WKE`, `AAI`, `SKK`, `EEE`, `KNY`, `AAO`.

**What it says.** Interpretation: run together, it splits into OMAE WA SEKARASIKA KEN ATUTI E IKE YO, a sentence in the dialect of Kyushu, in the south of Japan. In that reading SEKARASIKA is "annoying", KEN is "because" and ATUTI is atchi, "over there". Our translation: "You're annoying, so go away!" No speaker of the dialect has checked it.

<img src="docs/img/supbtime-omae.gif" width="720" alt="Super Burger Time's BEST PLAYERS page with the three columns of initials lighting up one letter at a time, while OMAEWASEKA, RASIKAKENA and TUTIEIKEYO are written out beside it">

*`supbtime` in MAME, its own BEST PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/supbtime-omae.png" width="360" alt="Super Burger Time's BEST PLAYERS page as the game shows it, with ten scores from ORT with 100000 to AAO with 17800">

*The same page with nothing added. The game itself draws the first line over the headings. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 15 seconds after switch-on (21 in `supbtimej`). A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 10 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** all three show the same names: `supbtime`, `supbtimea` and `supbtimej`. Seen in MAME only, not on a real board.

## Racing Beat (Taito, 1991)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1991; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

Three staff texts scroll through the rear-view mirror during the demo race.

**Steps:** no coin is needed. Hold one of these from before the demo race starts:

| Text | Hold | Colour |
|---|---|---|
| 1 | Gas + Pit In | green |
| 2 | 1P Start + Gas | yellow |
| 3 | 1P Start + Gas + Pit In | white |

The game looks at the controls during 81 frames as the demo race is set up, so they must already be held then. In the recordings they are held from about 10 seconds after power-on. The text scrolls from right to left. The whole of texts 2 and 3 takes about 55 seconds.

**The texts**, spelled as in the game. A stroke marks each gap:

1. TEAM RACING BEAT #1 / PROJECT READER / H.SAKOU / DESIGNER / T.FUJITA / T.TOMITA / T.HIROSAWA / KOZO / HARDWARE / M.YAMAGUCHI / CABINET DESIGNER / A.NOMURA / MECHANIC / I.YAMADA
2. TEAM RACING BEAT #2 / SOFTWAER DESIGNER / T.TSUKANO / H.HASHIMOTO / M.KINOSHITA / T.KOIKE / AND NJK M.OKAMOTO / SOUND PRODUCE & EFFECTS / M.TAKAKI / SOUND COMPOSER / T.KAWAMOTO / AND OTHER PEOPLE
3. 3GM FZR1000 [call sign left out] / E-AT CIVIC TSUKANO / FC3S RX-7 [call sign left out] / UKEE... SARUS! / MEIFUMADOH KOIKE / R32 SKYLINE TOMITA / ZUNTATA MAR. / TSUKASA DOOL / TAMA CHAN / HP9000 TURBO SRX

Text 3 names two amateur radio call signs. They are personal, so they are left out here and masked in the picture.

Texts 2 and 3 were read on the screen from beginning to end and match the program. The recording of text 1 stops part of the way through, so the rest of text 1, after KOZO, is taken from the program.

**In the ROM** (main CPU):

| What | `racingb` | `racingbj` |
|---|---|---|
| Demo race only | `$1F1EA` | `$1F1BE` |
| Reads 1P Start, Gas and Pit In | `$1F200` | `$1F1D4` |
| Draws texts 1, 2 and 3 | `$1F634`, `$1F654`, `$1F674` | `$1F608`, `$1F628`, `$1F648` |
| Text 1 | `$FE78` | `$FE4C` |
| Text 2 | `$FF6E` | `$FF42` |
| Text 3 | `$10064` | `$10038` |

**Sets.** Run: `racingb`. Code matches, not run: `racingbj`, with the same routine and texts `$2C` lower.

<img src="docs/img/racingb-staff.gif" width="720" alt="Two runs of Racing Beat's demo race side by side: on the left green text beginning TEAM RACING BEAT #1 scrolls through the rear-view mirror, on the right the mirror is empty">

*Text 1: `racingb` in MAME, from recordings of real inputs; nothing poked. Left: Gas + Pit In. Right: the control, Gas only. The mirror is shown again, enlarged, under each picture.*

Video: [Racing Beat on YouTube](https://www.youtube.com/watch?v=uXMqaNB65Eo)

| Text 2 | Text 3 |
|---|---|
| <img src="docs/img/racingb-text2.gif" width="360" alt="Racing Beat's rear-view mirror, enlarged, with the staff text from TEAM RACING BEAT #2 to AND OTHER PEOPLE scrolling through it, above the same mirror empty"> | <img src="docs/img/racingb-text3.gif" width="360" alt="Racing Beat's rear-view mirror, enlarged, with the text from 3GM FZR1000 to HP9000 TURBO SRX scrolling through it and two call signs under black boxes, above the same mirror empty"> |

*Texts 2 and 3: the mirror only, enlarged, from recordings of real inputs in `racingb`; nothing poked. The black boxes were added by us. Controls, below each: 1P Start only, and 1P Start + Pit In without Gas. The mirror stays empty. In MAME only, not tried on a real board.*

## Double Axle (Taito, 1991)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1991; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

A plain brick wall appears behind the Taito logo. There is no text.

**Steps:**

1. Put in no coin. Leave the gear shift where it rests.
2. Hold **Start + Nitro** before the page with the blue TAITO logo begins, and keep holding.
3. As the logo slides in, the wall fades in behind it. It fades out again once the logo has come to rest. Without the buttons the logo has a black background.

**This is not the brick wall in the normal title**, which everybody sees:

| | Hidden wall | Normal title's wall |
|---|---|---|
| Page | the TAITO logo page | the title page, which comes after it |
| Needs | Start + Nitro held | nothing |
| Looks like | plain dark bricks with nothing painted on them, the big blue logo moving in front | lighter bricks with a pink dinosaur, a POWER! flag and DOUBLE AXLE painted on them, and the copyright lines |
| What happens | it fades in behind the logo, then out | a monster truck smashes through it and the title drops in |

<img src="docs/img/dblaxle-wall.gif" width="720" alt="Two runs of Double Axle side by side: the blue Taito logo slides in, on the left in front of a brown brick wall and on the right on a black background">

*`dblaxle` in MAME, from recordings of real inputs; nothing poked. Left: Start + Nitro held. Right: the control, Nitro only, with a black background. In MAME only, not tried on a real board.*

Video: [Double Axle on YouTube](https://www.youtube.com/watch?v=9dBBZo6ZxLM)

<img src="docs/img/dblaxle-wall-and-title.png" width="720" alt="Three pictures: the plain hidden wall behind the Taito logo, the normal title's lighter wall with a painted pink dinosaur, and a monster truck coming through that wall">

*Left: the hidden wall. Middle and right: the normal title's wall, whole and then with the truck coming through it. All three are `dblaxle` in MAME.*

**In the ROM** (main CPU). The game tests the controls once, as the logo page is set up:

| | `dblaxle` | `dblaxleua` | `dblaxleul` | `pwheelsj` |
|---|---|---|---|---|
| Test: Start and Nitro down, gear shift at rest | `$AD90` | `$AD90` | `$101E4` | `$10110` |
| Wall picture data | `$78DA8` | `$78D84` | `$78EC2` | `$78DE2` |

In `dblaxle`, `$ADBA` to `$ADDC` draws the wall. The same picture data is used in one other place, `$C470`. That page was not looked into.

**Sets.** Run: `dblaxle`. Code matches, not run: `dblaxleua`, `dblaxleul` and `pwheelsj`. Not run or read, because ROMs were missing: `dblaxleu`.

## Thunder Dragon (NMK / Tecmo, 1991)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The first three letters of the names on THE BEST PLAYERS page spell this:

**MARUCHANDAYO, IKEZUKENCHAN, WAKAMEKATSUO**

**How to read it:** read the first letters from top to bottom, then the second letters, then the third. That uses 36 letters. The names are longer than that, and the letters after the third are not part of it.

All the rows, in order: `MIWINTER`, `AKARINGO`, `REKINDLE`, `UZAZAZA`, `CUMBRIA?`, `HKENJI`, `AEKOTO`, `NNA+&YJJ`, `DCTIMER`, `AHSU@:`, `YAUHITSU`, `ONO`.

**What it says.** Interpretation:

- MARUCHAN DAYO is "it's Maru-chan". Maru-chan is a nickname, and we don't know whose.
- IKEZU KENCHAN is "mean Ken-chan", if IKEZU is the western Japanese word for spiteful.
- WAKAME and KATSUO may be the younger sister and brother in Sazae-san, the long-running Japanese family comic. Both words are also food: seaweed and bonito. [Task Force Harrier](#task-force-harrier-upl-1989), of 1989, has five names from the same comic in its table.

The rest of each name, such as WINTER and CUMBRIA, is not understood.

<img src="docs/img/tdragon-names.gif" width="720" alt="Thunder Dragon's THE BEST PLAYERS page with the first three letters of the twelve names lighting up one at a time, while MARUCHANDAYO, IKEZUKENCHAN and WAKAMEKATSUO are written out beside it">

*`tdragon` in MAME, its own THE BEST PLAYERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/tdragon-names.png" width="360" alt="Thunder Dragon's THE BEST PLAYERS page as the game shows it, with twelve scores from MIWINTER with 3210 to ONO with 6">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 12 seconds after switch-on (6 in `tdragonb2`). A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 12 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** `tdragon`, `tdragon1` and the bootlegs `tdragonb2` and `tdragonb3` show the same names. The bootleg `tdragonb` has the same list in memory, but its page did not come up in 4 minutes. Seen in MAME only, not on a real board.

## Hacha Mecha Fighter (NMK, 1991)

**Previously known (Kani Kani Club, April 2026):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

[Kani Kani Club](https://kani.no.coocan.jp/hachamechafighter/hachamechafighter.htm) published the rows of this game's score table first, and says that they read downwards. It does not say what they spell. **New research:** the decoded words.

The ten rows on THE BEST 10 PLAYERS page, in order: `ZMH`, `OOA`, `UNN`, `MKA`, `IIT`, `CCA`, `HHR`, `AIO`, `ADO`, `NAU`.

Read the first letters from top to bottom, then the second letters, then the third:

**ZOUMICHAAN, MONKICHIDA, HANATAROOU**

**Places 11 to 50, read from memory.** Kani Kani Club lists 50 places, and ten more rows described below. In MAME we saw only places 1 to 10 come up. We don't know whether the game ever shows the rest. We read the rest from the game's memory, without changing it. Read the same way, ten places at a time, they spell:

| Places | First letters | Second letters | Third letters |
|---|---|---|---|
| 11 to 20 | LIONELSDEI | MATSUTAAKE | NYORONYORO |
| 21 to 30 | FLOPPYDISK | ICEMULATOR | TOKYOHOSOU |
| 31 to 40 | LABORATORY | TECHNOCARD | ADVENTURED |
| 41 to 50 | WAKAMESOUP | VIDEOGAMES | MAEDAAKIRA |

Kani Kani Club also lists a separate bottom ten: `MIW`, `AKA`, `REK`, `UZA`, `CUM`, `HKE`, `AEC`, `NNH`, `YZA`, `OIN`. Read the same way, it spells MARUCHANYO, IKEZUKENZI, WAKAMECHAN. We took these rows from that page, then found the same ten in the game's memory in MAME, a little after place 50. We have not seen them on the screen. Interpretation: it is close to the message in [Thunder Dragon](#thunder-dragon-nmk--tecmo-1991), by the same maker.

**What it says.** Interpretation: ZOUMICHAAN and HANATAROOU look like nicknames or given names stretched to ten letters, and MONKICHIDA may be "it's Monkichi". The words in memory are a mix: matsutake is a mushroom, nyoronyoro is a word for slithering, Tokyo hosou is "Tokyo broadcasting", and wakame soup is seaweed soup. Maeda Akira is a man's name. We don't know why they were chosen, and LIONELSDEI is not understood.

**Where to see it:** switch on and wait. In MAME the page comes up about 36 seconds after switch-on.

**Sets checked:** `hachamf`, `hachamfa` and the bootleg `hachamfb` show the page. The location test `hachamfp` has the same list in memory, but its page did not come up in 4 minutes. Not checked: the bootleg `hachamfb2`, because our copy is incomplete. Seen in MAME only, not on a real board.

## RoboCop 2 (Data East, 1991)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

The initials on THE BEST LAW ENFORCERS page spell this:

**NOMURAA, ISHIKAW, INOUE.T &MICHIHO!**

**How to read it:** take places 1 to 7 first. Read the first letters from top to bottom, then the second letters, then the third. Then read places 8 to 10 straight across. All 30 characters are used.

All the rows, in order: `NII`, `OSN`, `MHO`, `UIU`, `RKE`, `AA.`, `AWT`, `&MI`, `CHI`, `HO!`.

**What it says.** Interpretation: NOMURA, ISHIKAWA and INOUE are Japanese surnames, and MICHIHO is a given name. The columns are seven letters long, so ISHIKAWA loses its last A. The spare A after NOMURA and the T after INOUE may be initials. They may be people who made the game, but we have not matched them to a staff list.

<img src="docs/img/robocop2-names.gif" width="720" alt="RoboCop 2's THE BEST LAW ENFORCERS page with the initials lighting up one letter at a time, while NOMURAA, ISHIKAW, INOUE.T and &MICHIHO! are written out beside it">

*`robocop2` in MAME, its own THE BEST LAW ENFORCERS page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/robocop2-names.png" width="360" alt="RoboCop 2's THE BEST LAW ENFORCERS page as the game shows it, with ten scores from NII with 10000 to HO! with 1000">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 30 seconds after switch-on (33 in the other three sets). A new high score pushes the lines down and breaks the message.

**The whole table:** the list in the game's memory has 10 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** all four show the same names: `robocop2`, `robocop2j`, `robocop2u` and `robocop2ua`. Seen in MAME only, not on a real board.

## Arabian Magic (Taito, 1992)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1992; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

A bear in a turban fills the screen and waves. The only text is OK.

**Steps:**

1. Put in no coin. Wait for the demo fights in the title sequence.
2. While a demo fight plays, press player 1's **Button 1 three times**. OK appears at the bottom right.
3. Wait. When the demo fights end, about a minute later, the bear appears where the score table would normally come.

**In the ROM** (main CPU, the same addresses in all three sets). `$24750` to `$2477A` runs during the demo fights and counts three fresh presses. `$2477E` sets the flag and writes OK. `$24720` looks at the flag when the demo ends, and `$247A8` shows the bear.

**Sets.** Run: `arabianm`. Code matches, not run: `arabianmj` and `arabianmu`.

<img src="docs/img/arabianm-bear.gif" width="720" alt="Two runs of Arabian Magic side by side as the demo fights end: on the left a pink bear in a white turban waves from a green field, on the right THE BEST ARABIANS score table comes up">

*`arabianm` in MAME, from recordings of real inputs; nothing poked. Left: Button 1 pressed three times. Right: the control, pressed twice, which shows no OK and no bear. The GIF begins after the presses, so OK is not in it. In MAME only, not tried on a real board.*

Video: [Arabian Magic on YouTube](https://www.youtube.com/watch?v=kb7sZiQQgE0)

## Dino Rex (Taito, 1992)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1992; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The words **BYE-BYE TARABAR** appear in the middle of the screen for three seconds.

The code works only against the Ceratosaurus. In a one-player game the fourth opponent is always the Ceratosaurus, so **three wins come first**.

**Steps:**

1. Start a one-player game and win the first three matches.
2. Let go of everything before the fourth fight starts. Any other input first spoils the code until the next round.
3. As the fight starts, enter these ten, each pressed alone and let go before the next: **Up, Up, Down, Down, Left, Right, Left, Right, Button 2, Button 1**.

In the recording each press is 5 frames on and 5 off, the player is also a Ceratosaurus, and no continue was used.

**In the ROM** (main CPU, the same addresses in all three sets). The order of opponents is at `$5B60`: 1, 4, 3, 6, 7, 2, 5, where 6 is the Ceratosaurus. `$403F0` sets the reader up as any fight begins, but only the computer's routine for dinosaur 6, at `$42B9C`, runs it. The reader is at `$432E4` to `$434F6`. `$434F8` draws the text for 180 frames, and the text is at `$43558`.

**Sets.** Run: `dinorex`. Code matches, not run: `dinorexj` and `dinorexu`.

<img src="docs/img/dinorex-tarabar.gif" width="720" alt="Two runs of Dino Rex's fourth fight side by side: BYE-BYE TARABAR appears over the fight on the left and not on the right">

*`dinorex` in MAME, from recordings of real inputs; nothing poked. The three matches were played by a script that reads memory to see where the dinosaurs are, and writes none. Left: the whole code. Right: the control, with the last button left out. In MAME only, not tried on a real board.*

Video: [Dino Rex on YouTube](https://www.youtube.com/watch?v=ajmCdJRLEss)

It is not known who or what Tarabar is.

## Ring Rage (Taito, 1992)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1992; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The ring shakes during the wrestling demo. That is all: there is no text and no picture.

**Steps:**

1. Put in no coin. Wait for the wrestling demo.
2. Press player 1's **Button 1 exactly four times**, with less than a second between presses.
3. Press nothing for one second (60 frames). The ring shakes for about 20 frames and the wrestlers are jolted out of their holds.

A fifth press cancels it. In a real match the check never runs.

**In the ROM** (main CPU, the same addresses in all three sets). `$715A0` calls the check, in the demo only. `$71A3C` to `$71A66` counts new presses of Button 1, restarts a timer at each, and wants a count of 4 when the timer reaches 60. `$71A6E` to `$71A86` jolts the four wrestlers and sets the shake to 20 frames.

**Sets.** Run: `ringrage`. Code matches, not run: `ringragej` and `ringrageu`.

<img src="docs/img/ringrage-shake.gif" width="720" alt="Two runs of Ring Rage's wrestling demo side by side: on the left the ring jumps and two wrestlers are thrown out of their hold, on the right they stay locked together">

*`ringrage` in MAME, from recordings of real inputs; nothing poked. Left: four presses. Right: the control, three presses, and the ring stays still. In MAME only, not tried on a real board.*

## GunNail (NMK / Tecmo, 1993)

**★ New hidden message (no trigger) (limited search):**

Hidden message: something hidden on a screen the game shows by itself. The player does nothing to bring it up, so it is not counted as an egg.

Limited search: see [the sources checked](#prior-art-and-sources-checked). Screenshots or lists of this table may already be online. Only the reading is new.

Two lists of initials share one page, TOTAL HIGH SCORES and STAGE HIGH SCORES. They spell this:

**SANCHAN, MORIODA, KARASHI / BAIRITSU SYSTEM TOUSAICHUU**

**How to read it:** in the top list, read the first letters from top to bottom, then the second letters, then the third. Then do the same in the bottom list. All 45 letters are used.

All the rows, in order. TOTAL HIGH SCORES: `SMK`, `AOA`, `NRR`, `CIA`, `HOS`, `ADH`, `NAI`. STAGE HIGH SCORES: `BSU`, `AYS`, `ISA`, `RTI`, `IEC`, `TMH`, `STU`, `UOU`.

**What it says.** Our translation of the bottom list: "multiplier system on board", worded like a line in an advert. Interpretation: it is about the scoring.

The top list is not understood. SANCHAN looks like a nickname and KARASHI is the word for mustard, but we can't explain MORIODA or how the three go together.

<img src="docs/img/gunnail-system.gif" width="720" alt="GunNail's high-score page with the initials of both lists lighting up one letter at a time, while SANCHAN, MORIODA, KARASHI, BAIRITSU, SYSTEM and TOUSAICHUU are written out beside it">

*`gunnailb` in MAME, its own high-score page; nothing pressed, nothing poked. The colours and the words at the side were added by us. The game does not highlight anything.*

<img src="docs/img/gunnail-system.png" width="360" alt="GunNail's high-score page as the game shows it, with seven total scores from SMK with 1964 to NAI with 3, and eight stage scores of 100000 from BSU to UOU">

*The same page with nothing added. There is no control run, because there is no trigger.*

**Where to see it:** switch on and wait. In MAME the page comes up about 54 seconds after switch-on (48 in `gunnailp`). A new high score pushes the lines down and breaks the message.

**The whole table:** the two lists in the game's memory have 7 and 8 places, and the page shows all of them. Nothing else is hidden below. The memory was only read.

**Sets checked:** all three show the same names: `gunnail`, the location test `gunnailp` and the bootleg `gunnailb`. MAME dates the first 1993 and the other two 1992. Seen in MAME only, not on a real board.

## Also seen, not counted

The Domino Man and Rampage items were found in the same Bally Midway games. All were run in MAME with real inputs. None is counted as an egg.

- **Domino Man, four-step code** (`domino`, `dominoa`): an operator page. It opens the bookkeeping report without the test switch.
- **Rampage, revision 2, play record** (`rampage2`): a developer or operator page. It counts finished games by time played and racks reached. All three players hold Jump as the title page ends. Revision 3 does not have it.
- **Rampage, staff page** (`rampage`, `rampage2`): the game tells you to press Punch for directions, and this page is one of those that follow.
- **Rampage, "MICHELLE"** (`rampage`, `rampage2`): the name is on the tilt screen, and shows only while the cabinet's tilt switch is held closed.
- **Stern play counters** (Rescue, Minefield, Tazz-Mania, Armored Car): two four-digit counters, a statistics page. They show if buttons are held as an attract page is drawn: Button 1 in Rescue and Minefield, Up + Buttons 1 and 2 in Tazz-Mania, Right + Buttons 1 and 2 in Armored Car.

The next items are from Jaleco's games, run in MAME with real inputs. They are test pages, not eggs.

- **Kick Off, picture viewers** (`kickoff`, `kickoffb`): hold 1P Start at switch-on for a viewer of the moving graphics, or 2P Start for the scenery. Buttons 1 and 2 turn the pages.
- **Bombs Away, TEST MODE** (`bombsa`): hold 1P Start + 2P Start at switch-on.
- **Formation Z and Aeroboto, "PASS 201"** (`formatz`, `aeroboto`): hold any player 1 control at reset. It is a test of the protection chip, and is noted in MAME's source. A player 2 control instead is part of the same operator test. Williams' [Aeroboto Instruction Manual](https://files.arcadertfm.com/Aeroboto_Instruction_Manual_%2816-3028-101%29_Oct_1984.pdf) (16-3028-101, October 1984, page 8) says that holding the PLAYER-2 switch while turning the power on shows a 201 ERROR message, and the PLAYER-1 switch runs the PASS 201 test. It also says a stuck switch gives a test message and locks up. Formation Z has "COPYRIGHT BY JALECO LTD. JAPAN", upside down, where Aeroboto has its error text.
- **Iga Ninjyutsuden / Ninja Kazan, LOCATION TEST TABLE** (`iganinju`, `iganinjub`, `kazan`): a page of play statistics, opened by a sequence on the ranking page. It could not be completed in MAME: the code wants a value from an unused part of player 1's port, and MAME returns another. It was seen only with that value forced.

<img src="docs/img/formatz-copyright.png" width="360" alt="A black starry screen with COPYRIGHT BY JALECO LTD. JAPAN upside down in the middle">

*`formatz` in MAME, a player 2 control held through a reset, from a recording of real inputs; nothing poked. The reset in the recording was made by script. Control: nothing held starts the game as usual. Not tried on a real board.*

**Score tables that read straight down.** In these games the default high-score initials spell words if you simply read down the rows. Anyone could notice them, so they are not counted. All were seen in MAME with no inputs. Word spaces are ours, and prior art was not checked, except where the table says so.

| Game | Message |
|---|---|
| Kick and Run | KATO & ISHIZASHI |
| Roller Jammer | BY...NICHIBUTSU |
| Tube Panic | CONE.ENCOUNTER.TUBE.PANIC. |
| Brute Force | I LUV SUSAN |
| Ufo Robo Dangar | NICHIBUTSU CO. UFO ROBO DANGAR |
| Future Spy | KAJIHARA KATSUYA NAGATA EIRO MAIDA |
| A. D. 2083 and Hot Shocker | BRUNO DE GEORGIO |
| Minefield (The Logicshop bootleg) | J R HIT THE BIG ONE AND GOT TO THE TOP |
| Rescue (Free Enterprise Games bootleg) | J R WAS A BAD GUY BUT YOU CAN TOP HIM |
| Pig Newton | WJ BLEWETT and PIG NEWTON. Bill Blewett was already explained by [The History of How We Play](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/) in 2023 |
| Seicross | YOSUKE KAZUMI ASA |
| Pro Baseball Skill Tryout | YOU CAN NOW TRY OUT |
| Slap Fight | BATTEN-YOKA-YOKA-? |
| Two Tigers | DESIGNED BY ARCADE ENGINEERING INC FTL FLA |
| Solar Fox | DESIGNED BY ARCADE ENGINEERING |
| Turbo Tag | TURBO TAG BY, then six sets of initials |
| FixEight (`fixeight` and the Korean bootleg `fixeightbl`) | KANEKO SAN HA CHIYAHOYA SARETAI |
| Bad Dudes vs. Dragonninja | I AM A BOY EN AME FURU HI WA TENKI, in places 3 to 11 |
| Cotton | BIG COTTON PANTSU |

## Candidates

Not in the table above. Each was seen only with a memory write ("poked"), so none is a proven egg. Real-hardware information is welcome.

| Game | What is hidden | Why it is only a candidate | Evidence |
|---|---|---|---|
| Metal Soldier Isaac II (Taito, 1985), `msisaac` | SEX becomes three red hearts | The score table cannot be reached in MAME: the stand-in for its protection chip resets the phase. Phase poked, letters entered normally | poked |
| Super Rider (Taito, Venture Line licence, 1983), `suprridr` | "(C) DAIEI CO. LTD" | Hangs off an input bit MAME does not map | poked |
| Funny Mouse (Taito, Chuo licence, 1982), `funnymou` | "CHUO CO., LTD", then the game freezes | The same kind of unmapped bit, read during play | poked |
| Fighting Roller / Roller Aces (Kaneko, 1983), `fightrol`, `rollace`, `rollace2` | Screen filled with the KANEKO logo | Hangs off an address MAME does not map; two of the sets also need particular DIP settings | poked |

## Caveats

- MAME 0.285, emulation only, not real hardware.
- The Space Panic and operator screen recordings are of real inputs in MAME; neither has been tried on a cabinet. Their recordings and scripts are not in this repo.
- For the operator screen, the search for earlier reports was a short web search and one manual, Mr. Do's Castle, read as scanned text that is incomplete in places. The other games' manuals have not been checked.
- The operator screen's codes were read from each set's table. Loss of the counters at power-off follows from the drivers and the boot code; only a soft reset was tried. In the games with Button 1 codes, one DIP switch is read by the test for leaving the screen, so with it changed Left may not close it (read from the code, not run).
- Williams' hidden screens have not been tried on a cabinet. Their recordings and scripts are not in this repo. MAME was started from [saved settings memory](#saved-settings-memory), which holds the factory settings.
- Royal Mahjong was run on `royalmj` only, in MAME, not on a real board. Its recordings and scripts are not in this repo. All inputs were given by script. The tile swap was a small test; the double-up result is from the code only.
- The Pit's free game has not been tried on a real board. Its recordings and scripts are not in this repo.
- Snake Pit's sentence was read from the ROM of both sets and seen on the page of `snakepit` in MAME. It has not been checked on a real board.
- The Bally Midway entries have not been tried on a real board. Their recordings and scripts are not in this repo.
- Q*bert's Qubes and the Stern counters have not been tried on a real board. Their recordings and scripts are not in this repo.
- The UPL and Data East entries have not been tried on a real board. Their recordings and scripts are not in this repo. XX Mission's was not done by hand: every press was timed by script.
- The Namco entries have not been tried on a real board. Their recordings and scripts are not in this repo. World Stadium's presses were scripted at the pace of a person, not made by hand.
- The Cinematronics and Leland entries have not been tried on a real board. Their recordings and scripts are not in this repo. Dragon's Lair and Space Ace were run without their discs. All American Football's timings are MAME's, where the memory starts at zero; a real board may differ.
- Pig Out's rhyme was read from the ROM of both sets and seen on the page of both in MAME. A photo of a real machine also shows it (see [Pig Out](#pig-out-leland-1990)); we have not run it on a board.
- SAR - Search And Rescue was run on `searcharj` only, in MAME, not on a real board. Its recordings and script are not in this repo. All inputs were given by script.
- The Clay Pigeon entry has not been tried on a real board. Its recordings and scripts are not in this repo. All eleven makers' names were entered in MAME.
- The Combat entry has not been tried on a real board. Its recordings and scripts are not in this repo.
- Cyberball's names were read from the ROM of all three sets and seen on the page of all three in MAME. They have not been checked on a real board.
- The Jaleco and NMK entries have not been tried on a real board. Their recordings and scripts are not in this repo. Every press was timed by script. Valtric's TOMMY NAKASATO needs a one-frame press and was not done by hand.
- The Tehkan and Tecmo entries, and the Taito entries from 1987 to 1992, have not been tried on a real board. Their recordings and scripts are not in this repo. Every press was timed by script. Where a set is marked "code matches, not run", only its program was compared.
- Exzisus's and Kuri Kinton's copyright lines need the Service button inside the cabinet. Exzisus's operator's manual has not been found, so it may describe the line.
- Tecmo Bowl's two codes were not run in the prototype. The end of Racing Beat's text 1 is from the program, not from the screen.
- Solomon's Key's initials were read from the ROM and seen on the page of both sets in MAME. They have not been checked on a real board.
- The messages in the score tables of Demolition Derby, Zwackery, Wiz Warz, Bomb Jack, Ping-Pong King, Express Raider, Break Thru, Silk Worm, Cyber Tank and Task Force Harrier were read from the screen in MAME, not from the ROM. They have not been checked on a real board. Times are from stills taken every 3 seconds, or every half second for Task Force Harrier.
- The messages in the score tables of the Atari set of Time Pilot, Lode Runner IV, Gondomania, Extermination, The NewZealand Story, Don Doko Don, Liquid Kids, The Ninja Warriors, Heavy Barrel, Midnight Resistance, China Gate, Super Burger Time, Thunder Dragon, Hacha Mecha Fighter, RoboCop 2 and GunNail were read from the screen in MAME, and the whole lists from the game's memory while it ran. Nothing was poked, and the program was not followed. They have not been checked on a real board. Times are from stills taken every 3 seconds. Every meaning given is our own interpretation.
- The Three Stooges and Eliminator have a table row only, no section.
- The Taito and Bagman entries were proved with recordings or scripted inputs in MAME, not by hand on a cabinet. Where an
  input could not come from MAME's own controls (Straight Flush's serve button, N.Y. Captor's gun positions) it was
  written into the recording by script. Their recordings and scripts are not in this repo.
- **Neither the Fire One nor the Super Speed Race Junior trigger has been done by hand.** Both proofs are recordings of legitimate inputs assembled by script: the coin
  and Start were recorded live; the analogue pedal and steering (Super Speed Race Junior), the paddle positions (Fire One)
  and the DIP were written into the recording file. Playback pokes nothing. The default-DIP roll was shown with `$E2E8`
  poked, as a control only.
- The Super Speed Race Junior colour PROM has no known good dump in MAME, so the colours in the picture may differ from a
  real board's.
- Fire One: TMI, the four greetings and DOG were replayed, with a Button 2 control for TMI and for each greeting. The other nine joke initials
  are accounted for by the ROM table.
- The Return of the Invaders credits trigger is a recorded run of real inputs; the recording is not committed. The six-input combination was
  not tried by hand.
- "Not found in the sources checked" rests on the sources listed below for each game. For the new Taito, Bagman, Bally Midway, UPL, Data East, Namco, Cinematronics, Leland, Jaleco, NMK, Tehkan, Tecmo, Clay Pigeon and SAR - Search And Rescue eggs, for Royal Mahjong's password, and for the new hidden messages, it rests on a limited
  search: see [Prior art and sources checked](#prior-art-and-sources-checked). If you know of an earlier report, open an issue; I'd love to hear it.

### Prior art and sources checked

Published, and not claimed here:

- The rows marked "Previously known" name their sources in the label. These include TCRF (The Cutting Room Floor), arcade-history,
  the Atari Compendium, StrategyWiki, Lost in Translation, Gaming Hell, the shmups wiki and the Arcade Museum forum.
- The general idea behind Royal Mahjong's tile swap was already published, in a [blog post of 15 March 2009](http://migzou.blog84.fc2.com/blog-entry-238.html) about strip mahjong conversions of Royal Mahjong, not the original. The writer bought a board and played it. The post says that credit-bet mahjong games of this kind, at the highest pay-out setting, are programmed to swing the odds back to the player after taking a certain number of coins, and its tip was to play after someone who had lost heavily. It shows no code, and mentions no password, four numbers or tile swap.
- Journey's steps are on arcade-history, StrategyWiki and The Cutting Room Floor; Domino Man's staff page is on the Atari
  Compendium and The Cutting Room Floor; Discs of Tron's is in the Arcade Museum forum thread "Hidden messages in roms".
- The rows of three score tables, but not the messages in them: Demolition Derby's by The History of How We Play ([14 May 2023](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/)), Zwackery's by [Arcade History](https://www.arcade-history.com/?n=zwackery-model-385&page=detail&id=3262), which also names Brian Colin and Emil S. Golen as designers, and Wiz Warz's by [Arcade History](https://www.arcade-history.com/?n=wiz-wars&page=detail&id=3462), which names Fred Darmstadt as designer. Screenshots of the tables of Bomb Jack, Ping-Pong King, Express Raider, Silk Worm and Cyber Tank were already online.
- Hardcore Gaming 101's [Break Thru page](https://www.hardcoregaming101.net/breakthru/) notes that the initials on the score screen might hint at who made the game. It gives no names and no message.
- Task Force Harrier's score table, but not the message in it, is in a [MobyGames screenshot](https://www.mobygames.com/game/90340/task-force-harrier/screenshots/arcade/969601/) of 21 April 2019. mills5 published the hidden staff list in the same game's ending in December 2026.
- More messages in default high-score tables were already published by others, before we looked. None is claimed here:
  - The Battle Road, Lode Runner, Lode Runner II and Traverse USA, and the single-player table of Lode Runner IV: [Kino](https://mycophobia.org/kino_irem/).
  - Sky Smasher: a [Japanese games wiki](https://w.atwiki.jp/gcmatome/pages/6849.html), 2018.
  - Riddle of Pythagoras: the [Game Developer Research Institute](https://gdri.smspower.org/wiki/index.php/Exa_Planning_(credits)), 2022.
  - Columns and Columns II: [Sega Retro](https://segaretro.org/Columns/Production_credits).
  - Puzznic: onmode-ky, in the [AtariAge forum](https://forums.atariage.com/topic/189389-2011-taitospace-invaders-plug-n-play-anyone-try-it/), 2011.
- Hacha Mecha Fighter's rows, and that they read downwards, are on [Kani Kani Club](https://kani.no.coocan.jp/hachamechafighter/hachamechafighter.htm) (April 2026). It does not say what they spell.
- mills5 published Demolition Derby's steps for the main version ([11 October 2026](https://bsky.app/profile/mills5.bsky.social/post/3mxlzmya5fc2o)), showed World Stadium's JUN AMANAI message ([6 November 2026](https://bsky.app/profile/mills5.bsky.social/post/3mzmxvh52fk2n)) and was first to publish World Stadium's newspaper message ([6 November 2026](https://bsky.app/profile/mills5.bsky.social/post/3mzmxsvqes22n)), with the two players the other way round from the pair this repo gives.
- Wayder gave the steps for the face and the logo in The Return of Ishtar, in [a note dated 27 June 2026](https://wayder.blog.fc2.com/blog-entry-3122.html).
- SynaMax posted Blaster's four steps on [2 May 2026](https://forums.arcade-museum.com/threads/new-documentary-coming-soon.562941/).
- Q*bert's Qubes' free credits were posted by jrok in the Arcade Museum forum thread "Hidden Stuff". This repo adds the third-letter detail.
- Mutant Night's and Ninja-Kid II's steps are on Kani Kani Club ([Mutant Night](https://kani.no.coocan.jp/others/others.htm),
  [Ninja-Kid II](https://kani.no.coocan.jp/ninjakid2/ninjakid2.htm)); Atomic Robo-Kid's are on arcade-history and The Cutting Room Floor.
- Quester's steps are on [Kani Kani Club](https://kani.no.coocan.jp/others/others.htm) and The Cutting Room Floor; the steps for The Return of Ishtar's namco screen are on
  [Japanese Wikipedia](https://ja.wikipedia.org/wiki/%E3%82%A4%E3%82%B7%E3%82%BF%E3%83%BC%E3%81%AE%E5%BE%A9%E6%B4%BB).
- Combat's Morse code, its text and how to hear it are on The Cutting Room Floor. The page itself was not opened for this repo.
- City Connection's leftover title is on [Kani Kani Club](https://kani.no.coocan.jp/others/others.htm). The steps for Psychic 5's staff page are on The Cutting Room Floor and [Arcade History](https://www.arcade-history.com/game/2057/psychic-5). The swapped names in P-47 and Makai Densetsu, and the TOMMY NAKASATO text in Valtric's ROM, are on The Cutting Room Floor. Those pages were not opened for this repo.
- The endless lives in Dragon's Lair and Space Ace are listed by the [Dragon's Lair Project](http://www.dragons-lair-project.com/games/related/eastereggs.asp); Danger Zone's credit is on The Cutting Room Floor. This repo adds which sets have them.
- Tecmo Bowl's separate credits code, and copyright text in Exzisus's ROM, are on The Cutting Room Floor. Final Blow's mouse and dog picture was already known ([Time Extension, November 2024](https://www.timeextension.com/news/2024/11/taitos-final-blow-brings-some-arcade-boxing-to-the-nintendo-switch-and-ps4-later-this-week)). Solomon's Key's score table is shown to anyone who waits about two minutes, so others will have seen it, but no mention of the words was found. None of the first three is claimed here.
- `history.dat` (the MAME information file) says of Super Speed Race Junior: "Credits are hidden in the game ROM - begin at
  3A64 in the main CPU." The Arcade Database repeats it with the names. No trigger is given.
- `history.dat` says of Fire One: "Hidden messages can be found in ROM chip f0-1c10.4b" (MAME names the chip `fo-ic10.4b`).
  The Atari Compendium's Fire One page lists the text and possible credits (not fetched for this repo), though it runs "HI SUBODH"
  into "WASH YOUR MOUTH!", which the ROM dispatches separately.

Not found in the sources checked: Super Speed Race Junior's bump-count trigger; Fire One's Button 2 condition and the TMI
trigger. Sources checked: `history.dat`, the Arcade Database and one web search for Super Speed Race Junior's staff credits; for
Fire One, `history.dat`, the Atari Compendium listing (from a saved copy, not fetched for this repo) and a supplementary
search, which returned nothing. The Atari Compendium has no page for Super Speed Race Junior in its arcade list. TCRF was not
checked: TCRF does not allow automated access.


For Return of the Invaders, MAME's [driver](https://github.com/mamedev/mame/blob/mame0285/src/mame/taito/retofinv.cpp) records the staff names as ROM text only. Gaming Hell published both stages of the trigger in November 2026, crediting TCRF. What this repo adds is the check of the exact inputs, the timing and the six MAME sets.
Gaming Hell: https://www.gaminghell.co.uk/ReturnOfTheInvaders.html

Not found in the sources checked (limited search): Space Panic's hidden second line. Sources checked: MAME's `cosmic.cpp` driver (0.285) and a short web search (23 December 2026). The Cutting Room Floor was not checked: it does not permit automated access. This repo's own author also describes the line in [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/universal-space-panic.md#the-hidden-second-line).

Not found in the sources checked (limited search): Royal Mahjong's password, its four numbers and the tile swap. Searched on 1 January 2027. Not searched: operator manuals, old Japanese magazines, and "Nichibutsu Dokuhon" (2014), a fan book about Nichibutsu by the writer of that blog post. MAME's `royalmah.cpp` driver (0.285) has no comment about this password; it notes a different one for later Dynax games.

Not found in the sources checked (limited search): The Pit's free game at switch-on. Sources checked: a short web search (24 December 2026).

Not found in the sources checked (limited search): the sentence in Snake Pit's initials. The initials themselves were listed by The History of How We Play in ["Arcade Authorship: High Score Table Credits"](https://thehistoryofhowweplay.wordpress.com/2023/05/14/arcade-authorship-high-score-table-credits/) (2023), which says they may be pseudonyms. The search was made in December 2026.

For the Universal operator screen, a short web search (23 December 2026) found no earlier report. The [Mr. Do's Castle manual](https://archive.org/details/arcademanual_MrDosCastle_2) (scanned text, read 24 December 2026, incomplete in places) mentions no statistics screen or code. The other games' manuals have not been checked.

For [Williams' hidden screens](#williams-hidden-screens), published steps are credited in each section: Glen (nowhereman999), Sean Riddle, Dan Gibson, SynaMax, Jeff Vavasour (as told on Tyler Schoenke's page) and TCRF.

Not found in the sources checked (limited search): the steps for Splat! and Inferno, and the same steps working in Joust 2. Joust's two-step red label version was not found described in them, but its branch can be read in revision 1 of the published Joust source. Sources checked: `history.dat` (mame-extra 0.250), the MAME 0.279 cheat files, the comments in MAME's Williams driver, Williams' published source for Joust, Robotron, Stargate, Sinistar and Defender, and short web searches on 19 and 24 December 2026. Those of 24 December were mostly result summaries. TCRF pages were not opened.

Not found in the sources checked (limited search): the steps for Crater Raider and Turbo Tag. The credits text of both was already known from the ROM, thanks to The Cutting Room Floor. The search was made in December 2026.

Not found in the sources checked (limited search): a button method for XX Mission's staff page, and Rootin' Tootin's hidden line. XX Mission's credits were already known from the ROM and from a MAME cheat. The search was made in December 2026.

Not found in the sources checked (limited search): working steps for World Stadium's credit, and the "©1987 NAMCO" page in Shadow Land / Youkai Douchuuki. World Stadium's credit text was already known from the ROM, from The Cutting Room Floor and Japanese Wikipedia. The search was made in December 2026.

Not found in the sources checked (limited search): Zzyzzyxx's MIKE K WAS HERE, Quarterback's nine credits, All American Football's free play at switch-on, and the rhyme in Pig Out's initials. The History of How We Play names Zzyzzyxx's MJK, but not the hidden line. The search was made in December 2026.

Not found in the sources checked (limited search): the surnames in Cyberball's initials. The search was made in December 2026.

Not found in the sources checked (limited search): Clay Pigeon's censored makers' names. The search was made in December 2026.

Not found in the sources checked (limited search): P-47's staff page, and a trigger for either Valtric message. The search was made in December 2026.

Not found in the sources checked (limited search): the messages in the default high-score tables of Demolition Derby, Zwackery, Wiz Warz, Bomb Jack, Ping-Pong King, Express Raider, Break Thru, Silk Worm, Cyber Tank and Task Force Harrier. The search was made in December 2026.

Not found in the sources checked (limited search): the messages in the default high-score tables of the Atari set of Time Pilot, Lode Runner IV's PAIR GAME page, Gondomania, the five Taito games with KUMAGAYA BUNSITU, Heavy Barrel and Midnight Resistance, China Gate, Super Burger Time, Thunder Dragon, RoboCop 2 and GunNail, and what Hacha Mecha Fighter's rows spell. The search was made in December 2026. Screenshots or lists of these tables may already be online. Only the readings are new.

Not found in the sources checked (limited search): Au's three special names, Tecmo Bowl's two cheerleader codes, and TEHKAN LTD in Solomon's Key's initials.

Not found in the sources checked (limited search): SAR - Search And Rescue's hidden names and code. Sources checked: web searches in English and Japanese, Arcade History's page for the game, `history.dat` and the MAME cheat file for the game. Old Japanese magazines could not be searched. Nothing found, 31 December 2026.

Not found in the sources checked (limited search): Final Blow's four title messages, Kageki's cats, the triggers for the copyright lines in Exzisus and Kuri Kinton, Liquid Kids' two pages, Racing Beat's mirror texts, Double Axle's hidden wall, Arabian Magic's bear, Dino Rex's BYE-BYE TARABAR and Ring Rage's shaking ring.

Sources checked for those 13 games: December 2026, limited web search in English, with some Japanese. Search results included The Cutting Room Floor (summaries only), arcade-history, GameFAQs, MobyGames, StrategyWiki, Wikipedia, Sudden Desu and Time Extension. Kani Kani Club was read in part.

TCRF was not checked for Fire One or Super Speed Race Junior; the individual source lists above define the scope of the search.

The Atari Compendium lists the ROM text as possible credits, not as a confirmed in-play screen. The page was not re-read; this is a limited search.

Sources checked for the new Taito and Bagman eggs (December 2026, web search): Wikipedia, the Killer List of Videogames / Museum of the Game (arcade-museum.com), arcade-history.com, MobyGames, Lost in Translation (exotica.org.uk), StrategyWiki, shmups.wiki and the shmups forum, Hardcore Gaming 101, and search-engine summaries of The Cutting Room Floor and the Atari Compendium (pages not opened). GameFAQs and KLOV/UKVAC forum threads were not searched individually.

## Rerun notes

See [ROMLIST.md](ROMLIST.md) for the MAME sets.

The recordings, the scripts that assemble them and the observing Lua scripts are kept outside the repo for now. A recording is
rebuilt by writing the analogue and DIP fields of a recorded coin-and-Start base run with a script, then replayed with
[`scripts/mame.sh`](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/scripts/mame.sh) using `-playback` and a Lua script that only reads memory. By hand:

- Super Speed Race Junior: set the DIP as above and play the three bumps; watch `$E2E8` rise to 3, then let credits run out.
- Fire One: enter T, M, I with Button 1 and hold Button 2; the credits should show.

- Williams' hidden screens: follow the steps in [each section](#williams-hidden-screens).
- Royal Mahjong: follow the steps in its section, starting with empty saved memory.
- Space Panic: insert a coin and hold Button 1 + Right + 1P Start.
- The Pit: switch on and hold 1P Start, with no coin.
- Snake Pit: switch on with fresh saved memory, press nothing, and wait about 20 seconds for the HIGH SCORES page.
- Demolition Derby, Crater Raider and Turbo Tag: follow the steps in each section, with no credits.
- Zzyzzyxx, Dragon's Lair, Space Ace, Danger Zone, Quarterback and All American Football: follow the steps in each section.
- SAR - Search And Rescue: follow the steps in its section.
- Pig Out: switch on, press nothing, and wait about 11 seconds for THE CALORIE GALLERY!
- Clay Pigeon: follow the steps in its section.
- Combat: follow the steps in its section, with the sound on.
- Cyberball: switch on, press nothing, and wait about 5 seconds for the team score page.
- Solomon's Key: switch on, press nothing, and wait about 2 minutes 5 seconds for the BEST PLAYERS page.
- Demolition Derby's score table, Zwackery, Wiz Warz, Bomb Jack, Ping-Pong King, Express Raider, Break Thru, Silk Worm, Cyber Tank and Task Force Harrier: switch on, press nothing, and wait for the high-score page. The time is in each section.
- Time Pilot (Atari set), Lode Runner IV's PAIR GAME page, Gondomania, the five Taito games with KUMAGAYA BUNSITU, Heavy Barrel, Midnight Resistance, China Gate, Super Burger Time, Thunder Dragon, Hacha Mecha Fighter, RoboCop 2 and GunNail: the same. The time is in each section.
- Au, Tecmo Bowl, Exzisus, Final Blow, Kageki, Kuri Kinton, Liquid Kids, Racing Beat, Double Axle, Arabian Magic, Dino Rex and Ring Rage: follow the steps in each section.
- City Connection, Valtric, Psychic 5, P-47 and Legend of Makai: follow the steps in each section.
- XX Mission, Rootin' Tootin', Mutant Night, Ninja-Kid II, Atomic Robo-Kid, The Return of Ishtar, Shadow Land, Quester and World Stadium: follow the steps in each section.
- Universal operator screen: enter the code from [the table](#universals-operator-statistics-screen-198187) during the attract demo.
- Return of the Invaders: press the six inputs in attract, release, and hold 2P Start over the next screen change.

## Related

[arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps) covers traps and the anti-piracy side of ownership marks.
