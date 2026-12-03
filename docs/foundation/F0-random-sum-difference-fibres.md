# F0: Exact sum and difference supports of a random set

**2026-12-03. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** On Zhao's unconditional uniform source, enumerating logarithmic fringes and filling the middle gives a polynomial-time search for an accepted witness with probability approaching one. The verifier compares both supports in full.

## Source law and full verifier

Fix an integer n ≥ 1 and write [a,b] for the integer interval, empty when a > b. Draw A uniformly from all subsets of [0,n]. The n+1 membership bits are independent Bernoulli(1/2), including both endpoints. Publish P=(n,S,D), with S=A+A as a subset of [0,2n] and D=A−A as a subset of [−n,n]. Both are ordinary sets, so repeated representations count once. The empty set occurs with probability 2^−(n+1) and has two empty projections. There is no conditioning on cardinality, endpoints, or numbers of missing sums and differences. This is the uniform input law of [Zhao, Theorem 1.3 and Lemma 2.13](https://web.mit.edu/yufeiz/www/papers/mstd_density.pdf). The joint support verifier below is the F0 formulation. Zhao studies the coarser count statistic and already uses the equality of both supports for affluent sets with equal fringes in Proposition 5.4.

Encode S and D as two masks of length 2n+1, in increasing order and with the difference mask offset by n. A witness is a binary mask of length n+1 for B⊆[0,n]. Recompute the masks from every ordered pair in B×B, including the diagonal, and check both equalities S=B+B and D=B−B. Reject malformed dimensions and nonbinary masks. This checks missing values as well as present ones, and accepts B=∅ exactly on the empty pair. Generation uses exactly n+1 unbiased bits. Generation and verification take O(n²) indexed operations on O(log n)-bit words, with O(n) output bits. Witness size, extremal membership and multiplicities are absent from this relation. A verifier that additionally constrains them would require a separate analysis.

## Filling the middle

Fix 1≤k<n/2. Define F=[0,k]∪[n−k,n], M=[k+1,n−k−1], L=A∩[0,k], and R=(n−A)∩[0,k], where n−A denotes reflection around n/2. The filled set is B=(A∩F)∪M=A∪M.

The exact criterion for this particular fill is

- (M+A)∪(M+M) ⊆ S, and
- (M−A)∪(M−M) ⊆ D.

Indeed B+B includes A+A and the two displayed kinds of additional sums. B−B includes A−A, M−A, A−M and M−M. Since D is symmetric, the second inclusion also covers A−M. These conditions are necessary and sufficient, including when M is empty.

The public sufficient condition is simultaneous saturation of the two bands

- [k+1,2n−k−1] ⊆ S
- [−n+k+1,n−k−1] ⊆ D.

Every sum using an element of M lies in the first band. Every difference using such an element lies in the second. Thus the exact fill criterion holds on this event. Conversely, outside the two bands, membership is determined entirely by the fringes. For each t∈[0,k], membership of t in S equals membership of t in L+L, membership of 2n−t in S equals membership of t in R+R, and membership of either ±(n−t) in D equals membership of t in L+R. For example, a representation a−b=n−t has b+(n−a)=t with both summands nonnegative and at most k. These identities also prove that two sets with identical fringes and both bands full have the same pair of support masks.

The difference band uses ±n as the outer scale, as in [Zhao, Lemma 2.13 and Figure 1](https://web.mit.edu/yufeiz/www/papers/mstd_density.pdf). Definition 4.1 of this PDF prints ±2n in the difference interval. That interval extends outside [−n,n] for the stated k. The proof of Theorem 5.1 uses Lemma 2.13 for the difference band, and Proposition 5.4 uses precisely the equal-fringe implication above.

Saturation of the sum band alone is insufficient. Take n=12, k=3 and A={0,2,5,6,7,9,11,12}. The central sum interval [4,20] is covered by 2+2, the translates of [5,7] by 0, 2, 9, 11 and 12, the sums [5,7]+[5,7], and 9+11. Difference 8 is absent from A−A because no two members 8 apart occur. Filling M=[4,8] creates 4−12=−8 and 12−4=8. Simultaneous saturation can be stronger than the exact criterion. At n=8, k=1, A={2,3,5,6} and its fill [2,6] both have supports [4,12] and [−4,4], despite gaps in the public bands.

## Public search and success probability

For a fixed k, enumerate all 2^(2k+2) possible membership patterns on F in a fixed order. Fill M for each and apply the complete joint verifier. Return the first accepted set, or report failure. On a feasible saturated P, the unknown true fringe appears in the enumeration and its fill passes. The procedure never returns an unaccepted witness. Even on some unsaturated inputs it finds a witness, as when the exact criterion holds for at least one fringe completion.

For r=3/4, [Zhao, Lemma 2.13](https://web.mit.edu/yufeiz/www/papers/mstd_density.pdf#page=12) bounds the two failure probabilities. The union bound on the original unconditional law gives

    δ(n,k) = 3 r^(k/2)/(2−sqrt(3)) + 8 r^(k+2) + (n+1) r^((n−1)/3).

For a fixed positive integer d, choose k=5d·ceil(log₂(n+1)) when 2k<n. Since (4/3)^5>4, δ(n,k)=O(n^−d). The verifier-based deterministic search uses O(n²·2^(2k+2)) indexed operations, polynomial for fixed d. When 2k≥n, full enumeration uses at most 2^(2k+1) masks, also within the stated bound. Thus for each fixed d the success probability is at least 1−O(n^−d), with the polynomial degree depending on d. This gives a high-probability result for the specified source and an exact algorithm on feasible inputs whose bands satisfy the condition for the selected k.

On any feasible P, the posterior distribution of A is uniform on the full verified fibre because every input A has the same prior probability. At most 2^(2k+2) public support pairs have both bands full, by the fringe identities. For any s≥0, the unconditional probability of full bands and a fibre smaller than 2^(n+1−2k−2−s) is at most 2^−s: multiply the number of such public pairs by the maximum number of source sets in each fibre and divide by 2^(n+1). For logarithmic k and s, this gives fibre size at least 2^(n−O(log n)) with high probability. Conditional exact planted recovery on those fibres succeeds with probability at most the reciprocal of the fibre size. The public search still finds an accepted witness there.

## Field 15 disposition

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | n and two explicit support masks for sums and signed differences. |
| 2. Witness | Any subset of [0,n] encoded by its membership mask. |
| 3. Generation | n+1 independent unbiased bits followed by both support projections. |
| 4. Public verifier | Check shape and both full support equalities from all ordered pairs. |
| 5. Success equivalence | Any accepted subset succeeds. The source's missing-count statistic is a coarser observable. |
| 6. Multiplicity | Uniform posterior on the exact fibre, with exponentially many witnesses with high probability. |
| 7. Representation | Boolean pair support with three exact fringe identities. |
| 8. Canonicalization | First full-verifier-accepted saturated completion in a fixed enumeration. |
| 9. Local constraints | Extreme sums involve one fringe. Extreme differences couple the two fringes through L+R. |
| 10. Noise | The source and verifier use exact support. |
| 11. Fibre recovery | The deterministic fill yields one witness for every feasible pair satisfying the public band condition. |
| 12. Controls | The examples above distinguish joint saturation, sum-only saturation and the exact fill criterion. |
| 13. Validation law | Unfiltered Bernoulli(1/2) input. The analytic tail bound applies before any public filtering. |
| 14. Quantum screen | The classical search already succeeds with high probability in polynomial time on this law. |
| 15. Independence | Field 15 remains unmet. The proof uses Zhao's established fringe structure. |

**ANALYTIC REJECT for the specified dense source.** [Abboud, Fischer, Safier and Wallheimer, Theorem 1.2](https://arxiv.org/abs/2410.18661) concerns worst-case sumset-only recognition over the integers. Any corresponding claim for the joint problem or for an honest output distribution would require a separate argument. The result here covers the unconditional uniform source and the stated public saturation condition. No experiments or canonical stage allocation.
