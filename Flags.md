Flags are toggleable behavior modifiers applied to individual holograms. They let you fine-tune performance or disable specific subsystems without deleting the hologram or changing its configuration.

---

## Managing Flags

```
/dh flag <name> add <flag>
/dh flag <name> remove <flag>
/dh flag <name> list
```

```
/dh flag shophologram add DISABLE_UPDATING
/dh flag shophologram remove DISABLE_UPDATING
/dh flag shophologram list
```

Flags are saved to storage and persist across server restarts.

---

## Flag Reference

### `DISABLE_UPDATING`

**Skips all PAPI refresh ticks for this hologram.**

Normally, every `refresh-ticks` interval, the server pushes updated placeholder values to players near each hologram. With this flag set, that refresh cycle is skipped entirely for the hologram - placeholder text is evaluated **once at spawn** and then never updated again.

**Use this when:**
- The hologram contains no placeholders and you want to reduce scheduler load.
- The hologram is used as static decor and never changes.
- You have many holograms and want to exempt the purely decorative ones from the refresh cycle.

```
/dh flag decor_hologram add DISABLE_UPDATING
```

> This flag does **not** affect animations - animation ticking is controlled separately by `DISABLE_ANIMATIONS`.

---

### `DISABLE_PLACEHOLDERS`

**Prevents PlaceholderAPI from resolving placeholders on this hologram, even if PAPI is globally installed.**

Unlike `DISABLE_UPDATING` (which skips the refresh cycle), this flag makes the placeholder strings render **literally** - e.g. `%player_name%` appears as the raw text `%player_name%` in-game.

**Use this when:**
- You want to display a placeholder string as literal text for documentation or tutorial purposes.
- A line's content contains `%` characters that conflict with PAPI resolution.
- You're debugging and want to see raw content without substitution.

```
/dh flag tutorial_sign add DISABLE_PLACEHOLDERS
```

---

### `DISABLE_ANIMATIONS`

**Freezes all text animations on the hologram.**

Animation ticking is paused - lines with animations retain their last rendered frame but stop updating. This is useful for temporarily pausing a hologram's animations (e.g. during a server event) without having to remove and re-set them.

**Use this when:**
- You want to "freeze" the hologram visually for a screenshot or event.
- You're troubleshooting animation-related lag on a specific hologram.
- You temporarily want static text on an otherwise animated hologram.

```
/dh flag animated_title add DISABLE_ANIMATIONS
```

Removing the flag resumes animation from wherever it paused.

---

### `DISABLE_ACTIONS`

**Ignores all player click interactions for this hologram.**

Click action pipelines remain configured and saved - they are simply not executed when a player clicks. The interaction hitbox entity is still present (if actions were configured), but clicks are silently dropped.

**Use this when:**
- You want to temporarily disable a click menu during maintenance without clearing the action config.
- A hologram is in a region where players should not trigger click actions.
- You're testing a hologram's appearance without accidentally firing actions.

```
/dh flag shop_portal add DISABLE_ACTIONS
/dh flag shop_portal remove DISABLE_ACTIONS   ← re-enables clicks
```

---

## Combining Flags

Multiple flags can be active simultaneously. For example, to create a completely static, non-interactive hologram:

```
/dh flag decor_arch add DISABLE_UPDATING
/dh flag decor_arch add DISABLE_ANIMATIONS
/dh flag decor_arch add DISABLE_ACTIONS
```

Or to pause everything during a maintenance window:

```
/dh tag list event_holograms
# Manually add DISABLE_ACTIONS to each...
# (bulk flag management via tags is on the roadmap)
```

---

## Flag vs. Disable

| Operation | Effect |
|---|---|
| `/dh flag <name> add DISABLE_ACTIONS` | Click interactions stop, but the hologram is still visible |
| `/dh disable <name>` | Hologram is hidden from all players entirely |

Flags are behavior modifiers; `/dh disable` is a full visibility toggle.