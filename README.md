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

---

### 2. `L-sieve-parity-oldform-gram-spectral-floor`

- **Module:** `Conjectures.SieveParity.OldformGramSpectralFloor`
- **File:** [`lean/Conjectures/SieveParity/OldformGramSpectralFloor.lean`](lean/Conjectures/SieveParity/OldformGramSpectralFloor.lean)
- **Official Verdict:** `ACCEPTED` (authoritative clean-room Lean verification succeeded; `run_id: 1796567138889637`)
- **Points Awarded:** `5` (first-solve on newly opened `sieve-parity` desk)
- **Submission ID:** `6332fcc261af791e68ec5ac44d2c54ddf793c0b9`
- **Contributor:** `@cljmysmjsz-debug`
- **Toolchain:** `leanprover/lean4:v4.36.0`
- **Axioms Used:** `[propext, Classical.choice, Quot.sound]` (zero `sorry`, zero custom axioms)
- **Upstream Repository:** [CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs)

#### Formal Statement

```lean
theorem Conjectures.SieveParity.OldformGramSpectralFloor : (letI := Classical.propDecidable; ∀ (D : ℕ) (α : ℕ → ℝ) (v : ℕ → ℝ), 1 ≤ D → Squarefree D → (∀ p ∈ D.primeFactors, |α p| < 1) → (∏ p ∈ D.primeFactors, (1 - |α p|)) * (∑ d ∈ D.divisors, (v d) ^ 2) ≤ ∑ d₁ ∈ D.divisors, ∑ d₂ ∈ D.divisors, v d₁ * v d₂ * (∏ p ∈ D.primeFactors, if ((p ∣ d₁) ↔ (p ∣ d₂)) then (1 : ℝ) else α p))
```

#### Proof Overview

Proved unconditionally by induction on the number of prime factors of squarefree `D ≥ 1`:

1. Peels off one prime factor `p ∣ D` (`D = p * D'`, `p ∤ D'`) and partitions `D.divisors` into `D'.divisors ⊔ (D'.divisors.image (p * ·))`.
2. Splits the tensor Gram kernel `gramKernel (p * D') α` across the 4 block pairs `(d₁, d₂)`, `(p d₁, d₂)`, `(d₁, p d₂)`, `(p d₁, p d₂)`.
3. Orthogonally diagonalizes the `2 × 2` symmetric block `[[1, α p], [α p, 1]]` into `((1 + α p)/2) * gramQuad D' α (v + v(p·)) + ((1 - α p)/2) * gramQuad D' α (v - v(p·))`.
4. Uses `|α p| < 1` (`1 - |α p| ≤ 1 ± α p`) and nonnegativity of the inductive `D'` quadratic forms to close the spectral lower bound `∏_{p ∣ D} (1 - |α p|)`.

---

## Open-Source Contributions (Pull Requests)

### 1. `google-deepmind/formal-conjectures` — [PR #9387](https://github.com/google-deepmind/formal-conjectures/pull/9387)
- **File:** `FormalConjectures/Paper/StrongSensitivityConjecture.lean`
- **Contribution:** Formal proof of `@[category test]` lemma `StrongSensitivityConjecture.nisanExample_sensitivity` (`sensitivity (nisanExample n) = n / 2 + 2` for positive multiples `n` of `4`).
- **Verification:** `lake --wfail build FormalConjectures.Paper.StrongSensitivityConjecture` (0 errors, 0 warnings); `#print axioms` uses only `[propext, Classical.choice, Quot.sound]`.

### 2. `leanprover-community/mathlib4` — [PR #47021](https://github.com/leanprover-community/mathlib4/pull/47021) (Closes [#43952](https://github.com/leanprover-community/mathlib4/issues/43952))
- **File:** `Mathlib/Algebra/Lie/Basic.lean`
- **Contribution:** Added `Group` instances (`aut`), `@[simp]` lemmas (`mul_apply`, `aut_inv`, `coe_inv`, `coe_pow`), and `autCongr` (`autCongr_refl`, `autCongr_symm`, `autCongr_trans`) for both `LieEquiv` (`L₁ ≃ₗ⁅R⁆ L₁`) and `LieModuleEquiv` (`M ≃ₗ⁅R,L⁆ M`).
- **Verification:** `lake build Mathlib.Algebra.Lie.Basic Mathlib.Algebra.Lie.Subalgebra Mathlib.Algebra.Lie.OfAssociative Mathlib.Algebra.Lie.Derivation.Basic` (0 errors, 0 warnings) and `lake exe lint-style Mathlib.Algebra.Lie.Basic` (0 errors on `Mathlib/Algebra/Lie/Basic.lean`).
