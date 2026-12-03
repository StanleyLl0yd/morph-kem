# F0: Singleton in the random oracle model

**2026-12-03. Literature and analytic screening for [F0 #208](https://github.com/StanleyLl0yd/morph-kem/issues/208). GLOBAL NO NOMINATION.** Sections 2.1 and 3 of Fleming et al., [arXiv:2611.05308v1](https://arxiv.org/abs/2611.05308v1) ([full text](https://arxiv.cnoctave.top/pdf/2611.05308)), specify a total any-witness problem and prove a classical oracle-query lower bound. This screen checks the exact source and acceptance relation against the finite public input and witness-bearing generator required by MORPH.

## Public law and full verifier

Fix the public hypergraph G=([N],E) of Theorem 10. For sufficiently large powers of four l, Section 3.4 uses N=l^(2l-1), edges of size l and tau=3l/8. Set Sigma={bottom}∪[tau]. The source draws u uniformly from Sigma^N and forms h by setting h(v)=bottom on the distinguished edge e*=[l], with h(v)=u_v elsewhere. Thus h is exactly uniform over the (tau+1)^(N-l) labelings consistent with e*. Every label outside e* is independently uniform on the full alphabet, including bottom. The graph and e* are fixed public data. In the published model the entries of u are available through a shared random oracle.

An accepted witness is an edge e satisfying all three checks:

1. e belongs to E and contains the corresponding l distinct vertices. With the Section 3.3 description, validate one symbol per coordinate and check that all unfolded symbols are evaluations of a single polynomial of degree at most tau(l-1) at the specified retained points. Interpolation and comparison check membership in time polynomial in log N.
2. e differs from e*. The zero codeword defines this public edge, so submitting it always fails the verifier.
3. For each label in [tau], the number of occurrences among the h-values on e is either zero or at least two. The verifier obtains the l relevant labels and counts their multiplicities. The value bottom has no multiplicity requirement.

Theorem 7 establishes totality for this efficiently balanced hypergraph. The accepted set consists of every edge passing the three checks. There is no designated private edge to recover.

## A bounded-bit public description cannot preserve this law

Fix a deterministic public decoder that maps bit strings of length at most b to full labelings. Its image S has at most 2^(b+1)-1 elements. Let Q be any distribution on its image and U the original uniform law of h. The event S yields the total variation bound

    TV(Q,U) >= Q(S)-U(S)
            >= 1-min(1, (2^(b+1)-1)/(tau+1)^(N-l)).

This bound holds even if some decoded objects fall outside the source support, or the choice of string depends arbitrarily on the intended h. A description length b=poly(log N) gives distance tending to one. Any exact finite self-contained encoding needs at least (N-l) log2(tau+1)-1 bits in its maximum length. A generator using a bounded r-bit random tape similarly has at most 2^r possible outputs and cannot sample this law to small statistical distance when r=poly(log N). These bounds concern the joint labeling law. They leave open guarantees for specified query-limited distinguishers, which would be a different claim. A short description that refers to a shared random oracle keeps that oracle as part of the input. Publishing the full table makes the verifier self-contained, but changes the size parameter. The query theorem gives no lower bound against all algorithms polynomial in the table length.

## Totality and a generator that returns a witness

Theorems 1–2 and Section 3.4 bound the probability of finding any accepted edge by exp(-Omega(l)) for classical algorithms making polynomially many queries in log N to the fresh original oracle. The bound also applies to a randomized algorithm by fixing its private coins and averaging. Consequently, a classical generator that receives this same unmodified oracle, makes polynomially many queries and returns h by reference cannot also return an accepted edge with nonnegligible probability. This follows by using the generator to output the edge in the original search problem. Totality proves existence for every h, while the published source provides the public instance through oracle access.

This argument does not address a joint generator that programs or changes the oracle. Any proposed coupling would need its own proof of the public distribution and an unconditional finite input representation. The query theorem is classical. The paper's attribution to Yamakawa–Zhandry concerns the precursor hypergraph problem, so its quantum complexity does not settle the quantum complexity of this verifier.

## Admission

**HOLD / ROM comparator.** The original relation supplies a complete any-witness verifier relative to the oracle. Its exact law fails the bounded public representation requirement, and the unchanged-oracle generator cannot return a valid witness with nonnegligible probability in the query regime above. **Field 15 remains unmet for a finite public MORPH relation.** The signed totality argument is a result about the published ROM problem. This source gives no admission to a numbered stage, experiments or a security assumption.
