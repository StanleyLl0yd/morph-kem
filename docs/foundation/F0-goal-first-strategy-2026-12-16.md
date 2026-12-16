# MORPH-KEM: Goal-First research strategy

**2026-12-16; owner-approved research policy. GLOBAL NO NOMINATION.** Supersedes the research allocation and lead-selection policy of [PR #351 / Mechanism-First](F0-mechanism-first-strategy-2026-12-14.md), not its reusable mechanism-discovery process or any scientific, admission, freeze/reopening, review, safety or verification requirement.

## Primary objective

**Goal-First, Constructive, Positive-Evidence-Driven, Quantum-Aware, Milestone-Oriented Autonomous Research.** Discover a genuinely independent mathematical foundation for a new family of post-quantum cryptography and ultimately construct a secure, practical MORPH-KEM. Research, proofs, experiments, cryptanalysis, documentation and repository activity are means, not endpoints. Optimize the probability of discovering a viable independent post-quantum cryptographic foundation per unit of research effort, not research volume. No outcome or completion date is guaranteed.

| Workstream | Previous | Active |
| --- | ---: | ---: |
| Independent mathematical discovery | 30% | 40% |
| Constructive synthesis oriented toward cryptographic mechanisms and KEM feasibility | 45% | 40% |
| Initial falsification | 10% | 10% |
| Deeper strongest evidence-backed hypotheses | 15% | 10% |
| Routine historical research | 0% | 0% |

These adaptive guidelines never limit mandatory cryptanalysis, quantum analysis, proof review, prior-art verification or other gates. Zero routine historical research does not exclude necessary use of past evidence and comparators. No work solely to fill a quota.

## Scientific milestones

These are research objectives, not canonical N1 allocations or authorization to implement. Paper-only feasibility investigation of later milestones is encouraged early, but does not pass their gates.

| Milestone | Required outcome | Initial status |
| --- | --- | --- |
| F1 | Independently motivated mechanism of computational asymmetry with a precise native mathematical interface | OPEN |
| F2 | Mathematically supported candidate for a genuinely independent average-case hardness assumption on its full honest distribution | NOT PASSED |
| F3 | Constructive trapdoor, key-agreement or other justified KEM pathway with actual joint key/challenge distribution and correctness obligation | NOT PASSED |
| F4 | Applicable classical and quantum cryptanalysis and independent mathematical review | NOT PASSED |
| F5 | Formal MORPH-KEM specification and security proofs in the applicable model under explicitly stated assumptions | NOT PASSED |
| F6 | Authorized experimental implementation, practical optimization and external evaluation | NOT AUTHORIZED |

The existing DISCOVERY → SCREENING → HYPOTHESIS → FALSIFICATION → ADMISSION → VALIDATION → NOMINATION funnel remains authoritative. Formal admission is governed by MORPH-R0 and the stage registry. A new OWF alone does not establish a KEM pathway. Security must concern the actual interface, including all public auxiliary information.

## Selection and decision gates

Evaluate serious directions against six criteria: mathematical independence from mature assumptions; concrete computational asymmetry; positive evidence on the complete honest-source average case; credible trapdoor/key-agreement/KEM feasibility; quantum resistance potential with explicit model scope; practical parameter and bit-complexity prospects. Record what is proved, assumed, conjectured or missing. No numeric score substitutes for a proof or review.

At each meaningful research milestone choose a disposition with evidence, unresolved proposition, decision criterion and resource consequence:

- ADVANCE: new evidence justifies the next milestone; all applicable gates still required.
- DEEPEN: a concrete decision-changing question has credible positive evidence and a bounded route to resolve it.
- PIVOT: reuse results but shift active investment to a more direct or promising mechanism.
- FREEZE: preserve results, cease routine work and state an explicit reopening condition.

Do not continue merely because of sunk cost, PR volume, novelty, absence of an attack, entropy, worst-case complexity, solver failures or restricted-model barriers. A restricted result is useful when it tests a precise mechanism; it is not unrestricted classical or quantum average-case hardness. If a direction produces no credible pathway after its bounded investigation, demote or freeze it. No arbitrary target number of candidates.

## Constructive research priorities

Start with independently grounded computational asymmetry, isolate the mechanism and construct distinct native mathematical relations. Read relevant literature and identify exact assumptions, representations and computational models; distinguish imported assumptions from new evidence. Prioritize direct connections to public-key feasibility, not just one-wayness. Explore metacomplexity, proof complexity, computational-statistical gaps, noncommutative mathematics and other independently studied barriers; allow stronger evidence to change the portfolio.

Specify complete unconditional polynomial honest generation, full original any-witness verifier and bit complexity. Require distribution-preserving reductions with explicit witness maps. Seek a plausible route to public evaluation or generation under a fixed public key while the secret holder has a useful advantage. Analyze joint key/challenge distributions, correctness, auxiliary leakage and classical/quantum methods. Marginal hardness with no public key does not establish hardness in a public-key setting. Do not silently use advice, a hidden conditional sampler, an inefficient search step, an idealized source or a modified verifier. Field 15 remains mandatory and cannot be inferred from a missing literature match.

Begin with the [bounded CU–EC interface assessment](F0-goal-first-interface-assessment-2026-12-16.md). Preserve its actual-source theorems; use the stated evidence and reopening gate instead of routine refinements. Maintain a small evidence-ranked portfolio at [#208](https://github.com/StanleyLl0yd/morph-kem/issues/208). The most studied direction need not remain the highest priority.

## Non-negotiable execution and review

Preserve [AGENTS.md](../../AGENTS.md), all [15 MORPH-R0 fields](../97-morph-r0-cross-line-postmortem.md#11-re-entry-gate-for-any-new-morph-family), [stage registry](research-stage-registry.md), all-tape honest generation, complete original any-witness semantics, exact distribution and bit complexity, prior-art verification, mandatory Attack-First, classical and quantum screening, independent review, repository protections and all applicable admission gates. No premature source execution, samples, primitive implementation, production security claim or release. A paper-only feasibility assessment is not trapdoor/PKE/KEM approval. Model self-review is not external expert validation. Preserve all negative results; distinguish conjectures from theorems.

Recover current GitHub state and checkpoint; coordinate unique working IDs, preserve independent work, use coherent batches, verify current base and exact head, applicable CI, review and registry, signed main and independent postmerge checks. Avoid micro-PRs, repetitive analysis, unnecessary confirmation, speculative branches, redundant CI and administration without scientific value. Continue independent high-value research when blocked. Record actual limitations and decisions; never promise unexecuted background work. Handoff only before essential context is at risk.

**Unchanged safety status:** GLOBAL NO NOMINATION; Field 15 unmet; N1-59 last, N1-60 free; H-A/H-B/H-C and D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. No new candidate, stage allocation, experiment authorization, OWF/PQ hardness or KEM security claim follows from this policy.
