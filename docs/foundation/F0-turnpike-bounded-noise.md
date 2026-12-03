# F0: Full-witness turnpike reconstruction under bounded integer noise

**2026-12-03. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** On a sparse integer grid, endpoint constraints identify the measurement labels with high probability even under worst-case bounded additive noise. An integer difference-constraint solve then gives a witness at the original noise tolerance.

## Source and verifier

Sample n distinct marks with the bounded [finite-grid sampler](F0-turnpike-finite-grid.md#published-model-and-encoded-source), including its collision fallback. Use M = 2^b ≥ n ≥ 2 and a public integer radius 0 ≤ δ ≤ M. Each unordered pair supplies one signed-integer observation zᵢⱼ of its positive distance dᵢⱼ, with |zᵢⱼ−dᵢⱼ| ≤ δ. Publish the entire sorted list Z, including repeats, together with n, b and δ. The bound allows any choice of the errors after seeing the marks. A concrete bounded-time law takes δ = 0 or δ = 2^t and draws independent uniform errors from {−δ,…,δ−1} using t+1 bits per pair when δ > 0. No measurement is deleted or added. All public values have O(b+1) bits, and the total encoding has size O(n²(b+1)).

A witness is an increasing list of n integer positions in [0,M−1] with first position 0. Generate and sort its entire positive distance list. Accept if the two sorted lists agree entrywise within δ. This is equivalent to existence of a matching using every observation occurrence at distance at most δ. If a pairwise matching exists, for every rank j the first j true distances are matched to j values at most dⱼ+δ, giving zⱼ ≤ dⱼ+δ. Exchanging the roles of the lists gives dⱼ ≤ zⱼ+δ. The sorted matching itself proves the converse. Hence the planted ruler passes for all allowed errors.

Elder, Marçais and Kingsford study bounded noise and rounding. Their Theorem 15 recovers the multiplicity-qualified two-partition input to their ILP/LP under separation. The finite source below uses the same additive-gap principle on a restricted set of equalities to recover the measurement assignment directly. Its guarantee is for a witness satisfying the original radius. [Elder–Marçais–Kingsford, Sections 2.5 and 3.6](https://doi.org/10.4230/LIPIcs.WABI.2026.20)

## Deterministic reconstruction

First verify the fallback ruler {0,…,n−1}. For n = 2 also try the smallest positive integer within δ of the observation that is below M, if there is one. For n ≥ 3 use the following procedure, retaining occurrence indices.

1. Take the greatest observation as ŵ. Retain every other occurrence z for which a non-maximum occurrence with value z′ (possibly the same occurrence) satisfies |z+z′−ŵ| ≤ 3δ.
2. Choose the smallest retained value a. Keep a and every retained occurrence z whose distance |z−a| lies within 3δ of some observation. Add 0 and ŵ. Sort these trial positions and require exactly n distinct increasing positions starting at 0.
3. Compute and sort the distances of the trial positions, retaining pair labels. Assign the sorted measurements to these labels by rank. Denote the resulting assignment by z(i,j).
4. Solve the integer difference constraints z(i,j)−δ ≤ yⱼ−yᵢ ≤ z(i,j)+δ for all i < j, together with yᵢ₊₁ ≥ yᵢ+1 and yₙ−y₁ ≤ M−1. Normalize the resulting coordinates by subtracting y₁. Return a witness only after invoking the full verifier at δ.

An empty retention set, malformed trial ruler, infeasible constraints, or rejected result is failure. For inequalities yⱼ−yᵢ ≤ u use an edge i → j of weight u, adding a source with weight-zero edges to all vertices. If there is no negative cycle, shortest path distances give integer potentials that satisfy the inequalities. A negative cycle implies infeasibility by summing its inequalities. Bellman–Ford on O(n²) edges takes O(n³) arithmetic operations. Sorting and binary searches for the two retention rules take O(n² log n) operations. All arithmetic has polynomial bit complexity in n and b.

## Soundness on a separated ruler

Normalize the planted set to A = {0,W} ∪ I. Require the following margins on the exact distances.

1. All pair occurrences, together with the extra value zero, differ from one another by more than 6δ.
2. Every positive-distance sum u+v lying within 6δ of W comes from two directed edges forming the endpoint path 0 → s → W. The intermediate mark s is interior.
3. For s,t ∈ I, the signed value W−s−t differs from every signed distance, including zero, by more than 6δ.

The first margin keeps the maximum occurrence equal to the measurement of W and separates the true pair ranks. For the first retention rule the residual error in z+z′−ŵ is at most 3δ. Thus every genuine complementary pair is retained. The second margin excludes every other pair. Each retained occurrence therefore approximates a coordinate in A or W−A within δ, belonging to exactly one interior copy. Choose the orientation whose true mark corresponds to a. For two retained occurrences from that orientation the error in |z−a| is at most 2δ, so its measurement is within 3δ. For an occurrence from the other copy, a match would force an exact mixed signed difference within 6δ of a signed pair distance. The third margin excludes it. The resulting trial ruler has one mark within δ of each true mark, with the same order. Its pair distances have errors at most 2δ. The first margin therefore preserves both the measurement ranks and the trial ranks, so the two sorted orders identify exactly the same pair labels. The true ruler then makes all assigned difference constraints feasible. Any solution from the integer feasibility step passes the original verifier at δ.

## Probability and scope

As in the [exact analysis](F0-turnpike-finite-grid.md#explicit-finite-grid-bound), condition on distinct draws and fix the extrema at span w. Label the n−2 interior coordinates uniformly without replacement. For a fixed nonidentity affine expression using a nonzero interior coefficient, an interval of width 12δ contains the resulting values of at most 12δ+1 free-coordinate choices. The conditional probability of an accidental residual of magnitude at most 6δ is at most (12δ+1)/(w−n+2). An expression using only the two extrema reduces to a nonzero multiple of w because all coefficients in these expressions sum to zero. A residual that small requires w ≤ 6δ. This event also satisfies the same conditional bound because w−n+2 ≤ 6δ+1 there.

Each of the three margins involves O(n⁴) choices of pairs and labels. For separation, distinct positive pair occurrences correspond to different directed coefficient vectors. For endpoint sums the identically zero forms are exactly the two-edge paths. For mixed differences the coefficients on interior labels sum to −2 before subtracting the signed difference, whose contribution is in {−1,0,1}. Taking the union bound and using E[1/(W−n+2) | distinct] ≤ n/((n−2)(M−n+1)) gives failure probability O((δ+1)n⁴/M) for n ≥ 3 and M ≥ 2n. It also bounds unconditional failure because the fallback is always verified. The bound is uniform over all allowed error choices for the source ruler. For polynomial bitlengths and M ≥ (δ+1)n⁴·2^λ it is negligible in λ.

The output solves the bounded-error witness relation. It can differ from the planted ruler even using all observations. For δ = 1, the list (2,2,4) accepts both {0,2,4} and {0,1,4}. The proof requires the stated sparse regime and full observation count. It gives no corresponding bound for missing measurements, dense grids or larger error relative to the coordinate range.

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | n, b, δ and the full sorted list of noisy integer observations. |
| 2. Witness | Exactly n distinct normalized grid positions. |
| 3. Generation | Bounded grid source and bounded additive integer errors. |
| 4. Public verifier | Compare every occurrence by sorted rank within δ. |
| 5. Success equivalence | Any normalized ruler satisfying that full matching is valid. |
| 6. Multiplicity | The feasible fibre can include rulers with different exact distance lists. |
| 7. Representation | Explicit signed measurements and integer difference constraints. |
| 8. Canonicalization | Fixed anchor, sorting and a shortest-path potential select a witness under separation. |
| 9. Local constraints | Endpoint sums and one interior anchor label the input. All assigned intervals constrain the output. |
| 10. Noise | Every observation error has absolute value at most δ. The witness is checked at the same δ. |
| 11. Fibre recovery | One exact bounded-error witness on the proved event. |
| 12. Controls | Collision fallback and two distinct exact lists accepted at δ = 1. |
| 13. Validation law | Uniform grid draws with fallback and the specified bounded error model. |
| 14. Quantum screen | The classical algorithm already succeeds in polynomial bit time in the stated regime. |
| 15. Independence | Field 15 remains unmet for the established bounded-error turnpike relation. |

**ANALYTIC REJECT for the specified separated-source regime.** GLOBAL NO NOMINATION.
