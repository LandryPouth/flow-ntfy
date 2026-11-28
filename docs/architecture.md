# Architecture

See the Shape section of [plans/flow-ntfy.md](plans/flow-ntfy.md): sources →
Event → policy → sink (ntfy). One-shot modes (`send`, `hook`, `test`,
`doctor`, `install`) and one long-running mode (`watch`). Shared state for
dedupe and cooldown: `$XDG_STATE_HOME/flow-ntfy/state.json`.
