# F0 — Multiple-mark source lifting and second-certificate sampling

**2026-12-08; X-20261208-multiple-mark-48791a36. Paper-only constructive research and falsification. GLOBAL NO NOMINATION.** Field 15 unmet. No generated instances, implementation, experiment or canonical allocation. This is a general distribution-transfer tool and a fully specified mature mathematical comparator, not an asserted new hardness assumption.

## 1. Why a second mark is different from ordinary planting

The [December sampler intake](F0-2026-12-02-sampler-and-witness-checkpoints.md) and [paired-certificate source design](F0-certificate-pair-source-design.md) require a bounded unconditional witness-bearing generator and the complete any-witness verifier. Consider an independently defined reference law on objects with several certificates. Publishing one certificate may make its original search problem trivial, while finding a DIFFERENT certificate remains a total search problem in some native mathematical settings. Can we generate the latter certificate without solving the reference search problem first? And what distributional comparison would actually transfer evidence?

Motivating literature: Adler and Haber, [The number of cycles in a random 2-factor of a random regular graph](https://arxiv.org/abs/2611.24574), submitted 18 November 2026, introduction, Section 2 and Proposition 7.1 proof checked. They analyze the joint uniformly marked pairing/2-factor law and compare with sampling a factor in a random host graph. A uniformly marked pair is not generally a uniform graph followed by a uniform mark. Johnson and Paquette, [Quantitative Small Subgraph Conditioning](https://arxiv.org/abs/1307.4858), Sections 1.1, 1.3, Proposition 1.9 and equations (64)–(65), give the Hamiltonian marking density and second moment in the pairing model. The multiple-mark bookkeeping below is elementary; its contribution here is an explicit source-design/transfer criterion for original-witness search, not a priority claim.

## 2. Exact multiple-mark transfer and its moment cost

Let Q be a finite reference law on P, V a polynomially verifiable relation with finite canonical witness set W(P), and Z(P)=|W(P)|. For t fixed write (Z)_t=Z(Z-1)...(Z-t+1) if Z>=t, and zero otherwise; (Z)_0=1. Put a_t=E_Q (Z)_t>0. Define D_t as the joint law assigning probability Q(P)/a_t to EACH ordered t-tuple of distinct accepted witnesses of P. This is a definition, not an efficient sampling algorithm. Let D_t^s be its projection to P and the first s witnesses for 0<=s<=t.

Counting extensions gives the exact density relative to D_s:

    R_(t,s)(P,w_1,...,w_s) = (Z(P)-s)_(t-s) a_s/a_t.

It is zero when Z<t. In D_s, the conditional first s marks are uniform given P. The same holds in D_t^s. The complete new verifier may accept any additional witness not equal to one of the public marks; it need not recover the sampled mark. Take A to be any randomized original-verifier success or failure test on the shared public input (including side information whose conditional kernel given the shared public tuple is identical under both laws). Write its conditional probability as f in [0,1]. For p>1, Holder and f^(p/(p-1))<=f yield

    E_(D_t^s) f <= (E_(D_s) R_(t,s)^p)^(1/p) (E_(D_s) f)^(1-1/p),
    E_(D_s) R_(t,s)^p
      = (a_s^(p-1)/a_t^p) E_Q[(Z)_s ((Z-s)_(t-s))^p].

The contribution for Z<s is defined as zero when s>0. These statements also hold for a quantum algorithm with classical input/output and the same public verifier, since its conditional success probability is a number in [0,1]. They are not quantum hardness claims.

Let mu=E_Q Z and X=Z/mu. When mu grows, s,t,p are fixed, and a_s and a_t are respectively comparable to mu^s and mu^t, the moment cost is at most a constant times E_Q X^(s+p(t-s)). In particular transferring negligibility from one public mark to a two-mark witness-producing law via Cauchy–Schwarz needs a polynomial bound on the normalized THIRD moment of the unmarked witness count (and the normalizers); from the unmarked law to two marks the corresponding moment is the FOURTH. A bound on the second moment alone does not justify this step. This is a sufficient quantitative transfer route, not a necessary characterization. Frieze et al., Section 2.3, equation (11), already use single-mark size bias with Cauchy–Schwarz; the multiple-mark formula and UI distinction here extend that bookkeeping, not its priority.

A weaker useful transfer can use only uniform integrability of X^t (and a_j comparable to mu^j for j=s,t): split at X<=K. For a test with values in [0,1],

    E_(D_t^s) f <= C K^(t-s) E_(D_s) f + C E_Q[X^t 1{X>K}].

Thus if E_(D_s) f=o(1), uniform integrability makes E_(D_t^s) f=o(1). Uniform integrability can follow from convergence in law of X and convergence of its t-th moment to the t-th moment of the limit. In contrast with a polynomial higher-moment bound, this gives no negligible error rate. The same argument applies to graph-only tests under Q (s=0).

**Two explicit controls for the distinction.** Draw 2n fair bits; let P=1 only on the all-zero tape, otherwise P=0. Witness strings have length 2n. At P=0 accept strings with last n bits zero, giving Z=2^n; at P=1 accept strings with last c bits zero, giving Z=2^(2n-c). Take event A={P=1}, which is publicly decidable. For c=0, E_Q X^2 tends to 2, D_1(A) is of order 2^-n, but D_2^1(A) tends to 1/2. For c=ceil(log_2 n), X^2 is uniformly integrable (the rare contribution is of order n^-2), D_1(A)=Theta(2^-n/n), and D_2^1(A)=Theta(n^-2). In the second control convergence-to-zero transfers but negligibility does not. These counts follow directly from the two-point distribution and falling factorials; there is a public trivial witness and no hardness. One can sample D_2 directly by weighted integer unranking of P and distinct witness indices, up to arbitrary fixed-tape TV error, without sampling a rare P from Q. This illustrates both the constructive opportunity and the moment limitation.

## 3. Native comparator: a second Hamilton cycle with the first published

Deligkas, Mertzios, Spirakis and Zamaraev, [Approximate and Randomized Algorithms for Computing a Second Hamiltonian Cycle](https://doi.org/10.1007/s00453-024-01238-z), Algorithmica 2024, introduction and abstract checked: the parity theorem credited to Smith guarantees a second Hamilton cycle in cubic Hamiltonian simple graphs. The paper discusses general exact-search bounds and approximation; it does not establish an average-case hard distribution. See also [Another Hamiltonian Cycle in Bipartite Pfaffian Graphs](https://doi.org/10.4230/LIPIcs.ICALP.2024.26), abstract, for an efficiently solvable special class. This is established second-Hamilton-cycle search, not Field-15 evidence. It is a useful exact example of constructive generation of two certificates without first finding a second certificate for a random public graph.

Fix even n>=8. Public P=(G,C0), where G is a labelled simple cubic graph and C0 is a canonical undirected Hamilton cycle of G, encoded as its edge set. The original verifier checks format, all n labels, degree three, simplicity, C0 being a Hamilton cycle, and that submitted edge set C1 is a Hamilton cycle of G DISTINCT from C0. Canonically encode an undirected cycle (sorted edge set); rotation or reversal is not a new witness. Every accepted C1 wins; no required intersection size, decomposition, generated matching or sampled cycle identity. The public length and verification time are polynomial, and accepted multiplicity is exactly Z(G)-1 where Z is the number of Hamilton cycles. We retain the full original relation throughout.

Let C0 be any labelled undirected cycle and M a perfect matching of the n vertices. Form C0 union M, initially allowing parallel edges with the two roles distinguished. If C1 is a different edge-ID Hamilton cycle, let D be the C0 edges missing from C1. At every vertex either C1 uses both C0 edges or exactly one C0 edge and its unique M edge. Thus D is a matching of k>=1 cycle edges, and C1 uses exactly k M edges pairing the 2k endpoints of D. Removing D from C0 gives k disjoint paths. Their endpoints must be paired so these paths form one Hamilton cycle. The remaining n-2k vertices are matched arbitrarily in M. Conversely EVERY such choice determines one (M,C1), and D is uniquely recovered from that pair and C0.

The number of k-edge matchings of the n-cycle is

    A_(n,k) = n/(n-k) binom(n-k,k).

For example, split by whether a distinguished edge belongs to D; the two resulting path matching counts sum to this expression. The number of endpoint pairings that connect k paths into one undirected cycle is

    B_k = 2^(k-1)(k-1)!.

Fix one distinguished path with a fixed traversal orientation, order the other k-1 paths and choose their orientations; closing the cycle gives the pairing. Every undirected pairing is recovered exactly once by starting at the distinguished oriented path. For k=1 this is the unique closing pair, which merely replaces the deleted edge by a parallel one; the later simplicity check excludes it. For k=2 the two distinct endpoint pairings between paths are included. Thus the exact count for a fixed C0 is

    N_k = A_(n,k) B_k (n-2k-1)!!,  1<=k<=n/2,
    S_n = sum_k N_k,

with (-1)!!=1. In particular S_n can be computed without counting Hamilton cycles in any specified public G. The second mark is distinct, not statistically independent of the first.

**Constructive unranking.** The integers N_k and S_n have O(n log n) bits. A uniform index in [(n-1)!/2 * S_n] can be unranked in polynomial bit time into a canonical C0, a k by its integer block sizes, D by the standard path/cycle matching count DP, the ordered oriented paths, and an arbitrary residual perfect matching (successively pair the least unpaired vertex with the indexed choice). Canonically order the first cycle by fixing a start vertex and identifying reversal; unranking is ordinary permutation unranking with a fixed comparison of the two neighboring labels, or enumerate the neighbor pair first. This yields exactly the uniform multigraph triple with C0 and M roles and C1 edge IDs. The rank/unrank operations are a mathematical algorithm, not executed code or empirical evidence.

On simple triples this is exactly uniform over labelled (G,C0,C1) with C0!=C1: M=G minus C0 is unique in a cubic graph, and all reconstruction choices above are uniquely determined. It is not uniform over G. The graph projection is weighted by Z(G)(Z(G)-1).

## 4. Simplicity, fixed-tape source and an all-tape guarantee

We use classical small subgraph conditioning to justify bounded sampling, not to assume the source law. Let Q0 be the uniform pairing of 3n labelled half-edges (three per vertex), with Z the count of distinct edge-ID Hamilton cycles in its projected multigraph. Each multigraph triple of Section 3 with distinct roles has exactly (3!)^n corresponding pairing triples: assign the three incident edge roles to the three stubs at each vertex. Even in the presence of parallel edges these roles distinguish them. Therefore the ideal unranking law projects from the uniform ordered distinct two-mark pairing law, and its simplicity probability is

    q_n = E_(Q0)[(Z)_2 1{simple}]/E_(Q0)(Z)_2.

The following classical inputs concern the pairing model, not an assertion that the same distribution is uniform over simple graphs. The first-moment formula in Frieze et al., [Generating and counting Hamilton cycles in random regular graphs](https://users.monash.edu.au/~nwormald/papers/hamalg.pdf), Section 2.2, is mu=((n-1)!/2)6^n (n-1)!!/(3n-1)!!, which grows exponentially by Stirling. Janson's small-subgraph-conditioning limit for Hamilton cycles, as recalled in Adler–Haber Proposition 7.1 proof, gives X=Z/mu converging in law jointly with the short-cycle counts to W and the independent Poisson counts Y_i of means lambda_i=2^i/(2i). The product W=prod_i (1+delta_i)^Y_i exp(-lambda_i delta_i) has delta_i=((-1)^i-1)/2^i. These parameters and the limiting second moment 3 are given in Johnson–Paquette Sections 1.3–1.4 and equations (64)–(65); use 0^0=1 for the loop factor. The limiting product has E W^2=exp(sum_i lambda_i delta_i^2)=3: the finite products are mean-one martingales with bounded second moments converging to this value, hence converge in L^2. The product is strictly positive on Y_1=0: for i>=2 the centered logarithm series has summable variance and the deterministic centering correction is absolutely summable. Proposition 1.9 yields E_(Q0) X^2 ->3 for fixed degree three. Convergence in law with matching second moments implies uniform integrability of X^2. This last assertion is stronger than merely bounded E X^2.

Simplicity is exactly the event of zero loops and zero double-edge 2-cycles in the pairing model. Its limiting event {Y_1=Y_2=0} has positive probability; W>0 there. Joint convergence with the integer-valued counts and uniform integrability give

    E_(Q0) X^2 1{simple} -> E[W^2 1{Y_1=Y_2=0}] > 0.

The falling-factorial correction to X^2 is X/mu and has expectation 1/mu. Consequently q_n converges to a positive constant. No unproved third-moment estimate is required for this simplicity result.

**Actual honest sampler.** Put L=((n-1)!/2) S_n and B=ceil(log_2 L)+n^2. On each of exactly n independent B-bit tapes, reduce the uniform integer modulo L and unrank as above. The residue r has probability (floor(2^B/L)+1{r<2^B mod L})/2^B, and the trial law is within 2^-n^2 of ideal uniform unranking. Return the first simple triple, publishing G,C0 and retaining C1; consume a fixed nB-bit tape regardless of the outcome. If all trials fail the public simplicity test, return this explicit valid fallback: C0=(0,1,...,n-1,0), matching edges 0-2 and 1-3, and match the remaining vertices 4,...,n-1 across opposite halves of their ordered list. Since n>=8, these latter pairs are nonadjacent in C0. Replace C0 edges 0-1 and 2-3 by 0-2 and 1-3 to obtain the distinct Hamilton cycle (0,2,1,3,4,...,n-1,0). Thus the output is valid on EVERY tape, including fallback. No tape is dropped; no claim that the actual source is exactly uniform.

More precisely let q'_n be the trial simplicity probability with the stated residue weights, and T'_n its conditional simple triple law. The exact actual law is (1-(1-q'_n)^n) T'_n + (1-q'_n)^n delta_fallback. The conditional law is only a way to describe the actual fixed-tape distribution; the algorithm never invokes an unbounded conditional sampler. Couple each trial to the uniform index law. The actual law differs in TV from the ideal uniform simple triple law by at most n 2^-n^2+(1-q_n)^n, exponentially small for sufficiently large n. This also transfers to the public marginal and every original-verifier attack event. The generation proof neither assumes nor solves the second-cycle search problem on a given public graph.

## 5. Attack-first resolution: both marked certificates are algorithmically accessible

Frieze, Jerrum, Molloy, Robinson and Wormald, cited above, Theorem 2 and equation (1) (PDF page 2 checked), prove a polynomial-time near-uniform generator GENERATE for Hamilton cycles on a 1-o(1) fraction of uniformly random labelled simple r-regular graphs for fixed r>=3. For each fixed good graph, the pointwise error per cycle is at most epsilon/Z. This is much stronger than a finder that might always return the already-published C0. Their Theorem 4 also attacks the ordinary single-mark Hamilton-cycle-plus-matching source; it alone would not justify an attack on the double-marked law.

Let Bad_n be the complement of the good simple graphs for constant epsilon=1/2 and the polynomial runtime bound in Theorem 2. Use a polynomial time cutoff and verify every output; on good graphs the asserted bound applies. Uniform simple cubic graphs have Pr(Bad_n)=o(1), hence Q0(simple and Bad_n)=o(1) since each simple graph has exactly (3!)^n pairings. Under the ideal two-mark source,

    Pr(Bad_n)
      = E_(Q0)[(Z)_2 1{simple and Bad_n}]
        / E_(Q0)[(Z)_2 1{simple}]
      -> 0.

Indeed the numerator divided by mu^2 is bounded by E_(Q0) X^2 1{simple and Bad_n}, which tends to zero by the uniform integrability established above; the normalized denominator has positive limit. This argument transfers the entire graph-only good class to double marking, not merely to the familiar single-mark size-biased law. It does NOT rely on a false general inference from a bounded second moment or on an unproved polynomial third moment.

On any good graph in the two-mark support, Z>=2. A GENERATE call outputs C0 with probability at most (1+epsilon)/Z<=3/4. It therefore supplies a different original-verifier Hamilton cycle with probability at least 1/4. Repeat n independent calls, reject malformed or equal cycles, and return the first full verified witness. Failure on a good graph is at most (3/4)^n. Total failure on the ideal simple triple law is o(1), and the actual fixed-tape law adds only the exponential TV error. Thus randomized polynomial-time original-verifier recovery succeeds with probability 1-o(1). All honest tapes, including fallback, are included in this averaged conclusion; no assertion of an algorithm for every cubic graph or all second-cycle input distributions. No need to recover the generated C1 or its overlap k. This classical attack is already decisive; no quantum resistance or lower-bound claim.

**Supplementary bounded-runtime route.** Frieze et al., Section 2.2, equation (10), give Z/F >= 1/(2 n^(5/2)) with high probability, where F is the number of 2-factors; Section 3 supplies near-uniform 2-factor generation on a high-probability graph class. With relative pointwise error <=1/2, a call produces a Hamilton cycle distinct from C0 with probability at least (Z-1)/(2F) >= 1/(8 n^(5/2)) on this good class in the double-mark support (Z>=2). The same UI transfer applies. Use n^4 independent calls, verifying the complete witness. For an expected-polynomial generator, use a polynomial cutoff by Markov so discarded probability is below half this per-call bound. This establishes bounded polynomial time without unlimited retries.

## 6. Constructive lessons for the independent foundation search

- Multiple-mark unranking is a genuine witness-generation method when overlap profiles can be counted and unranked globally with polynomial-sized integers even though per-instance search appears nontrivial. The witness-producing law is exactly known and need not equal a reference law; transfer must use the appropriate moment or density bound. Count the complete accepted fibre (canonical encodings), not a planted subfamily.
- Seek a NATIVE mathematical certificate relation with a similarly constructive overlap parametrization but a new obstacle to public search. The overlap count used for honest generation must not simultaneously give a public per-instance counting or conditional-sampling section. Efficient almost-uniform public witness sampling defeats the distinct-mark relation whenever at least two witnesses exist and the sampled law cannot concentrate on the public one.
- Reference hardness, if ever available, must concern the same public first-mark input and full original verifier. Hardness on an unmarked graph does not transfer by publishing a witness. Public-coin hard-on-average and witness-bearing samplability are separate requirements; see [Shared Randomness in Locally Checkable Problems](https://drops.dagstuhl.de/storage/00lipics/lipics-vol353-approx-random2025/html/LIPIcs.APPROX-RANDOM.2025.50/LIPIcs.APPROX-RANDOM.2025.50.html), Definitions 16–17. The bounded-advice lead from [Hirahara–Nanashima TR26-052 revision 1](https://eccc.weizmann.ac.il/report/2026/052/) does not remove either requirement. The moment-control construction is a concrete route to compare honest generators without treating noncomputable advice as an algorithm.
- No reason to vary degree, number of public Hamilton cycles or graph parameters to manufacture independence. Other marks or higher moment regimes are outside the proved attack and require new mathematics, not presumptive hardness. In particular the 2026 Code Distortion Problem (Bennett–Fox–Morrell, [APPROX/RANDOM 2026](https://doi.org/10.4230/LIPIcs.APPROX-RANDOM.2026.24), abstract) includes linear code equivalence, and its decision upper bound is in Sigma_2^P: an unrestricted distortion bound quantifies over all nonzero codewords. Merely providing a linear map is not a demonstrated polynomial verifier of that bound. It is a mature-code comparator, not a substitute independent source.

**Disposition:** REJECT the explicit double-marked cubic Hamilton source, retain the exact overlap-unranking and multiple-mark moment budget as constructive selection tools. This is a paper-only proof with literature-checked external hypotheses and adversarial self-review, not independent expert proof review, a general second-cycle theorem, Field-15 approval or evidence of average-case hardness. H-A/H-B/H-C and D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. N1-59 canonical, N1-60 free; GLOBAL NO NOMINATION.
