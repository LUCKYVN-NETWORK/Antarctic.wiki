# Misc (`[misc.*]`)

All **5** `[misc.*]` modules in `antarctic.toml`.

---

## `[misc.disable-world-data-saving]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `worlds` | `list<string>` | `[]` | List of world names for which disk chunk and level data saving is disabled. |

---

## `[misc.privacy]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `redact-player-data` | `boolean` | `false` | When `true`, removes player IP addresses and exact coordinates from console logs. |

---

## `[misc.rebrand]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `server-mod-name` | `string` | `"Antarctic"` | Server brand name sent to clients in the `F3` debug screen. |
| `server-gui-name` | `string` | `"Antarctic Console"` | Window title used for the dedicated server Swing GUI. |

---

## `[misc.tps]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `include-5s-in-tps-command` | `boolean` | `false` | Include the 5-second rolling TPS average in `/tps` output while keeping `Bukkit.getTPS()` strictly `double[3]` for `1.12.2` plugin ABI compatibility. |

---

## `[misc.vanilla-username-check]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `remove-all-check` | `boolean` | `false` | Disable username character validation on login (use with caution). |
| `use-regex` | `boolean` | `false` | Validate login usernames against `regex` instead of vanilla ASCII bounds. |
| `regex` | `string` | `"^[a-zA-Z0-9_.]*$"` | Regex used when `use-regex` is enabled. |
| `enforce-skull` | `boolean` | `true` | Reject malformed skull owner names before profile lookup so `1.12.2` clients are never kicked. |
