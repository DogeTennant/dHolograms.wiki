dHolograms supports two types of hologram lines. Both can be freely mixed within the same hologram and on any page.

---

## Text Lines

Text lines render using `TextDisplay` entities. They support:

- **MiniMessage formatting** - gradients, colors, bold, italic, decorations, hover/click events
- **PlaceholderAPI placeholders** - refreshed on the configured interval
- **Text animations** - Rainbow, Wave, Burn, Typewriter, Scroll (see [Animations](Animations))
- **Per-line permissions** - hide the line from players without a specific node

### Creating a Text Line

Any content that does **not** start with `item:` is treated as a text line.

```
/dh addline myhologram Hello, World!
/dh addline myhologram <red>Warning!
/dh addline myhologram <gradient:aqua:gold><bold>VIP Section
/dh addline myhologram Players online: %server_online%
/dh addline myhologram <rainbow>So colorful!
```

### MiniMessage Quick Reference

MiniMessage is the formatting system used by Adventure (Paper's text API). Tags are written in angle brackets.

| Tag | Example | Result |
|---|---|---|
| Color | `<red>text</red>` | Red text |
| Hex color | `<color:#FF5500>text` | Custom hex color |
| Gradient | `<gradient:red:blue>text</gradient>` | Smooth color gradient |
| Rainbow | `<rainbow>text</rainbow>` | Cycling rainbow |
| Bold | `<bold>text</bold>` | **Bold** |
| Italic | `<italic>text</italic>` | *Italic* |
| Underline | `<underlined>text` | Underlined |
| Strikethrough | `<strikethrough>text` | ~~Strikethrough~~ |
| Obfuscated | `<obfuscated>text` | Matrix text |
| Reset | `<reset>` | Clear all formatting |

Full MiniMessage reference: https://docs.advntr.dev/minimessage/format.html

### Placeholders in Text Lines

Any PAPI placeholder (`%..._...%`) is evaluated at refresh-tick intervals and is visible per-player (each player sees their own values). Placeholders are **not** evaluated on lines that currently have an active animation running.

### Empty / Spacer Lines

To add a blank line as a spacer between content lines:

```
/dh addline myhologram " "
```

A single space is enough - a completely empty string will not render as visible space.

---

## Item Lines

Item lines render using `ItemDisplay` entities. They display a floating 3D model of any item, optionally spinning and bobbing.

### Creating an Item Line

Prefix the content with `item:` followed by the Minecraft item ID (or any valid namespaced key):

```
/dh addline myhologram item:diamond_sword
/dh addline myhologram item:golden_apple
/dh addline myhologram item:player_head
/dh addline myhologram item:netherite_pickaxe
```

The item is always rendered at its default model. Custom model data and NBT are not currently supported through the command interface.

### Skulls/Player Heads

You can add a player's head as a line content or a completely custom head from https://minecraft-heads.com/

```
/dh addline myhologram item:#SKULL:DogeTennant
/dh addline myhologram item:#SKULL:texture:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzg2NmJkMmZjN2Y5ZWNjNThkYTAxZDg0NmJmZWU3NTFiODgzYTU2NmVlOGMwZjhjYmViYTRjZTMwOTMxNWJiMSJ9fX0
```

### Default Behavior

New item lines are created with:
- **Rotation speed:** `3.0` degrees per tick (slow spin)
- **Bob amplitude:** `0.08` blocks (gentle up-and-down float)

### Adjusting Rotation & Bobbing

Use `/dh linerotation` to tune these values after creation:

```
/dh linerotation myhologram 1 5.0 0.1   ← faster spin, larger bob
/dh linerotation myhologram 1 0.0 0.0   ← completely static
/dh linerotation myhologram 1 10.0      ← fast spin, keep default bob
```

| Parameter | Unit | Description |
|---|---|---|
| `deg/tick` | Degrees per server tick | Rotation speed around the Y axis. `3.0` is a gentle spin. `10.0`+ is fast. `0.0` disables rotation. |
| `bob` | Blocks (amplitude) | Peak vertical displacement. `0.08` is subtle. `0.3` is dramatic. `0.0` disables bobbing. |

### Differences from Text Lines

| Feature | Text Line | Item Line |
|---|---|---|
| Animations | ✅ Rainbow, Wave, Burn, etc. | ❌ |
| PlaceholderAPI | ✅ | ❌ |
| Per-line permission | ✅ | ✅ |
| Rotation & bobbing | ❌ | ✅ |
| MiniMessage | ✅ | ❌ |

---

## Viewing Line Details

```
/dh lineinfo <name> <#>
```

Output includes type, raw content, height/X/Z offsets, view permission, animation settings (text), and rotation settings (item).

---

## Mixing Line Types

You can freely combine text and item lines in any order:

```
/dh addline shop item:diamond
/dh addline shop <bold><aqua>Diamond
/dh addline shop <gray>Price: <yellow>$500
/dh addline shop " "
/dh addline shop item:emerald
/dh addline shop <bold><green>Emerald
/dh addline shop <gray>Price: <yellow>$250
```
