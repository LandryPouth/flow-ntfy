# Story 01-07 — Released for Linux and macOS

A tag `v*` builds `flow-ntfy` for linux/amd64, linux/arm64, darwin/amd64 and
darwin/arm64 with `CGO_ENABLED=0` and `-trimpath`, writes `SHA256SUMS`, and
attaches them to a GitHub release. `flow-ntfy --version` prints the tag. A CI
workflow runs `go vet` and `go test` on Linux and macOS for every push. No
third-party action beyond `actions/checkout` and `actions/setup-go`; the
release uses `gh release create`. Publishing the repository is the
maintainer's call: this story only adds the workflows.

## Acceptance criteria

- [ ] Given the release workflow, when `scripts/build-release.sh v0.0.0-test` runs locally, then `dist/` holds four binaries and a `SHA256SUMS` that `sha256sum -c` accepts.
- [ ] Given a binary built with `-ldflags "-X main.version=v0.0.0-test"`, when `flow-ntfy --version` runs, then it prints `v0.0.0-test`.
- [ ] Given the CI workflow file, when it is read, then it runs `go vet ./...` and `go test ./...` on `ubuntu-latest` and `macos-latest`.

## Commands

```bash
go vet ./...
go test ./...
```

## Result
