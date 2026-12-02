# Full Default `antarctic.toml`

Complete default configuration generated across all **45** modules of Antarctic.

```toml
# Antarctic configuration
# Generated from antarctic.toml; comments are preserved on save.

[misc.rebrand]
server-mod-name = "Antarctic"
server-gui-name = "Antarctic Console"

[misc.privacy]
redact-player-data = false

[misc.disable-world-data-saving]
worlds = []

[misc.vanilla-username-check]
remove-all-check = false
use-regex = false
regex = "^[a-zA-Z0-9_.]*$"
enforce-skull = true

[misc.tps]
include-5s-in-tps-command = false

[network.deflate]
compression-level = -1

[concurrency.virtual-threads]
authenticator = true
chat-executor = true
bukkit-async-scheduler = false # @HotReloadUnsupported (restart required)
profile-lookup = false         # @HotReloadUnsupported (restart required)

[concurrency.async-playerdata-saving]
enabled = false # @Experimental

[optimizations.pathfinder]
goal-selection-delay = 3

[optimizations.suffocation]
enable-suffocation-optimization = true

[optimizations.projectiles]
max-loads-per-tick = 10
max-loads-per-projectile = 10

[optimizations.armour-stands]
enabled = false

[optimizations.world-border]
no-chunks-past-world-border = false

[optimizations.chunk-loading]
max-stage2-millis-per-tick = 0
max-stage2-chunk-loads-per-tick = 0

[optimizations.chunk-memory]
initial-chunk-map-capacity = 256
trim-interval-ticks = 600
idle-world-unload-immediately = false
idle-world-gc-period = 200
share-uniform-nibble-arrays = true

[optimizations.mob-spawning]
precheck-light-mode = "single-roll"
support-first-spawn-filtering = true
eligible-chunk-initial-capacity = 1024
eligible-chunk-trim-factor = 4
spawner-idle-player-check-interval = 1
spawner-failed-attempt-backoff-ticks = 0
per-player-mob-spawns = false
per-player-mob-count-radius-chunks = 0

[optimizations.mob-spawning.throttle-mob-spawning]
enabled = false

[optimizations.mob-spawning.throttle-mob-spawning.monster]
min-failed-attempts = 8
spawn-chance = 25

[optimizations.mob-spawning.throttle-mob-spawning.creature]
min-failed-attempts = 8
spawn-chance = 25

[optimizations.mob-spawning.throttle-mob-spawning.ambient]
min-failed-attempts = 8
spawn-chance = 25

[optimizations.mob-spawning.throttle-mob-spawning.water-creature]
min-failed-attempts = 8
spawn-chance = 25

[optimizations.dab]
enabled = false
start-distance = 12
max-tick-freq = 20
activation-dist-mod = 8
dont-enable-if-in-water = false
blacklisted-entities = ["villager", "iron_golem", "zombie_pigman"]

[optimizations.farm-ai-culling]
enabled = false
slice-threshold = 32
chunk-threshold = 64
region-threshold = 0
resume-ratio = 0.75
culled-ai-tick-interval = 0
allow-float-in-water = true
exempt-villagers = true
wake-on-hurt-ticks = 40

[optimizations.entity-physics-guard]
enabled = false
slice-check-threshold = 48
soft-cell-threshold = 24
throttled-physics-interval = 10
splash-suppress-threshold = 12
hard-cell-cull-threshold = 0
hard-action = "freeze"
exempt-plugin-metadata = true

[optimizations.dont-save-entity]
dont-save-primed-tnt = false
dont-save-falling-block = false
dont-save-non-pickup-arrows = false
dont-save-throwables = false

[optimizations.entity-goal.start-tick-chance]
nearest-attackable-target = -1.0
avoid-target = -1.0
tempt = -1.0
follow-parent = -1.0
enderman-look-for-player = -1.0

[optimizations.reduce-packets]
reduce-useless-move-packets = false
reduce-useless-velocity-packets = false

[optimizations.growth]
cactus-check-survival = false

[optimizations.hopper]
throttle-when-full-skip-ticks = 8

[optimizations.inventory]
only-tick-items-in-hand = false

[optimizations.sun-burn]
optimize-sun-burn-tick = true

[optimizations.rails]
optimize-powered-rails = false

[optimizations.redstone]
implementation = "vanilla"

[optimizations.redstone-guard]
enabled = false
max-block-actions-per-tick = 4096
max-block-actions-per-chunk-per-tick = 256
max-noteblock-deferred-per-chunk = 1024
window-ticks = 20
max-observer-pulses-per-chunk-per-window = 128
max-piston-actions-per-chunk-per-window = 96
max-diode-updates-per-chunk-per-window = 256
max-noteblock-plays-per-chunk-per-window = 64
max-scheduled-ticks-per-chunk-per-tick = 1024
unloaded-chunk-tick-backoff-ticks = 20

[optimizations.physics]
optimize-voxel-collisions = true

[optimizations.lighting]
defer-light-updates = true
deferred-light-updates-per-tick = 1024
deferred-light-max-entries = 262144
async-bulk-relight = false
async-relight-threads = 0
relight-snapshot-budget-ms = 5
relight-apply-budget-ms = 2
auto-relight-deferred-threshold = 512
verify-after-relight = true
max-relight-chunks-per-request = 4096
save-after-relight = false

[gameplay.merge-checks]
enabled = true

[gameplay.chunk-overload-dupe]
allow = false
log = false

[gameplay.collisions]
only-player-pushable = false

[gameplay.player]
max-use-item-distance = 8.0

[gameplay.spawner-settings]
enabled = false
check-for-nearby-players = true
check-for-max-nearby-entities = true
check-for-light-level = true
check-for-block-collision = true
check-for-water = true
check-for-spawn-rules = true
min-spawn-delay-override = -1
max-spawn-delay-override = -1
spawn-count-override = -1
max-nearby-entities-override = -1
required-player-range-override = -1
spawn-range-override = -1

[gameplay.knockback]
snowball-knockback-players = false
egg-knockback-players = false
can-player-knockback-zombie = true

[gameplay.death-item-drop-knockback]
drop-around = true
horizontal-force = 0.5
vertical-force = 0.2

[gameplay.world]
ice-and-snow-chance = 16

[gameplay.tripwire]
allow-tripwire-dupe = true

[fixes.map-decorations]
limit = 25

[fixes.books]
enable-books = true

[fixes.log4j-exploit]
enabled = true
block-inbound-chat = true
sanitize-outbound-chat = true
sanitize-inbound-sign-and-anvil = true
kick-on-exploit = false
log-blocked-attempts = true

[fixes.vanilla-bug-fix]
mc-301114-combat-tracker-memory-leak = false
mc-301114-max-combat-entries = 10240

[fixes.piston-duplication]
allow-piston-duplication = true
```
