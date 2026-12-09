# F0 — Exact cographic-square feasibility and Abelian entropy rigidity

**2026-12-09; X-20261209-cographic-square-13a62025. Paper-only constructive research. GLOBAL NO NOMINATION.** Field 15 unmet. This pass resolves the exact entropic version of the non-graphic tensor question raised in [Homomorphic entropy and quadratic charts](F0-homomorphic-entropy-tensor-and-quadratic-charts.md), and proves an exact equivalence for the real depth-two verifier of [Joint tensor-rank profiles](F0-tensor-dual-interface-and-closure-lattice.md). Neither result establishes a hard source, a real-polyhedral contradiction for the Khazaei profile, or an admitted primitive. No samples, code, experiments or external expert review.

## 1. Independent mathematical motivation and distinctions

Let E be an arbitrary finite base ground set and r a normalized real polymatroid on E. Write F={0,1,2}, t(Y)=min(2,|Y|), and L=F x F, viewed as the nine edges of K_(3,3). Let c be the rank function of its cographic matroid N=M*(K_(3,3)). For real set functions distinguish:

- A **symmetric square** consists of normalized real polymatroids z_0=r, z_1 on E x F, z_2 on E x F x F, satisfying all insertion links in the original depth-two tower: z_j(ins_i(U,Y))=t(Y)z_(j-1)(U), for every U,Y and each insertion position.
- A **cographic product** is a normalized real polymatroid p on E x L satisfying p(X x S)=r(X)c(S) for every X subset E, S subset L.
- An **exact entropic** product or square requires its top rank function to be the joint Shannon entropy of one finite family of discrete finite-alphabet random variables. The lower levels of a square then arise as entropy functions by restriction. This is stronger than real-polymatroid feasibility, and not the same as almost-entropic feasibility or existence of a bounded binary positive witness.

These definitions also apply to an incomplete public rank profile by existentially quantifying the unobserved values of r, without restricting the original positive verifier. The original negative verifier remains arbitrary bounded rational Farkas contradictions over the specified real polymatroid tower; exact entropy infeasibility is NOT automatically an accepted negative witness.

Prior art: Bérczi et al., [Interaction between skew-representability, tensor products, extension properties, and rank inequalities](https://arxiv.org/html/2507.10709v1), Lemmas 7.14–7.15 identify the unique MATROID tensor square of U_(2,3) with M*(K_(3,3)) and obtain a one-way matroid consequence. Fu, Ma and Wang, [Represented Tensor Products of Binary Matroids](https://arxiv.org/abs/2609.29227), 24 September 2026, Main Theorem and introduction, classify represented binary products and explicitly recover the cographic square. These are not assertions of uniqueness for a normalized arbitrary real polymatroid or a converse for the all-insertion verifier. Padró, [Tensor Product of Polymatroids and Common Information](https://arxiv.org/abs/2502.06714), abstract, obtains common-information extensions from one U_(2,3) factor. Matroid partition representations and generalized quasigroup equations are established connections: [Matroid representations by partitions](https://doi.org/10.1016/S0012-365X(99)00047-7) (abstract checked), [Matroidal Entropy Functions](https://doi.org/10.3390/e23030323) (discussion of U_(2,3) and Latin squares), and [Encyclopedia of Mathematics, Quasi-group, systems of quasi-groups and functional equations](https://encyclopediaofmath.org/wiki/Quasi-group), general mediality. The latter already states the classical six-operation isotopy theorem. The elementary normalization proof below makes the simultaneous compatibility of all base observation partitions explicit. Targeted literature search did not establish priority for the combined real/entropic profile theorem; do NOT claim a literature-first discovery.

## 2. Real square if and only if real cographic product

**Forward direction.** Fix any base subset X and write a=r(X). The function s(S)=z_2(X x S) on the grid is normalized monotone submodular. By the insertion links, every single cell has rank a, every pair of cells on one row or column has rank 2a, its whole line has rank 2a, and the full grid has rank 4a. No integrality or a>0 is assumed.

Adding the third cell of a line whose other two cells are already present does not increase s, by submodularity and the equal pair/line ranks. Equivalently, if the missing cells are viewed as a subgraph of K_(3,3), the operation deletes an edge incident to a vertex of missing degree one.

A subset B of edges is a cographic basis precisely when its complement is a spanning tree of K_(3,3). Repeatedly delete leaf edges of that tree. The line-completion rule shows s(B)=s(L)=4a. If I is any cographic independent set, extend it to a cographic basis B. Subadditivity gives

    4a = s(B) <= s(I)+(4-|I|)a <= 4a,

so s(I)=|I|a. This lower/upper argument uses only original polymatroid constraints and the stated insertion equalities, not integer ranks.

For arbitrary S, the missing graph H=L minus S has c_H connected components (count isolated vertices). Choose c_H-1 edges T from S that join those components as a tree; this is possible because the whole graph is connected. Let I=S minus T. Its complement H'=H union T is connected, so I is cographic independent and has cardinality c(S)=|S|+1-c_H. Each T-edge is a bridge of H'. Every bridge of a connected subgraph of K_(3,3) has at least one acyclic side: otherwise the bridge separates two vertex-disjoint cycles, requiring at least eight vertices in a bipartite graph. The acyclic side is a tree, possibly an isolated vertex after deleting the bridge. Pruning its leaf edges therefore eventually deletes the bridge. Consequently starting with the missing graph H', valid line completions can delete ALL T-edges (possibly additional edges too). Formally, each such bridge belongs to no subgraph of minimum degree at least two, since such a subgraph containing it would need a cycle on each side. The iterative leaf-pruned core therefore excludes T. Hence s(S)<=s(I), and monotonicity gives equality. We conclude

    z_2(X x S)=a c(S)  for EVERY X,S.

Thus z_2 itself is the required real cographic product.

**Reverse direction.** Let p be any real cographic product. Average it over the finite group of row permutations, column permutations, and interchange of the two axes (at most 72 automorphisms of K_(3,3)), acting trivially on E. The resulting p' is normalized monotone submodular, has all the same rectangle values, and is invariant under these symmetries. This averaging is used only for the REAL feasibility statement.

Define z_2=p', and z_1(U)=p'(U embedded in one fixed slice). By symmetry the same value is obtained for U embedded in any slice in either axis, with the remaining coordinate keeping its labels. Restricting to a slice gives a polymatroid. A full slice E x row has rank 2r(E), and the union of two distinct parallel full slices has rank 4r(E), as can be checked from the cographic rank formula. Whenever disjoint sets A,B of a polymatroid have additive ranks, every pair A' subset A, B' subset B also has additive ranks: the nonnegative defect s(A')+s(B')-s(A' union B') is monotone under enlarging either set by submodularity, and is at most the zero defect of A,B. Hence for ANY U subset E x F the two parallel copies of U have total rank 2z_1(U). For every (e,f) in U, two corresponding cells of its transverse line have rank 2r({e}) and all three have the same rank. Adding the missing third copies of all such pairs changes no rank. Thus the union of three copies of U also has rank 2z_1(U). Together with symmetry, singleton slices and empty sets, these are every level-two insertion link. The level-one links follow from the cographic restriction of each line to U_(2,3). This proves the claimed equivalence, including incomplete profiles. No assertion of entropic closure under averaging is made.

**Original certificate consequence.** The forward proof of each rectangle equality is a constant-size derivation using the original tower links, normalization, monotonicity, submodularity, and the explicit completion rule. Here r(X) can be the variable z_0(X), not a published numerical observation. Every pair/line/total equality is derived by at most two insertion links; each rank-increment or subadditivity step is a nonnegative combination of original inequalities. The basis argument supplies lower and upper signs separately by subadditivity, and leaf completion gives both rank-equality signs. The graph has only nine edges. Thus an arbitrary rational Farkas contradiction for the REAL cographic product with the same base rank observations compiles to an original depth-two tower contradiction by replacing rectangle equalities with these derivations. Structural inequalities on p are simply level-two inequalities. The resulting coefficients and right-hand sides cancel exactly; the normalized RHS remains -1. Explicit X keys or their existing bounded BDDs and fixed nine-cell subsets give polynomial-size symbolic keys. This transformation is polynomial in the actual supplied proof length and public bitlength, and full acceptance still requires the original cap to cover the expanded certificate. It is not a polynomial algorithm to find an arbitrary cographic Farkas contradiction, whose implicit variable family can be enormous. The same proof applies to an arbitrary accepted depth-two-prefix proof in a deeper tower; do not infer a minimum depth for a full arbitrary proof.

## 3. Exact entropic square if and only if a finite Abelian coset profile

**Theorem.** A real base profile r admits an exact finite-alphabet entropic symmetric square if and only if r is the joint-entropy profile of cosets of subgroups of a finite Abelian group under a uniform group element. Equivalently, an exact finite-alphabet entropic cographic product with M*(K_(3,3)) exists if and only if such an Abelian coset realization exists. This assertion concerns the complete profile (and hence existence of such a completion for partial profiles). The proof of necessity does not average distributions.

Suppose an exact entropy function on E x L satisfies the rectangle equalities of a cographic product. The forward direction of Section 2 shows that an exact entropic square also has these equalities. At each grid cell p let V_p denote the joint vector of all E variables at that cell, and let V_(e,p) be its e-th observation. For every subset X, the corresponding subvectors have joint entropy r(X) in each cell; in a row or column every pair is independent and every two determine the third, by the pair and whole-line ranks 2r(X). In particular this holds for the full vectors and for each e separately. The four cells in a two-by-two corner rectangle form a cographic basis, so their full vectors are mutually independent: their joint entropy equals the sum of their four entropies.

Here is the finite-support lemma behind the argument. If three finite-alphabet variables are pairwise independent and every two determine the third, then on their supports their relation is a Latin square (or a one-element trivial one). Every pair of supported values occurs, and fixing one input makes the map from the other input to the output bijective, by the other determinism and independence statements. Thus their support cardinalities coincide. For any supported x,y, the output probability at f(x,y) equals the marginal probability of y by independence of x and output, and equals the marginal probability of x by independence of y and output. All these probabilities are therefore equal and every marginal is uniform. This proves uniformity rather than assuming it from a rank value. Apply this lemma to every full-vector row/column and to every single-label row/column. All full cell alphabets have the same finite cardinality; all nine e-observation alphabets for fixed e likewise have a common cardinality, possibly one.

Use names a,b,c,d for the four independent corner variables of the top-left two-by-two rectangle. The full-vector Latin operations on the rows and columns determine the other five cells. With names F,G for the first two row operations, H,I for the first two column operations, J for the last row, and K for the last column, the shared final cell satisfies

    J(H(a,c), I(b,d)) = K(F(a,b), G(c,d)).

The equation holds for EVERY quadruple of supported corner values, not just a subset of positive probability under a correlated law: the four corner full vectors are mutually independent. The same deterministic operations descend to the individual e-observations because the e-observation triples are Latin relations on every row/column. All six full-vector operations and their observation operations may a priori be different and use different alphabets.

**Simultaneous normalization.** Choose any supported corner quadruple as basepoint. Identify the alphabet of the final cell with a set Q and its basepoint with 0. Relabel each corner alphabet by the bijection to Q obtained by varying that corner value alone and fixing the other three at their basepoints. Each such map is a composition of two translations of Latin operations. Relabel each of the four intermediate cell alphabets by the translation to the final alphabet with the other input to its final operation fixed at its basepoint. All these maps send their respective basepoints to 0 and are bijective. They commute with the local observation projections, up to exactly the corresponding bijections on each e-observation alphabet: each component translation descends to an e-observation translation, itself bijective by the preceding support lemma. Therefore after relabeling all nine full alphabets to Q, every cell has the SAME e-observation partition, namely the partition induced by the final-cell projection pi_e:Q->Q_e. The relabeled operations all respect these partitions.

By the definition of the relabelings, each of the six normalized Latin operations is unital with two-sided identity 0. For the inner operations this follows by varying one corner while the other input and the other corners are fixed; for the two outer operations it is precisely the translation defining each intermediate relabeling. The displayed interchange equation is unchanged after these coordinate bijections. Set b=c=0 to conclude J=K. Set c=d=0, a=b=0, b=d=0 and a=c=0 in turn to conclude F=J, G=J, H=K and I=K. Thus all six operations are ONE unital Latin operation *, satisfying the medial identity

    (a*c)*(b*d) = (a*b)*(c*d).

Substituting the identity gives commutativity and associativity; the Latin translations provide inverses. Hence Q with this operation is a finite Abelian group. This argument is the elementary unital case of the classical generalized-mediality isotopy theorem, with explicit simultaneous observation-partition preservation.

Each equivalence relation defined by pi_e is a congruence for the same group addition. Let N_e be its zero fibre. The congruence property and finite-group translations make N_e a subgroup, and every fibre is a coset of N_e: translating x and y by -y preserves equivalence, so pi_e(x)=pi_e(y) iff x-y belongs to N_e. Because the final-cell full vector is uniform on Q, the entropy of its X-subvector is exactly

    r(X) = log_2 |Q : intersection_(e in X) N_e|.

This gives an Abelian realization of EVERY rank, not just individual marginals, and it did not presume that the original underlying normal-subgroup group was Abelian. If r(E) is integral then |Q|=2^r(E), so the produced group is an Abelian 2-group, not necessarily elementary Abelian. The zero profile is included by the trivial group.

**Sufficiency.** The binary-cube sum construction in the previous homomorphic-entropy note realizes every symmetric tower depth for any finite Abelian coset profile. At depth two it uses four independent uniform elements of the Abelian group, with row/column pairwise-independent sums and each e-observation taken modulo its subgroup; for arbitrary inserted subsets the full joint quotient array is uniform on a subgroup, so any two slices are independent and the third is determined. This proves exact entropic square feasibility. Section 2 forward gives exact cographic product feasibility with the same entropy function. No averaging of entropy functions is required for either implication.

## 4. Consequence for the reported sixteen-label homomorphic example

Khazaei, [Separating Abelian and Homomorphic Entropy Cones](https://arxiv.org/abs/2608.09543), 10 August 2026, reports a sixteen-label normal-subgroup profile outside the closed Abelian entropy cone. The paper's six-cross separation and explicit group order are reported results, not an independently audited finite certificate here. Conditional on the correctness of that reported theorem, its profile cannot admit ANY exact finite-alphabet entropic cographic product with M*(K_(3,3)), or ANY exact entropic symmetric U_(2,3) square. This now excludes all exact entropic realizations, not merely the naive noncommutative grid or a common initially chosen group operation. The previous note proves that every SINGLE graphic auxiliary factor admits an entropic product with this profile. Thus there is a concrete one-level versus square separation in the EXACT ENTROPIC setting, derived from independently sourced mathematical structure.

Important limits:

- The original MORPH symbolic negative verifier checks contradictions of REAL polymatroid constraints, not nonexistence of exact entropy representations. An exact entropic obstruction does not imply real infeasibility, or almost-entropic infeasibility. No such transfer, Farkas witness, or uniform minimum-depth bound for the reported profile has been established.
- The six-cross inequality is a known fixed-observation Abelian inequality, not a new average-case assumption. Its violation is a possible mathematical negative witness in a DIFFERENT explicitly sound Abelian-lattice proof language, but it is not an accepted original Farkas certificate merely because the entropy theorem is true. Do not silently change the original verifier. Fixed-template copies/relabelings or larger declared depth cannot justify Field 15.
- The exact entropic equivalence concerns Abelian realizations, not binary subspace realizations: finite Abelian 2-groups can have elements of order greater than two. It supplies neither an original positive section from partial ranks nor an efficient generator of a growing matched negative law.
- Fu–Ma–Wang classify represented products; Bérczi et al. supply matroid theorems; no assertion here that higher tensor powers are regular or that the exact entropy proof applies to approximate Shannon constraints.

## 5. Disposition and decision-changing next step

The real tower question at depth two is now exactly a single cographic product feasibility question; any native rational cographic proof can be lifted to the full unchanged original verifier. The exact entropic version has a complete algebraic characterization, and the reported homomorphic example supplies a concrete conditional separation from one-level graphic extendibility. This is a meaningful constructive structural theorem, not evidence that the full public inverse is hard. The genuinely unresolved step is whether the specific non-Abelian entropy obstruction forces a REAL cographic rank inequality (or whether a real extension exists despite exact entropy infeasibility). Seek an analytic derivation of the six-cross obstruction from cographic polymatroid constraints, or a mathematically explicit counterexample to that transfer. Do not enumerate larger auxiliary factors, use solver timeouts, or launch a fixed-template source campaign. If no such independently motivated variable-support proof and scalable matched source emerges, deprioritize this tensor line in favor of a different native non-additive mechanism. No quantum lower bound or positive Field-15 evidence. No admission, N1 allocation, samples, code, experiments or nomination. GLOBAL NO NOMINATION.

## 6. A constructive real-polymatroid transfer of six-cross via independent splits

**2026-12-09, X-20261209-six-cross-split-5fc9318f.** This follow-up resolves a substantial part of the transfer question: the full robust six-cross inequality is a consequence of real tensor-product constraints for an explicit small auxiliary binary matroid of rank eight. The existing [single-level auxiliary-arrangement verifier](F0-rank-obstruction-search-and-succinct-boundary.md) can use this factor without any entropic or lattice oracle. This is NOT a proof of transfer to the earlier symmetric U_(2,3) tower or to M*(K_(3,3)) specifically. In particular no accepted original depth-two tower certificate for the Khazaei profile has yet been obtained. No generated samples, code, experiments, stage allocation or candidate.

### 6.1 Independent-split lemma, with quantitative error

Let r be any normalized real polymatroid on E. Let M be the vector matroid of a finite publicly specified list of nonzero binary column vectors f in GF(2)^m; repeated columns, if any, are distinct parallel labels. Assume a real polymatroid product p on E x F with all rectangle constraints p(X x Y)=r(X)t(Y), t the ordinary rank of these auxiliary columns. Write X@f for the copy of the base set X at f and write juxtaposition of sets for union. Define conditional ranks H_p(A|B)=p(AB)-p(B) and conditional mutual ranks I_p(A;B|C)=p(AC)+p(BC)-p(C)-p(ABC). All chain rules and inequalities below are identities or consequences of real normalization, monotonicity and submodularity, not assumptions of entropy.

Two useful consequences of the rectangle constraints (compare Bérczi et al., Lemmas 4.5–4.6 in [arXiv:2507.10709v1](https://arxiv.org/html/2507.10709v1)):

- If f belongs to the linear span of a listed set B, then X@f is determined in rank by the union of X@b for b in B. This follows by the equal rectangle ranks, and remains true in any larger conditioning set by submodularity.
- Copies on an independent list of factor columns are rank-additive, even for different base subsets at different columns. Indeed the full E copies have additive rank by the rectangle equality. The nonnegative submodular additivity defect for two disjoint copies is nondecreasing under enlarging either set, so restrictions also have zero defect. Induction proves the assertion for independent lists.

Let W be the span of the factor columns already used in a set C of observations, together with a distinguished root column v. Let f be a nonzero listed column in W, and assume C contains z@f for some observed base label z. Pick a fresh listed column a outside W and a listed column b=f+a. Add the observation set D=P@a union Q@b for arbitrary base sets P,Q. Define the base error

    Delta(z;P,Q)=H_r(z|P)+H_r(z|Q)+I_r(P;Q|z).

No exact-common-information promise is needed for the following inequality:

    0 <= I_p(E@v;D|C) <= Delta(z;P,Q).                 (A)

Proof of the upper bound: a,b are independent, and z@f is determined by z@a,z@b. Therefore

    H_p(D|C) <= H_p(D|z@f)
      = p(D)+H_p(z@f|D)-r(z)
      <= r(P)+r(Q)+H_r(z|P)+H_r(z|Q)-r(z)
      = r(Pz)+r(Qz)-r(z).

For the other conditional rank, choose a listed basis B of W containing only already used columns (including the root if necessary). Add every full observation E@b0 for b0 in B. These determine all old observations, including E@v and E@f. Given these full copies, Q@b and Q@a determine each other, since b=a+f and a=b+f; this holds labelwise by the rectangle span rule. Hence the conditional rank of D given these full copies is exactly r(PQ): reduce D to (PQ)@a, independent from B. Conditioning on the full copies can only decrease conditional rank, so H_p(D|C E@v)>=r(PQ). Subtracting the two bounds gives I_p(E@v;D|C)<=I_r(P;Q|z)+H_r(z|PQ)<=Delta(z;P,Q). Nonnegativity is submodularity. This proves (A) as a finite linear-rank derivation. In particular an exact common-information split (Delta=0) preserves the ENTIRE root conditional-rank deficit, not merely a chosen label value. Each split costs at most its local error, even if the public root and the old constraints are correlated.

### 6.2 Explicit twenty-column factor and full six-cross inequality

Use the sixteen labels and Delta notation from Khazaei, [Separating Abelian and Homomorphic Entropy Cones](https://arxiv.org/abs/2608.09543), Theorem 8, inequality (18), and the algebraic proof of Theorem 3. The [author-uploaded full article](https://www.researchgate.net/publication/412114167_Separating_Abelian_and_Homomorphic_Entropy_Cones) was inspected at these formulas and Section IV. The inequality and the underlying six-cross element calculation are prior art. The new contribution here is a real tensor-polymatroid derivation of the ENTIRE robust inequality using independent splits and a specified auxiliary factor.

Define eight independent auxiliary binary basis vectors v,e1,...,e7. For clarity all lower-case Greek-free form names below (u,w,R,S,Aij,Bij,Lx,Ly,T2,T3,T4) denote AUXILIARY COLUMN VECTORS, not base variables. The factor F has the root v, the fourteen new columns in the following ordered split table, and the five final columns defined below. Its rank is exactly eight since v and each fresh ei are included. Each fresh vector lies outside the span of all previously introduced columns. At each step b=f+a, with f the parent column, a the first child and b the second child. The three right-hand columns specify the base observation label z present at the parent, and the sets P,Q to add at the two children.

| Parent f | First child a | Second child b | z | P | Q |
|---|---|---|---|---|---|
| v | u=e1 | w=v+u | d | {c,q23} | {x4,y1} |
| u | R=e2 | S=u+R | c | {q12,q34} | {q13,q24} |
| R | A12=e3 | B12=R+A12 | q12 | {x1,y2} | {y1,x2} |
| R | A34=e4 | B34=R+A34 | q34 | {x3,y4} | {y3,x4} |
| S | A13=e5 | B13=S+A13 | q13 | {x1,y3} | {y1,x3} |
| S | A24=e6 | B24=S+A24 | q24 | {x2,y4} | {y2,x4} |
| u | A23=e7 | B23=u+A23 | q23 | {x2,y3} | {y2,x3} |

Start with C0={d,y4}@v. Add exactly the indicated observation sets at each step, retaining earlier observations. In particular z@f really is present before each split, regardless of errors in the base rank profile. Let C7 be the final union. The chain rule and (A) bound

    I_p(E@v;C7|C0)
      <= Delta(d;{c,q23},{x4,y1})
       + Delta(c;{q12,q34},{q13,q24})
       + sum_(ij in {12,34,13,24,23}) Delta(qij;{xi,yj},{yi,xj}).

The remaining five listed columns are the following binary linear forms. Their equalities are checked by substitution from the seven split definitions; arithmetic is in GF(2).

    Lx = A12+A13,
    Ly = B12+B13+w,
    T2 = B12+A24+A23 = B23+A12+B24,
    T3 = B13+A34+B23 = A23+A13+B34,
    T4 = B34+B24+w   = v+A34+A24.

In particular T2+T3+T4=Ly and Lx+Ly=v. The factor matrix consists of exactly these twenty labeled columns, with rank computable by elimination. No unspecified representation or enumeration of all vectors is used. It is an auxiliary arrangement of lines over the SAME binary field as the original positive witness in the single-level language.

All final dependencies now follow from the span rule, with no additional rank cost except explicit base conditional-rank errors. Observations in C7 determine x1@Lx (from A12,A13), and y1@Ly (from B12,B13,w). They also determine both x2,y2 at T2, both x3,y3 at T3, and both x4,y4 at T4: for each T use the two displayed expressions and the corresponding base labels on the split table; for the second T4 expression y4 is also present at the root. Thus

    H_p(a23@Ti|C7) <= H_r(a23|xi,yi), i=2,3,4,

where a23 is the BASE observation label. Since Ly is spanned by T2,T3,T4, conditional subadditivity gives

    H_p(a23@Ly|C7) <= sum_(i=2..4) H_r(a23|xi,yi).

Together with the known y1@Ly this bounds H_p(x1@Ly|C7) by that sum plus H_r(x1|y1,a23). Since x1@Lx is known and v=Lx+Ly, the same bound holds for H_p(x1@v|C7). Finally

    H_r(x1|d,y4) = H_p(x1@v|C0)
      <= I_p(E@v;C7|C0) + H_p(x1@v|C7).

The sum of the i=2,3 conditional terms is at most Delta(a23;{x2,y2},{x3,y3}) by nonnegative conditional mutual rank. Combining establishes exactly the robust inequality (18) of Khazaei for every r with a REAL product with the specified factor. In fact one can retain the two conditional terms instead of that last Delta to get a stronger necessary inequality. This is not a new unconditional entropy inequality: the reported homomorphic example violates it. It is a tensor-feasibility implication proved solely with real polymatroid constraints.

### 6.3 Original rational certificate compilation and exact scope

The preceding derivation is constructive in the existing SINGLE-LEVEL verifier of the rank-obstruction note. Use the complete sixteen-label base rank table (or include every rank key appearing in the derivation, including conditioning/basis-rank keys). Specify the twenty columns explicitly as the common auxiliary arrangement and publish their rank function or compute its required entries by binary elimination. For an observed violating profile, expand every conditional rank and mutual rank as its defining linear combination. Every decreasing-condition, conditional-subadditivity, nonnegative-mutual-rank and span-substitution step above is a nonnegative combination of the allowed structural inequalities and rectangle equalities in both signs. The independence equalities follow by subadditivity and the full rectangle additivity equalities, as proved in 6.1. Cancel successive intermediate expressions, substitute the published rank equalities, and divide by the strictly positive final gap. The resulting coefficients are nonnegative rationals with zero left-hand side and right-hand side -1. This gives a finite explicit procedure producing a full ORIGINAL single-level Farkas witness; no entropy verification, lattice-identity oracle, or planted subgroup coordinates are needed. All sets are explicit subsets of the sixteen by twenty labels; the construction has a fixed finite proof-size bound (and polynomial bitlength in numerical observations). In a concrete source the original public cap must include the compiled proof. This derivation is a proof recipe, not a measured generated certificate or independent audit.

Conditional on Khazaei's reported Theorem 8/Proposition 10 and zero-error profile, the full published base rank values have left-hand side one and all right-hand side errors zero. Thus their REAL extension with this rank-eight factor is infeasible, and the compiler yields the rational contradiction with unit gap. The whole base profile is homomorphic and therefore a real base polymatroid admitting every single graphic factor by the previous note. This proves a concrete non-graphic REAL obstruction, not only an exact entropic one. In particular the specified factor cannot be graphic (conditional on the reported counterexample). It does not show that the factor is regular, a minor of M*(K_(3,3)), or a minor of some higher U_(2,3) tensor power with the required rank-transfer proof. Its rank eight already exceeds the rank of the cographic square, so the factor itself cannot be its minor. DO NOT claim any original symmetric-square Farkas witness, minimum tower depth, or general real/entropic equivalence.

The independent-split lemma also gives a reusable proof-synthesis mechanism beyond this fixed identity: a finite additive diagram with m fresh independent splits and a list of specified linear recombinations can be realized by listing its actual columns in a binary space of dimension m+1, rather than materializing all 2^(m+1) forms. Each split uses a base label already present and costs its explicit Delta; each subsequent span dependency and local conditioning error has a direct rank proof. For a polynomial-size supplied diagram and polynomial-size sets/columns, the resulting proof DAG can be expanded into nonnegative coefficient sums over its original constraints in polynomial arithmetic (accumulate coefficients backwards through the DAG; coefficient bitlength grows at most polynomially in its depth and local coefficient bitlength). This statement concerns the specified inference rules, not a compiler for arbitrary lattice identities or an algorithm for finding such a diagram from public data. It preserves any-witness semantics of the single-level verifier, which still accepts ALL bounded rational contradictions, not just this syntax. Fixed support/explicit LP sections remain valid; six-cross with sixteen fixed labels and this fixed factor is a reference obstruction, not a hard generator.

**Revised next target:** genuine growing-support additive diagrams with overlapping local constraints and a naturally arising bounded source of strict rank violations, paired with a nontrivial positive arrangement law. The constructive split mechanism solves proof generation GIVEN a diagram and observations; the independent central-fibre group family, hidden variable diagram selection, complete matched source and positive average-case asymmetry remain unsolved. For the original tower, the real cographic question remains specifically open: seek a direct smaller-factor derivation or a rigorously justified minor/extension transfer, not more depth padding. The present result is mathematical progress toward certificate synthesis, not Field 15 evidence. No samples, experiment, code, canonical stage, expert review or nomination. GLOBAL NO NOMINATION.

**Follow-up (real tower transfer):** [Partition-refinement compiler](F0-tower-partition-refinement-compiler.md). Tower partition-refinement compiler: contract every binary corner except m one-hot corners using O(m^2) first-two-one boxes; real rank constraints force virtual forms for disjoint subsets, their reversible partition relations, and quantitative independent splits when exactly one current atom cell is refined. Explicit eight-atom realization of all seven six-cross splits/recombinations proves full robust inequality in the ORIGINAL symmetric U(2,3) tower through depth 8, conditional real obstruction for the reported Khazaei profile, without claiming minimum depth or a factor minor. Polynomial BDD and rational proof compilation for supplied growing refinement diagrams, not proof search or an unconditional matched hard source. No Field 15. The depth-two question remains open; Section 6's single-level proof and scope are preserved.
