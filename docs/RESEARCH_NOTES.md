# Bloodory Research Notes and Architecture Decisions

**Research snapshot:** 2026-12-24  
**Purpose:** record the external projects and first-party Blood capabilities that informed the design. This is an architecture comparison, not a claim that Bloodory has already matched these systems.

## 1. Blood language assessment

Primary source: https://github.com/anomalyco/blood, default branch dev, inspected 2026-12-24.

The repository README describes Blood as a systems language that compiles to native code and WebAssembly. It documents compile-time ownership checking without a garbage collector, structured concurrency, capability-based services and replaceable test implementations, property-based testing, model checking, and compile-time derives for JSON, CLI and HTTP.

The same README explicitly warns that Blood is early pre-alpha, has no backward compatibility guarantee before 1.0, has known ownership-checker gaps, and that its cryptography and TLS are unaudited. These warnings are architectural constraints, not footnotes.

### Relevant first-party packages

| Package | Observed capability | Bloodory use |
|---|---|---|
| pkg/bsqlite | Pure-Blood SQLite reader, transaction engine and WAL writer | Primary embedded database foundation |
| pkg/sql | Typed SQL abstraction | Domain-facing database operations |
| pkg/sql/sqlite | SQL adapter over bsqlite; WAL setup, transactions, statement cache | Primary persistence adapter |
| pkg/jsonrpc | Pure-Blood, transport-independent JSON-RPC 2.0 | Candidate MCP protocol foundation |
| pkg/http | HTTP clients, servers and routing | Local HTTP adapter |
| pkg/graph | Directed/undirected graph structures and algorithms | Candidate relationship traversal support |
| pkg/kv | Pure-Blood LSM key/value engine with WAL, SSTables and MVCC | Alternative for a future specialized storage workload |
| pkg/fuzzy | Fuzzy text utilities | Optional query assistance after API validation |

Package-specific cautions:
- bsqlite documents a subset of SQLite behavior and explicit unsupported features. It supports FTS5 only within a documented configuration subset; verify the exact schema and tokenizer options.
- sql.sqlite.Open documents WAL mode and synchronous=NORMAL defaults. Bloodory must choose durability intentionally and test it.
- pkg/jsonrpc is sans-I/O and transport-independent. It does not provide MCP negotiation or transport framing by itself.
- pkg/http warns that Blood TLS/cryptography is unaudited. Bloodory's MVP therefore uses stdio MCP and loopback HTTP, not an internet-facing TLS server.
- pkg/graph uses dense node IDs; node removal can invalidate IDs of moved nodes. If used internally, Bloodory must not expose those IDs as durable public memory IDs.

## 2. Comparable memory systems

### Mem0

Repository: https://github.com/mem0ai/mem0

Mem0 describes itself as a memory layer for AI agents and applications. It is a useful product comparison for memory extraction, update and retrieval workflows. Its repository is Python-based and Apache-2.0 licensed.

Bloodory should learn from the product framing and lifecycle focus, but differentiate through a Blood-native embedded engine, explicit temporal/version semantics, inspectable provenance and conflict cases, and no mandatory hosted service or LLM provider.

### Graphiti / Zep

Repository: https://github.com/getzep/graphiti

Graphiti focuses on real-time knowledge graphs for AI agents. It is a relevant reference for temporal entities and relationships. Its repository is Python-based and Apache-2.0 licensed.

Bloodory should adopt the idea that facts and relations change over time, but avoid requiring a graph database for the first local MVP. Relational edge tables and bounded graph traversal are sufficient to validate the product.

### Letta

Repository: https://github.com/letta-ai/letta

Letta is a stateful-agent platform with advanced memory. It is useful for understanding agent-managed memory blocks and the relationship between memory and agent runtime.

Bloodory's boundary is intentionally narrower: it provides memory infrastructure and does not own the agent's reasoning loop, orchestration or execution lifecycle.

## 3. Differentiation hypothesis

Bloodory's hypothesis is not that another memory product is needed merely because it uses a new language. The hypothesis is that a small, local, provider-neutral memory engine can make memory behavior more inspectable, portable and testable.

Potential differentiators:
1. Local embedded deployment with no required cloud dependency.
2. Native implementation in Blood, using its own SQLite and protocol packages.
3. Versioned memories with separate valid-time and recorded-time semantics.
4. Explicit provenance and derived-memory lineage.
5. Conflict handling that preserves competing claims.
6. Deterministic operations that do not require an LLM.
7. One core contract shared by SDK, CLI, MCP and HTTP.

These are design goals, not verified competitive advantages. They must be demonstrated by implementation and benchmarks.

## 4. Architecture decisions

### ADR-001 — New repository, not a fork

**Decision:** Bloodory starts as a new project.

**Reason:** The product is an independent engine with a narrow domain boundary. Reusing selected ideas and interoperability patterns is preferable to inheriting another project's runtime, data model or license constraints.

### ADR-002 — SQLite through Blood's native implementation

**Decision:** use sql.sqlite / bsqlite for MVP persistence.

**Reason:** It provides transactional relational storage, a local single-file deployment and FTS5 capability without requiring C FFI from Bloodory itself.

**Revisit when:** feasibility tests show unsupported SQL/FTS behavior, unacceptable performance or data-integrity limitations.

### ADR-003 — Do not build a custom database for MVP

**Decision:** do not implement a new storage engine.

**Reason:** Storage correctness, crash recovery and concurrency would consume the project before the memory model is validated. Blood already has both SQLite and an LSM KV package.

### ADR-004 — Deterministic core, optional providers

**Decision:** LLM and embedding providers are adapters, not required runtime components.

**Reason:** Memory must remain usable offline, reproducible and independent of a provider's availability or pricing.

### ADR-005 — Hybrid retrieval without mandatory vector search

**Decision:** MVP hybrid retrieval is lexical + structured + graph + temporal. Vector retrieval is an extension point.

**Reason:** Blood's current first-party packages make relational, FTS and graph-based retrieval plausible. No verified vector index has been selected. A fake or unbenchmarked vector capability would weaken the product.

### ADR-006 — MCP over stdio first

**Decision:** initial MCP transport is stdio.

**Reason:** It avoids an unaudited TLS dependency and fits local agent integrations. HTTP remains a separate loopback-only API.

### ADR-007 — MIT, provider-neutral project

**Decision:** MIT License. No Claude-specific dependency or privileged integration.

**Reason:** A permissive license and neutral interfaces make the engine usable across agent ecosystems. Optional client compatibility does not create a product dependency.

## 5. Open risks

| Risk | Severity | Mitigation / gate |
|---|---|---|
| Blood pre-alpha API changes | High | Pin toolchain and packages; compatibility layer; Phase 0 spike |
| bsqlite SQL/FTS subset | High | Test actual migrations, FTS triggers, queries and rebuild |
| WAL durability defaults | High | Choose synchronous mode deliberately; crash/power-loss tests |
| MCP protocol drift | Medium | Pin official protocol revision; conformance tests |
| Vector backend uncertainty | Medium | Defer; benchmark candidates before commitment |
| LLM hallucination or prompt injection | High | Optional providers; validate outputs; preserve provenance; no silent overwrite |
| Deletion from backups | High | Document backup scope and retention; export/restore policy |
| Local multi-process contention | Medium | Single-writer model, busy handling and integration tests |
| Encryption-at-rest not selected | Medium/High | Threat model and audited key-management decision before sensitive-data claims |

## 6. Sources

- Blood language and packages: https://github.com/anomalyco/blood
- Blood guide / package model: https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md
- Blood agent skill and pre-alpha caveats: https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md
- Pure-Blood SQLite: https://github.com/anomalyco/blood/tree/dev/pkg/bsqlite
- SQL SQLite adapter: https://github.com/anomalyco/blood/tree/dev/pkg/sql/sqlite
- JSON-RPC: https://github.com/anomalyco/blood/tree/dev/pkg/jsonrpc
- Graph package: https://github.com/anomalyco/blood/tree/dev/pkg/graph
- KV engine: https://github.com/anomalyco/blood/tree/dev/pkg/kv
- Mem0: https://github.com/mem0ai/mem0
- Graphiti: https://github.com/getzep/graphiti
- Letta: https://github.com/letta-ai/letta
- Model Context Protocol: https://modelcontextprotocol.io/specification

## 7. Research limitations

This research snapshot began on 2026-12-24 before implementation. As of 2026-12-28, Bloodory runs on pinned Blood `0.0.25` with schema v2, hybrid `recall`, `forget`, `relate`, a CLI, a loopback HTTP daemon, and an MCP stdio server verified by unit/integration tests and live smoke tests. No comparative competitor benchmark has been run yet; re-check source repositories and the official MCP specification before making comparative claims.
