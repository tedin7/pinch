# Security Policy

## Reporting a Vulnerability

Please do not open a public issue for security vulnerabilities. Report them privately via GitHub Security Advisories at:

https://github.com/tedin7/pinch/security/advisories/new

Include a minimal reproduction (input string, interval bounds, or polynomial coefficients) and the Blood toolchain version.

## Scope & Safety Model

- `pinch` requires zero capabilities (`caps: []`), zero transitive `grants`, zero `unsafe`, and zero FFI.
- Input parsing enforces `MAX_INPUT_LEN = 4096` bytes and `MAX_EXPONENT = 1000` (`[-1000, 1000]`) to bound exponent expansion.
- Reports of soundness bugs (where a true polynomial value falls outside `eval_poly` or `verify_claim` returns `Established` on an invalid enclosure), parser panics, or integer/exponent DoS are highest priority.
- Note: Blood is pre-alpha (`0.0.28`).
