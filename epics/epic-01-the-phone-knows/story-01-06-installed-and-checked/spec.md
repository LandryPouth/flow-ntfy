# Story 01-06 — Installed and checked

## User value

A new user follows `docs/setup.md`: `flow-ntfy install` lays down what they
need without touching anything else, and `flow-ntfy doctor` tells them exactly
what is still wrong.

## Requirements

- `install [--dry-run] [--force] [--remove]`:
  - writes `~/.config/flow-ntfy/config.json` (the example from the setup guide)
    only if absent; never overwrites without `--force`;
  - on Linux, writes `~/.config/systemd/user/flow-ntfy.service`
    (`ExecStart=<absolute path of this binary> watch`, `Restart=on-failure`,
    `RestartSec=5`), then prints the `systemctl --user` and `loginctl` commands
    to run; it never runs `systemctl` or `sudo` itself;
  - on macOS, writes the config only and says that no service is provided yet;
  - `--dry-run` prints every file it would write and changes nothing;
  - `--remove` removes the unit only (config and token stay).
- `doctor` checks, each as one line `ok` / `warn` / `fail` plus the fixing
  command: config parses; token file exists and is mode 0600; ntfy reachable
  (`/v1/health`); token accepted (ntfy has no dry-run publish,
  so `doctor` sends one real message with priority `min`); each `watch` source reachable (herdr socket answers,
  `hc` on the `PATH` and `hc server status` ok); `quiet` valid; the systemd
  unit present and active when `watch` is not empty. Exit 1 if any `fail`.

## Acceptance criteria

- [ ] Given an empty `HOME`, when `install --dry-run` runs, then it lists the config and the unit and creates no file.
- [ ] Given an empty `HOME` on Linux, when `install` runs, then both files exist, the unit's `ExecStart` is the binary's absolute path, and stdout shows the `systemctl --user enable --now flow-ntfy.service` line.
- [ ] Given an existing config, when `install` runs without `--force`, then the config is unchanged and stdout says it was kept.
- [ ] Given `install --remove`, when it runs, then the unit is gone and the config remains.
- [ ] Given a token file with mode 0644, when `doctor` runs, then it prints a `warn` line with `chmod 600 <path>`.
- [ ] Given an unreachable ntfy URL, when `doctor` runs, then it exits 1 with a `fail` line naming the URL.
- [ ] Given `"watch": ["herdr"]` and no socket, when `doctor` runs, then a `fail` line says herdr is not running.

## Edge cases

- `install` run from `go run` (temporary binary): refuse to write a unit
  pointing into a temporary directory; say to install the binary first.

## Out of scope

launchd, packages (deb, brew), any sudo step.
