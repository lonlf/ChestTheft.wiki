# Protection Compatibility

ChestTheft works together with mainstream protection plugins: **chests protected by a protection plugin cannot be locked and cannot be lockpicked by default**; once lockpicking is enabled (`protection.picking-enabled: true`) stealing from protected chests is allowed, and the player is **granted temporary access** while lockpicking so that the protection plugin does not intercept the opening and send a "no permission" message.

## Supported plugins

| Plugin | Integration |
| --- | --- |
| Bolt | Block-level access check; temporary grants written to access; NOSPAM handled |
| LWC | Temporarily removes/restores protection permissions |
| Residence | `container` flag; temporary grants; locks are removed and returned automatically when a residence is created |
| Dominion | Member + flags (CHEST/CONTAINER auto-detected); asynchronous temporary grants |
| GriefDefender | CONTAINER trust; locks are removed automatically when a claim is created |
| Towny | Town plot SWITCH override; **wilderness is intercepted through the `towny.wild.switch.<material>` permission node**, and the matching permission is granted temporarily while lockpicking |
| WorldGuard | Temporarily adds the player to the region members |
| NoBuildPlus | World-level flag; temporary bypass permission attachment |

Integrations for plugins that are not installed are disabled automatically and do not affect each other.

## Behaviour overview

| Scenario | `picking-enabled: false` (default) | `picking-enabled: true` |
| --- | --- | --- |
| Locking a protected chest | Forbidden ("protected by another plugin, cannot lock") | Forbidden |
| Lockpicking a protected chest | Forbidden | Allowed (enters the lockpicking minigame) |
| Opening the chest after a successful lockpick | — | Globally unlocked, **every player** can open it directly ("this lock has been picked open"); it re-locks automatically when the window expires |
| The protection owner interacting with a chest that has a lock | The lock is removed automatically and the lock item returned ("protected by another plugin, the lock has been removed") | Same |

## Interaction details with protection plugins

- **Priority**: ChestTheft handles interactions at `LOWEST` priority, before the protection plugin's checks run; when the open action fires `ChestOpenEvent` the instant grant is completed and the protection plugin's check then passes
- **Instant grant model inside the event**: grant first, decide after — before opening, leftover old grants are revoked and the decision is made again, avoiding the "cannot open the first time, works the second time" problem; the grant window is zero and does not rely on close-container/quit events
- **Revoking grants**: **everything is revoked together on the next tick** after the open action completes (`scheduleRevoke`); grants left behind by a crash are cleaned up from the database records (persistent adapters store them in `temp_grants`, attachment-based ones do not)
- **Successful lockpick = global unlock**: a picked lock can be opened by every player during the valid window (it is no longer tied to the individual lockpicker), and the lock owner opening it with a key can revoke that
- **Protection owner**: players with the `chesttheft.protectionOwner` permission (op by default) are treated as the owner of any protected chest and may take over and remove locks
- **Region/town creation**: when a Residence, Dominion or GriefDefender claim is created, or when a Towny town/plot is created, already-locked chests inside the area have their locks removed and returned automatically (so locks are not trapped inside the new region)

## Notes per plugin

### Towny

- **Wilderness (no town plot)**: opening/closing containers is intercepted through the `towny.wild.switch.<material>` permission node. While lockpicking/opening, the plugin grants that permission temporarily and resets the Towny cache, and revokes it when the container is closed or the player quits
- **Inside a town**: the plot SWITCH check is overridden and temporary grants are handled as plot membership
- Locks are removed automatically when a new town/plot is claimed

### Bolt / LWC

- Bolt: checks access per block and persists temporary grants (NOSPAM messages are suppressed automatically; stored in `temp_grants` so the original access state is restored automatically after a crash and restart)
- LWC: temporarily allows access through the protection object's `removeTemporaryPermissions` (recorded in the database and cleaned up after a crash and restart)

### WorldGuard

- Temporarily adds the player to the region members; revoked on the next tick after the open action completes

### NoBuildPlus

- There is no owner concept: a world-level bypass permission attachment is granted only while opening, and revoked on the next tick after the open action completes
