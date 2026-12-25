# Direct integration with Anvil State-RS

## Decision

Hermes Swarm is a standalone repository that integrates directly with **Anvil State-RS** (`https://github.com/fakoli/anvil-state-rs`) through its official interfaces. It does not fork or vendor Anvil State-RS, does not copy the `anvil-swarm` skill into this repo, and does not access Anvil's private state files directly.

The M1 contract is:

1. **Primary:** invoke the installed `anvil-rs` CLI per repository, using `--cwd <repo>` and `--json`, and parse the documented canonical JSON envelope.
2. **Optional later adapter:** `anvil-rs mcp` over stdio (the same domain operations exposed as MCP tools).
3. **Never:** direct writes to `.anvil-rs/state.db`, `events.jsonl`, or Hermes `kanban.db`; implicit fallback to copied state when the CLI/MCP is unavailable; overriding an Anvil refusal.

Anvil State-RS remains authoritative for project state; Hermes Swarm's sidecar owns only coordination metadata and gate artifacts.

## Upstream surfaces

| Surface | Role in M1 | Notes |
|---|---|---|
| `anvil-rs --cwd <repo> <command> --json` | Required integration contract | Commands cover status/list/show/packet/claim/submit/apply/release/prd; exact flags and JSON fields are pre-build verified |
| `anvil-rs mcp` | Deferred adapter option | 12 MCP tools; useful for a Hermes-native client after M1 CLI contract is proven |
| Central Hub mode | Compatibility requirement | Upstream CLI/MCP can forward to a configured central hub; Hermes Swarm must fail closed on unreachable hub and create no local fallback state |
| `anvil-state-rs` source/workspace crates | Reference only for M1 | Not a vendored dependency; no direct crate embedding is required by the M1 design |
| `anvil-review` | External review subprocess | Separate harness-neutral review engine; its resolved config/routes are pre-build verified |

Design baseline: **`anvil-rs` 0.1.0**. The implementation must pin and record the verified binary version and the JSON contract version/fields it was tested against. No claim of compatibility with a version not checked against the pre-build checklist is valid.

## Authoritative records vs sidecar records

| Record | Authoritative owner | Hermes Swarm behavior |
|---|---|---|
| Approved PRD + revision digest | Anvil State | Read live via `prd show --json`; never edit PRD state |
| Task status, dependencies, conflict groups, waves | Anvil State | Read via `status/list/show`; never mark done without Anvil apply/landing |
| Claims, leases, generations, worktrees | Anvil State | Acquire via `claim`; sidecar mirrors claim metadata and coordinator session bindings |
| Work packet and allowed paths | Anvil State | Read via packet JSON; expanded boundaries audited in sidecar |
| Clean-copy proof/evidence | Anvil State | Trigger via `submit --fresh --wait --json`; sidecar records claim-bound proof metadata and rejects stale/missing evidence |
| Review decisions and landing | Anvil State | Mutated only by authorized Delivery composite/granted workflows after git landing and lock prechecks |
| Coordinator lease/mode, grants | Hermes Swarm sidecar | Created/consumed only under authority rules; never authoritative for Anvil task status |
| Frozen snapshot/manifest and review provenance | Hermes Swarm sidecar | Exact-tree snapshot + per-role tokens/verdicts bound to live Anvil head/tree/PRD |
| Coordination events/replay | Hermes Swarm sidecar | Append-only, redacted; private transcript refs separate; public export strips secrets |

**Conflict rule:** if sidecar state conflicts with live Anvil State, or a required field is missing/ambiguous, the command fails closed and holds. Sidecar records never override Anvil records.

## Integration contract rules

1. **Version and schema check:** record `anvil-rs --version` and verify the canonical JSON envelope shape (`ok`, `command`, `data`/`error`) for each command used.
2. **Exact fields, no inference:** required fields include task status, claim ID, submitted/verified head SHA, tree SHA, landed commit, PRD digest, allowed paths, and rejection/claim lifecycle fields. Missing or conflicting fields -> fail closed.
3. **No fallback writes:** if `anvil-rs` is unavailable, unparseable, or the hub is unreachable, Hermes Swarm must hold; it must not create local state to continue.
4. **No direct SQLite/event-log writes:** the sidecar SQLite database is Hermes Swarm's own file. Anvil state is mutated only through `anvil-rs` commands.
5. **Mutating command ordering:** zero-mutation live Anvil prechecks happen before any grant consumption or mutation. For landing, git fast-forward + receipt happens under the sidecar/landing lock before `apply --decision approved` then `apply --landed`. For `decision_rejected`, archive the worktree if it exists before calling Anvil; sidecar `claim_state` becomes `terminated` only if post-call verification confirms Anvil closed/released the claim, otherwise `held` with reason `rejected_claim_open`.
6. **Refusals:** an Anvil refusal (dependency, claim, overlap, stale base, evidence gate) is preserved and reported; never retried with `--force` or bypassed. Operator grants govern terminal/recovery actions only.
7. **Secret hygiene:** never log auth tokens, grant bearer tokens, or environment credentials. Policy configuration stores only allowlisted self-hosted origins and the name of a local auth variable, not secret values.
8. **Policy allowlist:** local/self-hosted Anvil origins only; external/commercial direct API/API-key providers fail closed for M1. Delegates remain on `llm.primary` via the Anvil provider.

## Required M1 command families

Exact CLI flags and JSON fields require pre-build verification; the families are:

- read/status: `status`, `list --waves --prd`, `show`, `packet`, `prd show`;
- claim/lease: `claim` with isolated worktree and explicit actor/TTL; release/takeover behavior verified;
- submit: `submit --fresh --wait --json` from the claimed worktree with clean-copy proof;
- review/decision: `apply --decision approved|rejected`, `apply --landed --commit`, `apply --reject`, `apply --reopen`, conditional `apply --supersede`, `release`;
- hooks/heartbeat: heartbeat contract for lease renewal (and later hook installation).

The full design command contract is in [`docs/design/m1-plan.md`](../design/m1-plan.md).

## Compatibility and change control

- Pin the tested `anvil-rs` binary version in the implementation package and in test docs.
- Re-run the pre-build interface checks whenever the pinned Anvil State-RS version changes or when central hub/MCP mode is enabled.
- Treat upstream schema changes as breaking until verified; fail closed rather than guessing new fields.
- Upstream changes to Anvil State-RS are out of scope for this repo unless the operator authorizes a separate contribution.
