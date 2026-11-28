# Project Context

## Product Summary

flow-ntfy is a single Go binary that pushes "an agent needs you / is done"
to a phone through ntfy. It takes events from Coding Flow (`notify.command`),
Claude Code hooks, the herdr TUI and herdr-core (`hc`); a user wires only the
sources they use. It is a companion of Coding Flow, maintained apart because
Coding Flow has no runtime dependency and no resident process.

## Current State

- Implemented: nothing yet. Planned in epic 01 (7 stories).
- User docs written ahead of the code: `README.md`, `docs/setup.md`.
- Design and decisions: `docs/plans/flow-ntfy.md`.

## Target Direction

- One Event type, one policy module, one sink interface (ntfy in v1).
- Stays stable: Go standard library only; JSON config; exit 0 when a message
  cannot be sent; no secret or terminal content in a message.
- Expected to change: more sources (Codex hook), more sinks, launchd.

## Cross-cutting needs

- Security: token in its own 0600 file; never logged; HTTPS to ntfy; never a public exposure — `doctor` checks the mode.
- Data sensitivity: messages carry a project name, an agent name and a ≤ 200-char summary only — tests assert it.
- Logs: one line per failure or reconnect in `$XDG_STATE_HOME/flow-ntfy/flow-ntfy.log` — review only.
- Config and secrets: `~/.config/flow-ntfy/config.json`, env overrides `FLOW_NTFY_*` — tests.
- i18n: n/a (English messages, user text passed through).
- Accessibility: n/a (no UI).
- Performance: hooks return within 2 s — test.
- Reliability: `watch` reconnects with backoff, runs under systemd `Restart=on-failure` — tests.
- Packaging: `go install` and release binaries for linux/darwin amd64/arm64 with `SHA256SUMS` — story 07.
- Test layers: behavioural tests on the built binary against `httptest`, fake sockets and fake `hc` — `go test ./...`.
