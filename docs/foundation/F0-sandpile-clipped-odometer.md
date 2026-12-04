# F0: Abelian sandpile inversion with clipped odometer observations

**2026-12-04. Analytical source screen for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** The public output contains the stable endpoint of a finite sandpile and clipped firing counts at individually marked vertices. A deterministic polynomial algorithm finds an initial configuration accepted by the full verifier on every honest output. It handles zero counts, saturated counts, and the empty or full observation mask.

## Source and full verifier

Use the finite abelian sandpile on a connected simple undirected graph $G$ with explicitly labeled vertices $0,1,\ldots,n$ and sink $0$. The sink absorbs chips and never fires. Write $d_i$ for the degree of vertex $i>0$ and $D$ for the reduced Laplacian with diagonal $d_i$ and off-diagonal entries $-1$ on edges. A vertex with at least $d_i$ chips may fire, subtracting column $i$ of $D$ from the current configuration. On stabilization, $u_i$ counts all legal firings of $i$. The final stable configuration is $\eta=x-Du$, with $0\le\eta_i<d_i$. Termination, order independence of $u$ and the recurrent-state theory are standard. See [Holroyd et al., §2 and §4](https://arxiv.org/abs/0801.3306).

For $n\ge2$, take the path $0,1,\ldots,n$ and include each other edge independently with probability $1/2$. Let $C=n$, $k=\lceil\log_2(nC+1)\rceil$, $R=2^k-1$, $a_i=d_i-1$ and $b_i=a_i+R$. Draw the $x_i$ independently as $a_i$ plus a uniform $k$-bit integer. Draw a public mask $M\subseteq\{1,\ldots,n\}$ with independent fair bits, independently of $G$ and $x$. Stabilize $x$, choosing the smallest eligible vertex at each step. Publish $P=(G,M,\eta,c)$ with $c_i=\min(u_i,C)$ for each $i\in M$. The generator uses a fixed number of bits for each $n$ and retains all draws.

The verifier checks the graph, including the mandatory path for this source, the mask and one in-range integer count at each marked vertex, and the claimed stable endpoint. It requires the witness to be an integer vector $x'$ with $a\le x'\le b$. It stabilizes $x'$ and compares the entire endpoint and every marked clipped count. Thus an observed $c_i<C$ requires exactly $c_i$ firings, including when $c_i=0$. An observed $c_i=C$ requires at least $C$ firings. No constraint is imposed by unmarked coordinates.

Let $T=n^2\sum_i b_i=O(n^5)$. A legal sequence from any witness in the box has at most $T$ firings. In fact $D$ is positive definite by the edge-energy identity with sink value zero. Let $h=D^{-1}\mathbf{1}$ and extend it by $h_0=0$. A negative minimum would give $(Dh)_i\le0$, so $h\ge0$. If $H=\max_i h_i$, a path of length at most $n$ to the sink gives $H^2\le n\sum_{\{i,j\}\in E(G)}(h_i-h_j)^2=n\sum_i h_i\le n^2H$. Each legal firing reduces $h^\top x$ by one, and legal chip counts stay nonnegative. This gives the bound without computing $h$. Each firing can be processed using polynomial work on $O(\log n)$-bit chip counts. Generation and verification are polynomial, with an explicit $O(n^2+n\log n)$-bit public encoding and an $O(n\log n)$-bit witness.

Given $G,M$, every boxed initial vector has mass $2^{-kn}$. If $F(P)$ is the fibre of the full verifier, the exact conditional law of observing the specified $(\eta,c)$ is $|F(P)|2^{-kn}$. Multiply this by $2^{-m_0-n}$ for the unconditional mass of $P$, where $m_0=\binom{n+1}{2}-n$ is the number of optional edges. On every honest $P$ the conditional law of the planted initial vector is uniform on $F(P)$.

## Recurrent endpoints and the exact firing-vector fibre

For a nonempty vertex set $S$ outside the sink, write $d_S(i)$ for the number of neighbors of $i$ in $S$. Dhar's burning criterion for this graph says that a stable $\eta$ is recurrent exactly when every such $S$ contains an $i$ with $\eta_i\ge d_S(i)$. It can be checked by successively deleting any such $i$ from the current set. The maximal stable vector $a$ satisfies the criterion because each nonempty $S$ has an edge to its complement. Stabilization after adding nonnegative chips to a recurrent vector preserves recurrence, so every honest endpoint is recurrent. These are the burning test and addition closure in [Holroyd et al., §2, §4 Lemmas 4.1–4.2](https://personal.math.ubc.ca/~holroyd/papers/sand.pdf).

Suppose $\eta$ is recurrent and $v\ge0$ is any integer vector with $x'=\eta+Dv\ge0$. Then the legal stabilization of $x'$ has firing vector exactly $v$. To see this, when a nonzero remaining vector $w$ is left, take the set $S$ where $w$ reaches its positive maximum, with $w_0=0$. Burning gives $i\in S$ with $\eta_i\ge d_S(i)$. At that vertex $(Dw)_i\ge d_i-d_S(i)$ since every neighbor outside $S$ has an integer value at least one lower. Thus $i$ is eligible in $\eta+Dw$. Firing it gives the same formula with $w-e_i$ and preserves nonnegative chip counts. Continuing realizes $v$ and ends at the stable $\eta$. Order independence gives the same result under the original verifier's fixed order.

Define the public lower script $L_i=c_i$ on $M$ and $L_i=0$ elsewhere. Define the upper script $U_i=c_i$ on marks with $c_i<C$ and $U_i=T$ elsewhere. The exact fibre for a recurrent endpoint is then

$$F(P)=\{\eta+Dv : v\in\mathbb Z^n,\ L\le v\le U,\ a\le \eta+Dv\le b\}.$$

The bounds and Laplacian equation follow from any accepted stabilization. Conversely the preceding legal-firing argument guarantees the exact endpoint and clipped counts for every listed vector. Positive definiteness makes the map from $v$ injective.

## Polynomial public witness and least firing vector

Start at $v=L$ and maintain $x'=\eta+Dv$. Whenever some $x'_i<a_i$, choose the smallest such $i$. If $v_i=U_i$ or $\sum_j v_j=T$, report infeasibility. Otherwise add $e_i$ to $v$ and update $x'$. If the starting sum exceeds $T$, report infeasibility immediately. First check the public input and the recurrence of its endpoint.

Two invariants give the complete result.

- **Domination by every feasible firing vector.** At the start every feasible $w$ has $w\ge L$. At a deficient coordinate $i$, if $w_i=v_i$ while $w\ge v$, the nonpositive off-diagonal entries give $(\eta+Dw)_i\le(\eta+Dv)_i<a_i$. Therefore every feasible $w$ has $w_i\ge v_i+1$. The update preserves domination, and the two abort conditions are impossible on a feasible input because every actual firing vector satisfies $w\le U$ and $\sum_j w_j\le T$.
- **Preservation of every initial-height upper bound.** Initially $x'_i\le\eta_i+d_iL_i\le a_i+nC\le b_i$. An update raises only coordinate $i$, where afterwards $x'_i\le a_i-1+d_i\le b_i$. All other coordinates stay unchanged or decrease. Intermediate $x'$ may be signed. At termination $a\le x'\le b$.

There are at most $T$ increments on any input that passes the public checks. On normal termination, $v$ satisfies the full fibre description and is its componentwise least firing vector. Return $x'$ after running the original verifier. The procedure works for every feasible recurrent input with the stated caps and, in particular, every outcome of the unconditional sampler. The domination proof is the least-action argument for this signed public relaxation. Classical chip-firing least action is documented in [Holroyd et al., §2, Lemma 2.2](https://personal.math.ubc.ca/~holroyd/papers/sand.pdf) and [the odometer formulation, Proposition 2](https://www.aimsciences.org/article/exportPdf?id=24ac31ef-92e6-4133-9dc8-7eec2757c908).

## Matched control

Fix $G$ to the star with sink at its center, keeping the same $n$, $C$, height sampler, independent mask and stabilization checks. The graph check now requires that star. Each leaf has $d_i=1$, endpoint zero and $u_i=x_i$. Given a mark, exact value recovery succeeds optimally with probability $(C+1)/2^k$: the $C$ exact values each contribute $2^{-k}$ and the saturated value contributes another $2^{-k}$. An unmarked coordinate contributes $2^{-k}$. Since the coordinate draws and masks are independent, the optimal probability of exact planted recovery averaged over this control is $((C+2)/2^{k+1})^n$. It tends to zero as $n$ grows, while the public algorithm passes the full verifier on every draw.

## Admission

| MORPH-R0 field | Source screen |
| --- | --- |
| 1. Public instance | Explicit graph, stable endpoint, observation mask and all marked clipped counts. |
| 2. Witness | One integer initial configuration in the full public box. |
| 3. Generation | Unconditional independent graph, height and mask bits, followed by bounded stabilization. |
| 4. Public verifier | Check the box and compare the entire stabilized configuration and every marked clipped firing count. |
| 5. Attacker success | Any initial configuration that passes those comparisons. |
| 6. Accepted multiplicity | An exact integer fibre in firing-vector coordinates with injective lift and uniform planted posterior. |
| 7. Representations | Established chip-firing dynamics, reduced Laplacian, recurrent representative and sandpile-group quotient. The clipped counts add coordinate constraints within the quotient class. |
| 8. Canonicalization | Public relaxation returns the componentwise least feasible firing vector, verified by legal stabilization. |
| 9. Local constraints | Nonpositive off-diagonal coefficients make a deficient coordinate force its own firing-vector increment. |
| 10. Noise | All published coordinates are exact under the stated clipping map. |
| 11. Fibre recovery | Burning proves every feasible firing vector lifts to a legally stabilizing witness; the public procedure computes one. |
| 12. Matched control | Fixed sink-centered star with the same initial boxes and observation law. |
| 13. Validation law | Deterministic proof on every output of the unconditional source. Zero numerical cases. |
| 14. Quantum screen | The full original search already has a deterministic classical polynomial algorithm. |
| 15. Independence | An independently motivated dynamical source, with the full relation reduced here to classical sandpile recurrence and least action. Field 15 remains unmet. |

**Disposition.** Analytic rejection for the specified source. The proof uses a recurrent terminal state and initial upper caps large enough to hold throughout the public relaxation. Arbitrary transient endpoints and tighter incompatible caps are outside its scope. GLOBAL NO NOMINATION.
