dHolograms supports two storage backends. Both store the same data - all hologram properties, lines, pages, display settings, animations, click actions, flags, and tags.

---

## YML (Default)

Hologram data is stored as flat YAML files. Each hologram gets its own `.yml` file inside `plugins/dHolograms/holograms/`.

```
plugins/dHolograms/
└── holograms/
    ├── welcome.yml
    ├── shop_diamond.yml
    └── tutorial.yml
```

### Enabling YML

```yaml
# config.yml
storage:
  type: yml
```

### Advantages

- Zero setup - works immediately on a fresh install.
- Files are human-readable and can be hand-edited while the server is offline.
- Easy to back up - copy the `holograms/` folder.
- No external dependencies.

### Notes

- Edits to `.yml` files while the server is running are **not** picked up automatically. Use `/dh reload` after editing files by hand.
- Do not edit files while the server is running to avoid data races.

---

## MySQL

All hologram data is stored in a single MySQL table (`dholograms`). The table is created automatically on first startup if it does not exist.

### Enabling MySQL

```yaml
# config.yml
storage:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: dholograms
    username: root
    password: 'yourpassword'
    pool-size: 5
    connection-timeout: 30000
    idle-timeout: 600000
    max-lifetime: 1800000
```

### Connection Pool Settings

dHolograms uses **HikariCP** for connection pooling.

| Setting | Description | Default |
|---|---|---|
| `pool-size` | Maximum number of open connections in the pool | `5` |
| `connection-timeout` | Time (ms) to wait for a connection before throwing | `30000` |
| `idle-timeout` | Time (ms) an idle connection is kept before being closed | `600000` |
| `max-lifetime` | Maximum lifetime (ms) of any connection in the pool | `1800000` |

For most servers, the defaults are fine. On networks with a shared MySQL host and many concurrent plugins, you may want to reduce `pool-size` to `2` or `3`.

### Advantages

- Shared across multiple servers - useful for BungeeCord/Velocity networks where you want the same holograms on every node.
- Easier bulk management via SQL queries.
- Works well with automated backups of the database.

### Fallback Behavior

If MySQL initialization fails (wrong credentials, unreachable host, etc.), dHolograms logs an error and **falls back to YML storage** automatically. This ensures the server stays online even if the database is temporarily unavailable.

---

## Switching Backends

There is no automatic migration tool between YML and MySQL. To switch:

1. Stop the server.
2. Change `storage.type` in `config.yml`.
3. Manually re-create your holograms, or use the `/dh clone` approach from the new backend.

If you need a migration, you can export hologram data from the YML files and insert rows into MySQL manually.

---

## Backup Recommendations

**YML:** Back up the entire `plugins/dHolograms/` folder.

**MySQL:** Use `mysqldump` or your database provider's backup tooling:
```bash
mysqldump -u root -p dholograms > dholograms_backup.sql
```

Automating nightly backups is strongly recommended for production servers.