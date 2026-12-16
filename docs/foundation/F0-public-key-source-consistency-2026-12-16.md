# Goal-First: exact public-key source consistency and independent-evidence intake

**2026-12-16; X-20261216-key-source-consistency-1fb27678; analytical only.** Follow the [Goal-First strategy](F0-goal-first-strategy-2026-12-16.md) and [bounded CU–EC assessment](F0-goal-first-interface-assessment-2026-12-16.md). F1 OPEN; GLOBAL NO NOMINATION. This is a feasibility/evidence screen, not a new native source, experiment authorization, cryptographic hardness claim or KEM specification.

## 1. Independent literature evidence: keep mathematical mechanisms and assumptions separate

The following sources were checked at the stated scope. Their positive results are external research, not a proof about a MORPH source.

| External direction | Supported result and boundary | Disposition |
| --- | --- | --- |
| [Hair–Sahai, Expanding Codes with Polynomial Stretch, v3 (2026-11-30)](https://arxiv.org/abs/2604.10479v3), abstract/version history | Unconditional randomized expanding-code construction with an efficient recognition property under substantial corruption. Conditional PKE results combine planted-hypergraph conjectures with noisy-XOR or Goldreich-type conjectures; low-degree evidence for the planting conjectures does not prove general hardness. The construction also gives an explicit warning against identifying expansion with pseudorandomness. | External constructive comparator; no revival of historical planted-CSP directions. |
| [Ghosal–Lou–Sahai, Beyond LWE and LPN, ePrint 2026/2113 (2026-09-19)](https://eprint.iacr.org/2026/2113), indexed abstract/metadata ([independent university dissertation abstract](https://escholarship.org/uc/item/5dg508xg)) | Conditional PKE and OT from a new noisy linear-algebra assumption; authors give a hardness reduction **from** LWE and motivate possible resistance even when mature assumptions can be solved. Their relative-hardness statements are qualified, not a proof of independence. Full paper was not accessible in this pass. | Noisy-linear-algebra comparator, not an independent MORPH mechanism. |
| [Lu–Poremba–Quek–Ramkumar, Quantum Stabilizer Decoding](https://arxiv.org/abs/2603.19110), retrieved abstract/introduction and comparative-hardness discussion; [ePrint metadata](https://opencryptology.org/2026/548) | Conditional classical cryptographic constructions based on a classically representable problem native to quantum error correction; evidence concerning LPN reductions has a specified scope, and the text explicitly distinguishes the noise regime used for the constructions from the regime where a hardness transfer is informative. | Strong external public-key feasibility comparator, not a MORPH candidate or routine reopening of stabilizer decoding. |
| [Bartusek–Shalit, On the Cryptographic Structure Required for Verifying Qubits (2026-06-04)](https://arxiv.org/abs/2606.05527), abstract | A non-commutation test with a quantum prover implies classical-communication key agreement in the authors' specified model. Classical communication does not imply classical honest computation. | Interdisciplinary design compass only. No transfer from quantum tests to CU's classical matrix commutator. |
| [Hu–Lu–Oliveira, Equivalence Between Coding and Complexity Lower Bounds, ICALP 2026](https://doi.org/10.4230/LIPIcs.ICALP.2026.110), HTML abstract and introduction | Distinguishes deterministic and probabilistic time-bounded coding notions and relates specified coding statements to complexity separations. Not an average-case hardness theorem for a native MORPH public-key source. | Metacomplexity background, not a new conjecture. |

Keep [Liu–Mazor–Pass, ITCS 2025](https://doi.org/10.4230/LIPIcs.ITCS.2025.73), particularly introduction and Sections 2–3, as a public-key-oriented characterization. The source explicitly gives the learner sampler code and distinguishes approximate target prediction from private circuit description recovery; the computational-shallowness condition cannot replace the actual hardness condition. Its discussion of storing generation randomness in an equivalent private circuit also means that the bounded-multiplicity depth observation of the previous MORPH assessment is not new general cryptographic evidence. No classical characterization is imported as a quantum theorem.

A reduction from a mature problem to a new one may support conditional hardness of the new problem. It does not show that solving the mature problem solves the new one, nor that the new problem remains hard after the mature problem becomes easy. Conversely a reduction from the new problem to a mature problem can expose dependence. Specify directions, distributions, parameter regimes, oracle access and loss, including the complete accepted-witness conversion. Absence of such a reduction is not separation evidence. None of the cited papers establishes Field 15 for MORPH.

## 2. Exact finite-law feasibility condition: what a private evaluator can certify

Consider a prospective *classical* public-key interface in the abstract. This is not a proposed algorithm. Let finite random variables (P,S) denote the jointly generated public and private keys. Let B be an independent fair bit, and X a fresh public observation drawn by a fixed public sampler whose distribution depends only on P and B. All source tapes are included. Write M_{p,b} for the conditional law of X and

    v(p) = TV(M_{p,0}, M_{p,1}).

Any private evaluator D(S,P,X), possibly randomized, has average error e. Then

    e >= (1 - E_P v(P))/2.

Indeed, conditional on P=p, S is independent of (X,B), by the specified public-generation interface. The conditional posterior of B given P=p,X=x,S=s equals that given P=p,X=x whenever these events have positive probability. The best statistical decision therefore has conditional error (1/2) sum_x min(M_{p,0}(x), M_{p,1}(x)) = (1-v(p))/2. Averaging proves the bound, irrespective of private evaluator complexity. In particular, for any gamma>0,

    Pr_P[v(P) <= 1-gamma] <= 2e/gamma.

This last inequality follows by Markov on 1-v(P). It quantifies why strong correctness must hold over the full key law rather than a hand-selected subclass.

The same calculation gives the exact equality

    TV(Law(P,X | B=0), Law(P,X | B=1)) = E_P v(P).

Both sides include the public key. Forgetting the public key can strictly reduce statistical distance, so marginal matching of X alone does not certify anything about the relevant joint view. The result also applies to a quantum computation whose input key and observation are classical: its binary output is a randomized decision kernel, and the posterior calculation remains valid.

**Positive criterion, not a hardness theorem:** a compact accurate private evaluator implies statistical separation of the two complete key-conditioned public laws. The computational goal is an independently motivated reason why the relevant public computation is nevertheless difficult, and a justified reduction covering the actual public sampler and all public auxiliary data. Statistical separation or private correctness alone does not supply that reason. No new cryptographic construction follows from this elementary finite Bayes identity.

For a proposed any-witness relation, these binary labels must be separately linked to the **full original** accepted fibre. Correct sampled-label prediction is not automatically original-witness search; an accepted witness could have a different label or no well-defined label at all. The older [paired-certificate source](F0-certificate-pair-source-design.md) explicitly handles that ambiguity. Do not silently strengthen its verifier or condition the generator on unambiguous samples. The present result concerns the public-key interface, not a change to any existing MORPH relation.

## 3. Source-transfer check for key reuse

One of the missing obligations in the CU–EC assessment is a joint law compatible with fixed recipient keys. The following finite probability calculation makes the required evidence precise.

Let K denote the complete key record (public encoding, private data, and any relevant fixed source metadata). Compare two finite laws A and I, with key marginals mu and nu and conditional independent fresh observation kernels L_k and H_k, respectively, including labels and verifier-relevant source variables. Define

    d = TV(mu,nu)
    t = TV(mu(k)L_k(x), nu(k)H_k(x)).

The joint law with m fresh observations at the same key has distance t_m. For m>=1,

    t_m <= min(1, m t + (m-1)d).
    In particular, if mu=nu, then t_m <= min(1, m t).

Proof: by the triangle inequality and equality for common-marginal joint laws,

    E_mu TV(L_k,H_k)
      = TV(mu L,mu H)
      <= t+d.

Using the triangle inequality, replace just the final real conditional kernel L_k by H_k at cost E_mu TV(L_k,H_k). The remaining comparison applies the *same* H_k extension kernel to the (m-1)-observation joint laws, hence costs at most t_{m-1} by data processing. Starting with t_1=t gives the stated recurrence and bound. Conditional kernels off their marginal supports can be defined arbitrarily; the inequality still holds. Every probability uses the actual finite distribution, with no division by the mass of a particular rare key.

This is a distributional correctness/evidence transfer rule, not a reduction establishing computational indistinguishability, chosen-ciphertext security, or resistance to arbitrary adaptive related-key experiments. It transfers bounded success events on the whole key/observation law (including those produced by quantum algorithms receiving classical inputs), provided the corresponding experiment is indeed a common postprocessing kernel. A proof for ideal continuous arrays cannot be substituted for a comparison of the actual finite joint law. A marginal comparison of observations omitting the key or labels does not imply the hypothesis. For polynomial m, a negligible one-shot error in the *complete joint law* is sufficient for negligible error in this conditional-iid experiment. Do not assume fresh observations are conditionally independent unless established.

## 4. Decision and next research obligation

The comparator intake yields no newly established independent native MORPH family. It does identify what must be transferred from a mathematical source: not just asymmetry in an inversion problem, but a public-key-compatible distribution and the precise hardness claim. The two elementary source-consistency statements above are reusable mathematical checks, not novel hardness results or reasons to promote a direction.

**DEEPEN (bounded discovery):** public-key-oriented metacomplexity and independently motivated native mathematical mechanisms, only when a specific prospective family has a complete finite public sampler, a compact private evaluator or alternative explicit agreement interface, and a concrete externally grounded computational-asymmetry proposition. Next substantive batch should supply an actual native family satisfying those requirements or justify redirection. Do not iterate generic probability lemmas, coding constants or literature summaries. No existing direction earns ADVANCE by these checks.

**Reserve unchanged:** CU–EC, CR–CT methodological comparator, H-A/H-B/H-C and D0 HOLD, planted-TI FROZEN, HEPMR BENCHMARK ONLY through AP103. Quantum stabilizer decoding, noisy linear algebra and expanding-code constructions are external comparators, not new independent MORPH assumptions. ToNC is a quantum-honest model compass, not a classical implementation route. No external expert approval. The calculations in Sections 2–3 are mathematical self-checks under explicitly stated hypotheses. No source execution, implementation, experiment, canonical allocation or security claim. F1 OPEN; F2–F5 NOT PASSED; F6 NOT AUTHORIZED. Field 15 unmet; N1-59 last, N1-60 free; adaptive 40/40/10/10/0. GLOBAL NO NOMINATION.
