# Defender attract mode, high scores, demo and operator menus

This file describes the screens Defender (Red Label) shows outside play: the attract cycle, initials entry and the high score screen, the title sequence, the instructional demo, and the operator's diagnostics, audits and adjustments. It was worked out from the banked code in bank 1 (attract mode and high scores), bank 2 (text and drawing) and bank 3 (diagnostics and bookkeeping), together with the fixed ROM.

Addresses are hexadecimal and refer to the bank named in each section. Times are in frames of about 1/60 s. Positions are written as `$CCLL`, a screen byte column (2 pixels per column) and a scan line, unless they are world X positions.

## How text is drawn

All text comes from bank 2:
- **Words.** A dictionary of about 120 words starts at `$C32B`. Each word is plain ASCII ending in `/`.
- **Messages.** A message is a list of 16-bit entries. An entry with the top bit set points to a word. Other entries are commands such as spacing, colour and number printing.
- **Message descriptors** at `$C0BD-$C107` give each message's start and end. The fixed ROM prints them through the jump table, using `JSR $FFCE` followed by inline bytes that name the bank 2 routine.
- **Two fonts.** Text is drawn in either of two fonts (`$FFB3` and `$FFB6`).

## The attract cycle

When a game ends, bank 1 entry `$C000` (`$C006`) runs initials entry for each player whose score qualifies. The attract screens then loop:

| Order | Screen | Code | Duration |
| --- | --- | --- | --- |
| 1 | High score screen | `$C263` | 60 × 10 frames, which is 10 s |
| 2 | Instructional demo | `$C351` | About 2300 frames, roughly 38 s |
| 3 | Title: animated Williams logo, "presents", and the Defender logo | `$C677` | Logo drawing, then 60 × 10 frames |
| — | Back to the high score screen | | |

**Status line.** A process (`$C8F4`) keeps the credit count on screen throughout attract mode. When credits are added it sets a flag (`$A184`). The high score and title screens check that flag every 10 frames, and when it is set they jump straight to the demo.

**Starting a game.** With credits on the machine, the start prompts are shown: press one player start, or one or two player start. 1 Player Start and 2 Player Start are dispatched as button presses (see player.md) and start a game from any attract screen.

## Initials entry

**Who qualifies.** After a game, bank 1 compares each player's score with the lowest entry of today's table. Players who qualify enter initials one after the other, starting with player 1. The screen names the player and says they have qualified.

**Entering letters.** There are three letter positions, and a bar marks the current one (`$C16B`).
- **Changing a letter.** Up and Down step the letter forward or back through `@` and `A-Z`, wrapping from `Z` to `@` and back. `@` is the blank position.
- **Auto-repeat.** Holding Up or Down repeats the step. The first repeat comes after 3 frames, then the gap shrinks toward about 10 frames: each new gap is the old gap / 2 + 5, starting from 55.
- **Accepting a letter.** Fire accepts the letter and moves to the next position. Fire is only accepted after it has been released for 5 frames, so holding it doesn't skip letters.
- **Time limit.** A timer starts at 40 seconds and counts down once every 60 frames. Each accepted letter resets it to 20 seconds. When it runs out, entry ends with the letters chosen so far.

**Saving the scores.** When all three letters are in, or the time runs out, the score and initials are inserted in order into two tables:
- **Today's table:** in RAM at `$B254-$B2B3`, 8 entries.
- **The all-time Hall of Fame:** in CMOS at `$C41D-$C47C`, 8 entries. The entry goes here only if it beats the lowest all-time score.

Each entry holds a 6-digit score and 3 initials, stored as nibbles.

## High score screen

The high score screen (`$C263`) clears the display and shows the "Hall of Fame" heading.
- **Two columns,** each ranked 1 to 8 with initials and score: the all-time greatest from CMOS, and today's greatest from RAM.
- **When today's table resets.** It is reset to the default table (`$CECF` in bank 3) when the machine is powered on, so it shows only scores since then.
- **When the all-time table resets.** It survives power cycles, and resets to the defaults only through the operator's high score reset (see below).

## Title sequence

The title code (`$C677`) sets the attract status and clears the screen. It then:
1. **Prepares the Defender logo.** It unpacks the large logo bitmap from packed data (`$CAA0-$CC0D`) into a RAM buffer (`$B412`).
2. **Draws the Williams logo.** The script logo is drawn as if by a moving pen (`$C6A2`). The stroke data at `$C941` is a stream of bytes. Each byte holds up to four moves of one pixel up, down, left or right. A few strokes are drawn every 2 frames, so the logo appears to be written by hand.
3. **"Presents."** After the logo, the company name and "presents" are printed beneath it (`$C730`).
4. **Defender logo.** After 48 frames the Defender logo assembles from 16 vertical strips (`$C754`). Each strip is an object 4 bytes wide and 12 lines tall, placed 256 world units apart along line 152, and each materializes with the appear effect at `$FC60`.
5. **Copyright line.** After a further 46 frames, a line of small pixel text is plotted directly from a bitmap table (`$CC11`).
6. **Hold.** The screen stays for 600 frames unless credits are added, then returns to the high score screen.

## Instructional demo

The demo (`$C351`) is a scripted scene that runs in the real game engine. The scanner and score area are drawn, and a label process (`$C64F`) prints captions one by one from a table at `$CC61`.

1. **Scanner caption.** The caption "Scanner" appears above the scanner at screen position `$4330`.

2. **The kidnap.** The demo creates three objects at fixed positions, with the view scrolled to world X 0:

   | Object | World X | Line | Picture | Movement |
   | --- | --- | --- | --- | --- |
   | Human | `$1E00` | 219 | Walking picture | Stands still |
   | Ship | `$0800` | 80 | Facing right | Still |
   | Lander | `$1DA0` | 64 | Lander | Materializes, then descends at 160/256 line per frame |

   After 230 frames, the lander and the human rise together at 176/256 line per frame. This is the kidnap.

3. **The rescue shot.** After another 160 frames, the ship fires. A laser beam is drawn from the ship (`$C5F5`) for 21 frames, and then the lander explodes.
   - **Ship:** starts diving down and to the right, at 64 units per frame (2 pixels per frame) horizontally and 212/256 line per frame vertically.
   - **Human:** falls, gaining 8/256 line per frame every 2 frames for 45 steps (90 frames).

4. **The catch.** A "500" score marker appears where the ship catches the human. The ship and the human then descend together at 192/256 line per frame for 80 frames.

5. **Setting the human down.**
   - The human is placed on the ground, and the marker moves to the landing spot for the second 500 points.
   - The ship reverses, flies up and to the left for 96 frames, then turns to face right again.
   - The marker explodes.

6. **The enemy line-up.** Each of the six enemies is introduced in turn, in this order:

   | Enemy | Points |
   | --- | --- |
   | Lander | 150 |
   | Mutant | 150 |
   | Baiter | 200 |
   | Bomber | 250 |
   | Pod | 1000 |
   | Swarmer | 150 |

   For each enemy:
   1. It materializes at world X `$1F00`, line 160, and rises at 192/256 line per frame.
   2. After 95 frames the ship shoots it, and it explodes after about 23 frames.
   3. A still copy appears in its place in a two-row grid (positions from the table at `$CC7D`):
      - top row: lines 96-98, at world X `$0900`, `$1100` and `$1980`;
      - bottom row: lines 152-154, at world X `$0960`, `$1160` and `$19E0`.
   4. Its name and point value are printed under it, at the next caption position: `$1C70`, `$3C70` and `$5F70` for the top row, and `$1CA8`, `$40A8` and `$5CA8` for the bottom row. Each new caption adds 32 frames.

   Each enemy uses its in-game picture and colour.

7. **Hold.** The finished line-up stays on screen for 2 × 255 frames, then the title sequence starts.

## Operator controls

The cabinet has three operator controls inside the coin door. They are read from the cabinet PIA and dispatched through the cabinet input records at `$F8A6`:
- **Advance** button;
- **Auto-up / Manual-down** switch;
- **High Score Reset** button.

Coin switches and tilt are also read through the cabinet PIA. Coins update the credit count (`$37`, saved in CMOS at `$C47D`) and the coin audits.

**Using them.** Pressing Advance enters the service sequence in bank 3. At each step the screen says which way to set the Auto-up / Manual-down switch, and to press Advance to go on.
- **Auto-up** moves on to the next test or section.
- **Manual-down** steps through items within a test, or enters a test from the prompt.

## Diagnostics

The power-up tests (`$F61F` in the fixed ROM) check RAM and every ROM before the game starts. A failure is reported through bank 3 (`$C02A` for RAM errors). With the switch in Manual, the boot enters the ROM test display instead of the game. See `defender_rom.c` for how the ROM checksum table works.

The service prompts, in the order of the message table, offer these tests:

| Test | What it does |
| --- | --- |
| ROM test | Rechecks each ROM and reports failures |
| RAM test | Tests main RAM and reports errors |
| CMOS RAM test | Tests the battery-backed CMOS RAM |
| Colour RAM test | Tests the colour palette RAM |
| Audio test | Plays the sounds. Manual steps through individual sounds. |
| Switch test | Shows each cabinet and player switch as it is pressed |
| Monitor test patterns | Draws alignment patterns. Manual steps through them. |

After the tests come the audits and game adjustments. A final step returns to game over.

## Audits

Bank 3 keeps 7 four-digit decimal counters in CMOS from `$C401`, updated by `$CBE0`. These are the ones whose callers could be identified:

| Counter | Counts | Updated by |
| --- | --- | --- |
| 1-3 | Coins in each of the three coin chutes | `$CC2C`, `$CC26`, `$CC20` |
| 4 | Paid credits | `$CC81` |
| 5 | Extra ships awarded | The score routine at `$D3C0` |
| 6 | Play time in minutes | Every 241 wave director ticks, about 60 s (`$DD7B`) |
| 7 | Turns started | Counted at the start of each turn (`$D919`) |

## Game adjustments

The adjustments are stored in CMOS from `$C47D`, two nibbles per value. The operator steps through them with Manual and changes a value with High Score Reset. The prompts for this section read "Manual to step thru adjustment" and "Press highscore reset to make change".

These are the ones whose effect on the game was traced. The values are the ones in this repository's `nvram`:

| CMOS | Value | Effect |
| --- | --- | --- |
| `$C47D` | 06 | Credit count, kept across power cycles |
| `$C47F` | 5A | Marker that the CMOS is valid. Any other value makes the game restore factory settings. |
| `$C481` | 01 00 | Bonus ship interval: an extra ship and smart bomb every 10,000 points (see player.md) |
| `$C485` | 03 | Ships and smart bombs at the start of a game |
| `$C487-$C493` | | Coin chute multipliers and coins-per-credit settings, used by the coin code at `$CC20-$CC87` |
| `$C497` | 05 | Difficulty: extra between-wave steps applied to every wave (see levels.md) |
| `$C499` | 15 | Difficulty ceiling: the most steps applied |
| `$C49D` | 05 | Humans restored every Nth wave. 0 never restores them (see levels.md). |

**Special-function codes.** Bank 3 (`$C113-$C13D`) also checks one adjustment value as a special-function code and clears it afterwards:

| Code | Action |
| --- | --- |
| 25 | Resets the Hall of Fame to the default table (`$CCAF`). This also resets today's table. |
| 35 | Clears the audit counters (`$CBBF`) |
| 15, 45 | Checked, with other actions |

**Restoring factory settings.** When the CMOS fails its validity check, the game restores the factory settings and shows a message saying so. The README describes how to get past this screen in MAME.
