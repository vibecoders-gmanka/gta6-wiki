# December 15, 2026 · Where do oversized indirect dispatch counts come from?

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4 and Radeon RX 6800 16 GiB with RADV 26.2.8.

## Test setup

The [writer lookup](2026-12-15-kyty-writer-match.md) identified an overlapping compute operation. I tested whether its inputs could predict the oversized X count that the renderer rejected. Both Linux native runs used the Kyty v1 renderer, the same save and cache seed, a 1280 × 720 headless Wayland window and a 16-second shader wait budget. I left the GPU limits unchanged and xmem off.

Offline inspection of the translated compute module found two possible subtractions for X. One subtracts adjacent entries in the first input buffer. The other subtracts an entry from word 3 of the flattened resource table, counting from zero. The second buffer contributes to a different output field. The module passed SPIR-V validation for Vulkan 1.3 with uniform buffer standard layout enabled. Validation alone cannot establish that the translation preserves the original calculation.

## E · Compare guest memory with GPU memory

At renderer revision `7fed071653b1`, I requested a GPU wait before each of the first 16 selected operations. All waits completed. The sampled first input matched in 93 of 93 words. In the second input, 32 of 256 words differed across ten operations. Sampling covered at most 64 bytes per input.

Only one sampled operation also appeared as a candidate writer in the bounded log of rejected dispatches. Its last input and the observed X count implied a terminal value of 896 if subtraction wrapped at 32 bits. E did not measure that value directly. Thirteen sampled operations were themselves refused, so the comparison is limited.

E ended early with a guest CPU fault at `eboot+0x4ee2a4`, also seen [December 4](2026-12-04-psvi-exact-draw-and-dispatch.md). The last report showed zero suspend timeouts. The fault remains unexplained.

## F · Record input sizes without extra waits

I used a local diagnostic build (`524d62ee6739`) that logged the first eight table words at most and read small input buffers up to 128 bytes. It added no GPU readbacks. Of 20 samples, three showed a 12-byte first input and a terminal value of 896. One had only two buffer accesses, making the first access incomparable. The remaining 16 showed a first input extent of 4,082,006,232 bytes. That matches four times the entry count in the resource table. The output still covered 192 bytes.

Of those 16, eight were refused due to an earlier descriptor rejection and seven traced to a later loop cap. The remaining operation appeared in the pre-submission log. Its output overlapped the next three rejected argument records at offsets 32, 96 and 160. The size limit on the diagnostic excluded its input words. **No rejected record could be checked against both operands of the subtraction.** Seeing 896 in other operations is insufficient to confirm E's hypothesis.

The [Kyty descriptor policy](https://git.disroot.org/flo/kyty/commit/8600cdc9f3f9b96db6dc758ee893a964e8a2aae6) can interpret a large mapped descriptor as an unbounded buffer and limit the binding to 256 MiB or less. The CPU-only test `mapped_u32_byte_sentinel_strided_vsharp_lowers_capped_at_256_mib` passed with the render feature enabled. The trace records the declared extent. It cannot establish the actual allocation or binding size. The next useful comparison is between the original resource table and the table after Kyty resolves it, with the final bound range recorded separately.

## Offline follow-up · Does the walker change the count?

I loaded the selected module's resource plan from F's local shader cache and passed synthetic tables through the Kyty Rust walker. The table count and the first buffer's record count come from **the same input word**. The descriptor uses four bytes per record. A count of 3 produced 12 bytes and a count of 1,020,501,558 produced 4,082,006,232 bytes. Changing the terminal value alone left both counts unchanged. The size agreement in F therefore provides no independent check on the input word.

I ran 54 cases per entry point using three table addresses, three terminal values and six count steps including a return to the starting count. One address exercised a carry into the upper half of the pointer. The reference Rust walk, fast walk and forced interpreter all returned the expected fields. The fast path reported that this plan was not predecoded, so the last two calls shared the interpreter.

I also tested 54 cache entries at fixed addresses. Changing each of 32 words in turn gave 216 misses for the four words read by the plan and 1,512 hits for the other words. All 54 separate count substitutions missed and all 54 restorations hit. The nine existing `psvi-resolve` tests selected by `walkresult` passed in a Linux native Release build.

This narrows the next check to what memory the resolver sees. The offline test supplied the values directly. It cannot tell whether the live CPU view, the command processor's pending changes and the GPU view agreed when the table was read. The recording has only the resolved values and declared ranges. No hardware workload was repeated.

## Interruption and measurement limits

At 07:52:38 local time, AMDGPU reported page faults attributed to Niri. At 07:52:40 the graphics ring timed out with Weston named in the timeout report. The driver reported VRAM loss and completed the reset at 07:52:42. These events do not establish the cause of the reset. The launcher exited with status 143. The package view detached and all Btrfs device error counters stayed at zero. I excluded F from performance comparisons and did not repeat the GPU workload.

E had 53 renderer requests classified as complete and 39 incomplete over 96.8 seconds. This covers whole reporting intervals within 100 seconds after the first report with at least 500 GPU-dependent operations. The renderer classification does not guarantee correct visuals. Neither run confirmed player control in the open world. There is no open-world FPS measurement here.

[Input comparisons for E](../../../data/benchmarks/gmankab/2026-12-15-kyty-inputs.csv) · [Grouped input sizes and outcomes for F](../../../data/benchmarks/gmankab/2026-12-15-kyty-group.csv) · [Renderer reports including the truncated F window](../../../data/benchmarks/gmankab/2026-12-15-kyty-window.csv)

## Offline follow-up · Pending writes through a second mapping

I found a separate issue in the Linux native v1 renderer. When two guest addresses refer to the same physical memory, Kyty checks pending reads using a common address for that memory. The list of command-processor writes and the replay filter still used the original guest address. A read through the other mapping could miss a write from the current frame.

In a CPU-only regression test I split an eight-byte write across two mappings. With the original comparisons extracted into helpers, the first four bytes were classified as earlier-frame data. [Kyty PR #799](https://git.disroot.org/flo/kyty/pulls/799) indexes both pieces by their common addresses and keeps the original command for replay. I checked both pieces, the gap between them, retirement at a frame boundary and a change back to a single mapping.

The [tested revision](https://git.disroot.org/gmanka/kyty/commit/4d3f0522cb277b0b5bcbc3b2cee120a413d4292a) passed 402 library tests with five ignored. The workspace check passed with warnings. The test covers write classification and replay selection. F lacks the address history needed to link this bug to the oversized count or GPU reset. I have no gameplay measurement for this patch.
