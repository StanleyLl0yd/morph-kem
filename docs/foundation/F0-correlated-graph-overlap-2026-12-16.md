# Correlated graph overlap: full-input low-degree any-witness bound and key reuse

**2026-12-16; X-20261216-correlated-overlap-ad6f38e8. Paper-only F1 screening.** Base `ad6f38e8ab583b49acdf680c32072efe1cd26408`. This is an analytical specification for a known statistical problem, not a candidate assumption, source execution, experiment, OWF/PQ claim or KEM implementation. Goal-First, 40/40/10/10/0. Seek source-level evidence stronger than bounded coordinate indistinguishability without importing a lattice, code or local-PRG assumption.

## 1. External basis and exact scope

Ding, Du and Li, [Low-Degree Hardness of Detection for Correlated Erdos-Renyi Graphs](https://arxiv.org/abs/2311.15931), Annals of Statistics 2025, retrieved preprint Definition 1.1, Definition 1.7 and Theorem 1.9: below the Otter tree-counting threshold, in their sparse regime, a distribution P' at total variation o(1) from the correlated observation law P has bounded degree-D likelihood projection norm under independent graph law Q. Specifically E_P' f <= C sqrt(E_Q f^2) for every real polynomial f in both complete adjacency arrays of degree <=D, for log D=o(min(log n/log(nq),sqrt(log n))), 1<=nq<=n^{o(1)}, and rho^2<alpha-epsilon, alpha approximately 0.338. This is the published restricted-model result, not a runtime theorem. The paper's truncation is an analytical device, never an honest-generator conditioning requirement.

Li, [Algorithmic Contiguity from Low-Degree Conjecture and Applications in Correlated Random Graphs](https://doi.org/10.4230/LIPIcs.APPROX-RANDOM.2025.30), publisher HTML Definitions 2 and 10, Theorem 11, Conjectures 9 and 12: conditional one-sided detection/partial recovery framework. The distinction between recovering the latent permutation and producing any sufficiently overlapping permutation is essential here. Do not infer unrestricted time hardness from low-degree bounds: [Buhai et al., 2025](https://arxiv.org/abs/2505.17360) and [Mao, v2, 2026-10-28](https://arxiv.org/abs/2607.20318) give counterexamples to general low-degree conjectures. Mao's abstract specifically exhibits low-degree indistinguishability with an efficient rank test under noise. These do not themselves give a correlated sparse graph attack; they rule out using a generic low-degree-to-time implication as established fact. Any runtime conjecture below is explicitly model-specific and unproved.

Positive graph-alignment algorithm literature includes [Mao, Wu, Xu and Yu, Counting Chandeliers](https://arxiv.org/abs/2209.12313) and [Barak et al., NeurIPS 2019](https://proceedings.neurips.cc/paper_files/paper/2019/hash/aba22f748b1a6dff75bda4fd1ee9fe07-Abstract.html); abstracts inspected, do not extrapolate their parameter regimes or infer that all alignment is hard. Li's introduction describes the sparse-regime threshold. Graph alignment is established mathematical prior art (quadratic assignment with correlated random inputs), not a novel problem or proof of cryptographic independence. Initial search found generic graph encryption, GI proofs and graph matching literature, not a verified distinct KEM pathway; this is not Field-15 clearance. The recent [Ghosal–Hair–Jain–Sahai planted-clique PKE](https://arxiv.org/abs/2611.11701) abstract uses a second noisy k-LIN assumption and stronger planted-clique hardness; its full HTML was inaccessible in this pass. No transfer to this graph law is claimed.

## 2. Finite honest source, full verifier and matched null

Let n be a power of two, at least 1024, selected by rounding the unary security parameter up (within a constant factor for large inputs); L=log2 n, N=n(n-1)/2, q=L^2/n, p=2q, s=1/2, threshold T=nL. All probabilities are dyadic and legal for these n. Sample a parent G on n labeled vertices with independent Bernoulli(p) edges, independently retain each edge in A and B0 with probability s, and choose an independent uniform vertex permutation pi in the ideal law. Set B=pi(B0). P=(A,B) consists of both labeled binary adjacency arrays. The ideal public law is P_id and its matched null Q is two independent G(n,q) graphs, with exact finite dyadic sampling. Each retained edge marginal is q and the aligned edge correlation is rho=(s-q)/(1-q). In particular rho<1/2 and rho^2<0.25<alpha.

For a permutation sigma define S(P,sigma)=sum_{i<j} A_ij B_{sigma(i),sigma(j)}. Verify(P,sigma) checks the complete input encoding, a canonical n-entry bijection and S>=T. All such permutations count as successful witnesses, including those unrelated to pi. No need to recover the parent, retention tapes or exact planted mapping.

Actual finite source: Bernoulli draws are exact fixed L-bit integer comparisons (one bit for s). Choose pi by partial Fisher-Yates with at most L^2 bounded rejection attempts per draw, using the first legal choice on failure; allocate padded slots. The total coupling error with ideal uniform pi is <=n 2^(-L^2). If S(P,pi)<T, replace A by the fixed graph consisting of the first T lexicographic edges and B by pi(A), preserving pi. T<=N. This yields a valid accepted witness on every tape; no rejection loop, favorable-key filtering or promise oracle. Ideal overlap is Bin(N,q/2), mean (n-1)L^2/4; by the elementary lower-tail Chernoff bound the fallback probability is exp(-Omega(n L^2)) for all sufficiently large n, uniformly for any fixed pi. Denote actual public law P_fin. Then

    TV(P_fin,P_id) <= n 2^(-L^2)+exp(-Omega(n L^2)) = negligible in n.

Time, tape length, public length (2N bits), witness length (O(nL) bits), verifier and threshold computations are polynomial. No implementation or sampling is authorized by this description.

## 3. Uniform control has no comparable witness, even allowing adaptive choice

Under Q, for every fixed sigma, S is Bin(N,q^2), mean O(L^4). For k=2n, the binomial tail is bounded by (eNq^2/k)^k for all sufficiently large n. Union over at most n!<=n^n permutations:

    Q[max_sigma S >= 2n] <= n^n (eNq^2/(2n))^(2n)
                            = exp(-n log n+O(n log log n)).

Thus except with exponentially small probability, ALL permutations have overlap <2n, whereas the actual generator always has an accepted witness of overlap >=nL. This is a full-fibre statistical separation, not evidence by itself of computational difficulty or uniqueness.

## 4. Unconditional full-input low-degree bound on any-witness success

Choose D=floor(exp((ln n)^(1/4))). This satisfies the hypotheses of DDL Theorem 1.9 with a fixed positive epsilon smaller than alpha-1/4. Let P' be the auxiliary measure provided by that theorem, TV(P',P_id)=o(1). There is a uniform constant C such that for every degree-<=D polynomial f in the 2N adjacency bits, E_P' f <= C sqrt(E_Q f^2).

Consider any output procedure A, with full-input access allowed, whose probabilities

    w_{ij,ab}(P)=Pr[A(P) outputs a valid permutation sigma with
                       sigma(i)=a, sigma(j)=b]

are real polynomials in those bits of degree <=D-2, for i<j and a!=b. The procedure may output an invalid string, treated as failure with zero score. No running-time or coefficient restriction is assumed for this class; it is a restriction on pair-event probabilities, NOT on all algorithms which happen to use polynomial arithmetic. In particular it includes deterministic permutation-valued estimators with degree-<=floor((D-2)/2) output indicators (valid on every input), and bounded-query procedures described below.

Define the expected normalized score

    f(P)= (1/T) sum_{i<j} sum_{a!=b} A_ij B_ab w_{ij,ab}(P).

This is a polynomial of degree <=D. It is nonnegative on the entire Boolean domain and equals the expected overlap divided by T for valid outputs, with zero for invalid outputs. Consequently, pointwise, f(P)>=Pr[Verify(P,A(P))=1]. This does not replace the complete verifier by a relaxed success definition. On Q's good event f<=2/L; always f<=N/T. Hence

    E_Q f^2 <= 4/L^2+(N/T)^2 exp(-n log n+O(n log log n)).
    Pr_P_fin[Verify(P,A(P))=1]
       <= E_P' f + TV(P_fin,P')
       <= O(1/L)+o(1) = o(1).

For the TV step transfer the BOUNDED success probability, not the possibly growing score f. No quantitative negligible bound on TV(P',P_id) is assumed. This is an unconditional reduction from the published low-degree moment bound to the complete any-witness event on the actual finite honest source, using the overlap gap. It does not depend on agreement with pi or on exact recovery of pi. The result is a scoped mathematical consequence of existing statistical lower bounds, not an independent cryptographic hardness theorem.

Quantum scope: in a coherent bit-query model over the two adjacency arrays, every output-event probability of a Q_query-query algorithm is a polynomial of degree <=2Q_query (standard polynomial method, [Beals et al.](https://arxiv.org/abs/quant-ph/9802049); square the amplitudes and sum over the relevant outcomes). Thus the same conclusion applies if 2Q_query+2<=D. This includes arbitrary postprocessing of query results and malformed-output events, but D=n^{o(1)} is far below full input length. It neither bounds arbitrary full-input quantum circuits nor transfers a classical low-degree conjecture to QPT. No empirical resource or post-quantum security estimate.

## 5. Conditional unrestricted classical bridge, not a theorem of hardness

State a model-specific assumption explicitly: for the particular P_id,Q above, any classical probabilistic polynomial-time test with Q-acceptance o(1) has P_id-acceptance o(1). This is the one-sided algorithmic contiguity property studied by Li, not the generic low-degree conjecture as an established fact. An arbitrary classical inverter with nonvanishing honest success would yield the test running it and the original verifier; by Section 3 the null acceptance is negligible and finite/ideal TV preserves the bounded acceptance event. Hence this assumption would imply o(1) any-witness success on P_fin for all classical PPT algorithms. No negligible success, cryptographic assumption admission, hardness amplification or quantum analogue is proved here. The 2025/2026 counterexamples cited in Section 1 prevent automatically declaring this runtime property from the low-degree theorem. The relevant next evidence would be a model-specific unconditional stronger lower bound or independently defensible reduction, not another generic low-degree heuristic.

## 6. Private evaluation and explicit reusable-alignment boundary

Knowing pi gives an O(n^2)-time evaluator S(P,pi)>=T, correct on all honest tapes and accepting the independent null with negligible probability for any fixed pi. This is a concrete secret-dependent classifier, but the honest generator requires pi to produce an aligned pair. It is NOT public encryption or a trapdoor for independently generated observations.

Test the natural hypothetical interface: a finite key K contains a public key and fixes one pi; fresh parent and thinning tapes are independent of K, and observations are conditionally iid from the actual fixed-pi law (including fallback). Any public sampler of that law, or negligibly close in full key/one-observation TV, destroys the intended secret advantage.

In the ideal fixed-pi law, put c=q(1/2-q)>0. The two aligned edge indicators have covariance c; unmatched edge pairs are independent. For degree sums X_i=deg_A(i), Y_j=deg_B(j), both means equal (n-1)q. For j=pi(i), n-1 edge pairs contribute; for j!=pi(i), only the edge connecting i and pi^{-1}(j) contributes. Therefore

    E[(X_i-(n-1)q)(Y_j-(n-1)q) | pi]
       = (n-1)c   if j=pi(i),
         c         otherwise.

The gap (n-2)c grows as L^2/2. Each score has absolute value <=n^2. The finite fallback alters its expectation by at most 2n^2 exp(-Omega(nL^2)), uniformly over pi; conditional fixed-pi fresh edge sampling is exact. Given n^6 independent observations, Hoeffding and a union bound over n^2 pairs estimate all conditional means to additive 1 with failure o(1), uniformly in pi. For sufficiently large n every row's unique maximizer is pi(i). Recover the bijection, reject inconsistent results, and apply the complete verifier on an independently sampled honest target under the same key. Polynomial sample count and rational bit complexity, asymptotic bound only. No witness labels needed.

Replacing each auxiliary observation with the public sampler under common key marginal changes the joint law by at most m*tau for m observations and full key/one-observation TV tau, by conditional-iid product coupling ([source consistency](F0-public-key-source-consistency-2026-12-16.md)). Negligible tau suffices. The honest target marginal stays unchanged. Thus a faithful publicly samplable fixed-alignment source cannot provide the intended inversion asymmetry. This is NOT a single-observation alignment attack or impossibility for a different interface. The proof also applies to a quantum-capable adversary since the recovery algorithm is classical.

## 7. Disposition and next constructive target

**DEEPEN bounded F1 investigation, FREEZE fixed-alignment reuse.** Positive evidence now covers the entire honest distribution and a genuine any-witness relation in a full-input restricted estimator class, backed by independent literature; it is not solely a low-query t-wise independence construction. The current exact source has NO justified reusable public-key interface. F1 remains open; F2 and F3 not passed. Do not treat graph representation or lack of a lattice formula as independence from mature assumptions. Quadratic assignment, graph isomorphism/noisy alignment, graph spectral and tree-count signatures, permutation synchronization, semidefinite/linear relaxations, seedless graph matching, graph-specific branching and quantum search remain attack classes. Exhaustive permutation enumeration is a public upper bound. The sparse adjacency encoding is polynomial but no practical parameter set, memory/time target or KEM correctness/security proof established.

The bounded constructive next question is whether a public, *challenge-dependent* coupled perturbation of the two base graphs, with sender-known fresh correspondence and secret base alignment as private advice, gives an efficient receiver operation with a defensible joint-law security reduction. Require a concrete private advantage, not merely the ability to sample fresh marginally correlated graphs; reject if public joint matching of the layers supplies the same operation. A public rerandomization preserving a fixed hidden alignment is closed by Section 6 when it matches that conditional law. A different law must have its own full-source proof, not inherit Section 4's evidence. If no such nonreducible interface or stronger independent full-input evidence is found in the bounded next pass, PIVOT rather than tune graph density, thresholds or sample counts. Do not reopen earlier CU–EC or perfect-group paths. No new numbered stage.

Analytical self-check: dyadic source, caps and fallback preserve validity; overlap binomial under each fixed null permutation and union over every witness; DDL parameter range and auxiliary TV handled by bounded event transfer; pair-output polynomial degree and invalid outputs; quantum oracle scope; uniform conditional degree covariance with exactly one mismatched shared edge; finite perturbation and full-key repeated-observation transfer. External theorem statements checked in retrieved primary text, not independently re-proved. No independent expert review or formal proof assistant verification. Field 15 unmet; F1 OPEN; F2–F5 NOT PASSED; F6 NOT AUTHORIZED. N1-59 last, N1-60 free. H-A/B/C and D0 HOLD; CU–EC reserve; planted-TI FROZEN; HEPMR BENCHMARK ONLY AP103. **GLOBAL NO NOMINATION.**
