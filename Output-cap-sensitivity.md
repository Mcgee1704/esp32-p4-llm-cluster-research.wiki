# Does a higher output limit improve answers?

The completed cap-sensitivity study doubled the maximum output length on the
same two physical P4s, keeping the 24 QualityV2 questions, expected criteria,
native input token IDs, model artifacts, greedy decoding and firmware fixed.
Short tasks changed **16→32 tokens**; stories changed **48→96**. Context remained
256, with no truncation, model download, quantization or kernel change.

## Main result

More text did not broadly rescue answers in this constructed sample.

| Confirmed task success, four cases each | Tiny: short→long | Supra2: short→long |
| --- | --- | --- |
| Basic facts, whole response clean | 0→0 | 0→0 |
| Arithmetic/reasoning, whole response clean | 1→1 | 0→0 |
| Exact literal format | 0→0 | 0→0 |
| Supplied context/dialogue, whole response clean | 2→2 | 0→0 |
| Missing information plus supplied-answer controls | 2→3 | 0→0 |
| Strict story completion, all four criteria | 0→0 | 0→0 |

No previously confirmed failure became a confirmed success, and no previously
confirmed success was lost. Tiny U01 changed from an uncertain whole response
to confirmed clean: it already acknowledged the unspecified address, and the
longer completed generic name/place clause invented no street, town or number.
That is one resolved same-author judgment, not a new reasoning capability.

Three other previously uncertain whole responses became failures. Added text
extended a roots answer with an unqualified leaves-absorb-it claim in the soil
uptake context, repeated an obsolete object location, or invented dense forests
along a supplied road. These were not losses of previously confirmed successes.
Correct first-answer counts did not improve in any category.

Tiny's aggregate two-sentence story count stayed 1/4, but this hides opposing
changes: S04 finally completed two sentences while still omitting both friends'
happiness; S01 continued beyond two sentences. Strict completion remained 0/4.
Appending text cannot repair an already wrong literal prefix.

![Paired category comparison](https://raw.githubusercontent.com/Mcgee1704/esp32-p4-llm-cluster-research/43e09632794364f4f7cea12c7c7d752af35f88b1/docs/figures/quality-cap-v3-comparison-2026-10-30.png)

## Fresh measurements and explicit reuse

- **43 fresh quality streams:**19 Tiny and 24 Supra answers, each using both P4s.
- **Five old Tiny early-EOS streams reused:** R03, I01, G01, G02 and U02. Their
  higher-cap native references remained completely identical. They are not new
  hardware trials; a larger maximum cannot force generation beyond EOS.
- **Three fresh controls:** two warmups and one restoration check.
- **46 new physical streams**, with51 streams checked when the five reuses are
  included. Every stream matched its model-specific native reference. All48 old
  token prefixes were preserved, including separate old visible-byte checks.
- **1,803 fresh hardware output tokens** stayed within the frozen 1,900 budget.

True TinyBrainBot coordinator/worker artifacts were restored; the distributed
control matched and both firmware 0.9.0 nodes were recorded ready/idle with an empty
queue. A later read-only closure check confirmed that state. This is recorded
restoration evidence, not a live-state or endurance guarantee.

## Cost of the longer answers

| Freshly rerun subset | Earlier engine time | Higher-cap engine time | Old→new output tokens |
| --- | ---: | ---: | ---: |
| Tiny,19 cases | 1,461.236 s | 2,108.052 s | 432→767 |
| Supra2,24 cases | 1,911.792 s | 2,883.244 s | 512→1,024 |

These are sums of server-reported generation times for the same formerly capped
cases, comparing historical and fresh runs. Reused EOS timings and controls are
excluded. More output is more work; these numbers are not a slowdown of the
unchanged kernel or a randomized timing study. No energy was measured.

Across all 24 evaluated answers/model, Tiny output grew 489→824 tokens and Supra
512→1,024. Tiny ended with EOS on 13/24 cases; Supra still hit the higher cap on
all 24. EOS, cap reach and semantic correctness are separate observations.

## Method and limits

The protocol was frozen before higher-cap answers. Higher-cap responses were
reviewed with model names masked, and ratings were committed before the new
mapping was unsealed. The same author knew old questions, outputs and ratings;
this is **not independent, fully blind or cap-blinded review**. Old ratings were
unchanged, and identical EOS reuses received identical criterion judgments.

These are known constructed English tasks, one greedy trajectory and four cases
per category. Different wrappers/tokenizers and fixed Tiny-then-Supra order
remain. No population ranking, source-FP32 fidelity claim or attribution to
training/quantization follows. No continuation beyond 96 tokens was tested.

A blanket higher default is not supported as a broad quality solution by this
sample. No runtime default was changed. A prompt/framing or source-versus-INT4
study would investigate a different cause under a separate prospective protocol.

## Complete records

[Scientific report](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/docs/quality-cap-v3-2026-10-30.md) ·
[all paired full texts and review notes](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/data/quality-cap-v3-2026-10-30/comparison.html) ·
[protocol and raw data](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/tree/43e09632794364f4f7cea12c7c7d752af35f88b1/data/quality-cap-v3-2026-10-30) ·
[paired arithmetic](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/data/quality-cap-v3-2026-10-30/summary.json) ·
[verification receipt](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/43e09632794364f4f7cea12c7c7d752af35f88b1/data/quality-cap-v3-2026-10-30/verification.json).
