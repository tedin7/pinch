<p align="center">
  <a href="https://tedin7.github.io/pinch/">
    <img src="site/headline.png" alt="pinch — Exact rational interval arithmetic for Blood" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/pinch/">Live Demo</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="skills/pinch/SKILL.md">Agent Skill</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/pinch/actions/workflows/ci.yml"><img src="https://github.com/tedin7/pinch/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/pinch/"><img src="https://bloodpkg.org/badge/tedin7/pinch.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/pinch/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="pinch live demo preview">
    </picture>
  </a>
</p>

Pinch real numbers tight between exact rationals: pure-Blood exact rational interval arithmetic, polynomial enclosure evaluation, strict rational parsing, and certified claim verification.

Built on Blood's official `rational` package with zero capabilities (`caps: []`), zero `grants`, zero `unsafe`, and zero FFI.

> Independent project, not part of Blood.

## Install

```sh
blood pkg add https://github.com/tedin7/pinch.git --tag v0.2.0 --name pinch
blood pkg lock
```

Use with a coding agent:

```sh
npx skills add tedin7/pinch
```

## Quickstart

```blood
namespace demo

pub fn check_quadratic() -> pinch.TargetVerdict fails {
    pinch.ParseError,
    pinch.InvalidInterval,
} {
    // Parse exact rational coefficients for P(x) = -0.25 - x + x^2 (ascending degree).
    let c0 = pinch.parse_rational("-0.25")?
    let c1 = pinch.parse_rational("-1")?
    let c2 = pinch.parse_rational("1")?
    let coeffs = [c0, c1, c2]

    // Evaluate over [0.49, 0.51] and tighten with bisection.
    let domain = pinch.Interval.parse("0.49", "0.51")?
    let (left, right) = domain.bisect()
    let got = pinch.eval_poly(coeffs, left).hull(pinch.eval_poly(coeffs, right))

    // Verify exact rational containment and check against a known value.
    let claim = pinch.Claim.parse("-0.55", "-0.45")?
    let known = pinch.Target.known(
        pinch.Interval.point(pinch.parse_rational("-0.5")?),
    )
    pinch.verify_claim(claim, got, known)
}
```

## You need | You write

| You need | You write |
| --- | --- |
| Exact rational from text | `let q = pinch.parse_rational("22/7")?` |
| Closed interval `[lo, hi]` | `let x = pinch.Interval.parse("0.49", "0.51")?` |
| Tighten Horner overestimation | `let (l, r) = x.bisect(); let y = pinch.eval_poly(c, l).hull(pinch.eval_poly(c, r))` |
| Exact-image integer power | `let sq = x.pow_u64(2)` |
| Guard against zero division | `let q = a.div(b)?` *(fails `std.DivByZero` if `0 ∈ b`)* |
| Certify claim vs known bound | `pinch.verify_claim(claim, got, pinch.Target.known(ref))` |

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

- **No floating-point rounding:** all arithmetic is exact over `rational.Rational`. Deep iterative chains can grow rational numerator/denominator bit-lengths; simplify or bisect intervals where needed.
- **Exponent and input limits:** `parse_rational` caps inputs at `MAX_INPUT_LEN = 4096` bytes and decimal exponents (both written and shifted effective exponents for non-zero values) at `MAX_EXPONENT = 1000` (`[-1000, 1000]`).
- **Horner dependency:** `eval_poly` always produces a sound enclosure but may overestimate width on wide intervals; subdivide with `bisect()` and combine with `hull()`.
- **Zero-containing division:** `inv` and `div` fail with `std.DivByZero` when the divisor contains `0` (extended multi-interval division is not modeled).
- **Pre-alpha toolchain:** tested with Blood `0.0.28`.

## Help build it

Paste this into your coding agent to pick up an [open issue](https://github.com/tedin7/pinch/issues):

```text
Clone https://github.com/tedin7/pinch, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick one open issue, implement it with exact rational tests (zero caps, zero unsafe, zero floats), verify with `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test --release`, and open a focused PR.
```

## Capabilities & Safety

- Package capabilities: `caps: []` · Transitive grants: none · `unsafe`: none · FFI: none.
- See [SECURITY.md](SECURITY.md) for vulnerability reporting and [CHANGELOG.md](CHANGELOG.md) for release notes.

## Development Notes

Written with AI assistance (Antigravity / Gemini) and verified empirically with `blood check`, `blood test --release`, and `blood lint`.

## License

MIT — see [LICENSE](LICENSE).
