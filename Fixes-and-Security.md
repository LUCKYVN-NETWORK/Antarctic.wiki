# Fixes &amp; Security (`[fixes.*]`)

All **5** `[fixes.*]` modules in `antarctic.toml`.

---

## `[fixes.books]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enable-books` | `boolean` | `true` | When `false`, book editing and signing packets are rejected unless the player has the `antarctic.usebooks` permission. |

---

## `[fixes.log4j-exploit]`

Native Log4j lookup / Log4Shell (`${jndi:...}`) protection for both the server and unpatched `1.12.2` clients.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Master toggle for native Log4j lookup protection. |
| `block-inbound-chat` | `boolean` | `true` | Block inbound chat and command packets containing Log4j lookup expressions before dispatch. |
| `sanitize-outbound-chat` | `boolean` | `true` | Defang Log4j lookup expressions in outbound chat and kick/disconnect JSON components to protect unpatched `1.12.2` clients. |
| `sanitize-inbound-sign-and-anvil` | `boolean` | `true` | Defang Log4j lookup expressions in inbound sign edit and anvil rename packets. |
| `kick-on-exploit` | `boolean` | `false` | Disconnect players who send a Log4j lookup exploit payload in chat or commands. |
| `log-blocked-attempts` | `boolean` | `true` | Log a sanitized warning (without the raw payload) when a Log4j exploit attempt is blocked or defanged. |

---

## `[fixes.map-decorations]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `limit` | `int` | `25` | Maximum number of custom decorations (banners, frames, etc.) allowed on a `WorldMap` to mitigate marker-packing lag/crash exploits. Player, monument, and mansion icons are exempted. |

---

## `[fixes.piston-duplication]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `allow-piston-duplication` | `boolean` | `true` | Allow vanilla `1.12.2` piston rail/carpet/TNT self-duplication mechanics. Set `false` to re-verify block state snapshots during piston moves. |

---

## `[fixes.vanilla-bug-fix]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `mc-301114-combat-tracker-memory-leak` | `boolean` | `false` | Evict oldest `CombatEntry` records from `CombatTracker` once `mc-301114-max-combat-entries` is exceeded, preventing unbounded memory growth on long-lived mobs/players while preserving the latest killer and death message. |
| `mc-301114-max-combat-entries` | `int` | `10240` | Maximum `CombatEntry` records retained per `CombatTracker` when enabled. **Validation:** must be `>= 64`. |
