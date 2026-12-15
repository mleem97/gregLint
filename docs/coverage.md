# Coverage methodology — GregLint.Tests

The 66 tests cover the GregLint production module. Coverlet reports 100%
of instrumented lines, branches and methods without source exclusions.
The test assembly, dependencies, VS Code extension and game runtime are
outside this measurement.

| .NET 8 on Linux | Lines | Branches |
|---|---:|---:|
| Debug | 748/748 | 372/372 |
| Release | 586/586 | 365/365 |

Compiler optimizations change the number of instrumented points.

## How to measure

Run these commands from the repository root with the .NET SDK installed.

```bash
for config in Debug Release; do
  dotnet test GregLint.Tests -c "$config" -p:CollectCoverage=true \
    -p:CoverletOutputFormat=cobertura -p:CoverletOutput=coverage/$config \
    -p:Threshold=100 || exit 1
done
```

Reports are written to `GregLint.Tests/coverage/`. Run configurations
sequentially so instrumentation never races on the same binaries.

## How the tests stay offline

Fixtures are built in-memory with the Mono.Cecil API
(`GregLint.Tests/Fixtures.cs`): types, attributes, method bodies
(including hand-emitted IL for calls, strings, and pathological
metadata), then either analyzed directly (rule unit tests) or written
to temp `.dll` files (engine/CLI tests in temp dirs). No compilation
step, no game assemblies, no network.

Edge I/O is tested for real: exclusive file locks (unreadable
`mod.json`), read-only directories (failed auto-fix), `chmod 000`
subtrees (enumeration guards), NUL-byte manifest entries, symlink
loops, garbage `.dll` files, truncated assemblies.

The CLI error tests supply a path containing a NUL and a custom rule whose
ID getter throws. Metadata tests exercise unrelated and unreadable attributes,
missing references and standalone netmodules. Coverage describes these
fixtures and does not establish compatibility with every game build.
