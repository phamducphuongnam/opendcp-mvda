# OpenDCP-MVDA

Open, reproducible multivariate batch monitoring for GMP pharmaceutical manufacturing.

**Author:** Phạm Đức Phương Nam (Nam Pham) — GMP pharma automation engineer, Ho Chi Minh City, Vietnam
**Status:** early-stage research project (2026-11). Non-commercial, open source (Apache-2.0).

## Research question

Can multivariate statistical process monitoring (MVDA/MSPC) detect batch faults early in pharmaceutical
manufacturing **and** produce evidence that satisfies data-integrity expectations (ALCOA+, audit trail,
time synchronization) at ISA-95 Level 2–3?

## Approach

1. **Data** — synthetic batch trajectories (normal and seeded faults) plus publicly available
   batch/process datasets. No customer or plant data is used in this repository.
2. **Models** — PCA and PLS batch models; Hotelling's T² and SPE (Q) statistics with 95 % warning
   and 99 % action limits; contribution plots for root-cause hints.
3. **Data architecture** — time-series storage on an open-source historian (TDengine OSS), modelled
   on the ISA-95 equipment hierarchy.
4. **Data-integrity layer** — each model decision is linked to an audit-trail record (who/what/when,
   NTP-synchronized timestamps, model version, input hash) so that monitoring output is attributable
   and reviewable.

## Planned deliverables (6–12 months)

- Open-source Python package and notebooks for batch MVDA (fit, monitor, explain).
- Public benchmark dataset of synthetic batches with labelled faults.
- Reference architecture: historian → MVDA service → QA review queue, with audit trail.
- Preprint (TechRxiv/arXiv) describing method, benchmark and data-integrity design.

## Roadmap

See [PLAN.md](PLAN.md).

## Background

- ISPE Pharmaceutical Engineering, iSpeak (2026-07-01): *International Society of Automation–95 (ISA-95),
  Network Time Protocol (NTP), and Audit Trails: Three Architecture Questions Every GMP Site Must Answer
  Before the Next Inspection* —
  https://ispe.org/pharmaceutical-engineering/ispeak/international-society-automation-95-isa-95-network-time-protocol

## License

Apache License 2.0. See [LICENSE](LICENSE).
