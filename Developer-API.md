dHolograms exposes a clean public API through the `DHologramsAPI` class. Other plugins can use it to create, retrieve, modify, and delete holograms programmatically without touching any internal classes.

---

## Dependency Setup

Add dHolograms as a soft (or hard) dependency in your `plugin.yml`:

```yaml
# Soft dependency - your plugin works even if dHolograms isn't installed
softdepend:
  - dHolograms

# Hard dependency - your plugin requires dHolograms to load
depend:
  - dHolograms
```

### Maven

```xml
<dependency>
  <groupId>com.dogetennant</groupId>
  <artifactId>dHolograms</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
```

### Gradle

```groovy
compileOnly 'com.dogetennant:dHolograms:1.0.0'
```

---

## Checking Availability

If you use a soft dependency, always check that dHolograms is loaded before calling the API:

```java
if (Bukkit.getPluginManager().getPlugin("dHolograms") != null) {
    // Safe to use DHologramsAPI
}
```

---

## API Reference

All methods are static and available from `com.dogetennant.dholograms.api.DHologramsAPI`.

### Creating a Hologram

```java
import com.dogetennant.dholograms.api.DHologramsAPI;
import com.dogetennant.dholograms.hologram.Hologram;
import org.bukkit.Location;

Location loc = player.getLocation();
Hologram h = DHologramsAPI.createHologram("my_hologram", loc);
```

Throws `IllegalArgumentException` if a hologram with that name already exists.

---

### Retrieving a Hologram

```java
// Returns null if not found
Hologram h = DHologramsAPI.getHologram("my_hologram");

if (h != null) {
    // work with it
}
```

---

### Checking Existence

```java
boolean exists = DHologramsAPI.hologramExists("my_hologram");
```

---

### Getting All Holograms

```java
Collection<Hologram> all = DHologramsAPI.getAllHolograms();

for (Hologram h : all) {
    System.out.println(h.getName() + " @ " + h.getLocation());
}
```

---

### Deleting a Hologram

```java
DHologramsAPI.deleteHologram("my_hologram");
```

This despawns the hologram entities, removes it from the manager, and deletes it from storage.

---

### Saving After Modifications

After modifying a hologram programmatically, call `saveHologram` to persist the changes:

```java
Hologram h = DHologramsAPI.getHologram("my_hologram");
if (h != null) {
    h.setTag("events");
    DHologramsAPI.saveHologram(h);
}
```

---

### Accessing the Hologram Manager

For advanced use cases, you can access the full `HologramManager`:

```java
HologramManager manager = DHologramsAPI.getHologramManager();
```

---

## Working with Holograms

Once you have a `Hologram` reference, you can interact with it through its public methods.

### Adding Lines

```java
import com.dogetennant.dholograms.hologram.line.TextLine;
import com.dogetennant.dholograms.hologram.line.ItemLine;

// Text line
TextLine text = new TextLine(hologram, hologram.getLines().size(), "<green>Hello!", 0.0);
hologram.addLine(text);

// Item line
ItemLine item = new ItemLine(hologram, hologram.getLines().size(), "diamond", 0.0);
item.setRotationSpeed(3.0f);
item.setBobAmplitude(0.08f);
hologram.addLine(item);
```

### Moving a Hologram

```java
hologram.setLocation(newLocation);
hologram.reload();
```

### Showing/Hiding from a Player

```java
hologram.showTo(player);
hologram.hideFrom(player);
boolean visible = hologram.isVisibleTo(player);
```

### Setting Click Actions

```java
// Action string uses the same semicolon-separated format as the command
hologram.setClickAction("RIGHT", "MESSAGE:<green>Clicked!;COMMAND:warp spawn");
hologram.setClickAction("LEFT", "SOUND:entity.experience_orb.pickup");
hologram.clearClickAction("LEFT");
hologram.clearAllClickActions();
```

### Managing Flags

```java
import com.dogetennant.dholograms.hologram.HologramFlag;

hologram.addFlag(HologramFlag.DISABLE_ACTIONS);
hologram.removeFlag(HologramFlag.DISABLE_ANIMATIONS);
boolean hasFlag = hologram.hasFlag(HologramFlag.DISABLE_UPDATING);
Set<HologramFlag> flags = hologram.getFlags();
```

### Setting a View Permission

```java
hologram.setViewPermission("myplugin.viewholo");
hologram.setViewPermission(null); // remove permission
```

### Tags

```java
hologram.setTag("my_category");
String tag = hologram.getTag(); // null if none
```

### Pages

```java
int pageCount = hologram.getPageCount();
hologram.addPage();
hologram.removePage(1); // 0-indexed internally
List<HologramLine> page = hologram.getPage(0);

// Per-player page control
hologram.setViewerPage(player, 1); // 0-indexed
hologram.nextPage(player);
hologram.prevPage(player);
```

---

## Full Example

```java
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        if (Bukkit.getPluginManager().getPlugin("dHolograms") == null) return;
        createAnnouncement();
    }

    private void createAnnouncement() {
        String name = "announcement";
        if (DHologramsAPI.hologramExists(name)) {
            DHologramsAPI.deleteHologram(name);
        }

        Location loc = new Location(Bukkit.getWorld("world"), 0, 80, 0);
        Hologram h = DHologramsAPI.createHologram(name, loc);

        TextLine title = new TextLine(h, 0, "<gradient:gold:yellow><bold>Server Announcement", 0.0);
        h.addLine(title);

        TextLine body = new TextLine(h, 1, "<white>Maintenance tonight at 10PM UTC", 0.0);
        h.addLine(body);

        h.setTag("announcements");
        h.setClickAction("RIGHT", "MESSAGE:<aqua>Reminder set!");
        DHologramsAPI.saveHologram(h);
    }
}
```

---

## Notes

- The API throws `IllegalStateException` if called before dHolograms is enabled or after it is disabled.
- All `Hologram` objects are live references - changes take effect immediately on the spawned entities.
- Always call `DHologramsAPI.saveHologram(h)` after modifications you want to persist across restarts.