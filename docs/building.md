# Building images

With Docker 17.05 or higher (BuildKit recommended for cache mounts and
`ccache` speedups: `DOCKER_BUILDKIT=1`):

```bash
export release=jan26a
docker build \
       --tag abeelen/gildas:${release}-alpine \
       --target gildas \
       --build-arg release=${release} \
       --build-arg MAKE_JOBS=$(nproc) \
       -f docker/Dockerfile.alpine .
# Only add --tag abeelen/gildas:latest-alpine (and the latest alias)
# for the newest release.
```

Alpine is the default; use `-f docker/Dockerfile.debian` for Debian.
Tags include their base. `latest` aliases `latest-alpine`, while
`latest-piic` aliases `latest-piic-debian` (PIIC requires glibc).
Docker recipes use `packages/<distro>-{runtime,build}.txt` and share
`scripts/gildas-runtime.sh`; SIF recipes live in `apptainer/`.
Prefer `gildas_release.py` ([automation](automation.md)) to select URLs,
tag releases and build only what's missing.

## Build args

- `MAKE_JOBS` (default: `nproc`): parallel `make -j` jobs. `ccache` and
  apt/apk cache mounts are enabled automatically under BuildKit.
- `WITH_TEXLIVE=1` (Debian only, default `0`): keep `texlive`+`ghostscript`
  in the runtime image for the pipeline. Default is a slim runtime.
- `GILDAS_URL` / `PIIC_URL`: override the download base (used for archived
  releases).
- `WITH_IMAGER=1` (default `1`): build and ship the standalone IMAGER
  (`imager`, `viewer`, plus other IMAGER-only programs, exposed as
  `/usr/local/bin` wrappers). Set `WITH_IMAGER=0` to skip it; the image
  then labels itself `abeelen.gildas.imager-version="none"` /
  `abeelen.gildas.imager-bundled="0"` and writes
  `none (not bundled)` to `/etc/imager-version`.
- `IMAGER_VERSION` (default `last`): IMAGER tarball version, e.g.
  `oct26` (see https://imager.oasu.u-bordeaux.fr). Note the schemes
  differ — GILDAS releases carry a letter suffix (`oct26a`) while
  IMAGER versions do not (`oct26`) — so never reuse the GILDAS
  release name here; leave `last` or pin an explicit IMAGER version.
  `IMAGER_VERSION=none` (used automatically by `gildas_release.py`
  when the upstream is unreachable) implies `WITH_IMAGER=0`.
- `GAG_USE_SANITIZE=no` (default): leave disabled (crashes otherwise).

## PIIC

Starting with oct19a, Debian images can include PIIC, a pre-built glibc
binary from IRAM. Use the `gildas` target without PIIC or `gildas-piic`
with PIIC; Alpine's `gildas-piic` stage is a no-op marked
`piic-bundled=0`.

`-piic` images label `abeelen.gildas.piic-version` /
`abeelen.gildas.piic-bundled` and write `/etc/piic-version` (which reads
`none (not bundled)` when the tarball was unavailable, and is
authoritative). `WITH_PIIC=0` skips the download explicitly;
`PIIC_VERSION` defaults to the release name and is what the label
records, so `gildas_release.py` can later detect a PIIC-less tag and
rebuild it once the tarball appears.

**PIIC dafs.** IRAM sometimes ships updated calibration files as
`piic-dafs-<version>.tar.xz` (its version can differ from the PIIC one,
e.g. dafs `dec26a` with PIIC `nov26a`). `gildas_release.py` picks the newest
one on the main tree and passes `--build-arg PIIC_DAFS_VERSION=<version>` for
the newest PIIC release only; the Dockerfile extracts it over
`/piic-exe-<release>/dafs/`. The image records it in the label
`abeelen.gildas.piic-dafs-version` and in `/etc/piic-dafs-version`
(`none (not bundled)` when absent). When a published `-piic` tag carries a
different dafs label, the next scheduled GitHub/GitLab run reports
"PIIC dafs outdated" and rebuilds it; to force it now, run the pipeline with
`RELEASE=<piic release>`, `DEBIAN=1`, `PIIC=1`. Check a SIF with
`singularity inspect` or `docker inspect` on that label.

SIFs converted from these images inherit the same `abeelen.gildas.*`
labels. Native SIF builds write them from `%post` as well (through
`APPTAINER_LABELS` / `SINGULARITY_LABELS`), so the Docker, converted-SIF,
and native-SIF labels use the same keys; the `/etc` files remain
authoritative for what was actually bundled.

Build a PIIC image (missing tarballs produce a warning):

```bash
export release=jan26a
docker build \
       --tag abeelen/gildas:${release}-piic-debian \
       --target gildas-piic \
       --build-arg release=${release} \
       -f docker/Dockerfile.debian .
# Only add --tag abeelen/gildas:latest-piic-debian (and the latest-piic
# alias) for the newest release.
```

PIIC often lags GILDAS, so matching tarballs may be in the archive.
`./gildas_release.py --piic --archive` generates commands with the
appropriate `GILDAS_URL` and `PIIC_URL` overrides.

## Debian-based images (opt-in)

```bash
export release=jan26a

# GILDAS only, Debian base image
docker build \
       --tag abeelen/gildas:${release}-debian \
       --target gildas \
       --build-arg release=${release} \
       -f docker/Dockerfile.debian .
```

For GILDAS + PIIC, use the build command in the PIIC section above.

## Check available tags on Docker Hub

```bash
curl -L -s 'https://registry.hub.docker.com/v1/repositories/abeelen/gildas/tags' | sed -e 's/[][]//g' -e 's/"//g' -e 's/ //g' | tr '}' '\n'  | awk -F: '{print $3}'
```

## Native Singularity builds

| Method | Command | Pros | Cons |
|--------|---------|------|------|
| From Docker Hub (`apptainer/gildas-docker.def`) | `sed "s\|^From: .*\|From: abeelen/gildas:jan26a-alpine\|" apptainer/gildas-docker.def > /tmp/sif-build.def && singularity build gildas-jan26a-alpine.sif /tmp/sif-build.def` (`./gildas_release.py --singularity`) | fast, no compiler needed, runscript + `%apprun` kept | needs the Docker tag to exist |
| Native Alpine (`apptainer/gildas-native-alpine.def`) | `SINGULARITYENV_GILDAS_RELEASE=jan26a singularity build gildas-jan26a-native-alpine.sif apptainer/gildas-native-alpine.def` | no Docker; archive URL and build options configurable; local musl patches | full recompile, needs root or `--fakeroot` |

There is only one native recipe (Alpine). The Docker-converted path
keeps the Docker tag in the filename (`gildas-<tag>.sif`); native SIFs
use `gildas-<release>-native-alpine.sif` (no `-piic` suffix; PIIC is not
built on Alpine/musl).

```bash
# SINGULARITYENV_ is required for values to reach %post.
export SINGULARITYENV_GILDAS_RELEASE=jan26a
export SINGULARITYENV_GILDAS_URL=https://www.iram.fr/~gildas/dist
export SINGULARITYENV_MAKE_JOBS=$(nproc)
# export SINGULARITYENV_WITH_TEXLIVE=1  # only if you need the pipeline (texlive in image)
sudo -E singularity build gildas-${SINGULARITYENV_GILDAS_RELEASE}-native-alpine.sif apptainer/gildas-native-alpine.def
```

`./gildas_release.py --native` (`--natif` is an alias) generates this
command with IMAGER pinned, archive URLs and the matching filename.
The converted SIF recipe bootstraps from Docker; the native recipe
compiles from tarballs without PIIC and shares the Alpine package lists
and runtime helper.

Never glob `/tmp` or `/var/tmp` in `%post` cleanup: under
`singularity build` those hold the builder's own busy mounts and `rm`
aborts on them. Our own `/tmp` downloads are removed at their use sites.
