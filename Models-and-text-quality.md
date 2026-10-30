# Models and text quality

Model capacity, implementation correctness, speed and answer quality are separate results. A successful port is not an assistant-quality qualification.

## Model progression

The TinyStories 15M baseline used six layers, width 288, FFN 768, vocabulary 32,000 and context 256. Its row-INT8 weights and FP32 scales/norms/activations/KV enabled deterministic small-model controls.

Further small-model studies compared TinyStories SFT, TinyStories Instruct and two TinyTalk candidates on identical English user prompts. The constructed sample remained weak: the first three scored 0/6 on the factual set; TinyTalk2 scored 5/6 on first facts, but only 1/3 on a separate fully responsive subset and 0/3 on the instruction set. These descriptive, unblinded results do not establish a population ranking.

The GPT-Neo/TinyTalk port also exposed a practical allocation limit: 33,551,432 total free bytes did not satisfy a 21,380,448-byte allocation when the largest block was only 20,447,232 bytes. Total free memory is not a contiguous allocation guarantee.

Sources: [baseline format](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/METHODS.md), [earlier matched models](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/MATCHED_MODELS.md) and [GPT-Neo loading and device checks](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/GPTNEO_P4.md).

## Genuine larger-model shards

| Candidate | Actual parameters / architecture | Deployment significance |
| --- | --- | --- |
| TinyBrainBot 100M v3 instruct | 100,092,672 / Llama, Metaspace BPE | Real tokenizer and distinct coordinator/worker artifacts |
| Supra2-100M-Instruct | 100,684,032 / Qwen3, byte BPE, Q/K head normalization | Another architecture on the same two-board shard pattern |

Both use row INT4, FP32 scales/KV/norms and context 256. The coordinator contains embeddings, tokenizer, output head and layers 0–3; the worker contains layers 4–11. This is one dependent inference lane. Expanded role artifacts fit the existing 24 MiB flash model partitions through the documented compressed storage format; their combined memory does not form a single address space.

The TinyBrainBot port recorded 13 real generations/runtime checks, including ten complete raw streams. Normal loading, restoration and sampled memory bounds were checked; long-duration operation remains open.

Sources: [TinyBrainBot P4 port](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/tinybrainbot-p4-2026-10-29.md) and [Supra model-parallel port](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/supra-model-parallel-2026-10-29.md).

## A useful negative quantization result

A host-only GPTQ-inspired candidate improved a recorded numerical-fidelity measure: mean KL fell from 0.357129 to 0.082701 and top-1 agreement rose from 123/201 to 157/201 positions. Yet the frozen factual set fell from 9/16 for row INT4 to 4/16 for the selected candidate; exact instructions remained 0/4.

The candidate was rejected and was **not deployed** on the boards. Better sampled logit agreement did not imply better answers. The study does not isolate a universal cause of failure.

Source: [host quantization experiment](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/supra-quantization-v2-2026-10-29.md).

## Same-kernel timing on firmware 0.9.0

| Fixed prefix, 16 output tokens | TinyBrainBot median | Supra2 median |
| --- | --- | --- |
| B1: Once upon a time | 32.894535 s | 33.187949 s |
| B2: One day, a little girl | 35.693947 s | 35.931806 s |

There were three repeats per prefix, no early EOS and less than 1% separation. Tiny ran before Supra in a fixed model order. This small descriptive study establishes no reliable winner. Raw prefix bytes and output-token counts match, while token IDs, generated text, vocabularies and architectures differ.

The study retained 27 fresh physical streams; its 12 Tiny quality outputs were reused from the earlier matched study, while the Supra quality outputs were fresh. They must not be described as a fresh 24-answer paired quality experiment.

Source: [same-kernel timing and evidence reuse](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/supra-tiny-v09-2026-10-30.md).

## Prospective QualityV2: fresh tasks and explicit limits

QualityV2 used 24 new English tasks, four in each category, with 48 fresh answers on the actual P4 pair. All 51 physical streams, including warmups/restoration, matched the model-specific quantized native reference.

| Category, four tasks each | TinyBrainBot | Supra2 |
| --- | --- | --- |
| Basic facts | 1/4 core; 0/4 confirmed clean; 1 uncertain | 0/4 core; 0/4 confirmed clean |
| Arithmetic / reasoning | 2/4 core; 1/4 confirmed clean | 0/4 core; 0/4 confirmed clean |
| Literal output format | 0/4 exact | 0/4 exact |
| Supplied context / dialogue | 2/4 core; 2/4 confirmed clean | 0/4 core; 0/4 confirmed clean; 1 uncertain |
| Missing information / supplied-answer controls | 4/4 core; 2/4 confirmed clean; 1 uncertain | 1/4 core; 0/4 confirmed clean; 1 uncertain |
| Short narratives | 1/4 on topic; 0/4 strict completion | 0/4 on topic; 0/4 strict completion |

“Core” means the first responsive answer. A correct core can coexist with later unsupported claims. Confirmed clean refers to the whole visible response; uncertain cleanliness is not counted as success. Missing-information cases include two genuinely unknown answers and two supplied-answer controls. Context/dialogue is a provided excerpt in one request, without a persistent multi-turn memory test.

Cases, criteria, caps and a model-label mapping commitment were frozen before answers. The same assistant then rated model-label-masked responses and committed ratings before unblinding. This improves traceability but does not provide independent assessment or complete blinding: the author knew the model families, and style can reveal them. Exact task strings were absent from 18 earlier protocols, which is not proof of pretraining-held-out tasks.

Short tasks allowed 16 output tokens and stories 48. All 24 Supra answers and 19/24 Tiny answers reached the cap. This limits conclusions about eventual completion; already visible wrong arithmetic, wrong supplied facts or format violations remain failures. One greedy trajectory per case and fixed Tiny-then-Supra order were used.

No weights, quantizer or inference rule changed. These rates must not be pooled with earlier tasks that used different questions and caps. Quality-case durations have unequal actual output lengths and are not the speed comparison above.

The results support retaining TinyBrainBot as an experimental baseline within this constructed sample. Both candidates still failed every exact-format task and every strict story completion. Neither is a reliable general assistant.

Source: [QualityV2 report](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/quality-v2-2026-10-30.md) and [complete texts, criteria and review notes](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/data/quality-v2-2026-10-30/comparison.html).

## Follow-up: doubled output limits

The same 24 questions were tested at 32/96 rather than 16/48 output tokens.
There were 43 fresh quality streams, five explicitly reused early-EOS answers and
three fresh controls. No confirmed failure became a confirmed success. Tiny had
one uncertain-to-clean judgment; Supra gained none. Both still scored 0/4 on exact
format and strict stories. More tokens exposed additional errors as well as
finishing sentences. See [the full paired cap comparison](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Output-cap-sensitivity).

## Firmware effects are distinct from model training

The [firmware influence synthesis](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Firmware-influence) separates measured latency, bounded numerical equality, deployable capacity and output stopping policy. Faster execution preserved the checked answers, including their mistakes. The cap study was a request-policy intervention with unchanged firmware, not a new kernel-quality improvement.
