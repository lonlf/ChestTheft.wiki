# Triggers

Triggers let the plugin run a series of actions at specific moments — playing a sound when a lockpick succeeds, running a command when a chest is locked, sending a message when a key opens a lock, and so on. Triggers are configured in `plugins/ChestTheft/trigger/trigger.yml`, and can also be **embedded in lock item definitions** (see "Items and Interaction").

## Trigger types

| Type | When it fires |
| --- | --- |
| `success` | Lockpick succeeded |
| `fail` | Lockpick failed |
| `cancel` | Lockpicking cancelled (sneaking) |
| `interrupted` | Lockpicking interrupted (damage / moving out of range) |
| `lock` | Chest locked |
| `key-open` | Lock opened with a key |
| `key-pair` | Key paired |

## Basic structure

```yaml
<triggerID>:
  type: success            # trigger type
  actions:                 # action group: action ID -> action
    snd1:
      type: sound
      value:
        key: "minecraft:block.note_block.pling"
        volume: 1
        pitch: 1.5
      chance: 1.0          # trigger chance (optional, default 1)
```

Every action supports `chance` (0~1) to set its trigger probability.

## Action types

| Category | Actions | Description |
| --- | --- | --- |
| Message | `message` / `random-message` / `broadcast` | Send a message / one of several at random / broadcast to the whole server |
| Command | `command` / `player-command` / `random-command` | Console command / executed by the player / one of several at random |
| Interface | `actionbar` / `random-actionbar` / `title` / `random-title` / `close-inv` | Action bar / title / close the open container |
| Sound | `sound` | Play a sound (key/source/volume/pitch) |
| Attribute | `exp` / `level` / `food` / `saturation` / `potion-effect` | Experience / level / food / saturation / potion effect |
| Item | `give-item` | Give an item (value holds item material / amount / to-inventory) |
| Composition | `chain` / `delay` | Action chain / delay (value holds delay ticks and an actions group) |

## Placeholders

Available in action values: `{player}` `{world}` `{x}` `{y}` `{z}`

## Triggers embedded in lock items

A lock item's `triggers` supports two forms:

1. **Reference form**: the value is a list of global trigger IDs already configured in the trigger folder (they fire according to their own type)
2. **Inline definition form**: contains `type` and `actions`; several can be configured, and several of the same type are allowed

After a chest is locked, a trigger fires when the player interacts with that lock only if a trigger of the matching type exists. Trigger actions are resolved server-side, and the ID list is persisted with the item in the database.

## Built-in messages

- The **lockpicking interrupted message** is already sent by the plugin, so no `message` action is needed in an `interrupted` trigger — otherwise it is shown twice
- The **lockpicking success message** is built in as well, so no `message` action is needed in a `success` trigger

## Examples

```yaml
example_interrupted:
  type: interrupted
  actions:
    snd1:
      type: sound
      value:
        key: "minecraft:block.anvil.land"
        volume: 0.5
        pitch: 1.0

example_success:
  type: success
  actions:
    snd1:
      type: sound
      value:
        key: "minecraft:block.note_block.pling"
        volume: 1
        pitch: 1.5
    exp1:
      type: exp
      value: 5
```
