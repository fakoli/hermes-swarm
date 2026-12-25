# ADR-0002: Authority modes, claims, evidence, delivery, and review gates

- **Status:** Accepted
- **Date:** 2026-12-24

## Context

Hermes delegates are convenient but their check receipts are advisory, and Hermes has no project-scoped frozen-head review gate, single-use delivery grants, or crash reconciliation rules that prevent silent adoption of unfinished work. Anvil State-RS supplies authoritative claims/proofs/decisions, while Hermes Swarm must orchestrate workers without weakening those semantics.

## Decision

Adopt the M1 model from `docs/design/m1-plan.md`:

### Authority modes

| Mode | Allowed | Forbidden |
|---|---|---|
| Preview | Read-only board/status/list/show/packet/conflict/replay reads | Any mutation, claims, snapshots, grants, telemetry writes |
| Execute | Claim-scoped work, submit, freeze, review-prep, record/check gates, reconciliation under a live matching coordinator lease/session; non-delegated caller | Delivery decisions, Anvil acceptance/landing, operator administration |
| Delivery | Exact granted `deliver land` (Case A), `record-landing`, `terminate-decision`, `review-reset` under single-use operator-minted grants + caller rules | Ungranted/mismatched actions, Case C landing, delegated callers, operator shell while an Execute lease is active |

- Every claim-scoped Execute mutating CLI requires `claim.coordinator_session == active_lease.coordinator_session`; `heartbeat`/`rework-round` allow `{active, awaiting_delivery}`, all others require `active`.
- Operator-only commands reject `$HERMES_SESSION_ID`. Delegated children are rejected on every Execute and Delivery command.

### Claims and leases

- Distinct actors per worker; explicit claims/leases in isolated worktrees; default TTL 900s configurable up to an operator cap aligned to 14,400s; 60s heartbeat; blocking delegate batches use pre-batch TTL extension as sole keepalive; `submit`/`review-prep` run internal heartbeat loops.
- `claim_state` in `{active, awaiting_delivery, held, landed, terminated}`. `landed`/`terminated` are terminal; `awaiting_delivery` only after the complete four-role gate on the frozen head/tree/PRD.

### Evidence and review

- Clean-copy proof bound to claim/head/tree/base/PRD revision/round; stale or mismatched proof fails closed.
- Frozen snapshot materialized from the exact git tree (no export/smudge filters), verified, sealed, manifest-hashed; gitlink/submodule entries fail closed.
- Four-role gate: `anvil-review` clean Approve zero blockers/`should_fix` + three distinct independent reviewers for behavior/tests, security/concurrency, design/PRD fidelity on the same frozen head/tree/PRD. Authors/coordinator/duplicate/prior-round reviewers rejected; new head invalidates all verdicts.
- Retry cap max 2 retries (3 attempts) for `error`/`timeout` only; `refused` is immediately terminal. Exhaustion/refusal is operational hold only (`claim_state` stays active), recoverable via operator `review-reset` with per-role `reset_epoch` or Type 2 release + fresh claim.

### Delivery and recovery

- `deliver land` is Case A only: zero-mutation live Anvil prechecks + clean parent/worktree + `main == round.base_sha` + fast-forward/zero-merge checks under sidecar/landing lock; atomic single-use grant consumption immediately before git fast-forward; git FF + receipt written before any Anvil apply; then `apply --decision approved` if needed and `apply --landed`; cleanup only after verifying clean committed approved tree.
- Post-FF failure -> `claim_state=held`, reason `pending_record_landing`, recovered strictly via Type 3 `record-landing`; `rework-round` fails closed on landing receipt or approved head already ancestor of `main`.
- Case C (`main` advanced) requires new round -> bound fixer `git rebase main` -> `bind-worker` -> `sync-base` -> fresh evidence and fresh 4-role review. No merge-commit landing in M1.
- Dead-session reconcile is scoped to non-terminal sidecar claims + live Anvil Hermes claims missing sidecar rows; archives before release; preserves only verified `awaiting_delivery` claims; otherwise holds with explicit reasons; never silently adopts work.

### Capacity

- Keep current delegation child cap (3) unchanged. One shared local-inference budget across builders, fixers, reviewers, and `anvil-review`; no paid model fallbacks.
- Builders drain before review; `anvil-review` runs alone as background subprocess; the three-reviewer batch is dispatched intact only when three slots are free; never partial angle set.

## Consequences

- M1 will be stricter than ordinary Hermes delegation; correct behavior sometimes means holding rather than proceeding.
- Test suite must be deterministic and model-free, covering authority boundaries, evidence freshness, review provenance/epochs, capacity, split-brain recovery, and cleanup.
- All exceptions remain human/operator-authorized via grants; no automatic approval/landing paths.
