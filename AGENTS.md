# SoundTouch Bridge Agent Notes

## Agent GitHub Identity

- Resolve the target host/owner/repository and intended actor from trusted task
  or local environment instructions before authenticated GitHub work.
- If an app is explicitly configured for that repository, use its trusted helper
  for authenticated reads, authorized API writes, and Git clone/fetch/push.
  Verify the expected app actor before writes. Public repositories follow the
  same rule when included in the configured scope.
- If no app is configured for that repository, use the environment's existing
  authorized GitHub/Git account and verify the actor before writes. Contributors
  on other computers do not need to install a particular app or helper.
- A configured helper that is missing, broken, expired, or lacks permission is
  a blocker, not an absent configuration. Never silently fall back to personal
  credentials, broaden permissions, or change global gh/Git authentication.
- The gh and Git network examples in this repository describe operations, not
  credential selection. In app mode, route them through the helper's documented
  interface (a local setup may identify it with `CM_GH_APP_HELPER`); do not use
  plain authenticated pull/push, implicit PR pushes, or SSH as a bypass. An
  app-authenticated fetch followed by local `git merge --ff-only FETCH_HEAD`
  can update a clean base branch.
- Keep keys/tokens out of output, repository files, saved remotes, and build/test
  processes. Reconcile uncertain writes by readback rather than blind retries.
  For new app-authored commits, use the verified bot's name and matching noreply
  email through per-command or checkout-local settings; never rewrite authorship.
- Author identity is separate from the review bot and human recipient. Keep the
  existing reviewer, issue-first workflow, checks, branch protections, and user
  approval boundaries. This policy grants no new mutation or merge authority and
  does not migrate independent CI/deployment credentials or human workflows.
- Narrow review-trigger exception: in configured-App mode, an explicitly
  user-authorized or trusted locally configured trigger helper may use a
  separately verified Codex-linked human account for the literal `@codex review`
  and its necessary identity check only. Never switch global accounts or treat
  App failure as permission for personal-account fallback.
- Commits, pushes, PR creation, ordinary comments, and review-result reads keep
  the normal selected identity. Without an App configuration, the existing
  authorized account may request review after actor verification; no special
  App or trigger helper is required for those contributors.
- Issue writes (create, comment, edit, state changes such as close/reopen) also
  route through the configured helper in App mode. When a helper does not expose
  a wrapped subcommand for a given operation (for example issue state change),
  use its sanctioned `api` passthrough with an explicit REST call; do not shell
  out to a plain `gh` for that step. If an issue was accidentally authored under
  a personal identity, do not transfer or edit authorship. With the maintainer's
  approval, recreate it through the helper first, then close the copy with a
  short note linking the successor. This is only for identity-fix recreation;
  the usual rule that tickets close after the related pull request is closed or
  merged still applies.
- Check for automatic/current-head review first. Missing manual-trigger
  authorization blocks only a needed manual request, not an already running
  or completed automatic review. If a request is needed but unavailable, report
  blocked and ask the maintainer; never broaden permissions or skip review.
- After a trigger, verify acknowledgement rather than assuming delivery starts
  review. For an explicitly requested identity experiment, observe the App for
  five minutes before one authorized human trigger on the unchanged head.
  Re-read first: reviewer eyes, correlated findings, a running or completed
  head-matched summary, or a matching review all acknowledge a run.
- Before declaring the implementation ready for handoff, require a fresh
  no-findings current-head round on both paginated surfaces and the reviewer's
  correlated thumbs-up, using `docs/agent-pr-review-loop.md`. This is not the
  GitHub Draft/Ready state: make reviewable PRs Ready so review can start.
  Missing or ambiguous approval stays blocked for maintainer verification.
  Required checks and formal GitHub approval remain separate; no silent
  timeout waiver, duplicate active request, automatic write retry, or merge.

## Project Summary

SoundTouch Bridge is a local-only Homey Pro app for Bose SoundTouch speakers. It lets
Homey act as the always-on bridge between physical SoundTouch preset button
presses and user-managed internet radio streams.

The app does not try to replace the Bose cloud. It listens for local SoundTouch
events, syncs native preset labels for display, and starts playback through the
speaker's UPnP AVTransport endpoint.

## Documentation Hygiene
- `docs/agent-pr-review-loop.md` is the operational reference for the automated PR review loop. Keep it current when observed reviewer behavior changes.

- Keep `README.md`, `Overview.md`, and `AGENTS.md` up to date whenever behavior,
  architecture, user workflow, publishing workflow, or development process
  changes.
- `README.md` should describe the current user-facing app behavior, developer
  test flow, and Homey publishing flow. Do not leave outdated prototype/version
  language in README after features ship.
- `Overview.md` should remain a compact product/architecture summary aligned
  with the current implementation.
- `AGENTS.md` should remain the authoritative local workflow guide for agents,
  including SDLC, compatibility constraints, important files, and recurring
  project decisions.
- Use GitHub Issues as the backlog and follow-up system. Do not create a
  separate local backlog file.

## SDLC / GitHub Workflow

- GitHub Issues are the source of truth for active work, optional improvements,
  product decisions, completed work, and historical backlog records.
- Work ticket-first. Do not make implementation changes unless there is a
  GitHub issue or another explicit ticket that defines the work.
- Do not make direct implementation changes on the default branch. Work on one
  branch per issue unless the user explicitly requests otherwise.
- Before starting a new issue branch, sync from the latest default branch when
  the worktree is clean: `git switch main`, `git fetch origin`, and
  `git pull --ff-only`. This repository uses `main` as its default branch.
- Agent-created branches should use `codex/<issue-number>-short-description`,
  for example `codex/13-random-radio-presets`, unless another prefix is
  requested.
- Keep each branch and pull request focused on one issue where practical. If new
  work appears while implementing, file or request a follow-up ticket instead of
  expanding the branch silently.
- When one issue depends on, references, or is fixed together with another
  issue, use the GitHub issue number such as `#20` in issue comments, commit
  messages, and PR descriptions.
- When committing work for a specific issue, include the full GitHub issue
  reference in the commit message, such as
  `codingmammoth/SoundTouchBridge#12`, so local commits remain traceable before
  and after push.
- When work is ready for review, push the issue branch and open a pull request
  against `main`. Draft PRs are appropriate only while work is not yet
  reviewable or required user/manual Homey speaker testing is still pending;
  as soon as the PR is reviewable and verification evidence is in place, set it
  from Draft to Ready for review (for example with `gh pr ready`) without
  waiting for an explicit user prompt.
- Immediately after creating a PR, verify the base branch with
  `gh pr view <number> --json baseRefName,headRefName`. If `baseRefName` is not
  `main`, stop and fix the PR base before continuing.
- PR descriptions should reference the issue, summarize behavior/docs changes,
  and include verification notes.
- Test every pull request before merge. Prefer automated checks such as
  `npm test` and `npx homey app validate`; add manual Homey/speaker testing
  notes when hardware behavior cannot be fully automated.
- Do not consider work complete until the pull request has test evidence and is
  ready for review.
- When work is done for a specific issue, add a short completion comment on that
  issue with what changed, why/how it changed, verification performed, and a
  link to the relevant commit hash or PR.
- Close tickets only after the related pull request is closed or merged and
  relevant verification has completed. If a PR is abandoned, leave the ticket
  open or update it with the remaining work.
- Stacked PRs are exceptional. Only target a branch other than `main` when the
  user explicitly agrees to stack the work, document the dependency in the PR
  body, and retarget/rebase it to `main` before merge if the parent branch has
  already merged.

## Architecture

- Homey SDK: SDK v3, CommonJS modules.
- Runtime target: older local Homey Pro compatibility matters. The manifest
  intentionally omits `runtime: "nodejs"`.
- Discovery: Homey mDNS-SD discovery strategy for `_soundtouch._tcp`.
- SoundTouch Web API: port `8090`.
- SoundTouch WebSocket: `ws://<speaker-ip>:8080`, subprotocol `gabbo`.
- UPnP AVTransport: port `8091`, path `/AVTransport/Control`.
- Radio directory: public Radio Browser API, no API key.

## Important Files

- `app.js`: app-level API helpers for settings UI, Radio Browser search, and
  preset save/update.
- `api.js`: Homey Web API route exports for app settings.
- `settings/index.html`: custom App Settings UI for managing radio presets.
- `lib/radio-browser-client.js`: Radio Browser search, filtering, stream
  probing, and click counting.
- `lib/soundtouch-client.js`: SoundTouch HTTP API, UPnP playback, XML helpers,
  preset-event parsing, and stream URL validation.
- `drivers/soundtouch/driver.js`: discovery, pairing, SoundTouch 10 icon
  assignment, Flow action/trigger registration.
- `drivers/soundtouch/device.js`: device lifecycle, capabilities, WebSocket
  handling, active preset state, playback controls, settings sync.
- `drivers/soundtouch/driver.settings.compose.json`: read-only device settings
  overview and diagnostics.
- `.homeycompose/capabilities/preset_*.json`: preset dashboard button
  capabilities. These are getable booleans so Homey can show the active preset.

## UX Model

- App Settings are the primary preset management surface.
- Device Settings are intentionally simple: read-only preset overview,
  connection settings, active preset, status, and diagnostics.
- Device Repair was removed. Do not reintroduce it for preset management unless
  there is a strong Homey-specific reason.
- The App Settings modal supports two paths:
  - search Radio Browser and select a compatible station
  - manually enter a preset name and direct stream URL

## Stream Rules

Only direct `http://` streams are supported. HTTPS, HLS, web players, and
playlist URLs are rejected or filtered because older SoundTouch playback does
not handle them reliably through the tested UPnP path.

Keep `validateStreamUrl()` as the final guard for any user- or API-provided
stream URL.

Radio Browser search should continue to filter for:

- currently working stations
- non-HLS streams
- MP3/AAC/AAC+ codecs
- plain HTTP candidate URLs
- streams that pass a quick HTTP audio probe

## Active Preset State

The six preset capabilities are boolean button capabilities with `getable:
true`. `SoundTouchDevice.syncPresetCapabilitySelection()` keeps exactly one
preset selected when active and clears all others on stop, standby, or unknown
status.

Do not bring back the old `Playing: ...` label prefix. The selected button
state is the active indicator.

## Development Commands

```bash
npm install
npm test
npx homey app validate
npx homey app build
npx homey app run
npx homey app install
```

`npm test` is syntax-only and checks app runtime files plus the stream protocol
test helper.

To test stream protocol behavior against a real speaker:

```bash
npm run test:stream-protocol -- --host <speaker-ip> --yes
```

## Compatibility Notes

- Avoid optional chaining and nullish coalescing in app runtime files unless the
  Homey target is deliberately raised.
- Keep app code CommonJS.
- The `homey` package is a dev dependency only; do not bundle it as a runtime
  dependency.
- If editing compose files, run `npx homey app build` so generated `app.json`
  stays in sync.

## Legal/Branding Notes

The app should remain clearly unofficial and not affiliated with Bose. Prefer
compatibility wording such as "for Bose SoundTouch" where needed.
## Agent PR Review Loop

This loop applies to any coding agent working in this repository. Codex Code
Review and the scheduled Claude review run alongside the author's validation.

After pushing the branch and opening a reviewable pull request against its
intended base, request `@codex review` unless automatic Codex Code Review has
already started for the current head. Give Claude up to two hours on each
reviewable head. Review Claude's findings before handoff. If Claude has not
responded by the deadline, report that to Jelle for the merge decision. The
Codex handoff requirements and required GitHub checks still apply.

- Read `docs/agent-pr-review-loop.md` before your first review request on a PR. It documents the result shapes, GitHub surfaces, correlation and pagination steps needed to read reviewer output correctly.
- Verify each finding against the source before acting on it. If a finding does not hold, answer it with the evidence rather than implementing it.
- Address relevant findings in the same PR with normal follow-up commits. Do not force-push, rewrite, or overwrite branch history.
- If a finding is less relevant or belongs to a different topic than the originating ticket, file a follow-up issue instead and mention that decision in the PR.
- After each new push, request `@codex review` again unless automatic Codex review starts for that push. After resolving findings without code changes, request `@codex review` again on the unchanged head. Repeat until a round completes with no findings on either surface, or until an incomplete/abandoned review attempt is explicitly recorded.
- Never infer approval from silence, and never treat a `Didn't find any major issues` summary as proof a round was clean. A clean round is one signal, not proof; the authoring agent stays responsible for checking its own work.
