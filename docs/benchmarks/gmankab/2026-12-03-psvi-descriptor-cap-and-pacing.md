# PSVI descriptor-cap and presentation-pacing checks

**Tester** [@gmankab](https://github.com/gmankab). Fedora Linux 45 Toolbox, Rust 1.100, Xeon E5-2670 v3, 48 GiB DDR4. These checks used the CPU and two retained title captures. The RX 6800 runtime jobs are tracked separately. [Earlier hardware runs](2026-12-02-flo-psvi-cpu-patches.md)

## Strided descriptor cap

I applied Bistrus's PR patch to PSVI `dc557e09` and compared that tree with the same base. The recorder regression passed on each. A separate probe called the compiled `psvi_ir::resolved::buffer_cap` across all nonzero 14-bit stride values at the extent boundary and around the record-count sentinel, with and without the high packed flag. [Base](https://git.disroot.org/flo/kyty/commit/dc557e09579a97751921b0e06efd0758b5419fb8) · [Patch](https://git.disroot.org/flo/kyty/commit/cac73c02232a4275665aecd4168c7fe430098298) · [Upstream test report](https://git.disroot.org/flo/kyty/pulls/426#issuecomment-388683)

| CPU evaluations per revision | Base cap | Patched cap |
| --- | ---: | ---: |
| 65,528 strided cases above 1 GiB, below the record-count sentinel | 1 GiB | 256 MiB |
| 131,072 remaining cases, including bounded extents exactly at 1 GiB and zero-stride sentinel cases | Matches expected cap | Same as base |
| **196,600 total** | **All assertions passed** | **All assertions passed** |

The probe measures the range cap used by the planner and recorder. It supplies a controlled check for one source of staging pressure.

## Producer diagnostics

The older CPU-patched run's census attributed a downstream weight of **1,319,713** to **746** original roots where linked call programs were missing. The existing in-segment retry regression from PR #402 still passed on `dc557e09`. It preserves the operation indices and writer ranges when the segment gains its first valid check in a second walk. [Merged fix](https://git.disroot.org/flo/kyty/pulls/402) · [Tracking update](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388686)

The queued producer census retains the emulator and seed used for the matched renderer run. It enables linked call programs, validate mode and the producer diagnostics. Its purpose is to identify remaining writer refusals after the matched hardware run. [World rendering tracking issue](https://git.disroot.org/flo/kyty/issues/400)

## Presentation pacing in retained captures

REA resolved three direct calls to the title's flip-rate import. At each site the rate argument derives from a runtime value, subtracting one and clamping a zero input to zero. The capture reader found three VideoOut settings with rate **1** in each of the two retained captures. Kyty treats rate 1 as **two vblanks per eligible flip**, equivalent to 30 presentation slots per second at 60 Hz. These settings describe the intended pacing. Controllable open-world FPS remains unmeasured. [Kyty VideoOut scheduler](https://git.disroot.org/flo/kyty/src/commit/15738438542009f45bad5434fa5fd3fdea378aa7/src/graphics/presentation/videoOut.cpp) · [Rendered-image counting](2026-12-03-flo-psvi-renderer-counters.md)
