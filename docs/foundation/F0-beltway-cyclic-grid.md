# F0: Exact beltway reconstruction on a cyclic grid

**2026-12-03. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** On a cyclic grid the maximum observed difference need not be an endpoint separation. Trying observed differences as anchors gives polynomial full-verifier reconstruction in the sparse regime. A complement identity also gives a dense regime with sparse holes.

## Cyclic source and original verifier

Use the [finite-grid turnpike sampler](F0-turnpike-finite-grid.md#published-model-and-encoded-source), with residues modulo M = 2^b ≥ n ≥ 2. Draw n independent uniform residues. Use {0,…,n−1} if a residue repeats. Conditional on distinct draws, the n-subset is uniform. The unconditional fallback probability ρ is at most binom(n,2)/M.

Publish n, b and the sorted list D of all n(n−1) directed residues xⱼ−xᵢ mod M for i ≠ j, with all multiplicities. The diagonal is implicit. Require an increasing list of n distinct residues starting at 0. The verifier regenerates and compares the entire sorted list. Translation and negation preserve this multiset. The input uses O(n²b) bits, and sampling and verification are polynomial in n and b. For an exact shorter-arc observation with known M, each unordered pair at distance d contributes d and −d to the directed list, including two copies when 2d = 0 modulo M. This gives a lossless conversion between the two multiset conventions. For a binary signal the full periodic autocorrelation at lag d is the multiplicity of d, with the diagonal value n at zero.

The regular-polygon binary relation is established beltway prior art. Bendory, Edidin and Mickelin identify its periodic autocorrelation and discuss collision-free ambiguities. Jaganathan and Hassibi already use shifted support intersections in their circular algorithm, including a step that selects a clockwise or anticlockwise completion. The argument here gives a direct finite-source estimate with an explicit input-bit bound and a full-count acceptance rule for the sparse regime stated below. [Bendory–Edidin–Mickelin, Sections 1 and 5.4](https://arxiv.org/html/2402.03787v2) · [Jaganathan–Hassibi, Section 5.1 and Algorithm 2](https://arxiv.org/pdf/1212.2386)

## Public anchor search

Let S = {0} ∪ supp D. First try the fallback ruler against the full verifier. Then for each a ∈ S other than zero, compute Cₐ = S ∩ (a+S). For n = 2 try {0,a}. For n ≥ 3 choose the least residue v in Cₐ other than 0 and a, skipping a when there is none. Form Y = {u ∈ Cₐ : u−v ∈ S}, where arithmetic is modulo M. Return a candidate only after checking the full verifier. Sorting and membership queries for at most n(n−1) anchors give O(n⁴ log n) operations on O(b+log n)-bit words, including verification for candidates of the required size.

For the proof label the distinct source coordinates x₀,…,xₙ₋₁, put a = x₁−x₀, and translate the planted set so it contains 0 and a. Denote the translate by A. The proof uses two affine conditions at this particular anchor.

1. For z outside {0,a}, if z and z−a are directed differences, their generating pairs give a two-edge directed path from x₀ to x₁ when the second pair is reversed.
2. For all labels i,j outside the anchored pair, the value x₀+x₁−xᵢ−xⱼ is outside S, including zero.

Every point in A or a−A lies in Cₐ. For the reverse inclusion, write z and z−a as differences. The first condition makes the two directed edges form the cited path. If its internal point is xᵢ, then z is xᵢ−x₀ or x₁−xᵢ, depending on which edge supplied z. Hence Cₐ = A ∪ (a−A). The second condition implies disjoint interior copies. It also excludes every difference between those two copies, since S is closed under negation. Orient A using the reflection x ↦ a−x so that it contains the chosen v. Every mark of that orientation survives the test against v, and all marks of the opposite interior copy are excluded. The candidate then passes the full verifier.

Under these conditions any compatible normalized witness lies in the same dihedral orbit as A. Indeed, any compatible witness realizes a, so it can be rotated to contain 0 and a. Its marks belong to Cₐ and its interior points cannot mix the two copies. It therefore agrees with A or a−A. The full fibre restricted to witnesses containing 0 is the set of translates and reflections containing 0, of size at most 2n.

## Finite-grid probability

On the distinct branch the labeled coordinates are uniform without replacement from M residues. Given all other labels, a chosen label has M−n+1 equally likely choices. A nonidentity affine equation involving it with nonzero integer coefficient c, where |c| ≤ 3, has at most gcd(c,M) ≤ 2 roots modulo 2^b. This upper bound also covers c ≡ 0 mod M at M = 2 when |c| = 2.

For the first condition, consider at most n⁴ directed-pair choices for the equation z−(z−a)=a, with both pair differences nonzero. The coefficient vector of the two edges after reversing the second equals that of x₁−x₀ as a formal identity exactly when the two directed edges make the two-edge path. Otherwise a nonzero coefficient with magnitude at most 3 remains, so the comparison costs at most 2/(M−n+1) in probability. For the second condition, consider at most n⁴ choices of two interior labels and one signed pair, allowing equal labels for zero. The sum of the coefficients on interior labels is −2 on the mixed side and one of −1, 0, 1 on the single-difference side. The equation therefore has a nonzero coefficient, also of magnitude at most 3.

The conditional failure probability is at most min{1, 4n⁴/(M−n+1)}. The fixed anchor from the source need never be marked public. The algorithm tries every nonzero observed difference. The fallback always passes its preliminary verifier call, so unconditional failure is at most (1−ρ) times the conditional bound. For M ≥ 2n the failure bound is O(n⁴/M). It is negligible in λ for M ≥ n⁴·2^λ when n and b are polynomially bounded in λ. These guarantees include the complete list of directed differences.

## Dense complements and limitations

For A ⊆ Z/MZ write ν_A(d) for the full count including diagonal terms at d = 0. For the complement, multiply the two complemented indicators at each lag and sum over residues. This gives ν_(Aᶜ)(d) = M−2n+ν_A(d) for every d. For n ≥ M/2 the public list can be converted to the full complement list in time polynomial in its explicit length because M ≤ 2n. If h = M−n is sparse and A is a uniform n-subset, its complement is a uniform h-subset. The distinct-branch reconstruction bound applies with h in place of n. Complement the returned witness, normalize it by translation and check the original dense multiset. The cases h = 0 and h = 1 are immediate. A bounded sampler for this dense regime can draw the h holes with the sparse sampler above and then complement them.

At n = M/2 every set and its complement have the same counts, including the diagonal. For example, in Z/8Z, {0,1,2,5} and {3,4,6,7} are complements. Their cyclic gap multisets {1,1,3,3} and {1,1,2,4} differ, so neither a rotation nor a reflection relates them. This is an exact ambiguity control. The complement identity supplies no reconstruction algorithm for the general balanced regime.

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | n, b and n(n−1) directed residues with multiplicities. |
| 2. Witness | Exactly n distinct residues, including 0. |
| 3. Generation | Bounded independent b-bit draws with the explicit fallback. The dense extension samples holes. |
| 4. Public verifier | Check shape and compare the entire directed multiset. |
| 5. Success equivalence | Any normalized set with the exact list passes. |
| 6. Multiplicity | A single dihedral orbit on the proved sparse event. Balanced complements can give different orbits. |
| 7. Representation | Residues of b bits and an explicit sorted multiset. |
| 8. Canonicalization | The public anchor order and the least third mark give a deterministic witness on the proved event. |
| 9. Local constraints | Two anchored differences constrain the candidate set, and a third mark resolves orientation on the proved event. |
| 10. Noise | All comparisons use exact residues and exact counts. |
| 11. Fibre recovery | The anchor search works directly for sparse sets and through complementation for sparse holes. |
| 12. Controls | The repeated-distance fallback, two copies at antipodal pairs and the balanced complement example. |
| 13. Validation law | Uniform distinct draws and the stated bounded sampler, with separate bounds. |
| 14. Quantum screen | The classical algorithm already succeeds in the stated regimes in polynomial bit time. |
| 15. Independence | Field 15 remains unmet for the established cyclic reconstruction relation. |

**ANALYTIC REJECT for the specified sparse source and its sparse-hole complement.** GLOBAL NO NOMINATION.
