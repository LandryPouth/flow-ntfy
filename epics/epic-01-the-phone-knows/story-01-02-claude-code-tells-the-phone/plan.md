# Plan — Story 01-02

## Implementation Context

- Likely files: `internal/source/claude` (payload → Event), `internal/policy` (dedupe and cooldown, state file), `main.go` (`hook` subcommand), `testdata/claude/*.json`.
- Search anchors: `policy.Apply`, the Event `key` field from story 01.
- Execution mode: STANDARD. Scout pre-step: no.
- Avoid: reading the transcript; blocking longer than the hook budget.
- Validation focus: the riskiest assumption of the epic — that the payload carries enough. If it does not, stop and report instead of guessing fields.

## Technical notes

- Record the fixtures by pointing a temporary hook at `tee` in a scratch project; strip `session_id` values to fixed ones.
- Cooldown state is shared with later `watch` sources: keep the key scheme `<source>:<identity>` and the file format small (`{"key": {"kind": "...", "at": "RFC3339"}}`).

## Decisions

- Skip under a watched multiplexer rather than dedupe across sources by guessing identities: herdr panes and Claude sessions have no shared id.

## Test plan

Binary tests with fixtures, a fake clock via `FLOW_NTFY_NOW` (test-only env, documented as such).

## Acceptance Traceability

| Criterion | Test |
|---|---|
| Notification → needs-you | `hook_test.go::TestClaudeNotificationIsNeedsYou` |
| Stop → done | `hook_test.go::TestClaudeStopIsDone` |
| cooldown | `hook_test.go::TestClaudeCooldownDropsRepeat` |
| needs-you after done passes | `hook_test.go::TestClaudeNeedsYouPassesCooldown` |
| skip under herdr | `hook_test.go::TestClaudeSkippedInsideWatchedHerdr` |
| 3 s bound | `hook_test.go::TestClaudeHookReturnsFast` |
| transcript untouched | `hook_test.go::TestClaudeNeverReadsTranscript` |

## Commands

```bash
go vet ./...
go test ./...
```
