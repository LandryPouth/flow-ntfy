# Story 01-02 — Claude Code tells the phone

## User value

Someone who runs Claude Code in a plain terminal, with no herdr and no `hc`,
adds two hooks and gets "needs you" when Claude asks for a permission and
"done" when it finishes its turn.

## Requirements

- `flow-ntfy hook claude` reads one Claude Code hook payload on stdin. First
  task: record a real `Notification` and a real `Stop` payload as fixtures
  (`testdata/claude/`), and adapt the field names below to what they show.
- `Notification` → `needs-you`, summary = the hook's message; `Stop` →
  `done`. Subject = the base name of `cwd`. Agent = `claude`.
- Never reads `transcript_path`.
- Dedupe and cooldown across calls: a state file
  `$XDG_STATE_HOME/flow-ntfy/state.json` keyed by Event `key`
  (`claude:<session_id>`); the same key does not publish twice within
  `cooldownSeconds` (default 120), except a `needs-you` following a `done`.
  Atomic write (temp file + rename); entries older than one day are dropped.
- Skip: when `HERDR_ENV=1` and the config's `watch` contains `herdr`, publish
  nothing (watch already reports it). Same for `hc` once its marker is known
  (story 04); until then only herdr is skipped.
- Returns within 2 s whatever happens: the publish runs with a 2 s timeout for
  hooks; exit 0 always.

## Acceptance criteria

- [ ] Given the recorded `Notification` fixture, when `hook claude` reads it, then one message is published with priority `high`, the project name as title and the hook message as body.
- [ ] Given the recorded `Stop` fixture, when `hook claude` reads it, then one `done` message is published.
- [ ] Given two `Stop` payloads of the same session 10 s apart, when both are read, then only the first publishes.
- [ ] Given a `Stop` then a `Notification` of the same session within the cooldown, when both are read, then both publish.
- [ ] Given `HERDR_ENV=1` and `"watch": ["herdr"]`, when a payload is read, then nothing is published and the exit code is 0.
- [ ] Given a server that never answers, when `hook claude` runs, then it exits 0 within 3 s.
- [ ] Given a payload carrying `transcript_path`, when it is read, then that file is never opened (test: path to a file with mode 000).

## Edge cases

- Two hooks firing at once: the state file is written atomically; a lost
  update can at worst send one duplicate, never corrupt the file.
- An unknown hook event name is ignored (exit 0, no log noise beyond one line).

## Out of scope

Codex, other agents, installing the hooks for the user (the setup guide shows the JSON).
