# Firmware and reproducibility

The public archive separates measured private firmware, English/redacted source and separately rebuilt keyless diagnostic binaries. These are different artifacts.

## Firmware evidence

| Version | Research role | Public artifact boundary |
| --- | --- | --- |
| 0.1.x | Early layer RPC and transport controls | Selected historical overlays, without a fabricated complete source history |
| 0.2.0 | Autonomous two-lane dispatcher | Complete versioned source and a separately rebuilt rev1 diagnostic bundle |
| 0.3.0 | Pacing and two-core kernels | Complete versioned source and rev1 diagnostic bundle |
| 0.4.0 | Internal-RAM vectors and tile4 | Complete versioned source and rev1 diagnostic bundle |
| 0.5.5 | Later small-model/GPT-Neo work | Complete versioned source; rev1 and rev3 diagnostic bundles |
| 0.6.0 / 0.6.1 | Intermediate model/runtime work | Archived source; no new public binary claim |
| 0.7.0 | Genuine larger-model shards | Archived source; no new public binary claim |
| 0.8.0 | INT4 memory diagnostic | Archived source; no new public binary claim |
| 0.9.0 | Production INT4 byte-pair kernel | Archived source and measured private-device evidence; no new public binary claim |

The archive contains five keyless diagnostic build bundles through 0.5.5. They were built and inspected, without physical flashing/acceptance on the research boards. Rev3 compilation is not rev3 hardware evidence; only silicon revision 1.3 was physically tested.

An empty `CONFIG_CLUSTER_KEY` blocks protected inference, model and firmware-upload APIs. These diagnostic images are not ready-to-use operational cluster firmware. Actual provisioned images and keys are not distributed.

Source: [firmware archive and exact build inventory](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/FIRMWARE_VERSIONS.md).

## Audit the recorded archive without devices

From a local copy of the pinned public research snapshot, with Python 3.12 available:

```text
python tools/verify_public_snapshot.py .
```

Optional saved report:

```text
python tools/verify_public_snapshot.py . --output /your/local/audit.json
```

These commands refer to the **research repository**, not this Wiki draft directory. The verifier uses Python's standard library, model-free saved evidence and local files. It does not contact devices or download weights.

The verifier checks published/historical digests, authored links and figure dependencies, recorded timing/quality arithmetic, INT4 evidence and QualityV2 streams/review commitments. It reproduces stored results, without generating new answers, measuring hardware or independently rerating semantics.

Source: [reproduction guide](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/docs/REPRODUCIBILITY.md) and [offline snapshot verifier](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/tools/verify_public_snapshot.py).

## Fresh inference is a separate workflow

The host suite requires the documented Python/NumPy environment and a C compiler; recorded native builds used Zig. Firmware requires ESP-IDF 5.5.4 and its P4 toolchain. Later tokenizer studies have additional pinned dependencies.

Fresh inference also needs the correct pinned model artifacts, original source/environment guards and private local provisioning. The English/redacted source has different bytes from the measured private build. Never disable a guard to present archived output as a fresh experiment.

Model downloads, model replacement, peer configuration and firmware updates are different operations. Historical pseudonymous addresses must not be used as live network targets, and private keys/provisioned images remain excluded.

## Recovery and state limits

Each recorded application slot is 3 MiB; the 24 MiB model partition begins at 0x620000. Normal model/OTA paths and recorded restorations were checked. Interrupted OTA/rollback, power-loss recovery and unattended factory-board installation remain separate acceptance work.

The recorded final 0.9.0 TinyBrainBot restoration is an observation at the end of the study. It is not a live status check.

Sources: [storage and recovery setup](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/HARDWARE.md), [requirements, guards and API guide](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/docs/REPRODUCIBILITY.md) and [final restoration record](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/quality-v2-2026-10-30.md).

The v10 checker additionally audits doubled-cap streams, old prefixes, five
explicit EOS reuses, committed-review representations, paired transitions and
recorded cost arithmetic. It uses saved data only, without independent semantic
re-rating. The [cap-study page](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Output-cap-sensitivity) links all new evidence.
