# Bloodory Product Specification

**Status:** Proposed — MVP  
**Version:** 0.1.0  
**Date:** 2026-12-24

## 1. Product definition

Bloodory is a local-first, Blood-native memory engine for AI agents and agentic applications. It provides durable memory primitives, retrieval, provenance, temporal history, lifecycle management and interoperable interfaces.

Bloodory is an engine, not an agent framework. It does not own the reasoning loop, tool planner or model. An application decides what to remember and when to ask for memory; Bloodory stores, validates, organizes and retrieves that information under explicit policies.

**Product promise:** Give any compatible agent a durable, inspectable and portable memory store that remains useful across sessions without requiring a particular model provider or cloud platform.

### Target users

- Developers building personal or task-oriented agents.
- Maintainers of agent runtimes and coding agents.
- Teams experimenting with multi-agent systems on a local machine.
- Researchers who need reproducible memory behavior and inspectable evidence.

## 2. Product principles

1. **Engine first:** stable core operations precede dashboards and hosted services.
2. **Local-first:** the initial supported deployment is a local process and local database.
3. **Blood-first:** core logic is implemented in Blood and uses its first-party libraries where verified.
4. **Provider-neutral:** no mandatory LLM, embedding API or Claude-specific dependency.
5. **Evidence-preserving:** durable facts carry provenance, temporal context and version history.
6. **Deterministic foundation:** core storage, validation, access control, versioning and retrieval work without an LLM.
7. **Explicit uncertainty:** uncertain extraction and conflict resolution produce candidates, not silent facts.
8. **Portable data:** users can inspect, export, back up and delete their memories.
9. **Fail closed:** invalid scopes, malformed records, corrupt storage and ambiguous writes never silently degrade into misleading results.

## 3. Memory model

The MVP exposes five logical memory types. These are semantic categories over a common record model, not five unrelated storage engines.

| Type | Meaning | Example |
|---|---|---|
| Episodic | A bounded event or interaction | The agent inspected a repository and found failing tests. |
| Semantic | A fact, preference or stable knowledge claim | The project uses SQLite for persistence. |
| Procedural | A reusable method, rule or workflow | Before a release, run tests, lint and build. |
| Working | Short-lived active context | Current task, temporary plan or in-progress state. |
| Temporal | A fact or relationship with explicit validity over time | A provider was active from date T1 to T2. |

A record may have one primary type and multiple tags. Temporal information is also metadata for other types; temporal memory does not mean other records lack timestamps.

### Required record properties

- Stable identifier.
- Scope and owning/creating agent.
- Memory type and lifecycle status.
- Content and optional structured payload.
- Created, updated and observed timestamps.
- Valid-time interval when applicable.
- Source/provenance references.
- Confidence and importance where meaningful.
- Current version and prior versions.
- Optional expiry / retention policy.

Confidence is not a calibrated probability unless a future version explicitly defines and validates that interpretation. It is an application-provided or provider-derived score with documented semantics.

## 4. Scope and multi-agent model

Bloodory is local-first and single-user in its initial deployment, but the data model must not assume a single agent.

MVP scope hierarchy:

- **instance:** one local Bloodory database;
- **user:** the local owner's private memory;
- **project:** memories associated with a named project;
- **agent:** memories private to one agent identity;
- **session:** short-lived context for a specific run.

An agent can access a scope only through an explicit access decision. Default policy is deny. A shared project scope is not equivalent to unrestricted access to every agent's private scope.

Remote multi-user authorization, organizations, tenant billing and network identity are non-goals for MVP. Local agent identifiers are logical identities, not cryptographic authentication.

## 5. Core workflows

### 5.1 Remember

1. Client submits content, type, scope and optional source metadata.
2. Engine validates payload size, scope, type and policy.
3. Engine stores the canonical record and its initial version in one transaction.
4. Provenance and audit metadata are stored.
5. Search indexes are updated transactionally or through a recoverable indexing queue.
6. Engine returns the stable ID, version and status.

The engine must support direct deterministic writes. LLM-based extraction is an optional upstream adapter, never a hidden requirement.

### 5.2 Recall

1. Client submits a query, scope filters, time constraints and result limits.
2. Engine applies authorization and scope filtering before ranking.
3. Lexical, structured, graph and temporal retrieval produce candidates.
4. Candidates are deduplicated and ranked with explainable score components.
5. The response includes source IDs, version IDs, validity and provenance summaries.

Retrieval must not cross scope boundaries merely because a result has a high relevance score.

### 5.3 Update and version

A change creates a new immutable version. The current record points to the new version. Historical versions remain queryable until retention or deletion policy removes them. Updates support optimistic concurrency through an expected version.

### 5.4 Contradiction handling

Contradiction detection is a workflow, not an automatic overwrite:

- identify potentially conflicting records;
- record why they were considered conflicting;
- preserve both claims and their provenance;
- distinguish temporal succession from logical contradiction;
- create a conflict case with status open, resolved, dismissed or superseded;
- allow an agent or user to resolve the case explicitly.

The MVP may use deterministic rules and optional provider-assisted analysis. A model's assertion is not sufficient evidence to erase or silently replace a record.

### 5.5 Consolidation

Consolidation groups related records and proposes a derived memory. It must preserve links to all source records and versions. The initial workflow is preview → validate → apply. Applying a consolidation creates a new record/version and marks source records as retained, superseded or archived according to an explicit policy. It must never silently discard source evidence.

### 5.6 Forgetting and expiry

Support explicit deletion by ID, deletion by scope, expiry of working/session records, retention policies by type or scope, and export before deletion when requested.

Deletion must remove content from canonical tables and all derived indexes. A minimal non-content audit marker may remain only if the user-facing policy and applicable law permit it. Backups and exported files are separate copies and cannot be erased by deleting the active database; this limitation must be documented.

## 6. Retrieval requirements

The MVP's hybrid retrieval combines:

- **Lexical:** SQLite FTS5 full-text search.
- **Structured:** filters over type, scope, status, tags, confidence and timestamps.
- **Graph:** traversal over explicit memory/entity relationships.
- **Temporal:** validity and observation-time filtering.

Vector retrieval is a pluggable extension. The engine may define embedding-provider and vector-index interfaces, but no specific vector backend is selected for MVP. An exact linear vector scan must not be marketed as a scalable vector database. Vector retrieval becomes release scope only after a backend is verified against the pinned Blood toolchain and benchmarked.

Every query should be able to return an explanation containing the retrieval channels used and their score contributions. Ranking must be deterministic for equal inputs unless a caller explicitly selects a non-deterministic provider-assisted reranker.

## 7. LLM and provider integration

- No LLM is required to store, update, delete or retrieve memories.
- Providers are adapters behind interfaces, not dependencies of the core domain.
- Provider credentials remain with the host application or an OS secret store; they are not stored in the memory database.
- Provider calls are opt-in per operation and have explicit timeouts, output-size limits and failure behavior.
- Provider output is untrusted input and must pass schema validation.
- No Claude-specific SDK, prompt format or privileged code path is required. Claude can be one optional provider/client among many.

The first MVP should ship with deterministic core operations and a provider interface. A first concrete LLM adapter is deferred until the interface is stable.

## 8. Interfaces

| Interface | MVP purpose | Boundary |
|---|---|---|
| Blood SDK | Native library API for Blood applications | Core types and typed errors |
| CLI | Local inspection, backup, import/export and manual operations | Human-readable and JSON output |
| MCP | Connect compatible agent clients | JSON-RPC protocol over stdio initially |
| HTTP | Local integration and automation | Loopback-only by default |

The core domain must not depend on MCP or HTTP types. Interface adapters call the same application services.

MCP protocol version and tool schemas must be pinned to the current official specification at implementation time. The JSON-RPC package is transport-independent; framing, lifecycle and MCP-specific negotiation remain application responsibilities.

## 9. MVP scope and exclusions

### Included

- Blood-native engine and embedded local persistence.
- Five logical memory types.
- Scopes for user, project, agent and session.
- Provenance and immutable version history.
- Contradiction cases and explicit resolution.
- Preview/apply consolidation.
- Hybrid lexical + structured + graph + temporal retrieval.
- Expiry and explicit forgetting.
- CLI, MCP stdio, local HTTP and Blood SDK.
- Backup/export/import design.
- Strict automated tests and benchmarks.

### Explicitly excluded

- Hosted SaaS and remote multi-tenant operation.
- Mandatory LLM or embedding service.
- Autonomous unreviewed memory mutation.
- Dashboard / GUI.
- Custom storage engine.
- Mandatory external vector database.
- Production TLS based on Blood's currently unaudited TLS implementation.
- Cross-device synchronization.
- Automatic ingestion of arbitrary files or accounts.

## 10. Non-functional requirements

### Correctness and integrity

- Writes affecting a record, version, provenance and audit event are atomic.
- Every returned memory is authorized for the requesting agent and scope.
- Indexes can be rebuilt from canonical data.
- Database migrations are versioned and tested from every supported prior schema.
- Corrupt or unsupported database states fail closed with actionable diagnostics.

### Performance

No numeric performance target is claimed before a reproducible baseline exists. Benchmarks report dataset size and record distribution, hardware and OS, Blood compiler/toolchain version, cold and warm latency, p50/p95/p99 for write and recall, database size and peak memory, and indexing/consolidation throughput.

### Resource profile

The local engine should remain usable on ordinary CPU-only laptops. Background tasks must be bounded and cancellable. No GPU is required.

### Observability

Provide structured logs and optional metrics without logging memory content by default. Include operation IDs, durations, counts and error categories. Redaction is the default.

## 11. MVP acceptance criteria

A release candidate is acceptable only when:

1. A clean local installation can initialize and open a database.
2. All five memory types can be created, queried, versioned and deleted.
3. Provenance is returned for every durable memory.
4. Agent and project scope isolation passes negative tests.
5. Contradiction proposals preserve both source records.
6. Consolidation preserves source lineage.
7. Temporal queries distinguish valid time from recorded time.
8. Lexical, structured, graph and temporal retrieval work together.
9. Indexes can be rebuilt and match canonical data.
10. MCP, CLI, HTTP and Blood SDK invoke the same core semantics.
11. Crash/reopen and migration tests pass.
12. Property tests, parser/input fuzz tests, static checks and release benchmarks pass.
13. No production security claim relies on unaudited Blood TLS or crypto.

## 12. Open product decisions

- Exact supported Blood compiler version and package pinning strategy.
- Whether FTS5 capabilities in the pinned bsqlite version meet all query needs.
- Best default SQLite durability mode and checkpoint policy.
- Exact conflict detection semantics and whether deterministic rules are enabled by default.
- Vector index implementation and embedding schema.
- Export format versioning and encryption-at-rest strategy.
- Whether a future non-Blood SDK is needed beyond protocol-level clients.

These are engineering gates before production claims, not reasons to block the design documentation.
