# Hexorx Paperclip fork

## Upstream base and review rules

`master` tracks upstream. Fork changes enter through feature branches and pull
requests to `hexorx`, with independent review and green CI on the exact reviewed
head. Never force-push or push directly to `master` or `hexorx`.

The current release base is upstream `v2026.1221.0`
(`f5ed6c430eaae358e0312eaaebfc5c9ea036c9d7`). Upstream upgrades must preserve
that release in `hexorx` ancestry: merge the selected upstream release into the
feature branch with a normal merge commit. The upgrade PR must land as a normal
merge commit too; do not squash or rebase it in a way that drops the release
ancestor. Audit the resulting tree against the release and the carried patch
inventory below.

## Fork patch disposition for v2026.1221.0

- **Pause authorization — kept/adapted.** Pause uses the same
  `agent_config:update` authorization as resume and preserves tenant checks and
  actor/audit attribution. Covered by `agent-cross-tenant-authz-routes.test.ts`.
- **Security backports — re-verified and retained where needed.** Stored grant
  restrictions fail closed, including malformed entries; native MCP ownership
  and profile provenance are validated; malformed JSON errors are constant;
  heartbeat run IDs are validated before lookup; cloud credential/assertion
  headers are redacted. Retain stricter fork validation and tests where behavior
  differs from upstream.
- **Taskless scheduler timer scope — kept/adapted.** A taskless timer can mutate
  only after a persisted scheduler wake receipt matches its run, company, and
  agent and carries timer/system provenance plus the `heartbeat_timer` reason.
  Agent-supplied timer labels are rejected. Every mutation attempt spends the
  atomic per-run cross-issue budget, including repeated writes to one target;
  no source issue is synthesized. Route-specific authority, low-trust
  boundaries, resolver policy, and checkout ownership still apply. Historical
  runs without a matching receipt are denied. Issue-scoped runs keep their
  existing behavior. The corresponding unit/Postgres tests cover this contract.
- **Bounded wake environment transport — dropped with evidence.** The target
  release removes `PAPERCLIP_WAKE_PAYLOAD_JSON` from the environment contract,
  rejects it in configuration, and strips inherited copies. Wake context now
  travels in the full prompt, so the fork's environment-size limiter is
  redundant and incompatible with the target.
- **Hermes cancellation/event-gap behavior (upstream PR #14523, closed and
  unmerged) — kept and adapted in this fork without waiting on upstream.** It
  covers cancellation readiness, bounded create/stop handling, SSE cursor
  tracking, event-gap failure, and terminal status reconciliation. No durable
  run-reservation endpoint is assumed; an ambiguous create remains explicitly
  unknown and needs operator reconciliation. See the gateway section in the
  Hermes adapter README.
- **Fork image/workflow/version handling — kept/adapted.** The fork image
  workflow validates its own source and version; the upstream PR workflow is
  gated off for this repository.
- **Scoped standing GitHub delegation — kept.** Runtime delegation is disabled
  unless explicitly enabled for named agents, while direct/personal grants and
  low-trust restrictions retain precedence.
- **Runner node:test CI coverage — kept.** The Hexorx image workflow explicitly
  runs runner contracts because the root Vitest suite does not discover them.
- **Photon resume handoff wakeup synchronization (upstream #26656, commit
  `c16e63e5cb82fa8265cf562175d6f10d2eb02fbb`) — backported, test-only.**
  Retries pending deliveries while waiting up to 10 seconds for the exact
  single expected wakeup. This accounts for the existing 2-second retry when
  endpoint-row authorization meets transient contention; the cardinality
  assertion is unchanged.
- **Photon linked-chat and DM wakeup synchronization (upstream #27035, commit
  `da359ec130b702d0b7582796181375e365c2c586`) — backported, test-only.**
  The shared link helper and DM continuation test retry pending deliveries
  while waiting for their expected principal and exactly two wakeups. Assertions
  and expected values remain unchanged; a permanently missing event still
  fails after 10 seconds.
- **Native Runner integration test build reuse — fork CI setup + test guard.**
  The dedicated `server-native-runner` job builds the release runner before
  Vitest. That lane marks the binary prebuilt, and `dot-runner.test.ts` verifies
  the expected artifact exists instead of unconditionally invoking a second
  Cargo build. Non-prebuilt local/test runs still build as before. No runtime
  code changed.

## Build and publication

`.hexorx-version` is the release identity (`2026.1221.0-hex.7` for this source).
Increment the `hex.N` suffix for a new image release and never reuse a published
version for different source. The workflow validates the exact source, runs the
Hermes suite and runner contracts, runs workspace checks, and builds the
upstream Dockerfile's `production` target for `linux/amd64` without publishing
on pull requests or ordinary pushes.

Publication is manual only: Josh must approve the dispatch, which names the
full reviewed 40-character source commit on `hexorx`. The workflow uses only the
repository `GITHUB_TOKEN`; do not add a personal token. It refuses existing
version or source tags and publishes immutable tags:

- `ghcr.io/hexorx/paperclip:<version>`
- `ghcr.io/hexorx/paperclip:sha-<full-commit>`

Record the resulting digest and deploy by digest, never by a mutable tag. Do not
publish `latest` or an upstream version tag. Publication must not change package
visibility. Keep the package private unless the owner explicitly approves
public visibility. Give deployment a read-only package credential through the
existing secret mechanism when needed.

The person dispatching must first confirm the selected commit is on `hexorx`,
with Josh's approval. For example, run
`gh api repos/hexorx/paperclip/compare/<sha>...hexorx --jq .status` and require
`ahead` or `identical`. The workflow validates only the full SHA format; it
does not verify that the commit belongs to `hexorx`. Leave the workflow's
validation unchanged unless a separate reviewed change is approved.

## Moving to a new upstream release

1. Fetch upstream tags and confirm the selected stable release and exact SHA.
2. Create a feature branch from `hexorx` and merge the new stable tag with a
   normal merge commit. Resolve conflicts and audit the resulting tree against
   that tag and this patch inventory.
3. If a clean release-base branch is needed, create it from the new tag and
   replay only fork patches absent upstream. Preserve the release ancestry in
   the integration history; the PR into `hexorx` must land as a normal merge
   commit. Never rewrite shared history.
4. Remove carried patches only after verifying equivalent upstream behavior.
   Update this patch inventory and `.hexorx-version` in the PR.
5. Repeat checks on the exact PR head. Record independent approval naming that
   head, then merge only when its CI is green.
6. Record the published digest and hand off rollout to the operator. Upstream
   releases may add migrations even when a particular fork patch does not.

## Rollout and rollback

Before a swap, the operator records the current image digest and configuration,
backs up the Paperclip database and persistent data, and confirms that the
restore path works. The owner must explicitly approve a control-plane restart.
After the swap, check application health and validate Hermes behavior, including
cancellation and event-gap handling.

Build with source and version arguments so health metadata and OCI labels carry
the exact revision. Before rollout, verify the immutable running image and the
candidate registry digest; source matching alone does not establish a running
image ID or registry digest. Verify that the exact previous image is available
before swapping and capture its image reference for rollback. Keep unconfirmed
remote work quarantined until reconciled.

On failure, stop new dispatch and restore the previous image digest and
configuration. When schema changes are involved, test the database/data restore
before rollout; an image-only rollback may be unsafe. The owner must approve any
operation that could discard data. Retain backups; do not delete them as part of
rollback. Rollback also restores the earlier security behavior. If authorization
differs after rollback, inspect the ownership state; do not clear ownership to
make the difference disappear.

## Migration and test notes

Live production is based on migration `0279`. The v2026.1221.0 journal adds the
full range `0280`–`0532`; do not describe only the final `0521`–`0532` subset.
Review migration compatibility against the live baseline and record the result
before release. Do not run migrations against a live database as part of a PR.

Run the Hermes gateway adapter suite and typecheck, pause authorization,
taskless timer scope, logger/query-string redaction, OAuth token purpose/binding
denial, migration checks, and the repository CI profile on the exact PR head.
Record unavailable infrastructure or resource-limited suites. The optional
Hermes shim contract needs a separate `hexorx/mindi` checkout and is skipped
when `HERMES_COMPAT_SOURCE` is unset; it does not contact a production endpoint.

The `Hexorx release image` verify job runs
`node --test packages/paperclip-runner/test/*.test.mjs` after its frozen-lockfile
dependency install. These contracts use Node's test runner and are not
discovered by the root Vitest suite; contract failures block the image job.

## Scoped standing GitHub delegation

Automated runs (no responsible user) can use a personal GitHub grant only when
both gates hold: the grant owner created a delegation to that agent through the
board-only `POST /tool-connections/:id/grants/:grantId/delegations` route, and
the agent ID is listed in `PAPERCLIP_GITHUB_STANDING_DELEGATION_AGENT_IDS`
(comma-separated). The variable is unset by default, which keeps the upstream
behavior: runtime callers never read delegations. Dedicated and personal grants
still win over a delegation, and low-trust runs still cannot export credentials.

There is no schema migration. Roll back by unsetting the variable and
restarting, or by revoking the delegation; either one alone disables the path.

Stored grants with unknown or malformed restrictions deny access. Review those
grants before release; correct intended restrictions through the normal
operator policy surface. Do not broaden grants to make a denied call pass. Null
and empty-object scopes preserve their previous broad behavior.

## Historical notes intentionally omitted

The old `hex.2` CI regression synchronization section described a test race that
is already addressed in the current tree. The old `hex.3` wake-environment
transport implementation is superseded by the upstream release and is recorded
as dropped above. Release-specific `hex.4` image references and rollback details
are stale; the current source/version, digest verification, and captured-image
rollback procedure above replaces them. The old security-backport commit list is
consolidated into the current patch disposition because those fixes are now
represented by the upstream release or retained fork behavior; the active
security and authorization safeguards remain in force. The old `hex.5` combined
branch narrative is historical and its current patch dispositions are listed
above.

The upstream `commitperclip` bot remains disabled in the fork settings. It needs
upstream bot credentials and dependency-graph configuration, and its
`pull_request_target` workflow reads the base workflow. Keep independent human
and agent review required; re-enable the bot only after a reviewed,
fork-compatible configuration is available.
