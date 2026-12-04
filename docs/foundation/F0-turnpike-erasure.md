# F0: Exact turnpike reconstruction with erased distances

**2026-12-04. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** Two hidden marks with all incident measurements retained suffice for polynomial any-witness recovery on a separated finite ruler. Unlike the full-data proof, a third complete anchor is unnecessary: connected components resolve the independent reflection choices. This is a sufficient easy-case theorem, not an algorithm for all erasure patterns.

## Source and complete verifier

The established Min Partial Digest Superset and cardinality-bounded variants ask for a ruler covering a multiset of observed distances. Cieliebak, Eidenbenz and Penna prove worst-case NP-hardness for their variants (Definitions 1.2–1.3 and Section 2). Their optimization problem is not an average-case result for the following fixed-cardinality, bounded-grid source. [Primary paper, 2005](https://paolopenna.com/papers/tcs05partialdigest.pdf) · [DOI](https://doi.org/10.1016/j.tcs.2005.08.030). The shifted signed-support intersection follows the earlier [finite-grid](F0-turnpike-finite-grid.md) and [cyclic](F0-beltway-cyclic-grid.md) screens; the erasure law and component argument below are an analytical extension, without a claim of independent novelty.

Fix n ≥ 2, b ≥ 1 and M = 2^b ≥ n. Draw n independent uniform b-bit coordinates with latent labels. On any repeat, replace the labeled coordinates by x_i = i for 0 ≤ i < n. The collision probability is ρ ≤ binom(n,2)/M; conditional on distinct draws the labeled coordinates are uniform without replacement. Independently of these coordinates, retain each unordered pair with probability p = r/2^h, where 0 < r < 2^h. Draw exactly h independent bits per pair, retaining it if the resulting integer is below r. Let G denote the hidden retention graph. No conditioning on its edges, connectivity, or complete anchors is performed.

Publish P = (n,b,h,r,D), where D is the sorted multiset of positive distances for retained pairs, including each retained occurrence separately. Unary n,b,h and a self-delimiting representation of D make the public bit length O(n+b+h+n²b) and allow polynomial verification in explicit input size even if D is empty. Generation takes nb+h·binom(n,2) unbiased bits and polynomial work on every draw.

A witness is exactly n strictly increasing integer coordinates Y starting at 0 and below M. Write Δ(Y) for its full distance multiset. The verifier checks the shape, all public parameters and

    count_D(d) ≤ count_Δ(Y)(d) for every observed d.

Sorting the two lists or merging counts suffices. Equivalently there exists a binary mask on unordered pairs of Y whose retained multiset is exactly D. The per-value inequalities permit a distinct pair occurrence for every observation and therefore certify the entire list, not just its support. Since 0 < p < 1, every such mask has positive probability; no unobserved distance is prohibited. The normalized planted ruler passes. Neither its original latent labels nor the original erasure mask need be recovered. The acceptance relation does not require the witness to have the same sampling probability as the planted ruler.

## Deterministic two-anchor section

Let S = {0} ∪ {±d : d occurs in D}. First try the fallback interval {0,…,n−1} against the full verifier. Then for each positive a in S:

1. Form C = S ∩ (a+S), using ordinary signed integer arithmetic, and remove 0 and a from C to obtain B. The reflection R(z) = a−z preserves C and B.
2. On B put an undirected edge between distinct z,w exactly when z−w belongs to S.
3. Compute connected components. Reflection permutes the components. Skip the anchor if any component is mapped to itself. For every unordered pair of reflected components choose the one with smaller least coordinate.
4. Adjoin 0 and a to the union of the selected components. Require exactly n points and span below M; subtract the minimum and run the complete original verifier. Return only an accepted witness.

If all anchors fail, report failure. The empty graph of interior candidates is allowed. There are O(n²) anchor values, O(n²) candidate vertices for each and O(n⁴) possible edges per anchor. Membership via sorted S and graph traversal give O(n⁶ log n) operations on O(b+log n)-bit words, including full-verifier calls. A sparse graph implementation is not needed for this polynomial bound.

## Proof for two complete anchors

Assume G has two distinct universal vertices, meaning all n−1 incident pairs at each are retained. For their coordinates u,v choose the order u < v, and write a = v−u > 0. Put A = {x_i−u}. Two sufficient separation conditions concern the **full planted** signed difference set T, including zero, not just S.

1. For z outside {0,a}, if z and z−a are both in T, the two ordered pairs producing z and −(z−a) form a directed two-edge path from u to v.
2. For all interior labels i,j (i.e. outside the anchor pair, including i=j), x_i+x_j−u−v is outside T.

Both anchor distances to each point are present. Thus A ∪ R(A) is contained in C. Conversely, z∈C outside the anchors gives two signed differences summing to a. Condition 1 means they arise along the two-edge path through some x_i, hence z is x_i−u or v−x_i. Therefore C = A ∪ R(A). Condition 2 excludes zero, so the two interior copies are disjoint, and excludes all edges between the copies, since S ⊆ T.

The graph restricted to A without the anchors has one vertex per remaining planted mark, and contains every retained non-anchor pair. Reflection gives an isomorphic disjoint copy. For each component pair in step 3 the procedure chooses exactly one orientation of the corresponding set of planted labels. This retains one representative per label. An observed non-anchor pair lies within one component and is preserved under its common orientation. For each interior label, reflecting it simply exchanges its two distances to the anchors; both occurrences are retained. The anchor-to-anchor distance itself is unchanged. Hence every observed pair occurrence can be matched injectively to a distinct pair in the output: use the vertex correspondence on non-anchor pairs and exchange the two anchor incidences for each reflected label. This proves the multiset criterion, even with repeated observed values.

All selected positions lie between min(A ∪ R(A)) and max(A ∪ R(A)), but this alone does not bound the span by M−1 when the anchors are not extrema. To ensure the span bound, use the additional selection step below instead of the smaller-least-coordinate choice in step 3 whenever a candidate fails the span check.

For each possible left endpoint L in C, retain a component orientation only if all its vertices are in [L,L+M−1]. Require that both anchors are in this interval and that each component pair has at least one allowed orientation; choose the allowed one with smaller least coordinate in a tie. Try every such L and verify every resulting candidate, including its normalization. For the true anchor, L = min A belongs to C, and the original orientation of each component is allowed. Thus some candidate has span below M and passes. This adds at most O(n²) interval trials per anchor; component extrema and a linear traversal per interval take O(n⁴) operations per anchor, and each possible full-verifier call costs O(n² log n). The overall O(n⁶ log n) bound is unchanged. The procedure can simply always use interval trials, replacing the initial unconstrained orientation choice.

There is no assertion of unique reconstruction. For example, take the ruler {0,2,3,10} and retain exactly the five distances incident to the two endpoints. The output {0,2,7,10} has the same five retained observations, though its missing interior distance changes from 1 to 5. This is a hand-checkable ambiguity, not a counted experiment.

## Probability under the independent pair-erasure law

On the distinct branch, fix a retention graph with at least two universal vertices. Select the least two such labels for the proof, independently of coordinates. Ordering their coordinates is immaterial: both conditions are invariant under exchanging anchors. For each fixed label pair, the first condition can fail only through a nonidentity affine equation involving two ordered pair differences whose sum is the anchor difference. A formal coefficient identity occurs exactly when the two directed edges form the stated path. There are at most n⁴ choices. In the second condition the sum of coefficients on interior labels is 2 on the mixed-expression side and one of −1,0,1 on the single-difference side, so its at most n⁴ equations are nonidentities. Condition on all but a label with nonzero coefficient; its coordinate is uniform over M−n+1 remaining positions, and each integer affine equation has at most one solution. The conditional union bound is β = min(1,2n⁴/(M−n+1)).

Let U be the number of universal vertices of G. With μ = E[U] = n p^(n−1), the exact variance is

    Var(U) = n p^(n−1)(1−p^(n−1))
             + n(n−1)(p^(2n−3)−p^(2n−2)).

Indeed, two given vertices are universal precisely when their 2n−3 distinct incident pairs are retained. If μ > 1, Chebyshev gives Pr[U<2] ≤ min(1,Var(U)/(μ−1)²). Also Var(U)/μ² ≤ 1/μ+(1/p−1). For n tending to infinity, fixed 0<ε<1 and 1−p ≤ (1−ε) ln(n)/n, μ tends to infinity and p tends to one, so Pr[U<2] tends to zero. The unconditional failure bound, including the fallback branch, is

    Pr[failure] ≤ (1−ρ) min(1, Pr[U<2]+β).

For M ≥ 2n the affine contribution is O(n⁴/M). The algorithm always checks the original verifier. The bound also holds with the graph-event term for any efficiently sampled retention graph independent of the coordinates, if its full verifier is the same unrestricted mask relation. It is not a proof of high-probability success at constant p<1: the union bound Pr[U≥2] ≤ binom(n,2)p^(2n−3) then tends to zero. This describes the sufficient event, not an upper bound on the algorithm's success.

If a separate source forces two latent anchors to be complete, its support imposes that extra mask constraint. For pair erasures with all other pairs independently retained with 0<p<1, an exact verifier can enumerate all anchor pairs of Y and require their incident multiset H to be contained in D and D to be contained in Δ(Y). These two count tests are equivalent to completing a mask containing every anchor incidence. The same algorithm with this stricter final check succeeds under the two separation conditions: the reconstructed anchors keep their incident multiset unchanged. The fallback also satisfies the stricter verifier on its honest branch. The resulting failure is at most (1−ρ)β. This separate conditional-support variant is not the independent Bernoulli source conditioned on a graph event, and its guarantee cannot be attributed to that source without the graph-event term.

## Whole-value erasures

A different exact law retains all occurrences of each distinct positive distance value with independent probability p, or erases them all. For example, draw the same bounded number of independent h-bit blocks and use one block per distinct value in sorted order, ignoring the rest. The source remains unconditional. Its complete verifier instead requires count_D(d) = count_Δ(Y)(d) for every observed d, in addition to the shape checks. It is equivalent to existence of an all-or-nothing mask on distance values. The inequalities in the first verifier would be insufficient.

Under the two-anchor separation conditions and a complete anchor pair for the retained graph, the component algorithm also preserves exact counts of all observed values. All anchor incidences are preserved as a multiset. Non-anchor pairs with both endpoints in the same orientation preserve their distance; pairs with different orientations have an absolute difference outside S by condition 2. Such mixed pairs could not originally be retained, because all retained non-anchor pairs join the same component. Thus no new occurrence of an observed value appears and no original occurrence is lost. Run the stricter value verifier, including on the fallback.

On the distinct-coordinate branch, the event of two equal positive distances from different unordered pairs has probability at most min(1,n⁴/(M−n+1)), by the same nonidentity signed-affine comparison and union bound. Couple independent pair and value masks by assigning the value mask from the independent block of the least labeled pair realizing that value. Conditional on coordinates, those selected blocks are independent. Off the equal-distance event the two retention graphs agree exactly. Consequently the whole-value source has unconditional failure at most (1−ρ) min(1,Pr[U<2]+β+min(1,n⁴/(M−n+1))), using U from the independent-pair law. The extra term accounts for the dependence of the value-erasure graph on the coordinates. This is an upper bound, not an identity of the two source laws. No claim is made for combined erasures and bounded measurement errors, general dense grids or general constant-retention regimes.

A multiplicity control: D=(1,1) is not accepted by Y={0,1,3} under the pair-erasure verifier, though the observed support is included. D=(1) is accepted by Y={0,1,2} under pair erasures but rejected under whole-value erasures. These checks are analytical only.

## Admission

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | Explicit parameters and sorted retained distance occurrences. |
| 2. Witness | Exactly n distinct normalized grid positions. |
| 3. Generation | Bounded independent grid and dyadic mask draws; deterministic collision fallback. Separate pair and value laws. |
| 4. Public verifier | Check every occurrence by count inequality, or count equality on observed values for whole-value erasures. The forced-anchor variant has a further mask check. |
| 5. Success equivalence | Any ruler accepted by the specified full verifier wins. |
| 6. Multiplicity | Missing measurements permit independent component reflections; not a full fibre characterization. |
| 7. Representation | Signed integer support, component graph and explicit counts. |
| 8. Canonicalization | Fixed anchor and interval order, deterministic component orientations, final verifier. |
| 9. Local constraints | Two complete anchors constrain the support intersection. Retained edges force consistent orientations. |
| 10. Noise | Erasures only; retained measurements exact. |
| 11. Fibre recovery | One accepted witness in polynomial bit time on the sufficient event; explicit unconditional bounds. |
| 12. Controls | Collision fallback, multiplicity checks and the reflected-interior example. |
| 13. Validation law | Unfiltered dyadic independent draws; graph-event and affine probabilities distinguished. |
| 14. Quantum screen | Classical polynomial recovery already suffices in the stated high-retention sparse-grid regime. |
| 15. Independence | Established Partial Digest Superset and support-intersection prior art; no affirmative Field 15 evidence. |

**ANALYTIC REJECT for the proved easy regimes; general erasure regimes remain unadmitted.** Field 15 unmet. GLOBAL NO NOMINATION. Zero new numerical cases.
