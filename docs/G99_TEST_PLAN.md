# G99 / Mali-G57 test plan

This branch is an isolated experimental build for the Infinix X6833B (Helio G99, Mali-G57 MC2, Android 14).

## Safety and comparison

- Keep the original `main` branch and the normal RE6 port installation untouched.
- The CI APK uses package `com.sniper666.re6g99test` so it can be installed alongside the regular app.
- Do not change several graphics/performance settings between comparison runs.
- Keep the same game version, save, scene, camera direction, resolution and FPS cap.

## First run: baseline

1. Install the G99 test APK and point it at the same legally dumped game files and a separate data folder.
2. Leave driver selection on System driver for the first run.
3. Enable the performance overlay: FPS, frame time / 1% low, CPU, GPU (if readable), RAM and shader pipeline count.
4. Use the same scene for 2-3 minutes after shaders have warmed up. Record average FPS, worst drops, frame time, temperature and whether clocks throttle.
5. Exit normally and preserve `log.txt` and `crash.txt` from the test app's data folder.

## Diagnostic settings

- Start with default graphics settings and the game's normal resolution.
- If the scene is too slow to measure, repeat at 640x360, then 427x240, without changing anything else.
- Do not force `short_subgroups`, `no_warp_barriers`, `no_robust`, or `no_pack_half_fix`. These are correctness workarounds, not generic speed switches.
- Test optional optimizations one at a time only after the baseline: `gpu_unswizzle`, `async_present`, and `bc_astc`. Record first-load stutter separately from steady-state FPS.

## Report

Send the exact settings, scene, FPS and 1% low, temperature after the run, and the test app's `log.txt`. A screen recording is useful if there are visual artifacts, but do not use recording FPS as the primary benchmark.

## Build artifact

The GitHub Actions workflow uploads the test APK as the `re6port` artifact after a successful build. Download it from the workflow run's Artifacts section.
