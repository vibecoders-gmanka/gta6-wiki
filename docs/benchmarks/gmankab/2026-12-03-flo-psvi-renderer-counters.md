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

## December 3 hardware launches with interface v6

The first hardware launch paired PSVI `dc557e09` with Kyty `6a8dc213`. That Kyty executable accepted renderer interfaces 4 and 5. It rejected the interface 6 renderer and continued through its null renderer. I stopped that launch and used the executable built from PSVI's pinned Kyty revision plus the Linux shader bundle loading fix. [Pinned Kyty source](https://git.disroot.org/flo/kyty/commit/9a9c8ddc234546f71d8ac9def6e61487860d813b)

The compatible pair attached to the RX 6800, accepted Continue, and rendered the illustrated loading screen. It opened the shader store with zero cached modules. From the first heavy report at **230.2 s** to the last report at **345.0 s**, PSVI recorded **165 guest flips**, **zero window image presents**, and **256,825 refused operations out of 291,073 released**. The **14** samples marked stale after the loading screen were black. I stopped the run to use the corrected shader build. Kyty exited normally, the read-only package view detached, and the kernel guard stayed clear.

The original build linked the translator archive but omitted `KYTY_SHADER_INCLUDE_DIR`. This left the ABI 1.6 store-writer and ABI 1.8 entry points disabled in the Rust bindings. I rebuilt the same renderer revision with both the archive and header from the compatible Kyty build. The retry used the known 3,331-module seed, linked call programs, and producer diagnostics. The cache header keyed stamp differed at startup, so Kyty opened an empty store. The corrected writer grew that file from **30 bytes** to **215.4 MB** before the run ended.

The two copied Kyty executables had the same SHA-256 as the original and different modification times. When `KYTY_SHADER_CACHE_STAMP` is unset, Kyty uses the executable's modification time in the key. A C++ check using Kyty's file-clock representation accounted for the exact key differences in all three stores. I made a reflink copy that preserved the original timestamp. The next RX 6800 launch indexed all **3,331** cached modules and accepted Continue. [Kyty build-stamp code](https://git.disroot.org/flo/kyty/src/commit/9a9c8ddc234546f71d8ac9def6e61487860d813b/src/graphics/host_gpu/renderer/pipeline/pipelineSerialization.cpp#L68)

The completed cold diagnostic run requested `validate` with polling. PSVI logged that validation was disabled because it requires submission feedback. In the diagnostic window from **120–360.1 s**, it released **678,664** operations and refused **511,618** GPU-dependent operations. All **15** stale samples after loading were black. The timestamp-preserving launch used the same submission settings. [PSVI validation settings](https://git.disroot.org/flo/kyty/src/commit/dc557e09579a97751921b0e06efd0758b5419fb8/crates/psvi-ffi/src/live/validate.rs#L100) Open-world frame rate and player control remain unverified.

## Warm deferred-resolution run

I reran the timestamp-preserving pair with deferred GPU-dependent resolution, polling, and linked call programs. It indexed **3,331** modules and **48** call programs and built all **473** listed startup pipelines in **7.0 s**. The pipeline cache header pointed to a different driver, so the renderer rebuilt its driver cache.

| Title interval | Operations released | Operations refused | New window images |
| --- | ---: | ---: | ---: |
| 188.3–335.3 s | 248,342 | 0 | 0 |
| 461.3–505.7 s | 127,459 | 112,928 | 0 |

The first interval counted **137,029** pipeline-compilation skips and **64,546** skips of readers that depended on that work. Its last report had **1,057** pending pipeline requests. The **13** retained samples in the interval had identical RGB pixels and were marked stale. The later interval still presented zero new images after compilation skips declined. The producer census linked **19,502** same- and next-frame refusals to two earlier-frame readbacks reported as only partly covered by arena extents. The kernel guard stayed clear during these intervals. [Kyty tracker report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388694)

The title reached the **900 s** run limit. All seven reports from **865.5–895.7 s** showed zero pending pipelines. During that interval PSVI recorded **39 guest flips**, **zero new window images**, and **89,626 refused operations out of 100,343 released**. The kernel guard stayed clear through exit. The persistent refusal path still blocked visible 3D output after the compilation backlog cleared.

## Arena readback and CPU-lowering checks

The retained deferred-run log records a **16-byte** read split evenly across a **64 KiB** arena boundary at the first earlier-frame root. The diagnostic proves that the requested span failed to read back. A missing extent and a failed readback of a fully covered span remain possible causes. I reran all **33** stock upload-arena library tests. They passed, including the case where both adjacent extents hold the span, the case with one missing side, and the bookkeeping after a written extent is evicted. [Arena boundary fixture](https://git.disroot.org/flo/kyty/src/commit/dc557e09579a97751921b0e06efd0758b5419fb8/crates/psvi-record/src/upload.rs#L2679)

I also tested Molier's CPU-lowering PR at `dc099633` with the linked Kyty shader ABI 1.8 bundle in Fedora Linux 45 Toolbox. The backend, resolve, and FFI library suites passed **220**, **91**, and **191** tests respectively, with five ignored in total. The new tests covered the texture-address lookup, canonical-base merging, and reuse of owned texture staging buffers. Vulkan was restricted to Lavapipe. These tests verify behavior of the patch at that revision. The RX 6800 title run above used the unpatched renderer. [CPU-lowering PR report](https://git.disroot.org/flo/kyty/pulls/427#issuecomment-388695)

The optional frame-end write-back path drained the rendered-write list before the frame transition saved it as history. I changed the local test branch to coalesce the list once, pass it to write-back by reference, and retain it for the next frame. An extracted CPU fixture simulated a failed write-back. The old frame transition failed the provenance check, and the patched transition passed. All **191** FFI library tests passed and the release plugin loaded its interface v6 exports. The prior deferred title run had frame-end write-back disabled. Hardware verification of the optional path remains pending.

I tested a second local branch for the 16-byte read. It reads the resident side from the GPU and uses guest memory for the missing side only when prior writer history permits it. The regression exercised both placements and verified that a previous GPU writer on the missing side still causes refusal. All **192** FFI library tests passed with three ignored on Fedora Linux 45 Toolbox. REA found the same **31 ELF exports** as the baseline, and the release plugin loaded with PSVI interface v6. The RX 6800 comparison started with the original cache seed. Whether the recorded title failure takes this path remains unverified.

## Validation with submission feedback

I repeated the stock `dc557e09` run with `PSVI_RENDER_GPU_DEPENDENT=validate` and numeric `PSVI_RENDER_SUBMIT_WAIT=1`. It activated validation feedback and prewarmed **2,220** listed pipelines in **17.9 s**. From **210.7–490.4 s**, the run recorded **370 guest flips**, **zero new window images**, and **1,180,264 refused operations out of 1,293,022 released**. That interval ends before the first submission guard entry. The renderer reported a validation batch still running after **733 ms**. I stopped the emulator after it survived the guarded launcher exit and verified that the read-only source detached. The kernel reported no AMDGPU timeout or reset. [Kyty progress report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388708)

I independently tested PSVI's walk-cache pull request on Fedora Linux 45 Toolbox with Vulkan restricted to Lavapipe. The Resolve, Walk, and FFI suites passed **105**, **12**, and **53** tests respectively, with two ignored in total. The supplied synthetic workload reproduced **39,936 hits from 53,248 walks (75%)**, with zero hits using its legacy switches. This measures cache behavior on synthetic input. [Independent walk-cache test](https://git.disroot.org/flo/kyty/pulls/430#issuecomment-388707)

I repeated the stock validation-feedback run with the same cache seed and `PSVI_SHADER_COMPILE=sync`. The log confirmed synchronous compilation, all **2,220** listed pipelines prewarmed in **17.9 s**, and zero compilation skips or dependent-reader skips. Continue matched at **49.5 s**. From **230.4–895.0 s**, the renderer counted **820 guest flips**, **zero new window images**, and **2,217,391 refused out of 2,441,826 released operations**. Both guards stayed clear through the 900-second run. The result shows the image stall also occurs with synchronous compilation.

## Matched earlier-frame readback trial

I ran stock PSVI `dc557e09` and a local candidate that can read an earlier-frame range split between the GPU arena and guest memory. Both arms used the same Linux native Kyty executable, stock RADV on the RX 6800, polling submission waits, deferred GPU-dependent work, and a seed with **3,331** shader modules and **473** listed pipelines. Continue matched at **50.4 s** on stock and **51.5 s** on the candidate. Both arms completed the 900-second harness run with clear host and renderer guards.

| Renderer | Interval after first report releasing at least 10,000 operations | Guest flips | New window images | Refused / released operations |
| --- | ---: | ---: | ---: | ---: |
| Stock | 184.7–895.7 s | 557 | 0 | 1,137,815 / 1,703,258 |
| Mixed readback candidate | 199.2–895.8 s | 783 | 0 | 1,819,662 / 2,039,474 |

The mixed readback counter stayed at zero in all **179** candidate reports. This run provides no hardware measurements of the mixed read itself. Differences in the amount of guest work released and the time at which the heavy interval began preclude treating the two refusal rates as a matched scene measurement.

The candidate's log recorded a loop-free indirect dispatch requesting **9,661** workgroups against a **7,793**-group allowance. The guard suppressed that dispatch. The hardware probe had confirmed loop abort was working, which had disabled exact readback for this dispatch even though its shader contained no abort checks. I prepared a local fix that uses exact readback and issues isolated launches within the same per-launch allowance. The regression failed against the original selector and passed with the fix. The full Lavapipe runs passed **219** renderer and **191** FFI tests with four ignored. The Linux native plugin loaded its interface-v6 exports. [Previous exact-dispatch work](https://git.disroot.org/flo/kyty/pulls/423) · [Loop-free guard policy](https://git.disroot.org/flo/kyty/pulls/424)

## Loop-free exact record readback on the RX 6800

I ran the local candidate `c27e2d3b` for 900 seconds, with the same executable, seed, polling wait mode and deferred GPU-dependent work as the asynchronous stock arm. Continue matched at **48.9 s**. The title reached the heavy interval at **388.4 s**. Through **895.1 s**, the renderer counted **203 guest flips**, **zero new window images**, and **586,540 refused out of 963,154 released operations**. The host and renderer guards remained clear.

The renderer counted **4,318** indirect record readbacks with **zero** mismatches and **zero** split submissions. It launched the module implicated in the earlier refusal with valid counts. The largest recorded **9,661**-group launch from the mixed-readback run did not appear in this candidate run. Across the trial the asynchronous mode recorded **186,830** pipeline compilation skips plus **233,350** skips of dependent readers. The runs cover different amounts of guest work, so the refusal rates do not measure a like-for-like speedup.

### Synchronous loop-free split hardware check

I ran stock `dc557e09` and split candidate `c27e2d3b` with synchronous pipeline compilation, deferred GPU-dependent work and the same cache seed of **2,220** listed pipelines. Continue matched at **49.1 s** and **49.8 s**, respectively. The candidate took an indirect dispatch of **11,961 groups** through **eight isolated launches**. The GPU record guard matched the group count. The candidate reached **227 exact readbacks** with zero mismatches.

| Run | Interval after first heavy report | Guest flips | New window images | Refused / released operations |
| --- | ---: | ---: | ---: | ---: |
| Stock | 180.3–895.1 s | 785 | 0 | 2,043,633 / 2,261,774 |
| Split candidate | 225.1–245.7 s | 7 | 0 | 24,654 / 30,032 |

The renderer watchdog stopped the candidate at its 700 ms threshold during a later submission containing a looping shader. The read-only package view detached, and the kernel logged no GPU reset. Some earlier indirect records still contained values outside the valid dimension range. These results verify the loop-free split and leave the broader rendering stall unresolved. [Kyty split PR](https://git.disroot.org/flo/kyty/pulls/438)

Flo merged this change into `psvi` at `2dbebe640a0e`. [Merged PSVI revision](https://git.disroot.org/flo/kyty/commit/2dbebe640a0e360216b2a10888fa9c2a04a1300c)

### Indirect argument trace on updated PSVI

I rebuilt with `afc54442` and used synchronous compilation with exact splitting off. A local diagnostic read the 12-byte indirect argument after earlier submissions completed and before the selected dispatch lowered. It captured guest and arena copies for **16** argument records. They differed for **12**. For one record suppressed at the global dispatch caps, the arena words exactly matched the guard's input and the guest copy was zero. The GPU-written tracker covered the range and showed no pending CPU refresh. This locates that discrepancy before the guard. The census attributed **1,568** same-frame refusals to that root. The writer remains unverified. From **210.1–310.1 s**, the run counted **113** guest flips and **zero** new images. [Upstream result](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388749)

The updated tree exposed a Linux unit-test failure in CPU-cost reporting. I moved sampling to the live call site so the formatter can be tested with known samples. The rebuilt renderer, FFI and resolver suites passed **220**, **195** and **95** tests, respectively. The maintainer merged a separate fix in #440 and closed #439. [CPU-cost PR](https://git.disroot.org/flo/kyty/pulls/439) · [Merged follow-ups](https://git.disroot.org/flo/kyty/pulls/440)

### Offline replay after the merged split

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Xeon E5-2670 v3. I replayed four archived command frames in CPU observer mode using the prior replay executable and the rebuilt writer-trace executable on top of the merged split. Both reported the same frame digests, event counts, operation counts and draw counts. The hardware preflight saw the earlier ring timeout in the host journal and stopped the title launch before GPU work began. The writer and the live rendering result remain unverified. [Merged PSVI base](https://git.disroot.org/flo/kyty/pulls/438)

### Graphics input ABI and the first refused writer

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. Both Linux native runs used PSVI `2dbebe64` with the local indirect-writer trace, the same cache seed, deferred GPU-dependent work, polling waits, synchronous pipeline compilation and exact indirect splitting enabled. Both reached the 315 s cap. [PSVI base](https://git.disroot.org/flo/kyty/commit/2dbebe640a0e360216b2a10888fa9c2a04a1300c)

The first build linked the ABI 1.8 archive but omitted `KYTY_SHADER_INCLUDE_DIR`. An early pixel stage reported `Unsupported` while building its input info. The root census counted **24,805** downstream refusals tied to that producer in its own frame. The graphics-input test failed with the same error under the original build settings and passed when given the archive's matching header. I rebuilt the runtime with that header. [Upstream results](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388789)

| Build | Late report interval | Guest flips | Complete presentations | Partial presentations |
| --- | --- | ---: | ---: | ---: |
| Archive without its header | 245.6–310.4 s | 137 | 0 | 137 |
| Archive with matching header | 246.0–310.0 s | 62 | 0 | 62 |

The windows begin at complete renderer report boundaries. They represent different refused work and cannot establish a performance gain. In the second run, the watched indirect dispatch reappeared. The argument in the GPU arena matched the out-of-range guard input, while its guest-memory copy was zero. The trace found a rendered same-frame compute writer candidate `eb7317b2f91c17c4`, an earlier overlapping candidate `6bf3c90884709133` and a command-processor write covering the record. Both stored compute variants passed offline `spirv-val`. The overlapping ranges and valid SPIR-V leave the writer's actual value unverified. The GPU and storage guards remained clear in both runs. [Trace and renderer report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388789)

### Writer snapshots and command-processor order

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. I added an opt-in producer-output trace to the local PSVI `2dbebe64` build. It reads small resolved storage-buffer ranges before and after the selected dispatch, and includes the overlapping bytes and sequence of known command-processor writes. The FFI suite passed **195** tests with **three** ignored. Both title runs used the matching ABI 1.8 header and reached their **315 s** time limit with the GPU and storage guards clear. [Upstream writer report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388798)

The first title run captured 22 before-and-after output ranges. The watched 12-byte record already held `[32461, 32469, 4294967295]` before compute module `eb7317b2f91c17c4` and had the same bytes afterward. The consumer read those words and the guard refused them. The corresponding command-processor ledger entry stored `[0, 1, 1]` and the guest-memory read at the consumer was zero. The late interval **164.2–310.4 s** counted **200** guest flips and **zero** complete presentations. The trace adds waits and is used for ordering evidence.

The second run logged the sequence of the overlapping writes. Two earlier rendered writes were at **127191** and **131750**, followed by the CP reset `[0, 1, 1]` at **131820** and the latest sampled compute writer at **132216**. The GPU buffer held `[60453, 60461, 4294967295]` immediately before and after that last writer. This establishes the order in the renderer's ledger. It leaves the reset's actual upload to the GPU buffer unverified. [Ordered writer trace](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388798)

REA identified imports for `sceAgcAcbDispatchIndirect`, `sceAgcDcbDispatchIndirect` and `sceAgcDriverSubmitAcb` in the locally relinked executable by matching its NIDs to Kyty's library exports. That confirms both indirect dispatch entry points are available to the title. The runtime call site for this record remains unverified.

### Queueing immediate packet writes in the GPU arena

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. Local test commit `7340f477` queues aligned 12-byte immediate packet writes into existing dense arena copies. The guest CPU still sees its write at completion. I used the same cache seed, matching ABI 1.8 archive and header, synchronous shader compilation, polling waits, and exact indirect splitting as the earlier trace. Across the ABI and library suites **503** tests passed and **four** were ignored. [PSVI base](https://git.disroot.org/flo/kyty/commit/2dbebe640a0e360216b2a10888fa9c2a04a1300c)

The first **315 s** run logged **467** queued writes. At three sampled addresses, the GPU arena held `[0, 1, 1]` before compute module `eb7317b2f91c17c4`, after same-address copies were queued at sequences **84513**, **85242**, and **85250**. Other sampled addresses held different words. The watched indirect consumer was absent from this capture. From **145.3–310.4 s**, the renderer counted **170** guest flips, **170** partial presentations and **zero** complete presentations. The GPU and storage guards stayed clear and the read-only package view detached. The trace adds waits, and this run leaves open-world FPS unmeasured.

REA also found imports for `sceAgcAcbWriteData` and `sceAgcDcbWriteData` in the relinked executable. The imports leave the specific writer of this packet unverified.

The second **315 s** run traced only the indirect consumer and logged **658** queued writes. Each of its **16** sampled records had a queued `[0, 1, 1]` packet for the exact same 12-byte range. All 16 read Y and Z as `[1, 1]` from the arena and `[0, 0, 0]` from guest memory. Seven read the full reset. For each record, the ledger also showed a GPU write overlapping the range after the queued packet. For example, the queued packet at sequence **112048** preceded the overlapping write at **112429** and the sampled value `[1409, 1, 1]` at **112459**. Identifying which shader writes the remaining X values requires another producer trace. [Upstream report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

From **205.2–310.2 s**, the focused run counted **149** guest flips, **149** partial presentations and **zero** complete presentations. Both host guards stayed clear and the package view detached. These renderer tests used `KYTY_VK_GUEST_BACKING=0` and leave the open-world xmem comparison pending.

### Finding the source of X in the indirect record

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. Local diagnostic commit `209739c3` traces reset records before and after compute module `eb7317b2f91c17c4` and reserves a separate trace budget for its indirect consumer. The ABI 1.8 FFI suite passed **195** tests with **three** ignored. The guarded run used the same Linux native renderer settings and reached its **315 s** limit. [Upstream report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

All **29** sampled records started at `[0, 1, 1]`. The GPU changed X in **12** records and preserved Y and Z in all 29. Each changed X matched a word from the producer's first storage-buffer input with bit 31 cleared. The three large results, `0x3dc405cf`, `0x40000116`, and `0x400005b4`, matched the input words `0xbdc405cf`, `0xc0000116`, and `0xc00005b4`. All **16** traced consumer reads matched the producer's recorded output. The write ledger shows that an earlier `6bf3c90884709133` write range covers the source of the first large value. Its actual written words remain unverified. [Writer and consumer results](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

The **179.1–310.5 s** interval counted **151** guest flips, **151** partial presentations and **zero** complete presentations. Both host guards stayed clear and the read-only package view detached.

REA decompiled one CPU-side graphics command routine from a bounded slice of the local Linux native executable. Its calls through the `sceAgcAcbWriteData` and `sceAgcAcbDispatchIndirect` imports occur on separate branches. This identifies the CPU command forwarding path. The specific invocation that produced the traced GPU record remains unverified.

### Queueing the resets before the counter shader

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. Local diagnostic commit `a74bd487` also traces overlapping writes to the producer's first storage input. The control held the earlier 12-byte queue behavior and reached the **315 s** time limit. Across **30** before-and-after records, it changed X in **10**. For all 10, `31463d5592dba8ab` was the latest rendered writer of the source word. The matching locally generated SPIR-V passed `spirv-val` and uses atomic addition on its counter buffer. [PSVI issue and previous trace](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

All **six** in-range X changes followed queued **12-byte** resets containing repeated `0x80000000` words. The **four** results above 65,535 followed **8-, 4-, 8-, and 16-byte** packets with the same reset marker. Those four packets stayed on the guest completion path in this control. From **170.9–310.2 s**, the renderer counted **98** guest flips, **98** partial presentations and **zero** complete presentations. Both host guards stayed clear and the read-only package view detached.

REA also decompiled the corresponding direct command-buffer routine in a bounded local executable slice. Its memory-write and indirect-dispatch imports appear in separate branches. The runtime trace supplies the packet order for the counter resets above.

Local test commit `7b7a3446` stages 4-, 8-, and 16-byte packets whose words all equal `0x80000000`, alongside the 12-byte writes. The ABI 1.8 FFI suite passed **195** tests with **three** ignored. In the **315 s** candidate run, all **34** paired records started at `[0, 1, 1]` and produced in-range X values. The largest sampled X was **1,486**. All 16 traced consumer records matched the producer output, and both host guards stayed clear. [Kyty counter-reset report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

| Reset packet bytes | In-range X changes in control | Out-of-range X changes in control | In-range X changes in candidate | Out-of-range X changes in candidate |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 0 | 1 | 6 | 0 |
| 8 | 0 | 2 | 10 | 0 |
| 12 | 6 | 0 | 6 | 0 |
| 16 | 0 | 1 | 12 | 0 |

The candidate reached the heavy rendering interval at **296.7 s**. Through **310.6 s**, it recorded **four** guest flips, **four** partial presentations and **zero** complete presentations. The two runs captured different stages of the workload. The comparison tests counter correctness, and the open-world FPS comparison remains pending.

### Longer run with per-record reads disabled

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. The same counter-reset build reached its **480 s** limit with module and per-record readback diagnostics disabled. Both host guards stayed clear and the read-only package view detached. Continue matched at **49.0 s**. In the **174.7–476.0 s** report interval there were **323** guest flips, **323** partial presentations and **zero** complete presentations. Out of **1,111,490** released operations in that interval, the renderer refused **1,002,616**. [Kyty report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

The dominant dependency root was an indirect dispatch of module `cc50552a429403ce`. Its guest snapshot held `[1214, 1, 1]`. The unit marked the record as written in-unit and listed `4bd4330e618fc5b0` as its only preceding rendered operation. The GPU guard read `[1214, 163, 164]` and suppressed the launch under the existing compute-time allowance. The final diagnostic attributed **998,389** later dependent refusals to this root. The queue log showed zero arena copies for those 12 bytes. The source and timing of the changed Y and Z words remain unverified.

### Focused trace of the remaining dispatch

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. I reran the same opt-in build for **480 s** with module tracing limited to `4bd4330e618fc5b0` and `cc50552a429403ce`. Both cached SPIR-V modules passed validation. The four stores in the former module write signed infinities. In the sampled units its writable buffer began 128 bytes past the latter module's indirect arguments. [Prior dispatch observation](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

All **six** sampled consumer records held `[0, 1, 1]` in the arena. Four held those values in the guest snapshot and two had an all-zero guest copy. The producer's sampled writable spans were larger than the trace's 64-byte output limit. The trace submits open work before sampling, so it did not preserve the earlier same-unit observation and produced no paired producer samples for that record.

From **157.6–475.6 s**, the renderer counted **265** guest flips, **265** partial presentations, and **zero** complete presentations. It refused **1,022,527** of **1,134,854** released operations in that report interval. The two largest dependency roots in this run were clamped indexed draw records. The GPU record had **74,463** instances while the guest snapshot had **zero** for each. Both host guards stayed clear and the read-only package view detached.

### Writer history from the existing guard feedback

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. Local test commit `67f685fd` saves the prepared guard input and logs the preceding overlapping writes when the normal guard reports a rejection. This test adds no GPU readback or submission. The matching ABI 1.8 FFI suite passed **195** tests with **three** ignored.

The two indexed draw records again requested **74,463** instances, with zero in each guest snapshot. Both 20-byte records overlapped the same earlier 48-byte planned write from compute module `31cbcc0156a491e6`. The retained same-frame command-processor ledger contained no overlapping entry. The producer's cached SPIR-V passed validation and contains two atomic increments by one. The exact writer of each instance-count word remains unverified.

The largest refusal chain in this run started separately, when the loop budget rejected compute module `dedb5b342c5fd85d`. The final root report attributed **984,673** later dependencies to it. The cached module passed SPIR-V validation and has one loop. The `175.3–475.1 s` report interval counted **351** guest flips, **351** partial presentations and **zero** complete presentations. The run reached its **480 s** limit with both host guards clear, and the read-only package view detached. This run used `KYTY_VK_GUEST_BACKING=0` and produced no open-world FPS result. [Guard feedback reported upstream](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

### Delaying reservation until the operation uses the descriptor

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. I applied PR #448 at `368a94a7` to the guard-history build. Both arms used the same warm cache seed, ABI 1.8 translator, synchronous shader compilation and polling waits. The Continue matcher hit at **49.4 s** in the control and **48.9 s** in the candidate. The candidate FFI suite passed **196** tests with **three** ignored. REA found the same 31 ELF dynamic exports in the two renderer builds. [Kyty PR and RX 6800 report](https://git.disroot.org/flo/kyty/pulls/448#issuecomment-388862)

| Build | Report interval after the first partial frame | Partial frames | Complete frames | Arena merge flushes at last report |
| --- | --- | ---: | ---: | ---: |
| Control | 175.3–475.1 s | 351 | 0 | 91 |
| PR #448 | 303.5–475.2 s | 183 | 0 | 438 |

The renderer reported **320 MiB** of skipped arena reservations in the control and **15,627 MiB** in the candidate. These are rejected reservation requests. The upfront reservation median was **5.61** and **6.73 ms per guest flip**, respectively, across the reported intervals. The operation timing also includes reservations at the point of use. The candidate entered the heavier rendering phase later and encountered a different dominant refusal, an indirect compute record the guard suppressed after reading **72,224** groups. The two runs reached the **480 s** limit with both host guards clear and detached read-only package views. They leave the effect on open-world FPS unmeasured.

### Unit tests on the latest PSVI integration revision

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 in Toolbox with Rust 1.100.0, the existing ABI 1.8 shader bundle, and the Lavapipe Vulkan ICD selected. I fetched Flo's `fd9388b2` revision, which contains the guarded indirect split from PR #449 and the host staging limit from PR #453. [Integration revision](https://git.disroot.org/flo/kyty/commit/fd9388b26727345aa2fd1ceef35ca9009bcbaf4b) · [Guarded split](https://git.disroot.org/flo/kyty/pulls/449) · [Staging limit](https://git.disroot.org/flo/kyty/pulls/453)

The backend suite finished with **242 passed**, **one failed** and **one ignored**. The failure is `draws_are_charged_in_the_loop_budget`, which stops at `l.pending_cost() > 0` on the exact integration revision. The FFI suite finished with **204 passed**, **zero failed** and **three ignored**, including a pass for the decision snapshots. This run covered unit tests and did not launch the title. [Tracked test failure](https://git.disroot.org/flo/kyty/issues/456)

I repeated both suites with the same render features and Lavapipe ICD on PR #459 at `2ff65eee`. The updated fixture explicitly models a device without a shader abort word. The previously failing test passed. The backend finished with **243 passed** and **one ignored**, and the FFI finished with **204 passed** and **three ignored**. Both suites reported zero failures. [Upstream test report](https://git.disroot.org/flo/kyty/pulls/459#issuecomment-388999)

I also built the release renderer and replay tool. REA read the renderer's ELF dependencies. The library exported the same **31** PSVI entry points as the previous local build, loaded successfully in Toolbox and reported host FFI ABI **6**. The release artifacts are staged for a separate runtime trial.

### Linux native run on PSVI `fd9388b2`

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. I used the same host executable and seed as the previous PR #448 run, with synchronous compilation, polling waits, deferred GPU-dependent operations, the indirect split enabled and `KYTY_VK_GUEST_BACKING=0`. The upstream release renderer omitted the earlier local command-processor write change and tracing options. The **480 s** run reached its time limit with both host guards clear and unchanged storage counters. The read-only package view detached. [PSVI source](https://git.disroot.org/flo/kyty/commit/fd9388b26727345aa2fd1ceef35ca9009bcbaf4b) · [Upstream run report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388981)

The first partial presentation appeared at **130.1 s**. The following report intervals through **476.0 s** recorded **493 guest flips**, **493 partial frames**, and **zero complete scene presentations**. PSVI lowered **145,704 of 1,232,598 operations (11.82%)**. The final report attributed **1,086,287 of 1,087,250** chained refusals to two indexed draws. Each requested **74,463 instances** in the GPU record and had zero in its guest snapshot. The guard clamped each to **65,536**. The recorded counts leave the producer and intended draw count unverified.

In the report windows around **305–460 s**, the upstream build lowered **59,739 of 615,091 (9.71%)** and the earlier PR #448 trial lowered **60,676 of 548,256 (11.07%)**. Both produced zero complete scene presentations. These intervals align by time and span different frames. No controllable open-world FPS was measured. [Earlier PR #448 run](https://git.disroot.org/flo/kyty/pulls/448#issuecomment-388862)

### Compute bindings for the two indirect draw records

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. The earlier producer trace showed the candidate shader running **1,176 workgroups of 64 lanes**. Its validated SPIR-V contains two increment-by-one atomics on the same predicate path. Neither atomic block is on a control-flow cycle. Each instruction can therefore increment its destination at most **75,264 times** in that dispatch. That bound is consistent with the observed **74,463** instances. The descriptor and stride must still be verified against the two instance-count words. [Upstream evidence](https://git.disroot.org/flo/kyty/issues/400#issuecomment-389005)

A local `fd9388b2` build with the readback-free diagnostic ran for **480 s** under the same warm configuration. The selected shader appeared in a carried-taint refusal before lowering, so the run captured zero prepared layouts. After the first mixed presentation interval at **164.9 s**, the renderer reported **310 partial** and **zero complete** presentations through **475.9 s**. Both host guards stayed clear, the storage counters matched, and the read-only package view detached.

I also ran the earlier guard-input revision `67f685fd` with the same binding trace, queued command-processor data and guard-input logging used to diagnose the pair. The **480 s** run produced zero samples from the selected module and no repeat of the **74,463**-instance clamps. After the first partial report at **203.6 s**, it recorded **225 partial** and **zero complete** presentations through **475.7 s**. The host guards stayed clear and the package view detached. The earlier capture remains the only observed instance of that writer and clamped draw pair in these trials.

### Texture invalidation by guest range

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. I tested PSVI PR #460 at `13b3d749`, which retires cached textures based on the canonical guest memory read for each texture. The render-enabled backend suite passed **248 tests** and failed the existing draw-budget fixture. The FFI library suite passed **204 tests** with zero failures. [Kyty PR and test report](https://git.disroot.org/flo/kyty/pulls/460#issuecomment-389009)

I ran the title for **480 s** with the same host executable, warm seed and renderer settings as `fd9388b2`. DMA-BUF import was disabled in both runs. The candidate recorded **322 partial presentations** and **zero complete scene presentations** from the first partial report at **173.0 s** through **475.6 s**. Both host guards stayed clear and the read-only package view detached.

Around **305–460 s**, the base logged **96,546 invalidations over 237 guest flips**, or **407.4 per flip**. The candidate logged **78,214 over 155**, or **504.6 per flip**. The base lowered **59,739 of 615,091 operations (9.71%)** and the candidate lowered **64,125 of 786,902 (8.15%)**. The windows cover different frames and operation counts. This measurement leaves the independent effect on texture correctness and gameplay FPS unresolved.

### Both texture overlap rules on the same write batches

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. Local diagnostic `8241e020` on PR #460 evaluated the old byte estimate and the canonical guest overlap on the same persistent texture table for each reported write batch. All live retirements still used the canonical rule. Each observation shares the same residency history. Two directed tests confirmed the diagnostic counts a disagreement in either direction. [Kyty PR and follow-up](https://git.disroot.org/flo/kyty/pulls/460#issuecomment-389019)

| Report interval | Write batches | Both rules | Old estimate only | Canonical only |
| --- | ---: | ---: | ---: | ---: |
| 5.0–380.1 s | 80,681 | 2,984 | 1,566 | 179 |
| 305.3–380.1 s | 21,446 | 585 | 113 | 85 |

The full capture contains fewer retirement decisions under the canonical rule on the shared table, with a smaller difference in the late interval. Its only alias-map change retired zero images. These counts cover one persistent image table. The broader renderer counter also includes invalidations outside that table.

The **200.0–380.1 s** reports counted **279 partial** and **zero complete** scene presentations. The title ended after a guest read fault about **386 s** after launch. The GPU and storage guards stayed clear and the read-only view detached. The fault's cause remains unverified. The diagnostic adds work to each write batch and measures overlap decisions. It leaves the FPS effect unresolved.

I matched the fault report's instruction bytes to the executable segment of the local PS5 ELF. Its unwind table identified the enclosing routine. REA confirmed that the failing instruction reads a 32-bit value through an address loaded from a guest record immediately beforehand. The following instruction would compare that value with another field. The capture gives the address and operation that failed. It leaves the writer of the guest record and any link to texture retirement unverified.

### Shared host texture-content budget

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. I tested PSVI PR #461 at `9ad56f069`, which gives the three texture-content caches a shared limit and reports their bytes separately. The backend suite passed **251** tests with the existing draw-budget failure and one ignored test. The linked ABI 6 FFI library suite passed **204** tests with three ignored. [Kyty PR and test report](https://git.disroot.org/flo/kyty/pulls/461#issuecomment-389022)

The Linux native run used the same executable, copied warm seed, polling waits and synchronous shader compilation as `fd9388b2`. DMA-BUF was off and the texture-content limit was **1,024 MiB**. The five-second reports recorded a cache peak of **913 MiB** at **180.2 s**. Peak anonymous RSS was **13,274 MiB** at **370.0 s**, when the texture-content cache held **84 MiB** and PSVI accounted for **7,387 MiB** in total. That leaves **5,887 MiB** outside the reported accounting at that observation. Staging peaked at **128 MiB** in each run.

The earlier unmodified run peaked at **15,691 MiB** of anonymous RSS and lacked a separate texture-content counter. The two runs covered different frames. The candidate reached the **480 s** limit with clear GPU and storage guards and its read-only view detached. The reports strictly after its first partial frame counted **338 partial** and **zero complete** scene presentations. The comparison leaves the effect of disabling content reuse and the gameplay FPS effect unresolved.

### Shader resource walker control-flow pruning

I ran all **14** `psvi-walk` tests on exact PR #463 head `c28b9ea2` in the Fedora Linux 45 Toolbox on the Xeon E5-2670 v3. The two new tests check that removing pass-through blocks preserves the reference outputs, and that loop headers and Phi edges keep their visits. Both passed. This was a CPU fixture run. The title and GPU were outside its measurement scope. [Kyty walker PR](https://git.disroot.org/flo/kyty/pulls/463)

### Pre-decoded descriptor walks

**Run by** [@gmankab](https://github.com/gmankab) on the Xeon E5-2670 v3 in Fedora Linux 45 Toolbox. Exact PR #464 head `fc09817a1f62` passed 12 `psvi-walk` tests and three targeted `psvi-resolve` shadow tests. A single release run over one million synthetic stages and 64 descriptor tables measured **0.944 to 0.704 µs per stage** across all shapes and **1.232 to 0.833 µs** for the six eligible shapes. The shadow pass recorded **666,667** decoded stages, **333,333** fallbacks and **zero** mismatches. These timings cover generated CPU workloads. [Kyty exact-head test report](https://git.disroot.org/flo/kyty/pulls/464#issuecomment-389035)

### December 4 matched loading-screen runs

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. I compared upstream PSVI `af482606` with a fresh control run on `fd9388b2`. Both used the same checksummed Linux native Kyty executable and warm seed, the same automated Continue input, synchronous compilation, polling waits, deferred GPU-dependent operations and `KYTY_VK_GUEST_BACKING=0`. REA checked the linked renderer's ELF dependencies. Toolbox loaded it with FFI ABI 6 and the same 31 public PSVI symbols as the control. The measured run used the matching shader translator archive and header after an initial build had linked the stub. [Updated PSVI source](https://git.disroot.org/flo/kyty/commit/af4826060ebdf0e0d15aad55bcd52248ac9e8e03) · [Control source](https://git.disroot.org/flo/kyty/commit/fd9388b26727345aa2fd1ceef35ca9009bcbaf4b)

| Renderer | Run limit | Continue first matched | Loading-screen presents in reports from 130–260 s | GPU-dependent operations in those reports | 3D scene reached |
| --- | ---: | ---: | ---: | ---: | --- |
| `af482606` | 480 s | 95.7 s | 4,983 | 0 | No |
| `fd9388b2` | 270 s | 95.8 s | 4,898 | 0 | No |

The last screenshots in both runs showed the illustrated loading screen. Both runs reached their time limits, the GPU and storage monitors logged zero incidents, the Btrfs device error counters were unchanged, and both read-only package views detached. A separate ARM64 kernel build was using the host CPU during both runs. The earlier `fd9388b2` run reached partial 3D scene presentation at 130.1 s. The fresh control did not reproduce that transition. The two loading-screen runs leave the effect of this renderer update on 3D rendering and open-world FPS unresolved. [Earlier PSVI world-rendering report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388981)

### Linux write tracker with renderer-supplied ranges

**Run by** [@gmankab](https://github.com/gmankab) on the Xeon E5-2670 v3 in Fedora Linux 45 Toolbox. I tested Kyty PR #471 at `885d0fc18a`. The Linux write-tracker suite passed **10 tests** with two measurements ignored. The suite covered alias retention, re-arming a replaced mapping and detection of a deliberately omitted page in the shadow comparison. [Kyty test report](https://git.disroot.org/flo/kyty/pulls/471#issuecomment-389129)

I separately ran the synthetic **40 GiB** address-space fixture with **2,048 MiB** requested live storage and **1,300** extents. The full and live-range scans each reported **1,300** written pages with zero misses. The live scan kept **2,193.7 MiB** registered after pruning. The concurrent host kernel build limits the timing evidence. The fixture checks write reporting on generated memory ranges. Title compatibility and gameplay FPS remain unmeasured for this PR.

### December 4 package reader timing

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. I reran `fd9388b2` for 540 s with the same checksummed executable, seed and options as the control. A local diagnostic in the read-only package bridge timed requests before and after the single helper lock. A separate ARM64 kernel build was active through most of the run. The title accepted Continue at the match for 93.3 s and submitted its first partial 3D frame in the 309.1 s report. [PSVI source](https://git.disroot.org/flo/kyty/commit/fd9388b26727345aa2fd1ceef35ca9009bcbaf4b)

| Time after Continue | Sampled time | FUSE bytes served | Time serving requests under the helper lock | Mean wait to enter the lock |
| --- | ---: | ---: | ---: | ---: |
| 5–85 s | 75.2 s | 1,428.9 MiB | 88.8% | 1.06 ms |
| 5–180 s | 170.5 s | 2,861.9 MiB | 90.0% | 1.39 ms |
| 220–420 s | 196.3 s | 3,075.3 MiB | 96.1% | 1.53 ms |

Each row sums the complete diagnostic intervals inside its window. The helper time includes pipe transfers and scheduler delays. It measures how busy the serial package path was. It leaves disk time, decompression time and guest read scheduling as separate questions.

After the first partial frame, PSVI recorded **219** partial presentations, **zero** complete presentations and **63,057 of 554,321 operations lowered (11.38%)**. The late window capture was black. The final root report assigned **494,796** chained refusals to six suppressions of indirect compute launches. In all six cases the GPU record's third word was `0xffffffff`; the guest snapshots gave three zero words. The six dispatches used two compute modules. Both host monitors stayed clear, Btrfs device counters were unchanged and the read-only view detached.

REA examined both direct callers of the executable's APR submit wrapper found within bounded unwind ranges. The synchronous caller appends a completion write, submits the command buffer, and polls the completion word for value 4 with `sceKernelUsleep(10)`. The other caller submits and links the request into a list without a completion wait in that routine. These are static paths. The run did not measure how often the loading screen used either one.

### December 4 PSVI repeat after the kernel build

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800, Xeon E5-2670 v3, Fedora Linux 45 and Toolbox RADV 26.2.7. I ran `af4826060` for 480 s after the competing build finished. The same Linux native Kyty executable, warm seed, deferred GPU-dependent operation policy and DMA-BUF-off configuration were used with the timed package bridge. Linux CPU pressure recorded runnable tasks waiting for CPU during **0.41%** of this run, compared with **15.3%** during the preceding `fd9388b2` run. Continue first matched at **53.7 s**, and the first partial 3D presentation report was at **179.2 s**. The read-only package helper spent **90.5%** of 169.8 sampled seconds serving requests in the 5–180 s interval after Continue. Both host monitors stayed clear and the read-only view detached. The two runs used different renderer revisions and different host loads, so the loading-time difference leaves each factor's effect unverified. [PSVI revision](https://git.disroot.org/flo/kyty/commit/af4826060ebdf0e0d15aad55bcd52248ac9e8e03)

The following reports recorded **279 partial** and **zero complete** presentations. PSVI lowered **109,552 of 1,006,960 operations (10.88%)**. Two indexed draws each requested **74,463 instances** in the GPU records, with index counts of **30** and **6**. The guest snapshots held zero instances. The guard clamped each to **65,536** and assigned **896,813** later chained refusals to the pair. A compute dispatch also requested **115,200 groups** against its **48,828-group** allowance. The same three records were observed on the earlier `fd9388b2` run. Their recurrence on the newer source identifies where the renderer refused work. The intended counts and open-world FPS remain unverified. [Upstream repeat](https://git.disroot.org/flo/kyty/issues/400#issuecomment-389142)

### December 4 instance-count bindings on the RX 6800

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 and Toolbox RADV 26.2.7. Local revision `ec6ce2f46` applies the readback-free binding trace to `af4826060`. Both runs used the same Linux native host, warm seed, read-only package bridge, synchronous compilation, polling waits and DMA-BUF-off configuration. The 512 MiB trial raised the total arena allowance from 3,803 to 4,059 MiB and held the persistent allocation at 2,971 MiB. Both runs reached the 480 s limit with clear GPU and storage monitors and detached package views. [PSVI source](https://git.disroot.org/flo/kyty/commit/af4826060ebdf0e0d15aad55bcd52248ac9e8e03) · [Upstream binding report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-389149)

| Per-frame arena | First partial 3D report | Subsequent partial / complete | Lowered / released | Frame-region-full roots | Prepared producer layouts |
| --- | ---: | ---: | ---: | ---: | ---: |
| 384 MiB | 207.4 s | 222 / 0 | 77,026 / 643,144 | 30 | 0 |
| 512 MiB | 224.0 s | 227 / 0 | 80,788 / 705,844 | 0 | 16 |

The 384 MiB run reported the watched shader in a carried refusal before it could prepare the dispatch. The 512 MiB run reached the two indexed-draw clamps. They accounted for **623,117** later refusals. The two runs covered different frames. That leaves the effect of arena size on gameplay FPS unresolved.

I matched compute module `31cbcc0156a491e6` at operation **66714** to the two indirect draws in the first affected frame. The **1,176 × 64** dispatch had a **75,262-item** predicate limit. The live binding at set 0, binding 0, array element 3 covered **48 bytes**, with a zero bias and **24-byte** stride. The validated SPIR-V's two increment-by-one atomics targeted **+4** and **+28**. Those offsets matched both the guest addresses and the host arena addresses of the two instance-count words. The normal guards observed **74,463** instances at both. The other five sampled dispatches of the module in that frame bound different output ranges. The diagnostic added no GPU reads or submissions and leaves direct before-and-after values unmeasured.

I validated both captured vertex modules and found they compute `InstanceIndex − BaseInstance` before indexing per-instance data. Vulkan advances both built-ins when `firstInstance` changes. A second draw that only advances `firstInstance` therefore restarts the shader's logical numbering at zero. A split needs to carry the original logical ID into each chunk while keeping the existing per-launch limits. [Vulkan BaseInstance](https://docs.vulkan.org/refpages/latest/refpages/source/BaseInstance.html) · [Vulkan InstanceIndex](https://docs.vulkan.org/refpages/latest/refpages/source/InstanceIndex.html)

### December 4 indexed-draw split fixture

**Run by** [@gmankab](https://github.com/gmankab) on the Xeon E5-2670 v3 in Fedora Linux 45 Toolbox, with Lavapipe and Vulkan synchronization validation. A synthetic vertex shader placed a point for each logical instance ID. I compared one reference draw of **74,463** instances with two submissions of **65,536** and **8,927**. Both submissions in the corrected case used the original draw's base through a Vulkan specialization constant. I tested original bases of **0** and **37**.

| Draw | Visible instance IDs | Comparison |
| --- | ---: | --- |
| Single reference draw | 74,463 | Reference image |
| Split with the Vulkan built-in base for each submission | 65,536 | The second draw repeated the first 8,927 IDs |
| Split with the original shader base preserved | 74,463 | Byte-for-byte equal to the reference image |

Both corrected cases reported zero Vulkan validation errors. The same specialization-constant rewrite passed SPIR-V validation on the two captured vertex modules. The fixture covers instance numbering and attachment load across submissions. PSVI still needs to select the variant and check the GPU-written indexed record before each guarded split. The fixture did not measure title behavior or gameplay FPS.

I separately ran the Linux native title on the RX 6800 with PSVI `af4826060` and local diagnostic `4735396f0`, which reports the full draw command for an existing guard verdict. The run used the same warm seed, 512 MiB per-frame arena and RADV 26.2.7 settings. It reached the **330 s** limit with clear host monitors, matching Btrfs counters and a detached read-only view. The six guard-ledger unit tests passed. [Upstream fixture and title report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-389159)

The indexed-draw clamps did not recur. Three indirect thread-count commands for modules `563607b3e12096a0` and `f87a331f26dd6bf3` instead had `0xffffffff` in the GPU-side Z field and exceeded the global dispatch limits. The first partial report came at **189.8 s**. The following reports through **325.6 s** counted **223 partial** and **zero complete** presentations, and **53,792 of 485,446** operations lowered. The diagnostic run leaves the source of these Z values and the effect of an indexed split on the title unverified.
