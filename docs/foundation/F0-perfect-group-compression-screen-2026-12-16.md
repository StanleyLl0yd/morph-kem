# Perfect-group local outputs: honest-key restricted separation and private compression

**2026-12-16; X-20261216-perfect-group-compression-f81bf5db. Paper-only screening comparator.** Base `f81bf5db3a510719cf77e9a20d04400807603d0d`. This is a finite mathematical specification for analytical screening, NOT an admitted source, implemented generator, candidate assumption, PKE/KEM proposal or experiment. Goal-First: test whether a nonlinear private evaluator can coexist with positive evidence on the entire honest distribution. Do not treat an input-access lower bound as cryptographic time hardness.

## 1. Prior art and decision target

Applebaum–Barak–Wigderson, [Public-Key Cryptography from Different Assumptions (STOC 2010)](https://doi.org/10.1145/1806689.1806715), already uses hidden shrinking sets and local PRGs; their nonlinear route with logarithmic shrinking sets is explicit in the [2008 preprint](https://www.math.ias.edu/~avi/PUBLICATIONS/MYPAPERS/ABW08/ABW08.pdf) (indexed abstract). Ghosal–Hair–Jain–Sahai, [Using the Planted Clique Conjecture for Cryptography](https://arxiv.org/abs/2611.11701) (2026-11-08, HTML introduction, §2, Conjectures 1.1/4.1, Lemmas 5.3/5.8) derives a conditional classical PKE using a superpolynomial-in-base-graph-size product and a second noisy sparse linear conjecture. Neither the standard planted-clique conjecture alone nor this proof establishes independent MORPH hardness. In particular the expanding-set promise alone is not security: the retrieved revised text of Hair–Sahai [arXiv:2604.10479](https://arxiv.org/abs/2604.10479), *Expanding Codes with Polynomial Stretch*, Theorem 1.1, gives efficiently recognizable corrupted-codeword examples with strong expansion. The retrieved page mixes the earlier title/abstract and revised text; cite the revised theorem only for this counterexample, not a PKE theorem. See also [Limits on the Locality of Pseudorandom Generators](https://eprint.iacr.org/2017/301), indexed blockwise Goldreich definition. These sources establish substantial prior art; absence of a specific A5 match is not novelty.

Question: Can an ordered nonabelian product, with no nontrivial coordinatewise abelian additive quotient, support a private shrinking-set image test and **honest-key**, rather than merely null-key, bounded-observation separation? Prove or reject this narrow proposition, then decide whether it supplies independent foundation evidence.

## 2. Complete finite paper source and distinct interfaces

Let n be a power of two with n comparable to the security input (round up, minimum 4096), m=2n, r=log2(n), v=floor(r/2), G=A5, a fixed group of 60 elements with a public constant multiplication table and canonical encodings. Each of m labeled rows H_i is an ordered tuple of six distinct variable indices. Ideal key law: choose I uniformly among r-subsets of [m] and J among v-subsets of [n], independently. For i in I sample H_i uniformly among ordered distinct six-tuples in J; otherwise sample in [n]. All rows independent conditional on I,J. Public key H is the entire ordered incidence array; private record (I,J). Ideal fresh seed x in G^n is uniform. Define F_H(x)_i = x_{H_i1} ... x_{H_i6} in that order.

Paper source P=(H,y), y=F_H(x), with full original witness x. Verify(P,z) checks all format bounds, distinct indices and group elements and all m ordered product equations for z in G^n. Every full witness counts, not only the planted x. The separate key compression certificate checks |I'|=r, |J'|=v, and every row in I' lies inside J'; any such pair is accepted, not just the planted pair. It is not the ciphertext verifier. The uniform output control samples y in G^m independently of H; it need not have a witness and is not an honest inversion instance.

For a strictly bounded finite-bit law, use partial Fisher–Yates for selections and sequential without-replacement index draws. At each draw from a range of size a<=2n (including group elements), take ceil(log2 a) bits, accept integers below a, try at most L=ceil((log2 n)^2) times, and use the first legal value on failure. For a=1 use the sole value. Predetermine the polynomial number of padded slots; every tape produces a legal key, group seed and observation. The ideal/finite coupling fails with probability at most C n 2^(-L) by union bound; denote an upper bound covering each complete experiment by epsilon_n. No conditioning on success, rejection of bad keys, free oracle or hidden expensive sampler. Public encoding O(n log n) bits, seed O(n), generation and verification polynomial bit complexity. All subsequent ideal-law probabilities transfer with additive epsilon_n per compared distribution.

## 3. Positive private evaluator, with all-tape correctness on the image branch

Given (I,J), enumerate all 60^v assignments to J and test the r observed rows I. Accept image branch if one assignment matches; otherwise accept uniform branch. Time O(r 60^v) = n^{(log2 60)/2+o(1)}, polynomial; storage polynomial. Every valid image observation is accepted on every tape, since x restricted to J is an enumerated assignment. For ideal uniform control conditional on ANY key, at most 60^v of the 60^r output tuples on I are in the local image, so false acceptance <=60^(v-r). On the finite unconditional law add epsilon_n. This is a concrete compact private branch evaluator, not a full-seed recovery algorithm. This is the ABW shrinking-set principle in a noncommutative local-output specialization; do not label it novel or claim a secure encryption scheme.

## 4. Honest-key expansion for small row sets

Set t=floor(v/200). For all sufficiently large n, with probability 1-o(1) over the **planted** ideal key, every nonempty row set S of size s<=t touches more than 3s distinct variables. This is not an assertion of expansion on every tape or up to a polynomial number of rows.

Fix I,J. For any a<=t positive, the probability that some a planted rows have union size <=3a is at most

    binom(r,a) binom(v,3a) (3a/v)^(6a)
    <= [3 e^4 3^3 (a/v)^2]^a.

Here r<=3v, 3a<=v, ordered sampling without replacement gives the last probability upper bound, and the binomial bounds are elementary. For a<=sqrt(v) sum the geometric majorant with base C/v; for larger a<=v/200 the base C/200^2<1/2 and sum the tail. Total o(1), uniformly in I,J.

For the background rows, the probability any row has two or more indices in J is at most O(m(v/n)^2)=o(1) (union over pairs of positions). Outside this exceptional event each background row has at least five indices outside J. For b<=t positive, if some b background rows have <=3b outside-J neighbors, choose a superset U of size 3b outside J. Each row must have at least five entries in U, probability <=6(3b/n)^5 by union over position choices. Independence of original background draws, without conditioning them on the exceptional event, gives the joint-event bound

    binom(m,b) binom(n,3b) [6(3b/n)^5]^b
    <= [12 e^4 3^2 (b/n)]^b.

Sum for b<=t to obtain o(1). For a mixed set with a planted and b background rows, the planted neighbor union inside J and the background neighbor union outside J are disjoint. Each nonempty part exceeds three times its row count; empty parts contribute zero. Thus the whole union exceeds 3(a+b). These bounds include bad keys in the total failure probability and are uniform in I,J. Finite-law transfer adds epsilon_n.

## 5. Exact conditional joint moments and quantum-access bound

For any fixed good H and any S of at most t rows, the total incidence count is 6|S|. Since the union exceeds 3|S|, at least one variable occurs exactly once in S. For fixed values of all other seed variables, its ordered product row output is uniform in G by bijectivity of left and right group multiplication; it appears in no other selected row. Remove that row and repeat on the remaining subset. Induction gives exact t-wise uniformity of F_H(x) on the ideal seed, conditional on the complete public H. Hence even arbitrary public-key-dependent classical tests using at most t adaptive output coordinate queries, or bounded [0,1]-valued degree-t tests in output-symbol indicators, have identical conditional expected acceptance in the ideal image and uniform control.

Quantum scope: give the adversary the ENTIRE classical key H for free, with arbitrary preprocessing; access y through the standard coherent coordinate oracle XORing a fixed-length encoding of y_i into the answer register. A Q-query acceptance probability is a polynomial of degree <=2Q in the row-symbol indicators: each query matrix entry is linear in these indicators; induct on amplitudes, then square and sum. Intermediate measurements may be purified. This is the standard [Beals et al. polynomial method](https://arxiv.org/abs/quant-ph/9802049), here applied to a finite alphabet. A monomial involving at most 2Q distinct indices has the same conditional expectation under the two distributions if 2Q<=t. Hence branch distinguishing advantage on the **full planted finite law** is <=Pr[bad ideal H]+2 epsilon_n=o(1) for 2Q<=t. The key and control marginals are identical. No planted-clique conjecture or key-hiding assumption is used here.

This is a genuine but deliberately restricted positive result. It gives at most logarithmically many output queries, not time hardness or security when the ciphertext is fully read. No claim of unrestricted classical or quantum average-case hardness.

## 6. Full original any-witness recovery in the same restricted model

Let A have the same full public H and Q<=floor(t/4) output queries; it outputs an arbitrary full proposed witness z. Reject invalid formats. Independently choose h=floor(t/4) uniform row indices with replacement and validate their original ordered product equations (one query per check). Any complete original-verifier success implies acceptance. This randomized test uses at most Q+h queries, so 2(Q+h)<=t and Section 5 transfers its expected acceptance from the ideal image to the uniform control up to the bad-key probability. No modified verifier defines attacker success; sampled checks only upper bound the true success event.

For every fixed H in the uniform control, by a union bound over all 60^n possible valid z and row subsets of size ceil(3m/4), the probability that ANY z matches at least 3m/4 rows is bounded by

    60^n 2^m 60^(-ceil(3m/4)) <= (4/sqrt(60))^n.

On the complement, even if A knows all control outputs, its chosen z passes h independent sampled checks with probability <=(3/4)^h. Thus on the entire finite original honest distribution

    Pr[Verify(P,A(P))=1] <= (3/4)^h + (4/sqrt(60))^n
                           + Pr[bad ideal H] + 2 epsilon_n = o(1).

This includes every accepted witness, not a planted-seed recovery condition, and any classical or quantum Q-query A in the stated access model. For arbitrary full-input algorithms, successful original inversion would distinguish the two branches by invoking the full verifier (uniform false acceptance <=60^(n-m)+epsilon_n), but no full-input distinguishing lower bound has been proved. In particular the restricted result is not a post-quantum security reduction. Private branch evaluation and any-witness inversion are different tasks.

## 7. A limited nonadditive mechanism and decisive remaining gaps

A5 is perfect: each 3-cycle is a commutator of two even involutions of the form (ab)(de), (bc)(de) (up to cycle orientation); 3-cycles generate A5. Consequently any homomorphism into an abelian group is trivial. More strongly, suppose a row admits coordinatewise maps f_0,...,f_6 into an abelian group with

    f_0(g_1...g_6) = sum_i f_i(g_i)

for all inputs. Set all but one input equal to the identity to identify every f_i after constant shifts with f_0-f_0(e). Activate two inputs in their prescribed order to obtain the homomorphism identity for that shifted function. Perfectness makes all maps constant. Thus no nontrivial coordinatewise additive observation, including bijective row-output normalization of this particular form, exists. This does NOT exclude public lifted representations, multi-coordinate transforms, algebraic or CSP reductions or other attacks. Nonabelian multiplication alone does not establish Field 15.

Attack-First: full key is a small explicit hypergraph; public compression search, rank/SAT/CSP attacks, finite-group equations, permutation representation and constant-degree polynomial lifting, belief propagation, full-input statistical/representation-theoretic tests, and quantum search all remain applicable investigation classes. The proof neither establishes that finding the shrinking certificate is hard nor proves a general attack impossible. Explicit table CSP and blockwise Goldreich representation are immediate; the architecture is established prior art. The private enumeration is asymptotically polynomial but the conservative t and error bounds are not practical security parameters. No actual key/ciphertext repetitions, encryption security, CCA transform or recipient full-witness trapdoor established.

**Decision: PIVOT, retain as a constructive screening comparator.** The proposition succeeds (all-tape private image correctness, actual-source full-key classical/quantum restricted any-witness separation, limited nonadditive quotient obstruction), but does not establish a genuinely independent assumption. Generic Goldreich/ABW prior art and the weak logarithmic observation bound rule out advancement on this evidence. Reopen only on an independently grounded native full-input asymmetry proposition with a non-Goldreich/non-code mechanism or a justified different public-key interface; do not spend routine effort tuning the six-tuple arity, group, constants, query exponent or benchmark implementation. Search next for a mechanism that gives private efficient evaluation without relying on hidden shrinking-set search plus a separate local-PRG conjecture.

Analytical self-check: all-tape finite caps; ideal/finite transfer; mixed planted/background expansion with disjoint counted variables and no conditional independence shortcut; exact unique-variable peeling; finite-alphabet degree argument; arbitrary-witness sampled-check domination and control union bound; private label and full witness distinguished; coordinatewise obstruction limited to stated identity. No independent expert review, samples, experiments, code, new candidate or canonical numbering. F1 OPEN; F2–F5 NOT PASSED; F6 NOT AUTHORIZED. CU–EC reserve under existing freeze boundaries; other gates unchanged. Field 15 unmet; N1-59 last, N1-60 free. **GLOBAL NO NOMINATION.**
