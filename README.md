# ci-workflows

Reusable GitHub Actions workflows and composite actions for building and deploying services.

## Actions

### `actions/build-ghcr` — Build and Push to GHCR

Builds a Docker image and pushes it to GitHub Container Registry, tagged with the commit SHA and `latest`.

**Inputs**

| Name | Required | Description |
|------|----------|-------------|
| `service_name` | Yes | Image name in GHCR (`ghcr.io/<owner>/<service_name>`) |

**Outputs**

| Name | Description |
|------|-------------|
| `tags` | Full image tags produced by `docker/metadata-action` |

**Usage**

```yaml
- name: Build and push to GHCR
  uses: yourname/ci-workflows/actions/build-ghcr@main
  with:
    service_name: myapp
```

---

## Workflows

### `deploy-fly.yml` — Deploy to Fly.io

Deploys an app to [Fly.io](https://fly.io) using `flyctl`. The build runs remotely on Fly's infrastructure.

**Inputs**

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `app_name` | Yes | — | Name of the Fly app to deploy |
| `config_path` | No | `fly.toml` | Path to the Fly config file |

**Secrets**

| Name | Description |
|------|-------------|
| `FLY_API_TOKEN` | Fly.io API token (`fly tokens create deploy`) |

**Usage**

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: yourname/ci-workflows/.github/workflows/deploy-fly.yml@main
    with:
      app_name: myapp
    secrets: inherit
```

---

### `deploy-vps.yml` — Build and Deploy

Builds a Docker image, pushes it to GitHub Container Registry (GHCR), then deploys it to a VPS via SSH using Docker Compose.

**Inputs**

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `service_name` | Yes | — | Name of the service; used as the Docker image name and deployment directory |
| `subdomain` | Yes | — | Subdomain for the service |
| `compose_file` | No | `docker-compose.yml` | Path to the Docker Compose file to copy to the VPS |

**Secrets**

The following secrets must be available in the calling repository (pass via `secrets: inherit` or set explicitly):

| Name | Description |
|------|-------------|
| `VPS_SSH_KEY` | Private SSH key for authenticating with the VPS |
| `VPS_HOST` | Hostname or IP address of the VPS |
| `VPS_USER` | SSH user on the VPS |
| `GHCR_TOKEN` | Classic Personal Access Token (PAT) with `read:packages` scope, used on the VPS to pull images. Must be a classic PAT — GHCR does not support fine-grained PATs for package read. |

**What it does**

1. **Build** — Checks out the repo, builds a Docker image, tags it with the commit SHA and `latest`, and pushes it to `ghcr.io/<owner>/<service_name>`.
2. **Deploy** — SCPs the Compose file to `/opt/services/<service_name>/` on the VPS, then SSHes in to pull the new image and restart the service with `docker compose up -d --remove-orphans`.

**VPS prerequisites**

- Docker and Docker Compose installed
- Service directory exists at `/opt/services/<service_name>/`
- The SSH user has permission to run `docker` commands
- The Compose file references the image tag via `${IMAGE_TAG:-latest}` to support rollbacks:

```yaml
services:
  myapp:
    image: ghcr.io/owner/myapp:${IMAGE_TAG:-latest}
```

**Usage**

The calling workflow must grant `packages: write` so the GitHub token can push to GHCR — without it the image push will fail with a 403.

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: yourname/ci-workflows/.github/workflows/deploy-vps.yml@main
    permissions:
      contents: read
      packages: write
    with:
      service_name: myapp
      subdomain: myapp
    secrets: inherit
```

To use a custom Compose file path:

```yaml
jobs:
  deploy:
    uses: yourname/ci-workflows/.github/workflows/deploy-vps.yml@main
    with:
      service_name: myapp
      subdomain: myapp
      compose_file: docker/docker-compose.prod.yml
    secrets: inherit
```

---

### `rollback-vps.yml` — Rollback VPS Deploy

Manually deploys a specific previously-built image to a VPS without triggering a new build. Run this from the **Actions** tab in GitHub by supplying the service name and the image tag to restore.

**Inputs**

| Name | Required | Description |
|------|----------|-------------|
| `service_name` | Yes | Name of the service to roll back |
| `image_tag` | Yes | Image tag to deploy (e.g. `sha-a1b2c3d`) |

**Secrets** — same as `deploy-vps.yml` (`VPS_SSH_KEY`, `VPS_HOST`, `VPS_USER`, `GHCR_TOKEN`)

**Finding a tag to roll back to**

Image tags are visible in your repository's **Packages** page on GitHub, or in the build logs of a previous `deploy-vps.yml` run.