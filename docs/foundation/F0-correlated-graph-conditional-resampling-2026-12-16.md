# Correlated graph overlap: public conditional resampling and bounded-star key interfaces

**2026-12-16; X-20261216-graph-star-resampling-0d4f5b1a. Paper-only F1/F3 decision.** Follow the Goal-First 40/40/10/10/0 allocation and the [correlated overlap analysis](F0-correlated-graph-overlap-2026-12-16.md) staged at exact #366 head `350b8f6f502ecd188fa2183f864061012a3da351`. No new primitive, change to the original source/verifier, experiment, or stage allocation. The objective is to test whether a recipient's private alignment can provide an encapsulation advantage when the sender jointly uses both public graphs.

## 1. Exact scope and actual-law transfer

Use the original parameters n, L=log2 n, q=L^2/n, parent density p=2q, thinning probability 1/2 and full overlap verifier from #366. In the ideal law let A be the first labeled graph, B the second, and pi the uniform planted permutation from A labels to B labels. Let h=n(n-1)/2. Define an anchor list U of k distinct B labels, where k is any fixed nonnegative integer independent of n. U may be a deterministic polynomial-time function of the whole A, or selected using independent public randomness available before the challenge. It is not selected using unobserved parts of B or private challenge randomness. Let S comprise A, U, every B edge incident to U (including internal edges), and optionally the total number |E(B)| of B edges. Include any independent public randomness defining U in S.

Consider an arbitrary polynomial-time classical sender with its full joint output (C,K) depending on public key (A,B) only through S and fresh independent coins. C is its public challenge/ciphertext and K is its proposed shared key. This covers joint nonlinear perturbations of the two views computed from S, not merely separate or key-independent transformations. The recipient can use the entire original A,B and pi, and fresh randomness. Additional secret state correlated with key-generation tapes is outside this theorem unless it too can be conditionally sampled. No assumption that Dec factors through S.

We will show a uniform bounded-polynomial public sampler for (B',pi') whose conditional distribution given S is negligibly close to the ideal posterior of (B,pi). The exact mathematical posterior is first obtained by rational counting; a capped bit sampler approximates it. The sampler is allowed to use the known S from the original public key and need not reproduce the original B or pi. The original finite joint law (including pi) is negligibly close in total variation to the ideal law by the same permutation coupling and negligible overlap fallback in #366. The fallback changes the observation on a negligible event, not the uniform ideal proof's target. All transfers below concern the full joint experiment or bounded events, not an individual potentially rare S. For an S outside ideal support use a deterministic failure output. No conditioning the honest generator on a favorable key is required.

## 2. Conditional edge law

In the ideal law A has independent Bernoulli(q) edges and is independent of pi. Given A and pi, the B edges are conditionally independent, with transition weights

    w(1,1)=1/2,                 w(1,0)=1/2,
    w(0,1)=q/(2(1-q)),          w(0,0)=1-q/(2(1-q)),

where w(a,b)=Pr[B_{pi(i),pi(j)}=b | A_{ij}=a, pi]. These follow from the common Bernoulli(2q) parent and independent thinning. All four weights are strictly positive rationals with O(log n) bit representations in the original parameter range. In particular the probability of a B edge equals q marginally. This is a conditional law of the original finite-source comparator, not a newly invented key distribution.

## 3. Counting the anchor-conditioned posterior

Enumerate every injection g:U -> [n] for the inverse correspondence pi^{-1} on the ordered anchors, at most n^k possibilities. Write V_A=[n] minus g(U), V_B=[n] minus U. Fix an injection g. Compute the likelihood factor W_int(g) for the observed edges inside U by multiplying the appropriate w(A_{g(u),g(v)}, B_{uv}).

Classify each remaining A vertex i into its k-bit adjacency type a_i=(A_{g(u),i}:u in U), and each remaining B vertex j into its observed k-bit type b_j=(B_{u,j}:u in U). Let m_a and l_b be their multiplicities. There are at most 2^k types on each side, including empty classes. For a remaining bijection, write M_ab for the number of A vertices of type a paired with B vertices of type b. It satisfies nonnegative integer entries and row and column sums m_a,l_b. All bijections giving M have the same anchor-cross-edge likelihood

    W_cross(M) = product_{a,b} [product_{u in U} w(a_u,b_u)]^{M_ab}.

The exact number of labeled bijections giving M is

    N(M) = (product_a m_a!)(product_b l_b!) / product_{a,b} M_ab!.

Indeed, split each labeled A type class into destination type classes and then biject the allocated A vertices to each labeled B type class. Enumerate all (n+1)^(4^k) possible integer matrices, discarding those with wrong margins. This is polynomial for fixed k; it is not a uniform polynomial bound for growing k.

If total B edge count is included in S, subtract the number of observed edges to obtain the required residual count t. For this injection g, let r1 be the number of A edges among V_A and r0=choose(n-k,2)-r1. The probability R(g,t) that the unobserved B edges total t is the coefficient of z^t in

    (w(1,0)+w(1,1)z)^r1 (w(0,0)+w(0,1)z)^r0.

It depends on g, not on M or on the particular residual bijection. The coefficient is exactly computable by polynomially many rational operations (sequential Bernoulli count DP). If total edge count is not used, take R=1. Invalid counts have zero weight.

The prior on pi is uniform, so the posterior weight of each pair (g,M) is proportional to

    W_int(g) * N(M) * W_cross(M) * R(g,t).

All weights can be summed and normalized exactly as rationals of polynomial bitlength: use the common denominators for the O(n^2) edge-probability factors, factorials of bitlength O(n log n), and polynomially many summands for fixed k. No permanent oracle is assumed. The type-table step is related to established bounded-rank permanent/counting methods (Barvinok, 1996; see [Univariate Ideal Membership Parameterized by Rank, Degree, and Number of Generators, FSTTCS 2018](https://doi.org/10.4230/LIPIcs.FSTTCS.2018.7), abstract). We give the elementary count for this particular posterior directly and make no claim of a new general counting method.

## 4. Posterior sampler

Draw (g,M) with the above weights, then sample uniformly among the N(M) residual labeled bijections by random allocation within each A class and uniform matching to each B class. This yields pi' with the exact ideal posterior marginal given S. Keep the observed B edges unchanged. For each remaining unordered B label pair, generate a Bernoulli edge with parameter w(A_{pi'^{-1}(i),pi'^{-1}(j)},1). If the total residual count t is specified, sample these Bernoulli bits jointly conditioned on their sum t using the same suffix-count DP: for each edge and remaining count, its probability of 1 is the product of its own success probability and the suffix probability at count minus one, divided by the current suffix probability. The zero branches are never taken in the exact rational sampler. This yields B' with exactly the ideal conditional law jointly with pi'.

For bounded-time bit complexity, draw rational discrete weights using integers with common denominator. Uniform integer draws in [0,W-1] use ceil(log2 W) random bits, retry at most L^2 times, and on failure take a deterministic legal outcome (handle W=1 directly). Each attempt succeeds with probability at least 1/2. The number of such draws is polynomial for fixed k, so coupling the capped sampler to the exact rational sampling process gives error at most poly(n) 2^(-L^2), negligible uniformly on ideal-supported S. All exceptional tapes terminate within a polynomial bound. No actual graph samples or code were generated or run in this pass.

## 5. Public receiver simulation on the full honest key/challenge distribution

In the ideal experiment, (B,pi) and (C,K) are conditionally independent given S: the sender's entire random operation factors through S, and its coins are fresh. Consequently replacing (B,pi) by an independently sampled exact posterior pair (B',pi') leaves the joint distribution (S,B,pi,C,K) invariant, with the corresponding replacement of the key variables. It is essential that both C and K, not C alone, factor through S. The attacker computes S from the public original A,B, generates the posterior pair, and invokes the original receiver on (A,B',pi',C), including fresh receiver coins.

Let e_n be the correctness error of the proposed receiver on the actual finite honest key/challenge law. Exact ideal resampling has exactly the ideal correctness probability. Switching the original actual experiment to the ideal experiment, and switching the ideal correctness comparison back to actual, costs at most twice the negligible original joint TV error. The capped resampling adds another negligible error. Thus the public receiver simulation outputs the sender's original K with probability at least 1-e_n-negl(n), averaged over the **full original honest source**. This is a classical polynomial-time attack and therefore also available to a quantum adversary. It does not require a repeated key, query oracle, secret leakage, or successful recovery of the original pi.

For a fixed-length ell-bit proposed KEM key, comparing the simulated receiver output with the challenge key distinguishes the real-key experiment from independent uniform key with acceptance gap at least 1-e_n-negl(n)-2^(-ell). Reject malformed simulated outputs. For a bit-encryption interface the analogous simulation predicts the sender's bit with the corresponding correctness probability. These are conditional impossibility statements for any proposed interface satisfying Section 1, not an implementation or a claim that a particular ciphertext construction exists.

**Original-verifier distinction:** pi' is a posterior witness for the simulated observation (A,B'), not necessarily an accepted witness for the original (A,B). We make no claim of full-original-observation inversion from this attack. The #366 any-witness statement and its bounded low-degree/quantum scope are unchanged. Key indistinguishability fails for this interface without needing to solve the original graph inversion problem.

For k=0 the result already covers arbitrary sender use of A plus B's edge count. For fixed k>0 it covers use of O(kn) incident-edge bits plus the count, not merely a constant number of individual edge queries. The bound on k, independence of the anchor choice from the hidden remainder, the exact original edge law and factorization of the joint sender output are indispensable. A general sender using both full labeled graphs, a growing anchor set, an adaptively hidden choice depending on B, or a new source is not covered. No assertion of general graph-alignment or KEM impossibility follows.

## 6. Decision and genuinely different next mechanism

**PIVOT** from routine correlated-overlap KEM design. Keep the graph-overlap relation as an analytical reserve with independently grounded restricted full-input evidence; retain **FREEZE** for fixed-alignment reuse and now for the bounded-star/count interface. This bounded follow-up did not find a concrete nonreducible public sender/efficient private receiver that uses the complete joint law. The new result demonstrates why key inversion hardness alone is insufficient. Reopen on a specified full-two-view sender whose receiver's advantage survives conditional resampling, has a concrete independent average-case security proposition, and is not a relabeling of hidden shrinking sets, noisy linear equations, or established group actions. Do not increase the number of anchors or tune the graph density merely to move beyond this theorem.

Independent literature triage:
- [Bogdanov, Jones, Rosen and Zadik, Low-degree Security of the Planted Random Subgraph Problem](https://arxiv.org/abs/2409.16227), abstract and Sections 1/1.1 inspected: evidence for low-degree indistinguishability of planted induced subgraphs, including leakage regimes, and conditional PSM/secret sharing applications. Their dealer knows the embedding (Construction 1); this does not supply a public encapsulator for our recipient's private graph alignment. Do not promote the related graph mechanism simply because it has other cryptographic applications.
- [Ghosal, Hair, Jain and Sahai](https://arxiv.org/abs/2611.11701), abstract: PKE from a strong planted-clique assumption plus a separate noisy k-LIN-over-expanders conjecture; neither premise is our graph-overlap evidence. Not a solution to the independent-assumption objective.
- [Li, Algorithmic Contiguity from Low-Degree Conjecture and Applications in Correlated Random Graphs](https://arxiv.org/abs/2502.09832), abstract: conditional hardness of partial alignment, not an encapsulation interface. [Near-Quadratic Error-Free Graph Matching above Otter's Threshold](https://arxiv.org/abs/2611.02281), abstract: upper-bound direction, not transferable below its threshold without proof.

Return investment to independent native public-key-oriented discovery. A concrete next selection criterion is a public evaluation/sampling mechanism on an honest key that uses both sides of its native secret-dependent relation inseparably, with an explicit private correctness advantage and a matched lossiness or computational indistinguishability proposition on the entire public key/challenge distribution. Start from externally supported asymmetric mechanisms; do not spend another pass on generic interface lemmas alone or revive previously frozen lines without their reopening criteria. No new independently justified native family was established in this pass.

Analytical self-review: verified edge conditional probabilities, injection prior, type multiplicities, residual-count invariance, exact rational weighted sampling, uniform capped coupling, full actual joint-law comparison and real-versus-random acceptance gap. No independent expert validation or formal proof-assistant verification. No new source execution, tests of a candidate, production code, nomination, assumption admission, KEM specification or security claim. F1 OPEN; F2-F5 NOT PASSED; F6 NOT AUTHORIZED. Field 15 unmet; N1-59 last, N1-60 free. **GLOBAL NO NOMINATION.**
