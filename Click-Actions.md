Click actions let players interact with holograms by clicking on them. Each hologram can have up to four independent action pipelines - one per click type. Each pipeline is a semicolon-separated chain of action tokens that execute in sequence.

---

## Setting Up Click Actions

```
/dh click <name> set <type> <actions>
/dh click <name> clear [type|all]
```

**Click types:**

| Type | Trigger |
|---|---|
| `right` | Right-click the hologram |
| `left` | Left-click (hit) the hologram |
| `shift-right` | Sneak + right-click |
| `shift-left` | Sneak + left-click |

```
/dh click shop set right COMMAND:shop open
/dh click shop set shift-right MESSAGE:<red>You need VIP to access this!
/dh click shop clear right
/dh click shop clear all
```

---

## How Actions Work

Actions are a **semicolon-separated list** written as a single string. They execute **in order**, top to bottom.

```
PERMISSION:shop.use;MESSAGE:<green>Opening shop...;COMMAND:shop open
```

This example:
1. Checks if the player has `shop.use` - if not, stops immediately
2. Sends a message
3. Runs `/shop open` as the player

The special placeholder `{player}` in any action string is replaced with the clicking player's IGN at runtime.

---

## Click Cooldown

By default, a player can trigger click actions at most once every **10 ticks** (0.5 seconds). This prevents spam. Configure the cooldown in `config.yml`:

```yaml
holograms:
  click-cooldown-ticks: 10   # 0 = no cooldown
```

---

## Action Reference

### `PERMISSION:<node>`

**Checks a permission and aborts the chain if the player lacks it.** Nothing happens - no message is sent - so you can combine this with a `MESSAGE` before or after it as you see fit.

```
PERMISSION:vip.lounge
PERMISSION:admin.tools
```

---

### `MESSAGE:<text>`

Sends a [MiniMessage](https://docs.advntr.dev/minimessage/format.html)-formatted chat message to the player. Supports colors, gradients, bold, etc.

```
MESSAGE:<green>Welcome back, {player}!
MESSAGE:<gradient:red:gold><bold>You are not allowed here.
MESSAGE:<gray>Teleporting in 3 seconds…
```

---

### `SOUND:<key>[:<volume>:<pitch>]`

Plays a sound at the player's location. Use Minecraft sound event keys (e.g. `entity.experience_orb.pickup`).

```
SOUND:entity.experience_orb.pickup
SOUND:entity.player.levelup:1.0:1.0
SOUND:block.note_block.pling:1.0:2.0
SOUND:ui.button.click:0.5:1.5
```

| Part | Description | Default |
|---|---|---|
| `key` | Minecraft sound event key | required |
| `volume` | Float, 0.0-∞ | `1.0` |
| `pitch` | Float, 0.5-2.0 | `1.0` |

---

### `COMMAND:<cmd>`

Executes a command **as the player** (same as the player typing `/<cmd>` in chat). No `/` prefix needed.

```
COMMAND:shop open
COMMAND:warp spawn
COMMAND:kit starter
COMMAND:msg {player} You clicked!
```

---

### `CONSOLE:<cmd>`

Executes a command **as the console** (full server permissions). Use this for commands that require OP or that the player cannot run themselves.

```
CONSOLE:give {player} diamond 1
CONSOLE:eco give {player} 500
CONSOLE:lp user {player} group set vip
```

---

### `CONNECT:<server>`

Sends the player to another server on the BungeeCord/Velocity network. Requires BungeeCord or a compatible proxy.

```
CONNECT:lobby
CONNECT:skyblock
CONNECT:survival-1
```

---

### `TELEPORT:[world:]<x>:<y>:<z>[:<yaw>:<pitch>]`

Teleports the player to a location. The world is optional - omit it to teleport within the player's current world.

```
TELEPORT:100:64:-200                         ← same world
TELEPORT:nether:100:64:-200                  ← named world
TELEPORT:world_the_end:0:100:0               ← The End
TELEPORT:world:0:80:0:180:0                  ← with yaw and pitch
```

---

### `NEXT_PAGE[:<hologram>]`

Advances the player to the next page of a hologram. Without a hologram name, it targets the hologram being clicked. With a name, it targets another hologram.

```
NEXT_PAGE
NEXT_PAGE:tutorial
```

---

### `PREV_PAGE[:<hologram>]`

Goes back to the previous page.

```
PREV_PAGE
PREV_PAGE:tutorial
```

---

### `PAGE:[<hologram>:]<#>`

Jumps directly to a specific page by number (1-indexed).

```
PAGE:1           ← jump to page 1 of this hologram
PAGE:3           ← jump to page 3
PAGE:tutorial:2  ← jump to page 2 of a different hologram
```

---

## Combining Actions

Actions chain freely. Some useful patterns:

**Permission gate with feedback:**
```
PERMISSION:vip.access;MESSAGE:<green>Welcome to VIP!;COMMAND:vip open
```

If the player lacks `vip.access`, the chain stops - they see no message and the command does not run.

**Sound + message + command:**
```
SOUND:ui.button.click:1.0:1.2;MESSAGE:<aqua>Teleporting to spawn...;COMMAND:spawn
```

**Cross-server portal:**
```
SOUND:entity.enderman.teleport;MESSAGE:<light_purple>Connecting to Lobby...;CONNECT:lobby
```

**Multi-page navigation buttons:**
```
# Shift-right = next, Shift-left = previous
/dh click guide set shift-right NEXT_PAGE
/dh click guide set shift-left PREV_PAGE

# Or jump to a specific page on another hologram
/dh click menu set right PAGE:main_menu:1
```

**Admin-only console command:**
```
/dh click staff set right PERMISSION:staff.tools;CONSOLE:staffmode {player}
```

**Give reward on click:**
```
/dh click daily set right CONSOLE:give {player} diamond 3;MESSAGE:<yellow>You claimed your daily diamonds!;SOUND:entity.player.levelup
```

---

## Clearing Click Actions

```
/dh click shop clear right          ← remove only the right-click action
/dh click shop clear shift-right    ← remove only shift-right
/dh click shop clear all            ← remove all four click types
```

When all click actions are cleared, the invisible interaction entity that registers clicks is automatically despawned.

---

## Disabling Click Actions

Use the [`DISABLE_ACTIONS`](Flags) flag to temporarily disable all click processing for a hologram without clearing the configured actions:

```
/dh flag myhologram add DISABLE_ACTIONS
/dh flag myhologram remove DISABLE_ACTIONS
```
