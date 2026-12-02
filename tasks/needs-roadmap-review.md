# Needs roadmap review

Snapshot 2026-12-02 (Tau Ceti `296190d733c`, Mathlib `9a422c5b432b`, roadmaps `404bc14eb`, 336 open roadmap PRs).

Every one of the 100 definitions is in exactly one of four files: [ready-to-write-statements.md](ready-to-write-statements.md), [ready-to-formalize-in-tau-ceti.md](ready-to-formalize-in-tau-ceti.md), [needs-roadmap-review.md](needs-roadmap-review.md), [needs-roadmap-written.md](needs-roadmap-written.md). A definition is placed in the furthest-along file whose condition holds for the definition as Kevin Buzzard's text states it; gaps that matter only for a particular paper are noted on the entry.

**Condition:** the definition is specified by one or more open roadmap PRs, and no merged roadmap specifies all of it. What it needs is review of those PRs, ideally by a subject expert, and merging. Several PRs overlap on the same definition; settling their boundaries is part of the review.

## By PR

A definition appears under every PR that specifies it.

- roadmap: develop algebraic Gromov-Witten theory and quantum cohomology, https://github.com/TauCetiProject/TauCetiRoadmap/pull/1998: #24
- SchemeAndStackFoundationsPartII: roadmap, https://github.com/TauCetiProject/TauCetiRoadmap/pull/2272: #21
- ConstructiveFieldTheoryPhi4: roadmap, https://github.com/TauCetiProject/TauCetiRoadmap/pull/2432: #99
- feat: add quasi-affine descent, quasi-finite spaces and fppf cohomology with supports to SchemeAndStackFoundations, https://github.com/TauCetiProject/TauCetiRoadmap/pull/2531: #21

## By definition

3 definitions.


### Algebraic geometry

- **#21 Fppf cohomology with supports in a closed subset.** PR [#2531](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2531) §2.9a (abelian sheaves on the big fppf site valued in `AddCommGrpCat.{u+1}`, `Sheaf.relativeH'` generalized to that universe, *Scheme.fppfCohomology* and *Scheme.fppfCohomologyWithSupport* with `H⁰_Z = ker(F(T) → F(U))`, the long exact sequence and Zariski excision: 21.1, 21.2, 21.3(a)); merged [PurityForFlatCohomology](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/PurityForFlatCohomology/README.md) §0.2 (`RΓ_Z` as a fibre, the local groups of 21.4, étale excision, the comparisons of 21.3(b)), which takes the groups `H^i_Z`, their long exact sequence and the abelian sheaves of the big fppf site from §2.9a of PR #2531, so no merged roadmap specifies all of the definition; fppf cohomology on the affine site in PR [#2272](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2272) §2.0. Finite flat group schemes are merged [FiniteFlatGroupsAndIntegralPadicHodgeTheory](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory/README.md). Site-general relative cohomology `CategoryTheory.Sheaf.relativeH'` with its long exact sequence is in Tau Ceti (`TauCeti/CategoryTheory/Sites/SheafCohomology/Relative.lean`), giving 21.1–21.2 on any site with sheafification of abelian sheaves at its morphism universe; the big fppf site of `Scheme.{u}` lacks it at the universe `u`, which PR #2531 resolves by lifting coefficients to `u+1`.  
  Papers: [2024·199(1)·2] Purity for flat cohomology. [census](../census/021.md)
- **#24 Moduli stack of stable maps $\overline{\mathcal{M}}_{g,n}(X,\beta)$.** PR [#1998](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1998) (`AlgebraicGromovWittenTheory`) Layer 3 `MbarMap`, on merged [StableReductionPartII](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/StableReductionPartII/README.md) §§3.1–3.3, 3.11; [StableReduction](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/StableReduction/README.md) L10–11 (single stable maps, openness of stability; `PrestableMap.IsStableMap` with the §10.1 automorphism Checks in code, openness not). The projective coarse moduli space of 24.5 is not in the PR.  
  Papers: [2021·194(3)·1] Polynomial structure of Gromov–Witten potential of quintic 3-folds. [census](../census/024.md)

### Probability, combinatorics, dynamics & logic

- **#99 Scaling limit of lattice $\phi^4$ fields (reachable random field).** PR [#2432](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2432) §0.2 (`phi4Measure`, `isingMeasure`), §1.1 (`gibbsMeasure`, 99.1), §7.1 (`rescaledField`, 99.2), §§6.1–6.2 (random fields indexed by `C_c(ℝ^d)`, Schwinger functions, 99.3), §7.2 (`ReachabilityScheme`, reachability, 99.4), §7.3 (`exists_reachableField`, 99.5); consumes merged StochasticCalculus §1.1. The marginal triviality theorems are its named Part II.
  Papers: [2021·194(1)·3] Marginal triviality of the scaling limits of critical 4D Ising and $\lambda\phi_4^4$ models. [census](../census/099.md)
