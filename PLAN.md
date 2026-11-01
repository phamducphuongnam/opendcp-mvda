# Research plan — OpenDCP-MVDA

| Phase | Months | Output |
|---|---|---|
| 1. Synthetic batch generator | 1–2 | Simulator for batch trajectories with seeded faults (drift, step, sensor freeze), labelled dataset v0.1 |
| 2. Batch MVDA core | 2–4 | PCA/PLS batch models, T² and SPE limits, contribution plots; unit tests and notebooks |
| 3. Historian integration | 4–6 | TDengine OSS schema following ISA-95 hierarchy; streaming monitor |
| 4. Data-integrity layer | 5–8 | Audit-trail records linked to every monitoring decision; NTP time-quality checks |
| 5. Benchmark and evaluation | 7–10 | Detection delay, false-alarm rate and explainability on the public benchmark |
| 6. Write-up | 10–12 | Preprint and reference architecture document |

Principles: reproducible (pinned environments, seeded data), no confidential data, results reported with
the exact commands that produced them.
