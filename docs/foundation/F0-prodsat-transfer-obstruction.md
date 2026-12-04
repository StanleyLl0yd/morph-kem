# F0 — Normalized PRODSAT: unavoidable transfer zeros and a certified coupled public section

**2026-12-04; noncanonical analytical source design and attack screen. GLOBAL NO NOMINATION.** Field 15 unmet; zero generated cases, implementation, stage reservation or hardness claim. This is a finite-bit planted comparator and a structural limitation of single-clause transfers, not a result on general MHS or on average-case hardness.

## 1. Exact source and complete approximate verifier

Fix a constant locality k>=3, n qubit blocks and m<=n public clauses on a prescribed hypergraph of size at most k per edge (for the explicit tape count below take k-uniform edges). Require a public clause-covering SDR, i.e. an injective representative i(e) in each edge. The SDR can be fixed as part of the public family; graph randomness is not needed. A clause is a nonzero complex dyadic covector c_e indexed by subsets S of e. Its multilinear homogeneous polynomial is

    f_e(u) = sum_(S subset e) c_(e,S) prod_(j in S) u_(j,1) prod_(j in e minus S) u_(j,0).

Use the covector as a bra, or its conjugate as the corresponding ket. Public normalization need not be encoded using irrational square roots. The original verifier accepts ANY tuple of nonzero complex dyadic pairs u_j, each real and imaginary component on the grid 2^(-Q) Z in [-1,1], if

    E(u) = sum_e |f_e(u)|^2 / (||c_e||_2^2 prod_(j in e) ||u_j||_2^2) <= epsilon.

Take a positive dyadic epsilon<=1, explicitly encoded as a binary rational, and Q>=max(B+3,ceil(log2(64m/epsilon)),2), for m>=1. Encode Q in unary and explicitly list all n blocks (including isolated blocks), so Q and n are bounded by the actual public bitlength even for atypical inputs. Format checks include all coefficient and witness bit bounds, nonzero clauses and pairs, and the stated public hypergraph/SDR requirement. Rational squared moduli and norm squares give an exact polynomial-time energy comparison (even the product of m rational denominators has polynomial bitlength). This finite representation covers both projective charts and never requires a small affine ratio, a nonzero first coordinate, or recovery of the planted tuple. It is the normalized PRODSAT energy test, not an unnormalized small-polynomial test. Definition 37 of the ITCS paper instead uses a sum of normalized absolute amplitudes; the attack below satisfies that stronger bound too, but we do not claim exact rational comparison of arbitrary sums of radicals.

For B,R>=1, independently draw B-bit integers U_j,V_j and put

    z_j = (U_j-2^(B-1) + i (V_j-2^(B-1))) / 2^(B+3).

The complex norm |z|_1=|Re z|+|Im z| is submultiplicative and |z_j|_1<=1/8. Put u_j=(1,z_j). For each clause set c_(e,{i(e)})=1; draw the other nonempty-subset coefficients independently from the corresponding complex dyadic R-bit grid (replace B by R in the above formula), optionally multiplied by a publicly specified dyadic scale. Finally set

    c_(e,empty) = -sum_(S nonempty) c_(e,S) prod_(j in S) z_j.

This is exact affine repair in the coefficient space, not conditioning on a successful nonlinear solve. Every tape produces nonzero clauses and an accepted witness with E=0. For k-uniform edges it uses exactly 2nB+2m(2^k-2)R fair bits; this is tape entropy, not a claim about public entropy or indistinguishability. With a scale of polynomial bitlength the public description has O(m 2^k (kB+R+scale_bitlength+k log n)+n log(n+1)+bitlength(epsilon)+Q) bits, up to standard integer encoding overhead; the witness uses O(nQ) bits. Set B,R,Q polynomial in the source parameter. The graph and chosen SDR need not be recovered from hidden data. No samples are generated here. Generic continuous random PRODSAT with a satisfiability threshold is a different law, and WSDR existence alone does not give a witness-bearing sampler.

## 2. Unavoidable single-clause transfer zero

**Lemma.** For ANY single complex multilinear clause on k>=3 qubit blocks, and ANY choice of target block, there is a partial assignment of nonzero normalized product vectors to the other k-1 blocks for which every target vector satisfies the clause.

Proof. Fix arbitrary nonzero vectors for all but two of the other blocks. Write the two remaining inputs as x,y in C^2. The two coefficients of the target covector after contraction can be written as A(x)y, where A(x) is a 2-by-2 matrix whose entries are homogeneous linear forms in x. Its determinant is a homogeneous quadratic in x. If identically zero, every nonzero x makes A singular. Otherwise a homogeneous degree-two polynomial over C has a projective zero (including the chart at infinity). Choose such a nonzero x and a nonzero y in ker A(x). Then both target coefficients vanish. Normalize all partial vectors; multilinearity preserves zero. This also covers zero or lower-effective-locality slices and requires no genericity or random law.

Thus a positive uniform lower bound for the norm of the target covector, over the complete product of projective input spaces, is IMPOSSIBLE for a single k>=3 clause. Normalizing the transfer by its norm cannot establish a global nondegenerate update on that domain. At an exact transfer zero, the entire target projective line is allowed. With bounded finite precision, approximate the normalized partial vectors by coordinatewise Q-bit dyadics, then interpret their projective normalizations; the normalized contraction changes by O(k 2^(-Q)) by a telescoping tensor-product bound and Cauchy-Schwarz for a unit covector. For Q increased by O(log k+log(1/epsilon)) if necessary, the same partial assignment has arbitrarily small local energy uniformly over all target unit vectors. This is a LOCAL statement: it does not assert compatibility with other clauses, occurrence on the planted law, a global alternate solution, or a full-system efficient inverter. A coupled transfer analysis must explicitly account for these strata or prove distributional avoidance/controlled recovery. For k=2 the determinant argument does not apply; an invertible linear transfer can be nondegenerate globally.

## 3. Public rational contraction criterion for cyclic coupled clauses

Choose a public SDR, set unmatched affine coordinates to zero and consider the complex l1 unit polydisc for matched coordinates, with u_j=(1,z_j). For clause e with representative i, divide by the nonzero public singleton coefficient a=c_(e,{i}); the affine equation becomes

    f_e(1,z)/a = A_e(z_-i) z_i + B_e(z_-i),
    A_e = 1 + sum_nonempty a_S z_S,
    B_e = sum_S b_S z_S.

Here z_S is the product over S; A_e may contain interactions involving the target before its removal, and B_e includes the constant term. On the polydisc define public exact rational bounds

    alpha_e = sum_nonempty |a_S|_1,
    alpha1_e = sum_nonempty |S| |a_S|_1,
    beta_e = sum_S |b_S|_1,
    beta1_e = sum_S |S| |b_S|_1.

If a public matching can be chosen such that for every clause alpha<=1/8, alpha1<=1/8, beta<=3/8 and beta1<=1/8, all denominators A_e are invertible on the polydisc. These sufficient tests depend only on public coefficients: test every potential representative, then use bipartite matching on the qualifying edges; the matching need not coincide with any planted SDR. Bounds may be evaluated with all edge coordinates variable before setting unmatched variables to zero.

Define the simultaneous map T_i=-B_e/A_e. In the complex l1 norm, the geometric series gives |1/A_e|_1<=1/(1-alpha). Monomial telescoping on the unit polydisc gives Lipschitz bounds alpha1 and beta1 in the max-over-blocks norm. The difference identity for inverses yields

    ||T(z)||_infty <= beta/(1-alpha) <= 3/7,
    Lip(T) <= beta1/(1-alpha)+beta alpha1/(1-alpha)^2 <= 10/49 < 1/2.

No acyclic edge order or small graph radius is needed. In particular arbitrary cycles of genuine nonlinear interactions are allowed. The contraction is confined to this public chart and does not contradict the all-chart zero lemma.

**Bit-time section.** Start z=0. Compute T using exact rational complex arithmetic and round each real/imaginary component to the nearest multiple of delta=2^(-Q) (ties fixed). The block l1 rounding error is at most delta, and the bound 3/7+delta<=1 keeps the iterates in the polydisc. The exact fixed point z* exists there by contraction and has norm<=3/7. After Q+2 iterations the distance to z* is bounded by (1/2)^(Q+2)+2delta<3delta. The unrounded residual satisfies ||z-T(z)||_infty< (1+1/2)3delta <5delta. Each rational evaluation uses only constant-locality products and ratios of polynomial-bit input coefficients and Q-bit numbers; rounding prevents growth across iterations. The total bit time is polynomial in the public length and Q.

Since ||c_e||_2>=|a| (complex Euclidean modulus), ||u_j||_2>=1 in this chart, and |A_e|_1<=9/8, the original normalized amplitude of each clause is <6delta. Hence sum of amplitudes <6m delta<=epsilon and E<=36m delta^2<=epsilon. All unmatched variables are included in the output as (1,0), and the complete verifier is rechecked. This is deterministic any-witness recovery for EVERY input satisfying the public criterion, even if additional solutions exist outside the chart or the planted tuple is not recovered.

## 4. A genuinely coupled but easy unconditional control

In the sampler of Section 1 take the scale 2^(-ceil(log2(2^k k))) for the nonpivot nonconstant coefficients. Their sum of degree-weighted complex l1 magnitudes is at most 1/8. The repair constant has |c_empty|_1<=1/8+1/8=1/4. Separating terms that contain the representative from terms that do not gives alpha,alpha1,beta1<=1/8 and beta<=3/8. The planted SDR is therefore present in the publicly qualifying matching graph on EVERY draw. A successful alternative qualifying SDR also suffices. The polynomial section applies with probability exactly one under this fixed-bit law; no numerical evidence is claimed. The hypergraph may be chosen with large cycles or large width, and mixed terms may be nonzero. Coupling alone is not protection.

### 4.1. The unscaled 3-local law also has a public section

For k=3, take the UNscaled law and a smaller public l1 polydisc of radius r=1/3. There are exactly two possible other singleton terms and one other quadratic term in each of A-1 and B-c_empty. Each coefficient magnitude in complex l1 is at most 1/8. The repair constant satisfies

    |c_empty|_1 <= 1/8 + ((1+1/8)^3-1-1/8)/8 = 665/4096 < 1/6.

On this smaller polydisc the upper bounds for A-1 and B are alpha<=7/72 and beta<=19/72. Monomial telescoping now gives Lipschitz bounds alpha1,beta1<= (2+2r)/8 =1/3. As in Section 3, the same rational map has

    ||T(z)||_infty <= 19/65,
    Lip(T) <= 24/65 + 456/4225 = 2016/4225 < 1/2.

Because delta<=epsilon/(64m)<=1/64, rounded iterates stay in the radius-1/3 polydisc (19/65+1/64<1/3). The fixed-point residual proof of Section 3 applies unchanged, with |A|_1<=79/72<9/8. Thus the original full normalized verifier is satisfied in deterministic polynomial bit time on EVERY honest draw of the unscaled 3-local repair law, even on cyclic high-width hypergraphs. This extends the no-go beyond the deliberately scaled control. The calculation does not establish the corresponding radius bounds for higher k.

### 4.2. Source-specific transfer nondegeneracy at the planted tuple

The global zero lemma is compatible with high-probability avoidance at the hidden planted tuple s. Here is a separate honest-law statement for the UNscaled law, at arbitrary fixed k. For any target i in any clause e, write

    D_(e,i) = sum_(S contains i) c_(e,S) prod_(j in S minus {i}) s_j.

This is the affine target derivative evaluated at s. The two coefficients of the contracted target covector are (-s_i D_(e,i),D_(e,i)), since f_e(1,s)=0. In particular zero transfer is equivalent to D_(e,i)=0.

Condition on the entire planted tuple. If i is not the designated representative, its singleton coefficient is an independent complex dyadic R-bit-per-component draw with multiplier one. Fix the other independent clause coefficients. The repair constant does not enter D. Thus at most one of the 2^(2R) draws can make D zero. If i is the representative, D has constant term one and all remaining coefficients independent. Either every nonconstant multiplier is zero, in which case D=1, or conditioning on all but one nonzero-multiplier coefficient gives the same bound. A union bound over all at most mk targets proves

    Pr[any transfer zero at s] <= mk 2^(-2R).

There is also a quantitative bound. For a nonrepresentative target the unit multiplier gives, for 0<tau<1/2, Pr[|D|_2<=tau | s] <= C (tau+2^(-R))^2: points on a square dyadic lattice of step 2^(-R-3) in a disc of radius tau lie in a square of side 2tau, which bounds their count. For a representative target let t=2^(k-1)-1 be the number of other terms. If all multipliers have Euclidean modulus <=4/t, their total contribution has modulus <=1/2 (each coefficient has modulus <=1/8), so |D|>=1/2. Otherwise choose a multiplier of modulus >4/t, based ONLY on s; condition on the other random coefficients and rescale the disc. The same lattice count gives Pr[|D|_2<=tau | s]<=C_k(tau+2^(-R))^2, uniformly over s. Here C_k is finite and depends only on fixed locality. The argument includes lattice boundary points and uses no independence between target events.

At s the normalized target contraction norm is

    |D|_2 sqrt(1+|s_i|_2^2) /
      (||c_e||_2 prod_(j in e minus {i}) sqrt(1+|s_j|_2^2)).

The denominator is bounded above by a finite constant K_k because all |s_j|_1<=1/8, all nonconstant coefficients have modulus <=1 (pivot included), and the repair constant is bounded by the fixed number of terms. Therefore Pr[any normalized target contraction norm at s <= tau/K_k] <= mk C_k(tau+2^(-R))^2. For m<=n, tau=n^(-2) (n>=2), R>=ceil(2 log2 n), this is O_k(n^(-3)). This is an analytical full-honest-law lower-bound-on-conditioning statement AT THE PLANTED POINT, not a public test, an inverter, a pathwise conditioning bound or a statement about all accepted roots. It does not exclude other exact or approximate solutions on degenerate strata.

For unscaled k>=4 the full inversion problem is not resolved by these arguments. Do not select or filter a harder-looking coefficient distribution after observing solver outcomes. For further constructive work require a source-specific positive mechanism that survives public chart changes, qualifying matchings, low-radius transfer, degenerate-stratum extension, generic algebraic/CSP solvers, and the full approximate verifier. In particular avoid a uniform conditioning assumption on a single transfer across all projective charts. A label encoded by a selected root or chart needs a separate all-witness separation or quantitative ambiguity theorem.

## 5. Prior art and disposition

[Aldi–Gharibian–Rudolph, ITCS 2026](https://doi.org/10.4230/LIPIcs.ITCS.2026.7), [published HTML](https://drops.dagstuhl.de/storage/00lipics/lipics-vol362-itcs2026/html/LIPIcs.ITCS.2026.7/LIPIcs.ITCS.2026.7.html), Definition 16 (normalized product energy), Lemma 14 (including the zero-transfer case), Definition 37 (normalized MHS), Theorems 9–10 (structural parameter algorithms), and the introduction's open question discussing fixed points of transfers, delimit this work. The contraction argument uses standard Banach fixed-point mathematics, not a novel complexity class. [Lee–Macris–Ravelomanana–Vantalon, arXiv:2404.18447v2](https://arxiv.org/abs/2404.18447v2) (abstract checked) studies random PRODSAT existence; [Gonzalez-Castillo–Lee–Laarman, arXiv:2603.20038](https://arxiv.org/abs/2603.20038) (abstract/introduction checked) proposes a clause-learning framework for product-state search/refutation. Neither is evidence for one-wayness of this repaired dyadic law. No priority claim or independent proof review.

**Disposition:** retain the unconditional finite-bit source interface, single-clause global-degeneracy gate and public rational contraction test. DEFER the diagonally dominant control AND the unscaled 3-local law. Retain the planted-point anti-concentration bound as a source-analysis tool; unscaled higher-locality repair is only a comparator, not an admitted candidate. General normalized coupled MHS/PRODSAT and approximate SFTA inclusion remain unresolved. No Field-15 evidence, empirical cases, implementation or N1 stage. H-A/H-B/H-C and D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. GLOBAL NO NOMINATION.
