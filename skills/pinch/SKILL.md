---
name: pinch
description: Use when working with the `pinch` Blood package (tedin7/pinch) for exact rational interval arithmetic, Horner polynomial enclosures, strict rational string parsing, or certified claim verification with zero capabilities (`caps: []`).
---

# pinch — Exact Rational Interval Arithmetic for Blood

`pinch` (`v0.2.0`) provides sound closed rational intervals `[lo, hi]` with `lo <= hi` enforced by construction, built on Blood's official `rational` package with zero capabilities (`caps: []`), zero `grants`, zero `unsafe`, and zero FFI.

## Install

```sh
blood pkg add https://github.com/tedin7/pinch.git --tag v0.2.0 --name pinch
blood pkg lock
```

Required capabilities: `caps: []` (none).

## Inspect Live Signatures

```sh
blood map --sig
```

## Core API (`namespace pinch`)

- **Intervals (`interval.blood`):**
  - Constructors: `Interval.point(x)`, `Interval.make(lo, hi)` (`fails { InvalidInterval }`), `Interval.parse(lo, hi)` (`fails { ParseError, InvalidInterval }`), `Interval.from_i64`, `Interval.from_ratio`, `Interval.zero`, `Interval.one`
  - Accessors: `lo()`, `hi()`, `is_point()`, `contains_zero()`, `width()`, `midpoint()`, `to_str()`
  - Arithmetic: `add`, `sub`, `neg`, `mul`, `inv` (`fails { std.DivByZero }` if `0` in interval), `div` (`fails { std.DivByZero }`), `abs`, `pow_u64` (exact image on even powers)
  - Set & geometry: `hull`, `intersect` (`Option<Interval>`), `contains`, `subset_of`, `overlaps`, `bisect`
- **Polynomials (`poly.blood`):**
  - `eval_poly_point(coeffs, x)` — Horner's method, ascending degree (`coeffs[i]` multiplies `x^i`)
  - `eval_poly(coeffs, x)` — sound interval enclosure via Horner's method
- **Parser (`parse.blood`):**
  - `parse_rational(s)` (`fails { ParseError }`) — signed ints, fractions (`"22/7"`), decimals (`"-0.399"`), scientific notation (`"1e-6"`); caps input at `MAX_INPUT_LEN = 4096` bytes and exponent at `MAX_EXPONENT = 1000`
- **Certified Claims (`claim.blood`):**
  - `Claim.from_interval`, `Claim.make`, `Claim.parse`, `contains_interval`
  - `Target`: `known`, `estimate`, `beat_lower`, `beat_upper`, `inside`
  - `TargetVerdict`: `Established`, `ContradictsKnown`, `OutsideEstimate`, `NeedsReview`, `NotContained`
  - `check_target(got, target)` and `verify_claim(claim, got, target)`

## Workflow & Verification

1. Run `blood check --all-errors` after edits.
2. Run `BLOOD_NO_VERDICT_CACHE=1 blood test --release`.
3. Run `blood lint`.
4. Always preserve `lo <= hi` invariants and exact rational soundness — never introduce floating-point approximations into `pinch`.
