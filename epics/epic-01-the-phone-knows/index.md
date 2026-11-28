# Epic 01 — The phone knows

## Intent

- Problem: an agent waits for a permission, or finishes, and only its terminal says so; away from the screen nobody knows until they come back (user-stated, 2026-11-28).
- Actors: a developer away from their machine, with the ntfy app on their phone; the tools that run agents (Coding Flow, Claude Code, herdr, herdr-core `hc`); a self-hosted or ntfy.sh server.
- Success signal: with only the sources they use configured, the phone shows "needs you" within seconds of an agent blocking, and "done" once it stays done; `flow-ntfy doctor` names anything broken.
- Appetite: 7 stories.
- No-gos: no other sink than ntfy (one interface kept), no Codex hook, no Windows build, no launchd unit, no dependency outside Go's standard library, no answer sent back to an agent, never a public exposure (user-stated, 2026-11-28).
- Assumptions: Claude Code's `Notification`/`Stop` hook payloads carry enough to name the project and the reason — value, tested by story 02. `hc events --json` reports status changes per terminal — feasibility, tested by story 04. One state file is enough for dedupe and cooldown across one-shot calls — feasibility, tested by story 02.

The design and its decisions: [docs/plans/flow-ntfy.md](../../docs/plans/flow-ntfy.md).

## Backbone

Backbone: an event happens in a source → it becomes one Event → the policy keeps or drops it → ntfy delivers one line to the phone → `doctor` proves the chain.

```text
s1
├── s2
├── s3
│   └── s4
└── s5

s6

s7
```

s6 (install and doctor) starts once s2, s3 and s4 have landed: `doctor` checks
every source. s7 (release) starts once s6 has landed. s2 and s5 both touch
`internal/policy`: run them one after the other, not in parallel.

## Stories

1. [story-01-01-a-coding-flow-event-reaches-the-phone](story-01-01-a-coding-flow-event-reaches-the-phone/spec.md) — `flow-ntfy send` and `test` publish to ntfy with a token, from a JSON config *(STANDARD)*
2. [story-01-02-claude-code-tells-the-phone](story-01-02-claude-code-tells-the-phone/spec.md) — `flow-ntfy hook claude` turns Notification/Stop hooks into messages, with dedupe and cooldown *(STANDARD)*
3. [story-01-03-herdr-says-who-needs-you](story-01-03-herdr-says-who-needs-you/spec.md) — `flow-ntfy watch` follows herdr's socket, settle delay, reconnect *(STANDARD)*
4. [story-01-04-hc-says-who-needs-you](story-01-04-hc-says-who-needs-you/spec.md) — `watch` also follows `hc events --json` *(STANDARD)*
5. [story-01-05-quiet-hours](story-01-05-quiet-hours/story.md) — only "needs you" passes during quiet hours *(FAST)*
6. [story-01-06-installed-and-checked](story-01-06-installed-and-checked/spec.md) — `install` writes the unit and example config, `doctor` checks the whole chain *(STANDARD)*
7. [story-01-07-released-for-linux-and-macos](story-01-07-released-for-linux-and-macos/story.md) — tagged releases build four binaries with checksums *(FAST)*

## Readiness

ready — clarified with the maintainer on 2026-11-28 (sources, sink, platforms,
dependencies). The three facts left to record (hook payload, `hc` event line,
`hc` environment marker) are fixtures the stories capture, not open decisions.
