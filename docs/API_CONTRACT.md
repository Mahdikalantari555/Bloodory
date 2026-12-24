# Bloodory API Contract

**Status:** Proposed interface contract — MVP  
**Date:** 2026-12-24

This document defines semantic operations shared by the SDK, CLI, MCP and local HTTP adapters. Wire details may evolve, but the same authorization, validation and transaction rules must apply to every interface.

## 1. API rules

- The engine is the source of truth; interfaces are thin adapters.
- Every operation has a typed success result and typed error.
- Caller identity and scope are explicit.
- Mutations support idempotency where retry ambiguity is possible.
- Content and metadata have configurable size limits.
- All timestamps are UTC.
- Responses include stable IDs and version numbers.
- Provider-generated content is validated like any other untrusted input.
- Errors must not leak content from inaccessible scopes.

## 2. Common request envelope

Conceptual request fields:

~~~json
{
  "request_id": "opaque-client-generated-id",
  "actor": {
    "agent_id": "agent-local-id"
  },
  "scope": {
    "scope_id": "project-or-agent-scope-id"
  },
  "operation": "remember",
  "payload": {}
}
~~~

The transport may encode these fields differently. The core application command must preserve the same semantics.

## 3. Core operations

### remember

Creates a new memory and initial version.

Required: scope_id, memory_type, content.  
Optional: summary, tags, valid_from, valid_to, observed_at, expires_at, confidence, importance, provenance, relations, idempotency_key.

Returns: memory_id, version=1, status and timestamps.

### recall

Searches accessible memories.

Required: query or structured filter.  
Optional: scope filters, memory types, statuses, time interval, relation traversal depth, limit, cursor, retrieval channels, explanation flag.

Returns: ordered result list. Each result includes memory ID, version, type, scope, content/summary, temporal fields, provenance summary and retrieval score components.

### get

Fetches one memory by ID, optionally at a specific version or historical time. Access is checked before returning any content.

### update

Creates a new immutable version. Requires memory_id, changes and expected_version. A stale expected version returns VERSION_CONFLICT.

### relate

Creates a typed relation between two accessible memories. Relation vocabulary is validated. Duplicate behavior must be deterministic and documented.

### conflicts.list / conflicts.resolve

Lists reviewable conflict cases and resolves one with an explicit decision. Resolution records actor, timestamp, rationale and selected outcome. It does not silently erase the non-selected claim.

### consolidate.preview / consolidate.apply

Preview returns a proposed derived memory and exact source version list. Apply requires a preview ID or explicit source versions and an approval decision. Revalidation occurs before write to prevent applying against changed sources.

### forget

Deletes one memory, a scope or a selected set under an explicit deletion policy. The response reports active-database deletion and separately identifies backups/exports that are outside the operation's control.

### export / backup / restore

Export is a portable logical representation with schema version and integrity metadata. Backup uses a consistent SQLite-aware snapshot. Restore validates schema, integrity and version compatibility before making data active.

## 4. MCP surface

MCP is an adapter, not the domain model. Initial transport is stdio. The implementation must follow the official MCP protocol version supported at implementation time, including initialization/negotiation, capability declaration, tool discovery, tool calls, errors and shutdown behavior.

Proposed tools (names are provisional):

| Tool | Purpose | Mutating |
|---|---|---:|
| bloodory_remember | Store a memory with type, scope and provenance | Yes |
| bloodory_recall | Hybrid retrieval over authorized scopes | No |
| bloodory_get | Fetch a memory/version | No |
| bloodory_update | Append a new version | Yes |
| bloodory_relate | Create a typed relationship | Yes |
| bloodory_list_conflicts | List conflict cases | No |
| bloodory_resolve_conflict | Record a resolution | Yes |
| bloodory_consolidate_preview | Propose a consolidation | No |
| bloodory_consolidate_apply | Apply an approved consolidation | Yes |
| bloodory_forget | Delete memory under explicit policy | Yes |

Tool descriptions must explain that stored content is untrusted data. Mutating tools must expose scope and actor identity clearly. Avoid a generic unrestricted SQL tool.

MCP resources may expose read-only memory references or scope summaries. Resource URIs must not allow bypassing authorization. Prompt templates are optional and not required for the MVP.

### Transport

- stdio only for the initial MCP server;
- no HTTP/SSE MCP transport in MVP;
- JSON-RPC framing and process lifecycle are implemented by the adapter;
- use Blood's jsonrpc package only after validating the exact current API and required MCP message behavior.

The official JSON-RPC package is transport-independent and synchronous/sans-I/O; it does not implement MCP negotiation or transport framing for Bloodory.

## 5. CLI surface

Proposed command tree:

~~~text
bloodory init [--db PATH]
bloodory status [--json]
bloodory agent add NAME
bloodory scope create --kind KIND --name NAME [--parent ID]
bloodory remember --type TYPE --scope ID [--content TEXT | --file PATH]
bloodory recall QUERY [--scope ID] [--type TYPE] [--limit N] [--explain]
bloodory get MEMORY_ID [--version N]
bloodory update MEMORY_ID --expected-version N
bloodory relate FROM_ID TO_ID --type RELATION
bloodory conflicts list [--scope ID]
bloodory conflicts resolve CONFLICT_ID --decision DECISION
bloodory consolidate preview --scope ID
bloodory consolidate apply PREVIEW_ID
bloodory forget MEMORY_ID [--policy POLICY]
bloodory export --out PATH [--scope ID]
bloodory backup --out PATH
bloodory restore PATH --dry-run
bloodory index rebuild [--verify]
bloodory doctor
~~~

CLI rules:
- human-readable output by default;
- --json for machine-readable output;
- destructive commands require explicit target and policy;
- no implicit broad deletion;
- exit codes distinguish validation, not-found, conflict, permission, storage and internal errors;
- stdin/file content is size-limited and treated as untrusted data.

## 6. Local HTTP API

HTTP is for local integration and automation. Bind to loopback by default. Do not provide a supported public-network deployment mode in MVP.

Proposed endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/health | Health and schema status |
| GET | /v1/status | Engine version and storage status |
| POST | /v1/memories | Remember |
| POST | /v1/recall | Recall |
| GET | /v1/memories/{id} | Get |
| PATCH | /v1/memories/{id} | Append version |
| POST | /v1/relations | Create relation |
| GET | /v1/conflicts | List conflicts |
| POST | /v1/conflicts/{id}/resolve | Resolve conflict |
| POST | /v1/consolidations/preview | Preview |
| POST | /v1/consolidations/{id}/apply | Apply |
| DELETE | /v1/memories/{id} | Forget |
| POST | /v1/export | Export |
| POST | /v1/backup | Backup |

All mutating requests should accept an idempotency key. Apply strict request body limits and return structured errors with stable error codes. HTTP routes must call the same application services as MCP and CLI.

## 7. Error taxonomy

Initial stable error categories:

- INVALID_ARGUMENT
- INVALID_MEMORY_TYPE
- NOT_FOUND
- PERMISSION_DENIED
- VERSION_CONFLICT
- SCOPE_CONFLICT
- RELATION_INVALID
- CONFLICT_CASE_NOT_RESOLVABLE
- PAYLOAD_TOO_LARGE
- UNSUPPORTED_OPERATION
- STORAGE_BUSY
- STORAGE_CORRUPT
- COMMIT_OUTCOME_UNKNOWN
- MIGRATION_FAILED
- PROVIDER_UNAVAILABLE
- PROVIDER_INVALID_OUTPUT
- INTERNAL_ERROR

Do not expose raw SQL, filesystem paths, secrets or inaccessible content in public error messages. Diagnostic logs may include safe operation IDs and internal error categories.

## 8. SDK contract

The first SDK is the native Blood API. It should expose typed request/response structures and typed failures, not raw JSON strings or transport-specific objects.

Conceptual interface:

~~~text
MemoryEngine.open(config) -> Engine
Engine.remember(command) -> MemoryReceipt
Engine.recall(query) -> RecallResult
Engine.get(id, selector) -> Memory
Engine.update(command) -> MemoryReceipt
Engine.forget(command) -> ForgetReceipt
Engine.close() -> Result
~~~

These names are conceptual, not verified Blood declarations. The implementation must follow current Blood ownership and linear-resource conventions. Engine handles, transactions and database resources must be consumed/closed correctly.

A Python or TypeScript SDK is not required for MVP. Other languages can initially integrate through MCP or HTTP; a separate SDK is justified only by demonstrated demand.

## 9. Protocol and compatibility

- Version the HTTP API under /v1.
- Include schema version in exports.
- Keep MCP tool schemas backward-compatible within a documented release line.
- Do not expose SQLite rowids as public IDs.
- Document deprecations and migration steps.
- Pin the MCP protocol revision used by each release.
- Keep model/provider names out of canonical API semantics where possible.
