The main configuration file is located at `plugins/dHolograms/config.yml`. It is generated automatically on first start with all defaults applied.

---

## Full Reference

```yaml
# Language file to use.
# Must match a file name (without .yml) inside plugins/dHolograms/translations/.
# Bundled: en_us, cs_cz
language: en_us

storage:
  # Storage backend.
  # Options: yml  |  mysql
  type: yml

  # MySQL settings - only used when type is set to mysql.
  mysql:
    host: localhost
    port: 3306
    database: dholograms
    username: root
    password: ''
    # HikariCP connection pool size.
    pool-size: 5
    # Time (ms) to wait for a connection before failing.
    connection-timeout: 30000
    # Time (ms) an idle connection is kept open.
    idle-timeout: 600000
    # Maximum lifetime (ms) of any connection.
    max-lifetime: 1800000

holograms:
  # How often (in ticks) to push PlaceholderAPI updates to nearby players
  # and re-check hologram visibility.
  # 20 ticks = 1 second.  Lower = more responsive.  Higher = less CPU.
  refresh-ticks: 20

  # Default view distance (blocks) assigned to newly created holograms.
  # Can be changed per-hologram with /dh display <name> range <blocks>.
  default-range: 64.0

  # Default vertical gap (blocks) between lines on newly created holograms.
  # Can be changed per-hologram with /dh display <name> lineheight <value>.
  default-line-height: 0.3

  # Minimum ticks between click-action executions per player.
  # Prevents spam-clicking. Set to 0 to disable.
  click-cooldown-ticks: 10
```

---

## Key Settings Explained

### `language`

Controls which translation file is loaded at startup. You can also change language at runtime without restarting:

```
/dh language cs_cz
```

See [Translations](Translations) for adding your own language.

---

### `storage.type`

Set to `yml` (default) for flat-file storage - each hologram gets its own `.yml` file in `plugins/dHolograms/holograms/`. Set to `mysql` and fill in the credentials to use a MySQL database instead. See [Storage](Storage) for full details.

---

### `holograms.refresh-ticks`

This controls two things at once:

1. **PAPI refresh** - how often placeholder values are pushed to players nearby a hologram.
2. **Visibility re-check** - how often the server checks whether players have entered or left a hologram's range.

On busy servers with many holograms and placeholders, raising this (e.g. to `40` or `60`) reduces CPU load at the cost of slightly delayed updates.

Individual holograms can opt out of refreshing entirely with the [`DISABLE_UPDATING`](Flags) flag.

---

### `holograms.default-range`

Newly created holograms use this as their view distance. Existing holograms are unaffected when you change this value. To adjust a specific hologram after creation, use:

```
/dh display myhologram range 32
```

---

### `holograms.click-cooldown-ticks`

Prevents players from firing click actions faster than this interval. At the default of `10` ticks (0.5 seconds), a player can trigger at most 2 click actions per second. Set to `0` to remove the cooldown entirely.

---

## Applying Changes

After saving `config.yml`, run:

```
/dh reload
```

This reloads the config, switches language if needed, and respawns all holograms without a server restart.