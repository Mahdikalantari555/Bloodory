# Bloodory

**A local-first, Blood-native memory engine for AI agents.**

Bloodory is an independent memory infrastructure project. It gives agents a durable, inspectable and queryable memory store without binding the engine to a particular agent framework, model provider or cloud service.

> **Project status: Phase 0 / G0 feasibility complete.** The repository now contains a tested Blood 0.0.22 executable and SQLite/FTS5/JSON-RPC feasibility spike. The memory engine itself (G1+) is not yet implemented and this spike is not production-ready.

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
blood lint
blood build bloodory.main -o /tmp/bloodory-g0
```

Important limitation: the pinned bsqlite FTS5 implementation rejects the native `rebuild` command. Bloodory verifies this negative case and tests a transactional external-content index recreation/repopulation fallback. WAL concurrent-reader behavior is verified on POSIX; Windows uses a different writer-locking model and is not covered by that concurrency test.

G0 establishes only toolchain and persistence feasibility. It does not implement the canonical memory store, scopes, provenance, lifecycle, retrieval or agent interfaces.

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

## Current status

G0 feasibility code and automated tests are now committed. No canonical memory runtime, SDK, MCP server, schema migration or performance claim should be treated as implemented yet.

See [Roadmap and verification](docs/ROADMAP.md) for G1 and later implementation gates.
