# flow-ntfy

> Your phone buzzes when a coding agent needs you or is done: from Coding Flow,
> Claude Code, herdr or herdr-core, through your own ntfy server.

**Status: planned, not released yet.** This README describes the first version
as designed; the commands below do not exist until epic 01 ships.

## What it is

A single Go binary with no dependencies. It takes events from the tools you
already run your agents with and pushes one short line to
[ntfy](https://ntfy.sh), which delivers it to the ntfy app on your phone, even
when the app is closed.

| Source | You use it when | flow-ntfy runs as |
|---|---|---|
| [Coding Flow](https://github.com/LandryPouth/coding-flow) | you plan and prove stories with `ai-flow` | `flow-ntfy send`, called by `notify.command` |
| Claude Code | you run Claude Code in any terminal, with no multiplexer | `flow-ntfy hook claude`, called by Claude Code hooks |
| [herdr](https://herdr.dev) (TUI) | your agents run in herdr panes | `flow-ntfy watch`, a user service |
| herdr-core (`hc`) | your agents run in `hc` terminals | `flow-ntfy watch`, a user service |

Pick the sources that match your setup; none of them is required. A Coding Flow
user without herdr uses `send` and the Claude Code hooks; a herdr user without
Coding Flow uses `watch` only.

## What it is not

- **Not part of Coding Flow.** Coding Flow has no runtime dependency and no
  resident process; it only calls a command you choose. flow-ntfy is one such
  command, maintained apart.
- **Not a dashboard or a remote shell.** It sends one line per event and never
  answers an agent. To answer from your phone, use an SSH client or an app such
  as herdr-mobile.
- **Not a tunnel.** It never exposes anything: it only makes outgoing HTTPS
  calls to your ntfy server.

## What a notification says

The title is the project, workspace or story; the body is one line: who
(agent), what (needs you, done, error, story landed, run ended) and a summary of
at most 200 characters. It never contains terminal output, code, diffs,
environment values or paths beyond a project name.

| Event | Priority | Sent by |
|---|---|---|
| needs you (permission, question) | high, passes quiet hours | every source |
| error / blocked run | high | herdr, hc, Coding Flow |
| done | default, after a 20 s settle | herdr, hc, Claude Code |
| story landed, run ended, epic landed | default | Coding Flow |

## Install

Requires Linux or macOS (amd64 or arm64).

```bash
go install github.com/LandryPouth/flow-ntfy@latest
# or download a release binary and check it against SHA256SUMS
```

Then follow **[docs/setup.md](docs/setup.md)**: ntfy server, phone, config,
and one section per source. It takes about fifteen minutes.

## Commands

| Command | Does |
|---|---|
| `flow-ntfy send` | reads one Coding Flow event (JSON) on stdin, publishes it |
| `flow-ntfy hook claude` | reads one Claude Code hook payload on stdin, publishes it |
| `flow-ntfy watch` | follows herdr and/or hc agent states, publishes transitions |
| `flow-ntfy test` | publishes one neutral message, to check the chain end to end |
| `flow-ntfy doctor` | checks config, token, ntfy reachability and each source |
| `flow-ntfy install [--dry-run]` | writes the systemd user unit and an example config |

Every command exits 0 when the notification could not be sent: a notifier must
never fail the agent or the run that called it. Failures go to the log
(`$XDG_STATE_HOME/flow-ntfy/flow-ntfy.log`) and to `doctor`.

## License

MIT.
