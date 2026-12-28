# enclosure

Pure-Blood exact rational interval arithmetic, polynomial enclosure evaluation, strict rational parsing, and certified claim verification.

Built on Blood's official `rational` package with zero capabilities (`caps: []`), zero `grants`, zero `unsafe`, and zero FFI.

> Independent project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/blood-enclosure@v0.1.0 --name enclosure
blood pkg lock
```

Requires no capabilities (`caps: []`) and no transitive capability `grants`.

## Quickstart

```blood
namespace demo

pub fn check_quadratic() -> enclosure.TargetVerdict fails {
    enclosure.ParseError,
    enclosure.InvalidInterval,
} {
    // Parse exact rational coefficients for P(x) = -0.25 - x + x^2 (ascending degree).
    let c0 = enclosure.parse_rational("-0.25")?
    let c1 = enclosure.parse_rational("-1")?
    let c2 = enclosure.parse_rational("1")?
    let coeffs = [c0, c1, c2]

    // Evaluate over [0.49, 0.51] and tighten with bisection.
    let domain = enclosure.Interval.parse("0.49", "0.51")?
    let (left, right) = domain.bisect()
    let got = enclosure.eval_poly(coeffs, left).hull(enclosure.eval_poly(coeffs, right))

    // Verify exact rational containment and check against a known value.
    let claim = enclosure.Claim.parse("-0.55", "-0.45")?
    let known = enclosure.Target.known(
        enclosure.Interval.point(enclosure.parse_rational("-0.5")?),
    )
    enclosure.verify_claim(claim, got, known)
}

test "certify polynomial enclosure" {
    let verdict = check_quadratic() catch {
        enclosure.ParseError { .. } => { assert false; return },
        enclosure.InvalidInterval { .. } => { assert false; return },
    }
    assert verdict.is_established()
}
```

## API Overview

### Intervals (`interval.blood`)
- `Interval`: closed, non-empty exact rational interval `[lo, hi]` with `lo <= hi` enforced by construction (private fields, `lo()` / `hi()` accessors).
- Constructors: `Interval.point`, `Interval.make` (`fails { InvalidInterval }`), `Interval.parse` (`fails { ParseError, InvalidInterval }`), `Interval.from_i64`, `Interval.from_ratio`, `Interval.zero`, `Interval.one`.
- Arithmetic: `add`, `sub`, `neg`, `mul`, `inv` (`fails { std.DivByZero }` when `0` is in the interval), `div` (`fails { std.DivByZero }`), `abs`, `pow_u64` (exact image `{ t^n : t in x }`, avoiding dependency overestimation on even powers).
- Set & geometry: `hull`, `intersect` (`Option<Interval>`), `contains`, `contains_zero`, `is_point`, `subset_of`, `overlaps`, `width`, `midpoint`, `bisect`, `to_str` (`[lo, hi]`).

### Polynomial Evaluation (`poly.blood`)
- `eval_poly_point(coeffs: [rational.Rational], x: rational.Rational) -> rational.Rational`
- `eval_poly(coeffs: [rational.Rational], x: Interval) -> Interval`
- Both use Horner's method with ascending-degree coefficients (`coeffs[i]` multiplies `x^i`; empty slice evaluates to `0`).

### Exact Rational Parser (`parse.blood`)
- `parse_rational(s: str) -> rational.Rational fails { ParseError }`
- Accepts signed integers (`"-42"`), exact fractions (`"22/7"`, `"-3/4"`), signed decimals (`"-0.399"`, `".5"`, `"5."`), and scientific notation (`"1e-6"`, `"-2.5E+3"`).
- Rejects whitespace, underscores, float suffixes, `NaN`/`Inf`, zero denominators (`ParseError.Kind.ZeroDenominator`), inputs longer than `MAX_INPUT_LEN` (`4096` bytes), and written or effective decimal exponents outside `[-1000, 1000]` (`ParseError.Kind.ExponentOutOfRange`).

### Certified Claim Verification (`claim.blood`)
- `Claim`: validated interval claim (`Claim.from_interval`, `Claim.make`, `Claim.parse`, `lo`, `hi`, `enclosure`, `contains_interval`).
- `Target`: explicit enum for reference checks:
  - `Target.Known { bounds }` (`Target.known`): rigorous known value or interval; disjointness returns `ContradictsKnown`.
  - `Target.Estimate { bounds }` (`Target.estimate`): numerical/non-rigorous estimate; disjointness returns `OutsideEstimate`.
  - `Target.BeatLower { bound }` (`Target.beat_lower`): requires `got.lo() > bound`, otherwise `NeedsReview`.
  - `Target.BeatUpper { bound }` (`Target.beat_upper`): requires `got.hi() < bound`, otherwise `NeedsReview`.
  - `Target.Inside { bounds }` (`Target.inside`): requires `got.subset_of(bounds)`, otherwise `NeedsReview`.
- `TargetVerdict`: `Established`, `ContradictsKnown`, `OutsideEstimate`, `NeedsReview`, `NotContained` (plus `is_established()`).
- `check_target(got, target)` and `verify_claim(claim, got, target)` (checks exact rational containment `claim.lo <= got.lo && got.hi <= claim.hi` first; returns `NotContained` if containment fails).

## Limits

- **No floating-point rounding:** all arithmetic is exact over `rational.Rational`. Deep iterative chains (for example, un-simplified high-degree recurrences) can grow rational numerator/denominator bit-lengths; simplify or bisect intervals where needed.
- **Exponent and input limits:** `parse_rational` caps inputs at `MAX_INPUT_LEN = 4096` bytes and decimal exponents (both written and shifted effective exponents for non-zero values) at `MAX_EXPONENT = 1000` (`[-1000, 1000]`).
- **Horner dependency:** `eval_poly` uses Horner's method, which always produces a sound enclosure but may overestimate range width on wide intervals; subdivide with `bisect()` and combine with `hull()` to tighten bounds.
- **Zero-containing division:** `inv` and `div` fail with `std.DivByZero` when the divisor contains `0` (extended multi-interval division is not modeled).
- **Pre-alpha toolchain:** tested with Blood `0.0.23`; Blood itself is pre-alpha and syntax or stdlib APIs may evolve before `1.0`.

## Capabilities & Safety

- Package capabilities: `caps: []`
- Transitive grants required: none (`rational` is pure)
- `unsafe`: none
- FFI: none

## Development Notes

Written with AI assistance (Antigravity / Gemini) and verified empirically with `blood check`, `blood test --release`, and `blood lint`.

## License

MIT — see [LICENSE](LICENSE).
