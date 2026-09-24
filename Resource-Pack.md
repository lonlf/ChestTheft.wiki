# Resource Pack (custom bitmap rendering)

ChestTheft's minigames use an **ASCII character bar** by default (no extra resources needed) and can also switch to **bitmap rendering** (`render-mode: bitmap`) for a more refined graphical interface — which requires players to install a matching **resource pack**. This page explains what the resource pack does, how it is structured, and how to customize it.

## 1. What the resource pack is

- Bitmap rendering draws the progress bar and the tumbler as **pixel-level graphics** (glyphs are not limited by a shape) and displays them through the resource pack font mechanism
- The `moving-bar` / `rhythm-bar` progress bar uses `bar_cell.png` / `bar_edge.png`
- The `tumbler-bar` tumbler uses `tumbler_a.png` / `tumbler_a_special.png` / `tumbler_b.png` / `tumbler_bg.png`
- Setting `render-mode: bitmap` in a level configuration enables bitmaps for that level (see "Lockpicking")

> The repository ships a **reference resource pack** (the zip matches the folder contents, both in the repository root):
> - `chesttheft-resourcepack.zip`: the **universal pack** — one file works for clients on **1.19.4 and above** (pack.mcmeta declares a compatible range with an upper bound of 9999, already covering 26.2 and future versions; the old issue of needing a separate 1.19.4 pack has been fixed, so there is no separate version now)
>
> Installing this single file is enough, or copy it and modify it into your own skin (see §5).

## 2. File structure

```
resource pack/
├── pack.mcmeta                 # resource pack version declaration (a single pack covers 1.19.4+ with an upper bound of 9999, see §5)
└── assets/
    └── chesttheft/
        ├── font/
        │   ├── bar.json            # bitmap font definition (slices the PNG into glyphs by codepoint)
        │   └── offset_chars.json   # offset font (±1..128px layout positioning, usually no changes needed)
        └── textures/
            └── font/
                ├── bar_cell.png            # progress bar normal cell (40×8, 5 slices)
                ├── bar_edge.png            # progress bar left/right edge cell (22×8, 2 slices)
                ├── tumbler_a.png           # mechanism A normal state (240×96, 5 state slices)
                ├── tumbler_a_special.png   # mechanism A special state (240×96, 5 state slices)
                ├── tumbler_b.png           # mechanism B states (240×96, 5 state slices)
                └── tumbler_bg.png          # mechanism background image (96×96, single image)
```

## 3. Image-to-codepoint map

The client **splits the PNG from left to right into equal slices** according to the number of characters in `chars` in `bar.json`; each codepoint corresponds to one slice.

### Progress bar (moving-bar / rhythm-bar)

| Image | Size | Slice width | Codepoint order | Meaning |
| --- | --- | --- | --- | --- |
| bar_cell.png | 40×8 | 8px/slice | `\uE100` `\uE101` `\uE106` `\uE103` `\uE102` | base cell / unsolved cell (red) / solved cell (green) / blank cell / cursor cell (yellow) |
| bar_edge.png | 22×8 | 11px/slice | `\uE104` `\uE105` | left edge frame / right edge frame |

### Tumbler (tumbler-bar)

| Image | Size | Slice width | Codepoint | Meaning |
| --- | --- | --- | --- | --- |
| tumbler_bg.png | 96×96 | 96px | `\uE140` | background image (96×96 blocks) |
| tumbler_a.png | 240×96 | 48px | `\uE120`~`\uE124` | mechanism A states 0~4 (normal) |
| tumbler_a_special.png | 240×96 | 48px | `\uE125`~`\uE129` | mechanism A states 0~4 (special state on a failed attempt) |
| tumbler_b.png | 240×96 | 48px | `\uE130`~`\uE134` | mechanism B states 0~4 |

> The codepoints correspond one-to-one with `font.tumbler-chars` / `font.bar-chars` in "Configuration". **Changing codepoints requires updating both the configuration and the resource pack.**

## 4. Customization tutorial

### 4.1 Changing colours / style (the easiest)

Without touching any structure, edit the pixels of the corresponding slice areas in the PNG with an image editor:

1. Open the PNG in an editor that supports transparency (such as Photoshop / GIMP / Aseprite)
2. Edit the corresponding slice (for example change the "unsolved cell" from red to orange)
3. Repackage and install it — **no server configuration changes are needed**

### 4.2 Adding a tumbler state

The number of tumbler states is determined by the level configuration in `lock.yml` (`a-states` / `b-states`) together with the codepoints in `config.yml`:

1. Append a new codepoint to the `chars` of the corresponding provider in `bar.json`
2. Append a 48px slice to the right of the corresponding PNG (keep the height at 96)
3. Append the numeric key (e.g. `5: e135`) to `font.tumbler-chars.a` (or `.b`) in `config.yml`
4. Change `a-states` / `b-states` of the corresponding level in `locklevel.yml` to the new state count
5. Repackage the resource pack and run `/ct reload`

### 4.3 Adjusting the bar position

| Direction | Method | How it takes effect |
| --- | --- | --- |
| Horizontal | `font.bitmap.horizontal-offset` (positive = right, negative = left) | Server-side offset, effective on `/ct reload`, no resource pack change needed |
| Vertical | Change the `ascent` of the provider in the resource pack's `bar.json`: **increase → move down, decrease → move up** (must be `ascent ≤ height`) | Requires repackaging the resource pack |

### 4.4 Changing glyph sizes

- Progress bar: normal cell slice 8px, edge cell 11px (`bar_edge` 22px ÷ 2 characters; how far the edge sticks out is decided by the slice width and `edge-overlay-outset`, 3px on each side by default)
- Tumbler: slice 48px (`tumbler-tile`), PNG height 96 (`tumbler-png-height`)
- **Key point**: the `height` in `bar.json` must match the PNG height (1:1, no scaling), otherwise rounding while scaling causes flickering or lost pixels at the ends
- After changing sizes, update the matching `font.bitmap` parameters in `config.yml` (`cell-slice-width` / `edge-slice-width` / `tumbler-tile` and so on)

### 4.5 Changing the font namespace

`font.offset` / `font.bar` configure the font names (default `chesttheft:offset_chars` / `chesttheft:bar`). If a custom resource pack should use a different namespace, change both here and the resource pack directory.

## 5. Packaging and installation

### 5.1 Choosing a pack

| File | Server/client versions |
| --- | --- |
| `chesttheft-resourcepack.zip` | **1.19.4 and above** |

### 5.2 Installation

1. Option 1 (manual client install): put the zip into `\.minecraft\resourcepacks` and enable it
2. Option 2 (automatic server delivery): the plugin already extracts the zip into `plugins/ChestTheft/` on startup — host it at an http(s) address and put it into `resource-pack=` in `server.properties` (see "Configuration")
3. Option 3: use another third-party resource pack distribution plugin, and so on
4. After installing, use the title command in §7 to verify whether the codepoint glyphs are loaded

## 6. Troubleshooting quick reference

| Symptom | Cause | Handling |
| --- | --- | --- |
| Full-screen tofu blocks (missing glyph boxes) | The resource pack is not installed/not active, a hand-edited pack_format is wrong, the `file` path in bar.json mistakenly includes `textures/`, or the zip contains a top-level folder or uses backslashes | Make sure the fixed `chesttheft-resourcepack.zip` is enabled; `file` should only be `chesttheft:font/xxx.png`; repackage |
| Only the new codepoints are tofu blocks | The resource pack was not updated and the client cached the old one | Delete the old pack and install the new one |

## 7. Debugging tips

Render a single codepoint in game with the title command to quickly confirm whether a glyph is loaded:

```
/title @s title {"text":"\uE100","font":"chesttheft:bar"}
```

- A graphic appears → that codepoint is fine
- A tofu block appears → the codepoint is missing or the resource pack was not updated
- Replace `E100`/`E101`/`E102`/`E106`/`E103`/`E104`/`E105`/`E120`... in turn to check every codepoint
