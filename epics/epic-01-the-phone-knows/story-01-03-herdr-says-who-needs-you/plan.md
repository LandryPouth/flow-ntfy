# Plan — Story 01-03

## Implementation Context

- Likely files: `internal/source/herdr` (socket client, subscribe, event → Event), `internal/watch` (runs the configured sources, settle timers, signal handling), `testdata/herdr/`.
- Search anchors: `policy.Apply`, the state file of story 02.
- Execution mode: STANDARD. Scout pre-step: no.
- Avoid: calling any herdr method other than `events.subscribe`; reading pane contents.
- Validation focus: settle and reconnect timing, with a fake clock.

## Technical notes

- Check the framing on the real socket first (one JSON object per line is assumed; confirm with `herdr api schema` and a manual `socat` session, record a transcript in `testdata/herdr/session.jsonl`).
- The settle timer belongs to `internal/watch`, shared with story 04.
- Fake socket in tests: `net.Listen("unix", t.TempDir()+"/herdr.sock")`.

## Decisions

- Long-running process only for `watch`; everything else stays one-shot.

## Test plan

Fake Unix socket replaying the recorded session; injectable clock.

## Acceptance Traceability

| Criterion | Test |
|---|---|
| blocked → high | `herdr_test.go::TestHerdrBlockedPublishesNeedsYou` |
| flicker dropped | `herdr_test.go::TestHerdrDoneFlickerIsDropped` |
| settled done | `herdr_test.go::TestHerdrSettledDonePublishes` |
| reconnect | `herdr_test.go::TestHerdrReconnectsAndResubscribes` |
| schema fixture | `herdr_test.go::TestHerdrSubscribeMatchesSchema` |
| SIGTERM | `watch_test.go::TestWatchStopsOnSigterm` |

## Commands

```bash
go vet ./...
go test ./...
```
