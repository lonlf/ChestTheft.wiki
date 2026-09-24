# Commands and Permissions

## Commands

Main command: `/chesttheft`, alias `/ct`.

| Command | Description | Permission |
| --- | --- | --- |
| `/ct give <player> <itemID> [amount]` | Gives the player the specified amount of a special item (key/lock/picker) | `chesttheft.admin` |
| `/ct setitem <itemID>` | Turns the held item into the specified special item (keeping the material, handy for resource pack models) | `chesttheft.admin` |
| `/ct check` | Shows the held item's ID, type, base (external plugin item resolution state), paired lock position and credentials | `chesttheft.check` |
| `/ct lootchest <profileID>` | Generates a loot chest in front of the player | `chesttheft.admin` |
| `/ct debug minigame <level>` | Starts a minigame directly at the given level (debugging) | `chesttheft.admin` |
| `/ct debug sound <soundKey> [level]` | Plays one sound according to the sounds configuration of the given level (success/fail/move/hit/a-move/a-unlock/b-move; level defaults to 0) | `chesttheft.admin` |
| `/ct reload` | Reloads configuration, items, levels, triggers, loot chests and crafting recipes | `chesttheft.admin` |

The item ID of `/ct give` can be any ID defined in the `items/` directory, such as `key001`, `lock001`, `picker001`.

## Permission nodes

| Permission | Default | Description |
| --- | --- | --- |
| `chesttheft.admin` | op | Admin commands (give/setitem/reload/lootchest/debug) |
| `chesttheft.check` | op | Use `/ct check` to inspect item information (players with `chesttheft.admin` can use it as well; grant it separately if normal players should have it) |
| `chesttheft.protectionOwner` | op | Treated as the owner of any protected chest (bypasses the owner check) |
| `chesttheft.use` | true | Allows using the plugin (picking up / interacting) |

## Language files

Language files live in `plugins/ChestTheft/lang/` and support `zh_cn` (Simplified Chinese) and `en_gb` (English), switched through `language` in `config.yml`.

- Player messages: `success`, `fail`, `chestLocked`, `lockNotLockable`, `unlockSuccess`, `pairSuccess` and others
- Item lore: `loreType`, `lorePaired`, `typeKey` and others (injected through packets)
- Server logs: `logEnabled`, `logDbInit` and others

The **display channel** of each message (chat / action bar / title) is configured in the `message-format` section of `config.yml`.

## Database

SQLite is used by default (`plugins/ChestTheft/chesttheft.db`); MySQL can be selected instead (the `database` section).

Stored content:
- Lock records: position, lock item, locker UUID, lock credentials, level
- Key pairings: lock position ↔ number of paired keys
- Temporary opening grants: the timed/single-use grants from successful lockpicks (including temporary grant records of external protection plugins)
- Temporary grants left behind by a server crash are cleaned up automatically at startup
