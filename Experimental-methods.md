# Experimental methods

Every result should identify its workload, firmware, model, clock configuration and evidence class. Results from different stages are not interchangeable.

## Evidence classes

| Class | What it establishes | Example |
| --- | --- | --- |
| Physical device run | What the two recorded P4s did under the stated conditions | Kernel timings and captured token streams |
| Native/reference control | Agreement with a specified host implementation | Token IDs, decoded text and EOS comparisons |
| Recorded-data analysis | Arithmetic and integrity of saved evidence | Offline snapshot verification |
| Simulation | A prediction under model assumptions | Unmeasured third-node makespan |
| Static/source review | What inspected code or layouts imply | Partition budgets and a reviewed external S3 project |
| Visual observation | Visible markings and fitted components | Board 1 H5, R12 and U2 record |
| Plan | A proposed capability without implementation acceptance | Automatic factory-board onboarding |

## Two cluster modes

**Replicated inference:** each node holds a complete small model and handles an independent generation. Concurrent request throughput is the relevant benefit.

**Sharded inference:** the later 12-layer 100M models place four layers plus embeddings/output on the coordinator and eight on the worker. Each token depends on both boards. This is one distributed inference lane and a capacity experiment, without a demonstrated independent second lane for that model.

A board count alone cannot establish single-request speedup.

## Timing boundaries

- Compare the same workload within the same study. State prompt/prefix, actual output length, EOS, repetitions and kernel.
- Worker execution spans include scheduling, waits and cache effects; they are not pure arithmetic cycles.
- RPC total already includes worker computation. Adding the two double-counts time. Subtracting worker duration gives mixed overhead, not a measured propagation delay.
- Never subtract absolute timestamps from different device clocks.
- Dispatcher package duration uses one master monotonic clock: latest finish minus earliest creation. Client polling is measured separately.
- The first-token/decision marker includes prefill and output-head work. A selected token can decode to empty text, so this is not automatically time to the first visible character.
- A median of paired ratios can differ from the ratio of medians. Small recorded ranges are not confidence intervals.

The configured CPU 360 MHz and PSRAM 200 MHz settings are firmware configuration evidence, without independent frequency, thermal or power measurement.

## Numerical correctness and answer quality

Deterministic greedy generation is useful for regression controls. Agreement in token IDs, full decoded text and EOS supports runtime/transport correctness for those inputs. It does not establish truth, instruction following, full source-model fidelity or absence of untested failures.

The independent NumPy reference applies to specific earlier controls. Later native comparisons often share the portable C core; do not describe every comparison as an independent model implementation.

Quality studies keep a correct first responsive claim separate from a wholly clean response. Uncertain judgments are not confirmed successes. Exact format, story topic, coherence and visible resolution have separate rules. Equal token caps across different tokenizers are not equal text budgets.

QualityV2 was prospective relative to its newly recorded answers. The same assistant designed, executed and rated the study; model labels were masked before ratings were committed. That is not independent assessment or complete blinding, and novelty against earlier task strings does not prove absence from pretraining.

## Operational evidence limits

Normal model/firmware updates, restoration and a busy-worker fallback were checked in their respective stages. They do not substitute for power-cut, cable-fault, interrupted-update or endurance acceptance. Accumulated test counts overlap; do not sum them as disjoint tests.

Sources: [measurement methods](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/METHODS.md), [matched-study definitions](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/matched-p4-2026-10-30.md), [QualityV2 protocol and limitations](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/quality-v2-2026-10-30.md) and [historical hardware setup](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/HARDWARE.md).

## Output-cap sensitivity

The subsequent cap study kept the QualityV2 questions, criteria, native inputs,
artifacts and firmware fixed while doubling only the stopping budgets. All48 old
token prefixes were preserved. Five previously ended EOS answers were reused
only after their higher-cap native references remained exactly equal; they are
not fresh physical trials.43 new quality runs and three new controls make 46 new
physical streams. Higher-cap ratings were committed before a new balanced model
label mapping was unsealed. Prior answers/ratings were known to the same author;
this is neither independent nor fully blind or cap-blinded review. Old ratings
remain unchanged. See [paired outcomes and limitations](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Output-cap-sensitivity).
