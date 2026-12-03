# How to Uninstall OpenFrame and Clean Up Clusters

This guide walks a cluster operator through removing the OpenFrame application from a cluster, deleting a cluster entirely, and reclaiming disk space on clusters that remain — using the `openframe` CLI.

## Prerequisites

- The `openframe` CLI is installed and runs from a terminal (check with `openframe --help`).
- You have at least one cluster already created with `openframe cluster create` (or another reachable cluster), and you know whether you want to remove just the OpenFrame application or the whole cluster.
- Your current kube-context points at the cluster you intend to act on, or you know the `--context` name to pass explicitly — the CLI prints the active context before any destructive `app` subcommand runs, so you can check it there.
- For `openframe app uninstall` you need `helm` available and a reachable cluster; the install/upgrade prerequisite checks (Docker, k3d, terraform, cloud CLIs) are not required for this command.
- For `openframe cluster delete` or `openframe cluster cleanup` against a local k3d cluster, Docker and the rest of the k3d-type prerequisites must be in place (the command checks and reports if something is missing).
- For `openframe cluster delete` against an EKS or GKE cluster, the matching cloud tooling (terraform and the cloud CLI) must be installed, since this command detects the cluster type before deleting.
- You are prepared for data loss: removing the OpenFrame application or deleting a cluster removes the ArgoCD applications, Helm releases, and (for cluster delete) the cluster's infrastructure.

## Steps

1. Check which kube-context is active and which clusters exist by running `openframe cluster list`, so you know the exact cluster name to target.
2. To remove only the OpenFrame application and keep the cluster, run `openframe app uninstall`. Add `--context <name>` to target a specific cluster instead of the current context, and add `--delete-namespace` if you also want the `argocd` namespace removed.
3. Confirm the prompt that appears: "Remove ArgoCD and all OpenFrame apps from the current kube-context? The cluster itself is kept." (or "...from context "<name>"..." when `--context` was given). Type the confirmation to proceed, or answer no to cancel.
4. If you are scripting this and want to skip the prompt, run `openframe app uninstall --yes` instead of answering interactively.
5. To remove an entire cluster (OpenFrame and the cluster's infrastructure together), run `openframe cluster delete` with no arguments for an interactive selection, or `openframe cluster delete <NAME>` to target one directly.
6. When deleting an EKS or GKE cluster, retype the cluster's exact name at the prompt the CLI shows, since cloud clusters require this stronger confirmation before any billed infrastructure is destroyed. Pass `--force` instead if you are automating the delete and want to skip this prompt.
7. To reclaim disk space on a cluster you are keeping (without removing any application or namespace), run `openframe cluster cleanup` with no arguments for interactive cluster selection, or `openframe cluster cleanup <NAME>` to target one directly. Add `--force` to skip its confirmation.
8. After an `app uninstall`, re-install the platform at any time by running `openframe app install` on the same cluster — the message printed at the end of uninstall repeats this exact command.

## Expected Result

- After `openframe app uninstall` completes successfully, you see: "Removed `<N>` application(s) and `<N>` Helm release(s)." followed by "The cluster was left running. Re-install any time with: `openframe app install`". If you passed `--delete-namespace` and it succeeded, you also see "Deleted the argocd namespace."
- If you answer no to the uninstall confirmation, you see "Uninstall cancelled." and nothing is removed.
- After `openframe cluster delete` completes, the CLI reports a friendly success message for the delete operation and the cluster no longer appears in `openframe cluster list`.
- If you mistype the cluster name at the EKS/GKE retype-to-confirm prompt, you see "Cluster name did not match — nothing was deleted" and the cluster is left untouched.
- After `openframe cluster cleanup` completes, the CLI prints a cleanup summary for the cluster; unused container images are pruned from its nodes, while installed applications, Helm releases and namespaces are left in place.

## Troubleshooting

- **"refusing to destroy cloud cluster '<name>' non-interactively; pass --force to confirm"** — you ran `openframe cluster delete` against an EKS or GKE cluster in a non-interactive session without `--force`. Add `--force` to the command to proceed, or run it interactively so you can retype the cluster name.
- **"`<command>` takes no positional arguments (got "<args>") — use --context to target a cluster"** — you passed extra words after `openframe app uninstall` (or another `app` subcommand). Remove the stray argument and use `--context <name>` instead to target a specific cluster.
- **"could not connect to the cluster"** — `openframe app uninstall` could not reach the cluster for the resolved context. Verify the context with `openframe cluster list` or `openframe cluster status`, and check that the cluster is actually running before retrying.
- **"uninstall failed: ..."** — the uninstall stopped partway through (for example, while removing ArgoCD applications or a Helm release). The message that follows names the step that failed; address that condition and re-run `openframe app uninstall`.
- **Cluster-type tool missing during `cluster delete` or `cluster cleanup`** — the CLI detects the cluster's type first (k3d, EKS, or GKE) and only then checks the tools that type needs (for example Docker/k3d for a local cluster). If a required tool is missing, install it before retrying; the material does not show a single combined prerequisite-install command for this path, so follow whatever the CLI reports is missing.
