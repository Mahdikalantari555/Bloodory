# Bloodory Data Model

**Status:** G1 canonical store complete (2026-12-24)  
**Date:** 2026-12-24

This document defines the canonical relational model for the MVP. SQL snippets are illustrative design DDL, not a claim that the current Blood compiler or bsqlite accepts every statement exactly as written. Validate every migration against the pinned toolchain and bsqlite feature set.

## 1. Modeling rules

- Canonical records live in relational tables.
- Every durable mutation has provenance and a version.
- Version history is append-only until explicit deletion/retention.
- Current-state columns are projections for efficient reads.
- Relationships are explicit and typed.
- Valid time and recorded time are distinct.
- Scope authorization is checked before retrieval.
- Derived records retain lineage to their source versions.

Use opaque stable IDs (UUIDv7 or another documented sortable ID format). Do not rely on SQLite rowids as public identifiers.

## 2. Core entities

- **Scope:** visibility boundary: instance, user, project, agent or session. G1 implements explicit per-scope grants; parent-child relationships do not implicitly inherit access. Default access is deny.
- **Agent:** logical local caller identity. It is not a cryptographic credential. The interface adapter must establish which agent identity is making a request.
- **Memory:** current projection of a memory item: type, content, scope, lifecycle status, current version, temporal fields and ranking metadata.
- **MemoryVersion:** immutable snapshot of a memory at a point in recorded time. An update creates a new version instead of mutating history.
- **Provenance:** describes where a memory or version came from and how it was produced.
- **Relation:** typed directed edge between memories or entities. Initial types include supports, contradicts, derived_from, supersedes, related_to and references.
- **ConflictCase:** reviewable set of potentially conflicting claims. A conflict case never deletes or overwrites its members by itself.
- **AuditEvent:** structured record of an operation. It should not duplicate sensitive memory content.
- **Embedding:** optional metadata for a vector representation: provider, model, model version, dimensions, normalization and payload reference. Actual vector storage/index is deferred until selected.

## 3. Proposed schema

The following is the conceptual SQLite DDL. The pinned Blood 0.0.22 implementation is being adapted and tested against the supported bsqlite subset. The actual `sql.migrate` runner creates `schema_migrations(version, name, checksum)`; it does not store `applied_at_ms`.

~~~sql
CREATE TABLE schema_migrations (
  version INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  checksum TEXT NOT NULL,
);

CREATE TABLE agents (
  agent_id TEXT PRIMARY KEY,
  display_name TEXT NOT NULL,
  created_at_ms INTEGER NOT NULL,
  disabled_at_ms INTEGER
);

CREATE TABLE scopes (
  scope_id TEXT PRIMARY KEY,
  kind TEXT NOT NULL CHECK (kind IN ('instance','user','project','agent','session')),
  parent_scope_id TEXT REFERENCES scopes(scope_id),
  owner_agent_id TEXT NOT NULL REFERENCES agents(agent_id),
  display_name TEXT NOT NULL,
  created_at_ms INTEGER NOT NULL,
  expires_at_ms INTEGER
);


CREATE TABLE scope_access (
  scope_id TEXT NOT NULL REFERENCES scopes(scope_id) ON DELETE CASCADE,
  agent_id TEXT NOT NULL REFERENCES agents(agent_id) ON DELETE CASCADE,
  can_read INTEGER NOT NULL CHECK (can_read IN (0,1)),
  can_write INTEGER NOT NULL CHECK (can_write IN (0,1)),
  can_admin INTEGER NOT NULL CHECK (can_admin IN (0,1)),
  granted_at_ms INTEGER NOT NULL,
  granted_by_agent_id TEXT NOT NULL REFERENCES agents(agent_id),
  PRIMARY KEY(scope_id, agent_id),
  CHECK (can_write = 0 OR can_read = 1),
  CHECK (can_admin = 0 OR (can_read = 1 AND can_write = 1))
);

CREATE TABLE memories (
  memory_pk INTEGER PRIMARY KEY,
  memory_id TEXT NOT NULL UNIQUE,
  scope_id TEXT NOT NULL REFERENCES scopes(scope_id),
  created_by_agent_id TEXT REFERENCES agents(agent_id),
  memory_type TEXT NOT NULL CHECK (
    memory_type IN ('episodic','semantic','procedural','working','temporal')
  ),
  status TEXT NOT NULL CHECK (
    status IN ('active','superseded','archived','expired','pending_review')
  ),
  content TEXT NOT NULL,
  summary TEXT CHECK (summary IS NULL OR length(summary) <= 16384),
  current_version INTEGER NOT NULL,
  confidence REAL CHECK (confidence IS NULL OR (confidence >= 0 AND confidence <= 1)),
  importance REAL CHECK (importance IS NULL OR (importance >= 0 AND importance <= 1)),
  valid_from_ms INTEGER,
  valid_to_ms INTEGER,
  observed_at_ms INTEGER,
  created_at_ms INTEGER NOT NULL,
  updated_at_ms INTEGER NOT NULL,
  expires_at_ms INTEGER,
  deleted_at_ms INTEGER,
  CHECK (valid_to_ms IS NULL OR valid_from_ms IS NULL OR valid_to_ms >= valid_from_ms)
);

CREATE INDEX memories_scope_type_status
  ON memories(scope_id, memory_type, status);
CREATE INDEX memories_valid_time
  ON memories(valid_from_ms, valid_to_ms);
CREATE INDEX memories_expiry
  ON memories(expires_at_ms) WHERE expires_at_ms IS NOT NULL;

CREATE TABLE memory_versions (
  memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
  version INTEGER NOT NULL,
  content TEXT NOT NULL CHECK (length(content) BETWEEN 1 AND 1000000),
  summary TEXT CHECK (summary IS NULL OR length(summary) <= 16384),
  metadata_json TEXT NOT NULL CHECK (length(metadata_json) <= 65536),
  recorded_at_ms INTEGER NOT NULL,
  recorded_by_agent_id TEXT REFERENCES agents(agent_id),
  change_reason TEXT CHECK (change_reason IS NULL OR length(change_reason) <= 2048),
  PRIMARY KEY(memory_id, version)
);

CREATE TABLE provenance (
  provenance_id TEXT PRIMARY KEY,
  memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
  memory_version INTEGER NOT NULL,
  source_kind TEXT NOT NULL CHECK (length(source_kind) BETWEEN 1 AND 64),
  source_ref TEXT CHECK (source_ref IS NULL OR length(source_ref) <= 4096),
  source_label TEXT CHECK (source_label IS NULL OR length(source_label) <= 512),
  source_timestamp_ms INTEGER,
  extraction_method TEXT,
  provider_name TEXT,
  provider_model TEXT,
  metadata_json TEXT NOT NULL CHECK (length(metadata_json) <= 65536),
  created_at_ms INTEGER NOT NULL,
  FOREIGN KEY(memory_id, memory_version)
    REFERENCES memory_versions(memory_id, version) ON DELETE CASCADE
);

CREATE TABLE relations (
  relation_id TEXT PRIMARY KEY,
  from_memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
  to_memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
  relation_type TEXT NOT NULL,
  weight REAL,
  created_at_ms INTEGER NOT NULL,
  created_by_agent_id TEXT REFERENCES agents(agent_id),
  metadata_json TEXT NOT NULL,
  CHECK (from_memory_id <> to_memory_id)
);

CREATE INDEX relations_from_type ON relations(from_memory_id, relation_type);
CREATE INDEX relations_to_type ON relations(to_memory_id, relation_type);

CREATE TABLE conflict_cases (
  conflict_id TEXT PRIMARY KEY,
  scope_id TEXT NOT NULL REFERENCES scopes(scope_id),
  status TEXT NOT NULL CHECK (
    status IN ('open','resolved','dismissed','superseded')
  ),
  rationale TEXT NOT NULL,
  resolution_memory_id TEXT REFERENCES memories(memory_id),
  created_at_ms INTEGER NOT NULL,
  updated_at_ms INTEGER NOT NULL,
  resolved_at_ms INTEGER
);

CREATE TABLE conflict_members (
  conflict_id TEXT NOT NULL REFERENCES conflict_cases(conflict_id) ON DELETE CASCADE,
  memory_id TEXT NOT NULL REFERENCES memories(memory_id) ON DELETE CASCADE,
  memory_version INTEGER NOT NULL,
  member_role TEXT NOT NULL,
  PRIMARY KEY(conflict_id, memory_id, memory_version),
  FOREIGN KEY(memory_id, memory_version)
    REFERENCES memory_versions(memory_id, version) ON DELETE CASCADE
);

CREATE TABLE audit_events (
  event_id TEXT PRIMARY KEY,
  operation_id TEXT NOT NULL,
  actor_agent_id TEXT REFERENCES agents(agent_id),
  scope_id TEXT REFERENCES scopes(scope_id),
  event_type TEXT NOT NULL,
  target_id TEXT,
  target_version INTEGER,
  outcome TEXT NOT NULL,
  occurred_at_ms INTEGER NOT NULL,
  metadata_json TEXT NOT NULL
);

CREATE TABLE index_jobs (
  job_id TEXT PRIMARY KEY,
  target_id TEXT NOT NULL,
  target_version INTEGER NOT NULL,
  job_type TEXT NOT NULL,
  status TEXT NOT NULL,
  attempts INTEGER NOT NULL DEFAULT 0,
  created_at_ms INTEGER NOT NULL,
  updated_at_ms INTEGER NOT NULL,
  last_error_code TEXT
);
~~~

### FTS5 index

Preferred initial design is an external-content FTS5 table over the current memory projection, with triggers or explicit transactional maintenance. Conceptual definition:

~~~sql
CREATE VIRTUAL TABLE memory_fts USING fts5(
  content,
  summary,
  content='memories',
  content_rowid='memory_pk',
  tokenize='unicode61'
);
~~~

The bsqlite README documents FTS5 support with specific constraints: supported configurations include default content-bearing, contentless and external-content tables, with a limited tokenizer/options set; several FTS5 options such as prefix indexes are unsupported. Verify exact syntax, triggers and query behavior in integration tests before adopting this DDL.

## 4. Temporal semantics

Two time axes are mandatory:

- valid_from_ms / valid_to_ms: the interval during which the claim is considered true in the modeled world;
- recorded_at_ms: when Bloodory stored that version.

observed_at_ms records when the source observation occurred, which may differ from both.

All timestamps are UTC. A null end time means open-ended, not unknown. Unknown start time remains null and must not be fabricated.

A later version does not automatically mean a fact became true later. Version time and valid time are separate.

## 5. Versioning invariants

1. Version numbers start at 1 and increase monotonically per memory.
2. A version row is immutable.
3. Updating content creates the next version and updates memories.current_version in one transaction.
4. A caller may provide expected_version; mismatch returns a concurrency conflict.
5. Provenance attaches to an exact memory version.
6. Consolidated memories identify the exact source versions used.
7. Historical retrieval must specify whether it asks for recorded-time or valid-time history.

## 6. Relationship semantics

| Relation | Direction | Meaning |
|---|---|---|
| supports | source → target | Evidence supports the target claim |
| contradicts | source → target | Claims may be incompatible |
| derived_from | derived → source | Derived memory lineage |
| supersedes | new → old | New claim replaces old in a defined context |
| related_to | symmetric by convention | Semantic association |
| references | source → target | Explicit reference |

Do not infer transitivity for these relations unless a future specification explicitly defines it. A relation edge is evidence of a recorded relationship, not necessarily proof that the underlying claims are true.

## 7. Consolidation lineage

A consolidated memory must link to all source memory versions through derived_from relations or a dedicated lineage table. The consolidation operation should store:
- operation ID;
- exact source IDs and versions;
- strategy/version;
- provider/model metadata if a provider was used;
- human/agent approval state;
- resulting memory ID/version.

If a source version is later deleted, the product must define whether the derived memory is also deleted, redacted or retained with a broken-lineage marker. This is an open retention-policy decision.

## 8. Deletion and retention

Deletion is a data lifecycle operation, not just a status update.

A forget operation must:
- verify scope authorization;
- delete canonical content and versions according to the requested scope;
- remove FTS and vector representations;
- handle derived records and relations according to explicit cascade policy;
- avoid retaining content in audit metadata;
- return the exact deletion scope and any copies that cannot be affected (for example backups).

Expired records may first become expired and later be physically purged by a deterministic maintenance operation. Working/session memories should have bounded default retention.

## 9. Migration policy

- migrations are ordered and immutable after release;
- each migration has a checksum;
- migration execution is serialized;
- migration runs in a transaction when the underlying DDL supports it;
- startup refuses unknown newer schema versions;
- migration tests start from every supported prior schema;
- backup is recommended before destructive migration;
- migration failure must leave the database either at the old valid version or in an explicitly recoverable state.

## 10. Schema questions to resolve in implementation

- exact ID format and collision strategy;
- whether scope inheritance is stored as closure rows or resolved recursively;
- whether FTS triggers are supported reliably by the pinned bsqlite release;
- whether metadata_json should be normalized for frequently filtered fields;
- conflict member version retention behavior;
- exact cascade semantics for derived memories;
- whether content encryption is required for the first public release.


## 11. G1 implementation status

The first G1 migration is implemented in `src/schema.blood` and uses Blood's built-in checksummed `sql.migrate` runner. The migration is numbered and immutable after it is accepted; subsequent schema changes must append a new migration.

Schema v1 currently creates `agents`, `scopes`, `scope_access`, `memories`, `memory_versions`, `provenance` and `audit_events`. It includes foreign keys, type/status constraints, temporal interval checks and lookup indexes. Relation, conflict, index-job and embedding tables remain in the conceptual target schema and will be introduced with their implementing roadmap phases.

Scope authorization is explicit per scope. The scope creator receives read/write/admin grants. Grant changes require an active administrator. The scope owner retains read/write/admin access and cannot be downgraded through the grant API. Parent-child relationships do not implicitly inherit access. Local agent IDs are logical identities, not authentication credentials.

Implemented API surface:
- `src/store.blood`: agent registration, scope creation, explicit read/write grants, remember/get/list/update, immutable version reads, provenance and content-free audit events;
- `src/portable.blood`: deterministic `export_scope` and validated, transactional `import_scope`.

G1 verification is complete on the pinned Blood 0.0.22 toolchain. The CI suite covers migration idempotency/checksum drift/rollback, relational constraints, scope isolation and owner protections, optimistic version conflicts, immutable history, malformed metadata, file-backed close/reopen, deterministic export, import round-trip and malformed-import rejection. The final CI run passed all 15 executed tests, `blood check`, `blood lint src` and the executable build.

### Portable scope format v1

The portable JSON envelope contains `format = "bloodory.scope-export"`, `schema_version = 1`, the source scope ID and an ordered array of current memory projections. Each memory contains its complete immutable version history and provenance rows. Memory order is by memory ID; versions are ascending; provenance is ordered by version and provenance ID. No export timestamp is added, so repeated exports of unchanged canonical state are byte-stable.

Import targets an existing writable scope and validates the complete envelope before opening its write transaction. The payload is capped at 16 MiB, with limits on memory, version and provenance counts and per-field lengths. Import is atomic. Database-local memory/provenance IDs are regenerated, and original author identities are mapped to the importing actor because those identities may not exist in the destination database. Version numbers, content, metadata and source timestamps are preserved. Audit events record the import operation; audit history itself is not part of the portable memory snapshot.

The v1 schema is the first released schema. Migration coverage therefore starts from an empty database; compatibility from an earlier released schema is not applicable yet.
