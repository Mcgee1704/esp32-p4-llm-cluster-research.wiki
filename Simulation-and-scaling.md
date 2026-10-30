# Simulation and scaling

Only **two physical boards** were used. Third-node figures are predictions for defined workloads, without a third-node hardware measurement.

## Fit and exploratory validation

The initial simulator used six calibration jobs: 37.757 s and 128 actual output tokens. A nonnegative backend fit used prompt cost 141.375 ms/token and output cost 269.193 ms/token, with zero constant and separate role overheads.

A six-job reserved workload contained 160 actual output tokens. Its measured two-board makespan was 42.545 s versus 42.624 s predicted, an error of about +0.19%. The validation data had already been seen during the research workflow, so this is exploratory validation rather than a blinded prospective prediction.

## Fresh prospective check

The next predictions were frozen before six new jobs in each real mode:

| Mode | Predicted makespan | Actual makespan | Prediction error |
| --- | --- | --- | --- |
| Two boards | 27.583 s | 27.480 s | +0.38% |
| Master-only | 53.615 s | 52.973 s | +1.21% |

All 12 fresh job lengths and between-mode token streams matched. The fit was not adjusted afterwards. This strengthens the case for that workload model under those conditions, without proving general scaling.

## Unmeasured third-node scenarios

| Workload | Third-node prediction | Interpretation |
| --- | --- | --- |
| Earlier validation workload | 31.165 s, versus simulated two-node 42.624 s | Predicted throughput factor 1.3677 |
| Same workload, sensitivity assumptions | 24.615–37.762 s | Scenario range, not a confidence interval |
| Fresh prospective-check workload | 22.149 s | Different workload; no physical third node |

The 31.165 s and 22.149 s figures are not competing predictions for the same input. Neither is a measured speedup.

## What scaling would need to establish

A real third-node study would need a defined scheduler, calibrated workload, frozen prediction, fresh runs and measured failure behavior. The current dispatcher implements two known lanes. A simulation does not add a third lane or membership/discovery support.

These throughput scenarios concern independent jobs on the modeled setup. They must not be used as evidence that the later 4+8 model-sharded lane scales linearly, or that adding flash/PSRAM automatically enables a larger checkpoint.

Source: [simulator, assumptions and prospective check](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/SIMULATION.md). See [Experimental methods](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Experimental-methods) for timing boundaries and [Limitations and next steps](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/wiki/Limitations-and-next-steps) for the open work.
