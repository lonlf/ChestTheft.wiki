# Getting Started

This page covers installing the plugin, meeting the requirements, and walking through the full "lock → pair key → open → lockpick" flow.

## Requirements

| Item | Requirement |
| --- | --- |
| Server | Spigot / Paper 1.19+ |
| Java | 17+ |
| Packet library | PacketEvents (needed for entity and particle rendering and for riding mode) |
| Optional soft dependencies | MythicMobs, PlaceholderAPI, ItemsAdder, MMOItems, Nexo, Oraxen, CraftEngine, NeigeItems (keys/locks/lockpicks and loot chests can all reference items from these plugins, see "External Plugin Items"), Bolt, LWC, Residence, Dominion, GriefDefender, Towny, WorldGuard, NoBuildPlus (protection plugin compatibility) |

> All soft dependencies are **optional**: when the corresponding plugin is not installed the matching feature is disabled automatically and nothing else is affected.

## Installation

1. Put `ChestTheft-*.jar` into the server's `plugins/` directory
2. Restart the server; the plugin generates its data folder `plugins/ChestTheft/`:

```
plugins/ChestTheft/
├── config.yml            # main configuration
├── items/
│   ├── key/key.yml       # key item definitions
│   ├── lock/lock.yml     # lock item definitions
│   └── picker.yml        # lockpick item definitions
├── gamelevel/locklevel.yml  # lock level difficulty configuration
├── lootchest/lootchest.yml  # loot chest profiles
├── trigger/trigger.yml   # global triggers
├── lang/                 # language files (zh_cn / en_gb)
└── chesttheft.db         # SQLite database (default)
```

3. Run `/ct reload` with admin permission (op by default) to reload the configuration.

## Getting items

Default item IDs: `key001` (key), `lock001` (lock), `picker001` (lockpick).

```
/ct give <player> key001 1
/ct give <player> lock001 1
/ct give <player> picker001 1
```

You can also hold any item and run `/ct setitem <itemID>` to turn the held item into the corresponding special item (handy when using resource pack models).

If you want the item **itself** to be an item registered by another plugin (keeping its model and NBT), just write a plugin prefix such as `"ItemsAdder:ruby"` as the `material` in the `items/` definition — see "External Plugin Items".

## Basic gameplay flow

### 1. Locking

Hold a **lock item** and left-click an unlocked chest (the click event is cancelled, so the block is not broken; more interactive blocks can be added to `lock.lockable-blocks`).

- Success: the lock item is consumed and "locked successfully" is shown
- If the lock item has `give-key: key001` configured, a **matching key is given automatically** when locking completes

### 2. Key pairing

After locking, a key has to be paired before it can open the lock:

- Hold an **unpaired key** and use the interaction key (default **sneak + left click**, adjustable via `key.interaction-*`) on the chest
- Only the **player who locked it** can pair a key for that lock (disable this with `key.pair-enabled`)

### 3. Opening

Hold a **paired key** and right-click the chest to open it (holding the key is required by default; with `key.require-in-hand: false` having it anywhere in the inventory is enough).

- While holding a matching key near a chest, the chest shows **particle / glow** hints (`key.particle-enabled`, `key.glow-enabled`)
- When the player who locked it opens the chest with the key, temporary lockpicking access previously granted to other players is revoked (the chest is re-locked)

### 4. Removing the lock

Hold a **paired key** and use the interaction key (sneak + left click) twice in a row (the first one shows a confirmation prompt) to remove the lock, **returning the lock item** and reverting the key to unpaired.

- `key.unlock-enabled`: whether lock removal is enabled
- `key.unlock-by-holder`: whether players other than the locker may remove the lock (default false)

#### Resetting / re-pairing keys

- **Reset to an unpaired key**: put a **paired key** (several keys or slots of the same kind are allowed) in a crafting table to break it down into the same unpaired key (`recipe.key-crafting-unpair-enabled`); useful for recovering a mis-paired key. The check is based on grid contents rather than recipe materials, so keys using external plugin items work as well
- **Re-pair to another lock**: with `key.repair-enabled` enabled, a paired key (for example one paired to an old lock, or when the lock was replaced) can be re-paired to a new lock with **two interaction-key confirmations** (within 5 seconds)

### 5. Lockpicking (stealing from other players' chests)

Hold a **lockpick** and right-click a locked chest to start the lockpicking minigame:

- Success: you gain timed opening access (`game.access-duration`) or a single opening chance (`access-once-window`), and the success sound plays
- Failure: you enter cooldown (`game.cooldown`) and the failure sound plays
- The higher the lockpick level, the lower the difficulty you actually face (effective difficulty = lock level − lockpick level)

See "Lockpicking" for the minigame rules.

## FAQ

| Symptom | Cause / solution |
| --- | --- |
| Certain blocks cannot be locked | The block type is not in the `lock.lockable-blocks` list |
| The key says "only the locker can pair a key for this lock" | The pairing attempt came from someone other than the locker (`pairNotLocker`); the locker has to pair it |
| A protected chest cannot be locked / used | A protection plugin intercepted it (see "Protection Compatibility") |
| A message shows up in the wrong place | Adjust the display channel of that key (message/actionbar/title) in the `message-format` section |
