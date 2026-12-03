
# Quick Start

OpenFrame CLI (`openframe`) is the Go-based command-line tool that bootstraps and manages the lifecycle of the [OpenFrame](https://openframe.ai) platform by [Flamingo](https://flamingo.run). It provisions a Kubernetes cluster — locally via k3d, or in the cloud via GKE/EKS through Terraform — and deploys the OpenFrame platform onto it using ArgoCD's app-of-apps pattern.

> **Note:** The platform's application code (the services OpenFrame actually deploys) lives in a separate, external repository: [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant). This CLI clones that repository and deploys it onto the clusters it provisions — it does not contain the platform's application code itself.

This page gets you from zero to a running OpenFrame platform in one command.

## Before You Start

> **Hardware requirements**
> - Minimum: 24GB RAM, 6 CPU cores, 50GB disk
> - Recommended: 32GB RAM, 12 CPU cores, 100GB disk
>
> These are enforced as advisory checks, not hard blocks — `openframe app install` warns and continues if a target cluster is smaller than recommended, it does not refuse to run.

For a full breakdown of what needs to be installed before you run the CLI, see [Prerequisites](./prerequisites.md). In short: the CLI needs Docker and k3d for a local cluster, and shells out to tools (Helm, Terraform, gcloud, AWS CLI) that it can also download and verify for you via `openframe prerequisites install`.

## TL;DR: 5-Minute Setup

### 1. Download the Binary

Grab the release archive for your platform from GitHub Releases:

```bash
# macOS / Linux — replace the asset name for your OS/arch
curl -L -o openframe-cli.tar.gz \
  https://github.com/flamingo-stack/openframe-cli/releases/latest/download/openframe-cli_darwin_arm64.tar.gz
tar -xzf openframe-cli.tar.gz
sudo mv openframe /usr/local/bin/openframe
```

On Windows, download the AMD64 archive and extract it:

```text
https://github.com/flamingo-stack/openframe-cli/releases/latest/download/openframe-cli_windows_amd64.zip
```

Unzip it and run the `openframe.exe` binary from a terminal — the installation process is otherwise the same as on other platforms. See the full list of release assets at the [releases page](https://github.com/flamingo-stack/openframe-cli/releases).

Alternatively, build from source if you have Go installed (see [go.mod](https://github.com/flamingo-stack/openframe-cli/blob/main/go.mod) for the required toolchain version):

```bash
git clone https://github.com/flamingo-stack/openframe-cli.git
cd openframe-cli
make build
# binary is written to build/openframe-<os>-<arch>
```

> Windows users: cluster commands (k3d/Docker) re-execute the CLI inside WSL2 automatically — the native binary forwards the call and will auto-install a verified Linux binary into WSL the first time this happens. Make sure WSL2 is available.

### 2. Verify the Install

```bash
openframe --help
```

You should see the root command's usage, listing the command groups: `bootstrap`, `cluster`, `app`, `prerequisites`, and `update`.

### 3. Check Prerequisites

```bash
openframe prerequisites check
```

This verifies the tools needed for your target cluster type are present (Docker, k3d, and Helm for a local cluster). Missing tools can be installed automatically:

```bash
openframe prerequisites install
```

Binaries it downloads (k3d, Helm, mkcert, Terraform, infracost) are pinned to exact versions and checksum-verified before use.

### 4. Bootstrap OpenFrame

The fastest path to a running platform is the `bootstrap` command, which creates a local k3d cluster and installs ArgoCD + the app-of-apps in one staged flow:

```bash
openframe bootstrap
```

Pass a cluster name, or run non-interactively for CI/automation:

```bash
openframe bootstrap my-cluster
openframe bootstrap --non-interactive
```

That's it — this single command replaces what would otherwise be `openframe cluster create` followed by `openframe app install`.

## Basic "Hello World" Example

The smallest end-to-end example is the same `bootstrap` call above. Here is what happens, in order:

```mermaid
sequenceDiagram
    participant User
    participant CLI as cmd/bootstrap
    participant BootSvc as bootstrap.Service
    participant ClusterSvc as cluster.ClusterService
    participant K3d as k3d provider
    participant ChartSvc as chart.services.ChartService
    participant ArgoCD as argocd.Manager
    participant K8s as Kubernetes API

    User->>CLI: openframe bootstrap my-cluster
    CLI->>BootSvc: Execute(cmd, args)
    BootSvc->>ClusterSvc: CreateCluster(ctx, config)
    ClusterSvc->>K3d: CreateCluster(ctx, config)
    K3d->>K8s: provision cluster, wait ready
    K3d-->>ClusterSvc: rest.Config
    BootSvc->>ChartSvc: InstallChartsWithConfigContext(ctx, req)
    ChartSvc->>ArgoCD: Install (helm upgrade --install)
    ArgoCD->>K8s: deploy ArgoCD release
    ChartSvc->>ArgoCD: InstallAppOfAppsFromLocal
    ArgoCD->>K8s: deploy app-of-apps
    ChartSvc->>ArgoCD: WaitForApplications(ctx)
    ArgoCD->>K8s: poll Application sync/health
    K8s-->>ArgoCD: Synced/Healthy
    BootSvc-->>User: summary card (cluster, stages, status/access hints)
```

In an interactive terminal, `openframe bootstrap` walks you through a configuration wizard (cluster sizing, ingress mode, branch/tag to deploy); in `--non-interactive` mode it reuses an existing `openframe-helm-values.yaml` with no prompts.

If you'd rather run the two stages separately (for example to inspect the cluster before installing the platform), the equivalent two commands are:

```bash
openframe cluster create my-cluster
openframe app install my-cluster
```

## Expected Output and Results

A successful `openframe bootstrap` ends with a summary card reporting the cluster name, the stages that ran, and hints for checking status and accessing the platform. From there:

**Check the platform is up:**

```bash
openframe app status
```

This reports whether the cluster is reachable, lists every ArgoCD application with its sync/health state in a table, and prints an overall readiness summary. Add `--watch` for a live-refreshing view, or `--interactive` for a full TUI you can navigate (triggering syncs, inspecting individual applications).

**Get ArgoCD sign-in details:**

```bash
openframe app access
```

This prints the ArgoCD `admin` username and password read from the cluster, plus the exact `kubectl port-forward` command to reach the UI at `https://localhost:8080`.

Machine-readable output is available on most read commands via `--output json` or `--output yaml`, and every command supports `--non-interactive` to skip prompts — useful for wiring the CLI into CI pipelines.

## What Gets Installed

| Stage | Command | What It Does |
|---|---|---|
| Cluster | `openframe cluster create` | Provisions a k3d (local, Docker-based), EKS, or GKE (cloud, via Terraform) Kubernetes cluster |
| Platform | `openframe app install` | Installs ArgoCD, then the app-of-apps pulled from the external `openframe-oss-tenant` repository, and waits for every ArgoCD Application to sync and go healthy |
| Combined | `openframe bootstrap` | Both of the above in one staged flow |

## Next Steps

Once your platform is running, these guides walk through the lifecycle in more depth:

- [Create a Local Kubernetes Cluster](./how-to/create-a-local-kubernetes-cluster.md) — a closer look at `openframe cluster create` and the k3d, EKS, and GKE provider options
- [Install OpenFrame onto a Cluster](./how-to/install-openframe-onto-a-cluster.md) — the `openframe app install` flow in detail, including `--ref` to deploy a specific branch or release tag
- [Check OpenFrame Application Status](./how-to/check-openframe-application-status.md) — reading `openframe app status`, `--watch`, and the `--interactive` TUI
- [Uninstall OpenFrame and Clean up Clusters](./how-to/uninstall-openframe-and-clean-up-clusters.md) — `openframe app uninstall` and `openframe cluster delete`/`cleanup`
- [Upgrade and Self-Update the OpenFrame CLI](./how-to/upgrade-and-self-update-the-openframe-cli.md) — keeping the CLI itself current via `openframe update`

For a deeper understanding of how the CLI is put together internally, see [First Steps](./first-steps.md), the [Architecture Overview](../reference/architecture/overview.md), and the [Ecosystem](../reference/architecture/ecosystem.md) reference. Contributors should also read the [Development Guide](../development/README.md) and [Contributing Guidelines](../development/contributing/guidelines.md) before opening a change.

Questions and discussion happen in the OpenMSP Slack community rather than GitHub Issues — this repository does not use GitHub Issues or Discussions for support.
