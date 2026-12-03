# How to Upgrade and Self-Update the OpenFrame CLI

This task walks a cluster operator through checking the installed `openframe` CLI binary for a newer release, updating it in place, and rolling back if an update goes wrong; it is for whoever runs `openframe` commands from their own terminal (not for editing the CLI's source).

> `openframe update` replaces the `openframe` binary on disk with a new one from GitHub Releases. It is separate from `openframe app upgrade`, which upgrades the OpenFrame platform running inside a cluster — see the `openframe app upgrade` command if that is what you need instead.

## Prerequisites

- You can run `openframe --version` from your terminal and get a version number back, confirming the CLI is already installed and on your `$PATH`.
- You are on macOS or Linux. The running `openframe` binary refuses to self-update on the native Windows launcher (see Troubleshooting below) — on Windows, re-run the Windows installer instead.
- You have an internet connection that can reach GitHub (the CLI downloads release archives and checksums from GitHub Releases).
- The directory containing the `openframe` binary is writable by your user. If `openframe` was installed by a package manager or with elevated privileges, self-update cannot write to that location.
- You know whether you want the latest release or a specific version/tag (for example `v1.4.0`).

## Steps

1. Check your current version by running `openframe --version` in your terminal.
2. Check whether an update is available, without changing anything, by running `openframe update check`.
3. Read the message: `openframe update check` prints either `Up to date (<version>).`, `Update available: <current> → <latest>` (followed by the release URL), or, on a development build, `Development build — no release to compare against.`
4. If you want machine-readable output instead, run `openframe update check --output json` or `openframe update check --output yaml`.
5. Update to the latest release by running `openframe update`.
6. Confirm the prompt when asked `Update from <current> to <latest>?` (or `Downgrade`/`Switch`/`Reinstall`, depending on the version direction) by typing the confirmation the prompt expects.
7. To skip the confirmation prompt (for example in a script), run `openframe update --yes` instead of answering the prompt.
8. To switch to a specific release instead of the latest, run `openframe update <version>` (for example `openframe update v1.4.0`); this works for both newer and older versions.
9. To reinstall the currently running version, run `openframe update --force`.
10. Wait for the CLI to report progress: it shows `Checking for updates...`, then `Verifying the staged binary...`, then `Downloading openframe <version>...`, and finally either success or a failure message.
11. If an update ever leaves you on a version you don't want, run `openframe update rollback` to revert to the previously installed binary, and confirm its prompt (`Roll back from <current> to <version>?`) or pass `--yes` to skip it.
12. Optionally, enable automatic daily update checks by setting the `OPENFRAME_AUTO_UPDATE` environment variable to `1` in your shell profile; this check skips major-version jumps and never runs in CI or non-interactive shells.

## Expected Result

- `openframe update check` on an up-to-date install prints a line like `Up to date (<version>).`
- `openframe update check` when a newer release exists prints `Update available: <current> → <latest>` followed by the release's URL on the line below.
- `openframe update` on success prints a final line like `OpenFrame CLI is now <tag>.` (for a downgrade or reinstall, the verb in the message changes accordingly, e.g. "downgrade" or "reinstall" wording tied to the action performed).
- `openframe update` when you are already up to date (and neither `--force` nor a specific version was given) prints `Already up to date (<version>).` and exits without downloading anything.
- `openframe update rollback` on success prints `Rolled back to <version>.`
- `openframe update rollback` when there is nothing to roll back to prints `No previous version to roll back to (nothing was saved by a prior update).`
- Every download is checksum-verified before anything on disk is touched, and the previously running binary is kept so a rollback can happen immediately afterward, without a network connection.

## Troubleshooting

- **"self-update is not supported for the native Windows launcher; re-run the installer to update it (the WSL-side Linux binary updates itself)"** — you ran `openframe update` on the native Windows binary. Re-run the Windows installer to get a new version of the native launcher instead; the Linux binary used inside WSL2 updates itself normally.
- **"Development build — no release to compare against."** — your running binary is not a tagged release (for example, it was built locally). `openframe update check` and `openframe update` treat development builds as never out of date, by design.
- **"This is a development build; self-update is disabled. Install a released version to enable updates."** — shown when `openframe update` is run on a development build. Install a released version from GitHub Releases to enable self-update.
- **"cannot update <path>: <path> is not writable (installed with elevated privileges or by a package manager?)"** — the CLI's install directory is not writable by your user. Reinstall `openframe` somewhere your user owns, or re-run the update with the appropriate permissions for that location.
- **"release <tag> is not signed (no <bundle file>), refusing to update; set OPENFRAME_UPDATE_INSECURE_SKIP_VERIFY=1 to override at your own risk"** — the release could not be verified against its cosign/Sigstore signature. Only set `OPENFRAME_UPDATE_INSECURE_SKIP_VERIFY=1` if you understand this disables authenticity verification (the download is still checksum-verified, but not proven to come from the real release pipeline).
- **"the new binary failed to run, keeping the current version"** — the downloaded binary failed a smoke test (`--version`) after staging; the CLI automatically keeps your current binary in place, so no action is needed beyond trying the update again later.
- **"could not save a rollback point ... `openframe update rollback` will not work; the previous binary is kept at `<path>.bak`"** — the update succeeded, but the CLI could not save the previous binary for `openframe update rollback`. The old binary is still on disk at the path shown in the message if you need to restore it by hand; the material does not show a CLI command for that manual restore.
- **Update check never happens automatically** — automatic checks only run when `OPENFRAME_AUTO_UPDATE` is set to `1`, and they are skipped in CI or non-interactive shells and for major version jumps; run `openframe update check` manually if you want to check right now.
