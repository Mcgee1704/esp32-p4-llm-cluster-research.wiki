# Hardware and Board 2

Recorded **30 October 2026**. The owner reopened Board 2 documentation and reported **no differences between Board 2 and Board 1**. This page completes the descriptive Board 2 record as an attributed owner report.

## Three separate evidence sources

| Source | What it establishes | Boundary |
| --- | --- | --- |
| Historical two-board records, 29 October 2026 | Both P4s reported silicon revision 1.3, 32 MiB flash and 32 MiB PSRAM; PSRAM startup and Ethernet application use were documented | Earlier operation with computer USB-C power and Ethernet without PoE; no fresh readout |
| Board 1 photographs, 30 October 2026 | Board 1 PCB Rev2.0, coloured header, P4-Core shield marking, C6-MINI-1U/antenna cable, H5/R12/U2 observations, visible PoE area and speaker | Eighteen photographs attributed to Board 1; no independent Board 2 photo review |
| Board 2 owner comparison, 30 October 2026 | Owner reports no differences relative to Board 1 | General statement, not a separate reading of each Board 2 marking or a new electrical/functional test |

The earlier configuration was ESP-IDF 5.5.4 with CPU 360 MHz and PSRAM 200 MHz configured. That is not an independent clock measurement or a claim about present firmware. The original Board 1 photographs retain their attribution and are not counted as Board 2 evidence. No additional photo set is needed merely to record the owner's comparison.

Sources: [historical hardware record](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/HARDWARE.md), [Board 1 visual record](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/08-board1-visual-record.md), [Board 2 owner comparison](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/0b638201db42edea9e48982b71fca9088343a801/docs/09-board2-owner-comparison.md), source ID **OWN-REPORT-20261030-B2**.

## Completion and remaining questions

The earlier deferral is lifted for this documentation task. Descriptive catalog inclusion is complete with the owner attribution. Independent Board 2 component/marking verification remains open. The owner comparison does not resolve the exact U2 ordering part, complete PoE module identity/rating, C6 memory/firmware, hidden flash identity or accessory ratings.

Measured H1/H2 voltage, physical pin mapping, current budgets, reverse current, load sharing, temperature, additional peripheral operation and recovery/endurance qualification also remain unresolved. In particular, the Board 1 P3HE versus schematic/datasheet W3HE comparison does not identify the exact U2 fitted to either board or establish a USB-chain current rating.

No new device access, reset, flashing, eFuse action, wiring change, electrical measurement or model experiment was performed. The research results and their v9 evidence cutoff are unchanged.

For maintained data and pin tables, use the [owner-board summary](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/0b638201db42edea9e48982b71fca9088343a801/docs/05-own-boards.md), [Board JSON](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/0b638201db42edea9e48982b71fca9088343a801/data/board.json), [source register](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/0b638201db42edea9e48982b71fca9088343a801/sources/README.md) and [remaining evidence checklist](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/0b638201db42edea9e48982b71fca9088343a801/docs/07-evidence-checklist.md). Unknown direct Board 2 revision/header fields remain null in JSON; the owner report is retained separately in `owner_comparison`.

[Hardware and Board 1](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Hardware-and-Board-1) · [Limitations and next steps](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Limitations-and-next-steps)
