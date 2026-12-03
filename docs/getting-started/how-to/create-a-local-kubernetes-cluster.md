# How to Create a Local Kubernetes Cluster

This task lets anyone running the `openframe` command-line tool stand up a local Kubernetes cluster on their own machine, ready for the OpenFrame platform to be installed onto it afterward.

### Prerequisites

Before you start, check the following:

- You have a terminal with the `openframe` binary available on your `$PATH` (installed per the platform-specific instructions for your OS — for example, the Windows AMD64 release archive, `openframe-cli_windows_amd64.zip`, from the GitHub Releases page).
- Docker is installed and running — `openframe cluster create` provisions a local cluster backed by Docker containers (via k3d), so Docker must be reachable before the command can succeed.
- Your machine meets the hardware minimums: 24 GB RAM, 6 CPU cores, and 50 GB of free disk (32 GB RAM, 12 CPU cores, and 100 GB disk recommended).
- You are not required to install k3d or Helm yourself first — the CLI's prerequisite check installs the tools a local (`k3d`-type) cluster needs automatically, prompting you if something is missing.
- On Windows, be aware that the native binary re-executes itself inside WSL2 before any cluster command runs, since the local cluster and its network namespace are only reliably reachable from inside WSL2 — the material does not show the exact WSL2 setup prompts, so if you are prompted to install or configure WSL2, follow the on-screen instructions.

### Steps

1. Open a terminal and run `openframe cluster create` with no arguments to start the guided flow for a new local cluster.
2. At the "How would you like to create your cluster?" selection, choose **Default configuration** (press Enter) for a quick cluster with default settings, or choose **Interactive configuration** to answer the configuration wizard step by step (cluster name, cluster type, node count, and Kubernetes version).
3. If you want to name the cluster yourself without the full wizard, run `openframe cluster create <NAME>` instead, substituting your chosen name, and then make the same mode selection in step 2.
4. If you prefer to skip all prompts entirely, run `openframe cluster create --skip-wizard`, optionally combined with flags such as `--nodes 3` to set the node count directly (for example: `openframe cluster create --nodes 3 --type k3d --skip-wizard`).
5. Watch the configuration summary the CLI prints before creating anything (shown automatically for dry-run or `--skip-wizard` runs, or with `--verbose`); if you only want to preview this without creating a cluster, add `--dry-run`.
6. Let the CLI check and, if needed, install the local-cluster prerequisites (Docker, k3d, Helm) — this happens automatically once the cluster type is known.
7. Wait while the CLI provisions the k3d cluster, waits for the Kubernetes API and cluster nodes to become ready, and switches your kubectl context to the new cluster automatically.

### Expected Result

When cluster creation finishes, the CLI's kubectl context has already been switched to the new cluster's context, named `k3d-<your-cluster-name>` (for example `k3d-openframe-dev` for the default name). In verbose mode you see confirmation lines such as "Switched kubectl context to k3d-<cluster-name>" and "Cluster API and nodes are ready." You now have a working local Kubernetes cluster with no platform components installed yet; installing OpenFrame onto it is a separate step, covered in "Install OpenFrame onto a Cluster."

### Troubleshooting

- **"node count must be at least 1: `<N>`"** — you ran `--skip-wizard` with an explicit `--nodes` value of 0 or less; re-run with a positive node count.
- **"--min-nodes must be at least 1 (a zero-node floor is not supported; omit the flag for the default of 1)"** or **"--max-nodes must be at least 1 (omit the flag for the default of 4)"** — these only apply to cloud cluster types, not local k3d clusters, but if you see them while scripting cluster creation, omit the flag to use the built-in default instead of passing 0.
- **"cluster created but not reachable: ..."** — the cluster was created but the CLI could not confirm the Kubernetes API or nodes became ready; this can happen on slow Docker networking. The material does not show a specific recovery command beyond re-running cluster creation or checking status.
- **Cluster with the same name already exists** — `openframe cluster create` leaves an existing cluster of the same name untouched and reuses it rather than recreating it; delete it first if you want to start from scratch.
- If Docker is not running or not installed, the prerequisite check step will surface this before cluster creation proceeds — the material does not detail the exact wording of that message, so follow whatever guidance the CLI prints for your OS.
