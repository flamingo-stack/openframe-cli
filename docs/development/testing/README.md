
# Testing

OpenFrame CLI (`github.com/flamingo-stack/openframe-cli`) is a standalone Go binary — it publishes no artifact other than the CLI itself, and per the organization's dependency graph it has no recorded upstream dependencies or downstream consumers. That means its test suite is the primary safety net for the whole tool: there is no consuming service to catch a regression downstream. The platform application code this CLI deploys lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository and is out of scope here — this document covers only how `flamingo-stack/openframe-cli` itself is tested.

> **Note:** This repository has no `package.json` or `pom.xml` — it is a pure Go module (`go.mod`, `go 1.26.0`, toolchain `go1.26.5`). All testing uses the standard Go toolchain (`go test`) plus `testify` for assertions.

## Test Structure and Organization

Tests in this repository fall into three layers, matching three different confidence levels and three different costs to run:

| Layer | Location | What it exercises | External dependencies |
|---|---|---|---|
| Unit tests | `*_test.go` next to the code, e.g. `cmd/root_test.go`, `cmd/app/app_test.go`, `main_test.go` | Individual functions, command structure, flag parsing, error handling | None — uses `executor.MockCommandExecutor` |
| CLI matrix tests | `cli_matrix_test.go` (root package) | The real, built binary invoked with a spread of argument combinations | None — no docker/k3d/helm, no network, no cluster |
| Integration tests | `tests/integration/common/` helpers (`cli_runner.go`, `cluster_management.go`, `dependencies.go`) | Real cluster lifecycle via k3d/Docker/kubectl/helm | Docker, k3d, kubectl, helm must be installed and running |

### Unit Tests

Unit tests sit beside the code they cover, following Go convention (`foo.go` → `foo_test.go`). Representative examples from the material:

- `main_test.go` — `TestExitCode` verifies `exitCode()` preserves a failed external command's exit code from `*executor.CommandError` and falls back to `1` otherwise; `TestMainIntegration` builds the real binary and checks `--help`, `--version`, and invalid-flag behavior.
- `cmd/root_test.go` — covers the root command's `Use`/`Short`/`Long` fields, `--version` output (including the pinned-dependency block: terraform, helm, k3d, mkcert, infracost, argo-cd chart versions), VCS backfill logic (`backfillFromVCS`), and `--verbose`/`--silent` interaction with `pterm` debug output.
- `cmd/app/app_test.go` — validates the `app` command group's structure and that its own `PersistentPreRunE` correctly applies `ui.ApplyGlobalOutputFlags` (since cobra only runs the closest parent's hook).
- `cmd/contract_test.go` — freezes the root command's persistent-flag contract (`--verbose`, `--silent`) and the top-level subcommand list (`cluster`, `app`, `bootstrap`, `prerequisites`, `update`).
- `cmd/help_matrix_test.go` — sweeps the **entire** command tree (`TestEveryCommand_HelpWorks`, `TestEveryCommand_HasShortAndFlagUsages`) so every current and future command gets `--help` and flag-usage coverage automatically, with no per-command test to write.

### Shared Test Utilities (`tests/testutil/`)

Reusable helpers live under `tests/testutil/`, used across the unit test suite:

- `setup.go` — `InitializeTestMode()` sets `ui.TestMode` to suppress logo output in tests; `NewTestMockExecutor()` wraps `executor.NewMockCommandExecutor()`; `CreateStandardTestFlags()` builds a `cluster.FlagContainer` wired with a mock executor and mock k3d manager, pre-configured with responses for `k3d cluster list` / `k3d cluster get`; `CreateIntegrationTestFlags()` builds the same container with real dependencies, for integration tests.
- `cluster.go` — `TestCommandStructure` validates a command's `Use`/`Short`/`RunE`/`Long`; `TestCLICommand` executes a command against captured output and asserts substrings are present.
- `patterns.go` — `TestClusterCommand` runs a standard four-part suite (`Structure`, `Flags`, `CLI`, `Execution`) against any cluster subcommand's factory function, so new cluster commands pick up consistent coverage by calling one helper.
- `assertions.go` — `AssertCommandOutput` is a fluent assertion builder (`NoError()`, `HasError()`, `StdoutContains()`, `StderrContainsAny()`, etc.) built on `testify/assert`.
- `flag_contract.go` — `FlagSpec`/`AssertFlag`/`AssertFlags` freeze a flag's name, shorthand, type, and default value so a silent rename or dropped default fails loudly; `AssertSubcommands` checks a command group exposes exactly the expected subcommand set.
- `command_assertions.go` — security-focused assertions against the **structured** mock command log (`executor.RecordedCommand`, which keeps argv as discrete elements rather than a flattened string): `AssertNoArgContains` (a secret never appears in any argv element — proving credentials travel via env/stdin, not the command line), `AssertNoBashCConcatenation` and `AssertArgIsDiscrete` (guard against shell-string injection via `bash -c`), `AssertNoDeleteOf` (a destructive command never targets a protected resource like `kube-system`), `AssertNoCurlPipeShell` (no `curl | bash` pattern).

### Integration Test Helpers (`tests/integration/common/`)

- `cli_runner.go` — `InitializeCLI()` builds the real `openframe` binary into `build/openframe` (with a cheap "is the binary newer than `main.go`" cache check) and `RunCLI(args...)` executes it, returning a `CLIResult` with `Stdout`, `Stderr`, `ExitCode`, and helpers like `Success()`, `Failed()`, `Output()`, `ErrorMessage()`.
- `cluster_management.go` — real k3d cluster lifecycle: `CreateTestCluster`, `DeleteTestCluster`, `ClusterExists`, `StopTestCluster`, plus `CleanupAllTestClusters`/`cleanupDockerResources` which sweep leftover k3d-prefixed Docker networks, containers, and registries matching test-ish name patterns (`test`, `integration`, `collision`, `stress`, etc.).
- `dependencies.go` — a `Dependency` type (`Docker`, `K3d`, `Kubectl`, `Helm`) whose `RequireOrSkip` calls `t.Skip` (never a pass) when the tool is unavailable, logging why — so a skipped integration test is visibly distinct from a passing one. `RequireClusterDependencies`, `RequireK8sDependencies`, and `RequireAllDependencies` group the common combinations.

### The CLI Matrix (`cli_matrix_test.go`)

This file deserves special mention: it builds the real binary once per test process (`matrixBin`, memoized with `sync.Once`) and runs it through `runMatrix`, which sets up a **hermetic environment** — isolated `$HOME`/`$USERPROFILE` (a fresh `t.TempDir()`), a `$KUBECONFIG` pointing at a nonexistent file, `OPENFRAME_NO_UPDATE_CHECK=1`, and `OPENFRAME_NO_WSL_FORWARD=1` (so the matrix behaves identically on native Windows, without actually forwarding into WSL2). ANSI escape codes are stripped from captured output before assertions.

`TestCLIMatrix` table-drives dozens of cases across:

- **Happy read-only surface**: `--version`, `--help`, subcommand `--help` listings, shell completion generation (`completion bash|zsh|fish|powershell`), `update rollback` with nothing saved.
- **Unknown surface**: unknown commands/flags fail with a clear message; removed/legacy flags (`--github-branch`, `--deployment-mode`) must fail loudly rather than being silently ignored.
- **Flag/argument validation**: non-numeric `--nodes`, non-bool `--prune`, too many positional args to `bootstrap`, invalid cluster names.
- **Command-level guards that fail fast with no cluster contact**: `app upgrade --ref x --sync` (mutually exclusive), `app uninstall` without `--yes` in non-interactive mode, `app install --context no-such-context` (fails before touching a real cluster).

`TestCLIMatrix_MachineOutputsOnStdout` asserts that script-facing output (`--version`, `completion bash`) lands on stdout, not stderr — piping must work. `TestCLIMatrix_SilentVersion` asserts `--silent` suppresses even the logo banner on a trivial command.

> Anything that needs real external tools (docker, k3d, helm, actual cluster provisioning) deliberately stays **out** of this file and lives in the integration tests / the e2e workflow leg instead — the whole point of the matrix is to be machine-independent by construction.

## Running Tests

All commands below are run from the repository root, where `go.mod` lives.

### Unit Tests

Run the full unit-test suite with the standard Go tool:

```bash
go test ./...
```

Scope to a single package while iterating:

```bash
go test ./cmd/...
go test ./internal/shared/executor/...
go test -run TestExitCode ./...
```

Verbose output, showing each subtest name (useful for the table-driven matrix and the help-matrix sweep):

```bash
go test -v ./...
```

### Race Detection

The mock executor (`internal/shared/executor/mock.go`) guards all shared state with a `sync.Mutex` specifically so it is safe under the race detector — run it when touching anything concurrent:

```bash
go test -race ./...
```

### Building the Real Binary for Matrix/Integration Tests

Several test files (`cli_matrix_test.go`, `main_test.go`, `tests/integration/common/cli_runner.go`) build the actual `openframe` binary via `go build` before invoking it as a subprocess. This happens automatically inside the test run (`matrixBin`, `InitializeCLI`) — no separate manual build step is required to run `go test ./...`.

### Integration Tests

Integration tests that touch a real k3d cluster require Docker, k3d, kubectl, and helm to be installed and running. The helpers in `tests/integration/common/dependencies.go` detect their absence and **skip** (not fail) the test, logging an explanation such as:

```text
SKIPPING (not run): Docker not running — Start Docker daemon to run actual cluster tests.
```

To exercise the integration path locally, ensure Docker is running and k3d/kubectl/helm are on `$PATH`, then run the test packages as usual with `go test`. Expect these tests to take noticeably longer than the unit suite, since they provision and tear down real k3d clusters (`CreateTestCluster`, `DeleteTestCluster`) and sweep Docker resources (`CleanupAllTestClusters`).

### Lint and the Release Gate

The release workflow (`.github/workflows/release.yml`) runs `golangci-lint` and a `make test-unit` gate (covering the root package, `cmd`, `internal`, and `tests/testutil`) before any tag is cut — a failing lint or unit-test gate blocks a release outright. Run equivalent checks locally before opening a pull request:

```bash
go vet ./...
go test ./...
```

## Writing New Tests

### Adding a Unit Test for a Command

Follow the pattern in `cmd/app/app_test.go` and `cmd/root_test.go`:

1. Call `testutil.InitializeTestMode()` (typically in an `init()` or `TestMain`) so `ui.TestMode` suppresses logo/banner output during assertions.
2. Obtain the command under test via its `GetXxxCmd()` factory — per the active review rule `OPENFRAM-003`, every Cobra command group must be returned by a factory function (`GetAppCmd()`, `GetRootCmd()`, etc.), never constructed inline, which is exactly what makes commands easy to pull into a test in isolation.
3. Assert structural properties with `testutil.TestCommandStructure` or by hand (`cmd.Use`, `cmd.Short`, `cmd.Long`, `cmd.RunE`).
4. For an executing scenario, use `testutil.TestCLICommand(t, cmd, args, expectErr, wantSubstrings...)`, which captures combined output via `cmd.SetOut`/`cmd.SetErr` and checks it against an error expectation and substring list.

Example shape (mirroring `cmd/app/app_test.go`):

```go
package app

import (
	"testing"

	"github.com/flamingo-stack/openframe-cli/tests/testutil"
	"github.com/stretchr/testify/assert"
)

func init() {
	testutil.InitializeTestMode()
}

func TestChartRootCommand(t *testing.T) {
	cmd := GetAppCmd()
	assert.Equal(t, "app", cmd.Name())
	assert.NotEmpty(t, cmd.Short)
	assert.NotEmpty(t, cmd.Long)
}
```

### Testing Cluster Subcommands

For a cluster subcommand, prefer `testutil.TestClusterCommand`, which runs a full `Structure`/`Flags`/`CLI`/`Execution` suite from a single call — supply the command name, its factory function, and optional setup/teardown callbacks. This is the pattern to copy for any new `cmd/cluster/*.go` subcommand so it inherits the same baseline coverage other cluster commands already get.

Use `testutil.CreateStandardTestFlags()` to get a `cluster.FlagContainer` pre-wired with a `MockCommandExecutor` (already configured to answer `k3d cluster list` with an empty JSON array and `k3d cluster get` with a "not found" failure) — this keeps unit tests for cluster logic from ever shelling out to real `k3d`.

### Freezing a Flag or Subcommand Contract

When a command's flags or subcommand list are part of its public, user-facing surface, lock them down with `tests/testutil/flag_contract.go`:

```go
testutil.AssertFlags(t, cmd, []testutil.FlagSpec{
	{Name: "verbose", Shorthand: "v", Type: "bool", Default: "false"},
})
testutil.AssertSubcommands(t, parentCmd, "create", "delete", "list", "status", "use", "cleanup")
```

`cmd/contract_test.go` and `cmd/help_matrix_test.go` already do this for the root command and for every command in the tree — extend `cmd/contract_test.go`-style tests rather than writing a parallel contract check elsewhere.

### Testing Command Execution Without Real Tools

Every shelled-out command (Docker, k3d, Helm, Terraform, gcloud, AWS CLI) goes through the `executor.CommandExecutor` abstraction specifically so it is mockable. When writing a test that needs to assert *how* a command is built (not just what it returns), use `internal/shared/executor.MockCommandExecutor` and the structured assertions in `tests/testutil/command_assertions.go`:

```go
mock := executor.NewMockCommandExecutor()
mock.SetResponse("helm upgrade", &executor.CommandResult{ExitCode: 0, Stdout: "ok"})

// ... exercise the code under test with mock wired in ...

cmds := mock.Commands() // structured log: Name, Args ([]string), Env, Stdin
testutil.AssertNoArgContains(t, cmds, secretToken)
testutil.AssertArgIsDiscrete(t, cmds, "--context")
```

Prefer `mock.Commands()` (the structured `[]executor.RecordedCommand` log) over the flattened `mock.GetExecutedCommands()` whenever a test needs to prove something about individual argv elements — the flattened string cannot distinguish a literal argument from shell metacharacters injected into a concatenated string, which is exactly the class of bug `AssertNoBashCConcatenation` and `AssertNoCurlPipeShell` guard against.

### Conventions to Follow

A few conventions are visible across the existing suite and should carry into new tests:

- **Skip, don't silently pass, when a real dependency is missing.** Follow `tests/integration/common/dependencies.go`'s pattern: call `t.Skip` with a clear message, and log why via `t.Logf`, rather than asserting nothing and returning green.
- **Keep unit tests hermetic.** `cli_matrix_test.go` isolates `$HOME`, `$KUBECONFIG`, and disables update checks and WSL forwarding via environment variables for every invocation — new subprocess-based tests should do the same rather than touching the developer's real home directory or kube context.
- **New commands get help-matrix coverage for free.** Because `cmd/help_matrix_test.go` walks the whole command tree via `GetRootCmd(...).Commands()` recursively, a newly added command with a non-empty `Short` and flag usage strings is automatically covered by `TestEveryCommand_HelpWorks` and `TestEveryCommand_HasShortAndFlagUsages` — no new test file is needed just for help text, but the command **must** set those fields or the sweep will fail.
- **Destructive commands need an explicit positional-argument guard.** Per the active review rule `OPENFRAM-009-8`, any command that targets a cluster via a flag (e.g. `--context`) must reject stray positional arguments with a `noPositionalArgs`-style validator (see `cmd/app/app.go`) naming the correct flag — write a test asserting the rejection, not just the happy path, for any new command following this pattern.
- **Preserve exit codes.** Per `OPENFRAM-005`, a failing external command must surface its real exit code through `*executor.CommandError`, not collapse to a generic `1`. `main_test.go`'s `TestExitCode` is the reference test for this behavior — extend it, or mirror its pattern, for any new error path that wraps a `CommandError`.

## Coverage Requirements

There is no `go test -cover` threshold or coverage-enforcing CI step named in the available workflow material — `.github/workflows/release.yml` gates a release on `golangci-lint` passing and on `make test-unit` (root package, `cmd`, `internal`, `tests/testutil`) succeeding, not on a numeric coverage percentage.

In practice, coverage is enforced structurally rather than by a percentage gate:

- **`cmd/help_matrix_test.go`** guarantees every command and every locally-declared flag in the entire tree has `--help` support and a non-empty usage string — this is a coverage floor that grows automatically as commands are added, and fails the build (`t.Fatalf`) if the tree shrinks below 15 commands, catching an accidental command-tree regression.
- **`cmd/contract_test.go`** and the `tests/testutil/flag_contract.go` helpers freeze the exact flag and subcommand surface for the root command and for cluster commands — any unintentional drift (a renamed flag, a changed default, a removed subcommand) is caught even without a line-coverage number attached.
- **`cli_matrix_test.go`** is the closest thing to an end-to-end coverage net for argument parsing and fail-fast guards, and is designed to run on every change with zero external dependencies, so it is cheap to keep comprehensive.

When adding new user-facing surface (a new command, a new flag, a new guard), the expectation set by the existing suite is: add it to the relevant `*_test.go` beside the code, let the help matrix pick up its help text automatically, and if it is destructive or security-sensitive (shelling out, handling secrets, deleting resources), add a corresponding `tests/testutil/command_assertions.go`-style check against the mock executor's structured command log rather than relying on manual review alone.

For the deployment-side architecture this CLI provisions and the services it talks to (ArgoCD, Helm, Kubernetes), see `../architecture/README.md`. For environment and local setup needed before running the integration tests described above, see `../setup/environment.md` and `../setup/local-development.md`. For the repository's security-relevant review rules referenced above (argument handling, exit codes, error wrapping), see `../security/README.md`.
