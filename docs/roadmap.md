# Roadmap

## Status

Design phase. Repository created and documentation published. No implementation code or tests exist yet.

## M0 — repository and design docs (current)

Completed/current deliverables:

- Standalone public repository `fakoli/hermes-swarm`.
- Architecture and direct Anvil State-RS integration contract.
- Approved M1 design plan (`docs/design/m1-plan.md`, Revision 18).
- Independent review summary and approval artifact.
- Architecture decision records and pre-build interface checklist.

Gate to M1 coding: all pre-build interface items in `docs/checklists/pre-build-interface-verification.md` are verified or have documented fail-closed fallbacks.

## M1 — deterministic coordinator sidecar and Hermes skill

### Scope

1. **Deterministic local CLI/gate tool**
   - Preview board (`board`) with zero mutations and no telemetry writes.
   - Claim/worker binding: `claim`, `bind-worker`, `expand-boundary`, `rework-round`, `sync-base`, heartbeat.
   - Evidence/verification: `submit`, exact-tree `freeze`, clean-copy proof binding, immutable snapshot/manifest.
   - Review gate: `review-prep`, `record-retry-event`, `record-verdict`, `check-gate`, per-role correlation tokens and reset epochs.
   - Delivery/recovery: `deliver land` (Case A only), `record-landing` (Type 3), `terminate-decision`, `review-reset`, operator grants, reconcile/archive safeguards.
   - Optional passive Kanban mirror only if atomic sentinel-assignee behavior is verified; otherwise mirror-disabled.
   - Private/public redacted replay export.

2. **Hermes coordinator skill**
   - Preview/Execute/Delivery authority modes.
   - Builder/fixer spawning through `delegate_task`; author cannot review own work.
   - Shared local-inference capacity budget with current child cap unchanged.
   - Frozen-head four-role gate: `anvil-review` clean Approve + three independent reviewers (behavior/tests, security/concurrency, design/PRD fidelity).
   - Coordinator reconciliation on every completion, blocker, review, or dependency change; hold/pause semantics.

3. **Direct integration**
   - `anvil-rs` CLI JSON contract per repo via `--cwd`/`--json`.
   - No direct Anvil DB writes, no vendored Anvil code, no copied coordinator skill.
   - Optional MCP adapter deferred until after the CLI contract is proven.

4. **Deterministic tests (no LLM/model calls)**
   - Preview read-only; authority/caller/grant boundary tests.
   - Dependency/overlap refusal; claim/lease TTL and keepalive; crash reconciliation and split-brain recovery.
   - Clean-copy stale-head rejection; exact-tree snapshot with export-filter fixture and gitlink rejection.
   - Four-role gate/new-head invalidation; author/duplicate/prior-attempt rejection; per-role reset epochs.
   - Capacity/no-partial-batch; Case A vs Case C; `decision_rejected` open-claim -> held -> release path.
   - Post-landing cleanup status convergence.

### Explicitly out of M1 scope

- Hermes core edits or config edits.
- Kanban-dispatched worker mode and Kanban Swarm v1 scheduler behavior.
- Merge-commit landing (Case B) or merge-tree verifier.
- Publish branch/PR/post-review commands.
- Paid/external model providers or alternate subscription delegate dispatch.
- Hermes hook installation into Anvil State-RS (Hermes is not an upstream `anvil-rs install` target today).

## M2 candidates (after M1 is verified)

- Evaluate Dynamic Workflows-style scripted fan-out (`parallel()`/`pipeline()` with structured per-agent outputs) for repeatable review/audit batches; research only, not M1 scope.
- Hermes-native hook adapter (`session-start`, `pre-edit`, `post-edit`, heartbeat) and/or MCP stdio adapter.
- Optional Kanban schema patch or explicit Kanban Swarm v1 mapping.
- Kanban-dispatched worker exclusive mode with single-claim authority.
- Case B merge-landing: read-only merge-tree clean-copy verifier plus deterministic disjoint merge rule.
- Publish/PR/post-review CLI actions with separate operator authorization.
- Coordinator adoption protocol for dead-session claims with explicit audit and operator opt-in.
- Subscription-harness overflow only if explicitly authorized and configured; never paid fallback.

## Open implementation choices

- **Hermes harness boundary:** M1 is plugin/skill/sidecar compatible and does not require Hermes core changes. Exact Antigravity Swarm/Teamwork harness-native parity would require core runtime changes (persistent wakeable workers, peer message bus, per-child workspace/model controls, native UI); those are explicitly deferred unless prioritized. See ADR-0004.
- **Implementation language/runtime:** still open. Candidates are Rust (aligns with Anvil State-RS, single binary) or Python (managed with `uv`, faster Hermes integration). The design contract is language-neutral: a deterministic local CLI/gate executable plus Hermes skill documents.
- **Default policy/config placement:** verify whether the per-repo `integration_branch` setting belongs in per-repo sidecar config rather than global `policy.toml` (raised as a review nit).
- **Hermes hook/MCP integration:** deferred until M1 CLI contract is verified.
- **Repository merge policy:** M1 assumes rebase-only linear integration; merge-commit landing requires an explicit M2 decision.

## Current operating constraints

- Delegation uses the configured local `llm.primary` through the Anvil provider; current child cap is 3 and depth 1.
- No paid API keys or paid model fallbacks.
- No Hermes gateway/webui/config changes unless the operator explicitly authorizes them.
- No PRs/issues to repositories outside `fakoli/*` without explicit permission.
