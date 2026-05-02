dHolograms is fully localizable. Every message the plugin sends to players and the console is defined in a language YAML file. You can switch languages at runtime, add your own translations, or edit the bundled ones.

---

## Bundled Languages

| Code | Language |
|---|---|
| `en_us` | English (United States) |
| `cs_cz` | Czech |

---

## File Location

Language files live in:

```
plugins/dHolograms/translations/
├── en_us.yml
└── cs_cz.yml
```

They are extracted from the plugin jar to this folder on first startup.

---

## Setting the Language

In `config.yml`:

```yaml
language: en_us
```

Or switch at runtime without restarting:

```
/dh language cs_cz
```

Tab-completion for `/dh language` lists all `.yml` files present in the translations folder.

---

## Adding a New Language

1. Copy `en_us.yml` to a new file, e.g. `de_de.yml`.
2. Translate all values. **Do not change the keys** (left side of the `:`) - only the values (right side).
3. Set `language: de_de` in `config.yml`, or run `/dh language de_de`.

You do **not** need to restart the server after adding a new file - `/dh language <code>` loads it live.

---

## Translation File Format

Each entry is a key-value pair. Values support [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting tags.

Some entries contain placeholders in curly braces (e.g. `{name}`, `{count}`) - these are filled in at runtime and **must not be removed** from your translation.

**Example entries from `en_us.yml`:**

```yaml
hologram-created: "<green>Hologram <white>{name}</white> created."
hologram-not-found: "<red>Hologram <white>{name}</white> not found."
hologram-deleted: "<green>Hologram <white>{name}</white> deleted."
hologram-list-header: "<green>{count} hologram(s):"
hologram-list-entry: "  <white>{name} <gray>@ {world} {x} {y} {z}"
line-added: "<green>Line added to <white>{name}</white>."
no-permission: "<red>You do not have permission to do that."
```

---

## Contributing a Translation

If you've created a translation for a language not yet bundled, feel free to open a pull request on [GitHub](https://github.com/dogetennant/dHolograms/pulls) with your file. Please follow the existing file naming convention (`<lang>_<region>.yml`).
