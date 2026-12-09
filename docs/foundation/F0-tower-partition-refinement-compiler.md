# F0 — Symbolic tower partition-refinement compiler and real six-cross transfer

**2026-12-09; X-20261209-tower-refinement-eb636faa. Paper-only constructive research. GLOBAL NO NOMINATION.** Field 15 unmet. This pass resolves the outstanding transfer of the independent-split six-cross derivation in [Cographic square and Abelian entropy rigidity, Section 6](F0-cographic-square-abelian-entropy.md) to a finite depth of the ORIGINAL symmetric U_(2,3) real-polymatroid tower. It also gives a polynomial proof compiler for a specified class of growing disjoint-partition diagrams, without listing exponentially many cube corners. It is not a new unconditional hard source, a proof of minimum depth, or an algorithm for finding arbitrary diagrams. No samples, code, experiments, canonical allocation or external expert review.

## 1. Exact original interface and mathematical motivation

Use exactly the symbolic symmetric tower in [Joint tensor-rank profiles, Section 7](F0-tensor-dual-interface-and-closure-lattice.md). For an explicit base ground set E and public unary depth k, let G_j=E x {0,1,2}^j and z_j be normalized real polymatroid functions at levels 0 through k, with z_0=r. All insertion links are

    z_j(ins_i(U,Y)) = min(2,|Y|) z_(j-1)(U).

The public rank observations fix the required entries of r; unobserved values remain free. The unchanged positive witness is any bounded binary subspace arrangement realizing ALL observed ranks. The unchanged negative witness is any bounded normalized rational Farkas contradiction among the original structural inequalities, links and observed equalities. Its BDD key format and nonnegative multiplier/zero-coefficient/RHS -1 checks remain unchanged. No entropy assumption or integer-rank assumption on z_j is made.

Prior art: Bérczi et al., [Interaction between skew-representability, tensor products, extension properties, and rank inequalities](https://arxiv.org/html/2507.10709v1), Lemma 4.1 on minor preservation (matroids), Theorem 5.16 on real fractional modular extendability, and Lemmas 7.14–7.15 on the cographic square. The related [STOC 2025 paper](https://doi.org/10.1145/3717823.3718152) studies submodular coupling. The proof below explicitly works with real contracted polymatroid functions and uses only original rank constraints. It does NOT assume that the higher tower has a unique matroid rank function, that a binary matrix minor has the same ranks over every field, or that the original tower forces arbitrary binary dependencies. Khazaei's [six-cross entropy inequality](https://arxiv.org/abs/2608.09543), Theorem 8, Eq. (18), and underlying six-cross element calculation in Theorem 3 were inspected in the [author-uploaded full article](https://www.researchgate.net/publication/412114167_Separating_Abelian_and_Homomorphic_Entropy_Cones). Their underlying group/lattice identity and inequality are prior art; the contribution here is their constructive transfer into the original real tower. The finite preprint counterexample has not been independently audited. Targeted literature intake did not establish priority for the compiler; no literature-first claim.

## 2. Cube contraction produces disjoint-subset virtual forms

Let m>=1, k>=m, and use the level-m prefix. The following theorem holds for arbitrary real r, not only subgroup or entropy profiles. Use a public atom set J=[m]. For each i in J let c_i be the binary corner with precisely its ith coordinate equal to one. Write X@p for a copy of base set X at a grid point p. Let C consist of all full E copies on binary corners other than these m one-hot corners. Define the auxiliary contracted rank notation

    q(A) = z_m(C union A) - z_m(C).

This is a normalized monotone submodular function on the remaining keys (allow keys already in C, which are loops). It is only an abbreviation in a proof: each occurrence is to be replaced by the two actual original z_m terms. In particular no new rank oracle or additional negative verifier is introduced.

For a subset S of J let f_S have coordinate 2 for i in S, zero elsewhere, and write X[S]=X@f_S. We prove the following properties:
1. For nonempty S, q(X[S])=r(X). For S empty the rank is zero.
2. A form X[S] is rank-determined by the copies X@c_i for i in S, and every such X@c_i is rank-determined by X[S] and the copies at the other i in S. Here determined means conditional rank zero under q, and therefore continues to hold with any additional conditioning.
3. Observations supported on disjoint atom blocks are rank-additive, even for different base sets and arbitrary collections of forms on each block.
4. For nonempty disjoint A,B, every pair of X[A], X[B], X[A union B] has rank 2r(X), and their triple has the same rank. Thus any two determine the third. This is the disjoint-partition rule. When one set is empty the corresponding form is zero and the other two are identical.

### 2.1 Corner independence and compressed contraction

Successive insertion links give every rectangular box X x product Y_i rank r(X) product min(2,|Y_i|). In particular all binary corners together have rank 2^m r(E), and each full corner rank r(E). The removed corner set C has a disjoint decomposition into the all-zero corner and boxes indexed by the positions i<j of the first two ones: the prefix through j is fixed, and the remaining binary coordinates are free. Thus subadditivity gives

    z_m(C) <= (2^m-m) r(E).

The reverse inequality follows by adding the m remaining full corners and using the full cube rank. Hence the m one-hot full corner blocks together with C have additive ranks. For disjoint blocks with additive ranks, every restriction to sub-blocks also has additive rank: the nonnegative defect h(A)+h(B)-h(AB) is nondecreasing when either set is enlarged, by submodularity. Induct on the number of blocks. This proves for all base subsets X_i that q(union_i X_i@c_i)=sum_i r(X_i). No enumeration of all 2^m corners is needed in this proof.

### 2.2 Face recovery and independence of disjoint supports

For a general grid point p, its binary face consists of the binary corners obtained by replacing every coordinate 2 by 0 or 1. The full face (allowing all three values at those coordinates) and its binary corners have equal rank on any base set X by the box formula. Thus X@p is determined by all its X corner copies. Conversely X@p and all but any chosen corner of that face determine the chosen corner. To see this, split the face at one variable coordinate: the opposite half-face point is determined by its binary corners, and the two half-face points and the original face point form an axis line. Any pair on that line determines the third, by the original U_(2,3) rank links. Recover the selected half-face point and repeat until the chosen corner is reached. This proof takes at most m such steps; when there are no variable coordinates the claim is immediate.

The surviving corners of f_S are exactly c_i for i in S. All others lie in C, so the two determination statements follow. For nonempty S choose any surviving corner i. The upper rank bound is q(X[S])<=r(X), since z_m(X[S])=r(X) by singleton insertion. For the lower bound condition additionally on the other surviving corners: recovery of i and their rank additivity imply H_q(X[S]|union_(j in S-i) X@c_j)>=r(X). This proves the claimed rank equality. More generally, if i is outside a set of conditioning atom copies, the same lower bound holds even if one conditions on ALL full corner copies other than i. In particular a grid point with exactly one surviving corner is rank-equivalent to that corner for every X.

Any collection of forms supported within an atom block is determined by the full corner copies in that block. Disjoint blocks of full corners have additive ranks. Adjoin the forms to the corresponding blocks at zero increment and use restriction of additivity as above. This proves property 3.

### 2.3 Arbitrary disjoint-partition dependence requires submodularity

A single coordinate split of f_S shows that any pair of X[S], X[S-i], X@c_i determines the third: the face point with ith coordinate fixed to one has exactly the single surviving corner i, so it is rank-equivalent to X@c_i. Therefore X[A union B] is determined by X[A] and the singleton corner copies for B, by adding one atom at a time. It is likewise determined by X[B] and the singleton corner copies for A.

For nonempty disjoint A,B set U=X[A] union (union_(i in B) X@c_i) and V=X[B] union (union_(i in A) X@c_i). By property 3,

    q(U)=(1+|B|)r(X), q(V)=(1+|A|)r(X),
    q(U union V)=(|A|+|B|)r(X).

The last equality holds because the union contains all singleton copies and the two forms are determined by those copies. Both U and V determine the three forms X[A], X[B], X[A union B]. Adjoin all three to each at zero increment, then apply submodularity to the enlarged U,V. Their intersection contains all three, and their union still has the stated rank. Hence the triple has rank at most 2r(X). The pair X[A],X[B] already has that rank by disjointness. For X[A] and X[A union B], condition on all full corners in A, and recover a corner i in B by the face recovery argument given all other full corners. The conditional rank of X[A union B] is at least r(X); its marginal rank is exactly r(X). It is therefore additive with X[A], which is determined by the A corners. The other pair is analogous with A,B exchanged. Thus every pair has the triple rank and determines the third. This proves the disjoint-partition rule for arbitrarily large disjoint sets, not just coordinate lines. Merely peeling coordinate lines from two known forms would not justify this step.

## 3. Quantitative single-cell refinement splits inside the original tower

Use a supplied sequence of partitions Pi_0,...,Pi_l of J, starting with Pi_0={J}. Begin observations C0 on the root form v=J. At each step choose a nonempty parent form f that is a union of current partition cells, with an observed base label z already present at that form. Choose children a,b disjoint nonempty with union f, such that exactly one current cell M is split into two nonempty pieces M_a=M intersect a and M_b=M intersect b; all other current cells are either contained in one child or outside f. Refine the partition by this split. Previously used forms must be unions of current cells (automatically true if all were introduced by previous splits). Add D=P[a] union Q[b] to the old observations K0, keeping all previous observations. The chosen root v stays present in the conditioning interface. No claim is made for splits of several cells at once.

Define Delta_r(z;P,Q)=H_r(z|P)+H_r(z|Q)+I_r(P;Q|z), as in Khazaei and the prior independent-split lemma. Then

    0 <= I_q(E[v];D|K0) <= Delta_r(z;P,Q).                 (R)

For the upper bound on H_q(D|K0), use z[f] already in K0. The disjoint-child rule gives q(D)=r(P)+r(Q) and determines z[f] from z[a],z[b]. Thus

    H_q(D|K0)<=H_q(D|z[f])
      <=r(P)+r(Q)+H_r(z|P)+H_r(z|Q)-r(z).

For the lower bound on H_q(D|K0 E[v]), condition instead on the full observation copies E[M'] for every current cell M' in Pi. Denote this family by K. It determines ALL old forms and the root by disjoint unions. Given K, P[a] is rank-equivalent to P[M_a]: the other pieces of a are known full old cells, and the disjoint-partition rule works in both directions. Similarly Q[b] is equivalent to Q[M_b], which is equivalent to Q[M_a] because E[M] is in K. Hence

    H_q(D|K)=H_q((P union Q)[M_a]|K)=r(P union Q).

The last equality holds since E[M_a] and E[M] form an additive pair (property 4 for M_a,M_b); the joint pair is supported in M and so is additive with the full copies of all other disjoint old cells. Restrict additivity to (P union Q)[M_a]. Since K determines K0 and E[v], conditioning on K cannot increase the conditional rank, proving the desired lower bound. Subtract the bounds. The result is I_r(P;Q|z)+H_r(z|PQ)<=Delta_r(z;P,Q) by monotonicity of conditioning and nonnegativity. Nonnegativity of the left-hand side is submodularity. This is the previous independent-split mechanism now proved entirely inside the original symmetric tower, with a precise combinatorial condition in place of arbitrary auxiliary-vector independence.

Use the chain rule to sum (R) over all splits, with no exact common-information assumption. A subsequent finite calculation using disjoint union identities (and their reverse directions) and base conditional-rank error bounds yields an upper bound on the final conditional rank of a chosen root observation. Therefore such a supplied diagram is a native certificate-synthesis language for global interacting constraints. This is NOT a restriction on acceptable original negative witnesses; all bounded rational Farkas certificates remain permitted.

## 4. Explicit eight-atom six-cross diagram

The following eight atom names are abstract distinct labels, not random group elements:
J={omega,r1,r2,r3,s1,s2,s3,s4}. Use these exact virtual forms (the Aij/Bij etc names refer to forms, not base variables):

    v=J, u=J minus {omega}, w={omega},
    R={r1,r2,r3}, S={s1,s2,s3,s4},
    A12={r1},       B12={r2,r3},
    A34={r1,r2},    B34={r3},
    A13={s4},       B13={s1,s2,s3},
    A24={s2,s3,s4}, B24={s1},
    A23={r3,s3,s4}, B23={r1,r2,s1,s2}.

Apply the same seven splits, in the same order and with the same base labels/observation sets, as Section 6.2 of the cographic-square note: v to u,w; u to R,S; R to A12,B12; R to A34,B34; S to A13,B13; S to A24,B24; u to A23,B23. All child pairs partition their parent. Their successive split cells are exactly J, u, R, {r2,r3}, S, {s1,s2,s3}, {s2,s3}, respectively. All other old cells remain intact. This is verified by the displayed sets (in particular the seventh split separates s2 from s3; all r cells are already singletons). The final partition has eight singleton cells. Thus (R) applies at EVERY split, with the original retained observations from the earlier table, starting at C0={d,y4}[v].

Define the remaining forms

    Lx={r1,s4}, Ly={omega,r2,r3,s1,s2,s3},
    T2={r2,s2}, T3={s3}, T4={omega,r3,s1}.

Every union on either side of each of the following identities is a union of pairwise disjoint sets:

    Lx=A12 union A13;
    Ly=B12 union B13 union w;
    T2 union A23=B12 union A24;
    T2 union A12 union B24=B23;
    T3 union B23=B13 union A34;
    T3 union A13 union B34=A23;
    T4=B34 union B24 union w;
    T4 union A34 union A24=v;
    Ly=T2 union T3 union T4;
    v=Lx union Ly.

The disjoint-partition rule and its reverse directions therefore implement all the signed six-cross recombinations from the previous independent-split derivation, WITHOUT importing any of the unproved other rank equalities of its auxiliary matrix. Explicitly, the two expressions for each Ti show that the retained C7 determines both xi[Ti],yi[Ti] for i=2,3,4; y4[v] was retained from the root. C7 also determines x1[Lx],y1[Ly]. Apply the base conditional ranks to each Ti, then combine using Ly's partition, giving

    H_q(a23[Ly]|C7)<=sum_(i=2..4) H_r(a23|xi,yi).
    H_q(x1[v]|C7)<=sum_(i=2..4) H_r(a23|xi,yi)+H_r(x1|y1,a23).

The second inequality uses y1[Ly] determined, then x1[Lx] determined and v=Lx union Ly. With the seven (R) bounds and the chain rule on the full root, H_r(x1|d,y4)=H_q(x1[v]|C0) is at most the sum of those seven Delta terms and the displayed endpoint errors. Replacing the sum of the i=2,3 errors by the (possibly larger) Delta_r(a23;{x2,y2},{x3,y3}) gives precisely the full robust Eq. (18) in Khazaei. The proof uses real polymatroid functions; no probability model or group operations for the tower are assumed.

**Consequence.** Conditional on correctness of Khazaei's reported Theorem 8/Proposition 10, the stated sixteen-label homomorphic profile violates this inequality by one bit. It therefore admits NO real symmetric U_(2,3) tower through level eight (and consequently no deeper tower with that prefix). This is an upper bound on obstruction depth, not a proof of the minimum. The reported profile still has every single graphic entropic extension (prior result); real feasibility at depth two/cographic square remains unresolved. The new proof does not assume the previous rank-eight auxiliary factor itself is a matroid minor of any tensor power. Only its specified split and recombination relations are realized. Neither characteristic-dependent rank equalities nor arbitrary GF(2) linear combinations are asserted for the contracted forms.

## 5. Polynomial proof compilation, including growing refinement diagrams

The proof above is not a proposal to enumerate 3^m tensor labels or 2^m removed corners. We record an explicit complexity argument for symbolic proofs. Given an explicit polynomial-size diagram on m atoms, a base observation schedule containing all needed rank keys, and a strict observed gap in an inequality compiled as in Sections 2–3, a full original rational Farkas contradiction can be obtained in time polynomial in the actual diagram, m, base and rank-value bitlength (and submitted only if the original cap covers it).

- Every box equality is derived with at most m original insertion links on successive prefixes, plus the base rank value if observed. Coefficients such as 2^m have O(m) bits. The contraction C rank uses the O(m^2) first-two-one boxes of Section 2.1, subadditivity and the total cube equality. The partial unions of these boxes have polynomial-size ordered BDDs in the public bit order: read a binary corner left to right, record the first-one position, then test the first-two-one pair against the already included pairs; after acceptance the suffix is unrestricted binary. Include the all-zero corner separately. At most polynomially many states/levels are needed. All other corner independence calculations use only the m surviving corner blocks and C, not individual removed corners.
- Face recovery uses at most m opposite half-face boxes and line links, sequentially. Every such box has a direct ordered diagram of polynomial size (base subset membership and one allowed-symbol predicate per coordinate). To show its corner set is present in C plus available one-hot copies, use the public set inclusion; this does not list the corners. The contracted face keys are C plus unions of polynomially many explicit cell copies, representable by a trie of their coordinate tuples and a base-label membership table, with a polynomial number of nodes. For local box deductions, adjoining a constant number of rectangular boxes to such keys remains polynomial by the ordinary BDD Apply bounds. The rank-additivity, closure, disjoint-partition and refinement derivations use only these keys, polynomially many at each step. No arbitrary repeated products or uncontrolled BDD union of many unrelated boxes is needed.
- All conditional ranks are differences and conditional mutual ranks are four-term linear expressions. Nonnegative defect, conditioning monotonicity, conditional subadditivity, telescoping and closure substitutions are linear consequences of the original structural constraints. The additivity equalities use the proved total rank equalities and subadditivity in both necessary orientations. Translate every q(A) into z_m(C union A)-z_m(C); normalization and submodularity of q are literal original differences/inequalities. Use the actual observed base equalities, rather than inventing ranks at unobserved keys. Intermediate derived equalities are proved in both signs. A proof DAG of polynomially many such local linear deductions can be converted to a nonnegative coefficient sum over original constraints by backwards accumulation, with polynomial coefficient bitlength (multiplication along a polynomial-depth DAG and addition over its paths). Divide by the strict positive observed gap to obtain zero total left coefficient for every semantic key and RHS -1. This is precisely the original negative witness syntax, including its semantic BDD key normalization, not merely an alternative decision predicate.

These arguments establish polynomial compilation for the supplied ordered single-cell refinement diagrams and subsequent polynomial-size calculations using disjoint partitions and base conditional-rank inequalities. They do not establish polynomial proof search, a uniform source of strict gaps, a polynomial upper bound for arbitrary tensor obstructions, or acceptance under a tighter externally fixed proof cap. The actual eight-atom proof has a fixed finite number of needed rank keys; its cap can cover the explicit compilation. We have not emitted certificate bytes or run a solver, and no experimental evidence is claimed.

## 6. Disposition and next scientific gate

The original real tower now has a concrete independently motivated homomorphic obstruction at a proved finite depth (conditional on the published separating profile). The key reusable advance is the polynomial, growing-diagram compiler obtained by contracting a compactly described cube and using submodularity to enforce global disjoint-partition relations. It bridges the previous abstract independent-split language and the actual unchanged original verifier; it does not rely on noncommutative operation failure or exact entropy rigidity as a substitute for real infeasibility.

The fixed sixteen-label six-cross profile remains a reference, NOT a source of cryptographic hardness: any fixed public inequality with enough observed keys gives an easily verified proof template, and prior fixed-support sections apply. Do not iterate minimum-depth optimization, enlarge the same template, or count this as an admitted candidate. The remaining constructive objective is a naturally growing family of genuinely coupled local observations/partition-refinement diagrams whose strict gaps and matching positive arrangements are generated by a complete bounded unconditional law, without an exposed polynomial collection of proof constructors or an assumed known search problem. The original verifier must accept every bounded rational contradiction, not just diagrams. Field 15 requires a positively justified independent average-case mechanism; neither growing depth nor the existence of short supplied proofs suffices. No quantum hardness evidence, complete matched source, admission, stage allocation, samples, code or experiments. GLOBAL NO NOMINATION.

**Follow-up growing source:** [Haiman twisted modular-lattice profiles](F0-haiman-growing-matched-lattice-source.md). Haiman GF(4) twisted modular-lattice dual profiles give an unconditional growing exact matched two-bit source: fixed A/B schedules of O(n) rank keys of arity <=3, binary positive annihilators in the untwisted case, and original depth-(n+1) tower Farkas negatives by nested partition refinement. The dimension-preserving missing-block realization implies EVERY negative certificate uses >=n base labels and >=ceil(n/3) observed keys, regardless of depth or proof syntax. Public A/B root tests and explicit constructors nevertheless give full deterministic inversion on every tape. REJECT as hardness, retain growing-support source reference; no Field 15.
