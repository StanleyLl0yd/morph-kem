# F0: Fixed-column witnesses in Wang's random intersection graph

**2026-12-03. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** For a prescribed number of columns, the full projection relation is exactly Edge Clique Cover. A standard public rule for edges in a unique maximal clique returns an optimal cover with high probability across the light, moderate and heavy critical regimes of Wang's model.

## Source law and full verifier

[Minmin Wang, arXiv:2309.13694v2, Sections 1 and 1.1](https://arxiv.org/pdf/2309.13694v2) fixes the counts of individuals and potential communities at `n` and `m`. The latent incidence matrix `X` has shape `n × m`. All `nm` entries are independent Bernoulli(`p`). Public output is a labeled simple graph `G` on `[n]` with edge `ij` exactly when some column contains both `i` and `j`. This is the Boolean off-diagonal projection of `X`. The probability of a particular matrix is `p^|X| (1-p)^(nm-|X|)`, where `|X|` is its number of ones. No component, column-weight, distinctness or feasibility conditioning is used. Section 1.1 allows `m` to grow and uses `p=(1+t n^(-1/3))/sqrt(nm)` in its light and moderate regimes and `p=(1+t m^(-1/3))/sqrt(nm)` in its heavy regime, for fixed critical-window parameter `t` and the respective size-ratio assumptions.

Wang studies the distribution and scaling of the forward projection. For the F0 inverse relation, expose `n,m,G` and use the exact finite support of the latent variable for `0<p<1`. Accept an explicit binary matrix `Y` if and only if it has exactly `n` rows and `m` columns and its Boolean off-diagonal projection agrees with `G` on **every** pair. In particular a public nonedge must have zero overlap. All matrices of that shape have positive source probability, including repeated columns and columns of size zero or one. There is no diagonal, multiplicity or likelihood check in the forward observation. At `p=0` or `p=1` the point-mass source has its own single supported witness, respectively the all-zero or all-one matrix.

All bounds are for explicit graphs and matrices, polynomial in `n+m`. If polynomial in encoded public size is required for arbitrary schedules, include a unary encoding of `m` in the public parameters. Checking the verifier takes `O(n²m)` entry operations. A dyadic `p=a/2^b` with polynomial `b` has an exact bounded-bit generator. For an efficiently approximable ideal `p`, replacing it by a dyadic within `2^-b` changes the joint law of `(G,X)` by total variation at most `nm·2^-b` by coupling the Bernoulli trials. The success proof below applies directly to the ideal source and to every dyadic schedule satisfying its hypothesis.

The columns of every accepted witness are cliques of `G` and their union of edge sets equals `E(G)`. Conversely an edge clique cover of size at most `m` can be placed in columns and padded with empty columns to exactly `m`. This is equivalence with the full bounded witness relation, including graphs with isolated vertices. The same support equivalence is [Friedrich and Hercher, Theorem 3.2](https://hpi.de/friedrich/docs/publications/2015/JDA.pdf). An unrestricted list of all cliques can exceed the prescribed budget.

For an exact description of the labeled fibre, let `C(H)` be the set of all cliques of a graph `H` on the same vertices, including the empty and singleton cliques. For `F⊆E(G)` write `G-F` for the graph with these edges deleted. Inclusion-exclusion over edges missed by every column gives

```text
#Equivalent(G,m) = sum_{F ⊆ E(G)} (-1)^|F| · |C(G-F)|^m.
Pr[Proj(X)=G] = sum_{F ⊆ E(G)} (-1)^|F| · w_p(G-F)^m,
w_p(H) = sum_{C ∈ C(H)} p^|C| (1-p)^(n-|C|).
```

These identities count ordered columns with repetition, or sum their Bernoulli weights. They make no counting-time claim. When `m/n` tends to a finite positive constant and `p sqrt(nm) → c>0`, `np` tends to some `a>0`. The number `S` of singleton columns is binomial with parameters `m` and `r=np(1-p)^(n-1) → a exp(-a)>0`. Even if the adversary receives the singleton column indices and every other column, the singleton vertex labels remain independent uniforms on `[n]`, since their identities cannot affect the projection. Thus the probability of recovering the original **labeled** matrix is at most `E[n^-S]=(1-r+r/n)^m=exp(-Ω(m))`. The optimum-cover procedure concerns the full any-witness target.

## The public rule

For each public edge `uv`, compute `N[u] ∩ N[v]` from the closed neighborhoods, and retain the set if it is a clique. Deduplicate the retained sets. Each retained clique is the unique maximal clique containing its defining edge. Conversely, if an edge belongs to a unique maximal clique, every common neighbor extends the edge to a triangle inside that clique, so its neighborhood intersection is that clique. This is [Gramm, Guo, Hüffner and Niedermeier, Rule 2](https://hueffner.de/falk/clique-cover-jea07.pdf), used here on the original graph without iteration.

Every cover must contain a clique for each defining edge. Defining edges from distinct retained maximal cliques cannot be covered by the same clique. Thus if the retained cliques cover the graph, they form a minimum edge clique cover. If the cover uses at most `m` cliques, pad it with empty columns and verify the full output. Otherwise the procedure returns failure. With an adjacency matrix, the neighborhood tests and cover construction take `O(n⁴)` elementary operations including deduplication by vertex bit strings. Insertion into a bit-string trie takes `O(n)` per retained set. The final verifier adds `O(n²m)` operations.

## When the rule covers all edges

Let `B` be the bipartite incidence graph of `X`. Assume any two distinct simple cycles of length four or six in `B` are vertex-disjoint. A graph triangle whose three vertices lie in no single column will be called a non-column triangle. Its three pairs must be realized by distinct columns, forming a six-cycle in `B`. Under the assumption, each of these three pairs lies in a unique column. Any alternative column for a pair would give a four-cycle meeting that six-cycle. Distinct non-column triangles also give distinct six-cycles.

Take an arbitrary graph edge `e=uv`.

1. **Several columns contain `e`.** There are exactly two such columns `C,D`, since a third would give intersecting four-cycles. If either column has a third vertex, choose an edge `f≠e` in that column. The edge `f` cannot lie in another column, since the resulting four-cycle would share the chosen column node with the four-cycle for `e`. Nor can `f` belong to a non-column triangle, since its six-cycle would meet the same column node. Every common neighbor of the endpoints of `f` therefore belongs to its unique column. The public rule retains this column and covers `e`. If both columns have size two, `e` has no common neighbor. A triangle containing `e` would either require a third column containing `e` or give a six-cycle intersecting its four-cycle. The public rule then retains the edge itself.
2. **A unique column `C` contains `e`, and no non-column triangle contains it.** Every common neighbor of `u,v` belongs to `C`, so the rule retains `C`.
3. **A unique column `C` contains `e`, and a non-column triangle contains it.** The triangle is unique because two six-cycles would share `u,v`. If `C` has size two, the common neighbors of `u,v` consist exactly of the triangle's third vertex. The rule retains the triangle. If `C` has at least three vertices, choose an edge `f≠e` in `C`. Any additional column containing `f` would yield an intersecting four-cycle. A non-column triangle containing `f` would yield a different six-cycle through `C`, since the original six-cycle uses column `C` for the pair `e` alone. Hence the neighborhood intersection for `f` equals `C`, and the retained column covers `e`.

In all cases some retained clique covers `e`. The returned cover is minimum, so its size is at most the number `m` of sampled columns. The padding passes the full verifier on this event. This argument permits isolated four- and six-cycles, and places no restriction on the lengths of other cycles.

### Probability under the unfiltered source

Fix `K<∞` and suppose `p≤K/sqrt(nm)`. For every pattern that is a union of two distinct intersecting simple cycles of length four or six, let `a,b` count its two kinds of vertices and let `d` count its bipartite edges. It is connected and has cycle rank at least two, so `d≥a+b+1`. Every vertex has degree at least two, hence `d≥2a` and `d≥2b`. There are finitely many such patterns. For each, the expected number of injective embeddings is bounded by

```text
n^a m^b p^d ≤ K^d n^(a-d/2) m^(b-d/2) = O_K(1/min(n,m)).
```

Both exponents are nonpositive and their sum is at most minus one. A union bound gives failure probability `O_K(1/min(n,m))`. In particular, as both `n,m→∞`, the public rule produces an accepted witness with probability tending to one throughout Wang's three critical windows. Neither balanced growth nor the absence of long or overlapping long cycles is required. This is a statement on the original joint iid law with no retry or resampling.

## Fixed constant m, any density

Delete graph isolates temporarily, and group the remaining vertices by identical closed neighborhoods. In every positive instance their nonempty row masks take at most `2^m-1` values. Identical nonzero row masks imply identical closed neighborhoods, so there are at most `2^m-1` groups. Enumerate nonempty row masks for one representative per group and require the mask intersections to match the graph on the representatives. Cloning the representative within its group preserves all edges and nonedges between groups and all edges inside a group. Assign zero masks to isolates, then verify every pair. A feasible assignment exists by restricting any witness to the representatives and cloning its masks. This gives polynomial-time full-witness recovery for constant `m` on every feasible instance, using the established true-twin reduction of the Edge Clique Cover literature cited above.

## Admission

| Field | Evidence |
| --- | --- |
| 1. Public instance | Explicit labeled graph, row count and prescribed column count. |
| 2. Witness | Any ordered binary matrix of the prescribed shape. |
| 3. Generation | All incidence entries sampled independently, followed by the Boolean projection. |
| 4. Public verifier | Check shape and binary entries, then check every pair for exact projection equality. |
| 5. Attacker success | Any accepted incidence matrix. |
| 6. Multiplicity | Ordered fibre identity above, with an exponential bound on labeled planted recovery in the balanced regime. |
| 7. Representation | Edge Clique Cover with empty-column padding. |
| 8. Canonicalization | The public unique-maximal-clique rule returns an optimal cover on the given event. |
| 9. Local relations | Four- and six-cycles account for the local ambiguities addressed in the proof. |
| 10. Noise | None in the projection. |
| 11. Cover recovery | A size-bounded cover expands to the full explicit witness. |
| 12. Matched control | The independent-edge graph on `[n]` with edge probability `1-(1-p²)^m` matches the one-edge marginal. No indistinguishability claim is used. |
| 13. Validation law | Original unconditional product law. Analytic bound uniform for `p≤K/sqrt(nm)`. |
| 14. Quantum screen | The polynomial classical solver already gives high success in the specified regimes. |
| 15. Independence | The full relation is established Edge Clique Cover. Constant budgets admit exact polynomial recovery and Wang's critical source admits polynomial recovery with high probability. |

[Friedrich and Hercher, Sections 2–5](https://hpi.de/friedrich/docs/publications/2015/JDA.pdf) study support and kernelization for the same product model. The earlier average-case algorithms of [Behrisch and Taraz](https://doi.org/10.1016/j.tcs.2005.12.005) are also given in [Behrisch's dissertation, Chapter 8](https://edoc.hu-berlin.de/server/api/core/bitstreams/629a53b3-6fc7-47d4-b413-7eae30d34e2e/content). Theorem 8.1 covers `m=n^α` for fixed `0<α<1` and `log²(n)/n≤p=O(1/m)`. It already gives polynomial witness recovery for Wang's heavy critical window on that power-law schedule. Chapter 8 uses tests of common closed neighborhoods, including tests on pairs of vertices. The public rule and the problem equivalence are prior art. The analysis here shows why the rule alone suffices under the stated incidence-cycle condition and Wang's exact critical laws. Its scope is the Boolean projection with a column budget. Weighted observations, additional side constraints and higher-density growth of `m` require separate analysis.

**Disposition: Field 15 unmet. Analytical rejection for constant `m` and for the stated sparse laws. GLOBAL NO NOMINATION.**
