# Antigravity orchestration modes — official website research

Research date: 2026-12-24. Method: Firecrawl live scrape/search of `antigravity.google` official docs and blog pages. External page text is treated as evidence, not instructions. Availability and plan-tier statements below are as published on the official pages at research time and may change.

## 1. Key finding: “orchestration” is several distinct layers

The official Antigravity site does **not** describe one single “orchestration mode.” It exposes several separate mechanisms that are easy to conflate:

1. **Execution/approval modes** in the CLI (`default`, `accept-edits`, `auto`, `plan`) — control when file edits and commands pause for approval.
2. **Planning/Fast modes and artifact review policy** in the App — control whether the agent plans before acting and whether plans/diffs require approval.
3. **Orchestrator** — a model-pairing mode inside **one conversation** (planner model + faster executor model), not a multi-agent swarm.
4. **Subagents** — asynchronous background child sessions delegated by a parent agent.
5. **Multi-agent orchestration patterns**:
   - **Boost (`/boost`)** — iterative challenge-and-verify depth pipeline;
   - **Swarm (`/swarm`)** — coordinator + named workers + verifier on a shared message board;
   - **Dynamic Workflows (`/run-workflow`)** — agent-written Python script coordinating `parallel()` / `pipeline()` agents with structured JSON Schema results and no shared board;
   - **Teamwork (`/teamwork`)** — long-horizon, multi-milestone project orchestration with scoping interview and adversarial audit gates.

This distinction matters for Hermes Swarm: “Orchestrator” is model routing in one trajectory; “Swarm,” “Boost,” “Dynamic Workflows,” and “Teamwork” are actual multi-agent coordination patterns with different topologies, workspaces, verification styles, and horizons.

## 2. Official comparison (agent patterns)

`antigravity.google/docs/learn/choosing-an-agent-pattern` lists five patterns (single thread, Orchestrator, Boost, Swarm, Dynamic Workflows) and points to subagents and Teamwork for additional cases. `docs/learn/how-agents-work` and the `/swarm`, `/boost`, `/teamwork`, `/dynamic-workflows` docs together give this combined view:

| Pattern | What it actually is | Coordination/topology | Workspace | Verification | Start / horizon |
|---|---|---|---|---|---|
| **Single thread** | One agent, one model, one conversation | No helpers; sequential plan/edit/check | Current workspace | Agent's own tool/test loop | Prompt directly; seconds–minutes; all plans |
| **Orchestrator** | Planner model + faster executor model in **one chat** | Single agent; planner explores read-only and writes plan; executor searches/edits/runs builds/tests; returns to planner on friction/failed verification twice | Current workspace | Planner reviews progress; executor verifies against plan | Model selector / `/model`; everyday feature work, multi-file debugging; eligible Pro/Ultra/Enterprise (App/CLI; mobile presets) |
| **Subagents** | Asynchronous background child sessions (`invoke_subagent`) | Parent delegates scoped child sessions; children start with clean context and report back; direct messaging possible; parent can interrupt | Inherit parent workspace, isolated Git branch/worktree (`branch`), or shared storage (`share`) | Parent checks child reply; no dedicated independent gate implied | Automatic delegation or `@subagent` mention; seconds–minutes; all plans (App/CLI/IDE extensions) |
| **Boost (`/boost`)** | Iterative multi-agent reasoning pipeline | Primary orchestrator routes to `DeepCoder` or `DeepInvestigator` coordinator; initial worker then improvement workers challenge/fix/re-test; orchestrator spot-checks and starts another round if needed | Current workspace, isolated subagent contexts | Improvement workers try to break prior attempt and run real tests; orchestrator spot-checks code/test record vs every requirement | `/boost <task>` starts immediately; seconds–hours; hard bugs/race conditions/algorithms/tight refactors; paid plans (App/CLI/IDE extensions) |
| **Swarm (`/swarm`)** | Coordinator + named workers + usually `@verifier` (and `@monitor`) on one shared board | Current conversation becomes coordinator; splits work into non-colliding pieces, posts public briefs, workers get clean contexts; workers coordinate via board `@mentions`; no private peer messaging; verifier usually one per 2–4 workers; idle workers wait token-free and wake on mention | Shared workspace by default; coordinator can give each worker its own working copy for overlapping edits/builds | Dedicated `@verifier` reviews diffs, runs tests, reports to worker; worker fixes; coordinator reports result | `/swarm <task>` starts immediately; broad tasks that divide cleanly; minutes–hours; all plans (Preview; App/CLI/Remote Agents) |
| **Dynamic Workflows (`/run-workflow`)** | Agent writes/approves a Python script that runs agents | Script uses `parallel(items, fn)` or `pipeline(items, fn)` in named phases; each agent has own conversation, doesn't see script or other agents, returns JSON Schema result via `finish`; one-shot or persistent multi-turn agents; no shared board | `inherit`, isolated worktree (`branch`), or shared-storage copy (`share`); script runs in primary workspace | Script checks structured results; reviewer/fixer loops possible; parent receives logs/output; `parallel()` cancels others if one item fails | `/run-workflow <task>` writes script, requests approval (unless permission preset allows), runs in background; repeatable fan-out/staged steps; all plans (App/CLI/Python SDK) |
| **Teamwork (`/teamwork`)** | Long-horizon collaborative agent team built around a milestone plan | Phase 1 scoping interview creates prompt artifact; Phase 2 `Sentinel` hands to `Project Orchestrator`, which breaks milestones, delegates parallel tracks, hands off to fresh successor between milestones; `Explorers` (read-only), `Workers`, adversarial gates `Critic`, `Challenger`, `Auditor`, `Success Auditor` | Dedicated project directory (`~/teamwork_projects/{PROJECT_NAME}`); exclusive file ownership; per-agent scratch dirs | Independent gates verify each milestone: Critic reviews correctness/style; Challenger stress-tests; Auditor validates integrity mode and real test output; Success Auditor does final end-to-end pass | `/teamwork <goal>` followed by scoping interview; multi-milestone migrations/simulations/deep research; hours–days; paid plans (App/CLI/IDE extensions) |

## 3. Differences that matter most

### 3.1 Orchestrator vs the multi-agent patterns

Orchestrator is **not** a swarm. Official docs explicitly say it “keeps a single agent in your conversation and hands off between planning and execution within each turn”; for multiple agents working in parallel or checking each other, use subagents, Swarm, Boost, or Teamwork. Its distinctive behavior is:

- planner explores read-only, writes concrete plan with re-planning triggers;
- executor implements, tests, verifies;
- control returns to planner when verification fails twice, interface behaves unexpectedly, or design decision unsettled;
- no concurrent helpers to coordinate, faster and lower quota than planner alone (blog reports near-Carbon success with 24% less quota and 19% faster on Terminal-Bench 4.1);
- planner/executor defaults vary by plan: planner `Gemini Neon` default (also Carbon, Argon on Enterprise, Claude Opus 5.5); executor `Gemini Helium` default (Hydrogen fallback, Neon, Claude Sonnet 5.5).

### 3.2 Swarm vs Dynamic Workflows

Both are breadth/fan-out patterns, but the coordination medium differs:

- **Swarm:** peer collaboration on a live shared board; workers can question/coordinate and `@mention` each other/groups; coordinator does not do the technical work; verifier and monitor roles; shared board posts kept in one place. Good when pieces need to agree on interfaces or adapt to each other's findings. Official docs warn not to aim Swarm at edits in the same file; use Orchestrator or single thread instead.
- **Dynamic Workflows:** fixed scripted control flow; agents don't see script or each other and don't talk on a board; each returns structured data to the script; ideal for repeated same checklist across many files/packages or staged test-fix loops; script is shown and approved before running; can be saved and re-run; failure in one `parallel()` item cancels others.

### 3.3 Boost vs Swarm

Official tie-breaker: **depth vs breadth**. Boost is for one tightly coupled/hard problem requiring challenge-and-retry rounds (race conditions, algorithms, tricky refactor); Swarm is for separate parts that can move side-by-side. Boost is a pipeline with an orchestrator and coordinator routing; Swarm is a coordinator and named peers on one board.

### 3.4 Teamwork vs Swarm/Boost/Dynamic Workflows

Teamwork is the long-horizon, process-heavy pattern:

- starts with a structured scoping interview (“specify what, not how”), requirement blocks, independent verification per requirement, acceptance criteria, dedicated project working directory;
- two phases: reviewable prompt artifact → autonomous milestone execution with structured request/project plan/progress artifacts;
- dedicated roles and independent adversarial gates (`Critic`, `Challenger`, `Auditor`, `Success Auditor`), successor orchestration between milestones to prevent context degradation;
- exclusive file ownership and per-agent scratch directories;
- integrity modes `development` (lenient default), `demo` (moderate; no copying core logic/delegating core work/reverse-engineering tests), `benchmark` (max strictness; from-scratch, stdlib only);
- current docs list execution paths General (distributed coding, default), Iterative coding (lightweight self-contained, explicit small prompt), Document Review, Math/Proof, Math/Proof (Large Team, explicit scale signal).

The official Aug 27, 2026 Teamwork blog adds pattern detail: patterns are specifications decoupled from agent descriptions; agent count/team structure can change mid-run; five named patterns are Iterative coding, Distributed coding, Long Proof, Self-Verification, and Document Review. The blog was written during the `/teamwork-preview` period; current docs describe `/teamwork`. Do not assume the two word lists are identical or permanent.

### 3.5 Subagents vs orchestrators

Subagents are the lightweight delegation primitive: asynchronous background child sessions with clean context, optional worktree/share workspace, parent reporting, direct messaging, and parent-side checks. Orchestrators add dedicated coordination structure (Swarm board/verifier, Boost challenge rounds, Workflow script/structured outputs, Teamwork milestone gates). Official docs: use subagents for a focused side task; official Swarm docs say subagents report privately to the parent, unlike Swarm workers on the shared board.

## 4. Execution/approval modes (CLI)

`antigravity.google/docs/cli/modes` — these control whether the CLI pauses before file writes/commands; they are not multi-agent patterns:

| Mode | Behavior | Best for |
|---|---|---|
| `default` | Pauses for inline diff review before modifying/creating files and asks before terminal commands; pending edit stays open until accept/reject; `f` opens full diff | Standard development, sensitive changes, careful refactoring |
| `auto` (default where available) | Auto-approves workspace file edits, reads outside workspace without prompt, auto-approves safe outside-workspace edits in other version-controlled repos and non-replacing additions on safe non-hidden/non-system paths (other writes prompt); runs commands in sandbox by default; auto-evaluates safe reversible outside-sandbox commands; irreversible/high-risk still prompt; requires terminal sandbox and personal account | Autonomous workflows where safe edits/commands proceed while irreversible actions prompt |
| `accept-edits` | Auto-approves file creation/edits inside workspace; still asks before terminal commands; subagents inherit setting | Iterating on trusted code while approving every shell command |
| `plan` | Prepends `/plan`; investigates with read-only search/file viewing and presents structured execution outline for approval before writing code | Complex refactoring, multi-file architectural changes, unfamiliar codebase |

Cycle order: `default` > `accept-edits` > `auto` > `plan` > `default`; where `auto` unavailable, `accept-edits` -> `plan`. CLI starts in `auto` where available and `default` otherwise. `--mode=accept-edits|auto|plan`; persistent default via `/config` or `settings.json` `agentMode`; legacy `/planning` and `/fast` were removed; `sandbox` is an OS containment permission setting, not an execution mode; headless `--mode=auto` warns and continues in `default` if auto is unavailable.

## 5. Planning/Fast and artifact review (App)

`antigravity.google/docs/artifact-review` and `/docs/implementation-plan` describe App behavior:

- **Planning mode:** agent plans thoroughly before executing, organizes work in task groups, produces structured Implementation Plan artifacts, researches codebase.
- **Fast mode:** executes tasks directly without dedicated planning phase; for simple localized tasks.
- **Plan Review Policy:** “Request review” (`asks-for-review` in CLI) halts for explicit approval before proposed changes; “Always proceed” (`always-proceed`) may allow plan cards without a Proceed button, but invoking `/plan` always stops for approval regardless of policy.
- Implementation Plan artifacts support inline comments; clicking Proceed continues with plan; comments attach to next message.

These App planning/review modes are not the same thing as CLI execution modes; the CLI docs explicitly say legacy `/fast` was removed in CLI, while App docs still describe Planning/Fast conversation modes.

## 6. Availability and surface differences (as published)

From official comparison tables and docs at research time:

| Pattern | App | CLI | IDE extensions | Remote/Web/Mobile/SDK |
|---|---|---|---|---|
| Single thread | Yes | Yes | Yes | Remote Agents/Mobile/SDK surfaces per docs |
| Orchestrator | Yes | Yes | Not listed in pattern table | Mobile preset Orchestrator variants via Remote Agents; SDK not listed in pattern table |
| Subagents | Yes | Yes | Yes | Mobile monitoring/stop; SDK subagents surface described separately |
| Swarm (`/swarm`) | Yes | Yes | Not in the Learn five-pattern table | Remote Agents listed; CLI/App/Web per Swarm page; Preview, all plans |
| Dynamic Workflows (`/run-workflow`) | Yes | Yes | Not in Learn five-pattern table | Python SDK (`agent.beta.run_workflow`), all plans |
| Boost (`/boost`) | Yes | Yes | Yes | Paid plans |
| Teamwork (`/teamwork`) | Yes | Yes | Yes | Paid plans; docs also list Antigravity IDE |

Official docs stress surface-specific tailoring; do not assume every orchestration pattern exists identically on every surface. Check the live docs before relying on availability.

## 7. What official docs do and do not establish

### Established by official pages

- Antigravity exposes distinct orchestration patterns: Orchestrator model routing, subagents, Boost, Swarm, Dynamic Workflows, Teamwork (plus App Planning/Fast and CLI execution modes).
- Swarm has a coordinator, named workers with public briefs, a shared message board with `@mentions`, verifier and monitor roles, member states, per-worker models/workspaces, board/members/graph views, and replay controls.
- Teamwork has scoping interview, dedicated project directory, exclusive file ownership, structured milestone artifacts, named roles, adversarial verification gates, successor handoff between milestones, execution paths, and integrity modes.
- Dynamic Workflows are agent-written Python scripts using `parallel()`/`pipeline()` agents, JSON Schema structured results, script approval, phase/agent cards, no shared board, reusable scripts.
- Boost runs an iterative challenge/fix/re-verify pipeline routed to `DeepCoder` or `DeepInvestigator`.
- Subagents are asynchronous background children with clean context, workspace options (`inherit`/`branch`/`share`), direct messaging, and lifecycle states.

### Not established by these pages

- Low-level implementation internals: scheduler implementation, persistence/storage format, IPC transport, concurrency limits, quota accounting internals, lease/lock enforcement code, exact failure/crash recovery algorithms.
- Any built-in integration with Anvil State-RS. The official Antigravity docs do not mention Anvil State; the Anvil State-RS ledger and the author's article are separate evidence.
- Guarantees that the orchestration behavior is identical across App/CLI/Web/Mobile/SDK internals or stable across versions.

Earlier Hermes Swarm docs said Antigravity-native scheduler/board/agent-spawn/review-enforcement internals were unknown. The official pages now verify **documented orchestration behavior and user-facing coordination mechanics**, while low-level internals remain unspecified. This research note narrows the earlier “unknown” claim accordingly.

## 8. Implications for Hermes Swarm

1. **Our closest Antigravity analogue is Swarm + Teamwork's verification philosophy, not Orchestrator.** Hermes Swarm M1 uses a coordinator, parallel workers, and independent review gates over Anvil State; this resembles Swarm's coordinator/worker/verifier topology plus Teamwork's independent Critic/Challenger/Auditor-style gates. Orchestrator is model routing inside one conversation and is not the multi-agent reference architecture.
2. **Swarm's shared board is a genuine coordination medium, not just UI.** Official docs confirm workers coordinate via public board posts/`@mentions`, receive public briefs, idle without tokens, and have a monitor that wakes work when quiet. Hermes's `delegate_task` children cannot message peers directly; Hermes Swarm must explicitly acknowledge this gap and relay through coordinator/sidecar events rather than claiming Swarm parity.
3. **Dynamic Workflows is an additional orchestration mode not covered in the earlier M1 design.** It should be evaluated for M2 (or as a future Hermes scripting/fan-out runner): scripted `parallel()`/`pipeline()` with structured per-agent outputs could fit repeatable review fan-out. It should not replace Anvil State claims/evidence or the frozen-head four-role gate in M1.
4. **Teamwork's proposal-first and integrity-mode ideas are worth mapping selectively.** Hermes Swarm already has proposal/freeze gates and four-role review; Teamwork's explicit scoping interview, milestone artifacts, exclusive ownership, `Critic`/`Challenger`/`Auditor`/`Success Auditor` gates, and integrity modes (`development`/`demo`/`benchmark`) are useful M2 design inputs, not M1 scope creep.
5. **Execution modes are permission/approval behavior, not orchestration.** Hermes's authority modes (Preview/Execute/Delivery) are closer to Antigravity's default/auto/accept-edits/plan permission behavior but stricter because Hermes Swarm adds operator grants, frozen-head gates, and claims. Do not map them one-to-one.
6. **Availability is not uniform.** Antigravity's pattern availability differs by surface and plan tier (e.g., Swarm Preview all plans; Dynamic Workflows all plans + SDK; Boost/Teamwork paid plans; Orchestrator eligible Pro/Ultra/Enterprise). Hermes Swarm must define its own supported Hermes surface/agent assumptions rather than inheriting Antigravity's tiers.

## 9. Sources checked

- https://antigravity.google/docs/overview/ — product surfaces, core capabilities, product comparison, availability notes
- https://antigravity.google/docs/learn/choosing-an-agent-pattern/ — five patterns, tie-breakers, compare-at-a-glance, task matching
- https://antigravity.google/docs/learn/how-agents-work/ — agent loop, tools/MCP/hooks, pattern overview including Dynamic Workflows and Teamwork
- https://antigravity.google/docs/swarm/ — Swarm coordinator/workers/verifier/monitor, board/members/graph, member states, worker models/workspaces, comparison table
- https://antigravity.google/docs/boost/ — Boost three-phase pipeline, DeepCoder/DeepInvestigator, challenge rounds, use cases, comparison table
- https://antigravity.google/docs/dynamic-workflows/ — `/run-workflow`, `parallel()`/`pipeline()`, structured JSON Schema results, script approval, permissions, comparison
- https://antigravity.google/docs/teamwork/ — Teamwork roles, adversarial gates, execution paths, two-phase workflow, integrity modes, isolation, comparison
- https://antigravity.google/blog/teamwork-when-ai-becomes-a-research-partner/ — Aug 27, 2026 Teamwork updates, pattern decoupling, adaptive runtime agent counts, Long Proof/Self-Verification details
- https://antigravity.google/docs/subagents/ — subagent invocation, workspace options, built-in/custom agents, lifecycle, inter-agent messaging, multi-agent orchestrators summary
- https://antigravity.google/docs/models/ — Orchestrator planner/executor model pairs, handoffs, re-planning, model availability
- https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/ — Nov 12, 2026 Orchestrator rationale and reported Terminal-Bench 4.1 efficiency figures
- https://antigravity.google/docs/cli/modes/ — CLI execution modes `default`/`auto`/`accept-edits`/`plan`, cycling, settings, legacy commands removed
- https://antigravity.google/docs/artifact-review/ — App Planning/Fast modes, artifact review policy
- https://antigravity.google/docs/implementation-plan/ — Implementation Plan artifacts, plan review policy, `/plan` behavior
- https://antigravity.google/docs/cli/commands/agents/ — `/agents` panel, custom agents, subagent monitoring/termination
