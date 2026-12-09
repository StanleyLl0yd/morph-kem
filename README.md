# MORPH-KEM

**English** · [Русский](README.ru.md)

**Discovery-first, constructive and attack-first research into independently motivated mathematical inverse relations.** This is a research project, **not a usable KEM**.

> **GLOBAL NO NOMINATION. Research-only. Do not use for securing any data.** No accepted OWF or post-quantum security assumption; no approved trapdoor, PKE, KEM or production implementation.

[Official project page](https://stanleyll0yd.github.io/en/research/morph-kem/)

## Research status (2026-12-04)

- **Foundation-first research** is tracked in [#208](https://github.com/StanleyLl0yd/morph-kem/issues/208) and the [research pivot](docs/foundation/F0-independent-foundation-pivot-2026-10-21.md). [H-A/H-B/H-C](docs/foundation/F0-hypothesis-ledger.md) and D0 remain **HOLD**. Planted-TI is **FROZEN** as a comparator. Field 15 remains unmet.
- **Current mathematical frontier:** [certificate-pair source design](docs/foundation/F0-certificate-pair-source-design.md) and [affine cover/hole boundaries](docs/foundation/F0-affine-cover-density-width.md). Seek genuinely coupled nonlinear certificate relations with justified complete-fibre separation and resistance to joint-observation leakage. See the [overview](docs/00-overview.md) and [live checkpoint](https://github.com/StanleyLl0yd/morph-kem/issues/208) for subsequent results and their integration status.
- **Canonical N1:** [#196](https://github.com/StanleyLl0yd/morph-kem/issues/196), latest **N1-59** ([analysis](docs/107-morph-n1-59-hyperbolic-geodesic-no-go.md)); **N1-60 is unallocated**, not an automatic next experiment. [Stage registry](docs/foundation/research-stage-registry.md).
- **Mathematical no-go boundaries:** [failure map](docs/foundation/F0-failure-mechanisms.md), [coupled residual/acyclic joins](docs/foundation/F0-residual-core-and-acyclic-join.md), [finite-ring deformation lifting](docs/foundation/F0-deformation-tower-public-lift-screen.md), [finite-field matroid realization](docs/foundation/F0-matroid-realization-boundaries.md). These results do **not** nominate a new mathematical foundation.
- **Attacker wins** by finding any `y` accepted by the **full original** `Verify(P,y)`, not by recovering the planted secret. An **unconditional polynomial-time honest generator**, its true distribution, and the complete [15-field MORPH-R0 admission](docs/97-morph-r0-cross-line-postmortem.md#11-re-entry-gate-for-any-new-morph-family) are mandatory before experiments.
- **[Discovery-first strategy](docs/foundation/F0-discovery-first-strategy-2026-12-04.md):** source-first discovery, constructive synthesis, attack-first falsification, deeper work on surviving hypotheses, and bounded historical comparators (adaptive allocation **35/40/15/8/2** (owner amendment 2026-12-08)). Optimize scientific information gain rather than document, experiment or PR counts. [HEPMR #195](https://github.com/StanleyLl0yd/morph-kem/issues/195) remains **BENCHMARK ONLY** through AP103. No code or samples for unadmitted candidates.

## Evidence and limitations

- [N1-52 frozen numerical checkpoint](docs/100-morph-n1-status-2026-10-14.md): **593,305** historical exact toy cases plus **40** controls as previously reported, **not independently reproduced in this update**. Newer F0 notes are analytical only.
- Historical exceptions: **N1-19 PARTIAL 19/30; N1-23 PARTIAL 9/12; N1-26 HOLD/BENCHMARK**. Original N1-46/47/51 ZIP archives remain **missing** ([#199](https://github.com/StanleyLl0yd/morph-kem/issues/199)).
- Worst-case complexity, high entropy, solver timeouts and structural novelty slogans are **not** evidence of average-case or PQ hardness.

## Navigation

[Overview](docs/00-overview.md) · [Research log](notes/research-log.md) · [Cryptanalysis index](docs/05-cryptanalysis.md) · [Original negative results and detailed legacy README](docs/archive/README-legacy-2026-10-14.md) · [Parallel supplements](docs/supplemental/README.md) · [Contributor/research rules](AGENTS.md) · [Security policy](SECURITY.md)

**MORPH-KEM** is a historical working name (Morse Obfuscated Reduction Path KEM), not a claim that a working cryptographic KEM exists.
