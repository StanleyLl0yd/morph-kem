# CU–EC: reusable-frame public-generation boundary

**2026-12-16; X-20261216-reusable-frame-65da4d83. Paper-only.** Owner-requested decisive reassessment under Goal-First. Use the unchanged actual finite CU–EC relation and generator of [CU–CV and DH](F0-joint-commutant-replanting.md), integrated base `65da4d83aa0a1bf25b311bfb8b5db4fed60d451c`. No new sampler, sample execution, code, candidate, canonical allocation or security claim. This resolves a specific natural F3 interface, not the single-instance hardness question or every possible route to a KEM.

## 1. Exact scope of the reusable-key interface

Use the private plant T,U of CV, with simple spectra and common frame O on every tape. Let K be a finite key record derived only from the plant-generation tapes and independent auxiliary key-generation randomness, before the independent sign and background tapes. Require that all plants conditional on each positive-probability K=k have the same unordered eigenframe O(k), up to column signs and permutations. K may fix the whole plant or allow different spectra with the same frame. Include any proposed public key pk as a component of K. No conditioning on favorable keys or modification of the plant marginal is permitted.

Let L_k be the conditional law of the original *rounded* public observation P=(A_i,B_i) given K=k, with fresh independent sign and background tapes. Consider a hypothetical public sampler, with input pk only, whose output kernel H_k depends on k through pk and approximates L_k in the full joint law. The sampler need not disclose a witness, and its internal coins need not give a witness. Independent calls use fresh randomness. This is a precise necessary test for a **source-preserving, reusable common-frame** pathway, not an assertion that such a public sampler exists. It excludes keys depending on background/sign tapes, different-frame protocols and unproved transports to this law.

## 2. Witness-disclosing sampler: immediate obstruction

DH already proves that a full accepted witness for an honest observation recovers its latent frame to the requisite rational precision except CV's exponentially small alternative-witness probability. DH also provides a high-probability source event on which *every* sufficiently accurate rational approximation of that frame allows original-witness recovery. Therefore an independently generated same-frame honest observation with its planted witness is enough to destroy the proposed recipient-specific frame advantage on another honest observation. The union bound suffices; no independence between frame recovery quality and target good event is necessary. Approximate joint source matching transfers the event with its TV error. This is a direct application of DH, not a new general trapdoor impossibility theorem.

The more consequential question is whether hiding all witness labels during public generation prevents the same failure. It does not for the conditional-iid interface of Section 1.

## 3. Unlabelled same-frame observations contain a common diagonal-algebra moment

For a real symmetric matrix C define the linear self-adjoint positive semidefinite operator D_C on the space of **all** real d-by-d matrices, with Frobenius metric, by D_C(X)=[C,[C,X]]. The matrix-unit basis is rational and orthonormal. In the eigenframe of C its eigenvalues are the squared pairwise eigenvalue differences (zero on diagonal coordinates). For an ideal GOE background G, entry covariance gives

    E G^2 = ((d+1)/d) I,
    E G X G = (X^t + tr(X) I)/d,
    M(X) := E D_G(X) = (2/d)((d+1)X-X^t-tr(X)I).

In particular on symmetric X, M(X)=2(X-tr(X)I/d). The transpose term is needed when using the full matrix-unit space.

Condition on any **actual** rational plant T and planted sign sigma, and compare only the independent backgrounds to ideal Gaussians as in CV. Put v=sigma/d, R_i=G_i-v_i sum_j v_j G_j. The unrounded comparison observations are A_i=v_i T+R_i. We have sum_i v_i R_i=0, sum_i v_i^2=1, so all cross terms cancel in the sum of the quadratic operators. Since R_i marginally has GOE covariance scaled by 1-v_i^2,

    E[sum_i D_{A_i} | T,sigma] = (N-1) M + D_T.

This uses the original coefficient projection, not independent public columns or an extra spike assumption. It holds without knowing sigma and for arbitrary spectra of T.

For the actual rounded finite observations define the public rational statistic F(P)=sum_i D_{A_i}-(N-1)M. Uniformly over actual T,U,sigma, its conditional expectation differs from D_T in operator norm by exp(-Omega(d)). To justify this, couple only backgrounds using CV's exp(-Omega(d^2)) failure and pre-rounding errors. Final rounding has exponentially small entry error; actual entry and plant bounds are polynomial. The identity D_C(X)=C^2 X-2 CXC+XC^2 and telescoping products bound the sum difference by a polynomial times the entry error on the good coupling. On its complement the actual terms are polynomially bounded, and the ideal comparison has polynomial second moments for its operator norm (use Gaussian fourth moments and the fixed plant cap). Cauchy–Schwarz bounds the exceptional contribution exponentially. Uniformity permits averaging over any conditional plant law; no division by the mass of a particular key or conditioning of an unconditional TV estimate.

Consequently

    ||E[F(P)|K=k]-J_k||_op <= exp(-Omega(d)),
    J_k = E[D_T | K=k].

All matrices T conditional on k have the common frame O(k). In that frame J_k is diagonal on matrix units, with eigenvalues zero on the diagonal and E[(lambda_i(T)-lambda_j(T))^2|k] for i!=j. Its intended kernel is the d-dimensional diagonal algebra in the hidden frame. This is a population moment of a *single family under key reuse*, not a contradiction of CU's unconditioned single-family camouflage.

## 4. Polynomial spectral separation for most actual keys

CV's diagonal spectral-averaging argument bounds the probability of a GOE adjacent gap less than h, inside its bounded-norm event, by O(d^3 h) for 0<h<1, by covering the bounded spectral interval with O(1/h) overlapping intervals and applying the two-eigenvalue counting estimate. Take h a constant multiple of d^-10. Transfer to the actual T using CV's plant coupling and Weyl's eigenvalue inequality. The actual fallback plant has gaps 2/d. Thus on the complete original plant law

    Pr[min_gap(T) < d^-10] <= O(d^-7)+exp(-Omega(d)).

No change is made to the original verifier's much smaller gap guard. By averaging over K and Markov, outside a key set of probability O(d^-7)+exp(-Omega(d)), the conditional probability of min_gap(T)>=d^-10 is at least 1/2. For every such key, *simultaneously* for all i!=j,

    E[(lambda_i-lambda_j)^2|k] >= (1/2)d^-20.

Thus J_k has exactly the common diagonal algebra as kernel, separated from its orthogonal complement by an inverse-polynomial gap, with high probability over the original key marginal. No assumption about rank of the conditional spectral covariance or independence of eigenvalues is needed.

## 5. Finite-bit recovery from the hypothetical observation interface

Here establish polynomial-bit feasibility in the conditional-iid observation model, not a practical resource estimate. In the rational matrix-unit representation the statistic F has polynomially bounded entries on the actual support: ||A_i||_F<=4d^3, ||D_{A_i}||_op<=4||A_i||_op^2, and N=d^2. Conditional independent observation averages estimate all d^4 entries to any fixed inverse-polynomial precision by bounded-variable concentration and a union bound. Hence some fixed polynomial number m(d) of observations suffices for an estimate J_hat with ||J_hat-J_k||_op<=d^-300, with conditional probability 1-o(1), uniformly in k for large d. Include the uniform exponential moment bias of Section 3. This is a deliberately conservative polynomial existence bound, not a proposed sample budget for engineering. All rational accumulations have polynomial bitlength.

For completeness the required high-precision extraction from this approximate self-adjoint operator can be carried out without an exact-real oracle. Write theta=d^-160 and let Pi_k be the orthogonal projector onto ker J_k. On the good events the rational linear filter theta(J_hat+theta I)^(-1) differs from Pi_k by O(d^-140) in operator norm: the ideal filter has error at most theta/((1/2)d^-20), and the inverse identity bounds the perturbation by 2||J_hat-J_k||/theta. The actual estimate and filter preserve the symmetric matrix space since each double commutator and the null correction do. Singular cases can be rejected by exact elimination.

A fresh bounded rational random symmetric test matrix, obtained by symmetrizing a matrix of independent uniform dyadic grid entries in [0,1), has Frobenius norm at most d. Choose a grid of at least d^20 points. For a fixed orthogonal frame and any two distinct columns o_i,o_j, the difference of the corresponding diagonal entries of its orthogonal projection onto the diagonal algebra is the inner product against o_i o_i^t-o_j o_j^t. This coefficient matrix has Frobenius norm sqrt(2); one of its d^2 entries has magnitude at least sqrt(2)/d. Condition on the other independent grid entries before symmetrization. A gap less than d^-8 then has probability O(d^-7+d^-20). Union over pairs gives o(1). Applying the rational filter gives a symmetric matrix within O(d^-139) of this projected matrix. On the gap event the elementary separated-eigenvector perturbation argument of CV, followed by rational root isolation and projector-column approximation as in DH, yields an approximation to O(k) within d^-100 in Frobenius norm up to signed permutation. Every dimension, entry bitlength, number of observations and required precision is polynomially bounded; use deterministic caps and fail on rank or spectral defects. No sample generation or algorithm implementation performed here.

The mathematical mechanism is common invariant-subspace recovery from moments, related to [Flury, Common Principal Components in k Groups (1984)](https://doi.org/10.1080/01621459.1984.10477108) and [Randomized Joint Diagonalization of Symmetric Matrices](https://arxiv.org/abs/2212.07248) ([journal](https://doi.org/10.1137/22M1541265)), whose abstract and Section 1 explain recovery via random linear combinations. The latter concerns supplied approximately commuting matrices; it does not by itself prove the source-conditioned moment identity or finite-law reduction here. Primary-source abstract/introduction scope; no general novelty claim. The former publication's indexed abstract was accessible, not its full text.

## 6. Exact joint-law transfer and complete original verifier

Under the conditional-iid idealized *access interface* (the actual finite L_k, not the continuous P*), the preceding frame estimation succeeds with probability 1-o(1) over the unchanged key marginal and fresh observation tapes. For a target honest observation from the same key, the DH simultaneous-good-event bound still holds unconditionally because its marginal is the original CU law. Thus a public algorithm with m(d) independent same-key observations and the target observation recovers an original accepted witness with probability 1-o(1), using DH and the complete original verifier. The target need not participate in estimating the frame. No free secret advice or challenge-dependent success conditioning is used.

For the hypothetical public sampler H, put tau_d=TV(Law(K,P_H), Law(K,P_L)), with the same full key marginal and actual conditional target. By the common-marginal conditional-iid transfer rule in [source consistency](F0-public-key-source-consistency-2026-12-16.md), replacing m(d) auxiliary observations costs at most m(d) tau_d in total variation. Thus success is at least 1-o(1)-m(d)tau_d; negligible full joint-law error suffices. If the target is also replaced by an observation from H under the same conditional-iid law, add one more tau_d. The success event is the original public verifier, so labels are not required in this auxiliary comparison. A marginal TV comparison omitting K is not sufficient. Neither arbitrary adaptive correlations, computational indistinguishability in place of statistical transfer, nor a different honest distribution is covered.

**Decision-changing conclusion:** a public polynomial-time sampler of the specified same-frame conditional law would enable public polynomial-time original-witness recovery. It would not supply the desired recipient-specific computational asymmetry, even if it hid every generated witness label. This excludes the natural reusable-frame, distribution-preserving public-generation interface, including fixed-plant reuse and varying spectra under an exactly shared frame. It does not establish an unconditional polynomial attack on one standalone CU observation with freshly hidden frame, or exclude every possible construction involving CU. No practical attack cost, security parameter or quantum lower bound is asserted. The classical recovery boundary also applies in a quantum-capable adversary model.

## 7. Disposition after the requested reassessment

**FREEZE the specific reusable common-frame pathway**: the missing interface of the previous assessment is now a mathematical obstruction under explicit joint-law hypotheses, not merely missing engineering. Preserve the positive actual single-instance source properties (CV, DH, EA–EC) and all negative results. CU–EC stays a valuable analytical reserve, not a proved independent OWF, nor a universally rejected inversion problem. Reopening requires a genuinely different, justified public-key interface outside Sections 1 and 6, or qualitatively stronger full-source independent asymmetry evidence. Cosmetic frame relabeling is not a new mechanism if it has a public source-preserving transport to the tested interface. A different source must be analyzed as such, not silently credited with CU's evidence.

The remaining F1/F2 question is whether standalone joint-frame search on its full honest law has meaningful independent average-case computational asymmetry. No unrestricted lower bound or mature-equivalence clearance is known in this pass. F3 not passed; no other credible KEM pathway established. A new OWF alone would not resolve F3. Do not iterate the conservative precision constants or weaker versions of the same reuse boundary. Return effort to independent discovery under 40/40/10/10/0 unless a specific decision-changing surviving interface or stronger evidence appears.

Analytical self-review: key record excludes background-dependent conditioning; covariance cancellation and transpose term explicit; actual plant conditional background comparison uniform; polynomial gap derived from original marginal with weak-key probability accounted; rational extraction and joint-law transfer bounded; original verifier unchanged. No external expert review. N1-59 last, N1-60 free; CR–CT methodological comparator, H-A/B/C and D0 HOLD, planted-TI FROZEN, HEPMR BENCHMARK ONLY AP103. Field 15 unmet; F1 OPEN; F2–F5 NOT PASSED; F6 NOT AUTHORIZED. GLOBAL NO NOMINATION.
