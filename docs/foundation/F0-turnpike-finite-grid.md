# F0: Exact turnpike reconstruction on a finite grid

**2026-12-03. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** On the finite source below, a deterministic algorithm returns a witness for the full distance-multiset verifier with failure probability O(n⁴/M) on a grid with M ≥ 2n positions. Its bit complexity depends on log M.

## Published model and encoded source

Skiena, Smith and Lemke report O(n² log n) recovery of all solutions almost surely for points drawn at random from a real interval. The later chapter defines one observation per unordered pair and uses exact real arithmetic. A nonidentity equality of distances can hold with positive probability on an integer grid. The continuous result alone gives no finite-grid error bound. Jaganathan and Hassibi already studied finite random integer sets. Their Theorem 3.1 gives high-probability reconstruction from the support of the distances under its wider sparsity condition n = O(M^(1/2−ε)), in the notation used here. On any source where a support algorithm recovers the planted ruler up to translation and reflection, a final full multiset comparison accepts that ruler. The analysis below gives an explicit error bound, a simple intersection rule and bit costs for an encoded multiset. The continuous model's result is cited from the published abstract. [Skiena–Smith–Lemke, 1990](https://doi.org/10.1145/98524.98598) · [Lemke–Skiena–Smith, 2003, Section 1](https://dodona.be/exercises/1441444585/media/Lemke2003.pdf) · [Jaganathan–Hassibi, Theorem 3.1 and Sections 4–5](https://arxiv.org/pdf/1212.2386)

Fix n ≥ 2, b ≥ 1 and M = 2^b ≥ n. Draw n independent uniform b-bit integers in [0,M−1]. If a coordinate repeats, use the fixed ruler {0,1,…,n−1}. Otherwise use the set of drawn coordinates. The collision probability is ρ = 1−(M)_n/M^n ≤ binom(n,2)/M, where (M)_n is the falling factorial. The distinct branch is uniform over all n-subsets. Generation uses exactly nb unbiased bits and runs in bounded polynomial time on every draw.

Publish P = (n,b,D), where D is the sorted list of the binom(n,2) positive distances, retaining repeats. Each distance is a b-bit word. The public length is binom(n,2)·b + O(log(n+1)+log(b+1)) with self-delimiting parameter fields. The verifier checks the public shape and accepts a strictly increasing list Y = (0 = y₁ < … < yₙ < M) of b-bit coordinates exactly when the sorted list of all yⱼ−yᵢ for i < j equals D. The normalized planted ruler always passes. Translation preserves distances, and reflection preserves them after normalization. Any passing list is a valid witness. For example, {0,1,2,5} and {0,1,3,5} have the same distance support {1,2,3,4,5}. The full lists differ because the repeated distances are 1 and 2, respectively.

## Public reconstruction

Let W = max D and S = {0} ∪ supp D. Every normalized witness is contained in C = S ∩ (W−S) because its distances to both endpoints occur. For n = 2, verify {0,W}. For n ≥ 3, choose the smallest a in C other than the endpoints, or report failure if none exists. Form Y = {x ∈ C : |x−a| ∈ S}. Sort Y and run the complete original verifier before returning it. Sorting, set intersections and membership searches take O(n² log n) operations on O(b+log n)-bit words, including verification. The algorithm can fail on a feasible input.

Call the normalized planted ruler A = {0,W} ∪ I. Two conditions suffice.

1. For positive distances u,v with u+v = W, any two directed point pairs generating them form the two legs of a path from 0 to W through an interior mark.
2. For all s,t ∈ I, including s = t, the signed value W−s−t is outside the set of signed pair differences including zero.

The first gives C = A ∪ (W−A). The second excludes zero, so the two interior copies are disjoint. Both conditions are invariant under reflection. Orient A so that a ∈ I. All its marks pass the test against a. A reflected interior point W−t would require W−t−a to be a signed pair difference, which the second condition excludes. The output is exactly the oriented ruler. For any compatible normalized witness, each interior mark is in one of the two copies. A pair taken from different interior copies would create the same forbidden difference. Hence the full verifier fibre on this event consists of precisely the ruler and its reflection for n ≥ 3. For n = 2 there is one normalized witness.

## Explicit finite-grid bound

Condition on distinct draws. Fix the two extrema, of span W = w, and give the n−2 interior coordinates random labels. They are uniformly sampled without replacement from the w−1 interior positions. Given all other labels, each free coordinate is uniform over w−n+2 positions. An affine equality with a nonzero coefficient at that coordinate therefore has probability at most 1/(w−n+2).

For the first condition, enumerate at most n⁴ ordered choices of directed pairs. Write each sum of two directed differences as a coefficient vector on the point labels. A formal identity with the endpoint difference arises only from a two-edge directed path from minimum to maximum. The interior coefficient cancels, leaving one negative coefficient at the minimum and one positive coefficient at the maximum. All other equations have a nonzero interior coefficient or reduce to a nonzero multiple of w equaling zero. Positivity supplies the required orientations. For the second condition, enumerate at most n⁴ choices of two interior labels and one signed pair, allowing an equal-label pair for zero. In W−s−t the sum of coefficients on interior labels is −2, whereas for a signed pair difference the sum is in {−1,0,1}. Some interior coefficient therefore survives. The conditional union bound for failure of either condition is 2n⁴/(w−n+2).

The span of a uniform n-subset has probability (M−w)·binom(w−1,n−2)/binom(M,n) at w, for n−1 ≤ w ≤ M−1. For n ≥ 3 use the identity

    binom(w−1,n−2)/(w−n+2) = binom(w−1,n−3)/(n−2).

Summing with weights M−w and extending the range to include w = n−2 counts all (n−1)-subsets by their span. Consequently,

    E[1/(W−n+2) | distinct] ≤ binom(M,n−1)/((n−2)·binom(M,n))
                            = n/((n−2)(M−n+1)).

The two conditions fail with probability at most β = min{1, 2n⁵/((n−2)(M−n+1))} on the distinct branch. On the collision fallback, W = n−1 and S = C = {0,…,W}. The verifier accepts this entire interval, including its repeated distances. Unconditional search failure is at most (1−ρ)β. For M ≥ 2n this is at most 12n⁴/M, and for M ≥ n^(4+ε) it tends to zero as n grows. If n and b are polynomially bounded in λ and M ≥ n⁴·2^λ, the bound is negligible in λ with polynomial public size, generation and verification. For an absolutely continuous joint law of labeled real coordinates the nonidentity affine equalities have measure zero, after taking the finite union over possible labeled extrema.

On the distinct branch the unnormalized set has entropy log₂ binom(M,n). A public list generated under both conditions has at most 2(M−W) compatible unnormalized sets, including translations. Thus for any fixed d, the unconditional probability of D = d contributed by distinct draws satisfying both conditions is at most 2M/binom(M,n). The remaining probability mass is bounded by ρ+β. Large source entropy and a small normalized fibre can coexist with efficient recovery.

## Scope and admission

The proof concerns exact integer coordinates and the stated sampler. Arbitrary dense grids and noisy or independently rounded distances fall outside the sparse bound. Distinct distances alone do not ensure the two conditions. Bloom's rulers {0,1,4,10,12,17} and {0,1,8,11,13,17} have the same list of 15 distinct distances and are neither translations nor reflections. [Bloom, 1977](https://doi.org/10.1016/0097-3165(77)90013-9)

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | n, b and the explicit sorted distance list with multiplicities. |
| 2. Witness | Exactly n distinct normalized coordinates below 2^b. |
| 3. Generation | nb independent bits, a deterministic collision fallback and exact distance sorting. |
| 4. Public verifier | Check shape and compare the entire sorted distance list. |
| 5. Success equivalence | Any normalized ruler with the exact list passes. Reflections also pass. |
| 6. Multiplicity | Two normalized rulers on the proved event for n ≥ 3. Bloom's example has additional solutions. |
| 7. Representation | Explicit unsigned integers and endpoint differences. |
| 8. Canonicalization | The least interior member of C selects the orientation on the proved event. |
| 9. Local constraints | Distances to two endpoints constrain positions. One more anchor resolves orientation on the proved event. |
| 10. Noise | All comparisons use exact data. |
| 11. Fibre recovery | The public intersection and anchor test recover the oriented ruler under the sufficient conditions. |
| 12. Controls | Equal-support rulers with different counts, the collision fallback with repeated distances and Bloom's collision-free ambiguity. |
| 13. Validation law | Uniform grid draws with the explicit fallback. The probability bound includes both branches. |
| 14. Quantum screen | The classical algorithm already succeeds in the stated sparse regime in polynomial bit time. |
| 15. Independence | Field 15 remains unmet for the established turnpike relation. |

**ANALYTIC REJECT for the specified sparse source.** GLOBAL NO NOMINATION.
