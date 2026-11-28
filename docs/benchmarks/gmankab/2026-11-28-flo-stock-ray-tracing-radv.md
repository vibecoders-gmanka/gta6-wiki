# November 28, 2026 · Stock Flo ray tracing with standard RADV

**Run by** [@gmankab](https://github.com/gmankab)

I built stock Flo `d4215b16` using Kache and Clang in Fedora Linux 45 Toolbox. The RX 6800 used standard RADV. The run used `--native-rt`, `--output-1080p`, resource lookahead, and a read-only PS5 package view. I kept guest flip events, AMDGPU process counters, and short Tracy captures. The [older run](2026-11-28-flo-native-rt-warm.md) used per-submit driver tracing and a different cache seed. [Stock revision](https://git.disroot.org/flo/kyty/commit/d4215b16a64eceb6f38c64ffd7cdeabe6f33a902)

The existing shader store did not supply compatible modules for restamping. Offline preparation replayed the recipes from the completed earlier run. It translated **3,346 modules** and created **3,019 pipelines** in **458.4 seconds** with zero reported failures. RADV served the pipelines from its disk cache when the title started. Kyty reported reading the shader and pipeline records in **878 ms** and finishing background pipeline creation **1.37 seconds** after warm-up started.

REA measured **900 completed flips in 30 seconds** at title time 350–380. The 95th-percentile flip interval was **33.60 ms**. Screenshots showed the illustrated loading animation, and the graphics engine was active for **2.15%** of the sample. This is a loading-screen presentation measurement. Its frame rate and hardware use do not establish open-world performance.

## First 3D and ray-query execution

| Seconds since title launch | Completed flips | Flips/s | 95th-percentile gap | Graphics engine | Compute engine | Process CPU |
|---|---:|---:|---:|---:|---:|---:|
| 470–495, live shader preparation | 0 | 0 | — | 0.07% | 0.00% | 2.15 cores |
| 520–550, opening 3D and further compilation | 60 | 2.00 | 434 ms | 8.25% | 1.32% | 4.03 cores |

The 520–550 sample includes ten full seconds without a completed flip. The five-second summaries at the start of that stretch reached about 3 FPS. A runtime ray-tracing report recorded **342 hardware-traced dispatches and 297 guest BVH dispatches**, with 99 valid top-level acceleration structure contexts and zero invalid contexts in that report. Four programs had native queries and seven retained guest walks. This extends the [offline recognition result](2026-11-28-flo-ray-query-recognition.md) to actual execution on the RX 6800.

REA inspected the 24-second Tracy capture around the first native dispatches. Time attributed to `BufferCache::ReadMemory(caller)` and `CpOpDispatchIndirect` was about **12.17 s** and **11.88 s** respectively, summed across matching events that can include waits and overlap across threads. The available images show the opening sequence. Player control and open-world frame times remain unverified.

## Credits and terminal watchdog

At title time 1050–1110 the run completed **165 flips at 2.75 FPS**, with a 434 ms 95th-percentile gap, 13.67% graphics-engine activity, and 2.72% compute-engine activity. The longest gap was 6.65 seconds. Later pause, Circle, and opposite right-stick inputs produced no confirmed response. The captured changes followed the credits sequence.

REA matched the terminal fault to an instruction that deliberately writes zero to address zero. The same site appeared in six earlier local reports. It ran **30.59 seconds after the last completed flip**, and the graphics engine was active for **0.036%** of the sampled stall. The last package read check passed **12.16 seconds before the fault**, and the kernel log showed no GPU reset around the exit. The emulator exited with code 65 at title time 1250.62. These observations fit the prior [guest watchdog](2026-11-28-anyvi-package-liveness.md#dawn-watchdog). The first thread or operation to stop making progress remains unidentified.

## Readback copy-queue comparison

I switched the existing `copy_queue` setting on, off, on, and off in the same running title. Each measurement excludes the first three and last two seconds of its phase. The readback columns use three full five-second counter intervals within each measurement.

| Title seconds | Copy queue | Flips/s | Graphics engine | Readback calls | Readback submissions |
|---|---|---:|---:|---:|---:|
| 620–640 | On | 2.75 | 10.59% | 4,861 | 3,976 |
| 645–665 | Off | 1.95 | 12.23% | 5,242 | 8,262 |
| 670–690 | On | 1.75 | 9.97% | 4,901 | 4,160 |
| 695–715 | Off | 1.05 | 8.52% | 3,401 | 5,166 |

REA verified that copy-queue downloads fell to zero in both off windows. The off windows generated **1.55 submissions per readback call** in total, compared with **0.83** in the on windows. The scenes and pipeline creation counts varied, which limits the frame-rate comparison. I restored the default copy queue at the end of the test.

## Render-scale comparison prepared

REA verified that the published TAA2U patch matches the original instruction sequence at exactly one location in the local executable. It changes both axes from a scale of two-thirds to one-half. At **1920×1080** output the expected internal size is **960×540**, compared with **1280×720** at the original scale. The exact version and original bytes guard the separate in-memory test input. No game file was changed, and the stock run used the original scale. [Patch source](https://github.com/ZiZc3/VI-Patch/blob/5d3a128cacc9bbd4c5991434a594332a4b8749ee/src/PPSA38500.xml) · [Resolution research](https://github.com/HSgod/ps5-fpsunlocker-gta6/blob/main/SETTINGS.md)
