# OpenConnector Image

This repository builds and publishes container images for
[oomol-lab/open-connector](https://github.com/oomol-lab/open-connector).

The upstream project ships a Dockerfile but does not publish ready-to-use
images. This repository keeps no source copy; the GitHub Actions workflow checks
out the upstream project at build time, builds it with the maintained Dockerfile
in this repository, and publishes the resulting image.

The maintained Dockerfile intentionally copies every runtime file required by
the Node server, including SQLite migrations, so published images can run
without bind-mounting files from the source repository.

## Images

| Registry | Image |
| --- | --- |
| GitHub Container Registry | `ghcr.io/<github-owner>/open-connector` |
| CNB Docker Registry | `docker.cnb.cool/znb/images/open-connector` |

Published tags:

| Tag | Meaning |
| --- | --- |
| `latest` | Latest successfully built upstream `main` commit |
| `main` | Alias for the latest successfully built upstream `main` commit |
| `sha-<full_commit_sha>` | Immutable tag for the exact upstream commit |
| `<YYYYMMDD>-<short_sha>` | Date-stamped release tag for humans |

## Automation

The workflow runs weekly at 01:00 Monday in Asia/Shanghai and can also be
started manually from GitHub Actions.

On each run it resolves the upstream `main` commit and checks whether both
registries already contain `sha-<full_commit_sha>`. If the commit tag already
exists in both GHCR and CNB, the workflow exits without rebuilding. If either
registry is missing the tag, or `force_build` is enabled for a manual run, it
builds and pushes a multi-architecture image for `linux/amd64` and
`linux/arm64`.

## Required Secret

Add this repository secret before the first run:

| Secret | Purpose |
| --- | --- |
| `CNB_TOKEN` | CNB access token used to push `docker.cnb.cool/znb/images/open-connector` |

CNB Docker Registry login uses username `cnb` and `CNB_TOKEN` as the password.
GHCR uses GitHub Actions' built-in `GITHUB_TOKEN`.

## Run

```bash
docker run --rm \
  -p 3000:3000 \
  -v open-connector-data:/app/data \
  ghcr.io/<github-owner>/open-connector:latest
```

Or from CNB:

```bash
docker run --rm \
  -p 3000:3000 \
  -v open-connector-data:/app/data \
  docker.cnb.cool/znb/images/open-connector:latest
```

OpenConnector listens on port `3000`, stores local data in `/app/data`, and
exposes the web console and API documentation at:

```text
http://localhost:3000
http://localhost:3000/docs
```

Useful runtime environment variables from the upstream image:

| Variable | Default in image | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | HTTP server port |
| `HOST` | `0.0.0.0` | Bind address |
| `OOMOL_CONNECT_DATA_DIR` | `/app/data` | SQLite data directory |
| `OOMOL_CONNECT_ORIGIN` | unset | Public origin for OAuth redirects |
| `OOMOL_CONNECT_ENCRYPTION_KEY` | unset | Encrypts stored credentials |
| `OOMOL_CONNECT_ADMIN_TOKEN` | unset | Protects local admin API, docs, and console |
| `OOMOL_CONNECT_RUNTIME_TOKEN` | unset | Bootstrap runtime bearer token |
| `OOMOL_CONNECT_ALLOWED_ACTIONS` | unset | Comma-separated action allowlist |
| `OOMOL_CONNECT_BLOCKED_ACTIONS` | unset | Comma-separated action denylist |

## Sources

- Upstream project: <https://github.com/oomol-lab/open-connector>
- CNB Docker Registry docs: <https://docs.cnb.cool/zh/artifact/docker.md>
- CNB access token docs: <https://docs.cnb.cool/zh/guide/access-token.md>
