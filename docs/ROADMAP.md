# Bloodory Roadmap and Verification Plan

**Status:** MVP plan  
**Date:** 2026-12-24

## 1. Delivery strategy

The product ambition is broad, but the first release must remain a small, reliable local engine. The roadmap is evidence-gated: no phase is considered complete because code compiles alone. Each phase needs tests, operational checks and documented limitations.

## 2. Phase 0 — Blood feasibility spike

**Status: COMPLETE (2026-12-24).** Four of four G0 tests, `blood check`, `blood lint`, and the minimal binary build pass on Blood 0.0.22. Concurrent WAL readers observe the last committed snapshot while a writer transaction is held. See [G0_FEASIBILITY.md](G0_FEASIBILITY.md) for the evidence and limitations.

**G0 result:** PASS for the stated feasibility scope. Native FTS5 `rebuild` is unsupported; the tested alternative is transactional drop/recreate/repopulate of the external-content FTS index.

## 3. Phase 1 — Canonical memory store

<badge>IN PROGRESS</badge>

**Goal:** reliable records, scopes, provenance and version history.

### G1a — Schema and migration foundation

- [x] Add immutable, checksummed schema migration v1.
- [x] Add agent, scope, explicit scope-access, memory, version, provenance and audit tables.
- [x] Add relational constraints and lookup indexes.
- [x] Test migration idempotency, checksum drift and rollback.
- [ ] Verify on Blood CI and resolve compiler/storage diagnostics.

### G1b — Domain and application operations

- [ ] Define typed memory/scope/status domain values and validation.
- [ ] Implement agent registration and scope creation/grants.
- [ ] Implement remember/get/list with authorization before data access.
- [ ] Implement immutable update with expected-version concurrency.
- [ ] Persist provenance and audit events atomically.
- [ ] Add file-backed reopen and cross-scope negative tests.

### G1c — Data portability and G1 exit

- [ ] Define deterministic export format and schema-version envelope.
- [ ] Implement export/import round-trip with validation.
- [ ] Test migrations from every supported prior schema.
- [ ] Run full suite, `blood check`, `blood lint` and binary build.

**G1 exit criteria:** transaction atomicity; monotonic immutable versions; stale-write conflict; default-deny scope isolation; empty/prior migration coverage; export/import round-trip equivalence. G1 is not complete until all criteria pass.

## 4. Phase 2 — Lifecycle and governance

**Goal:** make memory safe to maintain over time.

- implement status transitions and supersession;
- implement conflict case creation/listing/resolution;
- implement consolidation preview and apply with source lineage;
- implement expiry and retention policy evaluation;
- implement explicit forget and index cleanup;
- implement database integrity and index rebuild commands.

**Exit criteria:** conflicts never silently overwrite source memories; consolidation always preserves exact source versions; deletion removes canonical and derived index content; expiry is deterministic and timezone-independent; interrupted maintenance can resume safely.

## 5. Phase 3 — Hybrid retrieval

**Goal:** useful retrieval with explainable results.

- integrate FTS5 lexical retrieval;
- implement structured filters and bounded graph traversal;
- implement valid-time and recorded-time queries;
- implement deduplication and deterministic ranking;
- add retrieval explanations and channel score metadata;
- benchmark multiple dataset sizes and query classes.

**Exit criteria:** authorization is applied before content is passed to ranking/provider code; ranking is deterministic for fixed inputs/configuration; indexes rebuild to equivalent results; p50/p95/p99 and memory/disk measurements are published; no vector scalability claim is made without a real vector backend benchmark.

## 6. Phase 4 — Interfaces

**Goal:** make the same engine usable from common agent environments.

1. Blood SDK / internal application API;
2. CLI for local operation and diagnostics;
3. MCP over stdio;
4. loopback-only HTTP API.

**Exit criteria:** contract tests prove all interfaces use the same application semantics; MCP initialization, tool discovery, tool calls and errors pass protocol tests; CLI supports JSON output and safe destructive-operation confirmation; HTTP is loopback-only by default and enforces request limits; no remote TLS deployment is advertised.

## 7. Phase 5 — Release hardening

- property-based tests for ID, temporal, version and relation invariants;
- fuzz tests for JSON, MCP and HTTP request parsing;
- fault injection for transaction, index and shutdown failures;
- crash/reopen and backup/restore drills;
- migration compatibility tests;
- security review of scope checks, path handling, logging and provider boundaries;
- release benchmark suite and resource profile;
- installation and recovery documentation.

## 8. Test strategy

### G1 focused tests

- schema migration idempotency and checksum drift;
- DDL and data rollback on failed migration;
- schema constraints reject invalid kinds and versions;
- scope authorization denies ungranted access;
- stale expected versions never mutate current state;
- provenance and audit rows are atomic with memory writes;
- export/import round-trip preserves canonical values.

The final G1 suite also covers file-backed close/reopen, foreign-key enforcement, malformed metadata, invalid temporal intervals and maximum payload limits.

## 9. Release gates

| Gate | Required evidence |
|---|---|
| G0 Blood feasibility | Compiler, SQL, FTS5, JSON-RPC spike passes |
| G1 Data integrity | Atomic writes, versions, migrations and restore |
| G2 Governance | Provenance, conflict, consolidation and deletion tests |
| G3 Retrieval | Authorization, hybrid ranking and reproducible benchmarks |
| G4 Interoperability | MCP, CLI, HTTP and SDK contract parity |
| G5 MVP release | Full test matrix, security review, docs and install drill |
