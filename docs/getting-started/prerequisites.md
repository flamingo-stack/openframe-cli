
# Prerequisites

This page lists what you need installed and configured before working with **OpenFrame CLI** (`github.com/flamingo-stack/openframe-cli`), the Go-based command-line tool that provisions Kubernetes clusters and deploys the OpenFrame platform onto them. Use the verification commands at the end to confirm your machine is ready before moving on to [Quick Start](./quick-start.md).

> **Scope note:** OpenFrame CLI is a standalone binary, not an application you build from a `docker-compose.yml`. The platform it deploys (ArgoCD app-of-apps, OpenFrame services) lives in the separate [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository, which the CLI clones at install/bootstrap time — you do not need to clone that repository yourself first.

## Who This Is For

- **End users** who want to run `openframe bootstrap` to stand up a local or cloud cluster and install the platform — install the released binary only; no Go toolchain required.
- **Contributors** who want to build the CLI from source, run its test suite, or produce release binaries — need the Go toolchain and the tools under `make test-tfvalidate` / `make lint`.

## Required Software And Versions

| Tool | Minimum / Pinned Version | Why It's Needed | Required For |
|---|---|---|---|
| Go | 1.26.0, toolchain `1.26.5` (see `go.mod`) | Building the CLI from source; `go.mod` pins the toolchain because Go 1.26.0/1.26.1 crash intermittently on `windows-amd64` | Building from source only |
| Docker | Recent stable release | Backs the local k3d cluster (`openframe cluster create` with the k3d type); checked by the CLI's own prerequisite framework | Local (k3d) clusters |
| k3d | Pinned version, auto-downloaded and checksum-verified by the CLI (`internal/shared/download/pins.go`) | Creates/destroys the lightweight local Kubernetes cluster | Local (k3d) clusters |
| Helm | Pinned version, auto-downloaded and checksum-verified by the CLI | Installs ArgoCD and the app-of-apps chart (`internal/chart/providers/helm/`) | All cluster types |
| Terraform | `>= 1.15.0` (see `internal/cluster/providers/eks/templates/main.tf`, `internal/cluster/providers/gke/templates/main.tf`) | Provisions EKS/GKE clusters and their networking | Cloud (EKS/GKE) clusters |
| AWS CLI | Recent stable release, configured with valid credentials | Resolves AWS identity and lets `aws eks get-token` authenticate `kubectl`/Helm against the created cluster | EKS clusters |
| gcloud CLI + `gke-gcloud-auth-plugin` | Recent stable release | Authenticates against GKE; required by `client-go`'s exec-based auth for GKE contexts | GKE clusters |
| mkcert | Pinned version, auto-downloaded and checksum-verified by the CLI | Generates local TLS certificates for the `localhost` ingress mode | Local ingress (k3d, localhost mode) |
| infracost | Pinned version, auto-downloaded and checksum-verified by the CLI | Cost preview before provisioning cloud clusters | Cloud (EKS/GKE) clusters, cost preview step |
| golangci-lint | Recent stable release | Lint target (`make lint`): govet, staticcheck, errcheck, gosec, ineffassign | Contributors only |

> Docker, Terraform, AWS CLI and the gcloud CLI are expected to already be on `$PATH`; the CLI verifies them but does not install them. k3d, Helm, mkcert, and infracost are downloaded directly by the CLI itself at pinned, checksum-verified versions (`internal/shared/download/`), never via an unverified `curl | bash` pattern — you do not need to pre-install these four.

Run `openframe prerequisites check --type <k3d|eks|gke>` to see exactly which of these your chosen cluster type needs and whether each is currently satisfied (see [How to Create a Local Kubernetes Cluster](./how-to/create-a-local-kubernetes-cluster.md) for the walkthrough).

## System Requirements

| Resource | Minimum | Recommended |
|---|---|---|
| RAM | 24 GB | 32 GB |
| CPU | 6 cores | 12 cores |
| Disk | 50 GB free | 100 GB free |

These sizing figures reflect running the full OpenFrame platform (ArgoCD, app-of-apps, and the OpenFrame services it deploys) on a local k3d cluster on your machine — not the CLI binary itself, which is a small, lightweight process. Cloud cluster types (EKS/GKE) shift the resource burden onto the node group Terraform provisions (see `instance_type`, `min_nodes`/`max_nodes`/`desired_nodes` variables in `internal/cluster/providers/eks/templates/main.tf` and `internal/cluster/providers/gke/templates/main.tf`), so your local machine only needs enough headroom to run Terraform, Helm, and `kubectl`-style API calls.

**Operating systems:**

- **macOS** — supported natively.
- **Linux** — supported natively.
- **Windows** — the native Windows binary re-executes itself inside **WSL2** before any cluster command runs (`internal/shared/wsllauncher/launcher.go`), because the local cluster (Docker + k3d) and the Kubernetes client need to share a network namespace that a native Windows process cannot reach reliably. The launcher auto-installs a verified Linux binary inside WSL2 on first use. Ensure WSL2 is installed and enabled before running cluster commands on Windows.

## Account / Access Requirements

| Requirement | Needed For |
|---|---|
| Docker daemon running and reachable | Local (k3d) clusters |
| AWS account with credentials configured (for example via `aws configure` or environment credentials) and permission to create VPCs, EKS clusters, managed node groups, and IAM roles | EKS clusters — Terraform's `enable_cluster_creator_admin_permissions` setting means the identity that runs Terraform becomes the cluster admin, and that same identity is used later by `aws eks get-token` |
| GCP project with the Compute Engine and Kubernetes Engine APIs enabled, and `gcloud` authenticated against it | GKE clusters — the CLI enables required project APIs before Terraform runs; project-level API toggles are deliberately not managed by Terraform itself |
| GitHub access to the public [`flamingo-stack/openframe-oss-tenant`](https://github.com/flamingo-stack/openframe-oss-tenant) repository | All installs — the chart service clones this repository to deploy the app-of-apps; it is a public repository, so no credentials are required by default |
| (Optional) Docker registry credentials | Only if your deployment needs private container images — configured interactively during `openframe app install` via the Docker registry configurator (`internal/chart/ui/configuration/docker.go`) |
| (Optional) Ngrok account | Only if you choose external/ngrok ingress instead of localhost ingress during interactive chart configuration (`internal/chart/ui/configuration/ingress.go`); sign up at `https://dashboard.ngrok.com` |
| OpenMSP Slack community access | Support and discussion — this project does not use GitHub Issues or Discussions; join via the invite link on [openmsp.ai](https://www.openmsp.ai/) |

## Environment Variables

| Variable | Purpose | Required? |
|---|---|---|
| `OPENFRAME_SIGN` | Gate for binary signing during release builds (`scripts/sign-binary.sh`); must be set to `1` for signing to run | Release maintainers only — never needed for normal use or local builds |
| `SIGNING_IDENTITY`, `KEYCHAIN_PATH`, `APPLE_ID_USERNAME`, `APPLE_ID_PASSWORD`, `APPLE_TEAM_ID` | macOS codesign and notarization during release signing | Release maintainers only, macOS signing path |
| `JSIGN_JAR`, `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_SIGNING_ENDPOINT`, `AZURE_CODE_SIGNING_ACCOUNT_NAME`, `AZURE_CERTIFICATE_PROFILE_NAME` | Windows Authenticode signing via Azure Trusted Signing during release signing | Release maintainers only, Windows signing path |

> End users running `openframe bootstrap`, `openframe cluster create`, or `openframe app install` do not need to set any environment variables themselves; the CLI's interactive wizard collects what it needs (cluster name, branch, Docker registry credentials, ingress mode) at runtime and writes it to `openframe-helm-values.yaml` in the working directory. Cloud credentials (AWS/GCP) are picked up from your existing AWS CLI / gcloud CLI configuration rather than CLI-specific environment variables.

## Verification Commands

Confirm the essentials are on your `$PATH` and reachable before running any OpenFrame CLI command:

```bash
# Core toolchain (only needed if building from source)
go version

# Docker (needed for local k3d clusters)
docker info

# Cloud CLIs (only needed for the cluster type you intend to use)
aws sts get-caller-identity   # EKS
gcloud auth list               # GKE
```

Once the `openframe` binary is installed (see [Quick Start](./quick-start.md)), let the CLI verify everything else for you — it downloads and checksum-verifies k3d, Helm, mkcert, Terraform, and infracost itself, and checks for Docker/AWS CLI/gcloud where it cannot install them:

```bash
# Check prerequisites for a local k3d cluster
openframe prerequisites check --type k3d

# Check prerequisites for a cloud cluster
openframe prerequisites check --type eks
openframe prerequisites check --type gke

# Install any missing prerequisites the CLI can manage itself
openframe prerequisites install --type k3d
```

Finally, confirm the CLI itself is installed and reports a version:

```bash
openframe --version
```

If any check fails, the CLI prints which tool is missing and, for the auto-downloaded tools (k3d, Helm, mkcert, Terraform, infracost), installs it without further input. For externally-managed tools (Docker, the AWS CLI, the gcloud CLI), follow the CLI's printed guidance for your platform, then re-run the check command.

Once every prerequisite check passes, continue to [Quick Start](./quick-start.md) or go straight to [How to Create a Local Kubernetes Cluster](./how-to/create-a-local-kubernetes-cluster.md).
