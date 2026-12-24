# Bloodory Architecture

**Status:** Proposed architecture — MVP  
**Date:** 2026-12-24

## 1. Architectural shape

Bloodory is a layered local engine. The domain model is independent of transport, model providers and the physical storage adapter.

~~~text
             External Agent / Application
      ┌──────────┬───────────┬──────────┬──────────┐
      │ MCP stdio│ CLI       │ HTTP     │ Blood SDK│
      └──────────┴───────────┴──────────┴──────────┘
                          │
                 Interface / Adapter Layer
                          │
                 Application Services
       ┌──────────────────┼────────────────────┐
       │                  │                    │
  Memory Lifecycle   Retrieval Service   Governance Service
       │                  │                    │
       └──────────────────┼────────────────────┘
                          │
                    Domain Core
       ┌──────────┬───────┼────────┬────────────┐
       │ Types    │ Time  │ Scope  │ Provenance │
       │ Versions │ Graph │ Policy │ Conflicts  │
       └──────────┴───────┼────────┴────────────┘
                          │
                  Repository Interfaces
                          │
                 SQLite Persistence Adapter
        ┌─────────────────┼────────────────────┐
        │                 │                    │
   Canonical tables   FTS5 indexes       Migration metadata
        │                 │                    │
        └─────────────────┼────────────────────┘
                          │
                 Blood bsqlite / sql.sqlite
~~~

The diagram describes module boundaries. It does not imply that each box must be a separate executable or package in the MVP.

## 2. Blood implementation strategy

### Verified first-party building blocks

The official Blood repository currently documents native compilation, compile-time ownership checking, structured concurrency and testable capability-based services, plus:

- pkg/bsqlite: a Pure-Blood SQLite reader, transaction engine and WAL writer;
- pkg/sql and pkg/sql/sqlite: a typed SQL abstraction and adapter over bsqlite;
- pkg/jsonrpc: transport-independent JSON-RPC 2.0;
- pkg/http: HTTP client/server and routing;
- std.json: JSON encoding/decoding;
- pkg/graph: directed/undirected graph structures and algorithms;
- pkg/kv: a separate Pure-Blood LSM key/value engine;
- pkg/fuzzy: fuzzy text utilities (exact use must be validated against its current API).

These are candidate dependencies, not proof that Bloodory has already integrated them. Implementation must inspect the exact pinned version, add only required dependencies and run package-level tests before building on them.

### Language and toolchain policy

Blood is early pre-alpha and states that APIs may change before 1.0. Its README also identifies known ownership-checker gaps and unaudited cryptography/TLS. Therefore:

- pin the compiler toolchain in the workspace manifest once the project bootstrap succeeds;
- pin package sources through the Blood package lockfile;
- keep a small compatibility layer around unstable external APIs;
- do not expose Blood package-specific types in the public wire protocol;
- do not use Blood TLS/crypto for production trust boundaries;
- record compiler version and dependency revisions in every benchmark report.

The exact current toolchain version must be confirmed from the installed compiler and official release/tag before creating the first executable. Do not copy a version number from an old note.

## 3. Module boundaries

Proposed source layout, to be refined after blood new and the first compiler spike:

~~~text
bloodory/
├── package.blood
├── workspace.blood                 # if a multi-package workspace is justified
├── package.lock
├── src/
│   ├── domain/                     # Memory, Scope, Provenance, Version, Relation
│   ├── application/                # Remember, Recall, Update, Forget, Consolidate
│   ├── policy/                     # scope authorization and retention rules
│   ├── retrieval/                  # lexical, structured, graph, temporal ranking
│   ├── storage/                    # repository interfaces and SQLite adapter
│   ├── providers/                  # optional LLM and embedding adapters
│   ├── interfaces/
│   │   ├── mcp/
│   │   ├── http/
│   │   └── cli/
│   └── main.blood
├── tests/
│   ├── unit/
│   ├── property/
│   ├── integration/
│   ├── migration/
│   ├── crash/
│   └── fixtures/
├── bench/
├── migrations/
└── docs/
~~~

Avoid creating a package for every folder. Start as one package unless compiler/package boundaries or independent reuse justify a workspace.

### Domain layer

Contains pure data types, invariants and deterministic logic. It must not import HTTP, MCP, CLI, SQLite or provider SDK types.

### Application layer

Implements use cases and transaction boundaries. It coordinates repositories and policies but does not know how requests arrived.

### Storage adapter

Implements repository operations using sql.sqlite / bsqlite. It owns schema migration, SQL statements, FTS maintenance, transactions and database health checks.

### Retrieval layer

Combines independent candidate generators. Each candidate carries source memory/version IDs and channel-specific score details. Ranking happens only after authorization and scope filtering.

### Interface adapters

Translate wire/terminal inputs into application commands and map typed application errors to interface-specific responses. They contain no business logic.

### Provider adapters

Implement optional extraction, embeddings, summarization or reranking. Provider code is untrusted and must be isolated behind strict schemas, timeouts and size limits.

## 4. Persistence design

### Primary database

Use an embedded SQLite database through Blood's first-party sql.sqlite adapter, which is documented as an adapter over bsqlite and does not itself require FFI.

Why SQLite for MVP:

- transactional relational semantics fit provenance, versions, scopes and relations;
- FTS5 offers lexical retrieval without a second service;
- a single-file database is easy to back up and inspect;
- it reduces operational complexity for local-first use;
- it avoids prematurely creating a custom database engine.

The separate Blood pkg/kv LSM engine is technically interesting, but adding both KV and SQLite would duplicate persistence complexity. Reconsider it only if benchmarks show SQLite cannot satisfy a concrete workload.

### Database operating mode

- One local database per Bloodory instance.
- WAL mode is the initial candidate for concurrent readers and a single writer.
- Use explicit transactions for all multi-table mutations.
- Choose and test the durability setting; do not silently inherit an adapter default.
- Checkpoint policy must be explicit and observable.
- Never set trusted=true on untrusted database files. The sql.sqlite documentation describes this as an opt-in fast path that skips full database admission checks.
- Use bound parameters for every query.
- Treat busy/locked and ambiguous commit outcomes as typed operational states.

The current sql.sqlite.Open documentation describes defaults including WAL, synchronous=NORMAL, foreign keys enabled and a bounded statement cache. The implementation must decide whether to override the durability default after power-loss tests. A successful SQL call is not a substitute for validating the desired crash durability.

## 5. Transaction boundaries

### Remember transaction

One transaction must persist:
- canonical memory row;
- initial version;
- provenance row(s);
- relation rows, if submitted;
- audit event;
- index update or a durable pending-index event.

If indexing is asynchronous, the canonical record must remain discoverable through a fallback path and index repair must be possible.

### Update transaction

- validate expected version;
- append immutable version;
- update current projection;
- append audit event;
- update lexical index;
- mark dependent retrieval caches stale.

A version mismatch returns a conflict error; it must not overwrite the latest version.

### Forget transaction

- authorize deletion;
- remove canonical content and all versions under the selected deletion policy;
- remove FTS rows and vector/index payloads;
- remove or redact dependent derived content;
- append only a policy-approved non-content audit marker;
- commit atomically.

Deletion from the active database cannot guarantee removal from old backups, filesystem snapshots or external exports. User-facing documentation must state this clearly.

## 6. Retrieval pipeline

~~~text
Query
  │
  ├─ Validate request and caller identity
  ├─ Resolve accessible scopes (deny by default)
  ├─ Apply time/type/status filters
  │
  ├─ Lexical candidates (FTS5)
  ├─ Structured candidates (SQL predicates)
  ├─ Graph candidates (bounded relation traversal)
  ├─ Temporal candidates (valid-time and recorded-time)
  │
  ├─ Merge / deduplicate by memory + version
  ├─ Rank with explainable component scores
  ├─ Apply diversity and result limits
  └─ Return content + provenance + temporal context
~~~

Authorization filters must be applied before content is exposed to ranking, reranking or provider adapters. A later filter is not sufficient if unauthorized content has already been sent to an LLM.

### Score model

The MVP should begin with a transparent weighted score over normalized channel scores. Exact weights are configuration, not hard-coded product truth. The response should expose channel participation, lexical match score, relation distance/weight, temporal relevance, recency component if enabled, and final score plus ranking version.

Do not use a model-generated score as a calibrated confidence value.

### Vector extension

Define interfaces for embedding generation and vector candidate retrieval, but defer the backend. Candidate design questions include dimensionality, distance metric, normalization, model/version metadata, index rebuild, deletion propagation and mixed-model isolation. A vector index must never combine vectors from incompatible embedding spaces.

## 7. Temporal semantics

Bloodory distinguishes:

- **Valid time:** when a claim is true in the modeled world.
- **Transaction/recorded time:** when Bloodory learned or stored that claim.

This is a bitemporal model. It enables questions such as what the agent believed on a prior date, what is currently believed to be true, when a fact became valid, and when Bloodory received the evidence.

All persisted times use UTC epoch milliseconds or a documented UTC representation. The implementation must choose one representation and enforce it consistently. Local timezone rendering belongs to clients.

## 8. Provenance and trust

Provenance records identify the origin of a memory: user assertion, agent observation, tool result, imported document, derived/consolidated memory or provider extraction.

Store source identifiers and optional safe metadata, not secrets or unnecessary raw payloads. A derived memory must link to the exact source memory versions used. Provenance is not proof of truth; it is an audit trail that lets clients assess origin and freshness.

## 9. Security and privacy boundaries

MVP threat model:

| Threat | Required mitigation |
|---|---|
| Agent reads another agent's private memory | Deny-by-default scope checks and negative tests |
| Prompt injection stored as memory | Treat stored content as untrusted data; never execute it |
| SQL injection | Parameter binding and fixed query templates |
| Oversized/malformed input | Strict size, depth and schema limits |
| Local file disclosure | Restrictive database/file permissions and safe path handling |
| Corrupt database | Fail closed, integrity checks, tested recovery/backup |
| Provider exfiltration | No provider calls by default; explicit per-operation opt-in |
| Sensitive content in logs | Content redaction by default |
| Unsafe network exposure | HTTP binds to loopback by default; no remote TLS mode in MVP |

The local database is not encrypted by default in this specification. Encryption-at-rest is an open decision requiring a threat model, key-management design and audited implementation. Do not invent a home-grown encryption layer.

### Network policy

- MCP uses stdio in MVP.
- HTTP binds to loopback by default.
- No public listener or remote multi-user mode in MVP.
- Do not expose HTTP externally merely by changing the bind address.
- Do not rely on Blood's currently unaudited TLS stack for production transport security.

## 10. Reliability and recovery

- schema migrations are numbered, checksummed and transactional where possible;
- every index is rebuildable from canonical tables;
- database open performs required validation before accepting writes;
- backups use a consistent SQLite-aware backup/snapshot mechanism, not a naive copy of only the main file while WAL is active;
- restore is tested, not merely backup creation;
- startup detects pending indexing work and resumes it safely;
- ambiguous write outcomes are surfaced and reconciled by reading canonical state;
- close/shutdown drains active operations and releases resources.

## 11. Operational limits

MVP is a single local instance with a single writer. Multi-agent means multiple logical callers with separate identities and scopes, not unrestricted concurrent multi-process writers. Process coordination, file locking, busy timeouts and shutdown behavior must be tested against the actual pinned SQLite adapter.

No latency, throughput or memory numbers are promised before benchmarks exist.
