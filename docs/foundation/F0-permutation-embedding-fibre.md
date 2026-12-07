# F0 — Random permutation embeddings: honest-source search and constructive witness multiplicity

**2026-12-07; X-20261207-ppm-8ebe745b; paper-only external comparator. GLOBAL NO NOMINATION.** Field 15 unmet. This is a separate ordered-subsequence geometry from the defeated graph-noise, PRODSAT, complementarity and collapse sources. The underlying relation is established permutation pattern matching (PPM), not a new hard problem. The purpose is to isolate a reusable gap between public any-witness recovery, exact secret recovery and support distinguishability on one unconditional source. No generated instances, implementation or N1 allocation.

## 1. Complete finite-bit source and original verifier

Let n>k>=2 and security/source parameter lambda>=1, with n,k polynomial in lambda. Draw a permutation tau of [n] and a k-element position set I independently. Use exactly ceil(log2(n!))+lambda and ceil(log2(binomial(n,k)))+lambda fair bits, respectively, reduced modulo the relevant cardinality and lexicographically unranked. Factorial/binomial integer operations and unranking use polynomial bit time. All tapes are retained; there is no rejection, uniqueness or rarity conditioning. Publish P=(tau,pi), where pi is the standardization (rank ordering) of tau restricted to increasing positions in I. The public length is O(n log n+k log k) bits, with explicit permutation lengths; the witness is an increasing list of k positions. The verifier checks the public permutation formats, the entire position range, distinct/increasing positions and equality of the standardized values with pi. EVERY embedding is accepted. It uses polynomial time and no hidden planted positions.

For calculations let D be the ideal independent uniform tau,I law; its distance from the actual fixed-tape joint law is at most 2^(1-lambda) by the elementary modulo remainder bound and data processing. All probability statements below transfer with this additive error, including algorithms, full witness multiplicity and exact-secret success. Exact conditional laws below are for D, not a claim that the finite modulo law is perfectly uniform.

Equivalent ideal generation: choose uniform independent k-subsets I,J of positions and values, choose independent uniform pi in S_k, put the values of J into I according to pi and choose a uniform bijection of the N=n-k remaining positions to the N remaining values. Each triple I,J,pi has the indicated independent law because every chosen configuration leaves exactly N! completions. In particular, conditional on pi (and I), the ordered background values are a uniformly random N-element ordered sample without replacement from [n]. This representation is analytical only; no extra information is published.

## 2. Exact posterior and null comparison

For public P let Z(P) be its number of accepted position sets. Under the ideal law the posterior of I conditional on P is exactly uniform among those Z(P) sets: every pair (tau,I) has mass 1/(n! binomial(n,k)). Under the independent uniform null Q on tau in S_n and pi in S_k,

    mu=E_Q Z=binomial(n,k)/k!,
    D_public(P)/Q(P)=Z(P)/mu.

Thus TV(D_public,Q)=E_Q |Z/mu-1|/2. This is exact size bias, not equivalence to sampling uniformly from the satisfiable public instances. For fixed 0<eta<1 and n <= (1-eta) k^2/e^2, mu <= (e^2 n/k^2)^k <= (1-eta)^k from the standard factorial/binomial bounds. Hence Q[Z>0] <= (1-eta)^k whereas the honest law has Z>0 on every tape. There is strong INFORMATION-THEORETIC separation from the independent null in this sparse regime; this is NOT an efficient distinguisher or search lower bound.

Any estimator of the exact planted set, even computationally unbounded, has ideal success at most E_D[1/Z]. The optimal value is attained by choosing any legal embedding after unlimited computation. In contrast an any-witness inverter wins with any embedding; exact-secret failure is irrelevant to its success. The finite-tape optimal exact-secret success is bounded above by the ideal optimum plus 2^(1-lambda), uniformly over all estimators.

## 3. Dense public greedy section on the full honest law

Fix epsilon>0. For n >= (1+epsilon) k^2 and k tending to infinity, partition the PUBLIC value interval [n] into k consecutive nearly equal bins (size floor(n/k) or ceil(n/k)). Scan tau left to right, taking the first unused-in-order point in bin pi(i) for the next i=1,...,k. If it finishes, the positions pass the original verifier because bin order is value order and each bin is used once. Runtime is polynomial (a single scan with public bin boundaries). Greedy succeeds whenever any subsequence follows the prescribed bin sequence.

We prove an exponentially small failure bound even though the public pattern is correlated with tau. In the ideal representation of Section 1 fix pi and I, and first analyze the background alone. Write d=epsilon/(8(1+epsilon)), T=floor((1-d)N), p=(1-d)/k. After t<=T background points, the remaining values form a uniform (N-t)-subset of [n], since the omitted J is uniform independent of pi. For each bin the remaining count is hypergeometric with mean mu_j=(N-t)|bin_j|/n >= (1-d/2)(N-t)/k for sufficiently large k. Also mu_j >= d n/(4k) for large k. The usual sampling-without-replacement multiplicative Chernoff bound gives

    Pr[remaining count < (1-d)(N-t)/k] <= exp(-d^3 n/(32k)).

For completeness the lower-tail Chernoff bound follows by the exponential moment method: the product of the sampled positive weights has expectation equal to their elementary symmetric mean, at most the corresponding power of their arithmetic mean (Maclaurin inequality), giving the independent-binomial exponential moment upper bound. Apply a relative deviation d/2; (1-d/2)^2 >= 1-d. A union bound over bins and t gives bad-prefix probability at most k(n+1) exp(-d^3 n/(32k)). It is exp(-Omega_epsilon(k)) uniformly for n >= (1+epsilon)k^2 and large k.

At every good prefix before completion, conditional on the actual background history (not conditioning on future good prefixes), the next required bin has probability at least p. The full remaining set is not observed by the algorithm; for the analysis one may also expose J, in which case the same conditional probability is its remaining bin count divided by N-t. The bad-prefix bound is unconditional over J. Pad the success indicators by ones after completion or after a bad prefix; at each step their conditional success probability is at least p, hence their sum stochastically dominates Bin(T,p) by sequential coupling. On no bad prefix and failed completion, fewer than k successes occurred. For sufficiently large k, Tp >= (1+epsilon/2)k by the choice of d; a binomial lower-tail bound is exp(-Omega_epsilon(k)). Therefore the original public greedy scan succeeds on the background alone with probability 1-exp(-Omega_epsilon(k)), and the actual scan of the entire tau also succeeds because inserting points cannot remove a legal bin subsequence. The actual fixed-tape failure is at most exp(-Omega_epsilon(k))+2^(1-lambda). This is an honest-source any-witness result; it never requires finding or identifying the background.

The argument is deliberately not a new universality theorem. Chen-Wang (2026) establish full universality of a uniform permutation at quadratic size, and Section 4.1 gives the stronger constant-above-one regime via interval-minor/band searches. Our fixed-bin calculation uses the known-order source directly, with an explicit original-verifier algorithm and finite-tape transfer. Below this sufficient size we make no claim that greedy or general PPM fails.

## 4. Exact local replacement first moment and concentration

In the ideal generation, let G_0,...,G_k and H_0,...,H_k be the numbers of unused positions/values in the consecutive gaps of I/J, including the two ends. These are independent uniform weak compositions of N into k+1 parts (bijection by stars and bars), independent of pi. Let A_i=G_(i-1)+G_i, B_j=H_(j-1)+H_j for 1<=i,j<=k. A background point replaces planted slot i, leaving all other planted slots in their original order and ranks, precisely when its position is between the neighboring planted positions and its value is between the neighboring planted values at ranks pi(i)-1 and pi(i)+1, with sentinel boundaries. There are A_i available positions and B_pi(i) available values in this rectangle. Let W_i count matching background points there and W=sum_i W_i. Every counted (slot,point) gives a distinct original accepted one-slot replacement embedding. Other embeddings are not excluded.

Conditional on gaps and pi, the background is a uniform bijection, so

    M=E[W|G,H,pi]=sum_i A_i B_pi(i)/N,
    E_D W=4kN/(k+1)^2.

For the concentration statement assume k tends to infinity and N/k tends to infinity. The standard composition moments (obtainable by differentiating the generating function for weak compositions, or by stars-and-bars counting) are E G_a=N/(k+1), E G_a(G_a-1)=2N(N-1)/((k+1)(k+2)), E G_a G_b=N(N-1)/((k+1)(k+2)) for a!=b. In particular,

    E A_i^2 = 2N/(k+1)+6N(N-1)/((k+1)(k+2)),

and likewise for B, including the end slots. For N>=k, E sum A_i^2 <= 8N^2/k. Conditional on the gaps, the uniform permutation pi gives

    M_0=E[M|G,H]=(sum A_i)(sum B_j)/(kN),
    Var(M|G,H) =
      (sum (A_i-Abar)^2)(sum (B_j-Bbar)^2)/((k-1)N^2).

The variance formula follows by expanding the dot product, using the variance of a uniform sampled B and covariance minus that variance/(k-1) for distinct samples. Independence of G,H bounds its expectation by 64N^2/(k^2(k-1)). Also sum A_i=2N-G_0-G_k and sum B_j=2N-H_0-H_k. Writing S_A=G_0+G_k and S_B=H_0+H_k gives |M_0-4N/k|<=2(S_A+S_B)/k; the same gap moment yields E|M_0-4N/k|^2=O(N^2/k^4). Consequently E(M-4N/k)^2=O(N^2/k^3).

For conditional variance of W, give each possible background edge (x,y) weight w_xy equal to the number of replacement rectangles containing it. Any unused position is in at most two such rectangles, so w_xy<=2. One edge has probability 1/N under the uniform bijection, and two distinct edges have probability zero if incompatible, 1/(N(N-1)) otherwise. Expanding the second moment yields

    Var(W|G,H,pi) <= 2M+M^2/(N-1).

No independent-rectangle assumption is used. Combining the preceding bounds gives

    E_D[(W/(4N/k)-1)^2] = O(k/N+1/k).

In particular W=(4+o_P(1))N/k on the full ideal honest law. This quantifies a growing local alternative population even in the sparse regime n=o(k^2) whenever N/k tends to infinity. It is not a public algorithm for finding the first witness.

## 5. Constructive simultaneous replacement and a large accepted fibre

A single W_i is hypergeometric conditional on the gaps and pi. For m_i=A_i B_pi(i)/N, E[W_i^2|G,H,pi] <= m_i + N m_i^2/(N-1), from the same matching expansion. The composition moments and independence imply

    E_D sum W_i^2 = O(N/k+N^2/k^3)  (N>=k).

Put R=min(k,N/k), which tends to infinity in the regime of Section 4. With probability 1-O(1/R), W>= (4N/k)/2 by the L2 bound. Markov's inequality gives sum W_i^2 <= (4N/k)^2/sqrt(R) except with probability O(1/sqrt(R)). On both events Cauchy-Schwarz implies at least sqrt(R)/4 slots have W_i>0.

Make the graph on these active slots with edges for adjacency in planted position order or in planted value-rank order. Maximum degree is at most four. Greedy independent-set selection returns at least one fifth of the active slots. For each selected slot choose any of its legal replacement points. Nonadjacency ensures disjoint position intervals and disjoint value intervals for selected slots: replacements preserve the strict position order and the strict value order even when performed simultaneously. The points are distinct, and the unselected planted positions stay fixed. Every subset of the chosen replacements gives a distinct original accepted embedding. This constructive argument works from a given witness, in time polynomial in the public length; it is not an inverter from P alone. Therefore

    Pr_D[Z >= 2^(sqrt(R)/20)] >= 1-O(1/sqrt(R)),
    optimal exact planted recovery <= O(1/sqrt(R))+2^(-sqrt(R)/20).

Both statements transfer to the actual tape law with additive 2^(1-lambda). The exponential fibre lower bound is not a lower bound on computation. It gives a new reusable label-screening question: a proposed branch invariant must be constant under all these legal independent replacements wherever they exist, not merely defined by a selected embedding. No particular nonlocal label is proved binding or ambiguous here. In the dense regime of Section 3, any-witness recovery succeeds with high probability while exact recovery vanishes information-theoretically. In the sparse regime of Section 2, the null is statistically distinct and exact recovery can still vanish. Neither observation establishes one-wayness.

## 6. Literature, attack boundaries and disposition

- Chen and Wang, [Quadratic-size Random Permutations are Universal](https://arxiv.org/abs/2610.13530), submitted 2026-10-09; manuscript displayed 2026-11-06, Theorem 1.1 and Sections 2-4 checked in the rendered text. The authors report GPT-6 Pro found the proof and that they verified it; this is an external preprint, not independent review of the present source lemmas. [He and Kwan](https://doi.org/10.1112/blms.12345) is the earlier universality result. The fixed-bin mechanism is closely related to their band searches, so no priority claim.
- [Guillemot and Marx, SODA 2014](https://doi.org/10.1137/1.9781611973402.7), established FPT PPM. [Berendsohn, Kozma and Marx, Algorithmica 2021](https://doi.org/10.1007/s00453-021-00812-z), introduction and Theorem 1 checked, describe the binary CSP over two order paths, n^(tw+1) width-based and n^(k/4+o(k)) worst-case algorithms. Any decision routine can be used to find a witness by deleting a text point whenever the reduced text still contains pi, reranking after each deletion, until exactly k remain. Thus small-pattern or bounded-width controls cannot be called hard. [ICALP 2026, Inapproximability of Counting Permutation Patterns](https://doi.org/10.4230/LIPIcs.ICALP.2026.145) introduction checked, reports improved FPT bounds and separates the counting question from detection; a hard counting problem does not imply hard any-witness search.
- [Altschuler, Dubroff and Tikhomirov, Online Permutation Embedding](https://arxiv.org/abs/2608.19050), 2026-08-19, abstract checked, studies online embedding into iid streams, not this exact planted finite-permutation law. [Pattern Avoidance for Random Permutations](https://dmtcs.episciences.org/en/articles/5011), abstract checked, treats occurrence dependence and Poisson approximations; no claim that our planted local replacement estimates are new to the entire literature. The concentration and simultaneous replacement bounds above are self-contained calculations, not attributed to those papers.
- Generic quantum search over the binomial(n,k) position-set domain can use amplitude amplification with O(sqrt(binomial(n,k))) verifier evaluations in the satisfiable worst case (with polynomial reversible preparation and verification overhead); no general quantum hardness or hidden-shift/HSP exclusion is proved. Classical FPT, width-based, deletion self-reduction, fixed-bin search and full posterior geometry are required controls before any further use.

**Disposition:** DEFER the dense source; the remaining intermediate/sparse PPM source is a known-problem comparator only, not a Field-15 candidate. Retain the exact source/posterior, constructive independent replacement, and dense/rare-support separation as reusable mathematical screening tools. A future independent mechanism must have a justified full-fibre invariant surviving such simultaneous local moves and positive distinction from established PPM/CSP, not a new choice of n/k or hidden positions. No experiments or implementation, no external proof review, no canonical reservation. H-A/H-B/H-C and D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. N1-59 canonical, N1-60 free; GLOBAL NO NOMINATION.
