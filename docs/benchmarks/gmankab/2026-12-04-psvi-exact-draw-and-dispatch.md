# PSVI indexed draws and indirect dispatch splitting

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, 48 GiB RAM and Radeon RX 6800 with Toolbox RADV 26.2.7. The PSVI base was `f88a4fad3`. Both Linux native title runs used the same warm seed, 512 MiB per-frame arena, synchronous compilation, polling waits and read-only package view, with DMA-BUF off. [Upstream revision](https://git.disroot.org/flo/kyty/commit/f88a4fad334b3de89bafc089eb89354e6e5b0310) · [Earlier indexed-draw evidence](2026-12-03-flo-psvi-renderer-counters.md#december-4-indexed-draw-split-fixture)

## Indexed draws

The candidate `5daa8a783` reads GPU-written indexed commands for the two selected vertex modules after earlier submissions complete. It keeps each draw within the original instance limit and work allowance, preserves the original shader-visible instance base and checks all five words against the guard's reading. The lowering test verified two separate submissions, correct attachment reload and the existing guard path for invalid commands. [Candidate](https://git.disroot.org/gmanka/kyty/commit/5daa8a783)

| Synthetic workload | Expected instance IDs | Observed |
| --- | ---: | ---: |
| Unmodified shader, two submissions | 74,463 | 65,536 |
| Original instance base preserved, two submissions | 74,463 | 74,463 |

The corrected image matched the single-draw reference on Lavapipe and the CPU-generated reference on the RX 6800. Original bases **0** and **37** both passed with zero Vulkan validation errors. Each GPU submission used at most **65,536** instances. The Rust shader rewrite also passed SPIR-V validation for both captured vertex modules. Vulkan defines `BaseInstance` from the draw command, so retaining its original value keeps the shader's logical ID continuous across the split. [Vulkan BaseInstance](https://docs.vulkan.org/refpages/latest/refpages/source/BaseInstance.html)

The candidate title run reached its **480 s** limit. It read back **42** indexed commands for the selected shaders. Every one fit the instance cap, leaving the in-title split path unexercised. After the first partial report at **192.2 s**, it recorded **542 partial** and **zero complete** presentations through **475.0 s**, with **164,448 of 1,527,750** operations lowered. Both host guards stayed clear, the Btrfs counters matched and the package view detached.

## Indirect compute dispatch

The indexed candidate's title run also encountered two GPU-written thread-count records beyond the global limits. A third command used **115,136** groups with module `f6a56361590944b2`, above its **48,828-group** loop allowance. Candidate `a3c62e436` opts that module into exact splitting with the abort word still enabled. The lowering test verified three ordered, contiguous submissions under the existing allowance. It also verified that a module reading `NumWorkgroups` stays ineligible. [Candidate](https://git.disroot.org/gmanka/kyty/commit/a3c62e436) · [Upstream indirect dispatch split](https://git.disroot.org/flo/kyty/pulls/449)

The first compute trial reproduced the guard rejection at **115,168 groups** but exposed a selection bug in that candidate. PSVI enables a global indirect cap by default, and the new selector required the cap to be absent. I stopped that trial after confirming the bug. Reports after the first partial interval counted **192 partial** and **zero complete** presentations. The host monitors stayed clear, device counters matched, and the package view detached. The run overlapped a separate low-priority AnyKyty test build.

Revision `4191bc981` accepts selected commands under the configured cap. Its test covers both the default **4,194,304-group** cap and a lower cap that rejects the example command. The render-enabled backend suite passed **260 tests**, with one ignored. [Cap selection fix](https://git.disroot.org/gmanka/kyty/commit/4191bc981)

The corrected **340 s** Linux native title run lowered a GPU-written **115,176-group** command for `f6a56361590944b2` into **three submissions** under the **48,828-group** allowance. The guard confirmed the original count, with zero exact-record mismatches and no loop cap firing for the split operation. The earlier `563607b3e12096a0` thread-count command still exceeded the global limits with GPU-side counts of **1,073,744,636 × 720 × 482**. It was refused before launch. The title reached its time limit, both host monitors stayed clear, device counters matched and the read-only view detached. The AnyKyty fixture linked at low priority during part of the run. [Upstream report](https://git.disroot.org/flo/kyty/issues/400#issuecomment-389177)

After the first partial report at **187.8 s**, the reports through **335.1 s** counted **145 partial** and **zero complete** presentations, with **50,091 of 335,537** operations lowered. PSVI read back **28** selected indexed commands, all within the cap. Neither player control nor open-world FPS was verified.

Kyty merged the isolated compute patch in PR **#482**. On upstream PSVI `36d5a93c`, the branch passed both workspace build checks, **218 FFI tests** including unchanged decision snapshots, and the Lavapipe indirect-record fixture. The RX 6800 title result above comes from the paired experimental branch. [Kyty PR #482](https://git.disroot.org/flo/kyty/pulls/482)

## Follow-up trace of rejected thread counts

A **400 s** run on the same system logged overlapping writes when the existing indirect guard rejected a command. It added no GPU readbacks or waits. One affected `563607b3e12096a0` command reached the guard with **32,541 × 32,549 × 4,294,967,295** threads, though the renderer's write ledger also contained a command-processor write of **[0, 1, 1]** to the same record. The ledger identifies overlapping candidates. It does not establish which operation supplied the rejected values. [Earlier record sampling](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388798)

After the first mixed interval at **224.2 s**, reports through **396.0 s** counted **143 partial** and **zero complete** presentations, with **52,275 of 481,452** operations lowered. A low-priority workspace build overlapped this run. The run reached its time limit, the host guards stayed clear, device counters matched and the package view detached. Player control remained unverified.

## Queued counter reset experiment

I reapplied the test branch's immediate packet copy to the renderer used above. With `PSVI_RENDER_QUEUE_CP_DATA=1`, that branch queues selected writes to resident arena buffers while retaining the existing guest completion path and GPU guards. The **400 s** warm run logged **2,246** queued writes and **zero** indirect records zeroed by the guard. The earlier trace logged six zeroed records. The runs reached different guest frames at different times, so this comparison establishes the observed counts for those runs. [Test branch](https://git.disroot.org/gmanka/kyty/src/branch/test/psvi-resident-counter-current) · [Earlier packet-write experiment](https://git.disroot.org/flo/kyty/issues/400#issuecomment-388834)

After the first partial interval at **180.2 s**, reports through **395.0 s** counted **304 partial** and **zero complete** presentations, with **85,611 of 1,118,903** operations lowered. The largest dependency chain followed a rejected descriptor for nearly **4 GiB** of strided buffer data. The renderer attributed about **1.03 million** downstream refusals to that root. Both host guards stayed clear, the Btrfs counters matched and the package view detached. The reset code remains experimental.

The initial trial used a different Kyty executable, which rejected the cache's build stamp and loaded zero cached modules. The warm rerun used the preserved executable and loaded **3,499** cached modules. The initial trial is excluded from the comparison. REA traced the indirect dispatch flags back to compute shader metadata in two guest call sites. Their link to the rejected runtime commands remains unverified.

## Indirect guard ordering and validate-mode title run

The planner fixture reproduced an indirect guard reading its record before a queued copy updated that record. With the fix, an overlapping copy runs before the guard and a disjoint copy preserves the original guard order. The patched PSVI `ef350d70` branch passed **264 backend tests**, **229 FFI tests** including unchanged decision snapshots, both workspace build checks, and the Lavapipe indirect-record fixture. Kyty merged the patch. [Kyty PR #486](https://git.disroot.org/flo/kyty/pulls/486)

With the isolated patch, the **400 s** warm RX 6800 run used `PSVI_RENDER_GPU_DEPENDENT=validate`, synchronous compilation, and `PSVI_RENDER_SUBMIT_WAIT=1`. A workspace build overlapped the run. After the first mixed interval at **322.1 s**, it recorded **74 partial** and **zero complete** presentations through **395.5 s**, with **19,233 of 126,766** operations lowered. The run reached its time limit, both guards stayed clear, and the read-only package view detached. Eleven refusals from unmapped buffer descriptors accounted for about **99,600** of **109,162** chained refusals. [Upstream RADV findings](https://git.disroot.org/flo/kyty/pulls/485)

The guard also rejected a **110,424-group** record with the same **48,828-group** allowance seen in the earlier test. The module ID was `548aa49285cc1364`. The local shader records give it the same guest code and program-key hashes as `f6a56361590944b2`. Both SPIR-V variants passed validation and neither declares `NumWorkgroups`.

In the next **400 s** run with the same renderer, I added both IDs to the exact-dispatch list and used `PSVI_RENDER_DESC_UNMAPPED=null`. The run recorded **zero unmapped-descriptor roots**. Module `548aa49285cc1364` took the exact path with **46,840 groups**, within the allowance for one submission. A separate module, `c8b4a54165649bb3`, requested **68,360 groups** and exceeded its **48,828-group** allowance. Its guest code and program-key hashes differ from the earlier pair. From after the first partial report at **316.4 s** through **396.4 s**, the renderer recorded **five partial** and **zero complete** presentations. Both host guards stayed clear, Btrfs counters matched, and the package view detached. The two runs reached different numbers of guest frames. Open-world FPS and the xmem comparison remain unverified.

## Current PSVI with all three dispatch variants selected

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, 48 GiB RAM and Radeon RX 6800 with Toolbox RADV 26.2.7. The **600 s** Linux native run used PSVI `e6250b19` with validate mode, synchronous compilation, polling waits, null substitution for unmapped descriptors, and exact splitting selected for the three observed modules. It loaded **3,499** cached modules and **2,239** programs with DMA-BUF off. After the first partial report at **402.4 s**, the reports through **595.2 s** recorded **101 partial** and **zero complete** presentations, with **46,796 of 254,087** operations lowered. A separate low-priority AnyKyty build overlapped part of the run. Both host guards stayed clear, the device counters matched, and the read-only package view detached. Player control and the xmem FPS comparison remain unverified. [PSVI source](https://git.disroot.org/flo/kyty/commit/e6250b19d3ce761d535c64cb812e458d945394c2) · [Selector diagnostic](https://git.disroot.org/flo/kyty/pulls/487)

PSVI reported **154** exact group-count readbacks, **77** split records, **zero** mismatches and **zero** records over the global cap. One command for module `548aa49285cc1364` used **109,464** groups above the previous **48,828** per-submit allowance. The guards accepted the split without changing the original count. REA and disassembly also confirmed that a guest asynchronous compute command builder passes the indirect dispatch modifier from shader metadata. The live call sites for these selected modules remain unverified. [Exact-dispatch change](https://git.disroot.org/flo/kyty/pulls/482) · [Guard-order fix](https://git.disroot.org/flo/kyty/pulls/486)

Six original validation refusals for predicted reads that differed from the GPU values accounted for **210,588 later chained refusals** out of **215,288** chained refusals in the root report. One logged example was compute module `a5144f5751c73373`, dispatch **16 × 16 × 1**, tag `106318`. A four-second CPU sample during the transition placed each of four shader compiler workers at **94.9–98.8%** of one core. The snapshot shows compilation was active during this transition. [Upstream Linux RADV study](https://git.disroot.org/flo/kyty/pulls/485)

The FFI suite initially failed its shader-program prewarm test intermittently. Its persisted IDs failed the real cache check, making the result depend on when the worker ran. With valid IDs and a wait for the result, **229 FFI tests passed** with five ignored, decision snapshots were unchanged, and the targeted test passed **24 repeats**. This change affects the fixture. [Test fix](https://git.disroot.org/flo/kyty/pulls/488)

## Replay across synchronous pipeline waits

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3, 48 GiB RAM and Radeon RX 6800 with Toolbox RADV 26.2.7. The **600 s** Linux native run used the same executable, save, warm shader seed, and renderer flags as the run above. A synchronous pipeline wait had submitted all six lost predicting batches outside the replay boundary. The patch keeps such batches open until their validation result can be replayed. A low-priority C++ build overlapped part of the test. Both host guards stayed clear, Btrfs device counters matched and the read-only view detached. [Kyty PR #491 and exact source](https://git.disroot.org/flo/kyty/pulls/491)

| Renderer counter | Previous run | Pipeline-wait patch |
| --- | ---: | ---: |
| Predicting batches lost outside replay | 6 | 0 |
| Batch aborts | 6,182 | 9,044 |
| Suffix operations replayed | 8,813 | 6,687 |
| Partial presentations, including the first partial interval | 102 | 63 |
| Complete presentations in the corresponding reporting windows | 0 | 3 |

In the patched run, the reporting window began at **388.6 s** and ended at **595.1 s**. The three complete output screenshots at **437.4 s**, **484.3 s** and **522.0 s** were nearly uniform blue. The complete counter records accepted presentation. World geometry and player control remain unverified. These runs reached different guest frames and do not supply an FPS comparison.

Two indexed draws requested **74,232 instances** and the GPU guard limited each to **65,536**. The draws used vertex modules `30e62f8205a0ed55` and `b3a8ec41d6d93e80`. The root report attributed **145,525 later chained refusals** out of **146,905** total to these two clamped records. The linked FFI suite passed **229 tests** with five ignored and unchanged decision snapshots. [Pipeline-wait fix](https://git.disroot.org/flo/kyty/pulls/491)

REA inspected another local portion of the guest compute setup. The decompiler and instruction listing agreed that it copies the modifier word from a compute shader metadata record into the dispatch context. The earlier command builder reads the same context field when scheduling an indirect dispatch. The observed failing live draw and dispatch records have not been linked to this static call path.

## Indexed draws after prediction replay

**Run by** [@gmankab](https://github.com/gmankab) on the RX 6800 with Fedora Linux 45 and Toolbox RADV 26.2.7. The local revision `b8da2dc2e` reopened the exact indexed path for non-predicted draws in validate mode. Its targeted planner test passed with validate mode enabled. The **600 s** Linux native title run used the same save and a newer warm cache from the pipeline-wait run. It loaded **3,569 modules** and **2,243 programs**. Both host guards stayed clear, the Btrfs device counters matched, and the package view detached. A low-priority AnyKyty build overlapped part of the run.

PSVI read back **124** indexed commands for the selected shaders and found **two** over the per-draw instance allowance. It split the draw using vertex shader `b3a8ec41d6d93e80` and verified all five GPU command words, including its **74,463** instances. The draw with vertex shader `30e62f8205a0ed55` still ran through the guard, which limited **74,463** to **65,536**. The shader store identifies a writable storage image in that draw's pixel shader `16042a3744b3f449`, and SPIR-V disassembly confirms an `OpImageWrite`. The current exact path excludes draws that bind storage images. [Indexed split source before the validate change](https://git.disroot.org/gmanka/kyty/commit/5daa8a783) · [Predicting-batch fix](https://git.disroot.org/flo/kyty/pulls/491)

From the first partial interval at **286.3 s** through **595.5 s**, the renderer counted **289 partial** and **zero complete** presentations. Captures showed the illustrated loading screen followed by blue frames. There were **zero lost predicting batches**. Of **799,966** chained refusals, the root report attributed **656,088 later refusals** to the clamped draw and **141,952** to four unreadable descriptor-line roots. The latter have a separate upstream proposal. Player control and open-world FPS remain unverified. [Unreadable descriptor-line proposal](https://git.disroot.org/flo/kyty/pulls/489)

## Write-only storage images in split draws

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45 with a Radeon RX 6800 and Toolbox RADV 26.2.7. The local revision `298c891d0` admits write-only storage images to selected exact indexed splits when the draw has no storage-image feedback or heap alias. Each split retains the image access and a host wait before the next submit. The two targeted planner tests passed, including the case that keeps a read-write storage image on the guarded path.

| Fixture | Expected marked texels | Split with unchanged base | Split with original base preserved |
| --- | ---: | ---: | ---: |
| Lavapipe, using a single unsplit draw as reference | 74,463 | 65,536 | 74,463 |
| RX 6800, using the CPU-generated reference | 74,463 | 65,536 | 74,463 |

The corrected storage images matched every reference texel for original bases **0** and **37**. Khronos synchronization validation reported zero Vulkan errors on both devices.

The **600 s** Linux native title run used the same seed and renderer flags as the preceding indexed test. It also included the invalid buffer-range tracking change from #489. The final captures at **556.6 s** and **596.0 s** still showed illustrated loading artwork. The selected indexed path recorded **zero** readbacks, so the title run did not exercise the storage-image change. The last completed flip during loading recorded **4,137** submissions and **32.7 s** waiting for units. Both host guards stayed clear, device counters matched, and the package view detached. A local file search overlapped part of the run. [Buffer-range proposal](https://git.disroot.org/flo/kyty/pulls/489)

REA and the x86-64 instruction listing agreed that the guest indexed-draw callback passes a data offset and a modifier from draw state to `AgcDcbDrawIndexIndirect`. The instance count is read from the indirect record. The callback remains unverified as the live caller for the two selected draw sites.

## Warm-cache follow-up with GPU engine sampling

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. The **750 s** Linux native run reused the same `298c891d0` renderer and settings, with a fresh reflink of the cache left by the previous run. PSVI indexed **3,592** shader modules, loaded a **335 MiB** Vulkan pipeline cache and accepted Continue at about **50 s**. DMA-BUF was off. Both guards stayed clear, Btrfs counters matched, and the read-only view detached.

The partial-presentation reports from **298.3–745.5 s** counted **434 partial** and **zero complete** presents, **17,331** units and **149,461** lowered operations out of **1,527,429** released. The last five images were uniform blue. The reports accumulated **284.1 s** in the host unit-wait path, which includes handing work to the device thread and awaiting its response. DRM process counters sampled approximately every two seconds recorded **40.6 s** of graphics-engine activity in the corresponding **447.9 s** interval. The largest single report had **1,528 units**, **16.48 s** in the host unit-wait path, one partial present and zero pending pipelines. These observations measure the loading transition.

The final root report attributed **1,378,200** of **1,382,570** chained refusals to one refused strided buffer descriptor. Its requested span was `0xffffff00` bytes from **268,435,440** records at stride **16**, above the renderer's **2 GiB** plausibility check. The log identified slot 0 and operation 96252. The producer module and whether its descriptor is valid remain unverified. [Descriptor check](https://git.disroot.org/flo/kyty/src/commit/e6250b19d3ce761d535c64cb812e458d945394c2/crates/psvi-backend/src/render/lower.rs) · [Proposal to report the refusing module](https://git.disroot.org/flo/kyty/pulls/492)

REA decompiled a small guest compute callback and located the state bit controlling its indirect-dispatch branch. The x86-64 listing confirmed a tail call that receives the saved indirect offset and a modifier from dispatch state. The callback's relationship to the live refused operation remains unverified.

## Null-descriptor and refusal-attribution trial

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I applied both commits from Kyty PR #492 on top of `298c891d0`, yielding local revision `65c507623`. Two low-address handling tests and the null-buffer staging test passed in Toolbox. [Kyty PR #492](https://git.disroot.org/flo/kyty/pulls/492)

The first launch used the shader archive without its matching include directory. Uncached graphics shaders failed when they requested vertex or pixel input information. REA and ELF relocation inspection confirmed that the incomplete build used the fallback path for vertex input information. I stopped that launch and terminated the remaining emulator process after its scope stopped. The comparison below uses the rebuilt renderer with the ABI 1.8 header. A game-free ABI test verified vertex and pixel input generation, translation and emission before launch.

The corrected **750 s** Linux native run used the same reflinked warm seed, host executable and settings as the preceding `298c891d0` run, with DMA-BUF off. Both guards stayed clear, Btrfs counters matched, and the read-only view detached. The reports from **428.3–746.9 s** counted **292 partial** and **zero complete** presents, **19,213** units and **119,484** lowered operations out of **1,098,870** released. The final four images were uniform blue. PSVI recorded **196.1 s** in the host unit-wait path, and DRM counters recorded **33.1 s** of graphics-engine activity across a corresponding **318.5 s** sample. The runs entered the partial-presentation phase at different times. Player control and open-world FPS remain unverified.

The oversized descriptor from the preceding run was absent from this trace. The dominant chain instead started at operation **124488**, a compute dispatch using first-walk module `d224407bbff5e217`. The recorded plan requested seven workgroups. Validation rejected the first prediction and the second walk returned `writes_differ`. The root accounted for **976,048 of 986,933** attributed chained refusals, including **974,581** in later frames. The final counters reported **225** segment restarts, **zero** restart-limit hits and **one** lost `writes_differ` walk. The implementation restarts only when the second walk supplies canonical buffer write ranges. The single loss at zero limit hits points to a changed page-table footprint without such ranges. The precise classification of the second stage remains unverified. [Segment restart implementation](https://git.disroot.org/flo/kyty/pulls/484)

An earlier compute module, `5034d263a2ad2234`, hit its loop cap with the launch guard reporting **5** and **15** workgroups in separate units. The cached module passed offline Vulkan 1.3 SPIR-V validation and contains nine structured loops. The trace identifies the module. It leaves the particular loop and its live inputs unverified.

## Rewalk write-footprint trace

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I added logging at the rewalk rejection and repeated the Linux native run with the same warm seed, ABI 1.8 translator and validation settings. DMA-BUF was off.

Operation **119486** returned `writes_differ` with no new canonical buffer ranges. The renderer classified both walks as excluding device-address writes. The second walk had a stage marked `Unknown` that used module `d224407bbff5e217`. The renderer's structural footprint comparison refused the rewalk even though its module facts excluded page-table writes. The final interval reported **142** segment restarts, **zero** restart-limit hits and **one** lost `writes_differ` walk. [Rewalk implementation](https://git.disroot.org/flo/kyty/pulls/484)

The reports after the first partial interval at **391.1 s** through **715.4 s** counted **382 partial** and **zero complete** presents, with **119,714** of **1,290,293** released operations lowered. A separate indirect dispatch of module `5034d263a2ad2234` launched **3,297** workgroups and hit its loop cap. The renderer aborted it on the GPU after **757 ms**, and the run supervisor stopped the trial before the planned 750-second limit. The host GPU and storage monitors recorded no matching kernel events, Btrfs counters matched, and the read-only view detached. Player control and open-world FPS remain unverified.

The local rewalk patch uses the renderer's existing write classification. It preserves the canonical buffer range check and validation of predicted inputs. The Toolbox build passed **232** CPU tests, including the decision snapshots and cases with missing shader facts or writes outside the first walk's ranges. The built renderer also passed the ABI 1.8 graphics input test.

## Live comparison with the rewalk fix

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. The patched renderer reused the trace run's warm seed, emulator, shader translator and options. DMA-BUF was off. I limited the patched run to **500 s** so it would end before the earlier compute timeout. It reached that limit with clear host monitors, matching Btrfs counters and a detached read-only view.

| Renderer | First partial interval | Last report in the first 500 s | Partial frames after the first interval | Complete world frames |
| --- | ---: | ---: | ---: | ---: |
| Tracing build | 391.1 s | 495.3 s | 184 | 0 |
| Rewalk patch | 315.8 s | 493.1 s | 200 | 0 |

The runs reached different guest frames in that time. By the last report in the first 500 seconds, the tracing build logged one `writes_differ` rejection with **391,469 of 391,472** chained refusals attributed to it. The patched build logged zero `writes_differ` rejections and one graphics operation reaching the rewalk limit. The trace attributed zero downstream refusals to the latter. The newest output files contained only black and blue pixels. Player control and open-world FPS remain unverified.

Two clamped indexed draws accounted for **407,306 of 407,818** chained refusals in the patched run. Both requested **74,463 instances** and the guards launched **65,536**. Their vertex modules, `30e62f8205a0ed55` and `b3a8ec41d6d93e80`, were already selected for indexed readback. The run counted **140 indexed readback attempts** and **zero oversized indexed records** through that path. The log identifies the draws and the guard outcomes. It leaves the exact readback decision on those two draws unverified.

The standalone upstream rewalk change passed **229** CPU tests on the PSVI branch, including the regression and the decision snapshots. The live comparison used the same change on the tracing stack. [Kyty PR #498](https://git.disroot.org/flo/kyty/pulls/498)

REA decompiled a separate guest routine that copies an indirect dispatch flag word from a resource object. The consumer tests bit zero before handing the modifier to the AGC dispatch API. Disassembly confirmed the field copy and test. The relationship of that dispatch path to the two indexed draws remains unverified.

## Indexed readback trace

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I kept the rewalk fix, warm seed and shader ABI, added logging around the existing indexed readback decision, and used a **420 s** limit. The run reached that limit with clear GPU and storage monitors, matching Btrfs counters and a detached read-only view.

The renderer read back **90** selected indexed commands. The largest held **6,817 instances** and the GPU guard recorded zero indexed clamps. The two oversized draw records from the previous run therefore leave their exact readback decisions unverified. REA confirmed a direct call to the guest indexed-indirect AGC wrapper in a local executable slice. The call's flag test and buffer offset come from guest state. The dynamic source for either oversized command remains unverified.

After the first partial interval at **295.4 s** through **415.2 s**, the run counted **203 partial** and **zero complete** presentations, with **59,818** of **427,506** operations lowered. All **370,718** chained refusals traced to operation **90522**, a refused read-only strided buffer descriptor in compute module `6aac6843f2f4e0e9`. It declared **268,435,440 records** at stride **16**. The same descriptor appeared in the preceding trial. [PSVI descriptor bounds](https://git.disroot.org/flo/kyty/pulls/426)

## Capped descriptor trial

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I reran the same renderer and warm seed at the **420 s** limit with the existing capped descriptor mode. The bound range for a mapped oversized buffer stays within the readable prefix and the renderer's **256 MiB** cap. The cached SPIR-V for module `6aac6843f2f4e0e9` passed Vulkan 1.3 validation. Its accesses to the affected slot check the bound size supplied by the renderer.

The run reached its time limit with clear GPU and storage monitors, matching Btrfs counters and a detached read-only view. Its **415.5 s** report showed no partial world presentations. The first traced refusal chain came from module `cc50552a429403ce`. Operation **131196** requested **432 MiB** in new transient staging, which would have taken the region to **647 MiB** against a **512 MiB** budget. The renderer rolled back the staging and refused the operation. The trace attributed **41** chained refusals to that operation. The run ended at an earlier rendering phase than the comparison, leaving the original oversized descriptor and open-world FPS unverified.

## Larger frame regions with capped descriptors

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I repeated the capped-binding trial with **768 MiB** per frame region and a **500 s** limit. The total arena limit remained **4,059 MiB**. Each larger frame region used more of that allocation, leaving **2,459 MiB** for persistent extents. The trial reached the limit with clear GPU and storage monitors, matching Btrfs counters and a detached read-only view.

The first partial world interval was at **325.4 s**. The following reports through **486.0 s** counted **211 partial** and **zero complete** presentations. They lowered **60,458** of **573,805** released operations. The renderer reported zero staging rollbacks, with a peak frame region use of **500 MiB**. The previous trial ended before this rendering phase.

The guarded plan admitted module `6aac6843f2f4e0e9`. It rejected one indirect record requesting **4,192,866 workgroups** against a **24,414-group** allowance. Two later records for the same module launched one group each. Player control and open-world FPS remain unverified.

Six operations were first refused because a validator dword's GPU-written arena extent had been dropped. The diagnostic attributed **170,580** downstream refusals to those six operations. The arena reported **34** evictions of written extents. The run did not identify which dropped ranges caused the missing validation inputs. [Arena placement design](https://git.disroot.org/flo/kyty/pulls/345)

REA confirmed a separate guest call to the asynchronous indirect-dispatch wrapper. Its call site tests a state flag and forwards a saved offset. The relationship between that call and the rejected workgroup count remains unverified.

## Trace of dropped GPU-written arena extents

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I repeated the 500 s, 768 MiB capped-descriptor run with tracing at the points where the arena drops GPU-written backing and where validation asks for a value from dropped backing. The traced renderer used the same warm seed and shader ABI 1.8. The title reached the time limit with clear GPU and storage monitors, matching Btrfs counters and a detached read-only package view.

From **254.3 s** through the last report at **495.2 s**, the renderer counted **380 partial** and **zero complete** presentations. It lowered **117,131** of **1,103,203** released operations. The new trace recorded one early arena reset that dropped a written extent. No validation lookup reported lost backing in this run, so the six failures from the preceding run remain unattributed.

The dominant refusal was in the same compute module, `6aac6843f2f4e0e9`. Its indirect record contained **4,194,286 workgroups** when the GPU guard read it, against a **24,414-group** allowance. The later-frame trace attributed **966,420** refusals to that single record and **19,684** to a separate clamped draw. REA confirmed a tail jump to the guest draw-command-buffer indirect-dispatch wrapper from a local executable slice. The producer of the oversized GPU record and the link to that wrapper remain unverified.

## Capped descriptors with queued counter resets

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I repeated the 400 s queue-ordered counter reset trial on the same `723772d99` renderer, host executable and warm seed. I enabled capped descriptors and raised each frame region from **512 MiB** to **768 MiB** within the same total arena limit. The run reached its limit with matched Btrfs counters, clear host monitors and a detached read-only view. [Counter reset source](https://git.disroot.org/gmanka/kyty/commit/723772d99097911ada59d2d12ce945bf8f85b252)

The first partial report at **126.6 s** included the last complete loading presentations. Subsequent reports through **395.7 s** counted **321 partial** and **zero complete** presentations and lowered **109,872 of 897,986** released operations. A late capture was black. The log recorded **1,247** queue-ordered command-processor writes and zero indirect records zeroed by the guard. The trial changed two settings and reached different guest frames from the earlier queue trial.

An indexed draw requested **74,463 instances**. The guard clamped it to **65,536**, and the trace attributed **788,457** dependent refusals to that draw. The write ledger identified a single earlier rendered dispatch covering the record, module `31cbcc0156a491e6` with **1,176 workgroups**. This links the buffer range to the producer considered in the earlier offline shader check. A separate selected draw later read back the same instance count and used the bounded split path. The reason the first draw stayed on the guarded path remains to be verified. [Earlier shader and record analysis](2026-12-03-flo-psvi-renderer-counters.md#compute-bindings-for-the-two-indirect-draw-records)

## Queued resets on the newer indexed renderer

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I brought the queued reset commits onto the newer renderer at local revision `2021ee4ca`, which includes experimental splitting for selected indexed draws with write-only storage images. The run reused the host, seed and launch settings from the capped counter trial. The linked library suites passed **591 tests** with seven ignored.

The first partial appearance was at **323.4 s**. Later reports through **345.2 s** showed **eight partial** and **zero complete** presentations, and lowered **6,292 of 72,794** released operations. The renderer read back **30** indexed records and encountered zero oversized indexed records in those reports. The **74,463-instance** case therefore remains unverified on this build.

The renderer rolled back **23** operations for insufficient frame staging. The final diagnostics attributed **49,053** refused dependents to those roots. A separate guarded dispatch for module `c1f07656eee4d7b7` supplied **1,073,742,575 × 1 × 1** threads and was zeroed. The wrapper stopped at about **359 s** when the renderer reported that a submitted unit had waited **700 ms**. Breadcrumbs showed that its first node had yet to begin. The host kernel GPU and storage monitors stayed clear, Btrfs counters matched, and the package view detached. [Upstream staging reclamation candidate](https://git.disroot.org/flo/kyty/pulls/501)

## Arena reclamation with three submissions in flight

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I applied Kyty PR #501 onto `2021ee4ca` and set the submit wait policy to `3` instead of `poll`. I kept the 768 MiB frame region, capped descriptors, queued resets and warm seed, which restored **2,239 programs** and **3,499 shader modules**. The release build and **596** library tests passed, with seven tests ignored. [Arena reclamation PR](https://git.disroot.org/flo/kyty/pulls/501)

The run reached the **400 s** limit. It remained on the illustrated loading screen in the last compositor capture, with zero partial world presentations or staging rollbacks in the timed reports. Driver compute pipeline builds still appeared in the final log. This run ended in an earlier title phase than the baseline, so whether the arena change prevents world-frame staging rollbacks remains unverified. The GPU and storage monitors stayed clear, Btrfs counters matched, and the read-only view detached.

## Arena reclamation with baseline polling

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I kept renderer `87bd372eb`, the same warm seed, host executable and 400 s limit, and restored the baseline's polling policy. Continue was recognized at **48.4 s**, compared with **53.8 s** in the baseline and **105.2 s** in the three-submission run. The warm seed again restored **2,239 programs** and **3,499 modules**.

The run timed out on the illustrated loading screen. The final report at **395.0 s** had zero partial world presentations, staging rollbacks or indexed record reads. The final logged driver compile entries were **7.3–7.5 s** each. This run never reached the world interval where the baseline recorded 23 staging rollbacks. Both host monitors stayed clear, Btrfs counters matched, and the read-only view detached. [Arena reclamation PR](https://git.disroot.org/flo/kyty/pulls/501)

The baseline log queued a **12-byte command-processor write** covering the exact record later rejected as `0x400002ef × 1 × 1`. The log did not include the packet payload. Module `ac660f1e475d99f0` ran immediately before the rejected dispatch and its cached SPIR-V has a store that sets bit 30. That store always clears the three low bits. The rejected value has all three set. This rules out that store as the direct source of the observed word. REA separately confirmed that a guest setup routine copies a dword from a descriptor into an object field. A live write trace is still needed to identify the producer of the rejected record.

## 600-second packet trace and 3D transition

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I kept the 4,059 MiB arena cap, 768 MiB frame regions, polling, and the original save. The trace build `a2f1200df` used the preceding run's cache, restoring the same program counts and loading **291.9 MiB** of Vulkan pipeline cache compared with **181.4 MiB** in the preceding run. Continue was recognized at **113.9 s**. Both host monitors stayed clear through the **600 s** limit, Btrfs counters matched and the read-only view detached.

From the 3D transition report at **482.5 s** through **595.1 s**, PSVI counted **five complete** and **76 partial** presentations, with **40,062 of 115,925** operations lowered. A captured frame showed a very dark nighttime scene with foreground silhouettes and city lights. No staging rollback was recorded and peak frame-region use was **281 MiB**. Player control and open-world FPS remain unverified.

The earlier packet at the watched address did not recur. The guard trace captured a separate record for `6aac6843f2f4e0e9` requesting **4,194,304 groups** against a **24,414-group** allowance. The renderer's write ledger identified an earlier dispatch of `c271a625f9aaea39` covering the record. Its cached SPIR-V writes a three-dword result with Y and Z set to one. X is computed from the first dword of a read-only binding using unsigned subtraction, alignment and right shifts. Evaluating that code on the CPU with a zero input reproduces **4,194,304**. Other input values can also produce that count. The live value supplied to the shader remains unverified.

The trace also captured two draws using **74,463** instances from the buffer written by `31cbcc0156a491e6`. The **6-index** draw passed the exact split check. The **30-index** draw was read back successfully and still took the guarded path, clamping to **65,536**. The final report attributed **75,394** dependent refusals to that draw across the sampled frames. The split rejection reason remains unverified.

REA traced a guest wrapper that tests the low bit of its stored metadata, then forwards the same metadata and the caller-supplied byte offset to `AgcDcbDispatchIndirect`. It confirmed the metadata field examined by the earlier setup analysis. This establishes the wrapper's argument flow in the executable. The runtime guard record has yet to be linked to that wrapper.

## 2 GiB arena with validation

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I applied the arena and memory settings listed in PR #501's live report using the same local renderer, save and 291.9 MiB pipeline cache as the preceding run. This trial used a **2,048 MiB** arena limit, **384 MiB** frame regions, a **0.72** VRAM fraction, a **1,024 MiB** texture-cache budget, validation for GPU-dependent operations and `Lag(1)` waits. I also enabled null substitution for unmapped descriptors and selected the three previously observed dispatch variants for exact splitting. Continue was recognized at **108.2 s**. [Arena author's comparison](https://git.disroot.org/flo/kyty/pulls/501)

The first two intervals reporting GPU-dependent work were at **590.5 s** and **592.1 s**. The renderer counted **six complete** and **two partial** presentations across those intervals. The last captured image still showed the illustrated loading screen. Staging peaked at **360 MiB**, with **18 rollbacks** that the final root report attributed to **3,331 dependent refusals**. Neither oversized record from the preceding polling run was captured. The run reached its **600 s** limit. Both host monitors stayed clear, Btrfs counters matched, and the package view detached.

Binding 55 in the candidate compute writer is the flattened shader resource table from resolve, staged into the arena by the binding code. I added its first word to the bounded record of rendered writers. The indexed draw trace now reports the state or launch limits that kept an oversized draw on the guard path. The combined release build passed **269 backend** and **232 FFI** library tests, with seven tests ignored. The new observations require a live reproduction.

REA inspected a second guest path. It checks a metadata bit, adds the caller's 32-bit offset to a base loaded from the command data, and passes that address to `AgcAcbDispatchIndirect`. The argument formation is established in the executable. Its relationship to the rejected record remains unverified.

## Wider arena with validation and guard diagnostics

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I restored the **4,059 MiB** arena limit and **768 MiB** frame regions, kept validation and `Lag(1)` waits, and extended the title limit to **780 s**. The save, **291.9 MiB** pipeline cache and host executable matched the 2 GiB trial. The renderer included the two diagnostics at local revision `30418ed5a`. Continue was recognized at **106.7 s**.

After the first mixed interval at **395.2 s**, reports through **775.9 s** counted **five complete** and **247 partial** presentations. There were zero staging rollbacks. The renderer recorded **109,032** lowered operations for **795,211** released commands in those intervals, including replay work. The last compositor capture still showed loading artwork. Some later renderer captures were almost entirely blue. The process reached its time limit with clear GPU and storage monitors, unchanged Btrfs counters, and a detached read-only view.

The **30-index** and **6-index** draws each requested **74,463 instances**. Each entered the prediction path with **eight** checks, where the selected indexed readback is currently skipped. The guards clamped both to **65,536**. Their two roots accounted for **694,027** dependent refusals. The cached pixel shader of the 30-index draw fetches and writes the same texel coordinates through two descriptors with the same source image index. The exact binding identity remains a live question.

The guard also refused **4,192,866 groups** from `6aac6843f2f4e0e9`. This run exposed a limitation in the guard writer diagnostic. Validation never populated the deferred renderer's write sequence, so the diagnostic lacked that writer's flattened resource table data. I adapted the local trace to record bounded, ordered writer candidates in both modes.

The wider validation run recorded **zero** suspend timeouts. The earlier polling run that displayed the night scene recorded **eight**, with the first at **366.7 s** and the last at **565.3 s**. Kyty PR #494 addresses the guest advancing while the preceding suspend point remains incomplete. REA also inspected an asynchronous dispatch wrapper in the title that selects direct group counts at one call and forwards a stored argument pointer to an indirect call later. Neither observation establishes the source of the live rejected count. [Suspend gate PR](https://git.disroot.org/flo/kyty/pulls/494)

## Suspend gate with polling and writer tracing

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. The Linux native renderer at `6466ac6f4` included MrToucann's suspend gate change and the bounded writer trace. This trial reused the polling comparison's save, host executable and 291.9 MiB cache seed, and used deferred GPU-dependent operations, a **4,059 MiB** arena with **768 MiB** frame regions, and a **780 s** time limit. DMA-BUF was disabled. [Suspend gate PR](https://git.disroot.org/flo/kyty/pulls/494)

After the first mixed report, intervals from **244.0–505.2 s** counted **five complete** and **168 partial** presentations, with **80,527** of **618,560** released operations lowered. The last compositor capture showed loading artwork. The process exited after about **515 s** at `eboot+0x4ee2a4`, the same guest instruction named in #494. The last timed report recorded **zero** suspend timeouts, eight slow wait slices and a **6.55 s** maximum wait. Both host monitors stayed clear, Btrfs counters matched, and the read-only package view detached. Player control and open-world FPS remain unverified.

REA decoded the faulting load in a private executable slice. The preceding instructions take the type-2 path, load a pointer from the record at offset `0x40`, then read a word eight bytes through that pointer. The recorded address was invalid. The bounded slice covered the instructions around the fault. Full-function decompilation ran past the slice, and the origin of the pointer remains unverified.

The dispatch guard rejected **4,194,304 groups**. The trace linked its record to a rendered `c271a625f9aaea39` dispatch with a zero first flattened resource-table word. The cached shader subtracts 256 from that input using unsigned arithmetic, drops the lowest four bits, and rounds up to a count of 64-entry groups. Zero reproduces the exact count in the guard report. The stored resource walk reads that word at byte offset **16** from an address formed by the first two user-data registers. The live guest address and the producer of the zero remain unverified.

The **30-index** draw again requested **74,463 instances** and the guard launched **65,536**. The trace confirmed that the draw sampled the same image it bound for storage writes. The final root summary attributed **537,914 of 538,034** chained refusals to that clamp. The existing exact split excludes sampled storage aliases.

## Repeated polling run with resource address tracing

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I repeated the preceding **780 s** test with renderer revision `2c703e001`, which adds the first two shader user-data registers to the guard trace. The host executable, save, 291.9 MiB cache, arena and DMA-BUF setting matched the preceding poll. Continue was recognized at **53.1 s**. The run reached the time limit with unchanged Btrfs counters, clear host GPU and storage monitors, and a detached read-only package view. It recorded zero suspend timeouts in **2,863** waits.

After the first mixed report at **222.4 s**, intervals through **775.1 s** counted **five complete** and **794 partial** presentations. The renderer lowered **229,546 of 1,986,708** released operations. The final compositor captures were byte-identical for over seven minutes. Player control and open-world FPS remain unverified.

This run captured eight neighboring indirect records requesting **1,025,247,133–1,076,652,378 threads** along X. With 64 threads per workgroup, that is **16,019,487–16,822,694 groups** against a cap of **4,194,304**. The guard zeroed them. The last report attributed **1,751,676 of 1,757,446** traced dependent refusals to those eight records. Command-processor writes had initialized all eight to `[0, 1, 1]`. The ledger identifies `eb7317b2f91c17c4` as a subsequent shader write candidate whose range starts at the first record. Its cached shader contains writes to five storage-buffer descriptors. The exact descriptor and store responsible for the observed counts are still unknown.

The earlier failed dispatch associated with `c271a625f9aaea39` did not recur. The 30-index draw with sampled storage feedback recurred with **74,291 instances**. Its **65,536**-instance clamp accounted for **5,682** dependent refusals in the final report. The larger impact of the eight dispatches in this run makes them the next candidate for tracking down missing work.

REA decompiled a wider private slice around the guest load that faulted in the previous run. It covered a routine that loads and copies cache records between two banks. The executable inspection confirmed the type-2 record read and left the malformed pointer's source unresolved.

## Single guarded indexed draw for image feedback

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. The local renderer at `92b87a75e` can keep a selected indexed draw in one GPU-guarded launch when it samples an image it also writes and the complete draw fits the existing work limit. The release regression verified a **74,463-instance** draw with feedback and verified that a tighter work limit retains the clamp. The backend, FFI and record suites passed **602 tests** with seven ignored.

The live test reused the save, warm seed and **4,059 MiB** arena with **768 MiB** frame regions and DMA-BUF disabled. I put the run directory and its copied seed on the SSD to free the home filesystem from capture growth. Continue was recognized at **51.3 s**. The title reached the **780 s** limit with clear GPU and storage monitors, unchanged Btrfs counters, and a detached read-only package view.

From **230.5 s to 759.8 s**, the renderer counted **275 partial** and **zero complete** presentations and lowered **95,399 of 854,660** released commands. The last 26 compositor captures were byte-identical. The test read back **30 indexed records**, with no oversized instances among them. The change passed the regression, and its live effect remains unverified.

Six dispatches using module `f87a331f26dd6bf3` each needed **992 MiB** of transient staging. The affected operation would have brought the frame region to **1,141 MiB**, so each attempt was rolled back. The final trace attributed all **759,253** tracked dependent refusals to those six roots. The module passed Vulkan 1.3 SPIR-V validation. Its written buffer bindings use computed offsets, so the trace alone gives no basis for reducing their declared byte ranges. The next comparison allocates **1,280 MiB** to each frame region within the same arena limit.

## Larger frame regions exercise the single-draw path

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I used renderer `3a93e7f62`, the same host executable, save and copied warm seed, the same **4,059 MiB** arena limit, and **1,280 MiB** per frame region. This left **1,435 MiB** for persistent extents. DMA-BUF was disabled. Continue was recognized at **53.1 s**. The run reached its **780 s** limit with clear GPU and storage monitors, matching Btrfs counters and a detached read-only package view.

Peak frame-region use was **1,110 MiB** with zero staging rollbacks. The run advanced through different guest frames from the **768 MiB** comparison. It read back **310 indexed records**, including **six** oversized records. Three **30-index** records took the new single-draw path. Each had **74,463 instances**, and the corresponding completed GPU guard reports recorded **2,233,890 draw elements** with zero clamping.

The renderer showed **12 complete** presentations in the GPU-dependent intervals before **397.2 s**. From **397.2 s to 751.1 s**, it counted **150 partial** and **zero complete** presentations, lowering **54,201 of 562,719** released operations. The final 27 compositor captures were byte-identical. Renderer captures during the partial phase showed mostly black output with isolated visible elements. Player control and open-world FPS remain unverified.

The **4,194,304-workgroup** record returned and exceeded its **24,414-group** allowance. The root report linked all **508,708** tracked dependent refusals to that rejected dispatch. The rendered `c271a625f9aaea39` writer again had zero as its first flattened resource-table word. The captured user-data pair and its decoded walk locate the source word at byte offset **16** in its input buffer. The address was inside a shared direct-memory mapping when inspected later. Identifying the write that supplied that word remains necessary.

REA separately decompiled another private executable slice that initializes entries with the **0x70** slot and **0x710** table-row layout seen around the earlier guest fault. The origin of the malformed pointer in that run remains unresolved.

## Tracing the acceleration-structure size at the shader input

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I kept the **4,059 MiB** arena, **1,280 MiB** frame regions, same host executable, save and warm seed, with DMA-BUF disabled. Renderer `00286175d` traced the first eight operations using the selected compute shader. In these operations the diagnostic adds a wait and attempts a small arena readback. Continue was recognized at **51.5 s**. The run reached **780 s** with clear host GPU and storage monitors, unchanged Btrfs counters and a detached read-only package view.

All eight sampled first resource-table words were nonzero. At the watched address from the previous run, a command-processor packet supplied a size of **10,161,808 bytes** at offset **16** of a ray-tracing acceleration-structure header. The resource walk, the current guest bytes and the arena readback agreed. The remaining seven input ranges were unavailable in the arena during the diagnostic reads. An intervening rendered shader also binds the watched header and has two stores that update its size field. The cached shader reads a dword at offset **128**, masks off its low two bits, and adds it with carry to the 64-bit size at offset **16**. [Header layout in Kyty](https://github.com/KytyPS5/KytyPS5/blob/d3e325159e5ce6cdb580c6f6b360430489fd0cda/src/graphics/host_gpu/shaders/gpu_bvh_mirror.comp)

I matched **672 bytes** from the local executable to the registered shader hash and decoded the original AMDGPU instructions. They use the same wrapping size calculation as the translated shader. Zero produces **4,194,304 workgroups** and the observed size produces **9,924**. The eight sampled sizes produce **48–17,448** groups. The earlier oversized group-count record did not recur. The origin of the earlier zero remains unresolved.

Eight separate thread-count records supplied **4,294,967,295** along Z and were zeroed by the guard. Staging was the dominant source of dependent refusals in this run. The renderer recorded **1,381** staging rollbacks and **154** refusals when the frame region was already full. The final root report attributed **789,699 of 790,019** tracked dependent refusals to those two staging cases. The prior run with the same arena sizing had zero staging rollbacks.

The mixed report at **311.0 s** counted **81 complete** presentations and one partial presentation. The subsequent intervals through **751.6 s** counted **175 partial** and **zero complete** presentations, lowering **74,772 of 860,640** released operations. Player control and open-world FPS remain unverified.

## Indexed-draw upstream submission

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. I rebased the indexed-draw changes onto Flo's PSVI branch after its indirect-dispatch split merged. The submitted revision passed **682** release tests with seven ignored. The replay binaries passed `cargo check`, and the release FFI library built successfully. The live test of the three **74,463-instance** draws above used the earlier integrated revision. [Kyty PR #505](https://git.disroot.org/flo/kyty/pulls/505)

## Demand allocation with 1,536 MiB frame regions

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800 with Toolbox RADV 26.2.7. I reused renderer `00286175d`, the host executable, save and warm seed with DMA-BUF disabled. I enabled demand allocation with a **5,632 MiB** arena limit, **1,536 MiB** frame regions, and up to **2,496 MiB** for persistent extents. Continue was recognized at about **51 s**. The run reached its **780 s** limit with clear host GPU and storage monitors, matching Btrfs counters, and a detached read-only package view.

The same **992 MiB** transient extent triggered six early refusals. The diagnostic reported that it would bring the frame region to **1,245 of 1,536 MiB**. The live process left `PSVI_RENDER_STAGING_MIB` unset, so the separate **512 MiB** single-request limit rejected the extent before allocation. The renderer recorded **678** staging rollbacks across the run. Peak frame-region use was **1,110 MiB**. The final root report attributed **906,362 of 906,453** traced dependent refusals to the six early staging roots.

The first partial presentation was at **234.9 s**. Later intervals through **760.5 s** counted **274 partial** and **zero complete** presentations and lowered **98,970 of 1,004,437** released operations. The final compositor captures repeated the same illustrated loading card. Player control and open-world FPS remain unverified.

## Demand allocation with a 1,024 MiB staging limit

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I repeated the demand-allocation run and set only `PSVI_RENDER_STAGING_MIB=1024`. Continue was recognized at **51.8 s**. The host supervisor exited before the emulator's inner **780 s** limit. The inner run recorded timeout status **124**. I verified that the emulator exited, the package view detached, Btrfs counters matched, and the host journal contained no GPU or storage error during the run.

The first mixed interval at **272.7 s** counted one complete and one partial presentation. The surrounding compositor samples and the final samples showed black. Later intervals through **755.1 s** counted **286 partial** and **zero complete** presentations and lowered **111,109 of 1,179,123** released operations. It reached the frame region's **1,440 MiB** commit limit and recorded **990** staging rollbacks. The nine early frame-capacity refusals were responsible for **1,069,032 of 1,069,033** traced dependent refusals in the final report.

The **992 MiB** extent refusal did not recur. The renderer submitted two indirect records for the same shader with zero work, which leaves the earlier 992 MiB extent path unverified. The new refusals included **13**, **15**, and **40 MiB** requests that would have taken cumulative frame usage beyond the **1,440 MiB** commit limit. Player control and open-world FPS remain unverified.

I submitted a diagnostic change that reports the per-request staging budget separately from frame-region capacity. The new regression verifies that a transient request can fit the frame and still be refused before the window is read. Release workspace checks and decision snapshots passed. An unrelated Lavapipe timing fixture failed on both the submitted revision and the exact upstream base. [Kyty PR #508](https://git.disroot.org/flo/kyty/pulls/508)

## Demand allocation with 1,664 MiB frame regions

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I kept renderer `00286175d`, the host executable, save, warm seed, polling waits, the **1,024 MiB** staging limit, the **2,496 MiB** persistent window, and DMA-BUF disabled. I increased each frame region from **1,536** to **1,664 MiB** and the total arena allowance from **5,632** to **5,888 MiB**. The observer recognized Continue in a renderer capture stamped **40.0 s**. The **780 s** run ended with status **124**, both host guards clear, matching Btrfs counters, inactive scopes, and a detached read-only package view.

The first frame-capacity refusal came from an indirect compute operation for module `c1f07656eee4d7b7`. It requested **688 MiB** of transient extents, which would have taken the frame to **2,108 MiB**. The **1,664 MiB** region has a **1,560 MiB** commit limit. The peak committed usage was **1,527 MiB**. This run recorded **one** rollback. The final root summary attributed **816,609 of 816,609** chained refusals to it. The translated SPIR-V for this module is byte-identical to the previous run, which rendered earlier commands for the same module. The captures do not establish whether the two runs had the same live resource bindings.

The intervals from **259.6 to 756.8 s** counted **239 partial** and **zero complete** presentations and lowered **115,712 of 932,407** released operations. The last twelve Wayland captures were black. Player control and open-world FPS remain unverified. The older reclamation PR requires a single dense arena and blocking waits between units. Its patch does not cover this demand-allocated arena with separate buffers and polling. [Earlier reclamation PR](https://git.disroot.org/flo/kyty/pulls/339)

## Demand allocation with a 3,520 MiB persistent window

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I raised the persistent window from **2,496** to **3,520 MiB** and the total arena allowance from **5,888** to **6,912 MiB**. The **1,664 MiB** frame regions, staging limit, executable, renderer, warm seed, save, polling wait, and DMA-BUF-off setting stayed fixed. The Continue match came from a capture stamped **55.7 s**. The run reached its **780 s** time limit with status **124**, both host guards clear, matching Btrfs counters, inactive scopes, and a detached read-only package view.

The previous **688 MiB** refusal did not recur. The module ran again, and the first frame-region rollback came later, from a different compute module. It requested **272 MiB**, which would have taken the frame region to **1,690 MiB**. The log identified an implausibly large written buffer descriptor in that operation. The rollback accounted for **480,375 of 480,512** chained refusals. The reports from **401.6 to 755.6 s** counted **173 partial** and **zero complete** presentations, and lowered **62,162 of 542,538** released operations. The last eight Wayland captures repeated the same illustrated loading card.

Earlier in the run, the first resource-table walk for one dispatch-record writer saw a nonzero acceleration-structure size. The recorded packet payload held the same word. The final lowering for the same tagged operation used zero. Its dependent dispatch then produced a **4,194,304-workgroup** record that the guard zeroed. That refusal accounted for **137** chained refusals in the final report. The traces establish where the values diverged. They do not establish whether preserving the packet word will clear the later frame-capacity refusal. [Existing command-processor overlay](https://git.disroot.org/flo/kyty/pulls/311)

## Command-processor overlay with the 3,520 MiB persistent window

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I enabled `PSVI_RESOLVE_CP_OVERLAY=1` with the same renderer, executable, warm seed, save, memory limits, polling wait, and DMA-BUF-off setting. The Continue match came from a renderer capture stamped **64.2 s**. I also staged AnyKyty dependencies at reduced I/O priority during loading and reclaimed space on the home filesystem. Wall-clock differences therefore do not isolate the effect of the overlay. The **780 s** trial exited with status **124**, both host guards clear, matching Btrfs counters, inactive scopes, and a detached read-only package view.

There were **zero frame-region rollbacks**, with **198 MiB** peak frame-region usage. In the interval from **415.0 to 755.5 s**, the renderer counted **one complete** and **277 partial** presentations and lowered **114,950 of 815,377** released operations. The last eight Wayland captures were black. The **4,194,304-group** rejection from the preceding run did not recur. The dispatch-record writer again read a nonzero size, this time matching the command packet and the current guest bytes. The resident GPU copy returned a different nonzero size. The operation and the available sample timing differ between runs, so the trace leaves the exact effect of the overlay on the previously rejected record unresolved.

A different dispatch requested **72,488 groups** against a **48,828-group** allowance and accounted for **699,977 of 700,442** chained refusals. The guard also zeroed three neighboring records whose X words decode as floating-point values around **13–14**. Their traces overlapped the same preceding compute writer. These runs left player control and open-world FPS unverified. I staged the upstream bounded group-count splitting change for a separate local comparison. [Packet overlay PR](https://git.disroot.org/flo/kyty/pulls/311) · [Bounded group-count splitting PR](https://git.disroot.org/flo/kyty/pulls/502)

## Bounded dispatch splitting build checks

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Xeon E5-2670 v3 and Radeon RX 6800. I applied the merged PSVI dispatch split change to the local packet-overlay renderer. The resulting revision `280ddce18` passes the resolved segment and operation to the existing readback boundary check on the second resource walk. [Upstream dispatch splitting](https://git.disroot.org/flo/kyty/pulls/502)

The stored SPIR-V module for the 72,488-group dispatch had no `NumWorkgroups` decoration. That satisfies one of the split checks. The renderer still needs to verify the decoded counts, resource walk, and launch limits before submitting the split work.

Three renderer tests passed for dispatch caps and splitting policy. Four FFI decision snapshot tests passed. REA read both renderer ELF export tables and found 31 matching exports across the baseline and new library. These checks cover the local build and the tested decision rules. The candidate still needs a title run to establish whether it renders the affected frame correctly.

## Bounded dispatch splitting in the title

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I used renderer `280ddce18`, enabled indirect splitting for eligible shaders under the loop-abort guard, and kept the packet overlay, executable, warm seed, polling wait, **1,664 MiB** frame-region limit, and DMA-BUF-off setting. The run reached its **780 s** time limit with clear GPU and disk guards and a detached read-only game view.

The last report counted **four** indirect splits. The earlier **72,488-group** refusal was absent, so the test did not confirm splitting that particular dispatch. Another compute operation requested **1,136 MiB** of transient extents and would have taken its frame region to **1,735 MiB**. Six rollbacks from this path accounted for **826,269 of 828,531** chained refusals in the run.

From **200.4 to 755.1 s**, the renderer counted **289 partial** and **zero complete** presentations and lowered **126,898 of 955,464** released operations. All eight final Wayland captures were black. Player control and open-world FPS remain unmeasured.

## Bounded dispatch splitting with 1,920 MiB frame regions

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I reused renderer `280ddce18`, the executable, and warm seed, then raised the frame-region limit from **1,664** to **1,920 MiB** and the total allowance from **6,912** to **7,424 MiB**. The paired increases retained the budget available to the persistent window.

The run recorded **one** indirect split and **zero** frame-region rollbacks. Peak frame-region use was **1,186 MiB**. The previous **1,136 MiB** allocation did not recur, so the result cannot establish whether the larger frame region would admit that operation. Indirect dispatch refusals accounted for **238,815 of 245,577** chained refusals. From **348.6 to 663.1 s**, the renderer counted **73 partial** and **zero complete** presentations. The last eight Wayland captures were identical and showed a loading card.

The launcher stopped the title about **700 s** after launch when the renderer reported work pending **700 ms** after submission. Both scopes stopped, the read-only view detached, and the disk counters matched. The host kernel logged no AMDGPU reset or fault in the test window. Player control and open-world FPS remain unmeasured.

## Bounded dispatch splitting with three-unit feedback

**Run by** [@gmankab](https://github.com/gmankab) on the same RX 6800 system. I reused renderer `280ddce18`, the executable, warm seed, and **1,920 MiB** frame regions. I changed the submission mode from polling to `PSVI_RENDER_SUBMIT_WAIT=3` and kept the renderer, GPU, and storage guards enabled. In the preceding polling run, four watchdog reports named queued units whose breadcrumbs had not begun. The completion counter advanced by one between each report, with each reported unit 17 timeline values ahead.

The three-unit run reached its **780 s** limit with no watchdog report or frame-region rollback. Peak frame-region use was **1,002 MiB**. The final report counted **three** indirect splits. From **362.8 to 753.6 s**, the renderer counted **237 partial** and **zero complete** presentations and lowered **87,415 of 917,874** released operations. The last eight compositor captures showed the same illustrated loading card.

Loop caps accounted for **834,650 of 836,903** chained refusals. Of the **217** capped operation tags, **195** belonged to indirect compute module `5034d263a2ad2234`. The submission mode improved the observed watchdog outcome in this pair. The scene and operations differed between the runs, so the repeat supplies no matched gameplay performance result.

I examined the stored module through the translator's read-only shader store interface. It contains **nine structured loops** and has no `NumWorkgroups` decoration. PSVI's trip-count analyzer could prove no resource-table bound for the module. The first loop it refused had 18 phi nodes and five zero-initialized values, with no back-edge update recognized as a constant-step counter. This identifies an analysis limit. The dispatch still needs a proved bound or a correction to the generated loop. [Upstream producer-shader investigation](https://git.disroot.org/flo/kyty/issues/400)

The five zero-initialized phi nodes all received an `OpSelect` result at the back edge. Four of the selected alternatives extracted values from other composite phi nodes. That data flow requires more than recognizing a direct constant-step addition when proving how many times the loop can run.
