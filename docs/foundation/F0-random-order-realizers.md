# F0: Random partial orders and exact realizer recovery

**2026-12-04. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** This is an independently motivated order-theoretic source, not a distance reconstruction or a count projection. The original witness problem is exactly classical order-dimension search. A polynomial-size directed coloring formulation preserves any-witness recovery, the two-order control has a deterministic polynomial section, and the many-order regime becomes an antichain with high probability. No average-case hardness or new primitive is established for three orders.

## Published source and unconditional finite law

The random k-dimensional order is obtained by intersecting independent random total orders: see [Winkler, The Infinite Random Order of Dimension k (1985)](https://www.numdam.org/item/PDML_1985___2B_37_0/) and [Bollobás and Brightwell, Random high-dimensional orders](https://www.cambridge.org/core/journals/advances-in-applied-probability/article/abs/random-high-dimensional-orders/DD0F2E931DEE90622F444BC565C0CFAD). Independent continuous coordinates have independent uniform rank permutations. We use a finite-bit approximation with all draws retained; it is not the uniform law on posets of dimension at most k.

Let n >= 2, N=n!, B=ceil(log2 N)+n and 2 <= k <= n+ceil(3 log2 n). Independently draw k uniform B-bit integers. Reduce each modulo N and unrank the result in lexicographic permutation order on [n]. Publish P=(n,k,R), where x R y iff x precedes y in every drawn permutation. The primary source is k=3; k=2 and k=ceil(3 log2 n) are controls. All permutations have positive probability. No rejection, conditioning on exact dimension, or solver-dependent filtering occurs.

Write 2^B=qN+r, 0<=r<N. A permutation of rank j has probability p_j=(q+1)/2^B if j<r, and q/2^B otherwise. For an ordered tuple W, its probability is the product of its k rank probabilities. If F(P) denotes the set of all ordered k-realizers of R, the exact output law is the sum of those products over F(P), and the conditional planted law is the normalized product on F(P). The seed bits are not themselves witness entropy: the tuple min-entropy is at least -k log2(1/N+2^(-B)), and its support entropy is at most k log2 N. The source is within total variation distance k N/2^B <= k 2^(-n) of independent uniform permutations, by the one-coordinate bound and product coupling.

The public verifier checks n,k, a well-formed strict partial order on the labeled ground set and k explicit permutations, allowing repetitions. For every ordered pair of distinct elements it compares the public relation with the intersection of the k permutation orders, including **all nonrelations**. It accepts precisely F(P); the attacker need not recover the sampled orders, their order of appearance, or their ranks. The explicit public encoding has O(n^2+log k+log n) bits; witness size O(kn log n). Factorial arithmetic, unranking, intersection and full verification have polynomial bit complexity. Under the ideal uniform source, comparisons within disjoint pairs of labels are independent, with each direction having probability 2^(-k) and incomparability 1-2^(1-k). Thus for fixed k the largest probability of any full public order is at most (1-2^(1-k))^floor(n/2)+k 2^(-n) under the finite law. This supplies a linear output min-entropy lower bound for fixed k, not an inversion lower bound.

## Exact public coloring relation

Classical dimension is the minimum size of a realizer, with repeats permitted to pad a smaller one. [Felsner and Trotter, Dimension, Graph and Hypergraph Coloring (2000)](https://doi.org/10.1023/A:1006429830221) characterize realizers by reversible sets and alternating cycles. The directed acyclic coloring version is also explicitly described in [this dimension-theory thesis record](https://acikerisim.sdu.edu.tr/handle/123456789/29687?show=full). The following direct witness conversion is included to avoid treating a decision equivalence as an attack.

Use vertices I={(x,y): x and y incomparable in R}, with both directions included. Place an arc from (x,y) to (u,v) exactly when x<=_R v, where <=_R is the reflexive closure. The graph has at most n(n-1) vertices and O(n^4) arcs. A color class S is valid if its induced digraph has no directed cycle.

* Given an accepted realizer, color each (x,y) by the first order in which y precedes x. A directed cycle of one color would imply a strict cyclic chain in that order, using the reversed pairs and x<=_R v. Hence each class is acyclic.
* Given any valid k-coloring, for each class add y->x to the public strict-order DAG for every (x,y) of that color. A directed cycle must use at least one added edge; its successive added edges, separated by zero or more original edges, would give a closed directed walk among the corresponding incomparable pairs in the class. Such a walk contains a directed cycle, contradicting acyclicity. A deterministic topological sort therefore gives a linear extension reversing all pairs in that class. Empty classes are allowed.
* Intersect those k linear extensions. Every public comparability survives in every extension; each ordered incomparable pair is reversed in at least one. The intersection is exactly R. Run the full original verifier before returning.

This gives polynomial search reductions in both directions for every instance, not merely a bound on the chromatic number. The graph representation is polynomial even if the collection of alternating-cycle hyperedges is exponential. Acyclic coloring is verified by graph traversal, not by enumerating cycles. The induced random graph law is the pushforward of the stated permutation source; it is not an independent-edge random graph or an ordinary planted graph-coloring law. No transfer of average-case hardness from generic coloring is asserted. For k>=3 the general dimension decision problem is NP-complete ([Yannakakis and subsequent complexity work](https://doi.org/10.1137/15M1007720)); that is a worst-case statement, not a result about this planted distribution.

## Two-order control: a section for every feasible instance

For k=2, build the undirected graph of incomparable pairs and find a transitive orientation Q. Existence follows from any two-realizer: on incomparable pairs its two orders disagree, so the restriction of the first gives a transitive orientation. Indeed, if x Q y Q z then the first order has x<y<z and the second has z<y<x; hence x,z are incomparable and x Q z. A polynomial transitive-orientation algorithm is known ([McConnell and Spinrad, Modular decomposition and transitive orientation](https://doi.org/10.1016/S0012-365X(98)00319-7)).

Both R union Q and R union reverse(Q) are tournaments. A directed triangle would have two consecutive edges of the same type; transitivity of that type contradicts the third edge. A tournament without directed triangles is transitive, so both are total orders. Their intersection is R. Read the permutations and run the original verifier. This is a deterministic polynomial any-witness algorithm for every feasible two-order input, independently of the precise sampling weights. It also works with padding for any input of dimension at most two, not merely one generated with k=2.

## Many-order control: high-probability collapse

Set k=ceil(3 log2 n). Under independent uniform permutations the probability that a fixed unordered pair is comparable is 2^(1-k). A union bound over all pairs gives Pr(R nonempty) <= n(n-1)2^(-k) <= 1/n. The finite source changes the bound by at most k 2^(-n). On an antichain, return the increasing and decreasing label orders, padding by repetitions to k and checking the original verifier. This succeeds with probability at least 1-1/n-k 2^(-n) on the honest law. There is no claim of efficient inversion on the remaining inputs.

For exact planted tuple recovery, any estimator can succeed on antichain inputs with unconditional probability at most the maximum single tuple probability, (1/N+2^(-B))^k, because the public output is constant on that event. Even granting perfect recovery outside it gives overall success at most 1/n+k 2^(-n)+(1/N+2^(-B))^k, which tends to zero. This demonstrates that vanishing exact planted recovery does not establish any-witness hardness, even for this independent source.

## Admission

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | Explicit labeled strict order R and n,k. |
| 2. Witness | Ordered k-tuple of permutations whose intersection is exactly R. |
| 3. Generation | Fixed-bit independent rank draws, modulo n! and unranking; exact weighted law, no filtering. |
| 4. Public verifier | Check permutations and every pair in the complete intersection, including nonrelations. |
| 5. Attacker success | Any accepted realizer, not recovery of the original tuple. |
| 6. Accepted multiplicity | Entire realizer fibre, permutation-of-orders symmetry, exact weighted posterior; no general fibre count claimed. |
| 7. Representations | Classical order dimension, reversible incomparable pairs, alternating cycles, polynomial-size acyclic coloring. |
| 8. Canonicalization | Topological-sort section given a coloring; transitive orientation gives an unconditional section in dimension two. |
| 9. Local constraints | Directed two-cycles already force different colors; longer directed cycles are retained, not replaced by pairwise constraints. |
| 10. Noise | Exact order with no noise; no distance-to-order approximation. |
| 11. Fibre recovery | Every valid coloring lifts to an original-verifier witness, and every witness produces a coloring. |
| 12. Matched controls | Same source and full verifier at k=2 and k=ceil(3 log2 n); the latter separates planted recovery from accepted recovery. |
| 13. Validation law | Analytic bounds on the unconditional finite law, zero numerical cases. No experiment authorized. |
| 14. Quantum screen | Classical polynomial control algorithms already suffice in the stated regimes; no identified HSP/hidden-shift formulation or quantum hardness result for k=3. Generic search does not justify a claim. |
| 15. Independence | The full relation is the established order-dimension/acyclic-coloring search problem. No independently justified average-case obstruction or distinction from that known representation is established. Field 15 unmet. |

**Disposition.** NO ADMISSION. Polynomial exact rejection for the two-order control; high-probability any-witness collapse for the many-order control. Fixed-three-order average-case recovery remains unresolved in this screen. The exact conversion to a known search problem is not an efficient solver for all three-dimensional orders. No N1 allocation, implementation, experiment or cryptographic claim. GLOBAL NO NOMINATION.
