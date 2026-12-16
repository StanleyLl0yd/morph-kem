# Goal-first interface assessment: CU–EC and public-key-oriented metacomplexity

**2026-12-16; X-20261216-goal-interface-fcf8903e. Paper-only.** Review of [CU–EC](F0-joint-commutant-replanting.md) at integrated base `fcf8903e6a433a8490984d88b5e37691226293c6`. Bounded decision pass, not a new source, experiment, admission or proof of hardness. Original source and complete verifier unchanged.

## 1. Evidence and limits

| Criterion | Evidence and limitation |
| --- | --- |
| Mathematical independence | Native joint noncommutative source geometry; rank-one quadratic lift and mature equivalence unresolved. Field 15 not met. |
| Computational asymmetry | CV unconditional bounded finite generator and efficient complete verification; DH advice-based recovery; no full-input general inversion lower bound. |
| Average case | Actual-law isolation, restricted polynomial estimates and geometric results are source-specific, not unrestricted hardness. EC materially improves recovery upper bounds. |
| KEM feasibility | DH supplies a latent-frame recovery section, not public generation compatible with a fixed recipient key. No reusable public-key interface or joint-law security reduction. |
| Quantum scope | Classical source/verifier, generic quantum upper bounds and classical postprocessing of quantum outputs. No unrestricted quantum hardness. |
| Practicality | Polynomial-bit proofs and conservative asymptotics; no validated practical parameter set. |

No new seed algorithm, classifier or positive unrestricted hardness evidence was found. Improved repair is not stronger security evidence.

## 2. Positive actual-source property and public-key gap

Let the unchanged finite honest generator output its public observation P, planted sign sigma and internal rational commuting plant T. Choose a deterministic polynomial-bit rational approximation K of an eigenframe of T from its private generation tape, with DH's required accuracy. Existing simple-spectrum and root-isolation guarantees cover fallback. Let Y be the projectively canonical representative of sigma (first sign positive).

DH gives a single deterministic polynomial-time routine D(P,K) with complete original verification. On its simultaneous good event it recovers the planted projective witness; canonicalize its output. For the original unconditional joint law including exceptional tapes, write eta_d=o(1) for the failure bound:
```
Pr[D(P,K) != Y] <= eta_d.
```
For finite K, let q(k)=Pr[D(P,k) != Y | K=k]. Then E q(K)<=eta_d. Markov gives Pr[q(K)>sqrt(eta_d)]<=sqrt(eta_d) if eta_d>0; the zero case is immediate. Consequently for most keys under this analytical marginal, the conditional observation/label law has a compact accurate target evaluator: hardwire finite k into D. The polynomial bound follows from DH's rational bit algorithm and polynomial advice size. This is a positive *target-evaluator existence* property, not evidence that finding it is hard, a verified white-box-learning promise, or a new public sampler. No specific inverse-polynomial promise exponent or computational shallowness established.

The missing interface is public key-specific generation. Sampling Gen afresh does not sample the conditional law of (P,Y) given the recipient's K; generation of one latent frame with a witness is not generation of a fresh witness for another hidden frame. Averaging does not give a procedure to sample a rare conditional law. Revealing frame advice removes the intended advantage. Public relabeling of an existing instance has not supplied a fresh independently known witness. DH applies on its original joint law, not automatically under repeated frame reuse, extra public key data or related instances.

Elementary interface check: if Enc produces (ct,k) independently of KeyGen's output (pk,sk), an independent call to KeyGen yields sk' with exactly the same joint distribution with (ct,k) as sk. Thus Dec(sk',ct) matches k with the same average probability as honest decapsulation, for randomized Dec as well. If the real key has length l and correctness is 1-delta, equality to that independently computed result distinguishes the real key from an independent uniform l-bit key with gap at least 1-delta-2^(-l). This rejects only the key-independent encapsulation shortcut, not all potential CU mechanisms. Assume no shared setup secret and polynomial KeyGen/Dec. Standard elementary check, no novelty claim.

Reopen on a concrete public-key-specific generation interface with complete joint law (pk,sk,P,Y) and justified original-verifier correctness and security-transfer analysis, or qualitatively stronger independently grounded full-source asymmetry/equivalence evidence. No such interface established. Do not alter the original source to force one.

## 3. Literature selection: prefer public-key characterizations

Primary source abstracts/introduction and, for the last item, publisher HTML definition and Theorem 1:
- Liu and Pass, [On One-way Functions and Kolmogorov Complexity](https://arxiv.org/abs/2009.11514), Theorem 1.1: classical OWF existence is equivalent to mild average-case hardness of polynomial-time-bounded Kolmogorov complexity. Not itself PKE, CU hardness or quantum security.
- Ball, Liu, Mazor and Pass, [Kolmogorov Comes to Cryptomania](https://eccc.weizmann.ac.il/report/2024/055/), FOCS 2023 / 2024 report: an interactive time-bounded complexity promise characterizes classical key agreement. The precise promise and hardness, not ordinary compression or entropy, matter.
- Liu, Mazor and Pass, [On White-Box Learning and Public-Key Encryption](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITCS.2025.73), ITCS 2025, [HTML section 1.1, Theorem 1](https://drops.dagstuhl.de/storage/00lipics/lipics-vol325-itcs2025/html/LIPIcs.ITCS.2025.73/LIPIcs.ITCS.2025.73.html): a learner receives sampler code for noisy labelled examples; existence of a compact accurate target and computational shallowness of the sampler/target pair are part of the specified problem. Its classical worst-case hardness under that promise characterizes PKE; restricting sampler access to black-box learning instead connects to OWFs. General characterization, not independent evidence that a specific native family is hard. No quantum theorem transfer.

Use the last direction as a public-key design/verification compass, not a new assumption or a generic worst-case-to-average-case justification. Do not merely rename LWE or arbitrary circuit learning. Actual unconditional source, complete original verifier and Field 15 remain required.

## 4. Constructive shallow-pair screening criterion

The literature promise suggests an elementary sufficient *depth* check for future native key-indexed sampler/target pairs, not hardness evidence.

Let a deterministic polynomial-bit program at parameter lambda map a uniform m(lambda)-bit tape R to complete pair encoding Z=(sampler code, target circuit). Assume a specified fixed output encoding length n(lambda), a self-delimiting parameter description of O(log(lambda)) bits, and a time bound t(n) covering parameter decoding and Z computation. Assume at most 2^b tapes map to any one Z. All tapes count, including failures/fallback. For positive integer s with m-b-s>=0, fewer than 2^(m-b-s) strings have plain Kolmogorov complexity less than m-b-s; each output atom has probability at most 2^(b-m). Multiplication yields
```
Pr[K_plain(Z) < m-b-s] <= 2^(-s).
```
The fixed generator, parameter description and tape describe Z in m+O(log(lambda)) bits within t(n) for polynomially bounded tape length. Hence except with probability at most 2^(-s),
```
K_plain^t(Z)-K_plain(Z) <= b+s+O(log(lambda)).
```
Polynomial multiplicity and s=O(log(lambda)) give a logarithmic depth bound with polynomially small failure. Exact injectivity is not necessary. This does not certify the cited theorem's exact 2 log n constant, accurate-target promise, uniformity of arbitrary conditioned keys or absence of mature equivalents. Check actual time, encoding overhead and point-probability bound; merely padding with random bits does not establish hardness. No such multiplicity or exact promise asserted for CU.

**Next constructive proposition (F1 discovery):** find an independently motivated native key-indexed mathematical family for which a public finite sampler and accurate compact private evaluator can be specified from the same unconditional generator, with a justified shallow-pair or alternative public-key feasibility interface and an independent source-level asymmetry result. The public sampler's code, not just outputs, belongs to the adversarial view. Reject public linear sections and mature-learning relabelings early. If a family emerges, test full joint law, any-witness semantics, classical/quantum scope and prior art. A precise research target, not a claimed construction.

## 5. Evidence-ranked disposition

**PIVOT** from routine CU–EC deepening to independent public-key-oriented discovery. CU–EC becomes preserved analytical reserve/comparator, not rejected as universally easy. Its conditional evaluator and repair boundaries remain useful. Reopen on section 2's substantive proposition, not constant optimization, partial-observation bounds or failed attacks alone. White-box learning/metacomplexity is exploratory only; the cited theorem does not pass F1 or F2 for MORPH. CR–CT methodological comparator, H-A/H-B/H-C and D0 HOLD, planted-TI FROZEN, HEPMR BENCHMARK ONLY AP103 unchanged.

F1 OPEN; F2–F5 NOT PASSED; F6 NOT AUTHORIZED. Self-checked averaging, interface check and counting argument; no external expert review or novelty claim for elementary deductions. No new source or samples, code, experiments, canonical allocations, assumption nomination or security claim. N1-59 last, N1-60 free. Field 15 unmet. GLOBAL NO NOMINATION.
