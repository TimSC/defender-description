# Defender enemy behaviour

This file describes how each enemy in Defender (Red Label) spawns, moves, aims and fires. It was worked out from the main CPU code in the fixed ROM (`$D000-$FFFF`). Addresses are hexadecimal. Names in capitals, such as `LANDS0`, are labels from the original development source and are used here only as identifiers. RAM variables in `$A0xx` are written with the direct page `$A0` already applied. For example, `$DF` means `$A0DF`.

## Units

| Quantity | Unit | Notes |
| --- | --- | --- |
| Time | frame | The game logic runs once per video frame, about 1/60 s. MAME runs the board at about 60.1 Hz. |
| Process sleep | frames | A process that sleeps for N runs again N frames later. The main loop waits for the frame flag that the IRQ sets, then counts down each process's timer once. |
| Wave director tick | 15 frames | `GEXEC` (`$DCD9`) runs every 15 frames, which is 0.25 s. |
| World X position | 1/32 pixel | 16-bit, field `X+$0A`. 32 units are 1 pixel, and 64 units are one screen byte (2 pixels). The world is 65536 units (2048 pixels) wide and wraps. The screen shows 9600 units (`$2580`), which is 300 pixels, starting at the scroll position `$20`. |
| Y position | 1/256 scan line | 16-bit, field `X+$0C`. The high byte is the scan line. Lines increase downward. The playfield is lines 42-240 (`$2A-$F0`), and an object that leaves it at one edge reappears at the other. |
| X velocity | world units per frame | Field `X+$0E`. 32 is 1 pixel per frame. |
| Y velocity | 1/256 line per frame | Field `X+$10`. 256 is one line per frame. |
| Shot X position | 1/256 screen byte | Shots are kept in screen coordinates, with a screen byte (2 pixels) in the high byte. Each frame the shot code adds the scroll change, so shots stay fixed in the world. |
| Shot X velocity | 1/256 screen byte per frame | 128 is 1 pixel per frame. |

The object movement routine `VELO` (`$E376`) runs once per frame from the IRQ handler. It adds each object's velocity to its position and wraps Y between lines 42 and 240. Enemies steer by changing these velocities, and the lander's approach also moves its position directly.

Positions that the enemy code compares against:

| Variable | Meaning |
| --- | --- |
| `$CC` | Ship world X |
| `$C7` | Ship X velocity, clamped to ±256 units per frame (±8 pixels per frame) |
| `$BF`, `$C0` | Ship screen byte column and scan line |
| `$CA` | Ship Y velocity |
| `X+$04`, `X+$05` | An object's screen byte column and line, set while it is drawn. Both are zero when the object is off screen. |

Score values are binary-coded decimal (BCD) points.

## Shared mechanisms

### The random range helper R(N)

Many timers and speeds use the helper at `$DD9E`. It takes a random byte r (0-255) from the generator at `$D711`. It halves r until it is at most N, then returns r + 1. The result is between 1 and N + 1, but it lands mostly in the upper half, between about N/2 and N + 1. This document writes it as **R(N)**.

The random generator keeps three bytes at `$DF`, `$E0` and `$E1`. Code often reads `$DF`, `$E0` or `$E1` directly as extra random values.

### Wave tuning table

Bank 7 holds 23 eight-byte rows at `$C6BA-$C771`. Each row has a maximum, a minimum, a within-wave change, a between-wave change, and base values for waves 1-4. At the start of each player's turn the current values are copied to `$A0FB + row`.

- **Waves 5 and later** start from the wave 4 values. The between-wave change is then applied (wave − 4) times, plus an offset from the operator settings in CMOS, up to a cap that is also set in CMOS.
- **During a wave** the director applies the within-wave change every 40 ticks (600 frames, 10 s).
- **Limits:** a change that would cross the row's maximum or minimum is skipped.

| Row | RAM | Meaning | Wave 1 | Wave 2 | Wave 3 | Wave 4 | Per 10 s | Per wave | Min | Max |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `$A0FB` | Landers in reserve | 15 | 20 | 20 | 20 | 0 | 0 | 0 | 20 |
| 1 | `$A0FC` | Bombers in reserve | 0 | 3 | 4 | 5 | 0 | 0 | 0 | 3 |
| 2 | `$A0FD` | Pods in reserve | 0 | 1 | 3 | 4 | 0 | 0 | 0 | 6 |
| 3 | `$A0FE` | Mutants in reserve | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 |
| 4 | `$A0FF` | Swarmers in reserve | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 |
| 5 | `$A100` | Lander batch interval (ticks) | 30 | 25 | 20 | 16 | 0 | 0 | 0 | 30 |
| 6 | `$A101` | Lander batch size | 5 | 5 | 5 | 5 | 0 | 0 | 0 | 5 |
| 7 | `$A102` | Lander X speed limit (units per frame) | 22 | 30 | 38 | 46 | +3 | +2 | 0 | 96 |
| 8-9 | `$A103` | Lander vertical speed, 16-bit (1/256 line per frame) | 112 | 176 | 256 | 256 | +16 to the low byte | 0 | — | — |
| 10 | `$A105` | Lander shot delay limit (steps) | 74 | 58 | 42 | 42 | −4 | −2 | 16 | 128 |
| 11 | `$A106` | Bomber X speed (units per frame) | 32 | 40 | 44 | 48 | 0 | 0 | 0 | 48 |
| 12 | `$A107` | Mutant hop (lines) | 1 | 1 | 2 | 2 | 0 | 0 | 0 | 2 |
| 13-14 | `$A108` | Mutant vertical speed, 16-bit (1/256 line per frame) | 98 | 224 | 258 | 274 | +8 to the low byte | +6 to the low byte | — | — |
| 15 | `$A10A` | Mutant X speed (units per frame) | 12 | 28 | 36 | 40 | +8 | +4 | 0 | 96 |
| 16 | `$A10B` | Mutant shot delay limit (steps) | 42 | 34 | 30 | 28 | −2 | −2 | 8 | 255 |
| 17 | `$A10C` | Swarmer X speed (units per frame) | 22 | 30 | 32 | 34 | +8 | +2 | 0 | 96 |
| 18 | `$A10D` | Swarmer shot delay limit (steps) | 25 | 25 | 25 | 25 | −2 | −1 | 10 | 40 |
| 19 | `$A10E` | Swarmer vertical acceleration mask | 31 | 31 | 31 | 63 | 0 | 0 | 0 | 63 |
| 20 | `$A10F` | Baiter interval (ticks) | 212 | 196 | 164 | 148 | −12 | −4 | 24 | 192 |
| 21 | `$A110` | Baiter shot delay limit (steps) | 15 | 13 | 12 | 10 | −1 | −1 | 3 | 10 |
| 22 | `$A111` | Baiter steering threshold | 240 | 220 | 200 | 200 | −12 | −8 | 40 | 200 |

The wave columns above are the table's base values, which apply at difficulty setting 0. The difficulty setting moves every wave further along the between-wave changes. The CMOS in this repository's `nvram` holds difficulty 5, so wave 1 already plays with 5 steps applied. [levels.md](levels.md) gives the resulting values. Wherever this file quotes a per-wave number, it is the base value.

Rows 8-9 and 13-14 are read as 16-bit pairs. The table adjusts each byte on its own, with no carry between them, so their limits apply per byte. Some base values lie above their row's maximum, such as the baiter interval and shot delay. The limits only stop a change from moving a value further past them.

The game counts live enemies at `$A112` (landers), `$A113` (bombers), `$A114` (pods), `$A115` (mutants), `$A116` (swarmers) and `$A119` (baiters). When a player's turn ends, the live landers, bombers, pods, mutants and swarmers are added back to that player's reserves. At the start of the next turn they reappear through the spawn paths described below.

### Wave director

`GEXEC` (`$DCD9`) runs every tick (15 frames):

- **End of wave.** When the lander reserve plus every live and reserve count is zero, the wave ends.
- **Lander batches.** A countdown starts at row 5. When it reaches zero, or when no landers are alive, the director spawns min(row 6, landers in reserve) landers, but only while fewer than 8 landers are alive. The countdown then restarts.
- **Baiters.** A timer starts at row 20 and counts down once per tick. When it reaches zero, a baiter spawns unless 12 or more are alive. See the Baiter section for how the timer is reloaded and shortened.

### Enemy shots: `SHOOT` (`$EEBA`)

Landers, mutants and baiters fire through this routine. The shot object is created at `$E3F3`, which refuses when:

- 20 or more shots already exist (`$99`);
- the shooter is off screen horizontally;
- the shooter is at or above line 42.

**Aim.** Let dx be the gap in screen bytes from the shooter to the ship, and dy the gap in lines.

- Random spread is added to each: (`$DF` & 31) − 16 to dx, and (`$E1` & 31) − 16 to dy. That is −16 to +15 bytes (−32 to +30 pixels) horizontally and −16 to +15 lines vertically.
- X velocity = 4 × dx, in 1/256 screen byte per frame. Y velocity = 4 × dy, in 1/256 line per frame. So the shot reaches the aim point, the ship's position when it fired plus the spread, after 64 frames (about 1.1 s).
- **Lead.** When `$DF` is above 120 (135 of 256 values, about 53%), the shot also gets the ship's X velocity, so it moves with the ship's horizontal motion.

**Lifetime.** A process (`$E9E3`) runs every 8 frames and counts down each shot's lifetime. Shots from `SHOOT` start at 20, which gives 160 frames (2.7 s). A shot also disappears when it leaves the screen: column `$98` or more, or line 42 or less.

## Lander

Code: spawn `LANDST` (`$EF9C`), roam `LANDS0` (`$EFF6`), approach `LANDG` (`$F074`), ascent (`$F0E6`), capture (`$F101`), shot timer `LSHOT` (`$EEFE`), collision handlers `LKIL1` (`$F1E0`, `$F20B`). Score: 150.

**Spawn.**
- Landers arrive in batches from the wave director (see above).
- **If no humans are left** (`$FA` is zero), `LANDST` spawns the batch as mutants instead.
- **Position:**
  - X is a random 16-bit value (`$E0`, `$E1`), anywhere in the 2048-pixel world.
  - Y is line 44, the top of the playfield.
- **Initial velocities:**
  - Y velocity is the lander vertical speed `$A103`: 112, 176, 256 and 256 for waves 1-4, which is 0.44, 0.69, 1.0 and 1.0 lines per frame downward.
  - X velocity has magnitude R(`$A102`), at most 23-47 units per frame (0.7-1.5 pixels per frame) depending on the wave. Its direction is random, from the low bit of that value.
- **Other set-up:**
  - The shot timer starts at R(`$A105`).
  - The lander materializes through the effect at `$FC60`.
  - `GTARG` (`$EF78`) assigns it a target human: the next live entry in the target list at `$A11A-$A159`, after the slot last handed out (`$9B`).

**Roaming (`LANDS0`, every 6 frames).**
1. **Target check.** The lander checks that its target still exists and is walking on the ground (state `$70`).
   - If the target is gone or not walking, the lander picks a new one. If no target is left, it becomes a mutant (`$F13E`).
   - If it is still valid and the lander's X matches the target's X to within the same 1024-unit band (32 pixels, compared as X & `$FC00`), the lander starts its approach: it stops moving and sets its first animation frame.
2. **Altitude.** Otherwise the lander holds altitude relative to the terrain height from `GETALT` (`$ED59`):
   - more than 50 lines above the terrain: Y velocity = +`$A103` (descend);
   - 30-50 lines above the terrain: Y velocity = 0;
   - less than 30 lines above the terrain: Y velocity = −`$A103` (climb).

   X velocity is left unchanged, so the lander drifts at its spawn speed.
3. **Shot and animation.** Unless it is still materializing, the lander runs `LSHOT` and steps its animation through 3 frames (`$F985`, `$F98F`, `$F999`), one step per 6-frame update.

**Approach (`LANDG`, every frame).**
1. The target is checked again, as in roaming.
2. **Horizontal.** The lander steps its X position by 32 units (1 pixel) toward the target, comparing X & `$FFE0`.
3. **Vertical.** If its line is not 12 lines above the human, it moves `$A103`/256 lines toward that line.
4. **Grab.** Once it is exactly 12 lines above the human, and its X is within 64 units (2 pixels) of the human's, it grabs.
5. `LSHOT` runs on every approach frame, so the shot countdown runs six times faster than while roaming.

**Grab and ascent (`$F0CB`, then every 4 frames).**
- The grab plays a sound and swaps two collision handlers: the lander's becomes `$F1E0` (carrying) and the human's becomes `$ED91` (carried).
- Lander and human then both get Y velocity −`$A103` and rise together.
- Every 4 frames the lander runs `LSHOT`, until its Y is at line 50 or above.

**Capture (`$F101`, every frame).**
- Both velocities are set to zero, and the human is pulled up 1 line per frame until it reaches the lander's line.
- The capture effect at `$ED77` then runs, and the lander becomes a mutant at `$F13E`.
- **If the human dies during the capture,** the lander explodes, the live count drops, and the lander goes back into the reserve (`$FB` + 1). The director spawns it again later.

**Firing (`LSHOT`).**
- **Countdown.** Each call counts the timer at `U+$0D` down by one. At zero it is reloaded with R(`$A105`), the lander fires through `SHOOT`, and a sound plays if a shot was created.
- **Timing.** A step is 6 frames while roaming, 1 frame while approaching and 4 frames while ascending. On wave 1, `$A105` is 74, so a roaming lander usually waits 38-75 steps, 228-450 frames (3.8-7.5 s). `$A105` drops by 4 every 10 s and by 2 each wave, down to 16.

**When shot.**
- Shot while carrying (`$F1E0`): the human is released into the falling routine `AFALL` (`$F216`).
  - It accelerates downward by 8/256 line per frame every 4 frames, up to 3 lines per frame.
  - If it reaches the terrain at 224/256 line per frame or less, it lands safely and walks again. Faster than that, it dies.
  - The ship can catch it in mid-air: the human is then carried 10 lines below the ship and 128 units (4 pixels) to the right, until it touches the terrain.
- In every case `$F20B` decrements the lander count and scores 150.

## Mutant

Code: spawn `SCZST` (`$EF15`, entry `$EF19`), lander conversion `SCZ00` (`$F13E`), update `SCZ0` (`$F15E`), collision handler `$EF6D`. Score: 150.

**Spawn.** Mutants appear in three ways:
1. **Converted landers.** A lander becomes a mutant at `$F13E` after a capture, or when it finds no target to roam toward. It keeps its position.
   - The lander count drops and the mutant count rises.
   - The object takes the mutant picture (`$F8CE`) and collision handler.
   - Its shot timer starts at `$A10B`.
2. **Instead of a lander batch.** When `LANDST` runs with no humans left, the whole batch spawns through `$EF19`.
3. **From the reserve.** At the start of a turn, mutants that were alive when the previous turn ended spawn through `SCZST`.

Paths 2 and 3 choose the position the same way:
- **X** is a random 16-bit value. If it falls between one screen width (9600 units) left of the view and the view's right edge, 32768 units (half the world, 1024 pixels) are added. The mutant therefore never appears on screen or within one screen width to its left.
- **Y** is (`$DF` / 2) + 42, which is lines 42-169.
- Velocities start at zero, and the mutant materializes through `$FC60`.

**Movement (every 3 frames).**
- **Horizontal.** X velocity is set to ±`$A10A` toward the ship: 12, 28, 36 and 40 units per frame for waves 1-4 (0.38-1.25 pixels per frame). It rises by 8 every 10 s, up to 96 (3 pixels per frame).
- **Vertical, when not close.** If the ship is not near horizontally, the Y velocity is the 16-bit pair `$A108` toward the ship's line. That is 98, 224, 258 and 274 for waves 1-4, which is 0.38, 0.88, 1.01 and 1.07 lines per frame.
- **Vertical, when close.** Near means ship X − mutant X is between −380 and +1412 units, about 12 pixels behind to 44 pixels ahead. The mutant then dodges vertically:
  - ship 1-8 lines below the mutant: it moves up at `$A108`;
  - ship 0-7 lines above it: it moves down at `$A108`;
  - ship more than 8 lines away vertically: Y velocity = 0.
- **Hop.** While on screen, the mutant jumps ±`$A107` lines (1, 1, 2 and 2 for waves 1-4) on every update. The direction is random, from the sign of `$DF`. A jump above line 42 puts it at line 240.

**Firing.** While on screen, the mutant counts its shot timer down once per update (3 frames). At zero it reloads the timer with R(`$A10B`) and fires through `SHOOT`, with a sound. On wave 1, `$A10B` is 42, so the gap is usually 22-43 updates, 66-129 frames (1.1-2.2 s). `$A10B` drops by 2 every 10 s and each wave, down to 8.

## Baiter

Code: spawn `UFOST` (`$EA80`), update `UFOLP` (`$EAB4`), steering `UFONV` (`$EAEE`) and `UFONV0` (`$EAF5`), collision handler `$EB2B`. Score: 200.

**Spawn.**
- **Timing.** The wave director's baiter timer starts each wave at `$A10F` ticks: 212, 196, 164 and 148 for waves 1-4, which is 53, 49, 41 and 37 s. It drops by 12 ticks (3 s) every 10 s, down to 24 ticks (6 s).
- **Shorter waits near the end of a wave.** The timer is cut when few enemies are left (live plus reserves, not counting baiters):
  - 8 or fewer left: at most `$A10F`/2 + 1 ticks;
  - 3 or fewer left: at most `$A10F`/4 + 1 ticks.
- **At zero,** a baiter spawns if fewer than 12 are alive. The timer reloads with `$A10F`, or with R(`$A10F`/4) when fewer than 4 enemies are left.
- **Position:**
  - X = scroll position + (`$DF` & 31) × 256 + `$E0`. That is 0-8191 units (0-255 pixels) from the left edge of the 300-pixel view, so the baiter appears on screen.
  - Y = (`$E0` / 2) + 42, which is lines 42-169.
- **Set-up.** Velocities start at zero and the shot timer at 8. It steers once at once and then materializes through `$FC60`.

**Steering (`UFONV0`).**
- **Horizontal.** If the baiter is more than 640 units (20 pixels) from the ship, its X velocity becomes the ship's X velocity ± 64 units per frame toward the ship. It matches the ship's motion and closes in at 2 pixels per frame. Within 20 pixels it keeps its current X velocity.
- **Vertical.** If the baiter is more than 10 lines from the ship's line, its Y velocity becomes (±256 + ship Y velocity) / 2 toward the ship. That is 0.5 lines per frame toward the ship plus half the ship's vertical speed. Within 10 lines it keeps its current Y velocity.

**Update (every 6 frames).** While the baiter is still materializing, the update does nothing. Otherwise:
- **Firing.** It counts its shot timer down once per update (6 frames). At zero it reloads it with R(`$A110`) and fires through `SHOOT`, with a sound. On wave 1, `$A110` is 15, so the gap is usually 8-16 updates, 48-96 frames (0.8-1.6 s). `$A110` drops by 1 every 10 s, down to 3.
- **Animation.** It cycles 3 frames (`$F9A3`, `$F9AD`, `$F9B7`), one step per update.
- **Steering.** At the end of each animation cycle (every 18 frames) it steers again, but only if `$DF` is above `$A111`. On waves 1-4 that is about 6%, 14%, 21% and 21% of cycles. `$A111` drops by 12 every 10 s and by 8 each wave, down to 40, where it steers on 84% of cycles.

## Bomber

Code: spawn `TIEST` (`$F29D`), update `TIE` (`$F2F7`), bomb `BOMBST` (`$F3DC`), collision handler `$F3BC`. Score: 250.

**Spawn.**
- At the start of a turn, the bombers in reserve spawn in squads of up to 3. Each squad is one process that holds up to three bomber objects.
- **Direction.** All bombers in a squad share an X velocity of ±`$A106`: 32, 40, 44 and 48 units per frame for waves 1-4 (1-1.5 pixels per frame). The direction alternates from one squad to the next, using a flag at `$AA` that is toggled on each spawn.
- **Position.** Bomber n of the squad (n counting down from the squad size) starts at:
  - X = ship X + 32768 + n × 384 units, half the world (1024 pixels) away from the ship, with the squad spaced 12 pixels apart;
  - Y = line 80, with Y velocity 0.
- The squad's cruise altitude starts at line 80.

**Update (every frame).** The squad process picks one of four slots at random, but only three slots ever hold bombers. Each bomber is therefore updated on about one frame in four, and nothing happens if the chosen slot is empty.

- **Vertical drift and tilt.**
  - A random acceleration of −32 to +31 (1/256 line per frame) is added to the Y velocity. The velocity is then damped by 1/32 of itself.
  - The bomber's picture steps one frame up or down its 4 tilt frames (`$F929-$F947`), in the direction of that random push. This makes the bomber tilt as it bobs.
- **Off screen: cruise altitude.**
  - The squad's cruise altitude drifts: with a probability of about 1/4, it changes by −2 to +1 lines, kept within lines 64-104.
  - If the bomber is more than 16 lines from the cruise altitude, 16/256 line per frame is added to its Y velocity, toward that altitude.
- **On screen: holding a vertical distance from the ship.** The bomber tries to stay 16-32 lines above or below the ship:
  - 32 or more lines away: it accelerates toward the ship by 16/256 line per frame;
  - 16 or fewer lines away: it accelerates away from the ship;
  - in between: its vertical speed is left alone.

**Bombs.**
- **When.** While on screen, each bomber update has a 1 in 8 chance (`$E1` & 7 = 0) of dropping a bomb, provided fewer than 10 shots and bombs exist.
- **Movement.** The bomb is a shot object with zero velocity, so it stays where it was dropped, fixed in the world. `BOMBST` computes a random X velocity but never stores it.
- **Lifetime.** (`$DF` & 31) + 1 countdowns of the shot process, 8-256 frames (0.13-4.3 s).

**When shot.** The bomber is removed from its squad. The squad process ends when its last bomber is gone.

## Pod

Code: spawn `PRBST` (`$EB36`), collision handler `PRBKIL` (`$EB74`). Score: 1000.

**Spawn.**
- At the start of a turn, all pods in reserve spawn at once: 0, 1, 3 and 4 on waves 1-4.
- **Position:**
  - X = ((`$E0` & 63) + 16) × 256 + `$E1`. This is the absolute world range 4096-20479 units (pixels 128-639). It does not depend on where the ship is.
  - Y = (`$E1` / 2) + 42, which is lines 42-169.
- **Velocities:**
  - X velocity = (`$DF` & 63) − 32, which is −32 to +31 units per frame, up to 1 pixel per frame.
  - Y velocity = (`$E1` & 127) − 64, pushed away from zero: values of 0 and above get bit 5 set, so they become 32-63; negative values get it cleared, so they become −33 to −64. That is 0.125-0.25 lines per frame up or down.
- The pod materializes through `$FC60`.

**Movement.** A pod has no process. It drifts at its spawn velocities forever, wrapping around the world horizontally and around the playfield vertically.

**Firing.** Pods do not fire.

**When shot.** The pod scores 1000 and releases R(6) swarmers, 1-7 and usually 4-7, at its position. The pod count drops.

## Swarmer

Code: spawn `MMSW` (`$EB9E`), first update `MSWM` (`$EC17`), loop `MSWLP` (`$EC2A`), bomb `SWBMB` (`$EC86`), collision handler `$EBE9`. Score: 150.

**Spawn.**
- **From a pod.** A destroyed pod releases swarmers at its own position. No more swarmers are created once 20 are alive.
- **From the reserve.** At the start of a turn, swarmers that were alive when the previous turn ended spawn in groups of up to 6.
  - Each group shares a point with Y = (`$DF` / 2) + 42 and X = scroll position + ((random & 63) + 128) × 256 + low byte.
  - That point is 32768-49151 units (1024-1536 pixels) from the left edge of the view, on the far side of the world.
- **Each swarmer starts with:**
  - X velocity (`$E1` & 63) − 32, which is −32 to +31 units per frame;
  - Y velocity 2 × `$DF` as a signed byte, which is −256 to +254 (up to 1 line per frame either way);
  - a vertical acceleration of `$E0` & `$A10E`, which is 0-31 or 0-63;
  - a shot timer of R(`$A10D`);
  - a first wake-up delay of `$E0` & 31 frames. A delay of 0 wraps the 8-bit timer, so it waits 256 frames.

**First update and re-aiming (`MSWM`).** X velocity is set to ±`$A10C` toward the ship: 22, 30, 32 and 34 units per frame for waves 1-4 (0.7-1.06 pixels per frame). It rises by 8 every 10 s, up to 96 (3 pixels per frame).

**Loop (`MSWLP`, every 3 frames).**
1. **Toward the ship's line.** The swarmer's acceleration is added to its Y velocity toward the ship's line. The result is clamped to ±512 (±2 lines per frame).
2. **Damping.** The Y velocity is reduced by about 1/64 of itself.
3. **Jitter.** A random −16 to +15 is added.
4. **Overshoot.** If the swarmer is more than 4800 units (150 pixels, half a screen width) from the ship horizontally, it runs `MSWM` again and turns back toward the ship.

The effect is a weaving pass: the swarmer flies past the ship, carries on until it is half a screen beyond, then turns and comes back.

**Bombs (`SWBMB`).**
- **When.** Each loop iteration counts the shot timer down. At zero:
  - if the swarmer is flying toward the ship, it fires;
  - if it is flying away, it doesn't fire.

  Either way the timer reloads with R(`$A10D`). That is usually 13-26 iterations, 39-78 frames (0.65-1.3 s), on waves 1-4. `$A10D` drops by 2 every 10 s and by 1 each wave, down to 10.
- **Aim.** The bomb uses the shot object at `$E3F3`, with the same limits as `SHOOT`, but its own aim with no random spread:
  - X velocity = 8 × the swarmer's X velocity, in 1/256 screen byte per frame, which is twice the swarmer's own horizontal speed;
  - Y velocity = 8 × (ship line − swarmer line), in 1/256 line per frame, so it reaches the ship's line after 32 frames.
- **Lifetime.** Like other shots, 160 frames.

## Summary

| Enemy | Spawn | Update interval | Speed (wave 1) | Fires | Score |
| --- | --- | --- | --- | --- | --- |
| Lander | Batches of 5, random X anywhere, line 44 | 6 frames (1 while approaching) | 0.7 px/frame horizontally at most, 0.44 lines/frame vertically | `SHOOT`, every 228-450 frames while roaming | 150 |
| Mutant | Converted lander, or random X away from the view | 3 frames | 0.38 px/frame horizontally, 0.38 lines/frame vertically, plus a 1-line hop | `SHOOT`, every 66-129 frames while on screen | 150 |
| Baiter | On screen, on the wave timer (53 s on wave 1, shorter later) | 6 frames | Ship velocity + 2 px/frame | `SHOOT`, every 48-96 frames | 200 |
| Bomber | Squads of up to 3, half the world from the ship | about 1 frame in 4 per bomber | 1 px/frame | Stationary bombs, 1 in 8 updates while on screen | 250 |
| Pod | All at once, world X pixels 128-639 | None | Up to 1 px/frame, 0.125-0.25 lines/frame | No | 1000 |
| Swarmer | 1-7 from a destroyed pod | 3 frames | 0.7 px/frame, up to 2 lines/frame | Bombs toward the ship's line, every 39-78 frames, only while heading toward the ship | 150 |
