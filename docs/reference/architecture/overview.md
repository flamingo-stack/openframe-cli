# openframe-cli Module Documentation

## Overview

OpenFrame CLI (`openframe`) is the Go-based command-line tool that bootstraps and manages the lifecycle of the [OpenFrame](https://openframe.ai) platform by [Flamingo](https://flamingo.run). It provisions Kubernetes clusters — locally via k3d, or in the cloud via GKE/EKS through Terraform — and deploys the OpenFrame platform onto them using ArgoCD's app-of-apps pattern. The platform's application code lives in a separate repository, [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant), which this CLI clones and deploys onto the clusters it provisions.

This repository is a standalone, user-facing CLI binary distributed via GitHub Releases and `go install`, not a library consumed by other repositories — per the organization's dependency graph it publishes a single Go module artifact, `github.com/flamingo-stack/openframe-cli`, with no recorded upstream dependencies or downstream consumers.

## Architecture

The CLI is organized around three core abstractions — **cluster** (provisioning), **app** (platform deployment via ArgoCD), and **prerequisites** (tool verification/installation) — plus shared infrastructure for UI, command execution, verified downloads, and self-update. On Windows, the native binary re-executes itself inside WSL2 before any cluster command runs, since the local cluster (Docker + k3d) and the Kubernetes client need to share a network namespace a native Windows process cannot reach reliably.

### Architecture Diagram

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

## Core Components

| Component | Path | Responsibility |
|---|---|---|
| CLI entrypoint | `main.go`, `cmd/root.go` | Builds the root cobra command, resolves build-time version metadata, exit-code fidelity for automation |
| Bootstrap | `cmd/bootstrap/`, `internal/bootstrap/` | Chains cluster creation and platform install into one staged flow (`openframe bootstrap`) |
| Cluster commands | `cmd/cluster/` | `create`, `delete`, `list`, `status`, `use`, `cleanup` subcommands |
| Cluster domain | `internal/cluster/` | `ClusterService`, cluster models, discovery (GKE/EKS), provider factory |
| Cluster providers | `internal/cluster/providers/{k3d,eks,gke,terraform}` | Backend-specific cluster lifecycle via the unified `Provider` interface |
| App commands | `cmd/app/` | `install`, `upgrade`, `status`, `access`, `uninstall` — deploys/manages the platform on an existing cluster |
| Chart services | `internal/chart/` | ArgoCD install, app-of-apps install via `helm-git`, Helm/ArgoCD providers, preflight validation |
| App status | `internal/app/status/`, `internal/app/status/tui/` | Aggregates cluster health + ArgoCD application sync/health; k9s-style interactive TUI |
| App uninstall | `internal/app/uninstall/` | Ordered teardown: delete ArgoCD Applications, uninstall Helm releases, clear finalizers |
| Prerequisites | `cmd/prerequisites/`, `internal/prerequisites/`, `internal/cluster/prerequisites/`, `internal/chart/prerequisites/` | OS-aware framework to check/install Docker, k3d, helm, terraform, gcloud, AWS CLI, mkcert |
| k8s access | `internal/k8s/` | Read-only cluster inspection: contexts, health, resource sufficiency, rest.Config resolution |
| Shared download | `internal/shared/download/` | Checksum-verified, pinned-version binary downloads (k3d, helm, mkcert, terraform, infracost) |
| Self-update | `internal/shared/selfupdate/` | GitHub release checks, cosign/Sigstore signature verification, rollback |
| Shared UI | `internal/shared/ui/` | pterm/huh-based prompts, spinners, glyphs, silent/plain modes, GitHub Actions annotations |
| Shared errors | `internal/shared/errors/` | Structured error handling, retry policy, friendly hints |
| Executor | `internal/shared/executor/` | `CommandExecutor` abstraction (real + mock) for all shelled-out commands |
| WSL launcher | `internal/shared/wsllauncher/` | Forwards the native Windows binary into WSL2, auto-installing a verified Linux binary |
| Platform hints | `internal/platform/` | Per-OS install guidance and Windows/WSL error messaging |
| Update command | `cmd/update/` | `update`, `update check`, `update rollback` — self-update subcommands |

## Component Relationships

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

## Data Flow

The sequence below shows the end-to-end path of `openframe bootstrap`, the most representative flow: it combines cluster provisioning and platform installation.

### Bootstrap Sequence Diagram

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

## Key Files

| File | Purpose |
|---|---|
| `main.go` | Process entrypoint; maps `AlreadyHandledError`/`executor.CommandError` to exit codes |
| `cmd/root.go` | Root cobra command, version metadata resolution, pinned-dependency rendering |
| `cmd/bootstrap/bootstrap.go` / `internal/bootstrap/service.go` | `openframe bootstrap` staged flow (validate → create cluster → install platform) |
| `cmd/app/install.go` / `upgrade.go` / `uninstall.go` / `status.go` / `access.go` | The `app` command group: install, two-mode upgrade (change ref vs force-sync), uninstall, status, ArgoCD access |
| `cmd/cluster/create.go` / `delete.go` / `cleanup.go` / `use.go` / `list.go` / `status.go` | The `cluster` command group, each with type-aware prerequisite gating |
| `internal/cluster/service.go` | `ClusterService` — core cluster lifecycle orchestration, reuse/resume logic |
| `internal/cluster/provider/factory.go` | Resolves the `Provider` backend (k3d/EKS/GKE) by cluster type |
| `internal/chart/services/chart_service.go` / `installer.go` | Chart install orchestration: ArgoCD then app-of-apps, with `--ref` preflight |
| `internal/chart/providers/argocd/`, `internal/chart/providers/helm/` | ArgoCD and Helm CLI wrappers |
| `internal/app/status/status.go` | Aggregates cluster health + ArgoCD app sync/health into a `Report` |
| `internal/app/status/tui/tui.go` | bubbletea-based interactive status view (`app status --interactive`) |
| `internal/app/uninstall/uninstall.go` | Safe-order platform teardown |
| `internal/k8s/accessor.go`, `contexts.go`, `restconfig.go` | Read-only cluster inspection and kube-context resolution |
| `internal/prerequisites/runner.go` | OS-aware prerequisite check/install framework |
| `internal/shared/download/pins.go`, `verify.go` | Pinned-version, checksum-verified tool downloads |
| `internal/shared/selfupdate/update.go`, `cosign.go` | Self-update logic and Sigstore/cosign signature verification |
| `internal/shared/executor/executor.go`, `mock.go` | `CommandExecutor` abstraction used by every shelled-out command |
| `internal/shared/wsllauncher/launcher.go`, `install.go` | Windows → WSL2 forwarding and verified Linux binary installation |
| `internal/shared/errors/errors.go`, `friendly.go`, `retry_policy.go` | Structured error rendering, retry classification |

## Dependencies

Per the organization's dependency graph (`get_repo_ecosystem`), this repository publishes a single artifact and has **no recorded upstream dependencies and no downstream consumers** among internally-published artifacts — coverage is partial, so this reflects what the graph currently indexes rather than a guarantee that nothing anywhere depends on it. It is a standalone, user-facing CLI binary, not a library.

| Ecosystem | Artifact | Version |
|---|---|---|
| go | `github.com/flamingo-stack/openframe-cli` | n/a |

At the library level (outside the org's internal dependency graph), the CLI is built on:

- **[spf13/cobra](https://github.com/spf13/cobra)** — command routing and flag parsing across the entire `cmd/` tree.
- **[kubernetes/client-go](https://github.com/kubernetes/client-go)** — native Kubernetes API access (health checks, resource queries, context resolution), used throughout `internal/k8s/`.
- **[pterm/pterm](https://github.com/pterm/pterm)** — terminal rendering: tables, spinners, boxes, themed status printers (`internal/shared/ui/`).
- **[charmbracelet/huh](https://github.com/charmbracelet/huh)** and **[charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea)** — interactive prompts/wizards and the `app status --interactive` TUI (`internal/app/status/tui/`).
- **[sigstore/sigstore-go](https://github.com/sigstore/sigstore-go)** — cosign keyless signature verification for self-update integrity (`internal/shared/selfupdate/cosign.go`).
- **golang.org/x/mod/semver** — semantic version comparison driving update/downgrade decisions (`internal/shared/selfupdate/update.go`).
- **sigs.k8s.io/yaml** — JSON/YAML round-tripping for machine-readable command output.
- **Terraform** (shelled out, pinned/verified binary) — provisions GKE/EKS clusters via `internal/cluster/providers/terraform/`.

At runtime the CLI also shells out to Docker, k3d, Helm, Terraform, gcloud, and the AWS CLI, all accessed through the `executor.CommandExecutor` abstraction so they remain mockable in tests. Binaries for k3d, Helm, mkcert, Terraform, and infracost are downloaded by the CLI itself (`internal/shared/download/`), pinned to exact versions and checksum-verified before use — never via an unverified `curl | bash` pattern.

## CLI Commands

```text
openframe bootstrap                    # k3d cluster + platform install in one step
openframe cluster create|delete|list|status|use|cleanup
openframe app install|upgrade|status|access|uninstall
openframe prerequisites check|install
openframe update [version]|check|rollback
```

- **`openframe bootstrap [cluster-name]`** — creates a local k3d cluster and installs ArgoCD + app-of-apps in one staged flow; `--non-interactive` for CI/automation.
- **`openframe cluster create|delete|list|status|use|cleanup`** — full cluster lifecycle across k3d (local, Docker-based), GKE, and EKS (cloud, via Terraform); `cluster list --all` additionally discovers externally-created cloud clusters.
- **`openframe app install|upgrade|status|access|uninstall`** — deploys and manages the platform on an existing, reachable cluster via ArgoCD; `upgrade` has two mutually-exclusive modes (`--ref` to change the deployed ref, `--sync`/default to force a re-sync); `status --watch`/`--interactive` give live or TUI views.
- **`openframe prerequisites check|install`** — verifies/installs the tools needed for the chosen `--type` (k3d: Docker, k3d, helm; eks: terraform, AWS CLI; gke: terraform, gcloud, gke-gcloud-auth-plugin).
- **`openframe update [version]|check|rollback`** — self-update to latest or a specific release (checksum- and signature-verified), or offline rollback to the previous binary.

Most read commands support `--output json|yaml` for automation, and `--non-interactive` skips every prompt for CI pipelines.
