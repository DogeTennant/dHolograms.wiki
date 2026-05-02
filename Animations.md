# Animations

Animations are applied to **text lines** and tick every server tick (20 times per second), producing smooth real-time effects. They are managed entirely server-side using the `TextDisplay` entity API - no client mods required.

---

## Command Syntax

```
/dh lineanim <hologram> <line#> <type> [speed] [color1] [color2]
```

| Argument | Description |
|---|---|
| `<hologram>` | Name of the hologram |
| `<line#>` | Line index (1-based) |
| `<type>` | Animation type (see below) or `none` to remove |
| `[speed]` | Integer ≥ 1. Higher = **slower**. Default: `2` |
| `[color1]` | Primary color - `#RRGGBB` hex or a named color (e.g. `red`, `aqua`) |
| `[color2]` | Secondary color - same format as `color1` |

---

## Animation Types

### `RAINBOW`

Each character is colored independently, cycling through the full HSV hue wheel. The phase shifts every tick, creating a flowing rainbow sweep across the entire text.

```
/dh lineanim welcome 1 rainbow
/dh lineanim welcome 1 rainbow 4    ← slower
/dh lineanim welcome 1 rainbow 1    ← fast
```

**Notes:**
- Does not use `color1` / `color2` - the full spectrum is always used.
- Speed controls how fast the hue phase advances per tick.

---

### `WAVE`

A two-color sine wave sweeps through the characters. Each character is interpolated between `color1` and `color2` based on its position in the wave at the current tick.

```
/dh lineanim news 2 wave
/dh lineanim news 2 wave 3 #5555FF #FFAA00
/dh lineanim news 2 wave 2 aqua gold
/dh lineanim news 2 wave 5 red white
```

**Default colors:** Red (`#FF5555`) → Blue (`#5555FF`)

---

### `BURN`

A color front sweeps from left to right repeatedly, "burning" through the text and replacing `color1` with `color2`. When the front passes a character, it transitions from the original to the new color. The cycle then resets and starts again.

```
/dh lineanim forge 3 burn
/dh lineanim forge 3 burn 2 #FF4400 #FFFF00
/dh lineanim forge 3 burn 3 white gold
```

**Default colors:** Red (`#FF5555`) → Blue (`#5555FF`)

---

### `TYPEWRITER`

Characters in the line are revealed one by one from left to right, as if being typed in real-time. After all characters are revealed, there is a short pause before the sequence resets from scratch.

```
/dh lineanim intro 1 typewriter
/dh lineanim intro 1 typewriter 1   ← reveal one character per tick (fast)
/dh lineanim intro 1 typewriter 3   ← slower reveal
```

**Notes:**
- Does not use color arguments - text color comes from the raw line content (MiniMessage).
- Pause before reset is proportional to speed (`speed × 20` ticks).

---

### `SCROLL`

The text scrolls horizontally through a sliding window, looping seamlessly. The window size is automatically calculated based on text length (roughly ⅔ of character count, minimum 3 characters).

```
/dh lineanim ticker 4 scroll
/dh lineanim ticker 4 scroll 1   ← scroll fast (1 tick per step)
/dh lineanim ticker 4 scroll 5   ← scroll slowly
```

**Notes:**
- Does not use color arguments.
- Works best on longer text strings. On very short text, the looping will be obvious.

---

## Speed Reference

Speed is a divisor-style integer: the larger the number, the slower the animation.

| Speed value | Approximate feel |
|---|---|
| `1` | Very fast |
| `2` | Default - smooth and readable |
| `3–5` | Leisurely |
| `10+` | Very slow / cinematic |

---

## Color Format

Both `color1` and `color2` accept:

**Hex format:**
```
#FF5500     ← orange
#00FFAA     ← teal
#FFFFFF     ← white
#000000     ← black
```

**Named Adventure colors:**
`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`

---

## Removing an Animation

```
/dh lineanim <name> <#> none
```

This restores the line to static text and re-enables PlaceholderAPI resolution.

---

## Interaction with Other Features

| Feature | Behavior with active animation |
|---|---|
| **PlaceholderAPI** | Placeholders are **not** resolved while an animation is active. The animation renders over the raw content. |
| **`DISABLE_ANIMATIONS` flag** | Freezes all animation ticks for the hologram. Lines remain visible but don't update. |
| **Item lines** | Animations cannot be applied to item lines - only text lines. |
| **MiniMessage** | The raw content (with MiniMessage tags) is converted to plain text for animation rendering. The color/formatting from the animation overrides any MiniMessage colors. |

---

## Examples

```
# Slow rainbow title
/dh lineanim lobby 1 rainbow 4

# Blue-to-yellow wave announcement
/dh lineanim announce 1 wave 2 #4444FF #FFDD00

# Lava burn from orange to white
/dh lineanim lava 2 burn 2 #FF6600 #FFFFFF

# Typewriter reveal for a story hologram
/dh lineanim story 1 typewriter 2
/dh lineanim story 2 typewriter 2

# Fast scrolling news ticker
/dh lineanim news 1 scroll 1
```