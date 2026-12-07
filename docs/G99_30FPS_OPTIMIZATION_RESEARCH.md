# G99 30 FPS optimization research

## Target and baseline

Target: hold **30 real frames per second** in demanding scenes on the Infinix X6833B (Helio G99, Mali-G57 MC2), not merely peak FPS in quiet scenes. A 30 FPS frame budget is 33.33 ms. Track average, 1% low, worst frame time, GPU time, executor time, CPU work, temperature and clock throttling.

Stable baseline: `ba5f15269ed068a160e09f093c7bc35b3d2e14a4` (the user's previously tested 360p build). Work on `g99-stable-30fps`; do not modify `main` or the shader-loading experiment branch.

## Research transferred from other projects

- **Dolphin:** specialised shaders are faster but can stutter when first compiled; hybrid ubershaders keep a usable fallback while specialised variants compile. This is a possible future fix for first-use stalls, not a direct fix for a GPU-bound crowded scene.
  - https://dolphin-emu.org/docs/guides/performance-guide/
- **Vita3K:** asynchronous, multi-threaded Vulkan pipeline compilation keeps the render thread moving while worker threads compile. The documented trade-off is temporarily skipped draws for pipelines not ready yet. Our port already has asynchronous pipeline work and a persistent cache; blindly increasing worker count can steal CPU from the game.
  - https://vita3k.org/blog/2024-07-31-3-years-Progress-Report
- **yuzu:** deferred Vulkan command recording/replay can run alongside the executor, allowing command processing and game-side command generation to overlap. Our `vk_defer` implementation already follows this architecture; the next improvement is to make Android's performance scheduler aware of that worker.
  - https://yuzu-mirror.github.io/entry/yuzu-hades/
- **S.T.A.L.K.E.R. X-Ray MT:** the MT fork reports gains from moving independent resource loading, grass, rain, particles, skeletal calculations and scheduler batches to worker threads. These are useful design patterns only where the RE6 port has equivalent independent work; we must not parallelize ordered GPU commands or game-state mutations without proof.
  - https://github.com/TOM-GI/xray-monolith-tg
- **PS3 / Xbox 360 / Wii / Wii U / 3DS / DS:** their emulator optimizations are not drop-in patches. Their CPU JIT, guest memory models and GPU command translation differ. Reusable principles are batching, avoiding host round-trips, caching translated code, parallelizing independent work and minimizing synchronization.

## Change in this iteration

Android Performance Hint Manager (ADPF) currently measures the main game thread, MainDraw and NvnSubmit. The Vulkan deferred command replay worker (`NvnRecord`) is a persistent part of the same frame workload but was not included. This iteration exposes its Linux TID and adds it to the ADPF session. Android 14 supports updating the thread list with `APerformanceHint_setThreads`; Android 13 keeps the initial session membership.

This does not force CPU affinity or claim a guaranteed FPS increase. It lets Android account for the replay worker's CPU time when scheduling the workload. The system still decides core placement and frequency.

Official API references:
- https://developer.android.com/ndk/reference/group/a-performance-hint
- https://source.android.com/docs/core/perf/performance-hint-api

## Next bottleneck-driven steps

1. Collect `perf_stats` from the same crowded scene and separate GPU frame time from executor CPU time.
2. If GPU-bound: investigate scene resolution scaling, render-pass merging, overdraw, texture bandwidth, and Mali-specific shader cost. Do not disable correctness workarounds.
3. If executor-bound: use the per-stage profile (textures, pipelines, descriptors, state, vertices, draw) to target the expensive stage; evaluate command batching and worker scheduling.
4. If texture/upload-bound: inspect texture hashing, staging bytes, ASTC conversion and GPU unswizzle counters; avoid extra full-frame hashes or synchronous SD I/O.
5. If thermally throttled: reduce sustained GPU/CPU load and compare after a 5-minute warm run. A short cold run is not proof of stable 30 FPS.

## Validation

Every optimization is a separate commit and must build before installation. Compare the same scene, save, camera, 360p resolution, driver, FPS cap and thermal starting condition. Keep a known-good APK for rollback. Record whether visual correctness changed.


Build validation for this branch uses the same optimized G99 test APK workflow as the existing experimental branch.

## Driver candidate for Mali G57

The custom-driver importer already uses libadrenotools' generic custom-driver path (without KGSL memory-import hooks), and accepts an Android ARM64 driver ZIP containing a Vulkan .so. A candidate is [Mesa PanVK v26.3.1's AdrenoTools package](https://github.com/zenithblue-oss/panvk-kbase-android/releases/download/panvk-kbase-v26.3.1/Mesa-PanVK-Android-v26.3.1-795ca7ff-adrenotools.zip). The upstream project lists Mali-G57 and tested Helio G99 devices; its release notes state Android API 29 minimum. This is not evidence that it is faster or fully correct in RE6. Keep the system driver selected as the known-good fallback and compare the same demanding scene, cold/warm shader cache, GPU time, frame time and temperature. The importer rejects packages whose declared `minApi` exceeds the phone's Android API.

ADPF thread-list update safety: Android documents that `APerformanceHintSession` methods are not thread-safe. `perf_hint_frame` now skips reporting and target updates while the background worker creates or updates the session, preventing concurrent `setThreads` and `reportActualWorkDuration` calls.
