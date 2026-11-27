# Defender: engine internals and other details

This file collects the parts of Defender (Red Label) that the other documents don't cover: the frame structure, memory pools, the near and far object lists, overload handling, the random generator, the star field, the scanner, sound, the explode and appear effects, a hidden tamper check, and a summary of every score value.

It was worked out from the main CPU code. Units follow [enemies.md](enemies.md), and addresses are hexadecimal, with `$xx` alone meaning RAM `$A0xx`. The board's memory map and ROM layout are in `rom-analysis/analysis.txt`.

## Frame structure

**Two interrupts per frame.** The video hardware raises an IRQ twice per frame. The handler at `$DF17` reads the video counter at `$C800` to tell which half of the screen the beam is in. It then updates the half of the screen that was just drawn, so drawing never fights the beam.

**IRQ when the beam is in the lower half** (`$DF31`). This updates the upper half of the screen:
1. the sound sequencer;
2. the player update (`$E263`): thrust, drag, scrolling, ship movement and the reverse slide;
3. the star field (`$E07E`);
4. drawing the objects whose line is in the upper half, and the shots there.

**IRQ at the bottom of the frame** (`$DF5D`):
1. counts the frame (`$5D`);
2. strobes the watchdog (`$C3FC`);
3. copies the palette shadow registers to the hardware;
4. samples the controls (`$D5FD`);
5. draws the terrain through bank 7, unless the planet is gone;
6. draws the shots and the objects in the lower half;
7. runs `VELO`, which moves every near object by its velocity.

**The main loop (`$E7BE`)** waits for the frame count, then:
- runs the explode and appear effects (`$FC66`);
- advances the random generator;
- starts the processes for any buttons pressed;
- counts down every process and runs the ones that are due.

**Timing.** Game logic therefore runs at most once per frame. If the main loop takes longer than a frame, processes simply run late. Movement does not slow down, because it lives in the interrupt handler.

## Process and object pools

**Pools.** All game state lives in fixed pools that are set up at the start of each game (`$D7C6`, `$D805`):

| Pool | Address | Entry size | Count | Use |
| --- | --- | --- | --- | --- |
| Processes | `$AAC5-$AF1A` | 15 bytes | 74 | Every enemy, effect, timer and button handler |
| Large processes | `$AF2A-$AF85` | 23 bytes | 4 | Bomber squads (`$D03E`) |
| Objects | `$A23C-$AAAD` | 23 bytes | 94 | Everything drawn in the playfield, including shots |

**Process fields.** Each process holds a link, a wake-up address (`U+2`), a countdown in frames (`U+4`) and a type (`U+5`). Its remaining bytes are private state. Most enemy processes keep their object pointer in `U+7`.

**Object fields.** Each object holds:

| Field | Contents |
| --- | --- |
| `X+$00` | Link to the next object |
| `X+$02` | Picture |
| `X+$04` | Screen position, or 0 when it isn't drawn |
| `X+$06` | Owning process |
| `X+$08` | Collision handler |
| `X+$0A-$11` | Position and velocity |
| `X+$12` | Colour, used as the scanner blip |
| `X+$14` | Type |

**Running out.** If a pool runs out, the allocator jumps to `$D738`, which restarts the runtime as if the machine had just booted. The same happens if code tries to free an object that is in no list (`$D0EF`). Normal play never reaches either case.

## Near and far object lists

Objects are kept in two lists. Only near objects are moved every frame, drawn, and tested for collisions.

| List | Head | What's in it | How it's updated |
| --- | --- | --- | --- |
| Near | `$65` | Objects whose X lies within 16000 units (500 pixels) starting 3200 units (100 pixels) left of the view | `VELO` moves them every frame. They are drawn and collide. |
| Far | `$6B` | Everything else | Every 8 frames, each far object is moved by 8 times its velocity in one step (`$EA33`) |

**Moving between lists.**
- Every 8 frames (`$EA0A`), near objects that have left the window move to the far list.
- In the same pass, far objects that have entered it move back to the near list.
- Shots are in a third list (`$6D`). They are only ever near.

**Consequences.**
- Off-screen enemies travel at the right average speed, but in coarse jumps of 8 frames' movement.
- Their processes still run and steer them normally.
- The scanner shows both lists.

## Overload handling

The main loop measures how many frames each pass takes (`$E7C3`). It keeps a running excess in `$5E`: each pass adds twice the frames taken and subtracts 4. When the game falls behind:
- **2 or more:** the star count `$AE` is cut to 3.
- **More than 2:** one near object is removed from view to lighten the load.
  - It is the first near object with type 0, which covers most enemies but not a lander that is approaching a human.
  - It is erased, moved (`$DF` & 63 + 96) × 256 + `$E0` units ahead (768-1279 pixels), and put on the far list.
  - The excess is reset to 2.

This is why an enemy can vanish from a crowded screen and turn up elsewhere on the scanner.

## Random number generator

`$D711` advances a 24-bit state in `$DF`, `$E0` and `$E1`:
1. `$E0:$E1` is a 16-bit shift register. Its feedback bit is bit 3 of `$E1` exclusive-ORed with bit 0 of `$E1`, and it shifts right with that bit entering at the top.
2. `$DF` becomes 3 × the old `$DF` + 17, plus `$E1` and `$E0` added in with carry.
3. The routine returns `$DF` in A.

**Who calls it.** The main loop calls it once per pass, and many routines call it again. Code also reads `$DF`, `$E0` and `$E1` directly as a cheap source of random bytes, so several random values in one routine are often related.

## Star field

The stars are drawn by `$E07E` in the upper-half IRQ.
- **Count and storage:** up to 16 stars. Each has four bytes in a table at `$AF9D`: a screen address, a column and a colour.
- **How many are shown:** set by `$AE`. The director raises it by one per tick, up to 16. Overload cuts it to 3.
- **Parallax:** each frame every star moves by minus half the scroll change. Stars drift the opposite way at half the speed of the landscape. A star that leaves the screen wraps to the other side.
- **Twinkle:** each frame one random star changes colour (+`$11`, masked with `$77`). Sometimes one star is moved to a new random position.
- **Free space:** with no planet, new stars are placed anywhere between lines 42 and 231 instead of only in the sky.

## The scanner

Bank 1's routine at `$C003` (`$CCAD`) redraws the scanner every 8 frames, from the process at `$E9E3`.

**Area.** The scanner is the box at the top of the screen, columns `$30-$6F` (128 pixels) by lines 7-37.

**How the world maps onto it.**
- **Horizontally,** the window starts 27968 units behind the view (scroll − `$6D40`). Each scanner byte column is 1024 world units (32 pixels of world), so the 64 columns cover the whole 2048-pixel world.
- **Vertically,** each scanner line is 8 playfield lines.

**What it shows.**
- **Objects:** every object in both the near and far lists is plotted as its colour word (`X+$12`), two pixels wide and two lines tall. Each enemy type has its own blip colour.
- **The ship:** marked at its scaled position.
- **The visible area:** a pair of bracket marks shows the part of the world on screen.
- **Terrain:** a precomputed profile (`$CD69`, three bytes per column) is drawn in the scanner for the current scroll position. It is left out when the planet is gone.

## Sound

**The sound board.** The sound board has its own 6808 CPU and ROM. The main CPU sends a 6-bit command through the ROM-board PIA (`$D539` writes the complement to `$CC02`). Each command makes the sound board play one sound.

**The sequencer.** `$D54D` starts a sound sequence from the table at `$D4AB-$D538`. Each sequence is:
- a priority byte;
- then groups of three bytes: a repeat count, a duration in frames, and a sound command;
- a zero count ends the sequence.

The sequencer (`$D568`) runs once per frame:
- It sends each command, holds it for its duration, and repeats it for its count.
- A new sequence starts only if its priority is at least that of the one already playing, so explosions and deaths override shots.

**Thrust.** Thrust has its own handling: while thrust is held, command `$16` plays, and releasing it sends `$0F`.

**Cabinet input timer.** The same per-frame code reloads a 60-frame timer (`$7E`) whenever bit 6 of the cabinet PIA (`$CC01`) is set. It also counts down three other frame timers (`$7F`, `$80`, `$81`), which the coin handling uses. I didn't trace what each one guards.

## Explode and appear effects

Effects are started through the jump table at `$FC60`:

| Entry | Effect |
| --- | --- |
| `$FC60` | Appear (materialize) |
| `$FC63` | Explode |
| `$FC66` | The per-frame update, called by the main loop |

**Slots.** Effects use slots of 64 bytes in `$9C00-$9FFF`. A new effect takes the next slot in turn, and the oldest is overwritten when all are busy.

**Appear.** The object's real picture is saved and replaced with the blank placeholder `$F8EC`. Enemy code checks for that picture and does nothing while it is shown. Pixels scattered around the object converge onto it, then the real picture is restored.

**Explode.** The object's picture is scattered outward as separate pixels, which spread and fade.

**Planet explosion.** When the last human dies, the planet explosion (`$EDEA`) runs 16 rounds of paired explosions across the view, with screen flashes. The flash colours come from the table at `$E799`.

## Screen flashes

The screen flash is done through the palette (`$26`, `$27`):
- **Smart bomb:** the flash toggles four times.
- **Planet explosion:** flashes in the table's colours.
- **Laser hit and attract text:** a separate process (`$E782`) cycles colour `$27` through the table at `$E799` every 2 frames. This gives the changing colour of the laser tip and of some text.

## Hidden tamper check

The game has a check that ties gameplay to the attract-mode title sequence having run intact.

**Setting the marker.**
1. At power-up, the runtime start clears RAM, which includes the word at `$A0B8`.
2. When the Williams logo in the title sequence finishes drawing (bank 1, `$C80B`), the code checks a byte derived from the logo drawing.
3. If that check passes, it stores the pointer where the logo's stroke data ended (`$6245`) at `$A0B8`.

This was confirmed in MAME: `$A0B8` holds `$6245` from the first title sequence onward.

**What happens if it is missing.** The star field code (`$E10E`) runs every frame during play. When the random byte `$DF` is exactly `$A0`, and the word at `$A0B8` is not `$6245`, it writes `$E0` to a random direct-page address (`$A000` + `$E1`). That happens about once every 256 frames, and it corrupts a random game variable each time.

**What it means.**
- A ROM with a modified or skipped logo would develop random faults during play.
- From reading the code, a game started before the title sequence first runs after power-on would also do so. Coins jump straight to the demo, so this can happen if a game is started very soon after switching on. This case wasn't tested.

## All score values

| Event | Points |
| --- | --- |
| Lander, mutant, swarmer | 150 |
| Baiter | 200 |
| Bomber | 250 |
| Pod | 1000 |
| Falling human lands safely on its own | 250 |
| Catching a falling human | 500 |
| Setting a caught human down on the ground | 500 |
| End of wave, per surviving human | 100 × min(wave, 5) |
| Extra ship and smart bomb | Every 10,000 points (CMOS `$C481`) |

**How points are added.** The score routine (`$D360`) adds a BCD value to the six-digit score. Its first byte gives the digit position, with odd values shifting the value by one digit. It then checks the next bonus threshold.

**Two players.** Each player has a separate score, ships, smart bombs, wave and humans in their own data block (`$A1C2`, `$A1FF`). The game alternates turns after each death. Players who have no ships left are skipped (`$DB15`).
