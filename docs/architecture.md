# Hermes Swarm architecture

## 1. Purpose and boundaries

Hermes Swarm reproduces, in Hermes, the useful coordination model behind the Antigravity Swarm article and `anvil-swarm`:

- coordinator-centered parallel work;
- a durable, inspectable board with per-agent ownership;
- explicit claims/leases and isolated worktrees;
- clean-copy acceptance evidence;
- independent review gates that check the worker's claims;
- bounded, shared capacity;
- crash/split-brain recovery that fails closed rather than silently adopting work;
- read-only coordination replay for auditing.

The verified article establishes Swarm's = coordination visibility/log/replay and inter-agent messaging surface; Antigravity-native scheduler/storage/spawn internals are unknown and are not claimed. The verified `anvil-swarm` skill establishes the coordinator workflow; Anvil State-RS establishes the authoritative project-state engine.

This repository is standalone. It is not an Antigravity clone, not a fork of Hermes, and not a fork/vendor copy of Anvil State-RS.

## 2. System components

```mermaid
flowchart LR
  O[Operator / human decisions] --> H[Hermes coordinator]
  H --> S[hermes-swarm CLI / gate tool]
  S -->|CLI JSON; MCP optional later| A[anvil-rs]
  A --> L[(Anvil State event log + SQLite projection)]
  S --> G[Git repo + isolated worktrees]
  H --> R[anvil-review background subprocess]
  H --> V[3 independent reviewer delegates]
  H --> W[Builder/fixer delegate_task workers]
  S --> K[Optional passive Kanban mirror]
  S --> E[Read-only coordination replay exporter]
```

| Component | Responsibility | Owns? |
|---|---|---|
| Hermes coordinator skill | Runs the workflow in the main Hermes conversation; spawns workers/reviewers; steers and reconciles | Conversation + delegation lifecycle only |
| `hermes-swarm` deterministic CLI/gate tool | Preview board, claims wrapper, worktree/snapshot/evidence checks, review provenance, frozen-head gate, grants, replay | Sidecar coordination state only |
| Anvil State-RS (`anvil-rs`) | PRDs/revisions, tasks/dependencies/waves, claims/leases/generations, packets, clean-copy proofs, review decisions, event log | Authoritative project state |
| Git repository/worktrees | Actual implementation, commits, trees, fast-forward/rebase integration | Source and history |
| `anvil-review` | Harness-neutral adversarial review subprocess | Its own review artifacts |
| Hermes Kanban | Optional visibility mirror / passive card projection | Hermes-local board only; never scheduler authority |

## 3. Direct Anvil State-RS integration

M1 integrates directly with the official `anvil-rs` surfaces, not through a copied skill or private database access.

### 3.1 Transport

1. **Primary (M1):** invoke `anvil-rs --cwd <repo> ... --json` as a subprocess. Parse the documented canonical JSON envelope and fail closed on parse errors, schema mismatch, non-canonical output, or ambiguity.
2. **Optional later adapter:** `anvil-rs mcp` stdio server. It exposes the same domain operations for agent clients; a Hermes MCP adapter can be added after M1 contract verification.
3. **No direct DB edits:** never write `.anvil-rs/state.db` or `events.jsonl`. Anvil State itself locks, verifies event/DB heads, appends events, and projects SQLite.
4. **Central Hub compatibility:** Anvil State-RS supports forwarding CLI/MCP through its central hub; Hermes Swarm must use the configured `anvil-rs` path, fail closed when the Hub is unreachable, and not create fallback local state.

### 3.2 Contract verification

Before M1 coding, verify the installed `anvil-rs` version and exact JSON fields for every command used. The design baseline is `anvil-rs` 0.1.0; see [`docs/checklists/pre-build-interface-verification.md`](checklists/pre-build-interface-verification.md). No compatibility claim is made until that checklist is complete. Full details are in [`docs/anvil-state-integration.md`](anvil-state-integration.md).

## 4. State ownership and coordination model

### 4.1 Anvil State owns project truth

Anvil State owns:

- approved PRD revisions and digests;
- tasks, dependencies, conflict groups, waves;
- claims/leases/generations and ownership;
- work packets and allowed paths;
- clean-copy verification evidence;
- review decisions and landed commits;
- the event log and hook state.

Hermes Swarm never overrides an Anvil refusal by writing around it. If live Anvil State is ambiguous or differs from the sidecar, fail closed and hold.

### 4.2 Sidecar owns coordination metadata and gate artifacts

The per-repo sidecar SQLite database under `$HERMES_SWARM_STATE_DIR` records:

- coordinator lease/mode and run manifest;
- Hermes-side claim metadata: claim ID, actor, generation, coordinator session, delegation/subagent/transcript bindings, round, sync state, approved head, claim state, cleanup status;
- exact-tree frozen snapshots and manifests;
- per-role correlation tokens and reset epochs;
- review records/retry events and verdict provenance;
- single-use grants (hashed), sidecar landing receipts, replay events.

The sidecar is **not** a parallel task tracker. Its records point to and are validated against live Anvil State before any gate or delivery action.

### 4.3 Claim and work lifecycle

```text
board/preflight -> claim -> bind-worker -> execute -> submit (clean-copy proof)
  -> freeze (exact-tree snapshot) -> review-prep (anvil-review)
  -> three independent angle reviewers -> record verdicts -> check-gate
  -> awaiting_delivery -> deliver land (Case A fast-forward) or rework
```

- Claim TTL defaults to 900 seconds, configurable up to an operator cap aligned to the Anvil lease ceiling (14,400s). Heartbeats run every 60 seconds; blocking delegate batches use pre-batch TTL extension as sole keepalive; `submit` and `review-prep` run internal heartbeat loops.
- Claim states: `active`, `awaiting_delivery`, `held`, `landed`, `terminated`.
- `heartbeat` and `rework-round` allow `{active, awaiting_delivery}`; other claim-scoped Execute mutating commands require `active`.
- Review exhaustion/refusal is an operational hold only; `claim_state` stays `active` and requires operator `review-reset` or Type 2 release + fresh claim.
- Case A (`main` unchanged, fast-forward eligible) is the only landing path in M1. Case C (`main` advanced) requires a new rework round, rebase by a bound fixer, `sync-base`, fresh clean-copy evidence, fresh `anvil-review`, and all three angle reviews on the new head.

## 5. Authority model

| Mode | Who | Allowed | Forbidden |
|---|---|---|---|
| Preview | Coordinator or operator | Read-only board, status/list/show/packet, conflicts, replay read | All mutations, claim/lease changes, snapshots, grants, telemetry writes |
| Execute | Hermes coordinator with live matching lease | Board, claim wrapper, bind-worker, rework-round, sync-base, submit, freeze, review-prep, record/check gate, reconcile | Delivery decisions, Anvil acceptance/landing, operator administration |
| Delivery | Hermes coordinator with bound active lease **or** operator shell with no active Execute lease, plus a single-use operator-minted grant | Exact granted `deliver land` (Case A only), `record-landing`, `terminate-decision`, `review-reset` | Ungranted/mismatched actions, Case C landing, operator actions from delegated children |

Human-only decisions include PRD approval/revision/re-approval, mode escalation, creating manifests/activation tokens/Delivery grants, force release/override, publishing branches/PRs/post reviews, terminal decisions, and final validation. Operator shell fails closed while an active Execute lease exists; operator-only commands reject `$HERMES_SESSION_ID`.

## 6. Evidence and review gate

- **Clean-copy proof:** `submit` requires a clean committed worktree and a fresh, claim-bound clean-copy check; evidence is bound to head/tree/base/PRD revision/round/claim.
- **Exact-tree snapshot:** `freeze` materializes the tree directly from the exact git tree object (no `.gitattributes` export filters or smudge/subst), verifies paths/modes/symlinks/blob hashes against `tree_sha`, fails closed on submodule/gitlink entries, seals read-only, and records a manifest.
- **Four-role gate:** `anvil-review` clean Approve with zero blockers/`should_fix`, plus three distinct independent reviewers for:
  1. behavior/tests;
  2. security/concurrency;
  3. design/PRD fidelity.
- All four verdicts must bind the same frozen head/tree/PRD round; authors cannot review their own work; coordinator/duplicate/prior-round reviewers are rejected. A changed head invalidates all prior verdicts.
- Reviews are fail-closed: `error`, `timeout`, `refused`, unknown, or ambiguous output is not approval. Retry cap is max 2 retries (3 attempts) for `error`/`timeout` only; `refused` is immediately terminal.
- Reset after terminal transient review failure uses an operator-minted Type 2 `review-reset` grant, an active owning coordinator session, `claim_state == active`, and per-role `reset_epoch`; completed approvals on the unchanged frozen snapshot are preserved, and reset fails closed if any role already has active completed `changes`.

## 7. Capacity and concurrency

- Keep Hermes's `delegation.max_concurrent_children` unchanged (currently 3); the coordinator/reviewers share one local-inference budget.
- Build phase: up to three builders when no review batch is pending; drain before review.
- `anvil-review` runs alone as a background subprocess (it does not consume delegation slots).
- Three independent reviewers are dispatched as one intact batch only when three delegation slots are free; never launch a partial angle set.
- Fix phase: one writer per rejected task; remaining slots may run ready, dependency-satisfied builders; builders drain before review.
- Overlapping files/crates/contracts serialize by dependency order or coordinator lock table; never `--force`.
- M1 uses coordinator `delegate_task` only. Kanban-dispatched worker mode and Kanban Swarm v1 are deferred to M2.

## 8. Crash and split-brain recovery

- `reconcile` is scoped to non-terminal sidecar claims (`active`, `awaiting_delivery`, `held`) plus live Anvil Hermes claims missing a sidecar row; terminal `landed`/`terminated` rows are skipped unless live Anvil still reports an active claim (anomaly hold).
- Dead-session branches `(1)` approved head already an ancestor of `main` -> `held` with reason `pending_record_landing`, recovered only by Type 3 `record-landing`; `(2)` `awaiting_delivery` with verified passing four-role gate, clean worktree at frozen head, `main == round.base_sha`, and live Anvil `{needs_review,done}` -> preserve `awaiting_delivery` for Case A delivery; `(3)` otherwise archive or hold with `dead_session` / `stale_base_dead_session` / `missing_worktree_unacknowledged`.
- `deliver land` holds the sidecar/landing lock across prechecks, atomic grant consumption, git fast-forward, and receipt write; Anvil `apply` subprocesses happen only after git landing succeeds. Post-fast-forward failure transitions `claim_state` to `held` with reason `pending_record_landing`; recovery is strictly Type 3 `record-landing`.
- `rework-round` fails closed if a landing receipt exists or approved head is already an ancestor of `main`; `terminate-decision` prevents release/rejection of a split-brain `pending_record_landing` claim and directs recovery to `record-landing`.

## 9. Observability and Kanban boundary

- Coordination events are append-only and redacted; private transcript references are kept separate from public replay exports. Public export strips transcripts, commands, local paths, and secrets.
- Hermes Kanban is an optional passive mirror only: cards may show existing Anvil tasks/worktrees, but Kanban never becomes a scheduler or second authority. Mirroring is disabled unless atomic sentinel-assignee behavior is verified; Kanban Swarm v1 is M2.

## 10. Verified boundaries and unknowns

**Verified:** Official Antigravity docs document distinct orchestration patterns — Orchestrator model pairing, subagents, Boost (`/boost`), Swarm (`/swarm`), Dynamic Workflows (`/run-workflow`), and Teamwork (`/teamwork`) — plus CLI execution modes (`default`/`accept-edits`/`auto`/`plan`), App Planning/Fast modes, and artifact review policy. Documented coordination mechanics include Swarm's shared message board/verifier/monitor and member states, Teamwork's scoping interview and Critic/Challenger/Auditor/Success Auditor gates, Dynamic Workflows' agent-written Python `parallel()`/`pipeline()` scripts with structured results, Boost's challenge pipeline, and subagent lifecycle/workspace options. `anvil-swarm` coordinator workflow, Anvil State-RS project-state semantics/CLI/MCP surfaces, and Hermes delegation/Kanban/worktree/hooks/review primitives are also verified. See [`docs/research/antigravity-orchestration-modes.md`](research/antigravity-orchestration-modes.md).

**Unknown / not claimed:** Low-level Antigravity internals — scheduler implementation, persistence/storage format, IPC transport, concurrency/quota implementation, lock/lease enforcement code, exact failure/crash recovery algorithms, cross-surface implementation parity, and exact version stability. Official Antigravity docs do not mention Anvil State-RS; the ledger/article evidence is separate. Do not claim undocumented Antigravity internals. Earlier docs overstated these as entirely unknown; the official pages now verify documented orchestration behavior while internals remain unspecified.

**Planned:** migration of swarm coordination into Anvil State-RS (upstream); Hermes Swarm M1 implementation is separate and consumes Anvil State-RS directly. M2 items are listed in [`docs/roadmap.md`](roadmap.md).
