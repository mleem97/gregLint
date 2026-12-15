# Security Policy — GregLint

## Reporting

Please do **not** report vulnerabilities as public issues. Report them privately via
[GitHub’s private vulnerability report form](https://github.com/mleem97/gregLint/security/advisories/new).
Include the following details:

- affected version (`VERSION` / commit),
- steps to reproduce,
- possible impact.

Response target: confirmation within 72 hours. Details are published only after a fix
(coordinated disclosure).

## Supported Versions

| Version | Support |
|---|---|
| Latest release (`VERSION`) | ✅ |
| Older | ❌ (best-effort only) |

GregLint is an offline analyzer: it reads assemblies with Mono.Cecil and never loads or
executes the analyzed code. Reports about path handling, malformed input files and
denial of service through crafted assemblies are in scope.
