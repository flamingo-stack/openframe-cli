# How to Check OpenFrame Application Status

at # How to Check OpenFrame Application Status

This tutorial shows an OpenFrame operator how to check whether the OpenFrame platform is up and running on a cluster, using the `openframe app status` command.

## Prerequisites

- The OpenFrame CLI (`openframe`) is installed and runs from your terminal.
- You have a cluster that OpenFrame has been deployed onto — one created with `openframe cluster create`, created by you directly, or any other reachable cluster where you previously ran `openframe app install`.
- Your current kube-context points at the right cluster, or you know the context name to pass with `--context`. The status command prints a one-line reminder of the current kube-context before it runs, so you can confirm you are pointed at the right cluster.
- The cluster's Kubernetes API is reachable from your machine (for a local k3d cluster, Docker must be running).

## Steps

1. Open a terminal and run `openframe app status` to check the platform on your current kube-context.
2. If you need to target a different cluster, add the context flag: `openframe app status --context <context-name>` (for example, `openframe app status --context k3d-openframe-dev`). Do not pass the cluster name as a plain argument — the command takes no positional arguments and rejects one, naming `--context` as the correct way to target a cluster.
3. To keep the status on screen and have it refresh automatically every few seconds, run `openframe app status --watch` (short form `-w`). Press Ctrl+C to stop watching.
4. To open the interactive, navigable view instead, run `openframe app status --interactive` (short form `-i`). This opens a small screen where the arrow keys (or `j`/`k`) move between applications, `enter` opens an application's detail (revision, conditions, operation state), `s` triggers a sync of the selected application, `r` refreshes, and `q` or `esc` quits.
5. To get the status as structured data instead of the formatted table, add `--output json` or `--output yaml`, for example `openframe app status --output json`. This mode cannot be combined with `--watch` or `--interactive`.

## Expected Result

When the cluster is reachable and applications are found, `openframe app status` (plain text mode) prints:

- A success line: `Cluster reachable (<ready>/<total> nodes ready)`.
- A table with columns `APPLICATION`, `SYNC`, `HEALTH` — one row per OpenFrame ArgoCD application.
- A one-line summary such as `<synced>/<total> synced, <healthy>/<total> healthy — READY` (printed as a success line when every application is Synced and Healthy) or the same line ending in `NOT READY` (printed as a warning) when some are not.
- If an ArgoCD admin password is available, an access block is printed after the summary.

In `--watch` mode, the same information re-renders in place with a header line showing the current time, the refresh interval (`refresh 3s`), and a reminder that Ctrl+C exits.

In `--interactive` mode, the header shows the same one-line summary, followed by the application list (`NAME`, `SYNC`, `HEALTH` columns, with the selected row highlighted) and a footer: `↑/↓ navigate · enter detail · s sync · r refresh · q quit`.

With `--output json`, the result is a JSON object with fields including `reachable`, `nodesReady`, `nodesTotal`, `ready`, `summary`, `total`, `synced`, `healthy`, and an `applications` array of `{name, sync, health}` objects.

## Troubleshooting

- **"Cluster is not reachable. Is it running and is your kube-context correct?"** — Shown when the cluster cannot be reached at all and no applications could be listed either. Confirm the cluster is running and that your kube-context (or the context passed via `--context`) is correct.
- **"Cluster node health could not be read"** (shown as a warning, followed by the application table) — The API server answered and applications were listed, but reading node health failed, commonly because the credential in use does not have cluster-wide permission to list nodes. The application table and summary are still shown and can be trusted; only node readiness is unknown.
- **"No OpenFrame applications found — is it installed? Run: openframe app install"** — The cluster is reachable but no OpenFrame ArgoCD applications were found. Install the platform first.
- **`"app status" takes no positional arguments (got "...") — use --context to target a cluster`** — You passed a cluster name directly after `status`. Re-run the command using `--context <name>` instead.
- **`--watch/--interactive are live terminal views and cannot combine with --output <format>`** — Drop `--output` when using `--watch` or `--interactive`, or drop those flags when you need machine-readable output.
- **`--watch/--interactive need an interactive terminal (and cannot combine with --plain)`** — These views require a real terminal session; run the plain `openframe app status` command instead when scripting or in a non-interactive shell.
