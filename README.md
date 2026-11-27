# Defender (Red Label): how the game works

These documents describe the arcade game Defender (Williams Electronics, 1980, Red Label ROM set) as its program actually runs it. That covers how enemies spawn, move and shoot, how waves are timed and filled, how the ship handles, and how the attract mode, high score tables and operator menus work. They also cover the engine underneath.

Everything here was worked out by reading the 6809 machine code of the main CPU. Most of it was then confirmed by translating that code to C and checking the C against the original in an emulator. The documents give the reasoning and the exact numbers, with the ROM addresses where each behaviour lives, so any statement can be checked against a disassembly.

## The documents

| File | Covers |
| --- | --- |
| [enemies.md](enemies.md) | Each enemy type: lander, mutant, baiter, bomber, pod and swarmer. For each: where it spawns, how it moves, how it aims and fires, its other behaviours, and its points. Also the shared aimed shot, the wave tuning table, and the wave director. |
| [levels.md](levels.md) | The world and its terrain, the flow of a game, turn and wave, enemy counts per wave, and when lander batches and baiters arrive. Also the difficulty setting, how humans are placed, walk, fall and are carried over or restored, free space, and the reverse lines that mutants and swarmers won't cross. |
| [player.md](player.md) | The controls, ship thrust, drag, top speed, reversing and vertical movement, the laser, smart bomb and hyperspace, collisions, and extra ships. |
| [menus.md](menus.md) | The attract cycle, initials entry, the Hall of Fame and today's high scores, the title sequence, the scripted instructional demo, and the operator diagnostics, audits and adjustments. |
| [misc.md](misc.md) | Engine internals: the two interrupts per frame, process and object pools, near and far object lists, overload handling, the random generator, stars, the scanner, sound, the explode and appear effects, a hidden tamper check, and a table of every score value. |

**Reading order.** If you're new to the game's internals, read the Units sections of enemies.md and levels.md first: every other document uses the same units. Then read levels.md for the overall flow, then enemies.md and player.md, and finally menus.md and misc.md as needed.

## Units and notation

All documents share these conventions:

| Quantity | Unit |
| --- | --- |
| Time | Video frames, about 1/60 s. The wave director ticks every 15 frames (0.25 s). |
| Horizontal position | World units of 1/32 pixel, 16 bits, wrapping. The world is 65536 units (2048 pixels) wide, and the screen shows 9600 units (300 pixels). |
| Vertical position | Scan lines, increasing downward. The playfield is lines 42-240 and wraps vertically. |
| Velocities | X in world units per frame (32 = 1 pixel per frame), Y in 1/256 line per frame |
| Shots | Kept in screen coordinates: one screen byte is 2 pixels |
| Points | Binary-coded decimal score values |

Other notation:
- **Addresses** are hexadecimal. The main CPU's fixed ROM is `$D000-$FFFF`. Banked code at `$C000-$CFFF` is named by its bank: 1, 2, 3 or 7.
- **RAM** is mostly addressed through direct page `$A0`, so `$DF` alone means `$A0DF`.
- **R(N)** is the game's random-range helper. It returns 1 to N + 1, usually in the upper half of that range.
- **Labels in capitals,** such as `LANDS0` or `GEXEC`, are names from the original development source, used only as identifiers.

## The game in brief

These are the main facts, collected from the documents above.

**Waves.** A wave has no time limit. It ends when every lander, bomber, pod, mutant and swarmer is gone, including those in reserve.

| Wave | Landers | Bombers | Pods |
| --- | --- | --- | --- |
| 1 | 15 | 0 | 0 |
| 2 | 20 | 3 | 1 |
| 3 | 20 | 4 | 3 |
| 4 and later | 20 | 5 | 4 |

- **Landers** arrive in batches of 5, every 7.5 s on wave 1, falling to every 4 s from wave 4.
- **Baiters** come on a timer that starts at 37-53 s depending on the wave. The timer shortens during the wave, and it drops sharply once only a few enemies remain.
- **Difficulty.** Speeds, shot rates and baiter timing come from a 23-row tuning table. They tighten every 10 s within a wave, and again between waves.
- **The difficulty setting** (operator adjustment) moves every wave further along that progression. The usual setting of 5 already applies five steps on wave 1.

**Humans.** Each player starts with 10 humans, and they carry over from wave to wave.
- They are restored to 10 every fifth wave, with the default setting.
- When the last one dies, the planet explodes. The game then plays in free space with no ground, and every lander becomes a mutant, until the next restore.

**The ship.**
- **Thrust** gives 3 units per frame per frame against a drag of 1/64 of the speed per frame, so top speed is 6 pixels per frame.
- **Reverse** flips the facing at once, but the ship drifts on until drag and thrust turn it.
- **Up and down** start instantly at 1 line per frame, speed up to 2, and stop dead on release.
- **Laser:** up to 4 beams at once.
- **Smart bombs** destroy every enemy on screen but leave enemy shots.
- **Hyperspace** has a 63 in 256 (about 25%) chance of destroying the ship.
- **Extra ships:** one extra ship and one smart bomb every 10,000 points.

**Reverse lines.** Two fixed points in the world, which mutants and swarmers won't follow the ship across:
- the mutant's is at world pixel 1024;
- the swarmer's is at the world's wrap point.

Both come from comparing raw positions instead of their difference.

## Settings and sources

**CMOS settings.** Values quoted for operator settings come from the battery-backed CMOS of a MAME installation, the factory settings as stored there: difficulty 5, difficulty ceiling 15, humans restored every 5 waves, 3 ships and smart bombs, and a bonus every 10,000 points. A machine with different adjustments plays differently, and the documents say how.

**Outside references.** Some references point outside this repository:
- `rom-analysis/analysis.txt`, which holds the board memory map and ROM layout;
- `defender_rom.c`;
- the MAME notes in a README.

These belong to the separate project in which the ROM was converted to C. The descriptions here stand on their own without them.

**How sure the documents are.**
- **Well grounded:** gameplay behaviour, timing and numbers. They were traced instruction by instruction, and the code that implements them was checked against the original in emulation.
- **Less certain, and flagged where they occur:**
  - parts of the operator menus, such as some adjustment meanings and two special-function codes;
  - the fine detail of the explode and appear effects;
  - the meaning of a few cabinet timers.
- **The tamper check** in misc.md was partly confirmed by running the game. Its effect on play was worked out from the code and not tested.
