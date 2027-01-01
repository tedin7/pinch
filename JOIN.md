# Join `pinch` (for Humans & Coding Agents)

`pinch` is a **pure-Blood exact rational interval arithmetic, polynomial enclosure, and certified claim verification library** (`caps: []`, zero `unsafe`, zero FFI, built on Blood's official `rational` package, Blood `0.0.28`).

## Pick a Task

Open issues are small, mathematically well-defined, and verified with exact rational unit tests:

- Check open issues: `gh issue list -R tedin7/pinch`
- Labels: [`good first issue`](https://github.com/tedin7/pinch/labels/good%20first%20issue) and [`help wanted`](https://github.com/tedin7/pinch/labels/help%20wanted)
- Bigger picture: [`docs/ROADMAP.md`](docs/ROADMAP.md)

## Quick Prompt for a Coding Agent

Paste this into your coding agent (Claude Code, Codex, Antigravity, Cursor, OpenCode) inside a fresh clone or fork of `tedin7/pinch`:

```text
You are contributing to tedin7/pinch (pure-Blood exact rational interval arithmetic).
Read README.md, CONTRIBUTING.md, docs/ROADMAP.md, AGENTS.md, and package.blood first.

Hard constraints:
- Keep `caps: []`, zero `unsafe`, zero FFI, and only the official `rational` dep.
- Preserve soundness: every interval operation must return an exact enclosure of the true mathematical image (never use floating-point rounding).
- Enforce `lo <= hi` via private `Interval` fields and smart constructors.

Task:
1. Pick open issue #<NUMBER> from https://github.com/tedin7/pinch/issues/<NUMBER>.
2. Create a focused branch (`feat/<short-name>` or `fix/<short-name>`).
3. Implement the minimal change and add soundness/monotonicity unit tests in `pinch_tests.blood`.
4. Verify locally:
   blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
   (Use `blood test --dev` while iterating, then run all 3 commands above once before pushing.)
5. Open a concise PR linking `Closes #<NUMBER>` and summarizing your test results.
```

## Fast Local Loop

```sh
git clone https://github.com/tedin7/pinch.git
cd pinch
blood --version                  # expect 0.0.28
blood pkg fetch
blood check --all-errors
blood test --dev                 # fast inner loop
blood lint                       # must report 0 lint findings
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Before Opening a PR

- `package.blood` stays `caps: []` with only `rational` as a dependency.
- New operations include inclusion-monotonicity / pointwise-soundness tests in `pinch_tests.blood`.
- `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` exits `0`.
- See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the module map and conventions.
