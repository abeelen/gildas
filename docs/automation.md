# Automation

## `gildas_release.py`

Inspects upstream GILDAS/PIIC releases and `abeelen/gildas` Docker Hub
tags, then prints build and push commands. Archive URLs are supplied
automatically. `latest` aliases `latest-alpine`; `latest-piic` aliases
`latest-piic-debian` (PIIC requires glibc, not Alpine/musl).
`--debian` selects `docker/Dockerfile.debian`; Alpine is the default.

```bash
# Missing releases (oldest first; newest gets the latest tags)
./gildas_release.py
./gildas_release.py --force          # include tags already on Docker Hub
./gildas_release.py --archive        # include archived releases

# PIIC: pair main-tree PIIC with GILDAS from main or archive
./gildas_release.py --piic
./gildas_release.py --piic --archive
./gildas_release.py --release jul26a --piic

# Single release (and its -piic variant when available)
./gildas_release.py --release jan26a

# SIF commands: Docker-converted (From: rewritten) or native Alpine
./gildas_release.py --singularity
./gildas_release.py --singularity --debian
./gildas_release.py --native          # --natif is an alias
./gildas_release.py --release jan26a --native

# Debian variants, execution, logging
./gildas_release.py --debian
./gildas_release.py --release jan26a --execute
./gildas_release.py --release jan26a --execute --log-dir logs
./gildas_release.py -v               # -vv for debug
```

IMAGER versions follow GILDAS (`oct26a` selects `oct26`).
`--imager-version none` skips IMAGER; a concrete version pins it without
querying upstream. If the IMAGER listing is unreachable, the script
warns and uses `IMAGER_VERSION=none WITH_IMAGER=0`; labels and
`/etc/imager-version` record the omission. An unreachable PIIC listing
likewise warns and produces GILDAS-only commands. CI warnings appear as
GitHub annotations or GitLab `WARNING:` lines.

Later runs detect IMAGER/PIIC version drift using image labels and
rebuild when components become available. Archived releases are immutable
snapshots, checked by tag existence only.

With `--execute --log-dir logs`, each build tees output to
`logs/<tag>.log` and prints only the tail. Offline tests:
`python -m pytest tests/`.

## GitHub Actions

`.github/workflows/build.yml` runs the script for Alpine and Debian in
parallel:

- weekly schedule: build and push whatever is missing on Docker Hub;
- recipe push (`docker/Dockerfile.alpine`, `docker/Dockerfile.debian`,
  `docker/entrypoint.sh`, `gildas_release.py`, `apptainer/*.def`,
  `packages/*.txt`, `patches/*.patch`, `scripts/*.sh`): rebuild on top
  of the new recipes;
- manual dispatch (optional `release` / `debian` / `piic` / `archive`);
- pull requests: print-only plan, no build or push.

Secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (Read & Write).
Previous tags are pre-pulled for layer reuse; runners are pinned to
`ubuntu-24.04`.

`.github/workflows/sif.yml` converts Hub tags (`latest` and `latest-piic`
by default) to assets on the rolling `sif-images` release, rebuilding
only when the Hub push is newer. Run it manually after rebuilding tags or
wait for the Friday schedule:

```bash
gh release download sif-images -R abeelen/gildas -p 'gildas-*.sif'
```

The workflow also builds native Alpine SIFs on demand (`natif` input,
optionally pinned with `release`, including archives) or when a scheduled
asset is missing. Native assets accumulate on the same release; use the
`.def` files for custom builds.

## GitLab

`.gitlab-ci.yml` mirrors the GitHub design on `docker`-tagged runners
(host socket, no dind service). Schedules are created in the GitLab UI;
web-triggered runs accept `RELEASE` / `DEBIAN=1` / `PIIC=1` /
`ARCHIVE=1`; merge requests get a print-only plan. Set
`DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN`. The Alpine leg also mirrors
`abeelen/gildas:latest` to the project registry (on LAM:
`registry.lam.fr/abeelen/gildas:latest`).

The `sif-build` job on the `apptainer` runner builds from the GitLab
registry and pushes `sif:<tag>` OCI artifacts with `singularity push`
(`oras push` is rejected by this registry). It runs automatically on
scheduled default-branch pipelines. Default-branch push and web
pipelines expose it as an optional manual job (`allow_failure`), so they
do not wait on it; other pipelines skip it. On LAM:

```bash
singularity pull gildas-latest.sif oras://registry.lam.fr/abeelen/gildas/sif:latest
singularity pull gildas-latest-piic.sif oras://registry.lam.fr/abeelen/gildas/sif:latest-piic
```

SIFs are pushed and deleted locally, not kept as job artifacts.
`SIF_TAGS` selects tags (default `latest latest-piic`). Because PIIC does
not fit in the runner's `/tmp`, temporary files and caches use
`$CI_PROJECT_DIR` and are cleaned on exit. Override `SIF_TMPDIR` /
`SIF_CACHEDIR` for larger scratch or `SIF_MIN_FREE_GB` for the preflight
space check.
