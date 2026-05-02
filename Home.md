# dHolograms Wiki

Welcome to the **dHolograms** wiki - your complete reference for every feature of the plugin.

dHolograms is a lightweight, feature-rich hologram plugin for **Paper 1.21+** built entirely on modern Display entities. No armor stands, no packet tricks - just clean, native `TextDisplay` and `ItemDisplay` entities.

---

## Table of Contents

| Page | What's covered |
|---|---|
| [Installation & Setup](Installation) | Requirements, installation steps, first hologram |
| [Configuration](Configuration) | config.yml reference - storage, refresh rate, cooldowns |
| [Commands](Commands) | Every command and its arguments |
| [Line Types](Line-Types) | Text lines, Item lines, MiniMessage formatting |
| [Animations](Animations) | Rainbow, Wave, Burn, Typewriter, Scroll |
| [Click Actions](Click-Actions) | Action pipeline, all action tokens, examples |
| [Pages](Pages) | Multi-page holograms and per-player navigation |
| [Display Settings](Display-Settings) | Billboard, scale, background, facing, and more |
| [Flags](Flags) | Per-hologram behavior flags |
| [Tags](Tags) | Grouping and bulk-managing holograms |
| [Permissions](Permissions) | Node reference, per-hologram view permission, per-line permission |
| [PlaceholderAPI](PlaceholderAPI) | Placeholder support, refresh rate, update range |
| [Storage](Storage) | YML flat-file and MySQL backends |
| [Translations](Translations) | Language files, bundled languages, adding your own |
| [Developer API](Developer-API) | Using dHolograms in your own plugin |

---

## Quick Start

```
1. Drop dHolograms.jar into /plugins/
2. Start the server
3. Stand where you want the hologram and run:

   /dh create myhologram Hello, World!

4. Add more lines:

   /dh addline myhologram item:diamond
   /dh addline myhologram <gradient:aqua:gold>Fancy text!
```

That's it. See [Commands](Commands) for everything else.

---

## Getting Help

- Open an issue on [GitHub](https://github.com/dogetennant/dHolograms/issues)
- Run `/dh help` in-game for a paginated command list