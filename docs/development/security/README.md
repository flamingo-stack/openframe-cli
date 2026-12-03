
# Security

OpenFrame CLI (`github.com/flamingo-stack/openframe-cli`) is a standalone Go binary that provisions Kubernetes clusters (k3d locally, EKS/GKE in the cloud via Terraform) and deploys the OpenFrame platform onto them through ArgoCD. It runs with the operator's own cloud and Kubernetes credentials, shells out to Docker/k3d/Helm/Terraform/gcloud/AWS CLI, and downloads and self-updates its own binary from GitHub Releases. Because of that blast radius — it can create cloud infrastructure, read kubeconfigs, and replace its own executable — security here is mostly about **not leaking the credentials it is handed**, **verifying everything it downloads or executes**, and **failing safely** when a command it shells out to goes wrong.

This document describes the security-relevant patterns actually implemented in this repository: how it authenticates to Git/cloud/Kubernetes, how it avoids writing secrets to disk, how it validates input before shelling out, known risk areas and their mitigations, how the organization's review rules apply to security-sensitive code here, and how environment variables and secrets are handled.

> For how the organization as a whole handles vulnerability reports, supported versions, and disclosure timelines, see `SECURITY.md` at the root of this repository. Report any vulnerability you find to **security@flamingo.run** — never as a public GitHub issue, pull request or community post, per that policy.

## Table Of Contents

- [Authentication and Authorization Patterns](#authentication-and-authorization-patterns)
- [Data Encryption and Secure Storage](#data-encryption-and-secure-storage)
- [Input Validation and Sanitization](#input-validation-and-sanitization)
- [Common Security Vulnerabilities and Mitigations](#common-security-vulnerabilities-and-mitigations)
- [Security Testing and Code Review Guidelines](#security-testing-and-code-review-guidelines)
- [Environment Variables and Secrets Management](#environment-variables-and-secrets-management)

## Authentication and Authorization Patterns

OpenFrame CLI does not implement its own identity system. It is a thin, credential-forwarding client on top of three external identity providers, and its job is to drive their official login flows correctly rather than reimplement authentication:

| Target | Mechanism | Where |
|---|---|---|
| Git (chart repository clone) | HTTP Basic Auth, token-as-password | `internal/chart/providers/git/auth.go` |
| Google Cloud (GKE) | `gcloud auth login` / `gcloud auth application-default login` | `internal/cluster/discovery/auth.go` |
| AWS (EKS) | AWS CLI / SDK credential chain | `internal/cluster/prerequisites/aws/aws.go`, `internal/cluster/providers/eks/` |
| Kubernetes clusters | kubeconfig / `rest.Config` resolution | `internal/k8s/accessor.go`, `internal/k8s/contexts.go`, `internal/k8s/restconfig.go` |

### Git Authentication Without Leaking The Token

`internal/chart/providers/git/auth.go` is the clearest example of the pattern this CLI follows for every credential it touches. When cloning the OpenFrame chart repository from `flamingo-stack/openframe-oss-tenant`, a private fork's clone URL may embed a personal access token as userinfo (`https://<token>@host/...`). `extractGitAuth` parses that URL, separates the token from the clean URL, and `buildAuth` hands the token to go-git as an **in-memory** `githttp.BasicAuth` value — never re-embedded in a URL string, never written to argv, never written to a credentials file on disk. The file's own comment states the reasoning directly:

> "Keeping the token OUT of the URL is what keeps it off the process command line and out of any on-disk file ... it is handed to go-git only via an in-memory HTTP basic-auth method ... so it never appears in argv (visible to `ps`/`/proc/<pid>/cmdline`), in a credentials file, nor in process/error output."

The same file also defines `maskToken`, which replaces every occurrence of the token in a string with `***` before that string is logged or shown to the user — a last line of defense in case the token ends up in an error message from go-git itself. `GitTokenUser` (`"x-access-token"`) is the single conventional username constant used wherever a GitHub PAT is presented, kept in one place rather than duplicated across call sites.

In practice, OpenFrame CLI only supports the OSS deployment, which clones a **public** repository and needs no credentials at all — `ConfigurationValidator.ValidateConfiguration` in `internal/chart/services/validation.go` says so explicitly ("The CLI supports only the OSS (oss-tenant) deployment, which deploys from a public repository and requires no credentials, so there is nothing to validate"). The token-handling path in `auth.go` exists for the private-repository case and is exercised defensively even though the default flow never needs it.

### Cloud Authentication Flows

`internal/cluster/discovery/auth.go` implements `AuthFlow`, the login flow every GKE-touching command goes through before Terraform or `gcloud` commands run against a cluster:

1. `AuthStatus` is checked first (`CLIMissing`, `NotAuthenticated`, or authenticated).
2. In an **interactive** session, the user is asked for consent (`f.confirm`) before any browser-based login is launched — the CLI never launches a login flow silently.
3. In a **non-interactive** session (CI/automation), it never prompts; it returns an actionable error instead (`"gcloud is not authenticated — run 'gcloud auth login'"`).
4. `hasFreshLogin` deliberately calls `gcloud auth print-access-token --quiet` rather than trusting `gcloud auth list`, because the comment notes that an expired account is still reported as `ACTIVE` by `list` — the CLI forces a real token refresh to catch expiry early, with a clear hint, instead of surfacing a raw `gcloud`/Terraform error later.
5. When Terraform needs Application Default Credentials (`requireADC`), `hasADC` probes for them separately and triggers `gcloud auth application-default login` only if missing.

The equivalent AWS path (EKS) relies on the AWS CLI/SDK's own credential chain rather than OpenFrame CLI managing AWS secrets itself; see `internal/cluster/prerequisites/aws/aws.go` and `internal/cluster/discovery/eks.go` for how cluster discovery authenticates against the account the operator's AWS CLI is already configured for.

### Kubernetes Access Is Read-Mostly and Context-Aware

`internal/k8s/` resolves a `rest.Config` from the operator's existing kubeconfig/context rather than minting or storing its own credentials. `internal/k8s/accessor.go` is explicitly described as performing **read-only cluster inspection** — health checks, resource sufficiency, context resolution — which keeps the blast radius of a misconfigured context limited for status/diagnostic commands.

Because the CLI acts directly on whatever cluster the current kube-context points to, `cmd/app/app.go` enforces a `noPositionalArgs` guard on every `app` subcommand (`install`, `upgrade`, `status`, `access`, `uninstall`). Its comment explains why this matters as an authorization-adjacent control:

> "Without it cobra defaults to ArbitraryArgs, and `openframe app status my-eks` silently ran against whatever the current kube-context happened to be — for uninstall, destructively so."

The fix requires targeting a different cluster explicitly via `--context`, rather than accepting a stray positional argument that looks like a target but is silently ignored. `ui.ShowContextHeader()`, called from the same `PersistentPreRunE`, prints the current kube-context as "the cheapest guard against installing onto the wrong cluster" before any destructive subcommand runs.

```mermaid
sequenceDiagram
    participant User
    participant CLI as cmd/app
    participant Auth as discovery.AuthFlow
    participant Cloud as gcloud / AWS CLI
    participant K8s as internal/k8s
    participant Cluster as Kubernetes API

    User->>CLI: openframe app install --context my-gke
    CLI->>CLI: noPositionalArgs check
    CLI->>Auth: Ensure(ctx, requireADC)
    Auth->>Cloud: AuthStatus / print-access-token
    alt not authenticated, interactive
        Auth->>User: confirm browser login?
        Auth->>Cloud: gcloud auth login
    else not authenticated, non-interactive
        Auth-->>CLI: actionable error, no prompt
    end
    CLI->>K8s: resolve rest.Config for context
    K8s->>Cluster: read-only health check
    CLI->>Cluster: ArgoCD + app-of-apps install
```

## Data Encryption and Secure Storage

OpenFrame CLI does not operate its own data store or database, so "encryption at rest" in the traditional sense does not apply to it the way it would to a backend service. The security-relevant storage concerns here are instead: credentials in memory vs. on disk, checksum/signature verification of downloaded artifacts, and TLS for outbound network calls.

### Credentials Stay In Memory, Not On Disk

As described above, `internal/chart/providers/git/auth.go` is the canonical example: a Git PAT is parsed out of a URL, used to build an in-memory `githttp.BasicAuth`, and never serialized to a credentials file, environment dump, or log line in cleartext. The same discipline is expected of any new code that handles a secret: hold it in a local variable scoped as narrowly as possible, pass it through typed parameters rather than global state, and mask it (see `internal/shared/redact/redact.go` below) before it can reach any output stream.

### Checksum and Signature Verification Of Downloaded Binaries

The CLI downloads several third-party binaries at runtime — k3d, Helm, mkcert, Terraform, infracost — rather than requiring the operator to install them manually. `internal/shared/download/verify.go` defines `VerifyChecksum(data []byte, wantHex string)`, called from `Downloader.FetchVerified`, which is the single gate every downloaded artifact passes through before it is written to disk or executed. `internal/shared/download/pins.go` pins each tool to an exact version rather than "latest," so a download's checksum can be checked against a known-good value instead of trusting whatever a mutable "latest" tag currently resolves to.

The architecture overview is explicit about why this matters: binaries are "pinned to exact versions and checksum-verified before use — never via an unverified `curl | bash` pattern." The CLI's own self-update path (`internal/shared/selfupdate/`) goes one step further: `internal/shared/selfupdate/cosign.go` verifies the downloaded release binary's signature using Sigstore/cosign keyless verification before `internal/shared/selfupdate/update.go` replaces the running executable, and `internal/shared/selfupdate/rollback.go` provides an offline path back to the previous binary if an update is bad.

```mermaid
flowchart LR
    Release["GitHub Releases"] --> Fetch["download.Downloader.FetchVerified"]
    Fetch --> Checksum["download.VerifyChecksum"]
    Checksum -->|mismatch| Abort["abort, no write to disk"]
    Checksum -->|match| Pins["pinned version written to disk"]
    SelfUpdate["selfupdate.Updater"] --> CosignCheck["cosign.go signature verification"]
    CosignCheck -->|fails| Rollback["rollback.go: keep previous binary"]
    CosignCheck -->|passes| Replace["replace running binary"]
```

### No Local Secret Store

OpenFrame CLI does not maintain its own secrets vault, keychain integration, or encrypted local store. It relies entirely on the credential stores already managed by the tools it shells out to — the operator's `gcloud` and AWS CLI configuration, their kubeconfig, their Git credential helper. This is a deliberate scope boundary: adding a new local secret store would be a significant security surface increase and is not a pattern present anywhere in the current codebase.

## Input Validation and Sanitization

Because this CLI's primary job is to construct and run external commands (`docker`, `helm`, `k3d`, `terraform`, `gcloud`, `aws`) and to generate configuration files that those tools then execute, the most important "input validation" category here is **preventing injected arguments from becoming injected commands.**

### Fixed Argument Vectors, No Shell Interpolation

`internal/cluster/discovery/auth.go`'s `runLogin` function builds the `gcloud auth login` invocation directly with `os/exec.CommandContext`, with an explicit `#nosec G204` annotation and the justification inline: **"fixed argv assembled by this package, no user input."** This is the pattern the codebase follows throughout: command arguments are built as a `[]string` slice from known, internally-constructed values — never by formatting user input into a shell string and invoking a shell interpreter. `internal/shared/executor/executor.go`'s `CommandExecutor` abstraction (and its `mock.go` counterpart used in tests) is the single chokepoint through which every shelled-out command passes, which makes this pattern auditable in one place rather than scattered across call sites.

### Terraform Variables Are Typed, Not String-Templated

The Terraform root modules in `internal/cluster/providers/eks/templates/main.tf` and `internal/cluster/providers/gke/templates/main.tf` declare every input as a typed Terraform `variable` (`cluster_name`, `region`, `instance_type`, `min_nodes`, etc.) with explicit defaults. The CLI's `internal/cluster/providers/terraform/` package writes these as `terraform.tfvars.json` rather than interpolating user-supplied strings directly into `.tf` source — keeping cluster names, instance types, and node counts as data passed to Terraform's own typed variable system rather than as text injected into HCL.

### Exact-Pin Dependency Versions As A Form Of Input Control

The EKS Terraform template pins module versions exactly (`terraform-aws-modules/eks/aws` at `21.24.1`, `terraform-aws-modules/vpc/aws` at `6.6.1`) rather than using a floating constraint. The template's own comment explains the security/stability reasoning: a floating `"~> 21.0"` constraint once resolved to a new minor version whose changed defaults broke cluster creation three separate ways — no bootstrapped addons, an IMDS hop limit of `1` that cut off the EBS CSI driver's metadata access, and a gated `kubernetes_version` data source. Pinning exactly is treated here as a supply-chain control: nothing about what gets applied to the operator's cloud account changes without a deliberate version bump reviewed by a human.

### Preflight and Configuration Validation

`internal/chart/services/validation.go`'s `ConfigurationValidator.ValidateConfiguration` runs before a non-interactive chart install proceeds, and `internal/chart/services/preflight.go` performs preflight checks ahead of `InstallChartsWithConfigContext`. `cmd/app/app.go`'s `noPositionalArgs` (described above under authorization) is itself a form of input validation: it rejects any stray positional argument instead of silently accepting it as a no-op, closing a class of "did what I typed but not what I meant" bugs that would otherwise run a destructive command against the wrong target.

## Common Security Vulnerabilities and Mitigations

The table below maps the vulnerability classes relevant to a CLI that shells out, downloads binaries, and self-updates, to the concrete mitigation present in this repository.

| Vulnerability Class | Risk In This CLI | Mitigation In This Repository |
|---|---|---|
| Command injection | User-controlled cluster names / refs reaching a shell | Argument slices built internally (`#nosec G204` sites document "fixed argv, no user input"); `executor.CommandExecutor` as the single execution chokepoint |
| Credential leakage via argv/logs | Git PAT, cloud tokens appearing in `ps`, process error output, or logs | `internal/chart/providers/git/auth.go` keeps the token in memory only; `maskToken` redacts it from any string it might appear in; `internal/shared/redact/redact.go`'s `Redact` function is called from `helm.HelmManager.InstallArgoCDWithProgress` and `executor.RealCommandExecutor.ExecuteWithOptions` to scrub output before it is shown |
| Unverified binary downloads (supply-chain) | A compromised or tampered k3d/Helm/Terraform/mkcert/infracost binary | `download.VerifyChecksum`, called from `Downloader.FetchVerified`, checked against pinned-version checksums before any binary is written to disk |
| Unverified self-update (supply-chain) | A malicious or corrupted release binary replacing the CLI itself | `internal/shared/selfupdate/cosign.go` performs Sigstore/cosign keyless signature verification before `update.go` installs a new binary; `rollback.go` provides a safe path back |
| Silent command failure / exit-code loss | A failed `helm`/`terraform`/`k3d` call reported to the OS as a generic success or generic failure | `main.go`'s `exitCode` unwraps `executor.CommandError` to preserve the exact exit code, per rule `OPENFRAM-005` below |
| Retrying a destructive operation that should not be retried | Blind substring-based retry re-running an already-partially-applied install | `internal/shared/errors/retry_policy.go` defines a `NonRetryableError` marker that wins over every other signal, specifically because "an app-wait failure embeds pod logs and events, whose content routinely contains transient-looking phrases ... retrying it would reinstall an already-installed ArgoCD" |
| Acting on the wrong cluster | A stray positional argument silently targeting the current kube-context instead of the intended one | `cmd/app/app.go`'s `noPositionalArgs` rejects it explicitly and names `--context` as the correct mechanism; `ui.ShowContextHeader()` prints the active context before any destructive subcommand |
| Terraform drift from unreviewed upstream module changes | A floating module version constraint silently changing cluster behavior (networking, addons, IMDS hop limit) on the next `create` | Exact version pins in `internal/cluster/providers/eks/templates/main.tf` / `internal/cluster/providers/gke/templates/main.tf`, bumped deliberately with a full create/delete pass re-run |
| Project-scope Terraform state collisions | Multiple cluster workspaces in a shared GCP project fighting over the same `google_project_service` resource and each planning its removal on destroy | The GKE template deliberately does **not** manage project API enablement as a Terraform resource; it is enabled by the CLI once, outside any per-cluster workspace |
| Cloud nodes with unintended public exposure | GKE nodes with external IPs violating `constraints/compute.vmExternalIpAccess` org policy | `enable_private_nodes = true` / `enable_private_endpoint = false` in the GKE template, with Cloud NAT for egress |

### Error Handling As A Security Property

`internal/shared/errors/retry_policy.go` is worth calling out on its own: the `ExponentialBackoffPolicy.ShouldRetry` logic is layered so that an explicit `NonRetryableError` marker always wins, ahead of both the structural `classifyTransient` check (timeouts, connection resets, Kubernetes API conflicts) and the final substring-matching fallback against a shelled-out tool's stderr text. The ordering matters for safety: a substring match alone on arbitrary tool output is not a sound basis for deciding whether to retry a cluster-mutating operation, so anything that must never be retried is required to say so explicitly rather than relying on its error text not accidentally matching a retryable phrase.

## Security Testing and Code Review Guidelines

### Review Rules Enforced On Security-Sensitive Files

The organization's automated reviewer enforces the following rules against this repository; several apply directly to the files discussed in this document (`internal/chart/providers/git/auth.go`, `internal/shared/redact/redact.go`, `internal/shared/selfupdate/cosign.go`, and more broadly every Go file):

- **OPENFRAM-004** — Errors that have already been displayed to the user must be wrapped with `sharedErrors.AlreadyHandledError` before being returned up to `main`. This is a correctness rule with a security angle: it prevents a security-relevant error (an auth failure, a checksum mismatch) from being printed twice or swallowed by double-handling.
- **OPENFRAM-005** — External-command exit codes must be preserved through `executor.CommandError`, not collapsed to a generic `1`. A silently-collapsed exit code would hide whether a destructive external command (`terraform apply`, `helm upgrade`) actually succeeded.
- **FLEETMDM-002-2** — Every error returned from a called function must be wrapped with `fmt.Errorf("<context>: %w", err)`. Context-free errors make it harder to diagnose a security-relevant failure (which auth step failed, which checksum mismatched).
- **OPENFRAM-007** — All user-facing output must go through `pterm` printers or `internal/shared/ui`, never raw `fmt.Print*` to stdout. This matters for secrets handling specifically: ad hoc `fmt.Println` calls bypass the `--silent`/`--plain` output modes and any redaction wrapping those modes apply.
- **OPENFRAM-001** — Cross-package imports that would collide on their last path segment (e.g. two different `config`, `ui`, or `errors` packages) must carry a disambiguating alias. Relevant to security review because an unclear import (is this `sharedErrors` or a chart-local `errors`?) makes it harder to verify which error-handling or redaction path a given line actually calls.
- **OPENFRAM-002** / **OPENFRAM-002-11** — Service types (including auth- and credential-handling services such as `AuthFlow`) must be unexported structs instantiated only through a `New<Name>` constructor, with dependencies injected rather than derived internally. This keeps credential-handling collaborators (an executor, a confirm callback, a login runner) explicit and swappable for tests, rather than reached for via global state.
- **FLEETMDM-001** — Any edit to a file that originates from upstream `fleetdm/fleet` must be wrapped in `// >>> OPENFRAM(<slug>): <why>` / `// <<< OPENFRAM(<slug>)` sentinel comments, net-new fork-only code exempted. This rule is scoped to files shared with the FleetMDM upstream and is primarily a maintainability control, but it also means security-motivated fork patches stay clearly attributable during upstream syncs rather than silently lost or reverted.

When writing or reviewing code that touches authentication, credential handling, command execution, or downloaded/self-updating binaries, check `get_code_rules` for this repository before submitting a change — the rules above are the organization's enforced baseline, not a suggestion.

### What To Look For In Review

- **Any new secret or token**: does it ever get formatted into a URL string, a log line, or a `fmt.Print*` call? It should follow the `auth.go` pattern — parsed once, held in a typed struct field, passed only through typed function parameters, and masked (via `redact.Redact` or a local equivalent of `maskToken`) before it can reach output.
- **Any new `os/exec` call**: does the argument slice contain anything derived from user input without having passed through a typed, validated structure first (a Terraform variable, a cobra flag with its own validation, a known enum like cluster type)? If a `#nosec` annotation is needed, the comment must state why the argv is fixed/safe, following the existing convention in `auth.go`.
- **Any new downloaded or self-replacing binary**: does it go through `download.VerifyChecksum` (and, for self-update, cosign verification) before being written to disk or executed? A new tool integration that skips this check reintroduces the `curl | bash` risk the rest of the codebase deliberately avoids.
- **Any change to retry behavior**: does a newly-retryable error path risk re-running a partially-applied, cluster-mutating operation? If so, it likely needs the `NonRetryableError` marker rather than relying on substring text not matching.
- **Any new cluster-targeting command**: does it respect the current `--context`/kube-context convention, or could a stray argument silently redirect it, as `noPositionalArgs` was added to prevent?

Automated test coverage for these paths lives alongside the integration test helpers in `tests/integration/common/cli_runner.go` and `tests/integration/common/cluster_management.go`, and the shared assertion helpers in `tests/testutil/`. These exercise command behavior (including flag contracts, via `tests/testutil/flag_contract.go`) against the mock executor in `internal/shared/executor/mock.go`, which lets destructive or credential-touching flows be tested without invoking real cloud APIs or real Git/Kubernetes credentials. For broader guidance on the test suite's structure, see the testing documentation at `../testing/README.md`.

## Environment Variables and Secrets Management

### No Secrets Are Defined As CLI Environment Variables

OpenFrame CLI does not define its own application-level secret environment variables (no API keys, no database passwords) — it is a client tool, not a server, and it has no datastore of its own to protect with a connection secret. The environment-related configuration that does exist is for **behavior**, not secrets:

- `internal/shared/config/envbool.go` resolves boolean-style environment toggles.
- `internal/shared/config/system.go` and `internal/shared/config/transport.go` resolve system- and transport-level configuration (such as HTTP transport settings) from the environment.
- `internal/shared/flags/flags.go` defines the global CLI flags (`--silent`, `--verbose`, `--non-interactive`, `--output`) that several of the patterns above key off of.

### Credentials Come From The Tools The CLI Shells Out To, Not From Its Own Env Vars

Every credential this CLI actually uses belongs to another tool's own configuration, which OpenFrame CLI reads indirectly by invoking that tool rather than by reading its secret material directly:

- **Git tokens**: embedded in the clone URL the CLI is given (handled in-memory as covered above), or the ambient Git credential helper the operator already has configured.
- **Google Cloud credentials**: wherever `gcloud` itself stores them after `gcloud auth login` / `gcloud auth application-default login` — OpenFrame CLI only invokes `gcloud`, it does not read or copy Google's credential files.
- **AWS credentials**: the AWS CLI/SDK's standard credential chain (environment, shared config, instance role, etc.) — again accessed by invoking `aws`/the AWS SDK, not by the CLI maintaining its own copy.
- **Kubernetes credentials**: the operator's existing kubeconfig, resolved per-context by `internal/k8s/contexts.go` and `internal/k8s/restconfig.go`.

This design means OpenFrame CLI has very little of its own secret state to lose: compromising the CLI's own process memory or binary does not, by itself, yield a durable secret store, because it keeps none. The actual sensitive material always lives in — and is protected by — the underlying tool's own established mechanism (`gcloud`'s credential store, the AWS credential chain, the user's kubeconfig, the Git credential helper).

### Guidance For Anyone Extending This CLI

> **Never** add a new environment variable that carries a raw secret value for OpenFrame CLI's own use (such as `OPENFRAME_API_TOKEN`) without first checking whether the underlying tool (gcloud/AWS CLI/Git/Helm) already exposes an equivalent credential mechanism the CLI can delegate to instead, following the existing pattern.

If a future feature genuinely requires the CLI to hold a secret of its own (for example, a token to call an OpenFrame-specific backend), it should follow the pattern already established in `internal/chart/providers/git/auth.go`:

1. Parse or accept the secret into a narrowly-scoped struct field, never a package-level variable.
2. Pass it only through typed constructor/function parameters — consistent with rule `OPENFRAM-002-11`'s requirement that external dependencies be injected via constructor parameters, not derived internally or read from ambient global state.
3. Never format it into a URL, log line, or any `fmt.Print*`/`pterm` output without masking it first (follow `maskToken` / `internal/shared/redact/redact.go`'s `Redact`, which is already called from `helm.HelmManager.InstallArgoCDWithProgress` and `executor.RealCommandExecutor.ExecuteWithOptions` to scrub command output before it reaches the terminal).
4. Never write it to a file on disk as part of normal operation.

For the general environment setup needed to build and run this CLI (not secrets, just toolchain configuration), see `../setup/environment.md` and `../setup/local-development.md`.

## Summary

OpenFrame CLI's security model is best understood as **delegation with verification**: it delegates authentication to the cloud/Git/Kubernetes tools that already own it, and it adds verification at the boundaries it does control — checksum-verifying every binary it downloads, signature-verifying its own self-update, masking tokens before they can reach output, preserving exit codes and error context so failures are diagnosable, and gating destructive commands behind explicit targeting rather than ambient state. The concrete entry points to read first when working on anything security-sensitive in this repository are `internal/chart/providers/git/auth.go`, `internal/shared/redact/redact.go`, `internal/shared/download/verify.go`, `internal/shared/selfupdate/cosign.go`, `internal/cluster/discovery/auth.go`, and `cmd/app/app.go`'s `noPositionalArgs`.

For the overall architecture these pieces sit inside, see `../architecture/README.md` and `../../reference/architecture/overview.md`.
