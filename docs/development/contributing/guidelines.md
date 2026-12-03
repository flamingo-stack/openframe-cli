# Contributing Guidelines

OpenFrame CLI (`openframe`) is the Go-based command-line tool that provisions Kubernetes clusters (locally via k3d, or in the cloud via GKE/EKS through Terraform) and deploys the OpenFrame platform onto them using ArgoCD's app-of-apps pattern. This document describes how to propose, style, and submit changes to this repository, [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli).

> **Note on issue tracking:** This project does not use GitHub Issues or GitHub Discussions. Questions, proposals, and bug reports are handled on the [OpenMSP Slack community](https://www.openmsp.ai/) ([join here](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)). Open a pull request directly for code changes; use Slack for discussion before investing in a larger change.

The platform's application code (the charts and services OpenFrame CLI deploys) lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository. Per the organization's dependency graph, this CLI publishes a single Go module artifact (`github.com/flamingo-stack/openframe-cli`) and currently has no recorded upstream dependencies or downstream consumers — it is a standalone binary, not a library consumed elsewhere in the organization.

## Before You Start

- Read `../architecture/README.md` for how the CLI's packages fit together before touching `internal/` or `cmd/`.
- Read `../setup/environment.md` and `../setup/local-development.md` to get a working toolchain and local cluster before making changes.
- Read `../testing/README.md` for how unit and integration tests are organized and run.
- Check `../security/README.md` before touching anything in `internal/shared/selfupdate/`, `internal/shared/download/`, or command-execution paths (`internal/shared/executor/`).

## Code Style and Conventions

### Formatting and Linting

All Go code is linted with `golangci-lint` using the configuration in `.golangci.yml` (golangci-lint v2). The enabled linter set is the "standard" default group (`errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`) plus:

- **`gosec`** — security static analysis, run with the full default rule set (no exclusions). This specifically targets subprocess construction (G204), file-path handling (G304), file permissions (G306), and unverified downloads (G107) — recurring risk areas in a CLI that shells out to Docker, k3d, Helm, Terraform, and downloads pinned binaries.
- **`bodyclose`** — flags unclosed HTTP response bodies.
- **`errorlint`** — flags incorrect error-wrapping/comparison patterns.
- **`misspell`** — catches common misspellings in comments and strings.

`govet` runs with `enable-all: true`, excluding only `fieldalignment` (noise) and `shadow` (too noisy for this codebase currently). Test files (`_test.go`) are exempted from `errcheck` and `gosec`, since they legitimately ignore some errors and use weak crypto/fixtures.

Run the linter locally before opening a pull request:

```bash
golangci-lint run ./...
```

The `release.yml` workflow's `Gate: lint` step runs this same linter against every release build (via `golangci/golangci-lint-action`), so a lint failure blocks a release even if it does not block CI on your branch — fix it before merging.

### Organization-Specific Go Conventions

The following conventions are enforced by the organization's active code-review rules for this repository. They are judged automatically on pull requests, so following them up front avoids review churn:

| Convention | What It Means |
|---|---|
| **Disambiguating import aliases** | When importing two packages from within `github.com/flamingo-stack/openframe-cli` that collide on their last path segment (e.g. two packages both named `config`, `ui`, or `errors`), alias each import with a camelCase name that encodes the owning subsystem — e.g. `sharedErrors`, `chartServices`, `uiCluster`, `utilTypes`. A bare last-segment name is acceptable only when there is no ambiguity in that file. |
| **Service struct + constructor** | Every service type in `internal/**` is an unexported-field struct (exported name, e.g. `Service`, `ClusterService`) instantiated only through a `New<Name>` (or `New<Name>Service`) constructor returning a pointer. Direct struct literals of service types must not appear outside the constructor. External dependencies (executors, sub-services) are injected as constructor parameters, not derived internally. |
| **Cobra command factories** | Every command group under `cmd/**` is wired in through a `Get<Group>Cmd()` (exported) or `get<Sub>Cmd()` (unexported, for leaf commands) factory function. The root command never constructs a `cobra.Command` literal inline for a subcommand. |
| **`PersistentPreRunE` must call `ui.ApplyGlobalOutputFlags`** | Cobra only runs the *closest* ancestor's `PersistentPreRunE`. Any command group (`app`, `cluster`, etc.) that defines its own must call `ui.ApplyGlobalOutputFlags(cmd)` as its first action, or `--verbose`/`--silent` silently stop working for that entire subtree. |
| **`AlreadyHandledError` for displayed errors** | Once an error has been printed to the terminal (typically via `sharedErrors.HandleGlobalError`), the function must return (or wrap) `*sharederrors.AlreadyHandledError`. `main.go` unwraps this sentinel with `errors.As` to avoid printing the same error twice. |
| **Preserve external exit codes** | When a shelled-out binary (helm, k3d, terraform) fails, the error must be returned as, or wrappable to, `*executor.CommandError`, which carries the original exit code through `main`'s `exitCode()` unwrapping. Do not collapse a specific exit code to a generic `1`. |
| **No raw `fmt.Print*` for user-facing output** | All user-visible output goes through `pterm` printers (`pterm.Success`, `pterm.Info`, `pterm.Warning`, etc.) or helpers in `internal/shared/ui`. Raw `fmt.Println`/`fmt.Printf` to stdout bypasses `--silent`, `--plain`, and the pterm writer redirection the tests rely on. `fmt.Fprintf(os.Stderr, ...)` remains acceptable for `main`'s own error path and the post-command self-update notice. |
| **Spinners only for k3d** | Cloud operations (EKS/GKE) stream per-resource progress lines from the Terraform engine; a spinner's in-place redraw garbles that output. Spinners are only started when `config.Type == models.ClusterTypeK3d` (and UI is not suppressed) — cloud paths use plain `pterm.Info.Printf` lines instead. |
| **Reject stray positional args** | Commands that target a cluster via a flag (e.g. `--context`) must explicitly reject positional arguments with a validator that names the correct flag, rather than relying on cobra's default `ArbitraryArgs`. This matters most for destructive commands such as `app uninstall`, where a silently-ignored stray argument could target the wrong cluster. |
| **Version metadata as package-level vars** | `-ldflags -X` can only set package-level `string` vars, never struct fields. `version`, `commit`, and `date` in `cmd/root.go` must stay plain package-level `var` strings, or release binaries silently report `"dev"` and self-update breaks. |
| **Integration test build tag** | Any test that creates real k3d clusters or runs real external binaries must start with `//go:build integration` and live under `tests/integration/`. `make test-unit` excludes that tree; `make test-integration` adds `-tags integration`. |

> These rules are enforced by the organization's automated code reviewer (Flamingo Code Review) on every pull request. A finding against one of them should be treated as a required fix, not a suggestion, unless there is a documented, narrow exception.

### General Go Practices

- Wrap errors at call boundaries with a short, lowercase context string: `fmt.Errorf("<context>: %w", err)`. A bare `return err` at a boundary where context would help the next reader is discouraged.
- Keep domain logic inside the `internal/` packages described in `../architecture/README.md`; `cmd/` packages should stay thin, delegating to the corresponding `Service`.
- All shelled-out commands (Docker, k3d, Helm, Terraform, gcloud, AWS CLI) go through the `executor.CommandExecutor` abstraction (`internal/shared/executor/executor.go`), which keeps them mockable in tests — do not call `os/exec` directly from command or service code.
- Binaries the CLI downloads (k3d, Helm, mkcert, Terraform, infracost) must stay pinned to exact versions and checksum-verified via `internal/shared/download/`, never fetched with an unverified pattern.

## Branch Naming and PR Process

### Branches

- `main` is the default, protected branch. Releases (`release.yml`) only run from `main`; the self-updater's cosign identity is pinned to `release.yml@refs/heads/main` (`internal/shared/selfupdate/cosign.go`), so a release built from any other ref would fail signature verification for every user.
- The automated documentation pipeline uses the `code-documentation/` branch prefix for its own pull requests; avoid naming a feature branch with that prefix.
- Branches with no commits for 60 days are deleted automatically by the scheduled `cleanup.yml` workflow, except `main` and `develop`, and except any branch with an open pull request. Keep a branch active (or its PR open) if you intend to return to it.
- Name feature branches descriptively around the change they carry (for example, a short slug describing the fix or feature area) so reviewers and the stale-branch cleanup job can tell active work apart from abandoned branches at a glance.

### Opening a Pull Request

1. Fork or branch from `main`, make your change, and run the local checks described in `../testing/README.md` (`make test-unit` at minimum) before pushing.
2. Run `golangci-lint run ./...` locally; it mirrors the `Gate: lint` step that blocks releases.
3. Open the pull request against `main` at [github.com/flamingo-stack/openframe-cli/pulls](https://github.com/flamingo-stack/openframe-cli/pulls).
4. Describe the change, the motivation, and any manual verification performed (for example, which cluster type — k3d, EKS, or GKE — you exercised). Since there are no GitHub Issues to link, give the PR description enough context to stand alone.
5. [`.github/CODEOWNERS`](https://github.com/flamingo-stack/openframe-cli/blob/main/.github/CODEOWNERS) assigns `@flamingo-stack/devops-engineers` as owners of the entire repository (last-match-wins), so a review request routes to that team automatically.
6. The automated reviewer (Flamingo Code Review) evaluates the diff against the active rule catalog, including the organization-specific conventions listed above. Address `error`-severity findings before requesting human re-review; `warn`/`info` findings should be considered but may be judgment calls.
7. A repeat review pass can be requested by commenting `@flamingo-review` on the pull request (or `@flamingo-review full` to re-read the whole cumulative diff rather than just the delta since the last pass). The on-demand `flamingo-review` label in the sidebar does the same thing.
8. Once approvals are in and checks pass, merge via the repository's configured merge method. Do not merge your own pull request without the required review from a code owner.

### What a PR Should Contain

- Keep pull requests focused on one logical change; large, unrelated changes are harder to review and more likely to need the fork-edit sentinel conventions re-litigated.
- If your change touches a file shared with any synced upstream project, confirm the fork-edit sentinel convention applicable to that area is respected (see `../architecture/README.md` for which parts of the codebase are fork-specific versus shared).
- Update or add tests alongside the behavior change — see "Review Checklist" below and `../testing/README.md`.
- Do not hand-edit generated workflow files (for example `.github/workflows/flamingo-code-review.yml`, which is generated by the Flamingo hub and is byte-identical across every reviewed repository); changes to pipeline-managed files should go through the owning process instead of a direct edit.

## Commit Message Format

Releases are driven entirely by [Conventional Commits](https://www.conventionalcommits.org/) through `semantic-release`, configured in `.releaserc.yml` and run from the `release.yml` workflow. The commit type on `main` determines the next version automatically:

| Commit Prefix | Effect |
|---|---|
| `fix: ...` | Patch release (`x.y.Z`) |
| `feat: ...` | Minor release (`x.Y.z`) |
| Any type with a `BREAKING CHANGE:` footer (or `!` after the type) | Major release (`X.y.z`) |
| `chore:`, `docs:`, `refactor:`, `test:`, `ci:`, etc. | No release triggered by themselves |

Because `semantic-release` resolves the next version purely from the commit history since the last tag, an accurate, correctly-prefixed commit message is not just style — it directly determines whether (and how) a release ships. A dispatch of the `release.yml` workflow with no release-worthy commits since the last tag is a clean no-op.

Guidelines:

- Use the imperative mood in the summary line (`fix: handle missing kubeconfig`, not `fixed` or `fixes`).
- Keep the summary line concise; put additional detail in the commit body.
- Use a `BREAKING CHANGE:` footer (blank line, then `BREAKING CHANGE: <description>`) whenever a change alters a documented CLI flag, command behavior, or output contract in a way that is not backward compatible.
- Squash or organize commits so that the merged history on `main` reflects meaningful, correctly-typed units of work — the release tooling reads every commit since the last tag, so noisy or mis-typed commits can trigger an unintended version bump.

## Review Checklist

Before requesting review, and again before approving, verify:

- [ ] **Builds and lints clean.** `golangci-lint run ./...` passes with the repository's `.golangci.yml` configuration, including `gosec` findings on any new subprocess calls, file-path handling, file permissions, or download logic.
- [ ] **Unit tests pass.** `make test-unit` succeeds locally (see `../testing/README.md` for the full command set and what it excludes).
- [ ] **Integration tests are correctly tagged.** Any new test that spins up a real k3d cluster or runs real external binaries starts with `//go:build integration` and lives under `tests/integration/`, so it is excluded from `test-unit` and only runs under `test-integration` (`-tags integration`).
- [ ] **No raw `fmt.Print*` for user-facing output.** New output goes through `pterm` or `internal/shared/ui`, preserving `--silent`/`--plain` behavior.
- [ ] **Exit codes and error handling are preserved.** Errors from shelled-out tools remain (or wrap) `*executor.CommandError` with the original exit code; errors already printed to the user are wrapped as `*sharederrors.AlreadyHandledError` before returning to `main`.
- [ ] **Service and command structure conventions are followed.** New domain logic lives in a `Service`/`<Domain>Service` struct built via a `New<Name>(Service)` constructor; new command groups are wired through a `Get<Group>Cmd()`/`get<Sub>Cmd()` factory rather than an inline `cobra.Command` literal.
- [ ] **`PersistentPreRunE` overrides call `ui.ApplyGlobalOutputFlags`.** Any command group defining its own hook calls it first, so global `--verbose`/`--silent` flags keep working.
- [ ] **Spinner usage is restricted to k3d.** Any new long-running cloud (EKS/GKE) operation uses `pterm.Info.Printf` rather than a spinner, since Terraform's streamed progress lines would otherwise be garbled.
- [ ] **Import aliases avoid ambiguity.** Any new import of a same-named package from elsewhere in the module (`config`, `ui`, `errors`, etc.) carries a camelCase, subsystem-encoding alias.
- [ ] **Destructive commands validate their inputs.** Commands that target a cluster via a flag (such as `app uninstall`) reject stray positional arguments with a clear, flag-naming error rather than silently ignoring them.
- [ ] **Downloaded binaries stay pinned and verified.** Any change touching `internal/shared/download/` keeps exact version pins and checksum verification intact.
- [ ] **Self-update and signing paths are untouched or carefully reviewed.** Changes near `internal/shared/selfupdate/` (especially `cosign.go`) must not break the `release.yml@refs/heads/main` signing identity contract or the rollback path.
- [ ] **Commit messages are Conventional-Commits-compliant** and correctly typed (`fix`, `feat`, `BREAKING CHANGE`, or a non-releasing type), since `semantic-release` computes the next version directly from them.
- [ ] **Documentation is updated where behavior changes** — command flags, output formats, or prerequisites documented in `../../getting-started/` or `../architecture/README.md` should reflect the new behavior.

## Where to Get Help

For questions about a change in progress, proposing a larger feature, or anything that would normally be a GitHub Discussion, use the [OpenMSP Slack community](https://www.openmsp.ai/) rather than opening a GitHub Issue. For environment setup problems, check `../setup/environment.md` and `../setup/local-development.md` first; for how the pieces of the CLI fit together, start from `../architecture/README.md` and `../../reference/architecture/overview.md`.
