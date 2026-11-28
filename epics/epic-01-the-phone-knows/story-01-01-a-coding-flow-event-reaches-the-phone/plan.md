# Plan — Story 01-01

## Implementation Context

- Likely files: `go.mod` (`github.com/LandryPouth/flow-ntfy`, Go 1.26), `main.go` (argv dispatch only), `internal/config`, `internal/event` (the Event type and the Coding Flow translation), `internal/policy` (event filter, truncation, priority), `internal/ntfy` (the sink: `Publish(ctx, Message) error`), `internal/logfile`.
- Search anchors: none, new repository.
- Execution mode: STANDARD. Scout pre-step: no.
- Avoid: any third-party module; a CLI framework (use `flag` and a switch on `os.Args[1]`).
- Validation focus: exit codes, headers sent, nothing secret logged.

## Technical notes

- Tests run the real binary built once in `TestMain` (`go build -o $TMP/flow-ntfy`), against `httptest.NewServer`, with `HOME`, `XDG_CONFIG_HOME` and `XDG_STATE_HOME` pointed at `t.TempDir()`.
- The Message type (title, body, priority, tags) is what the sink receives; the policy builds it from an Event. Story 02 onwards adds sources, never touches the sink.

## Decisions

- Exit 0 on failure for `send` and later `hook`: a notifier must not fail the caller (design doc).
- JSON config, standard library only (maintainer, 2026-11-28).

## Test plan

Behavioural tests on the built binary; one unit test for truncation.

## Acceptance Traceability

| Criterion | Test |
|---|---|
| story.landed published | `cmd_test.go::TestSendPublishesStoryLanded` |
| bearer token | `cmd_test.go::TestSendSendsTokenOnlyWhenSet` |
| env overrides | `cmd_test.go::TestSendUsesEnvironment` |
| event filter | `cmd_test.go::TestSendSkipsFilteredEvent` |
| failures exit 0 | `cmd_test.go::TestSendFailuresExitZeroAndLog` |
| test exits 1 | `cmd_test.go::TestTestCommandFailsLoudly` |
| priority and truncation | `cmd_test.go::TestSendNeedsYouIsHighAndTruncated` |

## Commands

```bash
go vet ./...
go test ./...
```
