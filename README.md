# Homelab

Docker Compose services for a Debian homelab: Nextcloud, Immich, monitoring, and optional Portainer and PostgreSQL.

## Start here

Follow the [numbered setup guides](docs/README.md) to prepare and deploy a server. The later guides cover SFTP file access, maintenance, backups, and the optional project database.

## Repository contents

- `docker-compose.yml` includes the service definitions in `apps/` and declares shared networks.
- `apps/` contains the service Compose files; monitoring configuration is under `apps/monitoring/`.
- `.env.example` is the template for server settings. Create the private `.env` on the server.
- `appdata/` contains persistent service state on the server. Its location is set by `DOCKER_DIRECTORY`.

This repository is public. `.gitignore` excludes `.env` files except `.env.example`, and excludes `appdata/`. Keep private keys, backups, logs, personal files, and host-specific notes outside the repository.
