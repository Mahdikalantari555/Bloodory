# G0 — Blood Feasibility Spike

**Status: COMPLETE for the G0 acceptance scope**  
**Toolchain:** Blood 0.0.22  
**Compiler build:** `#22a8a91f`  
**Matching std-store vintage:** `#97d9c993`  
**Upstream package source:** official `anomalyco/blood` tag `v0.0.22`  
**Verified CI run:** [Run #10](https://github.com/Mahdikalantari555/Bloodory-/actions/runs/51543891157)  
**Date:** 2026-12-24

## 1. Baseline and onboarding

The repository was specification-first before G0: no Blood package manifest, lockfile, executable or runtime tests existed.

The prior bootstrap-only CI run (#2, commit `d98220a`) reported Blood 0.0.22 and matching std-store. Its toolchain cache was a MISS and then saved. Project analysis caches did not exist, and the old workflow skipped all project commands.

The current implementation uses the same pinned compiler and standard-library store. The CI workflow verifies both before running project commands. The installer itself is pinned to the `v0.0.22` tag, and dependency sources are pinned by `package.lock`.

Local container checkout/compiler execution was unavailable in this agent environment. All executable validation below was performed by the repository's GitHub Actions workflow on Linux x86-64 with Clang 21.1.8.

## 2. Pinned upstream API findings

The following sources were inspected at the exact `v0.0.22` tag:

- `pkg/sql/README.md`
- `pkg/sql/sqlite/README.md`, `sqlite.blood`, and `package.blood`
- `pkg/bsqlite/README.md`, `package.blood`, and `database.blood`
- `pkg/jsonrpc/README.md`, `package.blood`, `server.blood`, and upstream tests
- `docs/guide/packages.md`
- The pinned bsqlite FTS5 and SQL/SQLite integration tests

### SQLite and SQL

- `sql.sqlite.Memory` provides an isolated in-memory SQLite database and requires `std.sys.Clock`.
- `sql.sqlite.Open(path, options)` is the file-backed adapter over `bsqlite`.
- The file-backed adapter configures WAL, `synchronous=NORMAL`, and foreign keys by default.
- `sql.Db` exposes parameterized `exec`, `query`, and `scalar` operations; `sql.tx_write` commits on normal return and rolls back when its closure fails.
- `sql.sqlite.Sqlite` exposes SQLite pragmas and WAL checkpoint operations.
- Adapter-owned pooled connections are closed when the provider scope exits.
- File tests use `std.r#test.TempDir`, `std.sys.SystemFs`, and `std.sys.SystemEnv`.

### FTS5 constraints

The pinned bsqlite implementation supports content-bearing, contentless (with constrained options), and external-content FTS5 tables. Its documented tokenizer subset is `porter` / `unicode61`; unsupported options include `prefix=`.

Two important implementation limitations were verified:

1. Direct DELETE against an FTS5 virtual table is unsupported. Use an authoritative content table and external-content FTS5 triggers for insert/delete.
2. The native FTS5 `rebuild` control command is explicitly rejected as unsupported.

Bloodory tests a narrow fallback: inside a SQL transaction, drop and recreate the external-content FTS table, then repopulate it from the authoritative content table. The test verifies that deleted terms remain absent and retained terms are searchable after reindexing.

### WAL and concurrency

The adapter defaults to WAL and `synchronous=NORMAL`. Upstream documentation warns that NORMAL may lose recent commits on power failure. The file-backed test explicitly sets `synchronous=FULL`, verifies the pragma, checkpoints WAL, closes the provider scope and reopens the database.

A separate task-based test holds a writer transaction with an uncommitted insert while two concurrent readers query through the WAL reader pool. Both readers must see the previous committed snapshot, not the uncommitted row. After the writer commits, the row becomes visible.

This concurrency test runs on POSIX. The test skips the concurrent-reader assertion on Windows because the pinned upstream implementation has different writer-locking behavior there. It does not claim to validate Windows concurrency.

### JSON and JSON-RPC

- `std.json.encode<T>` and `std.json.decode<T>` support derive-based JSON round-trips.
- `pkg/jsonrpc` is a transport-independent JSON-RPC 2.0 implementation.
- `jsonrpc.Server<H>` dispatches through a Blood `Handler` implementation and handles payloads with `handle_str` / `handle_bytes`.
- MCP negotiation and stdio framing are not provided by this package; they remain Bloodory adapter work for G4.

## 3. Implemented spike

- `package.blood`: package manifest, compiler pin, capabilities, dependencies and narrow transitive grants.
- `package.lock`: four dependency hashes pinned to the official Blood source commit.
- `src/main.blood`: minimal executable entry point.
- `src/g0_tests.blood`: four focused tests covering:
  1. In-memory parameterized CRUD and transaction rollback.
  2. FTS5 external-content create/index/query/delete, native rebuild negative case, and transactional rebuild fallback.
  3. File-backed persistence, WAL mode/checkpoint, FULL synchronous mode, concurrent WAL readers during an in-flight write, and reopen behavior.
  4. JSON round-trip and JSON-RPC success/error dispatch.
- `.github/workflows/blood-ci.yml`: pinned compiler setup, matching std-store verification, toolchain/project caches, package lock verification, tests/check/lint/build and failure-path diagnostic artifacts.

## 4. Final CI evidence

Run #10 (commit `ddfb54b`) completed successfully.

| Check | Result |
|---|---|
| Compiler | PASS — Blood 0.0.22, build `#22a8a91f` |
| Matching std-store | PASS — vintage `#97d9c993` |
| `blood pkg lock` | PASS — 4 verified dependencies |
| `blood test` | PASS — 4 passed, 0 failed; 3 executed, 1 reused from test cache |
| `blood check` | PASS |
| `blood lint` | PASS — upstream bsqlite emitted advisory diagnostics only; no project warnings/errors |
| `blood build bloodory.main` | PASS |
| Binary artifact | Uploaded with CI diagnostics |
| Toolchain cache | HIT — `blood-Linux-X64-v0.0.22-cache-v1`; installer skipped |
| Project analysis cache | Restored via versioned restore-key; updated cache saved under the current package/source hash |
| Diagnostics | Uploaded even on failed runs |

The project analysis cache is substantive: CI restored a 224 MB cache, and the latest run reported one test result reused from cache. The workflow now uses separate `actions/cache/restore@v4` and `actions/cache/save@v4` steps so analysis data can be saved on failure without the deprecated `save-always` input.

## 5. Reproduction

On Linux x86-64 with Clang 16+:

```sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/v0.0.22/tools/install/install.sh -o /tmp/blood-install.sh
sh /tmp/blood-install.sh --version 0.0.22
export PATH="$HOME/.blood/bin:$PATH"
blood --version
blood pkg lock
blood test
blood check
blood lint
blood build bloodory.main -o /tmp/bloodory-g0
```

The compiler binary and matching std-store must come from the same official release. Do not upgrade Blood independently of its std-store. Do not update dependency pins without a documented compatibility reason and fresh G0 validation.

## 6. Limitations and deferred validation

- Native FTS5 `rebuild` is unavailable; Bloodory uses the tested transactional recreate/repopulate fallback.
- The FTS5 tokenizer/options surface is a documented subset, not full SQLite FTS5 parity.
- WAL reader/writer snapshot behavior is verified on POSIX only. Windows behavior is not covered by this test.
- Writer/writer contention stress, long-lived-reader checkpoint starvation, process-kill recovery, power-loss durability and crash-reopen behavior are not proven by this spike.
- Process-kill and crash-recovery tests are deferred to G5 fault injection and crash/reopen validation; G0's acceptance scope is close/reopen persistence plus transaction/WAL semantics.
- The adapter's default `synchronous=NORMAL` is not accepted as Bloodory's final durability policy. The spike verifies explicit FULL mode, not physical power-loss survival.
- No performance or reliability benchmark claim is made.
- Blood is pre-alpha. Its cryptography and TLS are not production security boundaries.

## 7. G0 exit decision

**PASS.** The pinned Blood 0.0.22 package builds, all four automated feasibility tests pass, SQL transaction rollback and FTS5 lifecycle behavior are demonstrated, file-backed data survives close/reopen, WAL reader/writer snapshot behavior is demonstrated on POSIX, JSON and JSON-RPC work, dependency pins are committed, and the CI setup is reproducible with working caches.

Proceed to G1 only under the existing product, architecture, data-model and API specifications. Do not expand this spike into memory-engine implementation without following those documents.
