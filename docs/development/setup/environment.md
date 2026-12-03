
# Development Environment Setup

This guide covers how to set up a local development environment for the **OpenFrame CLI** (`openframe`), the Go-based command-line tool published at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli). The CLI provisions Kubernetes clusters (k3d locally, GKE/EKS in the cloud via Terraform) and deploys the OpenFrame platform onto them using ArgoCD's app-of-apps pattern.

> **Note:** The OpenFrame platform's application code (the services the CLI deploys) lives in a separate, external repository: [flamingo-stack/openframe-oss-tenant](https://github.com/flamingo-stack/openframe-oss-tenant). This document covers setting up a workstation to build and develop **the CLI itself**, not that application repository. Per the organization's dependency graph, this repository publishes a single Go module (`github.com/flamingo-stack/openframe-cli`) and has no recorded upstream dependencies or downstream consumers — it is a standalone, user-facing binary, not a library imported elsewhere.

For a conceptual overview of how the CLI's command groups, domain services, and providers fit together, see `../../reference/architecture/overview.md` and `../../reference/architecture/ecosystem.md`.

## Required Development Tools

### Go Toolchain

The project is a single Go module. Its `go.mod` pins both the language version and the exact toolchain:

```text
module github.com/flamingo-stack/openframe-cli

go 1.26.0
toolchain go1.26.5
```

> **Warning:** The `go.mod` comment explains why the toolchain is pinned above the `go` directive: Go `1.26.0`/`1.26.1` crash intermittently on `windows-amd64` during GC stack scanning (return addresses get corrupted — tracked upstream as `golang/go#77975`). The fix shipped in `1.26.2`. CI and releases resolve the toolchain from this file, so install a Go toolchain manager (or `go` itself) that honors the `toolchain` directive rather than hard-pinning an older `1.26.x`.

Install Go from the official distribution for your OS, then confirm the version `go.mod` expects is what gets used for builds (`go build` automatically fetches/uses the pinned toolchain when your local `go` binary is older).

### Git

Required both for cloning this repository and because the CLI itself shells out to Git for application deployment: `internal/chart/providers/git/git.go` and `internal/chart/providers/git/repository.go` clone the `flamingo-stack/openframe-oss-tenant` chart repository at install time via `go-git` (`github.com/go-git/go-git/v5` in `go.mod`). Having a working system Git install is useful for comparing behavior and debugging auth (`internal/chart/providers/git/auth.go`).

### Docker

The local cluster provider (`internal/cluster/providers/k3d/`) provisions clusters via [k3d](https://k3d.io), which itself requires a running Docker daemon. `internal/cluster/prerequisites/docker/docker.go` is the prerequisite checker the CLI runs before `cluster create --type k3d`; a working Docker Desktop (macOS/Windows) or Docker Engine (Linux) installation is required to run and test local-cluster code paths.

### k3d, Helm, Terraform, gcloud, AWS CLI

These are the external binaries the CLI's `prerequisites` command group checks for and can install:

| Tool | Checked/installed by | Needed for |
|---|---|---|
| k3d | `internal/cluster/prerequisites/k3d/k3d.go` | Local cluster provisioning |
| Helm | `internal/cluster/prerequisites/helm/helm.go`, `internal/chart/prerequisites/helm/helm.go` | ArgoCD + app-of-apps install (`internal/chart/providers/helm/`) |
| Terraform | `internal/cluster/prerequisites/terraform/terraform.go` | GKE/EKS cluster provisioning (`internal/cluster/providers/terraform/`) |
| gcloud | `internal/cluster/prerequisites/gcloud/gcloud.go` | GKE cluster auth |
| AWS CLI | `internal/cluster/prerequisites/aws/aws.go` | EKS cluster auth |
| infracost | `internal/cluster/prerequisites/infracost/infracost.go` | Cost preview before cloud cluster creation |
| mkcert | `internal/chart/prerequisites/certificates/certificates.go` | Local TLS certificates for `localhost` ingress |

> Rather than requiring you to hand-install every one of these, the CLI itself downloads pinned, checksum-verified copies of k3d/Helm/mkcert/Terraform/infracost at runtime (`internal/shared/download/pins.go`, `verify.go`). For day-to-day CLI *development* you do not strictly need all of them pre-installed system-wide — running `go run . prerequisites check --type k3d` (or whichever `--type` you are working on) from a built binary will tell you what is missing. If you intend to exercise real cluster flows locally rather than just unit tests, install Docker + k3d + Helm yourself to shorten each iteration loop.

### golangci-lint

This repository ships a `.golangci.yml` (v2 configuration) at the repository root. It extends the "standard" default lint set with:

```yaml
linters:
  default: standard
  enable:
    - gosec        # security: G204 (subprocess), G304 (file path), G306 (file perms), etc.
    - bodyclose
    - errorlint
    - misspell
```

Install `golangci-lint` locally and run it before opening a PR — the config deliberately keeps the full `gosec` rule set (`excludes: []`) because the project's remediation backlog maps directly onto `gosec` findings: `G204` (subprocess construction, relevant anywhere the CLI shells out via `internal/shared/executor/`), `G304`/`G306` (file path and permission handling, relevant to `internal/chart/utils/config/paths.go` and certificate/config writers), and `G107` (unverified downloads, relevant to `internal/shared/download/`). Test files (`_test.go`) are exempted from `errcheck` and `gosec` since they legitimately ignore errors and use weak fixtures.

```bash
golangci-lint run
```

### Code Signing Tooling (Release Builds Only)

`scripts/sign-binary.sh` is used for signing release binaries. You generally will not need this for day-to-day feature development — it is part of the release pipeline — but if you are working on release/signing logic, be aware it exists at the repository root under `scripts/`.

## IDE Recommendations and Setup

### Recommended: An Editor With First-Class Go Tooling

This is a single-module Go CLI with no frontend (`package.json`) or JVM backend (`pom.xml`) component — `go.mod` at the repository root is the only manifest. Any editor with solid `gopls` (the Go language server) integration works well:

- **Visual Studio Code** with the official Go extension (`golang.go`) — the most common choice for this kind of project. It wraps `gopls`, `dlv` (debugging), `gofmt`/`goimports`, and `go vet` with no extra configuration beyond installing the extension and letting it bootstrap its toolchain on first open.
- **GoLand** (JetBrains) — a Go-specific IDE with built-in debugging, refactoring, and test-running that needs no extension setup.
- **Neovim/Vim** with `gopls` configured via a LSP client (e.g. `nvim-lspconfig`) — a lighter-weight option for contributors already in a terminal-centric workflow.

Whichever editor you choose, point it at the repository root (where `go.mod` lives) so module-aware navigation, "go to definition" across `internal/` packages, and inline `go vet`/lint diagnostics work correctly.

### Editor Extensions/Plugins

For VS Code specifically:

| Extension | Purpose |
|---|---|
| `golang.go` (official Go extension) | `gopls` integration, debugging via `dlv`, test runner, formatting on save |
| A YAML extension | The CLI reads/writes Helm values YAML (`openframe-helm-values.yaml`, see `internal/chart/utils/config/paths.go`) and the project's own `.golangci.yml`; syntax highlighting and schema validation help when editing either |
| A Terraform/HCL extension | Useful when working on `internal/cluster/providers/eks/templates/main.tf` or `internal/cluster/providers/gke/templates/main.tf`, the Terraform root modules the CLI generates and drives for cloud clusters |

Configure the Go extension to run `goimports` (not just `gofmt`) on save, since the codebase's own lint configuration enables `std-error-handling` and `comments` presets that expect consistently organized imports — particularly important given this repository's own import-aliasing rule described below.

## Required Code Conventions Enforced in Review

Before writing code, be aware of two import-related conventions that CI-level review enforces on this repository (in addition to the `golangci-lint` checks above):

- **Disambiguating import aliases.** When a file imports multiple packages from within `github.com/flamingo-stack/openframe-cli` that would otherwise collide on their last path segment (for example, two different `config`, `ui`, or `errors` packages), each must carry a camelCase alias that encodes the owning subsystem — e.g. `sharedErrors`, `chartServices`, `uiCluster`, `utilTypes`. You can see this pattern already in use, e.g. `internal/chart/ui/configuration/branch.go` importing `sharedUI "github.com/flamingo-stack/openframe-cli/internal/shared/ui"` and `internal/chart/utils/config/service.go` importing `sharedConfig "github.com/flamingo-stack/openframe-cli/internal/shared/config"`. Bare last-segment names are only acceptable when there is genuinely no ambiguity in the file.
- **Wrapped errors at call boundaries.** Errors returned from a called function should be wrapped with a short, lowercase context string using `fmt.Errorf("<description>: %w", err)` rather than returned bare — this preserves the causal chain for debugging. You can see this throughout the chart configuration code, e.g. `internal/chart/ui/configuration/wizard.go`'s `fmt.Errorf("branch configuration failed: %w", err)`.

Run `get_code_rules` style review locally in your head before submitting: both of these are judged, active rules on this repository and apply to `**/*.go`.

## Environment Variables for Development

The CLI reads configuration primarily through command-line flags rather than a large surface of environment variables, but a few are relevant during development and testing:

| Variable | Purpose |
|---|---|
| `GOTOOLCHAIN` | Standard Go env var; leave unset or `auto` so the toolchain pinned in `go.mod` (`go1.26.5`) is honored automatically rather than overridden |
| `KUBECONFIG` | Standard Kubernetes client env var. The CLI's `internal/k8s/restconfig.go` and `internal/k8s/contexts.go` resolve kube contexts the same way `kubectl` does, so pointing `$KUBECONFIG` at a specific file is useful when you want to test against a cluster without disturbing your default context |
| `AWS_PROFILE` / standard AWS SDK variables | Relevant when exercising the EKS provider (`internal/cluster/providers/eks/`, `internal/cluster/prerequisites/aws/aws.go`); the generated Terraform root module (`internal/cluster/providers/eks/templates/main.tf`) accepts a `profile` variable that maps to AWS CLI profile resolution |
| `GOOGLE_APPLICATION_CREDENTIALS` / standard gcloud variables | Relevant when exercising the GKE provider (`internal/cluster/providers/gke/`, `internal/cluster/prerequisites/gcloud/gcloud.go`) |

Beyond these standard tool-level variables, internal configuration knobs are centralized in `internal/shared/config/envbool.go`, `internal/shared/config/system.go`, and `internal/shared/config/transport.go` — read those files directly if you need to know exactly which boolean/environment toggles the CLI's own code checks, since the specific variable names are implementation detail that can change between releases and are not part of this document's scope.

> **Note on secrets during development:** the CLI never reads Docker registry or ngrok credentials from environment variables — they are collected interactively (see `internal/chart/ui/configuration/docker.go` and `internal/chart/ui/configuration/ingress.go`) and immediately registered with the redaction helper (`internal/shared/redact/redact.go`) so they never reach verbose logs or error output. When developing or testing these flows, do not try to shortcut them via env vars; follow the same interactive/redacted path the production code uses.

## Building and Running Locally

From the repository root, after cloning:

```bash
git clone https://github.com/flamingo-stack/openframe-cli.git
cd openframe-cli
go build -o openframe .
```

`main.go` is the process entrypoint — it calls `cmd.Execute()` and maps errors to exit codes, preserving a failed external command's own exit code when available (`exitCode` in `main.go` inspects `executor.CommandError`). During development you can skip the explicit build step and run subcommands directly:

```bash
go run . prerequisites check --type k3d
go run . cluster create my-dev-cluster
```

`cmd/root.go` builds the root Cobra command tree; the full set of command groups — `bootstrap`, `cluster`, `app`, `prerequisites`, `update` — are wired there and documented in `../../reference/architecture/overview.md`.

### Running Tests

Test support code lives under `tests/`:

- `tests/integration/common/` — integration test helpers for CLI invocation (`cli_runner.go`), cluster lifecycle (`cluster_management.go`), and dependency checks (`dependencies.go`)
- `tests/testutil/` — shared assertions, cluster test fixtures, command-flag contract checks (`flag_contract.go`), and setup helpers

Run the standard Go test command from the repository root:

```bash
go test ./...
```

Because the codebase routes every shelled-out command through `internal/shared/executor/executor.go`, most unit tests exercise a mock executor (`internal/shared/executor/mock.go`) rather than invoking real Docker/k3d/Helm/Terraform binaries — so the bulk of the test suite runs without any of the external tools listed above actually installed.

## Hardware Requirements

Because the CLI's primary purpose is provisioning real Kubernetes clusters (locally via k3d/Docker, or validating against cloud providers), a development workstation should meet:

| Tier | RAM | CPU Cores | Disk |
|---|---|---|---|
| Minimum | 24 GB | 6 cores | 50 GB |
| Recommended | 32 GB | 12 cores | 100 GB |

These figures account for running a local k3d cluster plus the OpenFrame platform's own services (deployed from the external `flamingo-stack/openframe-oss-tenant` repository) on top of it, not just compiling the Go binary itself — compiling and unit-testing the CLI alone is comparatively lightweight.

## Platform Notes

### Windows: WSL2 Requirement

On Windows, the native `openframe` binary re-executes itself inside WSL2 before any cluster command runs (`internal/shared/wsllauncher/launcher.go`, `internal/shared/wsllauncher/install.go`). This exists because the local cluster stack (Docker + k3d) and the Kubernetes client need to share a network namespace that a native Windows process cannot reach reliably. If you are developing on Windows:

- Ensure WSL2 is installed and a distribution is set up before testing cluster commands.
- `internal/platform/wsl_hint.go` and `internal/platform/platform.go` contain the per-OS guidance and error messaging the CLI surfaces when WSL2 is missing or misconfigured — read these first if you hit platform-specific failures during development.
- `internal/cluster/providers/k3d/wsl.go` contains k3d-specific WSL handling.

### macOS / Linux

No special re-exec step is required; the CLI runs natively and shells out to Docker/k3d/Helm/Terraform directly through `internal/shared/executor/`.

## Where to Go Next

Once your toolchain is installed and `go build` succeeds, the local development workflow — including how to exercise cluster and app commands end-to-end against a real k3d cluster — is covered in `./local-development.md`. For the project's contribution conventions (commit style, PR expectations), see `../contributing/guidelines.md`. For a deeper architectural tour of how `cmd/`, `internal/`, and the provider packages relate, see `../architecture/README.md` and the diagrams indexed at `../../diagrams/architecture/README.md`.
