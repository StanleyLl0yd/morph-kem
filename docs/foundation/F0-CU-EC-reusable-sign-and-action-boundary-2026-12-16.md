# CU–EC: reusable-sign and public orbit-action boundaries

**2026-12-16; X-20261216-reusable-sign-action-f81bf5db. Paper-only Goal-First reassessment.** Base `f81bf5db3a510719cf77e9a20d04400807603d0d`. Preserve the [original CU–CV source and verifier, DE–DG and EA–EC](F0-joint-commutant-replanting.md), [reusable-frame theorem](F0-CU-EC-reusable-frame-boundary-2026-12-16.md) and [joint-law transfer](F0-public-key-source-consistency-2026-12-16.md). The previous theorem leaves open a natural alternative: keep the secret coefficient signs but use fresh independent plants and frames. This note resolves that particular alternative and a separate exact public-action interface. No new sampler, source execution, experiments, implementation, admission, or hardness claim.

## 1. Original conditional law with a reusable projective sign

Write N=d^2 and let sigma be the original uniform sign vector. Consider a hypothetical finite key record K derived only from sigma and independent key-generation randomness, which fixes the projective sign {sigma,-sigma}. It contains any proposed public key. Conditional on K and the sampled representative, generate fresh independent original plant and background tapes on each observation, with the same complete CV compiler and rounding. If the representative is randomized anew, it must belong to the same projective sign class; every observation must have the corresponding original conditional marginal. More generally the results apply to any K whose conditional observation kernel is exactly such a mixture and whose projective-sign marginal is the original one. All auxiliary observations are conditionally iid given K. No conditioning on favorable frames, signs, tapes or successful generator runs.

Call this observation kernel L_k. This is a precisely delimited proposed reuse interface, not an available public generator. An adversary receives complete public arrays, not the plant, sign or generator tapes. The recipient-specific advantage would have to persist even given polynomially many observations produced under its public key.

## 2. The existing degree-four statistic has a nonzero uniform conditional parity signal

Reuse the rational polynomial f_ij(P), i!=j, already constructed in DG; it requires neither the frame nor enumeration of signs. In DE–DF notation,

    mu_d = B_({i,j},4)(P*,Q*)^2
         = (J_d/4)(12N-16)/N^4
         = (9/2+o(1)) d^(-4).

Here J_d=(3/2)d(d-1)(d+2)^2/((d+1)(d+6)); P* is the ideal planted observation law and Q* the ideal independent null. DG gives the exact identities E_P* [sigma_i sigma_j f_ij(P)]=mu_d and E_Q* f_ij^2=mu_d. These are earlier results, not a new single-observation recovery algorithm.

The signal is **conditional**, not merely an average correlation that could be concentrated on a few secrets. Let a be a sign mask and a.P multiply both arrays' ith matrices by a_i. In the ideal source the conditional law for a*sigma is the image under a.P of that for sigma, by the coefficient projection and GOE sign symmetry. DG's uniform sign average, or its degree-four parity extraction, gives

    f_ij(a.P)=a_i a_j f_ij(P).

Indeed reindex its uniform summation variable x by a*x. Thus conditional means of sigma_i sigma_j f_ij are identical for all sigma, and conditional second moments of f_ij are identical for all sigma. Consequently

    E_P* [f_ij | sigma] = sigma_i sigma_j mu_d,
    E_P* [f_ij^2 | sigma] = E_P* f_ij^2 = (1+o(1)) mu_d.

The last equality is DG's fixed-degree planted/null norm comparison (DF). The same argument holds for a mixture of the two projective representatives.

**Finite-law transfer of conditional moments.** This does not assume exact sign symmetry of the rounded finite law. In CV the plant and background coupling is uniform for every fixed sigma: the corresponding ideal tapes are independent of the sign; the raw projection and rounding error bounds hold simultaneously for all signs. On the coupling's good event all entries are polynomially bounded and their differences are exponentially small. DG's explicit formula for f_ij is a fixed-degree rational polynomial with polynomially bounded coefficient absolute sum: the sphere pairing denominators have fixed order, all dimension factors and trace expansions are polynomial, and parity extraction sums only polynomially many terms. The same is true of f_ij^2. Hence the differences of their evaluations on the coupled good event are exponentially small, uniformly in i,j,sigma. On the exceptional event the actual finite values are polynomially bounded; the ideal evaluations have polynomially bounded second moments by fixed-degree Gaussian moments, the GOE marginal arrays and Cauchy–Schwarz. The exceptional contribution is exponentially small. This uses the unchanged actual law, including fallback, rather than applying an unconditional TV estimate to an exponentially rare sign event.

It follows for all sigma, uniformly,

    |E_Pd [f_ij | sigma]-sigma_i sigma_j mu_d| <= exp(-Omega(d)),
    E_Pd [f_ij^2 | sigma] = (1+o(1)) mu_d.

These also hold for the conditional kernels specified in Section 1, as their extra key randomness carries no information about fresh plant or background tapes. In particular, for sufficiently large d the conditional mean has the correct sign and magnitude >=mu_d/2, and conditional variance is <=2mu_d.

## 3. Polynomial-observation projective recovery, including all finite honest tapes

For i=2,...,N evaluate f_1i on each complete auxiliary observation. Form independent blocks of M=ceil(1024 d^4) observations and take the sign of each block average. With a deterministic tie rule, Chebyshev gives conditional block sign error at most

    2mu_d / (M (mu_d/2)^2) = 8/(M mu_d) < 1/8

for all sufficiently large d. Use an odd number of blocks at least 32 log_2 d and take the majority sign for each i. Conditional independence across blocks and a bounded-variable Hoeffding bound give error at most exp(-2(3/8)^2 times the block count) per coordinate. A union bound over the N-1 coordinates gives simultaneous correct projective recovery with probability 1-o(1), uniformly in the key. The observations may be shared across coordinates: no assumption of independent coordinate errors is used. Set the first sign to +1.

All operations are rational polynomial-bit evaluations, additions, comparisons and fixed-count loops. The observation count m=O(d^4 log d) is polynomial; the explicit conservative constants are asymptotic, not a practical attack estimate. No exact-real oracle or hidden labels are used. The proof supplies an all-input bounded polynomial computation (malformed inputs can be rejected); the claimed success is asymptotic on the specified source.

For any genuine honest target with the same projective sign, the returned vector is an accepted witness whenever the recovery succeeds, by CV's all-tape correctness; verify it using the FULL original verifier. No uniqueness assumption about the target is needed. If a hypothetical public sampler with conditional kernel H_k approximates L_k in full key/observation TV tau_d under the original key marginal, [source consistency](F0-public-key-source-consistency-2026-12-16.md) transfers the m auxiliary observations at cost at most m tau_d. With an independently generated genuine target given K, the same common extension kernel preserves this bound. If that target is also replaced using H, add tau_d. Negligible joint-law error suffices. No claim for a marginal-only approximation, computational indistinguishability in place of TV, other conditional dependencies or different source laws.

**Conclusion:** faithfully generating polynomially many original conditional observations under a fixed projective sign but independently fresh frames does not preserve the intended secret-dependent inversion advantage, even when all auxiliary sample labels are hidden. This differs from the reusable-frame theorem: there the sign may change freely; here the frame changes freely. Neither theorem attacks a standalone CU instance with both secrets fresh. The general method of separating multi-sample from one-sample statistical regimes is established; compare [Ding et al., SQ Lower Bounds for Random Sparse Planted Vector Problem, ALT 2023](https://proceedings.mlr.press/v201/ding23a.html) and [Mao–Wein, Optimal Spectral Recovery of a Planted Vector in a Subspace](https://arxiv.org/abs/2105.15081), abstracts inspected. These are distinct distributions, not theorem transfers or independence evidence.

## 4. Public orbit transport: exact signed coefficient permutations and simultaneous orthogonal conjugation

Another natural alternative changes both signs and frame using a secret action on a publicly available base observation. Consider an exact action transcript

    A'_i = a_i R A_{pi(i)} R^t,
    B'_i = a_i R B_{pi(i)} R^t,

where pi is a permutation, a_i are signs and R is a real orthogonal matrix. Both public arrays must satisfy the existing rational format for the original verifier to apply. There is no assertion that an arbitrary real conjugation preserves that format, and no new source defined here.

**Coefficient transport is publicly identifiable.** In the ideal source, even conditional on any sigma, the A_i are independent GOE matrices, so tr(A_i) are independent N(0,2) variables. The absolute values have bounded densities on the nonnegative half-line. For h=d^-8 the chance that any absolute trace is smaller than 4h, or any two absolute traces differ by less than 4h, is O(N h+N^2 h)=o(1). CV's coupling transfers the event to the actual rounded base: all trace perturbations are exponentially small. Therefore with probability 1-o(1) the base absolute traces are nonzero and pairwise separated by at least 2h. The exact action preserves each trace up to its coefficient sign; matching the absolute traces identifies pi, and their relative signs identify a_i. This uses one complete public base/target pair, not extra repeated samples or the hidden signs. The same matching works with an entry approximation giving each transformed trace additive error <h/2. No exact fibre transport is claimed for arbitrary rounded outputs.

**The exact spatial action is publicly identifiable on the symmetric space.** On the ideal source the first p=d(d+1)/2 A_i span the real symmetric matrix space almost surely. Their whitened coordinate matrix is square standard Gaussian. Conditioning on the other columns, the distance of each column to their span is bounded below by d^-8 with failure O(p d^-8), using its projection on a chosen unit normal; the inverse-column/row distance argument of DH gives an inverse-polynomial least singular value. CV perturbation and the known coordinate scalings transfer full rank to the actual finite base with probability 1-o(1). After coefficient matching, the corresponding images a_i A'_i of A_{pi(i)} specify the entire linear operator X -> R X R^t on the symmetric space. Compute it by exact rational linear equations using any public spanning basis. The operator has a polynomial-bit representation by determinant bounds on the rational input. Even if R itself has irrational entries, its induced action is available exactly. The residual ambiguity R versus -R does not change the action.

On the exact action interface with both observations validly encoded, the original verifier has the exact witness bijection x'_i=a_i x_{pi(i)}: the two normalized sums are conjugated by R, so every norm, spread, spectral gap and commutator guard is preserved. This shows that the *action itself* is not an independent hard inversion mechanism on the actual public base/target transcript; it does not give a public algorithm to find an accepted witness when neither transcript's witness is known, or exclude other non-orbit public-key interfaces. If rounded approximations are used, the trace matching lemma alone is established, not an exact verifier equivalence or a general approximate spatial recovery claim. The general issue of low-dimensional public linear representations in group-action cryptography is known; see [Representations of group actions and their applications in cryptography, Finite Fields and Their Applications 2024](https://doi.org/10.1016/j.ffa.2024.102476), abstract inspected. The above is a source-specific elementary transport check, not an imported group-action theorem.

## 5. External discovery boundary and decision

A newly submitted work, [Morimae, Quantum Public-Key Encryption and Oblivious State Preparation from One-Way Group Actions, arXiv:2612.21408v1, 2026-12-14](https://arxiv.org/abs/2612.21408), abstract verified on 2026-12-16, gives conditional quantum PKE with classical keys but quantum ciphertexts from one-way group actions. It does not establish classical ciphertext KEM from a general one-way function or new CU hardness. The group-action premise and quantum honest interface cannot be silently imported. [Duong–Qiao–Zhang, Diffie–Hellman Key Exchange from Commutativity to Group Laws, ITCS 2026](https://doi.org/10.4230/LIPIcs.ITCS.2026.52), HTML introduction and abstract/context, is an established conditional group-action comparator; do not infer a one-way action from CU's standalone commutator search. No new native independently grounded source was identified by this intake.

**FREEZE** the specified reusable-sign conditional-iid pathway and exact signed-permutation/conjugation action as a prospective hidden-action mechanism. Together with the previous reusable-frame theorem this excludes the natural faithful fixed-frame or fixed-sign reuse alternatives, and gives an explicit boundary for exact orbit transports; it is not a general impossibility theorem for all protocols. CU–EC remains preserved analytical reserve as a standalone inversion relation, not a universally rejected problem. Its actual-source conditional recovery and restricted-model results remain valid within their scopes. A new interface must not be publicly reducible to these tested ones and must justify its own joint law and complete any-witness security. Do not repeat routine reuse refinements. Under Goal-First, return investment to independent mechanism discovery unless a substantively new CU interface or stronger full-source asymmetry evidence emerges.

Analytical self-review: conditional sign equivariance proved only for ideal law; finite conditional moment transfer uses uniform fixed-sign coupling and polynomial boundedness, not rare-key TV conditioning; block error and union bound do not require independent coordinates; honest targets use the all-tape complete verifier; trace matching uses ideal one-family marginal and the actual coupling; exact action is restricted to valid public encodings. No external expert validation, practical attack estimate, single-instance polynomial inversion theorem, independent hardness evidence, new candidate, code, samples, experiments or canonical allocation. F1 OPEN; F2–F5 NOT PASSED; F6 NOT AUTHORIZED; Field 15 unmet. N1-59 last, N1-60 free. CR–CT comparator; H-A/B/C,D0 HOLD, planted-TI FROZEN, HEPMR BENCHMARK ONLY AP103. GLOBAL NO NOMINATION.
