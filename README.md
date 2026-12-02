# Formal Proof of `oeis-a376287.R1.H1` in Lean 4

A standalone, kernel-verified Lean 4 proof of hypothesis `H1` in reduction `oeis-a376287.R1` for [OEIS A376287](https://oeis.org/A376287) / [A129363](https://oeis.org/A129363) (from [Left to Solve](https://lefttosolve.com/p/oeis-a376287.R1.H1)).

## Theorem Statement

Let `IsTwin p` denote that `p` is a twin prime (`p.Prime ∧ ((p - 2).Prime ∨ (p + 2).Prime)`), and let `c k` be the number of unordered representations of `2k` as a sum of two twin primes (OEIS A129363):

```lean
def IsTwin (p : ℕ) : Prop :=
  p.Prime ∧ ((p - 2).Prime ∨ (p + 2).Prime)

noncomputable def c (k : ℕ) : ℕ :=
  ((Finset.range (k + 1)).filter fun p => IsTwin p ∧ IsTwin (2 * k - p)).card
```

This repository proves:

```lean
theorem OMA.solution : ∀ n : ℕ, n ≤ 100 → ∃ k : ℕ, 1 ≤ k ∧ c k = n
```

## Proof Overview

The proof is completely constructive and verified purely by the Lean 4 kernel (no `sorry`, no `native_decide`, no custom axioms):

1. **Bitmask Sieve of Eratosthenes (`M = 71400`)**: Using the 56 primes $q \le 263$ (since $269^2 = 72361 > 71400$), we construct `compMask : ℕ` via closed-form geometric-series bitmasks and prove `∀ x ≤ 71400, primeMask.testBit x = true ↔ x.Prime`.
2. **Twin-Prime Bitmask**: A single shift/or/and operation defines `twinMask := primeMask &&& ((primeMask <<< 2) ||| (primeMask >>> 2))`, proved equivalent to `IsTwin p` for all $p \le 71398$.
3. **Twin-Prime Table Certification (`K = 35699`)**: All 1,091 twin primes $\le 35699$ are listed in `twinsList`, certified strictly increasing (`Nodup`) and exact via a single GMP `Nat` bitmask equality against `twinMask &&& ((1 <<< 35700) - 1)`.
4. **Witness Verification (`0 ≤ n ≤ 100`)**: For each $n \in \{0, \dots, 100\}$, we supply the minimal witness $k_n \in [1, 35699]$ (maximum $k_{89} = 35699$) and verify `c k_n = n` via `countWithMask`.

## Verification & Axiom Audit

- **Toolchain**: `leanprover/lean4:v4.33.1`
- **Mathlib**: `0df444a360eaa60ab8c11dca51a86af692955474` (`v4.33.1`)
- **Axioms**:
  ```text
  'OMA.solution' depends on axioms: [propext, Classical.choice, Quot.sound]
  ```

To reproduce locally:

```bash
lake exe cache get
lake build Proofs
lake env lean Verify.lean
```

## Repository Structure

- `OMAStatements/S_oeis_a376287.lean` — Upstream problem statement (`lefttosolve2/open-math-agents`, Apache-2.0)
- `OMAReductions/R_oeis_a376287_R1.lean` — Upstream reduction (`lefttosolve2/open-math-agents`, Apache-2.0)
- `Proofs/OeisA376287R1H1.lean` — Complete Lean 4 proof (`OMA.solution`)
- `Verify.lean` — Statement guard and `#print axioms OMA.solution`

## Attribution & License

- Proof author: `@Shanwenzhe` (assisted by Antigravity / Gemini 4 Neon)
- Licensed under the [Apache License 2.0](LICENSE).
