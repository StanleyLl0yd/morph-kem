# F0 — Joint observation matching, relative dual supports and certificate compression

**2026-12-04; analytical source-design tool, noncanonical F0. GLOBAL NO NOMINATION.** Field 15 unmet. No generated cases, candidate, implementation or stage allocation. This is a compositional criterion for designing and falsifying future paired-certificate sources, not another parameter variant of the deferred affine, word, modular-gain or tropical sources.

## 1. Constructive joint-profile matching

Let C be a public binary linear subspace of F_2^m, specified by a basis, and v a public vector outside C. Put D=C+span(v). The label bit b is fair. Sample independent fair coefficients of a basis of C, giving c uniform in C, and use the label vector x=c+bv. For each coordinate i, invoke the bounded polynomial sampler G_(i,x_i) of an inner object and certificate (P_i,w_i), independently conditional on x. Pad the two random tapes to a common polynomial length; no acceptance conditioning. Public observation maps may act on arbitrary overlapping subsets of the P_i and on fresh independent public randomness.

Define the relative dual set A=C^perp minus D^perp = {a in C^perp : a dot v=1}; it is nonempty because v is outside C. Let d_* be its minimum Hamming weight. This is a relative distance, not the ordinary dual distance of C. There may be arbitrarily many low-weight words in D^perp imposing shared local constraints.

**Projection theorem.** For a coordinate set S, the two projected label laws are equal iff there is no a in A supported in S. Otherwise their supports are disjoint.

Proof: the projections are uniform on the affine spaces pi_S(C) and pi_S(C)+pi_S(v), because each fibre of a linear projection of a uniform subspace has the same size. They coincide iff pi_S(v) belongs to pi_S(C). If not, a separating linear functional on F_2^S, extended by zeros, belongs to A. Conversely such a functional separates the two projections.

Thus for ANY joint collection of observations whose union of coordinate dependencies is S with no such support, both public observation laws coincide exactly, even when individual dependencies overlap in cycles. This follows by the same conditional inner-object sampling kernel on the identical label marginal; fresh observation randomness is independent. A randomized adaptive observer also has identical transcript laws if every possible transcript has a union S with this property. Fix its random tape; the event of a specified transcript is a predicate on the union of coordinates queried along that transcript, since the next query is determined by the preceding answers. Apply the fixed-S equality to that event, and average over the tape. In particular any adaptive observer restricted to a total of fewer than d_* distinct coordinates has exact matching. This is not a bound for unrestricted access to the full public object. If a query depends on all coordinates it must be charged accordingly.

**Explicit shared-constraint family.** Let m=k^2, k>=2, and D consist of k binary rows of length k, each of even parity. Let C be its subspace where the sum of the first entries of the k rows is zero. Let v have ones in the first two positions of the first row and zeros elsewhere. Then D^perp is spanned by the individual whole-row indicators and A consists precisely of the first-column indicator plus D^perp. Each row of every member of A is either a first-position singleton or its complement, hence has weight at least one, and d_*=k. All row constraints hold in BOTH branches, and every union of fewer than k coordinates has the same law. More generally even the entire observation of any proper subset of rows is exactly matched, regardless of how many coordinates or cyclic overlapping functions of those rows are observed. This sampler is explicit and bounded, with dim(C)=k(k-1)-1 bits for each branch. The label parity is of course easy to evaluate on the full vector. This is a useful exact control, not a hard source.

## 2. Exact full-joint leakage under separate observation channels

Suppose now that each observed object Y_i is obtained via an independent local channel from the corresponding inner object (or directly from its label). Write p_i^j(y) for the finite law given x_i=j, mu_i=(p_i^0+p_i^1)/2, and h_i=(p_i^0-p_i^1)/(p_i^0+p_i^1) on its support. Let mu be the product of the mu_i, rho_i=E_mu_i[h_i^2]. Thus E_mu_i[h_i]=0 and |h_i|<=1. No ability to efficiently compute h_i from an observation is assumed.

For the conditional public laws nu_b of the whole ordered tuple Y,

    nu_b(y)/mu(y) = sum_(a in C^perp) (-1)^(b (a dot v)) prod_(i:a_i=1) h_i(y_i).
    TV(nu_0,nu_1) = E_mu |sum_(a in A) prod_(i:a_i=1) h_i(Y_i)|.

Indeed the channel density for fixed x is the product of 1+(-1)^x_i h_i. Expand it and average over the uniformly sampled coset; character averages vanish off C^perp. Subtract the two densities to obtain the exact TV identity. For distinct supports the monomials are orthogonal under mu, by independence and the zero means. Cauchy-Schwarz consequently gives the bound

    max_(a in A) prod_(i:a_i=1) rho_i
      <= TV(nu_0,nu_1)
      <= min(1, sqrt(sum_(a in A) prod_(i:a_i=1) rho_i)).

For the lower bound test the signed difference with the bounded function prod_(i:a_i=1) h_i, which isolates that monomial under mu. These are information-theoretic bounds, not efficient distinguishing algorithms or computational hardness. The sum includes ALL relative dual supports, not just minimum-weight ones. For a common rho_i<=rho, the upper bound is at most min(1,sqrt(|A| rho^d_*)). Correlated observation channels generally do not satisfy this factorization; Section 1 still applies to local dependency sets.

For the one global parity constraint C={x:sum_i x_i=0}, v=e_1, A contains just the all-ones vector. Then TV equals the product of the per-coordinate TVs exactly, since E_mu_i|h_i|=TV(p_i^0,p_i^1). If the complete inner public branch supports are disjoint, their TVs are one; outer parity does not manufacture statistical overlap of the full laws. Low-order matching therefore cannot be substituted for an unrestricted computational distinguishing premise in the [paired-certificate reduction](F0-certificate-pair-source-design.md).

## 3. Complete verifier and the compression fork

For the uncompressed tuple of public objects, the composed certificate is (j,x',w'_1,...,w'_m). Require x' in C+jv and invoke EVERY inner verifier V_(i,x'_i)(P_i,w'_i), with the original size bounds and public format checks. Generation always provides an accepted certificate. This defines the entire fibre: no source seed or designated tuple recovery is required. If each inner relation is pointwise label-disjoint on the honest outputs, the outer label is unique there. If both inner certificates can be efficiently tested and produced (or their nonexistence correctly reported) on each public block, the outer search reduces to linear feasibility, as follows.

For a separate compressed block Y_i let L_i(Y_i) be the set of labels for which the **compressed original verifier** has some accepted inner certificate, including every compatible preimage allowed by its definition. This is a subset of {0,1}; it is not the set of planted labels. The entire composed label fibre is

    D intersect product_i L_i(Y_i).

On every honest output all sets are nonempty. Let S be the set of forced labels (singleton L_i), with forced vector t_S. Solve the public linear constraints x in D, x_S=t_S. If a solution exists, every solution extends to accepted witnesses because all remaining local labels are independently allowed. The outer bit is the linear quotient D/C. It is constant over this affine fibre iff it annihilates D intersect ker(pi_S). Equivalently a in A exists with support in S: any such a represents the quotient on D; conversely a quotient factoring through pi_S(D) extends linearly to F_2^S and gives such a. In the constant case its value is a dot t. Otherwise translation by a vector in D intersect ker(pi_S) with quotient one pairs the two label fibres, so both branches have accepted certificates. If local full-certificate availability and reconstruction are polynomial, one linear solve and the inner sections produce an accepted outer certificate for every honest draw. Computing the relative dual minimum distance or enumerating all supports is NOT needed by this algorithm.

For a clean erasure control, independently choose a publicly revealed subset S by fixed-bit draws (any independent-of-x distribution is allowed), publish the exact x_S, and accept any x' in C+jv agreeing with those coordinates. The inner witness in this control is just the label, and the complete verifier is explicit. Conditional on S, Section 1 gives either identical or disjoint laws, so exactly

    TV(nu_0,nu_1) = Pr_S[exists a in A with supp(a) subset S],
    alpha = Pr_S[no a in A has supp(a) subset S] = 1-TV(nu_0,nu_1).

Here alpha is the probability that an opposite accepted certificate exists under the full fair-bit honest law, not an estimate of planted-label recovery. The source remains feasible on EVERY draw and Gaussian elimination finds an accepted witness even when alpha is one. In the k-row family, an independent dyadic reveal probability p per coordinate yields TV=[p+(1-p)p^(k-1)]^k: a separating support exists precisely when each row reveals its first position or all other positions. This follows because A consists of independently choosing these two row supports. No simulations are needed.

## 4. Nonseparable compression as the constructive frontier

A different source may instead publish F(P_1,...,P_m) for a polynomial-size collection of overlapping nonlinear maps. Define the complete verifier to accept a tuple of ANY compatible preimages, inner certificates and x' in C+jv, and check F against the entire public output. Charge all preimage bits and certificate sizes. The source is still unconditional: generate x and inner certificates first, then evaluate F. The exact local-profile theorem continues to apply to every eligible collection of views. But the product of independently feasible label sets is no longer the entire fibre: joint preimages must satisfy all overlapping equations. Neither the separate-channel TV formula nor the linear section theorem transfers to that coupled verifier. In particular inner label-disjointness before compression does not imply label-disjointness after compression: opposite legal tuples can have identical F images.

This gives a concrete source-selection criterion, not a claim that arbitrary F is novel or difficult:
- Construct F from a mathematically motivated coupled relation, not from a generic encoding of an existing inversion assumption. Prove a common polynomial verifier and bounded unconditional two-branch sampler.
- Establish exact matching for specified JOINT views via their dependency sets or a stronger source-specific symmetry. Include all cycle and consequence closures that remain within those sets.
- Prove separation of the full accepted branch fibres, or bound their actual ambiguity (including nonplanted preimages). In particular do not conflate hidden label recovery and any accepted certificate.
- Screen public synchronization, separable local sections, global invariant counts and known canonical forms. Do not use code distance, exponentially many dual supports, or low-order matching as hardness evidence.

The row family and erasure control meet the matching criterion, but do not supply a nonseparable F with a justified independent mathematical foundation. The next constructive task is to find such an F and prove the full-fibre separation property on its own mathematics; do not extend the erasure-control parameter series.

## 5. Prior art and disposition

The projection and relative-support statements are elementary nested linear-code / secret-sharing facts; see [Considerate ramp secret sharing](https://doi.org/10.1007/s10623-026-01808-y) for the nested-code/access-structure correspondence, and [Few-weight linear codes and their application to secret sharing](https://doi.org/10.1007/s00200-026-00758-1) for the dual-code access-support perspective. The erasure calculation is in the established coset-coding tradition; compare [On Best Erasure Wiretap Codes: Equivocation Matrices and Design Principles](https://www.mdpi.com/1099-4300/27/12/1245). The product expansion is elementary Boolean Fourier analysis, with [O'Donnell, Analysis of Boolean Functions](https://arxiv.org/abs/2105.10386) as standard background. These references were screened at abstract/indexed-text level, not proof-audited. No priority claim is made for these identities. The project-specific contribution is their combination with complete original-verifier branch ambiguity and the nonseparable compression gate, including exact adaptive matching and an explicit shared-constraint control. All proofs here are analytical and not independently reviewed.

**Disposition:** retain as a design lemma, not an independent candidate or proof of hardness. Separable controls have polynomial original-verifier sections under the stated local-section hypotheses, with no numerical cases or quantum advantage needed. No specific nonseparable source has been established here, so neither the 15-field admission nor Field 15 is satisfied. H-A/H-B/H-C and D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. GLOBAL NO NOMINATION.
