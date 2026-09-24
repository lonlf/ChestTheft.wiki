# Configuration

The main configuration file is `plugins/ChestTheft/config.yml`. **The configuration version (`config-version`) upgrades automatically**: when the template version is higher than the current one, restarting appends the missing new options to the end of the file, so nothing has to be added by hand.

> **Comment language of the configuration files**: on first start the default configuration is generated according to the detected system language — a Chinese system gets the `language: zh_cn` version with Chinese comments, any other system gets the `language: en_gb` version with English comments (the same applies to the default templates of `gamelevel/locklevel.yml` and `lootchest/lootchest.yml`). The comment language is fixed when the file is generated, so **switching `language` does not rewrite the comments**; if you need comments in the other language, delete the corresponding configuration files (`config.yml` and the generated defaults under `gamelevel/`, `lootchest/`) and restart — the plugin regenerates them in the current language.

## Basic settings

```yaml
config-version: 1          # configuration file version (do not edit by hand)
debug: false               # whether to output debug logs (for troubleshooting)
language: "en_gb"          # language: zh_cn / en_gb
```

## Protection plugin integration (protection)

```yaml
protection:
  picking-enabled: false   # whether chests protected by protection plugins may be lockpicked
  # Dominion asynchronous grant timeout (seconds): Dominion has no synchronous addMember API, so granting inside the event has to block while waiting for the database write
  # 1.0 = worst case 1 second of lag; 0 = no blocking (a timed-out grant is abandoned and rolled back; the player is blocked this time and can retry)
  dominion-sync-timeout: 1.0
```

- `false` (default): protected chests cannot be locked; if a chest already has a lock, an interaction by the protection owner removes the lock automatically and returns the lock item
- `true`: other players can open protected chests by lockpicking

See "Protection Compatibility".

## Database (database)

```yaml
database:
  type: sqlite             # sqlite / mysql
  # The following are MySQL connection parameters (effective when type: mysql)
  ip: localhost
  port: 3306
  database: minecraft
  user: root
  password: 123456
  usessl: false
  timezone: UTC            # MySQL timezone; values containing + such as GMT+8 must be written as GMT%2B8 (or just use Asia/Shanghai)
```

Database storage: lock records (position, lock item, locker, credentials), key pairings, temporary opening grants (from successful lockpicks), and cleanup of grants left behind by a server crash.

## Common minigame options (game)

```yaml
game:
  game-type: moving-bar    # default game mode
  timeout: 15              # timeout (seconds)
  cooldown: 3              # cooldown after lockpicking ends (seconds)
  access-duration: 60      # timed opening grant after success (seconds); 0 switches to a single opening
  access-once-window: 60   # window for the single opening (seconds); 0 = no time limit (still one chance only; the chest re-locks after the first opening)
  interrupt-damage: true   # whether taking damage interrupts lockpicking
  interrupt-move-range: 3.0  # moving beyond this distance (blocks) interrupts; 0 or a negative value disables it
  oscillate: true          # the cursor oscillates automatically; false is riding mode (A/D control)
  render-mode: ascii       # ascii character bar / bitmap (requires the resource pack)
  bar-length: 15           # total number of cells in the progress bar
  unhit-length: 3          # length of the unsolved zone
  move-interval: 10        # cursor movement interval (ticks)
  # --- rhythm-bar specific ---
  hit-count: 3             # number of hit points
  hit-length: 2            # length of each hit point (cells)
  hit-min-gap: 3           # minimum gap between hit points (cells)
  # --- tumbler-bar specific ---
  a-states: 4              # number of states of mechanism A
  initial-a: 0             # initial state of A after a failure reset
  unlock-a: 1              # the A state that allows unlocking
  b-states: 5              # number of states of mechanism B
  b-final: 4               # final state of B (reaching it means success; must be b-states-1, otherwise it is clamped with a warning)
  a-offset: 16             # horizontal position of the A icon (px)
  b-offset: 80             # horizontal position of the B icon (px)
  background-length: 4     # total background length (cells, bitmap mode only; in ascii mode the bar length covers the A/B positions automatically and no cells are rendered)
  max-attempts: 3          # maximum number of tumbler attempts
  tumbler-width: 3         # width of the mechanism A/B state image (cells)
```

> `move-interval` and `render-mode` are shared keys across game modes; the code default for the tumbler's `move-interval` is 6 (different from the shared default of 10 shown above).

## Sounds (game.sounds)

See "Lockpicking → Sound configuration".

## Bitmap rendering (font)

With `render-mode: bitmap` the resource pack font renders the progress bar and the tumbler; this covers font names, codepoints, slice sizes and similar parameters. **Do not change these unless you have a special need**; adding a tumbler state requires appending a codepoint in the matching `tumbler-chars` section and updating the state counts in locklevel.yml accordingly.

- `font.offset` / `font.bar`: resource pack font names
- `offset-chars` / `bar-chars` / `tumbler-chars`: codepoints of each glyph
- `bitmap`: slice size, render height, gap compensation and other calculation parameters (they must match the resource pack)
- `bitmap.horizontal-offset`: horizontal translation of the whole bitmap bar (pixels, positive = right, negative = left); it is a **purely server-side offset and takes effect on `/reload`**, without touching the resource pack
- Vertical position: cannot be adjusted through configuration — change the `ascent` of the provider in the resource pack's `bar.json` instead (increase to move down, decrease to move up; must be ≤ height)

## Lockable blocks (lock)

```yaml
lock:
  lockable-blocks:
    - CHEST
    - TRAPPED_CHEST
    - acacia_door
  owner-close-relock: true # after the lock has been picked open, the owner closing the chest re-locks it immediately
```

List of block types that may be locked (also used for break/explosion cleanup and for validating lock-removal targets). Invalid entries are logged and skipped at startup; when the list is empty it falls back to the default (chests and trapped chests).

- `owner-close-relock`: after a lock has been picked open, when **the player who locked it** closes the chest the global unlock is revoked immediately (the chest is re-locked) so that others can no longer open it through the lockpicking grant; with `false` the original unlock window (timed / single) is kept.

> Wooden doors (e.g. `OAK_DOOR`) form a single unit across both halves: once either half is locked the whole door counts as locked, the glow covers the entire door, and a click on either half is handled as locked; lockpicks work on doors as well.

## Keys (key)

```yaml
key:
  unlock-enabled: true       # enable lock removal with a key
  unlock-by-holder: false    # allow players other than the locker to remove the lock while holding a paired key
  pair-enabled: true         # enable key pairing
  repair-enabled: false      # allow a paired key to be re-paired to another lock (two interaction confirmations)
  interaction-action: LEFT   # interaction key action: LEFT / RIGHT
  interaction-sneak: true    # whether the interaction key requires sneaking
  require-in-hand: true      # whether opening a locked chest requires holding the key; false also works with the key in the inventory
  particle-enabled: true     # particle hints while holding a matching key
  particle-color: GOLD       # particle color (color name or #RRGGBB)
  particle-radius: 8.0       # particle effect radius (blocks)
  glow-enabled: true         # glow hints while holding a matching key
  glow-color: GOLD           # glow color
  glow-radius: 8.0           # glow effect radius (blocks)
```

- `repair-enabled`: when `true`, a paired key (for example one paired to an old lock, or when the lock was replaced) can be re-paired to another lock with **two interaction-key confirmations** (within 5 seconds, locker only); when `false` (default) a paired key cannot be paired again and reports that the key does not match.

## Crafting recipes (recipe)

```yaml
recipe:
  key-crafting-unpair-enabled: true # craft a paired key into an unpaired key
```

- `key-crafting-unpair-enabled`: when enabled, putting **paired keys of the same kind** (several keys or slots) in a crafting table breaks them down into an equal number of **unpaired keys of the same kind**, useful for recovering mis-paired keys; `false` disables the feature. The check is based on **grid contents** (every non-empty slot must hold a paired key of the same kind) rather than recipe material matching, so keys made of vanilla materials and keys using external plugin items (ItemsAdder / CraftEngine / Oraxen and so on) can all be broken down; mixing different kinds of keys is left untouched. `/ct reload` rebuilds the recipe.

## Loot chests (lootchest)

```yaml
lootchest:
  vanilla-drop: true         # whether mobs keep vanilla drops; when false the drops are put into a loot chest
  display-type: display      # display (display entity) / block (a real chest block)
  keep: true                 # keep the chest while loot remains (it disappears automatically once emptied)
  drop-remaining: false      # when keep is false, remaining items drop at the chest position (default false: destroyed)
  expire-time: 600           # expiry time when never opened (seconds); 0 = never
  expire-time-opened: 300    # expiry time after being opened (seconds); 0 = never
  interaction-range: 4.0     # interaction distance to the display entity (blocks)
  worlds:
    exclude: []              # worlds where no loot chests are generated
```

Profile configuration is described in "Loot Chests".

## Message display channels (message-format)

```yaml
message-format:
  pickingSuccess: title     # one of message / actionbar / title
  pickingFail: title
  ...
```

Controls the display channel of each message: `message` (chat) / `actionbar` (action bar) / `title` (title). The text itself is changed in the language files (see "Commands and Permissions").
