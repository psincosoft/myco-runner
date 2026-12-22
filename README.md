# Myco Runner

A runner game for the MEGA65 and the Commodore 64 Ultimate. A mushroom picker runs through a forest
from afternoon to nightfall, to his cottage: eat the edible mushrooms, jump the poisonous ones, never
take a deadly one. Fourteen real European species, each with its page in the Mycopedia.

Version 1.2, 18 December 2026: one level, in any of 256 forests, at four difficulties. Two
editions of one game: one for the MEGA65, one for the Commodore 64 Ultimate. Free; the terms are at
the end.

![The title. MEGA65; rendered from the program's model.](docs/myco-runner-title.png)

The trailer, 70 seconds, with sound: [docs/myco-runner-trailer.mp4](docs/myco-runner-trailer.mp4).
Every game picture in it shows the MEGA65 edition and is rendered from the program's model, not
recorded from a machine; no person plays. Its last part is one uncut take of the game as it plays,
on SKILLED.

The trailer is also on the Psinco channel: [youtu.be/STsSEWFdxNM](https://youtu.be/STsSEWFdxNM).

The trailer of the Commodore 64 Ultimate edition, 70 seconds, with sound:
[docs/myco-runner-c64u-trailer.mp4](docs/myco-runner-c64u-trailer.mp4). The same film: its game pictures show that
edition and are rendered from the program's model, not recorded from a machine, and its first play shows the whole
screen. Its sound is the MEGA65 trailer's.

That trailer is also on the Psinco channel: [youtu.be/Fq6tPsdLvjM](https://youtu.be/Fq6tPsdLvjM).

## The files

Each is on the [latest release](https://github.com/psincosoft/myco-runner/releases/latest). The MEGA65 edition is also on the
[MEGA65 Filehost](https://files.mega65.org?id=a2ab6976-69fa-4c6d-bf29-6cdcd054bcda), and both editions are on
[itch.io](https://psinco.itch.io/myco-runner).

| File | What it is | SHA-256 |
|---|---|---|
| `MYCO-RUNNER.D81` | The MEGA65 edition: a disk image | `8c7e1bdc6f7242ac154bef6b7177778226a573b0d4187783be3743160872eefa` |
| `MYCO-RUNNER-C64U.zip` | The Commodore 64 Ultimate edition: a disk image, its settings file and two notes, to be kept together | `68d6816b97e87d41c845412d9008d0fa74d8364b5015421f894fd3279ff37835` |
| `Myco-Runner-booklet.pdf` | The instruction booklet for both editions, 80 pages | `686ffe4a6d6357879e62e1560eb8f75389f925e8ae5e621f040976a5a71e2653` |
| `Myco-Runner-printables.pdf` | A poster, and a label and a sleeve for a 3.5-inch disk of the MEGA65 edition, to print yourself | `f0819a5549cef0461073a00efda1fe388c05bdb77d9a6ff87af0afa35ad1ff44` |
| `myco-runner-day.mp3`, `myco-runner-night.mp3` | The game's tune in its day and its night mood | `7d9b6a937e4a60be4b9ae992eacc50dd47ef7bfab89fd0feaa15aefdf0e56ee3`, `45a26e5c5c8b2e78a1da03cc1ae11fdff14ada2ed71ddaca8eeea1b62a5dfbf3` |

In the package, `MYCO-RUNNER-C64U.D64` has the SHA-256 `b0ee0c6d957843dac7355421f36720b781fd506859a2eddb678ce05cf9a66213` and `MYCO-RUNNER-C64U.cfg`
`b6c173b055964abc9682b4e286bef21ebc1876245fe8430329d228aa65c4d2f6`.

## Run it on a MEGA65

Needs a MEGA65 in PAL (50 Hz) with its attic RAM. The program checks both before it loads anything
and says which is missing; on a MEGA65 set to NTSC it also says where to switch: in the Freezer (hold
RESTORE) or in the Configuration Utility (hold ALT while switching on).

1. Copy `MYCO-RUNNER.D81` to the SD card.
2. `MOUNT "MYCO-RUNNER.D81"`
3. `LOAD"*",8,1`, then `RUN`

The opening card, the loading picture while the files load, then the title and its menu. F1 or HELP
shows how to play, from anywhere in the game. The version stands on the credits' page, with the
build's date and the commit the disk is built from.

The disk speaks for itself: `TYPE "COLOPHON"` shows what it is, who made it and its terms.

It also runs from a real 3.5-inch disk.
We wrote one in the MEGA65's own drive (`MOUNT`, then `MOUNT "MYCO-RUNNER.D81",U9` and
`BACKUP U9 TO U8`) and played from it: it loaded, saved a high score and read it back. Your drive
and your disk are not ours, so we cannot promise the same for a disk you write.

## Run it on a Commodore 64 Ultimate

This edition needs a Commodore 64 Ultimate with firmware 1.2.0 or later.

1. Unpack `MYCO-RUNNER-C64U.zip`. Keep `MYCO-RUNNER-C64U.D64` and `MYCO-RUNNER-C64U.cfg` together,
   in one folder, under the same name.
2. Copy both to the storage your Commodore 64 Ultimate reads.
3. In the machine's menu, go to the disk image and choose **Run Disk**.

The game uses what this machine adds to a Commodore 64, and a new machine has it switched off: the
turbo (Turbo Control: TurboEnable Bit; CPU Speed: 64), the RAM Expansion Unit (16 MB), the two
UltiSIDs at $D400 and $D440 (UltiSID Range Split: 1/2 (A5)), Map Ultimate Audio $DF20-DFFF and the
Command Interface. Run Disk switches them on from the settings file, for that session only; nothing
is saved to the machine unless you answer Yes to its own question. The program checks them when it
starts and names what is off. The instruction booklet lists every setting by the menu's name.

## Keys

The title's menu: START, DIFFICULTY, MUSIC, SOUND, HOW TO PLAY, MYCOPEDIA, HIGH SCORES, CREDITS and
QUIT. Each button shows one letter in yellow: its key.

| Key | What it does |
|---|---|
| the joystick up and down, or CRSR up and down | in the menu: choose |
| FIRE (either port), SPACE or RETURN | in the menu: select. DIFFICULTY steps to the next one, MUSIC and SOUND switch off and on, QUIT asks once more and, selected again, ends the program |
| the joystick or CRSR left and right | in the menu: on DIFFICULTY an easier or a harder one (NOVICE, CASUAL, SKILLED, EXPERT), on MUSIC and SOUND off and on; in the Mycopedia: turn its pages |
| T, D, M, S, H, E, G, C, Q | in the menu, a button's yellow letter: what the button does, wherever the cursor is. T: START; D: DIFFICULTY; M: MUSIC; S: SOUND; H: HOW TO PLAY; E: MYCOPEDIA; G: HIGH SCORES; C: CREDITS; Q: QUIT |
| FIRE (either port) or SPACE | in a run: jump. Hold the fire button longer for a higher, longer jump; let go early for a short hop |
| P | pause; P, FIRE or SPACE plays on |
| F1 (and HELP on the MEGA65) | how to play: the Mycopedia's first page, from the title, a run, its end or the end card (a run is left) |
| M | the music off and on, anywhere in the game (the sound effects stay) |
| S | the sound effects and the forest's sound off and on, anywhere in the game (the music stays) |
| Q, RUN/STOP or F3 | back one step: in a run, the pause first, and a second press leaves for the title; at a run's end and in the Mycopedia, the title; on the title, QUIT |
| FIRE or RETURN in the Mycopedia | back to the menu, the cursor where it was |
| FIRE on the end card | a new forest |
| hold FIRE on the end card (1 s) | the same forest again |

**Make sure the joystick autofire is off: otherwise jumps will be short.**

The menu, the game and the Mycopedia work with a joystick alone; the pause and leaving a run are on
the keys.

## How it plays

![How to play, the Mycopedia's first page. MEGA65; rendered from the program's model.](docs/myco-runner-how-to-play.png)

- **Edible** (penny bun, chanterelle, parasol, amethyst deceiver): points and a little energy. The
  penny bun and the chanterelle are prized: 25 points.
- **Poisonous** (fly agaric, panther cap, sulphur tuft): a red aura, 30 per cent of the energy
  gone, the multiplier back to 1. Leaving one standing scores 5, 15 more for a close jump.
- **Healing** (birch polypore, turkey tail): a green aura, a quarter of the energy back.
- **Magic** (liberty cap, Psilocybe serbica): a rainbow aura; the world slows to two thirds for the
  next four obstacles, the far landscape waves and shifts colour, the music drops a fifth.
- **Deadly** (death cap, destroying angel, fool's webcap): the end of the run. Leaving one standing
  scores 10, 30 more for a close jump.
- Energy drains slowly; at zero the picker collapses.
- Six correct reads in a row raise the multiplier (up to x5); leaving a good mushroom lowers it.
- Five alike in a ring: all eaten +100, all poisonous left standing +50.
- Distance scores a point every 28 pixels; reaching home +1,000 and 10 per energy point.
- The first time you meet a species, its name and Latin name show; the end card tells its fact.
- A death or a collapse leaves the scene grey, but the deadly mushroom keeps its colours, so that
  it is recognised; the end card shows over it (home: over the night).
- **Difficulty**: CASUAL is the game as version 1.0 had it. NOVICE is for young players: everything
  moves at two thirds of the speed, the picker's jumps too; the energy drains half as fast, a
  poisonous mushroom costs half as much, and there are no deadly and no magic mushrooms. SKILLED and
  EXPERT take the long way home, half as far again, the speed rising nearly all the way, through
  clumps with a deadly one among edible ones and runs of look-alikes; the drain and a poisonous
  one's cost are one and a half times CASUAL's. On EXPERT the speed rises faster, and the clumps and
  the look-alikes come more often. Every mushroom can be jumped at every difficulty, and a deadly
  one always ends the run.

## The high scores on the disk

The ten best runs of each difficulty are kept on the game's disk, in the file `MYCO.HI`, with their
holders' names; the menu's HIGH SCORES shows them, a page a difficulty. The game writes the file
only when you say so: after a run that enters the ten, its end card opens the difficulty's page
with your run in its place and asks for your name there (up to 12 letters, digits, spaces, dots and
dashes); RETURN or FIRE saves it and shows the page again, your run marked by two fly agarics;
RUN/STOP or F3 does not save it. A write-protected disk is said so; the run then stays in the list
until the program ends, and the game goes on. Nothing else on the disk is ever written. On the
MEGA65, `TYPE "MYCO.HI"` shows the file: a first line, then ten lines a difficulty, the best first
(here with two runs on CASUAL; `...` stands for the lines left out):

```
MYCO.HI 3
NOVICE,000000,
...
CASUAL,004321,DAVE
CASUAL,002345,EVA
CASUAL,000000,
...
SKILLED,000000,
...
EXPERT,000000,
...
```

## The run the title plays

After 15 seconds on the title without a key, a recorded run plays: the fire button of a run in
forest 93 on the difficulty chosen, played back into the game, marked DEMO in the score line, with
its music and sound. Any key, fire or joystick move brings the title back; it never starts a game
and never counts the species it meets as yours. After five minutes of the title and that run
without input, the title dims until the next key.

![The fly agaric in the Mycopedia. MEGA65; rendered from the program's model.](docs/myco-runner-fly-agaric.png)

![Home at nightfall, with the end card. MEGA65; rendered from the program's model.](docs/myco-runner-home.png)

## The booklet, the printables and the tune

- **The instruction booklet** (`Myco-Runner-booklet.pdf`, 80 pages, A5): both editions, from the
  first run to every number in the game, with the Mycopedia's fourteen plates and a card to keep by
  each machine.
- **The MEGA65 card** ([docs/Myco-Runner-MEGA65-card.pdf](docs/Myco-Runner-MEGA65-card.pdf), one
  page, A5): the booklet's card for the MEGA65, as a file of its own.
- **The printables** (`Myco-Runner-printables.pdf`, three pages: two A4, and the poster at A3, which
  also prints at A4): a poster of the way home, and a
  label and a sleeve for a 3.5-inch disk of the MEGA65 edition. psinco. sells no disks: they dress a
  copy you make yourself.
- **The tune** (`myco-runner-day.mp3`, `myco-runner-night.mp3`): the game's one tune in its day and
  its night mood, about a minute and a half each, from the game's own player through an emulation
  of the SID chip. Not recorded from a machine.

## How it works

The MEGA65 edition. BASIC 65 checks the machine, shows the opening card, then the loading picture
(MYCO.PIC: a picture and a small program of its own, in bank 4) while it loads the engine into bank
5 and the pictures into attic RAM, and reads `MYCO.HI`; it fades the picture and calls the engine;
the engine runs the session (the title and its menu, runs, end sequences, end cards, the Mycopedia,
the high scores, the credits, the run the title plays) until the menu's QUIT. A run that enters the
ten best: the engine asks for the name on the difficulty's page of high scores, and RETURN or FIRE
ends its call; BASIC writes `MYCO.HI` and calls the engine again on that page, the run marked, with
the session as it was.

- **Screen**: VIC-IV raster rewrite buffer, 100 tokens a row, double-buffered; five parallax
  layers (sky, mountains and hills and forest in 4-bit characters, the soil full-colour) moved by
  GOTOX; every object (mushrooms, the picker, the aura, the popups, the sun and the moon, the
  balloon, the cottage, the logo) a run of characters placed by GOTOX, with a Y offset for those
  that move up and down.
- **Layouts**: the play's; the title's (the menu's buttons over the forest); the end card's
  (the run's last scene, copied run by run from the last frame, with the text beside the body);
  the Mycopedia's (the scene, a picture twice the size, the text: 20 pages, four of them the
  high scores).
- **The menu's glass**: the forest behind the buttons is shown in the VIC-IV's alternate palette, a
  second palette bank that holds the same colours darkened; the Mycopedia's pages use the same
  glass over the whole screen.
- **Palette**: four times of day blended in 96 steps by distance; slow motion, poison, the end's
  grey and the glass are computed on it every frame.
- **The forests**: each run's forest is calculated at its start from its number and the
  difficulty, by the same rules on every machine: 256 forests for each difficulty.
- **Engine**: 6502 code with a few 45GS02 instructions, 7.9 KB resident plus a 4 KB overlay per
  mode (title, play, end sequence, end card, Mycopedia, and the forest's maker) loaded by DMA from
  attic RAM, and 0.8 KB in bank 0 for the forest's sound and the screen's copy; the hardware
  multiplier; DMA for the layers, the animation frames, the pages and the screen.
- **Sound**: one tune in a day and a night mood: melody, bass, a ska guitar (stabs on the
  off-beats) and a reggae guitar (a tremolo on beats 2 and 4). Melody and bass sound on SIDs 1 and
  3, the fifteen effects on SIDs 2 and 4, so they sit in the middle of the stereo mix; the ska
  guitar is on SID 1 (a little right), the reggae guitar on SID 3 (a little left). M sets the
  tune's volume to 0 and back, S the effects'.
- **The forest's sound**: the MEGA65's four sample channels (the audio DMA). Three crickets, one
  sound at three slightly different rates and places in the stereo field, from sunset on, louder
  into the night; one of five bird calls now and then by day, each at a pitch, a level and a place
  of its own. They slow and fall in pitch with the game in slow motion, and S switches them with
  the effects. The sounds are computed by a program, as the music is: 91 KB of 8-bit samples. While
  the game runs they lie in BASIC's memory in banks 0 and 1, which is kept in attic RAM and put back
  when the game ends.

The Commodore 64 Ultimate edition is the same game, by the same rules and the same forests, as
6502 machine code for that machine: its turbo, its RAM expansion unit (the pictures, the pages, the
forest's samples), its palette commands (sixteen colours of our own for each time of day), its SIDs
(the tune on SIDs 1 and 3, the effects on SIDs 2 and 4) and the Ultimate Audio (the forest's
sound). Both editions are checked frame by frame against one model of the game.

## Versions

The changes, version by version: [CHANGELOG.md](CHANGELOG.md).

- **1.2**, 18 December 2026: the game on two machines, the Commodore 64 Ultimate edition
  being new. On the MEGA65, since 1.0.1: the title's menu, with a key for every button; F1 and HELP
  for how to play; P to pause; RUN/STOP and F3 as Q; S for the sound effects; four difficulties; the
  ten best runs of each kept on the disk with their holders' names, when the player says so; the
  forest's sound; the run the title plays; the machine checked at the start; the colophon on the
  disk. With it: the instruction booklet, the printables and the tune's two sound files. The
  MEGA65's disk is `MYCO-RUNNER.D81`, the name 1.0's disk had: the SHA-256 tells them apart. (1.1
  was a test build, not published.)
- **1.0.1**, 8 November 2026: Psinco's terms. **1.0**, 30 October 2026: the first release.

## Tested on

| Edition | Machine | Core and ROM, or firmware | PAL | NTSC |
|---|---|---|---|---|
| MEGA65 | a MEGA65 with the R6A board | core 890-sdcard-native build #63 (commit 1c737937), ROM 920422 | passed | not tested (the program refuses NTSC and says where to switch) |
| Commodore 64 Ultimate | a Commodore 64 Ultimate | firmware 1.2.1 | passed | not tested |

Other cores, ROMs and firmware: not tested.

## Known issues

None known.

## Report a problem

Open an issue at [github.com/psincosoft/myco-runner/issues](https://github.com/psincosoft/myco-runner/issues),
or write to info@psinco.com. Please give the machine; its core and ROM (the MEGA65's Freezer shows
them on its HELP page) or its firmware; PAL or NTSC; the version and the file's SHA-256; and what
you did and saw.

## Content, light and privacy

- No violence and no blood. The mushrooms include poisonous and deadly species and two psilocybin
  species (the magic class); in the game, eating a magic one gives points and slow motion.
- A very small number of people can have seizures from flashing light or patterns on a screen. If
  the screen ever makes you unwell, stop playing.
- The program collects nothing and connects to nothing. The only file it writes is `MYCO.HI`, and
  only when you say so.

## Credits

Myco Runner 1.2, 2026. Made by Dawid Blachowski at psinco., with Claude, Anthropic's AI. Dawid
holds the vision, makes the calls and the revisions, and has the final word. Both editions have been run on real hardware: a MEGA65 and a Commodore 64 Ultimate. Claude wrote the code, drew the pictures with that code and composed the music for the
SID sound chip. Nothing in the game, on its disks or in its booklet comes from an AI image or sound generator, and no generative AI runs
while you play.

psinco. A Software Atelier from Luxembourg.

- The pictures, the music, the sound effects and the forest's sound are made by programs written
  for this game; no photograph, recording or existing tune is used. The font is our own.
- The trailer's opening, the earth and its mycelium, was drawn for the film by our own program;
  it is not in the game.
- Idea, design and tests: Dawid Blachowski. Code, pictures, music and the booklet's text: Claude,
  under his direction.
- The fourteen species are real European mushrooms; the facts on the end cards and in the Mycopedia
  come from published sources. Never eat a wild mushroom as it may kill you.
- Made with Python, NumPy, Pillow, py65, d64 and 64tass; tested in Xemu; the trailer and the sound
  files with FFmpeg and reSIDfp; the booklet and the printables with WeasyPrint.

## Terms

Myco Runner is free. You may download it, run it, show it and film it, publish your own pictures and
videos of it being played, and share its files unchanged and free of charge. It comes as it is, to
the extent the law allows. See [LICENSE](LICENSE). Its source code is not published.

Libraries and archives may copy and keep these files, including for legal deposit.

MEGA65 and Commodore 64 Ultimate are named only to say which machines the game runs on. All trade
marks belong to their respective owners; psinco. is independent of the makers of both machines.
