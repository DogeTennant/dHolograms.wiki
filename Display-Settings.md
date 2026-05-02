Display settings control the visual appearance and rendering behavior of a hologram as a whole. They apply to every line on every page.

```
/dh display <name> <setting> <value>
```

---

## Setting Reference

### `billboard`

Controls how the display entity rotates to face the player.

```
/dh display myhologram billboard CENTER
/dh display myhologram billboard FIXED
/dh display myhologram billboard VERTICAL
/dh display myhologram billboard HORIZONTAL
```

| Value | Description |
|---|---|
| `CENTER` | *(default)* Always faces the viewer - rotates on both axes like a sprite |
| `VERTICAL` | Faces the viewer horizontally only - stays upright, never tilts |
| `HORIZONTAL` | Rotates on the horizontal plane only - useful for floor/ceiling text |
| `FIXED` | No rotation at all - faces the direction set by `facing` |

**`FIXED` use case:** Use `FIXED` + `facing` when you want a hologram permanently facing a specific direction (e.g. a shop sign on a wall).

---

### `align`

Text alignment within the display box.

```
/dh display myhologram align LEFT
/dh display myhologram align CENTER
/dh display myhologram align RIGHT
```

| Value | Description |
|---|---|
| `CENTER` | *(default)* Text centered horizontally |
| `LEFT` | Text left-aligned |
| `RIGHT` | Text right-aligned |

---

### `scale`

Scales the display entity on all three axes. Requires exactly three values: X, Y, Z.

```
/dh display myhologram scale 1.0 1.0 1.0   ← default (no scale)
/dh display myhologram scale 2.0 2.0 2.0   ← double size
/dh display myhologram scale 0.5 0.5 0.5   ← half size
/dh display myhologram scale 3.0 1.0 1.0   ← stretched wide
```

Scale values affect all lines equally. The anchor point stays at the hologram's set location.

---

### `background`

Sets the background panel color shown behind text lines.

```
/dh display myhologram background none
/dh display myhologram background #40000000   ← dark semi-transparent
/dh display myhologram background #80FF0000   ← red at 50% opacity
```

**Format:** `#AARRGGBB` - 8-character hex where the first two digits are alpha (transparency).

| `AA` value | Effect |
|---|---|
| `00` | Fully transparent (invisible panel) |
| `40` | 25% opacity |
| `80` | 50% opacity |
| `FF` | Fully opaque |

`none` restores the Minecraft default background panel (dark gray with slight transparency).

**Example - remove the background entirely:**
```
/dh display myhologram background #00000000
```

---

### `shadow`

Adds a text drop shadow (same as resource packs with `shadow: true`).

```
/dh display myhologram shadow true
/dh display myhologram shadow false
```

---

### `range`

The maximum distance (in blocks) at which a player can see this hologram. Players beyond this distance have all lines hidden from them.

```
/dh display myhologram range 32
/dh display myhologram range 128
/dh display myhologram range 16.5
```

Default: `64.0` (configurable per-server in `config.yml`).

---

### `updaterange`

The distance (in blocks) within which PAPI placeholder content is actively refreshed. Players outside this range but within `range` still see the hologram - they just don't receive content updates.

```
/dh display myhologram updaterange 32     ← update within 32 blocks
/dh display myhologram updaterange -1     ← same as range (default)
```

Setting `updaterange` smaller than `range` is a useful performance optimization: players far away see slightly stale placeholder values but the hologram is still visible.

---

### `lineheight`

The vertical gap (in blocks) between consecutive lines on all pages. This is the global line spacing for the hologram - individual lines can additionally be nudged with `/dh lineheight`.

```
/dh display myhologram lineheight 0.3     ← default
/dh display myhologram lineheight 0.5     ← more spacious
/dh display myhologram lineheight 0.25    ← tighter
```

---

### `linewidth`

The pixel width at which text wraps to a new line within a `TextDisplay`. Higher values prevent wrapping; lower values force narrow columns.

```
/dh display myhologram linewidth 200      ← default
/dh display myhologram linewidth 400      ← wide, less wrapping
/dh display myhologram linewidth 100      ← narrow, wraps sooner
```

---

### `facing`

Yaw rotation in degrees applied to all display entities. Only has a visible effect when `billboard` is set to `FIXED`.

```
/dh display myhologram facing 0      ← faces south
/dh display myhologram facing 90     ← faces west
/dh display myhologram facing 180    ← faces north
/dh display myhologram facing 270    ← faces east
/dh display myhologram facing 45     ← faces southwest
```

**Minecraft yaw reference:**
- `0` = South (+Z)
- `90` = West (-X)
- `180` = North (-Z)
- `270` = East (+X)

---

### `downorigin`

Controls the direction lines stack from the anchor point.

```
/dh display myhologram downorigin false   ← default (lines stack downward)
/dh display myhologram downorigin true    ← lines stack upward
```

By default, the anchor is at the top and lines are placed progressively lower. With `downorigin true`, the anchor is at the bottom and lines are placed upward - useful for floor-mounted signs or holograms you want to grow upward as lines are added.

---

## Combining Settings

Settings can be applied in any order and take effect immediately without restarting the server.

```
# Create a large, fixed sign facing north on a wall
/dh create wallsign <bold>Notice Board
/dh display wallsign billboard FIXED
/dh display wallsign facing 180
/dh display wallsign scale 1.5 1.5 1.5
/dh display wallsign shadow true
/dh display wallsign background #80000000
/dh display wallsign range 24
```

```
# Tiny overhead tag above an NPC
/dh create npc_tag <green>Bob the Merchant
/dh display npc_tag scale 0.6 0.6 0.6
/dh display npc_tag background none
/dh display npc_tag range 20
/dh display npc_tag lineheight 0.25
```