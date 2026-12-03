# JVM Tuning &amp; Startup Flags

> [!IMPORTANT]
> **Java 21+ Required:** Antarctic is compiled with `--release 21`. Older JVMs (Java 8, 11, 17) are not supported.

Recommended production JVM: **Amazon Corretto 21** paired with **Generational ZGC** for sub-millisecond GC pauses under high player and plugin load.

---

## Sample Production Startup Command

```bash
java -Xms24G -Xmx24G \
  -XX:+UseZGC -XX:+ZGenerational \
  -XX:+AlwaysPreTouch \
  -XX:+DisableExplicitGC \
  -XX:+PerfDisableSharedMem \
  -jar Antarctic.jar nogui
```

> [!TIP]
> **Production Reference (Skyblock):** Benched on a **120-plugin** Skyblock server with **220 concurrent players**, achieving **`~19.81` TPS average** and **`19.53` TPS 95th percentile**.

---

## Flag Breakdown

| Flag | Purpose |
| :--- | :--- |
| `-Xms24G -Xmx24G` | Lock minimum and maximum heap to prevent runtime heap resizing jitter. Scale `24G` to your host RAM while leaving OS and off-heap headroom. |
| `-XX:+UseZGC -XX:+ZGenerational` | Enable Java 21 Generational ZGC for concurrent, sub-millisecond collection across young and old generations. |
| `-XX:+AlwaysPreTouch` | Pre-fault and zero-page heap memory at startup instead of taking page-fault stalls during gameplay. |
| `-XX:+DisableExplicitGC` | Prevent plugins or libraries calling `System.gc()` from triggering stop-the-world GC pauses. |
| `-XX:+PerfDisableSharedMem` | Disable `/tmp/hsperfdata` shared-memory stat updates to avoid disk/filesystem I/O stalls during GC and safepoints. |

---

## Sizing &amp; Runtime Notes

- **Keep `-Xms == -Xmx`:** Avoid dynamic heap growth/shrink cycles during player join storms or chunk-loading spikes.
- **Leave Off-Heap Headroom:** Reserve `2`–`4+ GB` above `-Xmx` for the OS page cache, Netty direct byte buffers, and native zlib (`Deflater`/`Inflater`) allocations.
- **Pair with `antarctic.toml`:**
  - Multi-world / Multiverse servers can cut baseline chunk-map RAM via [`[optimizations.chunk-memory]`](Optimizations#optimizationschunk-memory) (`initial-chunk-map-capacity = 256`, `share-uniform-nibble-arrays = true`).
  - Blocking auth/chat I/O uses Java 21 virtual threads by default in [`[concurrency.virtual-threads]`](Concurrency-and-Network#concurrencyvirtual-threads).
- **`jdk.incubator.vector` Not Needed:**
  > [!NOTE]
  > Antarctic does **not** use the Java Vector API (`jdk.incubator.vector`), so `--add-modules=jdk.incubator.vector` is intentionally omitted.
