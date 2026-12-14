# MORPH-KEM — Discovery-first research strategy

> **Historical policy:** superseded on 2026-12-14 by the owner-approved [Mechanism-First strategy](F0-mechanism-first-strategy-2026-12-14.md), allocation 30/45/10/15/0. The dated text below is preserved as the earlier decision; all admission, safety, verification and freeze/reopening rules remain unchanged.

**2026-12-04; owner-directed research governance. GLOBAL NO NOMINATION.** This strategy replaces the historical 80/20 research allocation and activity-oriented workflow. It does not change the [MORPH-R0 admission gate](../97-morph-r0-cross-line-postmortem.md#11-re-entry-gate-for-any-new-morph-family), [canonical stage registry](research-stage-registry.md), [independent-foundation pivot's freeze and reopening rules](F0-independent-foundation-pivot-2026-10-21.md), or [AGENTS.md](../../AGENTS.md) security and repository requirements.

## Objective and allocation

**Discovery-First, Hypothesis-Driven, Constructive, Attack-First, Parallel, Evidence-Based, Autonomous Research.** Seek an independently motivated mathematical foundation for meaningful average-case one-wayness and eventually a credible post-quantum construction. Optimize the probability of meaningful discovery per unit of effort, elapsed time, computation and context. Neither activity nor complexity is scientific progress. Negative results matter when they eliminate meaningful classes or yield reusable constructive mechanisms.

| Research workstream | Active share (2026-12-08) |
| --- | ---: |
| Source-first independent mathematical discovery | 35% |
| Constructive synthesis and hypothesis generation | 40% |
| Attack-first falsification and adversarial analysis | 15% |
| Deeper work on the strongest surviving hypotheses | 8% |
| Bounded historical research, HEPMR and comparators | 2% |

The owner-approved 2026-12-08 allocation 35/40/15/8/2 supersedes the initial 2026-12-04 allocation 35/30/20/10/5, which is retained here as history. Prioritize an independent non-additive native certificate-generation mechanism and constructive synthesis of reusable results from #308 and #310–312, with exact source laws and full-verifier semantics; do not iterate rejected integer padding or mature comparator variants for output volume. See [decision record](https://github.com/StanleyLl0yd/morph-kem/pull/312#issuecomment-7518518666). These are adaptive guidelines, not quotas, and do not authorize any reopening or reduction of mandatory cryptanalysis, review, admission or verification. Change investment according to evidence, information gain, hypothesis quality and blockers. Do not revive FROZEN, HOLD, DEFER or BENCHMARK ONLY work by merely changing parameters or notation.

## Restore shared state and exploit parallel work

Research may proceed across ChatGPT conversations with available GitHub, literature, mathematical reasoning and execution tools. Never assume a local checkout, terminal, mathematical package, native runtime, other active chats or previous context. GitHub is authoritative. Verify repository identity and exact current main; inspect open issues, branches, PRs and relevant CI; reconcile the persistent [#208 checkpoint](https://github.com/StanleyLl0yd/morph-kem/issues/208). Read applicable AGENTS.md, this strategy, [hypothesis ledger](F0-hypothesis-ledger.md), [failure map](F0-failure-mechanisms.md), registry and MORPH-R0 requirements. Preserve valid evidence and do not duplicate completed or claimed work.

Use distinct roles where useful: Explorer (independent literature), Constructor (synthesis), Red Team (attacks), Reviewer (proof and novelty checks), Coordinator (priorities, deduplication and integration). Do not assume these roles run independently unless evidenced. Use unique working IDs; serialize canonical N1 allocation and integration through the registry. Model review is valuable but not independent external expert validation.

## Discovery and constructive synthesis

Treat the failure corpus as mathematical knowledge: for each mechanism identify exact reason, assumptions, applicability limits, shared weaknesses across representations, structures that might avoid them, and relevance to average-case inversion. Prefer results that eliminate whole classes or create reusable constructive tools. Do not repeat no-go results under new names.

Explore average-case/distributional complexity, meta-complexity, proof and certificate complexity, computational/information-theoretic gaps, nonseparable certificate compression, joint nonlinear inversion, random structures and typical instances, algebraic obstructions and singularities, learning, combinatorial and geometric inverse problems, classical and quantum algorithms, and demonstrable forward/inverse asymmetry. These are leads, not presumed assumptions. Use original papers and authoritative references; verify existence, authorship, version, theorem statements, hypotheses and applicability. Separate source-reported from independently established results; never invent citations or evidence.

Construct new hypotheses from established structures, structural lemmas, known attack limits, links between theories and alternative representations. Work backward from the necessary properties of average-case inversion resistance, not from complicated syntax. Require a clear candidate honest generator, precise accepted-witness semantics, meaningful asymptotics and a path to rigorous analysis. Neither no known attack nor a combination of easy components implies hardness. Explicitly test whether a mechanism embeds or repackages a mature assumption.

## Staged research funnel

| Stage | Required action |
| --- | --- |
| DISCOVERY | Explore diverse mathematical leads without full admission paperwork for every idea. |
| SCREENING | Inexpensive analytical checks against failure mechanisms, known algorithms, mature assumptions, source feasibility and obvious quantum reductions; reject or defer weak leads early. |
| HYPOTHESIS | Specify honest distribution, public instance, complete witness domain, original verifier, computational objective, parameter scaling and limits. |
| FALSIFICATION | Seek counterexamples, rigorous attacks, reductions and public algorithms against the original any-witness relation. |
| ADMISSION | Complete the existing MORPH-R0 15-field gate, including substantive Field 15. No weakening or premature approval. |
| VALIDATION | Only after applicable admission and authorization, use bounded reproducible validation under a frozen protocol. |
| NOMINATION | Require supporting mathematical, cryptanalytic, novelty, source-distribution and validation evidence. Nomination is not proof of security. Zero candidates is acceptable. |

Preliminary analytical discovery is not authorization for source sampling or primitive code. When tools are genuinely available and permitted, use the simplest adequate mathematical reasoning, computer algebra, formal proof tools, SAT/SMT, symbolic computation, exact enumeration or reproducible search. Distinguish proofs, exact computation, empirical observations and conjectures. Never invent computation or build extensive infrastructure without scientific value.

## Attack-first, novelty and scientific integrity

For every public P, the attacker wins by producing ANY witness accepted by the full original public verifier. Analyze actual honest laws, public sections and normal forms, equivalent witnesses, symmetry/stabilizers/kernels, quotients, linearization and decomposition, local-to-global reconstruction, width/DP, statistical and spectral attacks, optimization/relaxations, source leakage, generic and specific classical/quantum algorithms, prior-art equivalences and distribution-preserving reductions. Distinguish worst/average case, search/decision, distinguishability, binding, entropy and one-wayness. A distinguisher is not automatically an inverter; planted-secret recovery failure is not any-witness inversion failure; solver timeout is not hardness evidence.

Field 15 is substantive, not a document count. Screen proportionately at early stages; formal admission must rigorously distinguish the relation and distribution from known mathematics and established assumptions. Distinguish established equivalence, proved non-equivalence under specified transformations, no known equivalence, and unresolved novelty. Do not demand impossible universal novelty proofs or substitute unsupported assertions for the actual gate. Prioritize relevance to average-case hardness over superficial novelty.

Preserve GLOBAL NO NOMINATION until a justified nomination is formally accepted. No unproved OWF, PQ assumption, trapdoor, PKE/KEM, IND-CPA/CCA or production claim; no premature cryptographic implementation. Preserve historical exceptions, incomplete experiments, missing artifacts and negative evidence. The objective is truth, not apparent success.

## Information gain, execution and repository workflow

Choose tasks by potential independent foundation, constructive mechanism, important uncertainty reduced, tractability, reusable theorem, class elimination and expected value relative to cost. Prefer decisive asymptotic analytical results to weak toy observations. Do not refine sufficient proofs or constants without decision-changing value. Stop/defer stagnant lines with exact reasons and objective reopening conditions.

Complete coherent batches; avoid micro-PRs, repetitive docs, branch accumulation, redundant unchanged reads/checks and unnecessary CI cycles. Maintain durable results and update indexes only as needed. Preserve exact-head checks, current-base reconciliation, review, signed main expectations, manual merge gates and branch lifecycle rules; optimize CI only with demonstrated equivalent required coverage and review. Work independently on valuable nonconflicting tasks while CI is pending. No bypass.

Measure progress by independent mechanisms, constructive results, reusable theorems, uncertainty eliminated, surviving hypothesis quality, links to average-case complexity, progress toward admission, and information gain per effort—not counts of commits, PRs, documents, experiments or rejections.

Keep the persistent #208 checkpoint compact and current: verified repository state, active directions/ownership, strongest hypotheses, bottlenecks, proof/counterexample references, admission gaps, deferred lines and reopening rules, integration/CI, and next actions. Continue authorized research, literature, mathematics, documentation and integration autonomously without routine confirmation. If blocked, pursue independent high-value work. Stop at real blockers, meaningful boundaries or practical session limits; never promise asynchronous work or manufacture activity.

## Initial priorities and boundaries (2026-12-04)

- Highest-value constructive frontier: [paired certificate design](F0-certificate-pair-source-design.md) and genuine nonlinear joint constraints with provable full-fibre branch separation. The [affine density/width screen](F0-affine-cover-density-width.md) defers its specified source. Pending analytical PRs [#292](https://github.com/StanleyLl0yd/morph-kem/pull/292), [#293](https://github.com/StanleyLl0yd/morph-kem/pull/293), [#294](https://github.com/StanleyLl0yd/morph-kem/pull/294), [#295](https://github.com/StanleyLl0yd/morph-kem/pull/295) address group/gain, tropical, joint matching and degree-two exact cover respectively; treat them as pending until verified integration. Retain the joint-profile and full-fibre tests, not the defeated sources.
- Parallel discovery lead: [meta-complexity and proof-search intake](F0-2026-12-02-meta-complexity-proof-search-intake.md). Seek a concrete independent mathematical mechanism, not a generic proof wrapper, linear section or arbitrary planted CSP; exact source and full verifier before hypothesis-level investment.
- Do not iterate rejected affine/gain/group/tropical/degree-two sources or linear outer masking. D0 and H-A/H-B/H-C HOLD, planted-TI FROZEN, HEPMR BENCHMARK ONLY through AP103. Field 15 unmet; N1-59 canonical, N1-60 free; no new experiments authorized. The active checkpoint, not this dated snapshot, determines later priorities.
