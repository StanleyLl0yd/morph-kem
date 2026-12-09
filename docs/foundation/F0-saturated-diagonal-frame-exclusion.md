# F0 — Saturated diagonal frames: native incompatibility and the one-vector MinRank boundary

**2026-12-09; X-20261209-diagonal-frame-exclusion-1f9d8d62. Paper-only concrete source and attack screen. GLOBAL NO NOMINATION.** Field 15 unmet. This is a new concrete mathematical mechanism within the project, not a claim of literature priority, independent cryptographic hardness, or an admitted primitive. It instantiates the owner-approved [native set-valued exclusion priority](F0-native-set-valued-exclusion.md) using exact saturation of multilinear constraints. No samples, experiments, code, canonical allocation or independent expert review. Frozen planted-TI and historical comparators are not reopened.

## 1. Mathematical mechanism: equality in diagonal slice-rank saturation

Let F be any field, and let D(x,y,z)=sum_(j=1..k) x_j y_j z_j on (F^k)^3. For subspaces U_1,U_2,U_3 with D vanishing identically on U_1 x U_2 x U_3, write d_i=dim U_i. The standard diagonal slice-rank theorem implies sum d_i<=2k. We need the equality case, not just the numerical rank.

**Rigidity lemma.** If sum d_i>=2k, then equality holds, all U_i are coordinate subspaces, and their missing-coordinate sets partition [k].

Proof: extend scalars to a field with more than k elements if necessary. Trilinearity extends the vanishing identity to the extended subspaces; dimensions and the coordinate-support sets are unchanged. Let S be the union of supports of U_1. Choose x in U_1 with all its S coordinates nonzero, possible because at most k proper coordinate hyperplanes cannot cover U_1 over the enlarged field (the zero-dimensional case uses x=0 and S empty). The coordinatewise multiplication map y -> x*y on U_2 has image dimension at least d_2-(k-|S|). Its image is contained in the orthogonal complement of U_3, of dimension k-d_3. Thus

    d_1 <= |S| <= 2k-d_2-d_3.

The assumed lower bound on sum d_i forces equality, including |S|=d_1. The original U_1, contained in the coordinate subspace on S of its own dimension, is exactly that coordinate subspace over F. Repeat symmetrically for U_2,U_3. Missing-coordinate sets cover [k], since a coordinate present in all three would give D(e_j,e_j,e_j)=1. Their sizes sum to k, so they are disjoint. Conversely any such partition gives a vanishing product with sum d_i=2k. This proves the complete equality classification for the specified diagonal form, including F_2. The elementary argument is related to the standard diagonal slice-rank proof, not a claim that the equality observation is new in the literature.

Prior art: Tao and Sawin, [Notes on the slice rank of tensors](https://terrytao.wordpress.com/2016/08/24/notes-on-the-slice-rank-of-tensors/), Lemma 1 and Example 5 give the equivalent zero-product-subspace formulation and the diagonal numerical rank. Karam, [Small Sunflowers and the Structure of Slice Rank Decompositions](https://doi.org/10.4230/LIPIcs.ITCS.2024.67), abstract checked, studies the structure and bounded multiplicity (with appropriate equivalences and field/rank-dependent bounds) of minimal decompositions. Neither result is an average-case recovery theorem for the following paired source.

## 2. Public objects, complete original verifier and native soundness

Use F=F_2, k>=8 a power of two, n=4k, r_1=r_2=floor(k/3), r_3=k-r_1-r_2. Fix the public k-cycle sigma on [k]. Let P act on F^k by P e_j=e_(sigma(j)), extended by the identity on the last n-k coordinates of F^n. Set D_sigma(x,y,z)=D(x,y,P^(-1)z) on F^k.

Public instance: two explicitly represented trilinear forms A,B on (F_2^n)^3 (2n^3 coefficient bits and framing), plus the size schedule. Validate the public dimensions and all encodings. Let latent tags be triples X=(X_1,X_2,X_3) of injective maps F_2^k -> F_2^n, represented by n-by-k matrices. Local tag fibres are

    F_A = {X : A(X_1 x,X_2 y,X_3 z) = D(x,y,z) identically},
    F_B = {X : B(X_1 x,X_2 y,X_3 z) = D_sigma(x,y,z) identically}.

The original verifier accepts either labelled branch:

- Positive: ANY X in F_A intersect F_B, checking injectivity and all k^3 coefficients of both identities.
- Negative: ANY triple K_1,K_2,K_3 of subspaces of F_2^n with dim K_i=n-r_i, specified by bases, such that BOTH A and B vanish identically on K_1 x K_2 x K_3. Check all basis triples and the basis ranks. No hidden source frame, coefficients or planted decomposition is required.

These are polynomial deterministic tests with O(n^2) witness bits. Each vanishing product is a compact native slice-space certificate. For any positive frame X and such K_i, the pullbacks U_i=X_i^(-1)(K_i) have dimensions >=k-r_i, since their codimensions are at most r_i. The identity for A and the rigidity lemma force U_i to be coordinate subspaces whose missing sets S_i' form a partition and have sizes r_i. The identity for B, using P^(-1) on its third argument, forces the missing sets S_1',S_2',sigma^(-1)(S_3') also to partition [k]. Taking complements of the same first two sets gives sigma^(-1)(S_3')=S_3'. This contradicts 0<r_3<k and the single-cycle action. Therefore the two original accepting supports are disjoint on the ENTIRE well-formed public domain. The local upper-set certificates consist of these dimension/coordinate-pattern restrictions on frames, not a learned predicate or assumed proof system. Negative certificates need not enumerate frames.

In particular both local tensors can have the SAME slice rank k on both source branches. The obstruction comes from incompatible saturation patterns, not a numerical rank gap between the two local objects. This is a nonsymmetric trilinear common-frame relation, distinct from the frozen alternating-bilinear planted-TI verifier; its mathematical ingredients are established slice rank and matrix-space rank, so independence must be assessed rather than asserted.

## 3. Exact bounded matched source

Fix a coordinate partition S_1,S_2,S_3 of [k] of sizes r_i, and write K_i^0={v : v_j=0 for j in S_i}. Define the affine family C of trilinear tensors T as follows:

- On the first k-by-k-by-k cube the coefficients are exactly D.
- Outside that cube, a coefficient (a,b,c) is zero if a notin S_1, b notin S_2 and c notin S_3; otherwise it is an independent free bit.

Every T in C vanishes on the product of the K_i^0, because each nonzero diagonal entry has its label in exactly one S_i. Its slice rank is exactly k: the vanishing product gives the upper bound k and the diagonal restriction gives the lower bound k. The number of free bits is exactly

    N_free = n^3 - prod_i(n-r_i) - k^3 + prod_i(k-r_i).

Draw A_0,B_0 independently uniformly from C using these free bits. Draw a fair branch bit b, and three independent base changes G_1,G_2,G_3' in GL(n,2), by drawing n independent uniform binary n-by-n matrices for EACH mode, taking the first invertible one or the identity if all are singular. Consume the entire fixed tape. The fallback probability is <=3(3/4)^n by the invertible-matrix probability prod_(i=1..n)(1-2^(-i))>=1/4; conditional on a successful draw the output matrix is exactly uniform in GL. Thus the product base-change law is within that TV bound of independent uniform GL, but the ACTUAL source below is used without dropping the fallback. Draw h uniformly from [0,k-1] using log2 k bits and set G_3=P^h G_3'. Write T^G for the form T(G_1 x,G_2 y,G_3 z).

Publish A=A_0^G in both branches. For the negative branch publish B=B_0^G; retain K_i=G_i^(-1)K_i^0. For the positive branch publish B=B_0(G_1 x,G_2 y,P^(-1)G_3 z); retain X_i=G_i^(-1)J where J is the first-k coordinate embedding. The two polynomial witnesses pass on EVERY tape including all fallbacks. Total tape length O(n^3) bits; all transformations and verification have polynomial bit cost.

A has exactly the same marginal law in both branches. B does also, because replacing h by h-1 modulo k preserves its uniform law, independently of every other base coin and B_0. This equality is EXACT even for the finite-tape base-change fallback law; no asymptotic or idealization is needed. Conditional on the base changes, the two local coefficient draws are independent. The joint public supports are disjoint by section 2. Each local tensor has slice rank exactly k; B's local diagonal restriction can always be shifted back by a permutation of its third frame. No branch label is exposed by either individual public law. These facts do not establish computational indistinguishability of the pair.

## 4. Honest-source rank loci, uniqueness and full negative-witness recovery from one vector

For a public tensor T, let M_(T,i)(u) denote its bilinear contraction in mode i, an n-by-n matrix linear in u. First work in canonical source coordinates; rank statements are invariant under the invertible base changes. Put r_max=max r_i, and E=[k+1,n] of size 3k. For every fixed u outside the planted K_i of a local tensor, the E-by-E submatrix of its contraction is uniform over binary matrices: at least one active-coordinate coefficient of u multiplies an independent free bit for each exterior pair, and all such collections are independent. This remains true for the permuted B local law, using its own transformed active set. For u in the planted K_i, rank M_(T,i)(u)<=r_j+r_l=k-r_i, since the matrix vanishes on the product of the other two K spaces.

**Uniform high-rank gap.** For a uniform m-by-m binary matrix, the probability of rank <=s is <=4*2^(-(m-s)^2) for 0<=s<=m: count all s-dimensional column subspaces (at most 4*2^(s(m-s)) by the Gaussian-binomial product and the preceding invertibility bound) and all columns within each. Take m=3k,s=2k. Union bound over both tensors, three modes, and all at most 2^n possible vectors gives failure at most

    e_gap = 24 * 2^(n-k^2).

Thus with probability >=1-e_gap under either entire source branch, simultaneously for each local T and mode i its low-rank coefficient locus {u:rank M_(T,i)(u)<=k-r_i} is exactly its planted K_i, while outside it rank is >2k. These are source probability statements, not exhaustive computational checks. On this event every local vanishing-product certificate of the specified dimensions is unique: for any such triple L_i, all u in L_i must lie in the rank locus K_i by its other two dimensions. Equal dimensions force L_i=K_i. For the negative branch, any accepted negative certificate is consequently the unique common triple of subspaces (basis encodings may differ).

For the negative branch, A and B are independent conditional on the common base change. Fix any nonzero u in their common K_i. In the contraction of either tensor, the S_j-by-E and E-by-S_l rectangles are independent uniformly random matrices, even if u has coordinates inside the original planted k-cube: every coefficient used lies outside that cube, and membership of the other index in S_j or S_l makes the coefficient free. Failure of full row rank r_j or full column rank r_l is <=2*2^(-(3k-r_max)), by union bound over nonzero linear combinations of rows or columns. If both rectangles have full rank then contraction rank equals r_j+r_l (upper bound already proved). Moreover the left kernel is contained in K_j and the right kernel in K_l: writing the compression matrix in blocks [[C,D'],[E',0]] with active rows/columns first, equality of total rank to r_j+r_l forces D' and E' to have full respective ranks. The same kernel inclusion therefore follows for ANY rank-saturating contraction, not only those satisfying the sufficient exterior-rectangle event.

The probability that neither A nor B is rank-saturating at this fixed u is <=4*2^(-2(3k-r_max)), using conditional independence. Union bound over all nonzero u and three modes gives

    e_sat = 12 * 2^(n-6k+2r_max).

Both estimates are uniform conditional on the actual base change, so averaging includes all fallback draws. With negative-branch probability at least 1-e_gap-e_sat the following recovery succeeds for EVERY nonzero vector u of ANY one planted K_i.

**One-vector full negative section.** Given a nonzero u with rank M_(A,i)(u)<=k-r_i, the high-rank gap implies u in K_i. Compute both local contractions; choose any attaining rank k-r_i. Denote that tensor by T. Let U_j,U_l be its left and right kernels. They are publicly computed subspaces of K_j,K_l, each of codimension k-r_i. Recover the whole K_i by solving the linear equations

    K_i = {v : T(v,U_j,U_l)=0},

with arguments in the appropriate mode order. Every planted v satisfies these equations. Conversely, for any bilinear matrix that vanishes on U_j x U_l, its rank is at most codim U_j+codim U_l=2(k-r_i)<=2k (delete the two complement blocks, or use the elementary compression rank bound). The uniform high-rank gap therefore excludes every v outside K_i. Then recover

    K_j = {v : T(K_i,v,U_l)=0},
    K_l = {v : T(K_i,K_j,v)=0}

by the same argument: the codimension sums are k and r_i+r_j, both <=2k. Check dimensions and BOTH original tensors on the recovered product, returning only an accepted negative witness. All work after the one vector uses polynomial bit time and no hidden parameter or basis. On arbitrary inputs the final verifier prevents false negative outputs; no success claim outside the proved event.

This is a distribution-specific reduction of full negative-certificate recovery to finding ONE nonzero low-rank coefficient vector in an explicitly given matrix space for A. If the contraction map has nonzero kernel, such a vector is found by Gaussian elimination; otherwise nonzero vectors give nonzero matrices and the task is exactly homogeneous MinRank at threshold k-r_i. Conversely any accepted negative certificate supplies such a vector. The extraction direction uses the public pair and is not an equivalence with standard unstructured MinRank input distributions. On a fair mixture an efficient solver on the induced negative law with success p would give full single-instance accepted-witness success at least max(0,p-e_gap-e_sat)/2. No positive-frame recovery algorithm is implied.

**Full-flattening boundary.** Ordinary mode-flattening ranks of A,B and A+B do not distinguish this source with significant advantage. For each fixed nonzero u and local tensor, either its exterior square is uniform (outside K_i), or its two cross rectangles are independently uniform (inside K_i). In either case its contraction contains at least (k-r_max)*3k independent uniform bits. Conditional on the base changes the independent other tensor cannot increase the probability that the contraction of their sum is zero beyond 2^(-(k-r_max)*3k). The same bound holds for A or B alone. A union bound over all nonzero vectors, three modes and three tensors yields failure at most 9*2^(n-3k(k-r_max)). Outside this event all nine flattenings have rank n. This does not cover contraction-minor algorithms or general tensor invariants. It only rules out this particular rank statistic on the specified exact law.

**Generic costs and quantum screen.** On the negative good event the number of nonzero low-rank coefficient vectors in mode i is exactly 2^(n-r_i)-1. A fixed subspace of dimension r_i+1 meets K_i nontrivially by dimension, so enumerating its nonzero vectors yields a deterministic O(2^(r_i)*poly(n)) full negative-certificate section (verify every proposed result, abort if none). Generic amplitude amplification on n-bit coefficient vectors with the public reversible rank predicate and known good-event fraction costs O(2^(r_i/2)*poly(n)) gates up to polynomial implementation overhead, with bounded success amplification and original-verifier checks. Choose minimum r_i for these upper bounds. These are NOT security estimates, quantum lower bounds or proofs of polynomial-time inversion for growing r_i. In particular known MinRank structural/SupportMinors algorithms may exploit the large linear solution set and two correlated tensors, so treating the above generic search as optimal is unjustified.

## 5. Prior art, independence gate and next decision

The exact paired certificate relation is not just tensor-rank gap decision: both local slice ranks equal k; the cyclic frame condition and common zero-product certificate use the equality structure. But the negative branch is a structured MinRank search with a strong public lifting algorithm, and thus the apparent hardness does not originate from the cyclic incompatibility proof itself. Relevant established and recent work:

- [The complexity of the SupportMinors Modeling for the MinRank Problem](https://doi.org/10.1007/s10623-025-01800-y), 2026, problem definition and abstract/accessible description checked: low-rank combinations of explicit matrices and algebraic modeling are established cryptanalysis, not a new independent hardness mechanism here.
- Liu, Qiao, Tang and Zhang, [The planted tensor problem over finite fields: algorithms and cryptography](https://arxiv.org/abs/2609.31256), September 2026 abstract: a different alternating-bilinear planted isotropic-space relation with noncommutative-rank recovery in the stated large-subspace regime. Its published model and recovery theorem do not automatically apply to this three-mode source. Do not reopen frozen TI or infer a hardness claim from that distinction.
- Bläser et al., [Verifiable quantum advantage based on polynomials with planted structures](https://arxiv.org/abs/2609.39918), September 2026, abstract checked via indexed primary entry and institutional listing: planted independent spaces of cubic polynomials and conditional quantum-advantage verification. This is related zero-subspace mathematics, not a proof of average-case post-quantum hardness of these certificates. Full text/proof audit not performed.
- Chen and Ye, [Partition rank and analytic rank over finite field](https://arxiv.org/abs/2611.30721), 23 November 2026, abstract checked: equivalence up to order-dependent constants. This is not a polynomial algorithm for estimating exponentially small bias, nor a full witness recovery theorem; no rank-gap distinguisher is asserted on this basis.

Disposition: **HOLD as a concrete paper-only mathematical lead / mature rank-based comparator, NOT admitted.** Retain the diagonal equality rigidity mechanism and exact common-frame exclusion theorem, and the one-vector public recovery result. The source meets the bounded unconditional generation, marginal matching and sound native verifier requirements but Field 15 is unresolved/unsupported; it gives no independently justified average-case hardness, no resistance to general MinRank algorithms and no PQ claim. Do not create another parameter campaign for the same rank-based construction. Reopen deeper investigation only on a specific decision-changing mathematical mechanism (e.g. genuinely non-rank-based saturation with a native soundness proof, or a decisive source-specific algorithm/independence result), not on failure of one algorithm or increased size. No experiments, implementation, canonical N1 stage or nomination.
