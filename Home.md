# ChestTheft Wiki

ChestTheft is a Minecraft (Spigot 1.19+) plugin for locking and lockpicking chests: players can lock blocks such as chests, trapped chests and wooden doors, toggle locks with a **key**, steal from other players' locked chests with a **lockpick**, and it also ships built-in **loot chest** and **trigger** systems.

## Features

| Feature | Description | Docs |
| --- | --- | --- |
| Lock / unlock / key pairing | Left-click with a lock item in hand to lock, a paired key opens it, removing the lock returns the lock item; paired keys can be reset or re-paired | Items and Interaction |
| External plugin items | Keys / locks / lockpicks and loot chest items can use items from ItemsAdder / Nexo / Oraxen / CraftEngine / NeigeItems / MMOItems / MythicMobs directly | External Plugin Items |
| Lockpicking minigame | Three game modes (moving cursor / rhythm bar / tumbler), multiple difficulty levels, riding controls and bitmap rendering | Lockpicking |
| Loot chests | Mob drops are stored in an openable chest, external plugin items supported, lockpicking level configurable | Loot Chests |
| Triggers | Run messages, commands, sounds, experience and more on lock / lockpick success / failure / key open | Triggers |
| Protection plugin compatibility | Works with Bolt / LWC / Residence / Dominion / GriefDefender / Towny / WorldGuard / NoBuildPlus | Protection Compatibility |
| Multi-language | Simplified Chinese / English; the display channel of messages (chat / action bar / title) is configurable | Commands and Permissions |
| Sound feedback | Configurable sounds for lockpick success/failure, cursor movement, tumbler rotation and more | Lockpicking |
| Bitmap rendering | Minigame progress bars and tumblers can switch to pixel-level bitmap rendering, with an optional player-installed resource pack | Resource Pack |

## Quick start

1. Put the plugin jar into `plugins/` and restart the server (PacketEvents is required; optional dependencies as needed)
2. Give items as an admin: `/ct give <player> lock001`, `/ct give <player> key001`, `/ct give <player> picker001`
3. Lock: hold the lock item and left-click a chest; open: hold a paired key and right-click the chest; lockpick: hold a lockpick and right-click a locked chest
4. See "Getting Started" for the full walkthrough

## Documentation index

- Getting Started — installation, requirements, basic gameplay flow
- Items and Interaction — key/lock/lockpick configuration, interaction keys, key mechanics
- External Plugin Items — using ItemsAdder / Nexo / Oraxen / CraftEngine / NeigeItems / MMOItems / MythicMobs items as keys/locks/lockpicks or loot
- Lockpicking — the three minigame rules, difficulty levels, sound configuration
- Configuration — every option in config.yml
- Triggers — trigger types, actions, placeholders
- Loot Chests — loot chest profile configuration
- Commands and Permissions — commands, permissions, language files, database
- Resource Pack — bitmap rendering internals, image-to-codepoint map, customization tutorial, packaging and installation
- Protection Compatibility — integration behaviour with external protection plugins
