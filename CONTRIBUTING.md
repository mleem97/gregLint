# Contributing — GregLint

Repo: [github.com/mleem97/gregLint](https://github.com/mleem97/gregLint) · License: Apache-2.0 · Code of Conduct: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Workflow

1. Briefly describe the issue or idea (what/why).
2. Branch off current `dev` or `main`: `feat/<shortname>`, `fix/<shortname>`, `docs/<shortname>`.
3. Small, reviewable commits (Conventional Commits).
4. Before the PR: build + test and update docs and `CHANGELOG.md` (Unreleased).

```bash
dotnet build GregLint/GregLint.csproj -c Release
dotnet test GregLint.Tests/GregLint.Tests.csproj -c Release
```

## Rules

- No secrets, no binaries unless necessary (then via Releases, not into the repo).
- Do not commit generated artifacts (`bin/`, `obj/`, `dist/`, `node_modules/` …).
- Do NOT report security topics as issues; use [SECURITY.md](SECURITY.md).
- New lint rules need a rule ID (`GLxxx`), documentation and a test that fails without the rule.
- Keep the analyzer deterministic and offline: no network, no assembly loading.
