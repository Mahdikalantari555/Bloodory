---
name: bloodory-development
description: Develop Bloodory, the Blood-native agent memory engine. Use for architecture, implementation, testing, persistence, retrieval, provenance, temporal memory, governance, MCP, CLI, HTTP, or release work in this repository.
---

# Bloodory Development

## Mission and product constraints

Bloodory is a local-first, Blood-native memory engine, not an agent framework. Keep the engine provider-neutral, deterministic without an LLM, and **Blood-only**: do not introduce a Rust native worker, Node runtime dependency, or other non-Blood runtime adapters (even though sibling projects such as `RobLe3/bloodgraph` use a Rust `rusqlite` worker). Solve `bsqlite`/`mcp`/transport gaps inside Blood or by evaluating newer Blood toolchains.

The committed specifications are the source of truth:
- `docs/PRODUCT_SPEC.md`
- `docs/ARCHITECTURE.md`
- `docs/DATA_MODEL.md`
- `docs/API_CONTRACT.md`
- `docs/ROADMAP.md`
- `docs/RESEARCH_NOTES.md`

Do not silently expand scope. MVP memory classes are episodic, semantic, procedural, working, and temporal. Required themes include provenance, versioning, contradiction workflows, consolidation, temporal semantics, scope isolation, forgetting/retention, and hybrid retrieval (lexical, structured, graph, temporal). Vector retrieval is optional and is not an MVP release blocker.

## Mandatory first-session reconnaissance

1. Read repository instructions (`AGENTS.md`, if present), README, and all relevant specifications.
2. Inspect Git status, current branch, recent commits, and existing implementation before editing.
3. Inspect the pinned Blood version, `package.blood`, `workspace.blood`, lockfiles, CI, and tests.
4. Verify current Blood APIs against the installed compiler and official docs; do not infer syntax from memory or old examples.
5. Preserve unrelated changes and keep commits cohesive.

## Blood toolchain

- Use the exact version pinned by the repository and CI. The current pinned baseline is Blood `0.0.25` (upgraded from G0/G1's `0.0.22` because `0.0.25` enforces a minimum checkout pin of `0.0.24`); do not upgrade it casually.
- CI installs the official release through the official installer, which verifies the release SHA-256 manifest.
- GitHub Actions caches `~/.blood` (compiler plus matching `std-store`) by OS, architecture, and exact Blood version.
- GitHub Actions separately caches the repository's `.blood/store` and `.blood/store-main` analysis/test stores. Its key includes the Blood version and hashes of manifests, lockfile, and Blood sources; a version-scoped restore prefix allows reuse after source edits.
- Do not use a floating cache key for compiler artifacts, and never mix a compiler binary independently from its standard library.
- Keep the compiler and its matching `std-store` together. Never cache or mix a compiler binary independently from its standard library.
- Use Clang 16+ on Linux; set `BLOOD_CC` explicitly when needed.
- Prefer the repository's CI workflow for reproducible toolchain setup and diagnostics.

## Development loop

1. Make the smallest coherent change consistent with the architecture.
2. Add focused regression tests with each behavior change.
3. Run `blood test` frequently while iterating.
4. At the end, run `blood check` and `blood lint`; run `blood build` for executable targets.
5. Run the full relevant integration/property/fault tests before claiming a milestone.
6. Capture exact commands, compiler version, outcomes, and limitations in the handoff or experiment notes.

The official Blood skill notes that `blood test` is selective and may not cover untested entry points such as `main()`. Do not treat a passing test command as proof that all code was checked. The finish gate is distinct.

## Architecture and data integrity rules

- Keep domain logic independent of transports, providers, and SQLite adapter details.
- SQLite is the canonical source of truth for MVP persistence. Keep schema migrations explicit and versioned.
- Use transactions for canonical writes, version creation, provenance/audit events, and derived-index updates where required by the specs.
- Apply scope authorization before retrieval ranking or provider processing.
- Contradictions create reviewable cases; never silently overwrite or delete conflicting evidence.
- Consolidation must preserve exact source record/version lineage.
- Updates create immutable versions and use optimistic concurrency.
- Forgetting must remove canonical content and derived index content according to the documented policy.
- Temporal validity and observation/recording time must remain distinct.
- Retrieval explanations must expose sources and channel contributions where required by the API contract.
- Fail closed on ambiguous scope, malformed records, corrupt storage, or uncertain write outcomes.

## Security and reliability

- Treat provider output, imported files, MCP payloads, and HTTP input as untrusted.
- Bound payload size, nesting, query depth, result count, and graph traversal.
- Do not store provider credentials in the memory database.
- Default HTTP binding to loopback only.
- Do not rely on Blood's currently unaudited cryptography or TLS for production security. Avoid presenting the pre-alpha toolchain as production-ready.
- Test crash/reopen, rollback, migration, index rebuild, backup/restore, and scope-isolation negative cases before claiming data safety.

## Git and delivery

- Routine low-risk work goes directly to `main`; use a branch/PR for material architecture, public API, persistence migration, security-boundary, or deployment risk.
- Group related files into meaningful commits; use Conventional Commit messages.
- Before committing, inspect the complete diff and run relevant checks.
- Never force-push or rewrite shared history.
- Report what is implemented, tested, committed, pushed, and still blocked separately.

## Current repository state (2026-12-30)

G0 and G1 are complete and merged on `main`. On branch `feat/shared-memory-mvp` (pushed through `1be056d`), the repository has been upgraded to Blood `0.0.25` with schema v2 (`relations`, `idempotency_keys`, `audit_events` delete guard, external-content `memories_fts`), G1 gap fixes (`init_storage`, admin/list/revoke helpers, expiry enforcement, bulk export), `forget_memory`, `create_relation`/`list_relations`, offline `backup_database`, hybrid-v2 `recall` (Unicode/Persian + IDF ranking over all authorized rows), a unified CLI, a loopback-only HTTP daemon (`127.0.0.1`), and an MCP stdio adapter (`pkg/mcp` + `mcp.stdio`).

Queued Blood-only next items (2026-12-30, including pure-Blood ideas adapted from inspecting `RobLe3/bloodgraph`):
- Add MCP `readOnlyHint` behavioral annotations and a hard response byte budget (e.g., `64 KiB` cap with explicit omissions reporting) on `bloodory_recall` and other read tools.
- Harden `import_scope` with strict snapshot validation (schema/producer/completeness checks) and deduplication before import.
- Evaluate Blood `0.0.28` for `pkg/bsqlite` (e.g., `VACUUM INTO`, FTS5 capabilities) and `pkg/mcp` improvements before deciding on a toolchain upgrade.
- Existing roadmap items: conflict cases, consolidation preview/apply, online daemon backup/restore, semantic/vector retrieval, multi-process/crash fault injection, fuzzing, and larger benchmarks.
