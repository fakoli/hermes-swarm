# M1 mandatory pre-build interface verification

Status: **unchecked**. M1 coding must not start until every item is verified against the pinned environment/version or has a documented fail-closed fallback. Record the date, operator, installed versions, and observed output paths (never secrets) below each item.

## A. Anvil State-RS CLI and JSON schema

- [ ] Record installed `anvil-rs --version` and commit/package pin.
- [ ] Verify canonical JSON envelope shape (`ok`, `command`, `data`/`error`) and strict parse/fail-closed behavior for each command used.
- [ ] Verify exact command/flag syntax for:
  - [ ] `status`, `list --waves --prd`, `show`, `packet`, `prd show --json`;
  - [ ] `claim --worktree --actor --ttl-secs`;
  - [ ] `submit --fresh --wait --json`;
  - [ ] `apply --decision approved`, `apply --decision rejected`, `apply --landed --commit`, `apply --reject`, `apply --reopen`, `apply --supersede`;
  - [ ] `release`, expired takeover vs `release --force`/`--acknowledge-release`;
  - [ ] heartbeat renewal mechanism.
- [ ] Verify whether `apply --decision approved` or `apply --landed` removes the claim worktree automatically, or whether explicit post-landing cleanup/prune is required.
- [ ] Verify whether `apply --decision rejected` releases the active claim and/or removes the claim worktree. Record behavior used by `terminate-decision`: terminated only if claim closes, otherwise `held` + reason `rejected_claim_open`.
- [ ] Verify `apply --decision approved --no-complete` behavior and whether M1 uses it.
- [ ] Verify JSON fields and paths for task status, recorded claim_id, submitted/verified head_sha, tree_sha, landed_commit_sha across `needs_review`, `done`, and landed states. If fields are omitted after done/landed, define and verify a read-only fallback using Anvil attempt history/event log or sidecar receipt + git ancestry/tree equality; fail closed on ambiguity.
- [ ] Verify packet JSON `allowed_paths[]` and fallback when absent (explicit globs or packet files + expand-boundary; always exclusions).
- [ ] Verify PRD digest field/source for live PRD equality checks.
- [ ] Confirm `apply --supersede` support; drop it from M1 Type 2 admin actions if unsupported.
- [ ] Verify central hub behavior (fail closed when configured hub unreachable; no local fallback state) if hub mode is enabled.

## B. Hermes delegate/session contract

- [ ] Verify whether `delegate_task` is background/non-blocking or synchronous/blocking on each Hermes surface used.
- [ ] Verify `action=list`/`steer`/`stop`/`continue` behavior and returned fields.
- [ ] Verify delegation_id, subagent_id, live transcript path, manifest/session layout, and transcript internal start timestamp field.
- [ ] Verify `HERMES_SESSION_ID` and `HERMES_DELEGATED_CHILD_CONTEXT` propagation across coordinator and children; Execute must reject delegated children.
- [ ] Verify blocking keepalive plan: pre-batch TTL extension to configured cap (no detached watchdog) and confirm the cap aligns with Anvil lease ceiling.
- [ ] Verify background heartbeat polling path and transcript readability on disk.

## C. `anvil-review` integration

- [ ] Verify effective config/resolved route dump or direct config parsing fallback (unknown-key rejection) with pinned `$HOME/.config/anvil-review/config.toml` path and canonical XDG dirs.
- [ ] Verify fail-closed rejection of repo-local config.
- [ ] Verify pi provider registry allowlist for the configured local `llm.primary` through the Anvil provider; verify subscription fallback/adjudicator routes (`agy`/`codex`) and disabled `claude` route.
- [ ] Verify Case File flags for `base_sha..head_sha` diff range + head binding.
- [ ] Verify output schema, severity/verdict vocabulary, assistant-message-only extraction, and failure-row extraction.
- [ ] Verify disposable detached/clean read-only worktree clone at frozen head; pre/post cleanliness and HEAD checks; finally cleanup; orphan review-tmp pruning.
- [ ] Verify max 2 retries (3 attempts) for error/timeout; refused immediately terminal; internal heartbeat loop.

## D. Git/snapshot invariants

- [ ] Verify integration branch resolution comes from per-repo config (recommended; default `main`) rather than a global policy key, and record the chosen path.
- [ ] Verify exact-tree materialization works with `.gitattributes` export-ignore/export-subst fixtures; submodule/gitlink mode `160000` fails closed.
- [ ] Verify snapshot manifest hashing/sealing/cleanup with symlinks (no dereference) and `chmod a-w`/`u+w` sequencing.
- [ ] Verify zero-merge checks (`git rev-list --merges --count base..head == 0`) and rebased/non-fast-forward submit behavior with stored base_sha.
- [ ] Verify parent repository clean + checked-out integration branch (non-main/detached fail closed).

## E. Kanban optional passive mirror

- [ ] Verify whether Kanban supports atomic sentinel assignee at creation and no default assignee.
- [ ] If unsupported, set mirror-disabled fallback and do not attempt partial mirror behavior.
- [ ] Verify no Kanban worktree/direct DB writes and no dispatch-eligible mirror cards.

## F. Policy, state paths, and safety

- [ ] Verify default sidecar state dir `$HERMES_SWARM_STATE_DIR` (planned default `~/.local/state/hermes-swarm`), per-repo DB key, snapshots path, preserved dead work path, review-tmp path, and build/cache dirs are created safely with owner-only permissions.
- [ ] Verify `policy.toml` is operator-owned read-only with allowlisted self-hosted Anvil origins and local auth variable name only (no secret values).
- [ ] Verify all outputs redact tokens/credentials and transcript paths in public replay exports.
- [ ] Record any unresolved item as a documented fail-closed hold, not an assumption.
