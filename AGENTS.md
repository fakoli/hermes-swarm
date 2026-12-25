# Repository guidance

This repository is design-first. The authoritative M1 requirements are in [`docs/design/m1-plan.md`](docs/design/m1-plan.md), with architecture context in [`docs/architecture.md`](docs/architecture.md) and integration rules in [`docs/anvil-state-integration.md`](docs/anvil-state-integration.md).

## Boundaries

- **Anvil State-RS is authoritative** for PRDs/revisions, tasks/dependencies/waves, claims/leases/generations, packets, clean-copy proofs, review decisions, and the event log.
- Hermes Swarm owns coordination metadata, deterministic gates, clean-copy snapshot/receipt handling, review provenance, and replay export. It must never write `.anvil-rs/state.db`, `events.jsonl`, or Hermes `kanban.db` directly.
- Do not fork, vendor, or copy Anvil State-RS or the `anvil-swarm` skill. Integrate through the official `anvil-rs` CLI JSON contract; an MCP adapter is optional and later.
- Hermes Swarm is not an Antigravity client clone. Do not invent Antigravity-native scheduler, storage, spawn-topology, or enforcement internals.

## Authority rules

- **Preview is read-only.** It must not mutate Anvil State, git worktrees, sidecar state, or call mutating commands.
- **Execute** requires a live coordinator lease matching `$HERMES_SESSION_ID` and the owning `coordinator_session`, a non-delegated caller, and allowed `claim_state` rules.
- **Delivery** requires a single-use operator-minted grant bound to task/claim/expected state. Operator shell commands fail closed while an active Execute lease exists. Delegated children are always rejected.
- Operator-only commands reject `$HERMES_SESSION_ID`. Never weaken fail-closed checks to make a test or workflow pass.
- Never add paid/external model fallbacks. Delegates stay on the configured local `llm.primary` through the Anvil provider and respect `delegation.max_concurrent_children`.

## Review and evidence

- Follow the four-role frozen-head gate: `anvil-review` clean Approve plus behavior/tests, security/concurrency, and design/PRD reviewers on the same head/tree/PRD. Authors cannot review their own work; a new head invalidates all prior verdicts.
- Evidence claims require clean-copy proof bound to claim, head, tree, base, PRD revision, and round. Do not infer missing fields or accept stale/ambiguous state; fail closed and hold.
- Independent/adversarial review by a model other than the author is required for plan, design, and release gates. Treat review output honestly: report blockers, should-fix findings, nits, and unknowns separately.
- Never weaken public-safety, allowlist, hosted-allowlist, or portfolio/handoff gates.

## Implementation discipline

- Before M1 coding, complete [`docs/checklists/pre-build-interface-verification.md`](docs/checklists/pre-build-interface-verification.md) or document a fail-closed fallback for every unchecked item.
- Keep tests deterministic and model-free: scratch git repositories, fake verdicts, stub evidence runners, no paid LLM calls.
- Configuration changes to Hermes are not authorized by design docs. Do not modify Hermes core, gateway, webui, or config unless the operator explicitly asks.
- Do not open PRs or issues against repositories you do not own without explicit permission. "Merge to main" means the owner's repository (`fakoli/*`).
- Never print or commit credentials/tokens. Verify environment variables without echoing values.

## Current status

Design docs only. No implementation CLI, skill package, or tests exist yet; do not claim runtime behavior until a verified implementation and tests demonstrate it.
