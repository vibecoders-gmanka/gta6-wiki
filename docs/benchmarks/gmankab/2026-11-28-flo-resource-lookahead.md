# November 28, 2026 · Disroot Kyty resource-walk lookahead

**Run by** [@gmankab](https://github.com/gmankab)

I built Disroot Kyty revision `ed28f9b9` with Kache in Fedora Linux 45 Toolbox and ran it on the Radeon RX 6800. REA captured the guest-read-log and resource-materialization suites passing. Lookahead walks shader resources on a second CPU thread. The command thread can reuse a result when the recorded guest reads still match and the GPU owns none of those bytes. [Revision](https://git.disroot.org/flo/kyty/commit/ed28f9b9c615261792e190b5c4cc661b7b0d1174)

The driver accepted a **208.34 MB** pipeline cache. The seed's AnyVI `.recipes2` archive used a different format from this build's `.recipes` archive. The offline shader check found zero compatible modules, and the title compiled shaders during startup. REA measured an initial **127.70-second** presentation gap that recovered while the package remained readable.

I alternated lookahead after the first sustained 3D reports. The table uses complete five-second windows inside each setting and counts completed main-output flips.

| Time after title launch | Lookahead | Flips | Flips/s | Graphics engine | Accepted resolutions |
| --- | --- | ---: | ---: | ---: | ---: |
| 695–735 s | On | 14 | 0.35 | 5.27% | 10,764 of 40,068 |
| 745–780 s | Off | 6 | 0.17 | 4.36% | — |
| 790–830 s | On | 8 | 0.20 | 11.51% | 28,671 of 72,078 |
| 840–880 s | Off | 6 | 0.15 | 6.99% | — |

The command thread reused **26.9%** and **39.8%** of its lookahead lookups in the two enabled windows. Most misses had no prepared result for their inputs. Several compilation gaps occurred, draw counts varied, and low-priority builds overlapped parts of the trial. Those differences prevent attributing the frame-rate changes to lookahead.

REA also measured a later interval near **916 seconds** with **7 completed flips in 24.1 seconds** and **29.64%** graphics-engine activity. Lookahead stayed enabled after the comparison.

## Dawn and launcher interruption

The title reached further into the credits with its package reader still live. During a **60-second** late window it completed **47 flips** at **0.78 flips/s**, with a **2,833 ms** p95 interval and **43.50%** graphics-engine activity. Across an earlier 18.99-second controller check it completed **23 flips**, and REA matched all three alternating right-stick commands to events on the virtual device the emulator opened. The screenshots showed changing shots within the credits sequence, so they leave player camera control unverified.

The launch ended with an interruption marker after **1,556.69 seconds**. The last completed flip was about **0.86 seconds** earlier. All **104** package checks passed, with the final read **11.13 seconds** before the interruption. No guest exit record or mount failure marker was present. Controllable open-world gameplay at 30 FPS remains unverified.

## November 29 matched street replay

I tested the single-worker lookahead from Flo’s `98dc4e47` with local CPU-replay revision `6cf63346`. Lavapipe 26.2.7 and headless Weston ran in a sandbox without access to the RX 6800. After one warm-up per setting, the same captured street sequence ran eight times in ABBA order. Every measured pass recorded **four flips, 20 submissions, 2,104 draws, 3,957 dispatches and 204 readbacks**, with zero new pipelines and zero pacing timeouts. The replay released one recorded register wait per measured pass. [Street capture and replay setup](2026-11-28-kyty-3d-street-capture-and-shader-cache-verification.md#november-29-cpu-only-street-replay)

| Median per four-flip pass | Lookahead off | Lookahead on |
| --- | ---: | ---: |
| Command-thread CPU time | 1,205.20 ms | 1,203.78 ms |
| Command-thread CPU time excluding replay memory writes | 949.90 ms | 945.77 ms |
| Resource-walk phase | 244.02 ms | 240.54 ms |
| Total process CPU time | 2,832.80 ms | 3,334.50 ms |

REA counted **13,533 reused results in 29,203 lookups (46.3%)** across the run, including warm-ups. The measured mean change in command-thread CPU time excluding replay writes was **+0.67%**, within the replay’s reported uncertainty of **±8.20 percentage points**. Total process CPU time rose by **337–649 ms** in all four pairs. I kept lookahead off for subsequent tests. These measurements cover CPU replay of one scripted scene.

The same revision already includes Flo’s serial index for image-heap changes. REA also captured the existing `materialization_memo` test passing on this build. Its eight checks cover resource key and range reuse, write stamps, heap replay and changes between the walk and cache insertion. [Image serial index](https://git.disroot.org/flo/kyty/commit/94275a4e) · [Resource materialization memo](https://git.disroot.org/flo/kyty/commit/f652ace5)
