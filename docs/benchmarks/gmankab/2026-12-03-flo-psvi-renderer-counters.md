# PSVI renderer checks and black-window accounting

**Tester** [@gmankab](https://github.com/gmankab). Fedora Linux 45, Intel Xeon E5-2670 v3, 48 GiB DDR4, and AMD Radeon RX 6800. The new renderer was built and tested inside the Fedora Toolbox. The reprocessed PS5 hardware logs used stock RADV 26.2.7. [Original RX 6800 runs](2026-12-02-flo-psvi-cpu-patches.md)

## Latest PSVI build

I built PSVI `dc557e09` with the same Kyty ABI 1.8 translator bundle used for the previous comparison. The shared library loaded and reported PSVI interface v6. The loop-probe shader passed SPIR-V validation and the instrumentation test passed. The validator feedback test passed on llvmpipe with Khronos validation enabled, with zero VUID diagnostics. [PSVI revision](https://git.disroot.org/flo/kyty/commit/dc557e09579a97751921b0e06efd0758b5419fb8) · [RADV loop-abort change](https://git.disroot.org/flo/kyty/pulls/424)

The first-pass reports for the same four retained frames matched between `56b6d323` and `dc557e09` in counts and digests, covering **6,284 operations**. Both executables completed three passes. This check covers the CPU command scanner. The llvmpipe run exercises validator feedback on a synthetic fixture.

## Rendered images in the earlier hardware runs

The recorder exposes separate guest flip, window present, and rendered-image counts. REA identified two direct calls to the PS5 VideoOut flip API in the same title procedure. Both pass buffer index **−1**, which Kyty defines as a blank flip. The hardware log analysis below uses the PSVI window's rendered-image counter and the original screenshots. [Kyty VideoOut](https://git.disroot.org/flo/kyty/src/commit/15738438542009f45bad5434fa5fd3fdea378aa7/src/graphics/presentation/videoOut.cpp)

| Earlier PSVI `56b6d323` trial | Interval after first heavy report | Guest flips | Window image presents | Captured window |
| --- | ---: | ---: | ---: | --- |
| CPU patches off | 400.5–895.4 s | 860 | 859 | Black |
| CPU patches on | 239.7–895.1 s | 979 | 979 | Black |

The intervals span different amounts of time. The CPU-patched run averaged **1.49 window image presents per second** with a black window. All **61** saved renderer samples in that interval were pixel-identical black RGB images. The samples span **248.0–894.1 s**. It refused **2,486,705 of 2,679,711 released operations**. The recorded categories were **1,897,557 host**, **486,170 upstream-missing**, **60,133 resolve-safe-lane**, and **42,845 upstream-carried**. The current renderer includes more detailed host refusal reporting. The next hardware run will pair those reasons with image evidence and window counts. [Host refusal reporting](https://git.disroot.org/flo/kyty/pulls/385)
