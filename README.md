# Hermes Swarm

Hermes-native swarm coordination and deterministic gate tooling over [Anvil State-RS](https://github.com/fakoli/anvil-state-rs).

**Status:** design phase. Repository scaffolding and design documents are in place; the M1 implementation has not started. The M1 design was independently reviewed with an `APPROVE` verdict and is published as [docs/design/m1-plan.md](docs/design/m1-plan.md).

## What this repository is

Hermes Swarm is the standalone home for:

1. A deterministic local CLI/gate tool that coordinates Hermes Agent workers against Anvil State-RS claims, evidence, frozen snapshots, and review gates.
2. A Hermes coordinator skill that uses Hermes-native `delegate_task` workers/reviewers while keeping Anvil State-RS authoritative for project state.
3. A read-only coordination replay exporter for auditing who claimed, changed, reviewed, and recovered work.

It is not an Antigravity client clone and not a fork of Anvil State-RS. It adopts the coordination model verified from `anvil-swarm`/Anvil State and the visibility/replay lesson from Antigravity Swarm, while keeping Hermes as the execution and review harness.

## Direct integration with Anvil State-RS

Hermes Swarm treats the official Anvil State-RS surfaces as the project-state authority:

- **M1 primary contract:** `anvil-rs` CLI JSON output, invoked per repository with `--cwd <repo>` and `--json`.
- **Optional adapter:** the stdio MCP server exposed by `anvil-rs mcp`; suitable for a later Hermes-native adapter after M1 contract verification.
- **No direct database writes:** Hermes Swarm never edits `.anvil-rs/state.db`, `events.jsonl`, or Hermes `kanban.db` directly.
- **No vendoring:** Hermes Swarm does not copy Anvil State-RS code or the `anvil-swarm` skill; it consumes compatible public interfaces and pins the verified version.

See [docs/anvil-state-integration.md](docs/anvil-state-integration.md) and [ADR-0001](docs/decisions/0001-standalone-repo-and-anvil-state-boundary.md).

## Design documents

- [docs/architecture.md](docs/architecture.md) — roles, boundaries, state ownership, data model, authority modes.
- [docs/anvil-state-integration.md](docs/anvil-state-integration.md) — direct integration contract, command/JSON surfaces, compatibility and failure rules.
- [docs/research/antigravity-orchestration-modes.md](docs/research/antigravity-orchestration-modes.md) — official Antigravity website research: Orchestrator, subagents, Boost, Swarm, Dynamic Workflows, Teamwork, and execution modes.
- [docs/design/m1-plan.md](docs/design/m1-plan.md) — approved M1 design (Revision 18, public-safe copy).
- [docs/design/review-summary.md](docs/design/review-summary.md) — independent review outcome and artifact.
- [docs/decisions/](docs/decisions/) — architecture decisions, including the Hermes harness compatibility and core-change boundary.
- [docs/checklists/pre-build-interface-verification.md](docs/checklists/pre-build-interface-verification.md) — mandatory interface checks before M1 coding.
- [docs/roadmap.md](docs/roadmap.md) — M1 scope, acceptance criteria, and deferred M2 work.

## Planned layout

```text
hermes-swarm/
├── docs/                    design, decisions, checklists, review artifacts
├── skills/                  Hermes coordinator/reviewer skill documents (M1)
├── src/ or cli/             deterministic sidecar CLI/gate implementation (language TBD)
├── tests/                   deterministic integration tests, fake reviewer/stub runner
└── scripts/                 operator/bootstrap helpers (no secrets)
```

The implementation language/runtime is intentionally not fixed by the design docs; see [docs/roadmap.md](docs/roadmap.md).

## Non-goals for M1

- No Hermes core edits or config changes.
- No Kanban-dispatched workers or Kanban Swarm v1 scheduler behavior.
- No merge-commit landing; M1 uses rebase-only linear integration.
- No publish/PR/post-review CLI actions.
- No paid/external model APIs; delegates stay on the configured local `llm.primary` through the Anvil provider.
- No inference about Antigravity-native scheduler or storage internals; those remain unknown and are not claimed.

## License

MIT. See [LICENSE](LICENSE).
