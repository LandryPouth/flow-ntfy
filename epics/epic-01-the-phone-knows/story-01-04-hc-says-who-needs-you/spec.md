# Story 01-04 — hc says who needs you

## User value

Someone who runs agents in herdr-core (`hc`) instead of the herdr TUI gets the
same notifications from the same `watch` service.

## Requirements

- With `"hc"` in `watch`, `watch` runs `hc events --json` as a child process
  and reads one JSON line per change. First task: on a machine where the `hc`
  server runs, record a session with a terminal going `working → blocked →
  working → done` into `testdata/hc/events.jsonl`, and the environment of a
  process inside an `hc` terminal (to find its marker variable).
- Same mapping as story 03: `blocked` → `needs-you`, settled `done` → `done`,
  and `error` → `error` (high). Key `hc:<terminal id>`. Title = the terminal's
  name or label.
- When `hc` is not on the `PATH`, `watch` logs it once and keeps running its
  other sources; when the child exits, restart it with the same backoff.
- Both `"herdr"` and `"hc"` can be watched at once.
- Story 02's hook skip extends to the `hc` marker found above.

## Acceptance criteria

- [ ] Given a fake `hc` script on the `PATH` printing the recorded `blocked` line, when `watch` runs, then one `high` message is published.
- [ ] Given a recorded `error` line, when it is read, then an `error` message with priority `high` is published.
- [ ] Given a done that flips back within the settle delay, when it is read, then nothing is published.
- [ ] Given no `hc` on the `PATH` and `"watch": ["hc", "herdr"]`, when `watch` runs, then herdr events still publish and the log names `hc` as missing once.
- [ ] Given the fake `hc` exits, when 2 s pass, then it is started again.
- [ ] Given the `hc` marker set and `"watch": ["hc"]`, when `hook claude` runs, then nothing is published.

## Edge cases

- A line that is not JSON: skipped, one log line, the stream continues.
- Kill the `hc events` child on SIGTERM (process group).

## Out of scope

Driving `hc` (send, keys): flow-ntfy only listens.
