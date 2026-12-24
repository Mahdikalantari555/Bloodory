# Bloodory Data Model

**Status:** G1 implementation in progress  
**Date:** 2026-12-24

This document defines the canonical relational model for the MVP. The conceptual schema below is implemented incrementally and validated against the pinned Blood 0.0.22 / bsqlite feature set.

## 1. Modeling rules

- Canonical records live in relational tables.
- Every durable memory mutation has provenance and a version.
- Version history is append-only until explicit deletion/retention.
- Current-state columns are projections for efficient reads.
- Relationships are explicit and typed.
- Valid time and recorded time are distinct.
- Scope authorization is checked before retrieval.
- Derived records retain lineage to their exact source versions.
- Public IDs are opaque UUIDv7 strings; SQLite rowids remain internal.

## 2. Scope access decision

G1 implements explicit per-scope access grants in `scope_access`. Each grant records read, write and administrative permissions. Creating a scope grants its creator all three permissions. Parent-child relationships do **not** implicitly inherit access; every scope requires its own grant. This is intentionally stricter than implicit hierarchy inheritance and supports default-deny isolation.

The local agent ID is a logical caller identity, not authentication. A future interface adapter must establish the actor identity before invoking the engine.

## 3. Implemented G1 schema v1

The first immutable migration is defined in `src/schema.blood` and applied through Blood's pinned `sql.migrate` API. That runner creates `schema_migrations(version, name, checksum)`, verifies SHA-256 checksums for applied versions, refuses checksum drift, and applies each migration inside its own immediate transaction. It does not expose an `applied_at_ms` column; migration timing remains outside the canonical schema.

Implemented tables:

- `agents`
- `scopes`
- `scope_access`
- `memories`
- `memory_versions`
- `provenance`
- `audit_events`

The migration includes relational constraints and indexes for scope/type/status, parent scopes, explicit access grants, temporal ranges, expiry, version lineage, provenance and audit lookup. No FTS, conflict, relation, retention or consolidation behavior is claimed in this first G1 slice; those belong to later gates.

## 4. Core entities and next implementation

- **Agent:** local logical caller identity.
- **Scope:** instance, user, project, agent or session visibility boundary.
- **Memory:** current projection of a memory item.
- **MemoryVersion:** immutable snapshot at recorded time.
- **Provenance:** source metadata attached to an exact memory version.
- **AuditEvent:** content-free operation metadata.

The remaining G1 implementation adds validated domain types, agent/scope operations, memory CRUD, immutable version append, provenance writes and export/import draft.

## 5. Temporal semantics

Two time axes are mandatory:

- valid time: when a claim is considered true in the modeled world;
- recorded time: when Bloodory stored that version.

`observed_at_ms` records when the source observation occurred, which may differ from both. All persisted timestamps are UTC epoch milliseconds. A null end time means open-ended; unknown start time remains null.

## 6. Versioning invariants

1. Version numbers start at 1 and increase monotonically per memory.
2. A version row is immutable.
3. Updating content creates the next version and updates `memories.current_version` in one transaction.
4. A caller provides `expected_version`; mismatch returns a concurrency conflict.
5. Provenance attaches to an exact memory version.
6. Historical retrieval identifies a memory and version explicitly.

## 7. Migration policy

- migrations are ordered and immutable after release;
- each migration has a SHA-256 checksum;
- migration execution is serialized;
- each migration runs in a transaction using the pinned `sql.migrate` implementation;
- startup refuses unknown newer schema versions through migration preflight;
- migration tests cover empty databases, idempotency, checksum drift and rollback;
- new schema changes append a migration; never edit an applied migration.

## 8. Deferred schema entities

Relations, conflict cases, conflict members, index jobs and embeddings remain specified but are not part of schema v1. They will be added in the phase that implements their behavior, preserving focused migrations and tests.
