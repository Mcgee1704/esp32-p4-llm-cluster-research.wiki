# Research overview

The work progressed from a small complete model on each board to genuine approximately 100M-parameter shards. The stages answer different questions; their speed ratios must not be multiplied into a single cumulative result.

## Main findings

| Study | Recorded result | Scope |
| --- | --- | --- |
| Initial six-layer split | Solo 20.895 s; two-board split 33.982 s | A dependent split was slower; both boards still held the complete small model |
| Ethernet controls | With TCP_NODELAY and connection reuse: split 21.092464 s versus solo 20.895380 s | Roughly 0.94% remaining split overhead for that workload |
| Host-controlled independent requests | Serial median 42.535131 s; parallel 21.593433 s; median paired factor 1.969818 | Separate jobs on complete model replicas |
| Autonomous master dispatcher, firmware 0.2.0 | Master-only 38.985 s; two lanes 21.231 s; paired factor 1.8361 | Automatic placement; 16 outputs matched |
| Kernel V3, firmware 0.4.0 | Cluster package median 11.239 s with dual versus 7.495 s with tile4; paired factor 1.5015 | Same-firmware comparison on the small-model workload |
| Genuine 100M-class shards | Coordinator embeddings/output plus four layers; worker eight layers | Capacity sharing across two boards, one inference lane |
| Production INT4 byte-pair kernel, firmware 0.9.0 | B1 median 51.184253 → 32.938759 s; B2 55.422124 → 35.668861 s | About 35.6% lower latency on fixed 16-token continuations |
| Same-kernel TinyBrainBot versus Supra2 | Less than 1% separation in the recorded prefix medians | No reliable speed winner established |
| Output-cap follow-up | Same24 questions;43 fresh answers +5 explicit EOS reuses; one uncertain-to-clean Tiny judgment | Limited quality benefit with more output work |
| Prospective QualityV2 | 24 English tasks, 48 fresh answers; both models 0/4 exact-format and 0/4 strict-story successes | Broader evaluation, with substantial quality failures |

Here **B1/B2 are timing-prefix labels**, not Board 1 and Board 2. Paired factors are calculated within recorded blocks; they are not necessarily the ratio of the displayed medians.

Sources: [early physical studies](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/RESEARCH_REPORT.md), [100M port](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/tinybrainbot-p4-2026-10-29.md), [byte-pair study](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/int4-pair-2026-10-30.md), [same-kernel comparison](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/supra-tiny-v09-2026-10-30.md) and [QualityV2](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/quality-v2-2026-10-30.md).

## Research sequence

1. A trained TinyStories 15M reference established deterministic inference and layer-RPC controls.
2. Transport changes reduced the initial network penalty. Replicated inference and then a P4-owned dispatcher improved independent-request throughput.
3. Pacing, two-core execution, internal-RAM vectors and tile4 kernels reduced measured latency.
4. Additional small-model/tokenizer ports exposed model-loading and answer-quality limits.
5. TinyBrainBot and Supra models were split into genuine role artifacts, enabling larger models without pretending that aggregate memory is one address space.
6. INT4 diagnostics informed a production byte-pair kernel. The two 100M candidates were then compared on the same firmware.
7. QualityV2 introduced fresh frozen tasks, model-label masking and explicit uncertainty. Board 1 photographs separately improved the hardware record.

8. Doubled output caps preserved all old prefixes; extra text rarely improved confirmed task success. [Detailed comparison](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Output-cap-sensitivity).

[Full chronology](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/docs/CHRONOLOGY.md) preserves the sequence and individual evidence packages.

## Current conclusion

The research demonstrates a working two-P4 experimental runtime, useful engineering improvements and limited local model capacity. TinyBrainBot remains the recorded experimental baseline because it performed better on several constructed quality categories. Neither candidate is qualified as a generally reliable assistant, and no claim of energy efficiency, German-language proficiency or production readiness follows.

The recorded final check restored TinyBrainBot with both nodes on 0.9.0 ready and idle. This is a historical restoration record, not a statement about their live state or long-term reliability.
