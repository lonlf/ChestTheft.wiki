# External Plugin Items

ChestTheft can use **items registered by other plugins** directly. There are two entry points:

| Entry point | Configuration location | Field | Purpose |
| --- | --- | --- | --- |
| Items inside a loot chest | `items:` of a profile in `lootchest/*.yml` | `id: "<plugin>:<itemID>"` | Loot handed out by the chest |
| Base of a special item | Item definitions under `items/` | `material: "<plugin>:<itemID>"` | The **base** of a key / lock / lockpick |

Both go through the same resolution implementation (`CrossPluginItemUtil`) and use identical prefix syntax.

## Supported plugins and prefixes

| Plugin | Format | Notes |
| --- | --- | --- |
| ItemsAdder | `ItemsAdder:<itemID>` | e.g. `ItemsAdder:ruby` |
| NeigeItems | `NeigeItems:<itemID>` | |
| MMOItems | `MMOItems:<type>:<itemID>` | Three parts; write the type exactly as MMOItems does (usually uppercase, e.g. `SWORD`) |
| MythicMobs | `MythicMobs:<itemID>` | |
| Nexo | `Nexo:<itemID>` | |
| Oraxen | `Oraxen:<itemID>` | |
| CraftEngine | `CraftEngine:<namespace>:<itemName>` | e.g. `CraftEngine:craftengine:topaz`; when only the item name is given (`CraftEngine:topaz`) the plugin matches it by name among the loaded items and prints the full ID |

- Prefixes are **case-insensitive** (`itemsadder:ruby` works too)
- All external plugins are **soft dependencies**: when not installed the matching feature is disabled automatically and plugin startup is unaffected
- Field difference: loot chests use `id:`, item definitions under `items/` use `material:` (which takes either a vanilla material name or an external plugin item ID — both in the same field); a loot chest `id:` is only treated as an external item when it carries one of the **prefixes above**, otherwise it is looked up as an item ID in this plugin's `items/`

## 1. Using them in loot chests

```yaml
# plugins/ChestTheft/lootchest/lootchest.yml
default:
  items:
    - id: "ItemsAdder:ruby"                  # external plugin item
      amount: 3
    - id: "MMOItems:SWORD:legendary_sword"   # MMOItems three-part form
      amount: 1
      name: "&cLegendary Sword"              # optional override
      lore:
        - "&7A rare drop from a loot chest"
    - id: "Oraxen:mythril_ingot"
      amount: 5
```

Optional fields: `amount` (count, default 1), `chance` (generation probability 0~1, default 1), `name`, `lore`, `customModelData`.
See "Loot Chests" for details.

## 2. Using them as the base of a key / lock / lockpick

The syntax matches loot chests: write **`material`** as `pluginPrefix:itemID` (no extra field needed).

```yaml
# plugins/ChestTheft/items/key/key.yml
key002:
  type: key
  material: "ItemsAdder:ruby"   # external plugin item; writing a vanilla material name (e.g. GOLD_NUGGET) works as before
  name: "Ruby Key"              # optional: the external item's original name is kept when omitted
  lore:                         # optional
    - "Forged from ruby, opens the matching lock"
```

```yaml
# plugins/ChestTheft/items/lock/lock.yml
lock002:
  type: lock
  material: "MMOItems:SWORD:legendary_sword"
  level: 3                  # lockpicking difficulty level (gamelevel/locklevel.yml)
  give-key: key002          # gives this key automatically when locking completes (built from key002's base too)

# plugins/ChestTheft/items/picker.yml
picker002:
  type: picker
  material: "Oraxen:lockpick"
  level: 1                  # effective difficulty = lock level − lockpick level
```

Rules:

- `material` is only handled as an external plugin item when it matches a **known plugin prefix**, otherwise it is resolved as a vanilla material name (the `Material` enum)
- If the external item cannot be resolved (plugin not installed / wrong ID) it falls back to that type's default material (key `GOLD_NUGGET`, lock `IRON_INGOT`, lockpick `FISHING_ROD`) and logs a warning
- The item keeps the external plugin item's **model, texture and NBT** while also receiving this plugin's tags (PDC)
- Pairing, opening, lock removal, lockpicking, `/ct check` and the particle/glow hints therefore behave **exactly** as with normal items
- The affected outputs use the external item as well: `/ct give`, a lock's automatic `give-key` handout, and the output of the paired-key **breakdown recipe**
- Lock items are persisted with `ItemStack` NBT serialization, so the NBT of external plugin items survives restarts (it is still the original item afterwards)

## Resolution failures and fallback behaviour

| Scenario | Behaviour |
| --- | --- |
| External plugin not installed / misspelled ID (loot chest) | That entry is **skipped** and does not affect the other items in the profile; the console stays silent (no error) |
| External plugin not installed / misspelled ID (special item base) | **Falls back** to `material` (or that type's default material when unset); the item stays usable and a `logItemExternalUnresolved` warning is printed |
| ID missing its namespace (plugins with namespaced IDs such as CraftEngine) | Matches by item name among the loaded items, prints a `logItemExternalNamespaceGuessed` notice with the full ID; fixing the configuration as suggested is recommended |
| Validation on reload | Every external base that cannot be resolved prints a `logItemExternalUnresolved` warning (item ID / base ID / fallback material) |
| External plugin API differs from what is expected (a method is missing after an upgrade/downgrade) | The exception is caught and degraded to a "resolution failure" with a single `logItemExternalApiError` warning; it **never makes a command or event throw** |
| Resolution timing | The external plugin is queried in real time whenever an item is built; nothing is cached at startup, so an external plugin enabled later can be picked up with `/ct reload` |

> **Version note**: every external plugin is called against its **public API at compile time** (versions are those of the
> dependencies used when this plugin was built, see the project `pom.xml`), so the plugin versions installed on the
> server should stay on the same API line as `plugin.yml` / `pom.xml`. If the runtime API does not match (for example a
> method was renamed or removed), the plugin catches the exception and degrades to a "resolution failure" (loot chests
> skip that item, special items fall back to the fallback material) while printing one `logItemExternalApiError`
> warning — it **never makes a command or event throw**.

## Configuration fields and appearance

- Omitting `name` / `lore` / `customModelData`: the external plugin item's display is **fully preserved**
- Specifying them overrides the matching content; **overriding `customModelData` may break model detection in ItemsAdder / Oraxen / Nexo and similar plugins, so avoid it unless necessary**
- The count (`amount`) is set by this plugin, and the count argument of `/ct give` applies as well

## Commands and diagnostics

- `/ct check` (run while holding an item): shows the item ID, type, **base** (unconfigured / resolved full ID / material fallen back to after a failed resolution) and key pairing information — the fastest way to debug "the item's material/appearance looks wrong"
- `/ct reload`: re-resolves every item definition (including external base availability validation and warnings) and rebuilds the key breakdown recipes

## Reloading

Running `/ct reload` will:

1. Re-resolve every definition under `items/` (including external base availability validation and warnings)
2. **Rebuild the key breakdown recipes** from the latest definitions (the external base's material is included as a recipe material)

If the external plugin was enabled/reloaded after ChestTheft, one `/ct reload` is enough — no server restart required.

## FAQ

| Symptom | Cause / solution |
| --- | --- |
| The configured item is missing from the loot chest | The external plugin is not installed, the ID is misspelled, or the MMOItems type is wrong (that entry is skipped silently); compare against a plain-material item to narrow it down |
| A key/lock turned into a plain-material item | The external base failed to resolve (see the `logItemExternalUnresolved` warning in the console) and it fell back to the fallback material. Item IDs of plugins such as CraftEngine **must carry the namespace** (e.g. `CraftEngine:craftengine:topaz`); when only the item name is given the plugin matches by name and prints the full ID |
| A paired key cannot be restored to an unpaired key in a crafting table | Early versions matched by recipe **material**, and the base material of external items might not be in that set; this is now judged by grid contents. If there is still no result, run `/ct reload` and check the base warnings in the console |
| A broken item model | `customModelData` in the item definition overrode the external plugin's model data; delete that field |
| `logItemExternalApiError` appears in the console | The external plugin API does not match what is expected (incompatible version). The item has been degraded as a "resolution failure"; report that log to the author, or switch to the fallback material described above |
| External items that need player context display incorrectly | This plugin builds items **without a player** (the loot chest opener, the locker and other contexts are unavailable), so external items with player variables resolve to their default values |

## Related documentation

- Items and Interaction — `items/` item definitions and interaction behaviour
- Loot Chests — loot chest profile configuration
- Configuration — every option in `config.yml`
- Commands and Permissions — `/ct give`, `/ct setitem`, `/ct reload` and other commands
