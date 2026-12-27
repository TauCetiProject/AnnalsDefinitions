# Needs roadmap review

Snapshot 2026-12-28 (Tau Ceti `cfcbe3fbcc2`, Mathlib `3b556f815b81`, roadmaps `6bce0bbca`, 553 open roadmap PRs).

Every one of the 100 definitions is in exactly one of four files: [ready-to-write-statements.md](ready-to-write-statements.md), [ready-to-formalize-in-tau-ceti.md](ready-to-formalize-in-tau-ceti.md), [needs-roadmap-review.md](needs-roadmap-review.md), [needs-roadmap-written.md](needs-roadmap-written.md). A definition is placed in the furthest-along file whose condition holds for the definition as Kevin Buzzard's text states it; gaps that matter only for a particular paper are noted on the entry.

**Condition:** the definition is specified by one or more open roadmap PRs, and no merged roadmap specifies all of it. What it needs is review of those PRs, ideally by a subject expert, and merging. Several PRs overlap on the same definition; settling their boundaries is part of the review.

## By PR

A definition appears under every PR that specifies it.

- roadmap: develop algebraic Gromov-Witten theory and quantum cohomology, https://github.com/TauCetiProject/TauCetiRoadmap/pull/1998: #24

## By definition

1 definition.


### Algebraic geometry

- **#24 Moduli stack of stable maps $\overline{\mathcal{M}}_{g,n}(X,\beta)$.** PR [#1998](https://github.com/TauCetiProject/TauCetiRoadmap/pull/1998) (`AlgebraicGromovWittenTheory`) Layer 3 `MbarMap`, on merged [StableReductionPartII](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/StableReductionPartII/README.md) §§3.1–3.3, 3.11; [StableReduction](https://github.com/TauCetiProject/TauCetiRoadmap/blob/main/TauCetiRoadmap/StableReduction/README.md) L10–11 (single stable maps, openness of stability; `PrestableMap.IsStableMap` with the §10.1 automorphism Checks in code, and of the inputs to openness the openness of ampleness on fibres, `isOpen_setOf_isAmple_pullback_fiberι`; openness of stability not). Algebraic and Deligne–Mumford stacks are in code (`IsAlgebraicStack`, `IsDeligneMumford`). The projective coarse moduli space of 24.5 is not in the PR.  
  Papers: [2021·194(3)·1] Polynomial structure of Gromov–Witten potential of quintic 3-folds. [census](../census/024.md)

