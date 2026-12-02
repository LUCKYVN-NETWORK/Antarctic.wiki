# Concurrency &amp; Network (`[concurrency.*]`, `[network.*]`)

All **2** `[concurrency.*]` modules and **1** `[network.*]` module in `antarctic.toml`.

---

## `[concurrency.async-playerdata-saving]`

> [!WARNING]
> **Experimental:** Annotated with `@Experimental`. Enforces a read-after-write barrier on player rejoin.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | Save player data asynchronously off the main server thread. |

---

## `[concurrency.virtual-threads]`

Leverages OpenJDK 21 virtual threads (`Thread.ofVirtual()`) for blocking I/O pools.

| Key | Type | Default | Hot Reload | Description |
| :--- | :--- | :--- | :--- | :--- |
| `authenticator` | `boolean` | `true` | Yes | Use Java 21 virtual threads for the user authentication pool. |
| `chat-executor` | `boolean` | `true` | Yes | Use Java 21 virtual threads for asynchronous player chat processing. |
| `bukkit-async-scheduler` | `boolean` | `false` | **No** (`@HotReloadUnsupported`) | Use Java 21 virtual threads for Bukkit async scheduler tasks. Opt-in `false` avoids carrier-thread pinning on legacy `synchronized` plugins. |
| `profile-lookup` | `boolean` | `false` | **No** (`@HotReloadUnsupported`) | Use Java 21 virtual threads for `TileEntitySkull` profile/skin lookups. |

---

## `[network.deflate]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `compression-level` | `int` | `-1` | Deflate compression level used for packets and chunk/NBT saving. Valid values: `-1` (default), `0` (none), `1` (fastest) through `9` (maximum). Invalid values reset to `-1` with an error log. |
