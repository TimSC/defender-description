# Defender levels, waves, humans and the world

This file describes how Defender (Red Label) runs its waves, how many enemies each wave has and when they arrive, how humans are placed and carried over, what "free space" is, and how the world, terrain and ship scrolling work. It was worked out from the main CPU code. Enemy behaviour is in [enemies.md](enemies.md), and this file uses the same units and notation. Addresses are hexadecimal, and `$xx` alone means RAM `$A0xx`.

## Units

| Quantity | Unit |
| --- | --- |
| Time | Frames of about 1/60 s. The wave director ticks every 15 frames (0.25 s). |
| World X | 1/32 pixel. 64 units make one screen byte (2 pixels). |
| Y | Scan lines. Lines increase downward, and the playfield is lines 42-240. |
| Velocities | X in world units per frame, Y in 1/256 line per frame. |
| Points | Binary-coded decimal score values. |

R(N) is the random helper at `$DD9E`. It returns 1 to N + 1, usually in the upper half of that range.

## The world

**Size.**
- **Width:** 65536 world units, which is 2048 pixels or 1024 screen bytes. Positions are 16-bit and wrap, so the planet is a loop.
- **Visible part:** the screen shows 9600 units (300 pixels) from the scroll position `$20`, about 1/6.8 of the world.
- **Height:** the playfield runs from line 42 to line 240. An object that moves past one edge reappears at the other.

**Where each turn starts.**
- The scroll position is reset to 0.
- The ship starts at world X 2048 units (pixel 64), on line 128, facing right with no velocity.

**Terrain.**
- **Source.** The terrain is the same in every game. Bank 7 builds it at the start of each turn (`$C262`, called from `$D977`) from a fixed 256-byte bit pattern at `$C350-$C44F`.
- **Building.** The builder starts at line 224 and writes one height per screen byte of world (64 units), filling the 1024-byte table at `$B300-$B6FF`. Between entries it reads two bits of the pattern, and each bit moves the height one line up or down. So the ground changes by −2, 0 or +2 lines per 2 pixels. The 2048 bits of the pattern cover the world exactly once.
- **Lookup.** `GETALT` (`$ED59`) returns the height under an object by indexing the table with X / 64.
- **Users.** Landers hold altitude from it, humans walk on it, and a falling human lands when it reaches it.

## Game, turn and wave flow

A **game** starts at `$D861`.
- Each player gets a data block: `$A1C2` for player 1 and a copy at `$A1FF` for player 2. Each player keeps a separate planet and wave.
- **Ships and smart bombs** both come from CMOS setting `$C485`, which is 3 in this repository's `nvram`.
- **Humans:** each player starts with 10 humans and wave 0.
- `GETWV` (`$DE7C`) then advances the player to wave 1.

A **turn** starts at `$D919`, after a death or at the start of a wave.
1. The terrain is rebuilt, the ship placed, and the scroll reset.
2. If the player has no humans left, the turn runs in free space (see below).
3. After 96 frames (1.6 s), `$DC1E` sets up the wave:
   1. **Humans.** Places the player's humans.
   2. **Tuning values.** Copies the player's saved tuning values to `$A0FB-$A111`, and clears the live enemy counts.
   3. **Swarmers in reserve** spawn in clusters of up to 6. Each cluster sits on lines 42-169, 1024-1536 pixels from the left edge of the view, which is the far side of the world.
   4. **Mutants in reserve** spawn away from the view.
   5. **Pods in reserve** all spawn.
   6. **Bombers in reserve** spawn in squads of up to 3.
4. The wave director `GEXEC` (`$DCD9`) then starts. It spawns the first lander batch at once.

A wave has **no time limit**. It ends when the director finds the following total is zero:
- landers alive plus landers in reserve;
- bombers, pods, mutants and swarmers alive;
- mutants in reserve.

Baiters don't count, so they never hold a wave open. At the end (`$DDEC`):
- The screen shows the wave number and a bonus: each surviving human scores 100 × min(wave, 5) points, so 100 on wave 1 and 500 from wave 5 on.
- `GETWV` then advances to the next wave (see Humans for the restore rule) and loads that wave's tuning values.
- After 128 frames the next turn starts.

When the **ship is destroyed**, `$DBB6` saves the turn into the player's block:
- **Enemies:** the landers, bombers, pods, mutants and swarmers still alive are added back to their reserves. They come back at the next turn: landers through the batches, the rest through the spawn steps above.
- **Baiters** are not saved.
- **Tuning values:** the current values are saved, including the within-wave changes so far. Dying doesn't reset the wave's increasing difficulty.
- **Humans:** the count is saved, but not their positions. The survivors are placed again at the next turn.

## Enemy quantities per wave

The counts come from rows 0-4 of the tuning table. Their between-wave change is 0, so the difficulty setting doesn't affect them, and every wave from 4 on repeats wave 4:

| Wave | Landers | Bombers | Pods | Swarmers at start | Mutants at start |
| --- | --- | --- | --- | --- | --- |
| 1 | 15 | 0 | 0 | 0 | 0 |
| 2 | 20 | 3 (one squad) | 1 | 0 | 0 |
| 3 | 20 | 4 (squads of 3 and 1) | 3 | 0 | 0 |
| 4 and later | 20 | 5 (squads of 3 and 2) | 4 | 0 | 0 |

**Enemies that come on top of these:**
- **Swarmers:** each destroyed pod releases R(6) swarmers, 1-7 and usually 4-7, with at most 20 alive.
- **Mutants:** landers become mutants by capturing a human, or by having no human left to target.
- **After a death:** the reserves also hold whatever was still alive when the ship was destroyed.
- **Baiters** are extra and unlimited, with at most 12 alive.

## Wave timing

The director runs every 15 frames (one tick).

**Lander batches.**
- **Size:** a batch is min(5, landers in reserve) landers.
- **When:** a batch spawns when the batch countdown runs out (row 5 of the tuning table), or straight away when no landers are alive.
- **Limit:** no batch spawns while 8 or more landers are alive, so up to 12 can be alive at once.

| Wave | Batch interval |
| --- | --- |
| 1 | 30 ticks (7.5 s) |
| 2 | 25 ticks (6.25 s) |
| 3 | 20 ticks (5 s) |
| 4 and later | 16 ticks (4 s) |

**Gradually harder during a wave.** Every 40 ticks (600 frames, 10 s) the director applies each tuning row's within-wave change. This speeds up landers, mutants and swarmers, shortens enemy shot delays and the baiter interval, and makes baiters steer more often (see the table below).

**Baiters.**
- **Timer.** The baiter timer starts at the baiter interval (row 20) and counts down once per tick.
- **Shorter near the end of a wave.** The timer is cut down when few enemies remain, counting every live and reserve enemy except baiters and the mutant reserve:
  - 8 or fewer: at most half the interval + 1;
  - 3 or fewer: at most a quarter of the interval + 1.
- **When it reaches zero,** a baiter appears on screen if fewer than 12 are alive, and the timer reloads. It reloads with the interval, or with R(interval / 4) once fewer than 4 enemies remain.
- **Effect:** a wave that drags on gets baiters at a steady rate, and they come much faster once the wave is nearly cleared.
- **The interval itself** falls by 12 ticks (3 s) every 10 s, down to 24 ticks (6 s). Leaving a few enemies alive therefore brings baiters within seconds.

| Wave (stored difficulty 5) | First baiter after |
| --- | --- |
| 1 | 192 ticks, 48 s |
| 2 | 176 ticks, 44 s |
| 3 | 144 ticks, 36 s |
| 4 | 128 ticks, 32 s |
| 5 | 124 ticks, 31 s |
| Each later wave | 4 ticks (1 s) less, down to 88 ticks (22 s) on wave 14 |

## Difficulty setting

Two CMOS settings control how far ahead each wave starts in the between-wave progression:
- **Difficulty** at `$C497`. This repository's `nvram` holds 5.
- **Difficulty ceiling** at `$C499`. The `nvram` holds 15.

**How it works.** When `GETWV` (`$DE7C`) loads a wave:
1. It takes the wave's base column of the table, with waves above 4 using the wave 4 column.
2. It applies every row's between-wave change n times:
   n = min(difficulty + max(wave − 4, 0), ceiling)
3. Each step is skipped for a row whose result would cross that row's maximum or minimum.

**Effect.**
- With difficulty 0, waves 1-4 play exactly as the table's base values, and later waves move one step further per wave.
- Each point of difficulty moves every wave one step further along the progression. The ceiling stops the progression: with the stored settings, from wave 14 on every wave plays the same.
- The setting changes speeds, shot rates and baiter timing, but not enemy counts, which have no between-wave change.

**The stored setting (5) already applies 5 steps on wave 1.** The numbers in [enemies.md](enemies.md) are the base values (difficulty 0). The resulting starting values, in the units of enemies.md:

| Wave | Steps | Lander X speed limit | Lander shot delay limit | Mutant X speed | Mutant Y speed (1/256 line per frame) | Mutant shot delay limit | Swarmer X speed | Swarmer shot delay limit | Bomber speed | Baiter interval (ticks) | Baiter shot delay limit | Baiter steering threshold |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | 32 | 64 | 32 | 128 | 32 | 32 | 20 | 32 | 192 | 10 | 200 |
| 2 | 5 | 40 | 48 | 48 | 254 | 24 | 40 | 20 | 40 | 176 | 8 | 180 |
| 3 | 5 | 48 | 32 | 56 | 288 | 20 | 42 | 20 | 44 | 144 | 7 | 160 |
| 4 | 5 | 56 | 32 | 60 | 304 | 18 | 44 | 20 | 48 | 128 | 5 | 160 |
| 5 | 6 | 58 | 30 | 64 | 310 | 16 | 46 | 19 | 48 | 124 | 4 | 152 |
| 8 | 9 | 64 | 24 | 76 | 328 | 10 | 52 | 16 | 48 | 112 | 3 | 128 |
| 11 | 12 | 70 | 18 | 88 | 346 | 8 | 58 | 13 | 48 | 100 | 3 | 104 |
| 14 and later | 15 | 76 | 16 | 96 | 364 | 8 | 64 | 10 | 48 | 88 | 3 | 80 |

Notes on reading the table:
- **Mutant Y speed** is a 16-bit pair whose bytes are adjusted separately, so the low byte wraps on its own. These are the resulting 16-bit values.
- **Lander vertical speed** has no between-wave change, so it stays at 112, 176, 256 and 256 (1/256 line per frame) for waves 1-4.
- **Within-wave changes** start from these values every 10 s.

## Humans

**How many.**
- Each player starts with 10 humans (`$A1CC`).
- The count carries over from wave to wave and through deaths: only humans that survive stay in the player's block.
- **Restoring.** When `GETWV` starts a new wave, it checks CMOS setting `$C49D`, which is 5 in the `nvram`. If the setting is non-zero and the wave number is a multiple of it, the count is set back to 10. With 5, humans are restored at the start of waves 5, 10, 15 and so on. A setting of 0 never restores them.

**Placement at the start of a turn (`$DBE1`, from `$DC1E`).** Each human gets an object placed on line 224, standing still. Its walking direction is random.
- **More than 7 humans:** the world is split into four quarters of 512 pixels. Each quarter gets n / 4 humans (rounded down), placed within the first 256 pixels of that quarter. The remainder are placed at random anywhere.
- **7 or fewer:** each is placed at random anywhere.

The humans go into the target list at `$A11A`, which landers search when choosing a target.

**Walking (`$ECC9`).**
- **Visits.** One process visits the target list one slot every 2 frames, cycling through 16 slots. Each human is therefore visited once every 32 frames (about 0.5 s).
- **Which humans move.** A human moves only while it is on screen, and only while it is standing. A carried or falling human has different collision handlers and is skipped.
- **On each visit:**
  1. **Turning.** With a chance of 9 in 256 (`$DF` ≤ 8) it turns around.
  2. **Height.** It moves 1 line toward its walking height: 4 lines below the terrain height when walking left, 15 lines below when walking right, and never below line 232.
  3. **Step.** It moves 32 units (1 pixel) in its direction and steps its 2-frame walking animation.
- **Speed:** about 1 pixel per 32 frames, about 2 pixels per second. Off-screen humans stand still.

**Being shot.** A human hit by the ship's laser dies, whether it is standing, carried or falling. The ship touching a standing human does nothing.

**Falling (`AFALL`, `$F216`).** A human falls when the lander carrying it is shot.
- **Motion.** It starts with zero vertical speed. Every 4 frames its speed grows by 8/256 line per frame, up to just under 3 lines per frame.
- **Landing.** It lands when it reaches the terrain height:
  - at 224/256 line per frame or less, it survives, scores 250 points, and walks again;
  - faster than that, it dies.
- **Safe height.** It reaches the 224/256 speed after 112 frames, by which point it has fallen about 50 lines. A human dropped less than about 50 lines above the ground survives, and one dropped higher dies.
- **Catching.** If the ship touches a falling or carried human, the ship catches it and scores 500 points.
  - Each frame the human is then kept 10 lines below the ship and 128 units (4 pixels) to its right.
  - When it touches the terrain it is set down and scores another 500 points.

**Death and the planet.** When a human dies, it is removed from the target list and the count `$FA` drops. When the last human dies (`$EDEA`):
- The planet explodes: the terrain display is cleared, and 16 rounds of explosion bursts and screen flashes follow.
- The game switches to free space.

## Free space

Free space is the state with no humans, marked by bit 1 of the game status `$BA`.

**When it starts.**
- When the last human dies.
- At the start of any turn in which the player has no humans left (`$DA3F`).

**How it differs from a normal wave.**
- **No ground.** The IRQ handler skips drawing the terrain (`$DF93`).
- **Every lander becomes a mutant.** A lander that needs a target finds none in `GTARG`, and at its next roaming update it turns into a mutant. Each new lander batch also spawns directly as mutants (`$EF9C` jumps to the mutant spawn at `$EF19`). A free-space wave is therefore all mutants, bombers, pods, swarmers and baiters.
- **No human bonus** at the end of the wave.

**How long it lasts.** Free space continues from wave to wave until the restore rule brings back 10 humans, which happens at the next multiple of 5 with the stored setting. The planet is then back from the start of that wave's first turn.

## Reverse lines

Reverse lines are two invisible vertical lines, fixed in the world, that some enemies will not follow the ship across. An enemy chasing the ship turns round when the ship crosses one, hence the name. The mutant's line and the swarmer's line are in different places, and no other enemy has one.

**Why they exist.** Mutants and swarmers decide which way to fly by comparing their world X with the ship's world X. Neither uses the difference between the two positions, which would handle the wrap correctly:
- **Mutant** (`$F163`): a signed comparison (`CMPY`, then `BGE`).
- **Swarmer** (`$EC1C`): an unsigned comparison (`CMPY`, then `BCC`).

Each comparison gives the wrong answer when the two positions are on either side of one fixed point in the world, the point where the comparison's ordering breaks. That point is the reverse line.

- **Mutant reverse line: world X 32768 (pixel 1024), half way around the planet from the start position.** A signed comparison treats 32768 and above as negative.
  - If the ship is just left of 32768 and a mutant just right of it, the comparison ranks the ship's X above the mutant's. The mutant therefore flies right, away from the ship.
  - The same happens the other way round.
  - So as soon as the ship crosses the line, every mutant chasing it from the other side turns round. It flies away and goes the long way round the world, so it never follows the ship across that line.
  - Its close-range dodging still works, because that part uses the difference between the positions.
- **Swarmer reverse line: world X 0 (pixel 0, the same point as 2048).** An unsigned comparison breaks where the world wraps. This is 64 pixels left of the ship's start position, at the left edge of the screen at the start of each turn.
  - A swarmer re-aims only when it is more than 150 pixels from the ship.
  - A swarmer close to the ship can still drift across the line. Once it is more than 150 pixels away and re-aims across the line, it heads away from the ship and must go round the world to come back.

**No other enemy has a reverse line.**
- Baiters subtract the positions and test the sign (`$EAFA`), so they follow the ship anywhere.
- Landers never steer toward the ship.
- A lander's final approach to a human compares positions with a signed test. It only starts once both are in the same 32-pixel band, and those bands never straddle pixel 1024, so the approach is never affected.
- Bombers and pods keep a fixed horizontal velocity.

**Where they are on screen.** At the start of each turn the view covers world pixels 0-300, so the swarmer line is at the left edge of the screen. The mutant line is on the opposite side of the planet. Both move with the landscape as it scrolls.

## The ship's screen position when reversing

The ship does not sit at a fixed place on screen. Each frame the player update (`$E263`) works out a target screen column:
- **Facing right:** column 32 (64 pixels from the left edge).
- **Facing left:** column 112 (224 pixels from the left edge).
- **Velocity term:** both targets also add the ship's X velocity / 8 columns, up to ±32 columns (±64 pixels). At full speed the ship sits back from the side it is flying toward: at pixel 128 when flying right and pixel 160 when flying left. This leaves more of the screen ahead of it. The velocity term is ignored while the ship is still moving opposite to the way it faces, just after a reverse.

**The reverse slide.** If the ship is more than one column from its target, it moves one column (2 pixels) per frame toward the target. At the same time the scroll position moves 64 units the other way. The ship's world position therefore doesn't change because of the slide: the view pans under it at 2 pixels per frame.
- After a reverse at rest, the ship slides from column 32 to column 112: 80 columns in 80 frames (1.3 s). During that time the whole landscape pans across.
- Within one column of the target, the ship moves straight to the target, with no scroll correction.

The ship's world X (`$CC`) is the scroll position plus its screen offset. Its speed is clamped to ±256 units per frame (8 pixels per frame), so crossing the 2048-pixel world takes at least 256 frames (4.3 s).
