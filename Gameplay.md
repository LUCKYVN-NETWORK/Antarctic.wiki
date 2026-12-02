# Gameplay (`[gameplay.*]`)

All **9** `[gameplay.*]` modules in `antarctic.toml`. Defaults preserve vanilla `1.12.2` behavior.

---

## `[gameplay.chunk-overload-dupe]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `allow` | `boolean` | `false` | Allows chunk-overload rollback behavior where oversized chunks (`> 1 MB`) are not saved to disk (authentic `1.12.2` anarchy book-dupe). Keep `false` to prevent chunk rollback and item duplication. |
| `log` | `boolean` | `false` | Logs chunk overload dupe attempts when triggered. |

---

## `[gameplay.collisions]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `only-player-pushable` | `boolean` | `false` | When `true`, only players can push entities and be pushed, eliminating quadratic mob-push checks in dense farms. |

---

## `[gameplay.death-item-drop-knockback]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `drop-around` | `boolean` | `true` | Scatter dropped items around the player on death. |
| `horizontal-force` | `double` | `0.5` | Maximum horizontal scatter speed on death item drops. |
| `vertical-force` | `double` | `0.2` | Vertical upward velocity on death item drops. |

---

## `[gameplay.knockback]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `snowball-knockback-players` | `boolean` | `false` | Allow snowballs to deal `0.0001F` knockback damage to players (honoring `EntityDamageByEntityEvent` cancellation). |
| `egg-knockback-players` | `boolean` | `false` | Allow thrown eggs to deal `0.0001F` knockback damage to players (honoring `EntityDamageByEntityEvent` cancellation). |
| `can-player-knockback-zombie` | `boolean` | `true` | Allow players to knock back zombies when damaging them. |

---

## `[gameplay.merge-checks]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | Optimize inventory merge checks by testing stackability and counts before expensive NBT comparisons. |

---

## `[gameplay.player]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `max-use-item-distance` | `double` | `8.0` | Maximum distance (in blocks) for `UseItem` block-change resync packets. Prevents NoCom remote chunk loading. Set `<= 0` to disable the distance cap. |

---

## `[gameplay.spawner-settings]`

Master toggle and per-rule overrides for mob spawners. Keep `enabled = false` for strict vanilla `1.12.2` spawner behavior.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | Enable custom mob spawner check toggles and overrides. |
| `check-for-nearby-players` | `boolean` | `true` | Require a nearby player within `requiredPlayerRange` to tick the spawner. |
| `check-for-max-nearby-entities` | `boolean` | `true` | Enforce `maxNearbyEntities` cap around the spawner. |
| `check-for-light-level` | `boolean` | `true` | Enforce light-level spawn checks for spawner-created monsters. |
| `check-for-block-collision` | `boolean` | `true` | Enforce block/entity collision checks at the spawner spawn position. |
| `check-for-water` | `boolean` | `true` | Disallow spawner placement inside liquid blocks for land mobs. |
| `check-for-spawn-rules` | `boolean` | `true` | Enforce `EntityInsentient.P()` spawn rule checks on spawner mobs. |
| `min-spawn-delay-override` | `int` | `-1` | Override spawner `minSpawnDelay` when `>= 0` (`-1` uses spawner NBT). |
| `max-spawn-delay-override` | `int` | `-1` | Override spawner `maxSpawnDelay` when `>= 0` (`-1` uses spawner NBT). |
| `spawn-count-override` | `int` | `-1` | Override spawner `spawnCount` when `> 0` (`-1` uses spawner NBT). |
| `max-nearby-entities-override` | `int` | `-1` | Override spawner `maxNearbyEntities` when `>= 0` (`-1` uses spawner NBT). |
| `required-player-range-override` | `int` | `-1` | Override spawner `requiredPlayerRange` when `> 0` (`-1` uses spawner NBT). |
| `spawn-range-override` | `int` | `-1` | Override spawner `spawnRange` when `> 0` (`-1` uses spawner NBT). |

---

## `[gameplay.tripwire]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `allow-tripwire-dupe` | `boolean` | `true` | Allow vanilla `1.12.2` tripwire hook duplication behavior. Set `false` to verify hook blocks before updating state. |

---

## `[gameplay.world]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `ice-and-snow-chance` | `int` | `16` | Inverse chance (`1 in N`) per chunk tick to form ice and snow (`<= 0` disables). |
