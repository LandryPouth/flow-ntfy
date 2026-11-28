# Story 01-05 — Quiet hours

During `quiet` hours (local time, `"22:00-08:00"`, may cross midnight), only
`needs-you` publishes; every other kind is dropped (not queued). Applies to
every source, in `internal/policy`. An invalid `quiet` value is ignored with one
log line (`doctor` reports it in story 06).

## Acceptance criteria

- [ ] Given `quiet: "22:00-08:00"` and a fake clock at 23:30, when a `done` event arrives, then nothing is published.
- [ ] Given the same clock, when a `needs-you` event arrives, then it is published.
- [ ] Given a fake clock at 08:00, when a `done` event arrives, then it is published.
- [ ] Given `quiet: "nonsense"`, when an event arrives, then it is published and the log names the bad value once.

## Commands

```bash
go vet ./...
go test ./...
```

## Result
