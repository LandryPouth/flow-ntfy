# Setting up flow-ntfy

> From nothing to a notification on your phone: ntfy server, phone, config, then one section per source you use

**Status: planned.** Commands marked *(flow-ntfy)* exist once epic 01 ships;
the ntfy, Tailscale, Claude Code and systemd steps work today.

Work through the sections in order. Steps 1 to 4 are needed once; then do only
the source sections that match how you run agents.

| You run agents… | Do |
|---|---|
| with Coding Flow | 5 |
| in Claude Code, any terminal | 6 |
| in herdr panes | 7 (herdr) |
| in herdr-core (`hc`) terminals | 7 (hc) |

Using herdr or `hc` **and** Claude Code? Prefer section 7 alone: herdr and `hc`
already see Claude's state. If you also wire the hooks, flow-ntfy skips the hook
event when it runs inside a watched multiplexer, so you are not notified twice.

## 1. Choose where ntfy runs

| Option | Privacy | Effort | When |
|---|---|---|---|
| **A. Self-hosted, on your tailnet** (recommended) | messages never leave your machines | 10 min, needs Tailscale | the machine running agents is always on |
| B. ntfy.sh with an account and a reserved topic | messages go through ntfy.sh | 3 min | no Tailscale, or a quick start |

Never use a public ntfy.sh topic without an account: anyone who guesses the
topic name can read your notifications.

### A. Self-hosted ntfy on your tailnet (Ubuntu or Debian)

```bash
# install ntfy from its apt repository (amd64; use arch=arm64 on ARM)
sudo mkdir -p /etc/apt/keyrings
sudo curl -L -o /etc/apt/keyrings/ntfy.gpg https://archive.ntfy.sh/apt/keyring.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/ntfy.gpg] https://archive.ntfy.sh/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/ntfy.list
sudo apt update && sudo apt install ntfy
```

Edit `/etc/ntfy/server.yml` so ntfy listens on localhost only and denies anyone
without an account (replace `<machine>.<tailnet>` with your MagicDNS name, shown
by `tailscale status`):

```yaml
base-url: "https://<machine>.<tailnet>.ts.net:8443"
listen-http: "127.0.0.1:2586"
behind-proxy: true
auth-file: "/var/lib/ntfy/user.db"
auth-default-access: "deny-all"
```

```bash
sudo systemctl enable --now ntfy
sudo ntfy user add --role=admin "$USER"     # asks for a password (used by the phone)
sudo ntfy token add "$USER"                 # prints tk_…: keep it for step 3

# publish ntfy on your tailnet only (HTTPS certificates must be enabled in the
# Tailscale admin console; `tailscale set --operator=$USER` once avoids sudo)
tailscale serve --bg --https=8443 http://127.0.0.1:2586
curl -s https://<machine>.<tailnet>.ts.net:8443/v1/health   # {"healthy":true}
```

`tailscale serve` survives reboots. Never use `tailscale funnel` here: it would
put ntfy on the Internet.

### B. ntfy.sh

Create an account on ntfy.sh, reserve a topic (for example `agents-<random>`)
in its web app, and create an access token under *Account → Access tokens*.
The server URL is `https://ntfy.sh`.

## 2. Phone

1. Install the ntfy app (Android: Google Play or F-Droid; iOS: App Store).
2. Option A: install Tailscale on the phone and join the same tailnet.
3. In the ntfy app: *Settings → Users*, add your server URL with the user and
   password from step 1; then subscribe to the topic `agents` on that server.
4. Android with a self-hosted server: open the subscription and turn on
   **instant delivery**, so messages arrive without Google's push service.
5. iOS with a self-hosted server: iOS only wakes the app through ntfy.sh's push
   relay; add `upstream-base-url: "https://ntfy.sh"` to `server.yml` and restart
   ntfy (only a message id goes through ntfy.sh, not the text).

## 3. Install and configure flow-ntfy *(flow-ntfy)*

```bash
go install github.com/LandryPouth/flow-ntfy@latest   # or a release binary
flow-ntfy install --dry-run                           # shows what it would write
flow-ntfy install                                     # example config + systemd user unit
```

Store the token in its own file, readable by you only:

```bash
umask 077
printf '%s\n' 'tk_…' > ~/.config/flow-ntfy/token
```

Edit `~/.config/flow-ntfy/config.json`:

```json
{
  "ntfy": {
    "url": "https://<machine>.<tailnet>.ts.net:8443",
    "topic": "agents",
    "tokenFile": "~/.config/flow-ntfy/token"
  },
  "watch": ["herdr"],
  "quiet": "22:00-08:00",
  "settleSeconds": 20,
  "cooldownSeconds": 120,
  "events": ["needs-you", "error", "done", "story.landed", "run.end"]
}
```

| Key | Meaning | Default |
|---|---|---|
| `ntfy.url`, `ntfy.topic` | your server and topic | required |
| `ntfy.tokenFile` | file holding the access token; never put the token in this file | required unless the server allows anonymous publishing |
| `watch` | what `flow-ntfy watch` follows: `"herdr"`, `"hc"`, both, or none | `[]` |
| `quiet` | local hours when only "needs you" is sent | none |
| `settleSeconds` | how long an agent must stay done before "done" is sent | `20` |
| `cooldownSeconds` | minimum gap between two messages for the same agent | `120` |
| `events` | which events are sent at all | all |

`FLOW_NTFY_URL`, `FLOW_NTFY_TOPIC` and `FLOW_NTFY_TOKEN` override the file,
for a CI job or a container.

## 4. Check the chain *(flow-ntfy)*

```bash
flow-ntfy doctor   # config, token file mode, ntfy reachable, auth accepted, each source
flow-ntfy test     # your phone shows "flow-ntfy test"
```

`doctor` says what is wrong and the command that fixes it. Nothing reaches the
phone? Check, in order: Tailscale is on on the phone, the subscription uses the
same server URL, `curl …/v1/health` answers.

## 5. Source: Coding Flow

Coding Flow (from the release with story 26-10) calls one command of your
choice for each event. In your user config `~/.config/coding-flow/config.json`
(a project config cannot set it):

```json
{ "notify": { "command": ["flow-ntfy", "send"] } }
```

```bash
ai-flow notify needs-you --summary "flow-ntfy setup check"   # phone shows it
```

Events sent: `needs-you`, `blocked`, `paused`, `run.end`, `epic.landed`,
`story.landed` (filter them with `events` above).

## 6. Source: Claude Code hooks

For Claude Code in any terminal, without herdr or `hc`. Add to
`~/.claude/settings.json` (merge with any `hooks` you already have):

```json
{
  "hooks": {
    "Notification": [
      { "hooks": [{ "type": "command", "command": "flow-ntfy hook claude" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "flow-ntfy hook claude" }] }
    ]
  }
}
```

`Notification` (Claude asks for a permission or waits for you) is sent as
"needs you"; `Stop` (Claude finished its turn) as "done". The hook returns at
once and never blocks Claude, even if ntfy is down. Restart Claude Code after
the change (hooks are read at startup).

## 7. Source: herdr or herdr-core (`hc`)

`flow-ntfy watch` follows agent states and sends `blocked` as "needs you",
`error` as "error", and `done` after the settle delay.

- **herdr (TUI):** needs herdr 0.9.5 or later; flow-ntfy talks to its socket
  (`~/.config/herdr/herdr.sock`). Set `"watch": ["herdr"]`.
- **herdr-core:** needs `hc` on the `PATH` and its server running
  (`hc server status`); flow-ntfy reads `hc events --json`. Set `"watch": ["hc"]`.

Run it as a user service so it starts with the machine and restarts after a
herdr or `hc` update:

```bash
systemctl --user enable --now flow-ntfy.service   # written by `flow-ntfy install`
sudo loginctl enable-linger "$USER"               # keep user services running when logged out
journalctl --user -u flow-ntfy -f                 # one line per message and reconnect
```

macOS: no service is written yet; run `flow-ntfy watch` in a terminal or your
multiplexer.

## Uninstall

```bash
systemctl --user disable --now flow-ntfy.service
flow-ntfy install --remove      # removes the unit; keeps your config and token
```

Then remove `notify.command` from Coding Flow's config and the two hooks from
Claude Code's settings.
