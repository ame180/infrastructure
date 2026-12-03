# Infrastructure

This repository is a monorepo for Docker images that are reused across multiple projects. It also contains the setup for automatic updates and builds of these images using GitHub Actions workflows.

## Automatic Updates

Images in this repository are automatically rebuilt and pushed on a weekly schedule, as well as on manual request. This ensures that base images and dependencies are kept up to date with the latest security patches and improvements.

## Images

Below is a list of images managed in this repository. Each image has its own directory and Dockerfile. Major versions are tracked separately to avoid breaking downstream dependencies.

- **nginx-node**: Nginx image set up to route HTTP traffic to a Node.js container, or serve static files if they exist.
- **nginx-php**: Nginx image configured to forward requests to PHP-FPM, or serve static files if present.
  - **Environment Variables**:
    - `APP_PATH`: The root directory of the application (default: `/app`).
- **mariadb**: A MariaDB instance optimized for minimal base memory usage.
  - **Tags**: `12.3` (current LTS series). A series tag follows patch releases and config changes, but never moves to another series.
- **mysql**: A MySQL instance optimized for minimal base memory usage, with a healthcheck for Compose `service_healthy` dependencies. Healthcheck authenticates with `MYSQL_USER` and `MYSQL_PASSWORD`.
  - **Tags**: `8.4` (current LTS series). Same series rule as `mariadb`; there is no `latest` tag.

## Platforms

Images are built for `linux/amd64` only, matching the servers they run on. Compose files in consuming repos don't set `platform:`. On an ARM machine (e.g. Apple silicon), where `docker compose pull` fails with `no matching manifest for linux/arm64/v8`, add a gitignored local override instead, for example `compose.override.yaml`:

```yaml
services:
  mysql:
    platform: linux/amd64
```
