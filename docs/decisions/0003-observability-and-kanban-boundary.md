# ADR-0003: Coordination observability and optional Kanban boundary

- **Status:** Accepted
- **Date:** 2026-12-24

## Context

The Antigravity Swarm article's verified strength was coordination observability: coordinator-centered topology, per-agent context/conversation inspection, agent-to-agent messaging, message logs, and replay/GIF export. It also showed Anvil State acting as the harness-neutral ledger while Swarm exposed how agents handled locks and reviews. Hermes has per-session/delegation transcripts and Kanban events, but no unified role/message coordination graph.

**Update (2026-12-24):** Official Antigravity docs now document multiple distinct orchestration modes (Orchestrator model pairing, subagents, Boost, Swarm, Dynamic Workflows, Teamwork) and their user-facing coordination mechanics, including Swarm's shared board/verifier/monitor, Teamwork's milestone gates, and Dynamic Workflows' scripted `parallel()`/`pipeline()` agents. Low-level internals remain unspecified. See [`docs/research/antigravity-orchestration-modes.md`](../research/antigravity-orchestration-modes.md).

## Decision

1. **Coordination events** are append-only records in the Hermes Swarm sidecar keyed by task/claim/round/head with actor, role, event kind, delegation/subagent IDs, and transcript pointers. Event kinds cover claims, submissions, findings, fixes, reviews, holds, recoveries, and landings.
2. **Replay export** is read-only and generated post-hoc from sidecar events and Anvil State pointers. Private replay may retain transcript pointers; public replay strips transcripts, commands, local paths, and secrets. Replay is observability, not a scheduler.
3. **Hermes Kanban** is an optional passive mirror only:
   - Cards may project existing Anvil tasks/worktrees and comments/blackboard decisions for visibility.
   - Kanban never becomes authoritative for task status, claims, evidence, or acceptance; never direct-writes `kanban.db`; never becomes a second scheduler.
   - Mirroring is disabled unless atomic sentinel-assignee behavior is verified and dispatch-eligible ready/review cards remain non-spawnable.
   - Kanban Swarm v1 and Kanban-dispatched worker mode are deferred to M2.
4. **Hermes native workers/reviewers** in M1 are spawned by the coordinator via `delegate_task`; their per-agent transcripts remain in Hermes, with IDs bound into sidecar records and replay pointers.

## Consequences

- The design reproduces Swarm's auditability without claiming Antigravity internals or coupling to Antigravity.
- Kanban can be used later as a view, but disabling it never blocks M1 correctness.
- Replay tests use synthetic fixtures (e.g. lock conflict, verifier flags several items, lead fixes, verifier rechecks) without live model calls.
