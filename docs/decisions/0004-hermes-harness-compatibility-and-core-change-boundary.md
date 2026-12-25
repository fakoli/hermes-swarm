# ADR-0004: Hermes harness compatibility and the core-change boundary

- **Status:** Accepted
- **Date:** 2026-12-24
- **Related:** `docs/research/antigravity-orchestration-modes.md`, `docs/architecture.md`, `docs/design/m1-plan.md`

## Context

The official Antigravity orchestration patterns are partly **harness-native features**, not just workflow recipes. Official Antigravity docs describe a harness that:

- turns the current conversation into a Swarm coordinator, gives workers clean contexts/public briefs, coordinates them on a shared board with `@mentions`, usually adds a `@verifier` and `@monitor`, supports idle workers that wait without using tokens and wake when mentioned, and displays Board/Members/Graph/replay views;
- manages subagent sessions with direct inter-agent messaging, per-subagent `inherit` / `branch` (isolated Git worktree) / `share` workspaces, parent/peer messaging, approval bubbling, and lifecycle states;
- runs long-horizon Teamwork teams with scoped prompt artifacts, persistent project directories, milestone artifacts, successor handoffs, and independent gates;
- runs Dynamic Workflows through an agent-written Python script (`parallel()`/`pipeline()`) with structured JSON Schema results, script approval, per-agent model/workspace options, and workflow UI.

Hermes's extension surface is different. Plugins are full-trust Python extensions that can register tools, lifecycle hooks, slash/CLI commands, skills, middleware, system prompt sections, status messages/cards, and (via the native API) observe/manage delegated subagent lifecycle metadata. Delegation (`delegate_task`) already provides background child agents with isolated conversations, clean contexts, structured `output_schema`, result checks, live control (`list`/`steer`/`stop`/`continue`), approval bubbling, and opt-in global worktree isolation.

However, Hermes's current harness deliberately limits several things:

- `delegate_task` children are ephemeral/process-local AIAgent instances, not durable addressable agents; they are canceled or stranded on session/process boundaries unless `delegation.auto_resume` applies, and they do not have a persistent idle state that wakes on board mentions;
- children cannot call `delegate_task`, `send_message`, `clarify`, `memory`, `cronjob_manage`, etc.; leaf children do not delegate;
- `send_message` is not an agent-callable tool; `message_agent` exists only for Bot Mode profile/peer DMs, not for ephemeral coding subagents;
- `delegate_task` has no per-task `inherit`/`branch`/`share` workspace choice and no mid-run model switch retaining the conversation; `delegation.worktree_isolation` is a global opt-in config, and plugin lifecycle rejects a per-launch `working_directory`;
- Hermes has only shell-command approval modes (`manual`, `smart`, `off`) and per-chat preapproved behavior; file writes do not go through an approval prompt, and there is no Antigravity-style `default`/`accept-edits`/`auto`/`plan` mode cycle or per-file diff-approval UX;
- Hermes has no single-conversation automatic planner↔executor model handoff (Antigravity Orchestrator) and no built-in workflow script runtime that exposes agent spawning as a model-facing Python DSL.

The question is therefore: can Swarm be delivered as a plugin, or is Hermes Swarm necessarily a self-contained system plus harness changes?

## Decision

1. **M1 does not attempt harness-native Antigravity parity and does not modify Hermes core.**
   M1 is a standalone Hermes Swarm repository providing:
   - a deterministic sidecar CLI/gate tool;
   - a Hermes coordinator skill;
   - an optional thin Hermes plugin adapter for tools/commands/status/replay UI;
   - direct Anvil State-RS integration and Anvil-based claims/evidence/review/delivery discipline.

   This is a **Hermes-shaped coordination control plane**, not a drop-in Antigravity Swarm clone.

2. **Plugin-compatible without Hermes core changes:**
   - Anvil State claims/leases/evidence/review decisions, clean-copy proofs, exact-tree frozen snapshots, per-role review gates, single-use grants, crash reconciliation, replay exporter;
   - coordinator skill and plugin-registered tools/slash commands/CLI commands/skills/hooks;
   - status messages/cards and an external dashboard/desktop-plugin UI for board/replay;
   - verifier and three-reviewer gates using `delegate_task`, `output_schema`, `subagent_start`/`subagent_stop` hooks, and `subagent_lifecycle` metadata;
   - Boost-style iterative challenge/fix/re-verify rounds as a coordinator skill over delegate rounds;
   - Teamwork-style scoping interview, role checklists, artifact records, exclusive file ownership checks, and adversarial gates as skill + sidecar logic (persistence/worker runtime limited as below);
   - global `delegation.worktree_isolation` where operator opts in, or Hermes Swarm-created worktrees passed via external worker launch/Anvil claims;
   - per-child model/provider routing through a delegation-provider plugin where Hermes supports it.

3. **Not plugin-only — requires a Hermes core/runtime change or a different execution backend:**
   - **Persistent, wakeable, token-free idle worker runtime** (Antigravity Swarm `Waiting` members wake on mention; Teamwork agents run hours/days with successor handoffs). Hermes `delegate_task` is ephemeral/process-local and not event-woken. Alternatives: use Hermes Kanban dispatcher/OS workers or spawned persistent Hermes processes/Bot Mode profiles; that is a self-contained external worker backend, not a simple plugin.
   - **Peer-to-peer public message board / `@mention` routing and monitor wake semantics.** A plugin can provide a shared board tool and coordinator relay; children cannot natively message peers or wake one another. True peer communication needs a core event bus/subagent messaging change (or external persistent agents with a broker).
   - **Per-worker workspace choice (`inherit`/`branch`/`share`) and live per-worker model switches retaining conversation.** Requires `delegate_task` API/runtime changes (or external worker processes with their own worktrees/model settings).
   - **Durable multi-milestone Teamwork runtime and native conversation-integrated team UI/artifacts.** Requires durable worker supervision, crash/resume semantics, and native UI/artifact integration; Kanban/background Hermes processes + external dashboard can approximate but not equal the Antigravity chat pane.
   - **Dynamic Workflow script runtime with model-facing agent-spawn DSL (`parallel()`/`pipeline()`, JSON Schema results, per-agent models/workspaces, script approval).** Hermes has structured `output_schema` and plugin subagent lifecycle, but no model-facing workflow runtime. A Hermes Swarm plugin/runner could offer a restricted version; a Hermes-native `/run-workflow` needs core/runtime work.
   - **Orchestrator planner↔executor two-model handoff in one conversation with automatic re-planning.** Needs core agent-loop/model-routing changes or an external routing proxy; not a plugin.
   - **Antigravity CLI execution modes / auto command-safety evaluator / per-file diff review UX.** Hermes's approval model differs; plugins can add policy hooks/approval transports but exact mode cycle, sandbox auto-evaluation, and per-edit diff UX need core/UI work.

4. **If exact Swarm parity becomes a priority, the minimal core changes are ordered as follows:**
   1. Durable, addressable worker sessions with idle/wake events and independent lifecycle (survive parent turn/session/process as configured).
   2. Public event bus/shared-board API for agent messages/mentions, sender attribution, wake-on-event, monitor/idle semantics (changing the current deliberate `send_message` block for children).
   3. Per-child workspace/model/toolset controls in `delegate_task` (`inherit`/`branch`/`share`, model tier, live switch) plus `working_directory` support where safe.
   4. Durable worker supervision/auto-resume (Teamwork-scale) and native orchestration UI/artifact integration.
   5. Optional Orchestrator model routing and Antigravity-like approval/sandbox UX — lower priority for Hermes Swarm correctness.

5. **Preferred sequence:**
   - Finish M1 plugin/skill/sidecar over Anvil State-RS without touching Hermes core.
   - If durable workers are needed, add a Hermes Swarm **external worker backend** (Kanban-dispatched Hermes workers or background Hermes processes) before proposing core changes.
   - Only if exact Antigravity-style Swarm/Teamwork UX is explicitly prioritized, scope core changes 1–4 as a separate Hermes contribution with its own design/review and operator authorization.

## Consequences

- Hermes Swarm should describe itself as **Swarm-inspired coordination over Hermes + Anvil State**, not “Antigravity Swarm compatible.”
- M1 remains achievable with deterministic tests and no Hermes core/config changes.
- The plugin is a thin adapter; the product's core value is the self-contained sidecar/gate tooling and Hermes coordinator workflow, not a plugin clone of Antigravity.
- Any future core change must preserve existing Hermes invariants (prompt caching, role alternation, profile-safe paths, approval/secret safety) and requires a separate reviewed proposal.
