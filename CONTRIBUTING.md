## Contributing to OpenFrame CLI

Thank you for your interest in contributing to **OpenFrame CLI** — the Go command-line tool that provisions Kubernetes clusters (local k3d, or cloud GKE/EKS via Terraform) and deploys the OpenFrame platform onto them through ArgoCD's app-of-apps pattern.

This repository, `flamingo-stack/openframe-cli`, publishes a single Go module artifact, `github.com/flamingo-stack/openframe-cli`. Per the organization's dependency graph (coverage: partial — an empty consumer list does not prove nothing depends on it) it currently has no recorded upstream dependencies and no recorded downstream consumers: it is a standalone binary distributed via GitHub Releases and `go install`, not a library other services import.

> **Not the platform repository.** The OpenFrame platform that this CLI installs onto a cluster — the Helm charts, app-of-apps manifests, and backend/frontend services — lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository ("OpenFrame Main code Repository"). Do not look for platform services, charts, or application code in this repository's subdirectories; the relationship between the two repositories is operational (this CLI clones the app-of-apps chart at install time), not a code dependency. Contributions to the platform itself belong in that repository.

## Before You Start

- This project does not use GitHub Issues or GitHub Discussions. Questions, proposals, and bug reports are handled on the [OpenMSP Slack community](https://www.openmsp.ai/) ([join here](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)). Open a pull request directly at [flamingo-stack/openframe-cli/pulls](https://github.com/flamingo-stack/openframe-cli/pulls) for code changes; use Slack for discussion before investing in a larger change.
- Read [Architecture Overview](./docs/development/architecture/README.md) for how the CLI's `cmd/` and `internal/` packages fit together before touching either.

## Setting Up a Development Environment

Full environment setup is covered in dedicated guides — follow those rather than duplicating the steps here:

- [Environment Setup](./docs/development/setup/environment.md) — the Go toolchain (`go.mod` pins `go 1.26.0` with `toolchain go1.26.5`, needed because Go 1.26.0/1.26.1 crash intermittently on `windows-amd64` during GC stack scanning), required external tools (Docker, k3d, Helm, Terraform, gcloud, AWS CLI, mkcert), `golangci-lint` setup, IDE recommendations, and development environment variables.
- [Local Development](./docs/development/setup/local-development.md) — cloning, building (`make build`, `make build-all`), running (`go run . --help`, `openframe bootstrap`), debugging with Delve, and the full test-target reference.

## Development Workflow

### Branches

- `main` is the default, protected branch. Releases only run from `main`, and the self-updater's cosign identity is pinned to `release.yml@refs/heads/main` — a release built from any other ref would fail signature verification for every user.
- Two branch-name prefixes are reserved by automated pipelines and must not be reused for manual branches: `code-documentation/` (the documentation pipeline's own pull requests).
- Name feature branches descriptively around the change they carry, since there are no numbered GitHub Issues to reference in a branch name.
- Branches with no commits for 60 days are deleted automatically by the scheduled cleanup workflow, except `main` and `develop`, and except any branch with an open pull request. Keep a branch (or its PR) active if you intend to return to it.

### Opening a Pull Request

1. Branch from `main`, make your change, and run the local checks described in [Testing](./docs/development/testing/README.md) (`make test-unit` at minimum) before pushing.
2. Run `golangci-lint run ./...` locally — it mirrors the lint gate that also blocks releases.
3. Open the pull request against `main` at [flamingo-stack/openframe-cli/pulls](https://github.com/flamingo-stack/openframe-cli/pulls).
4. Describe the change, the motivation, and any manual verification performed (for example, which cluster type — k3d, EKS, or GKE — you exercised). Since there are no GitHub Issues to link, give the PR description enough context to stand alone.
5. [`.github/CODEOWNERS`](https://github.com/flamingo-stack/openframe-cli/blob/main/.github/CODEOWNERS) assigns `@flamingo-stack/devops-engineers` as owners of the entire repository, so a review request routes to that team automatically.
6. The automated reviewer (Flamingo Code Review) evaluates the diff against the active rule catalog, including the organization-specific conventions described below. Address `error`-severity findings before requesting human re-review; `warn`/`info` findings should be considered but may be judgment calls.
7. A repeat review pass can be requested by commenting `@flamingo-review` on the pull request (incremental, since the last reviewed commit), or `@flamingo-review full` to re-read the whole cumulative diff.
8. Once approvals are in and checks pass, merge via the repository's configured merge method. Do not merge your own pull request without the required review from a code owner.

### What a Pull Request Should Contain

- Keep pull requests focused on one logical change.
- If your change touches a file shared with a synced upstream project, confirm the fork-edit sentinel convention (`// >>> OPENFRAME(<slug>): <why>` / `// <<< OPENFRAME(<slug>)`) applicable to that area is respected — see [Architecture Overview](./docs/development/architecture/README.md) for which parts of the codebase are fork-specific versus shared.
- Update or add tests alongside the behavior change — see "Running and Writing Tests" below and [Testing](./docs/development/testing/README.md).
- Do not hand-edit generated workflow files (for example a Flamingo-hub-generated code-review workflow); changes to pipeline-managed files should go through the owning process instead of a direct edit.

### Commit Message Format

Releases are driven entirely by [Conventional Commits](https://www.conventionalcommits.org/) through `semantic-release`, which computes the next version automatically from the commit history since the last tag:

| Commit Prefix | Effect |
|---|---|
| `fix: ...` | Patch release (`x.y.Z`) |
| `feat: ...` | Minor release (`x.Y.z`) |
| Any type with a `BREAKING CHANGE:` footer (or `!` after the type) | Major release (`X.y.z`) |
| `chore:`, `docs:`, `refactor:`, `test:`, `ci:`, etc. | No release triggered by themselves |

Because `semantic-release` resolves the next version purely from commit history, an accurate, correctly-prefixed commit message directly determines whether (and how) a release ships:

- Use the imperative mood in the summary line (`fix: handle missing kubeconfig`, not `fixed` or `fixes`).
- Keep the summary line concise; put additional detail in the commit body.
- Use a `BREAKING CHANGE:` footer (blank line, then `BREAKING CHANGE: <description>`) whenever a change alters a documented CLI flag, command behavior, or output contract in a backward-incompatible way.
- Squash or organize commits so the merged history on `main` reflects meaningful, correctly-typed units of work — noisy or mis-typed commits can trigger an unintended version bump.

### Review Checklist

Before requesting review, and again before approving:

- [ ] `golangci-lint run ./...` passes, including `gosec` findings on any new subprocess call, file-path handling, file permissions, or download logic.
- [ ] `make test-unit` succeeds locally.
- [ ] Any new test that creates a real k3d cluster or runs real external binaries starts with `//go:build integration` and lives under `tests/integration/`.
- [ ] No raw `fmt.Print*` for user-facing output — it goes through `pterm` or `internal/shared/ui`, preserving `--silent`/`--plain` behavior.
- [ ] Errors from shelled-out tools remain (or wrap) `*executor.CommandError` with the original exit code; errors already shown to the user are wrapped as `*sharederrors.AlreadyHandledError` before returning to `main`.
- [ ] New domain logic lives in a `Service`/`<Domain>Service` struct built via a `New<Name>(Service)` constructor; new command groups are wired through a `Get<Group>Cmd()`/`get<Sub>Cmd()` factory rather than an inline `cobra.Command` literal.
- [ ] Any command group defining its own `PersistentPreRunE` calls `ui.ApplyGlobalOutputFlags` first, since Cobra only runs the closest ancestor's hook.
- [ ] Spinner usage stays restricted to k3d flows; cloud (EKS/GKE) operations use `pterm.Info.Printf` lines instead, since Terraform's streamed progress would otherwise be garbled.
- [ ] Commands that target a cluster via a flag (such as `--context`) reject stray positional arguments with a clear, flag-naming error.
- [ ] Downloaded binaries stay pinned and checksum-verified; changes touching `internal/shared/download/` keep that intact.
- [ ] Self-update and signing paths (`internal/shared/selfupdate/`, especially `cosign.go`) are untouched, or carefully reviewed against the `release.yml@refs/heads/main` signing identity contract.
- [ ] Commit messages are Conventional-Commits-compliant and correctly typed.
- [ ] Documentation is updated where behavior changes — command flags, output formats, or prerequisites should be reflected in [Architecture Overview](./docs/development/architecture/README.md) or the getting-started guides.

## Code Style and Conventions

OpenFrame CLI is organized around `cmd/` (thin Cobra command wrappers) and `internal/` (domain services: `cluster`, `chart`, `app`, `prerequisites`, `k8s`, `shared`). New code should follow the same layering: a command under `cmd/` delegates immediately into a service under `internal/`, never embedding business logic itself.

### Linting

All Go code is linted with `golangci-lint` (v2) using the repository's `.golangci.yml`. The enabled set is the "standard" default group (`errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`) plus `gosec` (full default rule set, targeting subprocess construction, file-path handling, file permissions, and unverified downloads), `bodyclose`, `errorlint`, and `misspell`. `govet` runs with `enable-all: true`, excluding only `fieldalignment` and `shadow`. Test files (`_test.go`) are exempted from `errcheck` and `gosec`. Run before opening a pull request:

```bash
golangci-lint run ./...
```

This mirrors the lint gate the release workflow runs before any tag is cut — a lint failure blocks a release even when it does not block your branch's CI.

### Organization-Specific Go Conventions

These conventions are enforced by the organization's active code-review rules for this repository and are judged automatically on pull requests:

| Convention | What It Means |
|---|---|
| **Disambiguating import aliases** (rule `OPENFRAM-001`, error severity) | When a file imports two packages from within `github.com/flamingo-stack/openframe-cli` that collide on their last path segment (two packages both named `config`, `ui`, or `errors`), each must carry a camelCase alias that encodes the owning subsystem — e.g. `sharedErrors`, `chartServices`, `uiCluster`, `utilTypes`. A bare last-segment name is acceptable only when there is no ambiguity in that file. |
| **Service struct + constructor** | Every service type in `internal/**` is an unexported-field struct (exported name, e.g. `Service`, `ClusterService`) instantiated only through a `New<Name>` (or `New<Name>Service`) constructor returning a pointer. External dependencies (executors, sub-services) are injected as constructor parameters, not derived internally. |
| **Cobra command factories** | Every command group under `cmd/**` is wired in through a `Get<Group>Cmd()` (exported) or `get<Sub>Cmd()` (unexported, for leaf commands) factory function. The root command never constructs a `cobra.Command` literal inline for a subcommand. |
| **`PersistentPreRunE` must call `ui.ApplyGlobalOutputFlags`** | Cobra only runs the closest ancestor's `PersistentPreRunE`. Any command group that defines its own must call `ui.ApplyGlobalOutputFlags(cmd)` first, or `--verbose`/`--silent` silently stop working for that subtree. |
| **`AlreadyHandledError` for displayed errors** | Once an error has been printed to the terminal (typically via `sharedErrors.HandleGlobalError`), the function must return (or wrap) `*sharederrors.AlreadyHandledError`, so `main.go` does not print it a second time. |
| **Preserve external exit codes** | When a shelled-out binary (helm, k3d, terraform) fails, the error must be returned as, or wrappable to, `*executor.CommandError`, which carries the original exit code through to the process. Do not collapse a specific exit code to a generic `1`. |
| **No raw `fmt.Print*` for user-facing output** | All user-visible output goes through `pterm` printers or helpers in `internal/shared/ui`. Raw `fmt.Println`/`fmt.Printf` to stdout bypasses `--silent`/`--plain`. `fmt.Fprintf(os.Stderr, ...)` remains acceptable for `main`'s own error path. |
| **Spinners only for k3d** | Cloud operations (EKS/GKE) stream per-resource Terraform progress lines; a spinner's in-place redraw would garble that output. |
| **Reject stray positional args** | Commands that target a cluster via a flag (e.g. `--context`) must explicitly reject positional arguments with a validator naming the correct flag, rather than relying on cobra's default `ArbitraryArgs`. |
| **Version metadata as package-level vars** | `-ldflags -X` can only set package-level `string` vars, never struct fields. `version`, `commit`, and `date` in `cmd/root.go` must stay plain package-level `var` strings. |
| **Integration test build tag** | Any test that creates real k3d clusters or runs real external binaries must start with `//go:build integration` and live under `tests/integration/`. |

> These rules are enforced by the organization's automated code reviewer (Flamingo Code Review) on every pull request. A finding against one of them should be treated as a required fix, not a suggestion, unless there is a documented, narrow exception.

### General Go Practices

- Wrap errors at call boundaries with a short, lowercase context string: `fmt.Errorf("<context>: %w", err)`. A bare `return err` at a boundary where context would help the next reader is discouraged.
- Keep domain logic inside the `internal/` packages described in [Architecture Overview](./docs/development/architecture/README.md); `cmd/` packages stay thin, delegating to the corresponding `Service`.
- All shelled-out commands (Docker, k3d, Helm, Terraform, gcloud, AWS CLI) go through the `executor.CommandExecutor` abstraction (`internal/shared/executor/executor.go`), which keeps them mockable in tests — do not call `os/exec` directly from command or service code.
- Binaries the CLI downloads (k3d, Helm, mkcert, Terraform, infracost) must stay pinned to exact versions and checksum-verified via `internal/shared/download/`, never fetched with an unverified pattern.

## Running and Writing Tests

Full testing strategy and test-harness internals are documented in [Testing](./docs/development/testing/README.md). The suite is organized in three layers: unit tests co-located beside the code in `cmd/` and `internal/`, root-level CLI matrix tests (`main_test.go`, `cli_matrix_test.go`) that build the real binary and exercise it as a black box, and integration tests under `tests/integration/` gated behind the `integration` build tag.

```bash
# Unit tests (fast, hermetic — no docker/k3d/network)
make test-unit

# Equivalent, narrower invocation while iterating
go test ./cmd/... ./internal/...

# Unit tests with the race detector (requires CGO)
make test-race

# Integration tests (real k3d clusters; needs docker + k3d)
make test-integration
```

`make test-unit` is the same gate the release workflow runs before any tag is cut, and it deliberately excludes `./tests/integration/...`. Any new test that creates real k3d clusters, runs real external binaries, or otherwise requires Docker/k3d must be gated with `//go:build integration` as the first line of the file and must live under `tests/integration/`.

Prefer the shared helpers over ad hoc assertions, following the existing patterns:

- `testutil.CreateStandardTestFlags()` (from `tests/testutil/setup.go`) to get a `cluster.FlagContainer` with a `MockCommandExecutor` already wired.
- `testutil.TestClusterCommand` (`tests/testutil/patterns.go`) for a new cluster subcommand — it runs a full `Structure`/`Flags`/`CLI`/`Execution` suite from one call.
- `tests/testutil/flag_contract.go`'s `AssertFlags`/`AssertSubcommands` to freeze a flag or subcommand surface that is part of the CLI's public contract.
- `tests/testutil/command_assertions.go`'s security-focused assertions (`AssertNoArgContains`, `AssertNoBashCConcatenation`, `AssertNoDeleteOf`, `AssertNoCurlPipeShell`) against the structured mock executor log, for any new command that handles secrets or shells out.

New commands with a non-empty `Short` field and flag usage strings are automatically covered by the repository's help-matrix sweep — no separate test file is needed just for help text, but those fields must be set. See [Testing](./docs/development/testing/README.md) for the complete layer-by-layer breakdown and conventions (skip rather than silently pass when a real dependency is missing, keep tests hermetic, preserve exit codes).

## Reporting Security Issues

Do not open a public GitHub issue, pull request, or community post for a security vulnerability. See [SECURITY.md](./SECURITY.md) for the full policy — vulnerability reports go to **security@flamingo.run**, along with the project's scope, supported versions, and disclosure timeline. [Security](./docs/development/security/README.md) describes this repository's own security-relevant patterns (credential handling, checksum/signature verification of downloaded binaries, input validation around shelled-out commands) that are useful background before touching `internal/shared/selfupdate/`, `internal/shared/download/`, or `internal/shared/executor/`.

## Where to Find More Documentation

- [Development documentation](./docs/README.md) — the full documentation index, including architecture, setup, testing, and security guides.
- [Architecture Overview](./docs/development/architecture/README.md) — how `cmd/`, `internal/cluster`, `internal/chart`, `internal/app`, and the shared packages fit together.
- [Environment Setup](./docs/development/setup/environment.md) and [Local Development](./docs/development/setup/local-development.md) — toolchain, tools, build/run/debug loop.
- [Testing](./docs/development/testing/README.md) — test layers, running tests, writing new tests.
- [Security](./docs/development/security/README.md) — authentication patterns, secret handling, and review guidelines for security-sensitive code.

For questions about a change in progress, proposing a larger feature, or anything that would normally be a GitHub Discussion, use the [OpenMSP Slack community](https://www.openmsp.ai/) rather than opening a GitHub Issue.
