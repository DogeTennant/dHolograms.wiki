dHolograms has first-class PlaceholderAPI (PAPI) support. Any PAPI placeholder can be embedded in text line content, and each player sees their own resolved values.

---

## Requirements

- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) must be installed.
- Install any PAPI expansion you want to use (e.g. `Player`, `Server`, `Vault`).
- dHolograms detects PAPI automatically on startup - no extra configuration needed.

---

## Using Placeholders

Simply include PAPI placeholders directly in your line content:

```
/dh addline welcome Hello, %player_name%!
/dh addline stats Kills: %statistic_player_kills%
/dh addline server Players online: %server_online% / %server_max_players%
/dh addline balance Balance: $%vault_eco_balance%
```

Placeholders can be combined with MiniMessage formatting:

```
/dh addline welcome <gold>Welcome, <bold>%player_name%</bold><gold>!
/dh addline balance <yellow>Balance: <green>$%vault_eco_balance%
/dh addline level <aqua>Level: <white>%player_level%
```

---

## Per-Player Resolution

Placeholders are resolved **per player** - each player standing near the hologram sees values computed for their own account. This means:

- `%player_name%` shows each player their own name.
- `%vault_eco_balance%` shows each player their own balance.
- `%player_health%` shows each player their own health value.

Server-wide placeholders (e.g. `%server_online%`) are the same for everyone.

---

## Refresh Rate

Placeholder values are refreshed on a configurable tick interval set in `config.yml`:

```yaml
holograms:
  refresh-ticks: 20   # 20 ticks = 1 second
```

Lower values mean more responsive placeholders but more CPU usage. Raise this to `40` or `60` on large servers with many holograms.

---

## Update Range

You can configure a separate **update range** - a shorter distance within which PAPI updates are actively pushed. Players beyond the update range but within the view range still see the hologram, but their placeholder values are not refreshed.

```
/dh display myhologram updaterange 20   ← update content within 20 blocks
/dh display myhologram range 64         ← visible up to 64 blocks
/dh display myhologram updaterange -1   ← (default) update range = view range
```

This is a useful optimization for high-traffic areas: players far away see slightly stale values, but you avoid updating dozens of players' placeholder content every tick.

---

## Disabling Placeholders

You can prevent placeholder resolution on a per-hologram basis using flags:

| Flag | Effect |
|---|---|
| `DISABLE_UPDATING` | Placeholders are resolved once at hologram spawn, then never refreshed |
| `DISABLE_PLACEHOLDERS` | Placeholders are never resolved - they render as literal strings (e.g. `%player_name%`) |

```
/dh flag myhologram add DISABLE_UPDATING        ← static snapshot of values
/dh flag myhologram add DISABLE_PLACEHOLDERS    ← literal placeholder strings
```

---

## Interaction with Animations

When a text line has an **active animation** (Rainbow, Wave, Burn, etc.), PAPI placeholders in that line are **not** resolved. The animation renderer works on the plain-text version of the raw content and applies its own coloring, overriding any MiniMessage or PAPI output.

To use both a placeholder and an animation on the same data, consider splitting them onto separate lines - one line for the animated label, one for the dynamic value.

---

## Troubleshooting

**Placeholders show as literal text (e.g. `%player_name%`)**
- Make sure PlaceholderAPI is installed and loaded.
- Make sure the required PAPI expansion is installed (`/papi ecloud download Player`, etc.).
- Check that the hologram doesn't have the `DISABLE_PLACEHOLDERS` flag.

**Placeholder values are outdated**
- Lower `refresh-ticks` in `config.yml`.
- Check whether the hologram has the `DISABLE_UPDATING` flag.
- Check `updaterange` - the player may be too far for content updates.

**Placeholder works for some players but not others**
- Some expansions require the player to be online or have specific data. Check the expansion's documentation.
