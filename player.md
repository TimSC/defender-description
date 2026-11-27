# Defender player ship, controls and weapons

This file describes how the player's ship in Defender (Red Label) moves, accelerates and turns, and how the laser, smart bomb and hyperspace work. It was worked out from the main CPU code. It uses the units of [enemies.md](enemies.md) and [levels.md](levels.md). Addresses are hexadecimal, and `$xx` alone means RAM `$A0xx`.

## Units

| Quantity | Unit |
| --- | --- |
| Time | Frames of about 1/60 s |
| World X | 1/32 pixel. 64 units make one screen byte (2 pixels). |
| Screen column | One screen byte, which is 2 pixels |
| Y | Scan lines. Lines increase downward, and the playfield is lines 42-240. |
| Ship X velocity | 24 bits at `$C7-$C9`. `$C7:$C8` is world units per frame, and `$C9` is a fraction. |
| Ship Y velocity | `$CA`, in 1/256 line per frame |

## Controls

The interrupt handler reads the controls once per frame (`$D5CB`):

| Control | Input bit | Action |
| --- | --- | --- |
| Fire | `$CC04` bit 0 | Starts a laser beam (`$E591`) |
| Thrust | `$CC04` bit 1 | Read every frame by the movement code, and plays the thrust sound |
| Smart Bomb | `$CC04` bit 2 | Smart bomb (`$E8C1`) |
| Hyperspace | `$CC04` bit 3 | Hyperspace (`$E91F`) |
| 2 Player Start | `$CC04` bit 4 | `$D84E` |
| 1 Player Start | `$CC04` bit 5 | `$D839` |
| Reverse | `$CC04` bit 6 | Reverse (`$E897`) |
| Down | `$CC04` bit 7 | Read every frame by the movement code |
| Up | `$CC06` bit 0 | Read every frame by the movement code |

**Movement controls.** Thrust, up and down are levels: holding the button keeps the action going.

**Button presses.** Fire, smart bomb, hyperspace, reverse and the start buttons act on presses.
- **What counts as a press.** A press is a bit that is set in this frame's sample but was clear in both of the two previous samples. The button must therefore be released for at least two frames before it can fire again, so the fastest repeat is one press every 3 frames. Holding a button does not repeat it.
- **Dispatch.** Each press looks up a four-byte record in the table at `$F886`: a handler address, a process type, and a mask of game states (bits of `$BA`) that block it. Up to two presses per frame are queued. The main loop starts each one as a new process, unless the current game state blocks it.

## Horizontal movement and thrust

The player update (`$E263`) runs once per frame from the interrupt handler:
1. **Drag.** The 16-bit velocity V is reduced by V / 64 every frame.
2. **Thrust.** While thrust is held, the thrust value `$BD` is added: ±768/256 = ±3 world units per frame, every frame. The sign gives the facing direction.
3. **Clamp.** The velocity is limited to ±256 units per frame (8 pixels per frame).
4. **Scroll.** The velocity is added to the scroll position `$20`. The ship's world X (`$CC`) is the scroll position plus the ship's screen offset.

**What this gives.**

| Quantity | Value |
| --- | --- |
| Acceleration | 3 units per frame per frame, about 0.094 pixels per frame per frame, or 340 pixels/s² |
| Top speed with thrust held | 192 units per frame (6 pixels per frame, 360 pixels/s), where thrust and drag balance. The ±256 limit is never reached by thrust alone. |
| Time to 63% of top speed (from rest) | 64 frames (about 1.07 s) |
| Time to 95% of top speed (from rest) | About 192 frames (3.2 s) |
| Coasting | With thrust released, speed falls by 1/64 per frame, halving about every 44 frames (0.74 s) |
| Distance coasting from top speed | About 64 × 192 = 12288 units (384 pixels) |
| Crossing the world | At top speed, the 2048-pixel world takes about 341 frames (5.7 s) |

**Where the ship sits on screen.** The ship moves within the screen as well as the view scrolling:
- Facing right, it rests at column 32 (64 pixels from the left edge). Facing left, it rests at column 112 (224 pixels).
- Both positions are shifted by velocity / 8 columns, so at speed the ship drops back to leave more room ahead.
- When the resting position changes by more than one column, the ship glides there at one column (2 pixels) per frame, and the view pans the other way to keep its world position unchanged.

[levels.md](levels.md) describes this in more detail.

## Turning (Reverse)

**What a reverse changes.** A reverse press (`$E897`) sets the new thrust value `$BB` to minus the current one. The ship-drawing code copies it into `$BD` on the next frame. This flips the ship's picture (`$F9C1` facing right, `$F9CB` facing left) and the thrust direction at once.
- **Velocity is unchanged.** The ship keeps drifting the old way until drag and the reversed thrust slow it and push it back. From top speed, with thrust held, the speed falls through zero after about 44 frames (0.74 s).
- **On screen,** the ship glides from one side to the other, which takes up to 80 frames (1.3 s) at low speed.

**One flip per press.** While Reverse is held, the reverse process polls it every 2 frames and ignores further presses. After it is released, it waits 5 more frames before allowing another reverse.

## Vertical movement

The same player update handles up and down (`$E327`):
- **Pressing.** When Up or Down is first pressed, or the direction changes, the ship moves at once at 1 line per frame (Y velocity ±256).
- **Holding.** While held, the speed grows by 8/256 line per frame each frame, up to 2 lines per frame. It reaches that after 32 frames (0.53 s).
- **Releasing.** With neither held, the Y velocity is set to zero, and the ship stops at once.
- **Limits.** The ship doesn't move up while it is at line 43 or above, or down while it is at line 238 or below.

There is no vertical drag and no vertical inertia.

## Laser (Fire)

**When it fires.** Each press of Fire (`$E591`) starts a beam if fewer than 4 beams exist (`$B5`), and plays the laser sound.

**Where it starts.** The beam is drawn directly into video memory on one screen line, 4 lines below the ship's screen position:
- facing right: 7 columns right of the ship's screen position;
- facing left: at the ship's own column.

**Each frame, the beam process:**
1. extends the beam's head by 4 columns (8 pixels) toward the screen edge, with a bright cap byte at the tip;
2. paints the 3 columns behind the head with colours that cycle through a random table (`$A142`, rebuilt at `$E69F`), which gives the flickering trail;
3. erases the oldest column at the beam's tail. The tail moves 1 column per frame, so the beam grows as it goes.

**Hit test.**
- **Area tested.** Each frame the beam tests the 6 columns behind its head, on its line, against every object on screen (`$E6BA`). The test uses each object's picture for a pixel-accurate check.
- **On a hit,** the object's collision handler runs with `$DE` = 0. That means "hit by the laser", so the enemy is destroyed and scores, and a human dies.
- **The beam then ends:** it is erased and the beam count drops. One beam hits at most one object.

**Range and timing.**
- **Range:** the beam goes no further than the screen edge: column `$98` (pixel 304) facing right, or column 5 facing left.
- **Duration:** from the ship to the far edge takes about 37 frames (0.6 s) for 150 columns.
- **Fixed on screen:** the beam does not scroll with the world. It stays on the screen line where it was fired, even if the ship then moves.

**Limits.** At most 4 beams can exist at once, and a new press is needed every 3 frames at the fastest.

## Smart bomb

**When it works.** A smart bomb press (`$E8C1`) does nothing while a smart bomb is already in progress (`$9A`), or when the player has none left (player data `$A1CB`).

**What it does:**
1. Uses one bomb, updates the display, and plays the smart bomb sound.
2. Runs the collision handler of every object that is on screen and killable, with `$DE` = 0, just as the laser does.
   - **On screen** means the object has a non-zero screen position. **Killable** means its type byte (`X+$14`) is below 2.
   - Every enemy is killable, so landers, mutants, baiters, bombers, pods and swarmers on screen are all destroyed and score normally.
   - Humans and score markers have type values of 16 or more, so they survive.
   - Off-screen enemies are untouched.
3. Flashes the screen 4 times, toggling the flash once every 2 frames.
4. Waits, polling every 10 frames, until Smart Bomb is released. After a further 10 frames, another smart bomb can be used.

**Two side effects:**
- **Enemy shots and bombs survive.** They are in a separate list (`$6D`), so a smart bomb doesn't remove them.
- **A destroyed pod's swarmers survive the bomb.** The pod releases them during the bomb, but they are added to the front of the object list, behind the point the bomb has already passed.

## Hyperspace

**When it works.** Hyperspace (`$E91F`) works only when no game state bits other than free space are set. It can't be used during a death, between waves, or during another hyperspace.

**What happens:**
1. **Freeze.** The game state is frozen (`$BA` = `$77`) and the screen is cleared.
2. **Shots removed.** After 15 frames, every enemy shot and bomb is removed.
3. **New position.** The view jumps to a random scroll position (a random 16-bit value), which puts the ship anywhere in the world.
4. **New facing.** It is random:

   | Facing | Screen column | Thrust value |
   | --- | --- | --- |
   | Right | 32 | +768 |
   | Left | 112 | −768 |
5. **New height.** The ship is placed on a random line, (`$E0` / 2) + 42, which is lines 42-169.
6. **Velocities.** Both velocities are set to zero.
7. **Reappearing.** The ship materializes with the appear effect (`$FC60`) over 40 frames, and then the game resumes.
8. **Risk.** If the random byte `$E1` is above 192 (63 of 256 values, about 25%), the ship is destroyed as it arrives (`$DA46`).

**Total time:** about 55 frames (0.9 s) before the ship can move.

Enemies keep their positions through a hyperspace. Only the view and the ship move.

## Collisions and dying

**Ship collisions.** Every frame the main loop (`$E861`) tests the ship's picture against every object and every enemy shot, with the same pixel-accurate test as the laser and `$DE` = 1.
- **On a hit,** the object's collision handler runs, so most enemies are destroyed and score even when they hit the ship.
- **Humans react differently.** A standing human ignores contact. A carried or falling human is caught instead of killing the ship (see levels.md).
- **Otherwise the ship dies.** The death sequence (`$DA46`) starts and the game state is set.

**After a death:**
- The ship explodes and the turn is saved (see levels.md).
- The next turn begins with one fewer ship: ships are counted down at the start of each turn (`$D9A8`).
- The game is over when a turn ends with no ships left for any player.

## Ships, smart bombs and extra lives

**At the start of a game,** ships and smart bombs both come from CMOS setting `$C485`, which is 3 each in this repository's `nvram`.

**Extra ship and smart bomb.**
- Each time the score reaches the next bonus threshold, the score routine (`$D396`) adds one ship and one smart bomb. It then plays a sound and moves the threshold up by the bonus interval.
- The interval is CMOS setting `$C481`, 10000 points in the `nvram`. A setting of 0 gives no bonuses.
- Only one bonus is awarded per scoring event.
