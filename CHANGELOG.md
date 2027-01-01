# Changelog

All notable changes to `pinch` are documented in this file.

## [0.2.0] - 2026

### Added
- Exact rational interval arithmetic (`interval.blood`) with private fields enforcing `lo <= hi` by construction.
- Exact-image `pow_u64` avoiding dependency overestimation on even powers.
- Horner polynomial point and interval evaluation (`poly.blood`).
- Strict exact rational parser (`parse.blood`) supporting integers, fractions, decimals, and scientific notation within `MAX_INPUT_LEN = 4096` and `MAX_EXPONENT = 1000`.
- Certified claim verification (`claim.blood`) with explicit `Target` and `TargetVerdict` enums.
- Soundness test suite (`pinch_tests.blood`), CI workflow, `JOIN.md`, `docs/ROADMAP.md`, and `llms.txt`.

### Security & Safety
- Verified `caps: []`, zero transitive `grants`, zero `unsafe`, zero FFI.

## [0.1.0] - 2026

### Added
- Initial release of pure-Blood rational interval arithmetic.
