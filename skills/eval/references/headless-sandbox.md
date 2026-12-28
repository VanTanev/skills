# Headless Linux sandboxes

Rules for isolating headless CLI candidates (`claude -p`, `codex exec`, `opencode run`) on Linux with `bwrap`.

## Namespace and filesystem masking

- Isolate namespaces with `--unshare-pid --unshare-ipc --unshare-uts --proc /proc --die-with-parent`.
- Mask `/run`, `/srv`, `/var/tmp`, `/var/crash`, `/home`, `/tmp`, and `/mnt` with `--tmpfs` before adding selective read-only binds for toolchains and runtimes.
- Always mask `/var/crash`.
  Apport crash dumps survive across runs and expose host grader paths, command lines, and fixture names.

## Git and workspace hygiene

- Set `GIT_CEILING_DIRECTORIES` to the candidate workspace so `git` stops there and cannot walk upward into a parent host repository.
- Mount the sandbox home and candidate workspace at neutral paths such as `/home/dev` and `/home/work/<slug>`.
- Stage large read-only fixture data as `0444` immutable hardlinks so candidates read the data at zero copy cost without modifying the host copy.

## Staged credentials

- Copy only the minimum auth files into the per-run sandbox home with `0700` directory and `0600` file permissions, and wipe them in `finally:`.
- Blank rotating OAuth refresh tokens to `""` in the staged copy so parallel sandboxes cannot rotate and invalidate the host session or sibling runs.
- Keep the key with `""` instead of deleting it when the CLI schema requires the field, including Codex `auth.json` and OpenCode `opencode.db`.
- Check the host OAuth token TTL before starting a long batch, and refresh only when no sibling runs using that token are in flight.

## Transcript preservation

- Run `codex exec` without `--ephemeral` so Codex writes session logs for subagents.
- Before wiping the staged sandbox home, copy `.codex/sessions/`, Claude `subagents/*.jsonl`, and any OpenCode or Antigravity subagent logs into the run output directory so contamination audits cover subagents too.
