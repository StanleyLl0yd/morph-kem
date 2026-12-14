# F0 — Multiterminal divisor-rank interfaces and exact bounded-treewidth certificate search

**2026-12-14; X-20261214-divisor-width-d365c7b4; analytical DISCOVERY/SCREENING. GLOBAL NO NOMINATION.** Continues [BW–BY](F0-divisor-rank-profile-coupling.md) at the multi-vertex separator boundary, not a new mask, parameter variant or experimental sampler. Every earlier honest source and original verifier remains unchanged. No implementation, canonical number, Field 15 or independent expert review.

## BZ. Global potential bounds independent of binary divisor magnitudes

Use the notation of BW: a connected loopless undirected multigraph G with n explicitly listed vertices, m explicitly listed edges, genus g=m-n+1, Laplacian L, signed binary divisor D of degree d, and chosen root q. Write R=red_q(A) for the unique q-reduced representative of a divisor A. For n=1 the rank is max(-1,d) and no separator argument is needed. The established ingredients are Baker–Norine [arXiv:math/0608360v3](https://arxiv.org/abs/math/0608360), Proposition 3.1 and Theorem 3.3 (actual printed pp.12,15 and page images rechecked), and the signed-binary public reduction in BW (Baker–Shokrieh rounding/burning prior art). For every reduced representative, its total mass away from q is in [0,g]: sum the burning-order inequalities, counting each edge toward the later endpoint once. Recall the BW profile

    F(k) = min_(E>=0, deg E=k) red_q(D-E)(q)
         = d-k - max_(E>=0, deg E=k) sum_(v!=q) red_q(D-E)(v).

For k>=g it equals d-k-g, with an explicit minimizing demand by BW. Hence only 0<=k<g needs nontrivial computation even if the public k is binary encoded. None of these observations assumes D effective or g bounded.

**Normalization and cut bound.** First publicly compute D^0=red_q(D)=D-Lz_0 with z_0(q)=0 using BW. Fix ANY effective E of degree k<=g, let R=red_q(D^0-E), and choose the unique integer normalized script z(q)=0 with R=D^0-E-Lz. Put b=Lz. Off q,

    b(v)=D^0(v)-E(v)-R(v).

Let P=sum_(v!=q) max(b(v),0) and N=sum_(v!=q) max(-b(v),0). Because the off-root masses of D^0 and R are each <=g, P<=g and N<=g+k. Since b(q)=N-P, the total positive mass of b on ALL vertices is max(P,N)<=g+k.

For an edge uv with z(u)>z(v), take S={x:z(x)>=z(u)}. Then

    sum_(x in S)b(x)=sum_(xy crossing S, x in S)(z(x)-z(y)).

Every summand is positive, and the sum includes the particular edge uv (parallel copies count separately). Therefore z(u)-z(v)<=g+k. Reversing roles handles negative differences. A simple path from q to any vertex has at most n-1 edges, so

    |z(u)-z(v)| <= g+k on EVERY edge,
    |z(v)| <= (n-1)(g+k) for EVERY vertex.

The proof is pointwise for ALL effective demands of that degree, not merely a planted E or an optimum. In particular for the entire finite window k<=g use uniform edge and vertex caps J=2g, Z=(n-1)J. This is a bound on the *additional* normalized script, not on z_0 or on an arbitrary raw witness. The original signed-binary divisor and script may be much larger, but z_0 is publicly recoverable with polynomial bitlength by BW. No arithmetic truncation or modification of the honest input has occurred. This finite-domain reduction holds even on graphs of growing treewidth.

## CA. Exact multiterminal boundary states and polynomial rank on bounded width

A q-burning order is equivalent to integer time labels t(q)=0 and t(v) in [1,n-1] off q with

    0 <= R(v) < c(v),
    c(v)=number of incident edge copies vu with t(u)<t(v),   v!=q.

A genuine burning order gives these labels. Conversely sort any such labels with arbitrary tie-breaking; earlier neighbors counted by the strict inequality still precede v, so the resulting order burns. The root has no inequality. Distinct times at nonadjacent or adjacent vertices need not be enforced, and no global all-different constraint is introduced.

**Finite state characterization.** For k<=g, it suffices to choose z(v) within [-Z,Z], satisfying z(q)=0 and the edge cap J, times as above, and off-root values E(v),R(v) nonnegative integers satisfying

    E(v)+R(v)=D^0(v)-sum_(vu in E(G)) (z(v)-z(u)),
    R(v)<c(v),    v!=q,
    e=sum_(v!=q) E(v)<=k.

Let s=sum_(v!=q)R(v). It suffices to retain e,s in [0,g]. For ANY such assignment, define E(q)=k-e and R(q)=d-k-s. Since Lz sums to zero, the root equation then holds automatically. The times certify that R is q-reduced and the divisor equation shows R=red_q(D-E). Conversely for every original E of degree k the actual reduced R and normalized additional z give such an assignment by BZ; all partial sums of E and R off root lie within [0,g]. Thus for EVERY k<=g,

    F(k)=d-k-max {s : (e,s) is feasible and e<=k}.

Feasibility here is independent of k except for the final e<=k test. This permits calculation of the entire finite profile in a SINGLE dynamic program. It is not a relaxation of the demand or burning verifier. In particular discarding states with e>g or s>g cannot discard any globally valid solution.

**Multiterminal interface.** On an edge-partitioned partial graph with designated boundary vertex set S, retain at each v in S:
- its integer potential z(v) and time t(v);
- the signed partial flux a(v)=sum_(introduced vu)(z(v)-z(u));
- the partial count c_S(v) of introduced incident edge copies from strictly earlier neighbors.

For vertices no longer on the boundary enforce their complete local equations and burning inequality (except at q), and retain their cumulative off-root budgets e,s. Introduced edge copies all satisfy the edge cap. Require boundary vertices not to have been counted in those budgets yet. Gluing two such partial graphs along the same S with disjoint edge sets and disjoint interiors requires equality of z,t on each shared vertex; add a,c_S and the two counters, and check an interior equation only when the vertex has no remaining external edges. These conditions are necessary and sufficient for gluing the actual partial assignments, since the only other equations are vertex-local sums. This gives an exact relational multi-vertex interface, even when a partial graph has large treewidth; the table may then be expensive to construct. It explicitly retains shared potential differences and the burning information lost by scalar articulation profiles. It is not a theorem that scalar local ranks determine global rank, nor an efficient enumeration of arbitrary hidden separators.

**Width theorem.** Given a tree decomposition of width w, convert it to a rooted nice decomposition with empty leaf and root, introduce-vertex, forget-vertex, join, and introduce-edge nodes, each edge copy introduced exactly once in a bag containing its endpoints. This is standard: split bag changes into single-vertex changes, make join nodes binary, append empty root/leaves, and insert a same-bag node for each edge at a bag containing both endpoints. The running-intersection and edge-coverage conditions ensure a vertex's unique topmost forget sees every incident edge already introduced. The standard formalism is documented in [Practical Access to Dynamic Programming on Tree Decompositions, Algorithms 12 (2019), 172, Section 2](https://doi.org/10.3390/a12080172) (actual HTML, very nice decomposition definition inspected). Use the simple underlying graph for the tree decomposition, but process all explicit parallel edges separately.

At each bag store a Boolean table of the multiterminal states above, with |a(v)|<=mJ and 0<=c_S(v)<=m. Two scalar counters e,s are both in [0,g]. Each state represents the EXACT existence of assignments on that node's subtree to the introduced edges, forgotten vertices and current bag, satisfying all completed constraints. The transitions below include all choices, not just some greedy ones.

- Empty leaf: only the state with both counters zero.
- Introduce vertex v: choose z(v),t(v) in their specified ranges (fixed to 0,0 for q), with a(v)=c_S(v)=0. No incident edge of that vertex has been introduced in the child subtree by running intersection.
- Introduce edge uv: both endpoints are in the bag. Reject if |z(u)-z(v)|>J. Add z(u)-z(v) to a(u) and its negative to a(v). Increment c_S(v) if t(u)<t(v), or c_S(u) for the opposite inequality; add neither for a tie.
- Forget v!=q: at this point a(v) and c_S(v) are the complete quantities. Enumerate R(v) in [0,c_S(v)-1], and set E(v)=D^0(v)-a(v)-R(v). Retain exactly those with E(v)>=0 and with updated e,s still in [0,g]. Remove v's state. An empty interval produces no transition. For q remove its state without a nonnegativity or burning constraint or counter contribution; its equation will follow from total degree.
- Join: require both child states agree on all z,t of the bag. Add their partial fluxes, earlier-neighbor counts and counters. Retain states satisfying the bounds. Their forgotten vertex sets are disjoint, and the edge sets are disjoint by the unique introductions.

The partial flux bound follows from at most m edge copies with individual contribution bounded by J, and the earlier-neighbor bound from m edge copies. The nonnegative budgets can be truncated since every valid complete assignment has e,s<=g. Induction from empty leaves proves exactness: at introduce/forget extend or restrict the witnessed assignment with precisely the enumerated vertex/edge values; at join the two assignments combine with identical bag labels and add their only cross-boundary contributions. Conversely restricting a full valid assignment to each node yields states accepted by the same transitions. All feasible final counter pairs appear in the empty root table. Store an attaining predecessor (two at a join) and local choice per true state to reconstruct actual E,R,z,t, with E(q),R(q) filled by the formula above. No probabilistic search or solver timeout assumption.

There are at most

    (g+1)^2 * [(2Z+1)n(2mJ+1)(m+1)]^(w+1)

states per bag, with the factor for q an overcount. Testing all pairs at a join and at most m choices at a forget remains polynomial in explicit n+m for every fixed w. More generally the time and space are (n+m+1)^O(w+1) times polynomial factors in the input bitlength and decomposition size, not an FPT bound in w. For fixed w, a decomposition can itself be publicly found by the established [Bodlaender, SIAM J. Comput. 25 (1996), 1305–1317](https://doi.org/10.1137/S0097539793251219) (publisher abstract inspected), recognizing treewidth <=w on the simple underlying graph. There is also quasipolynomial DP time at w=O(log(n+m+1)) with a polynomial-size supplied decomposition. No claim about finding a logarithmic-width decomposition using this fixed-width citation.

Compute all F(k), 0<=k<=g, from the final table and use BW's linear tail for larger k. If F(0)<0 the rank is -1. Otherwise it is the largest k with F(k)>=0, using the table and the linear tail, which may give a large binary integer when d is large. Genus zero uses the linear tail directly. The resulting deterministic algorithm computes the EXACT rank and a minimizing demand for any binary threshold on graphs of every fixed treewidth, including graphs with unbounded-size biconnected blocks and growing genus. This does not optimize the unknown choice of divisor D to find gonality.

**Original certificate transfer.** If the queried F(k)<0, the reconstructed E has exactly degree k and R(q)<0. Add the publicly computed normalization script z_0 to z and turn t into an actual burning order. This returns (q,E,z_0+z,order) in the ORIGINAL negative witness language BW/BY, including all its equalities and signed integer bounds. For k>=g, the BW saturation directly constructs E and the reduction script. The bitlength bounds from BW dominate z_0; z has the stronger bound Z, and t and E are explicit integers. Nothing requires recovering the planted script or a selected hidden demand. If the graph satisfies BY's original positive block-size cap, its original positive table is still constructible by BX, regardless of the new theorem.

For a separate possible bounded-width positive proof language, fix a constant w_0. Accept ANY explicit valid nice decomposition of width <=w_0 (polynomial node cap, e.g. a fixed bound dominating the standard construction for w_0), ANY root, and the complete Boolean state tables with the above ranges and recurrences, after checking the initial public normalized divisor by its script and burning order. Verify every table by recomputing its full local transition from child tables, including missing states, and require F(k)>=0. For k>=g use the BW tail, with the same graph/decomposition check. This is a sound and complete positive certificate class on graphs of width <=w_0, with deterministic public construction, not a claim that the ORIGINAL BY positive verifier accepts it. The two certificate languages are disjoint by the exact characterization. Both source-independent existence and full table verification are polynomial for fixed w_0. If a future honest law outputs graphs of this width on all tapes and uses these two proof classes with compatible explicit polynomial caps, then its full any-witness inversion succeeds on every tape; if the width bound holds only on a measured or analytically proved mass alpha, the attack succeeds on at least alpha of the unconditional law. No particular new law or experiment is defined here.

## CB. Scalar collision and the remaining nonlinearity

**Two-terminal counterexample, not a new proposed source.** Let G be the six-cycle with consecutive vertices q,a,b,p,d,c. It is the union of paths H_1=q-a-b-p and H_2=q-c-d-p, intersecting only at q,p. On these pieces put the degree-zero local divisors A=a-b, B=c-d. Compare the global divisors D_+=A+B and D_-=A-B. On each tree the signed local divisors in both cases are linearly equivalent to zero, so their scalar root profiles at EVERY local root, for EVERY nonnegative demand degree, equal -k by BW's genus-zero formula. The local boundary vertex coefficients agree as well (all zero). But modulo 6 the linear functional that assigns each cyclic position its index annihilates each Laplacian column: the neighbor indices sum to twice the vertex index modulo 6. The residues of A and B on G are -1 and +1 respectively. Hence D_- has residue -2 and is not equivalent to zero. D_+ is principal, e.g. L(0,0,-1,-1,-1,0) in that cyclic order, giving (0,1,-1,0,-1,1). Since degree-zero effectivity is equivalence to zero, r(D_+)=0 while r(D_-)=-1. This exhibits loss of information at a two-vertex interface even if all local scalar profiles, not just selected threshold values, coincide. It does NOT exhibit average-case hardness, a high-rank source or a new candidate.

For a FIXED pair of global divisors X,Y, the shared-potential problem by itself is linear, even at unbounded width. In any edge partition into pieces, use integer potential variables z_i(v) on their vertices. At exclusive vertices impose L_i z_i(v)=(X-Y)(v); at shared vertices impose equal z_i(v) across incident pieces and sum_i L_i z_i(v)=(X-Y)(v). Require a chosen global root's potential zero. A global script restricts to such a solution and every local solution glues to a global script by equality, since global Laplacian rows are sums of the local contributions. Integer linear systems can be solved in polynomial bit time by standard exact integer normal-form algorithms; alternatively directly solve the reduced global rational Laplacian system and check integrality of the unique normalized solution. The interface compatibility for fixed targets cannot constitute a new inversion assumption. The nonlinear residual for rank is the simultaneous choice of the effective demand and the reduced parking configuration (or equivalently the burning order), not the large numerical script.

**Literature and disposition.** General graph-divisor rank NP-hardness is established even for simple graphs ([Kiss–Tothmeresz, Discrete Applied Mathematics 193 (2015), 48–56](https://doi.org/10.1016/j.dam.2015.04.030)), and [Berczi–Hoang–Tothmeresz, Discrete Mathematics 346 (2023), 113528](https://doi.org/10.1016/j.disc.2023.113528) links it to Minimum Target Set Selection with approximation lower bounds (publisher abstracts rechecked). Their particular conditional approximation result already relies on a planted dense-subgraph conjecture, not independent evidence for a new MORPH source. The constructive treewidth bound from a positive-rank effective divisor ([Bodlaender et al., J. Comb. Optim. 44 (2022), 2681–2699](https://doi.org/10.1007/s10878-021-00762-w), publisher HTML inspected) concerns finding a decomposition given such a divisor and is distinct from computing rank of an arbitrary specified divisor. Targeted searches for divisor-rank algorithms on bounded treewidth did not identify this exact finite-state certificate formulation; that is NOT a priority or Field-15 clearance claim. Canonical reduction, burning, cut identities and nice-decomposition DP are established methods, and our contribution here is their explicit quantitative combination and witness transport. No theorem for compressed binary edge multiplicities or arbitrary metric lengths; g is charged to the explicit edge count. No polynomial general-width algorithm or FPT-in-width assertion. Classical deterministic algorithms also apply to quantum adversaries; no quantum hardness or hidden shift/HSP claim.

The multivertex interface is a real mathematical residual of BX, but BZ–CA rule out escaping its public-section boundary by increasing signed coefficient magnitudes, by replacing articulation gluing with bounded-treewidth gluing, or by requiring shared-potential compatibility alone. A credible independent direction must use growing global width or a genuinely different mechanism, with native bounded opposite certificates and an unconditional law whose full verifier is not already reduced to a mature combinatorial problem. Do not iterate BY masks, path lengths, two-terminal gadget parameters or this elementary scalar collision. No new source instances, experiments, implementation, independent expert approval, Field 15, canonical allocation or nomination. N1-60 free; H-A/H-B/H-C,D0 HOLD; TI FROZEN; HEPMR BENCHMARK ONLY AP103. GLOBAL NO NOMINATION.
