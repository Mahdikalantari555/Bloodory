# Bloodory

**A local-first, Blood-native memory engine for AI agents.**

Bloodory is an independent memory infrastructure project. It gives agents a durable, inspectable and queryable memory store without binding the engine to a particular agent framework, model provider or cloud service.

> **Project status: Shared-memory MVP vertical slice working on Blood `0.0.25` (2026-12-28).** Bloodory now ships schema v2 (canonical store + relations + idempotency keys + external-content FTS5), `forget`, `relate`, offline `backup`, hybrid-v2 `recall` (Unicode/Persian + IDF lexical, structured, temporal, bounded graph), a CLI, a loopback-only HTTP daemon (`127.0.0.1`), and an MCP stdio server (`pkg/mcp` + `mcp.stdio`) supporting both direct SQLite and daemon-proxy modes. Conflict cases, consolidation, online daemon backup/restore, and G5 hardening remain future work; this is still a pre-alpha local engine.

## Why Bloodory?

Agent memory should be infrastructure, not an opaque prompt trick or a feature owned by one agent framework. Bloodory is designed to store experiences, facts, procedures, working context and temporal knowledge with explicit provenance, version history and lifecycle controls.

The initial product is deliberately local-first:

- one user-controlled local database;
- embedded SQLite persistence through Blood's native `bsqlite` / `sql.sqlite` packages;
- no mandatory hosted service, API key, vector database or LLM;
- optional, replaceable model and embedding providers;
- explicit interfaces for MCP, CLI, HTTP and SDK consumers.

## Design principles

1. **Engine before platform.** The core is a reusable library/service; dashboards and hosted features are out of scope for the MVP.
2. **Blood-first, not Blood-at-any-cost.** Core logic is written in Blood. External dependencies require a documented technical reason and a security review.
3. **Evidence before inference.** Every durable memory has provenance, timestamps, scope and an explicit confidence/status model.
4. **Deterministic core, optional intelligence.** Storage, validation, versioning, access control and retrieval must work without an LLM.
5. **Local data ownership.** Export, backup, deletion and inspectability are first-class requirements.
6. **Fail closed.** Corrupt data, ambiguous commits, invalid scope and uncertain identity must not silently produce misleading memories.

## Architecture at a glance

```text
Agent / Application
  ├── MCP (stdio)
  ├── CLI
  ├── Local HTTP API
  └── Blood SDK
          │
     Bloodory Core
  ├── Memory lifecycle and typed operations
  ├── Provenance and version history
  ├── Temporal and relationship model
  ├── Contradiction and consolidation workflows
  ├── Hybrid retrieval
  └── Provider-neutral adapter interfaces
          │
  SQLite (Blood bsqlite / sql.sqlite)
  ├── Canonical records and versions
  ├── Provenance and audit events
  ├── Relations and temporal facts
  ├── FTS5 lexical index
  └── Optional embedding metadata / future vector index
```

The diagram is a target architecture, not a claim that these modules already exist.

## MVP scope

The MVP targets a dependable local engine with:

- episodic, semantic, procedural, working and temporal memory;
- provenance and immutable version history;
- contradiction detection as a reviewable proposal, not silent overwriting;
- explicit consolidation operations;
- agent / project / user scope boundaries;
- lexical, structured, graph and temporal retrieval;
- retention, expiration and deletion workflows;
- MCP, CLI, local HTTP and a Blood-native SDK surface;
- deterministic operation without an LLM.

Vector retrieval is an extension point. It is not a release blocker until a compatible, testable vector implementation is selected and benchmarked. The MVP's hybrid retrieval combines lexical, structured, graph and temporal signals.

## Documentation

- [Product specification](docs/PRODUCT_SPEC.md) — vision, scope, requirements and acceptance criteria.
- [Architecture](docs/ARCHITECTURE.md) — components, data flow, persistence and operational boundaries.
- [Data model](docs/DATA_MODEL.md) — canonical entities, temporal semantics and SQLite schema proposal.
- [API contract](docs/API_CONTRACT.md) — engine operations, MCP tools, CLI and HTTP surface.
- [Roadmap and verification](docs/ROADMAP.md) — implementation sequence, test strategy and release gates.
- [Research notes](docs/RESEARCH_NOTES.md) — Blood capability assessment, competitor analysis, decisions and open risks.
- [G0 feasibility report](docs/G0_FEASIBILITY.md) — verified compiler/package baseline, SQLite/FTS5/WAL tests, CI evidence and limitations.

## Technology baseline

The design is based on the official [Blood repository](https://github.com/anomalyco/blood), currently an early pre-alpha systems language. Its repository documents native compilation, compile-time ownership checking, structured concurrency, testable capability-based services, SQL, a Pure-Blood SQLite implementation (`bsqlite`), an SQL adapter (`sql.sqlite`), JSON, HTTP and transport-independent JSON-RPC.

Blood's own README warns that it is pre-alpha, has known ownership-checker gaps, and that its cryptography and TLS are unaudited. Bloodory therefore must not rely on Blood TLS or cryptography for production security. Toolchain and package APIs must be pinned and verified during implementation.

## G0 verified baseline

The pinned Blood 0.0.22 feasibility package is implemented. GitHub Actions has verified:

- 4/4 focused tests: in-memory and file-backed SQLite, parameterized CRUD, transaction rollback, FTS5 lifecycle, concurrent WAL readers during a write, JSON and JSON-RPC.
- `blood check`, `blood lint`, and `blood build bloodory.main`.
- Exact compiler and matching standard-library store: Blood 0.0.22, store vintage `97d9c993`.
- Four dependency hashes pinned in `package.lock`.
- Toolchain and project-analysis cache restore/save.

Reproduce on Linux x86-64 with Clang 16+:

```sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/v0.0.22/tools/install/install.sh -o /tmp/blood-install.sh
sh /tmp/blood-install.sh --version 0.0.22
export PATH="$HOME/.blood/bin:$PATH"
blood --version
blood pkg lock
blood test
blood check
blood lint src
blood build bloodory.main -o /tmp/bloodory-g1
```

Important limitation: the pinned bsqlite FTS5 implementation rejects the native `rebuild` command. Bloodory verifies this negative case and tests a transactional external-content index recreation/repopulation fallback. WAL concurrent-reader behavior is verified on POSIX; Windows uses a different writer-locking model and is not covered by that concurrency test.

G0 was the toolchain/persistence feasibility gate. G1 subsequently implemented the canonical memory store, scopes, provenance, immutable versions and portable scope snapshots. Lifecycle governance, retrieval and agent interfaces remain future phases.

## G1 verified canonical store

G1 is complete on the pinned Blood 0.0.22 toolchain. Implemented modules:

- `src/schema.blood`: immutable checksummed migration v1 and relational constraints;
- `src/domain.blood`: typed domain records, access levels, store errors and portable data structures;
- `src/store.blood`: agent/scope administration, explicit authorization, CRUD, immutable versions, optimistic concurrency, provenance and audit;
- `src/portable.blood`: deterministic versioned scope export and validated transactional import.

The G1 CI suite reports 15 executed tests with zero failures/refusals. It covers migration rollback/checksum drift, access isolation and owner grants, optimistic conflicts, immutable history, malformed metadata, file-backed close/reopen, deterministic export/import round-trip and malformed-import rejection. The same run passed `blood check`, `blood lint src` and `blood build bloodory.main`. Toolchain and project-analysis caches restored successfully. `blood-lint.json` permits the `unwired_export` advice because these public core APIs are intentionally consumed by future SDK/CLI/MCP adapters; it does not suppress type, safety or correctness diagnostics.

Portable imports target an existing writable scope. The importer regenerates database-local IDs and maps author identity to the importing actor; it preserves version/content/provenance history. The portable payload is bounded to 16 MiB. This is not a full database backup/restore facility.

## License and integrations

Bloodory is licensed under the MIT License. It is provider-neutral and has no Claude-specific dependency or privileged Claude-only path. Claude may be used as one optional client/provider by a user, but the engine must remain equally usable by other agents and models.

## Non-goals for the MVP

- hosted multi-tenant SaaS;
- a built-in LLM or mandatory model API;
- a web dashboard;
- autonomous background agents that mutate memories without reviewable policy;
- a custom database engine;
- mandatory vector database or embedding service;
- production TLS implemented with Blood's currently unaudited TLS stack.

## Current status & quickstart

Pinned toolchain: **Blood `0.0.25`** (`package.blood`, `package.lock`, `.github/workflows/blood-ci.yml`). Note that Bloodory depends on `pkg/http` for its loopback-only HTTP daemon/client; Blood's TLS stack is never invoked and remains unaudited.

Build and run tests:

```sh
blood test --timeout 60
blood check
blood lint src
blood build bloodory.main -o ./bloodory
```

Shared multi-harness usage (single SQLite writer via loopback daemon + thin MCP stdio proxies):

```sh
# 1. Initialize database (WAL, synchronous=FULL, foreign_keys=ON, schema v2)
./bloodory init --db ~/.bloodory/bloodory.db

# 2. Register logical agent identities and create a shared scope
./bloodory agent add codex --db ~/.bloodory/bloodory.db
./bloodory agent add opencode --db ~/.bloodory/bloodory.db
./bloodory scope create --actor <CODEX_ID> --kind project --name shared --db ~/.bloodory/bloodory.db
./bloodory scope grant --actor <CODEX_ID> --scope <SCOPE_ID> --grantee <OPENCODE_ID> --access rw --db ~/.bloodory/bloodory.db

# 3. Start the loopback-only daemon (single SQLite writer)
./bloodory serve --db ~/.bloodory/bloodory.db --port 47471

# 4. Point each MCP harness at a thin stdio proxy:
./bloodory mcp --server http://127.0.0.1:47471 --agent <AGENT_ID> --default-scope <SCOPE_ID>
```

Implemented modules:

- `src/schema.blood`: immutable checksummed migrations v1 + v2 (`relations`, `idempotency_keys`, `audit_events` delete guard, external-content `memories_fts`) and `init_storage()` durability setup.
- `src/domain.blood`: typed records, parsers, filters, recall and status DTOs.
- `src/store.blood`: agent/scope admin (`list`/`disable`/`revoke`), explicit authorization, idempotent `remember`/`update_memory`, expiry enforcement, `forget_memory`, `create_relation`/`list_relations`, `rebuild_fts_index`, `storage_status`, offline `backup_database` (WAL truncate checkpoint + file copy; `bsqlite` lacks `VACUUM INTO`).
- `src/portable.blood`: bulk-queried deterministic `export_scope` and transactional `import_scope`.
- `src/retrieval.blood`: hybrid-v2 `recall` (UTF-8/`unicode61`-aligned tokenizer with Arabic/Persian Yeh/Kaf dual matching, per-term FTS5 IDF ranking over all authorized rows without the old 500-row recency drop, structured filters, valid/observed/recorded temporal filters, bounded cycle-safe graph traversal) with scope checks before scoring and deterministic explanations.
- `src/api.blood`: loopback-only `/v1/*` HTTP daemon (`BloodoryApp`) and `remote_request` loopback client.
- `src/mcp_server.blood`: 10 typed MCP tools via `pkg/mcp` + `mcp.stdio.Runner` (local-DB and daemon-proxy modes).
- `src/cli.blood` & `src/main.blood`: unified CLI entrypoint (including `backup --out PATH` and temporal/status `recall` flags).

Remaining roadmap items: conflict cases, consolidation preview/apply, online daemon backup/restore, `import_scope` deduplication, semantic/vector retrieval, multi-process/crash fault injection, fuzzing, and larger benchmarks (see [Roadmap and verification](docs/ROADMAP.md)).
