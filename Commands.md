# Commands

The base command is `/dholograms`, aliased to `/dh`. All subcommands require the `dholograms.admin` permission (default: OP).

Full tab-completion is available for every argument of every subcommand.

---

## Hologram Management

### `/dh create <name> [text…]`
Create a hologram at your eye position. Optionally pass text to add a first line immediately.

```
/dh create myshop
/dh create welcome <gold><bold>Welcome!
```

---

### `/dh delete <name>`
Permanently delete a hologram and remove it from storage.

---

### `/dh list`
List all holograms with their world and coordinates.

---

### `/dh info <name>`
Show detailed information about a hologram:
- Location (world, X, Y, Z)
- Line count and page count
- View range
- Refresh rate
- Tag
- View permission

---

### `/dh rename <name> <newname>`
Rename a hologram. The old name is freed immediately.

---

### `/dh move <name>`
Teleport the hologram to your current eye position.

---

### `/dh tp <name>`
Teleport yourself to the hologram's location.

---

### `/dh near <distance>`
Find all holograms within `<distance>` blocks of your position, sorted from closest to farthest.

```
/dh near 20
/dh near 100
```

---

### `/dh clone <name> <newname>`
Duplicate a hologram. The clone inherits all lines (all pages), display settings, animations, tag, view permission, and refresh rate.

---

### `/dh center <name>`
Snap the hologram's X and Z coordinates to the center of its current block (adds `+0.5` to both axes). Useful for aligning holograms over blocks or chests.

---

### `/dh disable <name>`
Hide the hologram from all players without deleting it. The hologram remains in storage. Use `/dh enable` to restore it.

---

### `/dh enable <name>`
Re-enable a hologram that was disabled with `/dh disable`.

---

### `/dh reload`
Reload `config.yml`, reload the active language file, and respawn all holograms. Useful after editing the config or adding new translation files.

---

### `/dh language <code>`
Switch the active language at runtime without a restart. The `<code>` must match a file in `plugins/dHolograms/translations/`.

---

### `/dh help [page]`
Show an in-game paginated list of all available commands.

---

## Line Commands

All line indices are **1-based** (line `1` is the top line).

### `/dh addline <name> <content>`
Append a new line to page 1 of the hologram.

```
/dh addline myshop item:diamond
/dh addline myshop <yellow>Diamonds - $500
```

---

### `/dh setline <name> <#> <content>`
Replace an existing line by index.

```
/dh setline myshop 2 <green>Diamonds - $250 (SALE!)
```

---

### `/dh removeline <name> <#>`
Delete a line by index. Lines below the removed line shift up.

---

### `/dh insertline <name> <#> <content>`
Insert a line **before** position `#`. Lines from that position onward shift down.

```
/dh insertline myshop 1 <red><bold>NEW STOCK
```

---

### `/dh swaplines <name> <#1> <#2>`
Swap two lines by index.

---

### `/dh lineinfo <name> <#>`
Print detailed information for a line:
- Type (`TEXT` or `ITEM`)
- Raw content
- Height offset, X offset, Z offset
- View permission (if set)
- Animation type and speed (if set)
- Rotation speed and bob amplitude (item lines)

---

### `/dh lineheight <name> <#> <blocks>`
Fine-tune the Y offset of a single line relative to the hologram anchor point. Accepts decimals and negatives.

```
/dh lineheight myshop 2 0.5   ← raise line 2 by half a block
/dh lineheight myshop 3 -0.2  ← lower line 3 slightly
```

---

### `/dh linexoffset <name> <#> <blocks>`
Shift a line along the X axis. Useful for creating side-by-side layouts with a `FIXED` billboard.

---

### `/dh linezoffset <name> <#> <blocks>`
Shift a line along the Z axis.

---

### `/dh linepermission <name> <#> [node]`
Require a permission node to see this individual line. Omit `[node]` to clear the permission.

```
/dh linepermission myshop 3 vip.access
/dh linepermission myshop 3              ← clears it
```

See [Permissions](Permissions) for details.

---

### `/dh lineanim <name> <#> <type> [speed] [color1] [color2]`
Set a text animation on a line. See [Animations](Animations) for full documentation.

---

### `/dh linerotation <name> <#> <deg/tick> [bob]`
Set rotation and bobbing on an **item line**. `<deg/tick>` controls spin speed (e.g. `3.0`). `[bob]` is the vertical bobbing amplitude in blocks (e.g. `0.08`).

```
/dh linerotation myshop 1 3.0 0.08
```

---

## Page Commands

### `/dh page <name> add`
Add a new empty page to the hologram. A navigation display (◀ ▶) is spawned automatically when the page count reaches 2.

### `/dh page <name> remove <#>`
Remove page `#`. The last page cannot be removed.

### `/dh page <name> info`
List all pages and the number of lines on each.

### `/dh page <name> <#page> addline <content>`
Add a line to a specific page.

### `/dh page <name> <#page> setline <#line> <content>`
Edit a line on a specific page.

### `/dh page <name> <#page> removeline <#line>`
Remove a line from a specific page.

### `/dh page <name> <#page> insertline <#line> <content>`
Insert a line on a specific page.

See [Pages](Pages) for full details.

---

## Display Settings

### `/dh display <name> <setting> <value>`
Adjust a per-hologram display setting. See [Display Settings](Display-Settings) for the full reference.

---

## Visibility

### `/dh show <name> <player>`
Force-show the hologram to a specific player, even if it was previously hidden with `/dh hide`.

### `/dh hide <name> <player>`
Force-hide the hologram from a specific player until `/dh show` is used.

---

## Tags

### `/dh tag <name> <tag>`
Assign a tag to a hologram.

### `/dh tag <name> none`
Clear the tag from a hologram.

### `/dh tag list <tag>`
List all holograms assigned to a tag.

### `/dh tag delete <tag>`
Delete every hologram assigned to the tag.

See [Tags](Tags) for details.

---

## Flags

### `/dh flag <name> add <flag>`
Add a behavior flag.

### `/dh flag <name> remove <flag>`
Remove a behavior flag.

### `/dh flag <name> list`
List all active flags on a hologram.

See [Flags](Flags) for the full flag list.

---

## Click Actions

### `/dh click <name> set <type> <actions>`
Assign a click action pipeline to `right`, `left`, `shift-right`, or `shift-left`.

### `/dh click <name> clear [type|all]`
Clear click actions. Omit type (or use `all`) to clear everything.

See [Click Actions](Click-Actions) for full documentation.