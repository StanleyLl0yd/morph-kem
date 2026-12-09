# F0 — Haiman twisted modular lattices: growing matched source and necessary certificate support

**2026-12-09; X-20261209-haiman-matched-2bd7c377. Paper-only constructive research. GLOBAL NO NOMINATION.** Field 15 unmet. This pass uses the [tower partition-refinement compiler](F0-tower-partition-refinement-compiler.md) to construct an unconditional growing paired mathematical reference family. Its negative witnesses genuinely require growing observed-label support, unlike fixed six-cross templates. Its complete public law is nevertheless deterministically invertible. This is a source-selection theorem and constructive control, NOT a hardness candidate or permission to sample. No generated instances, code, experiments, canonical allocation or independent expert review.

## 1. Prior art and finite modular lattice input

Mark Haiman, [Arguesian lattices which are not type-1](https://www.academia.edu/125180900/Arguesian_lattices_which_are_not_type_1), Algebra Universalis 28 (1991), 128–137, Section 2, Theorems 1–3, and the explicit non-prime-field/characteristic-two extension preceding Corollary 7 (pp. 134–135), were inspected in the full article text. This construction and the higher Arguesian identity D_n are established mathematics. In particular Haiman explicitly permits GF(4), with a nontrivial scalar replacing the sign twist, and establishes linear representability of every (n−1)-generated sublattice in that case. Do NOT extrapolate his prime-field every-proper-sublattice theorem to GF(4). The rank profile, paired observation law, original tower certificate compilation and support bound below are the present application. [Mainetti–Yan, Arguesian Identities in Linear Lattices](https://doi.org/10.1006/aima.1998.1818) and [Geometric Identities in Lattice Theory](https://doi.org/10.1006/jcta.2000.3104) illustrate the broader classical lattice-identity mechanism (abstracts inspected; no full proof audit or claim of literature-first priority).

For n>=5 use K=GF(4), choose a fixed c in K minus {0,1}, and let V be a 2n-dimensional K-space with basis alpha_0,...,alpha_(n-1), beta_0,...,beta_(n-1). Indices are modulo n. Put M=span(all alpha), q_i=span(alpha_j:j!=i), p_i=q_i intersect q_(i+1), r_i=M+span(beta_i), s_i=r_(i-1)+r_i. Haiman's untwisted lattice L consists of the union of intervals

    [0,M], [M,V], [p_i,r_i], [q_i,s_i]  (all i).

Here the upper part F=union_i [p_i,V] within L is an order filter, and the lower part I=[0,M] is an order ideal. Their overlap is the union of [p_i,M]. At seam 0 identify lower coordinates of [p_0,M] with upper coordinates using the projective automorphism sending p_0+span(a alpha_0+b alpha_1) to p_0+span(g a alpha_0+b alpha_1), with g=1 or c; all other seams unchanged. The endpoints and q_0,q_1 are fixed. Write L_g for the corresponding Haiman Hall–Dilworth gluing. The cited construction (including the scalar generalization) guarantees a finite modular lattice. L_1 is the untwisted subspace lattice sublattice. Height in L_g is ordinary K-dimension in the relevant coordinate block: the identified intervals have equal dimensions and the gluing preserves ranks.

We use only polynomially many named elements and rank queries of arity at most three. No enumeration of L_g or its exponentially many lower subspaces is necessary. For upper-coordinate elements whose ordinary subspace meet remains in F, that meet is unchanged by the gluing, and joins within F are ordinary. Lower-coordinate meets are ordinary; for a lower U and an upper Y, meet U with the lower-coordinate image of Y meet M. In particular Y_0 below has Y_0 meet M=p_0, fixed by the seam map. Joins U+Y within a filter containing p_i are computed by adjoining the upper image of U+p_i; this follows from the order identification, and is used only for the explicit z_0 below. These are precisely the elementary coordinate operations of Haiman's construction.

For labeled elements l_e in L_g, use the DUAL height profile

    rho(S)=2(2n - h(meet_(e in S) l_e)),

where the empty meet is V and h is lattice height. This is a normalized nonnegative integer real polymatroid on the finite label set. Indeed height is a valuation of a finite modular lattice. For A,B, write a,b for their meets; a meet b is the meet for A union B and a join b is below the meet for A intersect B. The height valuation gives submodularity of rho. Monotonicity is immediate. The factor 2 converts a K-codimension to a GF(2)-codimension. If the labeled lattice elements have a dimension-preserving K-linear realization in V, their K-annihilators in V^* restricted to GF(2) realize every rho(S) in the original binary ambient bound 4n. This uses dimension of a sum of annihilators = codimension of the intersection; restriction of scalars doubles dimension.

## 2. Concrete labeled elements and full observation schedule

Use distinct PUBLIC label names for each of the following elements, even when some coincide. All input schedules depend only on n, not on the branch or random coins. The proof uses the dual rank rho of these primal lattice elements. We refer to a label and its primal element by the same name; rank-determination is always in the dual convention. For example when A<=B in the primal lattice, the label B is rank-determined by A (rho(A,B)=rho(A)).

Lower element U=span(sum_i alpha_i). Define upper elements

    Y_i=p_i+span(beta_i)                         (all i),
    X_i=p_i+span(beta_i+alpha_i+alpha_(i+1))      (i=1,...,n-1).

There are TWO possible root labels X_0^j, j=0,1. For a bit t, let d_t=1 and d_(1-t)=c, and set

    X_0^j=p_0+span(beta_0+d_j alpha_0+alpha_1).

Two local profiles, A and B, are defined below. Every schedule includes the singleton ranks of its used labels, plus only the explicitly required pairs and triples. Duplicate common keys are included once in the union, with equal values. This schedule is polynomial in n, has O(n) labels and O(n) keys, all of arity <=3.

**Local A (lower-to-upper compatibility).** Choose a bit a. Use gluing scalar g=d_a. Define Z_0=Y_0 join U in L_g; its upper-coordinate representative is

    Z_0=p_0+span(beta_0,g alpha_0+alpha_1)=Y_0+X_0^a.

For i>=1 define Z_i=X_i+Y_i in upper coordinates. Then U<=Z_i in the glued lattice for all i>=1, since its image modulo p_i is alpha_i+alpha_(i+1), unchanged by the twist. For every j, Z_0 contains X_0^j exactly when j=a, otherwise their meet is p_0.

Publish the following fixed keys, in addition to the singletons:

- For each triple (z,P,Q) in (Z_0,Y_0,U) and (Z_i,X_i,Y_i) for i>=1, publish rho(z,P), rho(z,Q), rho(P,Q), rho(z,P,Q). The identities of a primal join give exact common information in the dual: H(z|P)=H(z|Q)=0 and I(P;Q|z)=0. This follows directly by the modular height valuation and the fact z=P join Q. These rank keys explicitly verify all three equalities.
- For i>=1 publish rho(Z_i,U), making Z_i determined by U.
- For both j publish rho(Z_0,X_0^j). The conditional rank of Z_0 given X_0^j is zero for j=a, and two for j!=a (both X_0^j have dimension n−1, their respective meets with Z_0 have dimensions n−1 or n−2).

All these A values depend ONLY on a, not t. To see the only mixed lower pair, Y_0 meet U=0 because Y_0 meet M=p_0 and U not in p_0. Its join Z_0 has dimension n for either g; its rank keys are fixed by these dimensions and containment. All i>=1 calculations are constant. All root singleton ranks coincide; the two root conditional ranks specify the bit a independently of which upper slope was chosen.

**Local B (upper-coordinate cyclic compatibility).** For EACH j make the following distinct labeled elements, writing X_0=X_0^j for that diagram and using i=1,...,n-1, with i+1 interpreted cyclically:

    P_i^j=X_i+X_(i+1),       Q_i^j=Y_i+Y_(i+1),
    C_i^j=P_i^j intersect Q_i^j,
    L^j=sum_(i=1..n-1) C_i^j,
    D^j=Y_0+Y_1,             H^j=D^j intersect L^j,
    S^j=X_1+H^j.

All these operations are ordinary upper-coordinate subspace operations. Each adjacent sum contains q_(i+1), and C_i^j also contains q_(i+1), so its meet is in F. Explicitly, putting d_k=1 for k!=0 and d_0=d_j for this diagram, calculation modulo q_(i+1) gives

    C_i^j=q_(i+1)+span(d_(i+1) beta_i+beta_(i+1)).

Indeed the two spanning vectors of P_i^j modulo q_(i+1) have alpha_(i+1) coefficients 1 and d_(i+1), respectively; their combination canceling this coordinate spans the stated intersection with Q_i^j. The n−1 resulting beta directions along the path 1,2,...,n−1,0 are independent. Their span identifies all beta_1,...,beta_(n-1) modulo that span and beta_0=d_j beta_1. It follows that

    H^j=q_1+span(beta_0+d_j beta_1),
    S^j=q_1+span(beta_0+d_j beta_1, beta_1+alpha_1).

These are in F. Modulo q_1, X_0^j has its extra direction beta_0+alpha_1. Thus X_0^j<=S^j iff d_j=1; otherwise their meet is p_0, also in F. In dual rank convention this gives

    H_rho(S^j | X_0^j) = 0 if j=t, and 2 if j!=t.      (B-endpoint)

Publish the following fixed B keys for BOTH j, together with singleton ranks:

- P_i^j with each X_i,X_(i+1); Q_i^j with each Y_i,Y_(i+1). The sums are rank-determined by each relevant child label in the dual convention.
- (P_i^j,Q_i^j) and (C_i^j,P_i^j,Q_i^j), so C_i^j is determined by the two P,Q labels (the primal meet gives the exact dual join rank).
- (L^j,C_i^j) for every i; (D^j,Y_0) and (D^j,Y_1); (D^j,L^j) and (H^j,D^j,L^j); (S^j,X_1) and (S^j,H^j).
- (S^j,X_0^j) giving both B-endpoint conditional ranks.

Each meet used in these observed keys is either a comparable-element meet, one of the explicitly described upper-coordinate intersections, or that same meet with an already equal element adjoined. All stay in F. Hence B depends ONLY on t, not on a or the gluing scalar g. All shared A/B keys are compatible, because the two profiles are restrictions of the SAME full lattice rank profile for the specified a,t and g=d_a. All ranks are computed by the displayed formulas or polynomial K-linear elimination on dimension 2n, without enumerating lattice elements or a full rank table.

## 3. Complete paired paper law and original positive witnesses

Use the original symbolic symmetric U_(2,3) tower verifier, depth k=n+1, binary ambient bound h=4n. Its public key schedule is the union of the two lists above, with publicly designated A/B portions and common metadata. All certificate caps are fixed uniformly by the polynomial compiler in Section 4 (take a sufficiently large public polynomial cap; no claim under a smaller cap). Draw two independent fair bits b,a and set t=a xor b. Publish the entire scheduled union A_a,B_t, using g=d_a as specified above. No rejection, success-conditioning, probabilistic oracle or extra random object is needed. This is a mathematical definition of all four tapes at each n, NOT executed source sampling.

For b=0 we have t=a, hence g=1. All elements are in the untwisted lattice inside V. Their K-annihilators, restricted to GF(2), are an explicit full original positive witness in dimension 4n. They realize every published key, including both root endpoints and all decoy diagram labels, without requiring recovery of any particular planted bases.

For b=1, t!=a and g=c. The observed ranks are still a real base polymatroid by modularity of L_c, but the selected root X_0^a has the positive B-endpoint gap two. Section 4 constructs a full original negative witness on every such tape. Exact equality of BOTH local distributions follows because a is fair in each branch, t is fair in each branch, and the complete A and B values (including fixed schedules/common metadata) depend only on their respective bits. Joint laws deliberately differ. This is genuinely growing observation support, but only two random bits in the whole law; neither entropy growth nor average-case hardness is asserted.

## 4. Native growing tower contradiction by nested partition refinement

Use the previous compiler on m=n+1 atoms, root v={omega,1,...,n}, w={omega}, u={1,...,n}. Its contracted virtual forms X[S] and disjoint-partition relations are exactly those of the original depth-m tower. Denote the contracted rank by q; retain all observations throughout. We prove that whenever the following exact A/B rank equalities hold, every real tower must satisfy H_rho(S^a | X_0^a)=0. Only observed keys of Section 2 are used as base rank values.

Start K0={X_0^a[v]}. Add Z_0[v] at zero increment, since A determines it. Split v=w disjoint-union u, introducing Y_0[w], U[u]. The exact common-information A triple has Delta=0. The independent single-cell-refinement lemma therefore says that adding these observations gives zero conditional mutual rank with the full root E[v] given K0. For each i=1,...,n-1, let A_i={1,...,i}, B_i={i+1,...,n}. Split u=A_i disjoint-union B_i, introduce X_i[A_i],Y_i[B_i]. Before each split add Z_i[u] at zero increment, determined by U[u]. Its exact common-information error is zero. Each step refines precisely the remaining suffix cell of the current partition, leaving all older cells intact. Thus the original compiler applies to all n splits. Let K_fin be the union of all retained observations. The conditional mutual-rank chain rule gives

    I_q(E[v];K_fin | K0)=0.

For the selected j=a suppress superscripts. Let T_i={i+1} for i=1,...,n-2, and T_(n-1)=w union B_(n-1). These disjoint sets partition v minus A_1.

For i<n-1, P_i is determined on A_i and A_(i+1) by X_i and X_(i+1), respectively. Since A_(i+1)=A_i disjoint-union T_i, reversible partition relations determine P_i[T_i]. Likewise Q_i is determined on B_i and B_(i+1), and B_i=B_(i+1) disjoint-union T_i determines Q_i[T_i]. For the final i=n-1 use the known X_0^a[v] and X_(n-1)[A_(n-1)] to determine P_(n-1)[T_(n-1)], and Y_0[w],Y_(n-1)[B_(n-1)] to determine Q_(n-1)[T_(n-1)]. The B keys therefore determine C_i[T_i] and then L[T_i] at every i. Recombine disjoint T_i to determine L[v minus A_1].

D is determined on w and B_1 by Y_0 and Y_1, so it is determined on v minus A_1=w disjoint-union B_1. The H label is determined there by D,L. S is determined by H on v minus A_1 and by X_1 on A_1. Recombine the two disjoint pieces to determine S[v]. Every statement is zero conditional rank under q, derived from the exact published base functional rank equalities, reversible partition identities and conditioning monotonicity. Hence H_q(S[v]|K_fin)=0. Since K_fin contains K0 and the full root has zero conditional mutual rank with K_fin, the chain identity implies

    H_rho(S^a|X_0^a)=H_q(S^a[v]|K0)=0.

On negative tapes B-endpoint instead says this conditional rank is two. Expanding the rank deductions and the compiler's contraction into original structural/insertion constraints and the observed equalities yields a normalized rational Farkas contradiction, dividing by the gap two. There are O(n) splits, O(n) disjoint recombinations and polynomial-size atom descriptions and BDD keys. By the established compiler, proof synthesis takes polynomial time and yields a polynomial-size original negative witness with the chosen adequate cap. No extra lattice oracle or special-case verifier is used. Every other bounded accepted rational contradiction remains a valid original witness. This is a constructive proof recipe, not generated proof bytes or empirical validation.

## 5. Genuine growing support lower bound for ALL original negative witnesses

This source has a property the fixed six-cross controls lacked. By Haiman's Section 3 and the GF(4) extension preceding Corollary 7, any fewer than n elements of L_c generate a sublattice having a K-linear realization. We need the dimension-preserving version for these sublattices, not an arbitrary unweighted embedding: Haiman's skeleton omission argument places every such generated sublattice in the union omitting one atom/coatom block pair, and moves the unique twist to that omitted seam by a diagonal coordinate change in I. On the remaining blocks the lower/upper identification then agrees with the untwisted one. Explicitly a non-coordinate atom of the affected rank-two seam [p_i,M] belongs only to the lower block and the omitted [p_i,r_i] block; any other upper block meeting that interval contains only fixed coordinate elements there. Thus the remaining union embeds using its untwisted coordinate blocks, preserving dimension; the diagonal change also preserves dimensions. This is the coordinate realization underlying the cited deletion-of-blocks claim. No every-proper-sublattice assertion over the non-prime field is required.

Consequently any restriction of the full dual profile to fewer than n distinct observation LABELS is GF(2)-representable in dimension 4n, by annihilators of this dimension-preserving K-realization. Now take ANY accepted original negative certificate (arbitrary rational proof, not required to use our nested diagram), and let J be the union of base labels of the observed equality keys it actually uses. If |J|<n, realize that restriction by those binary subspaces and assign zero subspaces to all other base labels. The resulting arrangement defines a valid REAL tower at ALL depths, satisfying every observed equality actually used by that certificate, and all original structural/link constraints. Evaluating the purported normalized contradiction would give 0<=-1, impossible. Therefore every accepted negative witness on these tapes uses base observation keys involving at least n labels. Since every published nonempty key has arity <=3, at least ceil(n/3) distinct nonempty observed base equality keys must occur. This lower bound is independent of declared proof depth, auxiliary key sizes, proof-search strategy and any original certificate cap.

This is a genuine necessary support theorem, not just a long planted proof. It prevents the constant-observation-support LP shortcut from producing a negative witness in this source. It does NOT prove a lower bound on time to find the required support; and the support bound concerns the original proof, not the number of ranks needed merely to distinguish branches.

## 6. Attack-first conclusion and research decision

The COMPLETE paired law is still deterministically publicly invertible on every tape. The A root conditional rank pair identifies a; the B endpoint conditional rank pair identifies t. When a=t reconstruct the explicit untwisted K-coordinate elements and their binary annihilators. When a!=t compile the publicly specified nested partition derivation of Section 4 for j=a. The public key schedule and known coordinate construction suffice; no enumeration of hidden group elements, generic subspace realization or implicit LP is required. In either case verify the entire original witness. Polynomial full any-witness recovery succeeds with probability one on the unconditioned four-tape law, for the adequate public cap. A quantum attacker can run exactly the same algorithm. The source is not independent average-case hardness, and minimal proof support is not complexity evidence.

**Disposition:** retain this growing matched source as a structural reference (REJECT as an independent hardness mechanism). It establishes that exact local matching, polynomial unconditional generation of both complete witnesses, real base feasibility of negative tables and necessary unbounded observation support can hold simultaneously in the original tower. The source's public root choice and explicit known diagram expose the inverse. Do not iterate fixed Haiman cycles, change n or field, concatenate the four tapes, or add arbitrary label permutations to claim a new mechanism.

The remaining decision-changing target is a native varying-overlap source where the genuinely required global diagram is not publicly prescribed or selectable from polynomially many explicit constructors, where BOTH full laws are naturally nontrivial, and where any alternative rational contradiction or binary realization is screened. Merely hiding a cycle, substituting a mature group-action/CSP assumption, or randomizing the known gluing coordinates is not enough. This family completes the constructive feasibility step for growing support; deprioritize further tensor proof-format work unless a qualitatively new source mechanism appears. No positive Field 15, samples, code, experiments, stage allocation, expert review or nomination. GLOBAL NO NOMINATION.
