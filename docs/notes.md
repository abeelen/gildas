# Developer notes

Investigation log: rationale and dead ends behind the user documentation.

## Singularity interactive freezes (Oct 2026) — ROOT CAUSE FOUND

Symptom: `singularity run … mapping [-nw]` prints the prompt but ignores
typing and Ctrl-C; piped stdin and `docker run -it` work.

GILDAS's `kernel/lib/sic/getcar.c` calls `setpgrp()` from
`search_clients()` at startup, isolating children for `kill(0, SIGTERM)`
on exit. In Docker the payload is a session leader, so `setpgrp()` fails
harmlessly with EPERM. In Singularity it succeeds, leaving the foreground
group (`pgid == pid ≠ tpgid`); the first terminal read raises SIGTTIN
and stops the process, often with the terminal in noecho/raw mode.

A foreground `sleep` payload initially misled the investigation: it only
showed that the runtime places well-behaved payloads correctly.

`patches/sic-foreground.patch` restores the process group to the
foreground with `tcsetpgrp()` when stdin is a tty. Both Dockerfiles and
the native SIF recipe apply it; the converted SIF inherits it. Cleanup
semantics are unchanged: `setpgrp()` still runs, Docker's session leader
is unaffected, pipes skip the patch, and a failed `tcsetpgrp()` leaves
the old behavior.

Workarounds for pre-fix images: interact through an inner shell
(`singularity exec … bash`), batch stdin from files/pipes, or
`docker run -it`.

## SIF builds on GitLab runners (Oct 2026)

- Shared runners: `docker:dind` never starts (no privileged mode).
- Direct builds need `uidmap`, but shared and `docker`-tagged runners
  forbid unprivileged user namespaces: `--fakeroot` fails and the
  `proot` fallback cannot start.
- SIFs therefore use the dedicated `apptainer` runner's `sif-build` job
  (scheduled, or optional on default-branch push/web pipelines).
  `APPTAINER_TMPDIR` is on the build volume because PIIC does not fit
  in `/tmp`; images are pushed as `sif:<tag>` OCI artifacts.

## Registry lessons (Oct 2026)

- GitLab generic packages API returns 403 to `CI_JOB_TOKEN` and project
  tokens with `api` scope. Use the container registry (`sif:<tag>`);
  the Docker `latest` mirror via `CI_REGISTRY_*` also works.
- Plain `oras push` stamps `artifactType:
  application/vnd.unknown.artifact.v1`, which strict registries reject
  at manifest level; `singularity push` omits it (verified layout by
  inspection). `singularity remote login` only manages Sylabs
  endpoints, never generic OCI registries — use a docker `config.json`
  with `push --authfile`.
- SIF layer type matters for pulls: `vnd.oci.image.layer.v1.tar` is
  refused by Singularity, `vnd.sylabs.sif.layer.v1.sif` round-trips
  (both verified against a throwaway registry).

## Native builds gotchas (Oct 2026)

- Only `SINGULARITYENV_*` propagates host values to `%post`; plain
  `VAR=...` is dropped and `set -u` can abort if defaults are missing.
- Never glob `/tmp` or `/var/tmp` in `%post` cleanup: under
  `singularity build` those hold the builder's own busy mounts and `rm`
  aborts on them (killed a full compile at the trim step; reproduced
  with a 3-line def).

## Why no file-level GILDAS/IMAGER merge (Oct 2026)

Checksum comparison of the two trees: 32/36 libs, 64/243 task
executables, 16 data files, dictionaries and startup scripts differ
under identical paths (e.g. mapping's vs imager's `clean`). A single
prefix cannot serve both; the trees stay separate with per-program
wrappers that never shadow a GILDAS name.
