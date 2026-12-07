# G99 / Mali-G57 test plan

This branch is an isolated experimental build for the Infinix X6833B (Helio G99, Mali-G57 MC2, Android 14).

## Safety and comparison

- Keep the original `main` branch and the normal RE6 port installation untouched.
- The CI APK uses package `com.sniper666.re6g99test` so it can be installed alongside the regular app.
- Do not change several graphics/performance settings between comparison runs.
- Keep the same game version, save, scene, camera direction, resolution and FPS cap.

## First run: baseline

User-reported initial result on the Infinix X6833B: RE6 prologue at 720p, defaults, about 10-19 FPS and roughly 15 FPS steady. This first APK was a RelWithDebInfo/debuggable build, not the optimized player build; compare again with the optimized Release APK before attributing the result to the GPU/runtime.

1. Install the G99 test APK and point it at the same legally dumped game files and a separate data folder.
2. Leave driver selection on System driver for the first run.
3. In Settings → System → Performance, enable FPS, Frame time, CPU usage, GPU usage (if readable), Memory, Heat and Shaders building. Keep these visible for the test.
4. Use the same scene for 2-3 minutes after shaders have warmed up. Record average FPS, worst drops, frame time, temperature and whether clocks throttle.
5. Exit normally and preserve `log.txt` and `crash.txt` from the test app's data folder.

## Diagnostic settings

- Start with default graphics settings and the game's normal resolution. The CI workflow now sets `RELEASE=1` so the test APK uses the optimized `-O3`, non-debuggable player build.
- If the scene is too slow to measure, repeat at 640x360, then 427x240, without changing anything else.
- Do not force `short_subgroups`, `no_warp_barriers`, `no_robust`, or `no_pack_half_fix`. These are correctness workarounds, not generic speed switches.
- Test optional optimizations one at a time only after the baseline: `gpu_unswizzle`, `async_present`, and `bc_astc`. Record first-load stutter separately from steady-state FPS. On the G99, do not enable the 'Game threads on the fast cores' pinning option yet: the phone has only two Cortex-A76 performance cores, so we need measurements before changing affinity.

## Report

Send the exact settings, scene, FPS and 1% low, temperature after the run, and the test app's `log.txt`. A screen recording is useful if there are visual artifacts, but do not use recording FPS as the primary benchmark.

## Build artifact

The GitHub Actions workflow uploads the test APK as the `re6port` artifact after a successful build. Download it from the workflow run's Artifacts section.


## Shader pipeline pre-warm (G99)

The runtime already records pipelines encountered in a session and saves the driver's Vulkan pipeline cache. On the next launch it recreates known pipelines on background workers before they are needed. This is a learning cache, not a guarantee that every future scene or shader permutation is known.

- First run: play through the areas/effects you want to teach the cache, then exit normally so pipeline records and the driver cache can be saved.
- Later runs: enable the HUD line **Shaders building** (Settings → Performance). It now counts both startup pre-warm jobs and pipelines compiled lazily during play. Wait for the count to return to zero at the title/menu before starting a demanding mission.
- New content, effects, graphics settings, game updates, or a different GPU driver can introduce new pipeline variants. Those are learned when first encountered and become candidates for the next launch.
- In the log, look for `precalentado:` (how many recorded pipelines were recreated), `caché de pipelines` (driver cache saved/loaded), and `warm-up:` (recently used pipelines prioritized).
- Do not delete the app's separate data folder between runs; that also deletes the learned pipeline records and cache.

This does not precompile shaders that the game has never exposed to the renderer. A complete first-run cache would require a reliable route through every scene and every graphics permutation, which the game does not currently provide.

## Optional Mali-G57 custom-driver comparison

Only after recording a system-driver baseline, compare custom drivers one at a time:

1. Download PanVK r10 from [JimVulkan/mali-panvk v1.6.0](https://github.com/JimVulkan/mali-panvk/releases/tag/v1.6.0) and import its ZIP through Settings → System → GPU driver → Add a driver.
2. Select it, restart the game, and confirm `log.txt` reports the custom PanVK library. If the driver fails to load or draw, the app should return to the system driver.
3. Repeat the exact baseline scene and settings for 2–3 minutes after shaders warm up. Compare average frame time, 1% low, GPU time, temperature and visual correctness.
4. Only then optionally repeat with [FourFectVK G57 Test 9](https://github.com/Noysz/panvk-g99-jm/releases/tag/fourfectvk-g57-v0.1.0-test9). It is G99-focused but experimental; its release notes do not establish a repeatable gameplay FPS gain and its primary device is Android 16.

Do not install either as a system-wide replacement. Keep the system driver selected if PanVK is slower, unstable or visually incorrect.
