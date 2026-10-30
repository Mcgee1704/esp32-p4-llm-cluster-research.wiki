# Kernels and memory

Kernel results belong to particular model formats and workloads. The early small-model kernels and the later INT4 production kernel must be reported separately.

## Earlier small-model work

Kernel V2 first reduced deliberate matrix pacing waits: total latency fell from about 21.210 to 18.015 s while recorded pause time fell from 4.672 to 1.422 s. This demonstrates scheduling/pacing improvement, without isolating faster arithmetic.

The next step used an owner on HP core 1 and a helper on core 0, disjoint output-row ranges and semaphore coordination. Controlled FP32 order and disabled contraction preserved deterministic comparisons. The paced-versus-dual study recorded 18.021 versus 10.700 s, a median paired factor of 1.6844, with 12 exact comparisons.

Kernel V3 moved six working vectors, 10,752 bytes total, into internal RAM. Weights and large state remained in PSRAM. Tile4 then reused an input across four output rows.

| Firmware 0.4.0 cluster package | Median |
| --- | --- |
| Dual | 11.239 s |
| Internal-RAM vectors (sram) | 10.998 s |
| Tile4 | 7.495 s |
| Tile4, master-only package | 15.235 s |

The paired tile4/dual factor was 1.5015. Direct per-node vector-placement gains were only about 1.7%; most of the observed gain appeared with the tile4 loop rewrite. Cache, placement and loop effects were not fully isolated. Sixty-eight controlled V3 jobs matched their references.

Source: [Kernel V2/V3 study](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/RESEARCH_REPORT.md).

## INT4 memory diagnostic: firmware 0.8.0

A later diagnostic ran on CPU core 1 using fixed-pattern inputs, approximately 24 KiB small buffers and a 1 MiB PSRAM streaming region. Its matrix kernel used a 64 × 768 tile4 INT4 workload.

Ninety-six raw mode records produced 80 primary measurements after excluding warmups. Checksums matched throughout. Small reads reached approximately 317–321 MiB/s from PSRAM and 333–338 MiB/s internally; the 1 MiB PSRAM scan was about 99 MiB/s. These are **logical read throughputs**, not physical bus bandwidth.

The representative matrix measurement was about 68 ms internally and 75 ms with streaming PSRAM, a roughly 10–11% penalty. The loop measurements do not isolate pure arithmetic, and a single-core microbenchmark does not predict dual-core end-to-end inference speed. No power or temperature measurement accompanied it.

Source: [INT4 memory diagnostic](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/int4-memory-2026-10-30.md).

## Production INT4 byte-pair kernel: firmware 0.9.0

The production change reads a packed byte once for its two signed nibbles, dispatches once per block and preserves FP32 accumulation order without FMA contraction. Weights, partitions and clock settings were unchanged.

| Timing prefix | Before, median | After, median | Median paired factor |
| --- | --- | --- | --- |
| B1: Once upon a time | 51.184253 s | 32.938759 s | 1.553760 |
| B2: One day, a little girl | 55.422124 s | 35.668861 s | 1.553670 |

These are prefix labels, not physical board numbers. Each continuation produced 16 output tokens, with three repeats per prefix; the prefixes encoded to four and six input tokens. Latency fell by about 35.6%. The baseline ran before the candidate, without randomized order, so the study is descriptive rather than a confidence guarantee.

All 27 real streams matched the retained native reference in token IDs, full text and EOS. The recorded validation also includes 95 accumulated tests, 14 native generations and eight exact full-vocabulary logit-vector comparisons. These controls support the implemented computation for sampled inputs; they do not improve semantic answer quality.

Recorded free PSRAM was 4,021,276 bytes on the coordinator and 3,626,016 on the worker. These allocator readings are not a memory-stress or fragmentation guarantee.

Source: [production byte-pair study](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/int4-pair-2026-10-30.md). For model timings on this kernel, see [Models and text quality](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Models-and-text-quality).
