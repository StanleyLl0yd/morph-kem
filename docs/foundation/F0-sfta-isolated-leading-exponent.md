# F0 — Sparse complex approximate roots: an isolated leading-exponent section and a branch-separation obstruction

**2026-12-04; analytical discovery/screening, noncanonical F0. GLOBAL NO NOMINATION.** Field 15 unmet. No generated instances, experiments, candidate implementation, canonical stage or hardness assertion.

## 1. Source-exact literature boundary

Aldi, Gharibian and Rudolph, [An Unholy Trinity: TFNP, Polynomial Systems, and the Quantum Satisfiability Problem](https://drops.dagstuhl.de/storage/00lipics/lipics-vol362-itcs2026/html/LIPIcs.ITCS.2026.7/LIPIcs.ITCS.2026.7.html), ITCS 2026, introduce MHS and SFTA. In the published HTML, Definition 37 uses normalized multi-homogeneous systems, bounded variable-group size and equation degree, positive multi-homogeneous Bezout number, and inverse-exponential-or-larger residual tolerance. Section 6, Definition 40 and Theorem 41, uses sparse monic complex polynomials with binary exponents, and seeks a root approximation with bounded modulus and absolute residual at most epsilon. Lemmas 42–43 and Theorem 44 give the bit-evaluation and total-search boundary. Theorem 45/Corollary 46 concern exact roots and exact MHS; the corresponding approximate inclusion is Conjecture 47 in this publication, not a proved result. In particular this source does not establish an unconditional efficient witness-bearing sampler with average-case one-wayness.

This screen uses an explicit exact rational coefficient subclass (dyadic rational real and imaginary parts suffice), natural-log modulus bound 1+2 ln(D)/D, and dyadic epsilon=2^(-L) with L polynomial in the public bit length. This is a conservative numerical convention within the paper's bounded-radius approximate-root interface, not a claim that the paper specifies these exact encodings. For the proof below the output satisfies both original numerical requirements strictly, not just an alternative distance-to-root metric. We do not infer approximate MHS reductions from the exact theorem, or hardness from totality, exponentially many roots, sparse degree, or QSAT terminology.

## 2. A public section for an isolated leading exponent

Let

    p(z)=z^D+q(z),   q(z)=sum_(j=0)^m a_j z^j != 0,   a_m != 0.

All exponents and coefficients are public. D is binary-encoded, m is at most polynomial in the sparse input length, and the rational real/imaginary coefficient encodings have bit length at most B (enlarge B>=1 so |a_m|>=2^(-B)). Suppose

    C=sum_j (|Re a_j|+|Im a_j|) <= D,
    h=1/[256(m+1)^2],
    T=8[B+(m+1)^2+ceil(log_2 D)+10],
    D>=max(16, 4m, 16T/h).

The sparse representation may omit zero tail coefficients. The last condition holds eventually when m and B are polynomial in log D. These are sufficient restrictions, not a characterization of all efficiently invertible SFTA instances.

**Theorem.** For either requested sign s in {+1,-1}, a deterministic algorithm, polynomial in m, B, log D and L (including total public input size), produces a complex dyadic z satisfying

    |z| < 1+2 ln(D)/D,  |p(z)| < epsilon,
    s Re(z) > 1/2.

No knowledge of a planted root, no rejection of honest draws, and no search with cost polynomial in D is required. Hence every law supported on this class has a public original approximate-root section. Moreover, attaching a hidden label defined just by the sign of a root's real part cannot make the full accepted branch fibres disjoint here: both signs always have efficiently producible witnesses.

### 2.1 Find a well-conditioned base point using exact low-degree arithmetic

Set delta=1/[16(m+1)]. For j=0,...,2m+1 define rational t_j=-1/4+j/[2(2m+1)], and complex rational unit-circle points

    zeta_j=s (1+i t_j)/(1-i t_j).

The chosen sign fixes s Re(zeta_j)>15/17 or equals 15/17 at an endpoint. The distance between two such points equals 2|t_j-t_k|/sqrt((1+t_j^2)(1+t_k^2)). Consecutive points are farther apart than 2 delta. Each of the m roots of q (with multiplicity) is within distance delta of at most one point. Thus at least one zeta has distance >=delta from every root. This is an existence argument only; the algorithm does not compute the roots.

For each point with q(zeta)!=0, form its exact rational Taylor polynomial

    q(zeta+v)/q(zeta) = 1+sum_(k=1)^m c_k v^k.

Choose any point passing BOTH rational tests

    |q(zeta)|^2 >= 2^(-2B) delta^(2m),
    sum_(k=1)^m (|Re c_k|+|Im c_k|) h^k <= 1/4.

For the first test use exact squared absolute value. A point distant at least delta from all roots passes: factorization yields |q(zeta)|>=|a_m| delta^m, and the absolute Taylor coefficient sum at h is bounded by

    sqrt(2) [(1+h/delta)^m-1] <= sqrt(2)(exp(1/16)-1)<1/4.

Here each coefficient in the product of factors 1+v/(zeta-r_i) is bounded by the corresponding elementary symmetric sum of reciprocal distances. The argument also covers nonzero constant q (empty product). Selection uses O(m) points and polynomial-size exact rational arithmetic on degree-m polynomials: denominators, numerator heights, and Taylor coefficients have bit length polynomial in m, B and log(m+1). There is no degree-D expansion.

The test ensures for |v|<=h that |q(zeta+v)/q(zeta)-1|<=1/4. For |v|<=h/2, the absolute derivative of the normalized Taylor polynomial is at most 1/(4h), using k/2^(k-1)<=1. Thus |q'/q|<=1/(3h) in that smaller disk. These are certified consequences for the selected point, not just a generic conditioning assumption.

### 2.2 Solve in a local logarithmic coordinate

Write z=zeta exp(u). Pick a logarithm L0 of -q(zeta) zeta^(-D) whose imaginary part has absolute value at most pi (or pi+1 for a consistently chosen numerical branch). Its real part is ln|q(zeta)|. On |u|<=T/D<=h/16, |zeta exp(u)-zeta|<=2|u|<=h/8. Define

    Phi(u)=[L0+Log(q(zeta exp(u))/q(zeta))]/D,

using the unique analytic log given by the power series around 1 for the ratio in the disk of radius 1/4. The lower bound on |q(zeta)| and upper bound |q(zeta)|<=C<=D imply

    |L0| <= B ln 2 + m ln(16(m+1)) + ln D + pi+1 < T/2.

The local log has modulus at most -ln(3/4)<1. Thus Phi maps the closed T/D disk strictly inside itself, in fact inside 3T/(4D). Its derivative is bounded there by

    |Phi'(u)| <= exp(h/16)/(3hD) <= 1/(hD) < 1/2.

Integration along straight segments shows contraction on the whole disk. Iterating from u=0 therefore converges to a unique fixed point there. Exponentiating D u=L0+Log(...) yields (zeta exp(u))^D=-q(zeta exp(u)), hence an exact root z_*. This is a local existence/selection proof; it does not assert uniqueness of all roots of p.

### 2.3 The original bounded-radius and residual requirements

The sign margin satisfies s Re(z_*)>=15/17-h/8>3/4. If |z_*|>=1, the root equation gives

    |z_*|^D = |q(z_*)| <= C |z_*|^m,
    ln|z_*| <= ln(D)/(D-m) <= (4/3) ln(D)/D.

If |z_*|<1 the required radius already holds. For D>=16, ln(1+2 ln(D)/D)-(4/3)ln(D)/D >= (ln D)/(4D), using ln(1+x)>=x-x^2/2 and ln(D)/D decreasing for D>=16. Hence the Euclidean radius has at least that much slack. On the full allowed disk, R=1+2 ln(D)/D gives R^D<=D^2, so |p'|<=D(1+C)D^2<=2D^4. A dyadic approximation within

    eta=min(2^(-L)/(8D^4), 1/(100D))

of z_* lies strictly inside the original radius, satisfies the requested sign with margin, and has residual <=2D^4 eta<=epsilon/4 by segment integration. The coefficient arithmetic uses the stated exact rationals; the logarithm in the radius can be bounded by rational intervals. Verification can use bounded-precision sparse square-and-multiply with a certified error budget, accepting this output without any delicate equality-boundary decision. We are not replacing the full original numerical relation by a new verifier that demands the special fixed point or the chosen base point.

### 2.4 Bit cost and numerical stability

The analytic iteration needs O(log(1/eta)+log(T+1)+log(D+1)) steps by contraction. Evaluate each Phi to absolute error <=min(eta/32,T/(32D)); the inexact iterates stay in the disk and the accumulated error is at most twice the per-step error. Increasing working precision by a polynomial number of bits suffices: the selected |q(zeta)| is bounded below by 2^(-B) delta^m, the ratio stays within 1/4 of 1, all exp(u) inputs have small bounded modulus, and the fixed L0 can be computed once with a consistent logarithm branch by bounded unit-modulus repeated squaring (O(log D) operations) and a phase chosen in a nonsingular local chart. Elementary logarithm/exponential evaluations on these bounded domains use polynomial-bit arithmetic (e.g. power series with range reduction); the phase branch may be fixed after a coarse certified approximation and need not be the discontinuous principal branch. The extra bits for repeated squaring, rational denominators, logs of small values, D, and eta are polynomial in the stated input parameters. Finally round zeta exp(u) to the required dyadic precision. All computations involve the degree-m tail or logarithmic-depth exponentiation, not dense degree D. This is an analytic bit-complexity argument, not an implemented or empirically verified solver.

## 3. Consequences for constructive source selection

The result applies to EVERY input in the specified class, including the entire support of any subsequently proposed unconditional sampler satisfying these restrictions. In particular no hidden choice of planted approximate root can rescue this class by adding entropy or relying on D being exponential. Label-by-half-plane has opposite accepted witness ambiguity one under ANY fair two-branch source on this common class, even if a generator always plants the designated sign. This is a different failure from a public distinguisher: it is simultaneous full accepted-fibre overlap AND constructive recovery of witnesses for both labels. The special case q=0 also has trivial any-root inversion (z=0), but not the both-sign conclusion.

The reusable constructive criterion is to test analytic continuation/local log contraction with a **public** certified relative Taylor radius, not just count roots or look at the number of powers. In a sparse high-degree source the real computational obstacle must survive root selection in every allowed region, rather than only obscure the original root. A genuine coupled system must constrain all accepted approximate roots jointly, and prove that its normalized approximation rules do not introduce easy alternate witnesses. There is no inference that avoiding this specific isolated leading-exponent condition gives hardness.

## 4. Prior art, limitations and decision

The published SFTA definition/containment above is the nearest direct source. Established numerical rootfinding background includes [Pan, Univariate Polynomials: Nearly Optimal Algorithms for Numerical Factorization and Root-finding (2002)](https://www.sciencedirect.com/science/article/pii/S0747717102905316), and [Jindal–Sagraloff, Efficiently Computing Real Roots of Sparse Polynomials (ISSAC 2017)](https://doi.org/10.1145/3087604.3087652), the latter concerns real roots rather than this complex residual problem. The [July 2026 bounded-total-degree sparse exact-root preprint](https://arxiv.org/abs/2607.02364) has a different degree/exactness regime. We inspected the ITCS published definitions and theorem statements in full HTML, and the other records at abstract/index level. The local log/contraction argument uses elementary classical complex analysis; no novelty priority claim, exhaustive literature survey or independent expert review. The proof does not settle general SFTA, its approximate MHS inclusion, arbitrary high-degree tails, coupled normalized systems, or real-root-only restrictions. No claim about computational quantum advantage is needed for an unconditional classical section.

**DEFER this explicitly isolated-leading-exponent class.** Retain the certified local analytic section and the two-sign ambiguity criterion. Do not iterate numerical thresholds or mask the same root-selection mechanism. Continue the *independent* literature/constructive frontier by studying jointly constrained complex polynomial systems with genuine globally coupled normalized approximate verifiers and an unconditional witness-bearing source, or another independent mathematical mechanism, only after screening transfer/propagation, degeneracy and all alternate witness charts. The published totality theorem alone is insufficient. No candidate or empirical authorization; H-A/B/C, D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103; N1-59 canonical, N1-60 free; GLOBAL NO NOMINATION.
