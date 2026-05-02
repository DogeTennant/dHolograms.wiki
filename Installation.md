## Requirements

| Requirement | Version |
|---|---|
| Server software | Paper 1.21 or any Paper fork |
| Minecraft version | 1.21+ |
| Java | 21+ |
| PlaceholderAPI | 2.x - **optional** |

> **Spigot is not supported.** dHolograms uses the Paper-specific Display entity API.

---

## Installing the Plugin

1. Download `dHolograms.jar` from the [releases page](https://github.com/dogetennant/dHolograms/releases).
2. Place the file in your server's `plugins/` directory.
3. Start or restart your server (a `/reload` is **not** recommended for plugins that register entities).
4. The plugin will generate its default files:
   ```
   plugins/dHolograms/
   ├── config.yml
   └── translations/
       ├── en_us.yml
       └── cs_cz.yml
   ```

---

## Optional: PlaceholderAPI

If you want placeholders like `%player_name%` or `%server_online%` to work inside hologram text lines, install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) **before** starting the server. dHolograms detects it automatically on enable - no extra configuration needed.

---

## First Hologram

Stand at the position where you want the hologram and run:

```
/dh create welcome <gradient:gold:yellow><bold>Welcome to the Server!</bold></gradient>
```

This creates a hologram named `welcome` at your eye level with a gradient title line.

Add more lines:

```
/dh addline welcome <gray>You are player #%server_online%
/dh addline welcome item:golden_apple
```

View the hologram info:

```
/dh info welcome
```

---

## Updating the Plugin

1. Stop your server.
2. Replace the old `dHolograms.jar` with the new one.
3. Start the server.

Your `config.yml` and hologram data are preserved across updates. New config keys added in an update are written with their defaults without overwriting your existing values.

---

## Next Steps

- Configure storage and performance options → [Configuration](Configuration)
- Learn all available commands → [Commands](Commands)
- Set up click interactions → [Click Actions](Click-Actions)