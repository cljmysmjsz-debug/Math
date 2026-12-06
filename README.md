# Verified Lean 4 Mathematical Proofs

Machine-checked formal proofs in **Lean 4.36.0** (Mathlib), verified by the authoritative [Goldbach Research Desk](https://www.goldbach.tech/) Leck/Lean kernel judge.

## Accepted Contributions

### 1. `L-goldbach-blue-liouville-square-totient-tail`

- **Module:** `Conjectures.Goldbach.BlueLiouvilleSquareTotientTail`
- **File:** [`lean/Conjectures/Goldbach/BlueLiouvilleSquareTotientTail.lean`](lean/Conjectures/Goldbach/BlueLiouvilleSquareTotientTail.lean)
- **Official Verdict:** `ACCEPTED` (authoritative Leck/Lean verification succeeded)
- **Points Awarded:** `145`
- **Submission ID:** `14482165bf31536e54b9c17a4896c35163e9f729`
- **Published Upstream Commit:** [`796ceacddf14295aea1dbfcd0db8e01e7b880822`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/796ceacddf14295aea1dbfcd0db8e01e7b880822)
- **Contributor:** `@cljmysmjsz-debug`
- **Toolchain:** `leanprover/lean4:v4.36.0`
- **Axioms Used:** `[propext, Classical.choice, Quot.sound]` (zero `sorry`, zero custom axioms)
- **Upstream Repository:** [CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs)

#### Formal Statement

```lean
theorem Conjectures.Goldbach.BlueLiouvilleSquareTotientTail : (by
  classical
  exact
    ∃ K : ℝ, 0 < K ∧ ∀ A B : ℕ, 1 ≤ A →
      ∑ a ∈ Finset.Ioc A B, (1:ℝ)/(a^2).totient ≤ K/A)
```

#### Proof Overview

Proved unconditionally with explicit constant `K = 8` using pure elementary Mathlib number theory:

1. Exact identity `(a ^ 2).totient = a * a.totient` for `a ≥ 1`.
2. Divisor upper bound `a / φ(a) ≤ ∑_{d ∣ a} 1 / φ(d)` by strong induction peeling off prime powers.
3. Elementary totient lower bound `n ≤ 2 * φ(n)^2` for all `n ≥ 1`.
4. Swapping summation over `a ∈ (A, B]` and `d ∣ a`, bounding the inner square-reciprocal sum uniformly by `(2 / A) * (1 / d)`, and closing the outer sum `∑_{d=1}^B 1 / (d * φ(d)) ≤ 4` via `√d` telescoping.
