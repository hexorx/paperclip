# Hexorx Paperclip fork

## Upstream base and review rules

This branch rebases the `hexorx` integration history onto upstream
`v2026.1221.0` (`f5ed6c430eaae358e0312eaaebfc5c9ea036c9d7`). The feature branch
is `feat/hex-774-paperclip-rebase-2026-1221`; `.hexorx-version` is
`2026.1221.0-hex.7`. `master` remains an upstream tracking branch. Fork changes
enter through a feature PR with independent approval and green CI on the exact
reviewed head. Never force-push or push directly to `master` or `hexorx`.

## Fork patch disposition for v2026.1221.0

- **Pause authorization — kept/adapted.** Pause uses the same
  `agent_config:update` authorization as resume and preserves tenant checks and
  actor/audit attribution. Covered by `agent-cross-tenant-authz-routes.test.ts`.
- **Security backports — re-verified and retained where needed.** Stored grant
  restrictions fail closed, including malformed entries; native MCP ownership
  and profile provenance are validated; malformed JSON errors are constant;
  heartbeat run IDs are validated before lookup; cloud credential/assertion
  headers are redacted. Current tree and focused tests are the evidence. The
  upstream ancestors are represented in the release base; retain the stricter
  fork validation and tests where behavior differs.
- **Taskless scheduler timer scope — kept/adapted.** A taskless timer can mutate
  only its run/company/agent-bound issue context. Cross-issue influence and
  resolution are bounded and covered by the corresponding unit/Postgres tests.
- **Bounded wake environment transport — dropped with evidence.** The target
  release removes `PAPERCLIP_WAKE_PAYLOAD_JSON` from the environment contract,
  rejects it in configuration, and strips inherited copies. Wake context now
  travels in the full prompt, so the fork's environment-size limiter is
  redundant and incompatible with the target.
- **Hermes cancellation/event-gap behavior (upstream PR #14523) — kept and
  adapted.** This closed, unmerged upstream work remains represented in the
  gateway adapter and host contract tests. It covers cancellation readiness,
  bounded create/stop handling, SSE cursor tracking, event-gap failure, and
  terminal status reconciliation. No durable run-reservation endpoint is
  assumed; an ambiguous create remains explicitly unknown and needs operator
  reconciliation. See the gateway section in the Hermes adapter README.
- **Fork image/workflow/version handling — kept/adapted.** The fork image
  workflow validates its own source and version; the upstream PR workflow is
  gated off for this repository. No image is published by this implementation
  branch.
- **Scoped standing GitHub delegation — kept.** Runtime delegation is disabled
  unless explicitly enabled for named agents, while direct/personal grants and
  low-trust restrictions retain precedence.
- **Runner node:test CI coverage — kept.** The Hexorx image workflow explicitly
  runs runner contracts because the root Vitest suite does not discover them.

## Migration and test notes

The upstream release includes migrations `0521` through `0532`. Their ordered
files and migration journal are part of the release base; this fork adds no
schema migration. Do not run them against a live database as part of this PR.
If a disposable schema fixture is available, validate there and record the
result on the issue.

Run the Hermes gateway adapter suite and typecheck, pause authorization,
taskless timer scope, wake transport contract, logger/query-string redaction,
OAuth token purpose/binding denial, migration checks, and the repository CI
profile on the exact PR head. Record any unavailable test infrastructure or
resource-limited suite explicitly. The optional Hermes shim contract needs a
separate `hexorx/mindi` checkout and is skipped when `HERMES_COMPAT_SOURCE` is
unset; it does not contact a production endpoint.

## Later image publication

Image publication and rollout are separate from this rebase PR. A later
operator handoff must record the reviewed source commit, CI result, immutable
image digest, current image/configuration, and rollback reference. Do not
publish a replacement version or deploy as part of this change.
