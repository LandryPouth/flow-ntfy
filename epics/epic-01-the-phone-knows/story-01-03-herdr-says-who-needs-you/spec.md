# Story 01-03 — herdr says who needs you

## User value

A herdr user runs `flow-ntfy watch` once (as a service) and every agent in any
pane notifies "needs you" when it blocks and "done" when it is done, with no
hook to install per agent.

## Requirements

- `flow-ntfy watch` with `"watch": ["herdr"]` connects to
  `~/.config/herdr/herdr.sock` (or `HERDR_SOCKET` when set), sends
  `events.subscribe` for `pane.agent_status_changed`, and reads events until
  stopped.
- Transitions: → `blocked` = `needs-you` (high); → `done` = `done`, only if
  still `done` after `settleSeconds` (default 20); anything else is ignored.
  Key `herdr:<workspace_id>:<pane_id>`; cooldown as in story 02.
- Title = the workspace label (or `title` of the event); agent = `agent`.
- The herdr API schema is saved as `testdata/herdr/schema.json` (from
  `herdr api schema --output`); a test fails if the subscribe request or the
  event fields no longer match it.
- When the socket is missing or closes: reconnect with backoff (1 s doubling to
  60 s), one log line per attempt series, never a crash loop.
- SIGINT/SIGTERM: exit 0 within 1 s.

## Acceptance criteria

- [ ] Given a fake herdr socket replaying a `working → blocked` event, when `watch` runs, then one `high` message is published naming the agent and workspace.
- [ ] Given `working → done` followed 5 s later by `done → working`, when `watch` runs with `settleSeconds: 20`, then nothing is published.
- [ ] Given `working → done` that stays done for the settle delay, when it elapses, then one `done` message is published.
- [ ] Given the socket closes, when it comes back 3 s later, then `watch` resubscribes and publishes the next event.
- [ ] Given the saved schema fixture, when the subscribe request is built, then it validates against it.
- [ ] Given SIGTERM, when `watch` runs, then it exits 0 within 1 s.

## Edge cases

- Two panes block at once: two messages, different keys.
- An event for a pane already blocked: no repeat inside the cooldown.

## Out of scope

`hc` (story 04), quiet hours (story 05), the systemd unit (story 06).
