# Loot Chests

Loot chests store a mob's drops in an openable chest so players can search through the loot. Profiles are configured in `plugins/ChestTheft/lootchest/` (every yml is loaded; the top-level key is the profile ID).

## Basic concepts

- **Profile**: one loot configuration containing a title, material, item list, generation conditions and more
- **Matching**: when a mob dies, every profile's `drops` entries are checked and the first match applies; if nothing matches, vanilla drops are kept
- **Default profile** `default`: used as a fallback for other purposes (such as the `/ct lootchest` command)

## Profile structure

```yaml
default:
  title: "&8Loot Chest"      # chest GUI title (supports & color codes)
  display-material: CHEST    # block shown in display mode; in block mode it must be CHEST/TRAPPED_CHEST/BARREL
  include-drops: true        # whether the mob's natural drops are put into the chest
  chance: 1.0                # generation chance (0~1)
  level: -1                  # lockpicking level: -1 opens directly without lockpicking; >=0 requires lockpicking first
  open-effects:              # opening effects (optional)
    glow: "GOLD 6"           # glow color duration in ticks (display mode only)
    particles: "CLOUD 12"    # particle type count
    sound: "BLOCK_CHEST_OPEN 1.0 1.0"  # sound volume pitch
  items:                     # extra items inside the chest
    - material: GOLD_INGOT
      amount: 3
      chance: 1
    - id: key001             # references a special item from items/
      amount: 1
    - id: "MMOItems:SWORD:legendary_sword"  # external plugin item
      name: "&cLegendary Sword"  # optional display-name override
      lore:
        - "&7Rare drop"
  drops:                     # mob matching
    - zombie 0.01            # Bukkit entity type name (lowercase) and chance
    - "mythicmobs:example_mob 1"  # external plugin entity and chance
```

## Three ways to write an item

| Form | Description | Example |
| --- | --- | --- |
| `id` | References an item definition in the items/ folder | `id: key001` |
| `id` (external plugin prefix) | References an external plugin item | `id: "MMOItems:SWORD:legendary_sword"` |
| `material` | Uses a vanilla material directly | `material: DIAMOND` |

Optional fields: `amount` (count, default 1), `chance` (generation chance 0~1, default 1), `name` (display name), `lore`, `customModelData`.

## External plugin item formats

| Plugin | Format |
| --- | --- |
| ItemsAdder | `ItemsAdder:<itemID>` |
| NeigeItems | `NeigeItems:<itemID>` |
| MMOItems | `MMOItems:<type>:<itemID>` |
| MythicMobs | `MythicMobs:<itemID>` |
| Nexo | `Nexo:<itemID>` |
| Oraxen | `Oraxen:<itemID>` |
| CraftEngine | `CraftEngine:<itemID>` |

> Prefixes are case-insensitive; the list of supported plugins, how keys/locks/lockpicks use external items, and troubleshooting are all in "External Plugin Items".

## Mob matching and lockpicking level

- `drops` matches the first profile that hits (e.g. `zombie 0.01` means a zombie has a 1% chance to generate that profile's loot chest)
- The same mob can be configured in different profiles: priority follows file load order
- With `level` set to `>= 0`, opening the loot chest first requires completing the lockpicking minigame for that level (the difficulty comes from the matching level in `gamelevel/`, falling back level by level when unconfigured)

## Display and expiry

- `display-type: display` (default): renders the chest appearance with a display entity; `interaction-range` controls the interaction distance
- `display-type: block`: places a real chest block
- After being opened a chest expires according to `expire-time-opened`; an unopened one expires according to `expire-time`; it disappears immediately once emptied (with `keep: true` it is kept while loot remains)
- Worlds listed in `lootchest.worlds.exclude` do not generate loot chests
- With `vanilla-drop: false` mobs no longer drop items directly on death; a loot chest is generated instead

## Admin command

`/ct lootchest <profileID>` generates a loot chest using the given profile in front of the player (requires the `chesttheft.admin` permission).
