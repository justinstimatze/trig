# Changelog

## Unreleased

(none)

## [0.1.9] — 2026-12-16

- A Linear query that times out, or gets a 429 or a 5xx, is retried twice, 1 to 5 s apart, so one
  slow response no longer fails a ticket and turns a sweep red. Mutations still get one attempt,
  since a write Linear applied before its response timed out would apply twice.

## [0.1.8] — 2026-09-30

- `trig sweep --promote-dry-run`: the rollout-label pass writes as before; the Merged-ticket
  promotion only prints what it would move. For a workspace whose Linear releases complete before the
  tickets in them are done.

## [0.1.7] — 2026-09-30

- Fix: the workflow-state-by-name lookup declared `$teamID` as `String!`, but Linear's team id
  comparator expects `ID`, so every move to Dark/Canary/Done failed with a 400 and `trig sweep` exited
  6 on the first released ticket. The 0.1.6 note below says this surface was confirmed against the
  live schema; this query was not. Now declared `ID!`, checked by a live query.

## [0.1.6] — 2026-08-27

- `trig sweep` gains a second, independent responsibility: every Linear ticket at state "Merged"
  gets checked against the Linear Release API, and once its code has actually reached a completed
  release, gets moved to "Dark"/"Canary"/"Done" (if it carries a flag, from that flag's production
  rollout state) or straight to "Done" (if it carries none). This is the half of aipotluck.org's new
  5-state ticket lifecycle Linear's own git-merge automations can't own, since they can't
  conditionally branch per-issue on whether a ticket is flag-gated. Done requires every matched flag
  to be live, not any — deliberately stricter than the ticket-wide label's any-live-wins rule, so a
  ticket carrying a flag intentionally parked below 100% forever (CUR-92) never gets force-closed by
  an unrelated sibling flag going live. New Linear API surface: `issues(filter: {state:...})` for
  Merged-ticket discovery (paginated), `workflowStates(filter: {team:..., name:...})` to resolve a
  state name to an ID, `Issue.releases`/`Release.stage.type` for the release check, and `stateId` on
  the existing `issueUpdate` mutation for the actual write — all confirmed against Linear's own live
  GraphQL schema, not assumed.

## [0.1.5] — 2026-08-27

- Ticket-wide rollout label is now environment-qualified and 3-state:
  `posthog-VALUE:dark`/`:custom`/`:live` replaces the unqualified `posthog-live`/`posthog-dark`
  pair, which a real preview-only cron (discovered auditing a live Linear board) was writing onto
  16 tickets with no production rollout at all — indistinguishable on the board from an actual
  production sweep. Every run also removes the legacy pair, so a ticket it once mislabeled
  self-heals on its next real run. `trig sweep` additionally warns (`void_warning` in `--json`)
  when every checked ticket comes back dark in the tracked env — the signature of sweeping the
  wrong environment, which is exactly what the preview-only cron would have surfaced immediately
  had this existed already. Verified live: `trig sweep --env production --dry-run` against the
  same real registry that motivated this correctly flagged all 16 tickets as dark.

## [0.1.4] — 2026-08-21

- `trig reconcile REGISTRY-FILE [--json]`: diffs a JSON flag-key registry against live PostHog
  flags and reports every entry with no matching flag (distinguishing never-created from
  deleted). Read-only, never creates — a missing flag still needs a human to pick its rollout
  scope. New exit code `7` for "gap found." Verified end to end against aipotluck.org's own
  registry export, which caught a real live gap (a shipped flag key with no PostHog flag behind
  it).

## [0.1.3] — 2026-08-20

- Fixed a real (if unlikely) bug: error-message truncation in both HTTP clients sliced response
  bodies at a raw byte offset, which could split a multi-byte UTF-8 character in half if one
  landed on the 200-byte cutoff. `truncateUTF8` backs off to the nearest valid boundary instead.

## [0.1.2] — 2026-08-20

- `RenderConditions` shows release-condition property values in full instead of redacting
  non-`env` values to a count. Deliberate call: this project treats Linear access as implying
  PostHog access, so there's no narrower audience to hide a targeting identifier from.
- The per-property condition breakdown now writes to the attachment's `subtitle` instead of
  getting appended onto `title`. Verified live: Linear's Resources row renders both title and
  subtitle (truncated, hover for the full text), but a long condition list made title itself
  truncate unreadably; `metadata` alone is stored but never rendered anywhere in that row.
  Multi-line isn't possible here — tested it, both the row and the hover tooltip collapse
  embedded newlines to spaces.

## [0.1.1] — 2026-08-19 — first public release

- `cmd/trig`: `link`, `unlink`, `status`, `sweep`, `flags` subcommands, git-tag-derived version,
  `Makefile`.
- `internal/config`: personal-key loading, env var first, `~/.config/trig/config.json` fallback.
- `internal/posthog`: `GetFlagByKey`, `ListFlags`, `SetTags`, `Rollout()`, `RenderConditions`,
  `IsLiveIn`, typed `AuthError`/`NotFoundError`.
- `internal/linear`: issue/label/attachment read and write (`GetIssueByIdentifier`,
  `GetLabelByName`, `CreateLabel`, `AddLabel`, `RemoveLabel`, `CreateAttachment`,
  `UpdateAttachment`), typed `AuthError`/`NotFoundError`.
- `trig status`: `--env`, `--json`, `--dry-run`. Writes the `posthog-flag` and
  `posthog-live`/`posthog-dark` labels and a per-flag rollout-state attachment.
- `trig sweep`: same report as `status`, run against every ticket with a linked flag instead of
  one named on the command line. Per-ticket failures are logged and skipped; an unauthorized key
  aborts the whole run immediately.
- Distinct exit codes (2/3/4/5/6/1) via a shared `fail()` helper (`6` is sweep-only: partial
  failure, at least one ticket failed).
- CI (`.github/workflows/ci.yml`): vet, gofmt check, `go test -race`, build, `golangci-lint`
  (errcheck, govet, ineffassign, staticcheck, unused). Release (`release.yml` + `.goreleaser.yaml`)
  builds linux/darwin amd64/arm64 binaries on a `v*` tag push. Dependabot auto-merge and CodeQL
  scanning, matching this project's other Go CLIs.
