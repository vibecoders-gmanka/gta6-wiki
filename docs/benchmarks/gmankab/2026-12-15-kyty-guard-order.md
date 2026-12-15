# December 15, 2026 · Did Kyty check the dispatch count too early?

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, 48 GiB DDR4 and Radeon RX 6800 16 GiB with RADV 26.2.8.

The extra address check in [Kyty #696](https://git.disroot.org/flo/kyty/pulls/696) would have changed **zero of 134,357** fully parsed guard placements in run D. I excluded two additional lines interrupted by another thread’s output. Of the 196 examples associated with the recurring compute module, 187 ran the guard immediately before the consumer and 9 ran it at the front of the unit. Both checks agreed on all 196.

## CPU and GPU observations

I joined the zeroed dispatch lines to the pre-submit records using the reader’s operation number and argument address within each run. I selected the compute module identified in [the earlier writer comparison](2026-12-15-kyty-writer-match.md). The log is capped at 200 examples per run. This table counts records, including repeated addresses.

| Run | All logged | Selected | Over limit after conversion | CPU and GPU X equal | CPU X has infinity bits |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 161 | 157 | 157 | 0 | 101 |
| B | 200 | 194 | 194 | 0 | 127 |
| C | 16 | 15 | 15 | 0 | 15 |
| D | 200 | 196 | 196 | 0 | 73 |

In all 562 selected records, X counts **threads**. Each group has 64 threads along X and one along Y and Z. I rounded X divided by 64 up to the next integer before comparing it with the limit of 4,194,304 groups. Every selected record exceeded that limit. The GPU read Y and Z as one. The CPU snapshot never had both of those values together.

The rightmost column counts the two bit patterns for positive and negative infinity in a 32-bit float. It does not establish that the program intended those bits as floats. Kyty records zero for a failed CPU read, so a zero in the [aggregate data](../../../data/benchmarks/gmankab/2026-12-15-kyty-guard-order.csv) is ambiguous.

## Which bytes could the writer reach?

For run D I saved one bit per byte of the 12-byte argument. Each bit means at least one of the selected operation’s tracked write ranges covered that byte. All 196 masks were full. I measured the smallest tracked range covering the first byte. The [observed ranges](../../../data/benchmarks/gmankab/2026-12-15-kyty-guard-order-spans.csv) spanned 64 to 1,792 bytes. The most common size was 1,536 bytes (72 records). Each record started 32 bytes into a 64-byte block relative to that range.

The guest-address or copy check and the arena check flagged the same 187 records in the current unit. The writer history can reach earlier units, so a record can have a candidate writer even if the current unit contains no matching write. These checks describe possible writes. They cannot identify the actual store or tell whether the writer read valid input. I left the guard limits and placement unchanged.

## Runs and limits

A and B are the [8-second and 16-second waits](2026-12-15-kyty-hold.md). C is [the 8-second diagnostic repeat](2026-12-15-kyty-writer-match.md). D used the same Linux native v1 setup as C, with local diagnostic commits `83d5d4ee7` and `7fed07165` on top of the [writer diagnostic](https://git.disroot.org/flo/kyty/pulls/797) applied to v1. The extra logs affect timing. The backend suite passed 478 tests with four ignored.

D reached the planned 465-second cutoff. The read-only package view detached and the GPU and storage monitors recorded no incident. I sent right and left camera inputs four seconds long, 11 seconds apart. The scene cut from two characters on the street to clouds. The captures did not show a clear response to the inputs. Player control was unconfirmed.

Using the [same window definition as A and B](2026-12-15-kyty-hold.md), I counted 63 frame requests between renderer times 184.4 and 280.1 seconds. Kyty reported 30 incomplete and 33 complete, or 0.345 complete requests per second. The window received 64 presentations. The [23 report intervals](../../../data/benchmarks/gmankab/2026-12-15-kyty-guard-order-window.csv) include incomplete images. This is the opening cinematic. Open-world FPS remains unmeasured.
