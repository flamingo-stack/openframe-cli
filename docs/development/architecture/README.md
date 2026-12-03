
# Architecture Overview

OpenFrame CLI (`openframe`) is the Go-based command-line tool that provisions Kubernetes clusters and deploys the [OpenFrame](https://openframe.ai) platform by [Flamingo](https://flamingo.run) onto them. It is a standalone, user-facing binary distributed via GitHub Releases and `go install` — not a library imported by other repositories. Per the organization's dependency graph it publishes exactly one Go module artifact, `github.com/flamingo-stack/openframe-cli`, with no recorded upstream dependencies and no recorded downstream consumers.

> **Note:** Index coverage for the dependency graph is partial — an empty consumer list reflects what is currently indexed, not a guarantee that nothing anywhere depends on this module.

The platform's application code (Helm charts, services, the app-of-apps manifests) lives in a separate repository, [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant), which this CLI clones at install/upgrade time and deploys onto the clusters it provisions. That repository is maintained independently; this document only covers how the CLI itself is structured.

## High-Level Architecture

The CLI is organized around three core abstractions:

- **cluster** — provisioning a Kubernetes cluster (local via k3d, or cloud via GKE/EKS through Terraform)
- **app** — deploying and managing the OpenFrame platform on an existing cluster via ArgoCD's app-of-apps pattern
- **prerequisites** — OS-aware checking/installation of the tools each flow needs (Docker, k3d, helm, terraform, gcloud, AWS CLI, mkcert)

These sit on shared infrastructure for terminal UI, command execution, verified binary downloads, and self-update.

```mermaid
graph TB
    subgraph CliLayer["CLI Layer (cmd/)"]
        Bootstrap[bootstrap]
        Cluster[cluster]
        App[app]
        Prereq[prerequisites]
        Update[update]
    end

    subgraph Domain["Domain Services (internal/)"]
        ClusterSvc["cluster.ClusterService"]
        ChartSvc["chart.services.ChartService"]
        AppStatus["app/status.Service"]
        PrereqFw["prerequisites.Runner"]
        SelfUpdate["selfupdate.Updater"]
    end

    subgraph Providers["Providers"]
        K3d["k3d provider"]
        EKS["EKS provider (terraform)"]
        GKE["GKE provider (terraform)"]
        ArgoCD["ArgoCD provider"]
        Helm["Helm provider"]
    end

    subgraph External["External Systems"]
        Docker[("Docker")]
        K8sAPI[("Kubernetes API")]
        CloudAPI[("GCP / AWS APIs")]
        GitHub[("GitHub Releases")]
    end

    Bootstrap --> ClusterSvc
    Bootstrap --> ChartSvc
    Cluster --> ClusterSvc
    App --> ChartSvc
    App --> AppStatus
    Prereq --> PrereqFw
    Update --> SelfUpdate

    ClusterSvc --> K3d
    ClusterSvc --> EKS
    ClusterSvc --> GKE
    ChartSvc --> ArgoCD
    ChartSvc --> Helm

    K3d --> Docker
    EKS --> CloudAPI
    GKE --> CloudAPI
    ArgoCD --> K8sAPI
    Helm --> K8sAPI
    SelfUpdate --> GitHub
```

A second notable design element sits outside this diagram: on Windows, the native binary re-executes itself inside WSL2 (`internal/shared/wsllauncher/`) before any cluster command runs, because the local cluster (Docker + k3d) and the Kubernetes client need to share a network namespace that a native Windows process cannot reach reliably.

## Core Components

| Component | Path | Responsibility |
|---|---|---|
| CLI entrypoint | `main.go`, `cmd/root.go` | Builds the root cobra command, resolves build-time version metadata, preserves a failed external command's exit code for automation |
| Bootstrap | `cmd/bootstrap/`, `internal/bootstrap/` | Chains cluster creation and platform install into one staged flow (`openframe bootstrap`) |
| Cluster commands | `cmd/cluster/` | `create`, `delete`, `list`, `status`, `use`, `cleanup` subcommands |
| Cluster domain | `internal/cluster/` | `ClusterService`, cluster models, discovery (GKE/EKS), provider factory (`internal/cluster/provider/factory.go`) |
| Cluster providers | `internal/cluster/providers/k3d`, `internal/cluster/providers/eks`, `internal/cluster/providers/gke`, `internal/cluster/providers/terraform` | Backend-specific cluster lifecycle behind a unified `Provider` interface |
| App commands | `cmd/app/` | `install`, `upgrade`, `status`, `access`, `uninstall` — deploy and manage the platform on an existing cluster |
| Chart services | `internal/chart/` | ArgoCD install, app-of-apps install via `helm-git`, Helm/ArgoCD providers, preflight validation |
| App status | `internal/app/status/`, `internal/app/status/tui/` | Aggregates cluster health and ArgoCD application sync/health; a k9s-style interactive TUI |
| App uninstall | `internal/app/uninstall/` | Ordered teardown: delete ArgoCD Applications, uninstall Helm releases, clear finalizers |
| Prerequisites | `cmd/prerequisites/`, `internal/prerequisites/`, `internal/cluster/prerequisites/`, `internal/chart/prerequisites/` | OS-aware framework to check/install Docker, k3d, helm, terraform, gcloud, AWS CLI, mkcert |
| k8s access | `internal/k8s/` | Read-only cluster inspection: contexts, health, resource sufficiency, `rest.Config` resolution |
| Shared download | `internal/shared/download/` | Checksum-verified, pinned-version binary downloads (k3d, helm, mkcert, terraform, infracost) |
| Self-update | `internal/shared/selfupdate/` | GitHub release checks, cosign/Sigstore signature verification, rollback |
| Shared UI | `internal/shared/ui/` | pterm/huh-based prompts, spinners, glyphs, silent/plain modes, GitHub Actions annotations |
| Shared errors | `internal/shared/errors/` | Structured error handling, retry policy, friendly hints |
| Executor | `internal/shared/executor/` | `CommandExecutor` abstraction (real + mock) used by every shelled-out command |
| WSL launcher | `internal/shared/wsllauncher/` | Forwards the native Windows binary into WSL2, auto-installing a verified Linux binary |
| Platform hints | `internal/platform/` | Per-OS install guidance and Windows/WSL error messaging |
| Update command | `cmd/update/` | `update`, `update check`, `update rollback` — self-update subcommands |

## Component Relationships

The diagram below traces how the command layer wires into the domain services and shared infrastructure.

```mermaid
flowchart LR
    subgraph cmd["cmd/"]
        CmdRoot[root.go]
        CmdBootstrap[bootstrap]
        CmdCluster[cluster]
        CmdApp[app]
        CmdPrereq[prerequisites]
        CmdUpdate[update]
    end

    subgraph internalCluster["internal/cluster"]
        ClusterService[ClusterService]
        ClusterProvider[provider.New]
        ClusterDiscovery[discovery]
    end

    subgraph internalChart["internal/chart"]
        ChartService[ChartService]
        ArgoCDProvider[argocd.Manager]
        HelmProvider[helm.HelmManager]
        GitRepo[git.Repository]
    end

    subgraph internalApp["internal/app"]
        AppStatusSvc[status.Service]
        AppUninstall[uninstall.Service]
    end

    subgraph internalShared["internal/shared"]
        Executor[executor.CommandExecutor]
        Errors[errors.ErrorHandler]
        UIShared[ui]
        SelfUpdate[selfupdate.Updater]
        Download[download.Downloader]
    end

    subgraph internalK8s["internal/k8s"]
        K8sAccessor[Accessor]
        K8sContexts[contexts/restconfig]
    end

    CmdBootstrap --> ClusterService
    CmdBootstrap --> ChartService
    CmdCluster --> ClusterService
    CmdApp --> ChartService
    CmdApp --> AppStatusSvc
    CmdApp --> AppUninstall
    CmdPrereq --> internalCluster
    CmdUpdate --> SelfUpdate

    ClusterService --> ClusterProvider
    ClusterService --> ClusterDiscovery
    ClusterService --> Executor

    ChartService --> ArgoCDProvider
    ChartService --> HelmProvider
    ChartService --> GitRepo
    ChartService --> K8sContexts

    AppStatusSvc --> ArgoCDProvider
    AppStatusSvc --> K8sAccessor
    AppUninstall --> ArgoCDProvider
    AppUninstall --> HelmProvider

    ArgoCDProvider --> K8sContexts
    HelmProvider --> K8sContexts
    ClusterProvider --> Executor

    CmdRoot --> Errors
    CmdRoot --> UIShared
    SelfUpdate --> Download
```

A design point visible in `cmd/app/install.go` is that the app subsystem never creates clusters itself — `buildInstallRequest` injects a `cluster.ClusterService` from the command layer (the composition root) into the `InstallationRequest`, keeping the app subsystem isolated from cluster-creation code while still letting an interactive `app install` prompt for a cluster.

## Data Flow

The sequence below shows the end-to-end path of `openframe bootstrap`, the most representative flow because it combines cluster provisioning and platform installation in one command.

```mermaid
sequenceDiagram
    participant User
    participant CLI as cmd/bootstrap
    participant BootSvc as bootstrap.Service
    participant ClusterSvc as cluster.ClusterService
    participant K3d as k3d provider
    participant ChartSvc as chart.services.ChartService
    participant ArgoCD as argocd.Manager
    participant Git as git.Repository
    participant K8s as Kubernetes API

    User->>CLI: openframe bootstrap my-cluster
    CLI->>BootSvc: Execute(cmd, args)
    BootSvc->>ChartSvc: ValidateHelmValuesFile()
    BootSvc->>ClusterSvc: CreateCluster(ctx, config)
    ClusterSvc->>K3d: CreateCluster(ctx, config)
    K3d->>K8s: provision cluster, wait ready
    K3d-->>ClusterSvc: rest.Config
    ClusterSvc-->>BootSvc: rest.Config
    BootSvc->>ChartSvc: InstallChartsWithConfigContext(ctx, req)
    ChartSvc->>ArgoCD: Install (helm upgrade --install)
    ArgoCD->>K8s: deploy ArgoCD release
    ChartSvc->>Git: CloneChartRepository(ref)
    Git-->>ChartSvc: local chart path
    ChartSvc->>ArgoCD: InstallAppOfAppsFromLocal
    ArgoCD->>K8s: deploy app-of-apps
    ChartSvc->>ArgoCD: WaitForApplications(ctx)
    ArgoCD->>K8s: poll Application sync/health
    K8s-->>ArgoCD: Synced/Healthy
    ArgoCD-->>ChartSvc: ready
    ChartSvc-->>BootSvc: success
    BootSvc-->>User: summary card (cluster, stages, status/access hints)
```

A second flow worth understanding is `openframe app status`, implemented in `cmd/app/status.go`: it builds a `rest.Config` for the target kube-context, wires an `argocd.Manager` and a `k8s.Accessor` into an `appstatus.Service`, then either renders a single `Report` (table output), re-renders it in place every three seconds (`--watch`), or hands it to the bubbletea-based interactive view in `internal/app/status/tui/tui.go` (`--interactive`). The `status.Service.Report` method (`internal/app/status/status.go`) treats cluster-health and admin-password lookups as best-effort — their errors are surfaced as `HealthErr` or swallowed — while a failure to list ArgoCD applications is the only hard error, so a namespace-scoped credential that can list apps but not nodes still gets a useful report instead of a false "cluster unreachable".

## Key Design Decisions

### Shelled-Out Commands Behind One Executor Interface

Every external tool invocation — Docker, k3d, Helm, Terraform, gcloud, the AWS CLI — goes through the `executor.CommandExecutor` abstraction in `internal/shared/executor/executor.go`, with a mock implementation in `internal/shared/executor/mock.go`. This keeps every command in `cmd/` and `internal/` testable without actually invoking the underlying binaries.

### Verified, Pinned Tool Downloads

Binaries for k3d, Helm, mkcert, Terraform, and infracost are downloaded by the CLI itself (`internal/shared/download/pins.go`, `verify.go`), pinned to exact versions and checksum-verified before use — never via an unverified `curl | bash` pattern. Self-update integrity follows the same philosophy one layer up: `internal/shared/selfupdate/cosign.go` verifies releases with Sigstore/cosign keyless signatures before swapping the running binary, and `internal/shared/selfupdate/rollback.go` keeps an offline rollback path to the previous binary.

### Mutually Exclusive Upgrade Modes

`openframe app upgrade` (`cmd/app/upgrade.go`) deliberately splits into two modes that cannot be combined: `--ref` re-deploys the app-of-apps at a new git ref (Mode 1, via `runUpgradeChangeRef`), while the default or `--sync` forces ArgoCD to refresh and re-sync the *current* ref (Mode 2, via `runUpgradeForceSync`). The command rejects `--ref` and `--sync` together rather than silently picking one, because silently preferring `--sync` previously force-synced the current ref and discarded an explicit `--ref` — leaving the user believing a new version had been deployed when it had not.

### Change-Ref Upgrades Never Touch Existing Values

`runUpgradeChangeRef` sets `req.RequireExistingValues = true` before calling `services.InstallChartsWithConfigContext`. An upgrade must never run against an empty values map: Helm would otherwise replace the release's values with chart defaults, wiping registry credentials and ingress settings. Fresh installs, by contrast, are allowed to fall back to defaults with a warning.

### Exit-Code Fidelity for Automation

`main.go`'s `exitCode` function unwraps an `executor.CommandError` and propagates the underlying external command's real exit code (when it is a valid, non-zero Unix code) instead of collapsing every failure to a generic `1`. Combined with `--output json|yaml` support on most read commands and `--non-interactive` to skip every prompt, this makes the CLI scriptable in CI pipelines rather than only usable interactively.

### Errors Are Rendered Once, Not Twice

Commands that have already shown an error to the user wrap it in `sharederrors.AlreadyHandledError` (see `internal/shared/errors/`). `main.go` checks for this sentinel via `errors.As` and skips re-printing it, printing only genuinely unhandled errors — so a user never sees the same failure twice in different formats.

### Explicit Targeting Over Ambient Kube-Context

App-group commands reject stray positional arguments (`noPositionalArgs` in `cmd/app/app.go`) and require `--context` to target a specific cluster explicitly. Without this, a command like `app status my-eks` would silently run against whatever the current kube-context happened to be — destructively so for `app uninstall`.

### Terraform Module Pins Are Exact, Not Ranges

Both cloud providers' Terraform templates (`internal/cluster/providers/eks/templates/main.tf`, `internal/cluster/providers/gke/templates/main.tf`) pin third-party module versions exactly (for example the EKS module at `21.24.1`, the GKE module at `~> 44.0` for the private-cluster submodule but with carefully chosen defaults) rather than using a floating range. A floating EKS module range once resolved to a new minor whose changed defaults broke cluster creation in three independent ways (no bootstrapped addons, an IMDS hop limit that cut off the EBS CSI driver, and a gated Kubernetes-version data source). Related to this, both templates install project-scoped add-ons (vpc-cni, kube-proxy, coredns, the AWS EBS CSI driver) and networking (NAT gateways, private nodes) as part of the CLI-owned workspace, but deliberately leave project-level API toggles unmanaged in the GKE case — multiple cluster workspaces in a shared project must not fight over the same project-level resource.

### Safe-Order Platform Uninstall

`internal/app/uninstall/uninstall.go` removes a platform in a fixed sequence: delete ArgoCD Applications first (so ArgoCD is still running to cascade workload cleanup), then uninstall the Helm releases in dependency order (`app-of-apps` before `argocd` itself, since the app-of-apps release owns the child Applications), then strip any leftover finalizers, and only then optionally delete the `argocd` namespace. The cluster itself is never deleted by this path — that is a separate `cluster delete` operation.

## Cross-Repository Relationship

This repository provisions infrastructure and installs a platform whose actual application code it does not contain. The Helm charts, app-of-apps manifests, and backend/frontend services that `openframe app install` deploys live in [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant), cloned at install/upgrade time via `internal/chart/providers/git/`. Any change to that platform's structure should be made and documented in that repository directly; this CLI only orchestrates its deployment lifecycle.

For CLI command usage and cluster bootstrap mechanics beyond this architectural overview, see the OpenFrame ecosystem details captured by the documentation pipeline's repository graph, summarized under the "Dependencies" concerns in this document.
