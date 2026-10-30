# Hardware and Board 1

This page combines the **historical software/runtime setup** with a **new visual identification record for Board 1**. The evidence types and dates remain separate. Board 2 now has a separate [owner-reported comparison](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Hardware-and-Board-2); no independent Board 2 photo review was performed.

## Historical research setup

The experiments used two Waveshare ESP32-P4-WIFI6-POE-ETH boards. Both tested P4 chips reported silicon revision **1.3**, 32 MiB flash and 32 MiB PSRAM. The ESP-IDF version was 5.5.4; CPU 360 MHz and PSRAM 200 MHz were configured, without an independent clock measurement.

Each board had Ethernet **without PoE** and its own USB-C power from the computer. The C6 wireless coprocessor was not used. Inter-board USB, SD-backed inference and a permanent PoE/USB chain were not part of the measured inference setup.

Earlier software records did not independently establish PCB revision. The new photographs resolve that descriptive point for Board 1 only. **PCB Rev2.0 and P4 silicon revision 1.3 describe different things.** The photo set is not a new silicon or flash-capacity readout and does not establish the board's present firmware.

Source: [historical hardware record](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/HARDWARE.md).

## New Board 1 findings: 30 October 2026

Eighteen owner-provided photographs were reviewed. The following table contains sanitized observations; original photos, QR codes, device identifiers and private Drive references are excluded.

| Item | Visible finding on Board 1 | Limit |
| --- | --- | --- |
| Board identity | Waveshare ESP32-P4-WIFI6-POE-ETH | Printed model identification |
| PCB revision | **Rev2.0**, above the RJ45 connector | Applies to Board 1 |
| Expansion header | Coloured 40-contact header; row markers 1 and 2 | No pin-by-pin continuity check |
| P4 module | ESP32-P4-Core shield; **ESP32-P4NRW32**, **Flash 32MB** | Hidden discrete flash device not identified |
| C6 module | **ESP32-C6-MINI-1U**; RF antenna cable attached | Exact memory suffix/capacity and firmware unverified |
| H5 selector | Component marked **0** bridges VCC/3V3; 5V selection unbridged | Actual H1/H2 voltage not measured |
| R12 reference footprint | Two exposed solder pads; no resistor body bridging them | Layout match, without continuity measurement |
| U2 reference position | Five-pin package; top code read as **P3HE** | Exact ordering part unresolved |
| PoE area | Transformer/package marked **2613**, adjacent capacitors | Complete module identity and rating unresolved |
| Speaker | Rear speaker/enclosure, red/black lead connected at SPK | Impedance, power rating and function untested |

The photograph areas used were the front/revision and module close-ups, H5 close-ups, **rear USB-area close-ups for R12/U2**, and rear/audio and PoE-area views. Component positions were compared with manufacturer layout/schematic sheets 2 and 3. This identifies the reference areas without inventing a measured pin map or publishing private images.

Source: [complete Board 1 visual record](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/08-board1-visual-record.md). The [owner-board summary](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/05-own-boards.md) preserves earlier software/functional evidence separately.

## U2 remains an identification question

The reviewed schematic names **DIO7003HEST5**. The reviewed DIOO revision-1.4 ordering table lists **W3HE**, while Board 1's photographed code was read as **P3HE**. That comparison does not settle the exact fitted part. It does not justify declaring the device incorrect or assigning a current/protection rating.

R12 appearing unpopulated also does not establish reverse-current behavior, load sharing or the full USB-A current budget. Component specifications alone would not qualify the complete board chain.

Source: [U2 marking cross-check and evidence limits](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/08-board1-visual-record.md).

## Power and wiring: what is still unknown

The exact switch/injector model, actual PoE state, complete cable arrangement and full PoE module identity remain unresolved. No suitable instruments were identified for this review. H1/H2 output voltage, current direction, load sharing, chain loading and temperature have not been measured.

The manufacturer FAQ permits simultaneous USB-C and PoE supply, as recorded in the board reference. That product-level statement does not qualify this particular intended multi-board USB/PoE arrangement. The 3.3 V regulator rating is not a USB-A output rating, and a successful boot does not establish safe current sharing.

The proposed chain still needs an agreed electrical test plan covering each supply, both supplies, powered/unpowered neighbours and realistic loads. No component change, jumper change, reset, firmware installation or electrical measurement was performed during the photo review.

Source: [board power documentation](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/03-power.md) and [research wiring limitations](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/HARDWARE.md).

## What can now be closed, and what cannot

The available photographs are sufficient to record the PCB revision, visible module families, antenna cable, header, H5 assembly, R12 population, U2 code and speaker presence. Another photograph of those same areas is not currently needed.

Exact U2/PoE component identification, C6 memory/firmware, hidden flash identification, accessory ratings, electrical measurements and full peripheral/endurance/recovery tests remain open. Board 1 photographs remain attributed to Board 1. The owner now reports no differences for Board 2; that statement and its limits are recorded on [Hardware and Board 2](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Hardware-and-Board-2).

For maintained pin tables, manufacturer documents and the complete board checklist, use the [board reference source register](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/sources/README.md) rather than treating this Wiki as a second pin-map authority.
