# ESP32-P4 LLM cluster research

This Wiki brings together the English research archive, the Board 1 identification record and the Board 2 owner comparison. The evidence cutoff is **30 October 2026**, using research snapshot **v9** through firmware **0.9.0**. Later local experiments are outside this edition.

Two physical ESP32-P4 boards have run local language-model inference over Ethernet. The experiments establish numerical/runtime agreement for the recorded inputs, specific latency and throughput improvements, and the capacity benefit of genuine model shards. They also expose weak answer quality. They do not establish a reliable general assistant.

## Start here

| Question | Page |
| --- | --- |
| What has been demonstrated? | [Research overview](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Research-overview) |
| What do the timing and quality measures mean? | [Experimental methods](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Experimental-methods) |
| How do transport and automatic job dispatch work? | [Ethernet and dispatch](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Ethernet-and-dispatch) |
| Which kernel and memory changes helped? | [Kernels and memory](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Kernels-and-memory) |
| Which models were tried, and how good were their answers? | [Models and text quality](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Models-and-text-quality) |
| What does the third-node simulation predict? | [Simulation and scaling](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Simulation-and-scaling) |
| What is now known about Board 1? | [Hardware and Board 1](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Hardware-and-Board-1) |
| What is recorded for Board 2? | [Hardware and Board 2](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Hardware-and-Board-2) |
| How can the published evidence be audited? | [Firmware and reproducibility](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Firmware-and-reproducibility) |
| What remains unresolved? | [Limitations and next steps](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Limitations-and-next-steps) |

## Evidence distinctions

- **Independent requests and model sharding:** replicated small models can serve separate jobs in parallel; the later 100M models use both boards for one dependent inference lane.
- **Runtime equality and useful answers:** matching the retained quantized native engine preserves its mistakes as well as its correct answers.
- **Physical results and simulation:** two boards were measured. Third-node results are predictions.
- **Visual observations and electrical measurements:** Board 1 photographs establish markings and visible assembly, without qualifying supply sharing or current limits.
- **Owner report and independent identification:** the owner reports no differences for Board 2; its assembly has not been independently photographed or measured in this review.

The latest quality study added fresh questions and masked review records. It did **not** change model weights or improve the inference rule. Board 1 photographs now identify PCB **Rev2.0**, distinct from the previously reported P4 **silicon revision 1.3**.

## Source editions

Research: [v9 release notes](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/RELEASE_NOTES_V9.md) and [research index](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/RESEARCH_INDEX.md). Hardware update: [Board 1 visual record](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/08-board1-visual-record.md). Board 2 update: [owner comparison](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/0b638201db42edea9e48982b71fca9088343a801/docs/09-board2-owner-comparison.md), recorded separately on 30 October 2026. Topic pages link to exact source commits so that this edition remains auditable.
