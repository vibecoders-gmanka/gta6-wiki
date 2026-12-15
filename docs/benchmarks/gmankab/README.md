# @gmankab benchmarks

Run by [@gmankab](https://github.com/gmankab) on the machine below. Each result identifies its renderer and workload where recorded. The tests cover the Xbox and PS5 builds. [Benchmark index](../../benchmarks.md)

## Test machine

| Component | Configuration |
|---|---|
| Operating system | Fedora Linux 45 Silverblue, deployment 45.20261112.0 |
| Kernel | 7.3.3-300.fc45.x86_64 at the November 26, 2026 snapshot |
| CPU | Intel Xeon E5-2670 v3, 12 cores and 24 threads, 2.30 GHz base |
| GPU | AMD Radeon RX 6800, Navi 21, 16 GiB VRAM, AMDGPU kernel driver |
| Memory | 48 GiB DDR4, 46 GiB reported usable by Linux |
| Desktop | Niri 26.04 on Wayland |
| Graphics | RADV for hardware tests. The Fedora 45 Toolbox snapshot had Mesa 26.2.7. Some software runs used a local Mesa 26.2.6 Lavapipe build. |
| Wine | Stock Proton Experimental, Wine 11.0 and GE-Proton were used in different runs. Each comparison identifies its configuration when recorded. |

## Reports

- [December 15, 2026 · Kyty shared texture memory and failed buffer reads](2026-12-15-kyty-shared-textures.md)

- [December 15, 2026 · Kyty v2 image table refusals and stage indexing](2026-12-15-kyty-heap.md)
- [December 15, 2026 · Kyty v2 command resolution and scan pool timings](2026-12-15-kyty-resolve.md)
- [December 15, 2026 · Kyty v2 shader preparation and indirect commands](2026-12-15-kyty-indirect.md)
- [December 15, 2026 · Kyty memory map CPU costs](2026-12-15-kyty-census.md)
- [December 15, 2026 · Kyty partial guest mirror writes](2026-12-15-kyty-mirror-retry.md)
- [December 15, 2026 · Kyty compute inputs and interrupted GPU run](2026-12-15-kyty-writer-inputs.md)
- [December 15, 2026 · AnyKyty missing stores after a refused import](2026-12-15-anykyty-import-stores.md)
- [December 15, 2026 · Kyty writeback comparisons](2026-12-15-kyty-writeback-scan.md)
- [December 15, 2026 · Kyty dispatch counts and guard order](2026-12-15-kyty-guard-order.md)
- [December 15, 2026 · Kyty dispatch writer attribution](2026-12-15-kyty-writer-match.md)
- [December 15, 2026 · Kyty shader waits in the opening cinematic](2026-12-15-kyty-hold.md)
- [December 15, 2026 · Kyty shader resource table compilation](2026-12-15-kyty-walker.md)
- [December 15, 2026 · AnyKyty mirror offsets and split-buffer replays](2026-12-15-anykyty-split.md)
- [December 15, 2026 · Kyty core v2 sparse VRAM clears](2026-12-15-kyty-bank.md)
- [December 12, 2026 · Kyty frame writeback in the opening cinematic](2026-12-12-kyty-masked-use-live.md)
- [December 12, 2026 · Xbyak and Kyty’s shader resource tables](2026-12-12-kyty-xbyak.md)
- [December 12, 2026 · Kyty shader compiler time and memory use](2026-12-12-kyty-masked-use.md)
- [December 12, 2026 · Kyty GPU reads through the PSVI guest page table](2026-12-12-kyty-memfd-pages.md)
- [December 12, 2026 · Kyty raw buffer sizes in the opening cinematic](2026-12-12-kyty-view.md)
- [December 12, 2026 · Kyty and oversized indirect dispatch counts](2026-12-12-kyty-writer.md)
- [December 12, 2026 · Kyty with one learned readback at startup](2026-12-12-kyty-readback-seed.md)
- [December 12, 2026 · Kyty display failures and indirect dispatch readbacks](2026-12-12-kyty-readback.md)
- [December 12, 2026 · Kyty GPU reads from shared Linux pages](2026-12-12-kyty-memfd-read.md)
- [December 12, 2026 · Kyty with a warm shader and pipeline cache](2026-12-12-kyty-warm.md)
- [December 12, 2026 · CPU tuning and profile-guided optimization in Kyty’s shader compiler](2026-12-12-kyty-pgo.md)
- [December 12, 2026 · Xbyak and 4 KiB page comparisons on a Xeon](2026-12-12-xbyak-pages.md)
- [December 12, 2026 · Rebuilding Kyty’s shader store for the active compiler](2026-12-12-kyty-compiler.md)
- [December 12, 2026 · Kyty queued copies and cinematic CPU profile](2026-12-12-kyty-queued-copies.md)
- [December 12, 2026 · Kyty PSVI guest mirror feed during the opening cinematic](2026-12-12-kyty-guest-mirror.md)
- [December 12, 2026 · Kyty sparse guest mirror readback](2026-12-12-kyty-mirror-readback.md)
- [December 12, 2026 · Kyty PSVI opening cinematic and Mesa shader cache reuse](2026-12-12-kyty-psvi-world.md)
- [December 12, 2026 · Kyty CPU write tracking during DMA-BUF export](2026-12-12-kyty-memfd-export.md)
- [December 12, 2026 · AnyKyty mirror windows and heap recovery](2026-12-12-anykyty-pr1021.md)
- [December 12, 2026 · AnyKyty split mirror on the RX 6800](2026-12-12-anykyty-split-mirror.md)
- [December 4, 2026 · rps5e startup on the RX 6800](2026-12-04-rps5e-rx6800.md)
- [December 4, 2026 · Molier KytyPS5 PR #4 on the RX 6800](2026-12-04-molier-kytyps5-pr4.md)
- [December 4, 2026 · PSVI indexed draws and indirect dispatch splitting](2026-12-04-psvi-exact-draw-and-dispatch.md)
- [December 3, 2026 · AnyKyty split mirror and DMA-BUF](2026-12-03-anykyty-split-mirror-xmem.md)
- [December 3, 2026 · AnyKyty relative VGPR shader compilation](2026-12-03-anykyty-relative-vgpr-precook.md)
- [December 3, 2026 · AnyKyty RX 6800 validation](2026-12-03-anykyty-radv-validation.md)
- [December 3, 2026 · Kyty standalone package overlay fixtures](2026-12-03-kyty-standalone-package-fixtures.md)
- [December 3, 2026 · PSVI descriptor cap and presentation pacing](2026-12-03-psvi-descriptor-cap-and-pacing.md)
- [December 3, 2026 · PSVI renderer checks and black-window accounting](2026-12-03-flo-psvi-renderer-counters.md)
- [December 3, 2026 · Kyty Linux native DMA-BUF](2026-12-03-kyty-native-memfd-xmem.md)
- [PS5 KytyPS5 startup](ps5-kytyps5-startup.md)
- [November 28, 2026 · Molier Kyty 3D startup](2026-11-28-molier-kyty-3d-startup.md)
- [November 28, 2026 · Kyty CLZERO and image-heap profile](2026-11-28-kyty-clzero-and-image-heap-profile.md)
- [November 28, 2026 · Disroot Kyty with the shader loop limit](2026-11-28-disroot-kyty-with-the-shader-loop-limit.md)
- [November 28, 2026 · Kyty 3D street capture and shader cache verification](2026-11-28-kyty-3d-street-capture-and-shader-cache-verification.md)
- [November 29, 2026 · Kyty RADV pipeline compiler statistics](2026-11-29-kyty-radv-pipeline-compiler-statistics.md)
- [November 29, 2026 · Flo Kyty Prologue readback writer profile](2026-11-29-flo-prologue-readback-writer-profile.md)
- [November 29, 2026 · Flo Kyty Prologue early submission comparison](2026-11-29-flo-prologue-early-submission.md)
- [November 29, 2026 · Flo Kyty shader resource-table GPU copy verification](2026-11-29-flo-srt-gpu-copy-verification.md)
- [November 29, 2026 · Flo Kyty resource-table forwarding performance](2026-11-29-flo-srt-gpu-forwarding-performance.md)
- [November 29, 2026 · Flo Kyty Prologue copy queue comparison](2026-11-29-flo-prologue-copy-queue.md)
- [November 29, 2026 · Flo Kyty BDA bitmap summary](2026-11-29-flo-bda-bitmap-summary.md)
- [November 29, 2026 · Flo Kyty resource-table branch union verification](2026-11-29-flo-srt-branch-union-verification.md)
- [November 29, 2026 · Flo Kyty readback dependencies and batching](2026-11-29-flo-readback-dependencies-and-batching.md)
- [November 29, 2026 · Flo Kyty targeted resource-table forwarding](2026-11-29-flo-targeted-srt-forwarding.md)
- [November 30, 2026 · Flo Kyty GPU indirect mesh draws in Prologue](2026-11-30-flo-indirect-mesh-prologue.md)
- [December 1, 2026 · AnyKyty RADV shared memory](2026-12-01-anykyty-radv-xmem.md)
- [December 1, 2026 · Flo Kyty Prologue memory changes and linked PSVI](2026-12-01-flo-prologue-memory-and-psvi.md)
- [November 28, 2026 · Kyty zero-copy import failures on the RX 6800](2026-11-28-kyty-zero-copy-import-failures-on-the-rx-6800.md)
- [November 28, 2026 · Kyty with 1080p video-out and a failed-import fallback](2026-11-28-kyty-with-1080p-video-out-and-a-failed-import-fallback.md)
- [November 28, 2026 · Kyty 1080p presentation retest](2026-11-28-kyty-1080p-presentation-retest.md)
- [November 28, 2026 · Vulkan guest memory on the RX 6800](2026-11-28-vulkan-guest-memory-on-the-rx-6800.md)
- [November 28, 2026 · Disroot Kyty writer-thread fence waits](2026-11-28-disroot-kyty-writer-thread-fence-waits.md)
- [November 28, 2026 · Disroot Kyty Vulkan recorder](2026-11-28-disroot-kyty-vulkan-recorder.md)
- [PS5 AnyPS5 startup cache](ps5-anyps5-startup-cache.md)
- [November 28, 2026 · AnyPS5 Intel conversion and packed-color retest](2026-11-28-anyps5-intel-conversion-and-packed-color-retest.md)
- [November 28, 2026 · AnyKyty Intel relinker](2026-11-28-anykyty-intel-relinker.md)
- [November 28, 2026 · VIcky Blue flip-wait port](2026-11-28-vicky-blue-flip-wait-port.md)
- [November 28, 2026 · Later PS5 branch builds](2026-11-28-later-ps5-branch-builds.md)
- [November 28, 2026 · VIcky Blue shader compile-time branch](2026-11-28-vicky-blue-shader-compile-time-branch.md)
- [November 28, 2026 · Frozzy AnyVI outdoor cinematic](2026-11-28-frozzy-anyvi-outdoor-cinematic.md)
- [November 28, 2026 · Frozzy AnyVI command-chunk snapshots](2026-11-28-frozzy-command-chunk-snapshot.md)
- [November 28, 2026 · AnyVI software BVH4 bounds decoding](2026-11-28-anyvi-software-bvh4-bounds.md)
- [November 28, 2026 · AnyVI indirect shared-memory readback mirror](2026-11-28-anyvi-indirect-lds-readback-mirror.md)
- [November 28, 2026 · AnyVI with package liveness checks](2026-11-28-anyvi-package-liveness.md)
- [November 28, 2026 · Disroot Kyty resource-walk lookahead](2026-11-28-flo-resource-lookahead.md)
- [November 28, 2026 · Flo ray-query recognition and EXEC selects](2026-11-28-flo-ray-query-recognition.md)
- [November 28, 2026 · Flo native ray tracing with a warmed cache](2026-11-28-flo-native-rt-warm.md)
- [November 28, 2026 · Stock Flo ray tracing with standard RADV](2026-11-28-flo-stock-ray-tracing-radv.md)
- [November 28, 2026 · Flo compute shader recipe compatibility](2026-11-28-flo-compute-recipe-key.md)
- [November 28, 2026 · Flo with half-scale TAA2U](2026-11-28-flo-half-render-scale.md)
- [November 28, 2026 · PaN1C27 Kyty indirect-dispatch comparison](2026-11-28-pan1c27-kyty-indirect-dispatch-comparison.md)
- [Title runs](title-runs.md)
- [Linux build checks for Foxhound and Belobug AMD](linux-build-checks-for-foxhound-and-belobug-amd.md)
- [Cool Fox under the CGBJ reupload name](cool-fox-under-the-cgbj-reupload-name.md)
- [Native compute shader validation](native-compute-shader-validation.md)
- [Native occlusion query measurements](native-occlusion-query-measurements.md)
- [Linux native descriptor-buffer checks](linux-native-descriptor-buffer-checks.md)
- [Linux native offline pipeline preparation](linux-native-offline-pipeline-preparation.md)
- [Linux native write-watch bitmap scans](linux-native-write-watch-bitmap-scans.md)
- [Linux native sparse guest copies](linux-native-sparse-guest-copies.md)
- [Linux native repeated GPU writes](linux-native-repeated-gpu-writes.md)
- [Linux native overlapping GPU writebacks](linux-native-overlapping-gpu-writebacks.md)
- [Linux native pipeline requests and prewarming](linux-native-pipeline-requests-and-prewarming.md)
- [Linux native dynamic descriptor exhaustion](linux-native-dynamic-descriptor-exhaustion.md)
- [Linux native guarded DirectStorage reads](linux-native-guarded-directstorage-reads.md)
- [Linux native dynamic descriptor allocation](linux-native-dynamic-descriptor-allocation.md)
- [Linux native descriptor sharing across graphics stages](linux-native-descriptor-sharing-across-graphics-stages.md)
- [Linux native missing shader pipelines](linux-native-missing-shader-pipelines.md)
- [Linux native host heap import](linux-native-host-heap-import.md)
- [XCL startup preparation under Wine](xcl-startup-preparation-under-wine.md)
- [Linux native parallel shadow refreshes](linux-native-parallel-shadow-refreshes.md)
- [Fxceless startup controls](fxceless-startup-controls.md)
- [Series S presentation with audio enabled](series-s-presentation-with-audio-enabled.md)
- [Isolated measurements and build times](isolated-measurements-and-build-times.md)

## Evidence index

- [Run observations](../../../data/benchmarks/gmankab/runs.csv) extract timestamps, exit codes and explicit frame/FPS counters from retained logs. An exit of 124 records a harness timeout. A missing exit means the available log had no exit sidecar.
- [Frame timings](../../../data/benchmarks/gmankab/frame-timings.csv) contain the retained runtime timing CSV rows. Read rows in the context of the test configuration and stage.
- [Benchmark log measurements](../../../data/benchmarks/gmankab/benchmark-logs.csv) index timing lines in saved benchmark output. They include trials and repeats. Labels and units use the source file’s format.
- [Test results](../../../data/benchmarks/gmankab/test-results.csv) index suite summaries. Multiple rows can come from repeated runs of the same suite.
- Filenames in the index identify local evidence. Figures reported only in historical replies or reviews appear in the tables in these reports. Captures and title assets are kept out of the public repository.
