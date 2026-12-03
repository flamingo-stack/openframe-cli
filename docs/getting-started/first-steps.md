
# First Steps

This page walks you through what to do right after installing the OpenFrame CLI (`openframe`): the first things to run, the configuration choices you will be asked to make, a tour of the key command groups, and where to go when something does not work.

The OpenFrame CLI provisions Kubernetes clusters (locally via k3d, or in the cloud via GKE/EKS through Terraform) and deploys the [OpenFrame](https://openframe.ai) platform onto them using ArgoCD's app-of-apps pattern. The platform's application code itself lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository, which the CLI clones and deploys for you — you never need to clone it yourself.

> If you have not installed the CLI yet, see [Prerequisites](./prerequisites.md) and [Quick Start](./quick-start.md) first. This page assumes the `openframe` binary is already on your `$PATH`.

## The First 5 Things To Do

### 1. Confirm the CLI is installed and check its version

Run the root command without arguments, or ask for help, to confirm the binary resolved correctly and see the full command tree:

```bash
openframe --help
```

The root command (`cmd/root.go`) also resolves build-time version metadata and renders the CLI's pinned dependency versions, so this is a quick way to confirm you are running the binary you expect.

### 2. Check that your prerequisites are in place

Before creating a cluster or installing the platform, verify the tools the CLI needs for your target cluster type are present:

```bash
openframe prerequisites check
```

Each cluster type has a different tool set:

| Cluster type | Required tools |
|---|---|
| `k3d` (local) | Docker, k3d, Helm |
| `eks` (AWS) | Terraform, AWS CLI |
| `gke` (GCP) | Terraform, gcloud, gke-gcloud-auth-plugin |

If anything is missing, let the CLI install it for you:

```bash
openframe prerequisites install
```

Binaries the CLI installs itself (k3d, Helm, mkcert, Terraform, infracost) are downloaded pinned to exact versions and checksum-verified before use — never via an unverified `curl | bash` pattern (see `internal/shared/download/pins.go` and `internal/shared/download/verify.go`).

> **Windows users:** the native Windows binary automatically re-executes itself inside WSL2 before any cluster command runs, because the local cluster (Docker + k3d) and the Kubernetes client need to share a network namespace a native Windows process cannot reach reliably. If WSL2 or a Linux build of the CLI is missing, the launcher (`internal/shared/wsllauncher/`) installs a verified Linux binary automatically.

### 3. Bootstrap a local cluster and install the platform

The fastest path to a running OpenFrame platform is the single staged `bootstrap` flow, which creates a local k3d cluster and installs ArgoCD plus the app-of-apps in one step:

```bash
openframe bootstrap my-cluster
```

For CI or scripted environments, skip every interactive prompt with:

```bash
openframe bootstrap my-cluster --non-interactive
```

Internally, `bootstrap` validates the Helm values file, provisions the cluster, installs ArgoCD, clones the chart repository, deploys the app-of-apps, and waits for ArgoCD Applications to report Synced/Healthy before printing a summary card with cluster, stage, and access hints. If you would rather drive each stage yourself, see step 4 below and the `openframe cluster` / `openframe app` command groups.

### 4. Check the platform's status

Once a bootstrap or install finishes, confirm everything came up healthy:

```bash
openframe app status
```

For a live view, add `--watch`, or for a full interactive terminal UI (k9s-style), add `--interactive`:

```bash
openframe app status --interactive
```

This continues the task in the [Check OpenFrame Application Status](./how-to/check-openframe-application-status.md) how-to guide, which covers reading the status report and the interactive TUI in more depth.

### 5. Find out how to reach the platform

After the platform reports healthy, get the access details (URLs, ArgoCD credentials/context) for the cluster you just stood up:

```bash
openframe app access
```

Most read commands, including `status` and `access`, support `--output json|yaml` if you want to pipe the result into a script instead of reading it interactively.

## Common Initial Configuration

### Choosing a cluster type

The `cluster` command group manages the full lifecycle — `create`, `delete`, `list`, `status`, `use`, `cleanup` — across three backends:

| Type | Where it runs | Provisioned via |
|---|---|---|
| `k3d` | Local, Docker-based | k3d provider |
| `eks` | AWS | Terraform (`internal/cluster/providers/eks/templates/main.tf`) |
| `gke` | GCP | Terraform (`internal/cluster/providers/gke/templates/main.tf`) |

Each cluster command is gated by type-aware prerequisite checks, so running `openframe cluster create --type eks` without the AWS CLI or Terraform installed will tell you what is missing rather than failing deep into a Terraform apply. `cluster list --all` additionally discovers externally-created cloud clusters, not just ones the CLI created. To build a cluster yourself step by step (outside the combined `bootstrap` flow), see [Create a Local Kubernetes Cluster](./how-to/create-a-local-kubernetes-cluster.md).

### Configuring Helm values for the platform install

When you install or reconfigure the platform with `openframe app install`, the CLI reads and writes a Helm values file in your working directory, `openframe-helm-values.yaml` (the constant `DefaultHelmValuesFile` in `internal/chart/utils/config/paths.go`). You are offered two configuration modes:

- **Default configuration** — uses the existing `openframe-helm-values.yaml` as-is (or creates a default one), with no prompts.
- **Interactive configuration** — walks you through three sections in order: the OSS repository branch, Docker registry credentials, and ingress type.

The ingress step is the one worth understanding up front, since it decides how you reach the platform:

| Option | Use case |
|---|---|
| **Localhost** | Local-only visibility, no external exposure |
| **Ngrok** | External visibility, with an optional CIDR-based IP allowlist |

If you choose Ngrok, the wizard links you to the Ngrok dashboard to create a domain, generate an API key, and add a tunnel auth token; all three are collected and immediately registered as redacted secrets so they never leak into verbose logs or error output (`internal/shared/redact`). Any credentials you enter (Docker registry password, Ngrok API key/auth token) are handled the same way.

To change the deployed Git ref later instead of re-running the full wizard, use the dedicated upgrade mode rather than re-installing — see [Install OpenFrame Onto a Cluster](./how-to/install-openframe-onto-a-cluster.md), which continues the configuration task described here in more detail.

### Switching the active cluster context

If you manage more than one cluster, `openframe cluster use` switches the kube-context the CLI targets, and most `app` subcommands accept an explicit `--context` flag so a command never silently acts against whatever context happens to be current. This matters most for `app uninstall`, where acting on the wrong cluster is destructive — the CLI rejects stray positional arguments on `app` subcommands for exactly this reason (see `cmd/app/app.go`).

## Exploring Key Features

The CLI is organized around three core abstractions:

```mermaid
graph TB
    subgraph CliLayer["CLI Layer"]
        Bootstrap[bootstrap]
        Cluster[cluster]
        App[app]
        Prereq[prerequisites]
        Update[update]
    end

    subgraph Domain["Domain Services"]
        ClusterSvc["ClusterService"]
        ChartSvc["ChartService"]
        AppStatus["Status Service"]
        PrereqFw["Prerequisites Runner"]
        SelfUpdate["Self-Update"]
    end

    Bootstrap --> ClusterSvc
    Bootstrap --> ChartSvc
    Cluster --> ClusterSvc
    App --> ChartSvc
    App --> AppStatus
    Prereq --> PrereqFw
    Update --> SelfUpdate
```

### `openframe bootstrap`

Chains cluster creation and platform install into one staged flow — the fastest route from nothing to a running platform. See `cmd/bootstrap/bootstrap.go` and `internal/bootstrap/service.go`.

### `openframe cluster`

Full cluster lifecycle (`create`, `delete`, `list`, `status`, `use`, `cleanup`) across k3d, EKS, and GKE. Each provider implements a common `Provider` interface (`internal/cluster/provider/factory.go`), so the rest of the CLI does not need to know which backend it is talking to. When you are done experimenting, [Uninstall OpenFrame and Clean Up Clusters](./how-to/uninstall-openframe-and-clean-up-clusters.md) covers tearing a cluster back down safely.

### `openframe app`

Deploys and manages the platform on an existing, reachable cluster via ArgoCD:

- `install` — installs ArgoCD and the app-of-apps.
- `upgrade` — two mutually exclusive modes: `--ref` to change the deployed ref, or `--sync` (the default) to force a re-sync.
- `status` — aggregates cluster health and ArgoCD Application sync/health into a report, with `--watch` and `--interactive` views.
- `access` — surfaces how to reach the deployed platform.
- `uninstall` — ordered teardown: deletes ArgoCD Applications, uninstalls Helm releases, clears finalizers.

### `openframe prerequisites`

Checks and installs the OS-appropriate tool set for your chosen cluster `--type`, driven by an OS-aware framework in `internal/prerequisites/runner.go`.

### `openframe update`

Self-updates the CLI itself:

```bash
openframe update          # update to latest
openframe update check    # check without installing
openframe update rollback # offline rollback to the previous binary
```

Self-update checks a specific release, verifies its checksum and Sigstore/cosign signature before installing, and keeps a previous binary around for rollback (`internal/shared/selfupdate/`). This is the command the [Upgrade and Self-Update the OpenFrame CLI](./how-to/upgrade-and-self-update-the-openframe-cli.md) how-to guide walks through step by step.

### Automation-friendly output

Across the board, read commands accept `--output json|yaml` for machine-readable output, and `--non-interactive` suppresses every prompt — useful once you move from exploring the CLI by hand to scripting it in CI.

## Where To Get Help

- **In-CLI help** — every command and subcommand supports `--help`, e.g. `openframe app install --help`, and shows usage, flags, and examples.
- **Architecture reference** — for a deeper look at how the pieces fit together, see the [Architecture Overview](../reference/architecture/overview.md), the [Ecosystem](../reference/architecture/ecosystem.md) page describing how this CLI relates to the rest of the OpenFrame platform, and the [Architecture Diagrams](../diagrams/architecture/README.md).
- **Development docs** — if you want to build or modify the CLI itself, start at the [Development](../development/README.md) section, including [Environment Setup](../development/setup/environment.md), [Local Development](../development/setup/local-development.md), [Testing](../development/testing/README.md), and [Contributing Guidelines](../development/contributing/guidelines.md). Security-relevant conventions (secret redaction, verified downloads, signed self-updates) are covered in [Security](../development/security/README.md).
- **Community support** — OpenFrame does not use GitHub Issues or GitHub Discussions. All community support, questions, and discussion happen on the OpenMSP Slack community: join at [openmsp.ai](https://www.openmsp.ai/) or directly via the [Slack invite link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA).
- **Releases** — binaries and release notes are published at [github.com/flamingo-stack/openframe-cli/releases](https://github.com/flamingo-stack/openframe-cli/releases).

With the CLI installed, prerequisites checked, and your first cluster bootstrapped, you now have a running OpenFrame platform. From here, the how-to guides linked above cover each task — creating clusters, installing onto existing ones, checking status, upgrading, and cleaning up — in more operational detail than this overview.
