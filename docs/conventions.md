# Conventions

- Go 1.26, standard library only. `gofmt` and `go vet` clean.
- `main.go` only dispatches; code lives in `internal/<area>` (config, event, policy, ntfy, source/<name>, watch, install, doctor).
- One source per package under `internal/source/`; a source only translates its input into Events.
- Tests: build the binary once in `TestMain`, run it with `HOME`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME` in `t.TempDir()`; assert exit codes, requests received, files written.
- Recorded inputs from real tools live in `testdata/<source>/`, never invented.
- Docs and code in English; commits in Conventional Commits.
- Validation: `go vet ./...` and `go test ./...` (declared in `.coding-flow/config.json`).
