<div align="center">
  <img src="https://raw.githubusercontent.com/LUCKYVN-NETWORK/Antarctic/main/public/images/antarctic.png" alt="Antarctic Logo" width="120" />
  <h1>Antarctic Configuration Wiki (<code>antarctic.toml</code>)</h1>
  <p><strong>Complete reference for all 45 modules in Antarctic (Paper <code>1.12.2</code> &middot; Java 21+)</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Minecraft-1.12.2-38bdf8?style=for-the-badge&logo=minecraft&logoColor=white" alt="Minecraft 1.12.2" />
    <img src="https://img.shields.io/badge/Java-21%2B-6366f1?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21+" />
    <img src="https://img.shields.io/badge/Format-TOML-8b5cf6?style=for-the-badge" alt="Format TOML" />
    <img src="https://img.shields.io/badge/Modules-45-10b981?style=for-the-badge" alt="45 Modules" />
  </p>
</div>

---

**Antarctic** stores all server-wide tuning, exploit mitigations, concurrency controls, and opt-in optimization engines in **`antarctic.toml`** (located in the server root by default). Defaults are calibrated to preserve **vanilla `1.12.2` gameplay parity** while enabling safe zero-allocation improvements out of the box and opt-in engines for high-load servers.

## How `antarctic.toml` Works

- **File Path &amp; CLI Flags:** Defaults to `./antarctic.toml`. Override on startup with `--antarctic <path>` or `--antarctic-settings <path>`.
- **Durable Comment-Preserving Saves:** Backed by Night-Config `3.8.3` synchronous file config (`builder().sync()`), so edits and comments are preserved cleanly across restarts and reloads.
- **Transactional Validation &amp; Rollback:** Every module's `onLoaded(...)` validator runs before a load/reload is committed. If any setting fails validation, Antarctic rolls back all in-memory fields to their previous values and leaves `antarctic.toml` untouched.
- **Commands (`bukkit.command.antarctic`):**
  - `/antarctic reload` &mdash; Reloads `antarctic.toml` on the main server thread. Fields annotated `@HotReloadUnsupported` (such as `concurrency.virtual-threads.bukkit-async-scheduler` and `concurrency.virtual-threads.profile-lookup`) keep their startup value until restart.
  - `/antarctic version` &mdash; Prints the running Antarctic version and Bukkit API version.
- **Plugin API:** Plugins can read the live TOML object via `Bukkit.getServer().spigot().getAntarcticTomlConfig()` or the mirrored `YamlConfiguration` facade via `Bukkit.getServer().spigot().getAntarcticConfig()`.

---

## Configuration Categories

| Category | Page | Modules | Focus |
| :--- | :--- | ---: | :--- |
| `[optimizations.*]` | [**Optimizations**](Optimizations) | **23** | Chunk memory/loading, DAB, Farm AI culling, Physics/Redstone guards, Alternate Current, Async bulk relight, Mob spawning |
| `[gameplay.*]` | [**Gameplay**](Gameplay) | **9** | Spawner overrides, Entity collisions, Knockback, Death drops, Merge checks, Tripwire, Ice/snow, Chunk overload dupe |
| `[fixes.*]` | [**Fixes &amp; Security**](Fixes-and-Security) | **5** | Native Log4j protection, Books toggle, Map decorations cap, Piston duplication, MC-301114 CombatTracker leak fix |
| `[concurrency.*]` &amp; `[network.*]` | [**Concurrency &amp; Network**](Concurrency-and-Network) | **3** | Java 21 virtual threads, Experimental async playerdata saving, Deflate compression level |
| `[misc.*]` | [**Misc**](Misc) | **5** | Rebrand, Privacy redaction, Disable world data saving, 5s `/tps` display, Username &amp; skull validation |
| Runtime | [**JVM Tuning**](JVM-Tuning) | &mdash; | Amazon Corretto 21, Generational ZGC flags, heap/off-heap sizing, Skyblock reference |
| All Defaults | [**Full Default `antarctic.toml`**](Full-Default-Config) | **45** | Complete copy-pasteable default `antarctic.toml` |

---

## Recommended Tuning Profiles

> [!NOTE]
> Out of the box, Antarctic ships with **vanilla-safe defaults**. The profiles below highlight verified combinations for specific workloads.

<details>
<summary><strong>1. Strict Vanilla / Technical Survival Parity</strong> (default behavior)</summary>

```toml
[optimizations.redstone]
implementation = "vanilla"

[optimizations.lighting]
defer-light-updates = true # set false for strict vanilla (drops unloaded-neighbor light checks)

[optimizations.mob-spawning]
precheck-light-mode = "single-roll" # or "off" for strict construct-then-check

[fixes.piston-duplication]
allow-piston-duplication = true

[gameplay.tripwire]
allow-tripwire-dupe = true
```

</details>

<details>
<summary><strong>2. High-Load Survival / Skyblock / Lag-Machine Protection</strong></summary>

```toml
[optimizations.redstone]
implementation = "alternate-current"

[optimizations.rails]
optimize-powered-rails = true

[optimizations.lighting]
async-bulk-relight = true

[optimizations.mob-spawning]
per-player-mob-spawns = true
spawner-idle-player-check-interval = 4
spawner-failed-attempt-backoff-ticks = 20

[optimizations.dab]
enabled = true

[optimizations.farm-ai-culling]
enabled = true

[optimizations.entity-physics-guard]
enabled = true

[optimizations.redstone-guard]
enabled = true

[optimizations.dont-save-entity]
dont-save-primed-tnt = true
dont-save-falling-block = true
dont-save-non-pickup-arrows = true
dont-save-throwables = true
```

</details>

<details>
<summary><strong>3. Multi-World / Multiverse Low-RAM Profile</strong></summary>

```toml
[optimizations.chunk-memory]
initial-chunk-map-capacity = 256
trim-interval-ticks = 600
idle-world-unload-immediately = true
idle-world-gc-period = 200
share-uniform-nibble-arrays = true

[optimizations.chunk-loading]
max-stage2-millis-per-tick = 10
```

</details>

---

## Legacy `antarctic.yml` Migration

If `antarctic.toml` does not exist on startup and a legacy `antarctic.yml` is found alongside it, Antarctic automatically migrates supported keys once and renames `antarctic.yml` to `antarctic.yml.migrated` after saving `antarctic.toml`:

| Legacy `antarctic.yml` Key | New `antarctic.toml` Key |
| :--- | :--- |
| `server-mod-name` | `misc.rebrand.server-mod-name` |
| `redact-player-data` | `misc.privacy.redact-player-data` |
| `compression-level` | `network.deflate.compression-level` |
| `pathfinder.goal-selection-delay` | `optimizations.pathfinder.goal-selection-delay` |
| `suffocation-optimization` | `optimizations.suffocation.enable-suffocation-optimization` |
| `projectile.max-loads-per-tick` | `optimizations.projectiles.max-loads-per-tick` |
| `projectile.max-loads-per-projectile` | `optimizations.projectiles.max-loads-per-projectile` |
| `optimize-armourstands` | `optimizations.armour-stands.enabled` |
| `no-chunks-past-world-border` | `optimizations.world-border.no-chunks-past-world-border` |
| `improve-merge-checks` | `gameplay.merge-checks.enabled` |
| `chunk-overload-dupe.allow` | `gameplay.chunk-overload-dupe.allow` |
| `chunk-overload-dupe.log` | `gameplay.chunk-overload-dupe.log` |
| `map-decorations-limit` | `fixes.map-decorations.limit` |
| `enable-books` | `fixes.books.enable-books` |
