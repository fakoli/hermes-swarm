# ADR-0001: Standalone repository and direct Anvil State-RS boundary

- **Status:** Accepted
- **Date:** 2026-12-24
- **Repository:** `fakoli/hermes-swarm`

## Context

The coordination model behind the Antigravity Swarm article and `anvil-swarm` was studied and mapped onto Hermes primitives. Anvil State-RS already owns project truth — PRDs, tasks, claims/leases, clean-copy evidence, review decisions, event log — and is designed to remain harness-neutral. Hermes has coordination primitives (`delegate_task`, Kanban, worktrees, hooks, `/review`) but lacks a complete frozen-head evidence/review/delivery gate.

We need a standalone place to build the Hermes-side coordinator and deterministic gate tooling without modifying Hermes core or forking Anvil State-RS.

## Decision

1. Create **`fakoli/hermes-swarm`** as a standalone repository with its own design docs, skill, deterministic CLI/gate tooling, and tests.
2. Integrate **directly with Anvil State-RS** through its official public interfaces:
   - M1 primary: `anvil-rs --cwd <repo> ... --json` CLI contract.
   - Optional later adapter: `anvil-rs mcp` stdio server.
   - Central hub compatibility follows upstream behavior; Hermes Swarm must fail closed when unreachable.
3. Do **not**:
   - vendor, fork, or copy Anvil State-RS or the `anvil-swarm` skill;
   - read/write `.anvil-rs/state.db`, `events.jsonl`, or Hermes `kanban.db` directly;
   - use Hermes Kanban as a second scheduler or acceptance authority;
   - clone Antigravity's client or invent its unknown internals.
4. Keep Anvil State-RS authoritative for project state. Hermes Swarm sidecar owns only coordination metadata, snapshots, gate provenance, grants, and replay records; conflict with live Anvil State fails closed.
5. Hermes Swarm M1 uses Hermes coordinator `delegate_task` workers/reviewers; Kanban is optional passive mirror only if atomic sentinel-assignee support is verified; Kanban Swarm v1 is deferred to M2.
6. No Hermes core or configuration changes are part of M1.

## Consequences

- Hermes Swarm can evolve independently while consuming a pinned, tested Anvil State-RS interface.
- Any Anvil interface/schema change requires re-running the pre-build checklist and updating the pinned contract.
- Testing must include contract checks against a pinned `anvil-rs` and fail-closed tests for missing/ambiguous fields.
- Upstream contributions to Anvil State-RS (e.g. Hermes install target or hook adapter) are separate decisions and require explicit authorization.
