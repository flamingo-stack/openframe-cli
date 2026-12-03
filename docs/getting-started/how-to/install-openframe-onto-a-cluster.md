# How to Install OpenFrame onto a Cluster

derson# How to Install OpenFrame onto a Cluster

This tutorial walks a cluster operator through deploying the OpenFrame platform (ArgoCD plus the app-of-apps) onto an existing, reachable Kubernetes cluster using the `openframe` CLI.

## Prerequisites

Before you start, check that each of the following is true:

- You have a terminal with the `openframe` CLI binary installed and runnable (for example `openframe --help` prints the command list). If you have not installed the CLI yet, download the correct archive for your platform from the releases page at `https://github.com/flamingo-stack/openframe-cli/releases/latest` — for Windows (amd64) the direct download is `openframe-cli_windows_amd64.zip`.
- You already have a Kubernetes cluster that is online and reachable. This can be a local cluster created with `openframe cluster create`, or any other cluster you created directly — `openframe app install` does not create a cluster for you.
- Your machine meets the platform's recommended capacity: roughly 6 CPU cores and 24 GB of RAM available to the target cluster (the minimum supported configuration is 24 GB RAM, 6 CPU cores and 50 GB disk; 32 GB RAM, 12 CPU cores and 100 GB disk is recommended for comfortable headroom). The install proceeds even on a smaller cluster, but you will see a warning.
- Docker is running if your target is a local k3d cluster.
- You know which kube-context points at the cluster you want to install onto. Run `kubectl config get-contexts` (or let the CLI prompt you, described below) to confirm the context name.
- On Windows, be aware that cluster commands re-launch the CLI inside WSL2 automatically, since the local cluster networking is only reachable reliably from inside WSL2.

## Steps

1. Open a terminal and confirm the CLI is on your `$PATH` by running `openframe --help`; you should see the top-level command list, including the `app`, `cluster`, `bootstrap`, `prerequisites`, and `update` command groups.
2. If you do not already have a cluster to install onto, create one first — this is a separate task; see the dedicated guide for creating a local cluster before continuing.
3. Run `openframe app install` with no arguments to start an interactive installation. If you want to target a specific cluster by name instead, run `openframe app install <cluster-name>`.
4. When prompted to choose a kube-context (this prompt only appears when you ran `openframe app install` with no cluster name and without `--non-interactive` or `--dry-run`), select the context that points at your target cluster.
5. If the CLI reports that the selected cluster is smaller than the recommended size (about 6 cores / 24GB RAM), decide whether to continue anyway — the warning does not block the install, it is informational only.
6. Watch the terminal as the CLI installs ArgoCD first, then deploys the app-of-apps from the configured GitHub repository (by default the `flamingo-stack/openframe-oss-tenant` repository on its default branch), and finally waits for every ArgoCD Application to reach a synced and healthy state.
7. If you need to deploy a specific branch or release tag of the platform instead of the default branch, re-run the command with the `--ref` flag, for example `openframe app install --ref 1.0.48` for a release tag or `openframe app install --ref develop` for a branch.
8. If you are installing from a CI/CD pipeline or any non-interactive environment, run `openframe app install --non-interactive` instead; this skips all prompts and uses the existing `openframe-helm-values.yaml` file rather than asking you to configure one.
9. To target an exact kube-context without going through the interactive selector (useful for scripting), run `openframe app install --context <context-name>`.
10. To preview what would be installed without making changes, run `openframe app install --dry-run`.
11. After the command finishes, confirm the result the way the message on screen tells you — if it printed a success message, the installation completed; if it printed an error, follow the on-screen guidance before retrying.

## Expected Result

When the install completes successfully, the CLI has installed ArgoCD with its custom values, deployed the app-of-apps from the GitHub repository, and waited until all ArgoCD Applications report as synced and healthy. You can confirm the platform is up afterward by checking its status, which is a separate task covered by the status-checking guide. If you ran `openframe bootstrap` instead of `openframe app install` (the combined cluster-creation-plus-install flow), you additionally see a summary card listing the cluster, the stages that ran, and access hints at the end.

## Troubleshooting

- **"`<command>` takes no positional arguments (got `<args>`) — use `--context` to target a cluster"** — you passed a cluster name or other stray argument to a command that only accepts targeting via a flag. Re-run the command using `--context <context-name>` instead of a positional argument.
- **Git ref / branch errors during install** — if the `--ref` you supplied does not exist in the chart repository, the CLI fails fast before touching the cluster and shows an actionable panel naming the problem branch; correct the `--ref` value and re-run `openframe app install`.
- **Cluster smaller than recommended** — this is a warning, not a failure; the message names the recommended cores/RAM and the install continues automatically unless you choose to stop it yourself.
- **Command exits with a non-zero code** — the CLI preserves the exact exit code of any underlying tool it shells out to (such as Helm), so the exit code itself is a hint about which underlying step failed; check the terminal output immediately above the failure for the specific error text.
- For any other failure, re-read the error text printed in the terminal: OpenFrame CLI prints explanatory text and does not require you to inspect logs elsewhere for this command.
