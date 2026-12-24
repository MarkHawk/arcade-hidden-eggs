# Hidden arcade Easter eggs

Hidden credits, greetings, jokes and ownership screens in 1978–87 arcade games, triggered by player actions but not part of normal gameplay. One operator screen reached by a secret code is listed too. So is one start-up bug that gives a free game. Found by reading the original ROMs and confirmed in MAME; the individual sections say which triggers were replayed, which entries were read from the ROM table and where recordings exist.

| [Bagman](#bagman--le-bagnard--super-bagman-valadon-automation-1982) | [Super Speed Race Junior](#super-speed-race-junior-taito-1985) |
|---|---|
| <img src="docs/img/bagman-valadon.gif" width="360" alt="Bagman showing the hidden Valadon ownership screen"> | <img src="docs/img/ssrj-staff-roll.gif" width="360" alt="Super Speed Race Junior showing the hidden development staff roll"> |

## Eggs table

This repo holds hidden features outside normal gameplay that are triggered by a player's actions: credits, greetings, jokes and ownership screens, whether or not they were put there to deal with copying. A trap is code that punishes a copy. An ownership mark is a hidden notice that proves whose code it is. The anti-piracy research stays in arcade-bootleg-traps; player-triggered ownership screens are documented in both repos. ROM text, a dat-file address or a driver comment is context, not an egg.

- **★ New egg (what was known before):** no earlier report of it appearing in play.
- **★ New trigger (what was known before):** reported appearing in play before, but the steps were never published, or were wrong or incomplete.
- **Previously known (source):** the steps were already published.
- **★ New find (what it is) (limited search):** a player-triggered start-up bug, not a planted egg. A short web search (24 December 2026) was the check.
- **Trigger found in the code; manuals not checked:** an operator screen, not an egg. A short web search (23 December 2026) found no earlier report.

| Game | Released | Egg | Egg status | Trigger found | Years since release | Evidence |
|---|---|---|---|---|---|---|
| [Space Invaders (Taito)](#space-invaders-taito-1978) | 1978 | "TAITO COP" under the scores | Previously known (TCRF, arcade-history) | earlier | – | real inputs in MAME |
| [Fire One (Exidy)](#fire-one-exidy-1979) | 1979 | TMI production credits | ★ New egg (credits text known only from the ROM, listed on the Atari Compendium as possible credits) (limited search) | 2026 | 47 | real inputs, one input written by script |
| [Fire One (Exidy)](#greetings) | 1979 | DBR, TZM, SKO, SKT greetings | ★ New trigger (messages listed on the Atari Compendium, no Button 2 hold) (limited search) | 2026 | 47 | ROM table only; not replayed |
| [Fire One (Exidy)](#joke-initials) | 1979 | Joke initials (DOG, CAT, COW…) | Previously known (Atari Compendium) | earlier | – | DOG: real inputs, one input written by script; others: ROM table only |
| [Straight Flush (Taito)](#straight-flush-taito-1979) | 1979 | Hidden TAITO logo | ★ New egg (not found in the sources checked) (limited search) | 2026 | 47 | real inputs, one input written by script |
| [Space Invaders Part II / Deluxe (Taito)](#space-invaders-part-ii--deluxe-taito-1979) | 1979 | "TAITO CORP." under the scores | Previously known (TCRF, Atari Compendium) | earlier | – | real inputs in MAME |
| [Hi-Lo Double-Up Joker Poker (Kramer)](#draw-poker-hi-lo--hi-lo-double-up-joker-poker-m-kramer-1980) | 1980 | "M. KRAMER INC. 9-24-80" notice (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/kramer-draw-poker.md)) | ★ New trigger (the court opinion and Atari Compendium describe the notice after an abnormal button sequence; buttons and hand not published) | 2026 | 46 | real inputs in MAME |
| [Space Panic (Universal)](#space-panic-universal-1980) | 1980 | Second "UNIVERSAL" line (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/universal-space-panic.md#the-hidden-second-line)) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 46 | real inputs in MAME |
| [Space Dungeon (Taito America)](#space-dungeon-taito-america-1981) | 1981 | Programmer credit | Previously known (TCRF) | earlier | – | real inputs in MAME |
| [12 Universal games](#universals-operator-statistics-screen-198187) | 1981–87 | Operator statistics screen | Trigger found in the code; manuals not checked | – | – | real inputs in MAME |
| [Bagman / Le Bagnard / Super Bagman (Valadon Automation)](#bagman--le-bagnard--super-bagman-valadon-automation-1982) | 1982 | Valadon credit screen (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/README.md#bagman-valadon-automation-1982)) | ★ New egg (not found in the sources checked) (limited search) | 2026 | 44 | real inputs in MAME |
| [Zoo Keeper (Taito America)](#zoo-keeper-taito-america-1982) | 1982 (see note) | Programmer credit | ★ New egg (not found in the sources checked) (limited search) | 2026 | 44 | real inputs, diagonal written by script |
| [The Pit (Zilec)](#the-pit-zilec-1982) | 1982 | Hidden free game at switch-on (a bug) | ★ New find: hidden free game (start-up bug, player-triggered) (limited search) | 2026 | 44 | real inputs in MAME |
| [Track & Field / Hyper Olympic (Konami)](#track--field--hyper-olympic-konami-1983) | 1983 | ©KONAMI 1983 (ownership mark, see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/docs/konami-track-and-field.md#konamis-ownership-signature)) | Previously known (cmonkey, UKVAC, 2016) | earlier | – | real inputs in MAME |
| [Change Lanes (Taito America)](#change-lanes-taito-america-1983) | 1983 | Picture over the initials SHID | ★ New egg (not found in the sources checked) (limited search) | 2026 | 43 | real inputs in MAME |
| [Gyrodine / Buzzard (Crux)](#gyrodine--buzzard-crux-1984) | 1984 | "PROGRAMED BY AIM" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 42 | real inputs in MAME |
| [Gyrodine / Buzzard (Crux)](#gyrodine--buzzard-crux-1984) | 1984 | "UNLUCKY MATA KITENE!!" | ★ New egg (not found in the sources checked) (limited search) | 2026 | 42 | real inputs in MAME |
| [Ben Bero Beh (Taito)](#ben-bero-beh-taito-1984) | 1984 | Kumagaya logo | Previously known (TCRF, arcade-history) | earlier | – | real inputs in MAME |
| [Field Day, The Fairyland Story, Halley's Comet, N.Y. Captor (Taito)](#sex-name-replies-taito-198486) | 1984–86 | SEX-name replies | Previously known (TCRF notes most Taito games replace SEX in the score table) | earlier | – | real inputs in MAME; N.Y. Captor gun positions written by script |
| [Return of the Invaders (Taito)](#return-of-the-invaders-taito-1985) | 1985 | Hidden staff credits | Previously known (Gaming Hell, TCRF): the credits trigger. New research: exactly which inputs are required and when, confirmed across all six MAME sets | earlier | – | real inputs in MAME |
| [Super Speed Race Junior (Taito)](#super-speed-race-junior-taito-1985) | 1985 | DEVELOPMENT STAFF roll | ★ New egg (history.dat gives only the text's address) (limited search) | 2026 | 41 | real inputs, several inputs written by script |
| [Lady Master of Kung Fu / Nunchackun (Kaneko / Taito)](#lady-master-of-kung-fu--nunchackun-kaneko--taito-1985) | 1985 | Credit wipe | ★ New egg (not found in the sources checked) (limited search) | 2026 | 41 | real inputs in MAME |
| [The Fairyland Story (Taito)](#the-fairyland-story-taito-1985) | 1985 | Staff roll | Previously known (TCRF) | earlier | – | real inputs in MAME |
| [Typhoon Gal (Taito)](#typhoon-gal-taito-1985) | 1985 | Special names | Previously known (TCRF) | earlier | – | real inputs in MAME |
| [Halley's Comet (Taito America)](#halleys-comet-taito-america-1986) | 1986 | Staff list | Previously known (TCRF) | earlier | – | real inputs in MAME |
| [KiKi KaiKai / Knight Boy (Taito)](#kiki-kaikai--knight-boy-taito-1986) | 1986 | Bear and extra life | Previously known (TCRF, arcade-history) | earlier | – | real inputs in MAME |
| [Land Sea Air Squad / Storming Party (Taito)](#land-sea-air-squad--storming-party-taito-1986) | 1986 | Three stick codes | Previously known (TCRF) | earlier | – | real inputs in MAME |
| [Slap Fight / Alcon (Toaplan / Taito)](#slap-fight--alcon-toaplan--taito-1986) | 1986 | Zero-score power-up and warp, SPEED chord, 10,000 bonus | Previously known (Lost in Translation, arcade-history, shmups wiki) | earlier | – | real inputs in MAME |

Trigger found means the earliest published trigger found in the sources checked. Years since release is the difference between the year of release and the year of the new finding, not a claim that nobody knew the egg in between. A dash is used for previously known findings and for the operator screen.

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
| TZM | `$30B4` | HI TED / THE FORCE / IS WITH US! | needed |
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

**How it was proved.** The base run used the 75-second Game Time DIP, coin at frame 300 and Start at 700; rank 1 came at
frame 6751. The paddle positions that select T, M and I were encoded into the recording by script; on playback they are
written at frames 7256, 7355 and 7454. The table check at frame 8383 read `$827E` as `$40` with Button 2 held and the first
credits line was read at frame 8384; with Button 2 released the same entry read `$827E` as `$00` and the board went back to
attract by frame 9751. A first DOG attempt stored DAG, because the sharp move from D to O crossed the paddle-wrap clamp at
`$082C-$0843`; passing through M fixed it, and it showed WOOF WOOF with Button 2 released. The other entries were read from
the ROM table; they were not each replayed.

### Greetings

**★ New trigger (messages listed on the Atari Compendium, no Button 2 hold) (limited search):**

In the ROM since 1979; first trigger found in the sources checked: 2026.

Follow the TMI steps above with DBR, TZM, SKO or SKT instead. The other entries were read from the ROM table; they were not each replayed.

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

**Trigger found in the code; manuals not checked**

In the ROM since 1981 (Snap Jack, the earliest of the twelve games).

This is an operator screen reached by a secret code, not a developer egg. It shows running hours, time in play, the number of games, and counts of games by play time and by score. The soccer games add income and extra-time figures. No person or company is named on it.

No DIP or service switch was found to open it. Universal's manuals have not been checked, so the codes may be printed there. A short web search (23 December 2026) found no earlier report.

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

## Bagman / Le Bagnard / Super Bagman (Valadon Automation, 1982)

**★ New egg (not found in the sources checked) (limited search):**

In the ROM since 1982; first trigger found in the sources checked: 2026.

Limited search: see [the sources checked](#prior-art-and-sources-checked).

The screen reads "CE JEU LE BAGNARD A ETE CREE PAR VALADON AUTOMATION" (this game, Le Bagnard, was created by Valadon Automation), and the game freezes. It is an ownership screen: see [arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps/blob/main/README.md#bagman-valadon-automation-1982).

**Steps:** during play, hold **Up + Button 1 + 1P Start + Coin 1** together. On the Super Bagman sets MAME calls the start input "P1 Button 2". It does not work in attract mode. The colour of the text depends on what the game was doing when it froze, so on some sets it is dark blue on black and it can blink.

<img src="docs/img/bagman-valadon.gif" width="360" alt="Bagman during play, then the message CE JEU LE BAGNARD A ETE CREE PAR VALADON AUTOMATION across the top of the frozen screen">

*`bagman` in MAME, from a recording of real inputs; nothing poked. Control: the same recording without Start and Coin 1 shows no message.*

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

## The Pit (Zilec, 1982)

**★ New find: hidden free game (start-up bug, player-triggered) (limited search):**

In the ROM since 1982; first trigger found in the sources checked: 2026.

Limited search: a short web search on 24 December 2026. See [the sources checked](#prior-art-and-sources-checked).

This is a bug, not a planted secret. The free game goes through the ordinary Start routine, with no special case or flag.

**Steps:** switch on, and press or hold **1P Start** or **2P Start** within the window, with no coin. A free game begins. 2P Start gives a two-player game: in `thepit` it was recorded up to player 2's turn; in the other five sets only the two-player mode was confirmed.

| Sets | Window after switch-on, in MAME |
|---|---|
| `thepit`, `thepitj`, `thepitu2`, `thepitu3`, `thehole` | about 1.98 seconds |
| `thepitm` | about 0.91 seconds |
| `thepitu1` | none: it reads the price at frame 3 |

The window edges were measured with 1P Start. `thepitu1` looks like a different version of the code; the code does not show which came first.

**Cause.** The game takes the price off the credits before it has read the price from the DIP switches. Zero minus zero passes.

**Real boards.** This was shown in MAME, where the price byte starts at zero. The game never clears that byte, so a real board needs it to power up as exactly zero. Interpretation: it may work often on some boards and never on others. Reports from owners are welcome.

**What does not work.** A reset from the demo does not give a free game, because the price is still in memory. The watchdog tests were poked. With the Diagnostic Tests switch on, Start leads to the test loop instead of a game.

<img src="docs/img/thepit-free-game.gif" width="720" alt="The Pit, two runs side by side with no coin: on the left, with Start held from power-on, a game begins and PLAYER 1 is shown; on the right, with Start pressed at frame 300, no game begins and the demo shows CREDITS 0">

*Left: `thepit` with Start held from power-on, no coin. Right: the same presses with Start at frame 300: no game. Both in MAME, from recordings of real inputs; nothing poked.*

<img src="docs/img/thepit-free-game.png" width="720" alt="Still at frame 1000: on the left a game in progress for PLAYER 1; on the right GAME OVER and CREDITS 0">

*Frame 1000 of the same two runs. Left: the free game in progress. Right: the control, still showing CREDITS 0.*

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
- For the operator screen, the search for earlier reports was a short web search only, and Universal's manuals have not been checked.
- The operator screen's codes were read from each set's table. Loss of the counters at power-off follows from the drivers and the boot code; only a soft reset was tried. In the games with Button 1 codes, one DIP switch is read by the test for leaving the screen, so with it changed Left may not close it (read from the code, not run).
- The Pit's free game has not been tried on a real board. Its recordings and scripts are not in this repo.
- The Taito and Bagman entries were proved with recordings or scripted inputs in MAME, not by hand on a cabinet. Where an
  input could not come from MAME's own controls (Straight Flush's serve button, N.Y. Captor's gun positions) it was
  written into the recording by script. Their recordings and scripts are not in this repo.
- **Neither the Fire One nor the Super Speed Race Junior trigger has been done by hand.** Both proofs are recordings of legitimate inputs assembled by script: the coin
  and Start were recorded live; the analogue pedal and steering (Super Speed Race Junior), the paddle positions (Fire One)
  and the DIP were written into the recording file. Playback pokes nothing. The default-DIP roll was shown with `$E2E8`
  poked, as a control only.
- The Super Speed Race Junior colour PROM has no known good dump in MAME, so the colours in the picture may differ from a
  real board's.
- The other thirteen Fire One initials are accounted for by the ROM table; only TMI, DOG and the Button 2 control were replayed.
- The Return of the Invaders credits trigger is a recorded run of real inputs; the recording is not committed. The six-input combination was
  not tried by hand.
- "Not found in the sources checked" rests on the sources listed below for each game. For the new Taito and Bagman eggs it rests on a limited
  search: see [Prior art and sources checked](#prior-art-and-sources-checked). If you know of an earlier report, open an issue; I'd love to hear it.

### Prior art and sources checked

Published, and not claimed here:

- The rows marked "Previously known" name their sources in the label. These are TCRF, arcade-history, the Atari Compendium,
  Lost in Translation, Gaming Hell and the shmups wiki.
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

Not found in the sources checked (limited search): The Pit's free game at switch-on. Sources checked: a short web search (24 December 2026).

For the Universal operator screen, a short web search (23 December 2026) found no earlier report. Universal's manuals have not been checked.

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

- Space Panic: insert a coin and hold Button 1 + Right + 1P Start.
- The Pit: switch on and hold 1P Start, with no coin.
- Universal operator screen: enter the code from [the table](#universals-operator-statistics-screen-198187) during the attract demo.
- Return of the Invaders: press the six inputs in attract, release, and hold 2P Start over the next screen change.

## Related

[arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps) covers traps and the anti-piracy side of ownership marks.
