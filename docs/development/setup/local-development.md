## Overview

OpenFrame CLI (`openframe`) is a Go-based, single-binary command-line tool. It provisions Kubernetes clusters (locally via k3d, or in the cloud via GKE/EKS through Terraform) and deploys the OpenFrame platform onto them using ArgoCD's app-of-apps pattern. The platform's application code itself lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository, which this CLI clones and deploys — it is **not** vendored into this repository.

Per the organization's dependency graph, this repository publishes a single Go module artifact, `github.com/flamingo-stack/openframe-cli`, with no recorded upstream dependencies and no recorded downstream consumers (coverage is partial, so this reflects what the graph currently indexes rather than a guarantee). In practice this means: there is nothing else in the org to "wire up" when developing on this CLI — it is a standalone binary you build and run directly.

This guide covers cloning the repository, building and running it locally, iterating quickly during development, and configuring a debugger. For the full list of tools the CLI itself requires at runtime (Docker, k3d, Helm, etc.), see [Environment Setup](./environment.md). For the broader system architecture, see [Architecture Overview](../architecture/README.md).

> **Note on scope:** This document covers developing the `openframe-cli` binary itself — its Go source, build, and test loop. It does not cover developing the OpenFrame platform applications that the CLI deploys; those live in `flamingo-stack/openframe-oss-tenant`.

## Prerequisites

Before cloning, make sure your machine satisfies the baseline requirements. For the full platform (clusters the CLI creates and the OpenFrame apps it installs), the recommended hardware is **32GB RAM, 12 CPU cores, 100GB disk** (minimum: 24GB RAM, 6 CPU cores, 50GB disk). Building and running the CLI binary itself is far lighter than that — those figures apply to the Kubernetes clusters `openframe bootstrap`/`openframe cluster create` provisions, not to compiling the Go code.

You will need:

- **Go 1.26.x** — `go.mod` pins `go 1.26.0` with `toolchain go1.26.5`. The comment in `go.mod` notes that Go 1.26.0/1.26.1 have a known crash on `windows-amd64` (random corruption during GC stack scanning, fixed in 1.26.2); `go build`/`go test` will automatically fetch the pinned `go1.26.5` toolchain if your local Go is older.
- **git** — to clone the repository and (at runtime) because the CLI itself shells out to git to clone the `openframe-oss-tenant` chart repository.
- **make** — the `Makefile` drives all build/test/lint workflows described below.
- Optionally, **golangci-lint** — required only for the `make lint` target.

Full prerequisite details (Docker, k3d, Helm, Terraform, cloud CLIs — needed when you *run* cluster/app commands, not to compile the CLI) are covered in [Environment Setup](./environment.md). General onboarding steps are in [Prerequisites](../../getting-started/prerequisites.md) and [Quick Start](../../getting-started/quick-start.md).

## Clone and Setup

Clone the repository from its canonical location:

```bash
git clone https://github.com/flamingo-stack/openframe-cli.git
cd openframe-cli
```

Download the Go module dependencies (this also happens implicitly on the first `go build`/`go test`, but running it explicitly surfaces any network/proxy issues up front):

```bash
go mod download
```

Confirm `go.mod` and `go.sum` are tidy — this is the same check CI/the `tidy` Make target performs, and it will fail loudly if dependencies drift:

```bash
make tidy
```

Build the binary for your current platform:

```bash
make build
```

This produces a binary at `build/openframe-<GOOS>-<GOARCH>` (with a `.exe` suffix on Windows), using `CGO_ENABLED=0 go build -trimpath` — the same `-trimpath` flag used by the release build, so local builds reproduce the same stripped-path binary shape as a release.

Verify the build:

```bash
./build/openframe-$(go env GOOS)-$(go env GOARCH) --help
```

### Cross-Compiling For Other Platforms

To build binaries for every release platform (linux/darwin/windows, amd64/arm64) in one pass, matching the platform matrix used for releases:

```bash
make build-all
```

Each target lands in `build/` as `openframe-<os>-<arch>` (or `.exe` for Windows). This is useful when testing platform-specific code paths — for example the Windows→WSL2 forwarding logic in `internal/shared/wsllauncher/` — without needing a full release pipeline run.

### Platform-Specific Notes

<details>
<summary>Windows</summary>

A pre-built Windows AMD64 release archive is available directly from GitHub Releases:

```text
https://github.com/flamingo-stack/openframe-cli/releases/latest/download/openframe-cli_windows_amd64.zip
```

For local *development* on Windows, build from source with `make build` as described above rather than relying on the release archive, so your changes are reflected in the binary you run.

Note that the native Windows binary re-executes itself inside WSL2 before any cluster command runs (see `internal/shared/wsllauncher/launcher.go`), because the local cluster (Docker + k3d) and the Kubernetes client need to share a network namespace a native Windows process cannot reach reliably. Keep this in mind when debugging cluster/bootstrap commands on Windows — breakpoints set in a native Windows debug session will not be hit once execution forwards into WSL2; attach your debugger inside the WSL2 environment for those code paths instead.

</details>

## Running Locally

Once built, run the binary directly from `build/`:

```bash
./build/openframe-$(go env GOOS)-$(go env GOARCH) --help
```

Or run straight from source without a separate build step, using `go run` against the module root (where `main.go` lives):

```bash
go run . --help
```

Any subcommand works the same way, for example:

```bash
go run . prerequisites check
go run . cluster list
go run . app status
```

The command tree, per `docs/reference/architecture/overview.md`, is:

```text
openframe bootstrap                    # k3d cluster + platform install in one step
openframe cluster create|delete|list|status|use|cleanup
openframe app install|upgrade|status|access|uninstall
openframe prerequisites check|install
openframe update [version]|check|rollback
```

- `openframe bootstrap [cluster-name]` (`cmd/bootstrap/bootstrap.go`) creates a local k3d cluster and installs ArgoCD + app-of-apps in one staged flow.
- `openframe cluster ...` (`cmd/cluster/`) manages cluster lifecycle across k3d (local/Docker), GKE, and EKS.
- `openframe app ...` (`cmd/app/`) deploys and manages the platform on an existing, reachable cluster — `install`, `upgrade`, `status`, `access`, `uninstall`.
- `openframe prerequisites ...` (`cmd/prerequisites/`) checks/installs the tools needed for a chosen cluster `--type`.
- `openframe update ...` (`cmd/update/`) self-updates the CLI binary.

Most read commands accept `--output json|yaml` for scripting, and `--non-interactive` skips every prompt — useful when iterating locally without wanting to answer wizard prompts each run. `--verbose` surfaces additional logging (for example ArgoCD sync progress during `app install`/`bootstrap`).

> **Heads up:** `cluster`, `app`, and `bootstrap` commands act on real infrastructure (Docker containers for k3d, or billed cloud resources for EKS/GKE). When developing against them locally, prefer the k3d path (`--type k3d`, the default) to avoid cloud costs, and see [Create a Local Kubernetes Cluster](../../getting-started/how-to/create-a-local-kubernetes-cluster.md) and [Install OpenFrame Onto a Cluster](../../getting-started/how-to/install-openframe-onto-a-cluster.md) for the guided flow.

### Exit Codes

`main.go` maps internal errors to process exit codes: an `*executor.CommandError` (a failing external command such as `helm`, `k3d`, or `terraform`) propagates its original exit code (when it is a valid value between 1 and 255); everything else exits `1`. Errors already shown to the user during a command's own error handling carry an `AlreadyHandledError` sentinel and are not printed a second time by `main`. This matters when scripting around the CLI locally — exit codes from shelled-out tools are preserved, not collapsed to a generic failure.

## Hot Reload / Watch Mode

This is a Go CLI, not a long-running server, so there is no dev server with live browser reload. The equivalent fast-iteration loop is:

- **`go run .`** — compiles and runs in one step on every invocation, so you never need a separate rebuild command while iterating on command logic. This is the closest equivalent to "hot reload" for a CLI: edit a file, re-run `go run . <subcommand>`, see the result immediately.
- **`make build`** followed by running the binary from `build/` — use this when you want a persistent binary (for example to `export PATH` to it, or to test the exact binary shape a release produces, including `-trimpath`).
- **`make fmt`** — runs `gofmt -l -w .` to format Go source in place; run it before every commit.
- **`make vet`** — runs `go vet ./...`; catches a class of bugs before you even run the binary.

There is no file-watcher target in the `Makefile` (no `nodemon`/`air`-style watch command is defined). If you want automatic re-run on file save, wrap `go run .` in your own watch loop (e.g. an editor "run on save" task) — no such tooling ships in this repository.

### Test Loop

The `Makefile` separates fast unit tests from slower, infrastructure-touching tests, which matters for the local dev loop:

```bash
make test-unit
```

Runs `go test -count=1` against the root package (`.`, the only place exit-code fidelity is tested via `main_test.go`), plus `./cmd/...`, `./internal/...`, `./tests/testutil/...`, and `./tests/scripts/...`. This is the test command to run in your inner loop — it touches no real clusters.

```bash
make test-race
```

Same unit-test set with the race detector (`CGO_ENABLED=1 go test -race -count=1`).

```bash
make test-integration
```

Opt-in, build-tag-gated (`-tags integration`) tests under `./tests/integration/...` that create **real k3d clusters** and run a full bootstrap. The test harness builds its own CLI binary (see `tests/integration/common/cli_runner.go`), so `make build` is not a prerequisite — but Docker and k3d must be installed locally. Run this only when you need to validate an end-to-end cluster/install flow; it is slow and mutates local Docker state.

```bash
make test-tfvalidate
```

Opt-in (`-tags tfvalidate`) validation of the generated Terraform templates (`internal/cluster/providers/eks/templates/main.tf`, `internal/cluster/providers/gke/templates/main.tf`) via a real `terraform init`/`terraform validate`. Needs `terraform` and network access (it downloads providers/modules); no cloud credentials are required.

```bash
make test
```

Runs `test-unit` then `test-integration` — reserve this for pre-push validation, not the inner loop.

```bash
make lint
```

Runs `golangci-lint run ./...` (govet, staticcheck, errcheck, gosec, ineffassign). Requires `golangci-lint` to be installed separately; the target fails fast with an install link if it is missing.

```bash
make clean
```

Removes build artifacts (`openframe`, platform-suffixed binaries, and everything under `build/`) without touching tracked files such as example YAML.

Run `make help` at any time to list every target with its one-line description.

## Debug Configuration

Because this is a plain Go module (`module github.com/flamingo-stack/openframe-cli` in `go.mod`), standard Go debugging tools work out of the box — there is no custom build step or bundler to configure around.

### Command-Line Debugging With Delve

The most direct way to step through a command locally is [Delve](https://github.com/go-delve/delve), run against the module root with whatever subcommand and flags you want to inspect:

```bash
dlv debug . -- prerequisites check
```

```bash
dlv debug . -- app status --context k3d-openframe-dev
```

`dlv debug` compiles `main.go` (and everything it imports) with debug symbols and drops you into an interactive debugger before the command runs, so you can set breakpoints in any package under `cmd/` or `internal/` ahead of time (e.g. `break cmd/app/status.go:runStatusCommand`).

### Attaching an IDE Debugger

Any Go-aware IDE (GoLand, VS Code with the Go extension) can run or debug the module directly by pointing its Go debug configuration at the module root (the directory containing `main.go`) and supplying program arguments equal to the subcommand you want to exercise, for example `app install --dry-run` or `cluster create --type k3d`. Since the CLI parses flags via `spf13/cobra`, any flag documented in a command's `--help` output works identically whether invoked via `go run .`, a built binary, or a debugger-launched process.

### Debugging Flag And Error-Handling Code

Two patterns recur across `cmd/` and are useful breakpoint targets when something behaves unexpectedly:

- **Verbose flag resolution** — `getVerboseFlag` (`cmd/app/install.go`) reads `--verbose` from the root command first, then falls back to the current command's own flags. If verbose output isn't appearing where expected, this is the first place to check.
- **Global error handling** — commands route failures through `sharedErrors.HandleGlobalError` (aliased per `OPENFRAM-001`, since multiple internal packages are named `errors`). This prints the error once and wraps it in `AlreadyHandledError` so `main.go` does not print it again (see `main.go`'s `exitCode` function and the `stderrors.As(err, &handled)` check). When debugging an error path, set a breakpoint inside `HandleGlobalError` itself rather than at each call site — it is the single place user-facing error rendering happens.

### Debugging Against A Real Cluster

Many commands (`app status`, `app access`, `app upgrade --sync`) need a reachable Kubernetes cluster and resolve their `rest.Config` via `internal/k8s` (see `resolveRestConfig` in `cmd/app/access.go`, which calls `k8s.RestConfigForContext(k8s.DefaultKubeconfigPath(), contextName)`). For local debugging without touching a cloud account, create a local cluster first — see [Create a Local Kubernetes Cluster](../../getting-started/how-to/create-a-local-kubernetes-cluster.md) — then pass `--context <your-k3d-context>` to target it explicitly instead of relying on whatever your current kube-context happens to be.

### Mock Executor For Offline Debugging

Every shelled-out command (`docker`, `k3d`, `helm`, `terraform`, `gcloud`, `aws`) goes through the `executor.CommandExecutor` abstraction (`internal/shared/executor/executor.go`), which has a mock implementation (`internal/shared/executor/mock.go`). When stepping through orchestration logic in `internal/cluster/` or `internal/chart/` without wanting to invoke real external binaries, look at how existing tests construct a mock executor — this lets you debug control flow (retry policy, error wrapping) in isolation from Docker/k3d/Terraform being installed or reachable.

## Where To Go Next

Once your local build and debug loop are working, [Environment Setup](./environment.md) covers the full list of runtime prerequisites (Docker, k3d, Helm, Terraform, cloud CLIs) the CLI's own `prerequisites check`/`prerequisites install` commands manage, and [Architecture Overview](../architecture/README.md) explains how the `cmd/`, `internal/cluster/`, `internal/chart/`, and `internal/shared/` packages fit together. For contribution conventions (formatting, review expectations), see [Contributing Guidelines](../contributing/guidelines.md), and for how the test suites are organized in more depth, see [Testing](../testing/README.md).
