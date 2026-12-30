# Bloodory Roadmap and Verification Plan

**Status:** MVP plan — Blood `0.0.25`, G0/G1 complete; G2/G3/G4 vertical slice implemented on `feat/shared-memory-mvp` (2026-12-28)
**Date:** 2026-12-30

> **2026-12-28 update:** Upgraded toolchain pin from `0.0.22` to `0.0.25` (11 locked dependencies including `mcp`, `mcp.stdio`, `http`). Added schema v2 (`relations`, `idempotency_keys`, `audit_events` delete trigger, external-content `memories_fts`), `init_storage()`, admin/list/revoke helpers, expiry enforcement, bulk export, `forget_memory`, `create_relation`/`list_relations`, offline `backup_database`, hybrid-v2 `recall` (Unicode/Persian + IDF ranking across all authorized rows), unified CLI, loopback-only HTTP daemon (`/v1/*` on `127.0.0.1`), and MCP stdio adapter (`pkg/mcp` + `mcp.stdio`). Conflict cases, consolidation preview/apply, online daemon backup/restore, `import_scope` deduplication, and G5 hardening remain open.
>
> **2026-12-30 decision & queue (Blood-only):** Bloodory will remain strictly **Blood-only** (no Rust native worker, Node runtime dependency, or other non-Blood runtime adapters, even though sibling project `RobLe3/bloodgraph` uses a Rust `rusqlite` worker). Pure-Blood items queued for future sessions:
> - **MCP response safety:** add `readOnlyHint` behavioral annotations and a hard response byte budget (e.g., `64 KiB` cap with explicit omissions reporting) on `bloodory_recall` and other read tools.
> - **Strict `import_scope`:** validate snapshot schema, producer metadata, and completeness, and deduplicate entries before importing into canonical storage.
> - **Toolchain check (Blood `0.0.28`):** inspect `pkg/bsqlite` (e.g., `VACUUM INTO`, FTS5 query limitations) and `pkg/mcp` improvements in Blood `0.0.28` before deciding on a pinned upgrade.
> - **Open core roadmap:** conflict cases, consolidation preview/apply, online daemon backup/restore, multi-process/crash fault injection, fuzzing, and larger benchmarks.

## 1. Delivery strategy

The product ambition is broad, but the first release must remain a small, reliable local engine. The roadmap is evidence-gated: no phase is considered complete because code compiles alone. Each phase needs tests, operational checks and documented limitations.

## 2. Phase 0 — Blood feasibility spike

**Status: COMPLETE (2026-12-24).** Four of four G0 tests, `blood check`, `blood lint`, and the minimal binary build pass on Blood 0.0.22. Concurrent WAL readers observe the last committed snapshot while a writer transaction is held. See [G0_FEASIBILITY.md](G0_FEASIBILITY.md) for the evidence and limitations.

**Goal:** prove that the selected Blood toolchain can support a minimal local application before designing around unstable APIs.

Tasks:
- install and record the exact Blood compiler version;
- create a minimal package and pin the toolchain;
- add sql, sql.sqlite / bsqlite, jsonrpc and http only as needed;
- open an in-memory and file-backed database;
- run migrations and parameterized CRUD;
- test FTS5 creation, indexing, query and deletion;
- test WAL reopen and concurrent read/write behavior;
- test JSON serialization and a minimal JSON-RPC handler;
- inspect compiler diagnostics and package APIs; do not guess syntax.

Exit criteria:
- blood test, blood check, blood lint and binary build succeed for the spike;
- the database survives close/reopen and the concurrent WAL reader/writer snapshot behavior is verified; process-kill/crash recovery is deferred to the dedicated G5 fault-injection and crash/reopen suite;
- FTS5 limitations are recorded;
- dependency pins and reproducible setup instructions are committed.

**G0 result:** PASS for the stated feasibility scope. Native FTS5 `rebuild` is unsupported; the tested alternative is transactional drop/recreate/repopulate of the external-content FTS index. Process-kill recovery, power-loss durability, Windows concurrency and long-reader checkpoint starvation remain explicit G5/platform follow-ups.

**Stop condition:** if Blood's SQL/SQLite API cannot safely support the required transactions or FTS behavior, document the gap and evaluate a narrowly scoped alternative before proceeding. Do not silently rewrite the core in another language.

## 3. Phase 1 — Canonical memory store

**Status: COMPLETE (2026-12-24).**

**Goal:** reliable records, scopes, provenance and version history.

### G1a — Schema and migration foundation
- [x] Add immutable, checksummed schema migration v1 using the pinned `sql.migrate` API.
- [x] Add agent, scope, explicit scope-access, memory, version, provenance and audit tables.
- [x] Add relational constraints and lookup indexes.
- [x] Add migration idempotency, checksum-drift and rollback tests.
- [x] Verify all G1 tests and finish checks on GitHub Actions.

### G1b — Domain and application operations
- [x] Define typed memory/scope/status values and input validation.
- [x] Implement agent registration and scope creation/grants.
- [x] Implement remember/get/list with authorization checks before content reads.
- [x] Implement immutable update with expected-version concurrency.
- [x] Persist provenance and audit events atomically.
- [x] Add file-backed close/reopen persistence and cross-scope negative tests.

### G1c — Data portability and G1 exit
- [x] Define deterministic JSON export format with a schema-version envelope.
- [x] Implement export/import round-trip with validation, size bounds and atomic writes.
- [x] Test migration from an empty database; no earlier released schema exists, so prior-version migration is not applicable to v1.
- [x] Run full suite, `blood check`, `blood lint` and binary build.

**G1 exit criteria: PASS.** Transaction atomicity, monotonic immutable versions, stale-write conflict, default-deny scope isolation, empty-database migration, file-backed reopen, deterministic export/import round-trip and full CI gates are verified. No prior schema was released before v1.


Tasks:
- implement schema migration runner and schema version table;
- implement agent and scope registration;
- implement memory types and validation;
- implement remember/get/list/update;
- implement immutable version append and optimistic concurrency;
- implement provenance records and audit events;
- implement deterministic export/import format draft.

Exit criteria:
- transaction atomicity tests;
- version monotonicity and concurrency tests;
- scope isolation tests, including negative cases;
- migration from empty database and prior schema;
- export/import round-trip equivalence.

## 4. Phase 2 — Lifecycle and governance

**Goal:** make memory safe to maintain over time.

Tasks:
- implement status transitions and supersession;
- implement conflict case creation/listing/resolution;
- implement consolidation preview and apply with source lineage;
- implement expiry and retention policy evaluation;
- implement explicit forget and index cleanup;
- implement database integrity and index rebuild commands.

Exit criteria:
- conflicts never silently overwrite source memories;
- consolidation always preserves exact source versions;
- deletion removes canonical and derived index content;
- expiry is deterministic and timezone-independent;
- interrupted maintenance can resume safely.

## 5. Phase 3 — Hybrid retrieval

**Goal:** useful retrieval with explainable results.

Tasks:
- integrate FTS5 lexical retrieval;
- implement structured filters and bounded graph traversal;
- implement valid-time and recorded-time queries;
- implement deduplication and deterministic ranking;
- add retrieval explanations and channel score metadata;
- benchmark multiple dataset sizes and query classes.

Exit criteria:
- authorization is applied before content is passed to ranking/provider code;
- ranking is deterministic for fixed inputs/configuration;
- indexes rebuild to equivalent results;
- p50/p95/p99 and memory/disk measurements are published;
- no vector scalability claim is made without a real vector backend benchmark.

## 6. Phase 4 — Interfaces

**Goal:** make the same engine usable from common agent environments.

Order:
1. Blood SDK / internal application API;
2. CLI for local operation and diagnostics;
3. MCP over stdio;
4. loopback-only HTTP API.

Exit criteria:
- contract tests prove all interfaces use the same application semantics;
- MCP initialization, tool discovery, tool calls and errors pass protocol tests;
- CLI supports JSON output and safe destructive-operation confirmation;
- HTTP is loopback-only by default and enforces request limits;
- no remote TLS deployment is advertised.

## 7. Phase 5 — Release hardening

Tasks:
- property-based tests for ID, temporal, version and relation invariants;
- fuzz tests for JSON, MCP and HTTP request parsing;
- fault injection for transaction, index and shutdown failures;
- crash/reopen and backup/restore drills;
- migration compatibility tests;
- security review of scope checks, path handling, logging and provider boundaries;
- release benchmark suite and resource profile;
- installation and recovery documentation.

Exit criteria:
- all required test suites pass on the pinned Blood toolchain;
- no known data-loss or scope-isolation defect remains open;
- restore drill succeeds from a backup created under WAL load;
- all known limitations are documented;
- versioned release artifact can be installed and operated from a clean environment.

## 8. Test strategy

### G1 focused tests

- schema migration idempotency and checksum drift;
- DDL and data rollback on failed migration;
- schema constraints reject invalid kinds and versions;
- scope authorization denies ungranted access;
- stale expected versions never mutate current state;
- provenance and audit rows are atomic with memory writes;
- export/import round-trip preserves canonical values.

The final G1 suite also covers file-backed close/reopen, foreign-key enforcement, malformed metadata, invalid temporal intervals and malformed import rejection. Export/import enforce payload and field-size bounds; exhaustive boundary fuzzing remains in the G5 hardening phase. CI run #76 on the final G1 code passed: 15 tests executed, 0 failed, 0 refused; `blood check`, `blood lint src` and binary build passed. Toolchain and project-analysis caches both restored successfully.


### Unit tests

- memory type validation;
- temporal interval validation;
- relation vocabulary and direction;
- score normalization and deterministic ranking;
- retention policy decisions;
- error mapping.

### Property-based tests

Examples:
- version numbers strictly increase and never duplicate;
- valid intervals reject end-before-start;
- serialization round-trip preserves canonical fields;
- adding/removing FTS entries does not leave stale results;
- scope filters never return unauthorized records;
- relation traversal respects maximum depth and cycle handling;
- repeated idempotent writes do not create duplicate memories.

### Integration tests

- CRUD against in-memory and file-backed SQLite;
- multi-table transaction rollback;
- FTS5 indexing and rebuild;
- concurrent readers and serialized writer;
- migrations and import/export;
- MCP/HTTP/CLI contract parity.

### Fault and crash tests

Inject failures around WAL append/commit, process shutdown during a write, FTS update, index-job retry, migration, backup and restore, and disk-full/permission-denied conditions where reproducible.

After each failure, reopen the database and verify invariants. Ambiguous commit results must be reconciled by querying canonical state rather than blindly retrying non-idempotent operations.

### Fuzzing

Fuzz JSON payloads, MCP envelopes and batches, query filters, imported archive manifests, malformed timestamps and IDs, and provider outputs. Set hard payload and nesting limits. Fuzz failures must be reproducible from a saved seed/corpus.

### Static and release checks

The official Blood skill recommends an inner loop centered on blood test, then a final gate with blood check and blood lint; build binaries where applicable. Follow the exact current skill and toolchain because Blood is pre-alpha and commands can change.

## 9. Benchmark plan

Dataset tiers:
- small: 1,000 memories;
- medium: 100,000 memories;
- large: 1,000,000 memories, only if local resource constraints permit.

These are proposed benchmark dataset sizes, not performance promises.

Measure insert/update/delete throughput, recall latency by query type, FTS index build and rebuild time, graph traversal cost by depth and degree, temporal query latency, database size and WAL growth, peak resident memory, backup/restore time, cold-start and warm-cache latency.

Publish raw benchmark inputs, generated dataset seed, hardware, OS, compiler version, database mode and commands. Compare only equivalent workloads.

## 10. Release gates

| Gate | Required evidence |
|---|---|
| G0 Blood feasibility | Compiler, SQL, FTS5, JSON-RPC spike passes |
| G1 Data integrity | Atomic writes, versions, migrations and restore |
| G2 Governance | Provenance, conflict, consolidation and deletion tests |
| G3 Retrieval | Authorization, hybrid ranking and reproducible benchmarks |
| G4 Interoperability | MCP, CLI, HTTP and SDK contract parity |
| G5 MVP release | Full test matrix, security review, docs and install drill |

A gate cannot be waived by a successful demo.

## 11. Initial GitHub milestones

- **M0 — Blood feasibility:** compiler pin, package bootstrap, SQLite/FTS5 spike.
- **M1 — Core store:** schema, scopes, memory CRUD, versions, provenance.
- **M2 — Governance:** conflicts, consolidation, expiry, forgetting.
- **M3 — Retrieval:** FTS, filters, graph, temporal ranking, explanations.
- **M4 — Interfaces:** SDK, CLI, MCP stdio, local HTTP.
- **M5 — Hardening:** crash tests, fuzzing, benchmarks, backup/restore, release docs.

Keep issues small enough to test but group related changes into meaningful commits. Do not add a vector database, dashboard or remote service before the core MVP passes its gates.
