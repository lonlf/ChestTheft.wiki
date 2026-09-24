# Items and Interaction

ChestTheft has three kinds of special items: **key**, **lock** and **picker** (lockpick). Item definitions live in `plugins/ChestTheft/items/`; every yml file can define several items, keyed by **item ID**. Subfolders and multiple files are supported — all yml files are loaded.

## Common item fields

```yaml
<itemID>:
  type: key              # key / lock / picker (required)
  name: "Example Key"    # display name (optional)
  material: GOLD_NUGGET  # vanilla material (defaults per type); an external plugin item ID also works, see below
  customModelData: 13087 # custom model data, used with a resource pack (optional)
  lore:
    - "This is an example key"
  level: 1               # used by lock / picker only, see below
```

### Using another plugin's item as the base (put a plugin prefix in `material`)

Keys / locks / lockpicks can all use an **item registered by another plugin** as their base; the item keeps that plugin item's model, texture and NBT:

```yaml
key002:
  type: key
  material: "ItemsAdder:ruby"   # same prefix syntax as loot chests
  name: "Ruby Key"              # optional: overrides the display name (omit it to keep the external item's original name)
  lore:                         # optional: overrides the lore
    - "Forged from ruby"
```

| Plugin | Format |
| --- | --- |
| ItemsAdder | `ItemsAdder:<itemID>` |
| NeigeItems | `NeigeItems:<itemID>` |
| MMOItems | `MMOItems:<type>:<itemID>` (e.g. `MMOItems:SWORD:legendary_sword`) |
| MythicMobs | `MythicMobs:<itemID>` |
| Nexo | `Nexo:<itemID>` |
| Oraxen | `Oraxen:<itemID>` |
| CraftEngine | `CraftEngine:<namespace>:<itemName>` (e.g. `CraftEngine:default:topaz`; the namespace cannot be omitted) |

> The complete list of supported plugins, loot chest usage, resolution-failure fallback and troubleshooting are in "External Plugin Items".

Notes:

- `material` is only handled as an external plugin item when it carries one of the **prefixes in the table above**; otherwise it is resolved as a vanilla material name. Prefixes are case-insensitive
- On resolution failure (plugin not installed, misspelled ID) it falls back to the default material for that type and logs a warning (`logItemExternalUnresolved`), so keys/locks stay usable
- When `name` / `lore` / `customModelData` are omitted the external plugin item's appearance is preserved completely; specifying them overrides those fields, and **overriding `customModelData` may break the external plugin's model detection, so avoid it unless necessary**
- External plugin items also get this plugin's NBT tags, so pairing, opening and lockpicking behave exactly like normal items (`/ct check` verifies this and shows a "base" line)
- When the item base is an external plugin item, `/ct give`, a lock's automatic `give-key` handout and the output of the paired-key breakdown recipe (`recipe.key-crafting-unpair-enabled`) all use that external plugin item
- After changing an item base, running `/ct reload` rebuilds the key breakdown recipes; if the external plugin was enabled after this plugin, restart the server or run `/ct reload` once

### Lock-specific fields

```yaml
lock001:
  type: lock
  name: "Example Lock"
  material: IRON_INGOT
  level: 1                # lock level: uses the matching level in gamelevel/locklevel.yml when lockpicking
  give-key: key001        # key (ID) given and paired to this lock when locking completes
  triggers:
    example_trigger_ref:  # references a global trigger (trigger/ directory)
      - example_success
    trigger2:             # or an inline trigger definition
      type: fail
      actions:
        msg:
          type: message
          value: "&cThe lock does not budge..."
```

- `level`: lockpicking difficulty level, matching a level key in `gamelevel/locklevel.yml`
- `give-key`: automatically pairs the key with the given ID to this lock and gives it to the locker
- `triggers`: triggers carried by this lock, see "Triggers"

### Lockpick-specific fields

```yaml
picker001:
  type: picker
  name: "Example Lockpick"
  material: FISHING_ROD
  level: 1               # lockpick level: effective difficulty = lock level - lockpick level (never below 0)
```

## Interaction keys

Key pairing and lock removal use the **interaction key**, by default **sneak + left click** (`key.interaction-action: LEFT` + `key.interaction-sneak: true`):

| Action | Key | Condition |
| --- | --- | --- |
| Lock | Left click | Holding a lock item, the target is an unlocked block (inside `lock.lockable-blocks`; the click event is cancelled so the block is not broken) |
| Pair key | Interaction key | The key is unpaired and the player is the locker (`key.pair-enabled`) |
| Remove lock | Interaction key (two confirmations in a row) | The key is paired (`key.unlock-enabled`; non-lockers additionally need `key.unlock-by-holder: true`) |
| Re-pair | Interaction key (two confirmations in a row) | The key is paired + `key.repair-enabled` (e.g. it was paired to an old lock, or the lock was replaced) |
| Open chest | Right click | The key is paired (`key.require-in-hand` controls whether it must be held) |
| Lockpick | Right click | Holding a lockpick, the target is a locked block |

## Key mechanics

Keys record the **paired lock's position and credentials** in item NBT (persistent data container):

- A paired key can only open **the one lock it is paired to** (other keys of the same kind do not work)
- If the lock was removed/replaced, the old key reports "the key is no longer valid, the lock was replaced"; with `key.repair-enabled` it can be re-paired after two confirmations
- A paired key can be broken down in a crafting table into the **same unpaired key** (`recipe.key-crafting-unpair-enabled`) to recover a mis-paired key; several keys or slots can be placed at once and the output is returned by count (the check is based on grid contents rather than recipe materials, so keys using external plugin items can be broken down too)
- When the locker opens the chest with the key, access granted to others through lockpicking is revoked (the chest is re-locked)
- When the locker closes a picked-open chest it is re-locked immediately (`lock.owner-close-relock`)

## Chest hints

While holding a matching key (`key.particle-enabled` / `key.glow-enabled`), nearby chests show particles and a glow:

```yaml
key:
  particle-enabled: true    # enable particle hints
  particle-color: GOLD      # particle color (color name or #RRGGBB)
  particle-radius: 8.0      # effect radius (blocks)
  glow-enabled: true        # enable glow hints
  glow-color: GOLD          # glow color
  glow-radius: 8.0
```

The glow is rendered by the server sending packets to the player (BlockDisplay entities); no client mod is needed.
