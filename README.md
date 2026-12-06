# Erdos Problem 141 (Consecutive Primes in Arithmetic Progression for 3 <= k <= 10), in Lean 4

This repository contains a machine-checked Lean 4 proof of the solved finite-range variant of [Erdos Problem 141](https://www.erdosproblems.com/141) stated in [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/4cd9f908559b43f5c381bd90efdee87d94377ad2/FormalConjectures/ErdosProblems/141.lean):

- **`Erdos141.erdos_141.variants.first_cases`**: for every integer `k` with `3 <= k <= 10`, there exists a set `s : Set Nat` that is simultaneously a `k`-term arithmetic progression (`Set.IsAPOfLength`) and `k` consecutive prime numbers (`Erdos141.Set.IsPrimeProgressionOfLength`).

All definitions (`Set.IsAPOfLengthWith`, `Set.IsAPOfLength`, `Erdos141.Set.IsPrimeProgressionOfLength`, and `Erdos141.Set.IsAPAndPrimeProgressionOfLength`) and the target theorem statement match `FormalConjecturesForMathlib/Combinatorics/AP/Basic.lean` and `FormalConjectures/ErdosProblems/141.lean` character-for-character.

## Proof overview

1. **93-digit CPAP-10 witness (`P10`, step `d = 210`, OEIS A033290)**: Certifies Manfred Toplic's 1998 progression `P10 + 210 * i` (`0 <= i <= 9`, Dubner et al., 2002), where `P10 = 100996972469714247637786655587969840329509324689190041803603417758904341703348882159067229719`. Every `3 <= k <= 10` is obtained immediately as the length-`k` prefix `{P10 + 210 * n | n < k}`.
2. **388-node Lucas-Lehmer-Pratt primality DAG (`verifyPrattStep_sound`)**: Certifies primality of all 10 progression terms and all odd prime divisors along their `p - 1` factorization chains in `(ZMod p)` units, rooted at `Nat.prime_two`, using radix-256 modular exponentiation (`powMod256 40`, `bound320 = 256 ^ 40`) under default Lean compiler options.
3. **1,881 inter-term compositeness certificates (`verifyGapRowHybrid_sound`)**: Across all `9 * 209 = 1,881` integers strictly between consecutive terms `P10 + 210 * j` and `P10 + 210 * (j + 1)`, `1,872` (`99.52%`) carry explicit proper divisors (`2 <= f < m` with `m % f = 0`, including 51 Pollard-Brent and 11 Montgomery ECM prime factors up to 62 bits) and the remaining `9` carry Fermat base-2 non-residue witnesses (`powMod 2 (m - 1) m != 1`, `fermat2_not_prime`), partitioned into uniform 19-element chunks.
4. **Consecutive prime indexing (`nth_prime_step` and `cpap_from_primes_and_gaps`)**: Bridges prime-free intervals to `Nat.nth Nat.Prime` and `ENat.card` injectivity for positive common difference `d >= 1`.

## Layout

- `Challenge.lean`: verbatim definitions and target theorem statement with `sorry` and narrow Mathlib submodule imports.
- `Solution.lean`: root solution module exporting the proved declaration.
- `Erdos141.lean`: umbrella module importing `Erdos141.FirstCases`.
- `Erdos141/FirstCases.lean`: complete proof of `Erdos141.erdos_141.variants.first_cases`.
- `comparator.json`, `formalization.yaml`: [Palomar](https://palomar-registry.org/) configuration and v0.4 metadata.

## Checking

```text
lake exe cache get
lake build
./scripts/verify-comparator.sh
```

Built with Lean `v4.37.0-rc1` and Mathlib pinned in `lake-manifest.json`. The theorem depends only on the standard axioms `propext`, `Classical.choice`, and `Quot.sound`.

## Provenance and disclosure

All Lean source code was written by AI coding agents and mechanically checked by Lean, NanoDa, and `con-ron` via `lake comparator`; no human edited the Lean source or reviewed the proof line by line. Full provenance metadata is recorded in `formalization.yaml`.

Palomar submissions go through <https://submit.palomar-registry.org/>.

## References

- H. Dubner, T. Forbes, N. Lygeros, M. Mizony, and P. Zimmermann, *Ten consecutive primes in arithmetic progression*, Mathematics of Computation 71 (2002), no. 239, 1323-1328, <https://doi.org/10.1090/S0025-5718-01-01374-6>.
- T. Bloom, *Erdos Problem 141*, <https://www.erdosproblems.com/141>.
- OEIS Foundation Inc., *Entry A033290 in The On-Line Encyclopedia of Integer Sequences*, <https://oeis.org/A033290>.
