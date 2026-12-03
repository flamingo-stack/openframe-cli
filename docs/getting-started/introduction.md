
# Introduction

## What Is OpenFrame CLI

**OpenFrame CLI** (`openframe`) is the Go-based command-line tool that bootstraps and manages the full lifecycle of the [OpenFrame](https://openframe.ai) platform by [Flamingo](https://flamingo.run). With a single binary, it provisions a Kubernetes cluster — locally via k3d, or in the cloud via GKE/EKS through Terraform — and deploys the OpenFrame platform onto it using ArgoCD's app-of-apps pattern.

OpenFrame itself is the unified, AI-driven platform that brings multiple MSP (Managed Service Provider) tools together behind a single interface, automating IT support operations across the stack. The platform's application code — the Helm charts, services, and app-of-apps manifests this CLI deploys — lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository, which `openframe-cli` clones and installs onto the clusters it provisions.

Per the organization's dependency graph, this repository publishes a single Go module artifact, `github.com/flamingo-stack/openframe-cli`, with no recorded upstream dependencies and no recorded downstream consumers — it is a standalone, user-facing CLI binary distributed via GitHub Releases, not a library other repositories import.

## Key Features And Benefits

- **One command to stand up a platform.** `openframe bootstrap` chains cluster creation and platform installation into a single staged flow — ideal for a first run.
- **Multiple cluster backends.** The `cluster` command group manages lifecycle (`create`, `delete`, `list`, `status`, `use`, `cleanup`) across k3d (local, Docker-based), GKE, and EKS (cloud, via Terraform), behind one unified `Provider` interface.
- **ArgoCD-driven deployment.** The `app` command group (`install`, `upgrade`, `status`, `access`, `uninstall`) installs ArgoCD and the app-of-apps onto an existing, reachable cluster, and manages the deployed platform's lifecycle.
- **Two upgrade modes.** `app upgrade` either changes the deployed git ref (`--ref`) or force-syncs the current ref (`--sync`/default) — the two are mutually exclusive and never silently combined.
- **Built-in prerequisite management.** `openframe prerequisites check|install` verifies and installs the tools required for the chosen cluster `--type` (Docker, k3d, helm for local; terraform, AWS CLI for EKS; terraform, gcloud, gke-gcloud-auth-plugin for GKE).
- **Verified, pinned downloads.** Binaries the CLI needs (k3d, helm, mkcert, terraform, infracost) are downloaded by the CLI itself, pinned to exact versions and checksum-verified — never an unverified `curl | bash` pattern.
- **Safe, signed self-update.** `openframe update [version]|check|rollback` self-updates to a specific or latest release with cosign/Sigstore signature verification, or performs an offline rollback to the previous binary.
- **Interactive and scriptable.** Most read commands support `--output json|yaml` for automation, and `--non-interactive` skips every prompt for CI pipelines; `app status --interactive` offers a k9s-style terminal UI over ArgoCD applications.
- **Windows support via WSL2.** On Windows, the native binary transparently re-executes itself inside WSL2 before any cluster command runs, since the local cluster (Docker + k3d) and the Kubernetes client need to share a network namespace a native Windows process cannot reach reliably.
- **Exit-code fidelity.** A failed external command's exit code is preserved end-to-end, making the CLI safe to drive from scripts and CI.

## Target Audience

OpenFrame CLI is built for:

- **MSP engineers and IT administrators** who want to stand up and operate the OpenFrame platform without hand-rolling Kubernetes manifests or Helm charts.
- **Platform/DevOps engineers** provisioning OpenFrame onto cloud infrastructure (GKE or EKS) as part of a repeatable, Terraform-backed workflow.
- **Developers contributing to or evaluating OpenFrame** who need a fast local loop via a k3d cluster on their own machine.
- **Automation and CI pipelines** that install, upgrade, check status of, or uninstall OpenFrame non-interactively, using the `--output json|yaml` and `--non-interactive` flags.

## Quick Overview

The diagram below shows how the CLI's command layer drives domain services, which in turn operate through cluster providers against external infrastructure.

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

> **Note:** The application code OpenFrame deploys (services, Helm charts, app-of-apps manifests) lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository. This CLI clones that repository's chart content at install/upgrade time rather than embedding it.

## System Requirements

Running a local cluster and the full OpenFrame platform is resource-intensive:

| Tier | RAM | CPU Cores | Disk |
|---|---|---|---|
| Minimum | 24 GB | 6 | 50 GB |
| Recommended | 32 GB | 12 | 100 GB |

## Where To Go Next

This introduction is the starting point for the OpenFrame CLI documentation set. From here:

- Check [Prerequisites](./prerequisites.md) for what needs to be installed before you begin.
- Follow [Quick Start](./quick-start.md) to install the CLI and bring up your first cluster.
- Walk through [First Steps](./first-steps.md) once OpenFrame is running.
- See the how-to guides for specific tasks: [creating a local Kubernetes cluster](./how-to/create-a-local-kubernetes-cluster.md), [installing OpenFrame onto a cluster](./how-to/install-openframe-onto-a-cluster.md), [checking application status](./how-to/check-openframe-application-status.md), [uninstalling OpenFrame and cleaning up clusters](./how-to/uninstall-openframe-and-clean-up-clusters.md), and [upgrading or self-updating the CLI](./how-to/upgrade-and-self-update-the-openframe-cli.md).
- For contributors, the [Development](../development/README.md) section covers [environment setup](../development/setup/environment.md), [local development](../development/setup/local-development.md), [testing](../development/testing/README.md), [security](../development/security/README.md), and [contribution guidelines](../development/contributing/guidelines.md).
- For a deeper look at how the CLI is structured internally, see the [Architecture overview](../reference/architecture/overview.md), the [ecosystem graph](../reference/architecture/ecosystem.md), the [Architecture development guide](../development/architecture/README.md), and the [architecture diagrams](../diagrams/architecture/README.md).

## Community

This project does not use GitHub Issues or GitHub Discussions for support or discussion. The community is managed on the OpenMSP Slack, which you can join at [openmsp.ai](https://www.openmsp.ai/).

## License

OpenFrame CLI is licensed under **The Flamingo AI Unified License v1.1** (Copyright © 2025 Flamingo AI, Inc.), as defined in the repository's `LICENSE.md`. The license governs the source code Flamingo AI publishes, including OpenFrame and every repository of the flamingo-stack organization; it does not govern the hosted OpenFrame service, OpenMSP, or the Flamingo website, which are covered by the Flamingo AI Terms of Service. Some incorporated upstream components (Fleet, Osquery, MeshCentral Agent) remain under their own original licenses, listed in the Appendix of `LICENSE.md`.
