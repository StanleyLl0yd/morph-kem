# F0: Exact pair marginals of a random tripartite hypergraph

**2026-12-04. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** Three count views of a hidden binary table give a weighted hypergraph projection. Small components of the public triangle constraints give polynomial recovery of an accepted table under a sparse product law. Alternating cubes can make the planted table unidentifiable, even in a two-slice control with a polynomial witness algorithm for every feasible input.

## Source and complete verifier

Let $A,B,C$ be publicly labeled, nonempty parts. In the balanced source they each have $n\ge2$ vertices. For a public dyadic $p=r/2^h$ with $0<r<2^h$, use one independent $h$-bit block for every cell $(a,b,c)$, assigning $X_{abc}=1$ if its block is below $r$. Set all other cells to zero. The public output contains the part sizes, the dyadic parameter encoded with its $h$-bit numerator, and the three explicit arrays
`M_AB[a,b]=sum_c X[a,b,c]`, `M_AC[a,c]=sum_b X[a,b,c]` and `M_BC[b,c]=sum_a X[a,b,c]`. The source uses a fixed number of draws, includes empty and full tables and retains all marginal counts, including zeros.

The original verifier checks the prescribed shape, binary entries and equality of **every** count in the three arrays. The fibre `F(M)` consists of all accepted tables. Every table in the fibre has positive source probability. The total $K=\sum_{a,b}M_{AB}[a,b]$ is the same across the fibre, so the probability of each of its tables is $p^K(1-p)^{|A||B||C|-K}$ before conditioning on $M$. Consequently the posterior on `F(M)` is uniform, and the optimal conditional probability of guessing the exact planted table is `1/|F(M)|`. The any-witness verifier accepts every member.

This is the established binary three-way table relation with prescribed two-dimensional marginals. It is also the weighted pair projection of a simple 3-uniform tripartite hypergraph. [De Loera–Onn, §1](https://arxiv.org/abs/math/0207200) treats statistical tables and other entry domains. [Bresler–Guo–Polyanskiy–Yao, §1 and Theorem 1.4](https://arxiv.org/html/2502.14988v1) recover the specific planted hypergraph from a weighted projection for the uncolored iid model below their threshold. The [Wang screen](F0-random-intersection-clique-cover.md) concerns Boolean adjacency with a fixed column budget. Here positive pairs alone would accept the set of all triangles in the public support graph. Exact counts can reject that table.

## Sparse any-witness guarantee

Build the public tripartite graph of positive margins. Its universe of candidate triples is its set of triangles. Any accepted entry equal to one is a candidate triangle. Form a graph on candidate triangles, joining two whenever they share a pair. For each positive pair, all its candidate triangles lie in a single connected component, since they share that pair. Each count equation therefore belongs to one component. The solution set is the Cartesian product of the feasible subsets of the candidate triangles in each component, with all other cells fixed to zero. This also handles the empty support, whose only accepted table is zero.

Enumerate subsets separately within each component and choose the first subset satisfying its entire list of pair counts in a fixed order. Return the union only after invoking the full original verifier. Abort if any component has more than `floor(log2(n))` triangles, so even on exceptional inputs the algorithm enumerates at most $n$ subsets per component. The underlying triangle list has at most $n^3$ entries and can be joined through the public pair incidence lists with polynomial work. All counts have $O(\log n)$ bits.

For any fixed $\epsilon>0$, suppose the **unconditional** balanced source has `p <= n^(-3/2-epsilon)`. Couple it to the uncolored 3-uniform source on $N=3n$ vertices at `q=N^(-3/2-epsilon/2)`: eventually $q\ge p$, so shared uniforms on the tripartite triples give inclusion of the entire planted tripartite hypergraph. All remaining uncolored triples are also drawn independently with probability $q$. Projection, completion by public triangles and adjacency by a common pair are monotone under this inclusion, so a tripartite triangle component is contained in an uncolored component. [Bresler–Guo–Polyanskiy, §2.4, Lemma 12](https://proceedings.mlr.press/v247/bresler24a/bresler24a.pdf) bounds the maximum size of the latter by a constant with probability $1-o(1)$ when $q=N^{-2+\delta}$ and $\delta<1/2$. Here $\delta=1/2-\epsilon/2$. Thus every tripartite component is eventually below the public cap with probability $1-o(1)$. Each is feasible because the planted restriction satisfies its counts. The algorithm meets the full verifier with that probability. No conditioning on feasibility or component size enters the source.

Complements give the same witness guarantee when `1-p <= n^(-3/2-epsilon)`. Subtract each count from the corresponding missing-axis size, find an accepted complement and flip the returned entries. Verify the three original count arrays afterward.

## Ambiguity above the sparse scale

A $2\times2\times2$ subcube with the four even-parity entries equal to one and the four odd-parity entries equal to zero can be flipped. Every line through the cube has its sum preserved. This is the degree-four move for two-dimensional marginals described in [Aoki–Takemura, §4, Example 3](https://www.keisu.t.u-tokyo.ac.jp/data/2005/METR05-14.pdf). Each qualifying cube gives a distinct other witness by a single flip, even if cubes overlap.

For ordered labels on each part choose the even pattern relative to the increasing order of its two selected vertices. Let $Z$ count all `binom(n,2)^3` cubes with this prescribed pattern. Then
`E[Z] = binom(n,2)^3 p^4 (1-p)^4`.
If $p\to0$ and $n^{3/2}p\to\infty$, this expectation diverges. Cubes with disjoint cell sets have independent indicators. For an overlapping pair, let $j\in\{0,1,2,3\}$ be the number of parts in which the unordered vertex pair agrees. In each other part exactly one vertex is shared. There are $O(n^{9-j})$ ordered pairs of this overlap type. The number of required common ones is at most $s_j=1,1,2,4$, respectively. Indeed, the intersection is a single cell for $j=0$ and a $j$-dimensional subcube for $j\ge1$. Conflicting patterns have joint probability zero, and otherwise the joint probability is at most $p^{8-s_j}$. The normalized variance is bounded by the sum of $O(n^{-3-j}p^{-s_j})$ over $j$. All four terms vanish under the stated assumptions, including $n^{-6}p^{-4}$ when $j=3$. Hence $Z/\mathbb E[Z]\to1$ in probability and `|F(M)| >= Z+1` diverges in probability. Posterior uniformity then gives $o(1)$ optimal success for exact planted-table recovery, by boundedness of `1/|F(M)|`. No conclusion about the cost of obtaining any accepted witness follows at these densities.

## Two-slice control with exact recovery of a witness

Take `|A|=|B|=n` and `|C|=2` under the same independent dyadic draws. For a feasible public instance let $U_{ab}=M_{AB}[a,b]$ and take the first slice $T_{ab}$ as the flow variable. Its integer bounds are `max(0,U_ab-1) <= T_ab <= min(1,U_ab)`. Row demands come from `M_AC[a,1]`, and column demands from `M_BC[b,1]`. Before solving, check that the corresponding second-slice row and column demands equal the full sums of $U$ minus the first-slice demands. Check that $U_{ab}$ belongs to $\{0,1,2\}$. Subtract the lower bounds from the row and column demands. Require nonnegative residual demands with equal total, assign the remaining cell capacities to a bipartite flow network, and use an integral maximum flow exhausting both sides' demands. Adding back the lower bounds gives $T$. The second slice is $U-T$. These equations characterize all feasible binary completions and the output passes every original count check. The two-row transportation reduction has prior art in [De Loera–Onn, §2](https://arxiv.org/abs/math/0207200).

Pair off the vertices within $A$ and within $B$, keeping both elements of $C$, to obtain $L=\lfloor n/2\rfloor^2$ cubes with disjoint cell sets. Each cube independently has either alternating pattern with probability $u=2p^4(1-p)^4$. For $J\sim\mathrm{Bin}(L,u)$ qualifying cubes, flipping any subset gives at least $2^J$ distinct witnesses. Uniform posteriors give an upper bound `E[2^(-J)]=(1-u/2)^L` on optimal planted-table recovery averaged over the source. At every fixed $p\in(0,1)$ it vanishes exponentially in $n^2$, while one accepted witness exists and is found in polynomial time on every honest output.

## Admission

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | Explicit part sizes, dyadic parameter and all three integer arrays. |
| 2. Witness | An explicit binary table with the declared shape. |
| 3. Generation | Independent bounded draws for every cell, with no rejection. |
| 4. Public verifier | Require exact counts for every cross-part pair. |
| 5. Success equivalence | Any table with these counts is accepted. |
| 6. Accepted multiplicity | Uniform posterior on the fibre. The alternating moves bound its size, and triangle-component decomposition factors it exactly. |
| 7. Representations | Three-way binary table, weighted projection and binary triangle-incidence equations. |
| 8. Canonicalization | Fixed-order component search or integral flow, followed by full verification. |
| 9. Local constraints | Positive pair incidence exposes the components. Alternating cubes preserve the exact equations. |
| 10. Noise | Exact count model. |
| 11. Fibre recovery | No hidden cover needed. Polynomial any-witness recovery for the sparse and complement regimes and all two-slice inputs. |
| 12. Matched controls | The same count verifier with two slices and independent cells. Boolean support is a weaker relation. |
| 13. Validation law | Proof on the original unconditional product law. Zero numerical cases. |
| 14. Quantum screen | The proved regimes already have classical polynomial witness algorithms. |
| 15. Independence | Established fixed two-marginal feasibility and weighted projection. No affirmative evidence for Field 15. |

**Disposition.** Analytic rejection in the sparse and complement regimes and for the two-slice control. The critical balanced scale and any-witness search at higher balanced densities remain outside these guarantees. Field 15 remains unmet. GLOBAL NO NOMINATION.
