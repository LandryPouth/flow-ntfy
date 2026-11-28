# Plan — Story 01-06

## Implementation Context

- Likely files: `internal/install`, `internal/doctor`, `main.go`; templates as Go string constants.
- Search anchors: config loading (story 01), source connectors (stories 03–04).
- Execution mode: STANDARD. Scout pre-step: no.
- Avoid: running `systemctl`, `loginctl`, `sudo`; overwriting user files.
- Validation focus: idempotence and `--dry-run` writing nothing.

## Technical notes

- The doctor's token check sends one `min`-priority message titled "flow-ntfy doctor": the only reliable way to prove publish rights.
- Keep `docs/setup.md` and the example config in one place: the example is
  generated from the same constant (a test compares them).

## Decisions

- Print the system commands instead of running them (design doc).

## Test plan

Binary tests on a temporary `HOME`; `httptest` for ntfy; fake herdr socket and fake `hc`.

## Acceptance Traceability

| Criterion | Test |
|---|---|
| dry-run writes nothing | `install_test.go::TestInstallDryRunWritesNothing` |
| install writes both | `install_test.go::TestInstallWritesConfigAndUnit` |
| config kept | `install_test.go::TestInstallKeepsExistingConfig` |
| remove | `install_test.go::TestInstallRemoveKeepsConfig` |
| token mode warn | `doctor_test.go::TestDoctorWarnsOnTokenMode` |
| ntfy unreachable | `doctor_test.go::TestDoctorFailsOnUnreachableNtfy` |
| herdr missing | `doctor_test.go::TestDoctorFailsWithoutHerdr` |

## Commands

```bash
go vet ./...
go test ./...
```
