# Lockpicking

Hold a **lockpick** and right-click a locked chest to start lockpicking. The plugin ships three minigame modes; difficulty is determined by the lock level, with sound feedback and several rendering/control options.

## The three modes

### moving-bar (moving cursor)

A cursor automatically moves back and forth along a progress bar (or is controlled with A/D in riding mode); the player must **click** while the cursor is inside the **red unsolved zone**.

- Cursor inside the zone when clicked → success
- Cursor outside the zone when clicked → failure

### rhythm-bar (rhythm bar)

**Several hit points** are distributed randomly along the progress bar; the cursor passes over them one after another and each must be clicked in turn — hitting all of them means success.

- Hitting the current hit point → advance to the next one
- Clicking outside a hit point (misclick) → failure
- The cursor passes a hit point without a click (miss) → failure

### tumbler-bar (tumbler)

A two-mechanism mode: **A/D adjusts mechanism A** (step interval `move-interval`) and **W turns mechanism B**. Only while A is in the **unlockable state** can B be turned to its final state, which means success.

- Turning B while A is misaligned: B reaches its reachable limit → failure animation, and after `max-attempts` accumulated failures lockpicking fails
- Releasing W cancels that attempt, A resets and can be adjusted again

> All three modes support `oscillate` (automatic back-and-forth / riding mode) and `render-mode` (ASCII character bar / bitmap, the latter requires the resource pack).

## Difficulty levels

A lock item's `level` determines the lockpicking difficulty and maps to `gamelevel/locklevel.yml`:

```yaml
# Level 0 is the easiest, level 9 the hardest; undefined levels use the "nearest fallback" rule to pick the closest available level
0:  # default moving bar: wide hit zone, slow
  game-type: moving-bar
  bar-length: 15
  unhit-length: 3
  move-interval: 10
...
8:  # tumbler (ascii)
  game-type: tumbler-bar
  a-states: 5
  ...
9:  # tumbler-bitmap (requires the resource pack)
  game-type: tumbler-bar
  render-mode: bitmap
  ...
```

Default level layout (each level is a "mode × rendering × control" combination; test with `/chesttheft debug minigame <level>`):

| Level | Mode | Characteristics |
| --- | --- | --- |
| 0 | moving-bar (oscillating ascii) | Default baseline: wide hit zone, slow, no resource pack needed |
| 1 | moving-bar (oscillating bitmap) | Bitmap rendering, resource pack needed |
| 2 | moving-bar (riding ascii) | A/D controls the cursor manually, no resource pack needed |
| 3 | moving-bar (riding bitmap) | A/D manual control + bitmap, resource pack needed |
| 4 | rhythm-bar (oscillating ascii) | 3 hit points to hit in order |
| 5 | rhythm-bar (oscillating bitmap) | Bitmap + 4 hit points, resource pack needed |
| 6 | rhythm-bar (riding ascii) | A/D controls the cursor manually |
| 7 | rhythm-bar (riding bitmap) | A/D manual control + bitmap, resource pack needed |
| 8 | tumbler-bar (ascii) | Tumbler: adjust A, turn B |
| 9 | tumbler-bar (bitmap) | Tumbler bitmap, resource pack needed |

The **lockpick level** lowers the actual difficulty: `effective difficulty = lock level − lockpick level` (never below 0).

**Unconfigured lock levels** fall back to the nearest one: the next lower available level → the next higher available level → the default configuration (level 0).

## Global unlock after success

After a successful lockpick the lock enters a **globally unlocked** state (no longer tied to the individual lockpicker); during the valid window **every player** can open it directly, and opening it reports "this lock has been picked open":

```yaml
game:
  access-duration: 60      # can be opened repeatedly within N seconds after success; 0 means no timed grant
  access-once-window: 60   # when access-duration is 0: a single opening chance that must be used within N seconds
```

- **Timed access** (`access-duration > 0`): within N seconds after success any player may open/close it repeatedly; it re-locks automatically when the window expires
- **Single opening** (`access-duration: 0`): after success there is one opening chance that must be used within `access-once-window` seconds; it re-locks after any player opens it for the first time
- A lock owner opening a picked lock with a key revokes the global unlock (the chest is re-locked)
- After a failed lockpick the player enters a `cooldown` of the configured seconds

## Interruption and timeout

| Condition | Behaviour |
| --- | --- |
| Timeout (`timeout` seconds) | Lockpicking fails |
| Taking damage (`interrupt-damage: true`) | Lockpicking is interrupted |
| Moving more than `interrupt-move-range` blocks | Lockpicking is interrupted |
| Sneaking | Lockpicking is cancelled voluntarily |

## Sound configuration

All minigame sounds are collected under `game.sounds` (a level configuration may override individual nodes):

```yaml
game:
  sounds:
    success:  { key: "minecraft:block.note_block.pling", source: "master", volume: 1.0, pitch: 1.5 }  # lockpick success
    fail:     { key: "minecraft:block.note_block.bass",  source: "master", volume: 1.0, pitch: 0.8 }  # lockpick failure
    move:     { key: "minecraft:block.note_block.hat",   source: "master", volume: 0.6, pitch: 1.2 }  # cursor movement (moving/rhythm)
    hit:      { key: "minecraft:block.note_block.pling", source: "master", volume: 0.8, pitch: 1.8 }  # hit zone / hit point
    a-move:   { key: "minecraft:block.note_block.hat",   source: "master", volume: 0.6, pitch: 1.0 }  # A turns (misaligned)
    a-unlock: { key: "minecraft:block.note_block.pling", source: "master", volume: 1.0, pitch: 2.0 }  # A reaches the unlockable state (special cue)
    b-move:   { key: "minecraft:block.note_block.snare", source: "master", volume: 0.7, pitch: 1.0 }  # B turns
```

Each sound supports `key` (`minecraft:namespace_path` or a Bukkit short name), `source` (sound category), `volume` and `pitch`; leaving `key` empty or deleting the node disables that sound.
