# Optimizations (`[optimizations.*]`)

All **23** `[optimizations.*]` modules in `antarctic.toml`.

---

## `[optimizations.armour-stands]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | Skips movement processing on armor stands to save CPU. Keep `false` to preserve vanilla physics and piston interactions. |

---

## `[optimizations.chunk-loading]`

| Key | Type | Default | Validation | Description |
| :--- | :--- | :--- | :--- | :--- |
| `max-stage2-millis-per-tick` | `int` | `0` | `>= 0` | Maximum wall-clock ms/tick finalizing async loaded chunks (ChunkIO Stage 2) on the main thread. Always processes at least 1 chunk/tick. `0` disables the budget (Paper parity); `8`–`12` smooths join/teleport storms. |
| `max-stage2-chunk-loads-per-tick` | `int` | `0` | `>= 0` | Maximum asynchronously loaded chunks finalized per tick on the main thread. Always processes at least 1 chunk/tick. `0` = unlimited. |

---

## `[optimizations.chunk-memory]`

| Key | Type | Default | Validation | Description |
| :--- | :--- | :--- | :--- | :--- |
| `initial-chunk-map-capacity` | `int` | `256` | `>= 16` | Initial capacity for per-world `ChunkProviderServer.chunks` maps (down from vanilla/Paper `8192`). |
| `trim-interval-ticks` | `int` | `600` | `>= 0` | Ticks between periodic backing-table `.trim()` checks on chunk maps and queues (`0` disables). |
| `idle-world-unload-immediately` | `boolean` | `false` | &mdash; | Worlds with zero online players bypass `delay-chunk-unloads-by` and `chunk-gc.load-threshold` so unpinned chunks unload promptly. Honors `keepSpawnInMemory` and `ChunkUnloadEvent`. |
| `idle-world-gc-period` | `int` | `200` | `>= 0` | Chunk GC interval in ticks for empty worlds when `idle-world-unload-immediately` is `true`. |
| `share-uniform-nibble-arrays` | `boolean` | `true` | &mdash; | Share immutable copy-on-write 2048-byte backing buffers for uniform `0x00` and `0xFF` `NibbleArray`s. Detaches automatically on mutation or `asBytes()` access. |

---

## `[optimizations.dab]`

Transient **Dynamic Activation of Brain** (goal AI throttling) for distant mobs. Never sets `NoAI` or mutates NBT/`DataWatcher`.

| Key | Type | Default | Range / Clamping | Description |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | &mdash; | Master toggle for DAB goal AI throttling. |
| `start-distance` | `int` | `12` | `>= 0` | Distance in blocks from nearest player within which mobs always run full AI every tick. |
| `max-tick-freq` | `int` | `20` | `>= 1` | Maximum interval (in ticks) between AI updates for very distant mobs. |
| `activation-dist-mod` | `int` | `8` | `1`..`30` | Right-shift divisor on squared distance when computing DAB tick frequency (`freq = distSq >> mod`). |
| `dont-enable-if-in-water` | `boolean` | `false` | &mdash; | Exempt mobs currently in water from DAB AI throttling. |
| `blacklisted-entities` | `list<string>` | `["villager", "iron_golem", "zombie_pigman"]` | &mdash; | `1.12.2` entity keys exempt from DAB throttling. |

---

## `[optimizations.dont-save-entity]`

Safe no-metadata filters to skip serializing transient entities on chunk unload.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `dont-save-primed-tnt` | `boolean` | `false` | Skip saving unmodified primed TNT (no source, default yield/non-incendiary, no metadata/tags). |
| `dont-save-falling-block` | `boolean` | `false` | Skip saving unmarked falling blocks (excluding anvils, dragon eggs, and tile-entity blocks like chests/shulkers). |
| `dont-save-non-pickup-arrows` | `boolean` | `false` | Skip saving non-pickup, non-tipped, unmarked arrows. |
| `dont-save-throwables` | `boolean` | `false` | Skip saving unmarked disposable throwables (snowballs, eggs, small fireballs, llama spit; never ender pearls or potions). |

---

## `[optimizations.entity-goal]`

Sub-table `[optimizations.entity-goal.start-tick-chance]`: probability (`0.0`–`1.0`) per tick to run goal `.a()` start checks. `-1.0` preserves vanilla roll.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `start-tick-chance.nearest-attackable-target` | `double` | `-1.0` | Start-tick probability for `PathfinderGoalNearestAttackableTarget.a()`. |
| `start-tick-chance.avoid-target` | `double` | `-1.0` | Start-tick probability for `PathfinderGoalAvoidTarget.a()`. |
| `start-tick-chance.tempt` | `double` | `-1.0` | Start-tick probability for `PathfinderGoalTempt.a()` when not already tempting. |
| `start-tick-chance.follow-parent` | `double` | `-1.0` | Start-tick probability for `PathfinderGoalFollowParent.a()`. |
| `start-tick-chance.enderman-look-for-player` | `double` | `-1.0` | Start-tick probability for `EntityEnderman` look-for-player goal. |

---

## `[optimizations.entity-physics-guard]`

Opt-in guard against stacked-entity and water-column physics lag machines (e.g., 5k–10k bouncing armor stands).

| Key | Type | Default | Clamping | Description |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | &mdash; | Master toggle for stacked-entity physics guard. |
| `slice-check-threshold` | `int` | `48` | `>= 1` | Minimum entities in a `16x16x16` chunk slice before running `O(S)` cell density detection. |
| `soft-cell-threshold` | `int` | `24` | `>= 1` | Entities in one block cell before overriding EAR water/air immunity and throttling physics ticks. |
| `throttled-physics-interval` | `int` | `10` | `>= 1` | Physics tick interval (`1 in N` ticks) for non-exempt entities in soft-throttled cells. |
| `splash-suppress-threshold` | `int` | `12` | `>= 0` | Cell density at which water splash/bubble particle &amp; sound spam in `Entity.ar()` is suppressed (`0` disables). |
| `hard-cell-cull-threshold` | `int` | `0` | `>= 0` | Cell density at which `hard-action` engages (`0` disables). |
| `hard-action` | `string` | `"freeze"` | `"freeze"` \| `"cull"` | Action when `hard-cell-cull-threshold` is exceeded (`"freeze"` skips physics; `"cull"` kills excess entities). |
| `exempt-plugin-metadata` | `boolean` | `true` | &mdash; | Exempt entities with Bukkit plugin metadata (`Entity#setMetadata`) from throttling and culling. |

---

## `[optimizations.farm-ai-culling]`

Opt-in AI culling for crowded farm slices/chunks/regions with hysteresis auto-resume. Never sets `NoAI`.

| Key | Type | Default | Clamping | Description |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | &mdash; | Master toggle for crowded farm AI culling. |
| `slice-threshold` | `int` | `32` | `>= 0` | Insentient mob count in a `16x16x16` chunk slice to engage culling (`0` disables). |
| `chunk-threshold` | `int` | `64` | `>= 0` | Insentient mob count in a full chunk to engage culling (`0` disables). |
| `region-threshold` | `int` | `0` | `>= 0` | Insentient mob count across a loaded `3x3` chunk region to engage culling (`0` disables). |
| `resume-ratio` | `double` | `0.75` | `0.0`..`1.0` | Hysteresis ratio below threshold at which full AI resumes automatically. |
| `culled-ai-tick-interval` | `int` | `0` | `>= 0` | AI tick interval while crowded (`0` suspends goal AI until count drops; `> 0` runs 1 AI tick per `N` ticks). |
| `allow-float-in-water` | `boolean` | `true` | &mdash; | Allow culled mobs to run `goalFloat` when in water so grinders and water streams keep working. |
| `exempt-villagers` | `boolean` | `true` | &mdash; | Never cull villager AI so trading halls keep working normally. |
| `wake-on-hurt-ticks` | `int` | `40` | `>= 0` | Temporarily wake culled mobs for this many ticks when damaged. |

---

## `[optimizations.growth]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `cactus-check-survival` | `boolean` | `false` | Pre-check whether a growing cactus can survive at the target block before placing and immediately breaking it (avoids block/light churn). |

---

## `[optimizations.hopper]`

| Key | Type | Default | Clamping | Description |
| :--- | :--- | :--- | :--- | :--- |
| `throttle-when-full-skip-ticks` | `int` | `8` | `>= 0` | Cooldown ticks applied when a hopper fails to push/pull into a full container (when `paper.yml` `cooldown-hopper-when-full` is enabled; `0` falls back to `spigot.hopper-transfer`). |

---

## `[optimizations.inventory]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `only-tick-items-in-hand` | `boolean` | `false` | Only run per-tick `Item.a()` updates on the player's mainhand and offhand items (preserves `ItemWorldMap` updates). |

---

## `[optimizations.lighting]`

| Key | Type | Default | Validation | Description |
| :--- | :--- | :--- | :--- | :--- |
| `defer-light-updates` | `boolean` | `true` | &mdash; | Remember light checks when the `3x3` chunk neighborhood is not fully loaded and replay them once neighbors load. Set `false` for strict vanilla behavior. |
| `deferred-light-updates-per-tick` | `int` | `1024` | `>= 1` | Maximum deferred light checks replayed per world per tick. |
| `deferred-light-max-entries` | `int` | `262144` | `>= 1` | Maximum deferred light checks remembered per world before dropping excess. |
| `async-bulk-relight` | `boolean` | `false` | &mdash; | Master toggle for the asynchronous bulk relight service and post-apply light enforcer on immutable snapshots. |
| `async-relight-threads` | `int` | `0` | `>= 0` | Worker thread count per world for async relight (`0` = `clamp(availableProcessors / 2, 1, 4)`). |
| `relight-snapshot-budget-ms` | `int` | `5` | `>= 1` | Maximum main-thread ms/world/tick spent snapshotting chunks for async relight. |
| `relight-apply-budget-ms` | `int` | `2` | `>= 1` | Maximum main-thread ms/world/tick spent applying and verifying finished async relight results. |
| `auto-relight-deferred-threshold` | `int` | `512` | `>= 0` | Convert a chunk's deferred light backlog into one async relight request once it exceeds this count (`0` disables). |
| `verify-after-relight` | `boolean` | `true` | &mdash; | Run automatic border shell verification (`LightChecker.Scope.BORDER`) after every async relight apply and repair boundary inconsistencies. |
| `max-relight-chunks-per-request` | `int` | `4096` | `>= 1` | Maximum chunks accepted in a single `World#relightChunks` API call. |
| `save-after-relight` | `boolean` | `false` | &mdash; | Mark relit chunks immediately eligible for the next incremental autosave slot. |

---

## `[optimizations.mob-spawning]`

| Key | Type | Default | Validation / Clamping | Description |
| :--- | :--- | :--- | :--- | :--- |
| `precheck-light-mode` | `string` | `"single-roll"` | `"single-roll"` \| `"deterministic"` \| `"off"` | Pre-construction spawn rejection in `SpawnerCreature` before allocating `14.9 KiB` `EntityInsentient` instances (`"single-roll"`, `"deterministic"`, or `"off"`). |
| `support-first-spawn-filtering` | `boolean` | `true` | &mdash; | Check solid support / water block at candidate position before scanning players or querying biome/structure spawn tables. |
| `eligible-chunk-initial-capacity` | `int` | `1024` | `>= 64` | Initial capacity for `SpawnerCreature`'s reusable `LongOpenHashSet` + `LongArrayList` chunk buffers. |
| `eligible-chunk-trim-factor` | `int` | `4` | `0` or `>= 2` | Shrink reusable chunk buffers when capacity exceeds `active_chunks * factor` (`0` disables). |
| `spawner-idle-player-check-interval` | `int` | `1` | `>= 1` | Ticks between nearby-player activation checks for idle mob spawners (`1` = vanilla every-tick). |
| `spawner-failed-attempt-backoff-ticks` | `int` | `0` | `>= 0` | Extra delay ticks when an active spawner completes all attempts with zero spawns (`0` = vanilla). |
| `per-player-mob-spawns` | `boolean` | `false` | &mdash; | Opt-in Paper `1.14+` per-player local mob-cap engine adapted for `1.12.2`. |
| `per-player-mob-count-radius-chunks` | `int` | `0` | `>= 0` | Chunk radius around each player for local mob counts (`0` auto-derives `max(mobSpawnRange, ceil(sqrt(hardDespawnDistance) / 16))`). |
| `throttle-mob-spawning.enabled` | `boolean` | `false` | &mdash; | Throttle natural mob spawning in chunks with repeated failed attempts per `EnumCreatureType`. |
| `throttle-mob-spawning.monster.min-failed-attempts` | `int` | `8` | `>= 1` | Failed `MONSTER` attempts before throttling. |
| `throttle-mob-spawning.monster.spawn-chance` | `int` | `25` | `1`..`100` | Percentage chance to attempt `MONSTER` spawning once throttled. |
| `throttle-mob-spawning.creature.min-failed-attempts` | `int` | `8` | `>= 1` | Failed `CREATURE` attempts before throttling. |
| `throttle-mob-spawning.creature.spawn-chance` | `int` | `25` | `1`..`100` | Percentage chance to attempt `CREATURE` spawning once throttled. |
| `throttle-mob-spawning.ambient.min-failed-attempts` | `int` | `8` | `>= 1` | Failed `AMBIENT` attempts before throttling. |
| `throttle-mob-spawning.ambient.spawn-chance` | `int` | `25` | `1`..`100` | Percentage chance to attempt `AMBIENT` spawning once throttled. |
| `throttle-mob-spawning.water-creature.min-failed-attempts` | `int` | `8` | `>= 1` | Failed `WATER_CREATURE` attempts before throttling. |
| `throttle-mob-spawning.water-creature.spawn-chance` | `int` | `25` | `1`..`100` | Percentage chance to attempt `WATER_CREATURE` spawning once throttled. |

---

## `[optimizations.pathfinder]`

| Key | Type | Default | Validation | Description |
| :--- | :--- | :--- | :--- | :--- |
| `goal-selection-delay` | `int` | `3` | `>= 1` | Ticks between goal-selection passes (vanilla: `3`). Affects newly created selectors; restart to apply everywhere. |

---

## `[optimizations.physics]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `optimize-voxel-collisions` | `boolean` | `true` | Optimizes `World.getCubes` block collision loop with chunk caching, empty block skipping, and full-cube fast-path. |

---

## `[optimizations.projectiles]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `max-loads-per-tick` | `int` | `10` | Maximum unloaded chunks projectiles may trigger to load per server tick. |
| `max-loads-per-projectile` | `int` | `10` | Maximum unloaded chunks a single projectile can load before being removed. |

---

## `[optimizations.rails]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `optimize-powered-rails` | `boolean` | `false` | Optimizes powered rail signal search propagation. Keep `false` for vanilla traversal. |

---

## `[optimizations.redstone]`

| Key | Type | Default | Validation | Description |
| :--- | :--- | :--- | :--- | :--- |
| `implementation` | `string` | `"vanilla"` | `"vanilla"` \| `"eigencraft"` \| `"alternate-current"` | Redstone wire update engine (`"vanilla"` honors `paper.yml` `use-faster-eigencraft-redstone`; `"alternate-current"` uses Space Walker's `O(N)` non-locational algorithm). |

---

## `[optimizations.redstone-guard]`

Opt-in bounded block-action draining and per-chunk redstone lag-machine guardrails (`enabled = false` preserves strict vanilla `1.12.2` behavior).

| Key | Type | Default | Clamping | Description |
| :--- | :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `false` | &mdash; | Master toggle for redstone guardrails. |
| `max-block-actions-per-tick` | `int` | `4096` | `>= 1` | Max block actions (pistons, note blocks, chests) executed per world per tick before deferring excess. |
| `max-block-actions-per-chunk-per-tick` | `int` | `256` | `>= 1` | Max block actions executed per chunk per tick before deferring that chunk's remaining actions. |
| `max-noteblock-deferred-per-chunk` | `int` | `1024` | `>= 0` | Max deferred NoteBlock actions queued per chunk before dropping backlog overflow (never drops pistons). |
| `window-ticks` | `int` | `20` | `>= 1` | Sliding window length in ticks for per-chunk redstone guard counters. |
| `max-observer-pulses-per-chunk-per-window` | `int` | `128` | `>= 1` | Max `BlockObserver` rising-edge pulses scheduled per chunk per window (falling edges are never suppressed). |
| `max-piston-actions-per-chunk-per-window` | `int` | `96` | `>= 1` | Max resting piston extend/retract initiations per chunk per window (active `TileEntityPiston` movement is never interrupted). |
| `max-diode-updates-per-chunk-per-window` | `int` | `256` | `>= 1` | Threshold of repeater/comparator updates per chunk per window before stretching delay (up to 20 ticks, never dropping ticks). |
| `max-noteblock-plays-per-chunk-per-window` | `int` | `64` | `>= 1` | Max NoteBlock play events per chunk per window before skipping excess `playBlockAction` calls. |
| `max-scheduled-ticks-per-chunk-per-tick` | `int` | `1024` | `>= 1` | Max scheduled block ticks executed per chunk per tick before deferring excess (observer falling edges exempt). |
| `unloaded-chunk-tick-backoff-ticks` | `int` | `20` | `>= 0` | Delay in ticks when re-scheduling a block tick in an unloaded chunk instead of immediate delay `0`. |

---

## `[optimizations.reduce-packets]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `reduce-useless-move-packets` | `boolean` | `false` | Suppress zero-delta periodic (`a % 60 == 0`) entity move packets when position did not change. |
| `reduce-useless-velocity-packets` | `boolean` | `false` | Suppress tiny (`< 1e-4` squared) zero-motion entity velocity packets. |

---

## `[optimizations.suffocation]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enable-suffocation-optimization` | `boolean` | `true` | Optimize suffocation damage checks by throttling voxel collision tests for invulnerable entities. |

---

## `[optimizations.sun-burn]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `optimize-sun-burn-tick` | `boolean` | `true` | Optimize daylight and `canSeeSky` checks for sun-sensitive mobs (zombies, skeletons). |

---

## `[optimizations.world-border]`

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `no-chunks-past-world-border` | `boolean` | `false` | Prevent players from loading or generating chunks past the world border edge. |
