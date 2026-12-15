# Roadmap — GregLint

Status: living document, not a promise of delivery dates.

## Next

- CI workflow with build, tests and SARIF upload (GitHub code scanning).
- NuGet package (`dotnet tool`) so `greglint` can be installed globally.
- Reproducible coverage report in CI.

## Later

- More shared rules with gregCore's hook editor (fingerprint-safe rules).
- Rule documentation generated from the rule registry.
- Baseline file support (`--baseline`) to suppress known findings.

## Done

- 1.0.0: IL rules GL001–GL007, file rules GL101–GL105, `--fix`, JSON output.
