Tags are free-form string labels you can assign to holograms to group them logically. A hologram can have **one tag** at a time. Tags are useful for organizing holograms by category and for performing bulk operations.

---

## Assigning a Tag

```
/dh tag <name> <tag>
```

```
/dh tag welcome_sign lobby
/dh tag shop_diamond stores
/dh tag shop_emerald stores
/dh tag event_banner event_spring
```

Tag names are case-sensitive. Use a consistent naming convention (e.g. all lowercase with underscores).

---

## Clearing a Tag

```
/dh tag <name> none
```
or
```
/dh tag <name> clear
```

---

## Listing Holograms by Tag

```
/dh tag list <tag>
```

Shows all holograms currently assigned to the given tag.

```
/dh tag list stores
# Output:
# [dHolograms] 2 hologram(s) tagged 'stores':
#   - shop_diamond
#   - shop_emerald
```

---

## Deleting All Holograms with a Tag

```
/dh tag delete <tag>
```

**This is irreversible.** Every hologram with the given tag is permanently deleted and removed from storage.

```
/dh tag delete event_spring
# Deletes all holograms tagged 'event_spring'
```

---

## Viewing a Hologram's Tag

```
/dh info <name>
```

The tag (or `<none>`) is shown in the info output.

---

## Practical Examples

### Seasonal Event Holograms

Tag all event decorations so they can be torn down with a single command when the event ends:

```
/dh create halloween_title item:jack_o_lantern
/dh tag halloween_title halloween_2025
/dh create halloween_lore <orange>Happy Halloween!
/dh tag halloween_lore halloween_2025
/dh create halloween_prize_chest item:chest
/dh tag halloween_prize_chest halloween_2025

# At end of event:
/dh tag delete halloween_2025
```

### Zone-Based Organization

Tag holograms by the area of the server they belong to:

```
/dh tag welcome_arch spawn
/dh tag rules_board spawn
/dh tag spawn_timer spawn

/dh tag pvp_scoreboard arena
/dh tag pvp_rules arena
```

Then list everything in a zone:

```
/dh tag list spawn
/dh tag list arena
```

### Shop Categories

Tag shop holograms by their category for easy management:

```
/dh tag diamond_shop resources
/dh tag iron_shop resources
/dh tag gold_shop resources
/dh tag sword_shop weapons
/dh tag bow_shop weapons
```

---

## Notes

- A hologram can only have **one tag** - assigning a new tag overwrites the previous one.
- Tags are purely organizational labels stored per-hologram. They don't affect visibility, behavior, or any other property.
- Tab-completion on `/dh tag list` and `/dh tag delete` suggests all tags currently in use.