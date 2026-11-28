# Story 01-01 — A Coding Flow event reaches the phone

## User value

A Coding Flow user sets `notify.command` to `flow-ntfy send` and their phone
shows "story landed" or "needs you" with nothing else running. This is the
walking skeleton: argv → config → Event → policy → ntfy HTTPS → exit code.

## Requirements

- `flow-ntfy send` reads one JSON event on stdin, as Coding Flow 26-10 sends it:
  `event`, `project`, `epic`, `story`, `summary` (≤ 200 chars), `report`,
  `next`, `time`. Unknown fields are ignored.
- Config from `~/.config/flow-ntfy/config.json` (`$XDG_CONFIG_HOME` honoured):
  `ntfy.url`, `ntfy.topic`, `ntfy.tokenFile`, `events`. `FLOW_NTFY_URL`,
  `FLOW_NTFY_TOPIC`, `FLOW_NTFY_TOKEN` override it. `~` is expanded.
- Publishes with a POST to `<url>/<topic>`, headers `Title` (project, then
  story when present), `Priority` (`high` for `needs-you` and `blocked`,
  `default` otherwise), `Tags`, and `Authorization: Bearer <token>` when a
  token is set. Body: one line, event label and summary.
- A message never carries `report` paths, `next` commands beyond 200 chars, or
  any field not listed above.
- `flow-ntfy test` publishes "flow-ntfy test" with the same config.
- Every failure (bad JSON, no config, network, HTTP ≥ 400) exits 0 from `send`
  and appends one line to `$XDG_STATE_HOME/flow-ntfy/flow-ntfy.log`; `test`
  exits 1 with the reason on stderr (it is run by a person).
- Request timeout 10 s.

## Acceptance criteria

- [ ] Given a config pointing at a test server, when `send` reads a `story.landed` event, then the server receives one POST on `/agents` with `Title: <project> · <story>` and the summary in the body, and the exit code is 0.
- [ ] Given a token file, when `send` publishes, then the request carries `Authorization: Bearer <token>`; given none, then no `Authorization` header is sent.
- [ ] Given `FLOW_NTFY_URL` and `FLOW_NTFY_TOPIC` set and no config file, when `send` runs, then it publishes to that URL and topic.
- [ ] Given an event whose kind is not in `events`, when `send` reads it, then nothing is published and the exit code is 0.
- [ ] Given a server answering 500, or malformed JSON on stdin, when `send` runs, then the exit code is 0 and the log gains one line naming the cause.
- [ ] Given an unreachable server, when `test` runs, then it exits 1 and stderr names the URL.
- [ ] Given a `needs-you` event with a 500-character summary, when `send` publishes, then the priority is `high` and the body is at most 200 characters of summary.

## Edge cases

- The token file is group- or world-readable: publish anyway, log a warning (`doctor` will flag it in story 06).
- The token never appears in the log or on stderr.
- An empty stdin is a malformed event.

## Out of scope

Hooks, watch, quiet hours, install, doctor.
