# Plan — Story 01-04

## Implementation Context

- Likely files: `internal/source/hc`, `internal/watch` (source list), `internal/source/claude` (skip marker), `testdata/hc/`.
- Search anchors: the herdr source of story 03, `watch` settle timers.
- Execution mode: STANDARD. Scout pre-step: no.
- Avoid: parsing `hc` human output; only `--json`.
- Validation focus: child process lifecycle (restart, kill on stop).

## Technical notes

- The `hc` server does not start under WSL without a systemd user session (`Permission denied`, seen 2026-11-28): record fixtures on native Linux.
- Fake `hc` in tests: a shell script in `t.TempDir()` prepended to `PATH`, `cat`-ing the fixture.

## Decisions

- Subprocess, not a socket client: `hc events` is the documented interface; its socket is not.

## Test plan

Fake `hc` script; fake clock; reuse story 03's watch harness.

## Acceptance Traceability

| Criterion | Test |
|---|---|
| blocked → high | `hc_test.go::TestHcBlockedPublishesNeedsYou` |
| error → high | `hc_test.go::TestHcErrorPublishes` |
| flicker dropped | `hc_test.go::TestHcDoneFlickerIsDropped` |
| missing hc tolerated | `watch_test.go::TestWatchKeepsOtherSourcesWithoutHc` |
| restart | `hc_test.go::TestHcChildIsRestarted` |
| hook skip | `hook_test.go::TestClaudeSkippedInsideWatchedHc` |

## Commands

```bash
go vet ./...
go test ./...
```
