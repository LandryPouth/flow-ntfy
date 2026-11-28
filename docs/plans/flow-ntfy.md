# flow-ntfy — design

> One Go binary that turns agent and Coding Flow events into ntfy push messages, whatever the user runs their agents in

Written 2026-11-28, renamed from `herdr-ntfy` the same day: herdr is one source
among several, not a requirement. The user-facing description is the
[README](../../README.md), the setup guide [setup.md](../setup.md); the stories
are in [epic 01](../../epics/epic-01-the-phone-knows/index.md).

## Why it exists

- An agent that waits for a permission or has finished says so in its terminal
  only. Away from the screen, nobody sees it.
- herdr-mobile and similar apps notify only while they are open (local
  notifications; herdr-mobile closes its connection 90 s after the app is left).
- Coding Flow's `notify.command` (its story 26-10) calls a command with one
  event as JSON on stdin; it needs a receiver, and Coding Flow stays without
  dependencies or resident process, so the receiver lives apart.

## Shape

```
 sources                         core                         sink
 ───────                         ────                         ────
 send        (stdin, Coding Flow) ┐
 hook claude (stdin, CC hooks)    ├→ Event → policy → message → ntfy (HTTPS, token)
 watch herdr (Unix socket)        │   (filter, settle,
 watch hc    (`hc events --json`) ┘    cooldown, quiet,
                                       dedupe, redact)
```

- **Event** is the one internal type: `source`, `kind` (`needs-you`, `error`,
  `done`, `story.landed`, `epic.landed`, `run.end`, `paused`, `info`),
  `subject` (project / workspace / story), `agent`, `summary` (≤ 200 chars),
  `key` (dedupe: source-independent identity of the agent or story).
- **Sources** only translate their input into Events. One file each.
- **Policy** is one module shared by every source; it is where the rules live.
- **Sink** is ntfy only in v1, behind one small interface (`Publish(msg)`), so
  a later sink is one file, not a refactor.
- One-shot modes (`send`, `hook`) apply the policy statelessly except dedupe
  and cooldown, which read and write a small state file
  (`$XDG_STATE_HOME/flow-ntfy/state.json`, atomic replace, entries expire).

## Decisions (2026-11-28, with the maintainer)

| Decision | Why |
|---|---|
| Sources v1: Coding Flow `send`, Claude Code hooks, herdr watch, hc watch | user-stated; the hooks cover anyone without a multiplexer |
| Codex `notify` hook: later | user-stated: not in v1 |
| Sink: ntfy only, interface kept | user-stated; one service to test and document |
| Linux + macOS binaries (amd64, arm64); systemd unit only, launchd later | user-stated |
| Go standard library only, JSON config | user-stated; same stance as Coding Flow, nothing to audit |
| MIT, English docs | same as Coding Flow; open source |
| Exit 0 whenever a message cannot be sent; log and `doctor` instead | a notifier must never fail the agent or the run calling it |
| Never terminal output, code, diffs, env values in a message | messages can pass through ntfy.sh or a phone lock screen |
| Hook event skipped when it runs inside a multiplexer that `watch` follows | herdr and hc already see Claude; avoids two messages per event |
| `install` writes files only, never runs `sudo` | the tool must not change the system on its own |
| Never Funnel or any public exposure | ntfy is reached on the tailnet, or through ntfy.sh with an account |

## Verified facts

- herdr 0.9.5 (2026-11-28): socket `~/.config/herdr/herdr.sock` (mode 0600);
  requests `{id, method, params}`; `events.subscribe` takes
  `{"subscriptions": [...]}`; `pane.agent_status_changed` carries `pane_id`,
  `workspace_id`, `agent_status` (`idle | working | blocked | done | unknown`),
  `agent`, `title`. Exact schema: `herdr api schema --output <file>`.
- herdr-core `hc` 0.1.22 (2026-11-28): `hc events` follows changes, one JSON
  line each when piped (`--json` forces it), filters `--terminal`, `--label`;
  status values `idle | working | done | blocked | error` (from its skill doc).
- ntfy (docs.ntfy.sh, 2026-11-28): apt repository moved to `archive.ntfy.sh`;
  `auth-default-access: deny-all`; `ntfy user add`, `ntfy token add`; tokens
  `tk_…` sent as `Authorization: Bearer`.

## To verify in the stories that need them

- The exact JSON of one `hc events` line for a status change (story 04 records a
  fixture on a machine where the `hc` server runs: it does not start under WSL
  without a systemd user session).
- The Claude Code hook payload fields for `Notification` and `Stop` (story 02
  records a real payload as its fixture).
- Which environment variable marks a process running inside an `hc` terminal
  (`HERDR_ENV=1` marks herdr panes), for the hook skip.

## Order with Coding Flow

- flow-ntfy stories 01–03 can ship before Coding Flow 26-10: the hooks and
  `watch` already cover interactive work.
- Once Coding Flow 26-10 lands, `notify.command = ["flow-ntfy", "send"]`
  routes the autonomous run's events too.

## Risks

- herdr or `hc` change their event format: schema fixtures in tests, and a
  version check in `doctor`.
- A notifier that is down is silent: `doctor`, `test` and the log are the only
  guards; acceptable for a convenience channel.
