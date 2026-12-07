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

## New G99 30 FPS experiments

- G99 Max no longer pins the Vulkan replay helper to the A55 cluster. The long-lived `NvnRecord` worker is now included in the Android 14 ADPF performance session, so Android can account for its CPU work as part of frame production. This is scheduling guidance, not a guaranteed clock or FPS increase.
- RE6 now exposes an experimental **427x240** base resolution in Settings → Display → Base resolution. It takes effect after restarting the game. Use it only as a GPU-bound fallback when 640x360 cannot hold the 30 FPS budget; the HUD and text become substantially softer.
- Compare 640x360 and 427x240 in the same demanding scene. Keep the GPU time, executor time, FPS, 1% low and heat readings. If FPS barely changes at 240p, the limit is probably not pixel shading alone.

## Optional Mali driver A/B test

If the current system driver remains GPU-bound, try the linked Mesa PanVK v26.3.1 AdrenoTools package only as an isolated experiment. The upstream project lists Mali-G57 and tested Helio G99 devices; this RE6 port is not yet validated on PanVK. Keep the system driver as the rollback path. Import the ZIP through the GPU driver screen, restart, and verify the log reports PanVK rather than the system driver before comparing FPS. If the importer rejects the package's minApi, do not bypass that check.

- G99 Max now selects a **30 FPS cap** rather than lifting the cap to 60. This reduces unnecessary work and heat in light scenes; it does not force the GPU to produce 30 FPS in heavy scenes. The game may still fall below the cap.
- G99 Max now enables experimental Vulkan occlusion queries. Compare the same crowded scene with `gpu_occlusion` on and off; check for missing/flickering geometry, incorrect attachment clears, FPS and 1% low. Timestamp predicates use their known zero counter field immediately; samples-passed predicates stay conservative until their query result is complete. If the driver does not support occlusion queries, the runtime logs that the feature is off. Unknown results are handled conservatively by drawing.
- The shared runtime contains a few MH Rise-only graphics switches (moving shadows, foliage sway and reduced transparent effects). They do not change RE6 and must not be counted as RE6 optimizations.

For the G99 Max comparison, leave the new 30 FPS cap enabled for the warm 5-minute run; it is only a ceiling and does not guarantee 30 FPS in a GPU-bound scene.

The ADPF session's thread-list update is asynchronous; frames skip hint reporting while that update is in flight so the Android session API is never called concurrently.

The new G99 Max and PanVK help text is included in the Russian UI dictionary as well as English/Chinese settings text.
