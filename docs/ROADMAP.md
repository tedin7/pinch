# pinch Roadmap

This roadmap separates what `pinch` already ships today from what is planned next toward `v1.0`.

## What `pinch` does today (`v0.2.0`)

- **Exact, zero-capability core (`caps: []`):** built on Blood's official `rational` package with zero `grants`, zero `unsafe`, and zero FFI (`package.lock` verified on Blood `0.0.28`).
- **Sound closed rational intervals (`interval.blood`):** `Interval` enforces `lo <= hi` via private fields; provides `point`, `make`, `parse`, `from_i64`, `from_ratio`, `zero`, `one`, `lo`, `hi`, `is_point`, `contains_zero`, `add`, `sub`, `neg`, `mul`, `inv`, `div` (fails with `std.DivByZero` on zero-containing divisors), `abs`, exact-image `pow_u64`, `hull`, `intersect`, `contains`, `subset_of`, `overlaps`, `width`, `midpoint`, `bisect`, and `to_str`.
- **Polynomial enclosure evaluation (`poly.blood`):** Horner's method for both exact points (`eval_poly_point`) and sound interval enclosures (`eval_poly`).
- **Strict exact rational parser (`parse.blood`):** accepts integers, fractions, decimals, and scientific notation; rejects whitespace, underscores, float suffixes, `NaN`/`Inf`, zero denominators, inputs over `MAX_INPUT_LEN` (`4096`), and exponents outside `[-1000, 1000]`.
- **Certified claim verification (`claim.blood`):** `Claim`, explicit `Target` variants (`Known`, `Estimate`, `BeatLower`, `BeatUpper`, `Inside`), `TargetVerdict` (`Established`, `ContradictsKnown`, `OutsideEstimate`, `NeedsReview`, `NotContained`), `check_target`, and `verify_claim`.
- **Verified soundness suite (`pinch_tests.blood`):** 12 unit tests covering construction invariants, all sign classes, zero-crossing rejection, parser limits, inclusion monotonicity, pointwise soundness, and end-to-end claim verification.

## How we're expanding it

### `v0.3.0` — Tighter Enclosures & Polynomial Helpers
- Centered-form polynomial evaluation (and/or interval Newton / bisection subdivision helper `enclose_poly_subdivide`) to reduce Horner dependency overestimation on wide intervals.
- Interval `min`, `max`, `clamp`, `square`, `scale`, and `distance` (Hausdorff distance / `mig` & `mag` mignitude and magnitude) convenience methods in `interval.blood`.
- Polynomial derivative (`poly_deriv`) and exact polynomial arithmetic helpers (`poly_add`, `poly_mul`) in `poly.blood`.

### `v0.4.0` — Rational Formatting, Diagnostics & Extended Division
- Exact decimal enclosure formatting (e.g. `to_decimal_enclosure(digits)` rounding lower bound down and upper bound up) for human-readable certified reports without floats.
- Multi-interval extended division (Kahan division) returning a pair of intervals when `0` is strictly inside the divisor.
- Structured JSON / report serialization helper for `Claim` + `TargetVerdict` (zero deps).

### `v0.5.0` — Certified Root Finding & Transcendental Enclosures
- Interval bisection / interval-Newton root isolation for univariate rational polynomials.
- Rational Taylor/Padé enclosures for `exp`, `log`, `sqrt`, `sin`, `cos` with provable remainder bounds.

### `v1.0.0` — Stable Exact Arithmetic Crate
- Frozen public API contract aligned with Blood `1.0`.
- Exhaustive property/fuzz test suite verifying inclusion monotonicity across all operations.

Want to help? Pick an issue and follow [`JOIN.md`](../JOIN.md).
