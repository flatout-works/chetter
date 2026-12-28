# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] - 2026-08-06

First tagged release of Chetter: a self-hosted MCP server and runner fleet for
autonomous AI development tasks.

### Added

- **Tasks & sessions**: submit, track, and resume AI development tasks through MCP tools
  (`chetter_submit_task`, `chetter_recover_task`) or the web UI; resumable agent
  sessions (harness sessions or gVisor checkpoints) with task recovery from session exports.
- **Runner fleet**: Docker and Kubernetes execution with gVisor/runsc sandboxing,
  enforced isolation admission, per-task memory/CPU limits, heartbeat-based fleet
  health, draining, and self-test profiles (`chetter_run_self_test`).
- **Harnesses**: OpenCode, Claude Code, Pi, CodeWhale, and Codex execution with an
  in-session runner bridge exposing task artifacts and GitHub tools.
- **Triggers**: GitHub webhook triggers (push, PR review, issues, comments), cron
  triggers, and manual test runs for external-event triggers.
- **Web UI**: task dashboard, fleet view, trigger management, audit log, diagnostics,
  settings, and OIDC/OAuth SSO (Okta) with admin/team-group mapping.
- **Databases**: MySQL, TiDB, and PostgreSQL support via goose migrations.
- **Operations**: `/healthz`, `/readyz`, and `/api/server-info` endpoints; server
  version (`x.y.z`), git hash, and uptime shown in the UI footer.

### Changed

- Database tables renamed from `chetter_*` prefixes to unprefixed names (migration 052).
- Claiming optimized with an in-process notifier, cutting idle DB polling ~20x.

### Fixed

- Runner claiming on TiDB serverless (`SKIP LOCKED` planner bug) via a `NOT EXISTS`
  rewrite.
- Session timezone bug: TiDB session time zone must be UTC or fleet presence expires.

Detailed per-day history of everything that went into this release is below.

## 2026-12-27

### Fixed

- Patched Go dependencies and the static Docker CLI in the server and runner
  images to clear reported vulnerability findings: `github.com/go-jose/go-jose/v4`
  v4.1.4 → v4.1.9, `golang.org/x/text` v0.40.0 → v0.45.0, and `golang.org/x/net`
  v0.58.0 → v0.65.0 in the runner (with the accompanying `x/sys`, `x/term`, and
  `x/tools` bumps). The runner's pinned static docker CLI was updated from
  29.7.2 (built with Go 1.26.5, the source of its stdlib findings) to 29.10.2
  (built with Go 1.27.5), clearing the remaining standard-library findings.

## 2026-10-20

### Documentation

- Website updated to surface the trigger experiment-and-promote loop shipped on
  2026-10-10: the main page's automation row now describes a trigger starting as
  a runtime database draft that the definitions sync never touches, then being
  promoted to a reviewed definition file with `chetter_promote_trigger`, and the
  deliberate, audited `adopt: true` opt-in required to take over a live draft's
  id and run history (a name collision without it fails the sync instead of
  overwriting the draft). The technical page gains a Triggers card covering
  ownership reporting (`source`, `managed`, `source_path` and the `source`
  filter), the draft-to-promotion path with `dry_run` preview and the
  credential-shape scan, and the Web UI's draft badge, ownership filters, and
  promotion panel; its Definitions card notes the database-draft exemption from
  sync.

## 2026-10-10

### Added

- `TriggerService.PromoteTrigger` over ConnectRPC, so the web UI can reach the
  same promotion logic the `chetter_promote_trigger` MCP tool uses. It is a thin
  adapter over the shared `Service.PromoteTrigger`: rendering, validation, the
  secret scan, and the proposal call live once in the service, and this RPC only
  exposes them. `PromoteTriggerRequest`/`PromoteTriggerResponse` always return
  the rendered content so the UI can show the exact bytes before a PR exists,
  and refusals (already managed, secret-shaped content, name taken) return
  `FailedPrecondition` so the UI can separate user-correctable errors from a
  server fault. The registration is guarded by the existing compile-time
  interface assertion in `server.go`.

- Web UI trigger promotion panel and draft affordance: a draft-only
  `PromotePanel.svelte` renders a database trigger as canonical definition YAML
  and opens a definition proposal PR through the new RPC. "Preview YAML" calls
  the same endpoint with `dry_run` and shows the exact bytes and target path in
  a modal before any branch exists; "Promote…" confirms and reports the PR link.
  Scope, repository, and team are selectable because the definition's location
  in the definitions repository is not derivable from the trigger row, and the
  panel renders nothing for a Git-managed trigger. The triggers list gains an
  amber "draft" badge mirroring the existing gray "git" badge plus
  Git-managed/Drafts toggles backed by URL state (shareable filtered views,
  mirroring the MCP `source` filter), the trigger detail page gains a "draft"
  badge, and the ownership/type filter logic is extracted into
  `triggerFilters.ts` with unit tests.

### Changed

- buf remote plugins are pinned to the versions that produced the committed
  generated code — protoc-gen-go v1.36.12, connectrpc/go v1.19.2, and
  protoc-gen-es v2.15.0. They had been unpinned since June 2026, so an
  unpinned `make generate` pulled the newest plugins and emitted Connect v2
  while `go.mod` is on connect v1.19.2, rewriting every generated file with
  imports the code does not build against.

### Documentation

- `docs/plans/2026-10-09-001-feat-trigger-promotion-ux-proposal.md` amended to
  record that the ConnectRPC `PromoteTrigger` RPC now ships (closing the
  adapter gap the proposal had flagged as blocking) and to reorder the build
  order to the remaining frontend work.

## 2026-10-09

### Added

- Trigger promotion from a database draft to a Git-managed definition: the new
  `chetter_promote_trigger` tool renders a hand-created trigger as canonical
  definition YAML and opens a definition proposal pull request through the
  existing proposal path, so an operator can create a trigger directly in the
  database, iterate on it manually, and then promote it to a reviewed file in
  the definitions repository. The input takes a scope (`global`, `team`, or
  `repo`) and derives the definition file path the scanner expects
  (`global/triggers/*.yaml`, `groups/<team>/triggers/*.yaml`,
  `repos/<owner>/<repo>/triggers/*.yaml`), rejecting path traversal in the
  trigger, team, and repo names. `dry_run` renders and validates without opening
  a PR; a secret scan refuses credential-shaped content in the rendered prompt
  (exempting the sanctioned `*_env: VAR_NAME` reference convention) unless
  `allow_secret` overrides it with a recorded warning; promoting a
  trigger that is already Git-managed is refused. Rendering inverts the sync's
  write transforms — unfolding the flat `trigger_config` keys, recomputing the
  per-scope header comment, and stripping the configured `AGENT_IMAGE_PREFIX`
  from the stored image — via a new `pkg/definitions` renderer whose semantic
  round-trip is asserted over the live definition corpus and vendored fixtures.

- Trigger ownership visibility in `chetter_list_triggers`: each record now
  exposes `source_id`, `managed`, `source` (`"config"` for Git-managed triggers,
  `"database"` for hand-created drafts), and `source_path` (the definition file,
  for managed triggers), and a new `source` filter accepts `"database"`,
  `"config"`, or a definition source ID so an operator can list just the drafts.

### Fixed

- Definitions sync could silently overwrite a database-created trigger: the
  name-keyed upsert assigned `source_id` unconditionally, so a definition
  landing with the name of a hand-created draft replaced its prompt and
  configuration and re-attributed its entire run history to Git, with no diff or
  audit event. The sync now refuses a definition that would take over a row with
  `source_id` NULL unless it opts in with `adopt: true` (a new trigger schema
  field), failing the whole sync before any state is written; both refusals and
  deliberate adoptions are audited as `trigger_sync_collision`. Deliberate
  adoption preserves the row id and run history.

### Documentation

- `docs/TRIGGERS.md` gains a "Git-Managed Triggers Versus Database Drafts"
  section covering the draft lifecycle, promotion, and the adopt guard, and
  `docs/CONFIGURATION.md` notes the guard on trigger definitions.
- New `docs/plans/2026-10-09-001-feat-trigger-promotion-ux-proposal.md` proposes
  the user-facing shape of the promotion loop (an MCP `PromoteTrigger` RPC and a
  Web UI promote panel), noting that the Web UI already badges Git-managed
  triggers and disables their edit/delete controls.
- `docs/plans/2026-10-08-001-feat-trigger-promotion-plan.md` corrected during
  Phase 1 implementation: byte-identical round-tripping of the existing
  definition corpus is not achievable (the files use 12 distinct key orders,
  vary in quoting and blank-line style, and carry free-text comments the parser
  discards), so the acceptance criteria now specify semantic round-trip, render
  byte stability, fixed canonical ordering for new files, and a guard against
  silently dropped flat keys, with vendored fixtures enforcing them in CI.
- The public site's isolation row now reflects the runner's bounded container
  swap headroom (`CHETTER_CONTAINER_SWAP_MB`; the supplied runners default to
  8 GB RSS with swap headroom), matching the technical page.

## 2026-10-08

### Added

- Runner container swap headroom for task sandboxes: a new `container_swap_mb`
  setting (`CHETTER_CONTAINER_SWAP_MB`, default `0`) adds bounded swap on top of
  the resolved RSS cap when building Docker's `--memory-swap`. Compiler-heavy
  tasks (Nim, govulncheck, OSV) that peak past the cap now spill to swap instead
  of being OOM-killed at it, while the RSS cap still bounds resident memory.
  Because Docker OOM-kills at memory+swap rather than memory, the headroom is
  recomputed on top of the stricter of the runner and task limits, so a task cap
  tightens `--memory` only. `0` preserves the previous zero-swap behavior
  exactly; invalid values are rejected at load time.

### Changed

- Compose runner memory defaults raised from 4 GB to 8 GB RSS with 4096 MiB of
  swap headroom (`CHETTER_CONTAINER_MEMORY: 8g`, `CHETTER_CONTAINER_SWAP_MB:
  4096`) on both runner services, so a transient build spike spills instead of
  dying at the cap. `CHETTER_CONTAINER_MEMORY` is now documented as a plain
  `--memory` RSS cap rather than being passed as both `--memory` and
  `--memory-swap`.

## 2026-10-04

### Fixed

- Niffler's timeline now uses complete assistant messages, structured tool-call
  start/done frames and deduplicated terminal outcome/usage. Token activity
  produces rate-limited liveness rather than fragment rows; partial output is
  retained for interrupted rounds. Task images must be rebuilt after proxy
  updates, independently of the runner deployment.

- Pending isolated tasks no longer fail with a misleading “no gVisor” error
  during deployment drains. Fresh draining/stopping runners still establish
  isolation capability while admission remains closed; stale or unisolated
  fleets still fail closed.

- Codex progress batches token deltas between structured activity/terminal
  boundaries instead of persisting one task-progress row per fragment.

- Resumable workspace retention no longer leaks stopped task containers:
  harness resumes keep the bind-mounted state but discard the old container.
  The shared-daemon reaper protects live attempts and real ready checkpoints,
  not sessions alone or GC-cleared checkpoint records.

- Repository-less tasks, including every "all harnesses" diagnostics check,
  no longer panic during shared Git workspace preparation. Splitting an empty
  repository set returns no primary or secondary checkout, preserving askpass
  setup and the existing Git identity policy. Regression tests cover all six
  harnesses reaching configuration and cleaning up their execution state.

## 2026-10-02

### Added

- Niffler harness selection across task/trigger APIs, definitions, model catalog,
  runner configuration and web UI. A Chetter-owned authenticated HTTP proxy
  drives an isolated Niffler/NATS stack through the existing serve lifecycle,
  bootstraps task MCP capabilities, injects agent/skill definitions, streams
  progress and token usage, exports complete transcripts, and resumes persisted
  native conversations. The full pinned Niffler stack ships in the shared
  agent base alongside all other harnesses, so every standard agent image
  supports it. Fleet self-tests include Niffler. Turns, MCP bootstrap,
  cancellation and canonical export use Niffler's native `cli run` driver;
  authoritative per-turn usage is deduplicated by turn ID, including reported
  cache-write and reasoning tokens. See `docs/NIFFLER.md`.

### Fixed

- Malformed task environment variable names were accepted and could bypass the reserved-name blocklist (issue #448, merged in #452): validation now requires each raw env var name to be a plain identifier (`[A-Za-z_][A-Za-z0-9_]*`) before any blocklist comparison. Docker splits `-e "<key>=<value>"` at the first `=`, so a submitted name like `PATH=/evil` previously reached the container as the managed name `PATH`, defeating the `PATH`/`HOME`/`LD_PRELOAD` blocklist and the runner-side `IsManagedEnv` guard. Malformed names are now rejected at submission with a clear `env[...] invalid environment variable name` error, and the same rule is applied to `CHETTER_ENV_BLOCKED_NAMES` and `CHETTER_ENV_BLOCKED_PREFIXES` at startup so a mistyped blocklist entry fails closed instead of silently never matching.

## 2026-09-25

### Added

- Multi-repository tasks (issue #434, merged in #446): a task can now reference more than one repository. Submission accepts an ordered repo set — a URL, an optional ref, and a primary flag per entry — where the primary repository keeps the historical single-repo contract at the workspace root and each additional repository is cloned into a deterministic `repos/<slug>` subdirectory. The runner clones every repository before the agent starts (all-or-nothing, with the failing repo named in the status/event text), selects the GitHub App credential per repository so one App with multiple installations uses the correct token per repo (a repository outside the task's set, or one not on GitHub, never receives the primary repository's token), configures the resolved Git identity in the primary and every secondary checkout, and preserves the layout across session resume. The server persists the repo set as a JSON `repos` column on `tasks` and `agent_sessions` (Goose migrations 058 for MySQL/TiDB and 034 for PostgreSQL, plus bootstrap DDL), exposes it in MCP task/session records and the web UI, and authorizes runner GitHub RPC actions against secondary repositories in the task's set. The web UI submit form can add extra repositories and the task detail page lists them; `docs/HARNESSES.md` documents the workspace layout and credential semantics.

### Fixed

- The `harness:claude-code` self-test check was pinned to `hf:zai-org/GLM-5.2`, which Synthetic no longer serves, so the `harnesses` and `full` self-test profiles could no longer pass. It is repinned to `syn:large:text`, a stable alias that always resolves to Synthetic's current large-text model (matching the model catalog's claude-code default) so the pin cannot rot the way the old one did (merged in #449).

## 2026-09-24

### Documentation

- Website and technical deck updated (merged in #445, the nightly site task) to reflect the 2026-09-23 behavior changes: the main site's queue row states that each task's deadline is chosen at submission — presets from 15 minutes to 24 hours or a custom value, with the server default as the fallback — and can be extended while the task runs. The archived deck's "Set and extend deadlines" step (renamed from "Extend deadlines") describes the submit-time timeout selector (presets plus a free-form seconds value, with the Default option submitting `timeout_sec` 0 so the server-side default keeps applying, labeled from `/api/server-info`'s `defaultTaskTimeoutSec`), notes that client-side validation mirrors the server's 1-second/24-hour caps, and still documents post-hoc `ExtendTask`. Its Web UI card covers the same selector, and its Scaling card documents the durable drain-request semantics: commands are persisted in `runner_drain_requests` and delivered at-least-once on every heartbeat until the runner reports draining, the claim path refuses new work while a drain is pending so a runner offline at request time observes the drain on return, and rows are no longer dropped on a fixed request-age TTL — the reaper garbage-collects a request only once its runner is demonstrably dead (no `runners` row, or no heartbeat within `drainRequestDeadRunnerGrace`, 24 hours), with `drain_runner` failing closed on database errors.
- `README.md` Build From Source section expanded (merged in #447): documents the required toolchain (Go 1.26+, Node.js 24 + npm, GNU Make), what `make build` produces — `bin/chetter` (MCP server / control plane) and `bin/chetterctl` (token management CLI), with the SvelteKit web UI embedded via `go:embed` — and points at `make generate` for protobuf/sqlc regeneration and `AGENTS.md` for the full developer command reference.

## 2026-09-23

### Added

- Task timeout selection at submit time (merged in #441): the web UI's task submit form gained a timeout selector so a task's deadline is set before it is created instead of submitting and immediately extending it — presets from 15 minutes to 24 hours plus a custom seconds input, with the default option sending `timeout_sec: 0` so the server default keeps applying. `GET /api/server-info` now exposes `defaultTaskTimeoutSec` to authenticated callers so the form labels the default option with the real server value rather than a guess. See issue #435.

### Fixed

- Drain requests for offline runners were silently dropped (merged in #442): `runner_drain_requests` rows were deleted purely on request age (30 minutes), so a runner that was offline when an operator drained it resumed claiming work on return. A pending drain now survives until the runner acknowledges it or the reaper proves the runner dead — `reapStaleRunnerDrains` garbage-collects rows for runners with no `runners` row or no heartbeat within `drainRequestDeadRunnerGrace` (24h) — and `claimOnce` refuses new work while a drain is pending, closing the window between a returning runner's registration and its first heartbeat delivering the drain command. See issue #368.
- Orphaned git zombies after definition-sync cancellation (merged in #440): `Manager.Sync` ran `git pull`/`git clone` with `exec.CommandContext`, whose default cancellation kills only the direct child; git's own children (fetch, merge) survived, and since the MCP container runs `/chetter` as PID 1 with no init, they were never reaped and accumulated as zombies. Git now starts in its own process group and the whole group is killed on cancellation (Unix, with a portable Windows fallback), and the `chetter-mcp` compose service sets `init: true` so tini reaps any adopted orphans as defense in depth. See issue #427.
- Any PR commenter could resume a paused session (merged in #436): a paused session retains repository capabilities, so any user who could comment on or review a Chetter-authored PR could resume it via `ResumeSessionForPR` and steer the agent with attacker-controlled feedback (issue #344). Every webhook resume path — `pull_request_review` and `pull_request_review_comment` feedback, and `issue_comment` on a PR before both the resume and the `/chetter-review` trigger — now requires the feedback author to have repository write access, failing closed on a denied or errored access check. Denials reuse the existing `webhook_author_gate_denied` audit event. Documented in `docs/SESSIONS.md`.

### Documentation

- Website and technical deck updated (merged in #439, the nightly site task) to reflect the authenticated `/api/server-info` split from PR #433: the endpoint stays reachable without credentials for the pre-login `oidcEnabled`/`allowTokenLogin` decision, while version, git hash, uptime, and operational metadata require an admin/team bearer token or OIDC session; the deck's Web UI card notes the SPA now sends its bearer token so the footer populates under token login.
- `AGENTS.md` and `docs/DEPLOYMENT.md` updated in #442 for the drain-request liveness semantics above.

## 2026-09-22

### Fixed

- The web UI footer showed no server version, git hash, or uptime for token-authenticated users (merged in #433): since the 2026-08-26 security hardening, `/api/server-info` returns build identity and operational metadata (`serverVersion`, `gitHash`, `uptimeSeconds`, `startedAt`, `quotaExhausted`, reaper and database posture) only to authenticated callers, but the SPA fetched it without any credentials, so those fields went missing for users logged in with a bearer token (OIDC cookie sessions kept working because the same-origin request carries the session cookie). `fetchServerInfo` now attaches the stored bearer token as an `Authorization: Bearer` header when one is present, before the login decision the endpoint's public fields (`oidcEnabled`, `allowTokenLogin`) serve. A new `web/src/lib/serverInfo.test.ts` asserts the header is sent.
- Two unused `fakeDockerCLI` fields (`removed`, `rmCalls`) flagged by staticcheck (U1000) failed `make check` and, with `arcane-build-deploy` gated on that job, blocked deployments; the fields are removed (the reaper tests assert removals through the fake's `$FAKE_DOCKER_STATE/removed` file), unblocking `make check`.

### Documentation

- Website and technical deck updated (merged in #430, the nightly site task) to reflect the 2026-09-21 behavior changes: the main site's queue row states that a transient missed heartbeat cannot strand a live execution and that a runner never executes the same task twice at once, and its automation row says deliveries are durable — retried with backoff, re-drivable by hand after dead-lettering, and pruned by a retention TTL that never discards retryable work. The archived deck's MCP card names `chetter_retry_callback_delivery` (admin-only) and `chetter_retry_inbound_delivery` (team-scoped), its Resilience card adds `DELIVERY_RETENTION_DAYS` to the retention settings and documents the guarded reset, its Inbound-webhooks card covers `chetter_retry_inbound_delivery`, and its "Renew cheaply" step describes the lease-fence behavior (renewal gated on attempt status and runner ownership rather than lease expiry, reaper/renewal fencing, and the runner refusing a second execution of a task it already runs).

## 2026-09-21

### Added

- Delivery retention for the durable delivery tables (issue #253): `DELIVERY_RETENTION_DAYS` bounds `callback_deliveries`, `inbound_deliveries`, and `webhook_deliveries` the same way `EVENTS_RETENTION_DAYS`/`AUDIT_RETENTION_DAYS`/`ARTIFACT_RETENTION_DAYS` bound their tables. Only terminal rows (`completed`, `succeeded`, `failed_permanent`, `dead_letter`) older than the TTL are deleted; `pending`, `in_flight`, `processing`, `received`, `failed`, and `retry_wait` rows are never removed, so retention cannot discard retryable work. `0` (the default) disables pruning, matching the other retention settings. Documented in `docs/MANUAL.md` and `docs/FEATURES.md`.
- Operator-initiated redelivery for durable webhook deliveries (issue #421): `chetter_retry_callback_delivery` resets a `failed`/`dead_letter` outbound event-callback delivery to a due `pending` row so the existing leased worker redelivers it, and `chetter_retry_inbound_delivery` does the same for `failed_permanent`/`dead_letter` inbound endpoint deliveries. Both clear `attempts`/`error` and set `next_attempt_at` to now; eligible rows are guarded by status so a `completed`/`succeeded` row or a row with a live `in_flight`/`processing` lease is rejected with no state change. Idempotency is preserved (deterministic child-task ids and the `(callback_id, event_id)` / `(endpoint_id, delivery_id)` uniqueness keys), so a retry can never duplicate a task or notification. The callback tool is admin-only; the inbound tool is team-scoped like `chetter_list_inbound_deliveries`, and both write `*_delivery_retried` audit events without payload or secret material. Adds dual-dialect queries `GetCallbackDeliveryRetryState`/`ResetCallbackDeliveryForRetry` and `GetInboundDeliveryRetryState`/`ResetInboundDeliveryForRetry` with regenerated sqlc packages and facade. Documented in `docs/TRIGGERS.md`, `docs/WEBHOOKS.md`, and `docs/MANUAL.md`.

### Fixed

- Double execution of the same task after a lease-fence failure (the 2026-09-20 wowbagger pile-up: one runner executed two sandboxes of the same task, 7.7 GB RSS, host RAM exhaustion). `RenewExecutionAttemptLease` required `lease_expires_at > CURRENT_TIMESTAMP`, so a single missed heartbeat made the lease permanently unrenewable: every later renewal returned 0 rows and told the runner to stop, but if that cancel never landed the execution kept running while the reaper marked the attempt lost and requeued the task, and the runner then claimed the new attempt alongside the old one. The renewal gate is now status + `runner_id` + `claim_id`, all verified by the heartbeat handler against the reported execution; the reaper fences via `FOR UPDATE` on expired rows, so a committed renewal moves the lease forward and the locking read drops the row while a committed reaper marks the attempt `lost` and the renewal's status filter rejects it. A healthy runner therefore always recovers its lease after a transient gap. The runner additionally refuses to start a second execution of a task it is already executing — the new attempt fails fast — so even a control-plane bug can no longer double resource usage. `TestRPCHeartbeatRenewsExpiredExecutionStillOwnedByRunner` replaces the test that pinned the old fence.
- Two defects that kept `make check` red on main since 2026-09-08 (blocking every `arcane-build-deploy` deployment): the PostgreSQL DDL translation only rewrote `TINYINT(1) ... DEFAULT 0`, leaving `webhook_endpoints.enabled` as `BOOLEAN NOT NULL DEFAULT 1` (SQLSTATE 42804) and breaking PostgreSQL bootstrap on every startup; and the callback-delivery statements bound the wrong number of arguments — the MySQL/TiDB branch of `ListCallbackDeliveries` used a 4-placeholder status filter (`(? = '' OR status = ?) ... LIMIT ? OFFSET ?`) but bound only `statusFilter, limit, offset`, and its PostgreSQL mirror `claimDueCallbackDeliveries` repeated `$1` for all three timestamp comparisons while binding three arguments. Both are unified into one `sqlQuery`-expanded statement binding the filter once per placeholder, with regression tests for the parse blocks.

## 2026-09-20

### Fixed

- Runner container leaks that could overload a host (issue #418): task containers whose teardown failed were never retried and never reaped, so on a memory-pressured host a leaked gVisor sandbox could keep running indefinitely. The incident that prompted this (wowbagger, 2 runners on a 16 GB host) left 8 sandboxes running up to 10 days after their tasks were terminal; host load reached 115 on 8 cores, swap filled, TiKV crash-looped, and the control plane became unreachable because the MCP could not reach the database. `removeTaskContainer` and `stopTaskContainer` now retry (2 attempts, `containerCleanupTimeout` raised 30s → 120s) instead of abandoning the container when a single `docker rm -f` is killed by its context, and a container that no longer exists short-circuits via `isContainerGoneError`. A periodic reaper (5-minute interval, 10-minute minimum container age, 2-minute pass timeout) now bounds how long any `chetter-task-*` container can outlive its task, replacing the startup-only sweep that filtered to the runner's own ID and skipped containers whenever a checkpoint listing returned anything.

### Added

- Control-plane-authoritative container reaping (issue #418): because two runners can share one Docker daemon, a runner cannot locally distinguish a leaked orphan from a live sibling's sandbox. The reaper calls `PruneWorkspaces` with the new `container_scope` flag, which relaxes only the *ownership* predicates while the *liveness* predicates (running attempt, retained session, ready checkpoint) always protect live work, and it fails closed when no verdict is available. A new `chetter.workspace_path` container label (the runner-side path, matching `agent_sessions.workspace_path`) lets the server match a container to retained session state; containers predating the label submit an empty path and fall back to task-wide protection. Docker `checkpoint ls` remains a local independent guard.

### Changed

- `deploy/compose.yaml` sets runner-level sandbox caps — `CHETTER_CONTAINER_MEMORY=4g`, `CHETTER_CONTAINER_CPU=2`, `CHETTER_CONTAINER_PIDS=1024` (all env-overridable) — because `CHETTER_TASK_MAX_MEMORY_MB` is per task, not per host: two runners with the previous 8 GB per-task default could each start an 8 GB sandbox on a 16 GB host, and gVisor's sentry lives outside the container cgroup. These caps can only tighten the server's per-task limit. Documented in `runner/README.md`.

## 2026-09-18

### Changed

- `create_task` event callbacks are now durable (issue #405, merged in #414), removing the last at-most-once callback path. `webhook` and `slack` actions already wrote a `callback_deliveries` row in the same transaction as their task event, but `create_task` spawned its child post-commit with only a logged warning on failure, so a replica crash or a failed submission between the event commit and the spawn silently lost the spawned work. All three action types now enqueue in that same transaction and are executed by the leased multi-replica delivery worker, so a persisted event can no longer lack its delivery record. New `action_type` and `child_task_id` columns select the execution path and record the spawned task (Goose migrations 057 for MySQL/TiDB and 033 for PostgreSQL, with `action_type` backfilled from `event_callbacks`); the child task id is derived deterministically from the delivery row, so a replay after a crash adopts the existing child instead of duplicating it, and the callback recursion-depth guard (#312) is re-checked at execution time with terminal failures dead-lettered and audited. `chetter_list_callback_deliveries` now reports all three action types. Documented in `docs/TRIGGERS.md`, `docs/SCHEMA.md`, `docs/MANUAL.md`, and `docs/PLAN.md`.

## 2026-09-11

### Fixed

- MCP endpoints are now allowed on resumable tasks (issue #389, merged in #407): the submission-time rejection that made resumable sessions and `mcp_endpoints` mutually exclusive is lifted. Endpoint names selected at submission are already persisted in the agent session snapshot and resolved to current connection details at claim time, so a resumed harness session gets the same MCP tools as the original run. Resume now validates the session's stored endpoint names before requeueing the task: if a definition was deleted or moved out of scope while the session was paused, the resume fails with an error naming the missing endpoint instead of silently launching the agent headless. Documented in `docs/CONFIGURATION.md`.

## 2026-09-09

### Added

- Host-pressure admission gate on runners (issue #397, merged in #399): before each `ClaimTask` the runner now evaluates a host-pressure gate using the same memory/load sampling as fleet-health telemetry, so it backs off claiming instead of admitting work into a thrashing host. Free host memory (`MemAvailable`) below `CHETTER_MIN_FREE_HOST_MEMORY_MB` (default `1024` MiB; `0` disables) pauses claiming with heartbeat status `admission_paused:memory_pressure`; an opt-in `CHETTER_MAX_HOST_LOAD` (default `0` = disabled) pauses claiming when the host's 1-minute load average exceeds the threshold and reports `admission_paused:host_load`. The pause reason surfaces in the heartbeat/fleet status so deliberate load shedding is distinguishable from a wedged runner, and claim-loop pause/resume transitions are logged once per state change rather than on every backoff interval. The gate is a dynamic ceiling on top of `RUNNER_MAX_CONCURRENT`, never a replacement: healthy hosts keep full configured concurrency, in-flight tasks are never cancelled or lease-dropped, and setting the memory gate to `0` preserves prior behavior. Configured via env vars or the new `runner.min_free_host_memory_mb` / `runner.max_host_load` YAML keys (validated as non-negative, with clear startup errors for invalid values), added to the example `runner.yaml`/`runner.docker.yaml`, and added to the runner JSON schema. Documented in `docs/MANUAL.md`, `docs/DEPLOYMENT.md` (new "Runner self-preservation on memory-constrained hosts" section), and `runner/README.md`. This protects multi-task runners on shared gVisor hosts, where each task's sentry overhead lives outside the container cgroup and is invisible to `CHETTER_CONTAINER_MEMORY`.

### Changed

- Runners now pause task claiming by default when free host memory drops below 1024 MiB (`CHETTER_MIN_FREE_HOST_MEMORY_MB`, issue #397, merged in #399). Previously runners claimed tasks unconditionally as long as concurrency allowed, which let a memory-exhausted host swap into load-100 starvation under sustained task load. Deployments that want the old behavior can set `CHETTER_MIN_FREE_HOST_MEMORY_MB=0`; the load-average gate remains off by default.

## 2026-09-08

### Added

- Durable outbound delivery queue for event callbacks (issue #357, merged in #394): `webhook` and `slack` callback actions were previously dispatched synchronously and in-process, so a transient network failure or non-2xx response dropped the notification permanently (failures were logged only). Every matching event now writes a `callback_deliveries` row (unique per `(callback_id, event_id)`) in the same transaction as its task event at all event insert/dispatch sites (task claim, `recordTaskEvent`, lease-reaper reclaim, task recovery), so a persisted event can never lack its delivery record; post-commit dispatch was limited to the synchronous `create_task` action — the last at-most-once path, removed on 2026-09-18 (see the 2026-09-18 entry above). A leased multi-replica delivery worker claims due rows with `FOR UPDATE SKIP LOCKED` under a 60-second lease (expired `in_flight` leases are reclaimed after a crash) and delivers each attempt through the SSRF-safe client from #337, retrying failures with exponential backoff (1s/5s/15s/30s) up to `max_attempts` (3) before dead-lettering. Retry, dead-letter, and completion transitions are audited (`callback_delivery_failed`, `callback_delivery_dead_letter`, `callback_delivery_completed`), and the new `chetter_list_callback_deliveries` MCP tool lists delivery records (`pending`, `in_flight`, `completed`, `failed`, `dead_letter`) with attempts, next attempt time, and error details. Schema shipped in Goose migrations 055 (MySQL/TiDB) and 031 (PostgreSQL) plus `internal/store/schema.go` bootstrap; the `webhook_deliveries` table continues to cover only inbound GitHub webhook processing. Documented in `docs/TRIGGERS.md`, `docs/SCHEMA.md`, and `docs/PLAN.md`.

- Generic inbound webhook endpoints (issue #120, merged in #395): a new `inbound_webhook` definition type scans `global/webhooks/inbound/*.yaml` and `groups/<team>/webhooks/inbound/*.yaml` with a strict (unknown-field-rejecting) schema, fixed team-ownership rules, filename/name matching, and secrets referenced by environment variable name only (`auth.secret_env`) — never inlined. Definition sync materializes endpoints into `webhook_endpoints` rows with stable opaque public ids (removing a file removes the endpoint), backed by new `webhook_endpoints` and `inbound_deliveries` tables (Goose migrations 056 MySQL/TiDB and 032 PostgreSQL plus `internal/store/schema.go` bootstrap). External systems POST authenticated events to `POST /hooks/inbound/<public_id>`, which enforces content type, a body-size limit (default 1 MiB), per-endpoint fixed-window rate limiting (default 60 requests/minute), a per-endpoint backlog bound (default 200 non-terminal deliveries, answering 429 above it), HMAC-SHA256 or bearer auth from `secret_env`, and delivery-id replay protection, and returns 202 only after the delivery row is durably inserted. A leased delivery worker claims rows atomically (`FOR UPDATE SKIP LOCKED`), recovers stale leases, and performs one `create_task` action per delivery with a deterministic task id so retries can never duplicate tasks; delivery statuses are `pending`, `processing`, `succeeded`, `retry_wait`, `failed_permanent`, and `dead_letter`, with audit events that never carry payload or secret material. New team-scoped MCP tools `chetter_list_inbound_endpoints` (public URL, auth type, secret availability, action, team scope; secret values never returned) and `chetter_list_inbound_deliveries` (statuses, retry attempts, linked task, error text; payloads never returned). Ships a `schemas/inbound-webhook.schema.json` JSON schema, an example `global/webhooks/inbound/ci-build-events.yaml` config, docs (`docs/WEBHOOKS.md`, `docs/SCHEMA.md`), and tests (definition parsing, receiver unit tests, DB integration tests).

### Changed

- Compose deployments now default each runner to one concurrent task (`RUNNER_MAX_CONCURRENT: "${RUNNER_MAX_CONCURRENT:-1}"`, previously hardcoded to `3`), overridable via the `RUNNER_MAX_CONCURRENT` variable in the Arcane project env. The previous default starved small shared hosts: gVisor sentry processes run outside the container cgroup, so each task costs its memory cap plus sentry overhead, and the production runner host (15 GB, shared with the TiDB cluster) accumulated 29 stuck executions in ~24 hours before swapping into load-100 starvation. Deployments needing more throughput can raise the variable explicitly.

## 2026-09-07

### Documentation

- `docs/MANUAL.md` now records why the agent base image pins Mem9 to `@mem9/opencode@0.1.3`: the 0.1.6 release changed its export shape and crashes the pinned OpenCode version's plugin loader, failing every OpenCode task's harness readiness probe. The manual warns against overriding `MEM9_PLUGIN_SPEC` with a newer Mem9 release unless verified against the image's OpenCode version.

## 2026-09-05

### Added

- SSRF-safe destination policy for outbound delivery (issue #337, merged in #382): event-callback webhook and Slack destinations are validated before use and re-checked on every dial, so a callback cannot be aimed at loopback, link-local, private, or cloud-metadata addresses. HTTPS is required by default (`CHETTER_WEBHOOK_ALLOW_HTTP=true` permits plain HTTP), private, link-local, and metadata targets are refused unless `CHETTER_WEBHOOK_ALLOW_PRIVATE=true`, and `CHETTER_WEBHOOK_ALLOWLIST` restricts delivery to an explicit destination list (an invalid allowlist fails startup). Every address a hostname resolves to is checked, not just the first, so a poisoned or rebinding DNS answer cannot slip a blocked address through, and the client dials the validated address rather than re-resolving. Destinations rejected by policy are not enqueued, and a policy change made after enqueue still cannot reach a blocked target. Documented in `docs/TRIGGERS.md` and `docs/MANUAL.md`.

### Fixed

- opencode 1.0.180 config compatibility (merged in #386): the harness config now nests provider `baseURL`/`apiKey` under `options` and writes `external_directory` as `"allow"`, which are the shapes 1.0.180 requires; the previous config was rejected.
- Agent base image harness repairs (merged in #387): a dangling `pi` symlink is repaired and `@mem9/opencode` is pinned back to the loader-compatible `0.1.3`, so OpenCode tasks stop failing at startup. The pin's rationale is recorded in `docs/MANUAL.md`.

## 2026-09-03

### Added

- Configurable structured logging and request IDs (issue #87, merged in #377): `CHETTER_LOG_LEVEL` (`debug`/`info`/`warn`/`error`, default `info`) and `CHETTER_LOG_FORMAT` (`text`/`json`, default `text`) configure the server's slog output at startup, with invalid values failing config validation instead of silently mis-logging. New `internal/requestid` middleware assigns every HTTP request a bounded, sanitized `X-Request-ID` — a valid inbound value is propagated, otherwise one is generated at ingress — returned in the response, stored in the request context, and logged on the ingress line. Both HTTP servers (MCP + runner RPC + webhook, and web API + UI) are wrapped, `/healthz`, `/readyz`, and `/metrics` probes log at debug to avoid noise, and webhook ingress plus async delivery logs carry the request ID so HTTP-level and async processing logs correlate. Task lifecycle logs in the runner RPC path now include `task_id` and `execution_id` alongside the existing `runner_id`/`session_id`. Documented in `docs/MANUAL.md` and `docs/BACKEND.md`.

- Runner-bridge GitHub lifecycle tools: four new MCP tools routed over ConnectRPC so task agents can close out work without raw `gh` write access (previously the `gh` policy wrapper blocked writes and no merge/close/label tooling existed — see the 2026-09-03 PR-audit and nightly stale-issue tasks). `chetter_merge_pr` verifies the PR is open and unmerged, merges with `MERGE`/`SQUASH`/`REBASE` (default `MERGE`), and returns the merge commit SHA; `chetter_close_pr` closes a PR without merging; `chetter_issue_close` closes an issue; `chetter_issue_add_labels` adds labels to an issue or PR. All four are fenced by the existing task/execution/runner/claim authorization (and the task's pinned GitHub installation), log distinct audit events (`github_pr_merged`, `github_pr_closed`, `github_issue_closed`, `github_issue_labels_added`) instead of creating task artifacts, and are allow-listed in the generated OpenCode config. The `gh` wrapper message and docs (`docs/MANUAL.md`, `docs/FEATURES.md`, `docs/IMAGES.md`, runner skill) now list the expanded tool set. Integration tests cover merge happy path, already-merged refusal before the merge call, invalid merge method, close PR/issue, and label updates.
- Configurable structured logging and request correlation IDs (issue #87): `CHETTER_LOG_LEVEL` (`debug`/`info`/`warn`/`error`, default `info`) and `CHETTER_LOG_FORMAT` (`text`/`json`, default `text`) configure the server's slog output at startup; invalid values fail startup with a clear error via config validation instead of silently mis-logging (`internal/logging` builds the handler). A new `internal/requestid` middleware assigns every request a bounded, sanitized `X-Request-ID` — a valid inbound value (≤64 alphanumeric, dash, or underscore characters) is propagated, otherwise a `req_`-prefixed ID is generated at ingress — echoed in the response, stored in the request context, and logged on the ingress line, with `/healthz`, `/readyz`, and `/metrics` probe requests logged at debug to avoid noise. Both HTTP servers (MCP + runner RPC + webhook, and web API + UI) are wrapped, webhook ingress and async delivery logs carry the request ID so HTTP-level and async processing logs correlate, and task lifecycle logs in the runner RPC path now include `task_id` and `execution_id` alongside the existing `runner_id`/`session_id`. Documented in `docs/MANUAL.md` and `docs/BACKEND.md`.

## 2026-09-02

### Documentation

- Website spec sheet corrected (merged in #369, authored 2026-09-01): the queue row still said "60s leases", a figure from the June tuning pass. Since the false-completion lease fix on 2026-07-23, the task lease is 120 seconds, renewed to a fresh 120s window on every runner heartbeat (the heartbeat tick is 5s), with a 30-second reaper recovering dead runners' tasks. The row now states those figures. Only `website/current/index.html` changed — the archived technical deck in `website/old` is not deployed.

## 2026-08-29

### Added

- Server-configurable per-task container memory limit: the new `CHETTER_TASK_MAX_MEMORY_MB` setting (default `4096`, unchanged; values `<= 0` fall back to the built-in default) is stamped into every task request (`max_memory_mb`) and applied by the runner as `docker --memory`/`--memory-swap`. The runner's own `CHETTER_CONTAINER_MEMORY` cap can only tighten it further, never raise it. Both compose files default to `8192` because the previously hardcoded 4096MB limit OOM-killed memory-heavy tasks such as nightly `govulncheck`/`osv-scanner` vulnerability scans. Documented in `docs/MANUAL.md`.

### Documentation

- Website updated to reflect the 2026-08-26/27 changes: the queue row now describes multiple server replicas coordinating through the database alone (no Redis, no broker); the sessions row covers the progress watchdog's busy/idle classification and idle-session continuation nudges; a new security row lists strict OIDC sessions (HS256-only, secure cookies), CSP with hashed scripts + HSTS, per-IP login rate limits, optional bearer auth on `/metrics`, pinned and checksum-verified image downloads, and secret redaction; and the isolation row now states that task containers run with all capabilities dropped and no privilege escalation. The homepage callout also dropped the stale per-execution isolated-Docker-network claim — the legacy bridge/netns/iptables code is gone and gVisor (`runsc`) is the sandbox boundary with the transparent HTTP + DNS proxy as an operational egress control (this was fixed on the technical page in the 2026-08-15 isolation correction but missed on the homepage), and the runtime stat mentions horizontal scaling.
- Website technical architecture page: new Scaling card documenting the five database-only multi-replica coordination tiers and their documented limitations, a Watchdog card (status probes, busy/idle classification, continuation nudges with a fresh per-stall streak and a 10-prompt absolute cap), and a Task setup card (per-harness agent/skill definition injection, 0600 config files). Execution modes card covers Claude Code provider-error parsing, cache token accounting, session status probe + idle continuation, `dontAsk` + strict MCP loading, turn cap, and spend ceiling; the Pi usage/cost parsing with per-message deltas, keepalive progress, model verification, and thinking deltas. Execution backends card covers the PodDisruptionBudget, `terminationGracePeriodSeconds: 120`, `maxSurge 1`/`maxUnavailable 0` rolling strategy, topology spread, and the safe-to-evict annotation. Isolation, Web UI, Server, and Database cards updated for cap-drop/no-new-privileges, the non-root MCP container, OIDC/CSP/rate-limit/token-login hardening, `/metrics` bearer auth, and the coordination tables. Stale pre-migration-052 table names corrected (`chetter_webhook_deliveries` → `webhook_deliveries`, plus `task_events`/`audit_log`/`task_artifacts`/`agent_sessions`).

## 2026-08-27

### Documentation

- Docs overhauled for currency and consistency: root `CHETTER.md` moved to `docs/WHY-CHETTER.md` and indexed under Positioning; stale MCP tool names corrected (`task_events` — was `chetter_task_events`, `chetter_list_trigger_runs` — was `chetter_list_schedule_runs`, and the `trigger_runs` table — was `chetter_schedule_runs`); the non-existent `chetter_extend_task` MCP tool removed, noting that deadline extension is a web UI / ConnectRPC (`ExtendTask`) feature; previously-undocumented tools now covered (event callbacks, webhook deliveries, definitions read + proposal, self-test); a new Event Callbacks section added to `docs/TRIGGERS.md`; `/metrics` auth claims corrected (`CHETTER_METRICS_AUTH_TOKEN`); `docs/PLAN.md` P4 status corrected (event-callback action failures are logged only, with no outbound delivery queue; `webhook_deliveries` covers inbound webhooks); `docs/STATS.md` regenerated.
- Stale one-off `LASTWEEK.md` removed (a manual snapshot superseded by `CHANGELOG.md`).

## 2026-08-26

### Added

- Database-only multi-replica coordination: the server now supports horizontal scaling across replicas without Redis or external pub/sub. Five tiers ensure correctness: claim wake-up via a polled `claim_notify_counter` table (~1s, replacing the single-replica in-process-only notifier), cron deduplication via `trigger_locks` rows locked with `SELECT ... FOR UPDATE` plus a persisted `last_triggered_at` interval marker (and a re-checked `enabled` flag, so enable/disable/delete converge within one tick), strict pending admission via an `admission_locks` row lock in a `READ COMMITTED` transaction (concurrent replicas cannot overshoot `CHETTER_MAX_PENDING_TASKS`), durable `runner_drain_requests` delivered at-least-once on every heartbeat until the runner reports a draining status (the ack) with unacknowledged rows dropped after 30 minutes (`drain_runner` fails closed on DB errors), and cross-replica event catch-up where task-event and fleet streams poll the DB every 1s alongside the local event bus. Adds coordination schema + seed rows, Goose migrations 054 (MySQL/TiDB) and 030 (PostgreSQL), a migration regression test, and integration tests for cross-replica claim wake-up, drain delivery/ack/TTL, redaction, and strict admission. Persisted task-event payloads are now snapshotted after redaction scrubbing (a pre-redaction snapshot could previously leak). Streams degrade gracefully on transient DB errors instead of disconnecting viewers. `AGENTS.md`, `docs/BACKEND.md`, and `docs/DEPLOYMENT.md` document the coordination model and its limitations (per-replica redaction, timestamp-based event cursors, eventually consistent trigger toggles, at-least-once drain delivery).
- Security hardening for the web UI, webhook, runner, and deployments: OIDC sessions are HS256-only with issuer and required-expiry validation, use config-derived secure cookies (`__Host-chetter-session` on HTTPS, `SameSite=Strict`), require a minimum 32-byte session secret, and no longer embed the raw upstream ID token; logout uses the configured origin and `client_id`, never request headers; OIDC login/callback endpoints are per-IP rate limited with `Retry-After`; responses carry a CSP with script hashes computed from the served `index.html` (no `unsafe-inline`), X-Frame-Options, nosniff, Referrer/Permissions-Policy, and HSTS on TLS; `/api/server-info` exposes only `oidcEnabled`/`allowTokenLogin` publicly; `CHETTER_ALLOW_TOKEN_LOGIN` disables browser token login (frontend loads server capabilities before honoring URL/`localStorage` tokens); optional bearer auth for `/metrics` via `CHETTER_METRICS_AUTH_TOKEN`; HTTP read/idle/header limits on both servers; the webhook rejects non-POST methods; runner config is written under umask 077; Docker task containers run with `--cap-drop ALL` and no-new-privileges; K8s task pods drop all capabilities with no privilege escalation; the MCP deployment runs non-root; Compose binds to `127.0.0.1` by default; the agent base image pins and SHA-256-verifies the gh, Node, and OpenCode downloads. `docs/DEPLOYMENT.md` and `docs/MANUAL.md` document the new settings.
- Claude Code harness improvements (phases 1–4, see `docs/plans/2026-08-26-001-claude-code-harness-improvements-plan.md`): agent and skill definitions are now injected into `.claude/agents/` and `.claude/skills/` (shared `skilltar` package with the OpenCode harness); agent personas are appended via `--append-system-prompt-file` instead of replacing Claude Code's built-in prompt; cache tokens are accounted (`usage.cache_read_input_tokens`/`usage.cache_creation_input_tokens`); a session status probe (`GET /session/{id}/status`) and idle-session continuation (`POST /session/{id}/continue`, resume-based) let the progress watchdog tell hung generations from finished turns and continue idle sessions; subagent text and hook lifecycle events stream into live progress (`--forward-subagent-text`, `--include-hook-events`); `MAX_MCP_OUTPUT_TOKENS` defaults to 50000 (overridable via `CHETTER_CLAUDE_MAX_MCP_OUTPUT_TOKENS`); `--max-turns` is raised to 500 with a `CHETTER_CLAUDE_MAX_TURNS` override; an optional per-task spend ceiling is available via `CHETTER_CLAUDE_MAX_BUDGET_USD`; `--permission-mode dontAsk` plus strict MCP loading (`--mcp-config .claude/chetter-mcp.json --strict-mcp-config`) stop a cloned repository from registering its own MCP servers; `--add-dir /tmp` matches OpenCode's scratch allowance; provider errors are preserved instead of being reported as success. `docs/HARNESSES.md` documents the new capabilities.
- Pi harness improvements (phases 1–4, see `docs/plans/2026-08-26-002-pi-harness-improvements-plan.md`): the RPC path now parses the cumulative usage object Pi serializes at the top level of every `message_update` event (`input`/`output`/`cacheRead`/`cacheWrite`/`reasoning` plus `cost.total` in dollars) into `task.TokenUsage`, with deltas against a per-message baseline so interrupted streams never double-count and follow-up messages in the same session contribute their own totals; all terminal publish sites report the accumulated usage instead of `task.TokenUsage{}`. Keepalive progress is published during silent stretches (after 3s without a detail: "pi: running", "pi: running (tool in progress)", or "pi: retrying") so a live task no longer looks stuck. A requested provider/model is verified against Pi's `get_available_models` RPC response right after the readiness probe, failing fast on a model the running Pi build lacks (fail-open by design — a failed probe only warns). The documented meaning of `--approve` is corrected: it is Pi's project-trust override (`projectTrustOverride`), not a tool-approval bypass; in headless RPC mode extension UI requests are auto-answered with `cancelled: true`. Git-backed skill definitions are extracted with the shared `skilltar` package into `.pi/skills/<name>/`, and a task agent definition is written to `.pi/agent/system-prompt.md` (0600) and passed via `--system-prompt` so the persona composes with Pi's coding-assistant default prompt. The progress watchdog is now wired into the single-threaded RPC event loop: `get_state` probes run on their own goroutine and are routed back through an RPC probe hub, classifying `isStreaming`/`isCompacting`/`pendingMessageCount` into busy/idle (a busy harness is tolerated for quiet reasoning; only an idle agent advances to continuation/failure), and stalled tasks are nudged with Pi's native post-turn `follow_up` command instead of a resume-based continue — stuck cancellation interrupts the blocking line read and reports a quantified "stuck harness" error. `thinking_start`/`thinking_delta` events publish `pi: thinking…` progress (reasoning tokens counted separately via `usage.reasoning`), and runner-owned config files (`settings.json`, `.pi/settings.json`, `models.json`, `.mcp.json`) are all written mode 0600 with a regression test pinning the headless settings shape. `docs/HARNESSES.md` documents the new capabilities.

### Changed

- Kubernetes runner deployment hardened against needless pod churn and mid-task termination: a new `PodDisruptionBudget` (`deploy/k8s/poddisruptionbudget.yaml`, `minAvailable: 1`, included in the kustomization) gates voluntary evictions (node drains, autoscaler scale-down, cluster upgrades) so in-flight tasks are not torn down when the runner pod is evicted. The runner Deployment now sets `terminationGracePeriodSeconds: 120` (headroom above the 60s drain + 30s hard-kill budget), an explicit `maxSurge: 1 / maxUnavailable: 0` rolling strategy (replacement runner comes up Ready before the old pod is terminated), best-effort `topologySpreadConstraints` across nodes for multi-replica fleets, and the `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` annotation. The k3s single-node manifest matches the 120s grace period. `docs/EKS.md`, `docs/K3S.md`, and `docs/DEPLOYMENT.md` document the disruption-protection model, its limits (node failure/OOM/spot reclamation still kill the runner pod; GC then deletes its owned agent Pods and the reaper re-queues the task after lease expiry), and the node-drain workflow (`--disable-eviction` or scale to 2 replicas first).

### Fixed

- Claude Code harness headless hardening (Phase 1): the proxy now parses the documented `errors[]` array on result error arms (`error_max_turns`, `error_during_execution`, `error_max_budget_usd`, `error_max_structured_output_retries`) so max-turns and budget failures surface their real message instead of a subtype fallback; `--max-turns` was raised from 100 to 500 with a `CHETTER_CLAUDE_MAX_TURNS` override while timeout, watchdog, and API retries still bound runaway loops; the proxy passes `--permission-mode dontAsk` (the documented fail-closed headless mode) instead of the undocumented `skipPermissionsOnAllowed` key; it writes `.claude/chetter-mcp.json` (mode 0600) and passes it via `--mcp-config --strict-mcp-config` so a cloned repository cannot register its own MCP servers (which `-p` mode would otherwise load without approval — skipped entries already fail via `system/init` `mcp_server_errors`); it adds `--add-dir /tmp` for scratch-space parity with OpenCode; and `.claude/settings.json` is written with mode 0600. `docs/HARNESSES.md` documents the `dontAsk` permission policy and strict MCP loading.
- Claude Code harness: provider errors are preserved instead of reporting "Claude result reported success". Claude Code returns `is_error:true` with the provider failure text in the `result` field, which the proxy previously ignored in favor of the contradictory `subtype: 'success'`, misreporting 429 rate limits and other provider failures. The proxy now extracts errors in priority order (error field, login heuristics, message, result, retry metadata, subtype), tracks structured `system/api_retry` events (attempt, max_retries, error_status, error category) as a fallback when the terminal result has no error text, detects non-empty `mcp_server_errors` in `system/init` so a failed runner-bridge or Chetter MCP server surfaces immediately, fails closed when Claude exits cleanly with no result event, and bounds error messages at 4 KB with UTF-8-safe truncation. The harness replaces bare `system.api_retry` with full rate-limit detail and decodes the proxy JSON error envelope so rate limits map to `model_error`.
- Runner/deployment security hardening: runner config is written under umask 077; Docker task containers run with `--cap-drop ALL` and `no-new-privileges`; Kubernetes task pods drop all capabilities, disable privilege escalation, disable service-account-token automount, and the MCP pod runs non-root with 1 replica; the compose stack binds to `127.0.0.1` by default. `gh`, Node, and OpenCode downloads are pinned and SHA256-verified — Node is now downloaded directly from nodejs.org tarballs with checksum verification instead of piping the NodeSource setup script through bash (the Node checksum arg naming was fixed and `.tar.xz` checksums used).

### Documentation

- Agent base image harness/CLI versions bumped and previously unpinned packages pinned: claude-code 2.1.245, codewhale 0.9.11, codex 0.149.1, pi-coding-agent 0.84.3, pi-mcp-adapter 2.27.0, @mem9/opencode 0.1.6, @opencode-ai/plugin 1.18.23, zod 4.4.3, gh 2.98.0, docker 29.7.2. claude-code and pi-coding-agent are now pinned via build `ARG`s for reproducibility. `docs/HARNESSES.md` pinned-version references and the runner daemon Dockerfile docker version were updated.
- New `docs/plans/2026-08-26-001-claude-code-harness-improvements-plan.md` records the Claude Code harness improvement plan (correctness/security hardening, OpenCode parity, observability flags, operational knobs), now marked as implemented; `docs/DEPLOYMENT.md` and `docs/MANUAL.md` cover the web UI/API security hardening config.

## 2026-08-20

### Documentation

- Website technical architecture page updated to reflect the runner drain completion barrier (#313): the Resilience card now describes that after the drain deadline the runner blocks exit until task teardown and terminal `ReportTaskEvents` delivery complete, bounded by `CHETTER_DRAIN_HARD_KILL_TIMEOUT_SEC` (default 60s, replacing `CHETTER_DRAIN_CLEANUP_GRACE_SEC`), with a hard-kill audit log.

## 2026-08-15

### Added

- Live execution telemetry on the task detail page (#319): a new Execution card shows the task's current runner (matched via `currentTaskIds`) with live telemetry from `RunnerFleetHealth` — CPU/memory/disk gauges, a sandbox availability badge, sandbox timing/peak stats, sandbox counters, and runner container caps. The card renders only when the runner reports non-empty telemetry and refreshes every 10s while the task runs; `GetRunnerHealth` failures stay graceful no-ops.
- Startup preflight checks for the UTC session time zone and fail-closed dialect detection (#316): `ApplySchema` now verifies the effective TiDB/MySQL session time zone is UTC before the server starts, rejects explicit non-UTC DSN parameters rather than overriding them, fails closed when dialect auto-detection probing errors, forces UTC on TiDB/MySQL connections via the DSN `time_zone='+00:00'`, and exposes the verified zone via `/readyz` and `/api/server-info` (`dbSessionTimeZone`, `dbGlobalTimeZone`, `dbTimeZoneUTC`). PostgreSQL is exempt because `TIMESTAMPTZ`/`NOW()` interval arithmetic is zone-independent.
- Session lifecycle GC for expired agent sessions (#299): `ExpirePausedSessions` now skips sessions with a pending, claimed, or running user prompt or execution attempt (in-flight fencing), so a just-resumed or actively-executing session survives even past its pause TTL; expiry and artifact GC record `session.expired` / `session.artifact_gc` audit events when they act; and Prometheus exposes `chetter_sessions{status=...}` gauges across all session statuses, including the expired bucket.

### Fixed

- Runner drain completion barrier (#313): after the drain deadline expires the runner force-cancels in-flight tasks and then blocks exit until their teardown (sandbox teardown, workspace destroy, checkpoint/session-export flush) and terminal `ReportTaskEvents` delivery complete, bounded by the new `CHETTER_DRAIN_HARD_KILL_TIMEOUT_SEC` (default 60s), instead of returning after the fixed cleanup grace and losing terminal results mid-report during rolling deploys. In-flight `runTask` goroutines and terminal reports are tracked on `taskWG`/`reportWG`, the terminal-report retry loop is clamped to the remaining hard-kill budget, and a hard-kill audit log lists in-flight executions with their report-delivery status. Replaces `CHETTER_DRAIN_CLEANUP_GRACE_SEC`.
- Runner progress watchdog: real harness progress now resets the per-stall continuation-prompt streak (3 prompts), so a harness that stalls, recovers, and stalls again later gets a fresh budget instead of being killed minutes into an otherwise healthy stall; a new absolute cap of 10 continuation prompts bounds harnesses that only move when prodded. A new `SessionStatusProbe` (implemented by the OpenCode harness via `/session/status`) makes the watchdog skip nudging and tolerate up to 12 minutes of silence while the session reports an in-flight busy turn, instead of killing a slow but live generation. Terminal stuck errors now carry quantified diagnostics (silence duration, prompt totals, last event, turn state).
- Claude Code harness: a "Not logged in · Please run /login" stream-json result — which Claude Code prints as a successful turn when no credential is available — is now classified as a run error, so such tasks fail instead of completing with that text as their summary.
- Claude Code harness: the Bash permission model changed from a per-binary allowlist to a bare `Bash` allow with a narrow deny list (AskUserQuestion plus container-escape and host-control commands such as docker, podman, systemctl, journalctl, sudo, ssh, scp, pkill, kill, shutdown, reboot). Because interactive approval prompts are unreachable in `-p` headless runs, every "ask" became a silent "deny", and Claude's Bash matcher randomly rejected compound commands, redirects, and command substitution mid-task. Deny is evaluated before allow, and the gVisor task container is the actual security boundary. Documented in `docs/HARNESSES.md`.
- CodeWhale harness: token-level event deltas are now coalesced into incremental three-second chunks instead of persisting one `task.progress` event per streamed token (which flooded the distilled timeline with fragments), keeping only `agent_message` text in the final task summary. Synthetic models previously could not run at all — the harness now generates a private custom openai-compatible provider config under `.codewhale` that keeps the API key in the runner environment (`SYNTHETIC_API_KEY`) by reference and points `CODEWHALE_CONFIG_PATH` at it. Thread creation no longer overrides the configured model with the fallback ID.
- Task listings no longer fail the whole query when any task in the result set has no agent session row (legacy tasks predating the `agent_sessions` table): session-derived fields stay empty and a warning is logged instead of returning `sql.ErrNoRows`.
- PostgreSQL exempted from the UTC session startup gate (#316): `Store.Open` skips `VerifyUTCSession` for the postgres dialect (the observed zone is captured for observability only), `/readyz` gates the UTC recheck on non-PostgreSQL, and `server-info` reports exactly the zone verified at startup. `docs/TIDB-WOWBAGGER.md` and `AGENTS.md` now scope the guard to TiDB/MySQL.
- CI deploys serialized (#328): the `arcane-build-deploy` job now runs under a `chetter-deploy` concurrency group with `cancel-in-progress: false`, so concurrent workflow runs for merged PRs queue instead of racing Arcane's `forceRecreate` redeploy (the 2026-08-15 outage was two runs recreating containers that were never started). `ci/drain-runners.sh` now resolves the MCP container by its compose service label (it previously looked for a container literally named `chetter-mcp`) and accepts either `MCP_AUTH_TOKEN` or `CHETTER_MCP_AUTH_TOKEN`, so the drain step actually drains.

### Documentation

- `docs/SESSIONS.md`: resume accepts `paused_waiting_review` sessions and documents the fenced resume status transition that prevents an expired session from being revived (#299); `docs/SCHEMA.md` scopes the UTC session requirement to TiDB/MySQL with the PostgreSQL exemption (#316); `docs/FEATURES.md` notes the live Execution telemetry card on the task detail page (#319); `docs/HARNESSES.md` documents the Claude Code Bash deny-list model.
- Website corrected the isolation model — the claim that per-task Docker networks block lateral movement was removed (the legacy bridge/netns/iptables code is gone); gVisor (`runsc`) is documented as the sandbox boundary with the transparent HTTP + DNS proxy as an operational egress control, not a network security boundary — and surfaced live per-task execution telemetry in the operations spec rows and the Web UI card on the technical architecture page.

## 2026-08-14

### Added

- Event-callback `create_task` recursion guard (#312): each callback-spawned task now records its provenance chain on `tasks` (`callback_parent_task_id`, `callback_depth`; migrations 053 MySQL/TiDB and 029 PostgreSQL). Before spawning, the child depth is derived from the source task and checked against `CHETTER_CALLBACK_MAX_DEPTH` (default `5`; `0` disables): a spawn that would exceed the limit is rejected before task creation — a `task.callback_rejected` event with error `event_callback_recursion_limit` is recorded on the parent task's event stream and an `event_callback_recursion_limit` audit event is emitted. Only the specific recursive chain is stopped; the callback itself stays enabled, so a misconfigured `task.completed` → `create_task` loop can no longer grow the queue unboundedly.

### Documentation

- Website technical architecture page updated for the session-resume UX (#58) — resuming a paused or recoverable session now navigates straight to the new attempt's live task detail page, the resume form is disabled while the request is in flight with duplicate submissions guarded, and backend validation or runner-availability errors surface inline in the resume modal — and for the dual-dialect SQL parity guard now enforced by `make check`: the build fails whenever the MySQL/TiDB and PostgreSQL query sets drift apart, and every query is verified to be materialized in the generated repositories and the `internal/data/` facade.

## 2026-08-13

### Added

- `ops/test-quickstart.sh` gained a `--gvisor` mode: after the plain-Docker run it installs `runsc` in the VM, switches the stack to hardened mode (`USE_GVISOR=true`, isolation enforced), and re-validates that runners advertise isolation, an `isolation=required` task completes under the `runsc` runtime, and the self-test passes under enforcement. Host prerequisites (`/dev/kvm`, libvirt tooling, `curl`, `python3`, `openssl`, `sudo`) are now validated up front, starting `libvirtd` if needed.
- `scripts/gen-stats.sh` generates `docs/STATS.md` — code statistics (LOC by language plus counts for tables, migrations, MCP tools, protobuf RPCs, web routes, and harnesses), excluding generated/vendored paths so output stays deterministic.

### Fixed

- Pending-task admission lock is now only taken when `CHETTER_MAX_PENDING_TASKS` is enabled (default `0` = disabled): submission, recovery, rerun, and session-resume transactions previously serialized on the admission mutex unconditionally, even with the limit off. The unlock is deferred so a panic or early return cannot leave it held. `docs/DEPLOYMENT.md` clarifies that the reaper's lease-expiry recovery can transiently push `pending` above the cap.
- `chetter_task_failures` Prometheus gauge no longer counts every task row: the collector query now filters on `failure_category IS NOT NULL`, so pending, running, and successfully completed tasks no longer roll up into a synthetic `unknown` bucket (that bucket now only reflects tasks that actually failed with an unclassified per-attempt error category).
- Runner sandbox lifetime accounting corrected: `sandbox_lifetime_ms` is no longer double-counted for crashed sandboxes (the crash counter and lifetime accounting now have separate owners), and no lifetime is recorded for sandboxes that never started — serve/resume/RPC teardown is registered only after a successful container start.
- Sandbox crash classification: an OOM-killed container is no longer misreported as `sandbox_crashed` — the runsc/sandbox runtime-error branch is gated on `!OOMKilled`, preserving the caller's `resource_limit` classification; RPC-mode wait-error crashes report `sandbox_crashed` via an explicit error category instead of message-prefix re-derivation.

### Documentation

- New architecture articles indexed from `docs/README.md`: `docs/WEBUI.md` (how the SvelteKit web UI is built — SvelteKit SPA, Tailwind v4 + Flowbite-Svelte, ConnectRPC/protobuf data layer, state stores, auth, and serving via `go:embed`) and `docs/BACKEND.md` (backend design — MCP server/control plane and runner, ConnectRPC surfaces, sqlc dual-dialect data layer, lease-based task claiming, reaper, harnesses, and gVisor isolation), both with code examples.
- README gained a "Validating the Quick Start" section documenting `ops/test-quickstart.sh` usage for the plain-Docker and `--gvisor` validation runs.

## 2026-08-06

### Added

- Versioned releases: `serverVersion` is now injected via ldflags from `git describe` (Makefile `VERSION`, default `dev`), and `/api/server-info` reports `uptimeSeconds` and `startedAt`. The web UI footer shows the server version as `x.y.z-githash` with live uptime. A new `release.yml` workflow runs `make check` + the PostgreSQL tests, builds `chetter`/`chetterctl` binaries for linux/amd64 and darwin/arm64 on `v*` tags (or a manual tag input), and creates the GitHub release with notes pulled from the matching `## [x.y.z]` CHANGELOG section, falling back to GitHub-generated notes when missing.
- Quick Start validated end-to-end on a fresh Ubuntu 24.04 machine, including a reusable KVM validation harness (`ops/test-quickstart.sh`). `deploy/build.sh` now exports `DOCKER_BUILDKIT=1` (the Dockerfiles use BuildKit-only `--mount=type=cache`, which Ubuntu's `docker.io` package lacks by default alongside the `docker-buildx` component). `chetter-migrate` creates the configured database first via the exported `EnsureDatabaseExists`/`EnsurePostgresDatabaseExists`, fixing a fresh-DB crash-loop on "Unknown database". `deploy/compose.local.yaml` opts the dev stack out of hardened mode (`CHETTER_ALLOW_UNISOLATED=true`, `USE_GVISOR=false`) since the quickstart installs no `runsc`, and sets `RUNNER_BIND_ADDR=0.0.0.0`; containerized runners without gVisor now probe the task container's published serve port via the docker bridge gateway instead of loopback. README documents prerequisites (BuildKit/buildx, `docker-buildx` on Ubuntu), the bundled dev TiDB with auto-created database, the plain-Docker security note, and how to enable and verify gVisor.

### Fixed

- Release notes extraction in `release.yml` uses `index()` instead of a regex to match `## [x.y.z]` headers, whose brackets would otherwise be parsed as a character class.

## 2026-08-07

### Documentation

- Website updated to reflect the versioned releases feature: the technical architecture page documents the `release.yml` workflow (binaries built on `v*` tags with the version injected via ldflags, release notes pulled from the matching CHANGELOG section), `/api/server-info` reporting server version, git hash, and uptime, and the UI footer showing `x.y.z-githash` with live uptime. A new "Releases" detail card summarizes the flow. The main site's isolation card now clarifies that plain Docker execution alone is not a sandbox against a malicious task, matching the README quickstart note.

## 2026-08-05

### Added

- OIDC/OAuth SSO for the web UI (Okta) (#94): sign-in via `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, and `OIDC_REDIRECT_URL`, with admin and team-group mapping via `OIDC_ADMIN_GROUP` and `OIDC_TEAM_GROUP_PREFIX`, and session JWTs via `OIDC_SESSION_SECRET`/`OIDC_SESSION_TTL`. Ships a fake OIDC provider (`internal/oidctest`) used by handler and auth tests. Documented in `docs/MANUAL.md` and `docs/FEATURES.md`.
- Enforced isolation admission (#291, #292): runners advertise enforced gVisor/runsc sandboxing (or a gVisor runtime class on Kubernetes) in claim/heartbeat metadata. Tasks that require isolation — resumable sessions, explicit `isolation: required`, or every task on a hardened fleet — are admitted only to isolation-capable runners and otherwise fail fast with a terminal `isolation_unavailable` error. `CHETTER_ALLOW_UNISOLATED` is the documented escape hatch for single-tenant deployments. New migrations (MySQL/TiDB 051, PostgreSQL 027) add `chetter_runners.isolation_enabled` and `chetter_agent_sessions.isolation_required`.
- Manual test runs for external-event triggers (#271): a new "Test Trigger" action on the web UI trigger detail page exercises `pr_review` and `issue` triggers without waiting for a real GitHub webhook. The new `TriggerService.TestTrigger` RPC validates the simulated event, resolves the repo installation, fetches authoritative PR/issue metadata from GitHub (PR base/head refs and head clone URL, or issue title/body/labels), and dispatches through the same trigger matching and task configuration as the real webhook path. Test-originated tasks are stamped `submission_source = trigger_test` and recorded with a `trigger_test_run` audit event; the resulting task IDs link to the task pages and appear in the trigger's Recent Runs table. Cron triggers keep the existing Run Now path (`chetter_run_trigger` covers cron only).

### Fixed

- Runner claiming on TiDB serverless: the isolation-admission JOIN broke the `SELECT ... FOR UPDATE SKIP LOCKED` claim query on TiDB (`Error 1105`), so the fleet could not claim any task after migration 051. The isolation check is now expressed as a `NOT EXISTS` subquery, preserving the same admission semantics and verified against the live production database.
- Deploy: `runsc` is now bind-mounted read-only into both runner containers (`/usr/bin/runsc:/usr/bin/runsc:ro`) and `docs/DEPLOYMENT.md`'s stale claim corrected — without `runsc` on the runner's PATH no runner advertises isolation and every isolation-requiring task fails with `isolation_unavailable`.
- ops: `tidb-cloud-migrate.sh` is now usable against MySQL targets — drops `--single-transaction` (TiDB Cloud rejects the SAVEPOINT mysqldump uses with it), adds `MIGRATE_DRIVER`/`PREPARE_CMD` and `PRE_IMPORT_SQL`/`POST_IMPORT_SQL` drift hooks, and fixes the verify backtick escaping that made bash execute the table name.
- ops: `tidb-bootstrap.sh` topology template synced with the TiUP 1.17 schema — the old pre-1.17 format (top-level `labels`/`location_labels`) is rejected by TiUP v1.17; now uses TiKV location labels via `config.server.labels`, `server_configs.pd` replication location labels, TiDB UTC time-zone, and the memory caps.

### Changed

- Database table prefix dropped: the 14 `chetter_*` application tables were renamed to unprefixed names (`tasks`, `task_events`, `user_prompts`, `execution_attempts`, `agent_sessions`, `agent_session_checkpoints`, `task_artifacts`, `runners`, `triggers`, `trigger_runs`, `event_callbacks`, `model_catalogs`, `audit_log`, `webhook_deliveries`) via migration 052 (MySQL/TiDB) and 028 (PostgreSQL). Queries and sqlc output regenerated for both dialect trees, and generated struct types drop the prefix (e.g. `repository.ChetterTask` → `repository.Task`). Prometheus metric names are unchanged; index names keep their historical `idx_chetter_*` names so fresh and migrated installs stay identical.

### Documentation

- New `docs/SCHEMA.md`: database schema reference with domain-grouped mermaid ER diagrams covering all 24 application tables (as of migration 051), plus schema-wide notes (no FK constraints, `search_text` FTS columns, UTC time-zone requirement).
- `docs/TIDB-WOWBAGGER.md` rewritten from a migration runbook into a current-state ops document: cluster shape and credentials, DSN routing (MCP server only), the UTC time-zone requirement that broke the fleet (`SYSTEM` tz shifted every `TIMESTAMPDIFF`-based age), migration history and schema drift gotchas, the 051 SKIP LOCKED planner bug, and the runsc isolation requirement. `AGENTS.md` gains matching gotchas.

## 2026-08-02

### Added

- Profile-based deployment self-tests: new `chetter_run_self_test` and `chetter_self_test_status` MCP tools (admin only) backed by `RunSelfTest`/`GetSelfTestStatus` AdminService RPCs. Four profiles — `quick` (default OpenCode harness), `harnesses` (opencode, claude-code, pi, codewhale, codex), `providers` (every model provider enabled for the reference OpenCode harness), and `full` (all harness and provider checks plus a GitHub App credential check when `CHETTER_SELF_TEST_GITHUB_REPO` is set). Each check submits a real task that must call the runner-bridge `chetter_runner_self_test_echo` MCP tool with a signed nonce; a completed task only counts as passed when the server observes that runner-side MCP evidence. Harness checks are pinned to cheap known-good provider/model combinations. Self-test metadata columns on tasks (`self_test_run_id`, `self_test_profile`, `self_test_check`, `self_test_nonce`) via new migrations (MySQL 050, PostgreSQL 026), with `self_test.started` audit events.
- Web UI Diagnostics page (`/diagnostics`) with self-test profile selection, run controls, live polling, and per-check status/evidence display; nav entry placed below Admin.
- In-process claim notifier cutting idle DB polling for task claiming ~20x: `ClaimTask` long-polls are woken immediately by a broadcast whenever work becomes claimable (SubmitTask, RecoverTask, RerunTask, ResumeAgentSession, and the reaper lease-requeue path), and the server safety-net poll interval rose from 1s to 15s. Runners claim via a single per-runner loop instead of one long-polling goroutine per concurrent slot, so an idle fleet costs roughly one `SELECT ... FOR UPDATE SKIP LOCKED` per runner per 15s instead of ~1 tx/s per slot. The single-replica assumption is documented in AGENTS.md.

### Fixed

- Pi harness: removed the `idleTimeout` override from the runner-bridge MCP config — the pi MCP adapter misreads it as a per-server idle override.
- Claude Code harness: `claude-serve-proxy` now passes `--settings` explicitly because Claude Code v2.1.196+ ignores MCP approvals in project settings for untrusted folders, which left `.mcp.json` servers stuck at "pending approval".
- Codex harness: `codex-serve-proxy` creates `CODEX_HOME` when missing (Codex refuses to start if the directory does not exist); native configs default to the `responses` wire API with an `openai-completions` opt-in for providers that only speak chat completions.
- Self-test harness checks: CodeWhale sessions now create threads with `auto_approve` and `allow_shell`, and Codex checks use DeepSeek's Responses API (supports `deepseek-v4-flash`) instead of the synthetic provider.
- OpenCode harness: the runner-bridge MCP server is preserved alongside the Chetter relay in the inline config — some OpenCode versions replace nested MCP maps when applying `OPENCODE_CONFIG_CONTENT`, previously hiding the per-execution runner bridge and its artifact tools.
- Runner: diagnostic events are now published with the task request so they retain correct execution attribution on the Docker and Kubernetes paths.
- Deploy: `deploy/compose.yaml` corrected `HOST_WORKSPACE_ROOT` to point at the `workspaces` subdirectory, and the runner warns when the mapped host workspace mount path does not exist (Docker silently creates missing mounts as empty directories).
- Migrations: self-test metadata column additions split into separate `ALTER TABLE` statements, avoiding TiDB's rejection of multi-column additions whose `AFTER` clause references a column added in the same statement.

### Documentation

- Docs restructured into a MANUAL-backed layout: `SCHEDULES.md` + `REVIEWS.md` merged into `TRIGGERS.md`; `PAUSED_SESSIONS.md` renamed to `SESSIONS.md`; deployment/gVisor content extracted to new `DEPLOYMENT.md`, agent-image content to new `IMAGES.md`, and definitions-repo YAML/Git identities/MCP endpoints moved into `CONFIGURATION.md`; completed design docs (`TASK_SESSION_MODEL_REFACTOR.md`, `REPOSITORY_QUALITY_REVIEW.md`) moved to `docs/research/`; `MANUAL.md` slimmed to the canonical operator guide.
- Root `README.md` gains a "Next Steps" section and a full docs index.
- `AGENTS.md` documents the single-replica claim-notifier assumption and the TiDB multi-column `ALTER TABLE` limitation.

## 2026-08-01

### Added

- Task recovery with an editable custom prompt (#272): `RecoverTask` RPC and `chetter_recover_task` MCP tool accept an optional `custom_prompt` used verbatim as the recovery session's prompt while still attaching the previous session export as a workspace file; when omitted, the default recovery instruction is used. The task detail page opens a recovery modal pre-filled with the default instruction.
- Per-task memory/CPU limits on Docker execution (#273): `MaxMemoryMB`/`MaxCPU` on tasks are translated into real Docker container limits (`--memory`, `--memory-swap`, `--cpus`) on the serve, resume, and RPC execution paths, with per-task values taking precedence over the runner config fallback. OOM-killed task containers now fail with a structured `resource_limit` failure category on all three paths, and heartbeats report the effective container memory/CPU limits surfaced in the fleet web UI.
- GitHub multi-installation support: the GitHub App integration resolves the App installation per repository instead of requiring a single configured installation ID, with installation-isolated token and credential caches. Runner GitHub RPCs (issue/PR/comment/review) authenticate against the task repository's installation, and task GitHub metadata (`github_repo`, `github_installation_id`) is stored via new MySQL and PostgreSQL migrations. Legacy single-installation config remains supported via `GITHUB_INSTALLATION_ID`.
- MCP relay rejection observability: runners report a cumulative count of unauthorized MCP relay requests in heartbeats, exposed as a `chetter_mcp_relay_rejected_requests` Prometheus metric.

### Fixed

- Web UI: agent-generated markdown is now sanitized with DOMPurify before rendering, closing a stored XSS vector on task/agent content.
- Runner workspace path hardening: extra files and workspace writes are confined to the task workspace — absolute paths, `..` traversal, and symlink escapes are rejected instead of writing outside the workspace.
- Runner MCP server authentication: per-task MCP servers and the execution-scoped MCP relay now require bearer-token authentication, and credential-bearing config files are written with owner-only (0600) permissions.
- Runner: configured container resource limits now act as hard caps — per-task limits may be stricter but can never raise the configured caps.
- Runner: OOM-style errors are prioritized and classified as `resource_limit` on both runner and server, with OOM taking precedence over deadline classification.
- PostgreSQL: ordered Goose migrations are applied at startup (in `ApplySchema`) before the idempotent bootstrap statements, and `chetter-migrate` handles the postgres dialect.
- Definitions: automatic git maintenance and gc are disabled during definition repo sync to prevent interruption.
- Pi harness: explicitly qualified models are prioritized over catalog defaults.

### Documentation

- New `docs/REPOSITORY_QUALITY_REVIEW.md` — repository quality review.
- New `docs/plans/2026-07-31-001-github-multi-installation-plan.md` — GitHub multi-installation support plan.
- `docs/MANUAL.md`, `AGENTS.md`, `docs/FEATURES.md`, `docs/HARNESSES.md`, and `website/current/index.html` / `website/old/technical.html` updated for custom-prompt task recovery, the PostgreSQL startup migration policy, GitHub multi-installation, and runner MCP capability boundaries.

## 2026-07-30

### Added

- Central server-side task and trigger validation (#80): harness must be empty (runner default) or one of the supported harnesses (opencode, claude-code, pi, codewhale, codex) — unknown harnesses are rejected instead of silently falling back to OpenCode; `session_mode` must be empty, "none", or "resumable"; `timeout_sec` and `ttl_hours` must be non-negative and within operator-configurable limits (`CHETTER_MAX_TASK_TIMEOUT_SEC`, `CHETTER_MAX_SESSION_TTL_HOURS`); GitHub trigger repos (pr_review/issue) must use canonical owner/repo syntax. Validation lives in `internal/validation` and is wired into `Service.SubmitTask` and `Service.CreateTrigger`/`UpdateTrigger`, the single chokepoints for all task and trigger ingress, so MCP, ConnectRPC/web UI, and webhook-triggered submissions share the same rules; invalid requests are rejected before persistence. Agent/skill names remain hints resolved lazily by the runner; MCP endpoint existence continues to be validated centrally in SubmitTask.
- Runner CPU (`--cpus`) and PID (`--pids-limit`) limits for task containers (#54), so a single misbehaving task cannot exhaust host CPU or process IDs. Configurable via `execution.container_cpu`/`container_pids` (YAML) or `CHETTER_CONTAINER_CPU`/`CHETTER_CONTAINER_PIDS`/`CHETTER_CONTAINER_MEMORY` env vars; limits are applied consistently across serve, resume, and RPC container paths, and the memory limit is now also applied to the RPC path for consistency. Flags are only emitted when set, so unset limits leave behavior unchanged. Negative or unparseable env overrides fail runner startup validation. Added to `schemas/runner.schema.json`.

### Fixed

- Cross-team definition confidentiality exposure (#262): definition get/list MCP tools and runner-side agent/skill materialization resolved definitions by name only, ignoring team/repo scope, so any authenticated team token could fetch another team's agent, skill, trigger, task-template, or MCP-endpoint definition content, and a task submitted by one team naming another team's agent received that team's definition (including MCP endpoint references) injected and executed. Both paths now resolve to global plus the caller's own team-scoped definitions; cross-team names resolve as not-found (fail closed), and team-scoped agent definitions override global ones for the owning team's tasks. `getDefinition` resolves from all matching definitions and picks the highest-precedence visible one (global > team > repo, then most recently updated).

### Documentation

- `website/old/technical.html` corrected: failure-category list aligned to the canonical task-level set (timeout, harness_error, runner_lost, internal_error, user_cancelled, quota_exceeded, unknown), and the Kubernetes pod execution backend (`execution.backend: kubernetes`, `KubernetesExecutor`) documented.

## 2026-07-29

### Fixed

- Trigger identity is now stable across definition syncs: synced triggers receive a deterministic identity keyed on (definition source ID, trigger `name`) so re-syncs reuse the same trigger ID instead of minting a fresh random ID each time. In-memory cron registrations are reconciled against the full desired trigger set after each sync, dropping schedules for removed or renamed triggers and for synced triggers that are disabled or no longer cron-typed; API and other-source triggers are left untouched. This stops stale cron entries from firing `runTrigger` against deleted trigger IDs. Renames are treated as delete-old + create-new — trigger run history and usage attribution do not follow a rename (#256).

### Documentation

- Optional Mem9 persistent memory integration for the OpenCode harness documented in `docs/MANUAL.md`: enabled only when the runner starts with a non-empty `MEM9_API_KEY` (runner-wide, not per-task; other harnesses unaffected). Configurable via `MEM9_API_KEY`, `MEM9_API_URL`, `MEM9_DEBUG`, `MEM9_HOME`, and `MEM9_PLUGIN_SPEC`.
- Website redesigned and relaunched: a new modern site under `website/current/` (with an alternate variant under `website/alt/`); the previous site moved to `website/old/`.

## 2026-07-28

### Added

- Kubernetes pod execution backend: `execution.backend: kubernetes` runs each task as an independent Kubernetes Pod instead of a Docker container, with configurable namespace, runtime class (gVisor via `kata` or `run.kata`), image pull policy, service account, workspace PVC or hostPath, node name, and pod readiness timeout. New `KubernetesExecutor` manages pod lifecycle including creation, readiness polling, log streaming, workspace event streaming, cleanup, and task event forwarding. Runner entrypoint generates `kubernetes:` config block from env vars.
- PR review webhook now triggers on `synchronize` (push to PR branch) and `reopened` events in addition to `opened` and the `chetter-review` label.
- Deploy manifests: `deploy/k3s/kubernetes-runner.yaml` for K3s, `deploy/k8s/runner-rbac.yaml` and `deploy/k8s/runner-workspace-pvc.yaml` for generic Kubernetes RBAC and workspace PVC setup.
- Private fork workflow documentation: `docs/PRIVATEFORK.md` covers PR review and issue triggers on forked repositories.
- API token expiry enforcement: nullable `expires_at` column on `api_tokens`; token creation accepts an optional `expires_in_hours` (null = no expiry); the auth resolver rejects expired tokens (`expires_at <= now`); token listing exposes `expires_at`. Auto-migrated on startup via `ensureAPITokenExpiryColumn` (#246).
- `/readyz` endpoint on both MCP and web API muxes that verifies schema application and performs a lightweight DB ping, with Kubernetes `livenessProbe` (`/healthz`) and `readinessProbe` (`/readyz`) added to `deploy/k8s/mcp-deployment.yaml` (#93).
- Prometheus `/metrics` endpoint on the MCP server (no auth, like `/healthz`) exposing Go process/runtime collectors plus `chetter_*` gauges for task counts by status, runner fleet health (active/stale/slots), and webhook delivery status, with bounded cardinality (no task/runner/token/user IDs as labels) (#92).
- Secret redaction in runner output: a transient per-execution set built from sensitive environment variables (keys containing `SECRET`, `TOKEN`, `KEY`, or `PASSWORD`) replaces exact occurrences with `[REDACTED]` before any output is persisted or published — covering task events, terminal summaries/errors, session exports, callback data, and live events. The set is held in memory only and never logged, audited, or persisted; values shorter than 4 characters are skipped (#247).
- Web UI: compact Pi session activity view on the task detail page. The export viewer renders a compact activity transcript for Pi sessions with bounded tool-result and argument previews; "View" is renamed to "View activity" and "Export" to "Download full". A new `compact` flag on the `ExportTask` RPC selects compact versus full export.

### Fixed

- Webhook: Chetter-authored PR comments no longer resume the reviewed session or trigger recursive review requests. `GetAppLogin` uses app JWT directly instead of installation token for reliable bot login detection.
- PR review label events from Chetter's own bot login are ignored, preventing infinite review loops when Chetter adds the review label to a PR it is reviewing.

### Changed

- Valid label check in `triggerActionFromPR` no longer falsely overrides `synchronize` or `reopened` actions when a review label already exists on the PR.

### Documentation

- `docs/EKS.md`, `docs/K3S.md`, `docs/EXECUTION.md`, `docs/MANUAL.md`, `docs/PLAN.md`, `runner/README.md`, `docs/testing/k3d-gvisor.md` updated to document Kubernetes pod execution deployment and configuration.
- `docs/FEATURES.md`, `docs/HARNESSES.md`, `docs/MANUAL.md`, `runner/README.md`: gVisor security boundary clarified — gVisor sandboxes the agent process only, not the network or MCP bridge.
- Website updated to cover per-execution network isolation, runner resource reporting, and API token expiry.
- New `docs/plans/2026-07-28-001-feat-webhook-platform-plan.md` — plan for a unified webhook platform.

## 2026-07-26

### Added

- Event callbacks web UI page at `/event-callbacks` with ConnectRPC `EventCallbackService` for list, create, edit, and delete operations (previously only available via MCP tools). Sidebar Callbacks nav item added (#130).
- Structured task failure classification: `failure_category` column (timeout, harness_error, runner_lost, internal_error, user_cancelled, quota_exceeded, unknown) and `failure_message` column on tasks. Reaper sets failure_category on lease expiry; runner RPC maps error_category to failure_category. Web UI shows colored badges on task list and detail pages with a failure category filter dropdown. `task_status` and `list_tasks` MCP tools include the new fields (#98).
- Reaper garbage collection for expired session checkpoints and exports: `SessionArtifactTTL` config (default 24h, zero disables GC) schedules periodic deletion of on-disk artifacts for terminal agent sessions. New `ClearExpiredSessionCheckpoints`, `ClearExpiredUserPromptExports`, `ClearExpiredExecutionAttemptExports` queries for both MySQL and PostgreSQL (#127).
- PostgreSQL native full-text search using `to_tsvector` / `websearch_to_tsquery` for all four FTS search paths (tasks, sessions, audit log, artifacts), with GIN indexes created at bootstrap (#183).
- PostgreSQL schema parity test comparing bootstrap schema (`ApplySchema`) and Goose migrations via information_schema introspection (#184).

### Fixed

- Live token delta emission: interim task events now include token usage deltas, and `ListTasks` API populates token fields from batch-aggregated execution attempt data, fixing token visibility in the task list (#161).
- Web UI: task templates and repository picker added to the task list page.
- Web UI: effective task harness metadata shown on session and task detail pages.
- PostgreSQL: raw query placeholders properly bound in `searchTasksRaw` and `searchAgentSessionsRaw` FTS queries.
- Migration column ordering fixed for the `add_task_failure_category` migration.

### Documentation

- Website updated to cover task re-run and structured failure classification.

## 2026-07-25

### Added

- Server-side task environment variable validation: blocks dangerous prefixes (`CHETTER_`, `RUNNER_`, `MCP_AUTH`, `DATABASE_`, `GITHUB_APP_`, `ARCANE_`, `LLM_`) and reserved system names (`PATH`, `HOME`, `SHELL`, `LD_PRELOAD`, `LD_LIBRARY_PATH`) at submission time. Enforces limits on count (default 64), name length (256), and value length (4096). Configurable via `CHETTER_ENV_*` env vars. Rejected submissions emit a `task.validation_failed` audit event (#101).
- Task re-execution (re-run) support: `RerunTask` RPC endpoint, `chetter_rerun_task` MCP tool, and Re-run button on the task detail page for terminal tasks (done, error, cancelled). Creates a new task with the same prompt, model, image, env vars, and timeout as the source task. Emits a `task_rerun` audit event recording source and new task IDs. Available in the runner's OpenCode allowed tools and the `chetter-rerun` command template (#107).

### Documentation

- Connection resilience documented in `docs/MANUAL.md`: covers exponential backoff retry for transient errors and startup health checks.
- Website technical page updated to cover storage pruning, DB resilience, and env var validation in the Resilience section.

## 2026-07-24

### Added

- Configurable storage pruning: TTL-based pruning for `chetter_task_events`, `chetter_audit_log`, `chetter_task_artifacts`, and `chetter_agent_sessions`, configurable via `EVENTS_RETENTION_DAYS`, `AUDIT_RETENTION_DAYS`, and `ARTIFACT_RETENTION_DAYS`. All default to 0 (disabled). Deletes run in batches of 1000 to avoid long-running transactions (#112).
- Database connection resilience: transient error detection (connection refused, broken pipe, leader change) with exponential backoff retry (100ms → 5s, up to 3 retries) and ping-based startup health check with up to 60s of backoff (#103).
- TiDB migration tooling for the wowbagger deployment: `ops/tidb-bootstrap.sh`, `ops/tidb-cloud-migrate.sh`, and `ops/tidb-common.sh` with topology review before deployment.

### Fixed

- Runner: RPC harnesses now use context commands (`docker exec` with signal handling) instead of raw commands, enabling proper shutdown signaling for OpenCode, Claude Code, CodeWhale, and Codex.
- Runner: Claude Code, CodeWhale, and Codex harness MCP configs aligned — each now generates consistent `mcp.json` configurations inside the agent container.

### Documentation

- Retention pruning documented in `docs/FEATURES.md` and `docs/MANUAL.md` with env var reference and default-behavior notes.
- TiDB wowbagger migration tooling documented in `docs/TIDB-WOWBAGGER.md` (new), covering bootstrap, cloud migration, and common setup scripts.
- TiDB deployment prerequisite: topology review step added before bootstrap.
- Website updated: technical.html and how-it-works.html cover graceful shutdown, time-aware drain (`CHETTER_DRAIN_TIMEOUT_SEC`), webhook delivery queue with retry/backoff/dead-lettering, and auto-recovery opt-out (`DEFAULT_AUTO_RECOVERY`).

## 2026-07-23

### Added

- Webhook delivery queue: `chetter_webhook_deliveries` table persists deliveries with idempotency deduplication; background worker retries failed deliveries with exponential backoff (1s/5s/15s) and dead-letters after 3 attempts. New `chetter_list_webhook_deliveries` MCP tool lets operators inspect delivery status, attempts, and errors (#102).
- Reaper auto-recovery audit events: `task_recovered` audit events emitted when the reaper auto-reclaims an expired lease, recording runner ID, attempt number, and max attempts for operator traceability (#96).
- Execution attempts: new `chetter_execution_attempts` table, DB migrations, sqlc queries, and facade methods. Attempts are queued before claim, persisted with runtime state, and exposed via API and web UI as execution attempt history on task detail pages.
- Agent session lifecycle: new `lifecycle` column on agent sessions tracking session state transitions (created, started, completed, failed), persisted via DB migration and exposed in the API proto.
- Task event hierarchy: events attributed to execution attempts and user prompts via `execution_attempt_id` and `user_prompt_id` foreign keys, with DB migration and API exposure.
- Task reclaim history: `reclaim_count` and `last_reclaim_reason` columns on tasks, exposed via API and MCP tools.
- Fenced workspace pruning: workspace directories are now pruned per execution attempt rather than per task, preventing premature cleanup of active execution workspaces.
- Artifact attempt attribution: GitHub artifacts linked to execution attempts via `execution_attempt_id`, with DB migration, API exposure, and web UI display.
- Agent session lifecycle persisted: new `lifecycle` column on agent sessions tracking state transitions, with DB migration and API exposure.
- Session restart on cold reclaim: when a runner reclaims a task with a stale session, the session is restarted in a fresh container instead of failing.
- Database migrations run before server startup: new `chetter-migrate` binary and entrypoint script that applies pending Goose migrations before the MCP server starts.
- Backfill migration for legacy execution attempts: populates `execution_attempts` for tasks created before the attempts table existed.
- Trigger run relink after definition sync: migration that re-links trigger runs to their tasks after a definition sync, preserving trigger run history.

### Changed

- Default runner drain timeout reduced from 10m to 30s, configurable via `CHETTER_DRAIN_TIMEOUT_SEC`, aligning with Kubernetes `terminationGracePeriodSeconds` (#97).
- Task session model refactored: execution config moved from tasks to agent sessions, execution runtime state moved to execution attempts, task usage aggregated from execution attempts instead of task-level columns. Session runs renamed to user prompts. Agent sessions made task-owned. Remaining execution ownership columns dropped from tasks.
- Runner harness capabilities split: `ServeCommand`, `DockerConfigPath`, `CompletionAwareHarness` extracted into separate interfaces per harness, reducing per-harness boilerplate.
- Runner Docker serve setup shared across harnesses via `docker_args.go`, eliminating duplicated container argument construction.
- Agent environment policy isolated into `runner/internal/agentenv/` package with dedicated tests.
- Harness transport helpers (HTTP serve, readiness polling) shared via `runner/harness/transport/` package, reducing duplication across opencode, claude, codewhale, and codex harnesses.
- Task usage aggregated from execution attempts instead of task-level columns; old task-level usage columns dropped.
- Task session data sourced from the execution attempt hierarchy instead of task-level columns; old session runtime columns dropped.
- Runner MCP artifact tools (`chetter_create_issue`, `chetter_create_pr`, `chetter_issue_comment`, `chetter_pr_review`) removed from server-side MCP tool list — they remain available only through the runner bridge.

### Fixed

- Webhook delivery reliability: events now persisted with idempotency deduplication before processing, retried with exponential backoff (1s/5s/15s), and dead-lettered after 3 failed attempts. New `chetter_list_webhook_deliveries` MCP tool reports delivery status, attempts, and errors (#102).
- Webhook goroutine leak: `asyncCtx` replaced with `context.AfterFunc`, eliminating one idle goroutine per webhook event (#52). In-flight goroutines tracked via `sync.WaitGroup` and drained on shutdown with configurable deadline (#57).
- Server graceful shutdown: reaper and sync loops abort early on shutdown context via `ReaperStopCh()`; ordered shutdown sequence with second-signal force-exit and explicit DB close. Configurable via `CHETTER_SHUTDOWN_TIMEOUT` (#99).
- Runner SIGTERM handling: signal handler now sets the draining flag and sends an immediate draining heartbeat, then waits for in-flight tasks via the drain protocol with configurable timeout. Exits with code 1 if tasks were force-cancelled (#97).
- Runner drain: drain deadline derived from each task's remaining timeout (clamped by `CHETTER_DRAIN_TIMEOUT_SEC`) instead of a fixed deadline, preventing premature force-cancel of long-running tasks (#160). Resumable sessions are paused (workspace preserved) before force-cancel, enabling later resume by a fresh runner.
- Team authorization scopes: non-admin tokens now correctly scoped to their team's resources across all MCP tools and web API endpoints.
- Web UI task list: responsive updates restored on the task list page (`internal/service/task_list.go` + Svelte store refactor).
- Reaper auto-recovery: new `DEFAULT_AUTO_RECOVERY` config (default true) lets operators opt out of automatic retry. Auto-recovery skips tasks whose runner was deliberately drained, preventing silent re-queue during operator-initiated maintenance (#96).
- Expired leases now fail without auto-recovery when the runner's runner is in a draining/stopping state or auto-recovery is disabled (new `FailExpiredLeases` query).
- False completion lease expiry prevented: OpenCode harness events no longer prematurely clear task lease timestamps.
- Webhook deduplication and event bus lifecycle hardened: shutdown signal propagated through the event stream.
- Database migrations made portable: renumbered and adjusted MySQL/TiDB migrations to produce a clean chain from migration 001, fixing deployment issues on fresh databases.
- Trigger run history preserved after definition sync: new migration re-links trigger runs to their tasks when a definition sync changes task IDs.
- Legacy execution attempts backfilled: migration populates `execution_attempts` for tasks created before the attempts table existed.
- Runner service shutdown cleaned up: MCP server, proxy, and workspace manager now shut down cleanly without resource leaks.
- Runner task lifecycle shutdown hardened: heartbeat, progress watchdog, and process management handle shutdown more reliably.
- Runner superseded helpers removed: 241 lines of dead code from `runner_task.go` deleted.
- Claude Code and CodeWhale harness completion detection hardened: codex-serve-proxy and claude-serve-proxy handle edge cases in completion detection, with comprehensive test coverage.
- Migration chain made portable: MySQL migrations renumbered to produce a clean chain from migration 001, fixing deployment on fresh databases.
- MCP artifact tools (`chetter_create_issue`, `chetter_create_pr`, `chetter_issue_comment`, `chetter_pr_review`) removed from server-side MCP tool list — they remain available only through the runner bridge.
- Web UI: session resume modes clarified with helper text; agent and artifact navigation improved with clearer labels and links; agent detail page loading streamlined.
- Runner: execution IDs now included in terminal task reports, enabling correct execution attempt tracking downstream.
- Runner: terminal task reports now block synchronously with retries instead of fire-and-forget, preventing silent loss of final task status when the server is temporarily unreachable.
- Runner: lease renewed during task finalization via periodic heartbeats, preventing premature lease expiry while container cleanup, session export, and terminal reporting are in progress.
- Runner: OpenCode completion statuses normalized into a shared helper, fixing edge cases where non-standard status values were not recognized as completion.
- OpenCode harness: terminal assistant messages confirmed by polling session status before signaling harness completion, improving detection reliability.
- Task detail page: artifacts now loaded during task runs (not only after terminal status), showing created issues/PRs/comments while the task is still running.

### Documentation

- New `docs/plans/2026-07-23-002-ops-separate-chetter-database-plan.md` — plan for separating Chetter's database from the application database.
- New `docs/plans/2026-07-23-001-quality-hardening-plan.md` — quality hardening roadmap.
- Task session model refactor documentation closed: `docs/TASK_SESSION_MODEL_REFACTOR.md`, `docs/HARNESSES.md`, `docs/MANUAL.md`, `docs/PAUSED_SESSIONS.md`, `docs/PLAN.md` updated to reflect the new execution attempt and agent session architecture.
- Bundled Chetter skill (`SKILL.md`) updated to reflect current MCP tool set and workflow.
- Website how-it-works page now lists PostgreSQL alongside TiDB and MySQL as supported database backends.
- Agent credential forwarder plan simplified in `docs/plans/`.
- `docs/MANUAL.md`: graceful shutdown documentation for server and runner, including `CHETTER_SHUTDOWN_TIMEOUT` and `CHETTER_DRAIN_TIMEOUT_SEC` configuration (#99, #97).

## 2026-07-22

### Added

## 2026-07-21

### Added

- PostgreSQL runtime support as a first-class database backend alongside TiDB/MySQL, with dialect-aware query routing, dedicated schema migrations and sqlc queries (`db/postgres/`), and a native repository facade (`internal/data/`) that selects the correct generated repository at runtime.
- Managed agent Git identities with CRUD MCP tools (`chetter_create_git_identity`, `chetter_list_git_identities`, `chetter_update_git_identity`, `chetter_delete_git_identity`, `chetter_set_git_identity_default`), web UI admin page, and runner injection of the resolved identity into task containers (#180).
- Default Git identity fallback for agent-less tasks, settable via `chetter_set_git_identity_default` MCP tool (#182).

### Fixed

- Web UI: task timeline entries now sorted by timestamp descending with an index tiebreaker, fixing out-of-order display on the task detail page.
- Runner: interactive agent prompts (`AskUserQuestion`/`question`) denied in both OpenCode and Claude Code harnesses, preventing automated tasks from blocking on human input.
- Runner: Git clone credentials no longer written inside the workspace directory, keeping the workspace empty before clone.
- Server: auto-migrates the `git_identity_id` column on `chetter_tasks` for zero-downtime compatibility with existing deployments (#181).
- Runner: remote agent images from `ghcr.io/` are refreshed on every container start via `--pull=always`.
- Claude Code harness: JSONL session exports now handle content blocks (array format) in addition to plain text fields, producing complete markdown transcripts.
- Claude Code harness: session export finds JSONL files in both the project root and session subdirectories; progress watchdog nudges correctly without a nudge callback; stuck-harness detection no longer requires a nudge function.

### Documentation

- New `CHETTER.md` explaining Chetter agent workloads, execution model, and architecture.
- Bot identity setup guide added to `docs/MANUAL.md` (#186).

## 2026-07-18

### Documentation

- Homepage feature card uses full "Claude Code" harness name instead of "Claude" (#176).

## 2026-07-17

### Documentation

- Homepage and technical page updated to surface pause/resume sessions as a feature card and a numbered step in the architecture walkthrough, respectively (#174).
- Homepage provider kind terminology aligned across stat cards and feature cards to use the three canonical kinds (`openai_compatible`, `native`, `aws_bedrock`) with specific provider examples (#172, #173).

## 2026-07-14

### Added

- `chetter_usage_summary` MCP tool returning aggregated token usage and cost totals grouped by team, trigger (name/type), and repository, with time-window filtering (`since_hours`, `since`, `until`, default 30 days) and optional filters for team, trigger, and repo. Admin tokens see all teams; team-scoped tokens see only their data. Repository extraction handles both HTTPS and SSH git URL formats.

### Changed

- Whoami response no longer includes the `repos` field. A new `GET /api/v1/repos` endpoint (and `ListRepos` RPC in the AdminService proto) provides distinct repository names from `chetter_task_artifacts`. Web UI fetches repo options from the new endpoint instead of reading them from the Whoami response.

### Documentation

- Website updated to document task trigger provenance, aggregate cost/token summaries on the MCP tools page, and the `submission_source`, `trigger_name`, and `trigger_type` fields in the task envelope JSON.

## 2026-07-13

### Added

- `submission_source` column on tasks, stamped at all entry points (webhook, cron, API, MCP tools). Task origin (trigger name, trigger type, submission source) exposed in the Task proto and displayed in task list, task detail, and session views.

### Fixed

- Pi harness: always write pi-mcp-adapter extension path in settings, fixing extension loading inside the agent container
- Claude Code harness: export direct project sessions instead of returning "no session subdirectory" error
- Runner: progress watchdog detects and recovers stalled harness tasks that stop producing progress events while the server remains alive
- Webhook: allow PR review dispatch on bot-authored PRs

### Web UI

- Task origin indicators (trigger name, trigger type, submission source) shown in task list, task detail, and session views
- Raw events lazy-loaded behind a "Load raw events" button instead of always fetching, with simplified timeline rendering for improved performance
- Timeline deduplication improved and noise entries (empty summaries, single-word Pi fragments) filtered server-side

## 2026-07-12

### Added

- `ExtendTask` ConnectRPC endpoint for extending deadlines of pending or running tasks by an arbitrary number of seconds. Available via web API, with audit event tracking (`task_timeout_extended`).

### Fixed

- Reaper now recovers from panics per-cycle instead of dying permanently: a single bad cycle (DB error, nil pointer) no longer kills the reaper goroutine. Panicked cycles are logged with stack traces and reaping continues on the next tick. A new `lastReapAt` field in `/api/server-info` enables operators to detect a stalled reaper.

### Web UI

- Task detail page shows full task configuration in a "Task Configuration" card: git URL, git ref, skills, pause reason, session expiry, and environment variables. Metadata stat cards now include Provider, Variant, Harness, and Session Mode.

## 2026-07-11

### Added

- AWS Bedrock provider kind (`aws_bedrock`) with per-harness model overrides. Claude Sonnet 4 added to the default catalog with AwsProfile/AwsRegion fields.
- LiteLLM / custom OpenAI-compatible provider support through per-harness API transport mapping: provider harnesses gain `api` (`openai-completions | anthropic-messages`) and `auth_header` fields, enabling one logical provider to serve different wire protocols per harness.
- Pi harness generates `.pi/agent/models.json` for custom OpenAI-compatible providers at startup, registering provider baseUrl, api type, apiKey, and authHeader from the resolved catalog.
- Runner injects the catalog-selected `ProviderAPIKeyEnv` credential into the agent environment automatically, eliminating per-key hard-coding in runner environment allowlists. The managed-key is also filtered from task-supplied environment to prevent overrides.
- Codex harness fully wired across the stack: JSON schemas and trigger schemas accept `"codex"`, MCP tool descriptions list Codex, `definitions.isSupportedHarness` accepts it, task form harness dropdown includes Codex, runner `selectHarnessByName` returns the codex harness, and the agent base image builds the `codex-serve-proxy` binary.

### Documentation

- New `docs/PROVIDERS.md`: harness×provider support matrix, catalog kind→protocol mapping table, and LiteLLM configuration notes.
- `docs/CONFIGURATION.md`: LiteLLM provider configuration section, Bedrock YAML example per-harness API transport block, and Provider Kinds reference table.
- `docs/HARNESSES.md`: Codex section with pros, constraints, and when-to-use guidance; comparison table column; future candidates list updated.
- `docs/FEATURES.md`, `README.md`, `docs/MANUAL.md`, `AGENTS.md` updated to list Codex alongside existing harnesses.
- `website/technical.html` updated to list Codex alongside existing harnesses and describe provider kinds (`openai_compatible`, `native`, `aws_bedrock`) with per-harness API transport mapping.

## 2026-07-10

### Added

- Codex harness option (`harness: codex`) backed by a pinned Codex App Server bridge. It supports gVisor-isolated task containers, MCP configuration, streamed progress and token usage, turn interruption, markdown exports, and resumable Codex thread sessions. The agent base image now installs `@openai/codex@0.144.1` and `codex-serve-proxy`.

## 2026-07-06

### Added

- `CHETTER_IMAGE_REGISTRY` environment variable for resolving unqualified agent images via a configurable registry prefix. Images without a registry host (e.g. `my-agent:latest`) are prefixed automatically.
- Audit log now captures and displays the token identity (id/name) that performed each action, with a new Token column in the audit table UI showing the token name.

### Changed

- OpenCode harness switched from a blocking long-lived HTTP POST to `prompt_async` + status polling every 2s, preventing EOF/timeout failures on long-running tasks (45+ min) caused by gVisor connection drops, proxy timeouts, or network hiccups. Session export also uses the async path.
- Streaming events from OpenCode, Claude, and CodeWhale harnesses are now accumulated and batched between 3-second publish windows instead of being silently dropped, improving real-time progress reporting.
- Sidebar and audit log filters moved from client-side to server-side: exclude_types, team_ids, and repo filtering are now applied via raw SQL before LIMIT/OFFSET on the audit log, tasks, sessions, and triggers pages, fixing page-size shrinkage when toggling exclusions.
- Website redesigned with SVG logo, matching subpages (how-it-works, technical), and shared marketing CSS. Documentation content updated to emphasize gVisor sandboxing and reword UI section.
- Admin icon changed from gear to shield-check for distinctiveness from the Settings icon.

### Fixed

- OpenCode serve binds to `0.0.0.0` instead of `127.0.0.1`, fixing `connection reset by peer` errors under gVisor where Docker port-mapped traffic arrives on a non-loopback interface.
- `--hostname` Docker flag correctly placed before the image name in `docker run` arguments, fixing CodeWhale harness failure (the flag was treated as a command argument).
- Nav highlighting picks the most specific (longest) matching href, preventing `/admin` from highlighting on `/admin/audit` and similar sub-paths.
- Svelte 5 `$state` arrays no longer mutated in place on sessions and dashboard pages, fixing sorting UI bugs that broke reactivity.
- CodeWhale harness: duplicate `turn.completed` event handling removed.

### Web UI

- Audit log Token column showing which API token performed each action, with full token_id as title tooltip.
- FilterBar repo dropdown showing known repos populated from distinct `chetter_task_artifacts.repo` values, alongside the free-text repo input.
- Artifacts page simplified: Task ID and Repository filter inputs removed (redundant with global repo filtering in FilterBar).
- Sidebar active state correctly highlights current page in expanded state.

## 2026-07-03

### Added

- CodeWhale harness option (`execution.harness: codewhale`) with HTTP/SSE runtime API support (`app-server --http`, `/v1/threads`, `/v1/threads/{id}/turns`, SSE events until `turn.completed`, turn-interrupt cancellation). Bearer-token auth via `CODEWHALE_RUNTIME_TOKEN`, observed-turn markdown export fallback, and harness tests. `codewhale` npm package installed in base and minimal runner images.
- CodeWhale harness defaults in the model catalog (`deepseek/deepseek-chat`); default provider/model pair added to `Default()` catalog, CONFIGURATION.md, and example model-catalog.yaml.
- Optional `container_memory` execution config field (`execution.container_memory`) for Docker memory limits (`--memory` / `--memory-swap`) on both new task and resume containers.

### Changed

- Website public pages refreshed: new screenshot section with three annotated screenshots, Discord link in hero and nav, terminal-style MCP tool call replaced with dashboard screenshot, metrics bar removed. Web UI dashboard simplified (community hero section and social link cards removed, streamlined stat card layout).
- Website marketing copy simplified throughout: removed hardcoded tool counts (48 core + 5 Arcane), removed Arcane/Trivy references, replaced "One server. Docker Compose or Kubernetes. No message broker." with deploy-agnostic phrasing. Technical architecture page similarly updated.
- Runner dumps container logs (last 500 lines with timestamps) to `docker-container.log` in the workspace directory on transport error, preserving diagnostic data before the container is stopped or removed.
- Codex harness stub removed from harness selection (`selectHarnessByName`) and catalog resolution (`catalogHarnessName`); Codex remains listed only as a future candidate in documentation.
- All runner image variants now include `codewhale` alongside `opencode` and `claude-code`.

### Fixed

- Claude Code serve-proxy (`claude-serve-proxy`) now reads `CLAUDE_SERVE_PROXY_TOKEN` env var for auth (was generating its own random password); matches the token configured by the runner, fixing proxy authentication.
- Claude Code `handleSendPrompt` now blocks until the Claude process exits, accumulates text deltas, and surfaces non-zero exit errors. Returns `{"status": "completed", "summary": ...}` instead of immediately responding `{"status": "started"}`.
- Minimal runner image now includes the `claude-serve-proxy` binary (was missing), required for Claude Code harness operation.

### Documentation

- `docs/HARNESSES.md` updated: new CodeWhale section with rationale, pros/cons, and comparison table column. MiMo Code and Codex added to future candidates table.
- `docs/FEATURES.md`, `docs/MANUAL.md`, `docs/research/UNIVERSAL_HARNESS.md` updated to list codewhale alongside opencode/claude-code/pi.

## 2026-06-30

### Added

- New `transport_error` error category for opencode prompt transport failures (EOF, connection reset, broken pipe, server closed, connection refused). Both server-side (`runner_rpc.go`) and runner-side (`classifyErrorCategory`) recognize it alongside `timeout` as a recoverable prompt error, preserving workspace and marking agent sessions as recoverable for retry.

### Changed

- Runner publishes diagnostic events on transport failure: Docker container inspect (status, exit code, OOM), HTTP `/config` probe, and the last 200 lines of container logs, aiding operators in debugging network-level failures during prompt execution.

### Documentation

- Website architecture pages (`website/index.html`, `website/technical.html`) updated to reflect current feature set: 48 core MCP tools (was 40), Pi harness coverage, issue triggers, event callbacks, full-text search, token tracking, definitions/proposal tools, GitOps CI deployment, and session management entities.

## 2026-06-26

### Added

- Full-text search across all table pages (tasks, sessions, audit log, task artifacts) using TiDB FULLTEXT indexes with CONCAT/LIKE fallback. All four `chetter_list_*` MCP tools expose a `search` parameter for server-side text search.
- RecoverTask endpoint, `chetter_recover_task` MCP tool, web API handler, and Recover button on task detail page for recovering terminal tasks using the previous session export as recovery context. `chetter-recover` opencode command added.
- Extra files support (`extra_files` on TaskRequest/RPC): runners write specified files to the workspace before the agent starts, enabling recovery context and other workspace seeding.
- URL state persistence: audit log filter state, task/session filter state, and sidebar navigation preserve and restore URL search params across navigation and browser refresh.
- Audit UI filter improvements: added missing event type options (`trigger_run`, `trigger_updated`, `task_cancelled`, `github_artifact_created`) and source type options (`api`, `cron`, `rpc`).

### Changed

- All paginated table pages harmonized with page size select (10/25/50/100) replacing raw limit text inputs.
- Audit UI toggles now default to ON (previously OFF) so no event types are hidden by default; total count display simplified to show page number, event count, and limit.
- K8s runner deployment volume changed from emptyDir to hostPath, persisting runner identity (`.runner-id`) and workspace directory across pod restarts for pinned/resume task continuity.
- Webhook issue opened/reopened author write-access gate removed: triage triggers (read-only analysis) now fire regardless of the author's repository permissions.

### Fixed

- Webhook issue opened/reopened events no longer block bot-authored issues and triage triggers no longer require write access.

### Web UI

- Search input with magnifier icon positioned leftmost in the filter bar on all table pages (tasks, sessions, artifacts, audit).
- Page size selector (10/25/50/100) on all paginated tables instead of raw limit inputs.
- Filter state persists in URL search params on audit log, tasks, sessions, and artifacts pages.
- Sidebar remembers the last URL (with params) per page; clicking the currently active sidebar link preserves query params instead of navigating to the clean base path.
- Recover button on task detail page for terminal tasks (error, done, cancelled).
- Audit filter type dropdowns include all event types and source types; toggles default to ON.

## 2026-06-25

### Changed

- GitHub artifact signature simplified from multi-line format (Session, Run, Task, Agent, Model, Runner, Digest) to single-line `Task: [task_xxx](URL) | Agent: <name> | Model: <model>`. Runner, Session, and Run fields removed — they are navigable from the task URL. Agent field only shown when non-empty (named agent definitions).
- Runner persists auto-generated ID to `.runner-id` in the workspace root, reusing it across same-node restarts for pinned session continuity.

### Added

- Task detail page shows GitHub context card (repo, issue/PR link) extracted from environment variables.
- Runner fleet page auto-refreshes every 10 seconds for a live dashboard view.
- Audit log compact linkification: source/target columns link to their respective detail pages, repo column is a clickable GitHub link, detail text has expandable "Show more" for long entries.
- Triggers page redesigned with paginated table and a standalone detail page (`/triggers/[name]`) showing config, enable/disable toggle, run history with pagination and token totals, and run/delete actions.
- Sessions list now shows a run count per session via batch lookup on `ListSessions`.
- `scripts/cloc-chetter.sh`: utility for counting repo lines excluding generated code.
- Periodic workspace pruning every 10 minutes to prevent orphaned workspace accumulation.

### Fixed

- Webhook bot-authored event handling: bot's own issue/PR/comments now skip the author write-access gate silently instead of logging noisy `webhook_author_gate_denied` audit entries. Bot-comment filter in `handleIssueComment` moved before the author gate — was dead code because the gate ran first and rejected bots before the filter could apply.
- Runner `NO_PROXY` env var includes `0.0.0.0` so opencode self-requests to the MCP server bypass the HTTP proxy.
- Webhook-triggered tasks (issue/PR) now record trigger runs and update `last_run_at`; previously only cron triggers recorded them. Added unique index `idx_trigger_runs_dedup` with `INSERT IGNORE` for safe deduplication.
- Artifact deduplication: added unique index `idx_task_artifacts_dedup` on `(task_id, artifact_type, repo, number)` with `INSERT IGNORE` to prevent duplicates from MCP tool recording and webhook discovery.
- Duplicate rows are cleaned up before creating unique indexes on startup, preventing crash on pre-existing duplicate data.
- Audit log empty `sourceType`/`eventType` filter serialization sending `""` instead of omitting the field, causing incorrect query results.
- Runner resume: `docker stop` and session export only run on the error path (was unconditional); `Sending prompt` status published before goroutine starts for correct status timing.

### Web UI

- Audit log table: added Repo column between Event Type and Source, title tooltips on truncated source/target IDs and detail text, `webhook_author_gate_denied` added to the event type filter dropdown.
- Triggers page: accordion layout replaced with paginated table and inline enable/disable toggles; trigger names link to new detail page.
- Audit log source/target columns now link to `/tasks/[id]`, `/triggers/[name]`, `/sessions/[id]`, or GitHub URLs; detail text shows "Show more" expand/collapse for entries over 60 characters.
- Task detail: GitHub context card showing linked issue/PR from env vars.
- Live update mechanism refactored from imperative `auth.subscribe()` to Svelte 5 `$derived`/`$effect` runes.

## 2026-06-24

### Added

- Token consumption tracking: parsed from OpenCode SSE `message.part.updated` events, accumulated per step, forwarded to server via protobuf, stored in new `chetter_tasks` columns (`total_input_tokens`, `total_output_tokens`, `total_cache_read_tokens`, `total_cache_write_tokens`, `total_reasoning_tokens`, `cost_cents`). Web UI shows token breakdown on task detail, session totals, and per-run token column on trigger runs.
- Claude serve-proxy binary (`claude-serve-proxy`): Go HTTP server wrapping the Claude CLI behind the same serve API used by OpenCode (`/health`, `/config`, `/session`, `/event`, `/abort`, `/export`). Supports session resume via `--resume`. Built and installed in the runner base image via a multi-stage proxy-builder.
- Universal harness architecture: `ServeCommand(port)` and `DockerConfigPath(wsDir)` methods on the `Harness` interface replace hardcoded entrypoint/config path detection. `UNIVERSAL_HARNESS.md` documents the serve-proxy pattern for unifying all harnesses under HTTP serve mode with Docker/gVisor isolation.
- Git hash injection: runner and MCP images now receive `GITHUB_SHA` and `CHETTER_RUNNER_IMAGE_DIGEST` at build time via `GIT_HASH` build arg from CI. Heartbeats report the correct commit hash instead of `unknown`.
- Settings page with timezone, time format, and theme preferences stored in `localStorage`.
- Runner fleet page redesign with runner-specific stat cards (Runners, Active, Draining, Capacity, Busy, Idle). Cards are clickable to filter the runner list. Each row shows uptime and last heartbeat.
- Sidebar with SVG icons, mobile toggle, responsive wrapping, and configurable API proxy target.
- Audit log toggle filters to hide noisy event types (`definitions_synced`, `trigger_run`, `session_resumed`).
- Trigger type filter toggles (Cron / Issue / PR Review) on the triggers page.
- "Agent says:" markdown prefix for done timeline entries.
- Last heartbeat age display on running task detail pages.
- Per-trigger-type environment variable reference table in `docs/MANUAL.md`.

### Changed

- MCP JSON-RPC server replaced with the official Go MCP SDK (`github.com/mark3labs/mcp-go`). Unix-socket connections handled via `server.Connect()` + `IOTransport`. Tool handlers adapted via `adaptHandler` bridge. `ToolDefinitions` return typed `ToolDef` structs with `Name`/`Description`/`InputSchema`.
- Batch dispatch removed: `runBatchAgent`, `readBatchOutput`, `eventDetail`, and `SupportsServe` checks deleted. All harnesses now use serve mode or RPC mode.
- Signature format expanded: `Task: task_xxx | Agent: <name> | Model: <model>` with an optional `[View task](CHETTER_WEB_URL)` deep link when `CHETTER_WEB_URL` is configured. `stripExistingChetterSignature` regex updated for both old and new formats.
- Task deep link inlined into the `Task:` label in GitHub artifact signatures.
- MCP URL now uses the runner's own IP on the Docker network directly, avoiding gVisor hostname resolution issues. Dev containers (gVisor and non-gVisor) placed on the same Docker network as the runner.
- Trigger cards switched to vertical layout with expandable detail panel, always-visible action buttons.
- Task status filter persisted across page navigation via shared writable store instead of component-local state.
- Timeline shows all raw events with array-index tiebreaker for same-microsecond entries; 1200-char payload truncation removed.
- Heartbeat events filtered from the merged timeline display.
- Audit log event-type toggles flipped to ON = show (Syncs OFF by default, Triggers/Resumes ON).
- Theme toggle now syncs with the Settings page store.
- Session ID truncated to 11 chars in task detail view; git hash shown in both collapsed and expanded sidebar states.
- Redundant workspace MCP tools (`workspace_read_file`, `workspace_write_file`, `workspace_list_directory`) removed from the runner bridge — OpenCode has built-in equivalents.
- API proxy uses `^/api` regex instead of `/api` glob to correctly match `/api.v1.*` paths.
- Runner runner IP added to proxy allowlist so MCP traffic passes through gVisor.

### Fixed

- MCP bridge server: tools capability declaration added to initialize response, and `notifications/initialized` handled silently. Without the capabilities declaration, MCP clients skipped `tools/list` discovery.
- Abort OpenCode session before `docker stop` on task timeout via new `AbortSession` harness method. Prevents corrupted opencode.db state on resume. Claude and Pi get no-op stubs.
- MCP tool permissions added to generated opencode config (`mcp__runner-bridge__*`) — deny-by-default was silently blocking agents from calling `chetter_create_issue`, `chetter_create_pr`, `chetter_issue_comment`, `chetter_pr_review`.
- `--pure` flag removed from opencode serve arguments, restoring MCP bridge loading (`mcp-bridge`) and all 4 GitHub tools for agent discovery.
- MCP URL: fall back to `dockerGatewayIP` when the runner is not on the gVisor network (`hostIP()` returns empty).
- MCP listener forced to `tcp4` to avoid gVisor containers being unable to reach IPv6 listeners.
- MCP port extraction uses `net.SplitHostPort` for IPv6-safe parsing of addresses like `[::]:39633`.
- Git hash injected into MCP image via `--build-arg GIT_HASH` in the Dockerfile (was using plain `go build` without ldflags).
- Session export captured on timeout for Pi/RPC and batch agents (previously only on successful completion).
- Pi/RPC timeout abort reads session transcript with `get_messages` before tearing down.
- Batch mode passes accumulated stdout as `sessionExport` on all terminal statuses, not only success.
- Code review findings: `StartPackageDB` returns nil when TiDB unavailable (guarded `TestMain`), periodic `cleanupHeartbeatSeen` prevents unbounded memory growth, request context threaded through auth interceptor instead of `context.Background()`, `parseTime` errors logged at debug level, unused imports and dead guard lines removed from `streaming.go`.
- Duplicate timeline keys fixed by using `entry.index` in `progressKey`.
- Progress entry timestamps use `RFC3339Nano` to avoid duplicate keys.
- Impossible nil check (`def.InputSchema` is `map[string]any`, never nil) removed — fixes `SA4023` lint.
- MCP command format in opencode config changed to array format (`["mcp-bridge", "/socket"]`) — the old string-with-`args` format was silently stripped by OpenCode.
- Settings theme sync: `toggleTheme()` now writes `chetter-settings` so the Settings page stays in sync with the sidebar toggle.
- Audit log toggles and trigger page layout: closed unclosed HTML, fixed per-trigger enable toggle to match gray/small flowbite style.
- Session ID sidebar: git hash only shown in expanded state (collapsed sidebar is 64px with no room).
- Task view: session ID truncated with `truncate+shrink-0` so the Resumable badge fits.

### Documentation

- `docs/UNIVERSAL_HARNESS.md` — describes the serve-proxy pattern for unifying all harnesses under HTTP serve mode with Docker/gVisor isolation.
- `docs/HARNESSES.md` — updated for new `ServeCommand`/`DockerConfigPath` interface, batch mode references removed, Claude section updated to reflect serve-proxy execution model.
- `docs/MANUAL.md` — per-trigger-type environment variable reference table added.

## 2026-06-23

### Added

- CatalogService ConnectRPC endpoint exposing the active model catalog. Web UI task submit form now shows model, provider, and harness dropdowns populated from the catalog.
- Audit events for all manual API actions: task submission, session resume, task cancellation, queue clear, trigger create/update, token create/delete, and model catalog sync, recorded to `chetter_audit_log`.
- Session run chain display on the task detail page, showing the sequence of runs within a multi-run session.
- Runner GitHub MCP tools (`chetter_create_issue`, `chetter_issue_comment`, `chetter_create_pr`, `chetter_pr_review`) exposed as local MCP tools routed via ConnectRPC to the server, so runners need no GitHub token.
- TiDB quota exhaustion detection: the server pings the database on each reaper cycle and sets an `atomic.Bool` flag; the web UI displays a banner when the database is in a quota-exhausted state and clears it when restored.
- Pause reason displayed in the trigger detail panel.
- Session mode, pause reason, and TTL hours fields on the manual task submit form.
- `prompt` field added to `SessionRunRecord` for tracking the resume prompt text.
- `recoverable` session status alongside the rename of `paused_waiting_review` to `paused`.

### Changed

- `paused_waiting_review` agent session status renamed to `paused` (migration 018). A new `recoverable` boolean status distinguishes sessions that can be resumed.
- Skills moved from `tools/skills/` into the chetter-config definitions repository. `ScanDefinitions` now recursively walks skill directories to capture all files (SKILL.md, references/, scripts/).
- `gh` wrapper now also blocks `gh api` (the generic passthrough previously bypassed subcommand-level checks).
- Claude Code harness: fixed Claude Code npm install path, added Synthetic provider environment variable mapping (`ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_DEFAULT_*_MODEL`), added unit tests and harness support matrix documentation.
- `make check` runs `check-root`, `web-check`, and `runner-check` in parallel with `make -j3`.
- CI pipeline speed improvements: `.dockerignore` excludes unnecessary files, Dockerfile layer ordering optimized, runner variant images no longer force-reinstall `@anthropic-ai/claude-code` on every build, image build script removes `--pull` flag.
- `AGENTS.md` updated with Flowbite component usage conventions (Card, Input, Button, Badge, Table, Modal, Toast, etc.) and a checklist for verifying no raw HTML elements remain.

### Fixed

- Reaper now syncs session runs and agent sessions when tasks are marked terminal, preventing orphaned session runs from remaining in a running state indefinitely.
- Orphaned session runs are reverted to `pending` when a task's lease is reclaimed, so they can be retried on the next claim.
- Resume prompt now sent with role `user` to the OpenCode session (was sent as `assistant`), fixing the conversation turn order.
- Web UI lock caused by Svelte 5 `$effect` reactivity: replaced `$effect`-based store subscriptions with explicit `subscribe`/`unsubscribe` in task detail and timeline stores.
- Flowbite Card padding: replaced invalid `contentClass` prop with `class` across all card usages.
- Confirm dialog "Run" button works on subsequent clicks (not only the first).
- Task metadata is re-fetched when the event stream reports a terminal status, ensuring the UI reflects the final state immediately.
- Trigger page: closed unclosed HTML elements in the expanded-content section and conditional block.
- Create trigger form card width fixed with `max-w-none`.
- Pause reason alert only rendered when the session is actually paused.
- Various web UI polish: artifacts filter bar alignment, stat card padding, session link navigation, merged timeline view, panel spacing, submit form textarea width, trigger card width, running task timeline controls.

### Documentation

- `docs/MANUAL.md` updated: `gh` wrapper now documents `gh api` blocking; Claude Code harness support matrix table added with per-harness capability comparison (execution model, config generation, streaming, resume, session export).
- `docs/FEATURES.md` updated with the `gh api` block.

## 2026-06-22

### Added

- Definition registry: Git-backed definitions materialized into `definition_sources`, `definitions`, and `definition_sync_runs` DB tables with SHA-256 content hashing, source commit tracking, and sync-run history. Periodic auto-sync every 5 minutes. New MCP tools: `chetter_list_definition_sources`, `chetter_get_definition_source`, `chetter_sync_definition_source`, `chetter_list_definitions`, `chetter_get_definition`.
- Definition change proposal tooling: MCP tools `chetter_create_definition_proposal`, `chetter_list_definition_proposals`, `chetter_get_definition_proposal` create GitHub PRs proposing definition file changes. `chetter_definition_change_proposals` DB table tracks proposals with PR URLs and live status from GitHub.
- Resumable agent sessions with gVisor checkpoint/restore: `session_mode: resumable` creates gVisor checkpoints preserving the task container for later resume. `pull_request_review` and `pull_request_review_comment` webhook events can resume paused sessions. `Session:` and `Run:` footer metadata added to GitHub artifact signatures. Session mode, pause reason, and TTL hours propagated through trigger config into review/issue submit paths.
- Web UI: pagination (page selector, prev/next, configurable page size) on task list, sessions, schedule runs, audit log, and artifacts tables. Clickable column header sorting on all tables. Expand/collapse for raw event payloads in task detail view. Human-readable timeline descriptions. Task duration display with live timer for running tasks. Session export viewer modal rendering markdown transcript inline.
- Weekly task improver trigger (`chetter-weekly-task-improver`) and agent definition that analyzes task outcomes, session exports, and definition files to propose evidence-backed improvements via PRs.
- `match_labels` field on issue triggers for filtering GitHub label events.
- `GITHUB_TOKEN`/`CHETTER_GITHUB_TOKEN` env-based auth embedded in definitions repo clone URL for private repo access.

### Changed

- Model catalog resolution moved server-side: the runner RPC now resolves harness-specific provider/model at claim time and passes resolved provider name, base URL, and API key env var in the task proto. Runner no longer imports or parses `pkg/modelcatalog` YAML. `COPY pkg/` removed from runner Dockerfile.
- MCP server base image switched from `gcr.io/distroless/static-debian12:nonroot` to `debian:bookworm-slim` with git and openssh-client for definitions repository git clone/pull operations.
- `GITHUB_TOKEN` environment variable mapped to MCP server container for definitions repo authentication.

### Fixed

- Checkpoint restore uses Docker HTTP API v1.43 directly via Unix socket, bypassing a `docker start --checkpoint` containerd content store bug (`content sha256 already exists`).
- Runner recreates the kernel-level network namespace handle before checkpoint restore by reconnecting paused gVisor containers to their Docker network bridge.
- Checkpoints stored in workspace directory instead of a dedicated checkpoint path; netns path cleared after restore.
- `sessionRun` passed to `githubToolSignature` in definition proposal tools so GitHub artifact tracking functions correctly.

### Documentation

- Milestone 1 documentation pass: `PLAN.md` (comprehensive roadmap), `README.md` (docs index), `FEATURES.md` (rewritten as current-state reference replacing the old complete list), `MANUAL.md` (env and tool fixes), `PAUSED_SESSIONS.md` (resumable session model updated), `GVISOR.md`, `REVIEWER.md`, `SNAPSHOTS.md`, `TRIGGERS_PROPOSAL.md` updated.
- CI/CD section added to `AGENTS.md` covering the three-job workflow (check, detect-changes, arcane-build-deploy).
- Design principles section added to `README.md`.
- Research documents (`DAYTONA.md`, `GVISOR.md`, `OPENHANDS.md`) moved to `docs/research/` subdirectory.
- Website and technical architecture page updated for new MCP tools, web UI, model catalog, definition registry, and session management features.

## 2026-06-21

### Added

- GitHub MCP tools: `chetter_create_issue`, `chetter_issue_comment`, `chetter_create_pr`, and `chetter_pr_review` create GitHub artifacts with server-side signature footer, audit log entries, and artifact tracking in `chetter_task_artifacts`. Existing footers stripped to avoid duplication.
- Data-driven model catalog: YAML-based `pkg/modelcatalog` replaces hardcoded provider config (`addDeepSeekProvider`, `addOpenCodeProvider`, `addSyntheticProvider`). Catalog can be sourced from a Git definitions repo via `DEFINITIONS_REPO` env var with periodic auto-sync every 5 minutes, or loaded from a local file. Built-in default catalog includes Synthetic (GLM-5.2), OpenCode Zen (deepseek-v4-flash-free), DeepSeek, Z.ai, and Anthropic providers with per-harness overrides. New MCP tools: `chetter_sync_definitions` (admin), `chetter_list_model_catalogs` (admin), `chetter_get_model_catalog` (any authenticated user).
- Trigger run history and artifact browser in the web UI: triggers page now shows recent 25 schedule runs per trigger with links to task detail pages; new admin/artifacts page lists task-created GitHub artifacts with filtering by task ID, repo, and artifact type.
- Task attribution indexing: DB index on `trigger_name`/`trigger_type` columns for efficient trigger-scoped task queries in MCP tools and web UI.
- `CONFIG_IN_GIT.md` documentation describing the definitions repo workflow (model catalog, agents, triggers synced from Git).
- `GVISOR.md` research document covering 12 gVisor feature categories for production deployment considerations.
- `WEB_ADDR` environment variable to configure the web UI/ConnectRPC API listen address (default `:8090`); K8s manifests updated to expose both MCP (8080) and web (8090) ports.

### Changed

- Runner `gh` wrapper: `/usr/local/bin/gh` now blocks write subcommands (`issue create`, `issue comment`, `pr create`, `pr review`, `pr comment`) and directs agents to use Chetter MCP tools instead. The real `gh` binary is at `/usr/local/bin/gh-real`. Set `CHETTER_ALLOW_GH_WRITES=1` to bypass for manual debugging.
- All trigger prompts migrated from raw `gh` CLI commands to Chetter MCP tools (`chetter_create_pr`, `chetter_create_issue`, `chetter_issue_comment`, `chetter_pr_review`). Manual footer instructions removed since tools append signatures server-side.
- Agent and trigger model configs standardized: `model: provider/id` split into separate `provider` and `model` front-matter fields. Provider references migrated from `opencode-go` to `opencode`. Models defaulted to `opencode/deepseek-v4-flash-free`.
- Chetter web UI listen port changed to `:18090` to avoid conflict with external services.
- CI workflow (`chetter.yml`) now includes web build and check steps with Node.js 24 setup and npm dependency caching. `make check` target includes `web-check`.
- Web UI auth hardened: admin login link added, token stores validated, streaming endpoint auth strengthened.

### Fixed

- Server-side prompt placeholder expansion: `$CHETTER_*` and `${CHETTER_*}` variable references in trigger prompts are replaced server-side at submission time instead of passing literal references to agents.
- Entrypoint digest fallback: `:-` substitution replaces `:=` so an empty-string env var from compose.yaml defaults to `"unknown"` instead of remaining empty.
- `CHETTER_TASK_ID` environment variable now injected into Docker resume and batch agent execution paths, making the task ID available in all execution modes.
- Stable MCP trigger response type: `TriggerToolRecord` decouples the MCP JSON schema from `store.ScheduleRecord`, preventing future DB schema changes (additional columns) from causing `"must NOT have additional properties"` errors in MCP clients.
- Runner Dockerfile copies `pkg/` directory for modelcatalog dependency; compose.yaml DNS configuration fixed for TiDB hostname resolution.

### Documentation

- `README.md` updated: web UI and ConnectRPC API documented in quick start and K8s deployment sections; `HTTP_ADDR`, `WEB_ADDR`, `DEFAULT_AGENT_IMAGE` env vars documented; web port 8090 exposed in K8s service manifest example.
- `docs/MODEL_CATALOG.md` updated: describes Git-sourced model catalog with `DEFINITIONS_REPO` auto-sync, viewing via `chetter_get_model_catalog`, and harness-specific overrides.
- `docs/CONFIG_IN_GIT.md` expanded: definitions repo workflow, periodic sync, and manual sync via `chetter_sync_definitions`.
- `docs/FEATURES.md` updated: GLM-5.2 model reference, opencode provider name.
- `.opencode/skill/chetter/SKILL.md` updated: trigger attribution docs, trigger-scoped task querying, `trigger_name` filter on `chetter_list_tasks`.
- `.env.example` updated: `HTTP_ADDR` and `WEB_ADDR` documented.
- `deploy/k8s/mcp-deployment.yaml` and `mcp-service.yaml`: web port 8090 added to service and deployment specs.

## 2026-06-20

### Added

- Runner drain mechanism: `chetter_drain_runner` MCP tool requests a runner to stop claiming new tasks, finish in-flight work, then exit. The runner reports `draining` status on heartbeats. CI adds a drain step before redeploy to ensure zero tasks are running during rollout.
- Network egress controls: `CHETTER_PROXY_ALLOWED_DOMAINS`, `CHETTER_PROXY_BLOCKED_DOMAINS`, and `CHETTER_DNS_BLOCKED_DOMAINS` environment variables for restricting outbound traffic from runner containers (default: unfiltered).

### Changed

- Server now requires `CHETTER_MCP_AUTH_TOKEN` to start; fails with a clear error if unset or if a placeholder value like `change-me` is used.
- Runner ConnectRPC requires a dedicated `CHETTER_RUNNER_RPC_TOKEN` environment variable; admin and team-scoped MCP tokens are no longer accepted as runner RPC credentials.
- Per-ID task MCP tools (`chetter_get_task`, `chetter_cancel_task`, `chetter_list_task_events`, `chetter_task_export`) are now scoped by `team_id`. Fleet-wide tools (`chetter_list_tasks`, `chetter_list_runners`, `chetter_list_audit_events`, `chetter_list_task_artifacts`, `chetter_clear_queue`) restricted to admin tokens.
- RPC-based agent harnesses now run inside the agent Docker container (instead of on the host) with readiness routed via the host port.
- Deployment compose files use local Docker image tags (`chetter-mcp:latest`, `chetter-runner:latest`) instead of GHCR-published tags; GHCR push deferred. Builder auto-builds the runner base image when missing locally.
- gVisor sandbox containers now receive `HTTP_PROXY`/`HTTPS_PROXY` environment variables for outbound proxy routing.
- Default proxy allowlist expanded with `github.com` subdomains (`api.github.com`, `uploads.github.com`, `codeload.github.com`, `objects.githubusercontent.com`) and `registry.npmjs.org`.
- GLM model references updated to 5.2.

### Fixed

- Reaper now uses `started_at` (not `updated_at`) for task timeout detection, preventing tasks from running indefinitely past their timeout when heartbeats keep `updated_at` current. Lease reclaim also resets `started_at` so reclaimed tasks get a fresh timeout window.
- Host-side MCP tools (`workspace_bash`, `git_*`, `fetch_url`, `deploy_*`) removed from the runner tool set, preventing sandbox escape from the task container.
- Webhook fork/opened PR, issue, and issue-comment triggers now require the author to have write access to the repository, preventing unauthorized contributions from triggering tasks.
- Server auto-creates the configured database on startup (`CREATE DATABASE IF NOT EXISTS`), preventing crash-loop when `DATABASE_DSN` points to a non-existent database (e.g. a fresh TiDB Cloud Starter cluster).
- Bundled local TiDB now starts with the `unistore` engine (no PD/TiKV required) and drops the unusable container healthcheck; MCP server retries until TiDB accepts connections.
- Deploy compose empty-string env var defaults fixed for `chetter-runner-2`: `:-""` → `:-}` to prevent injecting literal `""` into YAML, which caused a crash-loop on config parse.
- RPC harness readiness poll now uses the host-mapped port for gVisor, removing a dead store in the serve loop.
- Integration test suite shares a single TiDB container across all tests via `TestMain`; `ClaimTask` long-poll interval reduced from 30s to 1s for faster test execution.

### Documentation

- README quick start now includes the `./deploy/build.sh` image build step and corrects the `agent_image` example to reference the local `chetter-runner:latest` image.
- Deploy documentation (`deploy/compose.local.yaml`) clarifies the bundled TiDB is the unistore test engine (not production-ready; no vector/HTAP support).
- TiDB Cloud references updated from "Serverless" to "Starter/Essential" naming throughout README and compose files.
- Proxy/DNS allowlist and blocklist configuration documented in `docs/FEATURES.md`.

## 2026-06-17

### Added

- Claude Code harness integration: runners can now use Claude Code instead of OpenCode via `execution.harness: claude-code` config. Adds `SupportsServe()` interface method to distinguish HTTP-serve harnesses (OpenCode) from batch-only harnesses (Claude Code), with MCP config generation (`.claude/mcp.json`), event streaming via stream-json line parsing, and `ANTHROPIC_API_KEY` forwarding. `@anthropic-ai/claude-code` installed in the runner base image.
- Runner image variants for golang, python, node, rust, and minimal environments under `runner/images/`, with CI change detection (`dorny/paths-filter`) to only rebuild images whose inputs changed.
- gVisor sandbox execution support via `USE_GVISOR` config option, providing kernel-level isolation for Docker task containers without the port mapping limitations of Kata Containers.
- Docker socket mount and `USE_GVISOR` flag in deployment compose configuration (`deploy/compose.yaml`).
- Kubernetes deployment manifests under `deploy/k8s/` with namespace, secrets, MCP deployment+service, runner deployment, and gVisor RuntimeClass.
- k3s local testing guide and gVisor sandbox isolation documentation in `README.md`.

### Changed

- Session export rewritten to read directly from the opencode SQLite database (`opencode.db`), replacing the broken HTTP `/export` endpoint. `ReadSessionExport` method added to the `Harness` interface with a no-op implementation for Claude Code.
- Arcane API calls in CI deploy workflow now retry up to 3 times with 5s backoff on server errors (5xx), instead of failing on the first attempt.

### Fixed

- Runner no longer overwrites `started_at` on intermediate status updates; `ended_at` is now set only on terminal statuses (completed, error, cancelled), preventing premature end timestamps on running tasks.
- Deploy compose interpolation fixed: empty-string variable defaults are now quoted (`${VAR:-""}`) everywhere to prevent Docker Compose from treating them as null.
- CI build workflow: `CACHEBUST` build arg added to force full Docker layer rebuilds, ensuring runner images pick up the latest base image on each deployment.
- Runner SSE event parsing uses `bufio.Reader` instead of `bufio.Scanner`, preventing "token too long" errors when opencode emits large event payloads.

### Removed

- Kata Containers/containerd execution backend. gVisor replaces it as the optional sandbox isolation layer without port mapping limitations from the micro-VM.

## 2026-06-16

### Added

- Claude Code harness: runners can use Claude Code instead of OpenCode by setting `execution.harness: claude-code` in task configs. Requires `ANTHROPIC_API_KEY`. Adds `SupportsServe()` to the `Harness` interface to distinguish HTTP-serve harnesses (OpenCode) from batch-only harnesses (Claude Code).
- Session export for completed tasks: `chetter_task_export` MCP tool returns the markdown transcript from a completed OpenCode session, stored in a new `session_export` column on `chetter_tasks` with zero-downtime auto-migration (migration 007). Corresponding `chetter-export` command added to `.opencode/opencode.json`.
- Webhook `/chetter-review` comment trigger now adds the review label and posts an acknowledgment comment before dispatching the review task.

### Changed

- Webhook file-pattern auto-review removed; PRs are labeled only when a trigger actually fires, preventing stale labels on non-matching PRs.
- `prompt` field made optional in `chetter_create_trigger` and `chetter_update_trigger` — `pr_review` triggers fall back to a built-in review template when no prompt is supplied.
- Runner forwards `GITHUB_TOKEN` and `SYNTHETIC_API_KEY` to task containers alongside provider API keys, enabling `gh` CLI usage (e.g. PR creation) from docs/changelog/website task containers.
- Runner uses a dedicated HTTP client with 45s timeout for `ClaimTask` long-poll (was sharing the 10s RPC client, causing timeout warnings on every idle poll).

### Fixed

- Webhook `/chetter-review` handler no longer adds the label before dispatching the review, preventing duplicate tasks triggered by the resulting `pull_request.labeled` webhook event.
- Webhook async context cancel function now properly released, eliminating a context leak.
- Session export rewritten to read opencode's SQLite database directly, replacing the broken HTTP /export endpoint. Compatible with opencode v1.17.4's schema (message/part tables, XDG data directory).
- Task `started_at` preserved from claim time; `ended_at` only set on terminal statuses instead of on every heartbeat.
- Compose file variable interpolation syntax corrected for deployment compatibility. CI workflow adds retry logic to Arcane deploy step and `CACHEBUST` build arg to prevent stale Docker cache layers.
- Refactor: dead code removed (`nullableTime`, `envList`, `extractStatusFromLine`), `NullTimePtr` exported from `store` package, schedule lookups in `DeleteTrigger`/`RunTriggerNow` optimized from linear search to direct SQL query, and async webhook background calls given proper timeouts.

### Removed

- File-pattern auto-review logic (`matchesCodePaths`/`matchesCodePath`) removed from webhook handler, simplifying the PR review decision tree.

## 2026-06-15

### Added

- Multi-team support: `teams`, `users`, and `api_tokens` database tables with `team_id` columns on tasks and schedules for team-scoped resource isolation.
- Token-based authentication system supporting admin bypass (`MCP_AUTH_TOKEN`), SHA-256 hashed token lookup in the database, and automatic `team_id` injection into request contexts.
- Token management MCP tools (`chetter_create_token`, `chetter_list_tokens`, `chetter_delete_token`), REST API at `/api/v1/tokens`, and `chetterctl` CLI for creating, listing, and deleting tokens. Non-admin tokens see only resources scoped to their team.
- Schedule `chetter-nightly-website-presentation-update` for automated website and presentation content updates (runs daily at 05:00 UTC).
- `chetterctl` binary added to the default `make build` target.
- Trigger system: `trigger_type` (cron/pr_review) and `trigger_config` (JSON) columns on `chetter_schedules` replacing the purely-cron schedule model. Migration 004 adds columns with zero-downtime ALTER.
- Trigger CRUD MCP tools: `chetter_create_trigger`, `chetter_update_trigger`, `chetter_list_triggers`, `chetter_delete_trigger`, `chetter_run_trigger`. Type-specific validation (cron requires `cron_expr`, pr_review requires `repo` and `agent`).
- PR review dispatch via DB triggers: GitHub webhook queries `pr_review`-type triggers per repository and dispatches one review task per matching trigger, replacing hardcoded reviewer configuration.
- `team_id` column on `chetter_schedule_runs` for team-scoped run tracking (migration 005).
- Team/user CRUD MCP tools: `chetter_create_team`, `chetter_list_teams`, `chetter_delete_team` (cascades tokens/users), `chetter_list_users` (optionally filtered by team_name).
- Team-scoped MCP tool `chetter_list_schedule_runs` with optional `schedule_name` filter and team isolation checks.
- New documentation: `AGENTS.md` (repo guidance for LLM agents), `MANUAL.md` (operation manual with env reference and MCP tools guide), `SCHEDULES.md` (schedule lifecycle and YAML reference), `REVIEWS.md` (PR review architecture), `TRIGGERS_PROPOSAL.md` (trigger design proposal).

### Changed

- Replaced NATS embedded server with a ConnectRPC-based task queue backed by the database, removing the NATS dependency (NATS SDK, embedded server, NATS bus, NATS-specific config, related test fixtures and smoke tests). Runners now communicate with the server via ConnectRPC for task assignment and heartbeats.
- Runner agent execution refactored into a `harness.Harness` interface, decoupling agent backends from runner execution modes (local/Docker/Kata) for modular support of future agent runtimes.
- Dropped unused `listen_subject` and `result_subject` columns from `chetter_runners` (migration 002).
- `.env.example`, `Makefile`, `compose.yaml`, and runner configuration files updated following the NATS removal and ConnectRPC migration.
- Reaper and lease timings tightened: reaper interval 5m → 30s, grace period 5m → 120s, health staleness threshold 600s → 120s, task lease 120s → 60s. Reduces zombie task recovery from ~12min to ~90s.
- Schedule management migrated from cron-only `chetter_schedule_*` MCP tools to a generalized trigger system with `chetter_*trigger_*` tools. Cron engine now loads only `trigger_type='cron'` schedules.
- Website and presentation slides updated to reflect ConnectRPC architecture, token management, trigger system, and schema changes.

### Removed

- `chetter_schedule_task`, `chetter_list_schedules`, `chetter_delete_schedule`, `chetter_update_schedule`, `chetter_run_schedule` MCP tools removed (replaced by trigger tools).
- `GITHUB_REVIEW_ALLOWED_REPOS` environment variable and hardcoded `ReviewerAgent`/`ReviewerProviderID`/`ReviewerModelID`/`ReviewerTimeoutSec` config fields removed; repo allowlisting and reviewer configuration is now per-trigger via `trigger_config`.

### Fixed

- Backfill `NULL` trigger_config in existing schedules after ALTER TABLE ADD COLUMN, preventing startup crash when sqlc's `json.RawMessage` scans a `NULL` value.
- Runner now resolves the model from the agent's `.opencode/agent/<agent>.md` config when `provider_id`/`model_id` are not specified in schedule or task requests, instead of falling back to hardcoded defaults.
- Schedule YAML `agent_image` references corrected from `your-org` to `flatout-works`.
- Webhook reviewer configuration (`ReviewerAgent`, `ReviewerProviderID`, `ReviewerModelID`, `ReviewerTimeoutSec`) now actually flows from `HandlerConfig` to the review task submitter instead of being hardcoded.
- Database connection pool sets `SetConnMaxIdleTime(5m)` to recycle idle connections before TiDB's server-side `wait_timeout` kills them, eliminating noisy `broken pipe` / `closing bad idle connection` log spam.

## 2026-06-14

### Added

- Nightly vulnerability scan schedule (`chetter-nightly-vulnerability-scan`) scanning Go dependencies and Docker images.
- Registry HTTP API V2 lookup for `CHETTER_RUNNER_IMAGE_DIGEST` resolution in runner images without Docker CLI (supports Docker Hub, GHCR, and other V2 registries).
- `CHETTER_RUNNER_IMAGE_DIGEST` environment variable exposed in compose files for deployments that pin the image digest explicitly.
- `schedules-examples/` directory for example schedule templates; `schedules/` now contains only active production schedules.

### Changed

- `CHETTER_MODEL_ID` now resolves using the runner's promptModel fallback chain instead of raw `provider_id/model_id` fields, so it is never empty even when schedules omit those fields.
- Example schedules moved from `schedules/` to `schedules-examples/` (code-quality-audit-daily, nightly-dependency-upgrade, nightly-issue-fixer, nightly-vulnerability-scan, weekday-doc-review).
- Schedule cron times adjusted: changelog update at :04, docs update at :03.
- Runner heartbeat interval reduced from 30s to 5s; runner presence timeout reduced from 120s to 60s.
- Runner IDs now generated as random UUIDs instead of HOSTNAME-based identifiers.
- Health endpoint reports only live (non-stale) runners instead of including stale runners.

### Fixed

- Runner event line max increased from 4 MiB to 64 MiB to prevent silent event drops when OpenCode SSE payloads exceed the previous limit.

## 2026-06-12

### Added

- Initial open source release of Chetter (formerly Devfleet): self-hosted MCP server for running autonomous AI development agents on a fleet of containerized runners. Includes server, runner, Dockerfiles, schedule templates, bundled skills, and documentation.
- Signature footer on PRs and reviews that identifies the agent name, model ID, runner image, and image digest (`CHETTER_AGENT_NAME`, `CHETTER_MODEL_ID`, `CHETTER_RUNNER_IMAGE`, `CHETTER_RUNNER_IMAGE_DIGEST`).
- Image build and push script (`deploy/build-and-push.sh`) for webhook-triggered runner image builds.
- Static website (`website/`) deployed to GitHub Pages via `.github/workflows/website.yml`.
- Client setup documentation and opencode skill for interacting with the Chetter MCP server.
- Root `compose.yaml` with build directives for Arcane-compatible image builds of all Chetter services.
- Runner auto-resolves `CHETTER_RUNNER_IMAGE_DIGEST` from Docker inspect for PR signature footers.

### Changed

- Project renamed from Devfleet to Chetter across all source code, Dockerfiles, compose files, configurations, schedules, documentation, and assets.
- Docker Compose quick start simplified; environment variables moved to `.env.example`.
- Schedule YAML examples made generic and project-agnostic.
- CI migrated from Wowbagger webhook triggers to Arcane API for building, pushing, and redeploying images.
- `deploy/compose.yaml` now supports local image builds via `compose build` with a configurable `BASE_IMAGE` build arg for the runner.
- Schedule management workflow changed: schedules are now created and updated individually via `chetter_schedule_task` and `chetter_update_schedule` instead of bulk syncing from a YAML directory.
- Schedule templates renamed with `chetter-` prefix for consistency (`chetter-nightly-changelog-update`, `chetter-nightly-docs-update`).

### Removed

- `chetter_sync_schedules` MCP tool removed; schedules are managed individually instead of bulk-synced from a directory.
- Bundled project-specific skills (flatout-backend, protobuf, openapi, sqlc, go-mcp-server-generator) and templates (go-huma-gin) removed from the runner image; mount custom skills at runtime instead.
- `docs/TEMPLATES.md` removed.
- `deploy/rebuild-on-wowbagger.sh` removed (superseded by Arcane CI).

### Fixed

- Runner image references corrected across config, Dockerfile, compose, and schedule files.
- Local MySQL service extracted into a separate `deploy/compose.local.yaml` override so the default compose stack runs without a database dependency.
- Runner `Dockerfile.chetter` declares `BASE_IMAGE` build arg globally so it is visible in multi-stage `FROM`.
- LICENSE copyright holder corrected.

[0.1.0]: https://github.com/flatout-works/chetter/releases/tag/v0.1.0
