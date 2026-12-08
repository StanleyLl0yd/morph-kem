# F0 — Sparse-noise degree fibres, complete witness enumeration and the connected-tree comparator

**2026-12-07; analytical source-first screening, noncanonical F0. GLOBAL NO NOMINATION.** Field 15 unmet. No empirical cases, implementation, canonical stage allocation or hardness claim. This pass leaves PRODSAT and complementarity parameter variants. It starts from the Bernoulli planted spanning-tree model in Chen–Dhara–Lonkar (December 2026), adds a precise degree observation and full connectivity verifier, and adapts the alternating-circuit counting argument of Gaudio et al. to an output-sensitive any-witness algorithm. The resulting gate applies well beyond trees.

## 1. Source-independent degree-fibre enumeration gate

Let H be ANY simple undirected graph on the public labeled vertex set [n], with m>=1 edges. Sample a background N by independent Bernoulli(p) choices on all unordered pairs, independently of H. Publish G=H union N and d=deg_H. Let R be the entire set of spanning subgraphs F of G with degrees d, without requiring connectivity. The intended full verifier may require ANY additional polynomial-time predicate on F and public data, provided H is always accepted. No hidden auxiliary witness is covered by this statement. The public data may include other observations or randomness; the counting bounds below are for the unconditioned honest law, not for arbitrary postselected data.

For fixed H define W_t to count F in R with |E(H) minus E(F)|=t. Degrees agree, so the number of inserted edges is also t. After choosing t removed edges of H, their 2t labeled endpoint occurrences must be paired to form t new edges with the same per-vertex degrees. There are (2t-1)!! pairings; loops, repetitions, old edges and invalid choices only overcount. Every valid distinct insertion set of t edges outside H occurs in N with probability p^t. Therefore, conditional on EVERY H,

    E[W_t | H] <= binom(m,t) (2t)!/(2^t t!) p^t
                 = (2mp)^t ((m)_t/m^t) binom(2t,t)/4^t.          (1)

Here W_0=1, W_1=0 for simple graphs, and (m)_t is the falling factorial. The proof is the endpoint-pairing argument used for regular planted factors by [Gaudio–Sandon–Xu–Yang, arXiv:2503.08984v3, Lemma 3.1](https://arxiv.org/html/2503.08984v3#S3.SS1); that paper's setting has m=kn/2. This elementary adaptation does not require regularity, uniformity of H, bounded maximum degree, or independent vertex degrees. A prior-art claim for the counting technique is explicitly NOT made.

An equivalent structural explanation is that the difference of two degree-compatible factors is red/blue balanced at every vertex. Pair each red incident half-edge with a blue half-edge at that vertex. Traversing the pairings partitions the difference into alternating closed trails using distinct edges, possibly repeating vertices. Consequently a changed edge belongs to at least one such trail. Let B be the number of edges of G that have variable membership across R. Their union is contained in the union of all differences from H, and hence

    B <= sum_(t>=1) 2t W_t.

Writing W=|R|, if 2mp<=rho<1 for a fixed rho, (1) gives

    E[W | H] <= 1/(1-rho),
    E[B | H] <= 2rho/(1-rho)^2.

These are uniform conditional-on-H bounds, so also hold after averaging over ANY honest law for H. They describe the entire relaxed fibre, not one local update neighborhood or one nominated alternate witness.

### Critical and near-critical window

For all 0<=t<=m, the standard product inequalities give

    (m)_t/m^t <= exp(-t(t-1)/(2m)),
    binom(2t,t)/4^t <= 1/sqrt(t+1).

The first follows from log(1-x)<=-x; the second follows by induction from the ratio (2t+1)/(2t+2) of consecutive central-binomial probabilities. Put r=2mp. If r<=1 then

    E[W | H] <= sum_(t=0)^m (t+1)^(-1/2) exp(-t(t-1)/(2m))
              = O(m^(1/4)).                                    (2)

Indeed for t>=2 the exponential is at most exp(-t^2/(4m)); summation or integration at scale sqrt(m) gives the bound. More generally, if r<=1+K sqrt(log(m+1)/m) for fixed K>=0, put delta=K sqrt(log(m+1)/m). Use log r<=delta and

    delta*t - t(t-1)/(2m)
      <= m(delta+1/(2m))^2 - t^2/(4m).

Summation gives E[W | H]=O_K(m^(K^2+1/4)), using exp(m(delta+1/(2m))^2)=O_K((m+1)^(K^2)). No lower bound or actual complexity phase transition above this window follows from this upper bound. In particular a divergent upper bound on the number of degree-compatible factors is not hardness evidence.

### Exact public algorithm, with original-verifier finish

The standard f-factor algorithm decides and constructs a subgraph of a given graph with prescribed degrees in polynomial time, e.g. [An algorithmic proof of Tutte's f-factor theorem](https://www.sciencedirect.com/science/article/pii/0196677485900227) and [On the Complexity Landscape of Connected f-Factor Problems, MFCS 2016](https://doi.org/10.4230/LIPIcs.MFCS.2016.41). This is the RELAXED verifier, not the generally harder connected f-factor relation.

A public self-reduction enumerates R with polynomial delay and polynomial working space: fix a canonical order of the M=|E(G)| edges and traverse the binary inclusion/exclusion tree, pruning a prefix iff the residual f-factor problem is infeasible. Delete all decided edges and decrement the required degrees by the chosen edges; negative requirements reject. Every surviving prefix extends to at least one output, so the number of feasibility queries for complete enumeration is O(M(W+1)). Every relaxed factor appears exactly once. Check EACH output against the full original predicate. Thus whenever that predicate is polynomial-time on the graph witness, the algorithm can enumerate ALL accepted graphs and find an accepted witness (the plant guarantees at least one). Its complete enumeration time has polynomial expectation in the regimes of (1)–(2), uniformly over H, even if the original predicate encodes global connectivity or another nonlocal condition. This is not a worst-case polynomial connected-f-factor solver.

For strict worst-case polynomial runtime, cap the enumeration at L relaxed leaves, where L is a specified polynomial in the actual public length or in n (including the time to detect exhaustion). The same polynomial-delay bound applies, and the probability that enumeration is incomplete is at most E[W]/L by Markov. The cap can be chosen to give failure O(n^(-a)) for any fixed a>0 in either proved window; m<=n(n-1)/2. On completion the exact count and entire accepted graph fibre are available. For an accepted witness alone one can stop at the first successful full verifier check. These claims are analytic, not measured performance. There is no need to observe or compute the hidden graph H, find alternating trails, or solve the full nonlocal constraint by a separate oracle.

## 2. Concrete uniform planted tree, exact law and full witness posterior

For the specific independent mathematical comparator take n=2^ell>=4, a fixed dyadic constant c>0 and p=c/n<1. Use (n-2)ell fair bits to draw a uniform Prüfer sequence, decode its labeled tree T, and draw the background with fixed-bit independent Bernoulli(p) choices. Publish P=(n,G,d), G=T union N, d=deg_T; p is public in the source specification. Every tape succeeds, with O(n^2 log n) fair bits for the full sampler and O(n^2+n log n) explicit public bits using an adjacency matrix. The full witness is ANY simple spanning tree F contained in G with degrees exactly d, encoded by its edge set; verify membership, connectivity, n-1 edges and all degrees. No hidden seed, sampling history, closeness to T, or extra selection rule. This is the unweighted Specified Degree MST feasibility/search relation in [Fine-Grained Complexity of Computing Degree-Constrained Spanning Trees, ICALP 2026, Sections 1–2](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/html/LIPIcs.ICALP.2026.38/LIPIcs.ICALP.2026.38.html), not an invented complexity class.

Let A_d=(n-2)!/prod_i(d_i-1)! be the number of all labeled trees with that degree vector (Prüfer multiplicities); let Z(G,d) be the number passing the full verifier. Conditional on d, T is uniform on the A_d trees. For each such T contained in G, the probability of the observed graph is exactly

    p^(|E(G)|-(n-1)) (1-p)^(binom(n,2)-|E(G)|).

The factor is independent of T. Hence on every honest public instance the entire posterior is uniform on the FULL accepted tree fibre:

    Pr[T=F | G,d] = 1/Z(G,d)  for every accepted F.

In the matched null draw d from the SAME Prüfer degree law and independently G~G(n,p). The exact conditional likelihood ratio of honest to null is Z(G,d)/(A_d p^(n-1)). This identity counts only connected trees of the prescribed degrees, not all f-factors. In particular conditional null feasibility probability is <=A_d p^(n-1) <= c^(n-1)/n. For c<1 this is exponentially small, and a verifier-gated algorithm with honest success 1-o(1) distinguishes the two laws with advantage 1-o(1). The ratio itself need not be polynomial-time computable for arbitrary public graphs.

For c<1/2 the general gate has E[W]<=1/(1-2c); at c=1/2 it has E[W]=O(n^(1/4)). It follows that in both regimes every accepted tree can be enumerated in polynomial expected time, and in strict polynomial time with failure at most any fixed inverse polynomial. Exact conditional counts and approximate uniform posterior sampling are then available: on the successful capped enumeration use bounded random bits to sample a nearly uniform index, with arbitrary inverse-polynomial rounding error. This gives a distributional inverter on the honest law, not merely a polynomial algorithm for fractional overlap. At c<1/2 the simpler public flexible-edge enumeration with cutoff B<=floor(log_2 n) also succeeds with probability 1-O(1/log n): test each edge forced present/absent by f-factor feasibility, enumerate variable memberships and check the whole tree verifier. Output-sensitive enumeration gives the stronger result above.

## 3. Exact planted recovery is a different objective even here

The posterior identity gives Bayes-optimal exact planted recovery probability E[1/Z]. Since 1<=Z<=W on every honest instance, convexity gives E[1/Z]>=1/E[W], in particular >=1-2c for c<1/2 and Omega(n^(-1/4)) at c=1/2. These bounds concern the sampled T, not any-witness inversion, which succeeds with probability tending to one. The capped enumeration can choose a deterministic accepted tree when complete, and its exact-planted recovery loses at most the cap-failure probability relative to Bayes.

For any fixed positive c, ambiguity already has positive probability from tree-preserving switches of two disjoint planted edges. Remove two disjoint tree edges; the resulting three components form a path under the original two connections. Each edge has one endpoint in the middle component. Swapping the two middle endpoints reconnects the outer components to the middle, preserves all degrees and gives another tree. Both inserted edges are distinct and outside the original tree (otherwise they would still connect the components after deletion). The switch is available if both inserted edges occur in N.

For fixed T let J be the number of such available switches. The number M_T of disjoint edge pairs is binom(n-1,2)-sum_v binom(d_v,2). For maximum degree Delta=O(log n), M_T=n^2/2-O(n log n); uniform Prüfer trees meet this degree bound with probability 1-o(1), by a union bound for 1+Bin(n-2,1/n). Conditional on T, E[J]=M_T p^2=c^2/2+o(1)=mu+o(1). Two distinct switches cannot use the same pair of inserted edges: on those four endpoints their removed edge sets would be different perfect matchings, whose union is a cycle in T. A given potential inserted edge xy occurs in at most d_x d_y <=Delta^2 switches, because each endpoint must have an incident removed edge. Hence the number of ordered distinct switch pairs sharing an inserted edge is O(n^2 Delta^4); their joint success probability is p^3. Disjoint insertion sets are independent. Uniformly for the stated degree bound,

    E[J^2 | T] <= E[J | T] + E[J | T]^2 + O(n^2 Delta^4 p^3)
               = mu + mu^2 + o(1).

Cauchy–Schwarz gives Pr[J>0 | T]>=mu/(1+mu)-o(1). Averaging over T shows Pr[Z>=2]>=mu/(1+mu)-o(1), so Bayes exact-planted success is <=1-mu/(2(1+mu))+o(1). This positive ambiguity probability is compatible with the polynomial any-witness section. The argument does not assert a Poisson limit, full posterior entropy asymptotics, or a phase transition for the original tree verifier.

## 4. Constructive transfer and the next design criterion

The uniform conditional counting result is more general than the explicit tree law:

- Arbitrary honest graph distributions, nonregular planted structures, and any extra efficiently checked global graph predicate are covered by the same enumeration gate when the degrees are public and the independent-noise budget meets (1)–(2). The bound even holds for graph distributions with high maximum degree. The weak relaxation is enough to enumerate complete witnesses; the full verifier is not replaced by a degree test.
- For a source publishing a compressed observation instead of d, suppose an efficient public algorithm returns a polynomial-size list of degree vectors containing the ACTUAL planted d with probability eta(n) on the honest law. Enumerate each degree fibre up to the polynomial cap and check the original verifier on every proposed graph; the true degree fibre is fully enumerated with failure <=E[W]/L by the unconditional bound above. Success is >=eta(n)-E[W]/L, without independence between list inclusion and enumeration cost. This is a sufficient attack gate even if other listed degree fibres are huge or have no accepted witness. It covers auxiliary observations only when acceptance of a graph itself can be fully checked. In particular inverse-polynomial list coverage is enough to rule out strong average-case one-wayness in these windows. It does NOT prove that any given compressed degree observation has such a list.
- Independence of noise may be replaced by an explicit upper bound theta_t on conditional probability that any specified t distinct nonplanted edges are all inserted, uniform over H. Then E[W|H]<=sum_t binom(m,t)(2t-1)!! theta_t (with theta_0=1). This is a concrete source-level joint-containment criterion; marginal noise probability alone is insufficient. Correlated noise that violates the bound needs new source-specific mathematics, not an automatic hardness inference.

The resulting constructive selection question is whether a naturally motivated coupled observation (not arbitrary hidden CSP constraints) can prevent public short lists of relaxed invariants while still enabling unconditional witness-bearing generation, full-fibre verification and a nontrivial source-specific inversion gap. For the present graph mechanism, simply adding stronger global graph certificates while exposing a tractable small degree fibre does not help. This is the general scientific value of the gate. Do not iterate c values merely because the proof fails outside the stated window.

## 5. Literature, adversarial review and disposition

[Chen–Dhara–Lonkar, Improved Recovery of Planted Spanning Trees and Perfect Matchings via Noisy Maximum Likelihood, arXiv:2612.03335](https://arxiv.org/abs/2612.03335), submitted December 2, 2026, manuscript dated December 4, introduction and Theorem 1.1 checked in indexed HTML: the Bernoulli planted-tree model and fractional recovery objective motivate this comparator. The observed graph alone and overlap-maximization target are not the same as the newly specified degree-labeled, connected full verifier. A minimum spanning tree without the prescribed degrees need not be accepted here. [Gaudio–Sandon–Xu–Yang, arXiv:2503.08984v3](https://arxiv.org/abs/2503.08984v3), revised June 3, 2026, abstract and HTML Section 3.1/Lemma 3.1 checked: their regular-factor counting bound and alternating decomposition are the direct prior art for (1); the threshold 1/k is their almost-exact recovery threshold, not a proved tree any-witness complexity threshold. [ICALP 2026 degree-constrained spanning trees](https://doi.org/10.4230/LIPIcs.ICALP.2026.38), definitions and stated worst-case classification checked: general prescribed-degree tree feasibility is NP-hard, but that result does not address the particular planted source. [Massoulié–Stephan–Towsley, COLT 2019](https://proceedings.mlr.press/v99/massoulie19a.html) studies different planted tree/path subgraph recovery regimes. No comprehensive novelty or full external proof audit.

Adversarial self-review: the count in (1) overcounts endpoint pairings intentionally but uses distinct inserted edge sets for probability p^t; repeated vertices in alternating trails do not invalidate it. The enumeration counts relaxed factors and verifies connectivity separately; merely finding a relaxed f-factor would be insufficient. The critical expectation does not by itself give worst-case runtime, so the cap and unconditional tail are explicit. The null ratio conditions on the exact matched d law. The local-switch second moment accounts for shared inserted edges and uses the degree bound only for the uniform-tree ambiguity calculation, not for the general upper count. No independent expert review or formal verification. Classical polynomial inversion is already sufficient to eliminate the screened regimes, so no quantum security claim or additional attack campaign is justified.

**Disposition:** retain the source-independent degree-fibre enumeration and short-list gate as a reusable mathematical design tool. DEFER the exposed-degree sparse and critical-window controls, including arbitrary efficiently checkable global graph constraints under the same noise budget. The middle/supercritical regimes and genuinely nonseparable compressed degree observations are not solved; no evidence here of independent average-case hardness, and the underlying exact graph problem is established prior art. A reopening must identify a qualitatively different source-native coupling or compressed invariant with independent Field-15 evidence and a precise honest generator, not just a larger noise rate. No numerical cases, implementation or N1 allocation. H-A/H-B/H-C, D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. Field 15 unmet. GLOBAL NO NOMINATION.
