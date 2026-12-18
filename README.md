# cicd-templates

Generic, reusable GitHub Actions workflows for Docker Buildx (GHCR), SSH Docker Compose VM deployment with automatic rollback, and GHCR version retention.

This repository is intentionally **public and business-agnostic** (contains zero secrets, domains, IPs, or application-specific logic) so private repositories under a personal GitHub account can reference it cleanly.

## Reusable Workflows

| Workflow | Purpose |
| :--- | :--- |
| `.github/workflows/reusable-docker-build.yml` | Builds and pushes Docker images to GHCR with GHA cache (and optional `:buildcache`), resolves exact `HEAD` SHA, supports `single-env` and `dual-env` tagging, outputs immutable `@sha256:` `image_ref`. |
| `.github/workflows/reusable-vm-compose-deploy.yml` | Uploads `docker-compose.yml` to a run-scoped temp dir, acquires `flock`, logs into GHCR via `--password-stdin` (with `EXIT` trap logout), supports both env-passed and atomic `.env`-persisted image variables, runs `docker compose up -d --wait`, dumps container logs (`--tail=80`) and automatically rolls back on failure, prunes stale images (`until=24h`), and writes `$GITHUB_STEP_SUMMARY`. |
| `.github/workflows/reusable-ghcr-cleanup.yml` | Prunes old GHCR package versions (Org & User compatible) while strictly retaining 3 versions (`single-env`: 3 total; `dual-env`: 2 `prod-*`/`latest` + 1 `dev-*`) and always protecting `buildcache` and the just-pushed digest. |

## Required Secrets for `reusable-vm-compose-deploy.yml`

| Secret | Required | Description |
| :--- | :---: | :--- |
| `HOST` | Yes | Target VM hostname or IP |
| `PORT` | No | SSH port (defaults to `22`) |
| `USERNAME` | Yes | SSH username |
| `SSH_KEY` | Yes | SSH private key |
| `SSH_HOST_FINGERPRINT` | No | Recommended SSH host key fingerprint for MITM protection |
| `PROJECT_PATH` | Yes | Remote directory containing `.env` and `docker-compose.yml` |
| `GHCR_TOKEN` | Yes | Token with `read:packages` for pulling images on the VM |

## Usage Examples

- Single-environment (production): [`examples/release-single-env.yml`](examples/release-single-env.yml)
- Dual-environment (development + production): [`examples/release-dual-env.yml`](examples/release-dual-env.yml)

## Versioning & Release Strategy

Pin downstream callers to a major tag (`@v1`) or an exact commit SHA (`@<40-char-sha> # v1.0.0`):

```bash
git tag -a v1.0.0 -m "Initial reusable CI/CD templates"
git tag -f v1 v1.0.0
git push origin main v1.0.0
git push -f origin v1
```
