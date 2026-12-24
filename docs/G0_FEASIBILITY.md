# G0 — Blood Feasibility Spike

**Status:** implementation started; CI has successfully locked four official Blood dependencies at the pinned 0.0.22 source commit; first test parse attempt exposed a string-interpolation escaping mistake in the authored rollback test  
**Toolchain target:** Blood 0.0.22  
**Source snapshot inspected:** official \`anomalyco/blood\` tag \`v0.0.22\`  
**Date:** 2026-12-24

## 1. Repository and CI baseline

- The repository was specification-only before this spike; no package manifest, lockfile, executable or tests existed.
- The latest prior Actions run was #2, commit \`d98220a\`. Its logs report \`blood 0.0.22 (#22a8a91f, store vintage #97d9c993)\`.
- The toolchain cache was a MISS on that run, the official installer installed Blood 0.0.22 and its matching \`std-store\`, and the cache was saved under \`blood-Linux-X64-v0.0.22-cache-v1\`.
- The analysis-store cache was a MISS and was not saved: \`.blood/store\` and \`.blood/store-main\` did not exist.
- The old workflow skipped \`blood test/check/lint/build\` because no Blood manifest existed. Its success was bootstrap-only, not a project test pass.
- Local checkout/compiler execution is not available in the current agent environment; the remote CI workflow is the executable verification environment.

## 2. Pinned upstream API findings

The following sources were inspected at the exact official tag \`v0.0.22\`, not inferred from the moving default branch:

- \`pkg/sql/README.md\`
- \`pkg/sql/sqlite/README.md\` and \`sqlite.blood\`
- \`pkg/sql/sqlite/package.blood\`
- \`pkg/bsqlite/README.md\`, \`package.blood\`, and \`database.blood\`
- \`pkg/jsonrpc/README.md\`, \`package.blood\`, \`server.blood\`, and upstream server tests
- \`docs/guide/packages.md\`

### SQLite and SQL

- \`sql.sqlite.Memory\` provides an isolated in-memory SQLite database and requires \`std.sys.Clock\`.
- \`sql.sqlite.Open(path, options)\` is the file-backed adapter over \`bsqlite\`; it configures WAL, \`synchronous=NORMAL\`, and foreign keys by default.
- The adapter provides \`sql.Db\` plus \`sql.sqlite.Sqlite\` methods for pragmas and WAL checkpoints.
- SQL parameters are bound through \`sql.exec/query/scalar\` argument arrays or \`sql"..."\` interpolation. The spike uses bound values rather than SQL interpolation of user strings.
- \`sql.tx_write\` commits on normal return and rolls back when its closure fails.
- The adapter owns and closes pooled connections at the end of the \`provide\` scope.
- For file-backed tests, \`std.r#test.TempDir\` and \`std.sys.SystemFs/SystemEnv\` are the documented test facilities.

### FTS5 and WAL constraints

The pinned \`bsqlite\` README documents FTS5 support for content-bearing tables, contentless tables with constrained options, and external-content tables. Supported tokenizers are the documented \`porter\` / \`unicode61\` subset; unsupported options include \`prefix=\`. The implementation must not assume full SQLite extension parity.

WAL documentation describes POSIX reader/writer behavior, \`-wal\` / \`-shm\` coordination and busy/locked failure cases. Long-lived read transactions can delay checkpoints and WAL reuse. On Windows, writer locking differs and remains exclusive until close. Bloodory's intended operational model remains one local instance and a single writer.

The SQL adapter defaults to \`synchronous=NORMAL\`, which its upstream documentation warns can lose recent commits on power failure. The spike explicitly switches the file-backed test database to \`FULL\`; production policy still requires a deliberate durability decision and fault/crash testing.

### JSON and JSON-RPC

- \`std.json.encode<T>\` and \`std.json.decode<T>\` are available for \`std.Json\` types.
- \`pkg/jsonrpc\` is a pure-Blood, transport-independent JSON-RPC 2.0 implementation.
- \`jsonrpc.Server<H>\` accepts a \`Handler\` implementation and handles JSON-RPC payloads through \`handle_str\` / \`handle_bytes\`.
- It does not provide MCP negotiation or stdio framing. Those remain Bloodory adapter responsibilities in G4.

## 3. Spike implementation

The initial executable and focused tests are under \`src/\`:

1. In-memory SQL: bound insert/read and a failing transaction expected to roll back.
2. FTS5: create, index, parameterized MATCH, delete, and rebuild.
3. File-backed SQL: write, verify WAL mode, set FULL synchronous, checkpoint, close scope, reopen with a reader pool, and verify persisted content.
4. JSON: derive-based encode/decode round-trip.
5. JSON-RPC: minimal \`ping\` handler and method-not-found negative case.

## 4. CI attempts and corrections

Run #3 (`8fe2201`) restored the compiler cache successfully and verified Blood 0.0.22 with its matching standard library. `blood pkg lock` then stopped before tests with an explicit authority error: the transitive `bsqlite` dependency via `sql.sqlite` requires `.Clock`, `.Fs`, `.Stdio`, and transitive `sql` requires `.Clock`. The compiler supplied the exact narrow grants. These grants have been added to the package manifest; no capability checks were disabled. No Blood test/check/lint/build ran in that attempt.

Run #4 (`5ed2279`) verified the transitive grants and completed `blood pkg lock` (`pkg: 4 verified dependencies`). The generated `package.lock` pins `bsqlite`, `jsonrpc`, `sql`, and `sql.sqlite` to the official source commit `0d07ddcf89721ce27cff19f8a346029fc0f28937`. `blood test` then stopped at Blood parser validation: `\# G0 — Blood Feasibility Spike

**Status:** implementation started; CI has successfully locked four official Blood dependencies at the pinned 0.0.22 source commit; first test parse attempt exposed a string-interpolation escaping mistake in the authored rollback test  
**Toolchain target:** Blood 0.0.22  
**Source snapshot inspected:** official \`anomalyco/blood\` tag \`v0.0.22\`  
**Date:** 2026-12-24

## 1. Repository and CI baseline

- The repository was specification-only before this spike; no package manifest, lockfile, executable or tests existed.
- The latest prior Actions run was #2, commit \`d98220a\`. Its logs report \`blood 0.0.22 (#22a8a91f, store vintage #97d9c993)\`.
- The toolchain cache was a MISS on that run, the official installer installed Blood 0.0.22 and its matching \`std-store\`, and the cache was saved under \`blood-Linux-X64-v0.0.22-cache-v1\`.
- The analysis-store cache was a MISS and was not saved: \`.blood/store\` and \`.blood/store-main\` did not exist.
- The old workflow skipped \`blood test/check/lint/build\` because no Blood manifest existed. Its success was bootstrap-only, not a project test pass.
- Local checkout/compiler execution is not available in the current agent environment; the remote CI workflow is the executable verification environment.

## 2. Pinned upstream API findings

The following sources were inspected at the exact official tag \`v0.0.22\`, not inferred from the moving default branch:

- \`pkg/sql/README.md\`
- \`pkg/sql/sqlite/README.md\` and \`sqlite.blood\`
- \`pkg/sql/sqlite/package.blood\`
- \`pkg/bsqlite/README.md\`, \`package.blood\`, and \`database.blood\`
- \`pkg/jsonrpc/README.md\`, \`package.blood\`, \`server.blood\`, and upstream server tests
- \`docs/guide/packages.md\`

### SQLite and SQL

- \`sql.sqlite.Memory\` provides an isolated in-memory SQLite database and requires \`std.sys.Clock\`.
- \`sql.sqlite.Open(path, options)\` is the file-backed adapter over \`bsqlite\`; it configures WAL, \`synchronous=NORMAL\`, and foreign keys by default.
- The adapter provides \`sql.Db\` plus \`sql.sqlite.Sqlite\` methods for pragmas and WAL checkpoints.
- SQL parameters are bound through \`sql.exec/query/scalar\` argument arrays or \`sql"..."\` interpolation. The spike uses bound values rather than SQL interpolation of user strings.
- \`sql.tx_write\` commits on normal return and rolls back when its closure fails.
- The adapter owns and closes pooled connections at the end of the \`provide\` scope.
- For file-backed tests, \`std.r#test.TempDir\` and \`std.sys.SystemFs/SystemEnv\` are the documented test facilities.

### FTS5 and WAL constraints

The pinned \`bsqlite\` README documents FTS5 support for content-bearing tables, contentless tables with constrained options, and external-content tables. Supported tokenizers are the documented \`porter\` / \`unicode61\` subset; unsupported options include \`prefix=\`. The implementation must not assume full SQLite extension parity.

WAL documentation describes POSIX reader/writer behavior, \`-wal\` / \`-shm\` coordination and busy/locked failure cases. Long-lived read transactions can delay checkpoints and WAL reuse. On Windows, writer locking differs and remains exclusive until close. Bloodory's intended operational model remains one local instance and a single writer.

The SQL adapter defaults to \`synchronous=NORMAL\`, which its upstream documentation warns can lose recent commits on power failure. The spike explicitly switches the file-backed test database to \`FULL\`; production policy still requires a deliberate durability decision and fault/crash testing.

### JSON and JSON-RPC

- \`std.json.encode<T>\` and \`std.json.decode<T>\` are available for \`std.Json\` types.
- \`pkg/jsonrpc\` is a pure-Blood, transport-independent JSON-RPC 2.0 implementation.
- \`jsonrpc.Server<H>\` accepts a \`Handler\` implementation and handles JSON-RPC payloads through \`handle_str\` / \`handle_bytes\`.
- It does not provide MCP negotiation or stdio framing. Those remain Bloodory adapter responsibilities in G4.

## 3. Spike implementation

The initial executable and focused tests are under \`src/\`:

1. In-memory SQL: bound insert/read and a failing transaction expected to roll back.
2. FTS5: create, index, parameterized MATCH, delete, and rebuild.
3. File-backed SQL: write, verify WAL mode, set FULL synchronous, checkpoint, close scope, reopen with a reader pool, and verify persisted content.
4. JSON: derive-based encode/decode round-trip.
5. JSON-RPC: minimal \`ping\` handler and method-not-found negative case.

## 4. CI attempts and corrections

Run #3 (`8fe2201`) restored the compiler cache successfully and verified Blood 0.0.22 with its matching standard library. `blood pkg lock` then stopped before tests with an explicit authority error: the transitive `bsqlite` dependency via `sql.sqlite` requires `.Clock`, `.Fs`, `.Stdio`, and transitive `sql` requires `.Clock`. The compiler supplied the exact narrow grants. These grants have been added to the package manifest; no capability checks were disabled. No Blood test/check/lint/build ran in that attempt.

 is not a string escape; Blood interpolation must use literal `${...}` in the SQL string. The test source is corrected and the generated lockfile is now committed. Tests/check/lint/build still have not run.

## 5. Verification ledger

This table must be updated from actual CI results; source inspection is not runtime proof.

| Requirement | Status before CI |
|---|---|
| Minimal package manifest and 0.0.22 pin | Implemented; compiler validation pending |
| Minimal executable | Implemented; build pending |
| In-memory SQLite open/close | Test authored; execution pending |
| File-backed close/reopen persistence | Test authored; execution pending |
| Parameterized CRUD | Run #5 PASS for insert/read; update/delete now added; rerun pending |
| Transaction rollback | Test authored; execution pending |
| FTS5 create/index/query/delete/rebuild | Run #5: direct virtual-table DELETE unsupported; Run #6: external-content pattern added; native `rebuild` is explicitly unsupported by upstream; app-level transactional recreate/repopulate test authored |
| WAL mode and checkpoint | Test authored; execution pending |
| Concurrent reader/writer stress behavior | Not yet demonstrated by the spike; upstream semantics inspected |
| JSON encode/decode | Test authored; execution pending |
| JSON-RPC handler | Test authored; execution pending |
| \`blood test\`, \`blood check\`, \`blood lint\`, binary build | Pending CI |
| Dependency lockfile | Generated by Blood 0.0.22; exact commit and hashes committed in `package.lock` |

## 6. Reproduction

On Linux x86-64 with Clang 16+:

\`\`\`sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh -o /tmp/blood-install.sh
sh /tmp/blood-install.sh --version 0.0.22
export PATH="$HOME/.blood/bin:$PATH"
blood --version
blood pkg lock
blood test
blood check
blood lint
blood build bloodory.main -o /tmp/bloodory-g0
\`\`\`

The compiler binary and matching \`std-store\` must remain from the same official release. The package lockfile produced by \`blood pkg lock\` is required for reproducible dependency resolution and must be committed after CI confirms its exact contents.

## 7. Known limitations / next experiments

- Concurrent read/write stress and lock-contention behavior are not yet proven by Bloodory-owned tests.
- Crash/process-kill recovery and actual power-loss durability are not proven by a normal close/reopen test.
- FTS5 behavior is limited to the exact documented subset; unsupported tokenizers/options must be tested before selecting schema features.
- The adapter's default \`synchronous=NORMAL\` is not accepted as a durability decision.
- Blood is pre-alpha. Its cryptography and TLS are not production security boundaries.
- G0 remains open until all runtime checks pass and limitations are recorded with actual outcomes.
