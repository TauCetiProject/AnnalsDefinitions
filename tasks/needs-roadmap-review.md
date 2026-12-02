# Needs roadmap review

Snapshot 2026-12-02 (Tau Ceti `1fb0789b2d6`, Mathlib `31ce06eaadf4`, roadmaps `8b89792a3`, 351 open roadmap PRs).

Every one of the 100 definitions is in exactly one of four files: [ready-to-write-statements.md](ready-to-write-statements.md), [ready-to-formalize-in-tau-ceti.md](ready-to-formalize-in-tau-ceti.md), [needs-roadmap-review.md](needs-roadmap-review.md), [needs-roadmap-written.md](needs-roadmap-written.md). A definition is placed in the furthest-along file whose condition holds for the definition as Kevin Buzzard's text states it; gaps that matter only for a particular paper are noted on the entry.

**Condition:** the definition is specified by one or more open roadmap PRs, and no merged roadmap specifies all of it. What it needs is review of those PRs, ideally by a subject expert, and merging. Several PRs overlap on the same definition; settling their boundaries is part of the review.

## By PR

A definition appears under every PR that specifies it.

- PurityForFlatCohomology: roadmap, https://github.com/TauCetiProject/TauCetiRoadmap/pull/1840: #21
- roadmap: develop algebraic Gromov-Witten theory and quantum cohomology, https://github.com/TauCetiProject/TauCetiRoadmap/pull/1998: #24
- SchemeAndStackFoundationsPartII: roadmap, https://github.com/TauCetiProject/TauCetiRoadmap/pull/2272: #21
- ConstructiveFieldTheoryPhi4: roadmap, https://github.com/TauCetiProject/TauCetiRoadmap/pull/2432: #99
- feat: add quasi-affine descent, quasi-finite spaces and fppf cohomology with supports to SchemeAndStackFoundations, https://github.com/TauCetiProject/TauCetiRoadmap/pull/2531: #21
- feat: add CompressibleEulerEquationsPartII, acoustical geometry and characteristic data, https://github.com/TauCetiProject/TauCetiRoadmap/pull/3010: #33

## By definition

4 definitions.


### Algebraic geometry

- **#21 Fppf cohomology with supports in a closed subset.** PR [#2531](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2531) §2.9a (abelian sheaves on the big fppf site valued in `AddCommGrpCat.{u+1}`, `Sheaf.relativeH'` generalized to that universe, *Scheme.fppfCohomology* and *Scheme.fppfCohomologyWithSupport* with `H⁰_Z = ker(F(T) → F(U))`, the long exact sequence and Zariski excision: 21.1, 21.2, 21.3(a)); PR [#1840](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1840) §0.2 (`RΓ_Z` as a fibre, étale excision, the comparisons of 21.3(b)); fppf cohomology on the affine site in PR [#2272](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2272) §2.0. Finite flat group schemes are merged [FiniteFlatGroupsAndIntegralPadicHodgeTheory](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory/README.md). Site-general relative cohomology `CategoryTheory.Sheaf.relativeH'` with its long exact sequence is in Tau Ceti (`TauCeti/CategoryTheory/Sites/SheafCohomology/Relative.lean`), giving 21.1–21.2 on any site with sheafification of abelian sheaves at its morphism universe; the big fppf site of `Scheme.{u}` lacks it at the universe `u`, which PR #2531 resolves by lifting coefficients to `u+1`.  
  Papers: [2024·199(1)·2] Purity for flat cohomology. [census](../census/021.md)
- **#24 Moduli stack of stable maps $\overline{\mathcal{M}}_{g,n}(X,\beta)$.** PR [#1998](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1998) (`AlgebraicGromovWittenTheory`) Layer 3 `MbarMap`, on merged [StableReductionPartII](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/StableReductionPartII/README.md) §§3.1–3.3, 3.11; [StableReduction](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/StableReduction/README.md) L10–11 (single stable maps, openness of stability; `PrestableMap.IsStableMap` with the §10.1 automorphism Checks in code, openness not). The projective coarse moduli space of 24.5 is not in the PR.  
  Papers: [2021·194(3)·1] Polynomial structure of Gromov–Witten potential of quintic 3-folds. [census](../census/024.md)

### Analysis & PDE

- **#33 Domain of dependence and development of initial data for the compressible Euler equations.** [CompressibleEulerEquations](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/CompressibleEulerEquations/README.md) §§1.2, 3.1–3.3 (Euler, acoustical form, `D⁺_D(S)`, 33.1–33.2), §8.1 (developments of type (i) data), §8.2 (maximal developments; it shows that Proposition 33.4's uniqueness claim fails in general and proves uniqueness under a criterion), §8.4 (null regular boundary); PR [#3010](https://github.com/TauCetiProject/TauCetiRoadmap/pull/3010) (CompressibleEulerEquationsPartII) §2.2 (the characteristic boundary ruled by null geodesics from the edge, 33.5), §§3.2–3.3 (characteristic data sets on `S₀ ∪ C` and their developments, 33.3 (ii)), §3.4 (local existence near the edge); acoustical metric and `D⁺_D(S)` also [LorentzianGeometry](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/LorentzianGeometry/README.md) §2.3, §7.6, with Cauchy horizons in §7.7, on [SemiRiemannianFoundations](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/SemiRiemannianFoundations/README.md); symmetric hyperbolic systems [SymmetricHyperbolicSystems](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/SymmetricHyperbolicSystems/README.md). The linear symmetric hyperbolic system prerequisite is in code ([Tau Ceti #49575](https://github.com/TauCetiProject/TauCeti/commit/1b891e6026b990b37c0edb78d04dad7f2da69fee)).\
  Papers: [2025·202(2)·2] On the stability of multi-dimensional rarefaction waves I: the energy estimates; [2025·202(2)·3] On the stability of multi-dimensional rarefaction waves II: existence of solutions and applications to the Riemann problem. [census](../census/033.md)

### Probability, combinatorics, dynamics & logic

- **#99 Scaling limit of lattice $\phi^4$ fields (reachable random field).** PR [#2432](https://github.com/TauCetiProject/TauCetiRoadmap/pull/2432) §0.2 (`phi4Measure`, `isingMeasure`), §1.1 (`gibbsMeasure`, 99.1), §7.1 (`rescaledField`, 99.2), §§6.1–6.2 (random fields indexed by `C_c(ℝ^d)`, Schwinger functions, 99.3), §7.2 (`ReachabilityScheme`, reachability, 99.4), §7.3 (`exists_reachableField`, 99.5); consumes merged StochasticCalculus §1.1. The marginal triviality theorems are its named Part II.
  Papers: [2021·194(1)·3] Marginal triviality of the scaling limits of critical 4D Ising and $\lambda\phi_4^4$ models. [census](../census/099.md)
