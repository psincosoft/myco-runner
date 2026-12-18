# Changelog

Myco Runner. Newest first; every earlier version stays downloadable from its release.

## 1.2, 18 December 2026

The game on two machines.

- **New: the Commodore 64 Ultimate edition.** The same game by the same rules and the same forests,
  drawn and sounded for its own machine. It comes as `MYCO-RUNNER-C64U.zip`: a disk image and its
  settings file, started with Run Disk. It needs a Commodore 64 Ultimate.
- **The MEGA65 edition**: the disk is `MYCO-RUNNER.D81`, the name 1.0's disk had; the SHA-256 tells
  them apart. What changed in it since 1.0.1 is below.
- **With the release**: the instruction booklet for both editions (a PDF, 80 pages), the printables
  (a poster, and a label and a sleeve for a 3.5-inch disk of the MEGA65 edition) and the game's
  tune as two sound files.

### Added (the MEGA65 edition)
- The title's menu: START, DIFFICULTY, MUSIC, SOUND, HOW TO PLAY, MYCOPEDIA, HIGH SCORES, CREDITS
  and QUIT, nine buttons on a pane of dark glass over the forest. The joystick up and down, or the
  cursor keys, choose; FIRE, SPACE or RETURN selects; QUIT asks once more before it ends the
  program. Each button shows one letter in yellow, its key: T, D, M, S, H, E, G, C and Q.
- F1 or HELP: how to play, from anywhere in the game.
- P: pause; P, FIRE or SPACE plays on.
- F3 works as Q and RUN/STOP: back one step (in a run, the pause first).
- Four difficulties, NOVICE, CASUAL, SKILLED and EXPERT, chosen in the menu (DIFFICULTY: the
  joystick left and right, or FIRE) or with D. CASUAL is the game as 1.0 had it, its forests
  unchanged. NOVICE, for young players, runs at two thirds of the speed, jumps included, halves the
  energy's drain and a poisonous mushroom's cost, and has no deadly and no magic mushrooms. SKILLED
  and EXPERT take the long way home, half as far again, the speed rising nearly all the way, with
  clumps of mushrooms and runs of look-alikes; there the drain and the cost are one and a half
  times. A deadly mushroom always ends the run.
- The high scores: the ten best runs of each difficulty kept on the disk, in `MYCO.HI`, with their
  holders' names; the menu's HIGH SCORES shows them, a page a difficulty. After a run that enters
  the ten, its end card opens the difficulty's page with the run in its place, and the name is typed
  there; RETURN or FIRE writes the file (meanwhile the page's look says SAVING YOUR RUN IN MYCO.HI.)
  and shows the page again, the run marked by two fly agarics;
  RUN/STOP or F3 writes nothing.
- The forest's sound under the tune: birds by day, crickets from sunset, louder into the night, on
  the MEGA65's four sample channels; it slows with the game in slow motion.
- S: the sound effects and the forest's sound off and on, anywhere in the game, as M does for the
  music; SOUND in the menu.
- The run the title plays: after 15 seconds on the title without input, a recorded run plays on the
  difficulty chosen, marked DEMO; any input brings the title back. After five minutes without input
  the title dims.
- The version, the build's date and commit and the copyright on the credits' page.
- The Mycopedia's pages turn with the joystick as well as the cursor keys.
- The machine checked at the start: PAL and the attic RAM; on a MEGA65 set to NTSC the program says
  where to switch.
- The colophon on the disk: `TYPE "COLOPHON"`.

### Changed (the MEGA65 edition)
- In a run, Q and RUN/STOP pause first; a second press leaves for the title.
- The program ends from the menu's QUIT (Q, RUN/STOP or F3 on the title), asked and confirmed. In
  the Mycopedia and on the credits Q goes back to the menu; 1.0.1 ended the program from the
  credits.
- The opening card is smaller, in the middle of the screen.
- The end card's "SESSION BEST" is now "BEST": the difficulty's best, the disk's or the session's.
- The credits name the roles.

### Fixed (the MEGA65 edition)
- A key typed in the frame after the screen changes waits a frame (1.0 could show one mixed frame
  when two keys came a frame apart).

1.1 was a test build and was not published.

## 1.0.1, 8 November 2026

### Changed
- Psinco's terms. The disk is `MYCO-RUNNER.D81`.

## 1.0, 30 October 2026

The first release, for the MEGA65.
