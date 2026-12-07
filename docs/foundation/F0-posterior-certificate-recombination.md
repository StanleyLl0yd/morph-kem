# F0 — Exact posterior recombination of coupled certificates

**2026-12-07; X-20261207-posterior-recombination-b5968430; paper-only constructive screening. GLOBAL NO NOMINATION.** Field 15 unmet. This is a general source-selection tool for [certificate-pair design](F0-certificate-pair-source-design.md), not a new primitive, a claim of independent hardness, an experiment or a canonical stage. Unlike the public affine-chart and explicit acyclic-join sections in the [failure map](F0-failure-mechanisms.md), it does not require enumeration of the entire local fibres, a common linear representation or an explicit join tree. It DOES require efficient local posterior sampling or a separately justified conditional lifting algorithm.

## 1. Exact source law and complete verifier

Fix a public size schedule; all public strings, certificates and random tapes have polynomial lengths. Let D_1,D_2 be finite laws of local generator outputs (P_i,W_i), with W_i always passing local public polynomial-time verifier V_i. Write D=D_1 x D_2 for independent generation. Define a public polynomial-time compatibility predicate C(P_1,P_2,W_1,W_2). Put E={C=1} and delta=Pr_D[E]>0.

The joint public format is P=(P_1,P_2), with explicit size schedules and framing. The full original verifier in this model accepts ANY bounded pair of locally valid witnesses satisfying C, including witnesses outside the local generator supports. No requirement to recover seeds or the source-selected witness is allowed. A more permissive original verifier may accept additional pairs; in that case the attacks below still give lower bounds provided every returned C-compatible pair passes that original verifier. No theorem for a stronger verifier with extra unchecked predicates.

Assume the honest joint generator is an unconditional bounded polynomial-time sampler of valid pairs whose law is EXACTLY D conditioned on E (or has a separately proved TV error). This is an analytical identity to be established for the actual generator, NOT permission to reject rare draws or silently assume efficient conditional sampling. One native direct realization of the assumption appears in Section 4. In general delta can be exponentially small, and a direct generator of D|E need not exist. All statements below are conditional on the public size schedules, so hold for independent mixtures with appropriate uniform bounds.

Let Q be the public marginal of D and H the public marginal of the reference conditional law D|E. Under the exact-source hypothesis H is the actual honest public law; otherwise the exact identities are for the reference law and the separately justified TV transfer in Section 2 is required. Define c(P)=Pr_D[E|P] for Q(P)>0; the conditional witness law of D is the product of the two LOCAL source posteriors given their own public data. It need not be the uniform law on all valid certificates. For Q(P)=0 no definition is needed; H is absolutely continuous with respect to Q.

## 2. Source-weighted recombination theorem

Suppose an attacker, on each local public input, can independently sample the exact local source posterior in bounded polynomial time. This is an explicit hypothesis, much stronger than a single arbitrary local public section. On joint P, draw a local witness from each posterior, check C and both original local conditions, and return the pair only when the full original verifier passes.

Bayes gives the exact public density ratio

    r(P)=H(P)/Q(P)=c(P)/delta.

Consequently the probability of successful C-compatible recombination in ONE attempt, averaged over the COMPLETE honest law, is exactly

    s_1=E_H[c]=E_Q[c^2]/delta
       =delta E_Q[r^2]
       =delta (1+chi^2(H||Q)),

where chi^2(H||Q)=E_Q[(r-1)^2]. Equality refers to the specified algorithm requiring C; if a more permissive verifier is checked instead, success may be greater. In particular delta<=s_1<=1. No independence of W_1,W_2 conditional on P under H is assumed; independence is in the proposal D. The accepted witness distribution of independent posterior draws conditioned on C is the TRUE joint source posterior given P, not necessarily uniform on the full verifier fibre.

For T>=1 fresh independent pairs, conditional success is 1-(1-c)^T. The unconditional honest failure is

    f_T=E_Q[c(1-c)^T]/delta
       <= T^T / (delta (T+1)^(T+1))
       <= 1/(delta (T+1)).

The first inequality maximizes x(1-x)^T on [0,1] at x=1/(T+1). The expected number of attempts of the uncapped version has the exact identity E_H[1/c]=Q[c>0]/delta, since H[c=0]=0. Use the bounded T algorithm for strict polynomial time; no arbitrary expected-time-to-worst-case identification. If delta is inverse polynomial, any desired inverse-polynomial failure can be reached with polynomial T. In particular, whenever the local posteriors are efficient, inverse-polynomial prior compatibility destroys the proposed joint any-witness one-wayness mechanism. Even with tiny delta, sufficient public chi-square separation can make one-attempt success nonnegligible. This does not imply an efficient estimator of chi-square or a generic distinguisher.

The low-compatibility tail on the actual source is

    Pr_H[c<=a] <= a/delta   (a>=0),

by the density identity. This is an honest-source bound, not a claim that c is concentrated on arbitrary public inputs.

Robustness: if the local posterior samplers each have uniformly bounded TV error eps_i on their local honest supports, a single pair has TV error at most eps_1+eps_2 by independent coupling. T independent pairs change the event probability by at most T(eps_1+eps_2). If the actual unconditional joint law is within TV eps_H of the stipulated conditional law, subtract eps_H as well. In particular an approximation whose error is larger than the desired success bound is not sufficient. No claim follows from a sampler that merely returns an arbitrary legal local certificate or is only accurate on a cherry-picked subset.

A bounded generator that tries T_0 independent D pairs, retains the first satisfying C, and on total failure outputs a separately valid fallback with law F has exact law (1-(1-delta)^T_0)D|E+(1-delta)^T_0 F, when fallback randomness is independent. The fallback is part of the honest source and must never be discarded. The recombination theorem gives the corresponding mixture-weighted lower bound without any claim about inversion on F. This is a source accounting observation, not an authorization to implement such a generator.

## 3. Recombination using two lists

At fixed P, let mu and nu denote the local posteriors; independently draw M samples X_i~mu and N samples Y_j~nu. Check compatibility across the lists, including every original verifier condition on a returned pair. Put

    u(x)=Pr_{Y~nu}[C(P,x,Y)=1],
    v(y)=Pr_{X~mu}[C(P,X,y)=1],
    A=E_mu[u(X)^2], B=E_nu[v(Y)^2], c=E_mu[u]=E_nu[v].

For Z=sum_{i,j} 1[C(P,X_i,Y_j)=1], independence for disjoint pairs, conditioning for pairs sharing an index, and the diagonal give EXACTLY

    E[Z]=MN c,
    E[Z^2]=MN c + MN(N-1) A + NM(M-1) B
            + M(M-1)N(N-1)c^2.

Cauchy-Schwarz on Z*1[Z>0] gives, for c>0,

    Pr[Z>0] >= (MN c)^2 / E[Z^2].

Thus an M-by-N compatibility search can improve over M+N independent paired attempts if shared-index second moments are controlled; there is no blanket independence of the MN tests. General C costs MN predicate evaluations; for equality of explicitly computed polynomial-length tags, sort or hash by exact tag equality and match lists in polynomial time in M+N and input lengths (sorting gives a deterministic bound). Check the original verifier even after a tag match. The bound is pointwise and so may be averaged over the full honest law; it is not a lower bound against all algorithms.

## 4. Direct finite-tape common-tag source and exact posterior overlap

For an explicit direct realization, take a uniform ell-bit tag L with K=2^ell and two bounded fixed-tape algorithms G_i(l,R_i) producing (P_i,W_i), independently conditional on l. On EVERY tape their outputs satisfy V_i and t_i(P_i,W_i)=l for a public polynomial-time tag map t_i. Local laws D_i choose independent uniform tags and local tapes. The full original joint verifier checks both V_i and exact tag equality; local formats and bounds are public and include all legal alternative certificates, not only generator outputs.

The honest generator draws ONE uniform tag and independent local tapes and emits both outputs. It uses exactly ell+|R_1|+|R_2| fair bits (fixed tape lengths may be padded). No retries, filtering, uniqueness promises or hidden seeds in the verifier. Its law is EXACTLY D|E because the independent tag equality event has probability delta=1/K and the common tag conditional on equality is uniform. Public length includes all P_i and explicit schedules; polynomial generation and verification are premises on G_i and V_i, not inferred from the tag size. The same calculation can be applied to multiple components, with delta=K^(1-m) for m independent uniform tags, but no such scaling implies hardness.

For two components put alpha_l=Pr_D1[t_1=l|P_1], beta_l=Pr_D2[t_2=l|P_2]. Then c=sum_l alpha_l beta_l, r=K c, and the joint posterior of the source tag equals alpha_l beta_l/c. The pair-list second moments specialize to A=sum_l alpha_l beta_l^2 and B=sum_l beta_l alpha_l^2. If both local posteriors are uniform on the entire tag set, c=1/K, A=B=c^2, so the two-list lower bound is at least MN/(K+MN). The gain in this specified attack is a birthday-style calculation, not an optimal joint inversion cost.

For general tags with uniform prior there is an exact spectral accounting identity. Define the K-by-K matrix S_i(l,l')=E[Pr_Di[L=l'|P_i] | L=l]. Bayes gives S_i(l,l')=K E_{P_i}[alpha_i,l alpha_i,l']; it is symmetric, positive semidefinite and doubly stochastic. Hence

    E_H[c] = tr(S_1 S_2)/K.

To see this, condition on the common tag l: the two public inputs are independent and the conditional expected posterior masses are the rows S_1(l,.) and S_2(l,.). Sum their dot product over uniform l and use symmetry. This identifies the overlap of the two posterior transition operators, not simply the number of bits in each local observation. The matrices can be exponentially large: this is a mathematical accounting tool and not a promised efficient spectral computation.

A different attack applies if there is a public bounded algorithm that, given P_2 and any tag l with beta_l>0, outputs a legal V_2 witness with that tag. It may also succeed outside source support. Draw one W_1 from its local posterior, compute l=t_1 and invoke that conditional lifting algorithm; return only after full verification. Conditional success is at least S=sum_{l:beta_l>0} alpha_l, and S>=c/max_l beta_l by termwise comparison. Thus small posterior collision may still permit easy conditional lifting; it is not enough to rule out two-list matching.

## 5. Sharp caution: complementary information is not joint hardness

A concrete complete control uses tag L=(a,b) with a,b independent uniform h-bit strings, h>=1, and no other random bits. The two local public inputs are P_1=(1^h,a), P_2=(1^h,b). Each local certificate is ANY 2h-bit string agreeing with the corresponding observed half; its tag is the whole certificate. The honest direct source returns L to both branches, and the full joint verifier additionally requires tag equality. All original accepted joint witnesses are exactly the pair ((a,b),(a,b)). No hidden size or additional constraint. Source, output, witnesses and checks have O(h) bit cost.

The local source posteriors are independently uniform over their 2^h-element halves. The public laws H and Q are EXACTLY equal; c=2^(-2h)=delta on every input, so independent posterior recombination has exponentially small one-pair success. In the two-list algorithm, success is exactly [1-(1-2^(-h))^M][1-(1-2^(-h))^N]: both lists must contain the one common tag. This is negligible for polynomial M,N, even with exact local posterior samplers and disjoint local uncertainty. Nevertheless direct concatenation of the public halves returns the entire original accepted joint certificate on EVERY tape, deterministically in O(h) time. This control is not a new source proposal; it demonstrates why neither a small delta, tiny chi-square, complementary marginal uncertainty nor failure of the specific recombination attacks is positive hardness evidence. It also shows why the one-sided conditional lift is not an exhaustive attack model.

## 6. Literature, quantum screen and decision

The probability identities are elementary Bayes/second-moment calculations. Related prior art, not claimed as new mathematics: Wu, Imbiriba, Elvira and Closas, [Bayesian data fusion with shared priors](https://arxiv.org/abs/2212.07311), 2022, abstract checked, discusses correcting repeated prior information in posterior fusion. Sanz-Alonso and Wang, [Bayesian Update with Importance Sampling: Required Sample Size](https://www.mdpi.com/1099-4300/23/1/22), Entropy 2021, abstract and introduction checked; relevance to chi-square and importance-sampling effort; the attack identities here are directly proved above and concern verifier-accepted output, not approximation of arbitrary integrals. These are familiar probability tools; no priority or exhaustive novelty claim.

For a bounded classical posterior sampler with explicit random tapes and a polynomial public predicate, reversible evaluation prepares a coherent superposition over proposal tapes, including any sampler failures, with the full verified success bit. Brassard, Hoyer, Mosca and Tapp, [Quantum Amplitude Amplification and Estimation](https://arxiv.org/abs/quant-ph/0005055), abstract checked, supplies the generic O(1/sqrt(c)) expected amplification cost on fixed inputs with c>0 for exact samplers, including the unknown-success case. This is an upper bound on this attack with polynomial reversible overhead, not a uniform polynomial bound for exponentially small c or an HSP/hidden-shift exclusion. The classical bounded attack already excludes inverse-polynomial delta under the stated assumptions. Approximate-sampler quantum claims require an analysis of the actual coherent success probability, not a promise of exact state preparation from an arbitrary sampling oracle.

**Disposition:** retain the source-weighted recombination identity, bounded failure and list second moment as constructive selection tools. REJECT the explicit complementary-half control and exclude the qualified inverse-polynomial-compatibility subclass with efficient posteriors as independent any-witness mechanisms. DEFER other coupled sources until there is concrete native mathematical coupling, an unconditional generator, complete verifier, evidence against direct public joint sections and these posterior/conditional-lift attacks, and substantive positive distinction from mature problems. A useful next source must explain what the joint constraint does beyond two local uncertainties or a rare compatibility event. The existing [universality trap](F0-failure-mechanisms.md#9-f0-k5-universality-trap---two-trivially-invertible-nonlinear-views-may-encode-any-existing-inverse-task) still applies: arbitrary inversion packaged as coupling does not establish independence.

No source samples, numerical experiments, candidate implementation, independent expert proof review, Field-15 evidence or canonical allocation. N1-59 canonical, N1-60 free; H-A/H-B/H-C and D0 HOLD; planted-TI FROZEN; HEPMR BENCHMARK ONLY through AP103. GLOBAL NO NOMINATION.
