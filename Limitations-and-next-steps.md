# Limitations and next steps

This page records unresolved questions and candidate work. It is not a claim that the proposed features exist or that new device tests have been performed.

## Evidence status

| Area | Established within the recorded scope | Still open |
| --- | --- | --- |
| Runtime | Sampled deterministic references and full captured streams agree | Broader inputs, long runs and stress/fragmentation behavior |
| Performance | Controlled transport, dispatcher and kernel gains | Energy, temperature, sustained load and general workload scaling |
| Model capacity | Genuine 100M-class 4+8 shards run on two boards | Larger compatible checkpoints and a separately validated alternative runtime |
| Text quality | QualityV2 and doubled-cap comparison expose substantial failures | Broader independently reviewed evaluation and any actual quality improvement |
| Simulation | Fresh two-board/master-only predictions checked | Real third node and wider prospective workloads |
| Recovery | Normal updates/restoration and busy-worker fallback | Interrupted OTA, cable/power faults and endurance |
| Board 1 | Visible identity, Rev2.0 and assembly observations | Exact parts and electrical/peripheral qualification |
| Board 2 | Earlier software/runtime evidence plus owner report of no differences from Board 1 | Independent component/marking inspection and electrical/peripheral qualification |
| Onboarding | Design reviewed | Automatic factory installation, discovery and membership |
| Security | Shared-key local lab prototype | A production security design and acceptance |

## Candidate research priorities

1. **Test a different cause of quality failures.** The completed cap-sensitivity study showed limited benefit on the retained questions. Prompt/framing or source-versus-quantized comparisons need a new frozen protocol and separate reporting; these causes were not isolated by the cap study.
2. **Broaden independent quality review.** Keep exact format, core answer, whole-response cleanliness and story completion separate; retain failed cases and uncertain judgments.
3. **Test robustness independently of speed.** Define interrupted-update, power/cable recovery and sustained-load acceptance before altering the setup.
4. **Validate scaling on real hardware when available.** Freeze a third-node prediction and implement the required scheduler explicitly; do not promote the simulator to a measured cluster.
5. **Close Board 1 component/electrical questions when evidence is available.** Identify the supply equipment and U2/PoE assembly, then use a defined measurement plan. Photos alone cannot close these items.

Board 2's earlier deferral is lifted for the descriptive record: the [owner comparison](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Hardware-and-Board-2) is documented. No independent Board 2 photo review or new test is claimed. No duplicate photo request is needed merely to record that statement. Independent verification and unresolved measurements remain separate follow-up work.

## Automatic onboarding remains a design

The proposed approach would inspect and authenticate an intended target, check chip/revision/flash/security state, install and verify a local package, transfer a target-bound enrolment capability, then admit the node after self-test. Already enrolled members would reconnect without destructive reset.

The reviewed CH343P bridge has DTR/RTS boot/reset wiring according to the schematic. P4 USB-host bridge handling, automatic boot control, board-to-board flashing and power sharing were not demonstrated. USB is a proposed provisioning/recovery path, without a demonstrated fast tensor-transport role.

A prepared first member and a verified local installation package would be prerequisites. An all-factory set cannot bootstrap absent software. The implemented automatic dispatcher should not be described as this future onboarding system.

## Claims this edition cannot support

No reliable general assistant, reliable German performance, energy-efficiency result, physical third-node gain, safe permanent PoE/USB chain, full peripheral coverage, production readiness or complete fault recovery has been established.

Sources: [reviewed plans and onboarding boundaries](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/PRIOR_WORK_AND_PLANS.md), [quality limits and possible follow-up](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/quality-v2-2026-10-30.md), [scaling limits](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/SIMULATION.md) and [remaining Board 1 evidence](https://github.com/Mcgee1704/waveshare-esp32-p4-wifi6-poe-eth/blob/4912e345487cf12f354f4469e0417a9324b9271d/docs/08-board1-visual-record.md).

The [completed cap study](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Output-cap-sensitivity) does not justify a blanket higher default as a broad quality fix. No runtime default was changed.
