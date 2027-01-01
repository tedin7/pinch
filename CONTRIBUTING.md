# Contributing to pinch

Thanks for contributing to `pinch`!

## Core Design Constraints

- **`caps: []`, zero `grants`, zero `unsafe`, zero FFI.**
- Only depend on Blood's official `rational` package.
- **Exactness and soundness first:** every interval operation must return a sound rational enclosure containing the true mathematical image (no floating-point approximations).
- **Enforce invariants by construction:** `Interval` keeps `lo <= hi` private; never expose unvalidated mutators.

## Toolchain Setup

Install **Blood `0.0.28`** and run:

```sh
blood --version
blood pkg fetch
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

All 3 verification commands run in GitHub Actions CI on every pull request and must pass with zero lint findings.

## Repository Layout

| File | Responsibility |
|---|---|
| `package.blood` | Manifest (`caps: []`, dep: `rational`) |
| `lib.blood` | Public error types (`InvalidInterval`, `ParseError`, `ParseError.Kind`) |
| `interval.blood` | `Interval` type, exact arithmetic, set operations, `bisect` |
| `poly.blood` | Horner point & interval polynomial evaluation |
| `parse.blood` | Strict exact rational string parser |
| `claim.blood` | `Claim`, `Target`, `TargetVerdict`, `check_target`, `verify_claim` |
| `pinch_tests.blood` | Unit, soundness, and monotonicity tests |

## Pull Request Guidelines

1. Keep PRs focused and atomic (one operation, helper, or bugfix per PR).
2. Add soundness and inclusion-monotonicity tests in `pinch_tests.blood`.
3. Run `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` before pushing.
