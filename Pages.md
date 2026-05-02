Holograms can contain multiple pages. Each page is an independent set of lines. Players navigate between pages individually - one player can be on page 2 while another sees page 1 of the same hologram.

---

## How Pages Work

- Every hologram starts with **one page**.
- Adding a second page automatically spawns a **navigation display** - a `◀  ▶` text entity below the hologram.
- Players click the arrows to flip through pages. The `◀` entity goes to the previous page; `▶` goes to the next.
- Each player's current page is tracked independently. Disconnecting resets a player to page 1 when they reconnect.
- When the page count drops back to 1, the navigation entity is automatically despawned.

---

## Page Commands

### Adding Pages

```
/dh page <name> add
```

Creates a new, empty page at the end of the page list.

```
/dh page tutorial add   ← tutorial now has 2 pages
/dh page tutorial add   ← now 3 pages
```

---

### Removing Pages

```
/dh page <name> remove <#>
```

Pages are **1-indexed**. Removing page 1 shifts all other pages down by one. The last remaining page cannot be removed.

```
/dh page tutorial remove 2   ← removes page 2
```

---

### Listing Pages

```
/dh page <name> info
```

Shows the total page count and number of lines on each page.

---

## Editing Lines on Specific Pages

Line commands inside `page` target that page's line list, not page 1's.

### Add a Line to a Page

```
/dh page <name> <#page> addline <content>
```

```
/dh page guide 2 addline <bold>Chapter 2: Crafting
/dh page guide 2 addline Learn the basics of crafting...
```

### Edit a Line on a Page

```
/dh page <name> <#page> setline <#line> <content>
```

### Remove a Line from a Page

```
/dh page <name> <#page> removeline <#line>
```

### Insert a Line on a Page

```
/dh page <name> <#page> insertline <#line> <content>
```

---

## Per-Player Page State

Every player has their own "current page" for each multi-page hologram. This means:

- You can build per-player "tabs" or menus without instancing multiple holograms.
- Page changes made by click actions (see below) only affect the individual player who clicked.
- Disabling or reloading a hologram resets all viewer pages to page 1.

---

## Controlling Pages from Click Actions

You can navigate pages programmatically using click action tokens. This lets you create custom navigation buttons, conditional page jumps, or cross-hologram links.

| Action | Syntax | Description |
|---|---|---|
| `NEXT_PAGE` | `NEXT_PAGE` or `NEXT_PAGE:<hologram>` | Advance one page |
| `PREV_PAGE` | `PREV_PAGE` or `PREV_PAGE:<hologram>` | Go back one page |
| `PAGE` | `PAGE:<#>` or `PAGE:<hologram>:<#>` | Jump to a specific page (1-indexed) |

**Examples:**

```
# Self-contained next/prev via shift-click
/dh click guide set shift-right NEXT_PAGE
/dh click guide set shift-left PREV_PAGE

# Jump to a specific page (e.g. a "home" button)
/dh click guide set right PAGE:1

# Control another hologram's page from this hologram's click
/dh click menu set right PAGE:shop:1
/dh click menu set left PAGE:shop:2
```

---

## Example: Multi-Page Guide

```
# Create the hologram
/dh create guide <bold><aqua>Server Guide

# Page 1 content (already on page 1 by default)
/dh addline guide " "
/dh addline guide <yellow>Page 1: Getting Started
/dh addline guide Join our Discord for help!
/dh addline guide " "
/dh addline guide <gray><italic>Shift-right to go next ▶

# Add page 2
/dh page guide add
/dh page guide 2 addline " "
/dh page guide 2 addline <yellow>Page 2: Rules
/dh page guide 2 addline No griefing. No hacking.
/dh page guide 2 addline " "
/dh page guide 2 addline <gray><italic>◀ Shift-left to go back

# Set click actions for navigation
/dh click guide set shift-right NEXT_PAGE
/dh click guide set shift-left PREV_PAGE
```

---

## Tips & Notes

- Pages are **cloned** when you run `/dh clone` - the clone gets all pages.
- Display settings (billboard, scale, range, etc.) apply to **all pages** - they are hologram-level, not page-level.
- Per-line settings (height offset, X/Z offset, animation, permission) are page-and-line specific.
- The navigation `◀  ▶` display uses the hologram's billboard setting and appears below the longest page's bottom line.