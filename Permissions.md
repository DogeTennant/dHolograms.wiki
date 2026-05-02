dHolograms has three layers of permission control: a global admin node for commands, a per-hologram view permission, and per-line view permissions.

---

## Admin Permission

| Node | Description | Default |
|---|---|---|
| `dholograms.admin` | Full access to all `/dh` commands | OP |

This is the only command permission node. There is intentionally no granular per-subcommand permission system - admins either have full control or none.

Assign with your permission plugin:
```
/lp user Steve permission set dholograms.admin true
/lp group admin permission set dholograms.admin true
```

---

## Per-Hologram View Permission

You can restrict an entire hologram to players who hold a specific permission node. Players without the node simply don't see the hologram at all - it's as if it doesn't exist for them.

### Setting a View Permission

```
/dh display <name> permission <node>
```

```
/dh display vip_lounge permission vip.access
/dh display staff_info permission staff.view
/dh display donator_shop permission rank.donator
```

### Removing a View Permission

```
/dh display <name> permission none
```

### Checking the Current Permission

```
/dh info <name>
```

The view permission (or `<none>`) is shown in the info output.

### How It Works

The permission check runs every `refresh-ticks` interval when the server re-evaluates visibility for all nearby players. If a player is granted or revoked the permission mid-session, the hologram will appear or disappear for them on the next refresh cycle (default: within 1 second).

---

## Per-Line View Permission

Individual lines within a hologram can each have their own permission node. Only players with the node see that specific line - other players see the rest of the hologram normally.

### Setting a Line Permission

```
/dh linepermission <name> <line#> <node>
```

```
/dh linepermission shop 3 vip.prices    ← line 3 only visible to VIPs
/dh linepermission shop 5 admin.cost    ← line 5 only visible to admins
```

### Removing a Line Permission

Omit the node argument:

```
/dh linepermission shop 3
```

### Checking a Line Permission

```
/dh lineinfo <name> <line#>
```

If a view permission is set, it appears in the output.

### Use Cases

**Tiered pricing display:**
```
# Everyone sees the item name
/dh addline shop <bold>Diamond Sword

# Default price for everyone
/dh addline shop Price: <yellow>$500

# VIP price - only VIPs see this line
/dh addline shop <green>VIP Price: <yellow>$350
/dh linepermission shop 3 vip.discount

# Admin cost info - only admins see this line
/dh addline shop <red>Cost: $50
/dh linepermission shop 4 shop.admin
```

**Staff-only line in a public hologram:**
```
/dh addline announcement <bold>Server Event Tonight!
/dh addline announcement Starts at 8PM UTC
/dh addline announcement <red>[STAFF] Contact event@server.com for setup
/dh linepermission announcement 3 staff.team
```

---

## Interaction Between Permission Layers

| Scenario | Result |
|---|---|
| Hologram view permission not met | Player cannot see the hologram at all - no lines visible |
| Hologram view permission met, line permission not met | Player sees hologram, but not that individual line |
| No permissions set anywhere | All players within range can see everything |

The hologram-level permission check runs first. If a player fails it, individual line permissions are never evaluated for them.

---

## Show/Hide Override

`/dh show` and `/dh hide` provide a direct per-player override independent of permissions:

```
/dh hide announcements Steve    ← Steve can't see it even if he has permission
/dh show vip_lounge NewPlayer   ← NewPlayer sees it even without the permission
```

This override persists for the player's current session. It is cleared when the player disconnects or when the hologram is reloaded.